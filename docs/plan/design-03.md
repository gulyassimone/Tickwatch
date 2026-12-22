### Public API

```lua
exports['tickwatch']:Register({ name, type, help, labels, buckets })
exports['tickwatch']:IsRegistered(name)
exports['tickwatch']:Inc(name, labels, value)
exports['tickwatch']:Set(name, labels, value)
exports['tickwatch']:Observe(name, labels, seconds)
exports['tickwatch']:ObserveSince(name, labels, gameTimerReading)
exports['tickwatch']:Event(name, seconds)
exports['tickwatch']:Query(op, status, seconds)
```

Unregistered names are rejected, never silently created — a typo must fail rather than create
a near-duplicate series that is never graphed and consumes a slot under the cap.

**And one thing that is deliberately not an export.** `shared/timed.lua` wraps a function so
every call to it is observed, and it is loaded into the *calling* resource through
`server_scripts { '@tickwatch/shared/timed.lua' }` rather than reached across the boundary.

It exists because hand-written timing is wrong by default: every early return and every error
between the clock read and the `ObserveSince` skips the observation, and the error path is
usually the slow path. A histogram that drops its slow cases reports a healthy p99 for a broken
system, which is the exact failure this project is about.

It is not an export because the boundary measurements rule it out. A crossing costs ~8 µs and
1,651 B in the caller's heap; a function returned across it arrives as a callable-table proxy
costing 6.3 µs per call; and **errors do not cross at all**, so an exported wrapper could not
re-raise the caller's exception and would swallow it instead. Roughly 14 µs of overhead per call
and broken error propagation, against a local `pcall` that costs nothing extra and crosses the
boundary exactly once per observation — the same as writing the timing by hand, which is the
version it replaces. This is the third API decision the export-boundary measurement has made,
after the removal of `StartTimer`/`StopTimer` and the choice to count rejected writes rather
than raise on them.

**A rejected write returns `false`; it does not raise.** An export call runs inside somebody
else's function, on the main thread, in production. A tool that can take down the resource it
observes is worse than one whose graph stays flat, so a refusal is made loud in the two places
that cannot hurt the caller: the console, once per distinct mistake, and
`tickwatch_export_errors_total`. `Register` is the exception and raises — a declaration is a
startup-time statement made once by a developer who is looking at it.

**There is no `StartTimer`, and this spec called for one twice.** Both versions were removed by
measurement.

A closure returned across the export boundary *does* survive — the runtime proxies it by
reference, and it arrives as a callable table, the same shape `res.send` has. Calling that
proxy costs **6.3 µs** against single-digit nanoseconds for a local closure. A stopwatch whose
stop button is a round trip is not a stopwatch.

Returning a plain number instead fixed that and left something worse: an export call costs
~8 µs, and `StartTimer` would have spent it calling `GetGameTimer()`, which the caller can do
in its own state for **0.10 µs**. So the clock reading is the caller's, and `ObserveSince` does
the part that is worth a boundary crossing — converting to seconds, which is the unit mistake
that otherwise produces a histogram wrong by a factor of a thousand and entirely plausible.

**What instrumentation costs, measured across the boundary from another resource:**

| | |
|---|---|
| any export call | **~8 µs**, differences between call shapes inside the run-to-run spread |
| allocation per labelled call | **1,651 B**, in the *caller's* heap |
| the same write inside tickwatch | ~0.26 µs |
| `GetGameTimer()` locally, for comparison | 0.10 µs |

