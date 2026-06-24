# OTP-NG: MVP Plan & Architecture

> **Status:** Draft / Request for Comment.
> **Scope:** A plan to design, document, and build the *simplest viable* next‑generation trip
> planner ("OTP-NG") that is optimized for (1) **memory** — hosting thousands of GTFS datasets in
> one process — and (2) **speed** — returning trips faster and replacing flex legs with a custom
> on‑demand engine.

This document is intentionally grounded in the *current* OpenTripPlanner 2 (OTP2) codebase. Every
claim about today's behaviour links to a concrete class/file so the plan can be reviewed against
reality rather than against assumptions. Nothing here changes production code; it is a design
artifact to align on before any module is written.

---

## 1. Goals & non‑goals

### Primary goals

1. **Memory: host 1000s of GTFS datasets in one JVM.** Today OTP2 is hard‑wired to a *single*
   graph per process. We want many small, independent datasets (think one per agency / city /
   tenant) co‑resident, loaded and evicted on demand, with a per‑dataset footprint small enough
   that thousands fit in a commodity host.
2. **Speed: faster trip responses, and replace flex with an on‑demand engine.** We want lower P50/P99
   query latency than OTP2 for the common case, and we want "flex" (GTFS‑Flex demand‑responsive
   transit) replaced by a pluggable **on‑demand engine** that supplies access/egress and direct legs
   through a narrow service contract.

### Explicit non‑goals (for the MVP, not forever)

- Full feature parity with OTP2 (NeTEx, SIRI, fares, elevation, vehicle rental/parking, accessibility
  scoring, the full GraphQL surface, transfer optimization, multi‑criteria pareto search).
- Turn‑by‑turn street routing quality matching OTP2's A\* with all cost models.
- Real‑time (GTFS‑RT) ingestion in the first cut.
- Replacing OTP2 in production. OTP-NG starts as a focused engine; migration is a later decision.

### How we'll know it works (north‑star metrics)

| Goal | Metric | MVP target | Stretch |
| --- | --- | --- | --- |
| Memory | Resident heap per loaded small GTFS dataset (≈1 agency, ~1k trips) | < 50 MB | < 15 MB |
| Memory | Datasets co‑resident in an 8 GB heap | ≥ 200 | ≥ 1000 (with off‑heap/mmap) |
| Speed | Cold per‑request structure build cost | ~0 (precomputed, immutable) | n/a |
| Speed | P50 transit query latency, single small dataset | < 20 ms | < 5 ms |
| On‑demand | Replace flex access/egress + direct via SPI | working stub + 1 real provider | streaming/batched provider |

These are hypotheses to validate with a benchmark harness (see §9), not promises.

---

## 2. TL;DR

OTP2 is excellent but built around two assumptions that fight both of our goals:

1. **One graph per JVM.** There is no multi‑dataset abstraction (it was removed when OTP1's
   `GraphService` was dropped), and there is **JVM‑global static state** that actively breaks loading
   a second dataset — notably `SubMode.ALL` and `RoutingTripPattern.INDEX_COUNTER` (see §3.2).
2. **Object‑graph data model.** Timetables, stops, transfers and the street graph are rich Java
   object trees. They are powerful but heavy per element and are materialized in full on the heap via
   Kryo, with several structures (e.g. the date‑expanded `RaptorTransitData`) multiplying the
   footprint.

OTP-NG keeps OTP2's best idea — **Raptor over struct‑of‑arrays integer columns** — and rebuilds the
surrounding model as a **self‑contained, statics‑free, columnar `TransitDataset`** that can be
instantiated thousands of times, loaded lazily, and evicted under memory pressure. Flex is replaced
by an **`OnDemandEngine` SPI** whose results are injected into Raptor exactly where flex
access/egress enters today (the `AccessEgressFetcher` seam).

The **MVP** is the smallest end‑to‑end slice that proves both goals: parse one GTFS feed → build a
compact immutable dataset → run Range Raptor → return itineraries, with a no‑op/stub on‑demand
provider plugged into the access/egress seam, all measured by a memory+latency harness.

---

## 3. Current OTP2 architecture (grounded analysis)

This section is the factual basis for the plan. References are to the repo at `dev-2.x`.

### 3.1 Modules & runtime shape

