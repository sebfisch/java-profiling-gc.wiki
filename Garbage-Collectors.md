# Choosing a Garbage Collector: Six Collectors, Three Axes, One Procedure

The accompanying code is the same statement service as this morning — now as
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
collector as a deliberate corner choice, and then inverts the direction: from
*your requirements* to *a collector*, as a procedure you can run for every new
project. Every claim about a collector is demonstrated on the statement
service, not asserted.

## 1. What a GC decision is about (20 min)

Three axes, and you can optimize two:

- **Throughput** — the fraction of CPU doing application work rather than
  collection. The batch-mode metric.
- **Latency** — the pause-time *distribution*. Percentiles, never averages:
  a p50 of 5 µs coexists happily with a p99.9 of 50 ms, and your users live in
  the tail. The serve-mode metric.
- **Footprint** — how much heap headroom and native overhead you spend to buy
  the first two. Collectors differ several-fold here, and in containers the
  bill is per-replica.

One slide of theory carries the whole cast: the **generational hypothesis** —
most objects die young. A collector that segregates young objects can reclaim
them cheaply and often, touching only survivors; this is why "generational"
keeps appearing in JEP titles, and why *allocation rate* (how fast you create
young objects) and *live set* (what refuses to die) are the two workload
parameters that dominate everything else. This morning taught you to measure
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
surviving, 1 GB total heap, 3.4 ms stop-the-world. That one line format,
internalized, is 80% of GC log literacy.

## 2. The cast, oldest to newest (50 min)

For each collector: the design in two sentences, its corner of the triangle,
when it wins, when it embarrasses you, and the flag. The demo numbers quoted
below are from the author's machine (8 cores, Temurin 25, `-Xmx1g`, fixed
service code, 2M-line batches / paced 40k-queries-per-second serves) — your
numbers in the exercises will differ in values and agree in shape.

### Serial — `-XX:+UseSerialGC`

One thread collects, everything else stops. Smallest footprint and native
overhead of any collector; pause times grow linearly with live set, and there
is no parallelism to hide behind. **Wins** in tiny containers (one core, a few
hundred MB) and short-lived CLI tools, where it is often the JVM's own
ergonomic choice anyway. **Embarrasses you** on any multi-core box with a real
heap: batch demo, 369k tx/s — the seven idle cores are the point.

### Parallel — `-XX:+UseParallelGC`

Serial's design with all cores collecting; still stop-the-world, and entirely
unapologetic about pause length. Maximum throughput per CPU cycle in the JDK.
**Wins** batch, pipeline, and overnight work, where nobody experiences a pause
— demonstrated live: 569k tx/s, the best number of the day, 8% ahead of G1 and
~45% ahead of the concurrent collectors. **Embarrasses you** the day someone
puts a request path on it with a big heap: pauses are as long as they need to
be.

### G1 — `-XX:+UseG1GC` (the default since JDK 9)

Region-based and pause-target-driven: the heap is thousands of small regions,
and G1 collects as many as fit in the pause budget
(`-XX:MaxGCPauseMillis`, default 200 ms), mixing young and old regions as
needed. The balanced center of the triangle — good throughput, bounded pauses,
moderate footprint — and still actively improved (JDK 24's
[JEP 475](https://openjdk.org/jeps/475) moved barrier expansion late in the
JIT, a straight throughput gift). Batch demo: 527k tx/s, within 8% of
Parallel; serve demo: p50 in microseconds, p99 a couple of milliseconds —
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
non-generational one). The costs, stated honestly: concurrent collection
shares your cores and your memory bandwidth with the application (batch demo:
394k tx/s — a ~30% throughput tax on this workload), and the colored-pointer
machinery costs native memory. Latency is *bought*, not free. **Wins** strict
tail-latency SLOs and very large heaps (tens of GB to TB), where G1's pauses
stretch and ZGC's do not. Serve demo: p99 drops from G1's ~2 ms to ~110 µs.

### Shenandoah — `-XX:+UseShenandoahGC`

