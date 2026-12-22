### `collectgarbage('count')` reports one resource's heap, not the server's

`collectgarbage('count')` returns the memory tracked by a single `lua_State`. For an
exporter the question is which state that is — its own, or one shared by every Lua resource
on the server. The difference decides whether the resulting metric is a footnote about the
exporter or a genuine measure of server health.

It cannot be answered from inside one resource. Allocating there and watching that
resource's own count rise is equally consistent with both answers. A second resource was
added purely as a control, so that one heap could be grown while both were read:

| | resource A | resource B (control) |
|---|---|---|
| baseline | 230,093 B | 211,330 B |
| after a 1,000,000-element table in A | 33,784,581 B | 211,330 B |
| delta | +33,554,488 B | **0 B** |

Exactly zero, and three controls support it. Dropping the reference returned A to baseline
to the byte, so the rise was the allocation rather than unrelated drift. Ten cross-resource
reads moved either heap by under 300 bytes, so the measurement apparatus is not the signal.
And reading B's heap from inside B agreed with reading it across the resource boundary to
within 9 bytes, so the boundary crossing does not distort the number.

**Consequence.** `fivem_exporter_lua_memory_bytes` is the exporter's own heap, and is named
to say so. No interface exposes another resource's memory, so server-wide Lua memory is not
implementable on this platform — the same boundary that blocks per-resource tick time
above. FXServer gives a resource no observability into any other resource, in either
dimension.

### The gauge is published raw, not smoothed

A Lua heap gauge sawtooths: it climbs as garbage accumulates and drops on each collection.
Forcing a full collection at scrape time would flatten it, and the exporter deliberately
does not.

- A full collection is a stall the exporter itself causes. It would be manufacturing
  exactly the pauses it exists to report.
- Scrapes are pull-based and the caller is not under the exporter's control. Work done per
  scrape is an amplification vector, not a fixed cost.
- The sawtooth carries information that flattening destroys. Peak-to-trough amplitude is
  the allocation rate per collection cycle, and the trough is live-set size. A rising trough
  is a leak; a rising peak alone is not. `min_over_time(...[10m])` reads the trough.

A corollary for anyone reading the raw series: because the scrape interval and the
collection cycle are unrelated, a single sample lands at an arbitrary point on the tooth.
The series is meaningful in aggregate, not point by point.

### The runtime is LuaGLM, and its values are twice the size of stock Lua's

`_VERSION` reports `LuaGLM 5.4`, not `Lua 5.4`. The fork is not cosmetic — it is visible in
the size of every value the language stores.

Measuring that is less direct than it looks, because Lua rounds a table's array capacity up
to a power of two. A 1,000,000-element array costs 33,554,488 bytes, which decomposes as
2^25 plus 56 bytes of table header — but 2^25 is both 2^20 slots of 32 bytes and 2^21 slots
of 16. The two candidates differ by a factor of two in capacity *and* in slot size, so they
cancel in every power-of-two measurement and no amount of allocation separates them.

`table.create(narray, nhash)` is available on this build, with both arguments required. It
presizes to an exact capacity, which removes the rounding and the ambiguity with it:

```
100,000 elements at exact capacity     3,200,056 bytes
                                     = 100,000 x 32  +  56 (table header)
```

**32 bytes per value, against 16 for stock Lua 5.4 on a 64-bit host.** This is consistent
with a value union widened to hold vector and quaternion types inline — a four-component
vector needs 16 bytes by itself — and applies to every value, whether or not a script uses
vectors. The exact field layout is not observable from script; the size is.

Growth follows the documented rehash rule exactly. Each measurement below is a power-of-two
block plus the same 56-byte header, and two different element counts that round to the same
capacity report byte-identical totals:

| elements | measured | decomposes as |
|---|---|---|
| 524,288 | 16,777,272 B | 2^24 + 56 |
| 600,000 | 33,554,488 B | 2^25 + 56 |
| 1,048,576 | 33,554,488 B | 2^25 + 56 |
| 1,048,577 | 67,108,920 B | 2^26 + 56 |

The byte accounting itself was anchored against a long string, whose size is its length
plus a header and is subject to no rounding: 8 MiB requested reported 8,388,976 bytes. The
counter reports real bytes rather than an internal unit.

