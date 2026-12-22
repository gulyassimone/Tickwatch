# Tickwatch

Prometheus metrikagyűjtő FiveMhez, keretrendszer-független registryvel és cache-elt HTTP-kimenettel. ArChrisVa MIT projektje, helyi logger/anticheat manifestintegrációval.

## Első használat

A `config.lua` convarjait és a monitorozó stack beállításait egyeztesd. A helyi mappa neve `Tickwatch`; Linuxon az `@tickwatch/...` upstream példák kisbetűs neve nem automatikusan ugyanaz a resource. A hozzáférési token kizárólag nem replikált szerverconvar legyen.

## Ha elakadsz

A frame interval terhelési jelző, nem resource-onkénti CPU-mérés. A Lua heap az exporter saját heapje, nem az egész szerver memóriája. A régi upstream mérés nem a jelen Linux szerver eredménye.

[Működés és mérési terv](docs/plan/architecture.md) · [Upstream referencia](docs/plan/upstream-reference.md) · [Változásjegyzetek](docs/changenote/)
