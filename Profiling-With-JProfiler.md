# Profiling with JProfiler: Each View Answers One Question

The accompanying code lives in `src/main/java/sebfisch/statements`
(the service) and `src/main/java/sebfisch/probes` (the micro-demos);
the tests are in `src/test/java/sebfisch/statements`.

> We should forget about small efficiencies, say about 97% of the time:
> premature optimization is the root of all evil. Yet we should not pass up
> our opportunities in that critical 3%.
>
> — Donald Knuth, *Structured Programming with go to Statements* (1974)

Knuth's sentence is usually quoted at half length, as a license to never think
about performance. Quoted in full, it is a *measurement instruction*: most code
does not matter, some code matters enormously, and the whole game is telling
the two apart. The profiler is precisely the instrument that finds the critical
3% — this course is about asking it the right questions.

## How this lecture runs: probes, written live

Every JProfiler view is introduced on a **probe** — a tiny, single-pathology
program of about thirty lines where the view's output is unambiguous. The
probes are written live, from an empty class, and then run under JProfiler
while we read the view that convicts them. Writing them in front of you is the
point: you know exactly what the program does, so you can judge whether the
profiler tells the truth about it. The exercise block then hands you the
statement service, where the same signals sit inside realistic noise and
nobody tells you which pathology to look for. The probes are executable
specifications of what a view shows:

| Probe | Pathology | View that convicts it |
|---|---|---|
| `probes.CpuHotspot` | one hot method | CPU views → Call Tree / Hot Spots |
| `probes.AllocationChurn` | quadratic string building | Allocation recording → Allocation Hot Spots |
| `probes.MemoryLeak` | a map that only grows | Heap Walker → Biggest Objects, Paths to GC Roots |
| `probes.LockContention` | one global lock | Threads → Thread History, Monitors → Locking Graphs |

Each probe runs until interrupted and prints a heartbeat, so there is
something live to attach to. Run them through `run/probe-*.sh` or the
matching Eclipse launch configuration (*Profile As* with the JProfiler
plugin):

```console
me@java-dev:~/java-profiling-gc$ run/probe-hotspot.sh
GC log: logs/probe-hotspot.log
102 rounds, 204000 needles found
205 rounds, 410000 needles found
...
```

## 1. Getting attached

JProfiler reaches a JVM in two ways. **Launching** the JVM under the profiler
loads the profiling agent (`-agentpath:…/libjprofilerti.so`) at startup —
every capability is available, including ones that must instrument classes as
they load. **Attaching** to a running JVM injects the agent later — less
setup, a few capabilities reduced. The rule of thumb: attach for a quick look
at something already running; launch when you know you will record
allocations or need exact invocation counts.

For daily work the **Eclipse integration** removes the choice entirely:
JProfiler's plugin adds *Profile As* next to *Run As* and *Debug As*, so the
statement service launches under the profiler straight from the workbench with
the session configured from the launch configuration.

Two more concepts before the views. **Session settings** decide which classes
are your code (filters: `sebfisch.*` is "own code" here) — get this wrong and
every view is a wall of library frames. And **snapshots** (`.jps` files) are
the unit of sharing: a snapshot attached to a ticket lets a colleague open
*your* recorded session, walk *your* call tree, and check *your* claim.

For JVMs you cannot click on — containers, remote hosts, production incidents
— the same agent supports remote attach through an exposed port, and
**offline profiling** with triggers records snapshots with no GUI attached at
all ("record CPU for 5 minutes when heap usage crosses 80%, save snapshot").
Named here so you know they exist; the container recipe is on the [[Home]]
page. In this repository's dev container, `JPROFILER=1 run/<script>.sh`
launches any run script with the staged agent loaded, waiting on forwarded
port 8849 for the host GUI to attach.

## 2. CPU: where does the time go?

The first real content is a choice most people never make consciously:
**sampling vs instrumentation**.

