### A `Wait(0)` thread wakes at 20 Hz, so the tick metric floors at 50 ms

The 1 ms floor above applies to *durations* — a query, an event handler, a render. It does not
apply to the interval between frames, which has a much higher floor, and the difference was
not obvious until the exporter ran.

A thread that calls `Wait(0)` resumes once per server frame, and this runtime frames at 20 Hz:
2,299 successive intervals summing to 115.498 s, a mean of **50.2 ms**. A second run agreed to
three digits — 999 intervals, 50.181 s, 50.2 ms.

The distribution is tight rather than merely centred there. Of 999 samples, 725 fell at or
below 50 ms and the remaining 274 at or below 75 ms, with nothing above on an idle server.

**Consequence, and it corrected a design decision.** `fivem_server_tick_interval_seconds` was
originally given the same bucket ladder as every other histogram — `0.001` through `1`,
floored at the clock resolution. Against a 50 ms baseline that ladder can never cross its
bottom five bounds, and it leaves a single bucket spanning everything between a healthy frame
and a stall: the first live run put 1,951 of 2,699 samples under `le="0.05"` and all 748
others in the one bucket above it, which makes `histogram_quantile` a percentile of the bucket
boundary rather than of the server.

The first replacement ladder was placed on frame rates rather than powers of ten —
`0.02, 0.033, 0.05, 0.075, 0.1, 0.15, 0.25, 0.5, 1, 2.5, 5`, for 50 Hz, 30 Hz, 20 Hz, 13 Hz,
10 Hz and then the stall scale. It fixed the single-bucket problem and reproduced the other
one, because **20 Hz is both a nameable frame rate and the baseline**, so `0.05` stayed a
bound with the entire healthy distribution pressed against it.

This paragraph previously described that as "percentiles *inside* the baseline are coarse on
purpose: this metric exists to measure the tail." That was a rationalisation, and measuring it
showed the difference. `histogram_quantile` interpolates linearly inside whichever bucket the
target observation lands in; when the median observation sits in the bucket *below* the bound,
the answer comes back below the bound. Live, p50 read **45.3 ms for a metric whose floor is
one frame period, 50 ms**. Not coarse — outside the range the server can physically produce.

The rule the ladder follows now is that **no bound sits on the value the mass is expected to
occupy**:

`0.033, 0.045, 0.055, 0.07, 0.09, 0.12, 0.15, 0.25, 0.5, 1, 2.5, 5`

`0.045` and `0.055` bracket the 20 Hz baseline instead of landing on it. `0.15` and `0.5` are
kept exactly because they are alerting thresholds and an alert should fire at the number it
states. `0.033` remains as a single sentinel: if it ever fills, the 20 Hz assumption underneath
all of this has changed.

Re-measured on the same idle server, 4,897 frames: 99.7% of observations land inside the
45–55 ms bucket, and Prometheus returns **p50 50.0 ms against a mean of 50.3 ms** — 0.3 ms
apart, and above the floor rather than 4.7 ms beneath it. The same figure computed by hand
from the raw cumulative buckets gives 50.009 ms, agreeing with Prometheus to 0.03 ms.

One caveat, stated because the numbers invite the wrong reading: p99 also moved, from 74.2 ms
to 54.9 ms. Part of that is resolution — the old ladder lumped a 51 ms frame and a 74 ms frame
into one bucket, so the tail interpolated upward through nominal mass — and part is that this
run's server was genuinely quieter, with only 11 of 4,897 frames above 55 ms. **Those two
causes are not separated here**, because the two measurements come from different sessions.
The p50 claim does not depend on it: a median below the metric's own floor is wrong
arithmetically, not statistically.

It also puts the collector's cost in proportion. 20 observations a second, at roughly a
microsecond each, is 0.002% of one core — not the 200 Hz the phrase "per-frame thread"
suggests.

**The thread does not miss frames.** Measured directly over a 30 s window on the exporter's own
counters: 600 observations, 19.91 per second, and the intervals summed to 30.143 s against
30.143 s of elapsed uptime — **100.0% of the window accounted for**. So `Wait(0)` resumes on
every frame rather than on some of them, which is what makes the interval a measure of
scheduler delay rather than of how often this particular thread happened to be picked.

That check exists because a Prometheus query said otherwise. `rate(..._count[5m])` returned
13.7 frames per second against a mean interval implying 19.9, which reads exactly like a thread
missing a third of its wakeups. It was an artefact: the counter had not existed for the whole
five-minute window, so the rate was averaged over more time than the series covers. Over
`[1m]`, a window the series fully spans, the same query returns **20.0** and
`rate(..._sum[1m])` returns 1.005 seconds of tick per second. **A rate window longer than the
age of the series under-reports, silently and plausibly.**

---

## Tick timing and resource attribution