Maven multi‑module (`pom.xml`): `utils`, `domain-core`, `raptor`, `astar`, `street`,
`gtfs-realtime-protobuf`, `application`, `otp-shaded`, `test/integration`.

The server wires a **single** graph into one Dagger component
(`application/.../standalone/configure/ConstructApplication.java`) exposed as one
`OtpServerRequestContext` (`application/.../standalone/api/OtpServerRequestContext.java`). Every HTTP
request gets a fresh request‑scoped view over that one shared graph.

### 3.2 Memory model — what dominates heap & what blocks multi‑dataset

**Root object** (Kryo‑serialized to `graph.obj`):
`SerializedGraphObject` (`application/.../routing/graph/SerializedGraphObject.java`) holds the street
`Graph`, the `TimetableRepository`, `TransferRepository`, site/world/street repositories, and config.

**Largest live structures (per dataset):**

- **`ScheduledTripTimes`** (`application/.../transit/model/timetable/ScheduledTripTimes.java`) — the
  per‑trip arrival/departure `int[]` arrays plus `BookingInfo` lists, headsign arrays, GTFS sequence
  arrays. Dominant when trip×stop counts are large. A `timeShift` field + the `Deduplicator`
  (`application/.../transit/model/framework/Deduplicator.java`) let identical timetables share arrays.
- **`RaptorTransitData`** (`application/.../routing/algorithm/raptoradapter/transit/RaptorTransitData.java`)
  — `HashMap<LocalDate, List<TripPatternForDate>>`. The service calendar is **date‑expanded**: the
  same `TripTimes` references appear under every date a pattern runs. Over a 1–2 year window this is
  frequently the single largest live structure and multiplies the effective timetable footprint.
- **`TransferRepository` / transfers‑by‑stop** — precomputed pedestrian transfers between nearby
  stops; tens of millions of `PathTransfer` objects in dense networks.
- **Street `Graph`** (`street/.../street/graph/Graph.java`) — millions of `Vertex`/`StreetEdge` with
  compact byte‑packed geometry and (redundantly stored) elevation profiles for large OSM regions.
- **Transient post‑load indexes** rebuilt on every load: `StreetIndex`, `SiteRepositoryIndex`,
  `TimetableRepositoryIndex`, and `RaptorTransitData`.

**Hard blockers to many datasets in one JVM:**

- **JVM‑global static singletons.** `SubMode.ALL` (a static `ConcurrentHashMap`) and
  `RoutingTripPattern.INDEX_COUNTER` (a static `AtomicInteger`) are class‑level state, serialized and
  restored on load. Loading a second dataset corrupts both. (`application/.../transit/model/basic/SubMode.java`,
  `application/.../transit/model/network/RoutingTripPattern.java`.)
- **No multi‑graph abstraction.** OTP1's `GraphService` (`Map<routerId, Graph>`) was removed in OTP2;
  the lifecycle, Dagger wiring, and request context all assume exactly one graph.
- **Full‑tree materialization.** Kryo deserializes the entire `SerializedGraphObject` onto the heap
  before routing; there is no lazy or memory‑mapped representation.
- **No id interning.** `FeedScopedId` (`domain-core/.../core/model/id/FeedScopedId.java`) is one heap
  object per entity, `feedId` repeated, not deduplicated.
- **Street graph not shareable.** N city datasets covering overlapping OSM each hold a full copy.

### 3.3 Routing pipeline — latency contributors

Entry: GraphQL (`application/.../apis/gtfs`) → `DefaultRoutingService`
(`application/.../routing/service/DefaultRoutingService.java`) → `RoutingWorker`
(`application/.../routing/algorithm/RoutingWorker.java`), which runs four sub‑searches (direct street,
direct flex, transit, carpooling), optionally in parallel.

Transit path: `TransitRouter`
(`application/.../routing/algorithm/raptoradapter/router/TransitRouter.java`) → build per‑request
`RaptorRoutingRequestTransitData` → access/egress street search → `RaptorService`
(`raptor/.../RaptorService.java`) → `RangeRaptorDynamicSearch` → `DefaultRangeRaptorWorker` → transfer
optimization → `RaptorPathToItineraryMapper` → filter chain.

**Where time goes** (instrumented by `DebugTimingAggregator`,
`application/.../routing/framework/DebugTimingAggregator.java`):

