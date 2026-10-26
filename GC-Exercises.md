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
constant few-tens-of-µs floor to p50, identical across collectors). Pause
count and total GC pause time come from the log, which lists every pause
on a line of its own; `run/gc-pauses.sh` adds them up, per kind of pause
and for all of them:

```console
me@java-dev:~/java-profiling-gc$ run/gc-pauses.sh logs/batch-g1.log
logs/batch-g1.log
   pauses         total         max  heap after  kind
       14    307.349 ms   32.876 ms      153 MB  Pause Young (Normal)
        1     23.727 ms   23.727 ms      307 MB  Pause Young (Concurrent Start)
        1      0.754 ms    0.754 ms      432 MB  Pause Remark
        1      0.073 ms    0.073 ms      490 MB  Pause Cleanup
        1     20.518 ms   20.518 ms      319 MB  Pause Young (Prepare Mixed)
       18    352.421 ms   32.876 ms      209 MB  all pauses
```

The *all pauses* line goes into the worksheet. The kinds differ by
collector; ZGC and Shenandoah list their short phase pauses separately.
*Heap after* is the median heap in use right after the pauses of that kind;
after a young pause that is roughly what survived the collection (Remark and
Cleanup do not collect, so theirs still counts the full eden). ZGC and
Shenandoah do not log heap sizes on their pause lines and show a dash.
When ZGC falls behind, the log also has `Allocation Stall` lines, and a
second table sums them per thread and for all threads: count, total, longest.
A stall stops only the allocating thread, so it is not added to the pauses,
and stalls of different threads overlap: their total can exceed the run time.
(Counting with `grep -c "Pause Young"` instead counts every pause twice:
under `-Xlog:gc*` a pause logs one line when it starts and one, with its
duration, when it ends.)

### In Eclipse instead of a shell

Every step below also works without a command line. `launch/` holds one
Eclipse launch configuration per script, with the same JVM flags, the same
log file, and the program arguments used below. The steps translate as
follows:

- **Switch to a tag** (`git checkout fixed-all`): right-click the project
  › *Team › Switch To › Other… › Tags*, choose the tag, *Check Out*, and
  confirm the detached-HEAD notice. Eclipse recompiles on its own; no
  `mvn compile`.
- **Preflight**: under *Window › Preferences › Java › Installed JREs*, a
  Temurin 25 JDK must be listed, and the *JRE* tab of any configuration
  under *Run › Run Configurations…* must resolve to it. A collector your
  JDK does not ship fails on its first run with `Unrecognized VM option`
  and `Could not create the Java Virtual Machine` in the Console: that is
  your NO-GO line.
- **Run a script** (`run/batch-g1.sh 100 20000`): *Run › Run
  Configurations… › Java Application › batch-g1 › Run*. Results print to
  the Console. Start the next run only after the Console header says
  `<terminated>`.
- **Read a log**: enable *Preferences › General › Workspace › Refresh
  using native hooks or polling*, or press F5 on `logs/` after each run.
  Then right-click a log › *Open With › Text Editor*.
- **Sum the pauses** (`run/gc-pauses.sh logs/batch-g1.log`): select the
  log in the Project Explorer, then run the `gc-pauses` configuration. It
  works on whichever log is selected.
- **Shrink the heap** (T2.2): right-click `serve-g1` in the Run
  Configurations dialog › *Duplicate*, rename the copy (`serve-g1-512m`),
  and on its *Arguments* tab change only the `-Xmx` value in *VM
  arguments*. The rest of that line picks the collector and the log file.
  Delete the whole line and you measure G1 with a heap of a quarter of
  your RAM, which is a different experiment. A duplicate leaves the
  tracked `serve-g1` configuration unchanged, so switching tags in T2.3
  needs no `git stash`. If you edited a shared configuration anyway:
  *Team › Stashes › Stash Changes…* before switching tags.
