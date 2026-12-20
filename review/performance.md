# Freerouting performance review: the esp/ledstrip2 scenario

Date: 2026-12-19. Scope: CPU and memory of the autorouter on the board that the `../esp` session routes
(ledstrip2, a 4-layer board of 23 x 97.5 mm with 106 parts). The review combines profiles (JFR) with a
source review. I have not changed any code.

Updated 2026-12-20/21: the follow-ups in sections 6 to 9 measure code changes, most of them now open
upstream pull requests. Section 10 lists the status of every recommendation and the next steps.

## 1. Scenario and reproduction

**Input.** `logs/perf-esp/ledstrip2.dsn`, git-ignored. It is a copy of `k2/vc_3/p.dsn` from the esp
session's scratchpad, exported by its `dsn_ses.py export`. Its contents:
- 271 unrouted connections;
- a GND plane on In1.Cu, which makes 126 plane items per pass;
- 262 pre-existing fixed-item clearance violations, which Freerouting cannot fix.

**Command.** This is the esp session's command, unchanged. It still uses the deprecated `-mp` and `-mt`;
the current forms are `--router.autorouter.max_passes=100` and `--router.max_threads=1`.

```
java -Djava.awt.headless=true -jar <jar> --gui.enabled=false --router.fanout.enabled=false \
  --router.optimizer.enabled=false -mp 100 -mt 1 -de ledstrip2.dsn -do r.ses --router.neck_width_um=200
```

**Profiling flags.** `-XX:+UnlockDiagnosticVMOptions -XX:+DebugNonSafepoints
-XX:StartFlightRecording=settings=profile`. Stacks were read with `--stack-depth 96`; 94 of 17,829
samples were truncated.

**Environment.** JDK Temurin 25.0.5.1 on macOS, 12 cores, 16 GB RAM.

**Jars.**
- `freerouting-2.6.0.jar`, revision `aa7d6c0a0`, built 2026-11-25. This is the jar the esp session uses.
- The current `master`, `c2b9b02aa`, which is 328 commits later.

**Where the results are.** All under `logs/perf-esp/`:
- JFR recordings, `fr.log` files and `time -l` output;
- the analysis scripts `incl.py` (inclusive CPU), `sub.py` (sub-tree and callers) and `alloc.py`
  (inclusive allocation);
- the run scripts.

**Ground rules for the numbers.**
- The first pair of runs (2.6.0 and master) ran concurrently. The later 2.6.0 runs ran concurrently with
  each other.
- I compare CPU seconds and sample shares, not wall-clock time.
- 2.6.0 is deterministic on this board: all 4 runs ended identically (28 passes, score 961.04,
  9 unrouted).

## 2. Measured results

| Run | Passes | Unrouted at end | Routing CPU | Allocated (cumulative) | Peak heap | GC pause total |
|---|---|---|---|---|---|---|
| 2.6.0, plain | 28 | 9 | 205 s | 151 GB | 429 MB | n/a |
| 2.6.0, JFR | 28 | 9 | 205 s | 151 GB | 636 MB | 1.0 s (488 young pauses) |
| master, JFR | 38 | 12 | 310 s | 228 GB | 630 MB | n/a |

**Memory and GC are not the problem.**
- About 5.4 GB is allocated per pass, at roughly 730 MB/s. These are almost all short-lived geometry
  objects.
- The objects that dominate: `IntPoint` 19%, `IntOctagon` 17%, `Object[]` 10%, `Line` 7%.
- G1 collects them in about 2 ms young pauses, about 1 s in total, under 0.5% of the run.
- Peak heap stays under 650 MB.

The cost is CPU spent in geometry and in the maze search.

**Cost per pass is flat** (2.6.0, from `fr.log`):
- Pass 1 starts with 66 open connections and takes 13.6 s.
- Pass 28 has 9 open and still takes 4.1 s. A late pass costs 4 to 9 s.
- The best score (961.04, 9 unrouted) was first reached at pass 18. Passes 19 to 28 then spent 62 CPU-s,
  30% of the run, without improving it.
- The open count oscillates during those passes (9, 11, 9, 16, 15, 17, 9, 13, 14, 11, 9).
- The built-in profile (`-Dfreerouting.benchmark.profile=true`) shows 1,223 attempted items over
  28 passes: about 44 per pass at about 165 ms each.
- 93 to 95% of the time is in `autorouteItem` (JFR 93.4%; built-in profile 203.2 of 213.0 s). Of that,
  178 s are maze search and 25 s are `optChangedArea` (pull-tight).
