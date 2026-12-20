# Freerouting parallelization review: can routing use more cores?

Date: 2026-12-19. Scope: whether the routing pipeline (fanout, autorouter, optimizer) can use more
cores, and whether making classes immutable would help. The analysis was written on 2026-12-19
without changing any code. On 2026-12-20 I measured recommendations 2 and 6 in experimental builds
that are not committed (sections 4.1 and 6.2). On 2026-12-21 I added the status of the
recommendations (section 9) and the single-threaded follow-up.

The source is the working tree on `fix/retained-autoroute-database`, which is `master` (`c2b9b02aa`)
plus the retained-DB work in progress. That work changes a few lines in `AutorouteEngine` (incomplete
room shapes bounded by the board box), `RoutingBoard` (engine reset), `RoutingBoardUndoFacade`
(`additionalUpdateAfterChange` on undo and redo) and `completeShape` in the 45/90-degree search trees.
None of those lines change the findings below. Line numbers refer to the working tree.

Evidence tags:
- **[measured]**: from a profile or a run (mine in `review/performance.md`, or the maintainer's in
  the research plan quoted in section 2).
- **[prior art]**: measured earlier by the maintainer and recorded in git history.
- **[static]**: from reading the source only.

For the first version I took no new measurements. While I wrote it, another session was running retained-DB
profiling JVMs (one with JFR) on this machine. Extra load would have skewed both their numbers and
mine. Section 8 lists the experiments that would settle the [static] claims.

## 1. Summary

1. **Only the optimizer runs in parallel today.** Fanout and every autorouter pass run on one thread.
   `router.autorouter.max_threads` is not read by anything (`AutorouterSettings.java:48`). The
   optimizer pool is deterministic, but by my reading of the source [static] it uses its threads
   poorly:
   - every candidate deep-copies the whole board by Java serialization;
   - the write half of each copy holds the lock on the shared baseline board;
   - one optimizer pass evaluates up to hundreds of candidates and applies only one winner.
2. **The autorouter pass is sequential by nature, not by accident.** Each connection searches the
   board as the previous connections left it. The search also writes into the board while it runs:
   free-space rooms go into the board's shared search tree, and per-item search state is stored on
   the board items. The maintainer measured three parallel designs in #933 and rejected all three
   (section 2). Any new proposal has to beat those numbers. The same measurements show that the
   result depends on the *shape* of the search tree, not only on the copper in it: a rebuilt tree
   with the same items gave a different score. This makes "identical to serial" hard for any scheme
   that searches on a copy, an overlay or a reused board.
3. **Immutability helps, but not where people usually expect.** The geometry value types are already
   immutable, apart from lazy caches. One of those caches is published unsafely
   (`PolygonShape.splitToConvex`). That is cheap to fix, and it must be fixed before any board
   structure is shared between threads. The real blocker is the mutable entity graph: `Item`, the
   board, and `ShapeSearchTree`. To make it parallel-friendly, I would not try to make `Item`
   immutable. Instead:
   - move the search's own state out of the shared board;
   - make a board revision cheap to freeze.
4. **Wall-clock search limits are a determinism hazard that parallelism makes worse.**
   `AutorouteEngine.isStopRequested` (`:358`) ends a search when a `TimeLimit` runs out. The limits
   are 1 s per pin in `DirectPinRouting`, 10 s x (pass + 1) per pin in fanout, and
   100 s x 2^(n-1) per connection. More busy threads make these limits fire at different points,
   so results change. Fix this before adding any parallelism.
5. **Recommended order (section 9):**
   1. deterministic work budgets instead of `TimeLimit`;
   2. ~~optimizer: one serialization of the baseline per pass~~ (measured on 2026-12-20: no gain,
      see 4.1);
   3. fix the unsafe geometry caches;
   4. parallel pass-boundary bookkeeping, after the caches it would touch are made thread-safe;
   5. ~~an instrumentation-only experiment that measures whether speculative autorouter search
      with region-scoped validation could survive~~ (measured on 2026-12-20: it cannot. Only 0.3
      to 24% of searches survive a window of 4 on 9 boards, see 6.2);
   6. only then consider several optimizer winners per pass, or a pass portfolio. Both change
      routing results.

## 2. What exists today and what was already tried

### 2.1 Thread usage per stage [static]

| Stage | Threads | Where |
|---|---|---|
| Fanout | 1 | `BatchFanout.fanoutPass`. A comment at `:763` mentions "many threads", but nothing forks. |
| Autorouter pass | 1 | `AutoroutePassRunner.runSingleThread` (`:50`). `AutorouteBatchLoop:69` logs "autorouter pass is single-threaded". |
| Optimizer | `router.optimizer.max_threads` | `BatchOptimizer.optRoutePass` (`:930`): fixed pool, up to `2 x threads` candidates running, up to `max(64 x threads, 128)` waiting to be read. |
| Jobs | `api_server.max_parallel_jobs` | Independent jobs run side by side in the API scheduler. |