- **Final heap of an Epsilon run** (T2.4, `grep 'Heap:' … | tail -1`): open
  the log, press Ctrl+End, then press Ctrl+F and search for `Heap:`
  with *Direction: Backward*.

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
me@java-dev:~/java-profiling-gc$ run/serve-g1.sh 8 20 5000 100000
me@java-dev:~/java-profiling-gc$ run/serve-zgc.sh 8 20 5000 100000
me@java-dev:~/java-profiling-gc$ run/serve-shenandoah.sh 8 20 5000 100000
```

Worksheet: p50 / p99 / p99.9 / max per collector. Expected shape: p50
essentially identical (the pacer floor), and the divergence living in the
tail — G1's young pauses appear at p99 in the low milliseconds while both
concurrent collectors hold p99 near the floor. At p99.9 and max expect
*scatter*: single runs disagree there, which is worth discussing rather than
declaring (rerun before you conclude anything from one extreme sample).
The floor itself depends on the platform: the pacer sleeps between queries
and counts a late wake-up as latency, and on Windows outside the container
timed waits round up to about a millisecond — p50 sits near 0.75 ms there
instead of tens of microseconds, and any p99 below that is hidden. Compare
the tails, not the floor.

Then the headroom lesson: edit `-Xmx` in `run/serve-g1.sh` downward — 512m,
256m, 128m, 96m, 64m, 48m — rerunning each time, until G1's tail degrades
visibly. Worksheet: the `-Xmx` where it happened, and at every step the
`run/gc-pauses.sh logs/serve-g1.log` breakdown by kind — in particular the
*heap after* of `Pause Young (Normal)`, which is what survives each
collection. Expect a long plateau and then a cliff. On the plateau p99
barely moves while pause count and total pause time climb: G1 collects
more often, from about 128m on it marks the old generation continuously
(Remark, Cleanup and mixed pauses join the list), but each pause stays as
short as before. Then p99 jumps several-fold within a single step, once the
heap is only a small multiple — under about twice — of what survives each
collection; the breakdown names the cause, `Pause Full (G1 Compaction
Pause)` appears: G1 runs out of room to copy survivors into and compacts
the whole heap, stop-the-world. Pause behaviour is a function of
*headroom*, not just of collector.

### Task 2.3 — the allocation-rate lesson

The first part's churn defect returns, one git tag away — everything fixed
*except* D2:

```console
me@java-dev:~/java-profiling-gc$ git stash && git checkout allocation-storm
me@java-dev:~/java-profiling-gc$ mvn -q compile
me@java-dev:~/java-profiling-gc$ run/serve-g1.sh 8 20 5000 100000   # same flags as T2.2
me@java-dev:~/java-profiling-gc$ run/batch-g1.sh 100 20000          # and the batch, same collector
```

Same collector, same settings, same delivered load: `-Xmx1g`, as in T2.2's
shoot-out (the `git stash` above undoes your headroom edits). Worksheet: the
G1 serve percentiles and pause count next to T2.2's, and the batch tx/s next
to T2.1's. Expected shape: the storm collects about one and a half times as
often, the serve p99 roughly doubles, and batch throughput drops by roughly
a third — while p50 does not move. Then compare the *storm-under-G1* row
with the *fixed-under-ZGC* row from T2.2 and write the conclusion in your own
words in the worksheet. The intended one: **the churn fix helps under every collector
and costs nothing at runtime; a collector switch buys one corner of the
triangle and bills you for another. Fix the code first, then choose the
collector.** (Also notice what the storm did *not* do: G1's pauses got more
frequent, not longer — divide total pause time by pause count for both runs.
Pause length follows survivors, and churn dies young. Measured beats
folklore, including this course's.)

If time permits, rerun both serves at the smallest `-Xmx` from your T2.2
headroom probe where the fixed code's tail was still on the plateau. The
storm has less headroom to spare and reaches the cliff first: there the
fixed code's tail holds while the storm's p99.9 jumps several-fold.

Return to the fixed code afterwards: `git checkout fixed-all`.

### Task 2.4 — Epsilon as an instrument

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
