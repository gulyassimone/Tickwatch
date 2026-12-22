# Metrikagyűjtés

A collectors meghatározott időközönként tölti a registryt; scrape csak előállított cache-t olvas.
Az alap render 5 másodperc, maximális cachekor 15 másodperc, legfeljebb 8 függő HTTP-kérés.
A player/entity collector 10 másodperces, a resource collector 30 másodperces; a konfiguráció korlátokat érvényesít.
A címkekardinalitás alaplimitje 500 series, nem korlátlan játékosazonosító-lista.

A consumer időmérő import saját VM-ben fut. A pre-start definíciós puffer 256-os,
a hibajelzési tároló is korlátos. Regisztráció és metrikaírás hibaszerződése különbözik.
A scrape-hitelesítési token nem kerülhet kliensnek publikált convarba vagy naplóba.

## Ellenőrzés és bizonyíték

Az upstream 185 teszt és Windows-build számok történeti állítások; a teljes unit suite nincs ebben a checkoutban.
A tools mérőszkripteket külön tesztszerveren használd. Ellenőrizd a jogosult/jogosulatlan HTTP-kérést,
cache lejáratot, lassú scrape fogyasztót, túl sok labelt és consumer-restartot.
300/500 játékosnál külön mérd az exporterrel/ nélküle futó azonos terhelést, ismétlésekkel:
frame-idő percentilis, exporter CPU/heap, HTTP-latencia és series szám. Az exporter metrikája önmagában
nem helyettesíti a FiveM profiler és host CPU/RSS mérését. Ebben a körben nem futott benchmark.

[Használat](../../README.md)

## További részletes leírások

- [Design](../design.md)
- [Platform notes](../platform-notes.md)