1. **Search‑window size** for multi‑criteria Raptor — each window minute is another Range Raptor
   iteration. The dynamic window + heuristic pre‑searches (`RangeRaptorDynamicSearch`,
   `RaptorSearchWindowCalculator`) exist precisely to bound this.
2. **Access/egress street A\*** — two independent Dijkstra/A\* searches over the OSM graph per request
   (`AccessEgressRouter`, `StreetNearbyStopFinder`).
3. **Per‑request `RaptorRoutingRequestTransitData` construction** — merges all active patterns for the
   date window into flat int arrays (`TripPatternForDates`) on every request.
4. **Transfer cache misses** — `RaptorRequestTransferCache` scales transfers by walk speed; a miss
   rebuilds the index.
5. **Itinerary decoration** (`RaptorPathToItineraryMapper`) and **filter chain**
   (`routing/algorithm/filterchain`, some group‑by filters are O(N²)).
6. **Multi‑criteria cost** — adding pareto criteria grows per‑stop pareto sets (the package.md reports
   ~80 ms standard → ~400 ms McRR → ~1000 ms with a 4th criterion on the Norway benchmark).

**What OTP2 already does well (keep it):** Raptor operates on contiguous integer columns —
`TripPatternForDates.arrivalTimes[stopPos * nTrips + tripIndex]` — avoiding pointer chasing and
exploiting cache prefetch (`raptor/.../request/TripPatternForDates.java`,
`raptor/.../DefaultRangeRaptorWorker.java`). The touched‑stop `BitSet`s in `BestTimes` keep inner‑loop
work proportional to what actually changed.

### 3.4 Flex / on‑demand today, and the seams to replace it

Flex is a sandbox extension under `application/src/ext/java/org/opentripplanner/ext/flex/`, gated by
`OTPFeature.FlexRouting` (off by default). `FlexTrip` has two concrete forms — `UnscheduledTrip`
(demand‑responsive/taxi) and `ScheduledDeviatedTrip` (deviated route) — over `AreaStop`/`GroupStop`
geographic locations. Vehicle paths come from `FlexPathCalculator` (default `StreetFlexPathCalculator`,
a car A\* with cached shortest‑path trees).

There are **three clean integration seams** where a replacement on‑demand engine can attach:

- **Seam A — `FlexPathCalculator`** (`ext/flex/flexpathcalculator/FlexPathCalculator.java`): narrowest;
  only computes vehicle travel `(fromVertex, toVertex, boardPos, alightPos) → FlexPath{distance,
  duration, geometry}`.
- **Seam B — `FlexAccessEgress` injection** (`application/.../raptoradapter/router/AccessEgressFetcher.java`,
  lines ~164–176): where flex access/egress legs are wrapped by `FlexAccessEgressAdapter` and handed to
  Raptor as time‑dependent `RaptorAccessEgress` (`earliestDepartureTime`, `latestArrivalTime`,
  `numberOfRides`, `arrivedOnBoard`, `hasOpeningHours`). **This is the highest‑leverage seam.**
- **Seam C — `DirectFlexRouter` / `FlexRouter`** (`application/.../router/street/DirectFlexRouter.java`,
  `FlexAccessEgressRouter.java`, and `RoutingWorker.routeDirectFlex()`): widest; produces complete
  flex‑only itineraries.

**Key insight for OTP-NG:** an external on‑demand engine does not need GTFS‑Flex data or a car street
graph at all. It needs to answer two questions — *"how long from this coordinate to each of these
candidate stops, and when?"* (access/egress) and *"how long from origin to destination directly?"*
(direct) — and return results that satisfy the `RaptorAccessEgress` time contract. That is the
contract OTP-NG will define explicitly (see §6.5).

---

## 4. Gap analysis vs. the two goals

| Goal | OTP2 reality | Gap to close in OTP-NG |
| --- | --- | --- |
| 1000s of datasets | Single graph; global statics; full‑heap materialization | Per‑dataset, statics‑free, columnar, lazily loaded + evictable model; optional off‑heap/mmap backing |
| Smaller footprint | Object trees + date‑expanded Raptor data + non‑interned ids | Struct‑of‑arrays columns; compute date offsets on the fly instead of expanding; interned/coded ids; share street/region data |
| Faster queries | Per‑request data build + street A\* + decoration + filters | Precomputed immutable routing image (zero per‑request build); start with fast Standard Range Raptor; minimal decoration |
| Replace flex | Sandbox flex via 3 seams | First‑class `OnDemandEngine` SPI injected at the access/egress + direct seams; no GTFS‑Flex import path |

