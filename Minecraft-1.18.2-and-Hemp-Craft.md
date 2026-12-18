[Home](Home) › Minecraft versions › Minecraft 1.18.2 and Hemp-Craft

Hempdustry 2 on **Minecraft 1.18.2, for Forge**, and how it opens a **Hemp-Craft** world (or a **GanjaCraft** 1.16.5 one) so you can keep playing in it. It is the same mod as on the newer versions, minus the few things Minecraft 1.18.2 itself cannot hold.

**On this page:** [At a glance](#at-a-glance) · [Which worlds open](#which-worlds-open) · [Bringing a world over](#bringing-a-world-over) · [What things become](#what-things-become) · [What 1.18.2 does not have](#what-1182-does-not-have) · [Moving on](#moving-on) · [For servers and pack makers](#for-servers-and-pack-makers)

## At a glance

| | |
|---|---|
| **The file** | `hempdustry-forge-2.1.0+1.18.2.jar` |
| **Runs on** | Minecraft 1.18.2, Forge 40.3.12 or newer, Java 17 |
| **Updates** | none: 2.1.0 is the last build for 1.18.2. It stays up for bringing Hemp-Craft and GanjaCraft worlds over |
| **Content** | Hempdustry 2.1 (none of 2.2, which is on Minecraft 1.21.1 and newer), except for the few things Minecraft 1.18.2 cannot hold ([below](#what-1182-does-not-have)). Copper, amethyst, the Tinted Bong, goats and wild hemp in lush caves are all there |
| **Worlds that open** | Hemp-Craft (all three of its builds) and GanjaCraft for Forge 1.16.5. There is no separate tool: the mod converts the world itself |
| **Recipe viewer** | JEI 10 or REI 8 (REI with Architectury and Cloth Config). There is no EMI for this version |
| **Fabric** | no: Forge only |

## Which worlds open

| Mod | Builds | Opens? |
|---|---|---|
| **Hemp-Craft** (`hempcraft`) | 1.18.1, 1.18.2-1.0.0 and 1.18.2-1.0.1, whichever 1.18 version the world was last saved on | yes |
| **GanjaCraft** (`ganjacraft`) | every build for Forge 1.16.5: BETA v0.4 to v0.5.1 and 1.0.0 to 1.0.6 | yes, straight from 1.16.5 (see [Minecraft 1.16.5 and GanjaCraft](Minecraft-1.16.5-and-GanjaCraft) for what each GanjaCraft thing becomes) |

Hemp-Craft is GanjaCraft's 1.0.x rewrite under a new name and id ([About](About)), so almost everything keeps its place: what Hemp-Craft had under `hempcraft:` becomes the same Hempdustry thing the GanjaCraft 1.0.x one became.

## Bringing a world over

1. **Back up the world.** The conversion only goes one way.
2. **Take the old jar out** of your `mods` folder. Do not run Hemp-Craft or GanjaCraft together with Hempdustry.
3. Put `hempdustry-forge-2.1.0+1.18.2.jar` in the `mods` folder, on Forge 40.3.12 or newer ([Installation](Installation#installing)).
4. Open the world. Forge does not ask about the missing entries, and each part of the world converts the first time it loads: your inventory, armour and ender chest, the blocks, what chests, barrels, minecarts, item frames, armour stands and villagers hold, signs with their text, and the points of interest villagers remember.

Crops keep their stage, blocks keep their shape and the way they face, and packed spliffs, bongs and pipes stay packed with their strain.

## What things become

Things with no Hempdustry equivalent become the nearest Hempdustry or vanilla item, so nothing you owned vanishes. For example:

- Hemp-Craft's indica and sativa seeds become Hempdustry's seeds, and its sign a Hemp Sign with its text.
- Packed spliffs, bongs and pipes become Hempdustry's packed devices with their strain, one bud and fresh charges.
- Gummies become dawamesk, the lighter a flint and steel, and the Afroman disc the *Nefuß - Robadob* music disc.
- **The Hemp Farmer becomes a vanilla Farmer.** One that had traded keeps its level, experience and the trades it had rolled (the seeds it sells are now Hempdustry's). Hemp bricks are no longer a job site, so a Hemp Farmer that never traded (level 1, no experience) goes back to no profession, as any such villager does, until it finds a workstation.
- **Stacks keep their count.** Hemp-Craft stacked empty bongs and pipes to 64; Hempdustry's bong and pipe stack to 1. A converted slot keeps what it held and is used one at a time.

## What 1.18.2 does not have

These need things Minecraft added later: the hemp hanging sign (1.20), the boat with chest (1.19), the Hemp Shelf, the Hemp Harness and bundles from canvas (not on 1.21.1 either), hemp in archaeology finds (1.20) and armour trims on the hemp outfit (1.20).

## Moving on

Moving a 1.18.2 world on to a newer Minecraft version has not been tried yet. Keep the world's backup until it has.

## For servers and pack makers

| | |
|---|---|
| **Needs** | Minecraft 1.18.2, Forge **40.3.12** or newer, Java 17. JEI 10 or REI 8 is optional |
| **`pack.mcmeta`** | `pack_format` **9** for data packs, **8** for resource packs |
| **Config** | the same file and the same keys as 2.1 has on every other version; the settings 2.2 added are not in it ([Configuration](Configuration)) |
| **Datapacks** | the same `hempdustry:` ids, but 1.18.2's folders, recipes and loot are written the old way ([Recipes, Loot and Worldgen](Recipes-Loot-and-Worldgen#minecraft-1165-and-1182)) |
| **Hemp-Craft** | nothing to set up. Take the Hemp-Craft jar out of the server's `mods` folder and start the server |

See also: [Installation](Installation) · [About](About) · [FAQ](FAQ) · [Stability Promise](Stability-Promise)
