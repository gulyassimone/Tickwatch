## Cardinality

Series count is bounded by construction.

- Never labelled by player id, citizen id, license, IP address, or any other unbounded string.
- Free text is normalised to a fixed enum before becoming a label.
- Each metric caps unique series. Past the cap the write is dropped and
  `tickwatch_series_dropped_total` increments, so the loss is visible rather than silent.

The cap default is set from a **measured** per-series byte cost rather than a round number.

**The cap is order-dependent and is a memory guard, not a sampling strategy.** The first N
label sets observed win, and which ones those are can differ between restarts. A capped metric
shows the first N series seen, not a representative sample. Documented in the README so a
partial series set is never read as complete.

---

## Security model

The endpoint sits on the public game port. That is the starting condition, not a choice.

- **Bearer token auth**, token from a convar. Refuse to serve if unset.
- **Set it with `set`.** `sets` publishes it in the unauthenticated `/info.json`; `setr`
  broadcasts it to every connecting client.
- **Only one of those two mistakes is detectable.** A `sets` token is caught by the startup
  `/info.json` fetch. A `setr` token is undetectable from a server script — no native under
  sixteen candidate names exposes the flag, and the command registry entries are identical
  across all three verbs. The README says this plainly rather than implying the check is
  complete.
- **Plaintext HTTP.** Put it behind a reverse proxy or firewall rule for anything real.

Worth stating as context rather than excuse: a stock server of this build already publishes
its Cfx license token and its engine tick timings unauthenticated on the same port. A metrics
endpoint is not the first thing that port exposes.

---

## Collector sidecar

A separate Node/TypeScript service. It collects what Lua cannot see.

- Scrapes N game servers with auth, timeouts and retries, and re-exposes a unified endpoint
  with a `server` label — one Prometheus target for a whole fleet.
- **Host and process metrics** per FXServer PID: CPU%, RSS, thread count, file descriptors.
- **MySQL metrics** over its own connection: pool saturation, `SHOW GLOBAL STATUS`, slow
  queries, table sizes.
- Optionally scrapes each server's `/perf/`, respecting `rateLimiter_http_perf_rate`, so the
  engine's own tick histogram sits beside the exporter's proxy on one dashboard.
- Per-target `up`, `scrape_duration_seconds`, `scrape_error_total`.

Stack: TypeScript, `prom-client`, `mysql2`, `pidusage`, `zod` for config validated at boot,
`vitest`, multi-stage Dockerfile. Configuration from environment, failing fast with a readable
error.

---

## Dashboards

Provisioned as JSON, never clicked in by hand.

1. **Server health** — tick interval p50/p95/p99, players, uptime, resource states.
2. **Performance** — event-loop lag heatmap, DB latency, entity counts, memory.
3. **Player flow** — connections, join success rate, drops by reason, session duration, ping.

Recording rules for the percentiles, and at least three alert rules: sustained high tick-lag
p99, high DB p95, and a player drop-rate spike. `docker compose up` must produce working
dashboards with no manual setup.

---

## Load harness

A dev-only resource generating synthetic in-server load: entity spawn/despawn, N events/sec,
N queries/sec, all configurable. Its purpose is to prove the metrics respond under stress and
to capture dashboard screenshots at load.

`CreateVehicleServerSetter` and `CreatePed` work with no client connected; `CreateVehicle` and
`CreateObject` do not. Distinguishing "no handle", "handle but nothing created" and "created
then reaped" needs two existence checks per attempt.

**This is synthetic in-server load, not N real connected clients**, and the README says so.
An inflated claim is worse than a modest true one.

---

## Testing

`tests/` runs the real `server/*.lua` under a wasmoon VM in Node.

Required cases:

- Exposition output parses and matches golden files
- **Histogram buckets are cumulative** — bounds monotonically non-decreasing, `le="+Inf"`
  equals `_count`
- Label escaping for `\`, `"`, newline
- Label-set key caching — the same labels in a different order produce one series, not two
- Cardinality cap trips at the limit and increments the drop counter
- Drop-reason normalisation maps unknown text to `other`
- `Register` / `Inc` / `Observe` reject unregistered names

Harness notes: stubs return `undefined`, never `null`, which crashes crossing into Lua; the
loader rewrites `?.` before loading; test files are run directly, because `node --test <dir>`
glob-expands bracket paths and resolves wrong.

### Benchmarking rule

Two acceptance criteria are comparisons — request-path time at 500 series, and the tick
distribution with the exporter running versus without. **Session-to-session variance on this
platform is ~15%, larger than either effect.** Both halves of both comparisons must come from
one server session, as a median of N trials with the spread reported. This rule already
invalidated a finding once.

---

## Milestones

| | Deliverable | Done when |
|---|---|---|
| **v0.1.0** | Lua exporter | Valid exposition; passes `promtool check metrics`; Prometheus scrapes with zero parse errors; `histogram_quantile()` returns plausible percentiles; request path under 2 ms at 500 series; tick distribution statistically unchanged; test suite green — **all met, see below** |
| **v0.2.0** | Dashboards | `docker compose up` yields working dashboards against a live server |
| **v0.3.0** | Collector | Fleet scraping, host and MySQL metrics, alerting |
| **v0.4.0** | Load harness | Benchmark table and screenshots under load in the README |

Order is deliberate: dashboards come before the collector, because dashboards prove the
metrics are useful while the collector only makes them scale. If time runs short, the
collector is what gets cut — the exporter and dashboards are already a complete piece.

### v0.1.0 acceptance, measured

Against the qb framework test server, FXServer v1.0.0.32561, Prometheus and promtool 3.13.2.

| criterion | result |
|---|---|
| valid exposition | parses; `+Inf == _count` re-checked on the wire by `probe collect` |
| `promtool check metrics` | **exit 0, no output**, at both 113 and 563 series |
| Prometheus scrapes, zero parse errors | target `up`, `lastError` empty, 601 samples per scrape, 1.01 ms scrape duration |
| `histogram_quantile()` plausible | tick p50 **50.0 ms** against a 50.3 ms mean and a 50 ms floor, over 4,897 frames |
| request path under 2 ms at 500 series | 563 series, 31.6 KB payload: 20 sequential scrapes **1.28–2.02 ms**, median 1.40; 8 concurrent 1.22–1.70 ms |
| tick distribution unchanged | **−0.01 ± 0.04 ms**, or −0.02% of a frame. Control/treatment/control below |
| test suite green | 176 tests, 0 failures |

**The request-path criterion is met with one qualification worth stating**: 19 of 20 sequential
scrapes came in under 2 ms and one landed at 2.02 ms. The number to hold onto is the median of
1.40 ms, and that the payload nearly tripling from 9.6 KB to 31.6 KB barely moved it — the
handler sends a string somebody else built, so the cost is connection setup rather than
content.

**The tick comparison, in one session, control–treatment–control:**

| phase | mean | n | tail |
|---|---|---|---|
| control A, exporter stopped | 50.30 ± 0.03 ms | 597 | p99 52, max 57 |
| treatment, exporter running | 50.29 ± 0.02 ms | 597 | p99 52, max 52 |
| control B, exporter stopped | 50.31 ± 0.03 ms | 597 | p99 52, max 52 |

Measured from the probe's own `Wait(0)` thread, which is present in all three phases so its own
cost cancels. The second control is what makes this readable: a server drifts over minutes, and
a two-phase test cannot separate drift from effect. Here the two controls agree to 0.00 ms
while the treatment sits 0.01 ms below both — an order of magnitude inside the uncertainty.
Reproduce with `probe tickimpact`.

---

[Dokumentumjegyzék](design.md)
