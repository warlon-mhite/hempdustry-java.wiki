[Home](Home) › Smoking and hash › Smoking Gear

Every way to smoke in Hempdustry 2, one by one: the recipe, how many hits it lasts, what its bowl holds, its timings and odds, and how to enchant and mend it. For what a hit does — levels, strains, pairing, greening out — read [How smoking works](Smoking) first.

**On this page:** [At a glance](#at-a-glance) · [What goes in which device](#what-goes-in-which-device) · [Spliff](#spliff) · [Wooden Pipe](#wooden-pipe) · [Bong](#bong) · [Redstone Vaporizer](#redstone-vaporizer) · [Drawing a hit](#drawing-a-hit) · [Enchanting and repairing](#enchanting-and-repairing)

This page describes 2.2.0, on Minecraft 26.3, 1.21.11 and 1.21.1, on Fabric and on NeoForge; everything here is the same on all of them, except where a note says otherwise. On the versions that keep a 2.1 build, only the bong is drawn and the others hit on a click. JEI or REI (and EMI on 1.21.1) show every recipe and every way to pack a device in game.

## At a glance

| | <img src="images/icons/spliff.png" width="32" height="32" alt=""><br>**Spliff** | <img src="images/icons/wooden_pipe.png" width="32" height="32" alt=""><br>**Wooden Pipe** | <img src="images/icons/bong.png" width="32" height="32" alt=""><br>**Bong** (all 18) | <img src="images/icons/vaporizer.png" width="32" height="32" alt=""><br>**Redstone Vaporizer** |
|---|---|---|---|---|
| ID | `hempdustry:spliff` | `hempdustry:wooden_pipe` | `hempdustry:bong`, `hempdustry:tinted_bong`, `hempdustry:<colour>_bong` | `hempdustry:vaporizer` |
| To take a hit | hold right-click for 0.8 s (16 ticks) | hold right-click for 1.2 s (24 ticks) | hold right-click for 1.5 s (30 ticks) | hold right-click for 1.6 s (32 ticks) |
| Lasts | one hit, burnt whole | 8 hits | 24 hits | 32 hits |
| Hits per bowl | 1 | 2 | 4 | 2 |
| Bowls before it breaks | — | 4 | 6 | 16 |
| Most buds (highest dose) | 3 | 2 | 3 | 1 |
| Effects last | 45 s (900 ticks) | 35 s (700 ticks) | 50 s (1000 ticks) | 40 s (800 ticks) |
| …with three buds | 67.5 s (1350 ticks) | — | 75 s (1500 ticks) | — |
| Cooldown after the hit | 4 s (80 ticks) | 3 s (60 ticks) | 5 s (100 ticks) | 3 s (60 ticks) |
| Cough, per hit | 1 in 6 | 1 in 4 | 1 in 3 | 1 in 50 |
| Nausea (7 s), per hit | 1 in 500 | 1 in 50 | 1 in 5 | 1 in 200 |
| Green-out odds | half a device's | normal | normal | never |
| Exhale | smoke | smoke | smoke | a white cloud of vapour |
| Wisp while you draw | off the lit end | off the bowl | off the bowl | none: nothing burns |
| Hands back | — | — | — | 1 **Scorched Hemp** per bowl of buds or schwag |
| Stacks to | 16 | 1 | 1 | 1 |
| Enchantability | — | 15 | 10 | 5 |
| Repair on an anvil with | — | any planks | the glass it is made of | **Iron Ingot** |

These are the defaults, for ordinary THC-dominant buds of the middle band: the times are a Dank bud's, the cough a Dank bud's, the nausea and green-out a Mids bud's. A bud's tier and band move them ([Genetics in the smoke](Smoking#genetics-in-the-smoke)). A server's datapack can change how each one smokes — its time, cooldown, odds and bowl — but not its draw, its durability or its enchantability ([Datapacks](Datapacks)).

## What goes in which device

Pack a device in any crafting grid: the empty device plus its load, **one piece per slot**. One material per bowl, and one chemotype: CBD schwag will not pack with THC schwag. A packed device can't be topped up — smoke it out first. More on packing in [How smoking works](Smoking#packing-a-device).

| Load | Spliff | Wooden Pipe | Bong | Redstone Vaporizer |
|---|---|---|---|---|
| <img src="images/icons/indica_buds.png" width="32" height="32" alt=""> **Buds** of any strain, Dud Weed's included | 1–3, rolled with paper | 1–2 | 1–3 | 1, and you get Scorched Hemp back |
| <img src="images/icons/schwag.png" width="32" height="32" alt=""> **Schwag** | 1–3, rolled with paper | 1–2 | 1–3 | 1, and you get Scorched Hemp back |
| <img src="images/icons/hashish.png" width="32" height="32" alt=""> **Hashish**, **Filtered Hashish**, **Charas** | one pinch with 1–2 buds | 1–2 | 1–3 | 1 |
| <img src="images/icons/rosin.png" width="32" height="32" alt=""> **Rosin** | — | — | 1 — a whole bowl at three | — |
| <img src="images/icons/moon_rock.png" width="32" height="32" alt=""> **Moon Rock** | — | — | 1, on its own — a whole bowl | — |
| <img src="images/icons/scorched_hemp.png" width="32" height="32" alt=""> **Scorched Hemp** | — | 1–2 | 1–3 | 1 |
| **Kief**, **Filtered Kief**, **Bubble Hash**, **Hemp Leaf** | — | — | — | — |

Loose powder falls through a bowl's screen: kief and bubble hash are smoked by pressing them into hash, or as the coat on a moon rock ([Hash and Concentrates](Hash-and-Concentrates)). Leaves are never smokeable.

## Spliff

<img src="images/icons/spliff.png" width="32" height="32" alt=""> The on-ramp: no device, no durability, nothing to repack. Rolled in a crafting grid and burnt whole in one hit. It is the dearest hit at every level and the gentlest by far: half a device's green-out odds, and nausea only 1 in 500.

**Rolling** — buds of one strain over the same number of **Paper**:

```
B      B B      B B B
P      P P      P P P
```
B = the buds of any strain, or **Schwag** · P = **Paper** → a **Spliff** of one, two or three

Paper is vanilla's, from sugar cane, or three **Hemp Fiber** in a row for two Paper. Paper scales with the buds on purpose: a three-bud spliff costs three buds and three paper for one hit, where a bong gets four hits out of the same three buds.

**Hash spliffs** — *New in 2.1.* One pinch of hash rolled in with one or two buds:

```
B H      B H B
P P      P P P
```
B = the buds of any strain · H = **Hashish**, **Filtered Hashish** or **Charas** · P = **Paper**

The pinch goes down the middle of the joint. This is how a bud reaches level III in a spliff — see [pairing](Smoking#level-iii-by-pairing). There is no all-hash spliff (a joint needs something to burn), no schwag hash spliff, and no rosin in a spliff.

**Its name** is the strain and the bud count: **Purple Kush Spliff**, **Purple Kush Spliff II**, **Purple Kush Spliff III**. A hash spliff keeps the strain's name, with an italic line underneath — *With Hashish*. A spliff rolled from buds of different tiers smokes at the weakest of them.

> **Known issue:** a hash spliff's name reads one level low. **Lemon Haze Spliff II** with *With Hashish* under it is two buds and a pinch, and gives level III; a hash spliff with no numeral gives II.

**Numbers:** one hit · a 0.8 s draw · up to 3 buds · effects 45 s, or 67.5 s with three buds · cooldown 4 s · cough 1 in 6 · nausea 1 in 500 · green-out 1 in 24 with two buds (the spins), 1 in 8 with three (full) · stacks to 16. A spliff cannot be enchanted or repaired.

## Wooden Pipe

<img src="images/icons/wooden_pipe.png" width="32" height="32" alt=""> The first real device: cheap, efficient and good for level II. It never holds three, so ordinary buds can never give you a full green-out from it; two Extra-High buds can ([potency band](Smoking#potency-band)).

```
P
S S S
```
P = any planks, **Block of Hemp Planks** included · S = **Stick** → **Wooden Pipe** (the planks sit over one end of the row of sticks)

**Numbers:** 8 hits — 4 bowls of 2 · a 1.2 s draw · up to 2 buds · effects 35 s · cooldown 3 s · cough 1 in 4 · nausea 1 in 50 · green-out 1 in 12 at two buds (the spins), never at one.

**Packs** buds or schwag (1–2), Hashish, Filtered Hashish or Charas (1–2), or Scorched Hemp (1–2). Not rosin or moon rocks — they count as three.

**Enchanting and repair:** enchantability 15, the best of the devices; mended on an anvil with any planks.

## Bong

<img src="images/icons/bong.png" width="32" height="32" alt=""> The home device: the most hits per bud, the only device that takes three buds, and the only one that takes **Rosin** and **Moon Rocks** — and a moon rock is the one way to level III from a device. The price is the harshest smoke, the longest draw but one and the highest green-out odds.

```
  P I
G W G
  G
```
G = **Glass** · P = **Glass Pane** · I = **Iron Nugget** · W = **Water Bucket** (you get the bucket back) → **Bong**

**Numbers:** 24 hits — 6 bowls of 4 · a 1.5 s draw · up to 3 buds · effects 50 s, or 75 s with three buds · cooldown 5 s · cough 1 in 3 · nausea 1 in 5 · green-out 1 in 12 at two buds (the spins), 1 in 4 at three or with a moon rock (full).

**Packs** buds or schwag (1–3), Hashish, Filtered Hashish or Charas (1–3), Scorched Hemp (1–3), one Rosin, or one Moon Rock on its own. A rosin or a moon rock fills the whole bowl: four hits.

**Enchanting and repair:** enchantability 10; mended on an anvil with the glass it is made of.

In your hand the bong is drawn in 3D (new in 2.1); in your inventory, on the ground and in an item frame it keeps its flat icon, as the trident and the spyglass do.

### Glass colours

*New in 2.1.*

![A shelf of bongs in every colour of glass](images/screens/bong-shelf.webp)

Craft a bong in the same shape from three of any **Stained Glass** and the matching **Stained Glass Pane** — three **Red Stained Glass** and a **Red Stained Glass Pane** make a **Red Bong** — or from three **Tinted Glass** and a plain **Glass Pane** for a **Tinted Bong**. All eighteen share one button in the recipe book.

<img src="images/icons/bong.png" width="32" height="32" alt=""> <img src="images/icons/tinted_bong.png" width="32" height="32" alt=""> <img src="images/icons/white_bong.png" width="32" height="32" alt=""> <img src="images/icons/light_gray_bong.png" width="32" height="32" alt=""> <img src="images/icons/gray_bong.png" width="32" height="32" alt=""> <img src="images/icons/black_bong.png" width="32" height="32" alt=""> <img src="images/icons/brown_bong.png" width="32" height="32" alt=""> <img src="images/icons/red_bong.png" width="32" height="32" alt=""> <img src="images/icons/orange_bong.png" width="32" height="32" alt=""> <img src="images/icons/yellow_bong.png" width="32" height="32" alt=""> <img src="images/icons/lime_bong.png" width="32" height="32" alt=""> <img src="images/icons/green_bong.png" width="32" height="32" alt=""> <img src="images/icons/cyan_bong.png" width="32" height="32" alt=""> <img src="images/icons/light_blue_bong.png" width="32" height="32" alt=""> <img src="images/icons/blue_bong.png" width="32" height="32" alt=""> <img src="images/icons/purple_bong.png" width="32" height="32" alt=""> <img src="images/icons/magenta_bong.png" width="32" height="32" alt=""> <img src="images/icons/pink_bong.png" width="32" height="32" alt="">

**Bong**, **Tinted Bong**, **White Bong**, **Light Gray Bong**, **Gray Bong**, **Black Bong**, **Brown Bong**, **Red Bong**, **Orange Bong**, **Yellow Bong**, **Lime Bong**, **Green Bong**, **Cyan Bong**, **Light Blue Bong**, **Blue Bong**, **Purple Bong**, **Magenta Bong**, **Pink Bong**.

They pack, smoke, wear and enchant exactly like the clear bong and share its cooldown. Each mends with its own glass: **Glass** for the clear one, **Tinted Glass** for the tinted one, the matching **Stained Glass** for a colour. A packed one is named like any bong — **Purple Kush Bong**, not "Purple Kush Red Bong"; the colour is right there on it.

### The draw

*New in 2.1.* Before 2.1 a bong hit on a click; since 2.2 every smokeable is drawn ([Drawing a hit](#drawing-a-hit)).

<img src="images/screens/bong-rip.webp" width="560" alt="Drawing on a bong">

**Hold right-click** with a packed bong. It comes up to your mouth for a second and a half, held in both hands: the water bubbles, smoke gathers in the chamber and climbs the neck, and a wisp rises off the bowl. **The hit lands when the draw is done.**

- **Let go early and nothing is spent** — no charge, no durability, no cooldown — and the bubbling stops with you.
- **You walk slowly while you draw**, as you do while eating.
- Everyone nearby sees the bong raised and the wisps, and hears the bubbling.

### Setting a bong down

*New in 2.1.*

- **Empty:** right-click the top of a block and it stands there, facing you, like a flower pot.
- **Packed:** **sneak** and right-click — a plain right-click draws on it. A packed bong's tooltip says *Sneak to set it down*, and JEI and REI give every bong an information page.
- It **breaks in one hit**, with anything, and always drops exactly as it went down: packed, worn, enchanted or named. A piston knocks it loose the same way.
- **It is for show.** Clicking a standing bong does nothing; to smoke it, break it and pick it up. A standing packed bong shows its load in one dried-bud green, whatever the strain.

> **Watch out:** an explosion can destroy a standing bong outright, load, enchantments and all. Keep your good glass away from creepers.

![Bongs standing on a jetty railing](images/screens/bong-jetty.webp)

Showing them off: [Furniture and Decoration](Furniture-and-Decoration).

## Redstone Vaporizer

*New in 2.1.*

<img src="images/icons/vaporizer.png" width="32" height="32" alt=""> The gentle one. It heats the bud below burning rather than lighting it, so it takes **one bud a bowl**, stays at **level I**, and **can never green you out**. In return its high lasts longer than a pipe's, it barely makes you cough, and it **hands the spent bud back**.

```
  I
I R I
  P
```
I = **Iron Ingot** · R = **Redstone Dust** · P = **Block of Hemp Planks** → **Redstone Vaporizer**

**Numbers:** 32 hits — 16 bowls of 2 · a 1.6 s draw · one bud · effects 40 s · cooldown 3 s · cough 1 in 50 · nausea 1 in 200 · never a green-out. Nothing burns, so no wisp rises while you draw, and your exhale is a white cloud, not smoke.

**The spent bud.** At the end of every bowl of buds or schwag you get **one Scorched Hemp** — straight into your inventory, or at your feet when it is full, even on the hit that wears the vaporizer out. A bowl of hash or of Scorched Hemp leaves nothing. Scorched Hemp keeps the chemotype of the bud it came from, and vapes once more, for Slowness I and Hunger I only (Slowness alone from a CBD bud); in the Infuser four of it count as one **Decarboxylated Hemp** and drag the butter's grade down; and it composts ([Cannabutter](Cannabutter)).

**What will not go in:** two of anything, **Rosin** or a **Moon Rock** (each counts as three), leaves, kief or bubble hash. A pinch of Hashish, Filtered Hashish or Charas vapes at level I.

**Enchanting and repair:** enchantability 5, the lowest; mended on an anvil with an **Iron Ingot**.

> **Tip:** per bud, the vaporizer gives 80 seconds of high against the pipe's 70, with almost none of the risk. What it never gives is level II.

## Drawing a hit

*New in 2.2.*

Every smokeable is drawn: hold right-click until the hit lands. What it costs and what letting go early does is on [How smoking works](Smoking#the-draw).

| | Spliff | Wooden Pipe | Bong | Redstone Vaporizer |
|---|---|---|---|---|
| Draw | 0.8 s (16 ticks) | 1.2 s (24 ticks) | 1.5 s (30 ticks) | 1.6 s (32 ticks) |
| Held | in one hand, the lit end out from the mouth | in one hand, the bowl up and out | in both hands | in one hand, the mouthpiece at the lips |
| You hear | the inhale | the inhale | the bubbling, then the inhale | the inhale |

**What others see.** The smokeable at your mouth, carried by your head so it follows your look, and the hand that holds it raised to it. A burning one lets off a wisp. A cough jolts your head twice, and opening a [Stash Jar](Stash-Jar) dips it for a sniff; on Minecraft 26.x, kicking a [footbag](Minecraft-26.x) lifts a knee.

**What you see.** In first person the smokeable rises to just under the middle of your view, its far end pointing away: a wisp rises off the spliff's ember or the pipe's bowl, and the bong leans away so you watch its chamber fill with smoke. No animation mod moves what you hold in first person, so this is the same in every setup.

### Animation mods

The poses take the style of whatever animates the rest of the body, so they fit the setup they play in. Nothing of another mod's or pack's is changed, and where one of them animates a move itself, theirs wins.

| Installed | Style |
|---|---|
| nothing | vanilla's: rigid arms, the pose held while the item is used, no easing |
| **Not Enough Animations** | the same poses eased in and out, as it eases eating |
| **Fresh Animations: Player Extension** (with Entity Model Features) | only the arms and head are the mod's; the pack keeps the body, legs and breathing, with a little softness at the end of a move |
| both | Not Enough Animations' style |

With either mod, two moves are added: an empty other hand cups a pipe's bowl, and a hand comes up to the mouth with a cough.

The choice is the `animations` key of the `client` section in `config/hempdustry-client.json`, your own game's file, which a modpack update leaves alone:

| `animations` | What you see |
|---|---|
| `auto` (default) | the style above, from what is installed |
| `vanilla` | vanilla's rigid style, whatever is installed |
| `off` | none of the poses, in either view: no smokeable at the mouth, no cough, sniff or kick, on any player, yourself included |

It changes only what your own game draws; other players see you as their own file says. `/hempdustry reload` re-reads it in a game that hosts its own world. Every key of that file: [Configuration](Configuration).

### Create's deployer

A **Create** deployer holding a packed spliff, pipe, bong or vaporizer still smokes it **in one go**, with no draw. *Since 2.1.2* the smoke stays with the deployer: the exhale's puff, the sound and anything a strain holds back to the exhale (Beldía's Blindness) happen at once, at the machine, and never reach the player who set it up, wherever they are.

## Enchanting and repairing

Pipes, bongs and vaporizers wear **one point per hit**, so the durability bar counts the hits left. A spliff is burnt in one go and never wears.

**Enchantments.** All three take the enchantments of anything with durability:

| Enchantment | From |
|---|---|
| **Unbreaking** | an enchanting table, or a book on an anvil |
| **Mending** | a book on an anvil |
| **Curse of Vanishing** | a book on an anvil |

Enchantability decides how good the table's offers are: pipe 15, bong 10, vaporizer 5.

**Repair on an anvil**, packed or empty — the bowl stays where it is. Each piece of material mends a quarter of the device:

| Device | Material | Hits per piece |
|---|---|---|
| Wooden Pipe | any planks | 2 |
| Bong | Glass · Tinted Glass · the matching Stained Glass | 6 |
| Redstone Vaporizer | Iron Ingot | 8 |

Two of the same device can also be combined on an anvil, as tools can; the result keeps the left one's load, and whatever was packed in the right one is lost.

> **Good to know:** a device never breaks with hits left in its bowl. A new one runs out on the last hit of its last bowl, but Unbreaking, Mending and some repairs (a Glass mends a bong 6 hits, against its bowl of 4) can put the bar out of step with the bowl. When that happens the device holds at its last point until the bowl is smoked out, and breaks on the bowl's last hit — so a device down to one point still smokes one whole bowl, and that bowl is its last.

In Creative mode a hit spends no charge and no durability, and a spliff is not used up.

---

**See also:** [How smoking works](Smoking) · [Hash and Concentrates](Hash-and-Concentrates) · [Furniture and Decoration](Furniture-and-Decoration) · [Advancements](Advancements)