---

## 5. Design principles

1. **Zero process‑global mutable state.** Every dataset is fully self‑contained. No static registries,
   no shared counters. This is the single most important rule for the memory goal — it is what makes N
   datasets safe.
2. **Columns, not objects, for hot data.** Timetables/stops/transfers are primitive arrays
   (struct‑of‑arrays). Objects are views created on demand at the API boundary.
3. **Build once, route many.** The routable image is immutable and ready to use; requests allocate
   almost nothing. No per‑request data‑model construction.
4. **Don't expand what you can compute.** Avoid materializing per‑date copies; derive day offsets at
   search time from a compact service‑calendar bitset.
5. **Lazy, evictable datasets.** A host loads a dataset on first use and can evict the least‑recently
   used under memory pressure; backing store supports fast reload (and ideally mmap).
6. **Replaceable engines behind narrow SPIs.** Street access, on‑demand legs, and (later) realtime are
   services with small contracts, so they can be stubbed, swapped, or run out‑of‑process.
7. **Keep Raptor.** Reuse the `raptor/` module's proven SoA design; the new work is the *data provider*
   and *host*, not the algorithm.

---

## 6. Target architecture

```
                ┌─────────────────────────────────────────────────────┐
                │                  OTP-NG Host (one JVM)               │
                │                                                     │
   GTFS feeds → │  Builder ──► DatasetStore (mmap/off-heap, on disk)  │
                │                      │                              │
                │             DatasetRegistry (LRU, lazy load/evict)  │
                │                      │                              │
                │     ┌────────────────┴───────────────┐             │
                │  TransitDataset A   TransitDataset B  ... (1000s)   │
                │     │ columnar stops/patterns/trips/transfers       │
                │     ▼                                               │
   request ───► │  Router(dataset) ─► RangeRaptor ─► Itineraries      │
                │     ▲                                               │
                │  AccessEgressProvider  ◄── OnDemandEngine SPI ──┐    │
                └─────────────────────────────────────────────────│───┘
                                                     external on-demand engine
```

### 6.1 `TransitDataset` — the per‑tenant unit (statics‑free)

A single immutable object holding everything needed to route one feed (or a small bundle of feeds):

- **Symbol tables**: interned `feedId`, `routeId`, `tripId`, `stopId` → dense `int` codes. The API
  maps codes back to strings only at the boundary.
- **Stops (columns)**: `double[] lat`, `double[] lon`, parent‑station codes, a compact spatial index
  (grid) over stop coordinates.
- **Patterns (columns)**: per pattern, an `int[] stopIndexes` and board/alight bitsets — the same shape
  as today's `RoutingTripPattern`, but *no global index counter*; indices are dataset‑local.
- **Trips/timetables (columns)**: per pattern, `int[] departureTimes` / `int[] arrivalTimes` in
  stop‑major layout (`[stopPos * nTrips + tripIndex]`), exactly the layout Raptor wants, plus a
  `serviceCode` per trip.
- **Service calendar (bitsets)**: `serviceCode → BitSet over day offsets`. Day expansion is computed at
  search time, not stored per date.
- **Transfers (CSR/compressed sparse row)**: `int[] transferTargetStop`, `int[] transferDurationSec`,
  `int[] transferRowOffsets` — adjacency without per‑edge objects.

Crucially, **no `static` mutable fields** anywhere in this graph of objects.

### 6.2 Memory strategy (Goal 1)

1. **Struct‑of‑arrays everywhere** — eliminate per‑element JVM object headers (the biggest hidden cost
   at OTP2 scale).
2. **On‑the‑fly date handling** — replace `HashMap<LocalDate, List<TripPatternForDate>>` with a service
   bitset + a single offset add, removing the date‑expansion multiplier (§3.2).
3. **Interned/coded ids** — one symbol table per dataset; ids are `int`s internally.
4. **Off‑heap / memory‑mapped backing (phase 2)** — persist the columnar arrays in a compact on‑disk
   format and `mmap` them, so the OS page cache, not the Java heap, holds cold datasets. This is what
   makes "thousands" realistic; the heap holds only hot, in‑use columns.