- **Sampling** interrupts the JVM every few milliseconds and records every
  thread's stack. Cheap, safe on any workload, no code modification — but it
  sees only what happens *at sample instants*, attributes time to safepoint-
  reachable frames, and counts nothing (a method sampled 500 times might have
  run 500 or 500 million times).
- **Instrumentation** rewrites the bytecode of (filtered) classes to record
  every entry and exit. Exact invocation counts and exact self-times — but the
  measurement itself costs time, and it costs proportionally *most* in tiny,
  hot methods: exactly the ones you are hunting. Broad instrumentation can
  slow an application several-fold and, worse, *redistribute* its profile.

The default advice: **sample first; instrument narrowly
(a handful of classes) only when you need call counts; never instrument
broadly.**

With `probes.CpuHotspot` under sampling, the **Call Tree** shows one spine:
`main` → `countOccurrences` at ~99% — inclusive time (method plus everything
it called) all the way down. The **Hot Spots** view inverts the question: it
ranks by *self* time and shows, for each entry, the *back traces* that reach
it. Call Tree answers "what is this thread doing?"; Hot Spots answers "which
method should I open in the editor?". The **Call Graph** adds the view across
call paths when the same method is reached from several places.

A probe is the easy case: one method does all the work, and every instrument
agrees. Real code is less obliging — on the statement service, the self-time
ranking in Hot Spots will try to talk you out of the right answer, which is
the exercise block's first lesson in distrusting an instrument.

Equally important: after a fix, profile again. The same view on healthy code
shows a flat, wide profile — many small contributors, no spine — and *that*
is what you should expect to see most of the time. Knowing what healthy looks
like is half the skill; it is what licenses you to stop.

## 3. Memory: who allocates, and who holds on?

Two different questions, two different tools — conflating them is the most
common memory-analysis mistake.

**"Who allocates?"** is a *rate* question about objects that mostly die young.
Enable **allocation recording**, then read **Allocation Hot Spots**: which
sites allocate how much per second. On `probes.AllocationChurn` the answer is
one line — the string concatenation in `buildReport`, allocating hundreds of
megabytes per second of instantly-dead `char[]` — while the *live* heap stays
flat. That contrast (huge allocation rate, flat heap) is the signature of
**churn**: the application is not leaking, it is wasting. The cost is paid in
GC time and in tail latency, which is why this number is a Part 2 input.
Allocation recording is the one commonly-used JProfiler feature with real
overhead — record in short windows, not permanently.

**"Who holds on?"** is a *set* question about objects that refuse to die. Take
a **Heap Walker** snapshot: **Biggest Objects** ranks by *retained* size —
what would become garbage if this object vanished — which is almost always
what you want (shallow size, the object's own bytes, mostly matters for
arrays). On `probes.MemoryLeak`, the dominator view says one `HashMap` retains
nearly everything; **Paths to GC Roots** then answers the only question that
matters for a leak: *why is this still reachable?* — and ends at the static
field `SEEN`.

The workflow that corners real leaks is the **two-snapshot diff**: snapshot,
wait (or exercise the suspected operation), snapshot again, and look at what
*accumulated between* the snapshots. A leak is not "the heap is big"; a leak
is "the same population grows monotonically with use". JProfiler builds the
diff into the Heap Walker: **Mark Heap**, wait, take the snapshot, and
**Use new** keeps only what was allocated since the mark. Serve mode of the
statement service has exactly one such population — finding it is exercise
T1.3.

Below both tools sits the **GC telemetry** (the Memory and GC probes'
timelines): heap after collection over time, collection frequency, time spent
in GC. A sawtooth whose valleys keep rising even after the collector has
swept the old generation is a leak; a sawtooth with frantic teeth and flat
valleys is churn. (Valleys from young collections alone can rise for minutes
in perfectly healthy code — T1.3 shows it.) These two numbers — **allocation rate** and
**live-set size** — are the two workload parameters the second half of
the course runs on.

