[Home](Home) › Modpacks and data › Recipes, Loot and Worldgen

The datapack formats around the mod's balance data: its recipe types, its loot entries and functions, where wild plants grow, the advancement triggers and the item components you can match, and the data only NeoForge reads. For datapack authors and pack makers. Strains, terpenes, the devices, the edibles, the green-out, the grow climate and the genetics are on [Datapacks](Datapacks), which also says where a datapack goes, its `pack.mcmeta` and what `/reload` re-reads ([Before you start](Datapacks#before-you-start)); the tags are on [Tags](Tags).

> **New in 2.2:** the Sifting Box's rates as [`hempdustry:sifting`](#sifting) recipes; [smelting that keeps the chemotype](#smelting-that-keeps-the-chemotype); [stamped crafting](#recipes-that-carry-a-strain); [loot functions](#loot-functions-and-a-condition) for the genes; named [pools on NeoForge](#pool-names-on-neoforge); a [structure filter](#the-structure-filter); new [trigger fields and triggers](#advancement-triggers) and [components](#data-components).

**On this page:** [Recipe types](#recipe-types) · [Loot tables](#loot-tables) · [World generation](#world-generation) · [Advancement triggers](#advancement-triggers) · [Data components](#data-components) · [NeoForge-only data](#neoforge-only-data) · [Differences on Minecraft 26.2 and 26.3](#differences-on-minecraft-262-and-263) · [Differences on Minecraft 1.21.1](#differences-on-minecraft-1211) · [Minecraft 1.16.5 and 1.18.2](#minecraft-1165-and-1182)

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
| `resin_levels` | no | none | 0 to 7: for a strain's bud, used instead of `levels`, times its resin step's `resin.sieve` factor from the [genetics file](Datapacks#genetics). Left out, a bud moves `levels` like anything else. |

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

When two recipes name the same piece, it takes the one it would sieve fastest by, its resin step counted, then the lowest id: a pack's flat recipe at `levels: 1.2` takes a very low bud (0.5 by the mod's) and a plain one (1), and leaves a rich one (1.25) to the mod's. A piece a recipe names at no levels at all, plain or stepped, is refused with a line saying it has too little resin to sift. A batch already in a box can still be collected when its recipe is gone.

A strain's bud with no resin step written on it carries the step its harvest leaves unwritten: very rich in `#hempdustry:siftable/resinous` (a very rich Beldía, or one from 2.1), average in any other tag. So every bud of a strain is read by its step, and a recipe's `levels` reaches only what is not a strain's bud (a leaf, kief, an item a pack adds): to move a strain's buds, move `resin_levels`.

JEI and REI show each recipe's rate as about how many pieces fill a batch, and for a recipe with `resin_levels`, about how many stepped buds do (4 to 14 for the shipped one level), each in every ice jacket too. On Minecraft 1.21.1 the `ingredient` is written in that version's form, `{"tag": "hempdustry:siftable/flower"}` or `{"item": "…"}`.

The easiest way to add an item at an existing rate is still its tag ([Tags](Tags)).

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

The formats on this page are the same as on 1.21.11; the 26.2 build stays on 2.1.2, so nothing marked *new in 2.2* is in it. What differs around them:

- **Recipes** are written as on 1.21.11, ingredients included.
- **Loot tables on 26.x** are written the 26.x way: a `modifier` list whose entries name their `type` (1.21.11: `functions`, each with `function`), and one `condition` object with a `type` (1.21.11: a `conditions` list, each with `condition`); vanilla's `block_state_property` is `minecraft:match_block` there. The mod's functions and conditions take the same fields: `{"type": "hempdustry:set_tier"}`. Copy a 26.3 table from the 26.3 jar.
- **Configured features on 26.3:** Minecraft 26.3 renamed vanilla's folder, so the wild plants' configured features are `data/hempdustry/worldgen/feature/<id>.json` there; placed features stay in `worldgen/placed_feature/`, and the [Beldía filter](#the-beldía-biome-filter) sits in the placed feature, `worldgen/placed_feature/beldia_placed.json`.
- **Compost and fuel on 26.3:** Minecraft 26.3 made them part of each item, so the NeoForge data maps above are gone there, on both loaders. Hempdustry's numbers are entries of the `context_int_provider` registry, one per value: `data/hempdustry/context_int_provider/cooking/time_<ticks>.json` (a burn time) and `compostable/chance_<percent>.json` (a compost chance). Override one and every Hempdustry item with that value changes; vanilla's items do not.
- **Only on 26.x:** the footbag's sulfur cube archetype (`data/hempdustry/sulfur_cube_archetype/footbag.json`) and the 4:20 time marker (`data/hempdustry/timeline/four_twenty.json`) ([Minecraft 26.x](Minecraft-26.x#for-servers-and-pack-makers)).

## Differences on Minecraft 1.21.1

The mod's own fields are the same; vanilla's ways of writing things differ:

- **Ingredients** in every recipe, the mod's types included, are objects on 1.21.1 — `{"item": "hempdustry:kief"}`, `{"tag": "hempdustry:milk_buckets"}` — where 1.21.11 writes `"hempdustry:kief"` and `"#hempdustry:milk_buckets"`.
- **An advancement's `background`** is a full texture path on 1.21.1 (`"hempdustry:textures/block/hempcrete_powder_block.png"`), a sprite id on 1.21.11 (`"hempdustry:block/hempcrete_powder_block"`).
- No Hemp Shelf and no Hemp Harness on 1.21.1, so no recipes or loot for them.
- `#hempdustry:white_widow_gen` names the pale garden, which 1.21.1 does not have, so White Widow does not grow wild there. *2.2.*
- The [chemotype ingredient](#smelting-that-keeps-the-chemotype) takes a list of item ids in `items`, no `#tag`, and on NeoForge names itself with `"type"` rather than `"neoforge:ingredient_type"`; the stamped recipes and the sifting recipes take 1.21.1's ingredients like every other recipe.

## Minecraft 1.16.5 and 1.18.2

*Forge only, and on 2.1.0: nothing marked new in 2.2 is there.*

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

**See also:** [Datapacks](Datapacks) · [Tags](Tags) · [Custom Strains](Custom-Strains) · [Modpack Guide](Modpack-Guide) · [Finding Hemp](Finding-Hemp) · [Stability Promise](Stability-Promise)