5. **Region sharing for street/on‑demand (phase 3)** — if street routing is needed, share one street
   layer per geographic region across datasets instead of duplicating. (The on‑demand engine sidesteps
   much of this by externalizing street/vehicle routing.)
6. **Lazy load + LRU eviction** — `DatasetRegistry` loads on first request and evicts under pressure;
   reload is cheap because there is no expensive post‑load index rebuild (the image is already routable).

### 6.3 Multi‑dataset host & lifecycle

- `DatasetStore`: persists/loads built datasets (file or object storage), ideally mmap‑friendly.
- `DatasetRegistry`: `datasetId → TransitDataset`, lazy load, LRU eviction, metrics (resident count,
  bytes, hit rate). Thread‑safe; routing is read‑only so datasets are shared freely across requests.
- `Router`: stateless, takes a `TransitDataset` + request, returns itineraries. One per request, cheap.

### 6.4 Routing core (Goal 2)

- **Reuse `raptor/`.** Implement OTP-NG's `RaptorTransitDataProvider` over the columnar dataset (the
  same SPI OTP2 implements with `RaptorRoutingRequestTransitData`), so the proven engine and its
  heuristics/search‑window logic work unchanged.
- **Start with Standard Range Raptor** (fast, ~single‑criterion arrival time). Add multi‑criteria and
  transfer optimization later, behind flags, only if benchmarks justify the cost.
- **No per‑request data build.** The provider reads directly from the immutable columns; the only
  per‑request work is access/egress + the search itself.
- **Minimal decoration** for the MVP: stop ids/coords, times, route/trip codes → strings at the
  boundary. Geometry/fares/alerts are later phases.

### 6.5 On‑demand engine SPI (replace flex)

Define a narrow, transport‑agnostic contract. The engine can be in‑process or remote; OTP-NG only
depends on the interface.

```java
/** Replaces GTFS-Flex. Supplies on-demand legs to/from fixed transit and direct trips. */
public interface OnDemandEngine {

  /** Access (origin -> candidate stops) or egress (candidate stops -> destination). */
  List<OnDemandLeg> accessEgress(OnDemandAccessEgressRequest request);

  /** Direct origin -> destination on-demand trip (no fixed transit). */
  Optional<OnDemandLeg> direct(OnDemandDirectRequest request);
}

/** A single on-demand leg with the timing contract Raptor needs. */
public record OnDemandLeg(
    int stopIndex,          // dataset-local fixed-transit stop this leg connects to (access/egress)
    int durationSeconds,    // in-vehicle on-demand duration
    int earliestDepartureSec, // service window start (absolute, dataset time base)
    int latestArrivalSec,     // service window end
    int generalizedCost,
    BookingInfo bookingInfo   // phone/app, lead time, etc. (nullable)
) {}
```

Adapter wraps each `OnDemandLeg` as a `RaptorAccessEgress` (implementing `earliestDepartureTime`,
`latestArrivalTime`, `numberOfRides=1`, `arrivedOnBoard`, `hasOpeningHours=true`) and injects it at the
exact point OTP2 injects flex (`AccessEgressFetcher`, Seam B). Direct legs become standalone
itineraries (Seam C). The MVP ships a **`StubOnDemandEngine`** (straight‑line distance ÷ configured
speed, fixed booking window) so the pipeline is testable before the real engine exists.

---

## 7. The MVP (smallest end‑to‑end slice)

### 7.1 MVP scope (Phase 1)

Build the thinnest path that exercises **both** goals end‑to‑end:

1. **GTFS reader (subset):** `stops.txt`, `routes.txt`, `trips.txt`, `stop_times.txt`,
   `calendar.txt`/`calendar_dates.txt`. Walk/shape/fares/transfers files ignored initially.
2. **Builder → `TransitDataset`:** produce the columnar, statics‑free image described in §6.1.
   Group `stop_times` into patterns; build stop‑major timetables; build service bitsets; build
   straight‑line/“as‑the‑crow‑flies” walk transfers between nearby stops (no street graph yet).
3. **`DatasetRegistry`:** load N datasets into one process; expose resident count + bytes. (Eviction
   can be a stub that always keeps resident in Phase 1; the API exists from day one.)
