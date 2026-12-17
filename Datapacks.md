[Home](Home) › Servers & modpacks › Datapacks

Every shape of data Hempdustry 2 reads from a datapack, field by field: strains, terpenes, the smoking devices, the edibles, the green-out, the grow climate, the genetics, the recipe types, the loot entries and functions, the worldgen filters, the advancement triggers and the item components you can match. For datapack authors and pack makers. A step-by-step walk-through of adding a strain is on [Custom Strains](Custom-Strains); the tags are on [Tags](Tags).

> **New in 2.2:** strain files take [genetics keys](#genetics-keys), all optional; three new registries, [terpenes](#terpenes), the [grow climate](#grow-climate) and the [genetics](#genetics), the last two taking any subset of their keys; the Sifting Box's rates as [`hempdustry:sifting`](#sifting) recipes; [smelting that keeps the chemotype](#smelting-that-keeps-the-chemotype); [stamped crafting](#recipes-that-carry-a-strain); [loot functions](#loot-functions-and-a-condition) for the genes; named [pools on NeoForge](#pool-names-on-neoforge); a [structure filter](#the-structure-filter); new [trigger fields and triggers](#advancement-triggers) and [components](#data-components). `/hempdustry config` lists every datapack entry that replaces or adds to the mod's ([Commands](Commands)).

**On this page:** [Before you start](#before-you-start) · [Strains](#strains) · [Devices](#devices) · [Edibles](#edibles) · [Green-outs](#green-outs) · [Terpenes](#terpenes) · [Grow climate](#grow-climate) · [Genetics](#genetics) · [Recipe types](#recipe-types) · [Loot tables](#loot-tables) · [World generation](#world-generation) · [Advancement triggers](#advancement-triggers) · [Data components](#data-components) · [NeoForge-only data](#neoforge-only-data) · [Differences on Minecraft 26.2 and 26.3](#differences-on-minecraft-262-and-263) · [Differences on Minecraft 1.21.1](#differences-on-minecraft-1211) · [Minecraft 1.16.5 and 1.18.2](#minecraft-1165-and-1182)

## Before you start

**The mod's own files are the best reference.** Every file this page describes ships inside the mod's jar under `data/hempdustry/`. Copy one into your datapack at the same path, change the numbers, and you have an override. All the examples below are copied from those files.

**Where a datapack goes:** a folder (or zip) in `<world>/datapacks/` with a `pack.mcmeta` beside its `data/` folder. On a dedicated server that is `world/datapacks/`. The `pack.mcmeta` for each Minecraft version is on [Custom Strains](Custom-Strains#3-the-example-datapack).

### Two kinds of folder

Vanilla's own data types live directly under your namespace: `data/<namespace>/recipe/`, `loot_table/`, `tags/`, `advancement/`, `worldgen/`. **The seven registries Hempdustry adds live one level deeper**, under a `hempdustry/` folder, because Minecraft files a registry that is not its own under the registry's namespace:

| Registry | Folder | Which files are read |
|---|---|---|
| `hempdustry:strain` | `data/<namespace>/hempdustry/strain/<id>.json` | every file, in any namespace: each is a strain |
| `hempdustry:device` | `data/hempdustry/hempdustry/device/<id>.json` | only the four ids below, in the `hempdustry` namespace |
| `hempdustry:edible` | `data/hempdustry/hempdustry/edible/default.json` | only this one |
| `hempdustry:green_out` | `data/hempdustry/hempdustry/green_out/default.json` | only this one |
| `hempdustry:terpene` *(2.2)* | `data/<namespace>/hempdustry/terpene/<id>.json` | every file, in any namespace: each is a terpene |
| `hempdustry:grow_climate` *(2.2)* | `data/hempdustry/hempdustry/grow_climate/default.json` | only this one |
| `hempdustry:genetics` *(2.2)* | `data/hempdustry/hempdustry/genetics/default.json` | only this one |

So the mod's own Purple Kush is `data/hempdustry/hempdustry/strain/indica.json` — `hempdustry` twice, and that is correct — and a strain of yours is `data/yourpack/hempdustry/strain/whatever.json`.

### When a change takes effect

| What | Re-read by `/reload`? |
|---|---|
| Strains, terpenes, devices, edibles, green-out, grow climate, genetics | **No.** They are read once, when the world opens. Restart the server, or leave a single-player world and open it again. (Minecraft 1.16.5 and 1.18.2 re-read them: [below](#minecraft-1165-and-1182).) |
| Worldgen (placed and configured features, biome tags for generation) | No — restart, and only chunks generated afterwards change |
| Recipes (sifting included), loot tables, advancements, item, block and entity type tags | Yes |

### When something is wrong

- **A malformed file stops the world loading**, as any broken datapack entry does: a missing required field, a value out of range, an item or effect id that does not exist. The server's `logs/latest.log` says `Registry loading errors:`, then the registry (`> Errors in registry hempdustry:strain:`), the entry (`>> Errors in element yourpack:whatever:`) and what was wrong with it.
- **A file in the wrong place is silently ignored.** A strain at `data/yourpack/strain/` (no `hempdustry/` folder) is never read, and nothing is logged; neither is a device file outside the `hempdustry` namespace. If a change seems to do nothing, check the path first.
- **A missing device, edible, green-out, grow climate or genetics file** (for instance, if the mod's own data pack has been switched off) falls back to the numbers the mod shipped, with one warning in the log.
- **A misspelled key** in the grow climate or genetics file would otherwise load as the shipped number without a word, so the server names every key it does not read when it starts ([Grow climate](#grow-climate)). *New in 2.2.*
- **To see what a world runs with**, `/hempdustry config` lists each registry, how many entries it holds, and which came from a pack other than the mod's own, **replaced** or **added**; the same goes into one line of the log at start-up ([Commands](Commands)). *New in 2.2.*

### Who needs the datapack

Only the server. Strains, terpenes, devices, edibles, green-outs, the grow climate and the genetics are sent to every player who joins, so players install nothing extra. Everything on this page works the same on Fabric and NeoForge; the last sections list what is different on [Minecraft 26.2 and 26.3](#differences-on-minecraft-262-and-263), [1.21.1](#differences-on-minecraft-1211), and [1.16.5 and 1.18.2](#minecraft-1165-and-1182).

### The server config has the last word

The settings in `config/hempdustry.json` apply on top of whatever a datapack asks for: duration, cooldown, green-out and onset multipliers, the level caps (`maxLevel`, `maxBuffLevel`) and the switches for effects, debuffs, Hunger, Nausea and green-outs. See [Configuration](Configuration). What neither layer reaches: a device's durability and enchantability, which are part of the item.

## Strains

*`seeds` and `flower` optional, and seven new optional fields: new in 2.1. The genetics keys, `label` and `dose_buys_time`: new in 2.2.*

A strain is anything that packs into a spliff, pipe, bong or vaporizer: its name, its colour, what one hit does, and since 2.2 its chemotype, its terpene and the genes its plants roll. The plants are strains, and so are hashish, charas, filtered hashish, rosin, scorched hemp and schwag — strains with no seeds and no wild plant. A datapack can rebalance any of them by overriding its file, or add new ones that reuse existing items.

**Path:** `data/<namespace>/hempdustry/strain/<id>.json`. The strain's id is `<namespace>:<id>`.

### Fields

| Field | Type | Required? | Default | Meaning |
|---|---|---|---|---|
| `translation_key` | string | **yes** | — | Lang key of the name shown on loaded items ("%s Pipe", "%s Spliff"…). A datapack cannot add lang lines, so a key no lang file has shows raw; reuse an existing one (an item's own name key works) or ship the line in a resource pack. |
| `color` | integer | **yes** | — | The tint of the load on every pipe, bong, vaporizer and moon rock, and on the shared spliff art, as a plain number: `0xRRGGBB` written in decimal (`0xB57BFF` is `11893759`). Tinting multiplies, so the colour is the *brightest* the load can look. |
| `buds` | item id | **yes** | — | The item that packs. One of it in a packing recipe is `dose_per_item` worth of dose. |
| `seeds` | item id | no | none | The seed that plants this strain. Any strain with `seeds` has them added to the hemp-seed pools in grass and chests, and listed in the creative tab. |
| `flower` | block id | no | none | Its wild plant. **Having a `flower` is what makes a strain "a plant"** (see below). |
| `model_index` | integer | no | `0` | Which bespoke spliff art it wears. `0` = none of its own: the shared art, tinted with `color`. 1–99 are reserved for the mod; see [model_index](#model_index). |
| `dose_per_item` | integer | no | `1` | How much dose one `buds` item is worth. Rosin is `3`: one piece is a whole bowl. |
| `green_out_factor` | number | no | `1.0` | Widens the green-out odds: `2.0` halves the risk; `0` or below means this strain never greens you out. |
| `cough_factor` | number | no | `1.0` | Widens the cough odds the same way: `2.0` halves them, `0.5` doubles them; `0` or below, never. The cough is only a sound. |
| `effects` | list of effects | no | empty | What one hit does, below. An empty list is allowed: the hit does nothing. |
| `chemotype` | `thc_dominant`, `balanced`, `cbd_dominant`, `cbg_dominant`, `cannabinoid_free` | no | `thc_dominant` | *New in 2.2.* What the plant makes, and so which of its effects a hit gives and how strong ([Genetics](Genetics)). Stamped on its leaves, schwag, hash and decarboxylated hemp. |
| `terpene` | terpene id | no | none | *New in 2.2.* Its signature smell, from the [terpene registry](#terpenes): a word on the tooltip and the colour of its smoke. No effect. A terpene the world does not define still loads; the strain smokes plain. |
| `smoke_color` | integer | no | the terpene's colour | *New in 2.2.* The colour of its smoke when it should not be its terpene's (schwag's is `11049582`). |
| `jar_color` | integer | no | `color` | *New in 2.2.* The colour of its buds' pistils in a Stash Jar, for a strain whose `color` would vanish on a green bud. |
| `potency` | object | no | below | *New in 2.2.* A mid bud's worth at the oven, and the odds of each potency band a plant rolls ([Genetics keys](#genetics-keys)). |
| `plant` | object | no | below | *New in 2.2.* The genes a plant rolls when planted: `grow_quality`, `resistances`, `resin` ([Genetics keys](#genetics-keys)). |

**Each effect:**

| Field | Type | Required? | Default | Meaning |
|---|---|---|---|---|
| `effect` | effect id | **yes** | — | Any status effect, e.g. `minecraft:speed`. |
| `base_amplifier` | integer | no | `0` | The amplifier at dose 1 (`0` is level I). |
| `scales` | boolean | no | `true` | Whether dose raises it: one level per item of dose after the first. `false` keeps it at `base_amplifier`. |
| `duration_factor` | number | no | `1.0` | Its share of the device's duration. `0.25` lasts a quarter as long. Never less than one tick. |
| `on_exhale` | boolean | no | `false` | Lands with the exhale, 38 ticks (about 2 s) after the hit, instead of on the hit. |
| `chance` | number, 0–1 | no | `1.0` | The odds it lands at all, rolled on every hit. |
| `max_amplifier` | integer, 0–255 | no | `255` | The highest amplifier dose may push it to. |
| `label` | `thc`, `cbd`, `strain`, `smoke` | no | `thc` if `scales`, else `strain` | *New in 2.2.* What the effect comes from, and so what makes it stronger: `thc` follows the THC dose (none from a CBD-dominant bud, about half from a balanced one); `cbd` is flat, its length following the CBD share; `strain` is the plant's own trait, flat whatever the chemotype; `smoke` follows how much is burned. When it is set, it decides whether dose raises the level, and `scales` is not read. |
| `dose_buys_time` | boolean | no | `false` | *New in 2.2.* For a `strain` or `smoke` effect whose level buys nothing: every bud past the first adds half the device's duration (otherwise only buds past the buff cap do). Maui Wowie's Water Breathing and Dolphin's Grace use it. |

So the shortest useful effect is `{"effect": "minecraft:speed"}`: level I, rising with dose, for the device's whole duration, on every hit.

### How the numbers combine

- **Level:** `base_amplifier + (dose − 1)` for an effect that scales (since 2.2, a `thc` effect counts the THC dose: the dose weighed by chemotype and potency band), capped at `max_amplifier`; then the server's caps — helpful effects stop at `maxBuffLevel` (level II by default), everything at `maxLevel`. Dose counts per strain: in a load of two buds and one hash, each applies its own effects at its own count.
- **Length:** the device's `duration_ticks` × `duration_factor` × the config's `durationMultiplier`. Each item of dose past the buff cap adds half the device's duration (the buffs have stopped rising; the costs have not), so a bong of three lasts half as long again.
- **A bud paired with a concentrate** goes one level past the cap. A "concentrate" here is any strain with no `flower` and at least one helpful effect — so a resin strain you add counts too.
- **Green-out odds** for a hit: the [green-out file](#green-outs)'s odds for the dose, widened by the device's `green_out_factor` and by the load's main strain's `green_out_factor` (the entry with the largest count; a tie goes to the plant). **Cough odds:** the device's `cough_one_in` widened by the main strain's `cough_factor`.

### Genetics keys

*New in 2.2.* Every key below is optional, and so is every object: a strain file from 2.1 has none of them and loads. What the genes do in play is on [Genetics](Genetics); what each step is worth is the [genetics file](#genetics). A walk-through with a full file is on [Custom Strains](Custom-Strains#5-give-it-genetics).

**`potency`**:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `base` | integer, 1–64 | `4` | What a mid bud is worth: decarboxylated hemp at the oven, and its weight in a bowl (4 is one dose of THC). Every shipped strain has 4. |
| `low`, `mid`, `high`, `extra_high` | integer, 0–1000 each | `25`, `50`, `25`, `0` | The weight of each potency band a plant rolls at planting. A band left out keeps its default weight. They need not add up to 100. |

**`plant.grow_quality`**:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `base_luck` | integer, −64–64 | `0` | Luck every harvest of the strain starts from, before the care it got. |
| `poor`, `average`, `good`, `elite` | integer, 0–1000 each | `20`, `50`, `25`, `5` | The weight of each quality gene a plant rolls. A gene left out keeps its default weight. |

**`plant.resistances`**: one entry for each of `dry_ground`, `overwatering`, `light` and `mildew`. An entry is either a step, `very_weak`, `weak`, `neutral`, `resistant` or `very_resistant`, which means that step is the most likely and the rest follow one shared spread:

| Most likely step | very weak / weak / neutral / resistant / very resistant |
|---|---|
| `very_weak` | 60 / 25 / 15 / 0 / 0 |
| `weak` | 19 / 62 / 12 / 7 / 0 |
| `neutral` | 7 / 12 / 62 / 12 / 7 |
| `resistant` | 0 / 7 / 12 / 62 / 19 |
| `very_resistant` | 0 / 0 / 15 / 25 / 60 |

…or an object of weights, `{"weak": 5, "neutral": 20, "resistant": 60, "very_resistant": 15}`, where a step left out weighs 0 and at least one must weigh more. **An entry left out takes the spread around neutral**, so plants of a strain with no `resistances` vary like everyone else's. To keep every plant neutral on one phenomenon, write `{"neutral": 100}` for it.

**`plant.resin`**:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `very_low`, `low`, `average`, `rich`, `very_rich` | integer, 0–1000 each | `0` | The weight of each resin step a plant rolls. A step left out weighs 0; if all are 0, the plant rolls average. |
| `texture` | `dry`, `even`, `sticky` | `even` | Which route a rich plant's bonus pays: the sieve (`dry`), the rub (`sticky`), or half each. |

With no `resin` at all, every plant rolls average and even, as every bud sieved before 2.2.

The plant-less strains (the hash family, scorched hemp, schwag) are written with no `plant` and no `potency`.

### What `flower` decides

A strain with a `flower` is a plant; one without is resin (or something stranger). The mod keys several things on it:

| | With `flower` | Without |
|---|---|---|
| Creative tab | its buds and flower join the plant run | its buds appear only where that item already does |
| Spliff in the creative tab | listed | not listed (a joint needs something to burn) |
| Paired with a concentrate in one load | gets the extra level | counts as the concentrate, if it has a helpful effect |
| Vaporizer bowl finished | hands back Scorched Hemp | hands back nothing |

Packing into a pipe, bong or vaporizer works for **every** strain: the packing recipe looks the item up in the strain registry. Spliffs, hash spliffs and moon rocks are crafting recipes per strain; the mod ships them for its own strains, and a datapack can add more ([below](#recipes-that-carry-a-strain)).

### model_index

Only the **Spliff** has per-strain art; every pipe, bong, vaporizer and moon rock is the shared art tinted with `color`. The spliff's look is chosen by the strain's `model_index`: the mod's art sits at 1 (Purple Kush), 2 (Lemon Haze), 7 (Beldía) and, since 2.2, 8 to 16 (Warped Kush, Ruderalis, Crimson Weed, Ender Haze, Cherry Wine, White Widow, Dud Weed, Echo OG, Maui Wowie), and **every other index wears the shared tinted spliff**. So:

- **`0` — use this for any strain you add.** The shared tinted spliff.
- **1–99 are reserved for the mod.** A strain from another namespace in that range gets a warning in the log; at 1, 2 or 7–16 it wears that shipped strain's spliff, anywhere else the tinted one.
- **100 and up are for a mod or resource pack that ships art.** Without an entry of its own in `assets/hempdustry/items/spliff.json`, a strain at 100 wears the tinted spliff. See [Resource Packs](Resource-Packs#per-strain-art). Two strains with the same non-zero index get a warning too.

### The shipped strains

| Strain id | Name | `model_index` | `chemotype` | `terpene` | seeds / flower |
|---|---|---|---|---|---|
| `hempdustry:indica` | Purple Kush | 1 | THC | linalool | yes |
| `hempdustry:sativa` | Lemon Haze | 2 | THC | limonene | yes |
| `hempdustry:hashish` | Hashish | 3 | THC | — | — |
| `hempdustry:charas` | Charas | 4 | THC | — | — |
| `hempdustry:filtered_hashish` | Filtered Hashish | 5 | THC | — | — |
| `hempdustry:rosin` | Rosin | 6 | THC | — | — |
| `hempdustry:beldia` | Beldía | 7 | balanced | myrcene | yes (its wild plant is its own crop) |
| `hempdustry:warped_kush` *(2.2)* | Warped Kush | 8 | THC | eucalyptol | yes (its own crop) |
| `hempdustry:ruderalis` *(2.2)* | Ruderalis | 9 | balanced | pinene | yes (its own crop) |
| `hempdustry:crimson` *(2.2)* | Crimson Weed | 10 | THC | caryophyllene | yes (its own crop) |
| `hempdustry:ender_haze` *(2.2)* | Ender Haze | 11 | balanced | terpinolene | yes (its own crop) |
| `hempdustry:cherry_wine` *(2.2)* | Cherry Wine | 12 | CBD | geraniol | yes |
| `hempdustry:white_widow` *(2.2)* | White Widow | 13 | THC | nerolidol | yes |
| `hempdustry:dud_weed` *(2.2)* | Dud Weed | 14 | cannabinoid-free | humulene | yes (no wild plant: its crop) |
| `hempdustry:echo_og` *(2.2)* | Echo OG | 15 | CBG | borneol | yes (its own crop) |
| `hempdustry:maui_wowie` *(2.2)* | Maui Wowie | 16 | THC | ocimene | yes |
| `hempdustry:scorched_hemp` | Scorched Hemp | 0 | THC | — | — |
| `hempdustry:schwag` | Schwag | 0 | THC | — | — |

Each file is named after the id's path (`indica.json`). Industrial Hemp and Ditchweed are plants but not strains: they make no buds. All are in `data/hempdustry/hempdustry/strain/`. The effects of each are on [Strains](Strains) and [Smoking](Smoking).

**Example** — Purple Kush, `data/hempdustry/hempdustry/strain/indica.json`:

```json
{
  "buds": "hempdustry:indica_buds",
  "chemotype": "thc_dominant",
  "color": 11893759,
  "effects": [
    {
      "effect": "minecraft:resistance"
    },
    {
      "effect": "minecraft:hunger"
    },
    {
      "effect": "minecraft:mining_fatigue"
    }
  ],
  "flower": "hempdustry:indica_flower",
  "model_index": 1,
  "plant": {
    "grow_quality": {
      "average": 50,
      "base_luck": 0,
      "elite": 5,
      "good": 25,
      "poor": 20
    },
    "resin": {
      "average": 25,
      "low": 5,
      "rich": 50,
      "texture": "even",
      "very_rich": 20
    },
    "resistances": {
      "dry_ground": "neutral",
      "light": "neutral",
      "mildew": "weak",
      "overwatering": "resistant"
    }
  },
  "potency": {
    "base": 4,
    "extra_high": 0,
    "high": 25,
    "low": 25,
    "mid": 50
  },
  "seeds": "hempdustry:indica_seeds",
  "terpene": "hempdustry:linalool",
  "translation_key": "hempdustry.strain.indica"
}
```

**Example** — the 2.1 fields of Beldía's file, with a flat effect, an effect on the exhale for a quarter of the time, and a harsher smoke (the shipped file also has its genetics keys: `"chemotype": "balanced"`, `"terpene": "hempdustry:myrcene"`, `potency` and `plant`):

```json
{
  "buds": "hempdustry:beldia_buds",
  "color": 14264654,
  "cough_factor": 0.5,
  "effects": [
    {
      "effect": "minecraft:invisibility",
      "scales": false
    },
    {
      "duration_factor": 0.25,
      "effect": "minecraft:blindness",
      "on_exhale": true,
      "scales": false
    },
    {
      "effect": "minecraft:hunger"
    }
  ],
  "flower": "hempdustry:beldia_crop",
  "model_index": 7,
  "seeds": "hempdustry:beldia_seeds",
  "translation_key": "hempdustry.strain.beldia"
}
```

Rosin's file adds `"dose_per_item": 3` and `"green_out_factor": 2.0` to the same shape. **Example** — an effect labelled for 2.2, Echo OG's Hush, which comes from the plant and not from a cannabinoid: `{"effect": "hempdustry:hush", "label": "strain"}`.

### Caveats

- **Overriding a shipped strain replaces the whole file.** Copy it complete and change what you want; leave out `seeds` and `flower` and Purple Kush stops being a plant. A file copied from 2.1 has no genetics keys: it loads, its plants take the defaults, and the server's log names the keys it left out ([Custom Strains](Custom-Strains#a-strain-file-from-21)).
- **Give each strain its own `buds` item.** Two strains may name the same item (the creative tab copes), but packing it always gives the same one of them: the mod's own strain if one is, otherwise the one with the lowest id (namespace first, then path). The other never comes out of a packing grid.
- **`seeds` puts those seeds into the loot.** Every strain's seeds share the hemp-seed roll in grass and chests at equal weight, so a strain naming another strain's seeds doubles that seed's share, and one naming `minecraft:wheat_seeds` puts wheat seeds into it.
- **Avoid a shipped strain's path in your own namespace** (`yourpack:indica`): recipe viewers build their packing pages from the path.
- **Removing a strain is safe for items.** A spliff, pipe or bong loaded with a strain the world no longer has keeps its other contents, or comes back empty (a spliff becomes an inert one), with a warning in the log; nothing is deleted.
- A datapack cannot add items, blocks, crops, textures or lang lines. What it can do with what exists is on [Custom Strains](Custom-Strains).

## Devices

*New in 2.1.*

How each smokeable smokes: one file per device. **Path:** `data/hempdustry/hempdustry/device/<id>.json`, where `<id>` is `wooden_pipe`, `bong` (every bong, all eighteen glasses), `vaporizer` or `spliff`. Only these four, only in the `hempdustry` namespace — override a file by writing your own at the same path.

| Field | Type | Required? | Meaning |
|---|---|---|---|
| `duration_ticks` | integer, ≥ 1 | **yes** | How long a hit's effects last, before each effect's `duration_factor` (20 ticks = 1 s). |
| `cooldown_ticks` | integer, ≥ 0 | **yes** | The cooldown after a hit, on every smokeable at once. |
| `cough_one_in` | integer, ≥ 0 | **yes** | The odds of a cough per hit, 1 in N; `0` never. Widened by the strain's `cough_factor`. |
| `nausea_one_in` | integer, ≥ 0 | **yes** | The odds of a short Nausea (7 s) per hit, 1 in N; `0` never. Not rolled on a hit that greens out. |
| `green_out_factor` | number | **yes** | Widens the green-out odds: `2.0` halves them; `0` or below rules a green-out out. |
| `bowl` | object | no | Pipe, bong and vaporizer only. Left out, the device keeps its built-in bowl. The spliff's is never read: how big a spliff rolls is its crafting recipes. |
| `bowl.hits` | integer, ≥ 1 | yes, in a bowl | Hits one packing gives. |
| `bowl.max_dose` | integer, ≥ 1 | yes, in a bowl | The most dose one load may hold — the highest level the device reaches. Measured on the load's largest entry, which is why rosin (3 a piece) fits only the bong. |
| `bowl.spent_yield` | integer, ≥ 0 | yes, in a bowl | Scorched Hemp handed back when a bowl of plant matter is finished. |

Wearing the whole hemp outfit doubles the cough and nausea N (half as likely); see [Hemp Outfit](Hemp-Outfit).

**The shipped numbers:**

| File | `duration_ticks` | `cooldown_ticks` | `cough_one_in` | `nausea_one_in` | `green_out_factor` | `bowl` hits / max_dose / spent_yield |
|---|---|---|---|---|---|---|
| `wooden_pipe` | 700 (35 s) | 60 (3 s) | 4 | 50 | 1.0 | 2 / 2 / 0 |
| `bong` | 1000 (50 s) | 100 (5 s) | 3 | 5 | 1.0 | 4 / 3 / 0 |
| `vaporizer` | 800 (40 s) | 60 (3 s) | 50 | 200 | 1.0 | 2 / 1 / 1 |
| `spliff` | 900 (45 s) | 80 (4 s) | 6 | 500 | 2.0 | — |

**Example** — `data/hempdustry/hempdustry/device/bong.json`:

```json
{
  "bowl": {
    "hits": 4,
    "max_dose": 3,
    "spent_yield": 0
  },
  "cooldown_ticks": 100,
  "cough_one_in": 3,
  "duration_ticks": 1000,
  "green_out_factor": 1.0,
  "nausea_one_in": 5
}
```

> **Watch out:** every field but `bowl` is required, so an override must be the whole file. A device's durability (hits before it breaks) and enchantability are not here; they are part of the item.

## Edibles

*New in 2.1. `labels`: new in 2.2.*

What every edible does — one bundle for all six, because the strain's identity ends in the Decarboxylator. **Path:** `data/hempdustry/hempdustry/edible/default.json`, and only that file.

| Field | Type | Meaning |
|---|---|---|
| `qualities` | object | One entry for each cannabutter quality — `rough`, `standard`, `clean`, `perfect` — **all four required**. |
| `qualities.<q>.onset_ticks` | `{min, mode, max}`, integers ≥ 1 | When an edible of that quality kicks in: never before `min`, never after `max`, most often at `mode` (a triangular roll). Must be `min ≤ mode ≤ max`. |
| `qualities.<q>.duration_ticks` | integer ≥ 1 | How long a tier-IV high of that quality lasts. |
| `tier_share` | 4 numbers > 0 | Each potency tier's share of that length, tier I first. |
| `effects` | list | The effects of the high, below. |
| `effects[].effect` | effect id | The effect. |
| `effects[].amplifier_by_tier` | 4 integers, 0–255 | Its amplifier at tiers I–IV. |
| `effects[].arrives_ticks` | integer ≥ 0 | How long after the onset it lands. It lasts to the end of the high. |
| `effects[].duration_by_tier` | 4 integers ≥ 1, optional | A length of its own per tier, instead of "to the end of the high". Not scaled by the server's duration multiplier. |
| `effects[].amplifier_by_quality` | object, optional | `{"<quality>": [4 amplifiers]}` — replaces `amplifier_by_tier` for the qualities it names. |
| `effects[].labels` | list of `thc`, `cbd`, optional | *New in 2.2.* What the effect answers to: `thc` takes the edible's THC tier, `cbd` its CBD tier (flat at level I). An effect with both comes from whichever tier gives it the longer run, never the two added. Default `["thc"]`, what every 2.1 effect meant. |

So a high lasts `duration_ticks` × the tier's `tier_share` × the config's `durationMultiplier`, and each effect runs from `onset + arrives_ticks` to the end of it. The tier is the edible's potency, I–IV, set when it is baked ([Cannabutter](Cannabutter)). The config's `onsetMultiplier` scales the whole onset window. Lists of four are exactly four: the tiers are fixed.

**The shipped numbers:**

| Quality | Onset min / most likely / max | Length at tier IV |
|---|---|---|
| `rough` | 900 / 2400 / 5200 (0:45 / 2:00 / 4:20) | 3600 (3:00) |
| `standard` | 1100 / 2000 / 3900 (0:55 / 1:40 / 3:15) | 5400 (4:30) |
| `clean` | 1300 / 1800 / 2700 (1:05 / 1:30 / 2:15) | 7200 (6:00) |
| `perfect` | 1740 / 1800 / 1860 (1:27 / 1:30 / 1:33) | 9600 (8:00) |

`tier_share` is 0.625, 0.75, 0.875 and 1.0. The effects: Slowness from the onset (I, I, II, II by tier; I at every tier from Perfect butter), Absorption I–IV and Resistance I at +160 ticks (8 s), Hunger I at +400 (20 s), Regeneration I at +600 (30 s) for 100–400 ticks (5–20 s) by tier. Helpful effects are then held to the server's `maxBuffLevel`, so Absorption stops at II by default. *Since 2.2* Slowness and Regeneration answer `thc` and `cbd`, so CBD butter gives Slowness I and Regeneration I and nothing else; Absorption, Resistance and Hunger are THC's alone.

<details><summary>The whole shipped file</summary>

```json
{
  "effects": [
    {
      "amplifier_by_quality": {
        "perfect": [0, 0, 0, 0]
      },
      "amplifier_by_tier": [0, 0, 1, 1],
      "arrives_ticks": 0,
      "effect": "minecraft:slowness",
      "labels": ["thc", "cbd"]
    },
    {
      "amplifier_by_tier": [0, 1, 2, 3],
      "arrives_ticks": 160,
      "effect": "minecraft:absorption"
    },
    {
      "amplifier_by_tier": [0, 0, 0, 0],
      "arrives_ticks": 160,
      "effect": "minecraft:resistance"
    },
    {
      "amplifier_by_tier": [0, 0, 0, 0],
      "arrives_ticks": 400,
      "effect": "minecraft:hunger"
    },
    {
      "amplifier_by_tier": [0, 0, 0, 0],
      "arrives_ticks": 600,
      "duration_by_tier": [100, 200, 300, 400],
      "effect": "minecraft:regeneration",
      "labels": ["thc", "cbd"]
    }
  ],
  "qualities": {
    "clean": {
      "duration_ticks": 7200,
      "onset_ticks": { "max": 2700, "min": 1300, "mode": 1800 }
    },
    "perfect": {
      "duration_ticks": 9600,
      "onset_ticks": { "max": 1860, "min": 1740, "mode": 1800 }
    },
    "rough": {
      "duration_ticks": 3600,
      "onset_ticks": { "max": 5200, "min": 900, "mode": 2400 }
    },
    "standard": {
      "duration_ticks": 5400,
      "onset_ticks": { "max": 3900, "min": 1100, "mode": 2000 }
    }
  },
  "tier_share": [0.625, 0.75, 0.875, 1.0]
}
```

(The shipped file is the same data with every list written one value per line.)

</details>

## Green-outs

*New in 2.1.*

What smoking too much costs. **Path:** `data/hempdustry/hempdustry/green_out/default.json`, and only that file. Every field is required.

| Field | Type | Meaning |
|---|---|---|
| `one_in_by_dose` | list of integers ≥ 0, at least one | The odds of a green-out per hit as 1 in N, dose 1 first; `0` is never. The last entry holds for every higher dose. |
| `full_from_dose` | integer ≥ 1 | From this dose a green-out is the full one: it ends every helpful effect of a kind the mod hands out (whatever gave it), empties saturation, and locks smoking out. Below it, it is "the spins". |
| `spins` | list of effects | What the spins give, written as vanilla writes a potion's custom effects: `id`, `amplifier`, `duration`, and optionally `ambient`, `show_particles`, `show_icon`. |
| `full` | list of effects | The same, for the full green-out. |
| `lockout_ticks` | integer ≥ 0 | After a full green-out, the cooldown on every smokeable, in place of the device's own. |

A green-out replaces the hit's effects; what it *does* beyond these lists is the mod's own. The odds are then widened by the device's and the strain's `green_out_factor` and divided by the config's `greenOutChanceMultiplier`.

**Example** — the shipped file, `data/hempdustry/hempdustry/green_out/default.json`, one effect to a line (dose 1 never, dose 2 1 in 12, dose 3 and up 1 in 4; the spins last 15–20 s, the full one 30–35 s and locks smoking for 60 s):

```json
{
  "full": [
    { "duration": 700, "id": "minecraft:nausea", "show_icon": true },
    { "amplifier": 1, "duration": 600, "id": "minecraft:slowness", "show_icon": true },
    { "amplifier": 1, "duration": 600, "id": "minecraft:weakness", "show_icon": true },
    { "amplifier": 1, "duration": 600, "id": "minecraft:mining_fatigue", "show_icon": true }
  ],
  "full_from_dose": 3,
  "lockout_ticks": 1200,
  "one_in_by_dose": [0, 12, 4],
  "spins": [
    { "duration": 400, "id": "minecraft:nausea", "show_icon": true },
    { "amplifier": 1, "duration": 300, "id": "minecraft:slowness", "show_icon": true },
    { "amplifier": 1, "duration": 300, "id": "minecraft:weakness", "show_icon": true },
    { "amplifier": 1, "duration": 300, "id": "minecraft:mining_fatigue", "show_icon": true }
  ]
}
```

## Terpenes

*New in 2.2.*

A terpene is a smell: a name on a strain's tooltip and the colour its smoke takes. It changes nothing a strain does. **Path:** `data/<namespace>/hempdustry/terpene/<id>.json`, in any namespace; a strain names one in its `terpene` field.

| Field | Type | Required? | Meaning |
|---|---|---|---|
| `translation_key` | string | **yes** | Lang key of its name, shown on the tooltip of the buds and anything loaded with them. As for a strain, a datapack cannot add the line. |
| `color` | integer | **yes** | Its colour, `0xRRGGBB` in decimal. The smoke mixes a third of it into its grey, the vaporizer's cloud a quarter into its white. |

The twelve shipped, in `data/hempdustry/hempdustry/terpene/`: `borneol`, `caryophyllene`, `eucalyptol`, `geraniol`, `humulene`, `limonene`, `linalool`, `myrcene`, `nerolidol`, `ocimene`, `pinene`, `terpinolene`. Linalool's file:

```json
{
  "color": 12165362,
  "translation_key": "hempdustry.terpene.linalool"
}
```

## Grow climate

*New in 2.2.*

One file holds the numbers of the [grow climate](Grow-Climate): powdery mildew's odds and what scales them, the Grow Fan's lane, the Dehumidifier's and the UV-C Lamp's reach, the odds of each cause of plant stress, and bone meal's failures. **Path:** `data/hempdustry/hempdustry/grow_climate/default.json`. Only that entry is read; a file under another name or namespace is loaded and does nothing.

**Every key is optional, nested ones too.** A key you leave out keeps the mod's number, so a pack writes only what it changes, and a later version that adds a key does not break it. A value out of range stops the world loading, as any broken datapack entry does. A key the mod does not read (a misspelling) is named in the log when the server starts: `hempdustry:grow_climate hempdustry:default (file/yourpack) fan.wide: not a key this version reads, so it changes nothing (misspelled?)`. With no file at all (the mod's own data pack switched off), the mod uses the numbers below and logs one warning.

A key ending in `_one_in` is odds: a larger number is rarer. What each number does in play is on [Server Owners](Server-Owners#the-grow-climate-file).

| Key | Default | Range |
|---|---|---|
| `onset_one_in` | `1500` | 1 or more |
| `spread_one_in` | `100` | 1 or more |
| `air.open`, `air.stirred`, `air.still` | `1.0`, `3.0`, `6.0` | 0–64 |
| `humidity.dry`, `humidity.normal`, `humidity.damp`, `humidity.soaked` | `0.5`, `1.0`, `2.0`, `4.0` | 0–64 |
| `biome.dry_below_downfall`, `biome.wet_from_downfall`, `biome.wet_from_temperature` | `0.3`, `0.85`, `0.5` | any number |
| `wet_reach` | `2` | 0–4 |
| `trimmed` | `0.75` | 0–64 |
| `fan.ahead` | `9` | 1–16 |
| `fan.side`, `fan.below`, `fan.above` | `2`, `3`, `1` | 0–4; 5 to 8 read as 4, with a warning; above 8 refuses the file |
| `dehumidifier.reach`, `dehumidifier.below`, `dehumidifier.above` | `4`, `2`, `2` | 0–8 |
| `dehumidifier.dries` | `2` | 0–3 |
| `dehumidifier.steps_per_level` | `64` | 1 or more |
| `uvc_lamp.reach` | `2` | 0–8 |
| `uvc_lamp.cure_one_in` | `16` | 1–1,000,000 |
| `uvc_lamp.night_factor` | `0.5` | 0–64 |
| `stress.overfed_one_in`, `stress.overwatered_one_in`, `stress.dry_bed_one_in`, `stress.stagnant_one_in`, `stress.dry_field_one_in` | `9`, `4`, `3`, `6`, `20` | 1–1,000,000 |
| `bone_meal_fails_one_in` | `3` | 1–1,000,000 |

**Example** — a server whose farms are big greenhouses: mildew half as likely to start, soaked rooms a little kinder, a fan lane three blocks longer and seven wide, and a UV-C Lamp that covers a 7 × 7 square:

```json
{
  "onset_one_in": 3000,
  "humidity": {
    "soaked": 3.0
  },
  "fan": {
    "ahead": 12,
    "side": 3
  },
  "uvc_lamp": {
    "reach": 3
  }
}
```

The numbers are sent to every player, so JEI and REI show the server's lane and reach. The config's `world.mildew` and `world.plantStress`, and their game rules, still switch mildew and stress off whatever this file says ([Configuration](Configuration)).

## Genetics

*New in 2.2.*

One file says what each step of a gene is worth, for every strain at once: each bud tier, potency band, resin step and resistance step ([Genetics](Genetics)). The odds of rolling each step are per strain, in the strain's own file ([Genetics keys](#genetics-keys)). **Path:** `data/hempdustry/hempdustry/genetics/default.json`. It reads like the grow climate file: every key optional, nested ones too; a value out of range stops the world loading; an unknown key is named in the log; no file at all means the numbers below. What each number does is on [Server Owners](Server-Owners#the-genetics-file).

**Bud tiers** are one object per tier under `tiers` (a `mids` object at the top of the file is not read):

| Key | `mids` | `dank` | `top_shelf` | `epic` | Range |
|---|---|---|---|---|---|
| `tiers.<tier>.weight` | `60` | `35` | `0` | `-6` | −1024–1024 |
| `tiers.<tier>.quality` | `-10` | `4` | `6` | `2` | −64–64 |
| `tiers.<tier>.cough` | `1.5` | `1.0` | `0.5` | `0.0` | 0–4 |
| `tiers.<tier>.duration` | `0.75` | `1.0` | `1.25` | `1.5` | 0.25–2 |
| `tiers.<tier>.nausea` | `1.0` | `0.75` | `0.5` | `0.0` | 0–4 |
| `tiers.<tier>.green_out` | `1.0` | `0.75` | `0.5` | `0.25` | 0–4 |

**Bands, resin and resistances:**

| Key | Default | Range |
|---|---|---|
| `band_offsets.low` | `-1` | −3–0 |
| `band_offsets.high`, `band_offsets.extra_high` | `1`, `2` | 0–4 |
| `resin.sieve.very_low`, `resin.sieve.low` | `0.5`, `0.75` | 0–1 |
| `resin.sieve.rich`, `resin.sieve.very_rich` | `1.5`, `2.0` | 1–4 |
| `resin.rub_one_in.very_low`, `resin.rub_one_in.low` | `8`, `6` | 4–64 |
| `resin.rub_one_in.rich`, `resin.rub_one_in.very_rich` | `3`, `2` | 1–4 |
| `resin.sieve_share.dry`, `.even`, `.sticky` | `1.0`, `0.5`, `0.5` | 0–1 |
| `resin.rub_share.dry`, `.even`, `.sticky` | `0.0`, `0.5`, `1.0` | 0–1 |
| `resistance.stress_factor.very_weak`, `.weak` | `2.0`, `1.5` | 1–8 |
| `resistance.stress_factor.resistant`, `.very_resistant` | `0.5`, `0.25` | 0–1 |
| `resistance.light_loss_age.very_weak`, `.weak` | `3`, `3` | 1–4 |
| `resistance.light_loss_age.resistant`, `.very_resistant` | `4`, `4` | 4–7 |
| `resistance.ignores_lost_light.resistant`, `.very_resistant` | `0.5`, `0.75` | 0–1 |

The middle of each ladder (a mid band, an average resin step, a neutral resistance) is not in the file and does not move, so buds and plants from 2.1, which read as those middles, never change. The ranges keep each step on its side of the middle.

**Example** — Top Shelf and Epic buds a little easier to reach, and a very rich plant worth more at the sieve:

```json
{
  "tiers": {
    "mids": { "weight": 45 },
    "top_shelf": { "weight": 5 }
  },
  "resin": {
    "sieve": { "very_rich": 2.5 }
  }
}
```

## Recipe types

Every recipe the mod has is an ordinary datapack recipe in `data/<namespace>/recipe/`, so a datapack, KubeJS or CraftTweaker can add, change or override them; `/reload` re-reads them. JEI and REI show the machine types (and EMI on 1.21.1). Override a shipped recipe by writing a file at the same path in the `hempdustry` namespace.

Ingredients are written the way vanilla writes them on each Minecraft version: on 1.21.11 a plain id (`"hempdustry:kief"`), a tag (`"#hempdustry:milk_buckets"`) or a list; on 1.21.1 an object (`{"item": "hempdustry:kief"}`, `{"tag": "hempdustry:milk_buckets"}`). Results are vanilla's item stack: `id`, optional `count` and `components`. The examples below are 1.21.11's.

| Type | What it is |
|---|---|
| `hempdustry:decarboxylating` | one Decarboxylator tray: an ingredient in, a stack out |
| `hempdustry:infusing` | the whole Infuser: what plays each part, and what comes out |
| `hempdustry:pressing` | one Hemp Press squeeze: an ingredient in, a stack out *(new in 2.1)* |
| `hempdustry:sifting` | what one piece is worth on the Sifting Box's screen *(new in 2.2)* |
| `hempdustry:stamped_smelting` | vanilla smelting whose result keeps the chemotype *(new in 2.2)* |
| `hempdustry:stamped_shaped`, `hempdustry:stamped_shapeless` | vanilla crafting that hands the grid's genes and chemotype to a spliff or moon rock *(new in 2.2)* |
| `hempdustry:infused_shaped`, `hempdustry:infused_shapeless` | crafting recipes that copy a cannabutter's potency and quality onto the result |
| `hempdustry:container_carried` | a shapeless crafting recipe that hands back no containers |
| `hempdustry:packing` | the one special recipe that packs devices; not a format to write |
| `hempdustry:stash_jar_upgrade` | the special recipe that moves a Stash Jar up a size; not a format to write *(new in 2.2)* |

### Decarboxylating

| Field | Meaning |
|---|---|
| `ingredient` | What goes on a tray. |
| `result` | What one item of it becomes. |
| `count_from_strain` | *New in 2.2.* Optional, `false` by default. `true` for a strain's buds: the oven then gives the strain's `potency.base`, moved by the bud's band (a Low bud one less, a High one one more, an Extra-High two more), and the result's `count` is only what a recipe viewer shows. Without it the recipe's own `count` is what the oven gives, as in 2.1; if that differs from the strain's base, the log says so once at start-up. |

There is no cook time per recipe: the oven runs one clock for its three trays (and the config's `machineSpeedMultiplier` scales it). *Since 2.2* each tray has an output slot of its own, so trays with different results no longer wait on one another. The result keeps the chemotype of what went in, and the oven refuses matter with neither THC nor CBD (CBG-dominant and cannabinoid-free), whatever a recipe says.

```json
{
  "type": "hempdustry:decarboxylating",
  "count_from_strain": true,
  "ingredient": "hempdustry:indica_buds",
  "result": {
    "count": 4,
    "id": "hempdustry:decarboxylated_hemp"
  }
}
```

The shipped ones are in `recipe/decarboxylating/`: the buds of each strain that grows on a plant but Echo OG and Dud Weed (the oven takes no CBG and nothing cannabinoid-free), with `count_from_strain` (4 for a mid bud), schwag (2) and the Hemp Leaf (1). This is how another mod's buds reach the oven.

### Infusing

*`scorched_hemp` new in 2.1.*

One recipe describes the whole tub. Strength and quality are measured by the machine and are not part of it ([Cannabutter](Cannabutter)).

| Field | Required? | Meaning |
|---|---|---|
| `container` | yes | The milk that starts a batch. |
| `hemp` | yes | Hemp that counts as plain. |
| `washed_hemp` | yes | Hemp that counts as washed — what makes the better grades reachable. |
| `scorched_hemp` | no | Hemp worth a quarter, which pulls the grade down. Absent, the tub takes none. |
| `result` | yes | What a finished batch is collected as. |

```json
{
  "type": "hempdustry:infusing",
  "container": "#hempdustry:milk_buckets",
  "hemp": "hempdustry:decarboxylated_hemp",
  "result": {
    "count": 1,
    "id": "hempdustry:cannabutter"
  },
  "scorched_hemp": "hempdustry:scorched_hemp",
  "washed_hemp": "hempdustry:washed_decarboxylated_hemp"
}
```

> **Watch out:** the Infuser reads **one** infusing recipe — if there are several, the first one found wins. Change the tub by overriding `data/hempdustry/recipe/infusing.json`, not by adding a second. With no infusing recipe at all, the tub accepts nothing. To add another mod's milk, add it to the `#hempdustry:milk_buckets` tag instead ([Tags](Tags)).

### Pressing

*New in 2.1.* The same shape as decarboxylating: `ingredient` and `result`, one item pressed at a time, no per-recipe time.

```json
{
  "type": "hempdustry:pressing",
  "ingredient": "hempdustry:kief",
  "result": {
    "count": 1,
    "id": "hempdustry:hashish"
  }
}
```

The five shipped ones are in `recipe/pressing/`: kief → hashish, filtered kief → filtered hashish, bubble hash → filtered hashish, filtered hashish → rosin, and a retted stem → 8 fibre.

### Sifting

*New in 2.2.* What one piece is worth on the Sifting Box's screen. Before 2.2 these rates were fixed; now they are recipes, re-read by `/reload` and shown by JEI and REI.

| Field | Required? | Default | Meaning |
|---|---|---|---|
| `ingredient` | yes | — | What the box takes. |
| `screen` | no | `plant` | Which pass it belongs to: `plant` (buds and leaves; the only screen that can be washed) or `kief` (the finer second pass). The two never share a batch. |
| `levels` | yes | — | 0 to 7: how far one piece moves the screen, which is full at 7. The whole part is certain, the fraction a chance. A wash multiplies it by the ice around the box. |
| `resin_levels` | no | none | 0 to 7: for a strain's bud, used instead of `levels`, times its resin step's `resin.sieve` factor from the [genetics file](#genetics). Left out, a bud moves `levels` like anything else. |

The recipe names an input, never an output: what a batch becomes (kief, bubble hash, filtered kief, nine at a time) is the box's own. **A piece no recipe names is refused**, so removing a recipe narrows the box and removing all four switches it off. When two recipes name one piece, it takes the one it would sieve fastest by, then the lowest id.

The four shipped, in `recipe/sifting/`:

| File | `ingredient` | `screen` | `levels` | `resin_levels` |
|---|---|---|---|---|
| `flower.json` | `#hempdustry:siftable/flower` | `plant` | `1.0` | `1.0` |
| `resinous.json` | `#hempdustry:siftable/resinous` | `plant` | `2.0` | `1.0` |
| `trim.json` | `#hempdustry:siftable/trim` | `plant` | `0.15` | — |
| `kief.json` | `#hempdustry:siftable/kief` | `kief` | `0.25` | — |

```json
{
  "type": "hempdustry:sifting",
  "ingredient": "#hempdustry:siftable/flower",
  "levels": 1.0,
  "resin_levels": 1.0,
  "screen": "plant"
}
```

The easiest way to add an item at an existing rate is still its tag ([Tags](Tags)). More on the rates: [Server Owners](Server-Owners#the-sifting-boxs-recipes).

### Smelting that keeps the chemotype

*New in 2.2.* `hempdustry:stamped_smelting` is vanilla's `minecraft:smelting` (`category`, `group`, `ingredient`, `result`, `cookingtime`, `experience`), plus one optional field, and every furnace treats it as smelting. Its result keeps the chemotype of what burned, so a CBD leaf chars into CBD scorched hemp.

| Field | Default | Meaning |
|---|---|---|
| `chemotype` | none | Narrows the ingredient to items of that chemotype (`thc_dominant`, `balanced`, `cbd_dominant`, `cbg_dominant`, `cannabinoid_free`). An item with no chemotype written on it counts as `thc_dominant`. |

The shipped scorched hemp comes in one recipe per chemotype, so a machine of another mod that copies a furnace recipe's written result (rather than asking the recipe) still gives the right one: `recipe/scorched_hemp.json` (THC-dominant) and `scorched_hemp_balanced.json`, `_cbd_dominant.json`, `_cbg_dominant.json`, `_cannabinoid_free.json`, each taking the Hemp Leaf and Schwag of its own chemotype. A bud has its strain's chemotype and needs no field: each plant's buds have a recipe of their own, `scorched_hemp_from_<strain>_buds.json`, whose result already carries it.

```json
{
  "type": "hempdustry:stamped_smelting",
  "category": "misc",
  "chemotype": "cbd_dominant",
  "cookingtime": 200,
  "experience": 0.1,
  "ingredient": [
    "hempdustry:hemp_leaf",
    "hempdustry:schwag"
  ],
  "result": {
    "components": {
      "hempdustry:chemotype": "cbd_dominant"
    },
    "id": "hempdustry:scorched_hemp"
  }
}
```

**The `hempdustry:chemotype` ingredient.** The same narrowing can be written in any recipe that takes a loader's custom ingredients, in that loader's form, with the fields `items` (an item id, a list or a `#tag`; on 1.21.1 a list of item ids only) and `chemotype`:

| Loader | Ingredient |
|---|---|
| Fabric | `{"fabric:type": "hempdustry:chemotype", "items": ["hempdustry:hemp_leaf", "hempdustry:schwag"], "chemotype": "cbd_dominant"}` |
| NeoForge | `{"neoforge:ingredient_type": "hempdustry:chemotype", "items": ["hempdustry:hemp_leaf", "hempdustry:schwag"], "chemotype": "cbd_dominant"}` |
| NeoForge, on 1.21.1 | `{"type": "hempdustry:chemotype", "items": ["hempdustry:hemp_leaf", "hempdustry:schwag"], "chemotype": "cbd_dominant"}` |

A file written that way loads on one loader only; the `chemotype` field of `hempdustry:stamped_smelting` loads on both, which is why the mod's own recipes use it.


### Infused crafting

`hempdustry:infused_shaped` and `hempdustry:infused_shapeless` are vanilla's shaped and shapeless crafting recipes (`category`, `group`, `pattern` and `key`, or `ingredients`, and `result`), plus one field:

| Field | Default | Meaning |
|---|---|---|
| `offset` | `0` | Added to the potency tier the butter gives, then held to I–IV. The cookie and the toast are `-1`, the dawamesk `+1`. |

The result gets `hempdustry:potency` (the butter's strength turned into a tier, plus `offset`) and the butter's `hempdustry:quality`. Only `hempdustry:cannabutter` in the grid is read; without it the result is made plain.

```json
{
  "type": "hempdustry:infused_shapeless",
  "category": "misc",
  "ingredients": [
    "minecraft:bread",
    "hempdustry:cannabutter"
  ],
  "offset": -1,
  "result": {
    "count": 3,
    "id": "hempdustry:cannabutter_toast"
  }
}
```

### Container-carried crafting

`hempdustry:container_carried` is vanilla's shapeless recipe that returns **no** containers: the milk bucket you poured is the bucket the bhang comes in, and you get it back once, when you drink it. Fields as a shapeless recipe. *Since 2.2* bhang takes the chemotype of the hemp that went in, and refuses hemp that makes neither THC nor CBD.

```json
{
  "type": "hempdustry:container_carried",
  "category": "misc",
  "ingredients": [
    "hempdustry:decarboxylated_hemp",
    "hempdustry:decarboxylated_hemp",
    "#hempdustry:milk_buckets",
    "minecraft:sugar"
  ],
  "result": {
    "components": {
      "hempdustry:potency": 1,
      "hempdustry:quality": "rough"
    },
    "count": 1,
    "id": "hempdustry:bhang_bucket"
  }
}
```

### Packing

`data/hempdustry/recipe/packing.json` is `{"type": "hempdustry:packing", "category": "misc"}`: one special recipe that packs any empty pipe, bong or vaporizer with any strain's buds, up to the device's `max_dose`, or with one Moon Rock. It reads the strain registry, so **a strain you add packs with no recipe of yours**. It is not a format to write more of. *Since 2.2* it carries the genes too: buds of different bands load together and the load keeps the sum of their bands, the weakest piece sets the load's tier, and hash of two chemotypes is refused like a second strain.

### Recipes that carry a strain

*`hempdustry:stamped_shaped` and `hempdustry:stamped_shapeless`: new in 2.2.*

A spliff, a hash spliff and a moon rock are crafting recipes whose result carries the load in its `hempdustry:smoke_contents` component. Since 2.2 the mod's own are **`hempdustry:stamped_shaped`** and **`hempdustry:stamped_shapeless`**: vanilla's `minecraft:crafting_shaped` and `minecraft:crafting_shapeless`, field for field, that also hand on what the items in the grid carry:

- **Genes.** A spliff's plant entry takes the weakest tier of its buds and the sum of their potency bands; its hash entry the weakest tier of its hash. Each moon rock of a craft takes the average of the craft's buds, rounded down.
- **Chemotype.** A grid holding stamped matter (leaves, schwag, hash) of two chemotypes matches nothing. A bud is its strain, so a bud may meet hash of another chemotype: the load then holds two entries, each keeping its own.

A datapack makes them for any strain the same way:

```json
{
  "type": "hempdustry:stamped_shaped",
  "category": "misc",
  "group": "spliff",
  "key": {
    "B": "hempdustry:indica_buds",
    "P": "minecraft:paper"
  },
  "pattern": [
    "B",
    "P"
  ],
  "result": {
    "components": {
      "hempdustry:smoke_contents": {
        "entries": [
          {
            "count": 1,
            "strain": "hempdustry:indica"
          }
        ]
      }
    },
    "count": 1,
    "id": "hempdustry:spliff"
  }
}
```

The `count` in an entry is the dose. Two entries make a mixed load, as the hash spliffs do (a bud and a pinch of hash). The shipped ones are `recipe/spliff_<strain>_<dose>.json`, `spliff_<strain>_with_<hash>_<dose>.json` and `moon_rock_<strain>_<hash>.json`. **A recipe of type `minecraft:crafting_shaped` still works**, as it did in 2.1, but its result is exactly what it writes: an entry with no `tier` or `band_offset` reads Dank and Mid, whatever buds went in.

**A recipe that makes buds.** A bud made by a recipe, a trade or `/give` carries no genes unless the result writes them, and a bud with none reads as Dank, Mid band and average resin (Beldía's as very rich). A plain plant harvest is mostly Mids, so a recipe that should give what a plain plant gives writes the tier in the result:

```json
"result": {
  "id": "hempdustry:indica_buds",
  "count": 1,
  "components": {
    "hempdustry:bud_tier": "mids"
  }
}
```

The same way, `hempdustry:potency_band` and `hempdustry:resin_step` set the band and the resin ([Data components](#data-components)). A loot table can roll all three from the strain's own odds with [`hempdustry:roll_genetics`](#loot-functions-and-a-condition).

### Stash Jar upgrade

*New in 2.2.* `data/hempdustry/recipe/stash_jar_upgrade.json` is `{"type": "hempdustry:stash_jar_upgrade", "category": "misc"}`: one special recipe that moves a Stash Jar's contents into the next jar up ([Stash Jar](Stash-Jar)). Like packing, it is not a format to write more of. (The Netherite jar is a smithing recipe, `netherite_stash_jar_smithing.json`.)

## Loot tables

The mod's blocks drop from ordinary loot tables in `data/hempdustry/loot_table/blocks/`, which a datapack overrides like any other.

The mod also adds hemp seeds and a few other things to vanilla's grass, chest and archaeology tables ([Finding Hemp](Finding-Hemp)). **It adds them only to tables that come from the game or from mods — never to a table a datapack has replaced**: a pack that replaces a chest meant to replace it. The config's `loot` section switches the additions off or scales them, all at once with `loot.enabled` or, *since 2.2*, one kind at a time with nine switches: grass seeds, chest seeds, chest buds, archaeology, bartering, shipwreck fibre, the fisher's bait, fishing junk and the discs ([Configuration](Configuration)). The mod's crop and block tables now carry [genetics functions](#loot-functions-and-a-condition).

### The spoiling entry

*New in 2.1.*

`hempdustry:spoiling` is a loot pool entry that turns some of what another entry drops into a different item. It is how a crop's buds become schwag. **A conversion, never an extra drop:** what comes out adds up to exactly what the wrapped entry made.

| Field | Type | Required? | Meaning |
|---|---|---|---|
| `child` | any loot entry | **yes** | The entry it wraps, with its own conditions and functions. |
| `into` | item id | **yes** | What a spoiled item becomes. |
| `enchantment` | enchantment id | no | The enchantment whose level on the tool picks the odds below. Absent, or no tool: level 0. |
| `one_item_chances` | list of numbers, 0–1 | no (empty) | Rolled once: one item converts. |
| `each_item_chances` | list of numbers, 0–1 | no (empty) | Rolled for every item left, each on its own. |
| `conditions` | loot conditions | no | As on any entry. |

Both lists are indexed by enchantment level, the way vanilla's `table_bonus` reads its `chances`: entry 0 for no enchantment, and the last entry holds for every higher level. An empty list never converts. Items are converted **after** the child's functions, so Fortune's bonus drops can spoil too.

Two behaviours you can rely on:

- **It takes exactly one draw from the loot table's random each time it fires**, whatever it decides, so everything rolled after it comes out the same whether or not anything spoiled.
- **Inside an `alternatives` entry, put the conditions on the spoiling entry, not on its child.** Vanilla checks only the conditions of an alternatives' own children; a spoiling entry with none of its own makes every later alternative log "Unreachable entry!" at each load (the drops are right either way).

**Example** — from `data/hempdustry/loot_table/blocks/indica_crop.json`: a ripe, untrimmed plant's two buds, with a 1-in-50 chance that one of them comes out as schwag when no Fortune is used:

```json
{
  "type": "hempdustry:spoiling",
  "child": {
    "type": "minecraft:item",
    "functions": [
      {
        "add": false,
        "count": 2.0,
        "function": "minecraft:set_count"
      },
      {
        "enchantment": "minecraft:fortune",
        "formula": "minecraft:binomial_with_bonus_count",
        "function": "minecraft:apply_bonus",
        "parameters": {
          "extra": 2,
          "probability": 0.2
        }
      }
    ],
    "name": "hempdustry:indica_buds"
  },
  "conditions": [
    {
      "block": "hempdustry:indica_crop",
      "condition": "minecraft:block_state_property",
      "properties": {
        "age": "7",
        "half": "lower",
        "trimmed_early": "false",
        "trimmed_late": "false"
      }
    }
  ],
  "enchantment": "minecraft:fortune",
  "into": "hempdustry:schwag",
  "one_item_chances": [
    0.02,
    0.0
  ]
}
```

The same table's stressed-plant entries use `"each_item_chances": [0.25, 0.2, 0.15, 0.1]` instead. A datapack that replaces a crop's table keeps its own and has no schwag (and, without the genetics functions, buds with no genes).

### Loot functions and a condition

*New in 2.2.* The mod's crop tables use these to hand a plant's genetics to what drops from it; a datapack that replaces a crop's table should keep them, or its buds come out with no genes (Dank, Mid, average). They read the plant's record, which every block loot table is given when a plant is broken; a table rolled with no plant behind it (a command, a harvester that passes no block entity) gets the plain values.

| Id | Fields | What it does |
|---|---|---|
| `hempdustry:set_chemotype` | one of: `from_block` (`true`), `strain` (a strain id), `chemotype` | Stamps dropped hemp matter (leaves, schwag, hash, the blocks of them) with a chemotype: read off the broken block, taken from the strain as the world loaded it (so a datapack that makes a strain CBD-dominant changes its leaves too), or fixed (Industrial Hemp, Ditchweed). Buds and seeds pass through: their strain is their chemotype. |
| `hempdustry:set_potency` | none | Gives the buds the plant's potency band, and its leaves a *High potency* mark when the plant is High or Extra-High. |
| `hempdustry:set_tier` | none | Rolls the harvest's tier once, from the plant's grow luck and the Luck of the player who broke it, and gives it to every bud. |
| `hempdustry:set_resin` | none | Gives the buds the plant's resin step. |
| `hempdustry:roll_genetics` | none | For buds found as loot (a chest, a treasure): rolls a band, a tier and a resin step from the strain's own odds, at its base luck. Takes exactly one draw from the table's random. |
| `hempdustry:ventilated` (a **condition**) | none | Passes for the root of a ripe plant that grew in a running Grow Fan's wind at every step. The crop tables use it to pay one more stem. |

The first four sit on the whole crop table, in its `functions`, beside one another:

```json
"functions": [
  { "function": "hempdustry:set_chemotype", "strain": "hempdustry:indica" },
  { "function": "hempdustry:set_potency" },
  { "function": "hempdustry:set_tier" },
  { "function": "hempdustry:set_resin" }
]
```

The tier and band rolls use the plant's own random, so the rest of the table draws exactly what it did before 2.2.

### Pool names on NeoForge

*New in 2.2.* On NeoForge every pool the mod adds to a vanilla table has a name, `hempdustry:<what it holds>`, so a script (KubeJS, a loot modifier) can find or remove it by name. Before 2.2 they were `hempdustry:added_0`, `added_1`…; a script that used those must use these:

`hempdustry:seeds`, `hempdustry:grass_seeds`, `hempdustry:buds`, `hempdustry:schwag`, `hempdustry:fibre`, `hempdustry:discs`, `hempdustry:industrial_hemp_seeds`, `hempdustry:sniffer_seeds`, `hempdustry:desert_seeds`, `hempdustry:nether_seeds`, `hempdustry:stable_seeds`, `hempdustry:end_seeds`, `hempdustry:city_seeds`, `hempdustry:ocean_seeds`, `hempdustry:pale_seeds`, `hempdustry:grove_seeds` (Minecraft 26.3 only), and `hempdustry:sport_seeds/<namespace>/<path>`, one per sport seed (`hempdustry:sport_seeds/hempdustry/dud_weed_seeds`).

The fisher's bait and the fishing junk are not pools of their own: they join vanilla's pools as weighted entries. On Fabric the added pools have no name.


## World generation

*Nine more wild plants and `hempdustry:in_structure`: new in 2.2.*

Wild hemp is ordinary worldgen data: configured features and placed features in `data/hempdustry/worldgen/`, each placed feature named `<feature>_placed`, added to biomes by biome tags. Change where it grows with the tags ([Tags](Tags)) and how often with the placed features; both need a restart and only change new chunks.

| Configured feature | Placed feature(s) | Biome tag |
|---|---|---|
| `indica` | `indica_placed` | `#hempdustry:indica_flower_gen` |
| `indica_cave` | `indica_cave_placed` | `#hempdustry:indica_flower_gen_cave` |
| `sativa`, `sativa_sparse`, `sativa_rare` | `…_placed` | `#hempdustry:sativa_flower_gen`, `…_sparse`, `…_rare` |
| `beldia` | `beldia_placed` | `#hempdustry:beldia_gen` |
| `ruderalis` *(2.2)* | `ruderalis_placed`, `ruderalis_snowy_placed` | `#hempdustry:ruderalis_gen`, `#hempdustry:ruderalis_snowy_gen` |
| `ditchweed` *(2.2)* | `ditchweed_placed` | `#hempdustry:ditchweed_gen` |
| `crimson` *(2.2)* | `crimson_placed` | `#hempdustry:crimson_gen` |
| `warped_kush` *(2.2)* | `warped_kush_placed` | `#hempdustry:warped_kush_gen` |
| `ender_haze` *(2.2)* | `ender_haze_placed` | `#hempdustry:ender_haze_gen` |
| `cherry_wine` *(2.2)* | `cherry_wine_placed` | `#hempdustry:cherry_wine_gen` |
| `white_widow` *(2.2)* | `white_widow_placed` | `#hempdustry:white_widow_gen` |
| `maui_wowie` *(2.2)* | `maui_wowie_placed` | `#hempdustry:maui_wowie_gen` |
| `echo_og` *(2.2)* | `echo_og_placed` | `#hempdustry:echo_og_gen` |

Where each grows by default: [Finding Hemp](Finding-Hemp).

**Turning a wild plant off on both loaders:** replace its biome tag with an empty one (`{"replace": true, "values": []}`). On Fabric the features are added in code from those tags; on NeoForge through [biome modifiers](#neoforge-only-data) that read the same tags.

### The structure filter

*New in 2.2.*

`hempdustry:in_structure` is a placement modifier that keeps a plant only where it lands inside a piece of one of the named structures, within the chunk being decorated. Echo OG uses it to grow only in ancient cities:

```json
{
  "type": "hempdustry:in_structure",
  "structures": "#hempdustry:echo_og_structures"
}
```

`structures` is a structure id, a list or a `#tag`; the shipped tag `#hempdustry:echo_og_structures` holds `minecraft:ancient_city`, and a pack can add its own structures to it.

### The Beldía biome filter

*New in 2.1.*

`hempdustry:in_beldia_biome` is a placement modifier with no fields. Used inside a patch's per-plant placement, it keeps each plant only if the exact spot it lands on is in `#hempdustry:beldia_gen`. Vanilla's `minecraft:biome` filter tests only a patch's centre, and a patch spreads four blocks — across a desert's edge onto the beach next to it.

```json
{
  "type": "hempdustry:in_beldia_biome"
}
```

It is used in `worldgen/configured_feature/beldia.json`, as the last entry of the patch's inner `placement` list, after the block predicate that asks for `#hempdustry:beldia_soil` with water beside it.

## Advancement triggers

Four criteria triggers for advancements of your own, and an item sub-predicate. Every field is optional (inside `time`, `min` and `max` are both required); with none, a trigger fires every time.

### hempdustry:smoke

*`strain` new in 2.1, `thc_dose` new in 2.2.*

Fires on every hit a player takes, from any smokeable.

| Field | Type | Meaning |
|---|---|---|
| `player` | entity predicate | As in any vanilla trigger. |
| `item` | item predicate | The stack smoked, **still loaded** when it is tested — so a predicate can look at its components. |
| `time` | `{min, max}`, integers, both required | The time of day, inclusive, in ticks of a 24000-tick day where **0 is 6:00 AM** and every 1000 ticks is an hour. |
| `strain` | strain id | Only hits whose load holds that strain, in any entry — a hash spliff counts for both the bud and the hash. Works with a strain a datapack adds. |
| `thc_dose` | integer, or `{min, max}` | *New in 2.2.* The hit's THC dose: the load's dose weighed by each entry's chemotype and potency band. 0 for a load with no THC (a CBD-dominant or Dud Weed bowl). |

**Example** — the shipped "Vapor Trail", `data/hempdustry/advancement/vapor_trail.json`:

```json
"criteria": {
  "smoked_a_vaporizer": {
    "conditions": {
      "item": {
        "items": "hempdustry:vaporizer"
      }
    },
    "trigger": "hempdustry:smoke"
  }
}
```

**Example** — a Beldía hit over lunch, 11:00 AM to 1:00 PM:

```json
"criteria": {
  "beldia_at_lunch": {
    "conditions": {
      "strain": "hempdustry:beldia",
      "time": {
        "min": 5000,
        "max": 7000
      }
    },
    "trigger": "hempdustry:smoke"
  }
}
```

### hempdustry:harvest_hemp

*`condition` and `bed` new in 2.1, `strain` and `saw_night` new in 2.2.*

Fires when a player breaks a ripe plant of any of the mod's strains, planted or wild.

| Field | Type | Meaning |
|---|---|---|
| `player` | entity predicate | As in any vanilla trigger. |
| `cuts` | integer, or `{min, max}` | How many of the plant's two trimming windows it was cut in: 0, 1 or 2. |
| `condition` | `natural`, `ambient`, `lamp`, `grow_lamp` or `stressed` | The record the plant kept of how it grew — read off the plant, so it cannot be changed at the last moment ([Indoor Growing](Indoor-Growing)). |
| `bed` | block predicate | Tested against the block under the plant's lowest block, in the same words as vanilla's `minecraft:location`: `blocks` (an id, a list or a `#tag`), `state`, `nbt`. |
| `strain` | strain id | *New in 2.2.* Only plants of that strain, read off the plant's block, so it works for a strain a datapack adds to an existing plant as for the mod's own. |
| `saw_night` | boolean | *New in 2.2.* Whether the plant stood through a dark night while flowering, from its own record. |

**Example** — the shipped "Top Shelf", `data/hempdustry/advancement/top_shelf.json`: a plant trimmed twice, grown under a Grow Lamp, in a Hydro Tray:

```json
"criteria": {
  "harvested_top_shelf": {
    "conditions": {
      "bed": {
        "blocks": "hempdustry:hydro_tray"
      },
      "condition": "grow_lamp",
      "cuts": 2
    },
    "trigger": "hempdustry:harvest_hemp"
  }
}
```

A `bed` can also ask for a state: `{"blocks": "hempdustry:hydro_tray", "state": {"fed": "true"}}` is a tray with nutrients in it.

### hempdustry:edible_kicks_in

*New in 2.2.* Fires when an edible kicks in: the moment its first effect lands after the come-up, not when it is eaten. Every edible counts, however it was eaten.

| Field | Type | Meaning |
|---|---|---|
| `player` | entity predicate | As in any vanilla trigger; it sees the player's effects at that moment. |
| `cbd_dominant` | boolean | Only an edible with more CBD than THC in it (a higher CBD tier than THC tier, as its tooltip shows), or with `false` only one without. |

### hempdustry:hush_avoided_vibration

*New in 2.2.* Vanilla's `minecraft:avoid_vibration` in the same shape (only `player`), for the Hush effect instead of sneaking: fires when a sculk sensor or a Warden lets a vibration of the player's go because of Hush.

### Matching what a Stash Jar holds

*New in 2.2.* `hempdustry:stash_contents` is an item sub-predicate, written in an item predicate's `predicates`, in the shape of vanilla's `minecraft:bundle_contents`: `items` is a collection predicate (`contains`, `count`, `size`) over the jar's entries. Each entry is tested as one stack of its item holding the entry's whole count, so `count` in an item predicate reads how many buds of that kind the jar holds. An empty jar never matches. The shipped "Apothecary" (`data/hempdustry/advancement/apothecary.json`) asks for a jar holding each strain's buds, one criterion per strain:

```json
"stashed_beldia_buds": {
  "conditions": {
    "items": [
      {
        "items": [
          "hempdustry:stash_jar",
          "hempdustry:gilded_stash_jar",
          "hempdustry:diamond_stash_jar",
          "hempdustry:netherite_stash_jar"
        ],
        "predicates": {
          "hempdustry:stash_contents": {
            "items": {
              "contains": [
                {
                  "items": "hempdustry:beldia_buds"
                }
              ]
            }
          }
        }
      }
    ]
  },
  "trigger": "minecraft:inventory_changed"
}
```

The same JSON works on Minecraft 1.21.1.


The mod's own advancements are in `data/hempdustry/advancement/`; a few of them are hidden, and their files are best left unread if you want the surprise ([Advancements](Advancements)).

## Data components

The data the mod keeps on item stacks. All of them can be matched by an item predicate's `components` (an exact match), set in a recipe result, or given with `/give`. The ids never change ([Stability Promise](Stability-Promise)).

| Component | Value | On | Meaning |
|---|---|---|---|
| `hempdustry:smoke_contents` | `{"entries": [{"strain": <strain id>, "count": <int>}]}` | Spliff, every pipe, bong and vaporizer, Moon Rock | What is loaded. `count` is that strain's dose. Absent or empty: unloaded. *Since 2.2* an entry may also carry `chemotype` (default `thc_dominant`, for hash and other stamped matter), `band_offset` (the sum of its buds' bands, default 0) and `tier` (default `dank`). |
| `hempdustry:charges` | integer | pipe, bong, vaporizer | Hits left in the current bowl. |
| `hempdustry:cooldown_until` | long | a smokeable just used | The world time its cooldown swipe ends; removed once it does. Nothing to match on. |
| `hempdustry:strength` | integer, 1–24 | Cannabutter | How much hemp went into the batch. |
| `hempdustry:quality` | `"rough"`, `"standard"`, `"clean"` or `"perfect"` | Cannabutter and the edibles | How well the batch was made. |
| `hempdustry:potency` | integer, 1–4 | the six edibles | The potency tier. |
| `hempdustry:cbd_strength` | integer | Cannabutter | *New in 2.2.* The batch's CBD sum, beside `strength` (its THC sum). Absent: 0. |
| `hempdustry:cbd_potency` | integer, 1–4 | the edibles | *New in 2.2.* The CBD tier, read off the butter. Absent: no CBD. |
| `hempdustry:chemotype` | `"thc_dominant"`, `"balanced"`, `"cbd_dominant"`, `"cbg_dominant"`, `"cannabinoid_free"` | leaves, schwag, decarboxylated and scorched hemp, the hash family, butter, edibles | *New in 2.2.* What the matter came from. Absent reads `thc_dominant`, and `thc_dominant` is never written. Buds and seeds never carry it: their strain is their chemotype. |
| `hempdustry:potency_band` | `"low"`, `"mid"`, `"high"`, `"extra_high"` | buds; leaves (`"high"` only) | *New in 2.2.* The band of the plant a bud came from. Absent reads `mid`, which is never written. |
| `hempdustry:bud_tier` | `"mids"`, `"dank"`, `"top_shelf"`, `"epic"` | buds, and kief and hash from a sifted batch | *New in 2.2.* The tier of the harvest or batch. Absent reads `dank`, which is never written; vanilla's `minecraft:rarity` goes with it. |
| `hempdustry:resin_step` | `"very_low"`, `"low"`, `"average"`, `"rich"`, `"very_rich"` | buds | *New in 2.2.* The resin step of the plant a bud came from. Absent reads `average` (`very_rich` for a bud in `#hempdustry:siftable/resinous`), and that step is never written. |
| `hempdustry:stash_contents` | a list of `{"item": <stack>, "count": <int>}`, with optional `tier_sum`, `band_sum`, `resin_sum` | the four Stash Jars | *New in 2.2.* What a jar holds, last in first. Each strain's buds are one entry, the sums keeping their genes blended. Match it with the [sub-predicate above](#matching-what-a-stash-jar-holds) rather than `components`. |

The mod also uses vanilla's components where they fit: `minecraft:damage` for a device's wear, `minecraft:dyed_color` on the dyed shirt and harem pants, `minecraft:block_state` for a picked-up Grow Pot's `fertility`.

**Example** — an item predicate for a Space Cookie of tier IV:

```json
{
  "items": "hempdustry:space_cookie",
  "components": {
    "hempdustry:potency": 4
  }
}
```

A `components` match is exact, so for "a bong loaded with Beldía" the smoke trigger's `strain` field is easier than writing out the whole `smoke_contents`.

## NeoForge-only data

*New in 2.1, with the NeoForge builds.*

> **NeoForge only.** On Fabric these numbers and features are set in code, and the files below do not exist.

NeoForge keeps compost chances, furnace fuel and features added to biomes as data, so the mod ships them as data there (on Minecraft 26.3 compost and fuel are datapack entries on both loaders instead: [below](#differences-on-minecraft-262-and-263)):

| What | File | A datapack can… |
|---|---|---|
| Compost chances | `data/neoforge/data_maps/item/compostables.json` (`{"values": {"<item>": {"chance": <0–1>}}}`) | add, change or remove entries, by NeoForge's data-map rules |
| Furnace fuel | `data/neoforge/data_maps/item/furnace_fuels.json` (`{"values": {"<item>": {"burn_time": <ticks>}}}`) | the same |
| Wild plants | `data/hempdustry/neoforge/biome_modifier/<feature>.json`, one `neoforge:add_features` per placed feature | override a file at the same path, e.g. with `{"type": "neoforge:none"}` to turn that patch off |

**Example** — `data/hempdustry/neoforge/biome_modifier/beldia_placed.json`:

```json
{
  "type": "neoforge:add_features",
  "biomes": "#hempdustry:beldia_gen",
  "features": "hempdustry:beldia_placed",
  "step": "vegetal_decoration"
}
```

The biome modifiers read the same biome tags Fabric does, so a datapack that edits the tags behaves the same on both loaders.

## Differences on Minecraft 26.2 and 26.3

The mod's own formats and numbers are the same as on 1.21.11. What differs:

- **`pack.mcmeta`:** `"min_format"`/`"max_format"` **107** on 26.2, **121** on 26.3.
- **Recipes** are written as on 1.21.11, ingredients included.
- **The 26.2 build stays on 2.1.2**, so nothing on this page marked *new in 2.2* is in it; 26.3 has all of it.
- **Loot tables on 26.x** are written the 26.x way: a `modifier` list whose entries name their `type` (1.21.11: `functions`, each with `function`), and one `condition` object with a `type` (1.21.11: a `conditions` list, each with `condition`); vanilla's `block_state_property` is `minecraft:match_block` there. The mod's functions and conditions take the same fields: `{"type": "hempdustry:set_tier"}`. Copy a 26.3 table from the 26.3 jar.
- **Configured features on 26.3:** Minecraft 26.3 renamed vanilla's folder, so the wild plants' configured features are `data/hempdustry/worldgen/feature/<id>.json` there; placed features stay in `worldgen/placed_feature/`, and the [Beldía filter](#the-beldía-biome-filter) sits in the placed feature, `worldgen/placed_feature/beldia_placed.json`.
- **Compost and fuel on 26.3:** Minecraft 26.3 made them part of each item, so the NeoForge data maps above are gone there, on both loaders. Hempdustry's numbers are entries of the `context_int_provider` registry, one per value: `data/hempdustry/context_int_provider/cooking/time_<ticks>.json` (a burn time) and `compostable/chance_<percent>.json` (a compost chance). Override one and every Hempdustry item with that value changes; vanilla's items do not.
- **Only on 26.x:** the footbag's sulfur cube archetype (`data/hempdustry/sulfur_cube_archetype/footbag.json`) and the 4:20 time marker (`data/hempdustry/timeline/four_twenty.json`) ([Minecraft 26.x](Minecraft-26.x#for-servers-and-pack-makers)).

## Differences on Minecraft 1.21.1

The mod's own formats — strains, devices, edibles, green-out, the recipe types' fields, the spoiling entry, the placement modifier, the triggers, the components — are identical on 1.21.1, 1.21.11 and 26.x, and so are the shipped numbers. What differs is vanilla's:

- **`pack.mcmeta`:** `"pack_format": 48` on 1.21.1; `"min_format"`/`"max_format"` 94 on 1.21.11 ([Custom Strains](Custom-Strains#3-the-example-datapack)).
- **Ingredients** in every recipe, the mod's types included, are objects on 1.21.1 — `{"item": "hempdustry:kief"}`, `{"tag": "hempdustry:milk_buckets"}` — where 1.21.11 writes `"hempdustry:kief"` and `"#hempdustry:milk_buckets"`.
- **An advancement's `background`** is a full texture path on 1.21.1 (`"hempdustry:textures/block/hempcrete_powder_block.png"`), a sprite id on 1.21.11 (`"hempdustry:block/hempcrete_powder_block"`).
- No Hemp Shelf and no Hemp Harness on 1.21.1, so no recipes or loot for them.
- `#hempdustry:white_widow_gen` names the pale garden, which 1.21.1 does not have, so White Widow does not grow wild there. *2.2.*
- The [chemotype ingredient](#smelting-that-keeps-the-chemotype) takes a list of item ids in `items`, no `#tag`, and on NeoForge names itself with `"type"` rather than `"neoforge:ingredient_type"`; the stamped recipes and the sifting recipes take 1.21.1's ingredients like every other recipe.

## Minecraft 1.16.5 and 1.18.2

*Forge only, and on 2.1.0: nothing marked new in 2.2 is there.* The strain, device, edible and green-out files are the same files, in the same `hempdustry/` folders, with the same fields and the same shipped numbers. Around them, much is older:

- **`pack.mcmeta`:** `"pack_format": 6` on 1.16.5, `9` on 1.18.2.
- **Strains, devices, edibles and the green-out are re-read by `/reload`** there, and sent to every player again. A broken file does not stop the world: the log says `Could not read hempdustry:strain yourpack:whatever: …` and that one entry is left out.
- **Vanilla's folders have their old plural names:** `recipes/`, `loot_tables/`, `advancements/`, `tags/items/`, `tags/blocks/`.
- **Recipes are written the old way:** ingredients as objects, a result as `item` and `count`. Items carry NBT, not components, so a recipe whose result carries a load is the mod's own `hempdustry:crafting_shaped`, with the load as an `nbt` string — the shipped `recipes/spliff_indica_1.json`:

```json
{
  "type": "hempdustry:crafting_shaped",
  "group": "spliff",
  "key": {
    "B": { "item": "hempdustry:indica_buds" },
    "P": { "item": "minecraft:paper" }
  },
  "pattern": [
    "B",
    "P"
  ],
  "result": {
    "item": "hempdustry:spliff",
    "nbt": "{\"hempdustry:smoke_contents\":{entries:[{count:1,strain:\"hempdustry:indica\"}]}}"
  }
}
```

- **Wild plants are placed in code**, so there are no worldgen files or worldgen biome tags to change there.

Copy anything else from that version's own jar rather than from this page.

**See also:** [Custom Strains](Custom-Strains) · [Genetics](Genetics) · [Grow Climate](Grow-Climate) · [Server Owners](Server-Owners) · [Tags](Tags) · [Configuration](Configuration) · [Stability Promise](Stability-Promise)
