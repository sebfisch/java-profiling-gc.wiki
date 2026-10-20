# Discussion 1 — Solutions, Then *Your* Applications

One hour, two halves. The first half closes the exercises; the second half is
the reason a discussion hour exists at all: mapping the morning onto the
participants' own systems. (Facilitation notes are written to the person
leading the session; if you are reading this solo, the questions still work as
a self-review.)

## First half (~25 min): compare findings

Go task by task; ask for worksheets, not opinions.

- **T1.1** — Did everyone convict the same frame? (They should — but ask who
  first wrote down `HashMap.merge`, and what made them doubt it: plausibility,
  instrumentation, JFR? That is safepoint bias, met in the wild.) Compare the
  written-down guesses from the lecture's cold open against the profiler's
  verdict: how many of the room's four guesses survived? Compare speedup
  factors across machines — the *absolute* throughputs differ, the *factor*
  clusters tightly. Why? (The defect is algorithmic; hardware scales both
  sides.)
- **T1.2** — Which view convicted the churn fastest? Who fixed a *different*
  "worst one" and what does that say about the ranking's stability? Confirm
  everyone kept their GC-count numbers for T2.3.
- **T1.3** — The leak has one canonical GC root; did anyone's path differ?
  Compare eviction policies chosen for the fix: size bound, LRU, key redesign
  — all pass the tests, which is itself a point about tests pinning behaviour,
  not design.
- **T1.4** — For those who reached it: at how many workers did seeded
  throughput flatten on your machine, and what does that number have to do
  with the lock hold time? Disagreements here are the most instructive in the
  block.

The disagreements are the content: which view convicted a defect fastest,
whose fix bought more than whose, and why the same defect costs differently on
different hardware.

## Second half (~35 min): profiling in *your* projects

Prepared questions, in rising order of commitment. Collect concrete answers —
system names, team names — on a shared board.

1. **Recognition.** What would D1–D4 look like in your codebase? Does anyone
   *recognize* one — a quadratic membership check, a per-request formatter or
   regex, an unbounded cache keyed too finely, one audit/log/metrics lock
   everything funnels through? (Every one of these was planted because it is
   common, not because it is exotic.)
2. **Where does a profiling session live** in your delivery pipeline today —
   local reproduction, staging, production incident? Where *should* it? Who
   currently has JProfiler installed, and does anything block "profiling costs
   one right-click" (agent on test machines, Eclipse plugin rollout)?
3. **Snapshots as artifacts.** Which teams should standardize on
   snapshots-in-tickets, and where would they be stored? What would the last
   "it's slow" ticket have looked like with a snapshot attached?
4. **The standing question.** For services you own: do you know their
   allocation rate and live-set size right now? (This is the bridge to the
   afternoon — those two numbers are the GC decision's inputs.)

**Optional add-on, if arranged with the organizer:** a guided, read-only
ten-minute JProfiler session against one of the participants' own services in
a sandbox — attach, thread history, one CPU recording, one telemetry read,
detach. Nothing in the day depends on this; it happens only if environment and
comfort allow.

After lunch: [[Garbage Collectors]].