4. **Router over `raptor/`:** Standard Range Raptor returning earliest‑arrival itineraries with
   transfers. Access/egress = nearest stops by straight‑line walk (placeholder for street/on‑demand).
5. **On‑demand seam:** `OnDemandEngine` SPI + `StubOnDemandEngine`, injected at the access/egress seam,
   feature‑flagged on. Proves flex replacement architecturally.
6. **Benchmark harness:** load K identical small feeds, report heap bytes/dataset and query P50/P99
   (see §9).

### 7.2 MVP non‑goals

Street A\* quality, NeTEx, GTFS‑RT, multi‑criteria pareto, transfer optimization, fares, elevation,
rental/parking, full GraphQL — all deferred. The MVP is a library + a tiny CLI/HTTP entrypoint and a
benchmark, not a server replacement.

### 7.3 MVP acceptance criteria

- Load ≥ 100 copies of a small GTFS feed in one JVM under an 8 GB heap and route against any of them.
- Resident bytes/dataset reported and under the §1 MVP target.
- A transit query returns correct earliest‑arrival itineraries (validated against a hand‑checked
  fixture and, where feasible, cross‑checked against OTP2 on the same tiny feed).
- The stub on‑demand engine measurably contributes access/egress legs to results when enabled.
- Benchmark harness prints memory + latency numbers reproducibly.

### 7.4 Where the MVP code would live

A new isolated Maven module (e.g. `otp-ng/`) depending only on `raptor/` and `utils/`, with **no
dependency on `application/`**. This mirrors OTP2's discipline of keeping `raptor/` dependency‑free and
keeps OTP-NG free of OTP2's single‑graph assumptions and global statics. Per the project's
contribution process (`CONTRIBUTING.md`, `DEVELOPMENT_DECISION_RECORDS.md`), introducing a module needs
discussion and review first — hence this document precedes any code.

---

## 8. Roadmap (phased)

- **Phase 0 — Alignment (this doc).** Agree goals, metrics, MVP scope, module boundary. Stand up the
  benchmark harness skeleton and a baseline OTP2 memory/latency measurement on a small feed for
  comparison.
- **Phase 1 — MVP (§7).** Columnar dataset + Standard Range Raptor + registry + stub on‑demand +
  benchmark. Goal: prove both metrics directionally on heap and latency.
- **Phase 2 — Memory at scale.** Off‑heap/mmap dataset backing, LRU eviction under real pressure,
  symbol‑table interning, validate "thousands" of datasets. Goal: hit the stretch memory targets.
- **Phase 3 — Routing fidelity & speed.** Real street access/egress (reuse `astar/` or a compact
  variant), shared per‑region street layer, optional multi‑criteria + transfer optimization behind
  flags, decoration (geometry, fares). Continuous SpeedTest‑style regression guarding.
- **Phase 4 — On‑demand for real.** Replace the stub with the real on‑demand engine via the SPI
  (in‑process or remote), including direct on‑demand itineraries and booking constraints.
- **Phase 5 — Operability.** Realtime updates, dataset hot‑swap, observability, and a migration story
  vs OTP2.

Each phase ends with the benchmark numbers updated in this doc so progress against the two goals is
always visible.

## 9. Benchmark & validation harness

A first‑class deliverable, not an afterthought (OTP2's `SpeedTest`,
`application/src/test/java/.../transit/speed_test/`, is the model):

- **Memory probe:** load K datasets, force GC, measure retained heap via
  `MemoryMXBean`/`-XX:+UseEpsilonGC` experiments and/or JOL object‑layout sampling; report bytes per
  dataset and total resident.
- **Latency probe:** replay a CSV of origin/destination/time triples (like SpeedTest) against a loaded
  dataset; report P50/P95/P99 and per‑stage timings (access/egress, raptor, decoration).
- **Correctness probe:** fixed small feed with hand‑computed expected itineraries; optional diff
  against OTP2 output on the same feed.
- **CI gate:** fail the build on memory or latency regression beyond a threshold, mirroring OTP2's
  performance discipline.

## 10. Risks & key decisions

