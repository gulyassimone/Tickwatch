## Players and resources

The remaining collector inputs. Each of these was read off a running server before anything
was written against it, because three of this runtime's return shapes have already turned out
to be different from what the Lua idiom assumes, and none of the three raised an error.

### What each one returns

Measured on an idle server holding 100 resources. `type:value`, as the probe prints it.

| call | returns | note |
|---|---|---|
| `GetConvar('version', ...)` | `string` — `FXServer-master SERVER v1.0.0.32561 win32` | the whole build string |
| `GetConvar('gamename', ...)` | the default | empty on this build; `/info.json` has it |
| `GetGameTimer()` | `number` — 11128 | milliseconds since the process started |
| `GetNumPlayerIndices()` | `number` — 0 | |
| `GetPlayers()` | `table`, `#` 0 | element type unmeasurable with no client |
| `GetPlayerFromIndex(0)` | `nil` | with no player connected, so the base is undetermined |
| `GetConvarInt('sv_maxclients', -1)` | `number` — 8 | reads correctly through the typed accessor |
| `GetPlayerPing(65535)` | `number` — **0** | no such player, and no error |
| `GetPlayerName(65535)` | `nil` | |
| `GetNumResources()` | `number` — 100 | |
| `GetResourceByFindIndex(-1)` | `nil` | |
| `GetResourceByFindIndex(0)` | `string` — the first resource | **zero-based** |
| `GetResourceByFindIndex(100)` | `nil` | one past the end |
| `GetResourceState(name)` | `string` — `started` / `stopped` | 84 and 16 of the 100 |
| `GetResourceState('nonexistent')` | `string` — `missing` | |

### `GetGameTimer()` is uptime, so the exporter does not keep a start stamp

Read 11.1 s and 33.8 s into two server sessions whose launch times were known. That makes
`fivem_server_uptime_seconds` a direct division rather than a delta against a stamp taken when
the resource started, which means it reports the *server's* uptime and survives a restart of
the exporter.

Its behaviour past 24.8 days is unverified — that is where a signed 32-bit millisecond counter
would wrap — so every difference taken from it in the exporter is guarded against going
negative, and a negative delta is dropped rather than observed.

### `GetPlayerPing` answers for a player who is not there

It returns `0` for a source that names nobody, for a number and a string argument alike, and
does not raise. Two consequences, and only one of them is convenient.

The ping loop needs no `pcall` around each iteration: a player who disconnects between the
enumeration and the read cannot take the pass down.

But `0` is the runtime's "no answer" and is indistinguishable from a genuine zero ping. Left
in, every departing player and every player who has not completed a round trip yet piles into
the lowest bucket and drags every percentile toward the floor. **The exporter observes a ping
only when it is above zero**, and the only real value that costs is a loopback client.

### The resource list is zero-based

`GetResourceByFindIndex(0)` returns the first resource and index `-1` returns nil, so the walk
runs `0` to `n-1`. It is the only loop in the exporter that does not start at 1. A 1-based
loop drops the first resource and reads one past the end, and both failures are silent — the
metric is simply short by one series that nobody was looking for.

`fivem_resource_up` therefore tests for the one state that means up rather than listing the
states that mean down. `started` and `stopped` are what a real list produces and `missing` is
what a name that is not a resource returns; the transitional states are documented but were
not observed. A state this build has never produced reads as down, which is the safe direction
for an up gauge.

### What a collector pass costs

Every pass, run against the shipping `server/collectors.lua` loaded out of the tickwatch
resource, on an idle server with 100 resources. Median of 5, and bytes measured with the
collector paused so nothing is reclaimed underneath the count.

| pass | cost | allocates | what it does |
|---|---|---|---|
| self | 0.5 µs | 0 B | uptime and own heap |
| players | 1.1 µs | 56 B | one `GetPlayers()` table header, empty server |
| entities | 2.2 µs | 456 B | three enumerators, empty server |
| resources | 67.9 µs | 0 B | 100 index reads, 100 state reads, 100 series writes |
| render | 69.3 µs | — | 113 series, 194 lines, 9,795 bytes |

The resource pass is the only one whose cost grows with something an operator controls. Its
native reads alone were ~0.3 µs per resource in a separate session, and 100 reused-table
writes cost 25.7 µs in this one, which puts the split at roughly half native reads and half
registry writes. Quoted to one significant figure, and the two halves are not from the same
session — see the between-session caveat under Entities.

