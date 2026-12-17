[Home](Home) › Growing › Grow Climate

*New in 2.2.*

The air and the damp around a hemp plant, and what they do: **powdery mildew**, which a plant catches more often in still, humid air, and the four blocks that manage a grow room's climate, the **Grow Fan**, the **Dehumidifier**, the **Hygrometer** and the **UV-C Lamp**. Every part of a plant's climate is something you built or chose and can see: the roof, the glass, the water, the biome. A mildewed room is one whose cause can be found and fixed. Pots, trays and lamps are on [Indoor Growing](Indoor-Growing); trimming and harvesting on [Growing Hemp](Growing-Hemp).

**On this page:** [Quick start](#quick-start) · [Powdery mildew](#powdery-mildew) · [Air](#air) · [Humidity](#humidity) · [The odds, side by side](#the-odds-side-by-side) · [The Grow Fan](#the-grow-fan) · [The Dehumidifier](#the-dehumidifier) · [The Hygrometer](#the-hygrometer) · [The UV-C Lamp](#the-uv-c-lamp) · [Sulfur gas](#sulfur-gas) · [Seeing it in the game](#seeing-it-in-the-game) · [Seasons](#seasons) · [Turning it off](#turning-it-off)

Everything here is the same on Minecraft 26.3, 1.21.11 and 1.21.1, on Fabric and on NeoForge, except the sulfur gas, which only 26.3 has. The numbers are the mod's defaults; a datapack can change every one of them ([Datapacks](Datapacks)). JEI and REI (and EMI on 1.21.1) have an information page for each of the four blocks.

![A grow room at night: the Grow Lamps dark, UV-C Lamps lit over Cherry Wine and Purple Kush, a Hygrometer on each wall and a Grow Fan on the far wall](images/screens/grow-room-climate.webp)

## Quick start

1. **A field is nearly safe.** Hemp in the open catches mildew about once in 1,500 growth steps: roughly one plant in 200 on its way to ripe.
2. **A roof raises the odds**: three times under glass, six times in a room that keeps the sun out. Water in the room or a Hydro Tray under the plant doubles them again.
3. **Space your plants** if you can. Mildew passes only to the eight plants touching a sick one; a one-block gap stops it.
4. **Trim a mildewed plant** with shears in a trim window and it is clean ([Trimming](Growing-Hemp#trimming)).
5. **In a sealed room, add a [Grow Fan](#the-grow-fan)** to stir the air, and a [Dehumidifier](#the-dehumidifier) if the room is damp. A [Hygrometer](#the-hygrometer) tells you when it is. A [UV-C Lamp](#the-uv-c-lamp) works the night shift.

## Powdery mildew

White powder on the leaves and buds is what real powdery mildew looks like, and still, damp air is where it thrives. In the game:

**How it looks.** White powder over the plant at its current stage, and now and then a drift of white spores off it.

**Where it starts.** Each growth step of a plant that is not yet ripe rolls for it: **1 in 1,500** in the open at normal humidity, multiplied by the plant's [air](#air) and [humidity](#humidity). A field plant can catch it; it is just rare there.

**How it spreads.** On each of its random ticks (about once a minute) a mildewed plant picks one of the eight spots around it, at its own height. If a plant stands there, it catches the mildew at **1 in 100**, multiplied by *that* plant's own air and humidity: about 1 in 33 under glass and 1 in 17 in a sealed room. So a field's mildew reaches a sealed room easily, and a greenhouse's rarely reaches the field outside. **It spreads one plant at a time and never across a gap**: plants a block apart never pass it on. It also moves between strains.

**What it costs.** It never kills a plant or breaks one. At harvest **a quarter of a mildewed plant's buds come out as <img src="images/icons/schwag.png" width="32" height="32" alt=""> Schwag** (20%, 15% or 10% with Fortune I, II or III), and **the rest are Mids**: a mildewed plant rolls no better [bud tier](Genetics). Mildew is not stress: no bud fewer and no extra seeds. A plant that is both stressed and mildewed takes the worse of the two, not both.

**A ripe plant never catches it**, from a growth step or from a neighbour. A plant that caught it earlier keeps it when it ripens.

**What lowers the odds:**

- **A trim.** A plant trimmed in either window takes three quarters of the odds: a thinner canopy.
- **Its mildew resistance**, rolled when it is planted ([Genetics](Genetics)): very weak ×2, weak ×1.5, neutral ×1, resistant ×½, very resistant ×¼, for catching it and for being reached. Each strain leans one way (below).
- **Standing in water.** A plant whose bottom block is in water or waterlogged never catches it and is never reached: water washes the spores off.
- **A [UV-C Lamp](#the-uv-c-lamp)** over it at night: half the odds.

**What clears it:**

- **Shears, in a trim window.** Cut a mildewed plant at stage 3, or 4 to 5, and it is clean. The cut counts as that window's trim, but the sick leaf is thrown away: no Hemp Leaf drops. Stages 6 and 7 are the charas rub, which clears nothing. A dispenser holding shears does the same.
- **A [UV-C Lamp](#the-uv-c-lamp)**, at night, even on a ripe plant.
- **[Sulfur gas](#sulfur-gas)**, on Minecraft 26.3.

**Which strains catch it.** A plant can only catch mildew if it has buds for it to spoil and stands out of water:

| Strain | Mildew resistance it leans to |
|---|---|
| Purple Kush, Cherry Wine, Echo OG | weak |
| White Widow | neutral |
| Lemon Haze, Beldía | resistant |
| Dud Weed | very resistant |
| Industrial Hemp, Ruderalis, Warped Kush, Crimson Weed, Ender Haze, Maui Wowie | **never catch it** |

Industrial Hemp has no buds to spoil; Ruderalis and Ender Haze keep no mildew record; the Nether's two would read its ceiling as a roof over every plant there, and the Nether is too hot and dry for the fungus anyway; Maui Wowie lives in water. A pack can add a crop to the never list with the block tag `#hempdustry:mildew_resistant` ([Tags](Tags)).

## Air

How the air moves around a plant, in three steps:

| Air | Where | Mildew odds |
|---|---|---|
| **Open** | no roof over the plant | ×1 |
| **Stirred** | a roof the sun still reaches: glass. The sun warms and moves the air by day | **×3** |
| **Still** | a roof that keeps the sun out: a sealed room | **×6** |

**What counts as a roof.** Any block, at any height, over the plant's column that stops movement: glass included, so a greenhouse is roofed. Not leaves: a plant under a tree is in the open. Not a **Grow Lamp** or a **UV-C Lamp**, which are lights hung over a plant (the ceiling they hang from is a roof, of course). Not the water over a plant that grows in water. A lone block of glowstone hung over a field plant does roof it.

**Stirred or still** is read at the plant's top as it will be when grown: two blocks up for most strains, three for Lemon Haze and Industrial Hemp. If the sun can reach that block through the roof, the air is stirred.

**A running [Grow Fan](#the-grow-fan)** moves a plant one step towards the open: a sealed room's still air becomes stirred, a greenhouse's stirred air becomes as good as a field's. Two fans do no more than one.

*Minecraft 26.3:* the game keeps its own list of the blocks that count, the block tag `#minecraft:blocks_motion_no_leaves`. Vanilla's blocks and the mod's are on it; a block from another mod that is missing from it is no roof, and a room built of it reads as open air ([Modpack Guide](Modpack-Guide#caveats)).

## Humidity

How damp the air around a plant is, in four steps, counted from **normal**:

| | Mildew odds |
|---|---|
| **Dry** | **×½** |
| **Normal** | ×1 |
| **Damp** | **×2** |
| **Soaked** | **×4** |

What moves a plant from normal:

- **The biome.** One step **drier** where it almost never rains: deserts, badlands, savannas, the Nether. One step **wetter** where it is both warm and rainy: jungles (not the sparse jungle), swamps, the mushroom fields. Everywhere else is normal.
- **A wet room**, one step wetter: the plant's own bed is a **Hydro Tray with water in it** (roofed or not), or, **under a roof**, standing water within two blocks to the side, at the plant's level or the one below: a pool, an irrigation channel in the floor, a waterlogged block. It is one step, however much water there is. The sea outside does not count: a room is wet from what is in it.
- **A running [Dehumidifier](#the-dehumidifier)** in reach, under a roof: **two steps drier**.

It never goes past dry or soaked. So a hydro room in the plains is damp, and soaked in a jungle; a Dehumidifier makes the first dry and the second normal.

**Condensation.** Under a roof, a plant in damp or soaked air now and then drips water off its leaves. The room shows that it breeds mildew before any plant in it has caught it.

## The odds, side by side

The chance that one growth step starts mildew on a neutral, untrimmed plant, by its air and humidity:

| | Dry | Normal | Damp | Soaked |
|---|---|---|---|---|
| **Open** (a field) | 1 in 3,000 | **1 in 1,500** | 1 in 750 | 1 in 375 |
| **Stirred** (glass, or a sealed room with a fan) | 1 in 1,000 | **1 in 500** | 1 in 250 | 1 in 125 |
| **Still** (a sealed room) | 1 in 500 | **1 in 250** | 1 in 125 | 1 in 63 |

A plant takes seven growth steps from seed to ripe. A sealed room of Hydro Trays in the plains, with nothing done about it, is *still* and *damp*: about one plant in 18 catches it on its own, before any spread. Add a Grow Fan and a Dehumidifier and the same room is *stirred* and *dry*: about one in 140.

## The Grow Fan

<img src="images/icons/grow_fan.png" width="32" height="32" alt=""> A box fan in a copper housing, for a grow room's air.

```
C R C
C I C
  R
```
C = Copper Ingot · R = Redstone Dust · I = Iron Ingot → **Grow Fan**

Mine it with a pickaxe, or it drops nothing.

**Placing it.** It stands on a floor, sits on a wall or hangs from a ceiling, as a lever does. It always blows level, the way its grille faces: on a floor or a ceiling, away from you as you place it; on a wall, out of the wall.

**Powering it.** It runs on redstone and stops the instant the signal does: a signal into the fan, or into the block it is fixed to (a lever or button on that block, a block of redstone beside it). Its blades spin while it runs.

**Its lane.** A running fan blows on every plant whose bottom block is **1 to 9 blocks ahead** of it and up to **2 to either side**: a lane **5 wide**. Height counts too: the fan may stand up to **one block below** a plant's bottom block, level with it, or up to **three blocks above** it. So a fan on the wall at the plants' height and one hung from the ceiling of a low room both work. A fan beside a plant or behind it blows past it.

**What stops it.** The wind runs in straight lines, one block wide and high. A line stops at the first block that closes most of its way: a full block, leaves, a chest, stairs, a closed door, a glass-pane window. It goes round a slab, a bed, a lantern, a lone fence post or pane, a chain, or a trapdoor lying flat. **Bars, fences, fence gates, copper grates and mangrove roots** always let it through, open work the air passes and you cannot. Plants never stop it. A blocked line cuts only itself: the line beside it blows on, and the wind never bends round a block. (Packs can add to that list: `#hempdustry:fan_passes_through`, [Tags](Tags).)

**What it does:**

- **Moves the air one step towards the open** for every plant it blows on ([Air](#air)). Fans do not add up: one is enough.
- **A thicker stalk:** a plant that grew in a running fan's wind **at every growth step** gives **one more Hemp Stem** at harvest. That makes up the stem a Grow Pot or a Hydro Tray costs. Every strain but Ruderalis and Ender Haze.
- It does nothing for humidity, and nothing in the open, where the air is already open.

**Seeing it work.** Now and then a faint puff of air leaves the grille and drifts down the lane to its far edge, stopping where a wall stops the wind, so you can see which plants it reaches. `fanPuffs: false` in `config/hempdustry-client.json` turns the puffs off for you ([Configuration](Configuration#client)).

## The Dehumidifier

<img src="images/icons/dehumidifier.png" width="32" height="32" alt=""> A grey cabinet with a sight tube on its front, for a grow room's damp.

```
I C I
C S C
I R I
```
I = Iron Ingot · C = Copper Ingot · S = Sponge · R = Redstone Dust → **Dehumidifier**

Mine it with a pickaxe, or it drops nothing. Its sight tube faces you when you place it.

**Powering it.** A redstone signal into it, as for the Grow Lamp; it starts and stops with the signal.

**What it does.** Powered, it dries every **roofed** plant whose bottom block is within **4 blocks** of it to each side (a **9×9** room) and **2 blocks** above or below it, by **two humidity steps**: damp becomes dry, soaked becomes normal, normal becomes dry. Under the open sky it does nothing: the weather is not a room. Two Dehumidifiers dry no further than one.

**Its tank.** The water it takes out of the air is the plants' own. Every **64 growth steps** of the plants it dries make a level of water, and the tank holds **three**, shown in the sight tube.

- **A cauldron right under it** catches each level as it comes, as under a dripping dripstone, until the cauldron is full.
- **A Glass Bottle** takes a level out as a Water Bottle; an **empty bucket** takes a full tank as a Water Bucket. Those bottles water [Grow Pots](Indoor-Growing#the-grow-pot).
- **A pipe** from another mod drains it a level at a time, on Fabric and NeoForge.
- **A comparator** reads the tank, 0 to 3, as it reads a cauldron.

**A full tank with nowhere to drip stops it**, and the room goes back to its own air. Nine plants ripening make 63 growth steps, so a 3×3 room fills about one level per harvest; a cauldron under it lasts three.

## The Hygrometer

<img src="images/icons/hygrometer.png" width="32" height="32" alt=""> A dial on the wall: a hemp fibre behind the needle swells in damp air, as the hair in a real hair hygrometer does.

```
  G
C F C
  R
```
G = Glass Pane · C = Copper Ingot · F = Hemp Fiber · R = Redstone Dust → **Hygrometer**

It hangs on the side of a solid block only, and drops if the wall goes. Anything breaks it.

**The needle and the face** show the air of **the dampest plant near the dial**: within 4 blocks to each side and 2 above or below, the same box a Dehumidifier reaches, each plant read as mildew reads it, a running Dehumidifier counted. With no plant there, it reads its own spot. It looks again every second.

| Air | Needle | Face |
|---|---|---|
| Dry | low, to the left | straw |
| Normal | steep, to the left | white |
| Damp | steep, to the right | light blue |
| Soaked | low, to the right | deep blue |

So a dial hung high on a hydro room's wall reads the trays below it, not the dry air at its own height.

**A comparator** reading it (level with it, or through the wall it hangs on) gives **0** for dry or normal, **8** for damp and **15** for soaked. It reads the air **before any Dehumidifier** dries it, on purpose: run a wire from the comparator into a Dehumidifier, and the Dehumidifier runs exactly while the room needs it, instead of switching itself off the moment the room dries.

## The UV-C Lamp

<img src="images/icons/uvc_lamp.png" width="32" height="32" alt=""> A quartz tube under a copper hood, hung on two chains, for the dark hours of a grow room. Real germicidal tubes are fused quartz, and growers run them at night: the fungus repairs ultraviolet damage with blue light, so a lamp works in the dark.

```
C Q C
Q R Q
C Q C
```
C = Copper Ingot · Q = Nether Quartz · R = Redstone Dust → **UV-C Lamp**

Mine it with a pickaxe, or it drops nothing.

**Hanging it.** It needs a ceiling, like the Grow Lamp, and hangs in the same place: **up to three blocks over the top of a full-grown plant**, with nothing opaque between.

**Powering it.** A redstone signal, as the Grow Lamp takes. Powered, it **lights by itself at nightfall** and goes out at daybreak with the click of a copper bulb, so one block of redstone runs it for good and a lever turns it off. In the Nether and the End it is always night.

**What it does,** to the **5×5** plants below it, while it is lit, at night, and only for plants in the dark:

- they catch mildew, and take it from a neighbour, at **half the odds**;
- a mildewed one **comes clean** now and then, about **one night in three**, even when it is ripe. A sulfured plant stays sulfured.

**In the dark** means: nothing lit hangs over the plant that its [light record](Indoor-Growing#the-light-record) would count (a lit Grow Lamp, a lit lamp, glowstone), and no block of full brightness touches it (a lantern, a lit lamp, a campfire, fire or lava beside it). A torch beside it is fine.

**It gives no light** (light level 0): the tube is drawn bright so you can see it working, but it lights nothing, keeps no mob away and adds nothing to a plant's light or grow luck. It is not a roof.

**Twilight.** The tube stays lit through dusk and dawn, but does nothing then: only the night itself counts.

So a room whose Grow Lamps burn day and night gets nothing from a UV-C Lamp. Put the Grow Lamps on a daylight detector instead, as [White Widow](Indoor-Growing#white-widow) needs anyway, and the UV-C Lamp takes the night. In a room kept dark for [Echo OG](Indoor-Growing#echo-og) it is the one mildew answer that adds no light.

## Sulfur gas

*Minecraft 26.3 only.* Vanilla's **potent sulfur under water** gives off a noxious gas. A plant the gas reaches, about 3 blocks from the water's surface over the sulfur in a clear line, **cannot catch mildew, and a mildewed one is cleared**, in a field or under a roof. Dry potent sulfur does nothing; breaking it or draining its water switches the gas off.

The catch: a plant gassed **while it flowers** (stage 4 and up) is left *sulfured*, and **a tenth of its buds** turn to schwag (8%, 6% and 4% with Fortune I to III). Sulfur is no thing to have on a bud you will smoke. So gas the room while the plants grow, and take the water away from the sulfur when they start to flower. At flowering, a likely quarter against a certain tenth is a real choice. The gas still does to *you* what vanilla's always did, and only in the pool.

## Seeing it in the game

- **`/hempdustry inspect`** on a plant (permission level 2) gives its air and humidity, its mildew resistance, and the odds its next growth step catches mildew ([Commands](Commands)).
- **Jade or WTHIT**, if installed, show a line under the crosshair on a hemp plant: *Air: Stirred · Humidity: Damp*, and *Powdery Mildew* or *Sulfured* when it has either.
- **F3** on a plant lists `mildew`: `clean`, `mildewed` or `sulfured`.

## Seasons

With **Serene Seasons** installed, hemp rests in winter as vanilla's crops do, and grows in spring, summer and autumn; Ruderalis, Warped Kush, Crimson Weed and Ender Haze grow all year. Glass overhead keeps a plant growing in winter, and the seeds' tooltips name their seasons ([Modpack Guide](Modpack-Guide#farms-harvesters-and-seasons)).

## Turning it off

`world.mildew: false` in the config, or the game rule `hempdustry:mildew` set to false, and no plant catches mildew; a plant that has it is clean on its next random tick ([Configuration](Configuration#world)).

**See also:** [Indoor Growing](Indoor-Growing) · [Growing Hemp](Growing-Hemp) · [Genetics](Genetics) · [Strains](Strains) · [Datapacks](Datapacks)
