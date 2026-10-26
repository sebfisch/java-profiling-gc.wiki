This is a one-day workshop on two tightly coupled questions: **where do time and
memory actually go** in a Java application, and **which garbage collector**
should a new project pick. The first is answered with a profiler —
[JProfiler](https://www.ej-technologies.com/jprofiler) — and the second with a
decision procedure that consumes exactly the numbers the profiler produces.

The workshop assumes working Java knowledge — reading streams, records, and
sealed types is enough — and depends on **no previous course** in this series.
Where a topic deserves more depth than it gets here, a "see also" points at
[java25-demo](https://github.com/sebfisch/java25-demo) (whose account ledger
this course's example knowingly echoes) or
[java-concurrency-basics](https://github.com/sebfisch/java-concurrency-basics)
(for the concurrency concepts behind the lock-contention material).

## Format

| Slot | Part 1 — Profiling with JProfiler | Part 2 — Choosing a Garbage Collector |
|---|---|---|
| 2h lecture | [[Profiling With JProfiler]] — see where time and memory go | [[Garbage Collectors]] — understand the collectors' trade-offs |
| 1h exercises | [[Profiling Exercises]] — find and fix four planted defects | [[GC Exercises]] — measure one workload under five GCs |
| 1h discussion | [[Profiling Discussion]] — solutions, then profiling *your* projects | [[GC Discussion]] — solutions, then a GC decision for *your* next project |

There is also a [[Solutions]] page; try the tasks yourself before reading
it, and fill in the `worksheet.md` template as you go — the discussion hours
compare worksheets across machines.

## The running example

One application carries the whole day: `sebfisch.statements`, a statement
service over account transactions. It has two run modes, matching the two
performance postures Part 2 distinguishes — **batch** (generate monthly
statements from a feed of CSV transactions; the metric is throughput) and
**serve** (answer balance queries while ingesting transactions; the metric is
latency percentiles). The code is *correct* — the test suite is green and stays
green all day — but it ships with four planted performance defects. The tests
pin behaviour; the profiler pins cost.

Git tags mark the stations of the day: `seeded` (all four defects), `fixed-d1`
… `fixed-d3`, `fixed-all`, and `allocation-storm` (everything fixed *except*
the churn for Part 2). If you fall behind during the exercises,
`git checkout` the tag you need and continue.

The tags are moved when the course material is updated. If you cloned
before an update, a plain `git pull` brings the new `main` but leaves your
tags where they were, without a warning. Update them explicitly:

- **Command line**: `git fetch --tags --force`, then check out your tag
  again (`git checkout fixed-all`) — a checkout made before the fetch still
  shows the old code.
- **Eclipse**: right-click the project › *Team › Remote › Fetch From…*,
  select `origin`, *Next*, click *Add All Tags Spec*, then *Force Update All
  Specs*, and *Finish*. Leave *Save specifications in 'origin'
  configuration* unchecked. Then switch to your tag again (see
  [[GC Exercises]], *In Eclipse instead of a shell*).

Commit or stash your own changes first; your local branches are not
touched.

## Setup

**Workshop participants** work on their own machines — a Temurin 25 JDK,
Eclipse, and a licensed JProfiler 15. Clone the repository, run `mvn test` (green means your
environment works), and open the project in Eclipse. Profile either through
the JProfiler Eclipse integration (JProfiler installs a *Profile As* launch
mode) or by starting the JVM from the JProfiler GUI. Any Temurin 25 update
release works; `run/preflight.sh` verifies your JDK before the second exercise
block.

**Public readers** without a company license can follow along two ways. The
straightforward one is JProfiler's
[evaluation license](https://www.ej-technologies.com/download/jprofiler/files),
which covers a workshop-day comfortably. Past the evaluation window, every
Part 1 exercise carries a short *without JProfiler* note mapping the finding to
free tooling (JFR + JMC, Eclipse MAT, `jcmd`); Part 2 needs no profiler at all
(`-Xlog:gc*` and the module's own `LatencyRecorder` suffice). A
[dev container](https://code.visualstudio.com/docs/devcontainers/tutorial)
definition ships with the repository; to point a locally running JProfiler GUI
at a JVM inside the container, drop your own JProfiler Linux download into
`.devcontainer/jprofiler-vendor/` (see its README) and the container's
`postCreateCommand` stages the agent library automatically; nothing proprietary
is fetched by the repo itself. Then run any script with the agent loaded —
`JPROFILER=1 run/serve-g1.sh` — and attach the host GUI to the forwarded
port 8849 (the JVM waits for it before starting). Documented here for
completeness, but not on the workshop's critical path. Only the small agent
library needs to live in the container; it isn't licensed itself (the license
check happens in the JProfiler GUI on your host).

A note on shelf life: this material is written against **JDK 25** (Eclipse
Temurin) and **JProfiler 15**, and the wiki names JProfiler views instead of
screenshotting them — view names age far more slowly than screenshots.
Defaults change and experimental modes graduate between feature releases, so
revisit the GC lecture's version claims at each LTS.