At the default 30-second interval, 67.9 µs is 0.0002% of one core. A server with 500 resources
extrapolates to ~0.34 ms per pass, which is still under the 1 ms the timing source can even
resolve.

The pass allocates nothing, which is not obvious: it builds 100 resource names and 100 state
strings per pass. Both are short strings the runtime interns, so a repeat pass produces no new
objects. 200 passes retained −64 B, which is zero plus measurement noise.

Reproduce with `probe sources` and `probe collect`. Both need the tickwatch resource present.

---

## HTTP handlers

`SetHttpHandler` registers a handler served under `/<resource>/` on the game port. It is the
only route by which a script can serve HTTP, and so the only way to expose a scrape endpoint
from inside the server.

### Handlers run on the main thread

Three independent measurements agree, taken across a 200 ms busy-block inside the handler
and compared against an idle window of comparable length:

| measurement | idle | during the block |
|---|---|---|
| script frame counter | advances every tick | **0 frames** |
| `svMain` ticks recorded | 6 | **1** |
| `svSync` / `svNetwork` ticks | 39 / 32 | 29 / 24 |

Only `svMain` starves. The other two engine threads tick at their normal rate throughout,
which rules out a general server-wide pause and localises the stall to the main thread.
Four concurrent requests against the same blocking handler completed in 836 ms — serialized,
and confirmed from inside by an entry/exit counter that never exceeded one.

**Consequence.** Work done inside a handler is a server stall, at a rate chosen by whoever
is making the requests. For a metrics endpoint that is an unusual exposure: scrapes are
pulls, so the scrape rate is external input rather than a property of the exporter.

### A stall inside a handler is invisible to `/perf/`

Across that same 200 ms stall, `tickTime_sum{name="svMain"}` increased by **zero**. Not a
long observation in a high bucket — no observation at all.

The contrast with script execution is the finding. Blocking for a comparable 230 ms from a
script produced exactly two observations in the 150–250 ms range of that same histogram, as
recorded above. Same thread, same duration, recorded in one case and absent in the other:
the engine stops ticking rather than recording a long tick, so time spent in a handler falls
outside the region `tickTime` brackets.

**Consequence.** `/perf/` is a reference for script-thread stalls specifically, and an
exporter's own serving path sits in its blind spot. A slow handler degrades the server in a
way the engine's own instrumentation does not show.

It also inverts the relationship between the two measurements. During that stall the script
scheduler was frozen, so an event-loop-lag metric registers the full 200 ms. The proxy is
not a degraded substitute for the reference — it observes a class of stall the reference
cannot see.

#### Both instruments, read at once

The above was measured one instrument at a time. Repeated as a paired experiment, with
Prometheus scraping both `/tickwatch/metrics` and `/perf/`, and ten 200 ms handler blocks
fired between two snapshots:

| | delta across the window |
|---|---|
| `fivem_server_tick_interval_seconds`, bucket `(0.15, 0.25]` | **+10 observations** |
| `tickTime{name="svMain"}`, every bucket above 10 ms | **+0 observations** |

Ten stalls, ten observations, none of them seen by the reference.

**The control matters more than the result.** "Nothing above 10 ms" is also what a cached or
static endpoint returns, so `/perf/` was checked for liveness across the same window:
`tickTime_count{name="svMain"}` advanced by **172** and `tickTime_sum{name="svMain"}` by
**0.033 s**. The endpoint was awake and counting. Had it seen the blocks, that sum would have
risen by roughly 2.0 s — sixty times what it recorded. The engine was ticking, measuring, and
reporting 33 ms of work while the server was frozen for two seconds.

This is the clearest statement of what the exporter adds over the endpoint the engine already
publishes, and it is worth stating precisely: **it is not a better measurement of the same
thing.** `tickTime` measures work inside a frame — 0.176 ms mean, p99 0.99 ms on an idle
server. The lag proxy measures the gap between frames — 50.26 ms mean, p99 54.9 ms. On a
healthy server they differ by ~285x, because the server works briefly and then sleeps to hold
20 Hz. They are answers to different questions, and only one of them noticed the freeze.

[Dokumentumjegyzék](platform-notes.md)