- The process uses more CPU than the routing thread: 250 to 262 s user time against 205 s, so about
  1.25 cores per JVM. RSS peaks at 1.2 to 1.27 GB.

**Cost by net** (built-in profile, sum over passes):

| Net | Time | Attempts | Failed |
|---|---|---|---|
| /GND (plane net) | 52.6 s (26%) | 269 | 10 |
| /DAC_OUT | 14.5 s | 40 | 7 |
| /I2C_SCL | 12.0 s | 43 | 1 |
| /BTN_DOWN | 10.9 s | 34 | 5 |

**Master vs 2.6.0 on this board** (one master run only, so this is to be confirmed):
- Master needed 38 passes, against 28 for 2.6.0.
- It ended with 12 unrouted instead of 9 (best score 948.05 against 961.04).
- It allocated 1.5 times as much.
- Its CPU per pass is about the same: 8.2 s against 7.3 s.

So master is slower here because it converges worse, not because its code is slower per pass. This is a
routing-quality regression against the jar the esp session uses, and it is worth a separate
investigation following the parity process in AGENTS.md.

## 3. Where the CPU goes (JFR, inclusive, routing thread)

The two columns are shares of different totals (205 s and 310 s): multiply to compare absolute times.
For example, `isCycle` is about 25 s in 2.6.0 against about 10 s on master. "n/a" means I did not
extract that row for that version, not that it is absent.

| Frame (inclusive) | 2.6.0 | master | Note |
|---|---|---|---|
| `MazeSearchEngine.findConnection` | 74% | 85% | maze search as a whole |
| `AutorouteEngine.completeExpansionRoom` | 35% | 44% | builds free-space rooms on the fly |
| `ShapeSearchTree45Degree.completeShape` | 26% | 33% | |
| `IntOctagon.intersects(IntOctagon)` (leaf) | 18% | 20% | the hottest leaf in both |
| `DrillPage.getDrills` | 20% | 24% | 16% of it is `ExpansionDrill.calculateExpansionRooms` |
| `AutorouteConnectionRouter.retryConnectionNecked` | 67% | 28% | mostly the "start necked" path, see 4.2 |
| `Trace.isCycle` -> `ConductionArea.isCycleRecu` | 12% | 3% | already improved on master |
| `HoleSpacing.firstTooClose` | 10% | 5% | already improved on master |
| `ForcedPadRouter.checkForcedPad` (via `ForcedViaInserter`) | 9% | 9% | |
| `TraceTightener.optChangedArea` | 12% | 4% | |
| `AutorouteEngine.removeIncompleteExpansionRoom` -> `ArrayList.remove` | n/a | 3.9% | O(n) remove, see 4.4 |
| per-pass bookkeeping (`BoardHistory`, `getHash`, `BoardStatistics`, `calculateIncompleteCount`) | n/a | about 3% | |
| logging (`FRLogger`, `getAllNetNames`, `StringBuilder`) | n/a | <0.1% | not a factor here |

**Allocation, master, inclusive:**
- `DrillPage.getDrills` accounts for 28% and `IntOctagon.borderLine` for 22%.
- Of that 22%, `TileShape.isOutside(Point)` accounts for 13.6 points, for `IntOctagon` receivers.

## 4. Findings

Each finding is in one of three tiers:
- **[measured]**: a hotspot that the profile shows directly;
- **[confirmed]**: found in the source review and visible in the profile;
- **[static]**: found in the source review only, and too small to matter in this scenario.

Two warnings apply to every change below:
- Any change that alters search order or tie-breaks can change routing results. It needs the
  before-and-after measurement that AGENTS.md requires (unrouted count, full DRC clearance violations,
  CPU) on this board and on the golden fixtures.
- None of the suggestions depends on time or budget.

### 4.1 [measured] Free-space rooms and drill pages are rebuilt for every connection

`RoutingBoard.initAutoroute` (`board/facade/RoutingBoard.java:913`) creates a new `AutorouteEngine` per
connection. The reason is that `retainAutorouteDatabase` comes only from the system property
`freerouting.benchmark.retain_autoroute_database`, which is off by default (`BatchAutorouter.java:72`).

As a result, every search rebuilds its rooms and drill expansion rooms from scratch:
- `completeExpansionRoom` takes 35 to 44% of CPU;
- `getDrills` -> `calculateExpansionRooms` takes 16%.