Against a 500 µs database query that is under 2%, so timing queries and event handlers is
affordable. It is forty times what the write costs internally, though, and the allocation lands
in the caller's own heap — so anything running thousands of times a second should be counted,
not timed. `Event` and `Query` exist for exactly this reason: each does two registry writes
behind one boundary crossing.
([notes](platform-notes-06.md#what-an-export-call-costs))

---

## Metric catalog

Namespaced `fivem_` for the server being measured, `tickwatch_` for the exporter itself. Base
units only — seconds and bytes. Counters end `_total`.

### The server

| Metric | Type | Labels | Source |
|---|---|---|---|
| `fivem_server_up` | gauge | — | constant 1 |
| `fivem_server_uptime_seconds` | gauge | — | `GetGameTimer()`, which is process uptime |
| `fivem_server_info` | gauge | `version`, `gamename` | value 1, info pattern |
| `fivem_server_tick_interval_seconds` | histogram | — | event-loop lag |
| `fivem_players_connected` | gauge | — | player count |
| `fivem_players_max` | gauge | — | `sv_maxclients` |
| `fivem_player_ping_seconds` | histogram | — | sampled in the players pass |
| `fivem_player_connections_total` | counter | `result` | see below |
| `fivem_player_drops_total` | counter | `reason` | normalised enum |
| `fivem_player_session_duration_seconds` | histogram | — | on drop |
| `fivem_entities` | gauge | `type` | `ped` / `vehicle` / `object` |
| `fivem_resource_up` | gauge | `resource` | `GetResourceState` |
| `fivem_events_total` | counter | `event` | push API |
| `fivem_event_duration_seconds` | histogram | `event` | push API |
| `fivem_db_queries_total` | counter | `op`, `status` | push API |
| `fivem_db_query_duration_seconds` | histogram | `op` | push API |

### The exporter

Kept visually separate because it describes the tool, not the server.

| Metric | Type | Labels | Source |
|---|---|---|---|
| `tickwatch_render_duration_seconds` | histogram | — | exposition render wall-time |
| `tickwatch_cache_age_seconds` | gauge | — | staleness of the payload the previous scrape got |
| `tickwatch_scrapes_total` | counter | `result` | `served` / `deferred` / `dropped` / `unauthorized` |
| `tickwatch_series_dropped_total` | counter | `metric` | cardinality guard |
| `tickwatch_lua_memory_bytes` | gauge | — | `collectgarbage('count') * 1024` |
| `tickwatch_collector_overhead_seconds` | histogram | — | cost of the tick collector |

`tickwatch_render_duration_seconds` is a histogram rather than a gauge because a gauge of a
sub-millisecond quantity read through a 1 ms clock reports 0 almost always and 1 ms
occasionally, which is noise. It dithers the same way the overhead metric below does, and
unlike that one its buckets earn their place on a large registry: render cost grows with the
series count and crosses the clock floor well before the cap.

`tickwatch_collector_overhead_seconds` is the one metric in the catalog whose **buckets carry
nothing**, and the help text says so. It measures the tick collector's own work with a clock
that resolves to 1 ms against a quantity around a microsecond, so every individual sample is 0
and occasionally 1 ms — whenever the work happens to straddle a tick boundary. That makes the
distribution meaningless and the mean correct: a boundary is crossed in proportion to the time
taken, so `_sum / _count` converges on the real figure over a long window. It is read as a
ratio, never per sample.

The cost is also sampled rather than measured every frame — one frame in 32. Measuring each
one would double the work being measured, and the quantity is stationary, so a subsample
estimates it just as well.

`tickwatch_lua_memory_bytes` is **this resource's heap**, not the server's. No interface
exposes another resource's memory. It is published raw rather than smoothed: a forced
collection at scrape time would be a stall the exporter itself causes, and the sawtooth
carries information — the trough is live-set size, so a rising trough is a leak while a rising
peak alone is not.

### Connection counting

`playerConnecting` fires *before* deferrals resolve, so counting a join there is wrong — a
player can be deferred then rejected, or drop during loading.

- `playerConnecting` → `result="attempted"` (the denominator)
- `playerJoining` → `result="joined"`

Join success rate is `joined / attempted`, and rejections are the difference.

**There is deliberately no `rejected` series.** A deferral is owned by the resource that
registered it, and the only way to observe its rejection from outside would be to replace a
method on the `deferrals` object that other resources are also holding — which changes whether
players can join somebody's server if the handler ordering is not what was assumed. An
exporter is not entitled to that risk. The number is recoverable by subtraction, and the
exporter does not claim to have watched the event happen.

### Drop reasons

`DropPlayer(src, reason)` takes free text, so reasons are unbounded and cannot be a label raw.
Normalised to a fixed enum before use:

`timeout` | `kicked` | `banned` | `quit` | `crashed` | `server_shutdown` | `other`

Anything unmatched becomes `other`. The raw string is never passed through.

### Deliberately excluded

**`GetPlayerPeerStatistics`.** Measured; the enum has eight members and index 3 is RTT — but
it equals `GetPlayerPing` exactly at every sample, so it adds nothing. Its only new
information is packet loss, whose scale could not be verified: every attempt to establish a
dose-response against a known impairment dropped the client. The counters are also lagged
smoothed estimates, roughly one 5-second throttle interval behind. Revisit when there is a rig
that can impair a link without ending the session.

---

[Dokumentumjegyzék](design.md)
