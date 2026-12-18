[Home](Home) › Modpacks and data › Modpack Guide

Putting Hempdustry 2 in a modpack: the licence, which jars, and every place the mod hooks into the rest of a pack without a line of code — convention tags, pipes and hoppers, datapack recipes, loot, worldgen, compost and fuel, and quests. For pack makers. Every tag is listed on [Tags](Tags), every setting on [Configuration](Configuration). What 2.2 adds for pack makers: a client file a pack update leaves alone ([Configuration](Configuration)), a switch per kind of loot ([Loot injection](#loot-injection)), game rules and a start-up log line naming what a pack changed ([Server Guide](Server-Guide)), datapack files that may leave out any key ([Datapacks](Datapacks)).

**On this page:** [Can I include it?](#can-i-include-it) · [Jars and dependencies](#jars-and-dependencies) · [Recipe viewers](#recipe-viewers) · [Hooks that need no code](#hooks-that-need-no-code) · [Other mods it works with](#other-mods-it-works-with) · [Farms, harvesters and seasons](#farms-harvesters-and-seasons) · [Pipes, hoppers and dispensers](#pipes-hoppers-and-dispensers) · [Balance](#balance) · [Recipes](#recipes) · [Loot injection](#loot-injection) · [Worldgen](#worldgen) · [Compost, fuel and fire](#compost-fuel-and-fire) · [Quests and advancements](#quests-and-advancements) · [Caveats](#caveats) · [Stability](#stability)

## Can I include it?

**Yes, and the ordinary case is fine, including a pack that earns money.** If your pack lists Hempdustry and the launcher downloads it from the mod's own page (CurseForge today, Modrinth once its listing is live), you have copied nothing and no licence asks anything of you; running it on a server, monetised or not, is the same. Copying the jar into your pack is allowed too: the code and data are AGPL-3.0, the art and music CC BY-NC-SA 4.0, and they ask for credit, share-alike on what you adapt, source for code changes, and permission only for a commercial use of the art and music. The details, and what neither licence covers, are on [About](About).

## Jars and dependencies

| | Fabric | NeoForge |
|---|---|---|
| **Minecraft 26.3** | `hempdustry-fabric-2.2.0+26.3.jar` — Fabric Loader 0.20.1+, Fabric API 0.165.0+26.3 or newer | `hempdustry-neoforge-2.2.0+26.3.jar` — NeoForge 26.3.0.101+ |
| **Minecraft 1.21.11** | `hempdustry-fabric-2.2.0+1.21.11.jar` — Fabric Loader 0.18.2+, Fabric API 0.139.4+1.21.11 or newer | `hempdustry-neoforge-2.2.0+1.21.11.jar` — NeoForge 21.11.45+ |
| **Minecraft 1.21.1** | `hempdustry-fabric-2.2.0+1.21.1.jar` — Fabric Loader 0.16.5+, Fabric API 0.105.0+1.21.1 or newer | `hempdustry-neoforge-2.2.0+1.21.1.jar` — NeoForge 21.1.209+ |
| **Minecraft 26.2** · last build | `hempdustry-fabric-2.1.2+26.2.jar` — Fabric Loader 0.20.1+, Fabric API 0.161.0+26.2 or newer | `hempdustry-neoforge-2.1.2+26.2.jar` — NeoForge 26.2.0.93+ |
| **Minecraft 26.1.2** · last build | `hempdustry-fabric-2.1.2+26.1.2.jar` — Fabric Loader 0.20.1+, Fabric API 0.155.3+26.1.2 or newer | `hempdustry-neoforge-2.1.2+26.1.2.jar` — NeoForge 26.1.2.126+ |

**Minecraft 1.20.1** (last build) runs on Fabric and on **Forge**: `hempdustry-fabric-2.1.2+1.20.1.jar` (Fabric Loader 0.15.11+, Fabric API 0.92.2+1.20.1 or newer) and `hempdustry-forge-2.1.2+1.20.1.jar` (Forge 47.4.0+), with the same content as 1.21.1.

On **Forge** there are also `hempdustry-forge-2.1.0+1.18.2.jar` (Minecraft 1.18.2, Forge 40.3.12+) and `hempdustry-forge-2.1.0+1.16.5.jar` (Minecraft 1.16.5, Forge 36.2.39+), their last builds, made above all to keep Hemp-Craft and GanjaCraft worlds ([Minecraft 1.18.2 and Hemp-Craft](Minecraft-1.18.2-and-Hemp-Craft), [Minecraft 1.16.5 and GanjaCraft](Minecraft-1.16.5-and-GanjaCraft)). This page is written for the newer builds; what differs on those two is under [Caveats](#caveats).

**Only 26.3, 1.21.11 and 1.21.1 still get updates.** 26.2, 26.1.2 and 1.20.1 end with 2.1.2, and 1.18.2 and 1.16.5 with 2.1.0: their files stay up and keep working, but get no more fixes. A new pack is best built on one of the three.

- **One jar, on the client and on the server.** It is required on both; a player without it cannot join.
- **Java 21, or 25 on 26.x** (17 on 1.20.1 and 1.18.2, 8 on 1.16.5). On NeoForge and Forge the mod needs nothing else; on Fabric only Fabric API.
- **26.3, 1.21.11 and 1.21.1 have 2.2**: the eleven new plants, genetics, the Stash Jar, the grow climate. The builds that end with 2.1.2 or 2.1.0 have none of it.
- **Within a version's builds the features are the same**, bar two blocks 1.21.1 and 1.20.1 have no place for, the **Hemp Shelf** (shelves arrived in 1.21.9) and the **Hemp Harness** (the happy ghast arrived in 1.21.6), the few things only 26.x has ([Minecraft 26.x](Minecraft-26.x); 26.1.2 goes without the footbag, powdery mildew and jelly legs, which need 26.2), and what Minecraft 1.18.2 and 1.16.5 cannot hold (listed on their pages). *New in 2.2:* powdery mildew comes to 1.21.11 and 1.21.1 too. Minecraft 1.21.1 has no pale garden, so **White Widow** has no wild plant there and its seeds come from woodland mansion chests alone.
- **Ship a config with `"updateCheck": false`** in its `client` section. Otherwise each player's game asks once on start-up whether a newer Hempdustry exists and says so in chat — an update your players cannot take until you ship it. A file holding just that is enough; the mod fills in the rest (the **For a modpack** preset on the [config builder](https://hempdustry.fun/#config-builder) writes it, along with anything else you want to change):

```json
{
  "client": {
    "updateCheck": false
  }
}
```

## Recipe viewers

Optional, and the mod loads none of its viewer code unless the viewer is there.

| | JEI | REI | EMI |
|---|---|---|---|
| Minecraft 26.3 | yes | yes (on NeoForge, Architectury API 22.0.5 or newer: 22.0.3 stops NeoForge 26.3 from starting) | — |
| Minecraft 26.2 | yes | Fabric only | — |
| Minecraft 26.1.2 | yes | yes (with Architectury API) | — |
| Minecraft 1.21.11 | yes | yes | — (EMI has never been released past 1.21.1) |
| Minecraft 1.21.1 | yes | yes | yes |
| Minecraft 1.20.1 | yes | yes (on Forge, with Architectury and Cloth Config) | yes |
| Minecraft 1.18.2 | yes (JEI 10) | yes (REI 8, with Architectury and Cloth Config) | — |
| Minecraft 1.16.5 | yes (JEI 7) | — | — |

Each shows pages for the Decarboxylator, the Infuser, the cauldron steps (retting and washing), the Hemp Press, dry sifting and the ice-water wash, plus an **In the World** page for what has no recipe behind it (trimming a plant, rubbing charas, cutting a hash bar, the vaporizer's scorched hemp, schwag), information pages for the Grow Pot, Hydro Tray and Grow Lamp, and every packing combination in the ordinary crafting tab. *New in 2.2:* information pages for the **Grow Fan**, **Dehumidifier**, **Hygrometer**, **UV-C Lamp**, the four Stash Jars and the seeds of **Dud Weed**, **Echo OG** and **Maui Wowie** (which no recipe makes), the Stash Jar upgrades in the crafting tab, and the Sifting Box's rates read from its recipes. On Minecraft 1.21.1, EMI shows the same pages.

> **Watch out:** on a **Minecraft 1.21.11 or 26.x** dedicated server, JEI shows the mod's *crafting* recipes only if JEI is installed on the server too — since 1.21.2 a server no longer sends players its recipes. The machine and packing pages show either way. Put JEI in your server pack.

## Hooks that need no code

Add an item or block to one of these tags in a datapack, or with your pack's tag tool, and the mod picks it up.

| Tag | Put in it… | …and |
|---|---|---|
| `#c:fertilizers`, or `#hempdustry:fertilizers` | another mod's fertiliser | it feeds a **Grow Pot** and a **Hydro Tray**, one charge each — an alternative to bone meal, never an upgrade. The mod's own tag already holds Immersive Engineering's fertiliser and Farming for Blockheads' three, which are not in the loader tag (not on 26.2) |
| `#c:sands` | another mod's sand | **Beldía** can be planted on it, and generates on it (through `#hempdustry:beldia_soil`) |
| `#c:tools/knife` | a cooking mod's knife | it cuts a **Hashish Bar** (through `#hempdustry:hash_cutters`, beside every sword) |
| `#c:buckets/milk` | another mod's milk bucket | it can be poured into the **Infuser**, and goes into bhang and Space Cake (through `#hempdustry:milk_buckets`) |
| `#c:tools/shear` | another mod's shears | they trim a hemp plant and rub charas off it |
| `#hempdustry:heat_sources` | a forge, a crucible, a heater | it heats an **Infuser** or a **Hemp Press** standing on it. A block with a lit state must be lit |
| `#hempdustry:grow_lamps` | a modded grow light | it counts as a **Grow Lamp** over a plant |
| `#hempdustry:not_grow_lights` | something bright that should not count | it never lights a plant |
| `#hempdustry:siftable/flower`, `/resinous`, `/trim`, `/kief` | another mod's buds or trim | the **Sifting Box** takes it, at that tag's rate |
| `#hempdustry:hemp_crops` | another mod's hemp plant | creepers are drawn to it, and the trimming advancement counts it |
| `#hempdustry:drawn_to_hemp`, `#hempdustry:drawn_to_stash` | another mod's creeper, or any mob that walks by paths | *New in 2.2.* it wanders into grown hemp fields, or follows the smell of an opened stash, as the creeper does. **A creeper from another mod is not drawn until it is listed**: `{"id": "#c:creepers", "required": false}` takes every mod that files its creepers there |
| `#hempdustry:leaks_the_smell` | a bag or backpack | *New in 2.2.* buds inside it count as loose buds, so creepers notice whoever carries it ([Stash Jar](Stash-Jar#loose-buds-give-you-away)) |
| `#hempdustry:stash_jar_storable` | another mod's buds | *New in 2.2.* a Stash Jar takes them, by hand, hopper or pipe |
| `#hempdustry:fan_passes_through` | a grille, a mesh, a modded fence | *New in 2.2.* a Grow Fan's wind blows through it |
| `#hempdustry:mildew_resistant` | a crop block | *New in 2.2 on 1.21.11 and 1.21.1.* it never catches powdery mildew |

And the other way, the mod files its own items under the convention tags so your other mods' recipes find them: **Hemp Fiber** as `#c:strings`, `#c:fiber_hemp` and `#c:fiber`, every hemp seed as `#c:seeds`, **Hemp Flour** as `#c:flour`, the **Bucket of Hemp Milk** as `#c:milk`, **Toasted Hemp Seeds** as `#c:nuts`, **Hemp Canvas** as `#c:leathers`, the buds and the **Hemp Leaf** as `#c:crops/hemp`, and the **Hemp Brick**, the **Hemp Bale**, hempcrete, the **Bucket of Hemp Milk**, the outfit, the discs and the food under theirs. The full list, and the vanilla tags the mod joins, is on [Tags](Tags).

> **Note:** the dosed edibles are in `#c:foods` on purpose — they are food. A pack's auto-feeder may well feed a player a Space Brownie. Nothing activated is in an ingredient tag, though: Cannabutter is never taken for butter, nor bhang for milk, so another mod's cooking never spends them by accident.

The hemp **Canvas**, the four **outfit** pieces and **Paper** take any fibre in `#c:fiber_hemp`, so Immersive Engineering's hemp fibre works in them too. *Not on 26.2 or 1.20.1, whose recipes take Hemp Fiber itself; and on 26.2 the seed, fibre, flour, milk and nut tags are not filled.*

## Other mods it works with

With these mods in the pack, Hempdustry adds its hemp to them by itself. Each file loads only when its mod is there, so a pack without them sees none of it. Each loads on either loader where that mod exists.

| Mod | What it gets | On |
|---|---|---|
| **Farmer's Delight** (Farmer's Delight Refabricated on Fabric) | the cutting board, with a knife, strips a **Hemp Stem** into 4 **Hemp Fiber** and a **Retted Hemp Stem** into 6, each with a 1 in 4 chance of a stick; two fibre stacked in the grid make 4 of its rope | 26.3, 26.1.2, 1.21.11, 1.21.1 |
| **Silent Gear** (NeoForge) | **Hemp Fiber** is a cord and a binding material | 26.1.2, 1.21.11, 1.21.1 |
| **Bibliocraft** | its cookie jar holds the **Space Cookie** | 26.1.2, 1.21.1 |
| **Forbidden Arcanus** | its magical farmland doubles the buds but not the seeds, as it spares vanilla's seeds | 26.1.2, 1.21.1 |
| **Create** | the mixer makes **Hempcrete** as it is really made: 2 Hemp Stem, 1 limestone and 250 mB of water give 2. The fan's washing rets a Hemp Stem and washes Decarboxylated Hemp. The millstone grinds any hemp seed into Hemp Flour (a 1 in 4 chance of a second). The crusher breaks a Retted Hemp Stem into 6 fibre (half the time 7), and a retted stem goes into cardboard pulp. The saw strips a Hemp Stem into its 4 fibre rather than into planks | 1.21.1; on 1.20.1 the saw alone |
| **Immersive Engineering** | the Garden Cloche grows Purple Kush, Lemon Haze and Beldía; the Squeezer presses any hemp seed into 120 mB of plant oil; the Crusher breaks a Retted Hemp Stem into 6 fibre (half the time 7); its fertiliser feeds a Grow Pot | 1.21.1 |
| **Botany Pots** | grows Purple Kush, Lemon Haze and Beldía | 1.21.1 |
| **Mekanism** | the Crusher turns a bud, a Hemp Leaf or a Hemp Stem into 2 bio fuel. MoreMachine's planting station grows Purple Kush, Lemon Haze or Beldía buds from their seed, with nutrient solution, and gives the seed back four times in five | 1.21.1 |
| **Supplementaries** | three fibre stacked make 3 of its rope, seven fibre around a string make its sack, and the Hemp Stem counts as straw for daub | 1.21.1 |
| **Farming for Blockheads** | its red, green and yellow fertilisers feed a Grow Pot or a Hydro Tray, one charge each, like bone meal | 26.3, 26.1.2, 1.21.11, 1.21.1 |

A **Garden Cloche or a Botany Pot** gives, each cycle, two Hemp Stem, a bud two times in three and a seed one time in four. *Since 2.2* those buds are **Mids**, what an untended field gives most often, and carry no other genetics. The leaves, the trim, the kief, the better tiers and the other strains still need a real plant. A pack writing pot recipes of its own for the new strains can leave out `#hempdustry:field_only_seeds` (White Widow, whose nights are the strain, and Maui Wowie, which lives under the sea).

### New in 2.2

These work on **26.3, 1.21.11 and 1.21.1, on both loaders**, unless the last column says otherwise. Each one is optional: without the other mod, nothing of it loads.

| Mod | What happens | Where it differs |
|---|---|---|
| **Backpacks** (Sophisticated Backpacks, Traveler's Backpack, Nemo's Backpacks, yyz's Backpack) and the **bundle** | buds inside one let the smell out, as loose buds do: creepers notice whoever carries it sooner, worn on the back or held. Any other bag a pack lists in `#hempdustry:leaks_the_smell` does the same | the worn slots read are Curios on NeoForge, Trinkets on Fabric, and Traveler's Backpack's own back slot on both. On 26.3, Trinkets Updated is read on both loaders |
| **Storage with stack upgrades** (drawers, upgraded chests) | a stack of Stash Jars cannot be opened or filled from the inventory; take one jar off the stack to use it. A single jar works as anywhere else | — |
| **Pipes and storage networks** | a Stash Jar tells a pipe how much room each strain has left, so the pipe stops sending a strain the jar would turn away; a network sees each strain in it as its blended stacks ([Stash Jar](Stash-Jar#hoppers-pipes-and-comparators)) | — |
| **Fluid pipes** | a **Dehumidifier**'s condensed water can be pumped out of its tank: one water bottle a level on Fabric, 333 mB a level on NeoForge (a full bucket from three). Nothing can be piped in | — |
| **Carry On** | cannot lift a hemp plant's root out from under the plant (`#carryon:block_blacklist`). A Stash Jar can be carried | — |
| **Terralith**, **Biomes O' Plenty**, **Regions Unexplored** | the new wild plants grow in their matching biomes too: Ditchweed in any biome filed under `#c:is_plains`, Ruderalis in Terralith's taigas, Cherry Wine in its sakura biomes ([Worldgen](#worldgen)) | — |
| **Not Enough Animations**, **Fresh Animations** with its Player Extension | the mod's smoking animations take their style: eased in and out beside Not Enough Animations; beside Fresh Animations' player pack (through Entity Model Features) only the arms and head are the mod's, and the pack keeps the body, legs and breathing. Where either animates a move itself, theirs wins. `animations` in each player's `config/hempdustry-client.json` chooses: `auto` (the default) follows what is installed, `vanilla` keeps the plain style, `off` turns the animations off ([Configuration](Configuration)) | — |
| **Other mods' furnaces** | scorched hemp keeps its chemotype in them too, as it does in vanilla's furnace: each chemotype has a smelting recipe of its own (`hempdustry:scorched_hemp` for THC-dominant, `hempdustry:scorched_hemp_balanced`, `_cbd_dominant`, `_cbg_dominant`, `_cannabinoid_free`), whose written result already carries it | — |
| **Create** | the mixer and the press leave the mod's chemotype crafts alone (`#create:automation_ignore`), so they never make a block or a spliff that loses its chemotype. A deployer smokes a spliff, pipe or bong in one go | on 1.21.1, the Mechanical Crafter makes those crafts and keeps the chemotype |
| **Shears from other mods** | a dispenser holding shears from `#c:tools/shear` that a dispenser already uses trims a hemp plant in front of it, as one holding vanilla's shears does | — |
| **Serene Seasons** | hemp rests in winter and grows in spring, summer and autumn, as vanilla's crops do; **Ruderalis**, **Warped Kush**, **Crimson Weed** and **Ender Haze** grow all year. Out of season a plant waits rather than breaking, and the seeds' tooltips name their seasons. Glass overhead keeps it growing, by Serene Seasons' own greenhouse rule | — |
| **Jade**, **WTHIT** | a line under the crosshair on a hemp plant gives its air and humidity, and whether it has powdery mildew ([Grow Climate](Grow-Climate#seeing-it-in-the-game)); their own settings list it as *Grow Climate*, to turn it off | sulfur, and so the *Sulfured* line, is on 26.3 alone |
| **Refined Storage** | a crafting pattern in fuzzy mode keeps the chemotype of what it was recorded with | 1.21.1 only |
| **Functional Storage** | its drawers refuse the **Hashish Bar**, **Filtered Hashish Bar**, **Block of Hemp Leaves** and **Charas Ball**: a compacting drawer split them into loose pieces and lost their chemotype and tier. The loose pieces still go in | 1.21.1 only |
| **KubeJS** | recipe schemas for the new types: `hempdustry:sifting` and the stamped crafts | 1.21.1 only |

**A bud made outside a plant** (a pack's planter or pot recipe, a quest reward, a loot table, `/give`) carries no genetics, and from 2.2 a bud with nothing written on it reads as a **Dank** bud of the Mid band with average resin (Beldía's as very rich), so buds from before 2.2 keep their worth. That is better than an untended field, which gives about two Mids in three. A recipe that should give what a plain plant gives writes the tier on its result:

```json
"result": { "id": "hempdustry:indica_buds", "count": 1, "components": { "hempdustry:bud_tier": "mids" } }
```

**Storage networks.** From 2.2 a bud carries its tier, potency band and resin step, so one strain's buds can be many item types: 4 tiers × 4 bands × 5 resin steps, and a field easily gives 20 or more of them, where an Applied Energistics 2 cell holds 63 types. Nothing merges them outside a Stash Jar. In a jar each strain's buds are one entry, tier, band and resin levelled together, so a **storage bus on a Diamond or Netherite Stash Jar** shows the network one item type per strain (schwag one per chemotype). The Netherite jar's 16 slots make it the bulk buffer: route buds into it, and take blended ones out.

## Farms, harvesters and seasons

- **A tall plant stays whole.** Hemp is two or three blocks tall, and every block of it answers for the whole plant: a harvester that takes ripe crops waits until the whole plant is ripe; whatever breaks any block of it — a farmer, a harvester, a piston, water, an explosion — brings all of it down and the harvest drops once; bone meal, fertilisers and growth soils grow it from its root, trims and light record kept; a replanting harvester or right-click harvest starts a fresh seedling: untrimmed, free of mildew, and with its genes rolled again. [Growing Hemp](Growing-Hemp#harvesting) has the plant's own rules.
- **Farmer villagers** pick up Purple Kush and Lemon Haze seeds, and *since 2.2* Industrial Hemp, Cherry Wine, White Widow and Dud Weed seeds, and farm them as they do wheat, on every version and loader but 1.18.2 and 1.16.5. The plants that never grow on farmland (Beldía, and the Nether, End, sculk and sea strains) they leave alone.
- **Season and growth mods.** On NeoForge, and on Forge for 1.20.1, hemp grows through the loader's crop-growth events as vanilla crops do there, so a season mod can slow it or stop it. On every loader the config's `cropGrowthMultiplier` scales it ([Configuration](Configuration)). *New in 2.2:* with **Serene Seasons**, hemp keeps vanilla's crop seasons, and Ruderalis, Warped Kush, Crimson Weed and Ender Haze grow all year (see [Other mods it works with](#new-in-22)). Out of season a plant waits instead of breaking.
- **On Minecraft 26.x**, any soil another mod puts in Minecraft's crop tags takes hemp seeds ([Minecraft 26.x](Minecraft-26.x#hemp-on-other-mods-farmland)).

## Pipes, hoppers and dispensers

The machines are ordinary sided containers: a hopper, a pipe or a storage network sees the same slots from the same faces. That holds on every loader — Fabric's item transfer reaches every container on its own, and on NeoForge the mod registers each of its machines with NeoForge's item capability, sided the same way.

| Machine | Goes in | Comes out |
|---|---|---|
| <img src="images/icons/decarboxylator.png" width="32" height="32" alt=""> **Decarboxylator** | **top:** the three trays (anything a `hempdustry:decarboxylating` recipe takes) · **sides:** fuel | **bottom:** the decarboxylated hemp from its outputs, first to third (*since 2.2* each tray has one of its own), and an empty bucket left by a lava bucket — like a furnace |
| <img src="images/icons/infuser.png" width="32" height="32" alt=""> **Infuser** | **top and sides:** hemp — decarboxylated, washed or scorched — into its hemp slots (*since 2.2* four, a 2×2 grid). **Milk only by hand or by dispenser**: a dispenser facing the tub pours a milk bucket in and keeps the empty | **the spout:** once a batch reaches the best grade it can, the tub pours the Cannabutter into whatever its spout faces — a chest, a hopper, a barrel, any storage block a pipe mod adds, or a chest or hopper minecart. No hopper can sit under it (that is where the heat goes) |
| <img src="images/icons/hemp_press.png" width="32" height="32" alt=""> **Hemp Press** | **top and sides:** anything a `hempdustry:pressing` recipe takes | **the back:** one item every 8 ticks into whatever stands behind it — a chest, a hopper, any storage, an inventory minecart, or a second press, which presses it on (bubble hash to rosin, unattended). With nothing behind it, the output stays inside |
| <img src="images/icons/sifting_box.png" width="32" height="32" alt=""> **Sifting Box** | by hand only | by hand only |
| <img src="images/icons/grow_pot.png" width="32" height="32" alt=""> **Grow Pot**, **Hydro Tray** | a dispenser waters a pot with a water bottle and fills a tray with a water bucket; a dispenser of bone meal feeds either | — |
| <img src="images/icons/stash_jar.png" width="32" height="32" alt=""> **Stash Jar** | *New in 2.2.* **any side:** buds and schwag (`#hempdustry:stash_jar_storable`), as far as each strain has room | **any side:** newest strain first, best buds first, as an empty hand takes them. A comparator reads how full it is ([Stash Jar](Stash-Jar#hoppers-pipes-and-comparators)) |
| <img src="images/icons/dehumidifier.png" width="32" height="32" alt=""> **Dehumidifier** | — | *New in 2.2.* its water, to a fluid pipe ([above](#new-in-22)) |

A comparator behind the Infuser reads 0 once a batch is collected, so a redstone loop can refill it with milk on its own. The dispenser pour works for vanilla milk and hemp milk; another mod's milk is poured by hand.

## Balance

Three layers, from the broadest to the finest:

1. **The config** — server-wide multipliers, caps and switches: effect strength and length, cooldowns, green-outs, growth and machine speed, the Infuser's clocks, the loot injection. It has the last word over everything below. [Configuration](Configuration).
2. **Datapack data**, read when the world opens (a change needs a restart):
   - **strains** — what each one does when smoked, its colour, its seeds and buds: `data/<namespace>/hempdustry/strain/<id>.json`. Hash, rosin and charas are strains too;
   - **devices** — each smokeable's duration, cooldown, cough and nausea odds and bowl: `data/hempdustry/hempdustry/device/` (`wooden_pipe`, `bong`, `vaporizer`, `spliff`);
   - **edibles** — onsets, durations and effects per tier: `data/hempdustry/hempdustry/edible/default.json`;
   - **green-outs** — odds per dose, the spins, the full green-out, the lockout: `data/hempdustry/hempdustry/green_out/default.json`;
   - *new in 2.2:* **the grow climate** — powdery mildew's odds, the Grow Fan's lane, the Dehumidifier's reach, the plant-stress odds: `data/hempdustry/hempdustry/grow_climate/default.json`;
   - *new in 2.2:* **genetics** — what each bud tier, potency band, resin step and resistance step is worth: `data/hempdustry/hempdustry/genetics/default.json`;
   - *new in 2.2:* **terpenes** — each terpene's colour and name: `data/<namespace>/hempdustry/terpene/<id>.json`.

   The grow climate and genetics files may leave out any key, so a pack writes only the numbers it changes ([Datapacks](Datapacks#grow-climate)).

   Formats on [Datapacks](Datapacks) and [Recipes, Loot and Worldgen](Recipes-Loot-and-Worldgen); a walk-through on [Custom Strains](Custom-Strains).
3. **Recipes, loot tables and tags** — ordinary datapack files, re-read by `/reload`.

Not reachable without code: each strain's base growth speed, the machines' base times (the config scales both), and the cauldron's yields. *Since 2.2* the Sifting Box's rates are recipes ([below](#recipes)).

## Recipes

Every recipe is a datapack recipe in `data/hempdustry/recipe/`, so KubeJS, CraftTweaker or a plain datapack can add, remove or replace any of them by id or by type. On 1.21.1 and 26.1.2, KubeJS's `replaceInput` and `replaceOutput` also reach inside the mod's own recipe types — the Decarboxylator, the Infuser, the Hemp Press, and the infused and bucket-carrying grid recipes — and on 26.1.2 so do KubeGroovy's.

| Type | What it is | Fields |
|---|---|---|
| `hempdustry:decarboxylating` | one Decarboxylator input — one file per input, in `recipe/decarboxylating/` | `ingredient`, `result` |
| `hempdustry:infusing` | the whole Infuser tub, one file (`recipe/infusing.json`) | `container`, `hemp`, `washed_hemp`, optional `scorched_hemp`, `result` |
| `hempdustry:pressing` | one Hemp Press input — `recipe/pressing/` | `ingredient`, `result` |
| `hempdustry:infused_shaped`, `hempdustry:infused_shapeless` | crafting that carries the Cannabutter's strength and quality onto the edible | as vanilla's shaped and shapeless, plus `offset` (the edible's potency against the butter's) |
| `hempdustry:container_carried` | shapeless crafting where the bucket goes into the result instead of coming back (hemp milk, bhang) | as vanilla's shapeless |
| `hempdustry:packing` | packing a pipe, a bong or the vaporizer; every combination comes from the strain and device data, so there is nothing to edit in it | `category` only |
| `hempdustry:sifting` | *New in 2.2.* one Sifting Box input and its rate — `recipe/sifting/` | `ingredient`, `screen` (`plant` or `kief`), `levels`, optional `resin_levels` ([Recipes, Loot and Worldgen](Recipes-Loot-and-Worldgen#sifting)) |
| `hempdustry:stamped_shaped`, `hempdustry:stamped_shapeless` | *New in 2.2.* crafting over hemp matter that carries a chemotype (leaves, schwag, hash): it matches only when every piece shares one chemotype, and the result carries it | as vanilla's shaped and shapeless |
| `hempdustry:stamped_smelting` | *New in 2.2.* smelting whose result keeps the chemotype of what burned (scorched hemp). Every furnace takes it as smelting | as vanilla's smelting, plus an optional `chemotype` that narrows the ingredient to that chemotype |
| `hempdustry:stash_jar_upgrade` | *New in 2.2.* the gold and diamond Stash Jar upgrades in the grid, the jar's buds carried over; written by the mod, nothing to edit in it | none |

Spliffs are ordinary `minecraft:crafting_shaped` recipes whose result carries a `hempdustry:smoke_contents` component. The machines measure strength and quality themselves; neither is part of a recipe.

**Not recipes, so not in any recipe tool:** the cauldron's retting and washing, trimming and charas, cutting a hash bar, and what the vaporizer hands back. JEI and REI still show all of them.

### A pack without smoking or edibles

For a pack that wants hemp as a crop and a building material and nothing to smoke or eat, `effects.enabled: false` already takes every effect away. To take the items out of reach as well, drop these recipes. Every id below is a recipe the 2.2 build ships.

| What | Recipe ids |
|---|---|
| the 20 smoking devices: every bong, the pipe, the vaporizer | `hempdustry:black_bong`, `hempdustry:blue_bong`, `hempdustry:bong`, `hempdustry:brown_bong`, `hempdustry:cyan_bong`, `hempdustry:gray_bong`, `hempdustry:green_bong`, `hempdustry:light_blue_bong`, `hempdustry:light_gray_bong`, `hempdustry:lime_bong`, `hempdustry:magenta_bong`, `hempdustry:orange_bong`, `hempdustry:pink_bong`, `hempdustry:purple_bong`, `hempdustry:red_bong`, `hempdustry:tinted_bong`, `hempdustry:vaporizer`, `hempdustry:white_bong`, `hempdustry:wooden_pipe`, `hempdustry:yellow_bong` |
| packing a pipe, a bong or the vaporizer | `hempdustry:packing` |
| the 111 spliff recipes | every `hempdustry:spliff_…` (listed below) |
| the 36 moon rock recipes | every `hempdustry:moon_rock_…` (listed below) |
| the edibles | `hempdustry:bhang_bucket`, `hempdustry:cannabutter_toast`, `hempdustry:dawamesk`, `hempdustry:space_brownie`, `hempdustry:space_cake`, `hempdustry:space_cookie` |
| cannabutter, the Infuser's only recipe | `hempdustry:infusing` |

<details><summary>Every spliff and moon rock recipe id</summary>

```
hempdustry:spliff_beldia_1
hempdustry:spliff_beldia_2
hempdustry:spliff_beldia_3
hempdustry:spliff_beldia_with_charas_2
hempdustry:spliff_beldia_with_charas_3
hempdustry:spliff_beldia_with_filtered_hashish_2
hempdustry:spliff_beldia_with_filtered_hashish_3
hempdustry:spliff_beldia_with_hashish_2
hempdustry:spliff_beldia_with_hashish_3
hempdustry:spliff_cherry_wine_1
hempdustry:spliff_cherry_wine_2
hempdustry:spliff_cherry_wine_3
hempdustry:spliff_cherry_wine_with_charas_2
hempdustry:spliff_cherry_wine_with_charas_3
hempdustry:spliff_cherry_wine_with_filtered_hashish_2
hempdustry:spliff_cherry_wine_with_filtered_hashish_3
hempdustry:spliff_cherry_wine_with_hashish_2
hempdustry:spliff_cherry_wine_with_hashish_3
hempdustry:spliff_crimson_1
hempdustry:spliff_crimson_2
hempdustry:spliff_crimson_3
hempdustry:spliff_crimson_with_charas_2
hempdustry:spliff_crimson_with_charas_3
hempdustry:spliff_crimson_with_filtered_hashish_2
hempdustry:spliff_crimson_with_filtered_hashish_3
hempdustry:spliff_crimson_with_hashish_2
hempdustry:spliff_crimson_with_hashish_3
hempdustry:spliff_dud_weed_1
hempdustry:spliff_dud_weed_2
hempdustry:spliff_dud_weed_3
hempdustry:spliff_dud_weed_with_charas_2
hempdustry:spliff_dud_weed_with_charas_3
hempdustry:spliff_dud_weed_with_filtered_hashish_2
hempdustry:spliff_dud_weed_with_filtered_hashish_3
hempdustry:spliff_dud_weed_with_hashish_2
hempdustry:spliff_dud_weed_with_hashish_3
hempdustry:spliff_echo_og_1
hempdustry:spliff_echo_og_2
hempdustry:spliff_echo_og_3
hempdustry:spliff_echo_og_with_charas_2
hempdustry:spliff_echo_og_with_charas_3
hempdustry:spliff_echo_og_with_filtered_hashish_2
hempdustry:spliff_echo_og_with_filtered_hashish_3
hempdustry:spliff_echo_og_with_hashish_2
hempdustry:spliff_echo_og_with_hashish_3
hempdustry:spliff_ender_haze_1
hempdustry:spliff_ender_haze_2
hempdustry:spliff_ender_haze_3
hempdustry:spliff_ender_haze_with_charas_2
hempdustry:spliff_ender_haze_with_charas_3
hempdustry:spliff_ender_haze_with_filtered_hashish_2
hempdustry:spliff_ender_haze_with_filtered_hashish_3
hempdustry:spliff_ender_haze_with_hashish_2
hempdustry:spliff_ender_haze_with_hashish_3
hempdustry:spliff_indica_1
hempdustry:spliff_indica_2
hempdustry:spliff_indica_3
hempdustry:spliff_indica_with_charas_2
hempdustry:spliff_indica_with_charas_3
hempdustry:spliff_indica_with_filtered_hashish_2
hempdustry:spliff_indica_with_filtered_hashish_3
hempdustry:spliff_indica_with_hashish_2
hempdustry:spliff_indica_with_hashish_3
hempdustry:spliff_maui_wowie_1
hempdustry:spliff_maui_wowie_2
hempdustry:spliff_maui_wowie_3
hempdustry:spliff_maui_wowie_with_charas_2
hempdustry:spliff_maui_wowie_with_charas_3
hempdustry:spliff_maui_wowie_with_filtered_hashish_2
hempdustry:spliff_maui_wowie_with_filtered_hashish_3
hempdustry:spliff_maui_wowie_with_hashish_2
hempdustry:spliff_maui_wowie_with_hashish_3
hempdustry:spliff_ruderalis_1
hempdustry:spliff_ruderalis_2
hempdustry:spliff_ruderalis_3
hempdustry:spliff_ruderalis_with_charas_2
hempdustry:spliff_ruderalis_with_charas_3
hempdustry:spliff_ruderalis_with_filtered_hashish_2
hempdustry:spliff_ruderalis_with_filtered_hashish_3
hempdustry:spliff_ruderalis_with_hashish_2
hempdustry:spliff_ruderalis_with_hashish_3
hempdustry:spliff_sativa_1
hempdustry:spliff_sativa_2
hempdustry:spliff_sativa_3
hempdustry:spliff_sativa_with_charas_2
hempdustry:spliff_sativa_with_charas_3
hempdustry:spliff_sativa_with_filtered_hashish_2
hempdustry:spliff_sativa_with_filtered_hashish_3
hempdustry:spliff_sativa_with_hashish_2
hempdustry:spliff_sativa_with_hashish_3
hempdustry:spliff_schwag_1
hempdustry:spliff_schwag_2
hempdustry:spliff_schwag_3
hempdustry:spliff_warped_kush_1
hempdustry:spliff_warped_kush_2
hempdustry:spliff_warped_kush_3
hempdustry:spliff_warped_kush_with_charas_2
hempdustry:spliff_warped_kush_with_charas_3
hempdustry:spliff_warped_kush_with_filtered_hashish_2
hempdustry:spliff_warped_kush_with_filtered_hashish_3
hempdustry:spliff_warped_kush_with_hashish_2
hempdustry:spliff_warped_kush_with_hashish_3
hempdustry:spliff_white_widow_1
hempdustry:spliff_white_widow_2
hempdustry:spliff_white_widow_3
hempdustry:spliff_white_widow_with_charas_2
hempdustry:spliff_white_widow_with_charas_3
hempdustry:spliff_white_widow_with_filtered_hashish_2
hempdustry:spliff_white_widow_with_filtered_hashish_3
hempdustry:spliff_white_widow_with_hashish_2
hempdustry:spliff_white_widow_with_hashish_3
hempdustry:moon_rock_beldia_charas
hempdustry:moon_rock_beldia_filtered_hashish
hempdustry:moon_rock_beldia_hashish
hempdustry:moon_rock_cherry_wine_charas
hempdustry:moon_rock_cherry_wine_filtered_hashish
hempdustry:moon_rock_cherry_wine_hashish
hempdustry:moon_rock_crimson_charas
hempdustry:moon_rock_crimson_filtered_hashish
hempdustry:moon_rock_crimson_hashish
hempdustry:moon_rock_dud_weed_charas
hempdustry:moon_rock_dud_weed_filtered_hashish
hempdustry:moon_rock_dud_weed_hashish
hempdustry:moon_rock_echo_og_charas
hempdustry:moon_rock_echo_og_filtered_hashish
hempdustry:moon_rock_echo_og_hashish
hempdustry:moon_rock_ender_haze_charas
hempdustry:moon_rock_ender_haze_filtered_hashish
hempdustry:moon_rock_ender_haze_hashish
hempdustry:moon_rock_indica_charas
hempdustry:moon_rock_indica_filtered_hashish
hempdustry:moon_rock_indica_hashish
hempdustry:moon_rock_maui_wowie_charas
hempdustry:moon_rock_maui_wowie_filtered_hashish
hempdustry:moon_rock_maui_wowie_hashish
hempdustry:moon_rock_ruderalis_charas
hempdustry:moon_rock_ruderalis_filtered_hashish
hempdustry:moon_rock_ruderalis_hashish
hempdustry:moon_rock_sativa_charas
hempdustry:moon_rock_sativa_filtered_hashish
hempdustry:moon_rock_sativa_hashish
hempdustry:moon_rock_warped_kush_charas
hempdustry:moon_rock_warped_kush_filtered_hashish
hempdustry:moon_rock_warped_kush_hashish
hempdustry:moon_rock_white_widow_charas
hempdustry:moon_rock_white_widow_filtered_hashish
hempdustry:moon_rock_white_widow_hashish
```

</details>

**How to drop one with a datapack:** recipes are ordinary datapack files, `data/hempdustry/recipe/<path>.json`. Copy the mod's file to the same path in your datapack and add both loaders' "never load" conditions to it, beside its `type`; one file then works on Fabric and NeoForge:

```json
  "fabric:load_conditions": [
    { "condition": "fabric:not", "value": { "condition": "fabric:true" } }
  ],
  "neoforge:conditions": [
    { "type": "neoforge:false" }
  ],
```

On a Minecraft version KubeJS runs on, `ServerEvents.recipes(event => event.remove({ id: 'hempdustry:wooden_pipe' }))` does the same per id.

What stays: plants still grow and drop buds, the Sifting Box, the Hemp Press and the Stash Jar still work, and buds and hash do nothing with effects off. With cannabutter gone, the Decarboxylator and the Infuser have nothing left to make; drop `hempdustry:decarboxylator` and `hempdustry:infuser` too if you would rather not show them. The advancements about smoking and edibles can then no longer be earned.

A mod can also refuse any single hit before anything is spent, to make smoking depend on a region, a rank or a dimension: on Fabric the `HempdustryEvents.ALLOW_SMOKE` callback, on NeoForge `AllowSmokeEvent` ([Addon Development](Addon-Development#the-addon-events)). KubeJS has no build for Minecraft 26.3, so there a small addon mod does it.

## Loot injection

On top of vanilla's loot tables the mod adds a little hemp where people kept it. Each *chance* below is scaled by `loot.chanceMultiplier`; each *weight* goes into vanilla's own pool beside its entries and is left alone. `loot.enabled: false` removes all of it, and *since 2.2* each kind has a switch of its own under `loot` (the last column; [Configuration](Configuration)).

| Table | Adds | Rate | Switch |
|---|---|---|---|
| `blocks/tall_grass`, `blocks/large_fern` | 1 hemp seed — not with shears; Fortune adds more, as for wheat seeds | 1% (chance) | `grassSeeds` |
| `chests/shipwreck_supply`, `chests/simple_dungeon`, `chests/abandoned_mineshaft`, `chests/woodland_mansion`, `chests/pillager_outpost` | 1–3 hemp seeds | 30% (chance) | `chestSeeds` |
| `chests/village/village_plains_house`, `chests/village/village_taiga_house` | 1–3 hemp seeds | 10% (chance) | `chestSeeds` |
| `chests/desert_pyramid` | 1–3 Beldía seeds | 20% (chance) | `chestSeeds` |
| `chests/village/village_desert_house` | 1–3 Beldía seeds | 10% (chance) | `chestSeeds` |
| `archaeology/desert_well`, `archaeology/desert_pyramid` | Beldía seeds, from brushing | weight 1, about one brush in nine | `archaeologySeeds` |
| `chests/shipwreck_supply` | 1–4 **Hemp Fiber** or 1–3 **Hemp Canvas** (3 to 1) | 45% (chance) | `shipwreckFiber` |
| `chests/shipwreck_supply` | 1–4 **Schwag** | 20% (chance) | `chestBuds` |
| `chests/village/village_fisher` | 1–3 **Toasted Hemp Seeds** | weight 2 | `fisherBait` |
| `gameplay/fishing/junk` | Hemp Fiber | weight 5, string's own | `fishingJunk` |
| `chests/simple_dungeon`, `chests/woodland_mansion` | one of the two music discs | 12% (chance) | `discs` |
| *New in 2.2* | | | |
| `chests/shipwreck_supply` | 1–3 **Industrial Hemp Seeds** | 25% (chance) | `chestSeeds` |
| `chests/shipwreck_supply` | 1–2 **Dud Weed Seeds** | 10% (chance) | `chestSeeds` |
| `chests/woodland_mansion` | 1–3 **White Widow Seeds** | 30% (chance) | `chestSeeds` |
| `chests/abandoned_camp_common_chest` (26.3 only) | 1–3 White Widow seeds in a pale garden, 1–3 Cherry Wine seeds in a cherry grove | 30% (chance) each | `chestSeeds` |
| `chests/nether_bridge`, `chests/bastion_other` | 1–3 **Warped Kush Seeds** | 30% (chance) | `chestSeeds` |
| `gameplay/piglin_bartering` | 1–3 Warped Kush Seeds | weight 10 | `barterSeeds` |
| `chests/bastion_treasure` | 1–3 **Warped Kush Buds** | 50% (chance) | `chestBuds` |
| `chests/bastion_hoglin_stable` | 1–3 **Crimson Weed Seeds** | 22% (chance) | `chestSeeds` |
| `archaeology/trail_ruins_common` | **Ruderalis Seeds**, from brushing | weight 1 | `archaeologySeeds` |
| `gameplay/sniffer_digging` | 1 Ruderalis seed | 25% (chance) | `archaeologySeeds` |
| `chests/end_city_treasure` | 1–3 **Ender Haze Seeds** | 19% (chance) | `chestSeeds` |
| `chests/ancient_city` | 1–3 **Echo OG Buds**, each with genetics of its own | 20% (chance) | `chestBuds` |
| `chests/ancient_city_ice_box` | 2–4 **Echo OG Seeds** | 50% (chance) | `chestSeeds` |
| `chests/underwater_ruin_small`, `chests/underwater_ruin_big` | 1–3 **Maui Wowie Seeds**, in a ruin in a biome of `#hempdustry:maui_wowie_gen` | 25% (chance) | `chestSeeds` |
| `archaeology/ocean_ruin_warm` | Maui Wowie Seeds, from brushing | weight 2 | `archaeologySeeds` |
| `chests/buried_treasure` | 1–3 **Maui Wowie Buds** | 25% (chance) | `chestBuds` |

All table ids are `minecraft:`. Seeds in grass come from Purple Kush and Lemon Haze; seeds in the general chests and village houses from those and Cherry Wine; a datapack strain's seeds join both at equal odds. Every other strain is found only where it belongs, in the rows above.

> **NeoForge.** Each addition a chance decides is a pool of its own, named by its kind: `hempdustry:grass_seeds`, `hempdustry:seeds`, `hempdustry:desert_seeds`, `hempdustry:fibre`, `hempdustry:schwag`, `hempdustry:discs`, `hempdustry:buds` and so on. *Since 2.2* the names stay the same whichever switches are off; 2.1 numbered its pools (`hempdustry:added_0`, `added_1`…), and a number moved when a switch removed an earlier pool. A loot-editing script that named the old numbers names the new pools instead ([Stability Promise](Stability-Promise#if-a-frozen-thing-ever-had-to-move)).


**The rules:**

- **A chest a datapack replaces is left exactly as its author wrote it.** The mod adds to a table only when the copy in use comes with the game, with one of Mojang's experiment packs or with a mod. A datapack in a world's `datapacks` folder that overrides `chests/desert_pyramid` gets no Beldía.
- **The Villager Trade Rebalance experiment** replaces five chests with its own copies. Since 2.1 those copies count as the game's, so the desert temple, mineshaft and outpost chests keep the mod's loot with the experiment on, on both loaders.
- **Creepers dropping the discs is not injection.** The discs are in vanilla's `#minecraft:creeper_drop_music_discs` tag. Tags only add up, so to stop it a datapack replaces that tag (`"replace": true`) with vanilla's twelve discs alone.
- **The mod's own blocks** drop from ordinary loot tables in `data/hempdustry/loot_table/`, which a datapack can override like any other. A crop's buds turning to schwag is a loot entry of the mod's own, `hempdustry:spoiling` ([Datapacks](Datapacks)).
- Changes apply when loot tables are rebuilt: `/hempdustry reload`, then `/reload`.

## Worldgen

Wild hemp is placed by biome tag on both loaders. Edit a tag to move a plant; empty it (`"replace": true` with no values) to stop it generating. Changes need a restart and apply only to newly generated chunks. Removing a wild plant can leave a strain's seeds to loot alone; with the [loot switches](Configuration) off as well, that strain may not be had in survival at all.

| Wild plant | Biome tag | Vanilla biomes in it |
|---|---|---|
| **Wild Purple Kush** | `#hempdustry:indica_flower_gen` | plains, jungle, sparse jungle, bamboo jungle, swamp, mangrove swamp, and `#c:is_jungle`, `#c:is_swamp` |
| Wild Purple Kush, underground | `#hempdustry:indica_flower_gen_cave` | lush caves |
| **Wild Lemon Haze** | `#hempdustry:sativa_flower_gen` | savanna, savanna plateau, windswept savanna, sunflower plains, and `#c:is_savanna` |
| Wild Lemon Haze, thinner | `#hempdustry:sativa_flower_gen_sparse` | wooded badlands |
| Wild Lemon Haze, rarest | `#hempdustry:sativa_flower_gen_rare` | badlands, eroded badlands |
| Beldía (a ripe crop on sand by water) | `#hempdustry:beldia_gen` | `#c:is_desert` |
| *New in 2.2* | | |
| **Ditchweed**, Industrial Hemp gone feral | `#hempdustry:ditchweed_gen` | plains, sunflower plains, river, and `#c:is_plains` |
| Ruderalis (a ripe crop) | `#hempdustry:ruderalis_gen` | taiga |
| Ruderalis, more often | `#hempdustry:ruderalis_snowy_gen` | snowy taiga |
| Warped Kush (a ripe crop) | `#hempdustry:warped_kush_gen` | warped forest |
| Crimson Weed (a ripe crop, hanging from nether wart blocks) | `#hempdustry:crimson_gen` | crimson forest |
| Ender Haze (a ripe crop) | `#hempdustry:ender_haze_gen` | `#c:is_outer_end_island` |
| **Wild Cherry Wine** | `#hempdustry:cherry_wine_gen` | cherry grove |
| **Wild White Widow** | `#hempdustry:white_widow_gen` | pale garden (none on Minecraft 1.21.1, which has no pale garden) |
| Echo OG (a ripe crop on sculk) | `#hempdustry:echo_og_gen` | deep dark, and only inside a structure of `#hempdustry:echo_og_structures` (the Ancient City) |
| **Wild Maui Wowie**, under water | `#hempdustry:maui_wowie_gen` | warm ocean, lukewarm ocean, deep lukewarm ocean |


The tags already name, as optional entries, matching biomes from Biomes O' Plenty, Regions Unexplored and Terralith; [Tags](Tags) lists them. Beldía grows on `#hempdustry:beldia_soil`, and its patch checks every plant against `#hempdustry:beldia_gen` (the placement modifier `hempdustry:in_beldia_biome`), because a patch spreads past the edge of its biome. *New in 2.2:* Echo OG's patch checks each plant with the placement modifier `hempdustry:in_structure` (`{"type": "hempdustry:in_structure", "structures": "#hempdustry:echo_og_structures"}`), so a pack adds its own deep-dark ruin to that structure tag and its biome to `#hempdustry:echo_og_gen`. The new plants also stand on soil tags of their own: `#hempdustry:ender_haze_soil`, `#hempdustry:echo_og_soil`, `#hempdustry:maui_wowie_soil`, and Crimson Weed hangs from `#hempdustry:crimson_canopy` ([Tags](Tags#block-tags)).

The placed features are `hempdustry:indica_placed`, `indica_cave_placed`, `sativa_placed`, `sativa_sparse_placed`, `sativa_rare_placed` and `beldia_placed`, and *since 2.2* `ditchweed_placed`, `ruderalis_placed`, `ruderalis_snowy_placed`, `warped_kush_placed`, `crimson_placed`, `ender_haze_placed`, `cherry_wine_placed`, `white_widow_placed`, `echo_og_placed` and `maui_wowie_placed`, sixteen in all, in `data/hempdustry/worldgen/`; override one to change how often a plant appears.

> **NeoForge.** The features are added to biomes by biome modifiers, one per placed feature (sixteen since 2.2), under `data/hempdustry/neoforge/biome_modifier/` (`indica_placed.json` and so on), each of type `neoforge:add_features` reading the same biome tag as above. A datapack can override one there — `{"type": "neoforge:none"}` switches it off. On Fabric the same work is done in code, and the biome tags are the hook.

## Compost, fuel and fire

| | Fabric | NeoForge |
|---|---|---|
| Compost chances | set in code | data map `data/neoforge/data_maps/item/compostables.json` — a datapack can change it |
| Furnace fuel | set in code | data map `data/neoforge/data_maps/item/furnace_fuels.json` — a datapack can change it |
| Flammability | set in code | set in code |

That is Minecraft 1.21.11, 1.21.1 and 26.2. **On Minecraft 26.3** compost and fuel are part of each item, and the numbers are datapack entries on both loaders, in `data/hempdustry/context_int_provider/cooking/time_<ticks>.json` and `compostable/chance_<percent>.json`; each entry serves every Hempdustry item with that value ([Minecraft 26.x](Minecraft-26.x#for-servers-and-pack-makers)).

The numbers are the same on both loaders and every version. The hemp wood set — planks, stairs, slabs, doors, signs, the shelf, the parquet — is never fuel, like crimson and warped, because it is in vanilla's `#minecraft:non_flammable_wood`.

<details><summary>The compost chances and burn times</summary>

**Compost:** Hemp Brick 5% · the seeds of every strain, Hemp Fiber, Hempcrete, Hemp Leaf, Scorched Hemp 30% · Hemp Canvas, Hemp Stem, Retted Hemp Stem, the buds of every strain, Schwag, Decarboxylated Hemp, Washed Decarboxylated Hemp, the four outfit pieces, Block of Hemp Leaves 50% · Wild Purple Kush, Wild Lemon Haze, and *since 2.2* Ditchweed, Wild Cherry Wine, Wild White Widow, Wild Maui Wowie 65% · Hemp Bale, Block of Hempcrete Powder 85%.

**Fuel** (ticks; 200 smelts one item): Hemp Stem, Retted Hemp Stem and Hempcrete 50 · Hemp Wool 100 · the outfit, head to foot, 250 · 400 · 350 · 200 · Hemp Bale 450. The Block of Hempcrete Powder is no fuel, like vanilla's concrete powder.

</details>

## Quests and advancements

- **Advancements:** the mod has a full tab of its own (root `hempdustry:hempdustry`), a few of them hidden, and *since 2.2* a second tab for the strains (root `hempdustry:strain_gauge`). A quest mod such as FTB Quests can use them as advancement tasks; ids are on [Advancements](Advancements).
- **Triggers for your own advancements:** `hempdustry:smoke` (a hit, filterable by item and by strain) and `hempdustry:harvest_hemp` (a harvest, filterable by the light the plant grew under and the block it grew on), and *since 2.2* `hempdustry:edible_kicks_in` (an edible's first effect landing; `cbd_dominant` narrows it to a CBD-dominant one) and `hempdustry:hush_avoided_vibration` (vanilla's `avoid_vibration` for a vibration Hush silenced). *Also new in 2.2*, the item predicate `hempdustry:stash_contents` reads what a Stash Jar holds, in the shape of vanilla's `minecraft:bundle_contents`. Their fields are on [Datapacks](Datapacks).
- **Vanilla triggers with the mod's tags** work too — for example `minecraft:consume_item` with `#hempdustry:edibles`, or `minecraft:inventory_changed` with `#hempdustry:hemp_seeds`.
- **In code:** four addon events (a hit about to happen, a hit, an edible eaten, a batch of Cannabutter collected) on both loaders — [Addon Development](Addon-Development).

## Caveats

- **Strains and the balance data need a restart.** `/reload` does not re-read them.
- **A world is not promised to move between Fabric and NeoForge.** The mod keeps its own data the same on both; the loader and the other mods in a pack may not.
- **Fabric on Minecraft 1.21.1:** the oldest supported Fabric API there (0.105.0) has no `#c:sands`. Beldía then grows on sand and red sand, which its own tag names directly, and on modded sand only once something defines the tag. NeoForge, and Fabric on 1.21.11, have it.
- **Milk cannot go into the Infuser by pipe** — use a dispenser, as above. The Sifting Box takes no automation at all.
- **From 2.2, a roof is what Minecraft calls one.** Mildew and the Dehumidifier read a grow room as roofed by what Minecraft counts as blocking movement above the plants, leaves aside. On 1.21.11 and 1.21.1 that is any solid block, modded ones included. **On 26.3** it is the blocks in `#minecraft:blocks_motion_no_leaves`, and a modded block left out of that tag is no roof: a room built of it reads as open air, with open air's mildew odds and a Dehumidifier that does nothing. `/hempdustry inspect` on a plant says what it sees; a maintained mod tags its solid blocks.
- **Create's encased fans do not count as a Grow Fan.** Only the mod's own Grow Fan stirs a plant's air.
- **JEI on a 1.21.11 or 26.x dedicated server** needs to be on the server as well (see [Recipe viewers](#recipe-viewers)).
- **The tab's language:** the Russian translation is incomplete, and shows everything 2.2 adds, and most of what 2.1 added, in English.
- **On the Forge builds for 1.18.2 and 1.16.5** the data folders keep those versions' older names (`recipes/`, `loot_tables/`, `advancements/`, `tags/items/`, `tags/blocks/`); wild hemp is placed in code, by biome, so no biome tag or biome modifier changes where it grows; compost and fuel are set in code; and a few tags differ ([Tags](Tags#on-the-forge-builds-for-minecraft-1182-and-1165)).

## Stability

Every public release, betas included, keeps what the last one had: item and block ids, tag ids, data formats, config keys, the addon events. A world, datapack, resource pack or addon that worked on one public build works on the next, so a pack can take a Hempdustry update mid-line. A 2.1 world opens whole on 2.2. Two things a pack may notice: on NeoForge the loot pools the mod adds are named by kind since 2.2 ([above](#loot-injection)), and a strain file copied from 2.1 still loads but leaves out what 2.2 added to the sheet, which the log names at start-up. What exactly is frozen, and what can change, is on [Stability Promise](Stability-Promise).

---

**See also:** [Tags](Tags) · [Datapacks](Datapacks) · [Configuration](Configuration) · [Server Guide](Server-Guide) · [Stash Jar](Stash-Jar)
