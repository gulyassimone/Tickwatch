### Collectors

One scheduled pass, not several. Collection is a bounded unit of work on a fixed interval.

Anything that moves at scrape resolution is sampled *below* the default 15 s Prometheus scrape,
deliberately. A collector running at the scrape interval drifts against it — some scrapes see a
repeated sample, others skip one — and collecting faster costs a handful of native calls while
removing the aliasing entirely. Nothing is lost by oversampling: gauges keep the last value and
histogram buckets are cumulative counters.

Resource state is the exception at 30 s. It changes when an operator starts or stops something,
not continuously, so sampling it faster than the scrape would buy nothing for a pass whose cost
grows with the resource count. All intervals are convars, so an operator scraping on a different
schedule can move them.

| Collector | Interval | Measured cost | Notes |
|---|---|---|---|
| Tick interval | every frame | — | Event-loop lag. The one permanent per-frame thread in the project. |
| Players | 10 s | 1.1 µs, 56 B | count, max, and a ping histogram |
| Entities | 10 s | 2.2 µs, 456 B | all three enumerators in **one** pass — the ~1 µs fixed term is per call |
| Resources | 30 s | 67.9 µs, 0 B | state by name, at 100 resources |
| Exporter's own | render interval | 0.5 µs, 0 B | uptime and own heap |
| Server info | once at start | — | version and gamename, the latter from `/info.json` |

Costs are on an idle server, so the players and entities figures are floors — both grow with
population, and the entity term is the one that grows fastest. The resource pass is the only
one whose cost is set by something the operator controls; it extrapolates to ~0.34 ms on a
500-resource server, still under what the timing source can resolve.
([notes](platform-notes-05.md#what-a-collector-pass-costs))

**The tick collector is the project's one deliberate contradiction** — a per-frame thread
inside a design that forbids per-frame work everywhere else. It is owned rather than hidden:
`tickwatch_collector_overhead_seconds` measures its cost and the README publishes it.

Boolean-shaped natives are normalised at the call site. `DoesEntityExist` returns `1` or `0`,
and `0` is truthy in Lua, so `if DoesEntityExist(h) then` is always taken and guards nothing.
The failure is silent — the check does not error, it stops being a check.

### HTTP endpoint and serving model

`SetHttpHandler` serves under `/tickwatch/` on the game port.

| Route | Auth | Behaviour |
|---|---|---|
| `GET /metrics` | bearer token | exposition text |
| `GET /health` | none | `200 ok` |
| anything else | — | `404`; non-GET on `/metrics` is `405`; bad token is `401` |

Two things about a request on this runtime that a handler has to be written around, both
measured. **Header keys arrive verbatim** — `authorization`, `Authorization` and
`AUTHORIZATION` all reach the handler exactly as sent — so the auth header is found by a
case-insensitive scan rather than by indexing, or a correctly configured scrape gets a 401
depending on which client sent it. And **`req.path` carries the query string**, so routes match
on the path with it stripped.
([notes](platform-notes-06.md#request-header-keys-arrive-verbatim-with-no-normalisation))

Measured end to end against a running server, 113 series and a 9,630-byte payload: 20
sequential scrapes took **1.32–1.58 ms** each, and 8 concurrent ones **1.32–1.89 ms**. The
comparison is the 200 ms handler in the same notes, where four concurrent requests took 836 ms
and the server stopped ticking.

**The handler never renders.** Handlers run on the main thread and are serialized — four
concurrent requests against a 200 ms handler took 836 ms — so any work inside one is a server
stall at a rate chosen by whoever is scraping. Instead:

1. Compare the cached payload against a freshness threshold.
2. If current, send it immediately.
3. If stale, **defer the response** and let the next scheduled render complete it.

Deferred completion is confirmed working, and `req.setCancelHandler` makes client disconnects
observable so a response is never written to a socket that has gone away. Pending responses
are **bounded with an explicit drop policy**: when the queue is full the *oldest* waiting
response is answered `503` and removed. The oldest has waited longest and is nearest its own
client's timeout, so the responses kept are the ones most likely to still have somebody
listening. Every drop increments `tickwatch_scrapes_total{result="dropped"}` — a loss the
exporter causes has to be visible in the exporter's own output.

**Deferral is the stalled-server path, not the normal one.** The configuration holds the
freshness threshold at or above twice the render interval, so a cached payload can only exceed
it when the render loop is late by more than a whole interval. On a healthy server every
scrape is served from cache and the queue stays empty.

Cache age is exposed so staleness is visible rather than silent. It is written when a scrape is
served rather than when a payload is rendered — at render time it is zero by construction — so
the value in any payload describes the previous scrape. A payload cannot contain a measurement
of its own age, and the same is true of the render duration beside it.

> `res.send`, `res.write` and `res.writeHead` report a `type()` of `table`, not `function` —
> they are callable tables. A defensive `type(res.send) == 'function'` check concludes the
> method is missing when it is present.

### Startup sequence

Serving does not begin until these complete, in order:

1. Read and validate configuration from convars, using the typed accessors
   (`GetConvarInt` / `GetConvarBool` / `GetConvarFloat`) rather than parsing strings.
2. Refuse to start if the auth token is unset.
3. Fetch the server's own `/info.json` **once**. It serves two purposes: it supplies
   `gamename`, which `GetConvar` returns empty for on this build, and it is where a token set
   with `sets` would be publicly visible. If the token appears there, refuse to serve.

   Retried five times at 2 s before it is believed. **If it still cannot be read, refuse.**
   That has a cost — an operator whose own endpoint is briefly unreachable at boot gets no
   exporter — and it is the right way round anyway: a security check that fails open is not a
   check.
4. Register metrics and start collectors.

[Dokumentumjegyzék](design.md)