These two overlap: 14.5 points of `getDrills` are under `completeExpansionRoom`. So "about half of the
routing CPU" is an upper bound on what reuse could save, not a saving. Not all of it is repeated work:
`DrillPage.getDrills` (`autoroute/drill/DrillPage.java:113-118`) also drops its cache whenever the net
changes, so even a retained engine rebuilds drills per net.

**Experiment: the retain flag on both jars.** I set `-Dfreerouting.benchmark.retain_autoroute_database=true`.
- **2.6.0** wrote 32,533 warnings in about 10 s:
  - `ShapeSearchTree45Degree.complete_shape: startShape of type IntOctagon expected`;
  - `AutorouteEngine.remove_complete_expansion_room: this.completeExpansionRooms is null`.

  Then it ran about 15 minutes at 100% CPU with no more log output and without finishing pass 1; a
  normal pass 1 takes 14 s. I stopped it without a thread dump, so the loop is not identified. Log start:
  `logs/perf-esp/v260_retain_head.log`.
- **Master** makes progress, and later passes are faster (2.5 to 2.9 s against 5 to 10 s). But the
  result is far worse: 154 unrouted after pass 7, against 53 without the flag. In 75 s it wrote
  13.7 million of the same `complete_shape` warnings (1.5 GB) to stdout and to the log file. Thread dumps
  show the routing thread blocked in log4j file writes. Log start:
  `logs/perf-esp/master_retain_head.log`.

So the retain path is incorrect on this board on both versions, not just slow. Its speed-up on master is
not usable. Section 7 has the analysis, a fix and the measurement: fixed, it is not faster.

**Suggestion.** Correct reuse of rooms is the largest potential saving, but a large and risky change:
- Rooms and drill pages must be invalidated by the changed area of each insert or rip-up.
- Determinism must hold, since room ids and door order feed the maze queue.
- Read `AutorouteEngine.initConnection` and `clear`, and the per-net drill cache, before planning reuse
  across nets.

The first step is a regression test that routes one small fixture with the flag on and fails on the
`complete_shape` warning. Also, that warning should be rate-limited: in a pathological case it filled the
log at 20 MB/s.

### 4.2 [measured] The neck-width path is the main router for most connections, not a retry

In 2.6.0, 67% of CPU is under `retryConnectionNecked`, and 95% of those samples come from the
`startNecked` call (`AutorouteConnectionRouter.java:217` on master, `:216` in 2.6.0), not from the
fallback after a failure (`:310`).

The log line "Start necked: 530 connection(s) ... 35 did not route" confirms this. Once a net has needed
the neck, all its later connections route at neck width straight away. The extra cost of the neck
feature itself is therefore small: the fallback at `:310` is about 3% of CPU.

What does cost time:
- Each necked call builds its own `AutorouteControl` and `AutorouteEngine` (see 4.1).
- On success it runs a full `optChangedArea`.

Even with 4.1 fixed, the necked search runs with a different trace half-width but the same clearance
class. A retained database keyed only on `compensatedClearanceClassNo` (`RoutingBoard.java:921`) would
therefore be shared between necked and class-width searches. That is correct only as long as rooms do
not depend on the trace width; check this before sharing.

On master this share drops to 28%, and the log reports 412 start-necked connections instead of 530.
Master therefore seems to route more connections through the class-width search first. Whether that
causes its extra passes (section 2) is a hypothesis that I have not tested.

### 4.3 [measured] Plane-net routing (GND) costs 26% of the time

/GND takes 269 attempts over 28 passes. It is the plane net on In1.Cu, and each pass re-checks its
126 plane items. In 2.6.0 a further 11 to 12% goes to `Trace.isCycle` -> `ConductionArea.isCycleRecu`
-> `ConductionArea.getNormalContacts`. That runs a tree query over the whole plane every time
normalization walks through the plane.

Master has already reduced this to about 3% (`ConnectivityTraversal.isCycleFrom`), about 10 s against
25 s. Backporting that change to the 2.6.x line could save about 7% of CPU on this board. I have not
checked whether it changes routing results.

A possible next step is to cache `getNormalContacts()` of a plane per board modification. This is safe
for determinism, because it returns a sorted `TreeSet`.

### 4.4 [confirmed] `incompleteExpansionRooms` is an `ArrayList` with remove by object

In `AutorouteEngine.removeIncompleteExpansionRoom` (`autoroute/maze/AutorouteEngine.java:431-433`):
- `incompleteExpansionRooms.remove(room)` is a linear scan with `equals`;
- that is O(n) per room completion, so O(n^2) per search;
- it costs 3.9% of CPU on master, 2.9 points of which are `Object.equals`.