## 4. Threads and monitors: why is nothing happening?

The **Thread History** view draws every thread as a horizontal band over time,
colored by state: green (running), yellow (waiting), red (blocked on a
monitor), blue (network I/O). Healthy looks boring — workers mostly green.
`probes.LockContention` looks like a barber pole: with eight workers on one
lock, each band is a sliver of green in a sea of red, and *adding workers adds
red, not throughput*.

When the history shows red, **Monitor Usage** names the lock: which monitor,
held by whom, blocked whom, for how long — and the **Locking Graphs** draw the
current and historical waits-for relationships. In serve mode of the statement
service, raising the worker count raises queries/second — up to a ceiling
where the thread history turns red and the monitor views name a single object
every worker funnels through. Which object, and what the fix is, is exercise
T1.4.

See also: [java-concurrency-basics](https://github.com/sebfisch/java-concurrency-basics)
for the concurrency concepts themselves — lock granularity, concurrent
collections, executors.

## 5. Honesty about limits

Five things the profiler will not tell you:

1. **The observer effect.** A measured program is not the unmeasured program.
   Sampling distorts little, instrumentation more, allocation recording more
   still. Profile numbers are for *comparing within a recording*, not for
   quoting as production truth.
2. **Warm-up lies.** The first minute of a JVM's life is interpretation,
   compilation, and cache-filling. Attach-measure-quit on a fresh JVM and you
   have profiled the JIT compiler. Let the workload reach steady state before
   recording (the service's mains print progress lines for exactly this
   reason).
3. **Profilers find, benchmarks compare.** Wall-time from a profiler run is
   evidence for *where* a problem is, not for *how much faster* candidate A is
   than candidate B. Comparing solutions rigorously is what
   [JMH](https://openjdk.org/projects/code-tools/jmh/) is for.
4. **JFR/JMC is the production complement.** JDK Flight Recorder is built into
   the JVM, cheap enough to leave on in production, and JDK Mission Control
   reads its recordings; JProfiler can also open JFR snapshots. Interactive
   JProfiler sessions for development, always-on JFR for production — they
   answer the same questions at different overhead budgets. The exercises'
   *without JProfiler* notes show the JFR/JMC route for every finding.
5. **Percentiles, never averages** for anything latency-shaped. An average
   latency is a number nobody experiences; the p99 is one in a hundred
   requests.

## 6. Before the exercises: the statement service

If time permits, a tour of the code the exercise block works on, closing with
a prediction. The service ingests a feed of CSV lines (`account;cents;timestamp`)
and answers questions about accounts, in two modes:

- **Batch mode** (`BatchMain`): parse the whole feed with `Csv.parse`, put
  every transaction into the `TransactionStore` (which drops duplicate
  deliveries), then compute monthly statements per account with
  `StatementService`. Metric: transactions per second, plus a checksum that
  must not change when you optimize.
- **Serve mode** (`ServeMain`): a feed thread keeps ingesting while worker
  threads answer balance queries through `StatementService.reportFor`, which
  caches its reports; every operation is recorded in the shared `AuditLog`.
  Metrics: queries per second and latency percentiles.

Then the run that motivates the first task:

```console
me@java-dev:~/java-profiling-gc$ java -cp target/classes sebfisch.statements.BatchMain
batch mode: 50 accounts, 1000000 feed lines, seed 25
ingested   1000000 lines (990094 unique transactions) in 111.2 s
...
throughput 8983 tx/s
```

Nine thousand transactions per second, for parsing a line and putting a record
in a map. Now that you have seen the code: where would you look first? Write
your guess down — for batch mode and for serve mode — before the exercise
block starts. Plausible candidates are not hard to find (date parsing on every
line, regexes, the `synchronized` methods, garbage from a million parses);
the exercises measure which of them matter, and the discussion compares your
guesses with the measurements.

Continue with the [[Profiling Exercises]].
