[Home](Home) › Servers & modpacks › Resource Packs

Where Hempdustry 2 keeps its art, models, block states and sounds, and the rules a replacement has to keep so it draws right. For resource pack artists. The paths are the same on Fabric and NeoForge; where Minecraft 26.2 and 26.3 or 1.21.1 differ, [the last two sections](#differences-on-minecraft-262-and-263) say how.

2.2.0 runs on Minecraft 26.3, 1.21.11 and 1.21.1. What this page marks *New in 2.2* is in those three builds only: the 26.2, 26.1.2 and 1.20.1 builds stay on 2.1.2 and have none of it.

**On this page:** [Basics](#basics) · [Items](#items) · [Blocks](#blocks) · [Crops](#crops) · [The smoking gear's tint](#the-smoking-gears-tint) · [Per-strain art](#per-strain-art) · [The ember](#the-ember) · [The Stash Jar](#the-stash-jar) · [The grow climate blocks](#the-grow-climate-blocks) · [The bong](#the-bong) · [The hemp outfit](#the-hemp-outfit) · [The Grow Lamp under shaders](#the-grow-lamp-under-shaders) · [The banner pattern](#the-banner-pattern) · [Paintings](#paintings) · [Sounds and music](#sounds-and-music) · [Everything else](#everything-else) · [Differences on Minecraft 26.2 and 26.3](#differences-on-minecraft-262-and-263) · [Differences on Minecraft 1.21.1](#differences-on-minecraft-1211)

## Basics

- Everything is under **`assets/hempdustry/`**. The mod's jar is a zip file: open it and copy what you want to replace from `assets/hempdustry/`, keeping the path.
- **`pack.mcmeta`:** on Minecraft 1.21.11 the resource pack format is 75 — `{"pack": {"description": "…", "min_format": 75, "max_format": 75}}`; on 1.21.1 it is 34 — `{"pack": {"description": "…", "pack_format": 34}}`; on 26.2 it is 88 and on 26.3 97, written as on 1.21.11. 2.2 changed none of these: they follow the Minecraft version, not the mod's.
- **On 1.21.11 an item's look starts at its item definition**, `items/<id>.json`, which picks a model from `models/`; the model names the textures. On 1.21.1 the model `models/item/<id>.json` is the start, with `overrides`. Replacing a texture works the same on both.
- **Paths are a promise.** A model, texture, block state or sound file keeps its name from one release to the next, so a pack keeps working ([Stability Promise](Stability-Promise)). What is free to change is the pixels.
- **Text** is in `lang/<locale>.json` — nineteen locales; a pack's lang file overrides the mod's line by line ([Translating](Translating)).

## Items

Almost every item is drawn from **`textures/item/<id>.png`** (16×16), where `<id>` is the item's id without `hempdustry:` (`indica_buds`, `hemp_fiber`, `wooden_pipe`). The exceptions:

| Item | Drawn from |
|---|---|
| **Spliff** | No `spliff.png`: each strain with art of its own has `item/<strain>_spliff` (`indica_spliff`, `sativa_spliff`, `beldia_spliff`, and in 2.2 the nine new strains' — `cherry_wine_spliff`, `dud_weed_spliff` and so on); every other load uses the Purple Kush spliff with a tinted tip, `item/spliff_load` ([Per-strain art](#per-strain-art)). While it is smoked, an ember is drawn over it ([The ember](#the-ember)). |
| Loaded **Wooden Pipe**, **Bong**s, **Redstone Vaporizer** | the empty device's texture, plus a mask of the load: `item/packed_pipe_load`, `item/packed_bong_load` (every glass), `item/packed_vaporizer_load` |
| **Moon Rock** | `item/moon_rock`, plus `item/moon_rock_load` for the coat |
| **Hemp Shirt**, **Hemp Harem Pants** | two layers, `item/<id>_dyeable` under `item/<id>` ([The hemp outfit](#the-hemp-outfit)) |
| **Hemp Beanie** | `item/hemp_beanie`; worn, `item/hemp_beanie_worn` |
| **Wild Purple Kush**, **Wild Lemon Haze** | their block textures, `block/indica_flower` and `block/sativa_flower_bottom` |
| **Wild Cherry Wine**, **Wild Maui Wowie**, **Wild White Widow**, **Ditchweed** *(new in 2.2)* | their block textures, `block/cherry_wine_flower`, `block/maui_wowie_flower`, `block/white_widow_flower` and `block/ditchweed_bottom` |
| **Stash Jar** and its three upgrades *(new in 2.2)* | flat layers that fill with buds ([The Stash Jar](#the-stash-jar)) |
| The bongs in hand | the 3D model ([The bong](#the-bong)); in the inventory, `item/<id>` |
| Block items (machines, building blocks, bars…) | their block model, sometimes with a `display` of their own so they read at slot size |

The crops have no item of their own: their item is their seeds.

*New in 2.2:* the nine new strains' buds and seeds follow the rule, `item/<strain>_buds` and `item/<strain>_seeds` for `cherry_wine`, `crimson`, `dud_weed`, `echo_og`, `ender_haze`, `maui_wowie`, `ruderalis`, `warped_kush` and `white_widow`, plus `item/industrial_hemp_seeds`. Crimson Weed's files are named `crimson_…`, without "weed".

## Blocks

Block textures are `textures/block/…`, models `models/block/…`, block states `blockstates/<id>.json`. Some models borrow vanilla's textures, so a vanilla texture pack shows through on them:

| Block | Its own textures | Vanilla's it uses |
|---|---|---|
| **Decarboxylator** | `decarboxylator_front`, `_front_on` (lit), `_top`; sides `hemp_bricks_block` | — |
| **Infuser** | `infuser_front`, `_side`, `_top`, `_inner`, `_spout`, `_milk`, `_butter`; base `hempcrete_block` | — |
| **Sifting Box** | `sifting_box_top`, `_side`, `_screen`, `_kief`, `_water`, `_bubble`; base `hemp_planks` | — |
| **Hemp Press** | `hemp_press_beam`, `_iron`, `_parchment`, `_plate`, `_plate_hot`; base `hemp_bricks_block`. The platen and screw that move are `models/block/hemp_press_platen.json` and `hemp_press_screw.json`, drawn by the block's renderer. | — |
| **Grow Pot** | `grow_pot_compost_1` to `_3` (the crumbs of feed); sides `hemp_bricks_block` | `farmland`, `farmland_moist` (watered) |
| **Hydro Tray** | `hydro_tray_front`, `_side`, `_bottom`, `_lid`, `_lid_side`, `_pot`, `_medium`, `_pump`, `_tube`, `_nozzle`, `_water`, `_solution`, `_led`, `_led_on` | — |
| **Grow Lamp** | `grow_lamp_top`, `_side`, `_side_on`, `_bottom`, `_bottom_on`, and their `_s` maps ([below](#the-grow-lamp-under-shaders)) | `copper_chain` (1.21.11) |
| **Hashish Bar**, **Filtered Hashish Bar** | `<id>_top`, `<id>_side`; one model per cut, `<id>_0` to `_4` | — |
| **Charas Ball** | `charas_ball` | — |
| **Space Cake** | `space_cake_top`, `_side`, `_bottom`, `_inner` | — |
| **Grow Fan**, **Dehumidifier**, **Hygrometer**, **UV-C Lamp** *(new in 2.2)* | [The grow climate blocks](#the-grow-climate-blocks) | `copper_chain` (the UV-C Lamp, 26.3 and 1.21.11) |
| **Stash Jar** and upgrades *(new in 2.2)* | [The Stash Jar](#the-stash-jar) | `gold_block`, `diamond_block`, `netherite_block` (the upgrades' rims) |
| Building sets | `hemp_planks`, `hemp_parquet`, `hemp_bricks_block`, `hempcrete_block`, `hempcrete_powder_block`, `hemp_wool`, `hemp_leaves`, `hemp_bale`, `hemp_bale_top`, `hemp_planks_door_top`, `_bottom`, `hemp_planks_trapdoor` | — |

The bong is its own section ([below](#the-bong)), the bed, boats and signs are entity textures ([Everything else](#everything-else)).

## Crops

*`condition` and the stressed art: new in 2.1. Ten more crops, the stressed art at age 3, and `mildew` on every line: new in 2.2.*

Every crop's block state is `blockstates/<crop>.json`, **multipart** but for Industrial Hemp, Warped Kush, Ruderalis and Crimson Weed, which are `variants` files: `indica_crop` (Purple Kush), `sativa_crop` (Lemon Haze), `beldia_crop`, and in 2.2 `cherry_wine_crop`, `crimson_crop` (Crimson Weed), `dud_weed_crop`, `echo_og_crop`, `ender_haze_crop`, `industrial_hemp_crop`, `maui_wowie_crop`, `ruderalis_crop`, `warped_kush_crop` and `white_widow_crop`. A crop block has these properties:

| Property | Values | On |
|---|---|---|
| `age` | `0`–`7` (7 is ripe; 4–7 are the flowering stages) | every crop |
| `half` | `lower`, `upper` | the two-block crops: Purple Kush, Beldía, Cherry Wine, Crimson Weed, Dud Weed, Echo OG, Warped Kush, White Widow. **Crimson Weed hangs**: its root is the `upper` block |
| `segment` | `lower`, `middle`, `upper` | the three-block crops: Lemon Haze, Industrial Hemp, Maui Wowie |
| `segment` | `0`–`4` | Ender Haze (up to five blocks tall; `0` is the root) |
| `condition` | `natural`, `ambient`, `lamp`, `grow_lamp`, `stressed` | how the plant grew ([Indoor Growing](Indoor-Growing)); not on Ruderalis |
| `trimmed_early`, `trimmed_late` | `true`, `false` | every crop but Ruderalis |
| `rubbed` | `true`, `false` | every crop but Ruderalis (rubbed for charas) |
| `mildew` | `clean`, `mildewed`, `sulfured` | the crops based on Purple Kush and Lemon Haze, on every line since 2.2 ([Grow Climate](Grow-Climate)) |

**The shipped block states key on `age`, `half` or `segment`, `condition` (`stressed` or not) and `mildew` only.** Crimson Weed, Warped Kush and Industrial Hemp carry `condition` and `mildew` but their files key on neither: they show no stressed art and never catch mildew. Ruderalis keys on `age` alone. A pack may key on any property above (a rubbed plant, a lamp-grown one), but in a multipart file every possible state must match at least one part, or that plant draws nothing. A pack that replaced a whole crop block state file for 2.0 or 2.1 still works; it shows no art its file does not name.

**Two-block crops**, `textures/block/<crop>_stage<N>.png` (`indica_crop_stage<N>`, `beldia_crop_stage<N>`, `cherry_wine_crop_stage<N>`, `dud_weed_crop_stage<N>`, `echo_og_crop_stage<N>`, `white_widow_crop_stage<N>`, `warped_kush_crop_stage<N>`, `crimson_crop_stage<N>`):

| `age` | root block (`lower`; Crimson Weed's `upper`) | the other block |
|---|---|---|
| 0–3 | `stage0` – `stage3` | `stage8` |
| 4 | `stage4` | `stage8` |
| 5 | `stage5` | `stage9` |
| 6 | `stage6` | `stage10` |
| 7 | `stage7` | `stage11` |

**Three-block crops**, `textures/block/<crop>_stage<N>[_bottom|_middle|_top].png` (`sativa_crop_…`, `maui_wowie_crop_…`, `industrial_hemp_crop_…`):

| `age` | lower | middle | upper |
|---|---|---|---|
| 0–3 | `stage0` – `stage3` | `stage6_middle` | `stage4_top` |
| 4 | `stage4_bottom` | `stage6_middle` | `stage4_top` |
| 5 | `stage5_bottom` | `stage6_middle` | `stage5_top` |
| 6 | `stage6_bottom` | `stage6_middle` | `stage6_top` |
| 7 | `stage7_bottom` | `stage7_middle` | `stage7_top` |

**Ruderalis** is one block: `ruderalis_crop_stage0` to `stage7`, one per age.

**Ender Haze**, `textures/block/ender_haze_crop_stage<N>[_bottom|_middle|_middle_mirrored|_top].png`, by `segment` from the root up:

| `age` | `0` | `1` | `2` | `3` | `4` |
|---|---|---|---|---|---|
| 0–2 | `stage0` – `stage2` | `stage3_top` | `stage3_top` | `stage3_top` | `stage3_top` |
| 3 | `stage3_bottom` | `stage3_top` | `stage3_top` | `stage3_top` | `stage3_top` |
| 4 | `stage4_bottom` | `stage4_middle` | `stage4_top` | `stage4_top` | `stage4_top` |
| 5 | `stage4_bottom` | `stage4_middle` | `stage4_middle_mirrored` | `stage4_top` | `stage4_top` |
| 6 | `stage4_bottom` | `stage4_middle` | `stage4_middle_mirrored` | `stage4_middle` | `stage4_top` |
| 7 | `stage7_bottom` | `stage7_middle` | `stage7_middle_mirrored` | `stage7_middle` | `stage7_top` |

A segment is only drawn where the plant has grown into it.

**Stressed plants** (`condition=stressed`) draw from the same names with `_stressed` added, for every block of the plant, at ages 3–7 since 2.2 (4–7 in 2.1): `indica_crop_stage3_stressed` … `stage11_stressed`, `sativa_crop_stage3_stressed`, `sativa_crop_stage4_bottom_stressed` … `stage7_top_stressed`, and the same for Beldía, Cherry Wine, Dud Weed, Echo OG, White Widow, Maui Wowie and Ender Haze. Each has its model of the same name in `models/block/`.

**Powdery mildew** is an overlay drawn over the crop: `textures/block/<crop>_stage<N>[…]_mildew.png` (the white powder) and `_sulfur.png` (a sulfured plant), one pair for every stage texture, each with a model whose parent is `hempdustry:block/crop_overlay`. Paint only the powder; the rest of the texture stays transparent.

**Echo OG's glow.** A ripe Echo OG that is not stressed adds `echo_og_crop_stage7_glow` and `stage11_glow` over its two blocks, on the parent `hempdustry:block/crop_glow`, whose planes have `"light_emission": 15`: the pistils drawn there stay lit in the dark. Paint only what should glow. *New in 2.2.*

**The models and the tint.** Most stage models have the parent `hempdustry:block/tinted_crop`, a cross of two planes that starts one pixel below the block (so the plant sits in farmland, as vanilla's crops do) and passes `#cross` with tint index 0. Warped Kush, Echo OG and Ender Haze use `hempdustry:block/crop_cross`, Crimson Weed `hempdustry:block/hanging_cross` and Ruderalis vanilla's `block/tinted_cross`. How each crop is coloured in the world:

| Tint | Crops |
|---|---|
| The biome's grass colour, part-way (the player's `biomeTintStrength`, 0.35 by default; [Configuration](Configuration)), then a shade deeper when grown under artificial light | Purple Kush, Lemon Haze, Industrial Hemp, Cherry Wine, Dud Weed |
| Only the shade deeper under artificial light: drawn in their own colours | Beldía, White Widow, Maui Wowie |
| Only the biome's grass colour | Ruderalis |
| None: drawn exactly as painted | Warped Kush, Crimson Weed, Ender Haze, Echo OG |

Draw the textures in their real colours: the tint only nudges them. The wild plants (`block/indica_flower`, `block/sativa_flower_bottom`, `_top`, and the potted `potted_indica_flower`, `potted_sativa_flower` models) are tinted the same way. Wild Beldía, Crimson Weed, Warped Kush, Ender Haze, Echo OG and Ruderalis are their own ripe crops. *New in 2.2:* **Wild Cherry Wine** (`block/cherry_wine_flower`), **Wild Maui Wowie** (`block/maui_wowie_flower`) and **Wild White Widow** (`block/white_widow_flower`, and `white_widow_flower_open` for its `open=true` state) are plants of their own, and **Ditchweed** is two blocks, `block/ditchweed_bottom` and `ditchweed_top` (`half`). Cherry Wine, White Widow and Ditchweed have potted forms too.

## The smoking gear's tint

Every Wooden Pipe, Bong, Redstone Vaporizer, Moon Rock and the shared spliff are drawn in **two layers**:

- **`layer0`** — the object as drawn. Never tinted.
- **`layer1`** — a mask covering only the load (the bowl's contents, the coat, the spliff's tip), multiplied by the loaded strain's colour. Paint it **near-white** where the colour should show at full strength: a multiply can only darken, so grey comes out a darker shade of the strain, and nothing comes out brighter than the strain's colour.

Keep that split when you redraw. Swap the layers and the whole device takes the strain's colour.

On 1.21.11 the colour comes from the model's `tints` list in the item definition — position 0 is `{"type": "minecraft:constant", "value": -1}` (no tint), position 1 is `{"type": "hempdustry:strain", "default": 16777215}`, the loaded strain's colour, or `default` (white, "as drawn") when nothing is loaded. A device's definition switches between empty and loaded with `minecraft:condition` on `minecraft:has_component` for `hempdustry:smoke_contents`:

```json
{
  "model": {
    "type": "minecraft:condition",
    "component": "hempdustry:smoke_contents",
    "on_false": {
      "type": "minecraft:model",
      "model": "hempdustry:item/wooden_pipe"
    },
    "on_true": {
      "type": "minecraft:model",
      "model": "hempdustry:item/packed_pipe",
      "tints": [
        {
          "type": "minecraft:constant",
          "value": -1
        },
        {
          "type": "hempdustry:strain",
          "default": 16777215
        }
      ]
    },
    "property": "minecraft:has_component"
  }
}
```

That is the first part of `items/wooden_pipe.json` (*since 2.2* the file adds [the ember](#the-ember) on top); `models/item/packed_pipe.json` is `layer0` `item/wooden_pipe` and `layer1` `item/packed_pipe_load`.

A **bong standing on a table** is drawn with its load on tint index 1 too, but in one fixed dried-bud green: a placed block cannot see which strain is in it.

## Per-strain art

Only the **Spliff** has art per strain. On 1.21.11, `items/spliff.json` is a `minecraft:range_dispatch` on the property **`hempdustry:strain`** — the loaded strain's `model_index`:

| `threshold` | Model | Texture |
|---|---|---|
| `1.0` | `item/spliff_indica` | `item/indica_spliff` |
| `2.0` | `item/spliff_sativa` | `item/sativa_spliff` |
| `3.0` | `item/spliff_tinted` | `item/indica_spliff` + the tinted `item/spliff_load` |
| `7.0` | `item/spliff_beldia` | `item/beldia_spliff` |
| `8.0` | `item/spliff_warped_kush` | `item/warped_kush_spliff` *(new in 2.2; tinted in 2.1)* |
| `9.0` | `item/spliff_ruderalis` | `item/ruderalis_spliff` *(new in 2.2)* |
| `10.0` | `item/spliff_crimson` | `item/crimson_spliff` *(new in 2.2)* |
| `11.0` | `item/spliff_ender_haze` | `item/ender_haze_spliff` *(new in 2.2)* |
| `12.0` | `item/spliff_cherry_wine` | `item/cherry_wine_spliff` *(new in 2.2)* |
| `13.0` | `item/spliff_white_widow` | `item/white_widow_spliff` *(new in 2.2)* |
| `14.0` | `item/spliff_dud_weed` | `item/dud_weed_spliff` *(new in 2.2)* |
| `15.0` | `item/spliff_echo_og` | `item/echo_og_spliff` *(new in 2.2)* |
| `16.0` | `item/spliff_maui_wowie` | `item/maui_wowie_spliff` *(new in 2.2)* |
| `17.0` | `item/spliff_tinted` | `item/indica_spliff` + the tinted `item/spliff_load` |
| fallback (`0`, or anything below 1) | `item/spliff_tinted` | `item/indica_spliff` + the tinted `item/spliff_load` |

A range dispatch picks **the highest threshold at or below the value**, so the entries at 3 and 17 are there to send every index with no art of its own back to the tinted spliff: 3–6 and 17 and above draw like 0 (in 2.1 the second one was at 8). Strains a datapack adds use 0 and get the fallback.

**To draw a spliff for another strain** — a mod's, at `model_index` 100 or more (1–99 belong to Hempdustry): add the texture and a model, and add an entry at that threshold to your copy of `items/spliff.json`, keeping the mod's entries, plus one just above yours back to `item/spliff_tinted` (as the mod does at 3 and 17), or every higher index wears your art too. Every number below 100 is the mod's to use.

**Per-strain art for a loaded device** works the same way: the property answers on every smoking item, so a pack can replace `on_true` in a device's definition with a range dispatch on `hempdustry:strain`, keeping the tinted model as the fallback. The mod ships none.

## The ember

*New in 2.2.*

While a spliff or a packed Wooden Pipe is being smoked, an ember glows brighter on its tip. On 26.3 and 1.21.11 `items/spliff.json` and `items/wooden_pipe.json` are a `minecraft:composite` of the item's own model and, on top, a `minecraft:condition` on `minecraft:using_item` that holds a `minecraft:range_dispatch` on `minecraft:use_duration` (`scale` 0.0625 for the spliff, 0.041666668, a 24th, for the pipe):

| `threshold` | Spliff | Wooden Pipe |
|---|---|---|
| below 0.25 | nothing | nothing |
| `0.25` | `item/spliff_ember_1` | `item/pipe_ember_1` |
| `0.5` | `item/spliff_ember_2` | `item/pipe_ember_2` |
| `0.75` | `item/spliff_ember_3` | `item/pipe_ember_3` |

Each model is one 16×16 layer, `textures/item/spliff_ember_<n>.png` or `pipe_ember_<n>.png`, transparent but for the ember: it is drawn over whichever spliff art the strain picked, so keep it where every spliff's tip is. The player's arm and head move while smoking too; those animations are code, not assets, and a pack cannot change them (a player can set them with `animations` in `hempdustry-client.json`, [Configuration](Configuration)).

## The Stash Jar

*New in 2.2.*

Four jars: `stash_jar` (glass), `gilded_stash_jar`, `diamond_stash_jar`, `netherite_stash_jar` ([Stash Jar](Stash-Jar)). Every one shows up to five pieces of stash, each in two colours: the **body**, bud green (schwag's brown for schwag), and the **pistils**, in the strain's colour (a strain file's `jar_color` if it sets one, [Custom Strains](Custom-Strains)).

**Placed.** The block state has `fill`: `empty`, `low`, `mid`, `full`. Each picks `models/block/<jar>_<fill>.json`, which shows one, three or five pieces. Their textures:

| Texture | What |
|---|---|
| `block/stash_jar_glass` | the jar |
| `block/stash_jar_stash` | the stash body, drawn grey: it takes the colour of each piece (tint indices 0–4) |
| `block/stash_jar_pistils` | the pistils, drawn grey too (tint indices 5–9) |
| `block/hemp_planks` | the lid |
| vanilla's `gold_block`, `diamond_block`, `netherite_block` | the upgrades' rim (`#rim`) |

Paint the stash and pistils in light greys: the colour is multiplied in, so white shows it at full strength. **The lid** is `models/block/<jar>_lid.json` (`stash_jar_lid`, `diamond_stash_jar_lid`, `netherite_stash_jar_lid`; the gilded jar uses the glass jar's), drawn apart so it can lift when the jar is opened; a client item definition of the same name (`items/stash_jar_lid.json`) is how the game finds it, and is not an item. On 24, 25 and 26 December by the player's clock a placed jar wears a ribbon, `models/block/stash_jar_ribbon.json` and `stash_jar_ribbon_lid.json`, textured from `block/stash_jar_ribbon`.

**In the inventory.** `items/<jar>.json` is a `minecraft:composite` of two parts:

- A `minecraft:range_dispatch` on **`hempdustry:stash_fill`** (0 to 3), choosing `item/<jar>_empty`, `_low` (threshold 1), `_mid` (2) or `_full` (3). Each model stacks flat layers: `item/stash_jar_back`, then for each piece `item/stash_jar_piece_<n>` and `item/stash_jar_pistils_<n>` (n = 0–4), then the front, `item/stash_jar_front` (`gilded_`, `diamond_`, `netherite_stash_jar_front` for the upgrades). Each layer is its own plane element, since vanilla's `item/generated` stops at five layers.
- A `minecraft:select` on `minecraft:local_time` (`pattern` `MM-dd`), which adds the gift wrap `item/stash_jar_gift` (texture `item/stash_jar_gift`) on `12-24`, `12-25` and `12-26`.

The colours come from the **`hempdustry:stash_piece`** tint source: `{"type": "hempdustry:stash_piece", "piece": 0}` is piece 0's body, `"part": "pistils"` its pistils; the back and front take `minecraft:constant` −1 (no tint). Piece 0 is the largest share's first piece, as in the placed jar.

## The grow climate blocks

*New in 2.2.* What they do: [Grow Climate](Grow-Climate).

| Block | Block state | Models | Its textures |
|---|---|---|---|
| <img src="images/icons/grow_fan.png" width="32" height="32" alt=""> **Grow Fan** | `face` (`floor`, `wall`, `ceiling`), `facing`, `powered` | `grow_fan_floor`, `_wall`, `_ceiling`, each with an `_on` twin | `grow_fan_back`, `_casing`, `_front`, and `_front_on`, an animated strip (16×64, four frames, `frametime` 1, in `grow_fan_front_on.png.mcmeta`) |
| <img src="images/icons/dehumidifier.png" width="32" height="32" alt=""> **Dehumidifier** | `facing`, `level` (`0`–`3`, the water it holds), `powered` | `dehumidifier_<level>` and `dehumidifier_<level>_on`, parent vanilla's `block/orientable` | `dehumidifier_front_0` … `_3`, `_front_0_on` … `_3_on`, `_side`, `_top` |
| <img src="images/icons/hygrometer.png" width="32" height="32" alt=""> **Hygrometer** | `facing`, `humidity` (`dry`, `normal`, `damp`, `soaked`) | `hygrometer_<humidity>` | the face, one per reading: `hygrometer_dry`, `_normal`, `_damp`, `_soaked` |
| <img src="images/icons/uvc_lamp.png" width="32" height="32" alt=""> **UV-C Lamp** | `lit` | `uvc_lamp`, `uvc_lamp_on` | `uvc_lamp_tube`, `uvc_lamp_tube_on`; the hood is `grow_fan_casing`, the chain vanilla's `copper_chain` |

The lit UV-C tube glows in the dark: its elements carry `"light_emission": 15`, as Echo OG's ripe pistils do. The fan's puffs of air are particles ([Everything else](#everything-else)).

## The bong

*Glass bongs: new in 2.1.*

Eighteen bongs: `bong` (clear glass), `tinted_bong` and `<colour>_bong` for the sixteen dye colours (`white_bong`, `light_gray_bong`, … `pink_bong`). Each has two textures:

| Texture | Used for |
|---|---|
| `textures/item/<id>.png` | the flat icon: in the inventory, on the ground, in a frame and on a shelf; loaded, with `item/packed_bong_load` over it |
| `textures/block/<id>.png` | the 3D bong: standing on a table, in the hand and on the head |

**The 3D shape is one hand-written model, `models/block/bong_template.json`.** Every glass's block model is that template with `#bong` set to its own sheet. Edit the template and every bong changes. Its bowl uses vanilla's `block/iron_block` (`#metal`). The loaded and mid-draw variants — `models/item/bong_template_packed.json` and `bong_template_draw_1` to `_3` (the chamber filling with smoke) — are the template plus elements, made from it; if you change the shape, change them to match. In the loaded ones, the load in the bowl is vanilla's white wool on tint index 1, and the smoke filling the chamber in the mid-draw ones is vanilla's white stained glass.

**The block sheet** is 16×16, and the template reads these regions (x × y, in pixels):

| Region | Pixels | What |
|---|---|---|
| A | 0–5 × 0–4 | chamber sides (6×5) |
| B | 0–5 × 5–10 | chamber top and bottom (6×6) |
| C | 6–8 × 0–8 | neck sides (3×9) |
| D | 9–12 × 0 | lip sides (4×1) |
| E | 9–12 × 1–4 | lip top, the open mouth |
| F | 9–13 × 5 | downstem (5×1) |
| W | 0–4 × 11–15 | the water |

The mod's sheets are drawn the way vanilla draws stained glass: a denser border around a thin fill, one colour at a few alphas.

On 1.21.11, `items/<id>.json` picks the flat model for the `gui`, `ground`, `fixed` and `on_shelf` display contexts and the 3D one everywhere else; while the bong is being drawn, it steps through `item/packed_<id>_drawing_1` to `_3` by how far the draw has got. A standing bong's block state has `facing` and `packed`.

## The hemp outfit

*Two-layer outfit and the worn beanie and flip-flops: new in 2.1.*

**The Hemp Shirt and Hemp Harem Pants are dyeable in two layers**, the way leather is:

| | Takes the dye (grey) | Drawn as it is, on top |
|---|---|---|
| Item | `textures/item/<id>_dyeable.png` (`layer0`) | `textures/item/<id>.png` (`layer1`) |
| Worn, shirt | `textures/entity/equipment/humanoid/hemp_fiber_dyeable.png` | `…/humanoid/hemp_fiber.png` |
| Worn, pants | `textures/entity/equipment/humanoid_leggings/hemp_fiber_dyeable.png` | `…/humanoid_leggings/hemp_fiber.png` |

Undyed, the grey layer is tinted unbleached hemp (`#FFDFB7`). The worn layers are declared in `equipment/hemp_fiber.json`. The two worn sheets are 64×32, vanilla's armour layout. A pack that drew the outfit before 2.1 into the non-`_dyeable` files still works: its art shows, undyed. Trims on the shirt and pants use vanilla's trim textures as a third item layer.

**The worn beanie and flip-flops have art of their own** and are no longer drawn from the armour sheets — their areas of `humanoid/hemp_fiber.png` are unused:

- The **Hemp Beanie**, worn, is a slouchy tam drawn as a head item: `models/item/hemp_beanie_worn.json`, textured from `textures/item/hemp_beanie_worn.png` (16×16; the model's UVs map the crown and band onto it).
- The **Flip Flops**, worn, are `textures/entity/equipment/flip_flops.png`, 32×16, laid out as box UV for the mod's own small model.

Neither takes a trim.

## The Grow Lamp under shaders

*New in 2.1.*

The lamp ships **LabPBR specular maps** beside its textures, which shader packs set to read resource-pack PBR pick up by name:

`grow_lamp_top_s.png`, `grow_lamp_side_s.png`, `grow_lamp_side_on_s.png`, `grow_lamp_bottom_s.png`, `grow_lamp_bottom_on_s.png`

They mark the copper housing as copper metal and the lamp face as a non-metal, and **the lit maps carry emission in the alpha channel** (200–254 across the face; 255 means none), so in a shader pack's LabPBR mode the lit face glows violet. A pack redrawing the lamp should redraw these to match, since a shader pack keeps reading the mod's maps beside your new textures. Coloured *light* is a shader pack's own business; no texture can give it.

## The banner pattern

*New in 2.1.*

The cannabis leaf pattern (`hempdustry:hemp_leaf`, put on a banner with a **Hemp Leaf** in a loom) has two textures, both required — a missing shield texture is the magenta "missing" pattern on any shield:

| File | Canvas | What shows |
|---|---|---|
| `textures/entity/banner/hemp_leaf.png` | 64×64 | the banner's net, front and back, as vanilla's pattern textures are laid out |
| `textures/entity/shield/hemp_leaf.png` | 64×64 | the shield's front window, 10×20 at x 2–11, y 2–21 |

Two things vanilla's own patterns do that a redraw should copy: **no row of the motif may span the whole face** (it draws as a bar across the banner), and soft edges are at alpha 191 with the body at 255. The names are sixteen lang keys, `block.hempdustry.banner.hemp_leaf.<colour>` ("Red Cannabis Leaf").

## Paintings

Eight paintings, each `textures/painting/<id>.png` at 16 pixels per block (a pack may draw them larger, as with vanilla's):

| Id | Size (blocks) | Texture |
|---|---|---|
| `b_rappaz` | 4×4 | 64×64 |
| `brownie_mary` | 4×4 | 64×64 |
| `hendrix` | 2×2 | 32×32 |
| `marley` | 2×2 | 32×32 |
| `pineapple_express` | 2×3 | 32×48 |
| `snoop` | 3×3 | 48×48 |
| `rihanna` | 1×2 | 16×32 |
| `gondwana` *(new in 2.2)* | 2×2 | 32×32 |

Titles and authors are the lang keys `painting.hempdustry.<id>.title` and `.author`.

## Sounds and music

`sounds.json` defines seven sound events; the files are in `sounds/`:

| Sound event | File | Subtitle key |
|---|---|---|
| `hempdustry:smoking` | `sounds/smoking.ogg` | `subtitles.hempdustry.smoking` |
| `hempdustry:bonghit` | `sounds/bonghit.ogg` | `subtitles.hempdustry.bonghit` |
| `hempdustry:coughing` | `sounds/coughing.ogg` | `subtitles.hempdustry.coughing` |
| `hempdustry:infuser_simmer` | `sounds/butter.ogg` | `subtitles.hempdustry.infuser_simmer` |
| `hempdustry:stash_jar_insert_fail` *(new in 2.2)* | `sounds/stash_jar_insert_fail.ogg` | `subtitles.hempdustry.stash_jar_insert_fail` |
| `hempdustry:music_disc.moonlight` | `sounds/records/moonlight.ogg` (streamed) | — |
| `hempdustry:music_disc.robadob` | `sounds/records/robadob.ogg` (streamed) | — |

- **Every sound is mono, and a replacement must be too.** Minecraft plays a stereo sound with no position, at full volume, to everyone in earshot — a stereo cough would sound inside every nearby player's head.
- `butter.ogg` is a **loop**: it repeats while an Infuser simmers, so a replacement should loop cleanly.
- The bong's bubbling (`bonghit`) starts with the draw and the inhale (`smoking`) follows it.
- `stash_jar_insert_fail` plays when a Stash Jar has no room for the stash it is given.
- *New in 2.2:* the other new blocks play vanilla's sounds, so a pack changes them by replacing vanilla's: the Stash Jar takes and gives with the bundle's (`item.bundle.insert`, `item.bundle.remove_one`) and an epic puff (or a festive one) rings the amethyst chime; the Dehumidifier drips as pointed dripstone into a cauldron and fills a bottle or bucket with vanilla's fill sounds; the UV-C Lamp switches with the copper bulb's sounds.
- **The two music discs**, **Music Disc** "Nefuß - Moonlight" and "Nefuß - Robadob", are `textures/item/music_disc_moonlight.png` and `music_disc_robadob.png`, with their labels in the lang keys `jukebox_song.hempdustry.moonlight` and `.robadob`. The jukebox stops a song after its length in the data — 170 s and 257 s — so a longer replacement is cut off there.

## Everything else

| What | File | Notes |
|---|---|---|
| Ripe-plant wisps | `particles/aroma.json` → `textures/particle/aroma_0.png` … `aroma_3.png` (8×8) | the frames play in order over a wisp's life; a pack may list more |
| Smoke and wisps in a terpene's colour *(new in 2.2)* | `particles/terpene_smoke.json` (vanilla's `big_smoke_0` … `11`), `terpene_vapour.json` (vanilla's `generic_7` … `0`), `terpene_aroma.json` (`aroma_0` … `3`) | the exhale of a spliff, pipe or bong, the vaporizer's, and a ripe plant's wisp, tinted by the terpene of what was smoked or grown. Draw them grey or white: the colour is mixed in. A load or plant with no terpene keeps the plain particle |
| A Stash Jar's puff *(new in 2.2)* | `particles/terpene_puff.json`: `aroma_0` … `3`, vanilla's `glitter_7` … `0` and (on 26.3) `noxious_gas_01` … `08` or (on 1.21.11 and 1.21.1) `generic_7` … `0`, then `generic_0` | the puff when a hand opens a jar, from a sour reek to an epic aroma; players turn it off with `terpenePuffs` ([Configuration](Configuration)) |
| A Grow Fan's air *(new in 2.2)* | `particles/fan_puff.json` (vanilla's `generic_3` … `7`) | drifts down the lane a running fan blows on; players turn it off with `fanPuffs` |
| Effect icons *(new in 2.2)* | `textures/mob_effect/averted_gaze.png`, `hush.png` (18×18, as vanilla's) | Averted Gaze and Hush ([Smoking](Smoking#averted-gaze-and-hush)) |
| Decarboxylator, Infuser, Hemp Press screens | `textures/gui/container/decarboxylator.png`, `infuser.png`, `hemp_press.png` (256×256) | the arrows, flames and bars are drawn from regions of the same sheet: keep them where they are |
| Hemp Bed | `textures/entity/bed/hemp.png` (64×64, vanilla's bed layout) | the bed has no block model: it is drawn like vanilla's beds |
| Hemp boats | `textures/entity/boat/hemp.png`, `textures/entity/chest_boat/hemp.png` (vanilla's layouts) | |
| Hemp signs | `textures/entity/signs/hemp.png`, `textures/entity/signs/hanging/hemp.png`, `textures/gui/hanging_signs/hemp.png`; items `item/hemp_planks_sign`, `item/hemp_planks_hanging_sign` | |
| Hemp carpet on a llama | `textures/entity/equipment/llama_body/hemp.png` (128×64), declared in `equipment/hemp_carpet.json` | |
| **Hemp Harness** on a happy ghast | `textures/entity/equipment/happy_ghast_body/hemp_harness.png` (128×128), `equipment/hemp_harness.json`; item `item/hemp_harness` | *Not on Minecraft 1.21.1.* |
| **Hemp Shelf** | `textures/block/hemp_planks_shelf.png` (32×32, vanilla's shelf layout) | *Not on Minecraft 1.21.1.* |
| The mod's icon | `assets/hempdustry/icon.png` | shown in the loader's mod list |

## Differences on Minecraft 26.2 and 26.3

Items are drawn as on 1.21.11, so everything above holds. Minecraft 26.x draws beds and signs differently, and a few files exist only there. The 26.2 build stays on 2.1.2: none of 2.2's art is in it.

| | Minecraft 1.21.11 | Minecraft 26.x |
|---|---|---|
| Resource pack format | 75 | 88 on 26.2, 97 on 26.3 |
| Hemp Bed | `textures/entity/bed/hemp.png`, drawn by a block entity | block models `models/block/hemp_bed_head.json` and `_foot.json` (parents `minecraft:block/template_bed_head` and `_foot`), with seven face textures `textures/block/hemp_bed_{head,foot}_<face>.png` |
| Signs | `textures/entity/signs/hemp.png` and `hanging/hemp.png` | the same, plus the block textures `textures/block/hemp_planks_sign.png` and `hemp_planks_hanging_sign.png` (32×32) and the edit screen's `textures/gui/signs/hemp.png` |
| Powdery mildew | since 2.2, as on 26.3 ([Crops](#crops)) | `textures/block/<strain>_crop_stage<n>_mildew.png` (white powder) and `_sulfur.png` (a sulfured plant), drawn over the crop by its block state; on 26.2 for Purple Kush, Lemon Haze and Beldía only |
| A Stash Jar's puff | vanilla's `generic_7` … `0` in `particles/terpene_puff.json` | on 26.3, vanilla's `noxious_gas_01` … `08` there |
| The outfit on babies | — | `textures/entity/equipment/humanoid_baby/hemp_fiber.png` and `hemp_fiber_dyeable.png` |
| An element that is not shaded | `"shade": false` (26.2 too) | on 26.3, `"shade_direction_override": "up"`; 26.3 skips `shade` without a word, and the face comes out a shade darker |

## Differences on Minecraft 1.21.1

Minecraft changed how items are drawn between 1.21.1 and 1.21.11, so a pack written for one needs rework for the other. The textures and almost every path are the same; these differ:

| | Minecraft 1.21.11 | Minecraft 1.21.1 |
|---|---|---|
| Resource pack format | 75 (`min_format`/`max_format`) | 34 (`pack_format`) |
| How an item picks its model | `items/<id>.json` item definitions | `overrides` in `models/item/<id>.json` |
| Empty or loaded device | `minecraft:condition` on `minecraft:has_component` | item property `hempdustry:packed` (0 or 1) |
| Per-strain art | `range_dispatch` on `hempdustry:strain` | overrides on `hempdustry:strain`, listed in **ascending** order (they match on ≥, last match wins) |
| The strain's colour | the `hempdustry:strain` tint source in the definition | tinted by the mod on `layer1` (tint index 1), with no tint while empty |
| Bong in hand | `items/<id>.json` picks the 3D model by display context | `models/item/<id>_in_hand.json` (parent `block/<id>`), with overrides on `hempdustry:packed`, `hempdustry:drawing` and `hempdustry:draw` |
| Worn shirt and pants | `textures/entity/equipment/humanoid{,_leggings}/hemp_fiber{,_dyeable}.png` | `textures/models/armor/hemp_fiber_layer_1.png`, `_layer_2.png`, `hemp_fiber_dyeable_layer_1.png`, `_layer_2.png` |
| Worn beanie | `models/item/hemp_beanie_worn.json` | `models/item/hemp_beanie_worn_band.json` and `_crown.json` (same texture) |
| Llama carpet | `textures/entity/equipment/llama_body/hemp.png` | `textures/entity/llama/decor/hemp.png` |
| Grow Lamp chain | vanilla's `copper_chain` | `textures/block/grow_lamp_chain.png` and `_s` |
| Hemp Shelf, Hemp Harness | yes | not in 1.21.1 |
| The ember *(2.2)* | a `minecraft:composite` with a `minecraft:use_duration` dispatch ([The ember](#the-ember)) | one twin per spliff model, `item/<model>_ember_1` … `_3` (`spliff_indica_ember_1`, `spliff_tinted_ember_2`…), and `item/packed_pipe_ember_1` … `_3`, each the model with `item/spliff_ember_<n>` or `item/pipe_ember_<n>` as its top layer, chosen by overrides on `hempdustry:drawing` 1 and `hempdustry:draw` 0.25, 0.5, 0.75 |
| Stash Jar item *(2.2)* | `items/<jar>.json`: `hempdustry:stash_fill` dispatch, the `hempdustry:stash_piece` tint source, the gift wrap by `minecraft:local_time` | `models/item/<jar>.json` with overrides on `hempdustry:stash_fill` (1–3) and `hempdustry:christmas` (1 on 24–26 December by the player's clock); the gift wrap is in four more models per jar, `item/<jar>_<fill>_gift`, which add `item/stash_jar_gift` as a `#gift` plane; the mod tints the pieces itself |
| UV-C Lamp chain *(2.2)* | vanilla's `copper_chain` | vanilla's `chain` |
| Glowing parts *(2.2)* | `"light_emission"` on the element | the same key, plus `neoforge_data`'s `block_light` and `sky_light` for NeoForge; on Fabric the mod lights the faces drawn with `echo_og_crop_stage7_glow`, `stage11_glow` and `uvc_lamp_tube_on` itself, so a pack that renames those textures loses the glow there |

The tint contract — `layer0` as drawn, `layer1` the load — is the same on both.

**See also:** [Datapacks](Datapacks#model_index) · [Custom Strains](Custom-Strains) · [Stash Jar](Stash-Jar) · [Grow Climate](Grow-Climate) · [Translating](Translating) · [Stability Promise](Stability-Promise)
