# Exercise Block 2 — One Workload, Five Collectors, One Worksheet

This block is step 4 of the decision procedure, rehearsed: the same workload
measured under different collectors, with the numbers going into
`worksheet.md`. Scripts in `run/` pin the flags per collector so the hour is
spent measuring, not typing; each writes a GC log to `logs/`.

Setup, once:

```console
me@java-dev:~/java-profiling-gc$ git checkout fixed-all   # measure the healthy code
me@java-dev:~/java-profiling-gc$ mvn -q compile
me@java-dev:~/java-profiling-gc$ run/preflight.sh
java:        openjdk version "25.0.3" 2026-04-21 LTS
JDK 25:      go
Serial:      go
Parallel:    go
G1:          go
ZGC:         go
Shenandoah:  go
Epsilon:     go
```

Any Temurin 25 update release should print six times *go*; the preflight
exists so that a missing collector surfaces now, as one line, rather than
mid-shoot-out as a flag error. A `NO-GO` on Shenandoah or Epsilon is not fatal
— skip those columns and say so in the worksheet.

Two reading rules for everything below. First, compare *shapes and orderings*,
not absolute values — hardware varies, shapes don't. Second, for latency read
the percentile table the serve mode prints (its `LatencyRecorder` measures
each query from its *scheduled* start, so pauses inflate the whole queue they
delay — the coordinated-omission correction; the pacer itself contributes a
constant few-tens-of-µs floor to p50, identical across collectors). Total GC
pause time comes from the log:

```console
me@java-dev:~/java-profiling-gc$ grep -c "Pause Young" logs/batch-g1.log
me@java-dev:~/java-profiling-gc$ grep "Pause" logs/batch-g1.log | tail -3
```

### Task 2.1 — throughput shoot-out

Batch mode, five collectors, same heap, same input:

```console
me@java-dev:~/java-profiling-gc$ run/batch-serial.sh 100 20000
me@java-dev:~/java-profiling-gc$ run/batch-parallel.sh 100 20000
me@java-dev:~/java-profiling-gc$ run/batch-g1.sh 100 20000
me@java-dev:~/java-profiling-gc$ run/batch-zgc.sh 100 20000
me@java-dev:~/java-profiling-gc$ run/batch-shenandoah.sh 100 20000
```

Worksheet: tx/s, number of pauses, total pause time per collector. Expected
shape: Parallel wins, G1 close behind, the concurrent collectors pay a
double-digit-percent throughput tax, Serial wastes your cores. If your
ordering came out differently — that is not an error, it is the most
interesting thing you will bring to the discussion.

### Task 2.2 — latency shoot-out

Serve mode under the three service-grade collectors, then a headroom probe:

```console
me@java-dev:~/java-profiling-gc$ run/serve-g1.sh 8 60 5000 100000
me@java-dev:~/java-profiling-gc$ run/serve-zgc.sh 8 60 5000 100000
me@java-dev:~/java-profiling-gc$ run/serve-shenandoah.sh 8 60 5000 100000
```

Worksheet: p50 / p99 / p99.9 / max per collector. Expected shape: p50
essentially identical (the pacer floor), and the divergence living in the
tail — G1's young pauses appear at p99 in the low milliseconds while both
concurrent collectors hold p99 near the floor. At p99.9 and max expect
*scatter*: single runs disagree there, which is worth discussing rather than
declaring (rerun before you conclude anything from one extreme sample).

Then the headroom lesson: edit `-Xmx` in `run/serve-g1.sh` downward — 512m,
256m, 128m — rerunning each time, until G1's tail degrades visibly. Worksheet:
the `-Xmx` where it happened. Pause behaviour is a function of *headroom*, not
just of collector.

### Task 2.3 — the allocation-rate lesson

The morning's churn defect returns, one git tag away — everything fixed
*except* D2:

```console
me@java-dev:~/java-profiling-gc$ git stash && git checkout allocation-storm
me@java-dev:~/java-profiling-gc$ mvn -q compile
me@java-dev:~/java-profiling-gc$ run/serve-g1.sh 8 60 5000 100000   # same flags as T2.2
me@java-dev:~/java-profiling-gc$ run/batch-g1.sh 100 20000          # and the batch, same collector
```

Same collector, same settings, same delivered load. Worksheet: the G1 serve
percentiles and pause count next to T2.2's, and the batch tx/s next to
T2.1's. Expected shape: the storm collects roughly twice as often, the serve
tail thickens, and batch throughput drops by roughly a third — while p50
barely moves. Then compare the *storm-under-G1* row with the
*fixed-under-ZGC* row from T2.2 and write the conclusion in your own words in
the worksheet. The intended one: **the churn fix helps under every collector
and costs nothing at runtime; a collector switch buys one corner of the
triangle and bills you for another. Fix the code first, then choose the
collector.** (Also notice what the storm did *not* do: G1's pauses got more
frequent much more than they got longer — pause length follows survivors, and
churn dies young. Measured beats folklore, including this course's.)

Return to the fixed code afterwards: `git checkout fixed-all`.

### Task 2.4 — Epsilon as an instrument *(stretch)*

Count how many bytes the same work allocates, with no collector in the way:

```console
me@java-dev:~/java-profiling-gc$ run/batch-epsilon.sh 20 20000
me@java-dev:~/java-profiling-gc$ grep 'Heap:' logs/batch-epsilon.log | tail -1
```

Epsilon never frees anything, so the final heap usage is everything the run
allocated. Do it on `fixed-all` and once more on `allocation-storm` — same
400k lines both times — and divide: how many times more bytes does the storm
allocate for the same work? (If a run dies with an `OutOfMemoryError`
instead, that is the documented outcome of Epsilon; shrink the input.)

Then ask JProfiler the same question: profile the same two batch runs with
allocation recording on from the start (choose a recording profile with
allocation recording as the *Initial recording profile* in the session
startup dialog), and read the total allocated bytes from the allocation call tree or
Allocation Hot Spots. Two instruments, one ratio — they should roughly agree,
and you should be able to say why the absolute bytes don't (Epsilon counts
*all* allocation, including the JIT's and the harness's; allocation
recording attributes Java-level allocation sites).

---

Bring the worksheet to the [[GC Discussion]]. Expected orderings, sample
numbers from the author's machine, and commentary are on the [[Solutions]]
page.
