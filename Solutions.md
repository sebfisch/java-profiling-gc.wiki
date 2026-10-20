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
every allocated byte): 1,578 MB seeded-parser vs 801 MB fixed; batch
throughput 190k → 310k tx/s. Keep your before/after GC counts — T2.3 wants
them.

## Task 1.3 — the leak

**The conviction.** Two Heap Walker snapshots ten seconds apart in a
`run/serve-leak.sh` run, diffed: the accumulating population is
`BalanceReport` instances (and their key strings), dominated by a single
`HashMap`. Paths to GC Roots ends at the static field
`StatementService.REPORT_CACHE` — that is the GC root to write down.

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
staircase climbing to `OutOfMemoryError` to a flat line for the whole run.

## Task 1.4 — the contention

**The conviction.** Unpaced serve runs: queries/s roughly flatlines between 4
and 16 workers on most machines. Thread History: query workers mostly red.
Monitor Usage and the locking graph name one object — the global
`AuditLog.GLOBAL` — as the monitor every worker funnels through. The
expensive part is *inside* the `synchronized` method: a fresh
`DateTimeFormatter.ofPattern` and a `String.format` per entry, executed
while holding the only lock in the system.

**The fix:** format outside, lock only the two-word ring update (and hoist
the formatter, which you already know how to do):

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

**Expected shape:** the thread history turns green and queries/s scales again.
Author's machine, 16 workers unpaced: 149k → 752k queries/s (5×).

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

Author's sample (60 s serves, paced, `-Xmx1g`):

| | p50 | p99 | p99.9 |
|---|---|---|---|
| G1 | ~60 µs | ~2.3 ms | ~9 ms |
| ZGC | ~60 µs | ~110 µs | scatter, ms-range |
| Shenandoah | ~60 µs | ~110 µs | scatter, ms-range |

The shapes: **p50 identical** (that is the pacer's floor, not the collector);
**p99 is where G1's young pauses live** and where both concurrent collectors
stay near the floor — a ~20× gap; **p99.9 and max scatter** across runs for
everyone, so rerun before drawing conclusions there, and treat ZGC vs
Shenandoah as "close enough to discuss, too close to declare" unless your
runs consistently disagree. On the headroom probe, expect G1's tail to
thicken noticeably somewhere between 256 MB and 96 MB on this workload — the
cliff's *location* varies, its existence does not.

## Task 2.3 — the allocation-rate lesson

Author's sample, all under **the same G1, same flags** (serve at `-Xmx128m`
to make the effect visible in a 60 s run; batch at `-Xmx1g`):

| | fixed-all | allocation-storm |
|---|---|---|
| young collections (serve, 20 s) | 98 | 157 |
| total pause time | 539 ms | 756 ms |
| serve p99.9 | 6.2 ms | 8.4 ms |
| batch tx/s | 451k | 388k |

And the cross-comparison that produces the day's sentence: the storm code
under ZGC still loses its batch throughput (the tax *adds*, it does not
cancel), while the fixed code under plain G1 already has a thinner tail than
the storm under anything. The conclusion in the author's words — yours should
be your own: *fixing the churn improved every collector's numbers at zero
runtime cost; switching collectors moved cost between corners of the
triangle. Fix the code first, then choose the collector.*

One honest observation to keep: the storm made G1 collect nearly twice as
*often* but barely *longer* — pause length follows survivors, and churn dies
young. "High allocation ⇒ long pauses" is folklore; what high allocation
actually buys is *frequent* pauses, throughput loss, and a tail that thickens
with shrinking headroom. This is why the lecture insists on measuring rather
than reciting — even this course's own dramaturgy got corrected by its own
measurements.

## Task 2.4 — Epsilon as an instrument

Author's sample, 400k-line batch, `-Xmx6g` Epsilon: the fixed code allocated
801 MB in 1.34 s ≈ **600 MB/s**; the storm variant 1,578 MB in 2.15 s ≈
**730 MB/s** — and, more usefully, ~2× the bytes for the same work. JProfiler's
allocation telemetry on the same runs reports the same order of magnitude but
not the same figure: Epsilon counts *everything* (JIT scratch, the feed, the
harness), while allocation recording samples and attributes only Java-level
sites. Two instruments, one quantity, honest disagreement in the second
digit — which is exactly the precision GC decisions need.
