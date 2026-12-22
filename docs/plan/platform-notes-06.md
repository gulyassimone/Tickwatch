### What a handler can do

| | |
|---|---|
| `req` | `path`, `method`, `headers`, `address`, `setDataHandler`, `setCancelHandler` |
| `res` | `send`, `write`, `writeHead` |
| yielding | `Wait()` inside the handler succeeds, and the frame counter advances across it |
| deferred response | `res` may be captured, returned from, and completed later — a 500 ms deferred send reached the client at 545 ms |

Two details that matter to anyone writing against this interface. `res.send`, `res.write` and
`res.writeHead` report a `type()` of **`table`**, not `function` — they are callable tables,
so a defensive `type(res.send) == 'function'` check concludes the method is missing when it
is present. And `setCancelHandler` makes client disconnects observable, which any design
that completes a response after the handler returns needs in order to avoid writing to a
socket that has gone away.

**The serving model this produces.** The handler never renders. It compares a cached
exposition payload against a freshness threshold, sends it immediately if current, and
otherwise defers the response to be completed by the next scheduled render. Render cost is
paid once per interval regardless of scrape rate, no scrape renders inline, and the content
type is set through `writeHead`.

### Request header keys arrive verbatim, with no normalisation

Sent three spellings of the same header and read back what the handler received:

| sent | arrived as | `headers['Authorization']` | `headers['authorization']` |
|---|---|---|---|
| `Authorization: …` | `Authorization` | the value | nil |
| `authorization: …` | `authorization` | nil | the value |
| `AUTHORIZATION: …` | `AUTHORIZATION` | nil | nil |

`x-weird-CASE` came back with its mixed case intact too. The runtime hands the table through
exactly as the client wrote it.

HTTP header names are case-insensitive by specification, so every one of those spellings is a
correct request. A handler that indexes the table by one of them therefore works against one
client and returns 401 to another, on a scrape that is configured correctly — and nothing in
the failure points at the cause. **The exporter scans the header table case-insensitively**
rather than indexing it, which costs a loop over a handful of keys on a request that already
costs orders of magnitude more.

### `req.path` carries the query string

`/metrics?collect[]=foo` arrives as exactly that, so `path == '/metrics'` is false and the
request 404s. Prometheus does not normally add parameters to a scrape URL, which is what makes
this a bug that survives a test suite and appears once, on somebody else's setup. Routes are
matched on the path with the query stripped.

### A `Content-Length` is discarded

Set one through `writeHead` and the response still went out as `Transfer-Encoding: chunked`.
The header simply does not appear on the wire. `WWW-Authenticate` set the same way does, so
this is specific to the length rather than a general refusal of custom headers. The exporter
does not set it: a line implying a framing guarantee the transport does not keep is worse than
no line.

### What a scrape costs on a live server

The serving model above, measured end to end with curl against a running server. 113 series,
a 9,630-byte payload.

| | |
|---|---|
| 20 sequential scrapes | 1.32–1.58 ms each |
| 8 concurrent scrapes | 1.32–1.89 ms each |

The comparison that matters is against the 200 ms handler measured above, where four
concurrent requests took 836 ms and the server stopped ticking. Here eight overlap inside two
milliseconds and the tick histogram registers nothing, because the handler does a string
comparison and a table lookup and sends a payload somebody else built.

Deferral is deliberately not the normal path. The configuration holds the freshness threshold
at or above twice the render interval, so a payload can only exceed it if the render loop is
late by more than a whole interval — which is to say, when the server is already stalled. On a
healthy server every scrape is served from cache.

---

## The export boundary

Every other measurement in these notes was taken from inside one resource's Lua state. The
export API is the one surface that is not: a caller is a different resource, a different
`lua_State`, and its arguments are serialized to get here. Nothing measurable from inside says
what that costs or what survives it — and the answer removed a function from the public API
before it shipped.

### A function does cross, as a proxy, and calling it is a round trip

An export returning a closure was expected to fail. It does not:

| | |
|---|---|
| a returned closure arrives as | `table` — a callable table, the same shape `res.send` has |
| calling it | works, and the upvalue persists between calls |
| **cost per call** | **6.3 µs** (spread 4.4%) |
| a table containing a function | survives; the string field arrives intact and the function field arrives as a callable table |

So the runtime wraps the function in a reference and proxies the call back into the owning
resource. It works, and it costs roughly a thousand times what calling a local closure costs.

**Consequence.** `StartTimer()` returning a `stop()` closure — which the design specified — is
a stopwatch whose stop button is a round trip. It was removed. The replacement takes a
`GetGameTimer()` reading the caller took in its own state.

### What an export call costs

Measured from `tickwatch-probe` calling into `tickwatch`, three runs, medians of five.

| call | cost | spread |
|---|---|---|
| `Inc`, no labels | 7.8–8.0 µs | 3–4% |
| `Inc`, labelled | 8.2–9.1 µs | 6–21% |
| `Observe` | 7.7–9.8 µs | 3–23% |
| `ObserveSince` | 9.0 µs | 18% |
| `Inc` on an unknown metric, refused | 8.2–10.3 µs | 5–15% |
| *(control)* `GetGameTimer()` locally | 0.093–0.100 µs | 1–16% |
| *(control)* an empty function call | 0.012 µs | 8% |

**About 8 µs, and the differences between call shapes are inside the variation between runs.**
The boundary dominates: an unlabelled counter increment and a labelled histogram observation
cost the same to within the noise, and so does a call that is refused outright — refusing is
not meaningfully more expensive than succeeding, which matters because a caller with a typo
pays that path on every call forever.

**A labelled call allocates 1,651 B, and it allocates them in the caller's heap.** That figure
was identical to the byte across all three runs. It is the term that limits where this API
belongs: at a thousand calls a second it is 1.6 MB/s of garbage in somebody else's resource.

**Consequences.**

Timing a database query is affordable — 8 µs against ~500 µs is under 2%. Timing something
that runs thousands of times a second is not; count it instead.

The convenience wrappers are not sugar. `Query(op, status, seconds)` does two registry writes
behind one boundary crossing, which is half the cost of a caller making the two calls itself.

And an earlier claim in the design was wrong by a factor of forty. It read "timing an operation
costs two clock reads, roughly 180–230 ns … under 0.05%", which is the cost *inside* the
resource. Through the export API the same instrumentation costs ~8 µs and ~1.6 KB. Corrected
there.

### Errors do not cross

Every rejection the exporter makes — unknown metric, wrong type, a counter given a negative
increment, a label set that does not match the declaration — returned `false` to the caller and
raised nothing. Confirmed from the calling resource, which continued running in every case.

That is a property of the exporter rather than of the runtime: `exports.lua` wraps every
registry write in `pcall` deliberately, because the registry's own guards are worth keeping and
the caller's stack is not the place to enforce them.

Reproduce with `probe exports`. It needs `tickwatch` started and `tickwatch-probe-b` present.

---

## Configuration and convars

Exporter configuration is read from convars, including the token that authenticates scrapes.
FXServer offers three verbs for setting one, and they differ in who can read the result.

[Dokumentumjegyzék](platform-notes.md)
