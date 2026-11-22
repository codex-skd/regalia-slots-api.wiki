# Regalia Slots API

A flexible, expandable accessory and equipment-slot API for Minecraft, ported and rebranded from [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios).

Most mods that add a necklace, a ring or a pair of wings need somewhere to put them. This is that place — a slot system that both developers and players can shape, rather than a fixed set of hardcoded slots.

It adds **no gameplay content**. What it contributes is an inventory GUI and a handful of example items in the creative menu. Everything else is API surface for other mods to build on.

Source: <https://github.com/codex-skd/regalia-slots-api>
Issues: <https://github.com/codex-skd/regalia-slots-api/issues>

## Versions

| Minecraft | Loader | Version | Java |
| --- | --- | --- | --- |
| 1.21.1 | NeoForge 21.1.259 | 1.0.7 | 21 |
| 1.21.1 | Forge 52.1.16 | 1.0.7 | 21 |
| 1.21.1 | Fabric Loader 0.19.5 | 1.0.6 | 21 |
| 26.1.2 | NeoForge 26.1.2.122 | 0.0.0-beta.2 | 25 |
| 26.1.2 | Forge 64.1.4 | 1.1.7 | 25 |
| 26.1.2 | Fabric Loader 0.19.5 | 1.0.1 | 25 |
| 26.2 | NeoForge 26.2.0.57 | 1.1.8 | 25 |
| 26.2 | Forge 65.1.4 | 1.0.1 | 25 |
| 26.2 | Fabric Loader 0.19.5 | 1.0.1 | 25 |
| 26.3 | NeoForge 26.3.0.77 | 0.0.0-beta.6 | 25 |
| 26.3 | Forge 66.0.11 | 1.0.1 | 25 |
| 26.3 | Fabric Loader 0.19.5 | 1.0.1 | 25 |

## At a glance

| | |
| --- | --- |
| Slots granted by default | **11** |
| Languages | **18** |
| GUI | one, from your inventory |
| Required mods | **none** |
| Content added | example items in Creative only |

## What makes it different from just using Curios

**Slots are made on demand.** There are no empty accessory slots baked in. A slot appears because a mod declared it *and* something wants to go in it — so you do not end up staring at a row of holes waiting for the right item.

**Identical identifiers merge.** If two mods both register a `ring` slot, they get one slot, not two competing ones. Unique identifiers are still available to mark genuinely special cases.

**Players can reshape it.** Slots can be disabled, hidden, resized, reordered or given custom backgrounds — and the whole set can be reduced to **none**, if you would rather mods add slots entirely on request.

**It speaks Curios.** Mods built against the real Curios API are recognised and interoperate **without Curios installed**. See [Curios Compatibility](Curios-Compatibility).

## Where to start

- [Getting Started](Getting-Started) — install, and open the GUI.
- [Slots](Slots) — the 11 defaults, and how to change them.
- [Commands](Commands) — managing slots in-game.
- [Curios Compatibility](Curios-Compatibility) — the interop layer, and its limits.
- [For Developers](For-Developers) — depending on it, and the API surface.
- [Credits and License](Credits-and-License) — **this one matters here**: it is a fork, and that has obligations.
