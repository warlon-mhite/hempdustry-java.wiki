[Home](Home) › Growing › Genetics

*New in 2.2.*

Every hemp plant carries genetics, and hands them to its buds. Two things belong to the strain and never change: its **chemotype**, what it makes (THC, CBD, both, CBG or nothing), and its **terpene**, what it smells of. Four more are rolled for each plant when it is planted, from its strain's odds: its **potency band**, its hidden **quality gene**, its **resin** and its four **resistances**. At harvest, the quality gene and the care the plant had decide its buds' **tier**.

**On this page:** [Where to read it](#where-to-read-it) · [Chemotype](#chemotype) · [Terpene](#terpene) · [Potency band](#potency-band) · [Bud tiers and grow luck](#bud-tiers-and-grow-luck) · [Resin](#resin) · [Resistances](#resistances) · [Each strain's odds](#each-strains-odds) · [Buds from 2.1](#buds-from-21) · [Buds found in chests](#buds-found-in-chests)

Everything here is the same on Minecraft 26.3, 1.21.11 and 1.21.1, on Fabric and NeoForge. The numbers are the mod's own; a datapack can change them ([Datapacks](Datapacks), [Custom Strains](Custom-Strains)).

## Where to read it

<img src="images/screens/genetics-tooltip.webp" alt="A White Widow bud's tooltip: THC-dominant, High potency, Very resinous, Top Shelf, nerolidol">

| | Says |
|---|---|
| **Buds** | chemotype, potency band, resin (unless average), tier, then the terpene's name in its own colour. A Top Shelf bud's name is aqua and an Epic one's light purple, as vanilla's rare and epic items |
| **Seeds** | chemotype and terpene. A seed carries nothing of its own: every plant rolls its genes from its strain's odds when it is planted, whatever plant the seed came from |
| **Leaves, schwag, decarboxylated and scorched hemp, hash, butter, edibles** | chemotype. A leaf from a High or Extra-High plant also says *High potency*; kief and the hash made from it also give their tier (charas has none) |
| **A growing plant** | nothing: the quality gene and the resistances stay hidden, and show only in how the plant fares |

A cannabinoid-free bud shows no band and no resin: it has nothing for them to measure.

An operator can read everything a plant holds, its tier odds and why it grows as it does with `/hempdustry inspect` ([Commands](Commands)).

## Chemotype

<img src="images/screens/genetics-tooltip-cbd.webp" alt="A Cherry Wine bud's tooltip: CBD-dominant, High potency, Very resinous, Top Shelf, geraniol">

What a plant makes, and so what everything made from it carries: its leaves, its schwag, its hash and the butter and edibles they go into. It is the strain's, never a single plant's.

| Chemotype | THC | CBD | Plants |
|---|---|---|---|
| **THC-dominant** | full | none | Purple Kush, Lemon Haze, Warped Kush, Crimson Weed, White Widow, Maui Wowie |
| **Balanced** | half | half | Beldía, Ruderalis, Ender Haze, Ditchweed |
| **CBD-dominant** | none | full | Cherry Wine, Industrial Hemp |
| **CBG-dominant** | none | none | Echo OG |
| **Cannabinoid-free** | none | none | Dud Weed |

- **In smoke**, the high follows the THC. A balanced bud is half a THC-dominant one, rounded down but never below a dose of one, so a balanced bud, a pipe of two and a bong of three are each a dose of one. A load with no THC gets no high and no green-out. CBD effects (Cherry Wine's) stay at level I and last by the CBD smoked: 2.5 seconds per CBD-dominant bud's worth, 7.5 seconds at most, whatever the device or the tier. A strain's own effects, Echo OG's Hush among them, come whatever its chemotype. [Smoking](Smoking) has the details.
- **In the kitchen**, the Decarboxylator, the Infuser and bhang refuse CBG-dominant and cannabinoid-free hemp: there is nothing in it for an edible to carry. The Infuser keeps a THC dose and a CBD dose ([Cannabutter](Cannabutter)).
- **A crafting grid never mixes two chemotypes.** Nine leaves make a block of one kind, a spliff burns one material, and a grid holding two chemotypes of leaves or hash makes nothing. A bud is its strain, so it may meet hash of another chemotype in a hash spliff or a moon rock; each keeps its own. Only the Infuser, the Sifting Box and bhang mix THC-dominant, balanced and CBD-dominant hemp, as a dose would: two thirds THC or more is THC-dominant, a third or less CBD-dominant, anything between balanced. The Sifting Box sifts CBG-dominant hemp only with its own kind, and takes nothing from cannabinoid-free hemp.
- **The furnace keeps it**: a CBD leaf smelts to CBD scorched hemp.
- **Charas**: a cannabinoid-free plant never gives any.

## Terpene

The smell a strain is known for, named on its buds and seeds in its own colour. **It changes no effect.** The colour tints the strain's smoke (a third of the way from grey) and its vapour (a quarter of the way from white), and the puff of a [Stash Jar](Stash-Jar).

| Terpene | Smells of | Colour | Plants |
|---|---|---|---|
| **Limonene** | lemon | yellow | Lemon Haze |
| **Linalool** | lavender | lavender | Purple Kush |
| **Myrcene** | ripe mango | orange | Beldía |
| **Caryophyllene** | black pepper | warm red | Crimson Weed |
| **Pinene** | pine needles | pine green | Ruderalis |
| **Eucalyptol** | eucalyptus | cool blue | Warped Kush |
| **Terpinolene** | green apple, lilac | fresh green | Ender Haze |
| **Geraniol** | rose | pink | Cherry Wine |
| **Nerolidol** | bark, wood | brown | White Widow |
| **Humulene** | hops | dried-hop olive | Industrial Hemp, Ditchweed, Dud Weed |
| **Borneol** | camphor, cold earth | sculk teal | Echo OG |
| **Ocimene** | basil, mango | sea blue | Maui Wowie |

## Potency band

How much a plant makes: **Low**, **Mid**, **High** or **Extra-High**, rolled from its strain's odds. Extra-High is rare, and most strains never roll it. The band is a number the oven and the bowl read, nothing you see on the plant.

| Band | Decarboxylator, per bud | In a bowl, against a Mid bud |
|---|---|---|
| **Low** | 3 Decarboxylated Hemp | three quarters of the THC: its high lasts an eighth shorter |
| **Mid** | 4 | the dose a bud has always been |
| **High** | 5 | a quarter more THC: its high lasts an eighth longer |
| **Extra-High** (red on the tooltip) | 6 | half again the THC: two in a pipe are a full green-out dose, and the strongest bong gives Hunger IV |

- **The level rounds down, the rest buys time.** Buds of mixed bands in one load come out at their average.
- **A leaf from a High or Extra-High plant** is marked *High potency* and bakes into one more Decarboxylated Hemp than a plain leaf. A Block of Hemp Leaves holds leaves of one mark only.
- **Nothing after the oven carries a band.** Kief, hash and butter have none: the Decarboxylated Hemp count has already paid for it.
- CBD follows the band too: a High Cherry Wine bud carries a quarter more CBD.

## Bud tiers and grow luck

How well a harvest was grown: **Mids**, **Dank**, **Top Shelf** or **Epic**, weakest first. **One roll a harvest**: every bud that plant gives, Fortune's extras included, shares the tier. Schwag is below the ladder and has no tier.

### What a tier changes

Smoothness and length, never strength. A tier scales how long its own buds' effects last, and the odds of the hit's cough, Nausea and green-out:

| Tier | Effects last | Cough odds | Nausea odds | Green-out odds |
|---|---|---|---|---|
| **Mids** | ×0.75 | ×1.5 | as in 2.1 | as in 2.1 |
| **Dank** | ×1 | as in 2.1 | ×0.75 | ×0.75 |
| **Top Shelf** (aqua) | ×1.25 | ×0.5 | ×0.5 | ×0.5 |
| **Epic** (light purple) | ×1.5 | never | never | ×0.25 |

- CBD effects keep their own clock, untouched by the tier. The odds of a hit follow the tier of what most of the load is. A spliff rolled from buds of different tiers smokes as its weakest bud.
- **Nothing in the kitchen**: the oven boils off what a tier buys, so Decarboxylated Hemp, butter and edibles carry none.
- **Kief and hash** take the average tier of what went into the batch, to the nearest tier ([Hash and Concentrates](Hash-and-Concentrates)). Charas, rubbed off a living plant before any harvest, counts as Dank.
- A [Stash Jar](Stash-Jar) blends a strain's tiers evenly, never above its best bud or below its worst.

### Grow luck

The tier is rolled from the plant's **grow luck**, the sum of:

| | Adds |
|---|---|
| the strain's **base luck** | 0 for most; **+2** for Warped Kush, Crimson Weed and Echo OG, which can take no light or tray; **−1** for Beldía |
| the plant's hidden **quality gene** | poor −1, average 0, good +1, elite +2 |
| **each trim window used** | +1, so +2 for a plant trimmed in both ([Growing Hemp](Growing-Hemp#trimming)) |
| **the light it grew under, from start to finish** | **the sun +1** for a plant under open sky or glass at every growth step, whatever lamp hangs over it too; out of the sun, **a Grow Lamp +2** and **a lamp +1** (a redstone lamp, a copper bulb), as the plant's [light record](Indoor-Growing#the-light-record) keeps them; glowstone, lanterns and the like 0 |
| **a working Hydro Tray** | +1, only if the tray had water, food and its pump on at every growth step |
| **the harvesting player's Luck** | +1 per level of Luck, −1 per level of Bad Luck. A machine, a mob or an explosion has none |

So a field plant trimmed twice reaches +3 (the sun and its trims), a greenhouse plant in a Hydro Tray +4, and a sealed room under Grow Lamps, in a Hydro Tray, +5: **keeping the sun out is the way to the best buds.** A plant that loses the sun at any step keeps no sun bonus, and the light record keeps only the weakest light a plant grew under, so a lamp hung over it halfway counts for nothing.

**A stressed or mildewed plant does not roll: every bud is Mids.** A harvest that reaches no plant record (a loot table rolled by a command, another mod's planter that grows no plant of this mod) gives Mids too.

| Grow luck | Mids | Dank | Top Shelf | Epic |
|---|---|---|---|---|
| −1 | 69% | 31% | | |
| 0 | 63% | 37% | | |
| 1 | 53% | 41% | 6% | |
| 2 | 42% | 45% | 13% | |
| 3 | 32% | 49% | 19% | |
| 4 | 21% | 53% | 25% | 2% |
| 5 | 10% | 56% | 30% | 4% |
| 6 | | 58% | 36% | 6% |
| 7 | | 56% | 37% | 7% |
| 8 | | 54% | 38% | 8% |
| 9 | | 52% | 39% | 9% |

Top Shelf needs a grow luck of 1, Epic 4, and from 6 a harvest is never Mids. No single thing gets you there: genetics, care and setup together.

<details><summary>The roll, exactly</summary>

Each tier weighs `max(⌊w + q × L⌋, 0)` at grow luck L, the formula vanilla's loot tables use for a pool's weight and quality: Mids w 60, q −10; Dank 35, +4; Top Shelf 0, +6; Epic −6, +2. One weighted draw picks the tier.

</details>

> **Tip:** Luck counts at the moment you break the plant. A Ruderalis smoke gives Luck, and a White Widow smoke gives Bad Luck.

## Resin

How resinous a plant is, in five steps: **very low**, **low**, **average**, **resinous** and **very resinous** (the tooltip names all but average). Resin decides how much kief a bud gives at the Sifting Box and the odds of charas when you rub the ripe plant. **It never makes a stronger hash.**

A strain's resin also has a **texture**: **dry** resin pays its bonus at the sieve, **sticky** resin in full at the rub and half at the sieve, and **even** resin half at each. A low step costs in full on both.

| Resin | Kief from a bud, dry · even · sticky | Charas from a rub, dry · even · sticky |
|---|---|---|
| very low | ×0.5 | 1 in 8 |
| low | ×0.75 | 1 in 6 |
| average | ×1 | 1 in 4 |
| resinous | ×1.5 · ×1.25 · ×1.25 | 1 in 4 · about 1 in 3.4 · 1 in 3 |
| very resinous | ×2 · ×1.5 · ×1.5 | 1 in 4 · 3 in 8 · 1 in 2 |

A plant that grew under any light but the sun, or was stressed, rubs at half those odds. A cannabinoid-free plant never gives charas. Rubbing is on [Growing Hemp](Growing-Hemp#rubbing-a-ripe-plant-for-charas); the sieve on [Hash and Concentrates](Hash-and-Concentrates).

## Resistances

How hardy a plant is against four things, each rolled on its own and hidden:

| Resistance to | Against |
|---|---|
| **dry ground** | a growth step in a dry pot or tray, or on bone-dry farmland |
| **overwatering** | a bottle poured into a wet pot, a tray with water and its pump off, bone meal on a flowering plant in a fed bed |
| **light** | losing its light while flowering |
| **mildew** | catching powdery mildew, and its spread from a neighbour ([Grow Climate](Grow-Climate)) |

Each is one of five steps. A step multiplies the odds of every cause it covers:

| Step | Odds of stress or mildew | A lost light |
|---|---|---|
| **very weak** | ×2 | stresses it from stage 3, a stage before flowering |
| **weak** | ×1.5 | stresses it from stage 3 |
| **neutral** | ×1 | stresses it from stage 4, as in 2.1 |
| **resistant** | ×0.5 | ignored one time in two |
| **very resistant** | ×0.25 | ignored three times in four |

So a dry pot's 1 in 3 becomes 2 in 3 for a very weak plant and 1 in 12 for a very resistant one. A resistant plant is never immune: it still needs water. What stress does is on [Growing Hemp](Growing-Hemp#stress-and-schwag-in-a-field) and [Indoor Growing](Indoor-Growing#stress).

A strain names its most likely step; its plants spread around it: 60% on it, 25% one step away and 15% two away, split between both sides.

| Most likely | very weak | weak | neutral | resistant | very resistant |
|---|---|---|---|---|---|
| very weak | 60% | 25% | 15% | | |
| weak | 19% | 62% | 12% | 7% | |
| neutral | 7% | 12% | 62% | 12% | 7% |
| resistant | | 7% | 12% | 62% | 19% |
| very resistant | | | 15% | 25% | 60% |

## Each strain's odds

What each strain's plants roll. Industrial Hemp grows no buds, so it has no band, gene or tier; Ditchweed is a wild plant that drops schwag.

**Chemotype, terpene and potency band** (Low · Mid · High · Extra-High):

| Strain | Chemotype | Terpene | Band odds |
|---|---|---|---|
| <img src="images/icons/indica_buds.png" width="32" height="32" alt=""> **Purple Kush** | THC-dominant | linalool | 25 · 50 · 25 · 0 |
| <img src="images/icons/sativa_buds.png" width="32" height="32" alt=""> **Lemon Haze** | THC-dominant | limonene | 25 · 50 · 25 · 0 |
| <img src="images/icons/beldia_buds.png" width="32" height="32" alt=""> **Beldía** | balanced | myrcene | 30 · 50 · 20 · 0 |
| <img src="images/icons/ruderalis_buds.png" width="32" height="32" alt=""> **Ruderalis** | balanced | pinene | 50 · 40 · 10 · 0 |
| <img src="images/icons/warped_kush_buds.png" width="32" height="32" alt=""> **Warped Kush** | THC-dominant | eucalyptol | 20 · 50 · 25 · 5 |
| <img src="images/icons/crimson_buds.png" width="32" height="32" alt=""> **Crimson Weed** | THC-dominant | caryophyllene | 20 · 50 · 25 · 5 |
| <img src="images/icons/ender_haze_buds.png" width="32" height="32" alt=""> **Ender Haze** | balanced | terpinolene | 28 · 50 · 20 · 2 |
| <img src="images/icons/cherry_wine_buds.png" width="32" height="32" alt=""> **Cherry Wine** | CBD-dominant | geraniol | 40 · 50 · 10 · 0 |
| <img src="images/icons/white_widow_buds.png" width="32" height="32" alt=""> **White Widow** | THC-dominant | nerolidol | 20 · 50 · 25 · 5 |
| <img src="images/icons/dud_weed_buds.png" width="32" height="32" alt=""> **Dud Weed** | cannabinoid-free | humulene | 60 · 40 · 0 · 0 |
| <img src="images/icons/echo_og_buds.png" width="32" height="32" alt=""> **Echo OG** | CBG-dominant | borneol | 20 · 50 · 25 · 5 |
| <img src="images/icons/maui_wowie_buds.png" width="32" height="32" alt=""> **Maui Wowie** | THC-dominant | ocimene | 25 · 50 · 25 · 0 |
| <img src="images/icons/industrial_hemp_seeds.png" width="32" height="32" alt=""> **Industrial Hemp** | CBD-dominant | humulene | no buds |
| <img src="images/icons/ditchweed.png" width="32" height="32" alt=""> **Ditchweed** | balanced | humulene | schwag only |

**Grow luck**: base luck, quality gene odds (poor · average · good · elite), and the tiers of an untended plant (no trims, no light bonus, no tray, no Luck), which is also what a bud found in a chest rolls. Care adds to it as in [Grow luck](#grow-luck).

| Strain | Base luck | Quality gene | Untended: Mids · Dank · Top Shelf |
|---|---|---|---|
| **Purple Kush** | 0 | 20 · 50 · 25 · 5 | 61% · 37% · 2% |
| **Lemon Haze** | 0 | 25 · 50 · 20 · 5 | 62% · 37% · 2% |
| **Beldía** | −1 | 25 · 50 · 20 · 5 | 69% · 31% · under 1% |
| **Ruderalis** | 0 | 30 · 50 · 18 · 2 | 63% · 36% · 1% |
| **Warped Kush** | +2 | 15 · 50 · 25 · 10 | 39% · 46% · 14% |
| **Crimson Weed** | +2 | 15 · 50 · 25 · 10 | 39% · 46% · 14% |
| **Ender Haze** | 0 | 15 · 45 · 30 · 10 | 59% · 38% · 3% |
| **Cherry Wine** | 0 | 20 · 50 · 25 · 5 | 61% · 37% · 2% |
| **White Widow** | 0 | 18 · 48 · 28 · 6 | 60% · 37% · 3% |
| **Dud Weed** | 0 | 30 · 50 · 18 · 2 | 63% · 36% · 1% |
| **Echo OG** | +2 | 12 · 46 · 32 · 10 | 38% · 47% · 15% |
| **Maui Wowie** | 0 | 20 · 50 · 25 · 5 | 61% · 37% · 2% |

An untended plant is Epic only for the three strains with base luck +2 (Warped Kush, Crimson Weed, Echo OG), about one harvest in 500, which the table leaves out. Ruderalis takes no shears, no lamp and no tray, so its gene and your Luck are all it has.

**Resin** (very low · low · average · resinous · very resinous) **and resistances** (the most likely step):

| Strain | Resin | Texture | Dry ground | Overwatering | Light | Mildew |
|---|---|---|---|---|---|---|
| **Purple Kush** | 0 · 5 · 25 · 50 · 20 | even | neutral | resistant | neutral | weak |
| **Lemon Haze** | 10 · 40 · 40 · 10 · 0 | even | resistant | weak | neutral | resistant |
| **Beldía** | 0 · 0 · 0 · 20 · 80 | dry | very resistant | weak | neutral | resistant |
| **Ruderalis** | 25 · 50 · 25 · 0 · 0 | dry | resistant | neutral | very resistant | neutral |
| **Warped Kush** | 0 · 0 · 10 · 30 · 60 | sticky | resistant | neutral | very resistant | neutral |
| **Crimson Weed** | 0 · 0 · 20 · 50 · 30 | sticky | resistant | neutral | very resistant | neutral |
| **Ender Haze** | 5 · 25 · 50 · 15 · 5 | even | neutral | weak | resistant | resistant |
| **Cherry Wine** | 0 · 10 · 30 · 45 · 15 | even | neutral | resistant | neutral | weak |
| **White Widow** | 0 · 0 · 15 · 50 · 35 | sticky | neutral | neutral | very weak | neutral |
| **Dud Weed** | 80 · 12 · 8 · 0 · 0 | even | very resistant | very resistant | resistant | very resistant |
| **Echo OG** | 15 · 40 · 35 · 10 · 0 | even | neutral | neutral | very weak | weak |
| **Maui Wowie** | 5 · 35 · 45 · 15 · 0 | sticky | weak | very resistant | neutral | very resistant |

A resistance only matters where its cause can reach the plant: Industrial Hemp, Warped Kush, Crimson Weed, Ruderalis and Ender Haze never catch mildew, and a plant standing in water (Maui Wowie) never does either.

## Buds from 2.1

A world from 2.1 opens whole, and its buds stack with the ones 2.2 makes:

- **Buds** read **Mid**, **Dank** and **average** resin, except Beldía buds, which read **very resinous**: they sift as they always did, two levels a bud.
- A bud's chemotype is always its strain's, so an old **Beldía** bud is **balanced** now. Leaves, schwag, hash, Decarboxylated Hemp, butter and edibles made in 2.1 read **THC-dominant**, as they were.
- Kief and hash from 2.1 read **Dank**.
- **Plants** sown in 2.1 roll their genes the first time they load.

A new Mid, Dank, average bud is the same item as an old one, and stacks with it.

## Buds found in chests

Buds found as loot (Echo OG in an Ancient City, Maui Wowie in buried treasure, Warped Kush in a bastion's treasure room) roll their band, tier and resin as an untended plant of their strain would: the strain's base luck and a quality gene, nothing else. A wild plant you break is the same, plus your own Luck. Where to find them is on [Finding Hemp](Finding-Hemp).

**See also:** [Growing Hemp](Growing-Hemp) · [Indoor Growing](Indoor-Growing) · [Grow Climate](Grow-Climate) · [Strains](Strains) · [Stash Jar](Stash-Jar) · [Smoking](Smoking) · [Hash and Concentrates](Hash-and-Concentrates)
