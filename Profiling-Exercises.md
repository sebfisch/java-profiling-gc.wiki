# Exercise Block 1 — Convict All Four Defects

The statement service ships with four planted performance defects, D1–D4.
Each is the textbook case for one JProfiler view group, and each task below
convicts one of them. The tasks are graded: do them in order, you can skip the last
task. Record your numbers in `worksheet.md` — the discussion
hour compares worksheets, and T2.3 in the second part reuses your T1.2 numbers.

Ground rules that make this realistic:

- Start from the `seeded` tag. Run `mvn test` first; everything is green and
  must *stay* green through every fix — the tests pin behaviour, the profiler
  pins cost. Re-run them after each change.
- Write your finding down (the guilty frame, the retained class, the monitor)
  **before** opening the source. The profiler convicts; the source only
  confirms. Avoid browsing code for something that "looks slow".
- Fixes are yours to design. Sketches are on the [[Solutions]] page — resist
  it for the hour. If you fall behind, the tags `fixed-d1` … `fixed-d3` let
  you jump to any intermediate step.

Each task also carries a ***without JProfiler*** note: the same conviction
with free tooling only.

### Task 1.1 — the hotspot

Batch mode is dramatically too slow — on the author's machine, forty times:

```console
me@java-dev:~/java-profiling-gc$ java -cp target/classes sebfisch.statements.BatchMain
...
throughput 8983 tx/s
```

Profile it with **CPU sampling** first (the run lasts a couple of minutes —
plenty). Find the hot spot and ask whether the frame it names could plausibly
cost that much. If not, distrust the instrument before the code: profile again
with **instrumentation**, filtered narrowly to `sebfisch.*` (expect a much
slower run), and compare the two views. Write down the guilty stack frame,
then — and only then — open the source and fix it. The tests must stay green;
note that the run prints a checksum, which must not change either. Record
before/after throughput in the worksheet.

Question worth answering in one sentence: *why* is this quadratic, and what
input property does your fix rely on?

> *Without JProfiler:* record with JFR and open the recording in JMC
> (`java -XX:StartFlightRecording=duration=60s,filename=batch.jfr …`, then the
> Method Profiling page). Do *not* trust the stone-age way of a few
> `jcmd <pid> Thread.print` dumps here: they are taken at safepoints and show
> the same frame every time — the wrong one. Try it anyway and compare with
> JFR; the [[Solutions]] page explains the disagreement.

### Task 1.2 — the churn

On the code with D1 fixed (yours, or `git checkout fixed-d1`), batch mode is
fast but wasteful. Enable **allocation recording** and Garbage Collection statistics
in a batch run and read the
**Allocation Hot Spots**, filtering only methods in the package `sebfisch.*`: 
one call site dominates the allocated bytes. Fix
*only the worst one* (as long as it stays a hotspot) — 
resist the urge to golf every allocation — and compare
the GC telemetry (collections during the run, GC time) before and after.
**Keep the numbers: T2.3 reuses them.**

Note what did *not* change much: the live heap. Churn is waste, not a leak —
the two look completely different in the telemetry, and this pair of runs is
your reference for the difference.

> *Without JProfiler:* JFR again — allocation events are on by default with
> `profile` settings (`-XX:StartFlightRecording=settings=profile,…`), and
> JMC's Memory page ranks allocation sites. The GC count comparison needs no
> tool at all: run with `-Xlog:gc` and count the lines.

### Task 1.3 — the leak

Serve mode leaks. Run it with a bounded heap so the fact is unmissable:

```console
me@java-dev:~/java-profiling-gc$ run/serve-leak.sh
```

Watch the progress lines (or JProfiler's memory telemetry): heap in use climbs
monotonically and the run eventually dies with an `OutOfMemoryError` — after
a minute or two, so start convicting right away. Convict the leak with the
**Heap Walker**: invoke **Mark Heap**, wait ten seconds, take a heap snapshot,
and click **Use new** to keep only the objects allocated since the mark.
Among them, find the types that accumulate. JDK types like `byte[]` and
`String` top the list but say nothing; pick the first *application* class.
Its **merged dominating references** lead to one collection; **Show Paths To
GC Root** on any single instance names the reference chain that keeps it
alive. Write down the GC root, then fix the leak with a bound (any reasonable
eviction policy passes the tests). Verify under the same script that
heap-after-GC — the valleys of the memory telemetry's zigzag, or the garbage
collector probe's *Used Heap* telemetry — stays flat. Give it a few minutes:
the fixed run also climbs at first, and only the level after the first big
drop counts. Why the drop comes so late is a question worth taking to the
second part.

> *Without JProfiler:* two heap dumps with
> `jcmd <pid> GC.heap_dump /tmp/before.hprof` (and `after.hprof`), opened in
> [Eclipse MAT](https://eclipse.dev/mat/): the Dominator Tree and *Path to GC
> Roots → exclude weak references* give the identical conviction.

### Task 1.4 — the contention

With the leak fixed, serve mode can run hard. Run it unpaced with a growing
worker count:

```console
me@java-dev:~/java-profiling-gc$ run/serve-contention.sh 4
me@java-dev:~/java-profiling-gc$ run/serve-contention.sh 16
me@java-dev:~/java-profiling-gc$ run/serve-contention.sh 32
```

Record queries/second for each. Throughput stops scaling far below your core
count. Show *why* in the **Thread History** (the workers turn red), then name
the guilty object in **Monitor Usage** or the **Locking Graphs** (monitor
data is a recording — start it, or the views stay empty). Fix it — narrow
the lock, or restructure so the expensive part happens outside it — and show
that the same runs get faster and that the workers stay green up to about
your physical core count. Then raise the worker count beyond it and look
again: which monitor do the workers block on *now*? Worksheet: the queries/s
table, before and after the fix.

> *Without JProfiler:* JFR's `jdk.JavaMonitorEnter` events (JMC's Lock
> Instances page) rank contended monitors; even three thread dumps in a row
> (`jcmd <pid> Thread.print`) show most workers `BLOCKED` on the same object.

---

When the hour is over, bring your worksheet to the [[Profiling Discussion]].
Sketched fixes with expected shapes are on the [[Solutions]] page.
