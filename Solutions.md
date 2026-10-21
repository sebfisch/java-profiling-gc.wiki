# Solutions

Before you read on, try the tasks yourself so your findings are not influenced
by mine. A brief summary to help you prioritize based on experience and
interest:

From the [[Profiling Exercises]]:
[Task 1.1](#task-11--the-hotspot) and [Task 1.3](#task-13--the-leak) are the
heart of the block — one CPU conviction, one memory conviction; do those two
and you have used every skill the lecture taught.
[Task 1.2](#task-12--the-churn) matters most for the afternoon, because its
numbers return in T2.3. [Task 1.4](#task-14--the-contention) only pays off if
concurrency is your daily business; skipping it costs you nothing later.
From the [[GC Exercises]]: [Task 2.1](#task-21--throughput-shoot-out) and
[Task 2.2](#task-22--latency-shoot-out) are the decision procedure's spike,
rehearsed — do them in order. [Task 2.3](#task-23--the-allocation-rate-lesson)
is the day's punchline. [Task 2.4](#task-24--epsilon-as-an-instrument) is a
neat cross-check for instrument-minded people.

Solutions give the expected *shape* of each finding — which view, which frame,
how the curves bend. Where concrete numbers appear they are from the author's
machine (8 cores, 32 GB, Temurin 25.0.3, Linux) and are **machine-specific**;
your values will differ, your shapes should not. The complete fixes are on the
`fixes` branch, one commit per defect (`fixed-d1` … `fixed-all`).

## Task 1.1 — the hotspot

**The conviction.** Nearly all time is in `TransactionStore.add`, inside
`List.contains` — a linear scan over the account's transaction list, once per
insert. The stack frame to write down is `ArrayList.contains` (or its
`indexOf`/`equals`) called from `TransactionStore.add`.

**The trap on the way there.** JProfiler's CPU sampling — the default mode
*and* async sampling — puts ~90% of self time on `HashMap.merge` and well
under 1% on `ArrayList.contains`. The call tree's inclusive time still points
at `TransactionStore.add`, which is enough to open the right method, but the
Hot Spots view names the wrong line. Cross-examine before you convict:

| Instrument | Top self-time frame |
|---|---|
| JProfiler sampling (default or async) | `HashMap.merge` ~90% |
| JProfiler instrumentation, `sebfisch.*` | `ArrayList.contains` → `Transaction.equals` |
| JFR (`settings=profile`) | `TransactionStore.add` ~96%, `HashMap.merge` < 0.2% |
| `jcmd Thread.print` ×40 | `HashMap.hash` ← `HashMap.merge` in *every* dump |

Instrumentation and JFR agree; the sampler is the odd one out. Two
`merge` calls on a 50-key map cannot cost 90% of a run whose cost grows
quadratically with account size — plausibility alone should make you
suspicious.

> **Sidebar — safepoint bias.** A classic sampler stops all threads and asks
> each for its stack, but a thread running JIT-compiled code can only be
> stopped and inspected at a *safepoint* poll. C2 inlines `contains` →
> `indexOfRange` → `Transaction.equals` into `add`, and samples taken during
> the hot scan are not attributed to it: the thread is reported at the next
> poll it reaches, in the inlined `merge` that follows. The thread dumps show
> this in pure form, 40 out of 40. Async sampling removes the *when* (it
> samples at arbitrary instructions), but the frame still has to be
> reconstructed from the JIT's debug information, and for heavily inlined code
> that mapping can land on the wrong method, too — here it does. Instrumentation
> sidesteps both problems because it counts at method entry and exit, at the
> price of overhead; JFR's sampler resolved this case correctly. The lesson
> generalizes: a sampler's self-time ranking is evidence, not a verdict — when
> it names a frame that cannot plausibly be that expensive, re-measure with a
> second instrument.

**Why quadratic:** the *n*-th insert scans up to *n−1* predecessors, so
ingesting an account of *n* transactions costs O(n²) equality checks — batch
time explodes with account size, which is exactly the symptom. The check
itself is legitimate (the feed really delivers duplicates); only its data
structure is wrong.

**The fix** relies on `Transaction` being a record with value equality: keep
the window in a hash-based structure. `LinkedHashSet` preserves the arrival
order that `monthlyStatements` depends on:

```java
SequencedSet<Transaction> recent =
        recentByAccount.computeIfAbsent(transaction.account(), _ -> new LinkedHashSet<>());
if (!recent.add(transaction)) {
    return false;
}
```

**Expected shape:** throughput jumps by an order of magnitude or two and the
checksum is unchanged. Author's machine: 8,983 → 380,808 tx/s (42×), tests
green. After the fix, the same sampling session shows a flat profile — no
spine, and no `merge` hot spot either — which is your license to stop.

## Task 1.2 — the churn

**The conviction.** Allocation recording on a batch run (D1 fixed), Allocation
Hot Spots: `Csv.parse` dominates allocated bytes, from three habits that are
each folklore-famous — `line.matches(…)` (compiles a fresh regex `Pattern`
per line), `line.split(";")` plus a fresh
`DateTimeFormatter.ofPattern(…)` per line, and `Long.valueOf` boxing. All
of it is garbage within microseconds: the live heap stays flat while the
allocation rate is enormous. That contrast — frantic GC telemetry, flat
valleys — is churn's signature.

**The fix (the worst one):** hoist the compiled pattern (and, while you are
in the file, the formatter) into `static final` fields; parse the number
primitively. The essence:

```java
private static final Pattern VALID =
        Pattern.compile("[A-Z]+-\\d+;-?\\d+;\\d{4}-\\d{2}-\\d{2}T[0-9:]+Z");

public static Transaction parse(String line) {
    if (!VALID.matcher(line).matches()) { ... }
    int first = line.indexOf(';');
    int second = line.indexOf(';', first + 1);
    return new Transaction(
            line.substring(0, first),
            Long.parseLong(line, first + 1, second, 10),
            Instant.parse(line.substring(second + 1)));
}
```

**Expected shape:** allocated bytes per line roughly halve and the GC log gets
correspondingly quieter, while the *live* heap curve is unchanged (churn was
never a leak). Author's machine, 400k-line batch under Epsilon (which counts
every allocated byte): 1,578 MB before vs 801 MB after the fix; batch
throughput 190k → 310k tx/s. Keep your before/after GC counts — T2.3 wants
them.

## Task 1.3 — the leak

**The conviction.** Mark Heap, ten seconds, heap snapshot, *Use new* in a
`run/serve-leak.sh` run: the accumulating population is `BalanceReport`
instances (and their key and summary strings), dominated by a single
`HashMap`. Paths to GC Roots ends at the static field
`StatementService.REPORT_CACHE` — that is the GC root to write down.

What the ten seconds add, from a pair of class histograms on the author's
machine: `byte[]` and `String` +327k instances each, `BalanceReport`,
`HashMap$Node` and `Instant` +163k each — one cache entry per query, growing
in lockstep. The JDK types lead by bytes, but only the first application
class names the culprit. Two equivalent routes:

- *Live:* Live Memory → All Objects → **Mark Current Values**, wait, sort by
  the Difference column; then a heap snapshot for the references.
- *Saved snapshots:* Compare Snapshots in New Window → Create Memory
  Comparison → Objects comparison; then the second snapshot's Heap Walker
  for the references.

Why diff at all, when the Heap Walker's *Biggest Objects* points at the same
`HashMap` directly? Because biggest is not growing: in batch mode the
`TransactionStore` is the biggest object, legitimately, and leaks nothing.
The diff shows *what accumulates*; Paths to GC Roots shows *why it stays*.
In the References tab, plain *incoming references* lists one row per
instance (hence many identical `BalanceReport` rows, each with its own path
to the root); the *merged* views group the whole set by class, which is why
*Show Paths To GC Root* is unavailable there — *merged dominating
references* answers the same question for all instances at once. The server
dies after a minute or two; if it beat you, add
`-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=logs/` and open the dump
post mortem — at that point the cache dominates without any diff.

**Why it leaks:** the cache key is `account + "@" + asOf`, and serve mode
passes `Instant.now()` — every query mints a fresh key, so the "cache" has a
hit rate of zero and the map is an append-only log of every query ever made.
Unbounded `static` maps keyed too finely are the classic production leak.

**The fix:** any bound passes the tests. The `fixes` branch keeps insertion
order and evicts the eldest:

```java
private static final SequencedMap<String, BalanceReport> REPORT_CACHE = new LinkedHashMap<>();
...
REPORT_CACHE.putLast(key, report);
if (REPORT_CACHE.size() > MAX_CACHED_REPORTS) {
    REPORT_CACHE.pollFirstEntry();
}
```

(Redesigning the key so it can actually *hit* — rounding `asOf` to a second,
say — is a better cache and also passes; the exercise only demands the leak
gone.)

**Expected shape:** under the same script, heap-after-GC goes from a
staircase climbing to `OutOfMemoryError` to a flat line — but not right
away. In JProfiler's memory telemetry, heap-after-GC is the line through the
valleys of the zigzag (each drop is a collection); the garbage collector
probe plots it directly under *Custom Probes → Garbage Collection →
Telemetries → Used Heap*.

The fixed run starts out looking like the leak: the valleys climb for a
couple of minutes. G1 runs only young collections at first, and objects that
were promoted to the old generation before dying stay there, because a young
collection never looks at old regions. Only when old-gen occupancy crosses
the initiating threshold (IHOP, 45% of the heap by default) does a concurrent
mark cycle run, and then the floor drops at once. Author's machine: valleys
climb from ~40 MB to ~200 MB over 158 s, then `Pause Remark 199M->38M` — the
old generation was almost all garbage — and from there on the valleys stay
between 33 and 47 MB for the rest of the run, with mixed collections keeping
old gen clean (and G1 shrinking the committed heap from 384 MB to 127 MB).
The leaky version never gets that far: it dies after ~105 s, and its marking
cycles reclaim next to nothing. So the verdict is the valley *after a marking
cycle*, not the young-collection valleys before it — let the fixed run go
past the first drop before you call it healthy.

## Task 1.4 — the contention

**The conviction.** Unpaced serve runs: queries/s roughly flatlines between 4
and 16 workers on most machines. Thread History: query workers mostly red.
Monitor Usage and the locking graph name one object — the global
`AuditLog.GLOBAL` — as the monitor every worker funnels through. The
expensive part is *inside* the `synchronized` method: a fresh
`DateTimeFormatter.ofPattern` and a `String.format` per entry, executed
while holding the only lock in the system.

**The fix:** format outside, lock only the two-word ring update (and hoist
the formatter):

```java
public void record(String event, String detail) {
    String entry = String.format("%s %-8s %s", STAMPS.format(Instant.now()), event, detail);
    synchronized (this) {
        ring[(int) (count % ring.length)] = entry;
        count++;
    }
}
```

A lock-free design (striped rings, `ConcurrentLinkedQueue` with a separate
bound) is a fine stretch-of-the-stretch; the point is lock *narrowing* —
hold time shrinks from microseconds to nanoseconds, so the lock stops being
a bottleneck long before it stops being a lock.

**Expected shape:** `AuditLog` drops out of Monitor Usage and queries/s
rises — but it does not scale with the worker count forever, because the
bottleneck *moves*. Up to about the physical core count the workers stay
practically green; beyond it they turn red again, now on a `LinkedHashMap`
whose waiting threads sit in `StatementService.reportFor`. JProfiler shows
the monitor by class, not by field name, but the stack trace makes it
`REPORT_CACHE`, the bounded cache from the D3 fix. Every query takes that
lock twice, for the `get` and the `put` — and since the key contains
`Instant.now()`, the cache never hits, so the `put` happens every time.

Author's machine (8 cores / 16 threads), 15-second unpaced runs, queries/s:

| Workers | D4 before (`fixed-d3`) | D4 after (`fixed-all`) |
|---|---|---|
| 4 | 679k | 816k–1,171k |
| 8 | 429k | 856k–966k |
| 16 | 405k | 695k–1,216k |

Before the fix throughput *drops* as workers are added; fixed throughput is 2–3×
higher from 8 workers on, but flat. (The fixed runs are noisy and vary with
the CPU set.) JFR with `jdk.JavaMonitorEnter#threshold=0ms` puts numbers on
the colours: with 4 workers, the fixed code spends 2–6% of worker time
blocked; with 8 workers, about 40% — 99% of the contended entries on
`REPORT_CACHE`, a handful on `AuditLog`.

Fixing a bottleneck exposes the next
one, and the same view names it right away. Removing this one means a cache
that can actually hit (round `asOf`), a concurrent map, or no cache at all —
out of scope for the block, and a good discussion question.

## Task 2.1 — throughput shoot-out

Expected ordering, and the author's sample row (2M lines, `-Xmx1g`):

| | Serial | Parallel | G1 | ZGC | Shenandoah |
|---|---|---|---|---|---|
| tx/s | 369k | **569k** | 527k | 394k | 330k |

The shape that matters: **Parallel wins; G1 is within ~10%; the concurrent
collectors pay a 30–45% throughput tax; Serial wastes every core but one.**
Seen, not believed. If Serial *beat* a concurrent collector on your machine,
that is the expected shape too — concurrent collection needs spare cores, and
on 2–4 core laptops it does not have them.

## Task 2.2 — latency shoot-out

Author's sample (20 s serves, paced, `-Xmx1g`, three runs each):

| | p50 | p99 | p99.9 |
|---|---|---|---|
| G1 | ~65 µs | ~2.6 ms | ~9 ms |
| ZGC | ~65 µs | ~110 µs | scatter, 7–11 ms |
| Shenandoah | ~65 µs | ~105 µs | scatter, 2–6 ms |

The shapes: **p50 identical** (that is the pacer's floor, not the collector);
**p99 is where G1's young pauses live** and where both concurrent collectors
stay near the floor — a ~25× gap; **p99.9 and max scatter** across runs for
everyone, so rerun before drawing conclusions there, and treat ZGC vs
Shenandoah as "close enough to discuss, too close to declare" unless your
runs consistently disagree. Longer runs dilute the first seconds: at 60 s,
G1's p99 settles near 1.9 ms and Shenandoah's p99.9 drops to ~0.2 ms, while
ZGC's still scatters (1.6–8 ms), and none of the orderings change.

On the headroom probe, G1's tail sits on a plateau from 1 GB down to 96 MB
(p99 between 2.6 and 4.3 ms, p99.9 never worse than at 1 GB) and then falls
off a cliff: p99 20–25 ms at 64 MB, ~38 ms at 48 MB, while the young
collections in 20 s climb from 160 at 96 MB to 370 at 64 MB and 590 at
48 MB. Heap after collection sits at 30–45 MB on this workload, so the cliff
comes where the heap drops below about twice that. Its *location* varies
with machine and workload, its existence does not.

## Task 2.3 — the allocation-rate lesson

Author's sample, all under **the same G1, same flags** (`-Xmx1g`, serve for
20 s as in T2.2):

| | fixed-all | allocation-storm |
|---|---|---|
| young collections (serve) | 24 | 38 |
| total pause time (serve) | 230 ms | 340 ms |
| serve p99 | 2.6 ms | 5.1 ms |
| serve p99.9 | 9.2 ms | 10.1 ms |
| batch tx/s | 530k | 361k |

And the cross-comparison that produces the day's sentence. Switching the
storm code to ZGC does buy the serve tail back — p99 ~110 µs, thinner than
the fixed code under G1 — but the bill arrives in batch: the storm under ZGC
manages 297k tx/s, 44% behind the fixed code under G1, because ZGC's tax
*adds* to the storm's instead of cancelling it. The fix, meanwhile, lifted
batch throughput under both collectors (G1 +47%, ZGC +35%, to 400k) at no
runtime cost. The conclusion in the author's words — yours should be your
own: *fixing the churn improved every collector's numbers at zero runtime
cost; switching collectors moved cost between corners of the triangle. Fix
the code first, then choose the collector.*

One honest observation to keep: the storm made G1 collect about one and a
half times as *often* but not *longer* — about 9 ms per young collection in
both runs. Pause length follows survivors, and churn dies young. The
optional rerun at a small heap shows where frequency turns into tail: at
96 MB the fixed code holds p99.9 near 6 ms while the storm's jumps to
26–34 ms. "High allocation ⇒ long pauses" is folklore; what high allocation
actually buys is *frequent* pauses, throughput loss, and a tail that thickens
with shrinking headroom. This is why the lecture insists on measuring rather
than reciting — even this course's own dramaturgy got corrected by its own
measurements.

## Task 2.4 — Epsilon as an instrument

Author's sample, `run/batch-epsilon.sh 20 20000` (400k lines, `-Xmx2g`):
the fixed code allocated **801 MB**, the storm variant **1,593 MB** — about
2.0 KB versus 4.0 KB per line, **~2× the bytes for the same work**. That
factor is the result; the exercise deliberately asks for bytes, not bytes per
second, because Epsilon is a good byte counter and a bad speedometer: with no
young generation being recycled, every allocation lands in fresh memory, and
the program runs slower than it would under a real collector.

JProfiler's allocation recording on the same runs reports a similar factor
but not the same absolute figures: Epsilon counts *everything* (JIT scratch,
the feed, the harness), while allocation recording attributes Java-level
allocation sites. Two instruments, one ratio, honest disagreement in the
absolute bytes — the ratio is what the T2.3 conclusion rests on.