The fix is a `LinkedHashSet`. It keeps the iteration order that
`getFirstIncompleteExpansionRoom` relies on, so the search order stays the same and the routing result
should not change. Still measure it.

### 4.5 [confirmed] `TileShape.isOutside(Point)` creates `Line` objects for octagons

`TileShape.isOutside(Point)` (`geometry/planar/TileShape.java:142-153`) calls `borderLine(i)` for each
of the 8 sides, and each call creates a new `Line` with two `IntPoint`s. On master this one call site
accounts for 13.6% of all allocation.

`IntOctagon` already has an integer `sideOfBorderLine(int x, int y, int no)` (`IntOctagon.java:649`) and
an override for `contains(FloatPoint)`, but none for `isOutside(Point)` and `contains(Point)`. An
override for `IntPoint` arguments would remove those allocations and the arithmetic results would be
identical.

The CPU gain is small (about 1%), but it reduces GC work.

Similar but smaller: `nearestBorderPointsApprox` (about 5% of allocation) and `IntOctagon.toSimplex`
(1.8%).

### 4.6 [measured] `ForcedPadRouter.checkForcedPad` from `ForcedViaInserter.checkLayer`

This takes 9% of CPU in both versions. Each via candidate in the maze search runs a forced-pad check,
which is a clearance query per layer. Before optimising it, check whether its result for a given
(via shape, layer, net) can be cached within one search; the board does not change during a search.
This is unexplored; profile it more deeply first.

### 4.7 [measured] Passes after the best result stop improving

Passes 19 to 28 (2.6.0) and 29 to 38 (master) cost 30% and 20% of CPU without a better score.

A restore mechanism already exists (`AutorouteBatchLoop.java:385-420`):
- From pass 8 (`STOP_AT_PASS_MINIMUM`), every 4th pass (`STOP_AT_PASS_MODULO`) restores the best board
  from `BoardHistory` if the current score is lower.
- The master log shows it working: passes 10, 11 and 12 go 46, 115 and 46 unrouted at the identical
  score 800.87, and passes 20 to 22 do the same.
- The restores are logged at debug level, so `fr.log` does not show them.

The stop rule is `stagnation_pass_limit` (default 10, `BatchAutorouter.STAGNATION_PASS_LIMIT`). It can
be set with `--router.autorouter.stagnation_pass_limit=<n>` and is pass-based, which is allowed.

For the esp session this is a trade-off. In 2.6.0 the final result was first reached at pass 18. My estimate is that a limit
of 5 would have stopped around pass 23 with the same result and saved about 20% of CPU. Restores reset
the counter, so only a run can confirm this. But a board that
improves late would lose connections, and the esp notes value completeness over time. I do not
recommend an earlier stop that depends on time.

### 4.8 [confirmed, small] Per-pass bookkeeping repeats whole-board work

In `autoroute/pipeline/AutorouteBatchLoop.java`:
- `getHash()` runs up to 3 times per pass, each time serializing the board and running MD5 over it
  (`:345`, `BoardHistory.add`/`contains`, `BoardHistoryEntry`).
- A `BoardStatistics` with a full DRC is built twice per pass.
- `calculateAllIncompletes()` at `:469-470` runs only to feed `FRLogger.trace` lines.

Together that is about 3% of CPU here. More passes or a larger board make it grow, but per-connection
costs grow too. The fixes:
- hash once per pass and pass the hash and statistics to `BoardHistory`;
- put the per-net breakdown behind `FRLogger.isGranularTraceActive()`.

### 4.9 [static] Small items found in the source review, not visible in this profile

I opened each cited line on master and confirmed the code is there. In this profile each item is below
1%. The net-specific hooks had zero samples: they did not fire on this board, or cost nothing when they
did. They are cheap to fix, but none should be fixed for speed alone:
- **`UndoableObjects.delete`:** `datastructures/UndoableObjects.java:121-134` builds a trace message on
  each deletion (`getAllNetNames`, `toString`) before `FRLogger.trace` checks the level. Guard it.
- **Debug hooks hard-coded to net numbers:**
  - net 94: `BoardItemRepository.java:252` calls `Thread.getStackTrace()` on every trace removal, and
    `AutoroutePassRunner.java:234` copies the net's items and builds strings;
  - net 49: `PolylineTrace` and `PolylineTraceNormalization`;
  - nets 98/99: `DesignRulesChecker.java:806`.

  These fire on any board that has these net numbers, and they look like leftovers from earlier
  investigations. The maintainer should decide whether to keep them.
