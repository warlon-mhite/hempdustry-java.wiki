[Home](Home) › Modpacks and data › Datapacks

The balance data Hempdustry 2 reads from a datapack, field by field: strains, terpenes, the smoking devices, the edibles, the green-out, the grow climate and the genetics. For datapack authors, pack makers and server owners. Its recipe types, loot, worldgen, advancement triggers and item components are on [Recipes, Loot and Worldgen](Recipes-Loot-and-Worldgen). A step-by-step walk-through of adding a strain is on [Custom Strains](Custom-Strains); the tags are on [Tags](Tags).

> **New in 2.2:** strain files take [genetics keys](#genetics-keys), all optional; three new registries, [terpenes](#terpenes), the [grow climate](#grow-climate) and the [genetics](#genetics), the last two taking any subset of their keys; and the Sifting Box's recipes, loot functions, triggers and components on [Recipes, Loot and Worldgen](Recipes-Loot-and-Worldgen). `/hempdustry config` lists every datapack entry that replaces or adds to the mod's ([Commands](Commands)).

**On this page:** [Before you start](#before-you-start) · [Strains](#strains) · [Devices](#devices) · [Edibles](#edibles) · [Green-outs](#green-outs) · [Terpenes](#terpenes) · [Grow climate](#grow-climate) · [Genetics](#genetics) · [Differences on Minecraft 26.2 and 26.3](#differences-on-minecraft-262-and-263) · [Differences on Minecraft 1.21.1](#differences-on-minecraft-1211) · [Minecraft 1.16.5 and 1.18.2](#minecraft-1165-and-1182)

## Before you start

**The mod's own files are the best reference.** Every file this page describes ships inside the mod's jar under `data/hempdustry/`. Copy one into your datapack at the same path, change the numbers, and you have an override. All the examples below are copied from those files.

**Where a datapack goes:** a folder (or zip) in `<world>/datapacks/` with a `pack.mcmeta` beside its `data/` folder. On a dedicated server that is `world/datapacks/`. The `pack.mcmeta` for each Minecraft version is on [Custom Strains](Custom-Strains#3-the-example-datapack).

**KubeJS** loads its `kubejs/data/` folder as a datapack, so the same paths work there (`kubejs/data/hempdustry/hempdustry/genetics/default.json`) on a Minecraft version KubeJS runs on. KubeJS has no build for Minecraft 26.3 yet, so on 26.3 use a datapack.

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

Packing into a pipe, bong or vaporizer works for **every** strain: the packing recipe looks the item up in the strain registry. Spliffs, hash spliffs and moon rocks are crafting recipes per strain; the mod ships them for its own strains, and a datapack can add more ([below](Recipes-Loot-and-Worldgen#recipes-that-carry-a-strain)).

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

A key ending in `_one_in` is odds: a larger number is rarer.

| Key | Default | Range | What it is |
|---|---|---|---|
| `onset_one_in` | `1500` | 1 or more | a growth step brings mildew 1 in this many times, before air, humidity and resistance |
| `spread_one_in` | `100` | 1 or more | a mildewed plant reaches the neighbour it picks 1 in this many times, before that neighbour's climate |
| `air.open` | `1.0` | 0–64 | factor on the mildew odds under open sky |
| `air.stirred` | `3.0` | 0–64 | under a roof the sun still reaches |
| `air.still` | `6.0` | 0–64 | in a sealed room |
| `humidity.dry` | `0.5` | 0–64 | factor on the mildew odds, dry |
| `humidity.normal` | `1.0` | 0–64 | normal |
| `humidity.damp` | `2.0` | 0–64 | damp |
| `humidity.soaked` | `4.0` | 0–64 | soaked |
| `biome.dry_below_downfall` | `0.3` | any | a biome with less rainfall (`downfall`) than this makes its plants one step drier |
| `biome.wet_from_downfall` | `0.85` | any | a biome with at least this rainfall… |
| `biome.wet_from_temperature` | `0.5` | any | …and at least this warm makes its plants one step wetter |
| `wet_reach` | `2` | 0–4 | how far, in blocks, standing water around a roofed plant makes its room wet |
| `trimmed` | `0.75` | 0–64 | factor on the mildew odds for a plant trimmed in either window |
| `fan.ahead` | `9` | 1–16 | the Grow Fan's lane, in blocks ahead of it |
| `fan.side` | `2` | 0–4 (5–8 reads as 4, with a warning) | blocks to each side of the fan's line (the lane is 2 × side + 1 wide) |
| `fan.below` | `3` | 0–4 (5–8 reads as 4, with a warning) | how far below the fan a plant it blows on may stand |
| `fan.above` | `1` | 0–4 (5–8 reads as 4, with a warning) | how far above it |
| `dehumidifier.reach` | `4` | 0–8 | the Dehumidifier's reach to each side (a square 2 × reach + 1 across) |
| `dehumidifier.below` | `2` | 0–8 | how far below it |
| `dehumidifier.above` | `2` | 0–8 | how far above it |
| `dehumidifier.dries` | `2` | 0–3 | humidity steps it takes off a roofed plant in reach |
| `dehumidifier.steps_per_level` | `64` | 1 or more | growth steps of the plants it dries that make one level of condensate in its tank |
| `uvc_lamp.reach` | `2` | 0–8 | the UV-C Lamp's reach to each side (a square 2 × reach + 1 across), in the three blocks over a plant's top, as a Grow Lamp's |
| `uvc_lamp.cure_one_in` | `16` | 1–1,000,000 | a mildewed plant under a lit lamp, in the dark, comes clean on 1 in this many of its random ticks, ripe or not |
| `uvc_lamp.night_factor` | `0.5` | 0–64 | factor on the mildew odds, catching it and being reached, for a plant in the dark under a lit lamp |
| `stress.overfed_one_in` | `9` | 1–1,000,000 | bone meal on a plant in a fed Grow Pot or Hydro Tray stresses it 1 in this many times |
| `stress.overwatered_one_in` | `4` | 1–1,000,000 | a bottle poured into a pot that is still wet |
| `stress.dry_bed_one_in` | `3` | 1–1,000,000 | a growth step in a dry pot or tray |
| `stress.stagnant_one_in` | `6` | 1–1,000,000 | a growth step in a watered tray with its pump off |
| `stress.dry_field_one_in` | `20` | 1–1,000,000 | a growth step on bone-dry farmland |
| `bone_meal_fails_one_in` | `3` | 1–1,000,000 | bone meal on a hemp plant does nothing (and is still used up) 1 in this many times |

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

One file says what each step of a gene is worth, for every strain at once: each bud tier, potency band, resin step and resistance step ([Genetics](Genetics)). The odds of rolling each step are per strain, in the strain's own file ([Genetics keys](#genetics-keys)). **Path:** `data/hempdustry/hempdustry/genetics/default.json`. It reads like the grow climate file: every key optional, nested ones too; a value out of range stops the world loading; an unknown key is named in the log; no file at all means the numbers below.

**Bud tiers.** They sit in the file's `tiers` object, one object per tier (`mids`, `dank`, `top_shelf`, `epic`), so a pack that only lowers Mids' weight writes `{ "tiers": { "mids": { "weight": 50 } } }`; a `mids` object at the top of the file is not read. `weight` and `quality` decide a harvest's tier as vanilla weighs a loot entry: `weight + quality × luck`, never below 0, where luck is the plant's grow luck plus the harvester's Luck attribute. The other four multiply what the bud does when smoked: the device's `cough`, `nausea` and `green_out` odds, and the `duration` of its own effects.

| Key | `mids` | `dank` | `top_shelf` | `epic` | Range |
|---|---|---|---|---|---|
| `tiers.<tier>.weight` | `60` | `35` | `0` | `-6` | −1024–1024 |
| `tiers.<tier>.quality` | `-10` | `4` | `6` | `2` | −64–64 |
| `tiers.<tier>.cough` | `1.5` | `1.0` | `0.5` | `0.0` | 0–4 |
| `tiers.<tier>.duration` | `0.75` | `1.0` | `1.25` | `1.5` | 0.25–2 |
| `tiers.<tier>.nausea` | `1.0` | `0.75` | `0.5` | `0.0` | 0–4 |
| `tiers.<tier>.green_out` | `1.0` | `0.75` | `0.5` | `0.25` | 0–4 |

A tier buys smoothness and length, never a higher level, and the ranges keep it so: no number here reaches an effect's level, a green-out factor of 0 means never, and a single bud still never greens you out.

**Bands, resin and resistances.** `band_offsets` is the decarboxylated hemp a low, high or extra-high bud makes beside a mid one's. `resin.sieve` multiplies a bud's rate at the Sifting Box by its resin step; `resin.rub_one_in` is a ripe plant's odds of charas when rubbed; the two `share` objects split a rich plant's bonus between the sieve and the rub by texture. `resistance.stress_factor` multiplies each cause of stress by the plant's resistance step; `light_loss_age` is the age from which a lost light stresses it; `ignores_lost_light` is how often a resistant plant shrugs a lost light off.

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

The middle of each ladder is not in the file and cannot move: a mid band adds nothing, an average resin step sieves at ×1 and rubs 1 in 4, a neutral plant keeps the odds as they are and loses its light from age 4. Items and plants from 2.1, which carry no genes, read as those middles, so they never change. Each step stays on its own side of the middle: a weak plant is never hardier than a neutral one, a rich resin never sieves worse than average. The default odds of each band are per strain, in the strain's own file.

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

## Differences on Minecraft 26.2 and 26.3

The mod's own formats and numbers are the same as on 1.21.11. What differs:

- **`pack.mcmeta`:** `"min_format"`/`"max_format"` **107** on 26.2, **121** on 26.3.
- **The 26.2 build stays on 2.1.2**, so nothing on this page marked *new in 2.2* is in it; 26.3 has all of it.

## Differences on Minecraft 1.21.1

The mod's own formats — strains, devices, edibles, green-out, the recipe types' fields, the spoiling entry, the placement modifier, the triggers, the components — are identical on 1.21.1, 1.21.11 and 26.x, and so are the shipped numbers. What differs is vanilla's:

- **`pack.mcmeta`:** `"pack_format": 48` on 1.21.1; `"min_format"`/`"max_format"` 94 on 1.21.11 ([Custom Strains](Custom-Strains#3-the-example-datapack)).

## Minecraft 1.16.5 and 1.18.2

*Forge only, and on 2.1.0: nothing marked new in 2.2 is there.* The strain, device, edible and green-out files are the same files, in the same `hempdustry/` folders, with the same fields and the same shipped numbers. Around them, much is older:

- **`pack.mcmeta`:** `"pack_format": 6` on 1.16.5, `9` on 1.18.2.
- **Strains, devices, edibles and the green-out are re-read by `/reload`** there, and sent to every player again. A broken file does not stop the world: the log says `Could not read hempdustry:strain yourpack:whatever: …` and that one entry is left out.

Copy anything else from that version's own jar rather than from this page.

**See also:** [Recipes, Loot and Worldgen](Recipes-Loot-and-Worldgen) · [Custom Strains](Custom-Strains) · [Genetics](Genetics) · [Grow Climate](Grow-Climate) · [Tags](Tags) · [Configuration](Configuration) · [Stability Promise](Stability-Promise)
