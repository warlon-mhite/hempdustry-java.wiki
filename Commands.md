[Home](Home) › Servers & modpacks › Commands

Hempdustry adds one command, `/hempdustry`, with three subcommands: `reload` re-reads the config, and *new in 2.2* `inspect` tells everything about one plant or Stash Jar, and `config` lists every setting the server runs with and where each comes from. This page covers them, and the vanilla commands that are most useful with the mod: giving items (including a packed bong, a dosed edible or a bud of a given tier), finding where wild hemp grows, testing loot, and resetting advancements. For server owners, pack makers and anyone testing in a creative world.

**On this page:** [/hempdustry reload](#hempdustry-reload) · [/hempdustry inspect](#hempdustry-inspect) · [/hempdustry config](#hempdustry-config) · [Giving items](#giving-items) · [Packed devices and dosed edibles](#packed-devices-and-dosed-edibles) · [The time marker](#the-time-marker) · [Other vanilla commands](#other-vanilla-commands)

| | |
|---|---|
| **Permission** | level 2 for all three — operators, command blocks, functions and the server console. The same bar vanilla puts on `/reload` and `/gamerule`. Players below it do not see `/hempdustry` at all, not even in tab completion |
| **Loaders** | the same on every loader. `inspect` and `config` are in 2.2.0, on Minecraft 26.3, 1.21.11 and 1.21.1; the last builds for 26.2, 26.1.2, 1.20.1, 1.18.2 and 1.16.5 have `reload` alone |

From the server console, leave out the slash: `hempdustry reload`. `/hempdustry` on its own does nothing.

## /hempdustry reload

Re-reads `config/hempdustry.json` without a restart.

| | |
|---|---|
| **Success** | *Hempdustry config reloaded.* — shown to whoever ran it, sent to the other operators online and written to the server log, the way vanilla announces a `/gamerule` change |
| **Failure** | *Could not read config/hempdustry.json, so nothing changed — the server log says why.* The file is left exactly as it is, and the settings already running stay |
| **A bad value** | *New in 2.2.* *These values in config/hempdustry.json could not be read and keep what was running: …* Everything else in the file is applied; the values named keep what was running, and the file is left as it is so they can be fixed |
| **The loot changed** | *New in 2.2.* *The loot settings changed: run /reload to build the loot tables again with them.* Said again on every reload until a `/reload` builds them |
| **A machine time changed** | *New in 2.2.* *JEI and REI keep showing the old machine times until the recipes are sent again: run /reload, or rejoin.* The machines themselves follow at once |

```
/hempdustry reload
```

In a game that hosts its own world (single player, or a world opened to LAN), it also re-reads that game's own `config/hempdustry-client.json` (*new in 2.2*), and says so if it could not.

**What it re-reads, and what it does not:**

| Changed | `/hempdustry reload` is enough? |
|---|---|
| the `effects`, `world` or `infuser` section | yes, at once |
| the `loot` section | no — follow it with `/reload`, which rebuilds the loot tables |
| a player's `config/hempdustry-client.json` | no — that is each player's own file, read when their game starts (in a game hosting its own world, yes) |
| a game rule | nothing to reload: `/gamerule` applies at once |
| strains, terpenes, the device, edible and green-out data, the grow climate or the genetics | no — a restart, see [Server Guide](Server-Guide#applying-changes) |
| recipes, tags, loot tables, advancements | no — that is `/reload` |

Every key, and what it does, is on [Configuration](Configuration).

## /hempdustry inspect

*New in 2.2.* Tells everything about one of the mod's crops or a Stash Jar: the block you look at, or the one at a position you give.

```
/hempdustry inspect
/hempdustry inspect 120 64 -35
```

Any block of a tall plant answers for the whole plant. A position must be loaded; from the console, or looking at the sky, give one. A wild flower that is not a crop, and any other block, gets *Nothing at … to inspect: only the mod's plants and Stash Jars can be.*

**For a plant**, one line each:

- its strain and age;
- its genes: potency band, quality gene and resin step, then its four resistances (dry ground, overwatering, light, mildew), or *not rolled yet* for a plant whose genes are still to roll;
- the bud tiers a harvest right now would roll, with each one's odds and the plant's grow luck (a harvesting player's Luck adds to it), or Mids only when it is stressed or mildewed;
- its light: the light it has kept and the light over it now, and what it has seen at every step so far (open sky, a working Hydro Tray, a Grow Fan's wind, a dark night);
- whether its next growth step stresses it, and from what, with the odds, or why nothing can;
- its mildew, the air and the humidity it stands in, and its odds of catching mildew on its next growth step;
- anything holding its growth back: too dark, no room, dry ground.

It reads the plant without changing it, and never loads a chunk: a plant whose surroundings, as far as a Grow Fan's lane, are not all loaded is told as such, with nothing around it read. Where a resistant plant would lose its light, it says the next step *may* stress it, and how often the plant shrugs that off. It is an operator's tool on purpose: it tells the genes a player is meant to find out by growing.

**For a Stash Jar:** how many items it holds of how many, how many kinds, and one line per kind with its count.

## /hempdustry config

*New in 2.2.* Lists every setting the server runs with, and where each value comes from.

```
/hempdustry config
```

1. Every key of `config/hempdustry.json`, with how many differ from the default. Each line says the value is the default, or comes from the file (with the default beside it), or is turned off by this world's game rule, which it names.
2. In a game that hosts its own world, the same for that game's own `config/hempdustry-client.json`, and whether it could be read in full. A dedicated server says it reads none: client preferences are each player's own.
3. Each datapack registry (strains, terpenes, devices, edibles, the green-out, the grow climate, the genetics): how many entries it holds, and any that came from a pack other than the mod's own, each named with the pack that **replaced** a file the mod ships or **added** a new one.

It reports the registries as the world loaded them: after `/reload` with a changed datapack, a restart is still what brings a registry change in. The server writes the same facts once to its log when it starts, in one line, and only when something differs from the mod's defaults ([Server Owners](Server-Owners#the-start-up-line)).

## Giving items

Every item's id is `hempdustry:` plus its registry name. The ids stay the mod's original ones, so the first strains go by their old names: **Purple Kush** is `indica`, **Lemon Haze** is `sativa`, **Beldía** is `beldia`. The strains 2.2 adds go by their own names (`cherry_wine_seeds`, `white_widow_buds`…), but for Crimson Weed, which is `crimson`.

```
/give @s hempdustry:indica_seeds 16
/give @s hempdustry:hemp_press
/give @s hempdustry:red_bong
```

| | Item | Id |
|---|---|---|
| <img src="images/icons/indica_seeds.png" width="32" height="32" alt=""> | **Purple Kush Seeds** · Buds | `hempdustry:indica_seeds` · `hempdustry:indica_buds` |
| <img src="images/icons/sativa_seeds.png" width="32" height="32" alt=""> | **Lemon Haze Seeds** · Buds | `hempdustry:sativa_seeds` · `hempdustry:sativa_buds` |
| <img src="images/icons/beldia_seeds.png" width="32" height="32" alt=""> | **Beldía Seeds** · Buds | `hempdustry:beldia_seeds` · `hempdustry:beldia_buds` |
| <img src="images/icons/crimson_seeds.png" width="32" height="32" alt=""> | **Crimson Weed Seeds** · Buds | `hempdustry:crimson_seeds` · `hempdustry:crimson_buds` |
| <img src="images/icons/industrial_hemp_seeds.png" width="32" height="32" alt=""> | **Industrial Hemp Seeds** (no buds) | `hempdustry:industrial_hemp_seeds` |
| <img src="images/icons/decarboxylator.png" width="32" height="32" alt=""> | **Decarboxylator** · **Infuser** · **Hemp Press** · **Sifting Box** | `hempdustry:decarboxylator` · `hempdustry:infuser` · `hempdustry:hemp_press` · `hempdustry:sifting_box` |
| <img src="images/icons/grow_pot.png" width="32" height="32" alt=""> | **Grow Pot** · **Hydro Tray** · **Grow Lamp** | `hempdustry:grow_pot` · `hempdustry:hydro_tray` · `hempdustry:grow_lamp` |
| <img src="images/icons/grow_fan.png" width="32" height="32" alt=""> | **Grow Fan** · **Dehumidifier** · **Hygrometer** · **UV-C Lamp** | `hempdustry:grow_fan` · `hempdustry:dehumidifier` · `hempdustry:hygrometer` · `hempdustry:uvc_lamp` |
| <img src="images/icons/stash_jar.png" width="32" height="32" alt=""> | **Stash Jar** · gilded · diamond · netherite | `hempdustry:stash_jar` · `hempdustry:gilded_stash_jar` · `hempdustry:diamond_stash_jar` · `hempdustry:netherite_stash_jar` |
| <img src="images/icons/bong.png" width="32" height="32" alt=""> | **Spliff** · **Wooden Pipe** · **Bong** · **Redstone Vaporizer** | `hempdustry:spliff` · `hempdustry:wooden_pipe` · `hempdustry:bong` · `hempdustry:vaporizer` |
| <img src="images/icons/cannabutter.png" width="32" height="32" alt=""> | **Cannabutter** · **Space Cookie** · **Dawamesk** | `hempdustry:cannabutter` · `hempdustry:space_cookie` · `hempdustry:dawamesk` |

Every id is on [Items and Blocks](Items-and-Blocks). A coloured bong is `hempdustry:<colour>_bong` (`light_gray_bong`, `tinted_bong`…).

## Packed devices and dosed edibles

A plain `/give` hands out **empty** smoking gear, an **undosed** edible that is only food, the weakest **Cannabutter** (strength 1, Rough), and a mid-band, Dank bud. What is loaded, infused or grown into an item is data on it, and `/give` can set it with item components — the same data a crafted or harvested item carries.

| Component | On | Value |
|---|---|---|
| `hempdustry:smoke_contents` | spliff, pipe, bongs, vaporizer | `{entries:[{strain:"<strain id>",count:<buds>}]}` — one entry per material in the load. *New in 2.2*, each entry may also carry `tier` (as `bud_tier` below; Dank if left out), `band_offset` (the sum of its buds' band offsets, 0 if left out) and `chemotype` (THC-dominant if left out) |
| `hempdustry:charges` | pipe, bongs, vaporizer | hits left in the bowl. Without it the load is spent after one hit |
| `hempdustry:potency` | edibles | the dose tier, 1 to 4 |
| `hempdustry:strength` | cannabutter | how much hemp went into the batch, 1 to 24 |
| `hempdustry:quality` | edibles, cannabutter | `"rough"`, `"standard"`, `"clean"` or `"perfect"` |
| `hempdustry:bud_tier` | buds, kief and hash | *New in 2.2.* `"mids"`, `"dank"`, `"top_shelf"` or `"epic"`. Dank is never written, so a Dank bud stacks with one from 2.1 |
| `hempdustry:potency_band` | buds | *New in 2.2.* `"low"`, `"mid"`, `"high"` or `"extra_high"`. Mid is never written |
| `hempdustry:resin_step` | buds | *New in 2.2.* `"very_low"`, `"low"`, `"average"`, `"rich"` or `"very_rich"` |
| `hempdustry:chemotype` | leaves, schwag, scorched hemp, decarboxylated hemp, the hash family, butter and edibles | *New in 2.2.* `"thc_dominant"`, `"balanced"`, `"cbd_dominant"`, `"cbg_dominant"` or `"cannabinoid_free"`. A bud and a seed carry none: their strain is their chemotype |

Strain ids are `hempdustry:indica`, `hempdustry:sativa`, `hempdustry:beldia`, and *from 2.2* `hempdustry:ruderalis`, `warped_kush`, `crimson`, `ender_haze`, `cherry_wine`, `white_widow`, `dud_weed`, `echo_og` and `maui_wowie`; for hash `hempdustry:hashish`, `hempdustry:filtered_hashish`, `hempdustry:charas` and `hempdustry:rosin`. A datapack strain uses its own id.

```
# A bong packed with three Purple Kush buds, a full bowl of four hits
/give @s hempdustry:bong[hempdustry:smoke_contents={entries:[{strain:"hempdustry:indica",count:3}]},hempdustry:charges=4]

# A pipe of two Lemon Haze, two hits
/give @s hempdustry:wooden_pipe[hempdustry:smoke_contents={entries:[{strain:"hempdustry:sativa",count:2}]},hempdustry:charges=2]

# A hash spliff: two Purple Kush buds and a pinch of hashish
/give @s hempdustry:spliff[hempdustry:smoke_contents={entries:[{strain:"hempdustry:indica",count:2},{strain:"hempdustry:hashish",count:1}]}]

# A spliff of three Epic Cherry Wine buds
/give @s hempdustry:spliff[hempdustry:smoke_contents={entries:[{strain:"hempdustry:cherry_wine",count:3,tier:"epic"}]}]

# Eight Epic, extra-high Purple Kush buds
/give @s hempdustry:indica_buds[hempdustry:bud_tier="epic",hempdustry:potency_band="extra_high"] 8

# Eight Perfect Space Cookies at tier 2
/give @s hempdustry:space_cookie[hempdustry:potency=2,hempdustry:quality="perfect"] 8

# The strongest butter there is
/give @s hempdustry:cannabutter[hempdustry:strength=24,hempdustry:quality="perfect"]
```

> **Minecraft 1.18.2 and 1.16.5** have no item components, and no 2.2. The same values are kept in the item's NBT, each under its component's id and in the same shape, so `/give` takes them in braces, with the ids quoted: `/give @s hempdustry:bong{"hempdustry:smoke_contents":{entries:[{strain:"hempdustry:indica",count:3}]},"hempdustry:charges":4}`.

> **Tip:** keep loads to what a device can really hold — a pipe takes 2 buds, a bong 3, the vaporizer 1, a spliff 3 — and charges to its bowl's hits: pipe 2, bong 4, vaporizer 2. The mod never makes anything bigger, so nothing is balanced for it. The numbers are the shipped device data; a datapack can change them ([Datapacks](Datapacks)). Since a plant's genes are meant to be found by growing, `/hempdustry inspect` is the way to read them off a plant; `/give` only sets them on an item.

## The time marker

*Minecraft 26.x only* (26.3, and the last builds for 26.2 and 26.1.2). Minecraft 26.x lets `/time set` take named markers, and Hempdustry adds one beside `day`, `noon`, `night` and `midnight`:

```
/time set hempdustry:four_twenty
```

It puts the Overworld at 4:20 in the afternoon (tick 10333). It tab-completes, needs the same permission level as any `/time set`, and does nothing unless you type it. More: [Minecraft 26.x](Minecraft-26.x#420-on-the-clock).

## Other vanilla commands

| Command | Use with Hempdustry |
|---|---|
| `/reload` | re-reads recipes, tags, loot tables and advancements, and puts the mod's loot additions back in with the current config. **Not** the datapack registries (strains, terpenes, the device, edible and green-out data, the grow climate, the genetics): those need a restart |
| `/gamerule hempdustry:mildew false` | *New in 2.2.* turns one of the mod's five switches off in this world alone; the others are `hempdustry:effects`, `green_outs`, `mobs_drawn_to_hemp` and `plant_stress` ([Server Guide](Server-Guide#game-rules)) |
| `/locate biome #hempdustry:indica_flower_gen` | the nearest biome where wild Purple Kush grows. There is no structure to `/locate`; a biome tag is the closest you can get. The others: `#hempdustry:indica_flower_gen_cave` (Purple Kush in lush caves), `#hempdustry:sativa_flower_gen`, `#hempdustry:sativa_flower_gen_sparse` and `#hempdustry:sativa_flower_gen_rare` (Lemon Haze, from common to rare), `#hempdustry:beldia_gen` (Beldía), and *from 2.2* one per wild strain, all listed on [Server Owners](Server-Owners#removing-wild-plants). On 1.18.2 and 1.16.5 these tags do not exist (the wild plants are placed by biome in code there) and the command is `/locatebiome` with a single biome |
| `/loot give @s loot minecraft:chests/desert_pyramid` | rolls a chest's loot table into your inventory — a quick way to check what the mod adds, and that `loot.enabled`, a loot switch or `loot.chanceMultiplier` did what you meant. Any vanilla table works: `chests/shipwreck_supply`, `chests/simple_dungeon`, `chests/village/village_plains_house`… |
| `/advancement revoke @s from hempdustry:hempdustry` | resets the whole Hempdustry tab for a player. Its root is `hempdustry:hempdustry` (*High Hopes*); `grant` instead of `revoke` gives the whole tab, hidden advancements included. *New in 2.2:* the Strains tab's root is `hempdustry:strain_gauge`. Single ones are `only hempdustry:<id>` — see [Advancements](Advancements) |
| `/datapack list enabled` | checks that a datapack with your own strain or balance files is switched on |
| `/effect clear @s` | clears active effects, as milk does — but an edible still on its way down is not an effect yet, and will still hit |

---

**See also:** [Server Owners](Server-Owners) · [Configuration](Configuration) · [Server Guide](Server-Guide) · [Items and Blocks](Items-and-Blocks) · [Datapacks](Datapacks)
