---
id: B-18
title: "Pin what the first kaputt run left alive on the lines of the two server fixes"
status: open
priority: P3
size: S
stage: stage-4-shutdown
---

# B-18 — What the first kaputt run left alive on the lines of the two server fixes

`server` now applies sborka's mutation convention: kaputt, with its version pinned by sborka
(youndie/kaputt#5). Nothing is instrumented until `mutationTest` is named.

The first run replayed `5e783f3` and `274da3c` on the JVM target: the shutdown hook and the busy-port
refusal.

```bash
./gradlew --no-configuration-cache :server:mutationTest -Pmutation.since=5e783f3~1 -Pmutation.targets=jvm
```

Result: 13 mutants, 0 killed, 13 survived, 10 never executed, 27 s.

`35f4502` (kore 0.1.6) later rewrote the fixes' lines, so blame gives them to that commit. They are
the same lines.

## The hole: the assembled server is never started by a test

Every survivor is a line that only runs when `mostikMain` builds the real server:
- **The busy-port refusal.** `requireListenable(MostikConfig.PORT, reuseAddress = REUSE_ADDRESS)` can
  be removed, or its flag flipped. The engine's `reuseAddress` can be dropped too.
- **The routes.** `module = { mostikModule(...) }` can go, and so can `installShutdownRefusal`.
- **The shutdown sequence.** The drain, its grace of `deadlines.drain + 5.seconds`, the producer's
  `pool(...)` participant, its `close`, and `PRODUCER_CLOSE_MARGIN`.

The shutdown sequence is what stage 4 measured, and its measurements ran against the real process.
The unit suite mounts the routes on a test application and never reaches this wiring.

keel's B-23 is the same hole in the template mostik came from. There, `installShutdownRefusal` is
killed; here it survives.

- AC: one test starts the wired server against a stub producer, answers a request, drains, and
  closes the producer within its margin. The thirteen mutants die. Alternatively, the item records
  why the stage-4 harness is the gate for this path.
- Anchors: `server/src/commonMain/kotlin/io/github/youndie/mostik/Wiring.kt`,
  `server/src/commonMain/kotlin/io/github/youndie/mostik/MostikMain.kt`.
