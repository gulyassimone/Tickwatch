# Dokumentáció rendezése

**Időpont:** 2026-12-21T15:09:34Z

## Mi változott és kit érint?

A README a használatot, a docs/plan a működést és ellenőrzést mutatja be magyarul.
A rövid angol AGENTS.md a tényleges kódhoz, függőségekhez és helyi szerződésekhez irányít.
A korábbi technikai leírásokat a manifesttel és forrásbelépési pontokkal összevetettük.
A felhasználó és fejlesztő külön belépési pontot kap, az agent-context szabályai szerint.

## Ellenőrzés és korlátok

Forrás-, manifest- és dokumentáció-összevetés történt. Új runtime-tesztet vagy éles próbát
nem futtattunk ebben a dokumentációs körben; a tesztparancsok végrehajtandó ellenőrzések.
Sor-/áglefedettséget nem mértünk. A runtime-kód, SQL, konfiguráció és éles állapot változatlan.
A dokumentáció nem igazolja a CI vagy deploy sikerét.
