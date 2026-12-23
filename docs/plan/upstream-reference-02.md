> Az aktuális belépési szerződés a [README](../../README.md) és a működési összefoglaló; az alábbi dátumozott tervek, mérések és telepítési nyugták az eredeti időpontra vonatkoznak.

## What it can't do

- **No per-resource CPU attribution.** The platform exposes no interface for it — the profiler
  natives are write-only. tickwatch reports *that* the server stalled, not which resource did
  it. Attribution is opt-in, via the wrapper above.
- **The memory gauge is tickwatch's own heap**, not the server's. Same platform boundary.
- **Timing resolution floors at 1 ms** (`GetGameTimer` is integer milliseconds), and the tick
  metric floors at the 50 ms frame period. For sub-millisecond work read `_sum / _count`, not
  `histogram_quantile`.
- **A token set with `setr` can't be detected** from inside the server. The `sets` case is,
  and refuses startup — so the check catches one of the two bad verbs.
- **The endpoint is bearer auth over plaintext HTTP** on the public game port. Put it behind a
  proxy or a firewall rule for anything real.

## Troubleshooting

**It refuses to start.** By design — the checks fail closed. The console says which one:

| message | cause |
|---|---|
| `tickwatch_token is not set` | Add `set tickwatch_token "..."` to `server.cfg`. |
| `the scrape token is publicly readable in ...` | You used `sets`, which publishes it in the public `/info.json`. Switch to `set` **and rotate the token** — assume it is compromised. |
| `could not identify this server's own /info.json` | tickwatch could not reach its own HTTP port to run that check. Set `tickwatch_self_port` to the port your server listens on. This takes ~33 s to give up. |
| `disabled by convar` | `tickwatch_enabled` is false. |

**A scrape returns 401.** The token in `secrets/tickwatch_token` must match `tickwatch_token`
on the game server exactly. A trailing space in `server.cfg` is trimmed and reported at
startup — check the console. Header case does not matter.

**Panels are empty.** The player, entity and resource metrics only appear once there is
something to report, so an empty server shows nothing for most of them. The `Instrumented`
dashboard stays empty until one of your own resources calls the export API. If you have added
those calls and it is still empty, check `tickwatch_export_errors_total` on the `Exporter`
dashboard — that is where a wrong metric name goes.

**`setr` is not detected.** A token set with `setr` is pushed to every connecting client and
cannot be detected from inside the server. tickwatch catches the `sets` case only, so the
startup gate is not a guarantee that your token is private.

## Docs

- [docs/design.md](../design.md) — what each part does and why it's shaped that way
- [docs/platform-notes.md](../platform-notes.md) — measured FXServer behaviour the design
  depends on, most of it undocumented upstream
- [diagnostics/probe/](https://github.com/gulyassimone/fivem-resource-ci/tree/main/diagnostics/probe) — the resource that produced those measurements
- [dashboards/demo/](../../dashboards/demo) — the synthetic dataset behind the screenshot

## License

MIT — see [LICENSE](../../LICENSE).

[Dokumentumjegyzék](upstream-reference.md)
