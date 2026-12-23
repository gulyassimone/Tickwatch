# Design

What tickwatch is, how it is built, and why each part is shaped the way it is.

Every constraint below is a measured property of the runtime rather than a preference. The
measurements are in [`platform-notes.md`](../platform-notes.md) and can be re-run from
[`tools/probe`](https://github.com/gulyassimone/fivem-resource-ci/tree/main/diagnostics/probe); this document states what follows from them.

---

## Goals

Expose the health of a running game server as Prometheus metrics, without becoming part of
the problem being measured.

A game server tick is a deadline. Instrumentation that misses it stops being instrumentation
and becomes load — which is the reason general-purpose exporters fit this class of server
badly. Three properties follow, and they order every decision in this document:

1. **Bounded cost.** Metric writes are O(1) and allocation-free. Collection runs on a fixed
   schedule. Nothing expensive happens on a caller-controlled path.
2. **Bounded cardinality.** Series count is limited by construction, not by convention.
3. **Honest reporting.** The exporter publishes its own overhead, and the documentation states
   what each metric cannot tell you.

### Non-goals

- **Per-resource CPU attribution.** Not implementable on this platform; see the limits below.
- **Replacing the engine's `/perf/` endpoint.** That is used as a reference, not superseded.
- **Log aggregation, tracing, or alerting delivery.** Metrics only; alerting is Grafana's job.
- **Being a framework resource.** No qb-core or ESX dependency, and no third-party code.

---

## Architecture

```
   game server                          collector                monitoring
 ┌──────────────┐                    ┌──────────────┐        ┌──────────────┐
 │  tickwatch   │  GET /metrics      │              │        │              │
 │  (Lua)       │◄───────────────────│  scrape +    │◄───────│  Prometheus  │
 │              │   bearer token     │  fan-in      │        │              │
 │  registry    │                    │              │        └──────┬───────┘
 │  collectors  │                    │  host/PID    │               │
 │  http        │                    │  MySQL       │        ┌──────▼───────┐
 └──────────────┘                    └──────────────┘        │   Grafana    │
        ▲                                                    └──────────────┘
        │ exports API
 ┌──────┴───────┐
 │ any resource │   Observe('db_query', {op='select'}, seconds)
 └──────────────┘
```

The Lua resource is useful on its own and is the first shippable milestone. The collector
exists to gather what a Lua resource **cannot see** — the host process, the database, and
more than one server — not to proxy what it can.

---

## What the platform allows

Six measured limits shape the design. Each links to its measurement.

| Limit | Consequence |
|---|---|
| No interface reports per-resource tick time ([notes](platform-notes-02.md#tick-timing-and-resource-attribution)) | Event-loop lag is used as a proxy for server load. It cannot name the resource that stalled. |
| HTTP handlers run on the main thread, serialized ([notes](platform-notes-05.md#http-handlers)) | Rendering never happens inside a request. |
| A handler stall is invisible to `/perf/` ([notes](platform-notes-05.md#http-handlers)) | The lag proxy observes a class of stall the engine's own histogram cannot. |
| `os.clock` is stock Lua — CPU time on POSIX ([notes](platform-notes-01.md#timing)) | `GetGameTimer()` is the only portable clock. Histograms floor at 1 ms. |
| `collectgarbage('count')` is per-resource ([notes](platform-notes-02.md#memory)) | The memory gauge is the exporter's own heap and is named to say so. |
| Enumerator cost follows total entity population ([notes](platform-notes-03.md#entities)) | The three enumerators are batched into one pass on the normal schedule. |

---

## The Lua exporter

```
fxmanifest.lua
config.lua              convar reading and validation
server/
  registry.lua          metric primitives + exposition renderer
  collectors.lua        built-in collectors
  http.lua              /metrics, /health, auth, serving model
  exports.lua           public API for other resources
tests/                  wasmoon suite, run under Node
```

### Registry

Counter, Gauge and Histogram implemented from scratch. No dependencies.

- Prometheus text exposition v0.0.4, served as
  `text/plain; version=0.0.4; charset=utf-8`.
- Every metric emits `# HELP` and `# TYPE`.
- Label values escaped for `\`, `"` and newline.
- Label sets keyed by a sorted, serialized string built **once per unique set** and cached.
  The key is never rebuilt on a write.

**Histograms are cumulative.** Each `_bucket{le="X"}` counts every observation where
`value <= X`, not the observations falling between this bound and the previous one. Buckets
ascend and end with `le="+Inf"`, which equals `_count`. `_sum` and `_count` are both emitted.

> This is the most common defect in a hand-written histogram and no exposition linter
> catches it — a non-cumulative histogram is *valid* text. It fails silently at query time,
> when `histogram_quantile()` returns wrong percentiles. It is a required test case.

That claim is now checked rather than asserted. Fed to `promtool check metrics` v3.13.2:

```
h_bucket{le="1"} 5      # buckets going BACKWARDS
h_bucket{le="2"} 3
h_bucket{le="+Inf"} 8
```

`exit 0`, no output. The same tool exits 3 on a counter missing a `_total` suffix, so it is
looking — it simply has no opinion about whether buckets are cumulative. Nothing between a
hand-written histogram and a wrong percentile except a test, which is why the suite asserts
monotonicity and `+Inf == _count` and why `probe collect` re-checks it on the wire.

**Bucket bounds are constants.** The default ladder is floored at 1 ms:

```
0.001, 0.002, 0.005, 0.01, 0.02, 0.05, 0.1, 0.25, 0.5, 1
```

The floor is a property of the timing interface rather than of the host — `GetGameTimer`
returns integer milliseconds everywhere — so no per-host configuration or runtime
measurement is needed. Confirmed on Windows and Linux against the same build.

**That default is for code durations, and three metrics do not measure one.** A ladder is only
useful where the data is, so each of these declares its own:

| metric | ladder | why the default is wrong for it |
|---|---|---|
| `fivem_server_tick_interval_seconds` | 0.033 → 5, bracketing 50 ms | a `Wait(0)` thread wakes once per frame and the runtime frames at **20 Hz**, so the floor is ~50 ms, not 1 ms ([notes](platform-notes-02.md#a-wait0-thread-wakes-at-20-hz-so-the-tick-metric-floors-at-50-ms)) |
| `fivem_player_ping_seconds` | 0.01 → 1 | a network round trip: three default buckets sit below what the source can report |
| `fivem_player_session_duration_seconds` | 60 → 28800 | minutes to hours; every session would land in the overflow slot |

The tick ladder is the one that was wrong first, and it was wrong twice. Under the default
bounds a live server put 1,951 of 2,699 samples under `le="0.05"` and all the rest in the one
bucket above, with the bottom five bounds uncrossable — a percentile of the bucket boundary
rather than of the server. The replacement spread the upper bounds across nameable frame rates
and, because 20 Hz is itself a nameable frame rate, kept `0.05` as a bound. The healthy
distribution went on pressing against a bucket edge, and `histogram_quantile` went on
interpolating downward out of it: **p50 read 45.3 ms for a metric that cannot go below 50.**

That is not a rounding complaint. It is the failure mode this project exists to describe,
sitting in the project's own flagship metric, past a comment that had already diagnosed it and
a note that had explicitly rationalised it as acceptable coarseness. The rule now is that **no
bound sits on the value the mass is expected to occupy**; `0.045` and `0.055` bracket the
baseline, and `0.15`/`0.5` stay exact because alerts should fire at the numbers they state.
Re-measured over 4,897 frames, p50 is 50.0 ms against a 50.3 ms mean.

The regression is pinned in two places — `tests/collectors.test.mjs` asserts no bound falls on
the frame period, and `tickwatch.test.yml` asserts the p50 the rules return. Both were checked
against the old ladder first and both fail on it, which is the only thing that makes them worth
having.

**Table allocation.** Values on this runtime are 32 bytes, twice what stock-Lua reasoning
predicts, and a table never releases array capacity once grown. Registry tables are presized
with `table.create(narray, nhash)` (both arguments required), and memory is budgeted against
the **peak** series count ever observed rather than the live count.

[Dokumentumjegyzék](design.md)