- **`closesBacktrackCycle`:** `MazeSearchEngine.closesBacktrackCycle` creates an `IdentityHashMap` per
  call (0.9% CPU, 1.2% allocation). A visit stamp would avoid the allocation.
- **`new LinkedList<>(doors)`:** created for each room expansion (`MazeSearchEngine.java:828`). The same
  applies to the `LinkedList`s in `DrillPage.getDrills` and the `planePins.contains` list lookup.
- **Stop check per maze pop:** each maze pop checks `isStopRequested()` through nested `synchronized`
  calls. It costs under 0.1% here.

## 5. Recommendations, in order of value for the esp scenario

1. **For the esp session now, with no code change:**
   - `--router.autorouter.max_passes` does not matter here: the run stops at pass 28 because of the
     stagnation rule. `--router.autorouter.stagnation_pass_limit=5` should save about 20% of CPU on
     this DSN with the same result, by my estimate (not run). It may cost connections on other variants (4.7), so compare a
     few variants with both settings first.
   - For parallel variants (`batch.sh`), plan about 1.25 cores and 1.3 GB RSS per JVM. That allows
     about 8 at once on the 12 cores and 16 GB of the machine, provided nothing else heavy is running.
2. **Find out why master routes this board worse than 2.6.0** (12 against 9 unrouted, 38 against
   28 passes) before the esp session moves to a newer jar. Master's other improvements (4.3) would save
   about 10% CPU but do not make up for the 10 extra passes.
3. **Do not pursue the retained autoroute database as a speed-up** (section 7). Fixed, it is 13% slower
   per connection on this board.
4. **Low-risk local changes:** 4.4 (`LinkedHashSet`), 4.5 (integer `IntOctagon.isOutside`), 4.8
   (hash once, guard the trace-only DRC) and the 4.9 debug hooks. Together they should save about 5 to
   8% of CPU and about 15% of allocation. Measure them before and after on this DSN and the golden
   fixtures, with the same worker count.
5. **Investigate further:** `ForcedViaInserter`/`ForcedPadRouter` caching within one search (4.6), and
   `optChangedArea` after every connection, which is 12% in 2.6.0.

## 6. Follow-up: branch `perf/maze-search-hotspots` (split into upstream PRs #1343, #1344, #1345)

This branch contains three changes from section 4 that should not change any routing result:
- 4.4: `AutorouteEngine.incompleteExpansionRooms` becomes a `LinkedHashSet` (insertion order kept).
- 4.5: `IntOctagon.isOutside(Point)` handles integer points with `borderLineSideSign`, without
  allocating.
- 4.9: `MazeSearchEngine.closesBacktrackCycle` uses Brent's cycle detection instead of an
  `IdentityHashMap`.

It also adds the test `IntOctagonIsOutsideTest`.

Measured against `master` on the esp DSN, with the same command, both jars running at the same time,
twice:

| Pair | master CPU | branch CPU | master allocated | branch allocated |
|---|---|---|---|---|
| 1 | 314.8 s | 311.6 s (-1.0%) | 227.1 GB | 193.9 GB (-14.6%) |
| 2 | 304.0 s | 292.8 s (-3.7%) | 229.3 GB | 195.6 GB (-14.7%) |

- The routing result is unchanged in both pairs: the SES files are byte-identical, and every pass has
  the same score and unrouted count (38 passes, 12 unrouted).
- The CPU gain is small and within the run-to-run noise of these runs; the allocation gain is steady.
- `spotlessCheck` and `checkstyleMain` raise no new warnings.
- These tests pass: `Dac2020Bm01RoutingTest`, `IntOctagonIsOutsideTest`,
  `MazeSearchEngineBacktrackCycleTest`, `RoomCompletionGeometryEquivalenceTest` and
  `PolygonShapeIsOutsideTest`.

The large cost, rebuilding the search database per connection (4.1), is not addressed.

## 7. Follow-up: the retained autoroute database (4.1) in depth

### Why it was broken
The retained database is the system property `freerouting.benchmark.retain_autoroute_database`. It has
never been used for batch routing: in v1.9.0, `BatchAutorouter` hard-codes `retain_autoroute_database =
false` and every `init_autoroute` call passes `false`. Three defects stop it from working:

1. **Unbounded replacement rooms.** `AutorouteEngine.removeCompleteExpansionRoom` replaces an
   invalidated room by a half-plane `Simplex`. `ShapeSearchTree45Degree.completeShape` (the default)
   and `ShapeSearchTree90Degree.completeShape` accept only `IntOctagon` and `IntBox` and return no
   room otherwise. Each invalidation cuts the room graph. This causes the `startShape of type IntOctagon
   expected` flood, and on master 154 instead of 53 unrouted after pass 7.
