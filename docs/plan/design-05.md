## Open questions

- **Validate the lag proxy against `/perf/`** — *half answered.* `/perf/` already serves
  Prometheus text exposition, so it needs no sidecar and no JSON datasource: it is a second
  scrape job, now in `prometheus.yml`, with `tickTime` renamed on the way in because it is
  camelCase and unsuffixed. Measured at 30 back-to-back requests all returning 200, so the
  rate limiter has ample headroom for one scrape per 15 s.

  What is established: the two measure **different quantities** — work inside a frame
  (0.176 ms mean) versus the gap between frames (50.26 ms) — and the proxy catches a class of
  stall the reference is blind to. Ten 200 ms handler blocks produced ten observations in the
  proxy's `(0.15, 0.25]` bucket and *zero* anywhere above 10 ms in `tickTime`, with the engine
  verified live across the same window ([notes](platform-notes-05.md#both-instruments-read-at-once)).

  What is **not** established, and is the half that remains: that the two **track each other
  on stalls the reference can see**. That needs a stall originating inside a tick rather than
  inside a handler, sustained long enough to move both histograms, and it needs the load
  harness. Until then the honest claim is "observes a superset", not "agrees with".
- **Does the `1`/`0` boolean return generalise** to every `BOOL`-returning server native, or
  is it specific to `DoesEntityExist`? A convention either way; it does not block.
- **Windows-only findings.** Only timing has been re-measured on Linux. Memory scope
  reproduced there incidentally but is not yet claimed in the notes.

[Dokumentumjegyzék](design.md)
