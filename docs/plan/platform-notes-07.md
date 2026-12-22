### Only one of the three verbs is observable from a server script

Each verb was tested twice — declared in `server.cfg`, and set through its corresponding
native — against a server whose own `/info.json` was polled for five seconds afterwards.

| verb | native | `GetConvar` | in `/info.json` `vars` | pushed to clients |
|---|---|---|---|---|
| `set` | `SetConvar` | reads the value | no | no |
| `sets` | `SetConvarServerInfo` | reads the value | **yes** | no |
| `setr` | `SetConvarReplicated` | reads the value | no | **yes** |

The cfg-declared and native-set arms agree on every observable, so the three natives are
equivalent to the three console verbs for these purposes.

**A replicated convar is indistinguishable from a private one, from inside the server.**
`GetConvar` returns the value identically for all three and reports nothing about how it was
set. No native exposes the flag — sixteen candidate names were checked individually, since
natives materialise lazily through `__index` and cannot be enumerated, so this is "absent
under these names" rather than a proof of absence. And the command registry, which does list
convars, registers exactly two entries per convar — arity 0 and arity 1, resource `internal` —
identically for all three verbs.

`/info.json` was the promising route and it does not work: **`setr` is precisely the verb that
does not appear there.** The endpoint reflects server-info convars, which is `sets`, not
replication. A check built on it would catch the wrong mistake.

### What that means for a scrape token

The two failure modes are not equally defensible:

- **`sets` puts the value in `/info.json`**, unauthenticated on the game port, readable by
  anyone including server-list crawlers. This *is* detectable: the exporter can fetch its own
  `/info.json` at startup and refuse to serve if its token convar appears there. The value
  showed up 53 ms after being set and the payload is regenerated per request, so a single
  fetch is sufficient — no polling, no cache allowance.
- **`setr` pushes the value to every connecting client** and is not detectable server-side at
  all. It is equally a leak and nothing in the runtime reports it.

So the exporter can defend against one of the two and not the other, and the README says so
rather than implying the check is complete. The token convar is named to make the wrong verb
look wrong, and the documentation states `set` explicitly rather than leaving it to be
inferred from an example.

A partial remedy exists for the detectable case. Blanking a server-info convar with
`SetConvarServerInfo(name, '')` removes the value from `/info.json` while leaving the key
present and empty. Convars cannot be deleted at runtime, so an operator can scrub an exposed
value without a restart, but not the fact that the name exists.

### `ExecuteCommand` cannot set a convar

`ExecuteCommand('set name value')` from a server script returns successfully and does nothing.
The convar does not exist afterwards: `GetConvar` returns the default, no entry appears in the
command registry, and nothing reaches `/info.json`. There is no error and no return value to
check.

The three natives work. Any resource that needs to write a convar uses them.

### The typed accessors, and what they do with a value they cannot parse

`GetConvarInt`, `GetConvarFloat` and `GetConvarBool` avoid parsing strings by hand. What they
return for a value that is not of the requested type is undocumented, and it decides whether a
configuration typo is loud or silent. Each convar below was declared in `server.cfg` — a script
cannot set one — and read through all three accessors, with distinctive defaults so a fallback
is visible rather than confusable with a parsed value.

| value in cfg | `GetConvarInt` | `GetConvarFloat` | `GetConvarBool` |
|---|---|---|---|
| *(unset)* | default | default | default |
| `""` | default | default | default |
| `"abc"` | default | default | default |
| `"12"` | `12` | `12.0` | `1` |
| `"12.9"` | `12` | `12.89999961853` | `1` |
| `"-3"` | `-3` | `-3.0` | `1` |
| `" 12 "` | `12` | `12.0` | `1` |
| `"1"` | `1` | `1.0` | `1` |
| `"0"` | `0` | `0.0` | `false` |
| `"true"` | **`1`** | default | `1` |
| `"false"` | **`0`** | default | `false` |
| `"yes"` `"no"` `"on"` `"off"` | default | default | default |

Four things follow, and three of them are traps.

**Unparseable text falls back to the default rather than to zero.** This is the safe direction
and it is what makes `0` usable as a "disabled" sentinel for a collector interval: a typo
cannot produce it.

**Except that the integer accessor reads `true` and `false` as `1` and `0`.** So
`set tickwatch_players_interval_ms false` arrives as a deliberate-looking `0`. That is the one
hole in the paragraph above, and the exporter screens the raw string for a number before
trusting the accessor.

**`GetConvarBool` returns the number `1` for true and the boolean `false` for false.** It never
returns boolean `true` and never returns the number `0`. `if GetConvarBool(x, true) then` works
by luck, because `1` is truthy — but `GetConvarBool(x, true) == true` is false for a convar
explicitly set to `true`. This is the same 1/0 convention seen on `DoesEntityExist`, and the
result is normalised at the call site for the same reason.

**Only `true`, `false`, `1` and `0` are recognised, case-insensitively.** `yes`, `no`, `on` and
`off` fall back to the default and report nothing. `set tickwatch_enabled no` therefore leaves
the exporter running. Nothing in the runtime catches this, so the exporter validates the raw
string itself and prints what it did not understand.

Two smaller notes. `GetConvarFloat` returns float32 precision — `12.9` reads back as
`12.89999961853` — so it is unsuitable for anything where the exact value matters; nothing in
the exporter uses it. And convar **names** are case-insensitive: a `server.cfg` declaring both
`tw_probe_ct_true` and `tw_probe_ct_TRUE` ends up with one convar, the later line winning.

Reproduce with `probe convartypes`; the cfg block it needs is in the probe's source.

### `/info.json` supplies values `GetConvar` will not

`GetConvar('gamename')` returns empty on this build, while the server's own `/info.json`
reports `"gamename": "gta5"` in the same moment. The endpoint is not merely a place where
convars leak — it is the only script-reachable source for some of them.

The exporter therefore reads its own `/info.json` once at startup, which it is already doing
for the token check above, and uses it to populate labels that no native supplies. One
outbound request at startup, cached for the process lifetime.

### What a server publishes without being asked

Worth knowing for anyone deploying this. `/info.json` is unauthenticated on the game port and
already carries `sv_licenseKeyToken`, the server's own Cfx license token, with no operator
action. Combined with the `/perf/` endpoint recorded above, a stock server of this build
publishes its license token and its tick timings to anyone who asks.

This is the platform's behaviour, not something this exporter introduces, and it is stated
here because it sets the baseline: a metrics endpoint on the same port is not the first thing
that server exposes, and any argument about authenticating scrapes should start from what is
already public.

[Dokumentumjegyzék](platform-notes.md)