| Risk / decision | Notes |
| --- | --- |
| **Reuse `raptor/` vs. fork it** | Recommend reuse — it's already dependency‑free and SoA‑based. Forking risks losing years of perf tuning. Decision needed in Phase 1. |
| **Off‑heap/mmap complexity** | Powerful for the memory goal but adds serialization/format work and JVM/native edges. Defer to Phase 2; keep Phase 1 pure‑heap to de‑risk. |
| **Correctness vs OTP2** | Subtle GTFS semantics (frequencies, loops, calendar exceptions, timezones) are easy to get wrong. Mitigate with cross‑checks against OTP2 on identical feeds. |
| **Street routing** | The MVP fakes access/egress with straight‑line walk; real quality needs a street engine. The on‑demand engine reduces but doesn't remove this need. |
| **Scope creep** | OTP2's breadth is enormous. Hold the line on MVP non‑goals; everything optional is flagged and benchmarked before inclusion. |
| **Project governance** | A new module/version must follow `CONTRIBUTING.md` (discussion + 2 approvals from different orgs). This doc is the discussion starter; it changes no production code. |

## 11. Open questions

1. **Granularity of a dataset** — one GTFS feed, one agency, or one geographic tenant? Affects symbol
   tables, transfers across feeds, and the registry key.
2. **Cross‑dataset routing** — must a single trip span multiple datasets (e.g. neighbouring cities), or
   is each dataset self‑contained? This strongly shapes the transfer/region‑sharing design.
3. **On‑demand engine boundary** — in‑process library or remote service? Batched vs per‑pair calls
   materially affect latency and the SPI shape.
4. **Persistence format** — custom columnar format vs. an existing one (Arrow/FlatBuffers/Cap'n Proto)
   for the mmap path.
5. **Time base & timezones** — single dataset timezone (simpler) vs. mixed; affects the int time base.
6. **Relationship to OTP2** — is OTP-NG a long‑lived sibling engine, an experiment, or an eventual
   replacement? Determines how much parity matters.

## 12. Appendix — current‑code reference index

Anchors used by this plan (paths relative to repo root):

- Server wiring / single graph: `application/src/main/java/org/opentripplanner/standalone/configure/ConstructApplication.java`,
  `application/src/main/java/org/opentripplanner/standalone/api/OtpServerRequestContext.java`
- Serialized graph root: `application/src/main/java/org/opentripplanner/routing/graph/SerializedGraphObject.java`
- Timetable footprint: `application/src/main/java/org/opentripplanner/transit/model/timetable/ScheduledTripTimes.java`,
  `application/src/main/java/org/opentripplanner/transit/model/framework/Deduplicator.java`
- Date expansion: `application/src/main/java/org/opentripplanner/routing/algorithm/raptoradapter/transit/RaptorTransitData.java`
- Global statics (multi‑dataset blockers): `application/src/main/java/org/opentripplanner/transit/model/basic/SubMode.java`,
  `application/src/main/java/org/opentripplanner/transit/model/network/RoutingTripPattern.java`
- Ids: `domain-core/src/main/java/org/opentripplanner/core/model/id/FeedScopedId.java`
- Street graph: `street/src/main/java/org/opentripplanner/street/graph/Graph.java`
- Routing pipeline: `application/src/main/java/org/opentripplanner/routing/algorithm/RoutingWorker.java`,
  `application/src/main/java/org/opentripplanner/routing/algorithm/raptoradapter/router/TransitRouter.java`
- Raptor engine: `raptor/src/main/java/org/opentripplanner/raptor/package.md`,
  `raptor/src/main/java/org/opentripplanner/raptor/rangeraptor/DefaultRangeRaptorWorker.java`,
  `raptor/src/main/java/org/opentripplanner/raptor/service/RangeRaptorDynamicSearch.java`
- Hot timetable layout: `application/src/main/java/org/opentripplanner/routing/algorithm/raptoradapter/transit/request/TripPatternForDates.java`
- Flex seams: `application/src/ext/java/org/opentripplanner/ext/flex/flexpathcalculator/FlexPathCalculator.java` (Seam A),
  `application/src/main/java/org/opentripplanner/routing/algorithm/raptoradapter/router/AccessEgressFetcher.java` (Seam B),
  `application/src/main/java/org/opentripplanner/routing/algorithm/raptoradapter/router/street/DirectFlexRouter.java` (Seam C)
- Timing/benchmark precedent: `application/src/main/java/org/opentripplanner/routing/framework/DebugTimingAggregator.java`,
  `application/src/test/java/org/opentripplanner/transit/speed_test/`