The other low-pause concurrent collector — same corner of the triangle as ZGC,
reached with different mechanics (brooks-pointer-less concurrent compaction
since Shenandoah 2.0, a different barrier scheme) and a different tuning
surface. It ships in **Temurin**, this course's JDK, and is treated here as a
full peer of ZGC. Its generational mode is still experimental
([JEP 404](https://openjdk.org/jeps/404), JDK 24), so the exercises run its
classic single-generation mode. Batch demo: 330k tx/s — the same order of tax
as ZGC. The genuinely interesting question — how it compares with generational
ZGC *on this workload, on your machine* — is precisely what T2.2 measures
rather than what a slide declares.

### Epsilon — `-XX:+UnlockExperimentalVMOptions -XX:+UseEpsilonGC`

Allocates and never collects; when the heap is full, the JVM dies. Useless in
production; **perfect as an instrument**. Epsilon turns the JVM into an
allocation-rate meter (heap consumed ÷ runtime, with zero GC interference) and
gives you GC-free baseline latency to subtract from any other collector's
numbers. It is also the cheapest possible demonstration that the service's
fixed code allocates half as much as the seeded code — T2.4 does exactly this.

## 3. Adjacent levers, flagged not taught (15 min)

- **Heap sizing.** `-Xmx` is not an afterthought of the collector choice; it
  is half of it. Pause behaviour is a function of *headroom*: the same G1 on
  the same workload has a fat tail at 128 MB and a thin one at 1 GB (T2.2
  makes you find the cliff). In containers the JVM derives its default heap
  from the container's memory limit — make `-Xmx` (or
  `-XX:MaxRAMPercentage`) an explicit, reviewed decision per deployment.
- **Compact object headers** — [JEP 519](https://openjdk.org/jeps/519),
  product in JDK 25 (`-XX:+UseCompactObjectHeaders`): shrinks every object
  header from 12 to 8 bytes; typical heaps get several percent smaller with
  no code change. A footprint lever *orthogonal* to collector choice — worth
  knowing it exists, worth measuring before relying on it.
- **The honesty slide.** On small heaps with relaxed latency requirements,
  *collector choice often matters less than allocation rate.* A half-day spent
  removing churn (this morning's T1.2) routinely buys more than a collector
  migration — and it helps under **every** collector. The exercises prove this
  on purpose (T2.3).

## 4. The decision procedure (35 min)

The deliverable of the day. One page; run it per new project, early, and again
whenever the workload changes materially.

1. **Classify the workload.** Batch/pipeline, interactive service, or tiny
   tool/container? Then extract the *actual* pause requirement as a number
   from the SLO — "users notice 200 ms" and "the trading path budgets 5 ms"
   are different worlds. No number? Then G1's default target is your
   requirement, and you are done early.
2. **Estimate the two parameters.** Expected live set (MB) and expected
   allocation rate (MB/s) — measured on a prototype the way Part 1 taught
   (Heap Walker / allocation telemetry, or Epsilon on a load test), or
   honestly labeled as a guess to be replaced.
3. **First cut by table:**

   | Workload | First cut |
   |---|---|
   | batch / pipeline / overnight | Parallel |
   | service, ordinary latency needs | **G1 — the default; stay unless measurement says otherwise** |
   | service, strict tail SLO or very large heap | generational ZGC *or* Shenandoah — budget the throughput/memory tax; both ship in Temurin; the spike decides between them |
   | tiny container / CLI | Serial |

4. **Verify with a spike.** Run a realistic load under the *two* candidate
   collectors with production-like heap settings; compare `-Xlog:gc*`
   percentiles and throughput. This is a half-day, not a research project —
   the exercise block you are about to do *is* the rehearsal, scripts
   included.
5. **Record the decision** — collector, flags, the two parameters, the
   evidence, and the revisit trigger — in the project's ADR. A template is in
   [[GC Discussion]]; the discussion hour fills one in per team.

Continue with the [[GC Exercises]].
