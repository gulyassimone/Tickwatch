# Resource-specific agent notes

- Manifest order is config → registry → collectors → HTTP → exports → startup; shared/timed.lua runs inside consumers, not this exporter.
- Local directory is Tickwatch (case-sensitive); verify actual runtime name before copying lowercase @tickwatch import examples.
- Never use setr/sets for the scrape token. Preserve startup exposure checks and bounded cached HTTP handling.
- Registry registration may throw; writes return failure. Keep label cardinality limits and bounded pre-start buffering.
- Frame intervals are a proxy, not per-resource CPU; Lua heap is exporter-local. Upstream Windows benchmarks are not this host's measurements.
- No checked-in full unit suite was found here; fivem-resource-ci/diagnostics probes and historical test claims must be distinguished.