### No server-side interface reports per-resource tick time

Established by enumeration rather than by trial:

- The server native table (`citizen/scripting/v8/natives_server.d.ts`) contains no native
  returning per-resource timing. The resource natives — `GetResourceState`,
  `GetResourceMetadata`, `GetResourcePath`, `GetResourceCommands`, `GetNumResources`,
  `GetResourceByFindIndex` — expose state and metadata only. `ScheduleResourceTick`
  schedules a tick; it does not report on one.
- All 410 registered console commands were enumerated via `GetRegisteredCommands()`. No
  `resmon`, no `profiler`, nothing reporting resource cost. Trying a few likely command
  names and reading "invalid command" would not have been evidence; enumerating the set is.

Profiler natives do exist — `ProfilerEnterScope`, `ProfilerExitScope`,
`ProfilerIsRecording` — but they are write-only. They emit scopes into a profiler
recording, and no counterpart native reads results back. That is a debugging facility, not
a metrics source: profiling must be explicitly started, and continuous profiling is far too
expensive to leave running.

**Checked against the complete shipped native list, not by sampling names.** The artifacts
ship both `citizen/scripting/v8/natives_server.d.ts` and
`citizen/scripting/lua/natives_server.lua`; extracting names from each independently gives 393
and 366 declarations. Filtering both for `cpu|profil|monitor|usage|perf|msec|elapsed|tick|time`
returns only `GetGameTimer` (process uptime), `GetPlayerTimeOnline` and
`GetPlayerTimeInPursuit` (gameplay, not performance), `ScheduleResourceTick` (schedules a tick,
does not measure one), and the three write-only profiler natives above. Every `Resource` native
is KVP storage, metadata, enumeration, state, lifecycle or file access. There is no
`GetResourceCpuTime` and nothing equivalent.

### `resmon` is a client-side measurement of a different process

The client has a Resource Monitor overlay — `resmon 1` in the F8 console — that shows exactly
the per-resource CPU table this section says is unavailable. It is not a counter-example, for
two reasons.

It measures **client scripts inside the player's game process**. A resource's server half
contributes nothing to that table, so a server stalling for 200 ms appears nowhere in it. And
it is **not collectable even in principle**: it is an overlay drawn in the game client, so
gathering it would mean every player reporting their own, describing their machines rather than
the server.

Client performance is a real thing to measure and this is the tool for it. It is a different
measurement of a different process, and it does not close the attribution gap on the server.

**Consequence.** Per-resource CPU attribution is not implementable on this platform. This
exporter measures **event-loop lag** — scheduler delay observed by its own thread — as a
proxy for overall server load. It reports that the server stalled; it cannot report which
resource caused the stall. That limitation is inherent to the platform, not to this
implementation, and is stated in the README.

### The server exposes its own Prometheus endpoint

FXServer serves Prometheus text exposition at `/perf/` on the game port:

```
# HELP tickTime Time spent on server ticks
# TYPE tickTime histogram
tickTime_bucket{name="svMain",le="0.001"} 159532
```

| property | observed |
|---|---|
| Content | a single `tickTime` histogram, labelled by engine thread |
| Series | `svMain`, `svSync`, `svNetwork` — engine threads, **not** resources |
| Buckets | 1, 2, 4, 6, 8, 10, 15, 20, 30, 50, 70, 100, 150, 250 ms, `+Inf` |
| Authentication | none |
| Rate limiting | governed by `rateLimiter_http_perf_rate` / `_burst` |
| Routing | prefix handler — any subpath returns the identical payload |

**`tickTime{name="svMain"}` includes resource script execution.** Verified directly:
blocking the main thread from a script for approximately 230 ms twice produced exactly two
observations in the 150–250 ms range of that histogram, against a baseline where 99.8% of
ticks complete under 1 ms.

Its bucket floor of 1 ms independently matches the floor derived from clock resolution
above.

**Consequence.** `/perf/` is treated as a **reference measurement, not a replacement**. The
engine's own tick histogram is ground truth measured from the inside at no cost, so it is
used to validate that this exporter's event-loop-lag proxy tracks reality — a proxy checked
against a reference is a stronger claim than either number alone. That validation holds for
stalls originating on the script thread; it does not cover every stall the server can
suffer, as the HTTP section below records.

It also bounds what this project adds. `/perf/` publishes engine thread tick time and
nothing else: no players, entities, resources, database, events, connection outcomes,
drops, sessions or network quality, no authentication, and no server label for multi-server
deployments. Two smaller points: `tickTime` follows neither Prometheus snake_case naming
nor the base-unit suffix convention despite reporting seconds; and because the endpoint is
unauthenticated on the public game port, every server running this build publishes its tick
timings to anyone who asks.

---

## Memory

[Dokumentumjegyzék](platform-notes.md)
