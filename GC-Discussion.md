# Discussion 2 — Solutions, Then a GC Decision for *Your* Next Project

Same two-half structure as [[Profiling Discussion]]; the second half produces
the artifact the company keeps.

## First half (~20 min): compare worksheets

Put three or four worksheets side by side (or a quick shared table of
everyone's T2.1 row).

- **Scatter with agreement.** Absolute numbers differ across machines —
  sometimes by 2× — while the *orderings* agree: Parallel ≥ G1 > concurrent
  collectors in batch, concurrent collectors ahead of G1 at p99 in serve.
  That contrast is itself the lesson: publishable shapes, machine-local
  values. Any machine where an *ordering* came out differently gets five
  minutes now — laptop thermal throttling, few cores (concurrent collectors
  suffer disproportionately), a background build eating a core... the room
  diagnoses it together with the vocabulary from the lecture.
- **The headroom cliff (T2.2).** Collect everyone's "the tail degraded at
  -Xmx…" value. They differ; the *existence* of the cliff doesn't.
- **T2.3's sentence.** Have two or three people read their own-words
  conclusion aloud. If someone concluded the opposite — that the collector
  switch bought more than the churn fix on their machine — examine it: at
  which percentile, and at what throughput cost?

## Second half (~40 min): one decision draft per team

Each team brings **one real upcoming or current project** and walks it through
steps 1–3 of the decision procedure *aloud*, with the flow from
[[Garbage Collectors]] on the wall. Facilitator's job: demand numbers, allow
"to be measured", forbid vibes. The output per team is a filled-in copy of the
template below — ten minutes each, then rotate.

```markdown
# GC decision — <project>                       <date>

Workload class:        batch | service | tiny tool
Pause requirement:     <number + percentile, from the SLO — or "none stated">
Estimated live set:    <MB — measured / guessed>
Estimated alloc rate:  <MB/s — measured / guessed / "to be measured, how+when">
Heap budget:           <-Xmx per replica; container limit>

First-cut collector:   <from the table, with one sentence why>
Second candidate:      <the spike's other contender>

Verification spike:    <load source, duration, settings, who, by when>
Revisit trigger:       <workload change / heap growth / next LTS>
Decision + evidence:   <filled in after the spike; link the logs>
```

Close the day by collecting the drafts into one shared matrix — projects as
rows, the template fields as columns. That matrix is the artifact that
outlives the workshop: the next new project starts by adding a row, and the
next JDK upgrade starts by rereading the "revisit trigger" column.

If a team's project genuinely doesn't fit the table (a strict-latency service
on a 100 MB heap, say, or a batch job with a human watching it), that is the
best possible discussion material — the table is a first cut, and step 4
exists because first cuts are sometimes wrong.