In my esp profile, a routing JVM used about 1.25 cores in total [measured, `performance.md` section 2].
I assume the extra 0.25 is JIT and GC threads; I did not measure that split.

### 2.2 Why the optimizer pool is deterministic [static]

- Every candidate is evaluated on its own copy of the same baseline board.
- The results are read in candidate order (`futures.poll()`, `BatchOptimizer:1024`).
- The winner and the consecutive-failure early stop are therefore decided in candidate order. They do
  not depend on which thread finished first.
- Candidates that finish but are never read are thrown away.

This is the right pattern. Any new parallel stage should copy it: compute speculatively, decide in a
fixed order.

### 2.3 Rejected in #933 [prior art]

Source: commit `339e8bb50`, file `docs/research/large-board-autorouter-performance.md`, which was
later removed from the tree:

| Idea | Result | Why rejected |
|---|---|---|
| Clone-and-shuffle pass (`runMultiThread`, `BatchAutorouterThread`) | Never called by the batch loop. Its 1000 ms `join` could not finish a real pass. | Deleted. |
| Snapshot search, serial commit | Aleste, 128 items: same score as serial (59.35, 1499 unrouted), but the pass took 16.62 s against 8.08 s. A *rebuilt* search tree scored 58.95 / 1500; only cloning the live tree restored the serial score. | "A prepared search is valid only when the previous item did not change the board." The copy and the wait cost more than the search. |
| Spatial bins with a halo | perfplusplus, 32 items: 3.67 s against 5.18 s, but 17 unrouted against 4. | Reinserting copied traces is not the maze result: rip-up and trace split did not survive. |
| Coarse corridor, then the detailed maze | Same SES file as serial; the maze saved a few tenths of a second. | Not worth the code. |
| Parallel fanout over components whose halos do not overlap | Not built. | "Fanout writes one `ShapeSearchTree`, and committing two components at once would make the routes depend on which thread finished first." |

Two lessons from this:
- **Snapshot validation was whole-board.** Any change by the previous item invalidated the prepared
  search, so almost every speculation was lost. Section 6.2 proposes region-scoped validation instead.
  The hit rate of that is the open question, and it can be measured without building the feature.
- **The search result depends on the shape of the search tree, not only on the geometry in it.**
  The same items inserted in a different order (a rebuilt tree) gave a different score. The tree is
  walked in node order (`ShapeSearchTree45Degree.completeShape`, stack from `:268`), and that order
  feeds the room and neighbour order. Any scheme that searches on a copy, an overlay or a reused board
  has to reproduce the tree shape of serial execution, not only its contents.
- **Copying cost dominated.** A board copy is a full Java serialization round trip. Without a cheap
  snapshot, no speculative scheme can pay for itself. This is where immutability actually comes in
  (section 5).

## 3. What the maze search writes [static]

Search is 74 to 85% of autorouter CPU [measured, `performance.md` section 3]. For two searches to
run at the same time, they must not write shared state. They currently write all of this:

| State | Where | Effect |
|---|---|---|
| Completed free-space rooms are inserted into the board's autoroute tree | `AutorouteEngine:608` (`autorouteSearchTree.insert(completedRoom)`). The tree comes from `SearchTreeManager.getAutorouteTree` (`:164`). | The tree is shared by every search with the same clearance class. Two searches would see each other's rooms and corrupt the tree's internal structure. |
| Per-item search state | `Item.autorouteInfo` (`Item.java:72`, lazily created at `:1313`): start/destination flags, `ObstacleExpansionRoom[]`, precalculated connection. | It lives on the board items, so two searches touching the same pad collide. |
| Tree leaf back-references | `Item.searchTreesInfo` (`Item.java:64`, `setSearchTreeEntries` at `:1272`) | Every tree insert and remove writes into the item. |
| Lazy tree creation | `SearchTreeManager.getAutorouteTree` (`:164`): not synchronized; it builds a tree and inserts every board item (`:189` to `:196`). `getUncompensatedTree` (`:75`) is synchronized. | The first search of a new clearance class writes into every item. |
| Drill page cache | `AutorouteEngine.drillPageArray` (`:57`), invalidated at `:476` and `:674` | Engine-local, so harmless if each search has its own engine. |
| Board-level caches and counters | `BasicBoard`: `normalContactCache` (`:107`), `revision` and the change journal (`:112` to `:139`), the item id generator, `routingLedger` (synchronized) | Read paths fill caches. `changedSince` (`:309`) is a query with a side effect: it enables the journal. |
| Thread-local scratch | `ShapeSearchTree.QUERY_LEAF_BUFFER`, `ShapeSearchTree45Degree.ROOM_PIECE_LISTS`, `ShoveCheckCache.CURRENT`, `PolygonShape.randomGenerator` | Already thread-safe (fixed in #1123 and #1126). |
| Static mutable state | Only `PerformanceProfiler` (diagnostics) | Not a blocker. |

After the search, the commit does much more than add copper:
- it inserts the found path;
- it may rip up foreign nets anywhere along that path;
- it pulls traces tight (`optChangedArea`, 4 to 12% of CPU [measured]);
- it normalizes traces.

Everything after the search touches the board and has to stay serial.

There is one ordering subtlety. Several places iterate `TreeSet<Item>`, which orders by item id
(`Item.compareTo`, `:106`, descending id): the optimizer's `rippedItems`, and the `new TreeSet<>()`
passed to `autorouteConnection`. Item ids come from a board-wide counter. So the routing result depends on which ids new items received. Any scheme
that reuses a board or replays work must reproduce the exact id sequence of serial execution, or the
output differs (see 4.1 b).

## 4. The optimizer: the cheapest real gains

### 4.1 Copy cost [measured 2026-12-20: small]

**Measurement, added after the analysis.** I built 4.1 a on the branch `perf/optimizer-serialize-once`
and measured it against `master` (`c2b9b02aa`). The setup:
- boards: `Issue508-DAC2020_bm01.dsn` and `Issue367-Charger.dsn`;
- settings: fanout off, `--router.max_threads=8`, `--router.optimizer.max_threads=8`,
  `--router.optimizer.max_passes=10`.

Results:
- **Output:** the session files are byte-identical, and every pass has the same board hash and score.
- **Time:** unchanged. bm01 optimizer passes took 13.10 s against 13.10 s, and 24.99 s against
  25.02 s. The total user CPU was 572 s against 571 s.
- **JFR on `master`** (bm01, about 24,000 samples on the optimizer workers):
  - maze search (`MazeSearchEngine.findConnection`): 85.7%;
  - `deepCopy`: 1.7%, of which writing the board under the lock is 0.2% and reading it back is 1.5%;
  - lock waits longer than 20 ms: one in the whole run.

So the copy is *not* a significant cost on this board, and the lock contention I assumed below does
not happen. The static reasoning that follows is kept for the record. Its conclusion was wrong.



- Candidate tasks are built with `keepBoard = false` (`BatchOptimizer:1358`).
- After every candidate, `WorkerBoardState.finish(false)` sets `workerBoard = null` (`:1414`), so the
  next candidate on that thread calls `baselineBoard.deepCopy()` again (`:1400`).
- So **every candidate does a full deep copy**. The winner is then replayed on one more copy
  (`replayWinner`, `:1294`).
- `RoutingBoardUndoFacade.deepCopy` (`:58`) serializes the board inside `synchronized (board)`. Every
  worker locks the same baseline board, so all serialization in the pool runs one thread at a time.
  Only the deserialization (rebuilding search trees, splitting planes into convex tiles) runs in
  parallel. The `deepCopy` Javadoc (`:52` to `:56`) says the read-back is "most of the work", so the
  serialized write is the smaller part. That bounds what 4.1 a can gain: it removes the lock wait and
  the repeated writes, not the read-back. 4.1 b is the one that removes the read-back.
- The baseline board does not change during a pass (comment at `:967`).

**a. Serialize the baseline once per pass.**
- Write the baseline to a `byte[]` once at the start of `optRoutePass`, together with the area and
  plane lists that `AreaRecordingOutputStream` records.
- Workers deserialize from that array without taking any lock.
- Removes `N - 1` serializations per pass and the lock contention.
- One detail: each copy currently gets a fresh plane fracture memo, from
  `ConductionArea.fractureMemoForCopy` (`:723`) through `FractureMemo.detach`, which builds a new memo
  object. Each copy then `attach`es the memo to its own board (`adoptFractureMemo`, `:736`).
  `FractureMemo.attach` (`FastPlaneConnectivityGrid:471`) builds a new memo and only reads the
  detached one. The raster word arrays it hands over are shared by reference already today. So N
  copies can share one detached memo, provided those word arrays are never written after `attach`.
  That is worth one assertion in a test.
- With that detail handled, the output is identical: every copy deserializes the same bytes it does
  today. Low risk.

**b. Reuse a worker board across candidates.**
- The comment in `finish` explains why it currently does not: undo "leaves incremented item ids and
  failure history". Because of the id ordering in section 3, a reused board would hand out different
  ids than a fresh copy. The result of a candidate would then depend on which candidates that thread
  ran before, which is a thread-count dependence.
- To make reuse safe, the snapshot must restore the id counter and the failure and rip-up history as
  well. `UndoableObjects` would have to cover them, or they would be copied into the snapshot.
- **That is not enough.** Undo removes and re-inserts items in the search trees
  (`applyUndoRedoSideEffects`, `RoutingBoardUndoFacade:186` onwards). The tree then has the same
  items but a different shape than a tree freshly rebuilt by deserialization. The #933 measurement
  (2.3) shows that tree shape alone changes the result. So reuse is identical only if the trees are
  also restored to their pre-candidate shape. Two ways:
  - snapshot the tree structure;
  - compare per-candidate results of reuse against a fresh copy on the corpus, and accept the
    difference as a routing change (corpus measurement required).
- If it works, each worker needs one copy per pass instead of one per candidate.
- Effort: moderate to large. A good test: per-candidate results must be identical at 1 and 8 threads,
  and identical to the fresh-copy path.

### 4.2 One winner per pass [static]

- `optRoutePass` keeps the single best improving candidate (`:1040`) and applies it at the end of the
  pass (`:1088`).
- The parallel work therefore buys *a better choice*, not more improvements per pass.
- A deterministic extension:
  - take the improving candidates in candidate order;
  - apply the first one;
  - re-validate each later one against the change journal, using the region the candidate read and
    wrote, and apply it if no earlier commit touched that region;
  - otherwise discard it, or re-run it serially.
- This multiplies the improvements per pass. It changes routing results (other winners, other
  order), so AGENTS.md requires a corpus measurement before and after. It ranks behind 4.1 because
  4.1 changes no output.

## 5. Immutability, class by class

### 5.1 Already immutable value types [static]

`IntPoint` (final `x`, `y`), `IntBox`, `IntDirection`, `FloatPoint` and `Line` (final `a`, `b`; lazy
`dir` only). These can be shared between threads as they are.

### 5.2 Immutable values with lazy caches [static]

| Class | Cache fields | Safety when shared |
|---|---|---|
| `IntOctagon` | `precalculatedToSimplex` (`:56`, `:629`) | Benign race: one reference assigned once to an object with final fields. Worst case it is computed twice. |
| `Simplex` | `precalculatedCorners`, `precalculatedFloatCorners`, bounding box and octagon (`:22` to `:26`) | Mostly benign: the array is allocated, then filled per element with a null check (`:150`). Each element has final fields. |
| `Polyline` | `precalculatedCorners`, `precalculatedFloatCorners`, `precalculatedBoundingBox` (`:24` to `:26`) | Same as `Simplex`: per-element fill with a null check (`:245` to `:251`). |
| `PolygonShape` | bounding box and octagon, `precalculatedConvexPieces`, convex pieces box, border box (`:27` to `:32`) | **Unsafe.** `splitToConvex` (`:649` to `:654`) assigns the array to the field and fills it afterwards. A second thread can see the array while some elements are still null, and returns it. |

Is it a live bug today? Not quite.
- During deserialization, `AreaRestoringInputStream.resolveObject` (`RoutingBoardUndoFacade:174`)
  calls `PolygonShape.reuseConvexPiecesOf(original)` (`PolygonShape:623`). It also calls the
  `PolylineArea` equivalent.
- That method reads `original.precalculatedConvexPieces` and stores the same array in the copy.
- The deserialization runs on the optimizer worker threads, outside the board lock. So the
  **original baseline `PolygonShape` objects are read, without synchronization, by several threads
  at once**. And the `TileShape` pieces, with their `IntOctagon` and `Simplex` caches, are shared
  between the baseline and every copy.
- This is safe today only because of how the work is ordered:
  - the main thread finishes writing the baseline's caches before it submits the tasks, and
    submission to the executor is a happens-before edge;
  - the baseline is not changed during the pass;
  - the piece-level cache races are benign.
- A copy that calls `splitToConvex` itself writes only its own field.

So the unsafe publication is latent. It becomes live as soon as any board structure is shared, which
is exactly what every option in section 6 needs.

Fix:
- compute into a local array, then assign it (single-check idiom with full construction);
- optionally make the cache fields `volatile`;
- or compute eagerly in the constructor where that is cheap (bounding boxes).

It costs nothing measurable and is a precondition for the other options.

### 5.3 The mutable entity graph [static]

`Item` contains:
- a `board` back-reference;
- `searchTreesInfo` (tree leaves);
- `autorouteInfo`;
- a mutable `fixedState`;
- `public int[] netNumbers` and `public double smallestClearance`.

`BasicBoard` exposes the public mutable fields `boundingBox` and `preExistingClearanceViolationsCount`,
and holds the change journal and the caches. `ShapeSearchTree` keeps leaf back-pointers inside the
items.

Making `Item` immutable would be a rewrite of the board layer, and I do not recommend it. What
parallel search needs is narrower. In order, with what each step buys:

1. **Per-search state out of the items.** Replace `Item.autorouteInfo` with a map owned by the
   `AutorouteEngine`, for example an id-indexed array.
   - Buys: two engines can search the same board without colliding on items.
   - Output: identical.
   - Effort: moderate; 16 call sites in 9 files, mostly `autoroute/expansion` and `MazeSearchEngine`.
2. **Rooms in a per-search overlay, not in the shared tree.** The engine's tree query becomes
   "board tree plus my rooms".
   - Buys: the board tree is read-only during a search.
   - Output: identical only if the combined query visits the obstacles in the same order as today.
     The #933 rebuilt-tree result (2.3) shows that tree shape alone changes routes. Today the rooms
     are inserted into the same tree as the items, so they also change its shape for later queries.
     An overlay that answers "board tree, then my rooms" is a different traversal order. Proving it
     equal, or accepting it as a routing change with corpus measurement, is the main risk of this
     step.
   - Conflicts with the retained autoroute database. That work keeps the rooms in the board tree
     across connections. With an overlay, the retained rooms would have to belong to the overlay, or
     retain-DB would have to stay single-threaded. The two efforts need to agree on where search
     state lives before either is merged.
3. **Read-only queries really read only.** Make `normalContactCache` and the lazy tree creation safe
   for concurrent readers: precompute them, or use per-thread caches. Make the side effect in
   `changedSince` explicit.
   - Buys: several searches can safely read one frozen board revision.
4. **Cheap frozen revisions.** Either:
   - a copy-on-write or persistent search tree, so a snapshot is O(1) and writes allocate new paths; or
   - a read/write phase protocol: searches run while no commit runs, and commits wait for the
     searches.

   Buys: speculative search without the deep copy that sank the #933 attempt.

Steps 1 and 3 give the same output and are useful on their own: they make the search easier to test.
Step 2 is identical only with an exact traversal order (see above). Step 4 is the large one.

## 6. Options for the autorouter, by granularity

The rules from AGENTS.md that every option has to meet:
- **Thread-count independence:** the same output at 1 thread and at N threads, not only from run to
  run. Anything keyed on `max_threads` or the core count is out.
- **No decisions that depend on time.** See section 7.
- **An order change is a routing change:** it needs before-and-after corpus measurement and gives no
  guaranteed gain.

### 6.1 Inside one search: not recommended [static]

- The A* expansion is a priority queue: each step depends on the one before.
- The parallelizable pieces are small: neighbour queries in `completeExpansionRoom`, drill-page
  computation per layer. They take micro- to milliseconds, so the cost of handing them to a pool
  would eat the gain.
- Allocation is already about 730 MB/s on one thread [measured]. Splitting a search adds allocation
  without adding much work per piece.

### 6.2 Speculative search of the next K items, committed in order, validated by region [measured 2026-12-20: not viable]

**Measured result (2026-12-20).**

Setup:
- Instrumented build of `c2b9b02aa`, worktree `../freerouting-hitrate`, branch
  `exp/speculative-hit-rate`, not committed. The recorder is
  `datastructures/SpeculationRecorder`, switched on with `-Dfreerouting.exp.hitrate=<file>`.
- It records the reads of each maze search:
  - every tree query box (`collectOverlapsUnlocked` and the three `completeShape` walks);
  - every room the search completed, as its exact shape.
- It records every leaf of an `Item` that is inserted into or removed from any search tree between
  two searches, as its exact bounding octagon. That covers rip-ups, inserts, pull-tight and tail
  removal.
- A search survives a window of K if none of the K preceding write sets touches its reads, on the
  same tree and layer.
- Autorouter only: 1 thread, no fanout, no optimizer, at most 6 passes.
- The session files are byte-identical to `master` with the same settings on bm01, esp32c3 and
  Sofle.
- `TimeLimit` fired 0 times on every board. With fanout off, only the per-connection limit was in
  play.

Survival in %, using the completed rooms as the read set, with the net check in brackets:

| Board | Searches | K = 1 | K = 2 | K = 4 | K = 8 |
|---|---|---|---|---|---|
| DAC2020 bm01 | 376 | 14.4 (13.6) | 8.8 (8.2) | 5.3 (5.1) | 4.3 (3.7) |
| esp32c3 | 105 | 17.1 (16.2) | 10.5 (10.5) | 7.6 (7.6) | 5.7 (5.7) |
| KeebMaker Sofle Choc | 523 | 33.3 (32.9) | 23.7 (23.3) | 18.5 (18.2) | 15.7 (15.1) |
| IMSAI CP-A Rev 5 | 1655 | 20.6 (18.5) | 11.8 (10.3) | 6.5 (5.6) | 4.2 (3.6) |
| CNH Functional Tester (772 nets), 2 passes | 175 | 40.6 (39.4) | 22.9 (20.6) | 12.6 (10.3) | 6.9 (5.7) |
| contribution board (411 nets), 2 passes | 1740 | 1.5 (1.4) | 0.5 (0.5) | 0.3 (0.3) | 0.3 (0.2) |
| FHT-VGA (242 nets), 2 passes | 1138 | 22.6 (21.5) | 11.5 (10.0) | 5.9 (4.2) | 2.4 (1.8) |
| smoothieboard (287 nets), 2 passes | 916 | 40.9 (32.3) | 29.9 (23.7) | 23.7 (19.1) | 19.1 (15.6) |
| CM5 MINIMA (220 nets), 2 passes | 274 | 32.5 (27.0) | 24.5 (20.8) | 20.1 (16.8) | 15.0 (11.7) |

Notes:
- The large unrouted fixtures were run with at most 2 passes.
- tomu-fpga, coldfire, both Z80 boards and CombineStackOverflow are already routed and ran no
  search. Natural Tone Preamp ran only 15 searches, too few to count.
- The large boards of the #933 plan (Aleste, perfplusplus, si31-3) are not in `fixtures/`.
- Each item ran exactly one search, so retries do not explain the low rate.
- With the query boxes as the read set, survival is below 3% everywhere except esp32c3 (6.7% at
  K = 1). Every search queries the whole board box at least once: `completeShape` starts from the
  board box when a room has no shape yet.
- Biases run both ways:
  - The read set is optimistic. The completed rooms leave out the obstacles that bound them, and the
    tree-shape effect is ignored.
  - The write set is pessimistic. A trace that is split, merged or normalized is recorded as removed
    and re-inserted along its unchanged length.
  - The margin below the threshold is wide, so neither bias changes the verdict.
- So section 6.2's stop rule (upper bound below 50% at K = 4) fires on every board, by a wide
  margin.
- Speedup ceiling: with an 80% search share and hit rate h, the ceiling is
  1 / (0.2 + 0.8 x (1 - h)). Even at K = 1, h is 1.5 to 41%, which gives about 1.0x to 1.5x before
  any overhead. A window of K is worse, because it has the mean rate over distances 1 to K.

Why: the maze search's free-space rooms are maximal, so a search covers a large part of each layer.
IMSAI completes a median of 1944 rooms per search, and FHT-VGA 1081. Almost any commit lands in one of the next
search's rooms. So validating each search by the region it read, which output identical to the
serial run needs, does not pay with this search. Scheme 8 is not viable in that form, and step 7
loses its main purpose. A check limited to a corridor would be a different scheme: it changes
routing, and would need a corpus measurement like any routing change.

**Original static analysis:**

How it would work:
1. While item `i` commits, searches for items `i+1 .. i+K` run against the frozen revision `r`.
2. Each search records its **read region**: for each layer, the union of every tree query shape it
   used. That is larger than the completed rooms. `completeShape` queries the whole bounding octagon
   of the *incomplete* room (`ShapeSearchTree45Degree:249` to `:257`), and that can reach the board's
   bounding box. The drill-page queries count too.
3. At commit time, item `j` checks `changedSince(r, layer, readBox)` for each layer in its region
   (`BasicBoard:309`). The journal is already conservative:
   - `true` if more than 1024 revisions have passed (`CHANGE_JOURNAL_SIZE`);
   - `true` if a slot was overwritten;
   - `true` if journaling has only just been switched on.
4. If nothing in the region changed, item `j` commits the speculative path. Otherwise it searches
   again serially.

Determinism:
- `changedSince` validates geometry, not tree shape. A commit outside the region still inserts into
  the same tree and can rebalance nodes that the search walks. The #933 rebuilt-tree result (2.3)
  shows that a different tree shape alone can give a different route. So "region unchanged" implies
  "same path as serial" only if one of these holds:
  - the search is made independent of tree shape, for example by sorting the obstacles of each
    query by a stable key, which is itself a routing change that needs a corpus measurement; or
  - the frozen revision is validated by tree identity, not by region, which brings back the
    whole-board validation that failed in #933.
- In addition, the search must be a pure function of the board inside its read region plus the
  settings and the per-item history (rip-up costs, `RipupMemory`, failure log).
- That has to be checked, not assumed. Two examples of reads outside the region:
  - an incomplete count from the ledger;
  - a board-wide cache.
- Any such read must go into the validation as well.

Amdahl:
- Search is about 80% of the per-item time, and the commit stays serial.
- With all speculations valid: 1 / (0.2 + 0.8 / N), so about 2.5x at N = 4 and 3.3x at N = 8.
- In practice the speedup is that bound scaled by the validation hit rate, and the hit rate drops in
  later rip-up passes.
- Allocation bandwidth (730 MB/s per thread) and young-GC work also grow with N.

What would decide it, cheaply:
- Instrument the serial pass to log each connection's per-layer read box and each commit's write box.
- Offline, compute the share of searches that would have survived a window of K = 1, 2, 4, 8.
- Use large boards (Aleste, perfplusplus, si31-3), where regions are far apart, and esp as a small
  dense counter-case.
- The box-overlap rate is an **upper bound**, because it ignores tree shape. To get the real rate,
  also run the speculative search on a copy and compare its path with the serial path for a sample
  of connections that "survived". The share of identical paths is the real hit rate.
- If the upper bound at K = 4 is already below about 50%, stop here. If the bound is good but the
  identical-path share is poor, the work goes into making the search independent of tree shape
  first.

Prerequisites: steps 1 to 4 of 5.3, and section 7.

Effort: large. Risk: high, because of the tree-shape dependence. Output identity can be tested at 1 against N threads on the whole
fixture set.

### 6.3 Spatial partitioning: not recommended [prior art]

Measured in #933: faster, but 17 unrouted against 4, because rip-up and trace split do not survive
binning. 6.2 keeps the serial semantics and gets the same locality benefit when it exists.

### 6.4 Portfolio of pass variants [static]

How it would work:
- Run K variants of the next pass (different item orders or rip-up costs) on K board copies.
- Wait for all K, take the best by score, and break ties by variant index.

Determinism:
- K must be a setting, never `max_threads`.
- With 1 thread the K variants run one after another, with the same output.
- This is what clone-and-shuffle lacked: K was the thread count, and it used a 1000 ms join.

What it buys:
- No speedup for a fixed pass. It turns cores into quality, or into fewer passes.
- My esp profile shows the passes after the best result spend 20 to 30% of CPU without improving
  [measured, `performance.md` 4.7]. A portfolio could make those passes productive.
- It changes routing results, so it needs corpus measurement.

Cost:
- K times the board memory, plus copies. Cheaper with 4.1 a.

### 6.5 Fanout [static]

Same structure as 6.2. Components are natural units, and their halos give the read region. Section 7
applies even more here, because fanout is the stage with the 10 s and 1 s per-pin clocks.

## 7. Prerequisite: no wall-clock limits inside a search [static]

`AutorouteEngine.isStopRequested` (`:356` to `:362`) returns `true` when its `TimeLimit` is exceeded
(`TimeLimit.java:18` compares `new Date()` against the start time). The search then gives up on that
connection. The limits:

| Caller | Limit |
|---|---|
| `AutorouteConnectionRouter:194` | 100 s x 2^(ripupPass - 1) per connection |
| `BatchFanout:441` | `max_milliseconds_per_pin` (default 10 000) x (pass + 1) per pin |
| `DirectPinRouting:169` | `max_milliseconds_per_pin` (default 1 000) per pin |

These limits change how the work is done, not only when it stops: a pin that times out fails, and a
later pin then routes around a different board. That already contradicts the "Time-Budget Agnostic"
rule in AGENTS.md, and the outcome already depends on machine load. With more threads busy, or 8
benchmark jobs side by side, the 1 s limit is more likely to fire at a different point.

Fix:
- Replace the wall-clock limits with deterministic work budgets, for example a maximum number of room
  expansions per search, scaled per pass the same way as now.
- Keep wall-clock checks only for the job and stage stop, which may only stop work.

First measure how often the limits fire on the corpus (one counter), so you know whether the budget
change alters any result today.

## 8. Experiments that would settle the [static] claims

| Claim | Experiment | Expected signal |
|---|---|---|
| 4.1: copy and lock dominate the optimizer pool | JFR with the optimizer on, `router.optimizer.max_threads` 1 against 8, on a board that gets several optimizer passes (bm01; si31-3 for a large one). Read the `deepCopy` share and the time blocked on the `RoutingBoard` monitor. | `deepCopy` above 20% of worker CPU and visible lock wait at 8 threads would confirm it. |
| 4.1 a | Same run after the change: compare optimizer pass time; compare the SES files at 1 and 8 threads. | Same SES file, shorter passes. |
| 6.2: hit rate | The instrumentation-only run described in 6.2. | Survival share for K = 1 to 8 per board. **Done 2026-12-20: 0.3 to 24% at K = 4 on 9 boards (6.2).** |
| 7: limits fire | Count `TimeLimit.limitExceeded() == true` in the corpus run. | Zero means the budget change has no effect on output today. **2026-12-20: zero on bm01, esp32c3, Sofle and IMSAI (autorouter only, 6 passes). Fanout was off, so only the per-connection limit could fire; the 1 s and 10 s limits of `DirectPinRouting` and fanout were not tested. The corpus is still open.** |
| Thread-count independence today | Route the golden fixtures with optimizer threads 1, 4 and 8 and compare the SES files. | Identical files. Any difference is a bug in the current pool. |

Run these only when no other profiling jobs are running. Keep to the AGENTS.md limit of 8 parallel
jobs, and use the same worker count for the baseline and the candidate.

## 9. Recommendations, in order

| # | Change | Output | Effort | Value |
|---|---|---|---|---|
| 1 | Replace the wall-clock `TimeLimit` inside searches with work budgets (section 7) | Changes only where a limit fires today. Measure that first. | Small | Determinism. A prerequisite for everything else. |
| 2 | ~~Optimizer: serialize the baseline once per pass, deserialize without the lock (4.1 a)~~ | Identical (measured) | Small | **Measured: no gain.** Writing the board is 0.2% of optimizer-worker CPU on bm01, and there is no lock contention (4.1). |
| 3 | Fix the unsafe publication in `PolygonShape.splitToConvex` and make the lazy geometry caches build fully before they assign (5.2) | Identical | Small | Removes a latent race. A prerequisite for sharing. **Open as upstream PR #1346.** |
| 4 | Parallelize the pass-boundary bookkeeping: `BoardStatistics`, `getAllClearanceViolations`, `getHash` (details below). Do this only after 3 and 5.3 step 3: these reads fill the lazy caches named in sections 3 and 5.2 (`normalContactCache`, `getUncompensatedTree`, the polygon caches). | Identical | Small to medium | About 3% on esp. On perfplusplus, `board_statistics_ms` (474 ms) exceeded the maze time of the profiled slice [prior art]. |
| 5 | Optimizer: reuse the worker board with exact restore of ids, history and search-tree shape (4.1 b) | Identical only if the tree shape is restored too; otherwise a routing change | Medium to large | One copy per worker per pass instead of one per candidate. **Measured upper bound: about 1.5%** of optimizer-worker CPU on bm01 (4.1), so it is not worth the risk. |
| 6 | ~~Run the hit-rate experiment for speculative search (6.2)~~ | None | Small | **Done: 0.3 to 24% survive at K = 4 on 9 boards, far below the 50% threshold.** |
| 7 | Move the search state off the items and the shared tree (5.3, steps 1 to 3), in agreement with the retained-DB work | Steps 1 and 3 identical; step 2 only with an exact traversal order | Medium | Cleaner search only. Without 8 it buys no speed. |
| 8 | ~~Speculative search with ordered commit and region validation (6.2)~~ | | Large | **Measured: not viable with identical output.** Even at K = 1 the hit rate caps the speedup at about 1.0x to 1.5x before overhead (6.2). |
| 9 | Several optimizer winners per pass (4.2), or a pass portfolio (6.4) | Changes routing; needs a corpus measurement | Medium | Quality, or fewer passes. Not raw speed. |

Details for step 4:
- These are pure reads over all items and parallel by nature.
- Compute per item in parallel, then reduce sequentially in item-id order.
- Floating-point sums, such as the weighted length, must keep exactly the current accumulation
  order. The #933 plan notes that a different order changes optimizer decisions.

Single-threaded follow-up (2026-12-20/21): the maze search itself is the remaining lever.
- Layer masks in the shape search tree cut 11 to 14% of CPU on esp with identical output (upstream
  PR #1354).
- Caching forced-pad checks within a search or drill-page geometry across searches would save at most
  1 to 3%; both dropped.
- Larger gains need cheaper free-space rooms or a search tree per layer. Both change routing results.

See `review/performance.md` sections 9 and 10. Of the threading options, only 4 remains worth doing,
after #1346.

Not recommended:
- parallelism inside one search (6.1);
- spatial bins (6.3);
- any variant count or partition count derived from `max_threads`;
- converting `Item` or the board into immutable types wholesale.
