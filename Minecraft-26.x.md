[Home](Home) › Minecraft versions › Minecraft 26.x

What the Minecraft 26.x builds do that the 1.21.11 and 1.21.1 builds cannot. Everything else in the mod is the same as on 1.21.11 and 1.21.1; this page is only the difference. On this wiki, **26.x** means 26.1.2, 26.2 and 26.3: there is no build for 26.1 or 26.1.1. Only **26.3** keeps getting updates, and it has **2.2.0**; **2.1.2** is the last build for 26.2 and 26.1.2, which have none of what 2.2 adds.

**On this page:** [At a glance](#at-a-glance) · [The footbag](#the-footbag) · [4:20 on the clock](#420-on-the-clock) · [The Munchies](#the-munchies) · [Jelly legs](#jelly-legs) · [Powdery mildew](#powdery-mildew) · [Hemp on other mods' farmland](#hemp-on-other-mods-farmland) · [The outfit on babies](#the-outfit-on-babies) · [26.1.2, 26.2 or 26.3?](#2612-262-or-263) · [For servers and pack makers](#for-servers-and-pack-makers)

## At a glance

Minecraft 26.1 and 26.2 added things the older versions simply do not have: the sulfur cube, potent sulfur and its gas, timeline markers for `/time`, attributes for friction and knockback, and armour cut to a baby's size. Hempdustry uses them, so these only exist on **Minecraft 26.x**, on Fabric and NeoForge. 26.3 and 26.2 have all of them. **26.1.2** has all but the footbag, jelly legs and powdery mildew, which are built on things Minecraft 26.2 added. A world moved up from 1.21.11 keeps everything and gains them, and a 26.1.2 or 26.2 world moved to 26.3 keeps everything ([Installation](Installation#moving-a-world-to-a-newer-minecraft)).

| Only on 26.x | In one line |
|---|---|
| [The footbag](#the-footbag) | feed a hemp bale to a large sulfur cube and it turns into a footbag |
| [4:20 on the clock](#420-on-the-clock) | `/time set hempdustry:four_twenty` |
| [The Munchies](#the-munchies) | a new advancement for eating while high and too hungry to sprint |
| [Jelly legs](#jelly-legs) | a green-out takes the ground from under your feet |
| [Sulfur against mildew](#powdery-mildew) | vanilla's sulfur gas keeps powdery mildew off hemp, and clears it |
| [Other mods' farmland](#hemp-on-other-mods-farmland) | hemp grows on any soil in vanilla's crop tags |
| [The outfit on babies](#the-outfit-on-babies) | baby zombies and piglins wear the hemp outfit at their own size |

> **Powdery mildew itself is no longer 26.x-only.** *New in 2.2:* every plant on every Minecraft version 2.2 runs on can catch it, by its air and humidity ([Grow Climate](Grow-Climate)). What 26.x keeps of its own is vanilla's sulfur gas as a cure, [below](#powdery-mildew). On 26.2, 2.1.2 still has the older mildew, under a roof only.

## The footbag

The sulfur cube is a 26.x mob that swallows a block and takes on its behaviour. Hemp planks were already on its menu; the **Hemp Bale** now makes it a footbag.

- **Feed a hemp bale to a large sulfur cube**, or drop one near it. Cubes walk to blocks they can swallow and follow anyone holding one.
- **A footbag does not bounce.** It stops where it lands, it floats on water, and a kick pops it **up** rather than away: about two blocks for a punch. A few friends can keep it in the air.
- **Shears take the bale back out**, as with any cube.
- It is a toy. It has no effect on anyone, and nothing in the mod's rules changes.
- *New in 2.2:* **kicking a footbag lifts a knee** in place of the arm's swing, for you and for everyone watching. The `animations` setting in `config/hempdustry-client.json` turns it off with the smoking poses ([Smoking](Smoking)).

> **NeoForge 26.2:** NeoForge 26.2.0.93 kicks every sulfur cube, vanilla's own included, about half as hard as Fabric does, so a punch pops a footbag less than a block there. **NeoForge 26.3** kicks as hard as Fabric again: about two blocks on both loaders.

## 4:20 on the clock

Minecraft 26.x lets `/time set` take named time markers beside `day`, `noon`, `night` and `midnight`. Hempdustry adds one:

```
/time set hempdustry:four_twenty
```

It puts the Overworld at 4:20 in the afternoon (tick 10333) and the clock runs on from there. It tab-completes like the vanilla ones, and does nothing unless you type it. More: [Commands](Commands#the-time-marker).

## The Munchies

**The Munchies** is an advancement under *First Contact*: **eat something while you are under Hunger and too hungry to sprint**. Every smokeable gives Hunger ([Smoking](Smoking#the-munchies)), so the way there is a good session and an empty fridge. Any Hunger counts, rotten flesh's too. It makes 60 advancements on 26.3 (59 on the other 2.2 versions), and 43 on 26.2 with 2.1.2 ([Advancements](Advancements)).

## Jelly legs

A green-out has always cost you your high, your saturation and a minute without smoking. On 26.x it also **takes the ground from under you**, for as long as it slows you:

- your feet **slide a little** when you stop, about as if the ground were a bit icy;
- a hit **sends you further**;
- a squelch and a puff of slime say when it starts;
- standing still is safe. A fight or a cliff edge is not.

It rides on the green-out itself, with no new effect and nothing on the screen. Milk firms your legs up again, and a Slowness potion on its own does not soften them. Both kinds of green-out do it: [the spins and the full one](Smoking#greening-out). Nothing is saved: rejoin, or open the world without the mod, and you walk normally.

> **NeoForge 26.2:** only the sliding is felt; the extra knockback is not, because NeoForge 26.2.0.93 does not allow it. **NeoForge 26.3** has both, as Fabric does.

If you would rather not have green-outs at all, `greenOut: false` in the [config](Configuration#effects) removes this with them, and on 26.3 so does the `hempdustry:green_outs` game rule, in one world.

## Powdery mildew

*Changed in 2.2.* Powdery mildew is on every Minecraft version 2.2 runs on now: hemp catches it rarely in a field and more often under glass or a roof, by its air and humidity, and a Grow Fan, a Dehumidifier and a UV-C Lamp keep it down. All of that is on [Grow Climate](Grow-Climate). What only 26.x has is a cure from vanilla itself: **the gas off potent sulfur**.

**The gas.** Vanilla's potent sulfur gives off a gas when it sits under water. A plant the gas reaches **cannot catch mildew, and a mildewed one is cleared**, under a roof or in a field. The gas reaches about **3 blocks** from the water's surface over the sulfur, in a clear line. Dry potent sulfur does nothing. Breaking the sulfur or draining its water switches the gas off.

**The catch.** A plant gassed **while it flowers** (stage 4 and up) is left *sulfured*, and **a tenth of its buds** turn to schwag (8%, 6% and 4% with Fortune I to III), where a mildewed plant loses a quarter. So the grower's routine is: gas the room while the plants grow, take the water away from the sulfur when they start to flower, and then watch and trim. At flowering, a likely quarter against a certain tenth is a real choice. Gas before the flowers is free. A ripe plant is past both.

**Good to know:**

- The gas does what vanilla's always did to *you*: Nausea, and only for something standing in the pool. It does not follow you around the grow room.
- A sulfured plant stays sulfured: shears and a UV-C Lamp clear mildew, not sulfur.
- With Jade or WTHIT, the line under the crosshair on a plant names its sulfur as well as its mildew.
- Strains that never catch mildew (Industrial Hemp, Ruderalis, Warped Kush, Crimson Weed, Ender Haze and Maui Wowie) are never sulfured either.

**On 26.2 and 26.1.2.** 2.1.2 on **26.2** has the older mildew: only under a roof, about 1 chance in 150 per growth step, spreading at even odds to a roofed neighbour, never in a field; there a roof is anything above that blocks movement, so glass and a hung Grow Lamp count and leaves do not, and it passes only to a roofed plant right beside it, so a one-block gap stops it; shears and the sulfur gas clear it as above, and `world.mildew: false` turns it off. **26.1.2** has no mildew at all.

## Hemp on other mods' farmland

Minecraft 26.1 moved "what a crop can stand on" and "what grows it faster" into tags, `#minecraft:supports_crops` and `#minecraft:grows_crops`, so any mod's soil can join. **Hemp asks the same tags wheat does**: soil another mod puts in them takes hemp seeds and grows them exactly as it grows wheat, on Fabric and NeoForge alike. Nothing to configure.

That is farmland only. The Grow Pot and the Hydro Tray are not in those tags, so vanilla crops still do not grow in them. Another mod's dry farmland does not stress a plant, either: stress looks at vanilla's farmland and the pot's own bed ([Indoor Growing](Indoor-Growing#stress)).

## The outfit on babies

Since Minecraft 26.1, babies wear armour cut to their own size. A **baby zombie, husk, drowned, zombie villager or piglin** that picks up a hemp shirt, harem pants or flip-flops now wears a baby-sized one, dyed like the original, as it does with leather. The beanie sits on a baby's head at full size, which is how every vanilla head item behaves. You never wear it yourself, because players are never babies. More: [Hemp Outfit](Hemp-Outfit#the-worn-look).

## 26.1.2, 26.2 or 26.3?

The same world on all three, but not the same release: **26.3** has 2.2.0 and keeps getting updates, while 26.2 and 26.1.2 stay on 2.1.2. Pick **26.3** if you can. Where they differ:

| | Minecraft 26.1.2 | Minecraft 26.2 | Minecraft 26.3 |
|---|---|---|---|
| **Updates** | none: 2.1.2 is the last build | none: 2.1.2 is the last build | every release: 2.2.0 now |
| **2.2: the new strains, genetics, the Stash Jar, the grow climate** | no | no | yes |
| **Footbag and jelly legs** | not on 26.1.2 | yes | yes |
| **Powdery mildew** | none | 2.1's: under a roof only, cleared by shears or sulfur gas | 2.2's: everywhere, by air and humidity, with the climate blocks, and sulfur gas as well |
| **REI on NeoForge** | yes, with Architectury API | no: REI does not run on NeoForge 26.2. JEI does | yes, with **Architectury API 22.0.5 or newer**. With 22.0.3, NeoForge 26.3 does not start at all, whatever else is installed |
| **Footbag and jelly legs on NeoForge** | — | about half the kick; jelly legs only slide | as on Fabric |
| **Burn times and compost chances** | as on 26.2 | Fabric: in code. NeoForge: data maps, as on 1.21.x ([Modpack Guide](Modpack-Guide#compost-fuel-and-fire)) | datapack entries on both loaders ([below](#for-servers-and-pack-makers)) |

**Moving a world from 26.1.2 or 26.2 to 26.3** (or from 26.1.2 to 26.2) works as any Minecraft upgrade does: back it up, install the 26.3 jar for the same loader, open it. Everything Hempdustry saved comes through, machines' contents and names included, and on 26.3 the world gains 2.2 ([Installation](Installation#moving-a-world-to-a-newer-minecraft)). A world played on 26.3 with 2.2 must not go back to 26.2 or 26.1.2: no world goes down a Minecraft version.

## For servers and pack makers

| | |
|---|---|
| **Needs** | Java 25. **26.3:** Fabric Loader 0.20.1+ and Fabric API 0.165.0+, or NeoForge 26.3.0.101+. **26.2:** Fabric Loader 0.20.1+ and Fabric API 0.161.0+, or NeoForge 26.2.0.93+. **26.1.2:** Fabric Loader 0.20.1+ and Fabric API 0.155.3+, or NeoForge 26.1.2.126+ ([Installation](Installation#what-you-need)) |
| **`pack.mcmeta`** | data packs: format **101** on 26.1.2, **107** on 26.2, **121** on 26.3. Resource packs: **84** on 26.1.2, **88** on 26.2, **97** on 26.3. Written with `min_format`/`max_format`, as on 1.21.11 ([Custom Strains](Custom-Strains#3-the-example-datapack)) |
| **Fuel and compost (26.3)** | Minecraft 26.3 made both part of each item. Hempdustry's values are the same as before, written as entries of the `context_int_provider` registry: `data/hempdustry/context_int_provider/cooking/time_<ticks>.json` and `compostable/chance_<percent>.json`. Every Hempdustry item with that value names that entry, so overriding `compostable/chance_30` changes all of the mod's 30% items at once, and none of vanilla's |
| **Config** | the same keys as the other versions of the same release. With 2.2, `world.mildew` is on every version; with 2.1.2 it is on 26.2 alone ([Configuration](Configuration#world)) |
| **Tags** | on 26.2 and 26.3, `#hempdustry:sulfur_cube_archetype/footbag` (item). `#hempdustry:mildew_resistant` (block) is on 26.2 with 2.1.2 and on every version with 2.2 ([Tags](Tags)) |
| **Datapack** | `data/hempdustry/sulfur_cube_archetype/footbag.json` is the footbag's behaviour (26.2 and 26.3) and `data/hempdustry/timeline/four_twenty.json` is the time marker; a pack can override either |
| **Advancement** | `hempdustry:the_munchies` |
| **Everything else** | the same ids, formats and save keys as on the other versions |

See also: [Smoking](Smoking) · [Grow Climate](Grow-Climate) · [Indoor Growing](Indoor-Growing) · [Hemp Outfit](Hemp-Outfit) · [Stability Promise](Stability-Promise)
