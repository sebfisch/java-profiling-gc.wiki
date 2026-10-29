# Choosing a Garbage Collector: Six Collectors, Three Axes, One Procedure

The accompanying code is the statement service from the first part — now as
the measured workload under changing collectors. The run scripts live in
`run/`.

> We already called this process "garbage collection", but I guess I chickened
> out of using it in the paper — or else the editor made me take it out.
>
> — John McCarthy, *History of LISP* (1978), on the storage reclamation scheme
> he invented for LISP in 1959 and described, more politely, in 1960

Sixty-five years later the JDK ships **six** answers to McCarthy's problem.
Not because five of them are mistakes — because the problem has three axes and
no collector wins on all of them. This lecture states the axes, presents each
collector as a deliberate trade-off between them, and then inverts the direction: from
*your requirements* to *a collector*, as a procedure you can run for every new
project. The mechanisms are demonstrated live on small probes; the exercises
then check every claim on the statement service.

## 1. What a GC decision is about

Three axes, and no collector wins all three. Picture them as the corners of a
triangle. A collector built for one corner sits in it and pays on the other
two; one that is strong on two axes sits on the edge between them and pays
with the third; one in the middle pays a little on all three. The corners:

- **Throughput** — the fraction of CPU doing application work rather than
  collection. The batch-mode metric.
- **Latency** — the pause-time *distribution*. Percentiles, never averages:
  a p50 of 5 µs coexists happily with a p99.9 of 50 ms, and your users live in
  the tail. The serve-mode metric.
- **Footprint** — how much heap headroom and native overhead you spend to buy
  the first two. Collectors differ several-fold here, and in containers the
  bill is per-replica.

One concept is central to how many collectors work: the **generational hypothesis** —
most objects die young. A collector that segregates young objects can reclaim
them cheaply and often, touching only survivors; this is why "generational"
keeps appearing in JEP titles, and why *allocation rate* (how fast you create
young objects) and *live set* (what refuses to die) are the two workload
parameters that dominate everything else. The part on profiling taught to measure
both — allocation recording for the rate, Heap Walker for the live set. That
was the handover.

How to read GC behaviour without a profiler: `-Xlog:gc*` (every run script
here writes it to `logs/`). Three things to find in any GC log: how *often*
collections happen, how *long* the pauses are, and whether heap-after-GC is
*flat* (healthy) or *climbing* (a leak — no collector fixes those). JProfiler's
GC telemetry shows the same story as curves.

```console
[2.312s][info][gc] GC(17) Pause Young (Normal) (G1 Evacuation Pause) 87M->23M(1024M) 3.402ms
```

Read: a young collection, 87 MB of mostly-dead young objects reduced to 23 MB
surviving, 1 GB total heap, 3.4 ms stop-the-world.

## 2. The cast, oldest to newest

For each collector: the design in two sentences, its place in the triangle,
when it wins, when it doesn't, and the flag. The batch- and serve-mode
numbers quoted below are what the exercises reproduce, measured on the
author's machine (8 cores, Temurin 25, `-Xmx1g`, fixed
service code, 2M-line batches / paced 40k-queries-per-second serves) — your
numbers in the exercises will differ in values and agree in shape.

### Serial — `-XX:+UseSerialGC`

One thread collects, everything else stops. Smallest footprint and native
overhead of any collector — the **footprint corner**. It pays on both other
axes: pause times grow linearly with live set, and there is no parallelism to
hide behind, so throughput suffers as soon as there is more than one core.
**Wins** in tiny containers (one core, a few
hundred MB) and short-lived CLI tools, where it is often the JVM's own
ergonomic choice anyway. **Loses** on any multi-core box with a real
heap: batch mode, 369k tx/s — the seven idle cores are the point.

### Parallel — `-XX:+UseParallelGC`