2. **Rooms leak between engines.** `RoutingBoard.initAutoroute` replaces a retained engine without
   clearing it. This happens on a change of clearance class, or on a plane escape, which always uses a
   non-retained engine. The old rooms stay in the compensated search tree. This causes the
   `completeExpansionRooms is null` warnings.
3. **Undo does not invalidate rooms.** `RoutingBoardUndoFacade.applyUndoRedoSideEffects` restores
   items without invalidating the retained rooms that overlap them. Found by reading the code; no
   symptom was observed and the change was not tested on its own.

### Fix (upstream PR #1351, branch `fix/retained-autoroute-database`, 5 files, +13/-10)
- The replacement room is clipped to the board box.
- The 45 and 90 degree trees complete any bounded start shape through its bounding octagon or box.
  This is exact for border lines at multiples of 45 degrees with integer corners.
- A retained engine is cleared before it is replaced.
- Undo and redo invalidate the rooms around the items they change.

### Results
- **Retain off:** the SES is byte-identical to master on the esp DSN. The `completeShape` changes are
  not gated by the flag; without retain, none of the runs logged the old start-shape warning, so
  the changed branch was not reached there.
- `./gradlew test` passes: 2,609 tests, 4 skipped, 0 failures (run with the #1343 change also in the
  working tree). The 90 degree tree change is not exercised by the esp board, which is 45 degree.
- **Retain on, esp DSN (full run):**
  - The warning flood is gone.
  - The result is deterministic: two runs gave a byte-identical SES.
  - 8 unrouted against 12 with retain off, but 51 passes against 38 and 404 against 310 CPU seconds.
  - Per pass it is not faster: 7.9 s against 8.1 s.
  - One `FoundConnectionLocator45Degree ... nextRoom is null` warning per run appears only with retain
    on. Its cause is not identified, so the retained path is not proven fully correct.
- **Retain on with the room-set change of upstream #1343 added:** the SES is byte-identical to the run
  without it. CPU is 405 against 404 seconds, so that change does not help here.
- **CPU per attempted connection** (built-in profile, full runs): 165 ms with retain on against 146 ms
  with retain off. That is 13% slower per connection.

### Why it does not pay off (instrumented, 10 passes)

| | off | on |
|---|---|---|
| Connections | 957 | 1,051 |
| Engines created | 957 | 204 |
| Net switches | n/a | 626 (60%) |
| Rooms completed per connection | 879 | 664 |
| Rooms invalidated per connection | 0 | 375 |
| Rooms in the database at connection start | 0 | about 1,250 |
| CPU | 103.7 s | 115.1 s |

- 204 retained engines were created for 1,051 connections, so about 19% of the connections start with
  an empty database. No non-retained engine was created, so plane escapes are not the cause. The cause
  of the replacements (a change of clearance class or a cleared engine) is not measured. Note also that
  204 of the 626 net switches are first connections on a new engine.
- Even with a warm database, a search still builds about 612 rooms, only 30% fewer than from scratch.
  The inserted route and the net switch invalidate most of what the next search needs: net-dependent
  rooms and the rooms around every item of the new net.

With this invalidation policy, the saving is about 30% of room building, about 12% of CPU. The
bookkeeping for the retained rooms costs more than that (`initConnection`, room and door removal), as
the 13% higher CPU per connection shows.