**Consequence.** Table memory on this platform costs twice what stock-Lua reasoning
predicts, which lands directly on the exporter's series registry — every stored label set
and sample. The cardinality cap is therefore set from a measured per-series byte cost rather
than a round number. It also means the exporter's own memory gauge steps at power-of-two
boundaries rather than climbing smoothly, so a doubling in that series is table growth and
not necessarily a leak.

This is the second finding, after `os.clock()`, where the runtime departs from the language
it presents. Stock Lua documentation is a starting point for this platform, not an
authority on it.

### What one series actually costs

The paragraph above says the cardinality cap should come from a measurement. This is that
measurement, taken against the finished registry rather than against a model of it: the
probe loads `server/registry.lua` out of the tickwatch resource with `LoadResourceFile` and
runs it, so the file measured is the file that ships.

Fixed overhead is cancelled rather than estimated. Each shape is built at 500 and at 2,500
series and the marginal cost is the difference divided by 2,000, so whatever a registry costs
to exist appears in both terms and subtracts out. Median of 5 trials, one session.

| series shape | marginal cost | spread over 5 | 2,500 series |
|---|---|---|---|
| counter, 1 label | 583.5 B | 583.5–583.5 | 1.34 MiB |
| gauge, 1 label | 583.5 B | 575.4–583.5 | 1.34 MiB |
| gauge, 2 labels | 861.5 B | 861.5–861.5 | 2.01 MiB |
| histogram, 1 label, 10 buckets | **1,183.5 B** | 1,183.5–1,183.5 | 2.77 MiB |

The shape of the numbers is what the value size predicts. A second label adds 278 B — the
extra index level, the longer serialized label text, and the interned value. A ten-bucket
histogram adds 600 B over the gauge, which is the eleven-slot counts array at 32 bytes a slot
plus its header and the `_sum` and `_count` fields.

**Consequence.** The default cap is **500 series per metric**, which is ~578 KiB for the worst
shape and comfortably above any legitimate label set in the catalog. It is a per-metric figure:
total worst-case memory is that times the number of metrics that reach their cap. Collectors
whose legitimate label set is larger — resource state on a server running hundreds of
resources — declare their own cap rather than raising the default for everything.

Reproduce with `probe series`. It needs the tickwatch resource present on the server.

### A label table per write is the collectors' only allocation

A collector that writes one series per resource has to hand the registry a label set, and the
obvious way to write it builds a table per write. Whether that matters is a question about
allocation rather than about time — a few microseconds sits inside the between-session
variation recorded under Entities — so both shapes were run in the same session and measured
by bytes as well as by clock. 100 writes per call, against series that already exist:

| write shape | 100 writes | allocated | per write |
|---|---|---|---|
| a fresh table per write | 30.3 µs (spread 4.8%) | 10,400 B | 104 B |
| one table reused | 25.7 µs (spread 1.0%) | **0 B** | 0 B |

The registry reads a label table and never retains it — the series it resolves holds the
serialized label text, built once at first sight — so reuse is safe, and it takes the write
path to zero allocation. The 15% of wall clock is real, both spreads being well under the
difference, but it is not what decides this: 10 KB of garbage per pass, in the resource whose
own heap the exporter publishes as a metric, is.

The reused table is per metric shape rather than one shared across metrics. The registry
checks that a label set has exactly the declared number of keys, so a shared table carrying a
stale key from another metric would raise on first sight of a series.

Measured with the garbage collector paused across the run, so nothing is reclaimed underneath
the count. Reproduce with `probe collect`.

---

## Entities

`GetAllVehicles()`, `GetAllPeds()` and `GetAllObjects()` each return a fresh table of entity
handles, and are the only route to server-wide entity counts. The exporter samples them as
gauges on a fixed interval, so the question is not whether they are fast but what one sample
costs as a function of population. Handlers and scripts both run on the main thread, so that
answer sets the sampling interval — and a wrong interval turns the exporter into the kind of
stall it exists to report.

Cost was measured by spawning entities in steps and timing all three enumerators at every
level. Each figure is the **median of five trials**, each trial being enough repeated calls to
clear the 1 ms clock resolution by a wide margin. Median rather than a single trial because a
trial that catches a server hitch or a garbage collection is inflated by an amount unrelated
to the call, and the more expensive the call, the fewer repetitions stand behind it.

[Dokumentumjegyzék](platform-notes.md)
