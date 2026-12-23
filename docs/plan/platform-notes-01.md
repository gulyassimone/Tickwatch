# Platform notes

Observed behaviour of the FXServer runtime, and the design decisions that follow from it.

Several of the platform's characteristics are undocumented, and at least one contradicts
the reference documentation for the language it exposes. Each note below records what was
measured, how, and what changed in the exporter as a result. Findings are build-specific;
the build they were taken against is recorded below.

**Every table here can be re-run.** The measurement apparatus is checked in at
[`tools/probe`](https://github.com/gulyassimone/fivem-resource-ci/tree/main/diagnostics/probe), along with which probe reproduces which section and the
caveats that apply to reading its output — chief among them that figures from two different
server sessions are not comparable, which is a larger effect than most of what is measured
below.

## Environment

Most findings below were taken on Windows. Where a result could plausibly be a property
of the host rather than of FXServer, it was re-measured on Linux against **the same build
number**, so that a difference between the two columns is the platform and not a version
change.

| | Windows | Linux |
|---|---|---|
| FXServer build | `FXServer-master SERVER v1.0.0.32561 win32` | `FXServer-master v1.0.0.32561 linux` |
| Lua runtime | LuaGLM 5.4 (`_VERSION`) | LuaGLM 5.4 |
| C library | MSVC CRT | musl (`libc.musl-x86_64.so.1`) |
| Game build | 2944 | — |
| OneSync | enabled | off |
| Host OS | Windows 11 (build 26200) | kernel 6.18.33.1, clocksource `tsc` |
| Server | QBCore, 8 slots, MariaDB via oxmysql | bare server, probe resource only |
| Measured | 2026-08-14 | 2026-08-14 |

The Linux column is the official `build_proot_linux` artifact of build 32561 running in a
container on a WSL2 kernel. That is a real kernel rather than an emulation layer, so the
`clock_gettime` path the measurements depend on is genuine. Only the timing section has
been re-measured there so far; everything else is Windows-only and says so.

---

## Timing

Three clock sources are available to a server-side script:

| source | type | unit | epoch |
|---|---|---|---|
| `GetGameTimer()` | integer | milliseconds | server start |
| `os.clock()` | float | seconds | process start |
| `os.time()` | integer | seconds | unix |

`os.time()` has one-second resolution and cannot express any duration this exporter
measures. It is unused.

### `os.clock()` is stock Lua, so it measures something different on each platform

Standard C defines `clock()` as processor time. Microsoft's C runtime does not follow that
— it returns wall-clock time elapsed since process start. Standard Lua's `os.clock()` is a
thin wrapper over `clock()`, and **FXServer does not replace it**:

- `libcitizen-scripting-lua.so` imports `clock` as an undefined symbol and defines no
  replacement of its own
- the `os` library registration table inside that binary is stock loslib, unmodified —
  `clock, date, difftime, exit, getenv, remove, rename, setlocale, time, tmpname`
- nothing under `citizen/` assigns to the `os` table from Lua

So the meaning of `os.clock()` is inherited from the platform C library, and the same call
is a different clock on each host:

| | Windows | Linux |
|---|---|---|
| what it reports | wall-clock since process start | **process CPU time** |
| resolution | 1 ms | 1 µs |
| cost per call | 55 ns | **1,444 ns** |

On Windows, over a window in which the process consumed 267.9 s of CPU against 5072.2 s of
wall time, `os.clock()` read 5006.686 — tracking wall, not CPU. Had it been CPU time it
would have reported roughly 268. `GetGameTimer() / 1000` read 5005.687 at the same moment,
a constant ~1 s offset consistent with the gap between process start and Lua state
initialisation.

On Linux the same question needs a third observer. C `clock()` is process-*wide*, and
FXServer's other engine threads keep consuming CPU while a script thread waits, so a CPU
clock still advances across an idle window. Both answers predict some number between zero
and the interval, and "is it near zero" has no principled threshold. Two references bracket
the same 5-second idle wait instead:

| observer | reading |
|---|---|
| `GetGameTimer` — known wall time | 5.002 s |
| `os.clock` | 0.114 s |
| `/proc/<pid>/stat` utime+stime — the process's own CPU accounting | 0.110 s |

`os.clock` tracks the CPU counter to within 4% and is wrong about wall time by a factor of
44. The server was genuinely 2.2% busy during the wait, which is exactly why the weaker
test would not have settled it.

**Why this matters.** A CPU clock cannot observe time spent *waiting*. A database query
blocked on a socket consumes almost no CPU, so on a Linux host `os.clock()` reports
near-zero latency for precisely the operations this exporter exists to measure. Nearly
every metric of interest here — query latency, HTTP round-trips, event handler duration —
is dominated by waiting rather than computation.

**Consequence.** `os.clock()` is not used. It is not a portable clock, and on Linux it is
also 16× more expensive than the alternative, because `CLOCK_PROCESS_CPUTIME_ID` is a real
system call rather than a vDSO read.

The reverse of this finding is worth stating too: on Linux `os.clock()` is a genuine
process-CPU-time source, which is what conventional exporters publish as
`process_cpu_seconds_total`. It is not that on Windows, so that metric is not implementable
portably from Lua either.

### `GetGameTimer()` resolves to 1 ms, on both platforms

Resolution — the smallest interval a clock can express — was measured by reading the clock
in a tight loop, discarding zero deltas, and taking the minimum of the remainder. The count
of non-zero deltas cross-checks the result: if the minimum really is the tick size, the
number of ticks observed must equal the elapsed time divided by it.

| host | min non-zero delta | ticks observed | elapsed | cost per call |
|---|---|---|---|---|
| Windows | 0.001 s | 229 | 0.229 s | 115 ns |
| Linux, trial 1 | 0.001 s | 196 | 0.196 s | 98 ns |
| Linux, trial 2 | 0.001 s | 180 | 0.180 s | 90 ns |
| Linux, trial 3 | 0.001 s | 174 | 0.174 s | 87 ns |

Every cross-check holds exactly — 229 ticks across 229 ms, 196 across 196, 180 across 180,
174 across 174. One tick per millisecond, none missed or double-counted. The three Linux
trials ran back to back inside one server session, because figures from two sessions are not
comparable; the per-call costs across the two *platforms* are for that reason indicative
only, while the resolution is an exact quantization boundary rather than an average.

The Windows figure is notably *not* that platform's default timer granularity of ~15.6 ms,
so the process runs with a raised timer resolution — which left open whether the 1 ms floor
was FXServer truncating in its own code or an artifact of a Windows timer API. The Linux run
settles it, and the host's clocksource is what makes it a control rather than a coincidence:
it is `tsc`, so nanosecond-class resolution was available to the operating system, and
FXServer quantized to exactly 1 ms anyway.

The simpler statement is stronger still. `GetGameTimer()` returns integer milliseconds, so
the 1 ms floor is a property of the interface rather than of any host. The measurements add
that it is not *coarser* than its own unit on either platform, which was the open question.

`GetGameTimer()` is **not** frame-latched: it advances every millisecond independently of
the server tick, rather than updating once per frame.

### `GetGameTimer()` is the timing source used

It is the only one of the three that measures elapsed time everywhere the exporter might
run. `os.time()` cannot express the durations involved, and `os.clock()` is a CPU clock on
Linux, as recorded above.

**Per-operation instrumentation is affordable.** Timing an operation costs two clock reads,
roughly 180–230 ns depending on host. Against a 500 µs database query that is under 0.05%
overhead, so the exported timer API can wrap individual queries and event handlers without
measurably perturbing them.

**Histogram buckets are floored at 1 ms, on every platform.** Bucket bounds of 1, 2 and 5 ms
correspond to one, two and five ticks and are all resolvable. Nothing below 1 ms is
meaningful and no bucket is defined there. Because that floor follows from the timing source
being an integer-millisecond interface rather than from a property of the host, bucket bounds
are fixed constants and need no per-host configuration or runtime measurement.

**Durations under 1 ms are indistinguishable from one another.** A 0.1 ms and a 0.9 ms
operation both record as 0 or 1 ms, depending only on where the operation fell relative to a
tick boundary. Quantization cancels in the mean, so `_sum / _count` remains approximately
correct for sub-millisecond work, but low-end percentiles derived from it do not. Fast local
queries should be read as an average, not a distribution.

**The clock a script gets is not the same on every host, even where the resolution is.**
The 1 ms floor holds on both platforms measured, but the section above shows `os.clock()`
changing meaning, resolution and cost between them while `GetGameTimer()` did not. A timing
claim on this platform is only as portable as the source it was taken from, and the two
available sources differ on exactly that point.

[Dokumentumjegyzék](platform-notes.md)