Keeping one engine per clearance class would avoid only the cold starts. It would also need autoroute
data per engine on every item, which is a large refactor. A finer invalidation policy (keeping rooms
around the new net's items) would be a different algorithm, not a fix.

### Conclusion
Retaining the database is not a useful speed-up for batch routing. The fix makes the opt-in path correct
and deterministic, nothing more. The 2.6.0 hang was not retested with the fix. There is no regression test: the flag is a
`static final` system property, so a test would need a forked JVM or a new parameter.

The better route quality on this board (8 against 12 unrouted) comes
from a different room decomposition and is not evidence of a systematic gain.

## 8. Follow-up: why master routes the esp board worse than 2.6.0

**Bisect.** I bisected the 93 first-parent merges between 2.6.0 (aa7d6c0a0) and master (c2b9b02aa),
with unrouted counts after 3 passes as the criterion (2.6.0: 66/40/34, master: 76/70/64). Every
build is deterministic. The first bad commit is `fd25d86b0` (PR #1268, "neck a connection only once
the passes stop improving the board"). Its parent `ed809d246` is good.

**Cause.** Since #1268, the necked retry (`--router.neck_width_um`) only starts after 3 passes
without improvement (`NECK_STAGNATION_PASSES`). The PR targets the neck width that a `.kicad_pro`
sets implicitly, where failures are usually congestion. The esp board sets the neck width explicitly
and really needs it: on master the retry only unlocked after pass 18, with 59 connections open.

**Measurement** (full runs, single thread, 6 runs in parallel, so CPU is comparable only within
this table):

| Build | Passes | Final unrouted | CPU |
|---|---|---|---|
| 2.6.0 | 28 | 9 | 242 s |
| master | 38 | 12 | 368 s |
| master, necking unlocked from pass 1 | 60 | 0 | 251 s |

With necking unlocked from the start, master is back at the 2.6.0 numbers after 3 passes
(66/40/31). The default configuration stops with 4 unrouted, and the `continue` fallback then
routes the board completely. So master's other changes are an improvement on this board; #1268 alone
causes the regression. The 262 violations are the same in every run.

**Options.**
1. A setting for the number of stagnant passes before necking (default 3, 0 = from the first pass).
   Small and explicit; the esp run would set it to 0.
2. Neck from the first pass when the neck width is set explicitly rather than derived from a
   `.kicad_pro`. Matches the intent of #1268, but the settings merger does not track where a value
   comes from.
3. Neck from the first pass only for connections that the class width cannot route geometrically
   (pad pitch below class width plus clearance), the case the retry was made for. The most precise
   option, and the largest change.

**Option 1 implemented** (branch `feat/neck-stagnation-passes`, local): `--router.neck_stagnation_passes`
(default 3). esp board: the default is byte-identical to master (12 unrouted); `0` gives 0 unrouted
in 285 instead of 409 user-seconds. ZX81 with its `.kicad_pro`: the default is byte-identical to
master (5 unrouted); `0` gives 10 unrouted, so the default of 3 stays right there.

## 9. Follow-up: the maze search itself (2026-12-20)

**Profile** (master c2b9b02aa, autorouter only, 1 thread, JFR, inclusive):

| Frame | esp (10 passes) | IMSAI (2 passes) | FHT-VGA (2 passes) |
|---|---|---|---|
| `ShapeSearchTree45Degree.completeShape` | 31% | 28% | 50% |
| `MinAreaTree.collectOverlapsUnlocked` | 23% | 16% | 8% |
| `DrillPage.getDrills` | 22% | 13% | 22% |
| `ForcedPadRouter.checkForcedPad` | n/a | 20% | n/a |

**Layer masks: upstream PR #1354.** The tree walks visited the obstacles of every layer and dropped
those on other layers only at the leaf. On esp (4 layers) 75% of the leaves reached by the
`completeShape` walk were on another layer, on bm01 (2 layers) 52%. Each tree node now carries a bit
per layer of its subtree, and the `completeShape` walks and the layer-filtered overlap queries skip
subtrees without the layer. The order of the remaining leaves is unchanged.
- esp, 2 passes: nodes tested -32%, leaves -75%, inner nodes only -10% (layers are interleaved in
  space).
- The SES is byte-identical to master on esp, IMSAI, bm01 and Sofle (fanout and optimizer off), and on
  bm01, bm11, rpi_splitter and Issue649 with the default pipeline.
- A whole-tree check of the masks during routing (578 checks) found no wrong and no stale mask.
- CPU: esp 15 passes, three concurrent pairs, 11 to 14% less; bm11 default pipeline 118.3 to 109.8 s.
- Separately, branch `perf/tree-inline-bounds` (octagon bounds inlined in the tree nodes) gives
  about 3.5%.

**Forced-pad check: not worth caching.** Within one search the board and the drill rooms do not
change, so a repeated check of the same (drill, layer) gives the same result. Repeats are 9.7% of the
checks on bm01 (3 passes), 8.3% on IMSAI (1 pass) and 15.5% on esp (2 passes). A cache would save
about 1 to 3% of CPU; I dropped it.

**Drill pages: not worth caching.** Most of `DrillPage.getDrills` builds the rooms of the drills
(`ExpansionDrill.calculateExpansionRooms`), and those rooms belong to the engine of one connection;
reusing them is the retained database of section 7. Only the drill geometry (obstacle cutouts,
`splitToConvex`, tree query) could be reused:

| | esp (10 passes) | IMSAI (2) | FHT-VGA (1) | bm01 (6) |
|---|---|---|---|---|
| `getDrills`, share of CPU | 21.9% | 13.2% | 21.9% | |
| of it room building | 14.9% | 9.9% | 20.9% | |
| of it geometry | 7.0% | 3.2% | 1.1% | |
| page computations | 59,718 | 148,681 | 35,828 | 15,240 |
| with input identical to an earlier one | 29.4% | 12.3% | 1.1% | 6.9% |

Identical input means the same page, net, flags, tree and obstacle cutouts. A perfect cache would save
about 2% of CPU on esp, 0.4% on IMSAI and nothing on FHT-VGA, before its own cost; I dropped it.

**Result:** with #1354, the result-preserving changes in the maze search are exhausted as far as these
profiles show. Larger gains need changes to the search itself (for example cheaper or lazier rooms),
which change routing results and need a corpus measurement. A separate tree per layer would prune more than the masks, but it
changes the walk order of the 45-degree tree and therefore the routing result.

Data and scripts: `logs/maze-layermask/`.

## 10. Status and next steps (2026-12-21)

**Open upstream pull requests** (all awaiting maintainer review):

| PR | Change | Output | Measured |
|---|---|---|---|
| #1343 | `incompleteExpansionRooms` as an ordered set (4.4) | identical | section 6 |
| #1344 | backtrack cycles without allocation (4.9) | identical | section 6 |
| #1345 | `IntOctagon.isOutside` for integer points (4.5) | identical | section 6 |
| #1346 | publish cached convex pieces only when filled (`review/parallel.md` 5.2) | identical | race fix |
| #1351 | make the retained autoroute database usable (4.1, section 7) | identical with the flag off | fixed, but 13% slower |
| #1352 | `--router.neck_stagnation_passes` (section 8) | identical by default | esp: 12 to 0 unrouted with 0 |
| #1353 | limit warnings repeated in a loop (4.1) | identical | esp: 30,485 to 27 warnings |
| #1354 | layer masks in the shape search tree (section 9) | identical | esp: 11 to 14% less CPU |

#1354 touches the same tree code as #1343 to #1345; whichever is merged later may need a rebase.
The branch `perf/tree-inline-bounds` (octagon bounds inlined in the tree nodes, about 3.5%) is not
yet a pull request; it should stay separate from #1354.

**Status of section 5:**

| # | Recommendation | Status |
|---|---|---|
| 1 | `stagnation_pass_limit=5` for the esp session | Open: still an estimate, not run. |
| 2 | Why master routes esp worse than 2.6.0 | Done: #1268, fixed by the setting of #1352 (section 8). |
| 3 | No retained database as a speed-up | Confirmed; #1351 fixes it for correctness only. |
| 4 | Low-risk local changes | 4.4, 4.5 and 4.9 are #1343 to #1345. 4.8 (hash once per pass, guard the trace-only DRC) and the net-specific debug hooks of 4.9 are open. |
| 5 | Forced-pad caching, `optChangedArea` | Forced-pad cache measured and dropped (section 9). `optChangedArea` is open (4% on master). |

**Measured and dropped** (a perfect implementation would save less than the risk is worth):
- forced-pad check cache within a search: 1 to 3% of CPU (section 9);
- drill-page geometry cache across searches: at most about 2% on esp (section 9);
- speculative parallel search, and sharing the optimizer baseline: `review/parallel.md` 6.2 and 4.1.

**Next steps, in order of value:**
1. Get the open pull requests reviewed and merged, and rebase them where they conflict. More pull
   requests in the same code would only add conflicts.
2. **Cheaper free-space rooms.** Room building is still 30 to 50% of CPU after #1354. Building rooms
   only when the search reaches them, or fewer and larger rooms, is the remaining large lever. It
   changes routing results, so it needs a before-and-after run on the golden fixtures and the PCBench
   corpus (unrouted, full DRC, CPU).
3. **A search tree per layer.** It would also prune the inner nodes that the masks of #1354 cannot
   (they drop only 10% on esp, because layers are interleaved in space). It changes the walk order of
   the 45-degree tree and therefore the routing result: same measurement as step 2.
4. **Per-pass bookkeeping (4.8):** hash the board once per pass and skip the per-net DRC that only
   feeds trace logs; then run the remaining checks on several threads (`review/parallel.md`, option 4,
   after #1346). About 3% on esp, more on large boards; identical output.
5. **For the esp session, no code:** measure `--router.autorouter.stagnation_pass_limit=5` on a few
   board variants (estimated 20% less CPU).
6. `optChangedArea` after every connection: profile it on master before deciding anything.
