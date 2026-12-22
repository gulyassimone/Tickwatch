### Enumeration cost follows total entity count, not the count returned

Two sweeps, identical except for what was spawned. Microseconds per call.

**400 peds spawned**

| population | `GetAllPeds` — returns them | `GetAllVehicles` — returns 0 | `GetAllObjects` — returns 0 |
|---|---|---|---|
| 0 | 0.413 | 0.410 | 0.404 |
| 50 | 3.662 | 0.576 | 0.559 |
| 100 | 6.454 | 0.812 | 0.801 |
| 200 | 11.978 | 1.278 | 1.362 |
| 400 | 23.132 | 2.171 | 2.071 |

**400 vehicles spawned**

| population | `GetAllVehicles` — returns them | `GetAllPeds` — returns 0 | `GetAllObjects` — returns 0 |
|---|---|---|---|
| 0 | 0.395 | 0.400 | 0.401 |
| 50 | 3.841 | 0.560 | 0.562 |
| 100 | 6.454 | 0.773 | 0.781 |
| 200 | 12.894 | 1.526 | 1.419 |
| 400 | 23.743 | 2.205 | 2.178 |

**Enumerating zero entities costs over five times more on a populated server than on an empty
one.** In each sweep the two enumerators that returned nothing throughout still rose linearly
with a population composed entirely of a type they never return.

The second sweep is what makes that readable. One sweep alone is equally consistent with a
duller explanation — several hundred spawned entities make the server busier, inflating every
measurement taken on it. That explanation predicts nothing in particular. A single entity list
walked and filtered by type predicts something specific: the cost of skipping an entity is a
property of the list, so it cannot depend on what occupies the slot, and spawning the other
type must reproduce the same figure.

It does. Fitted across all five levels:

| | per skipped entity | per returned entity | ratio |
|---|---|---|---|
| peds spawned | 4.47 / 4.29 ns | 55.6 ns | 12.7× |
| vehicles spawned | 4.73 / 4.60 ns | 57.2 ns | 12.3× |

The two zero-result enumerators agree with each other to within 4% in both sweeps, and across
entity type the skipped and returned terms agree to within 6% and 3% respectively. **These
natives walk one shared entity list and filter by type rather than indexing a per-type pool.**
A skipped entity costs roughly 4.5 ns and a returned one roughly 56 ns; the ~12× gap is the
cost of writing a handle across the native bridge into the returned table, and that ratio
holds in both sweeps.

Cost is linear in population across the whole range measured, with no sign of superlinearity —
the returned-entity fits reproduce every level to within 4%, and the ped sweep to within 0.4%.
The per-entity figure declining down each table (77 → 59 ns) is the fixed term amortising, not
a scaling effect.

### Two controls, and one correction they forced

A native that crosses the same bridge but touches no entity pool should be unaffected if the
reading above is right. `GetGameTimer()` was timed at every level of both sweeps:

| population | 0 | 50 | 100 | 200 | 400 |
|---|---|---|---|---|---|
| vehicles spawned | 0.075 | 0.082 | 0.081 | 0.082 | 0.080 |
| peds spawned | 0.084 | 0.081 | 0.080 | 0.096 | 0.085 |

Flat to within ±13% of ~0.083 µs with no trend, while enumerator cost rose more than fivefold
over the same range. The server did not become generally slower — the rise is specific to the
enumerators.

The second control corrected the write-up rather than confirming it. An initial vehicle sweep
taken in an *earlier server session* put its per-entity figures around 15% below the ped
sweep, consistently across both the skipped and returned terms — a difference clean enough to
read as a real property of ped records. Repeating the vehicle sweep in the same session as the
ped one reversed the sign of that difference, and the tables above, measured back to back,
show the two types agreeing within a few percent. **Variation between server sessions is
larger than the effect it would have been attributed to.** Figures here are therefore quoted
to one significant figure, comparisons between entity types are only made within a single
session, and the probe reports the spread across its own trials so that a soft number is
visible as one.

### Allocation is exactly what the value size predicts

Every level of both sweeps, to the byte:

| entities returned | allocated | `n × 32 + 56` |
|---|---|---|
| 0 | 56 B | — |
| 50 | 1,656 B | 1,656 |
| 100 | 3,256 B | 3,256 |
| 200 | 6,456 B | 6,456 |
| 400 | 12,856 B | 12,856 |

Eight measurements across the two sweeps, eight exact matches. Two things follow. The element
type is `number`, so the return is a flat array of integer handles with nothing per-entity
behind it. And the capacity is *exactly* n, with none of the power-of-two rounding a table
grown by assignment shows — the native presizes to the count it already knows.

That makes this the cleanest confirmation of the 32-byte value size recorded above, which
needed `table.create` to escape the rounding ambiguity; here the rounding is simply not
present. The 56-byte table header arrives independently too: an enumerator returning nothing
allocates exactly 56 bytes, the same figure the 100,000-element measurement produced by
subtraction.

### Consequences

**Sampling all three is affordable at the default interval, and needs no special handling.**
One full sample of all three enumerators costs ~28 µs at 400 entities. Extrapolating the cost
model to a busy 2,000-entity server gives ~0.14 ms, which against a 10-second interval is
0.0014% of one core. Entity gauges are collected on the normal schedule — no spreading across
ticks, no opt-in flag, no separate interval.

**The three calls are batched into one collector pass.** The fixed term of roughly 1 µs is
paid per call, not per sample, so collecting the three on separate schedules pays it three
times for nothing.

**Cost is budgeted from total population, not from any one gauge.** A server holding 2,000
entities pays the walk over all of them on each of the three calls, however the population
divides between types. A deployment reasoning about "we only have 50 vehicles" is reasoning
about the wrong number.

**Allocation, not time, is the term worth watching.** At 2,000 entities each sample discards
~64 KB, about 6.4 KB/s at a 10-second interval, landing in the exporter's own per-resource
heap. It is modest, but it is the term that grows with server population, and it is part of
the sawtooth described under Memory rather than a leak.

**The empty-server floor understates the real cost.** An enumerator on an empty server costs
~0.40 µs and allocates no array part at all. The fixed term of a real enumeration is ~1 µs,
roughly 2.4× higher. Measuring this on an idle test server and extrapolating would have
produced a figure wrong in the safe-looking direction.

### The instrument demonstrated the effect it was built to measure

The first entity sweep triggered the engine's own
`server thread hitch warning: timer interval of 1512 milliseconds` — three timing runs and
repeated full garbage collections, all on the main thread. A measurement apparatus stalling
the server for 1.5 seconds is the same failure mode the HTTP section describes, and it is why
the exporter's own collection is a single bounded pass on a fixed schedule rather than work
performed on demand.

### Server-side entity creation, for reproducibility

The populations above were created with no client connected. Which natives work headless is
not documented and is not uniform:

| native | result with 0 players connected |
|---|---|
| `CreateVehicle` | returns `0` — refused |
| `CreateVehicleServerSetter` | creates a vehicle that survives and is enumerable |
| `CreatePed` | creates a ped that survives and is enumerable |
| `CreateObject` | returns `0` — refused |

Same model hash, same position, same moment. The difference is not entity ownership:
`CreateVehicle` cannot resolve the vehicle *type* server-side, and the setter takes that type
as an explicit argument. The `CreateObject` refusal is undiagnosed and may be a property of the
model rather than of server-side object creation.

Distinguishing these requires two existence checks per attempt, one immediately and one a tick
later. "No handle returned", "handle returned but nothing created" and "created, then reaped"
are indistinguishable in a pass/fail count and mean opposite things.

### `DoesEntityExist` returns 1 or 0, not true or false

And `0` is truthy in Lua, so `if DoesEntityExist(handle) then` is always taken and guards
nothing. The failure is silent: the check does not error, it simply stops being a check.

This is the same class as the callable tables recorded under HTTP handlers below: the runtime
does not return what the Lua idiom assumes, and the mismatch produces no error. Every
boolean-shaped native result is normalised at the point of the call rather than being used
directly in a condition.

---

[Dokumentumjegyzék](platform-notes.md)
