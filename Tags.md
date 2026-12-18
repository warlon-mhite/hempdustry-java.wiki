[Home](Home) › Modpacks and data › Tags

Every tag Hempdustry 2 defines, every convention (`c:`) and vanilla tag it adds entries to, and every tag it reads without defining — each with what it holds in 2.2.0 and what reads it. For pack makers and datapack authors; how to use them in a pack is on [Modpack Guide](Modpack-Guide).

**On this page:** [Editing a tag](#editing-a-tag) · [Tags you can add to](#tags-you-can-add-to) · [Tags the mod fills for others](#tags-the-mod-fills-for-others) · [Vanilla tags it joins](#vanilla-tags-it-joins) · [Tags it reads but does not define](#tags-it-reads-but-does-not-define) · [Only on Minecraft 26.2 and 26.3](#only-on-minecraft-262-and-263) · [Differences on Minecraft 1.21.1](#differences-on-minecraft-1211) · [On Minecraft 1.20.1](#on-minecraft-1201) · [On the Forge builds](#on-the-forge-builds-for-minecraft-1182-and-1165)

Everything here is the same on Fabric and NeoForge, and on Minecraft 26.3, 1.21.11 and 1.21.1, except where [the last four sections](#only-on-minecraft-262-and-263) say otherwise. Anything marked *New in 2.2* is not in the 2.1.2 builds that 26.2, 26.1.2 and 1.20.1 keep, nor in the 2.1.0 builds of 1.18.2 and 1.16.5.

## Editing a tag

A tag is a datapack file, `data/<namespace>/tags/<kind>/<path>.json` — `item`, `block`, `entity_type`, `worldgen/biome`, `banner_pattern` and so on. A file of your own **adds** to the mod's (tag files merge); `"replace": true` throws away everything loaded before it.

```json
{
  "values": [
    { "id": "examplemod:steel_knife", "required": false }
  ]
}
```

> **Watch out:** mark another mod's ids `"required": false`. A single entry that cannot be found makes the game drop **the whole tag**, with one line in the server log to say so — every entry in it, the mod's own included.

Tags are re-read by `/reload`. A change to a **biome** or **structure** tag needs a restart and only affects chunks generated afterwards. The tag *ids* below never change between releases; what is in them may ([Stability Promise](Stability-Promise)).

## Tags you can add to

The mod's own tags. Each one is an integration hook: put an item or block in it and the mod treats it as the tag says. Item tags show in JEI, REI and EMI under the name given.

### Item tags

| Tag | Holds | Read by | Shown as |
|---|---|---|---|
| `#hempdustry:hemp_seeds` | the seeds of all thirteen plants: **Purple Kush**, **Lemon Haze**, **Beldía**, **Industrial Hemp**, **Warped Kush**, **Ruderalis**, **Crimson Weed**, **Ender Haze**, **Cherry Wine**, **White Widow**, **Dud Weed**, **Echo OG**, **Maui Wowie** | chickens and parrots, through `#minecraft:chicken_food` and `#minecraft:parrot_food`; `#c:seeds`; the **Toasted Hemp Seeds** (furnace, smoker, campfire), **Hemp Flour** and **Bucket of Hemp Milk** recipes; the advancements *High Hopes* and *Pretty Polly* | Hemp Seeds |
| `#hempdustry:buds` | *New in 2.2.* The buds of all twelve plants that flower (every strain but Industrial Hemp). Not schwag, which is a bud gone wrong | `#hempdustry:stash_jar_storable`; the advancement *Strain Gauge*. A datapack strain's buds join here | Buds |
| `#hempdustry:stash_jar_storable` | *New in 2.2.* `#hempdustry:buds` and **Schwag** | what a **[Stash Jar](Stash-Jar)** takes, by hand, hopper or pipe: its only filter | Storable in a Stash Jar |
| `#hempdustry:leaks_the_smell` | *New in 2.2.* `#minecraft:bundles`, and the backpacks of Sophisticated Backpacks (six), Traveler's Backpack (`#travelersbackpack:custom_travelers_backpack`), Nemo's Backpacks (`#nemos_backpacks:backpacks/all`) and yyz's Backpack (four), every one optional | the carried bags that let the smell of the buds inside them out, so a creeper notices the player sooner, as with loose buds. Anything else carried that holds items keeps the smell in: a chest, a shulker box, a Stash Jar until a hand opens it | Leaks the Smell |
| `#hempdustry:field_only_seeds` | *New in 2.2.* **White Widow Seeds**, **Maui Wowie Seeds** | nothing in the mod at run time. It names the strains no other mod's planter, pot or cloche should grow, White Widow (its nights are the strain) and Maui Wowie (it lives under the sea), so a pack's recipes can leave them out, as the mod's own do | Field-Only Seeds |
| `#hempdustry:milk_buckets` | Milk Bucket, **Bucket of Hemp Milk**, and `#c:buckets/milk` (optional) | the Infuser's recipe (`container`): what can be poured into the tub. The **Bucket of Bhang** and **Space Cake** recipes | Milk Buckets |
| `#hempdustry:edibles` | **Cannabutter Toast**, **Space Cookie**, **Space Brownie**, **Bucket of Bhang**, **Dawamesk** | the advancement *Give It an Hour*. Space Cake is left out because a slice is eaten from the placed cake, not as an item | Edibles |
| `#hempdustry:hemp_seed_foods` | **Toasted Hemp Seeds**, **Hemp Seed Bar**, **Siemieniotka** | the advancement *Hemp Hearts* | Hemp Seed Foods |
| `#hempdustry:hemp_armor_repair` | **Hemp Fiber** | what repairs the hemp outfit on an anvil. *Not on Minecraft 1.21.1* | Hemp Armor Repair Materials |
| `#hempdustry:siftable/flower` | the buds of **Purple Kush**, **Lemon Haze**, **Warped Kush**, **Ruderalis**, **Crimson Weed**, **Ender Haze**, **Cherry Wine**, **White Widow**, **Echo OG** and **Maui Wowie** | the **Sifting Box**, through the `hempdustry:sifting/flower` recipe: one level each, so seven fill it, more or fewer by the bud's resin. Dud Weed, which makes no resin worth the name, is left out | Siftable Flower |
| `#hempdustry:siftable/resinous` | **Beldía Buds** | the Sifting Box (`sifting/resinous`): two levels each, more or fewer by the bud's resin | Resinous Siftable Flower |
| `#hempdustry:siftable/trim` | **Hemp Leaf** | the Sifting Box (`sifting/trim`): a 15% chance of a level each, about 47 to fill it | Siftable Trim |
| `#hempdustry:siftable/kief` | **Kief** | the Sifting Box's second, finer pass (`sifting/kief`): a 25% chance of a level each, giving **Filtered Kief** at about three to one | Siftable Kief |
| `#hempdustry:fertilizers` | `#c:fertilizers`, Immersive Engineering's fertiliser and Farming for Blockheads' red, green and yellow fertilisers, all optional | what feeds a **Grow Pot** or a **Hydro Tray**, one charge each whatever it is. On 1.20.1 it holds bone meal, `#c:fertilizers` and `#forge:fertilizers`. *Not on 26.2*, which reads `#c:fertilizers` directly | Fertilizers |
| `#hempdustry:hash_cutters` | `#minecraft:swords` and `#c:tools/knife`, both optional | what cuts a **Hashish Bar** or a **Filtered Hashish Bar** into pieces; the advancement *Cloud Nine*. Shears are left out on purpose: in this mod they trim plants | Hash Cutters |

The three plant tags (`flower`, `resinous`, `trim`) are sifted dry into kief or washed in iced water into bubble hash; the rates above are the dry ones, and the ice around a wash scales them. Plant matter and kief never share a screen. Bubble hash and filtered kief are in no siftable tag: they are already the clean end of their road. *Since 2.2* each tag is the ingredient of one `hempdustry:sifting` recipe, which sets its rate; a datapack changes a rate there and adds a fifth input with a recipe of its own ([Recipes, Loot and Worldgen](Recipes-Loot-and-Worldgen#sifting)).

### Block tags

| Tag | Holds | Read by |
|---|---|---|
| `#hempdustry:heat_sources` | `#minecraft:campfires`, Furnace, Smoker, Blast Furnace, Magma Block, lava, Lava Cauldron, **Decarboxylator** | the block under an **Infuser** or a **Hemp Press**: is it hot? A block with a lit state counts only while lit — a furnace only while it is smelting — and one without (magma, lava) always does |
| `#hempdustry:hemp_crops` | the thirteen crops: **Purple Kush**, **Lemon Haze**, **Beldía**, **Industrial Hemp**, **Warped Kush**, **Ruderalis**, **Crimson Weed**, **Ender Haze**, **Cherry Wine**, **White Widow**, **Dud Weed**, **Echo OG** and **Maui Wowie Crop** | what counts as a hemp plant: the field the mobs in `#hempdustry:drawn_to_hemp` seek; the advancement *Trim Season*; breaking a Grow Pot or Hydro Tray, which harvests a plant on it first; Carry On's block blacklist |
| `#hempdustry:grow_lamps` | **Grow Lamp** | counts as a Grow Lamp over a plant, whatever its light level; a block with a lit state counts only while lit |
| `#hempdustry:not_grow_lights` | `#minecraft:campfires`, `#minecraft:fire`, lava, Lava Cauldron | bright, but never a light over a plant. Any other block of light level 15 helps a plant below it: one with a lit state (a redstone lamp, a copper bulb) as a lamp, one without (glowstone, a sea lantern) a little less |
| `#hempdustry:beldia_soil` | Sand, Red Sand, and `#c:sands` (optional) | where Beldía can be planted outside a Grow Pot or Hydro Tray, and where wild Beldía generates. Not `#minecraft:sand`, which holds suspicious sand |
| `#hempdustry:mildew_resistant` | nothing | crops that never catch [powdery mildew](Grow-Climate). Put a crop block in it and that plant never does. None of the mod's own is in it: Industrial Hemp, Warped Kush and Crimson Weed never catch mildew by their nature, and Ruderalis and Ender Haze have no mildew to catch. *New in 2.2 on 1.21.11 and 1.21.1*, which have powdery mildew from 2.2 |
| `#hempdustry:fan_passes_through` | *New in 2.2.* `#minecraft:bars`, `#minecraft:fences`, `#minecraft:fence_gates`, the eight copper grates, Mangrove Roots, and `#c:fences` and `#c:fence_gates` (optional) | what a **Grow Fan**'s wind blows through whatever its shape. Anything else in the lane stops the wind when its collision shape covers three quarters of the face the wind meets ([Grow Climate](Grow-Climate)) |
| `#hempdustry:crimson_canopy` | *New in 2.2.* Nether Wart Block | the ceiling **Crimson Weed** hangs from, and generates under. Not `#minecraft:wart_blocks`, which holds the warped wart block too |
| `#hempdustry:ender_haze_soil` | *New in 2.2.* End Stone, and `#c:end_stones` (optional) | what **Ender Haze** grows on, outside a Hydro Tray |
| `#hempdustry:echo_og_soil` | *New in 2.2.* Sculk | what **Echo OG** grows on |
| `#hempdustry:maui_wowie_soil` | *New in 2.2.* Sand, Red Sand, Gravel, Clay, Mud | what **Maui Wowie** grows on, under water. Not `#minecraft:sand`, which holds suspicious sand |
| `#hempdustry:maui_wowie_meadow` | *New in 2.2.* Seagrass, Tall Seagrass, Kelp and its plant | the seagrass meadow that waters **Maui Wowie**: each of the eight spots around its root grown with one of these makes it grow faster, as wet farmland does a land crop |
| `#hempdustry:sponge_clears` | *New in 2.2.* **Maui Wowie Crop**, **Wild Maui Wowie** | what a sponge takes, with its drops, as it soaks up the water, beside vanilla's own kelp and seagrass |

### Entity type tags

*New in 2.2.* Which mobs take the mod's walks. Before 2.2 the creeper's walk was written into the creeper itself; now a mob takes it by being listed. Both walks sit under the one switch `world.creepersSeekHemp` and the game rule `hempdustry:mobs_drawn_to_hemp` (with either off, no listed mob takes either walk).

| Tag | Holds | Read by |
|---|---|---|
| `#hempdustry:drawn_to_hemp` | Creeper | the mobs that now and then wander into a grown, open-sky hemp field and lurk there. Only a mob moved by goals and walking by paths takes the walk. A creeper from another mod is not drawn just by being a creeper: list it here (`{"id": "#c:creepers", "required": false}` takes every mod that files its creepers there) |
| `#hempdustry:drawn_to_stash` | Creeper | the mobs an opened [Stash Jar](Stash-Jar), or storage a player has just taken buds out of, draws to it, and that notice a player carrying loose buds sooner |

**How the two tags behave.** A mob put into one by `/reload` takes the walk once it is made again (a chunk loaded, a new spawn); one taken out stops at once. A modded creeper takes neither walk unless a pack lists it, even if it is a creeper underneath; listed in a tag, it takes that tag's walk (both, if it is in both), whatever goals of its own it has. Only mobs moved by goals take a walk: a mob a Brain walks (a villager, a piglin, a goat, an axolotl) takes none, whatever the tags say. A mob with a target never starts a walk and stops one under way, the shipped ones too: an enderman angry at a player it cannot reach, a drowned hit on land by day, or a creeper whose target is out of its path does not go to the plants while it hunts. A mod that lists its creepers in `#c:creepers` is added in one entry: `{"id": "#c:creepers", "required": false}`.

To stop creepers being drawn to a stash while keeping the fields, a datapack writes `data/hempdustry/tags/entity_type/drawn_to_stash.json` with `{ "replace": true, "values": [] }`.

The endermen of an Ender Haze patch and the drowned of a Maui Wowie patch are walks of their own, in no tag.

### Other tags

| Tag | Kind | Holds | Read by |
|---|---|---|---|
| `#hempdustry:hush_silences` | game event | *New in 2.2.* the vibrations a body makes by itself: step, swim, flap, hit_ground, splash, eat, drink, equip, unequip, elytra_glide, item_interact_start, item_interact_finish, entity_action, projectile_shoot | what **Hush**, Echo OG's effect, silences. Whatever a body does to the world (a block broken or placed, a chest opened, a hit taken) is not in it, and is still heard |
| `#hempdustry:counts_as_harmful` | mob effect | *New in 2.2.* Glowing | effects that `effects.debuffs: false` takes away although vanilla does not count them as harmful |
| `#hempdustry:echo_og_structures` | structure | *New in 2.2.* the Ancient City | the structures wild **Echo OG** grows inside, through the placement filter `hempdustry:in_structure`. A pack adds its own deep-dark ruin here, and its biome to `#hempdustry:echo_og_gen` |

### Biome tags

Where each wild plant generates (see [Finding Hemp](Finding-Hemp)). Every `c:` tag and every other mod's biome is an optional entry, so a missing one costs nothing.

| Tag | Wild plant | Holds |
|---|---|---|
| `#hempdustry:indica_flower_gen` | **Wild Purple Kush** | plains, jungle, sparse jungle, bamboo jungle, swamp, mangrove swamp; `#c:is_jungle`, `#c:is_swamp`; Biomes O' Plenty rainforest, fungal jungle, bayou, floodplain, wetland, mystic grove, lush grassland; Regions Unexplored rainforest, sparse rainforest, tropics, bayou, old growth bayou, marsh, fungal fen; Terralith tropical jungle, rocky jungle, jungle mountains, amethyst rainforest, orchid swamp |
| `#hempdustry:indica_flower_gen_cave` | Wild Purple Kush, underground | lush caves; `#c:is_lush`; Terralith underground jungle |
| `#hempdustry:sativa_flower_gen` | **Wild Lemon Haze** | savanna, savanna plateau, windswept savanna, sunflower plains; `#c:is_savanna`; Biomes O' Plenty savanna, lush savanna, prairie, grassland, mediterranean forest; Regions Unexplored prairie, steppe, baobab savanna, outback; Terralith arid highlands, brushland, shrubland, savanna slopes |
| `#hempdustry:sativa_flower_gen_sparse` | Wild Lemon Haze, thinner | wooded badlands; Biomes O' Plenty dryland; Terralith savanna badlands, red oasis; Regions Unexplored mesa spires |
| `#hempdustry:sativa_flower_gen_rare` | Wild Lemon Haze, rarest | badlands, eroded badlands |
| `#hempdustry:beldia_gen` | wild Beldía, a ripe crop | `#c:is_desert` |
| `#hempdustry:ditchweed_gen` | *New in 2.2.* **Ditchweed**, Industrial Hemp gone feral | plains, sunflower plains, river; `#c:is_plains`; Biomes O' Plenty prairie, field; Regions Unexplored prairie |
| `#hempdustry:ruderalis_gen` | *New in 2.2.* wild **Ruderalis**, a ripe crop | taiga; Terralith birch taiga, forested highlands, shield |
| `#hempdustry:ruderalis_snowy_gen` | *New in 2.2.* wild Ruderalis, more often | snowy taiga; Terralith alpine grove, siberian grove, siberian taiga, snowy maple forest, snowy shield, wintry forest, wintry lowlands |
| `#hempdustry:warped_kush_gen` | *New in 2.2.* wild **Warped Kush**, a ripe crop | warped forest |
| `#hempdustry:crimson_gen` | *New in 2.2.* wild **Crimson Weed**, a ripe crop | crimson forest |
| `#hempdustry:ender_haze_gen` | *New in 2.2.* wild **Ender Haze**, a ripe crop | `#c:is_outer_end_island` |
| `#hempdustry:cherry_wine_gen` | *New in 2.2.* **Wild Cherry Wine** | cherry grove; Terralith sakura grove, sakura valley |
| `#hempdustry:white_widow_gen` | *New in 2.2.* **Wild White Widow** | pale garden |
| `#hempdustry:echo_og_gen` | *New in 2.2.* wild **Echo OG**, a ripe crop | deep dark, inside a structure of `#hempdustry:echo_og_structures` |
| `#hempdustry:maui_wowie_gen` | *New in 2.2.* **Wild Maui Wowie** | warm ocean, lukewarm ocean, deep lukewarm ocean |

The three Lemon Haze tags are tiers, each with its own density: keep a biome in one of them only. The two Ruderalis tags work the same way. On NeoForge each tag is read by one of the mod's biome modifiers ([Modpack Guide](Modpack-Guide#worldgen)); on Fabric, by the mod's code. `#hempdustry:maui_wowie_gen` also decides where the ocean ruins' chests hold Maui Wowie seeds.

### Banner pattern tag

| Tag | Holds | Read by |
|---|---|---|
| `#hempdustry:pattern_item/hemp_leaf` | the banner pattern `hempdustry:hemp_leaf` | the **Hemp Leaf** in a loom's pattern slot offers every pattern in this tag. Add a pattern of your own and the same leaf unlocks it too |

## Tags the mod fills for others

Convention tags, so another mod's recipes and machines find hemp without either mod knowing about the other. Nothing in vanilla reads them. Where a parent tag such as `#c:crops` holds only subtags, the mod adds a subtag of its own (`#c:crops/hemp`) and files that under the parent, as every other mod does. 2.2 adds no `c:` tag of its own; the new strains join the ones below.

| Tag | Holds | Shown as |
|---|---|---|
| `#c:crops/hemp`, in `#c:crops` | the buds of all twelve plants that flower (as `#hempdustry:buds`), and the **Hemp Leaf** | Hemp Crops |
| `#c:bricks/hemp`, in `#c:bricks` | **Hemp Brick** | Hemp Bricks |
| `#c:storage_blocks/hemp`, in `#c:storage_blocks` (item and block) | **Hemp Bale** | Hemp Storage Blocks |
| `#c:concretes` (item and block) | **Block of Hempcrete** | |
| `#c:concrete_powders` (item) | **Block of Hempcrete Powder** | |
| `#c:strings` | **Hemp Fiber** | |
| `#c:fiber_hemp` | **Hemp Fiber** | Industrial Hemp Fibers |
| `#c:fiber/hemp`, in `#c:fiber` | **Hemp Fiber** | Hemp Fibers |
| `#c:seeds` | `#hempdustry:hemp_seeds`: the seeds of all thirteen plants | |
| `#c:flour/hempflour`, in `#c:flour` | **Hemp Flour** | Hemp Flour |
| `#c:milk/hempmilk`, in `#c:milk` | **Bucket of Hemp Milk** | Hemp Milk |
| `#c:nuts/hempseeds`, in `#c:nuts` | **Toasted Hemp Seeds** | Hemp Seeds |
| `#c:leathers` | **Hemp Canvas** | |
| `#c:buckets/milk` | **Bucket of Hemp Milk** | |
| `#c:armors` | **Hemp Beanie**, **Hemp Shirt**, **Hemp Harem Pants**, **Flip Flops** | |
| `#c:music_discs` | both music discs, *Moonlight* and *Robadob* | |
| `#c:foods` | **Toasted Hemp Seeds**, **Hemp Seed Bar**, **Cannabutter Toast**, **Space Brownie**, **Dawamesk**, **Bucket of Bhang** | |
| `#c:foods/cookie` | **Space Cookie** | |
| `#c:foods/soup` | **Siemieniotka** | |
| `#c:foods/edible_when_placed` | **Space Cake** | |

The dosed edibles are food and are filed as food. The Bucket of Hemp Milk is not, just as vanilla's milk bucket is not. Nothing activated joins an ingredient tag: Cannabutter is not butter and bhang is not milk to another mod's recipes.

The seed, fibre, flour, milk and nut tags are *not on Minecraft 26.2*.

### Other mods' tags

Filled only for the mod named; each entry is ignored without it.

| Tag | Holds | What it does | On |
|---|---|---|---|
| `#carryon:block_blacklist` | `#hempdustry:hemp_crops` | *New in 2.2.* Carry On cannot lift a hemp plant's root out from under it. A Stash Jar can still be carried | 26.3, 1.21.11, 1.21.1 |
| `#create:automation_ignore` (recipe serializer) | the mod's stamped crafts (`stamped_shaped`, `stamped_shapeless`), the infused crafts and the bucket-carrying craft | *New in 2.2.* Create's mixer and press leave them alone: they would make the result without the chemotype, potency or bucket the craft carries | 26.3, 1.21.11, 1.21.1 |
| `#sereneseasons:spring_crops`, `summer_crops`, `autumn_crops` (block and item) | the crops and seeds of Purple Kush, Lemon Haze, Beldía, Industrial Hemp, Cherry Wine, White Widow, Dud Weed, Echo OG and Maui Wowie | *New in 2.2.* they grow in spring, summer and autumn and rest in winter, like vanilla's crops; the item side names the seasons in a seed's tooltip | 26.3, 1.21.11, 1.21.1 |
| `#sereneseasons:year_round_crops` (block and item) | Ruderalis, Warped Kush, Crimson Weed, Ender Haze | *New in 2.2.* they grow all year: Ruderalis flowers by age rather than by the length of the day, and the other three grow where there are no seasons | 26.3, 1.21.11, 1.21.1 |
| `#sereneseasons:unbreakable_infertile_crops` (block) | all thirteen crops | *New in 2.2.* Serene Seasons' "break out of season" setting spares them: a hemp plant out of season waits instead of breaking | 26.3, 1.21.11, 1.21.1 |
| `#bibliocraft:cookie_jar_cookies` | **Space Cookie** | Bibliocraft's cookie jar takes it | 26.1.2, 1.21.1 |
| `#forbidden_arcanus:magical_farmland_blacklisted` | `#hempdustry:hemp_seeds` | magical farmland does not double the seeds (the buds still double) | 26.1.2, 1.21.1 |
| `#create:pulpifiable` | **Retted Hemp Stem** | Create makes cardboard pulp from it | 1.21.1 |
| `#supplementaries:straw` | **Hemp Stem** | Supplementaries takes it as straw for daub | 1.21.1 |
| `#functionalstorage:drawer_storage_denylist` | **Hashish Bar**, **Filtered Hashish Bar**, **Block of Hemp Leaves**, **Charas Ball** | *New in 2.2.* no Functional Storage drawer takes them: its compacting drawers turned them into their loose pieces and lost the chemotype and tier. The loose pieces still go in | 1.21.1 |

The recipes the mod adds to other mods are on [Modpack Guide](Modpack-Guide#other-mods-it-works-with).

## Vanilla tags it joins

### Plants and farming

| Tag | Holds | What it does |
|---|---|---|
| `#minecraft:crops` (block) | the crops of Purple Kush, Lemon Haze, Beldía, Industrial Hemp, Cherry Wine, White Widow and Dud Weed | bees pollinate them, through vanilla's `#minecraft:bee_growables`. The plants no bee hurries (Warped Kush, Ruderalis, Crimson Weed, Ender Haze, Echo OG, Maui Wowie) are left out |
| `#minecraft:maintains_farmland` (block) | the crops of Purple Kush, Lemon Haze, Industrial Hemp, Cherry Wine, White Widow and Dud Weed | the farmland under them never dries back to dirt. The others never stand on farmland |
| `#minecraft:enderman_holdable` (block) | **Wild Purple Kush**, **Wild Cherry Wine**, **Wild White Widow** | endermen can carry them off. Wild Lemon Haze is two blocks tall, and no tall plant may be in here |
| `#minecraft:sword_efficient` (block) | Wild Purple Kush, Wild Lemon Haze, **Ditchweed**, Wild Cherry Wine, Wild White Widow, **Wild Maui Wowie** | a sword cuts them quickly |
| `#minecraft:leaves` (block) | **Block of Hemp Leaves** | shears break it fast, a hoe or sword too, and a growing tree replaces it, as with any leaves |
| `#minecraft:goat_food` | **Hemp Leaf** | breeds, leads and grows goats |
| `#minecraft:chicken_food`, `#minecraft:parrot_food` | `#hempdustry:hemp_seeds` | breeds chickens; tames parrots |
| `#minecraft:villager_plantable_seeds` | the seeds of Purple Kush, Lemon Haze, Industrial Hemp, Cherry Wine, White Widow and Dud Weed | farmer villagers pick them up and plant them on farmland. Beldía and the plants that never grow on farmland are left out |
| `#minecraft:hoglin_repellents` (block) | *New in 2.2.* **Warped Kush Crop** | hoglins keep away from it, as from warped fungus |
| `#minecraft:hoglin_food` | *New in 2.2.* **Crimson Weed Seeds** | breeds hoglins |
| `#minecraft:strider_food` | *New in 2.2.* **Warped Kush Seeds** | breeds and leads striders |
| `#minecraft:piglin_loved` | *New in 2.2.* **Warped Kush Buds** | a piglin covets them: it picks them up and admires them |

### Mining

| Tag | Holds |
|---|---|
| `#minecraft:mineable/axe` | **Sifting Box**; the hemp plank set and Hemp Parquet set; **Block of Hemp Bricks** and its stairs, slab and wall |
| `#minecraft:mineable/pickaxe` | **Block of Hempcrete**, **Decarboxylator**, **Infuser**, **Hemp Press**, **Grow Lamp**, **Grow Pot**, **Hydro Tray**, and *new in 2.2* the **Grow Fan**, **Dehumidifier**, **Hygrometer** and **UV-C Lamp** |
| `#minecraft:mineable/shovel` | **Block of Hempcrete Powder** |
| `#minecraft:mineable/hoe` | **Hemp Bale** (the Block of Hemp Leaves gets the hoe through `#minecraft:leaves`) |

The Stash Jars are in no mining tag: like glass, any tool or none breaks them.

### Building and furniture

| Tag | Holds | What it does |
|---|---|---|
| `#minecraft:planks` (block and item) | **Block of Hemp Planks** | any recipe that takes planks takes it |
| `#minecraft:wooden_slabs`, `#minecraft:wooden_stairs` (block and item) | **Hemp Planks Slab**, **Hemp Planks Stairs** | and through them `#minecraft:slabs` and `#minecraft:stairs` |
| `#minecraft:slabs`, `#minecraft:stairs` (block and item) | **Hemp Parquet Slab**, **Hemp Parquet Stairs**, **Hemp Bricks Slab**, **Hemp Bricks Stairs** | |
| `#minecraft:wooden_fences`, `#minecraft:fence_gates`, `#minecraft:wooden_doors`, `#minecraft:wooden_trapdoors` (block and item) | the hemp plank fence, fence gate, door and trapdoor | they connect and behave as wooden ones — a hemp fence joins an oak fence |
| `#minecraft:wooden_buttons`, `#minecraft:wooden_pressure_plates` (block and item) | **Hemp Planks Button**, **Hemp Planks Pressure Plate** | and through them `#minecraft:buttons` and `#minecraft:pressure_plates` |
| `#minecraft:walls` (block and item) | **Hemp Bricks Wall** | connects as a wall |
| `#minecraft:signs`, `standing_signs`, `wall_signs`, `all_signs`, `ceiling_hanging_signs`, `wall_hanging_signs`, `all_hanging_signs` (block); `#minecraft:signs`, `#minecraft:hanging_signs` (item) | the hemp plank sign and hanging sign | they work as vanilla signs |
| `#minecraft:wooden_shelves` (block and item) | **Hemp Shelf** | *Not on Minecraft 1.21.1* |
| `#minecraft:non_flammable_wood` (item) | the whole hemp plank set, the Hemp Shelf and the Hemp Parquet set | never furnace fuel, like crimson and warped — on both loaders |
| `#minecraft:concrete_powder` (block) | **Block of Hempcrete Powder** | joins vanilla's concrete powders (on 26.x the tag is `#minecraft:concrete_powders`) |
| `#minecraft:wool_carpets` (block and item) | **Hemp Carpet** | counts as a wool carpet |
| `#minecraft:dampens_vibrations` (block and item), `#minecraft:occludes_vibration_signals` (block) | **Hemp Wool** | muffles sculk, as wool does. Hemp Wool is deliberately not in `#minecraft:wool`: that would let it stand in for wool in vanilla's painting recipe and undercut the canvas one |
| `#minecraft:beds` (block and item) | **Hemp Bed** | it is a bed to everything that asks |

### The outfit, the gear and the rest

| Tag | Holds | What it does |
|---|---|---|
| `#minecraft:chest_armor`, `#minecraft:leg_armor` | **Hemp Shirt**, **Hemp Harem Pants** | armour for that slot, so they take armour enchantments |
| `#minecraft:trimmable_armor` | Hemp Shirt, Hemp Harem Pants | they take armour trims |
| `#minecraft:enchantable/head_armor`, `#minecraft:enchantable/foot_armor` | **Hemp Beanie**, **Flip Flops** | they take helmet and boot enchantments directly — no trim, as they have shapes of their own |
| `#minecraft:enchantable/equippable` | Hemp Beanie, Flip Flops | Curse of Binding |
| `#minecraft:enchantable/durability` | Hemp Beanie, Flip Flops, **Wooden Pipe**, every bong, **Redstone Vaporizer** | Unbreaking, Mending and Curse of Vanishing |
| `#minecraft:freeze_immune_wearables` | Hemp Beanie | no freezing in powder snow |
| `#minecraft:dyeable` | Hemp Shirt, Hemp Harem Pants | dyed in the crafting grid, washed in a cauldron |
| `#minecraft:harnesses` | **Hemp Harness** | a happy ghast wears it, ropes and all. *Not on Minecraft 1.21.1* |
| `#minecraft:creeper_drop_music_discs` | both music discs | a creeper killed by a skeleton can drop one, as it can vanilla's discs. This, not the loot injection, is where creeper drops come from, and `loot.enabled` does not change it |
| `#minecraft:placeable` (painting variant) | the eight paintings, *Gondwana* among them (*new in 2.2*) | they can come up when you hang a painting |

## Tags it reads but does not define

### Convention tags from the loaders and other mods

| Tag | Read for | Who defines it |
|---|---|---|
| `#c:tools/shear` | what trims a plant, by hand or (*new in 2.2*) from a dispenser, and rubs charas off it by hand; *Trim Season* | the loaders, on every version |
| `#c:fertilizers` | through `#hempdustry:fertilizers` (directly on 26.2): what feeds a Grow Pot or Hydro Tray (bone meal and any mod's fertiliser) | the loaders, on every version |
| `#c:fiber_hemp` | the **Hemp Canvas**, the four outfit pieces and **Paper**: any mod's hemp fibre makes them. *Not on 26.2 or 1.20.1* | the mod itself, and Immersive Engineering |
| `#c:sands` | through `#hempdustry:beldia_soil`: Beldía's ground | NeoForge, and Fabric on 1.21.11 and 26.x — **not** Fabric API 0.105.0 on 1.21.1 |
| `#c:buckets/milk` | through `#hempdustry:milk_buckets`: the Infuser's milk | the loaders, on every version |
| `#c:tools/knife` | through `#hempdustry:hash_cutters`: cutting a hash bar | no loader; cooking mods that add knives |
| `#c:is_jungle`, `#c:is_swamp`, `#c:is_savanna`, `#c:is_desert`, `#c:is_lush`, and *new in 2.2* `#c:is_plains`, `#c:is_outer_end_island` | the wild plants' biome tags | the loaders (`#c:is_lush` not on Fabric for 1.21.1) |
| `#c:end_stones` | *New in 2.2.* through `#hempdustry:ender_haze_soil`: a modded End's own end stone | the loaders |
| `#c:fences`, `#c:fence_gates` | *New in 2.2.* through `#hempdustry:fan_passes_through`: a modded fence lets a Grow Fan's wind through | the loaders |

### Vanilla tags

| Tag | Read for |
|---|---|
| `#minecraft:planks` | the **Wooden Pipe** and **Hemp Bed** recipes; any planks repair a Wooden Pipe on an anvil |
| `#minecraft:dirt` | the **Grow Pot** recipe |
| `#minecraft:swords` | through `#hempdustry:hash_cutters` |
| `#minecraft:campfires`, `#minecraft:fire` | through `#hempdustry:heat_sources` and `#hempdustry:not_grow_lights` |
| `#minecraft:bars`, `#minecraft:fences`, `#minecraft:fence_gates` | through `#hempdustry:fan_passes_through` |
| `#minecraft:bundles` | through `#hempdustry:leaks_the_smell` |
| `#minecraft:supports_dry_vegetation` (26.x) · `#minecraft:dry_vegetation_may_place_on` (1.21.11) · `#minecraft:dead_bush_may_place_on` (1.21.1) | what Wild Lemon Haze can stand on besides dirt and farmland — sand and terracotta, the badlands' ground |
| `#minecraft:water` (fluid) | the water within reach that Beldía's sand needs |
| `#minecraft:bee_growables` | vanilla's; reaches hemp through `#minecraft:crops`, and decides whether bees pollinate it. There is no config setting for bees |
| `#minecraft:can_equip_harness` (entity type) | who can wear the Hemp Harness. *Not on Minecraft 1.21.1* |

## Only on Minecraft 26.2 and 26.3

On 26.3 with 2.2.0, and on 26.2 with its last build, 2.1.2:

- **`#hempdustry:sulfur_cube_archetype/footbag`** (item) holds the **Hemp Bale**. A large sulfur cube that swallows anything in it turns into a [footbag](Minecraft-26.x#the-footbag); the behaviour itself is the datapack file `data/hempdustry/sulfur_cube_archetype/footbag.json`. The tag is in `#minecraft:sulfur_cube_swallowable`, shown as Footbag Fillings.
- **`#minecraft:supports_crops` and `#minecraft:grows_crops`** are read, not filled: soil another mod puts in them takes hemp too ([Minecraft 26.x](Minecraft-26.x#hemp-on-other-mods-farmland)).
- **No `#minecraft:dyeable`** (it does not exist on 26.x): the shirt and pants are dyed with a crafting recipe each and washed through `#minecraft:cauldron_can_remove_dye`.
- **`#minecraft:loom_patterns`** holds the Hemp Leaf, so a loom takes it for a banner pattern.
- **Wild Lemon Haze reads `#minecraft:supports_dry_vegetation`**, 26.x's name for `#minecraft:dry_vegetation_may_place_on`.

On 26.3 only:

- **`#minecraft:blocks_motion_no_leaves`** (block) holds every solid block of the mod: Block of Hempcrete, Block of Hemp Bricks, Hemp Parquet, Hemp Bale, Hemp Wool, the Decarboxylator, Infuser, Hemp Press, Sifting Box, Grow Pot, Hydro Tray, Space Cake and, *new in 2.2*, the Dehumidifier. Minecraft 26.3 reads the sky above a block from this tag, so a ceiling of them keeps the rain off and counts as a roof for powdery mildew. A modded solid block left out of it is no roof there ([Modpack Guide](Modpack-Guide#caveats)).
- **`#minecraft:washed_away_by_fluids`** (block) holds the thirteen crops and the wild plants that stand on land (*new in 2.2*): water breaks them with their harvest and lava burns them, as wheat and a dandelion go. Maui Wowie keeps its water.
- **`#minecraft:flower_pots`** (block) holds the five potted plants: Potted Wild Purple Kush, Potted Wild Lemon Haze, **Potted Ditchweed**, **Potted Wild Cherry Wine**, **Potted Wild White Widow** (*new in 2.2*).

## Differences on Minecraft 1.21.1

- **No `#hempdustry:hemp_armor_repair`.** Hemp Fiber repairs the outfit there too; on 1.21.1 the armour names its repair item itself, as vanilla's did before armour repair became a tag.
- **`#minecraft:mineable/hoe` names the Block of Hemp Leaves directly**, because vanilla's hoe tag on 1.21.1 lists leaves one by one rather than through `#minecraft:leaves`.
- **No Hemp Shelf and no Hemp Harness**, so no `#minecraft:wooden_shelves`, `#minecraft:harnesses` or `#minecraft:can_equip_harness` entries, and no shelf in `#minecraft:non_flammable_wood`.
- **Wild Lemon Haze reads `#minecraft:dead_bush_may_place_on`**, the older name of the same idea.
- **Fabric API 0.105.0 has no `#c:sands` and no `#c:is_lush`.** Beldía still grows on Sand and Red Sand, which `#hempdustry:beldia_soil` names directly, and wild Purple Kush still finds the lush caves, which its cave tag names directly. A newer Fabric API, NeoForge, or a mod that defines the tag brings the rest in.
- **`#hempdustry:fan_passes_through` names `minecraft:iron_bars`** where the newer lines name `#minecraft:bars`, and **`#hempdustry:leaks_the_smell` names `minecraft:bundle`** where they name `#minecraft:bundles`: 1.21.1 has one kind of bars and one bundle.
- **`#hempdustry:white_widow_gen` names the pale garden as an optional entry**, and 1.21.1 has none: White Widow has no wild plant there, and its seeds come from woodland mansion chests.
- **Functional Storage's `#functionalstorage:drawer_storage_denylist`** is filled on 1.21.1 only (*new in 2.2*, above).

## On Minecraft 1.20.1

The last build for 1.20.1 is 2.1.2, so none of what 2.2 adds is there. Its tags are the same as 1.21.1's in 2.1, filled the same way, except:

- **The folders are `tags/blocks/` and `tags/items/`**, the names 1.20.1 uses.
- **Forge's own convention tags are filled too**, on both loaders: `#forge:seeds` (every hemp seed), `#forge:fiber_hemp` and `#forge:string` (Hemp Fiber), `#forge:leather` (Hemp Canvas), `#forge:crops/hemp` (in `#forge:crops`), `#forge:storage_blocks/hemp` (in `#forge:storage_blocks`) and `#forge:armors`. The Bucket of Hemp Milk is in `#c:milk_buckets` too.
- **`#hempdustry:shears`** (Shears, `#c:tools/shear`, `#c:shears` and `#forge:shears`) is what trims a plant, and **`#hempdustry:fertilizers`** holds bone meal, `#c:fertilizers` and `#forge:fertilizers`.
- **These vanilla tags are not joined**, as 1.20.1 does not have them: `chicken_food`, `parrot_food`, `goat_food`, `dyeable`, `chest_armor`, `leg_armor` and the `enchantable/` tags.
- **No Hemp Shelf and no Hemp Harness**, as on 1.21.1, and none of the other mods' tags above.

## On the Forge builds for Minecraft 1.18.2 and 1.16.5

Their last build is 2.1.0. The mod's own tags keep their ids, and the `c:` tags it fills are filled the same way. What differs:

- **The folders are `tags/blocks/` and `tags/items/`**, the names those versions use.
- **No biome tags.** The wild plants are placed in code, by biome, so the six biome tags of 2.1 do not exist and editing biome tags does not move them.
- **Two tags of the mod's own take the place of loader tags:** `#hempdustry:shears` (Shears, and `#c:tools/shear`, `#c:shears` and `#forge:shears`, all optional) is what trims a plant and rubs charas off it, and `#hempdustry:fertilizers` (Bone Meal, and `#c:fertilizers` and `#forge:fertilizers`) is what feeds a Grow Pot or Hydro Tray. Add another mod's shears or fertiliser to either.
- **`#hempdustry:hash_cutters`** names the six vanilla swords one by one, and the knife tags `#c:tools/knife`, `#c:tools/knives` and `#forge:tools/knives`. **`#hempdustry:milk_buckets`** also reads `#c:milk_buckets`, which the Bucket of Hemp Milk joins.
- **Forge's own convention tags are filled too:** `#forge:string` (Hemp Fiber), `#forge:leather` (Hemp Canvas), `#forge:crops/hemp` (in `#forge:crops`), `#forge:storage_blocks/hemp` (in `#forge:storage_blocks`) and `#forge:armors`.
- **These vanilla tags are not joined there**, most of them because those versions do not have them: `chicken_food`, `parrot_food`, `goat_food`, `dyeable`, the `enchantable/` tags, `chest_armor`, `leg_armor`, `trimmable_armor`, `all_signs` and the hanging-sign tags, the item tag `fence_gates`, `concrete_powder`, `dampens_vibrations`, `maintains_farmland`, `sword_efficient` and the painting tag, nor `#hempdustry:hemp_armor_repair` and the banner pattern tag. Feeding hemp seeds to chickens and parrots, and the Hemp Leaf to goats on 1.18.2, is done in code there. The Hemp Carpet is in `#minecraft:carpets`, the older name of `wool_carpets`.
- **On 1.16.5 also:** no `mineable/` tags (Minecraft 1.16.5 sets each block's tool in code), no `occludes_vibration_signals` or `freeze_immune_wearables`, and no Lava Cauldron in `#hempdustry:heat_sources` or `#hempdustry:not_grow_lights`.

---

**See also:** [Modpack Guide](Modpack-Guide) · [Datapacks](Datapacks) · [Finding Hemp](Finding-Hemp) · [Stability Promise](Stability-Promise)