Serial's design with all cores collecting; still stop-the-world, and entirely
unapologetic about pause length. Maximum throughput per CPU cycle in the JDK —
the **throughput corner** — and, inheriting Serial's lean bookkeeping, a small
footprint too: Parallel sits on the throughput–footprint edge, close to the
throughput end, and pays with latency alone. **Wins** batch, pipeline, and 
overnight work, where nobody experiences a pause
— batch mode: 569k tx/s, the best number of the day, 8% ahead of G1 and
~45% ahead of the concurrent collectors. **Loses** the day someone
puts a request path on it with a big heap: pauses are as long as they need to
be.

### G1 — `-XX:+UseG1GC` (the default since JDK 9)

Region-based and pause-target-driven: the heap is thousands of small regions,
and G1 collects as many as fit in the pause budget
(`-XX:MaxGCPauseMillis`, default 200 ms), mixing young and old regions as
needed. It is *mostly* concurrent: old-generation marking runs alongside the
application, but evacuation — copying survivors out of the collected regions
— always stops the world, so on a workload whose garbage dies young its pauses
are young evacuations, the same kind of work Parallel does. The balanced **center** of the triangle — good throughput, bounded
pauses, moderate footprint, a little paid on each axis — and still actively improved (JDK 24's
[JEP 475](https://openjdk.org/jeps/475) moved barrier expansion late in the
JIT, a straight throughput gift). Batch mode: 527k tx/s, within 8% of
Parallel; serve mode: p50 in microseconds, p99 a couple of milliseconds —
young pauses are visible in the tail but bounded.

The framing to leave with: **G1 is the null hypothesis.** It is the default
for a reason; you need *evidence* — a measured pause requirement it misses, a
throughput gap that matters — to move off it, in either direction.

### ZGC — `-XX:+UseZGC`

Fully concurrent: marking, relocation, and reference processing run alongside
the application, and stop-the-world moments are sub-millisecond and — the
remarkable property — nearly *independent of heap size*. Generational since
JDK 21 ([JEP 439](https://openjdk.org/jeps/439)), and generational is the only
mode since JDK 24 ([JEP 490](https://openjdk.org/jeps/490) removed the
non-generational one). This is the **latency corner**, and ZGC pays on
both other axes. The costs, stated honestly: concurrent collection
shares your cores and your memory bandwidth with the application (batch mode:
394k tx/s — a ~30% throughput tax on this workload), and the colored-pointer
machinery costs native memory. Latency is *bought*, not free. **Wins** strict
tail-latency requirements and very large heaps (tens of GB to TB), where G1's pauses
stretch and ZGC's do not. Serve mode: p99 drops from G1's ~2.5 ms to ~110 µs.

### Shenandoah — `-XX:+UseShenandoahGC`

The other low-pause concurrent collector — the same latency corner as ZGC,
paying the same throughput and footprint costs,
reached with different mechanics (brooks-pointer-less concurrent compaction
since Shenandoah 2.0, a different barrier scheme) and a different tuning
surface. It ships in **Temurin**, this course's JDK, and is treated here as a
full peer of ZGC. Its generational mode is still experimental
([JEP 404](https://openjdk.org/jeps/404), JDK 24), so the exercises run its
classic single-generation mode. Batch mode: 330k tx/s — the same order of tax
as ZGC. The genuinely interesting question — how it compares with generational
ZGC *on this workload, on your machine* — is what T2.2 measures.

### Epsilon — `-XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC`

Allocates and never collects; when the heap is full, the JVM dies. Useless in
production; **perfect as an instrument**. Since nothing is ever freed, the
heap usage at the end of a run *is* everything the run allocated: Epsilon
turns the JVM into a byte counter. It is the cheapest possible demonstration
that the service's fixed code allocates half as much as the code before the
fix for the same work — T2.4 does exactly this. It is not a speedometer,
though: without a collector recycling the young generation, every allocation
lands in fresh memory, and an allocation-heavy program runs markedly slower
than under a real collector — so heap consumed ÷ runtime understates what the
program allocates per second elsewhere.

## 3. Live: three probes, two parameters

The cast above makes claims; this section shows the mechanisms behind them
with the same instruments the exercises use — `-Xlog:gc*` (every run script
writes it to `logs/`) and JProfiler's garbage collector probe (*Custom Probes
→ Garbage Collection*). Every `run/probe-*.sh` script and probe launch
configuration lists all collectors as commented-out alternatives; switching
collector is moving one comment marker. The three probes walk the two workload
parameters from section 1, one at a time. Numbers below are from the author's
machine (8 cores / 16 threads, devcontainer); yours will differ in value, not
in shape.

**Allocation rate alone — `probes.AllocationChurn`** (from the first part).
Run it under G1, then Serial, for fifteen seconds each and read the GC log:
hundreds of young collections, each a millisecond or two, heap-after-GC flat
at about 1 MB. Serial even wins here — 852 pauses summing to 124 ms against
G1's 387 summing to 357 ms — because with nothing surviving, a young
collection has almost nothing to copy, and Serial's simplicity costs least.
A high allocation rate *without* a live set is cheap under every collector.
Then switch to Epsilon: the JVM dies within seconds — with every byte it
allocated still on the heap, which is what makes Epsilon the byte counter
T2.4 uses.

**Live set, growing — `probes.MemoryLeak`** (from the first part). Run it
under G1, then ZGC, at `-Xmx256m`: both die with an `OutOfMemoryError` after
about 24 s; ZGC's log shows `Allocation Stall` lines on the way down. No
collector fixes a leak, and the concurrent one does not even die later.

**Live set, stable, high rate — `probes.GcTriangle`**:
a live set of `byte[1024]` chunks (300 MB by
default), worker threads that allocate garbage and replace one live chunk in
ten allocations — so the live set stays the same size but keeps turning over —
and a ticker thread that sleeps one millisecond at a time and records how much
later than that it woke up. Every pause the collector imposes on the ticker
shows up as lateness. Run `run/probe-gc-triangle.sh` under all five collectors
and collect the tick lateness:

| 300 MB live set | Serial | Parallel | G1 | ZGC | Shenandoah |
|---|---|---|---|---|---|
| p99 | 102 ms | 46 ms | 26 ms | 1.6 ms | 1.7 ms |
| max | 256 ms | 150 ms | 78 ms | 12 ms | 7.6 ms |

The latency corner, measured: stop-the-world collectors put tens of
milliseconds into the tail, G1's pause target trims it, the concurrent
collectors hold it near the floor. Then shrink the live set
(`run/probe-gc-triangle.sh 50`): Serial's p99 drops to 16 ms and Parallel's
to 8 ms, while the concurrent collectors barely move — stop-the-world pause
time scales with the live set; concurrent collection decouples the two.

Two more things the run shows:

- **Latency is bought with headroom.** ZGC's log has 633 `Allocation Stall`
  lines at the defaults: the workers allocate faster than ZGC reclaims, and a
  stalled thread waits exactly like a paused one. `run/gc-pauses.sh` sums them
  below the pauses: a few milliseconds of pauses, seconds of stalls. Give the
  workers every core (`run/probe-gc-triangle.sh 300 20 16`) and the stalls
  climb to 5,476, with a
  94 ms worst tick — the guarantee holds only while the collector has spare
  CPU and spare heap.
- **A probe is not an application.** The throughput and footprint lines do
  not follow the triangle here: the concurrent collectors allocate about 1.8×
  *faster* than Parallel, because a stop-the-world pause stops all the work of
  a program that does nothing but allocate, and peak memory footprint is about 2.1–2.2 GB
  for everyone, because `-Xmx2g` sizes the heap. Throughput is measured where
  the application does real work — batch mode, T2.1 — and that is the point
  of step 4 of the decision procedure: mechanisms transfer, rankings have to
  be measured on your workload.

## 4. Adjacent levers

- **Heap sizing.** `-Xmx` is not an afterthought of the collector choice; it
  is half of it. Pause behaviour is a function of *headroom*: the same G1 on
  the same workload has a fat tail at 64 MB and a thin one at 1 GB (T2.2
  makes you find the cliff). In containers the JVM derives its default heap
  from the container's memory limit — make `-Xmx` (or
  `-XX:MaxRAMPercentage`) an explicit, reviewed decision per deployment.
- **Compact object headers** — [JEP 519](https://openjdk.org/jeps/519),
  product in JDK 25 (`-XX:+UseCompactObjectHeaders`): shrinks every object
  header from 12 to 8 bytes; typical heaps get several percent smaller with
  no code change. A footprint lever *orthogonal* to collector choice — worth
  knowing it exists, worth measuring before relying on it.
- **Explicit GC — `System.gc()`.** Leave scheduling to the collector. The
  call requests a full collection: stop-the-world under Parallel and (by
  default) G1, a full concurrent cycle the caller waits for under ZGC and
  Shenandoah, ignored by Epsilon — and it disturbs the heuristics the modern
  collectors tune from observation. The old motive, handing memory back to
  the OS when idle, is now built in (G1's `-XX:G1PeriodicGCInterval`,
  [JEP 346](https://openjdk.org/jeps/346); ZGC and Shenandoah uncommit on
  their own). Some JDK code calls it for you (RMI's distributed GC, direct
  buffer exhaustion — which is why `-XX:+DisableExplicitGC` can backfire;
  G1's `-XX:+ExplicitGCInvokesConcurrent` is the gentler switch); the GC log
  names the cause `System.gc()`. Legitimate uses are benchmarks and
  diagnostics, and from outside `jcmd <pid> GC.run` does the same without a
  code change. The GC-facing APIs worth using are `java.lang.ref.Cleaner`
  instead of finalization ([JEP 421](https://openjdk.org/jeps/421)),
  weak/soft references for caches, and `GarbageCollectorMXBean` or JFR
  events for monitoring.
- **An honest remark.** On small heaps with relaxed latency requirements,
  *collector choice often matters less than allocation rate.* A half-day spent
  removing churn (T1.2) routinely buys more than a collector
  migration — and it helps under **every** collector (T2.3).

## 5. The decision procedure

One page; run it per new project, early, and again
whenever the workload changes materially.

1. **Classify the workload.** Batch/pipeline, interactive service, or tiny
   tool/container? Then extract the *actual* pause requirement as a number
   from the performance goal — "users notice 200 ms" and "the trading path budgets 5 ms"
   are different worlds. No number? Then G1's default target is your
   requirement, and you are done early.
2. **Estimate the two parameters.** Expected live set (MB) and expected
   allocation rate (MB/s) — measured on a prototype the way Part 1 taught
   (Heap Walker / allocation recording), or
   honestly labeled as a guess to be replaced.
3. **First cut by table:**

   | Workload | First cut |
   |---|---|
   | batch / pipeline / overnight | Parallel |
   | service, ordinary latency needs | **G1 — the default; stay unless measurement says otherwise** |
   | service, strict tail requirement or very large heap | generational ZGC *or* Shenandoah — budget the throughput/memory tax; both ship in Temurin; the spike decides between them |
   | tiny container / CLI | Serial |

4. **Verify with a spike.** Run a realistic load under the *two* candidate
   collectors with production-like heap settings; compare `-Xlog:gc*`
   percentiles and throughput. This is a half-day, not a research project —
   the exercise block you are about to do *is* the rehearsal, scripts
   included.
5. **Record the decision** — collector, flags, the two parameters, the
   evidence, and the revisit trigger — in the project's decision record. A template is in
   [[GC Discussion]]; the discussion hour fills one in per team.

Continue with the [[GC Exercises]].
