[Home](Home) › Growing › Stash Jar

*New in 2.2.*

A jar for your buds: a bundle in the inventory, a block on a shelf. Since 2.2 every bud carries its tier, potency band and resin ([Genetics](Genetics)), so one strain's harvest no longer fits in one stack. A Stash Jar puts it back together: each strain's buds go in as one, and come out evenly blended. It also keeps their smell in, which matters, because **creepers can smell a stash**.

**On this page:** [The four jars](#the-four-jars) · [What a jar holds](#what-a-jar-holds) · [In the inventory](#in-the-inventory) · [Set down](#set-down) · [Blending](#blending) · [The puff](#the-puff) · [Hoppers, pipes and comparators](#hoppers-pipes-and-comparators) · [Christmas](#christmas) · [Creepers smell a stash](#creepers-smell-a-stash) · [Advancements](#advancements)

Everything here is the same on Minecraft 26.3, 1.21.11 and 1.21.1, on Fabric and on NeoForge, except what is marked *On Minecraft 1.21.1*.

![Nine filled Stash Jars on a shelf, plain, Gilded, Diamond and Netherite](images/screens/stash-jars.webp)

## The four jars

| | Jar | Made from | Holds | Slots of 64 |
|---|---|---|---|---|
| <img src="images/icons/stash_jar.png" width="32" height="32" alt=""> | **Stash Jar** | three glass and a hemp planks slab | 128 | 2 |
| <img src="images/icons/gilded_stash_jar.png" width="32" height="32" alt=""> | **Gilded Stash Jar** | a Stash Jar ringed with eight gold ingots | 256 | 4 |
| <img src="images/icons/diamond_stash_jar.png" width="32" height="32" alt=""> | **Diamond Stash Jar** | a Gilded Stash Jar ringed with eight diamonds | 512 | 8 |
| <img src="images/icons/netherite_stash_jar.png" width="32" height="32" alt=""> | **Netherite Stash Jar** | a Diamond Stash Jar, a netherite ingot and a netherite upgrade at the smithing table | 1,024 | 16 |

```
  S
G   G
  G
```
S = **Hemp Planks Slab** · G = Glass (plain glass, not stained) → **Stash Jar**, in the shape of a bottle with its lid on.

```
g g g
g J g
g g g
```
J = **Stash Jar** · g = Gold Ingot → **Gilded Stash Jar**. A Gilded Stash Jar ringed with eight Diamonds → **Diamond Stash Jar**. Each step needs the jar just below it: a plain jar with diamonds makes nothing.

**Every upgrade keeps the stash**, and a name given at an anvil too. The recipe book cannot show the two ring upgrades; JEI and REI list them in their crafting pages.

The **Netherite Stash Jar** survives fire and lava as netherite gear does. Any other jar burnt or blown up as an item lets its buds out, as a bundle or a shulker box does, and then they burn with everything else.

A jar does not stack, and it never goes inside a bundle, a shulker box or another jar. It goes in a chest like any item.

## What a jar holds

Buds of every strain and **Schwag**, mixed, and nothing else: no seeds, no leaves, no hash or kief. A datapack can add its own buds through the tag `#hempdustry:stash_jar_storable` ([Tags](Tags)).

**Room is counted in slots of 64, per strain.** Each strain (and schwag) fills whole slots: 64 Purple Kush take one slot, 65 take two. So a jar of one strain holds the most, and every other strain costs room. A plain Stash Jar holding one Purple Kush bud and one Lemon Haze bud has both its slots taken: it still takes 63 more of each, but no third strain. The tooltip then says *No slot left for another strain*, and the jar turns a new strain away.

Two buds of one strain with different chemotypes count as two kinds, and so does a bud renamed at an anvil: each takes slots of its own.

## In the inventory

The jar works like a bundle:

- **Put buds in:** pick up a stack of buds and left-click it onto the jar, or pick up the jar and left-click it onto a stack of buds. As many go in as there is room for; the rest stays where it was.
- **Take buds out:** right-click the jar onto an empty slot, or right-click the jar with nothing on the cursor. Out comes the best stack of the strain put in last, up to 64.
- **Choose the strain:** scroll over the jar with the mouse to pick which strain comes out next, as with a bundle. *On Minecraft 1.21.1 there is no scroll choice: the strain put in last always comes first.*
- **The tooltip** lists what each strain would give back, best first: *Purple Kush ×11: 3 Dank, 8 Mids*, with the band where it is not Mid and the resin where it is not average.
- **The bar** under the jar shows how full it is against its own size, and **turns red when the jar is full**. A full jar, or one with no slot for a new strain, turns an item away with a sound of its own, two dull knocks on packed glass (subtitle *Stash Jar full*).

Right-clicking with a jar in your hand places it; it never throws its buds out the way a bundle can.

## Set down

A jar stands upright on any block that would hold a lantern, or on a rail's footing (a hopper's rim works). Once down it stays, like a shulker box: it does not fall when the block under it goes.

- **Right-click it with buds** to put the stack in, as many as fit.
- **Right-click it with an empty hand** to take out the best stack of the strain put in last. A jar set down forgets any scroll choice. The lid lifts for everyone around, and lets off [a puff of its smell](#the-puff).
- **It keeps water** it is set down in, as a lantern does, and leaves it behind when broken.
- **It drops itself with everything inside**, whatever breaks it: it breaks as quickly as glass, needs no Silk Touch, and a piston pops it off as it pops a shulker box. In Creative, breaking a jar that holds something drops it too.

The buds inside show through the glass, tinted with each strain's pistil colour, at four fill levels (empty, up to a third, up to two thirds, more). The item in the hotbar shows the same level.

An operator can read a placed jar with `/hempdustry inspect`: every kind inside and how many ([Commands](Commands)).

## Blending

A jar keeps each strain as one: it remembers how many buds there are and the sum of their tiers, bands and resin, and **spreads them back out as evenly as whole steps allow**, between the best and the worst that went in.

- **Nothing is made or lost.** Two Epic and two Mids Purple Kush come out as two Top Shelf and two Dank: the same six steps of quality, shared out. The best tier comes out with the best band and the best resin.
- **Nothing comes out better than the best bud that went in**, or worse than the worst.
- **The order does not matter**, and taking buds out and putting them back changes nothing.
- **Strains never mix, and nor do chemotypes.** Schwag is kept apart by chemotype as well.

So a strain's buds come out as at most four different stacks, usually one or two, where a field gives a dozen. The oven gives exactly the same Decarboxylated Hemp from blended buds as from the buds that went in. Tiers, bands and resin are on [Genetics](Genetics).

## The puff

Taking buds out of a placed jar by hand lets its smell out. The size of the puff tells you how good the whole jar is, not just the stack you took:

| The jar | The puff |
|---|---|
| stale, holding schwag | a sour reek that sinks off the rim |
| stale | one faint wisp of stale hay |
| soft | one faint wisp |
| decent | three wisps |
| strong | six wisps in a slow spiral, a little higher |
| epic | the lid pops, a double helix rises high and lingers, trichomes glint, and an amethyst chime rings for everyone near |

How the jar is judged: each bud counts for its tier (Mids 1, Dank 2, Top Shelf 3, Epic 4) and each schwag for −4; the jar takes the average, then **one step off for every other strain** (or schwag) inside. So a jar smells best holding one thing: a jar of nothing but Top Shelf is *strong*, a jar of Mids never gets past *soft*, and **the epic puff needs a jar of one strain, all Epic**. A little schwag drags a whole jar down.

The puff takes the smoke colour of what came out (each strain's terpene tints it); a stale jar's is the colour of stale hay. Everyone within 32 blocks sees it. Putting buds in, hoppers, pipes and a jar in the inventory let off no puff.

`terpenePuffs` in your own `config/hempdustry-client.json` hides the puff ([Configuration](Configuration#client)). The smell still gets out for the creepers.

## Hoppers, pipes and comparators

- **Hoppers and pipes** put buds and schwag in from any side, and take them out newest strain first, best buds first, the order an empty hand takes them. A hopper above a jar with no slot left for a strain moves on to its next item. A jar can stand on a hopper, which empties it.
- **Pipes and storage networks** are told how much room each strain has left, so they stop sending a kind the jar would turn away. A storage network sees each strain in a jar as its blended stacks, a few at most, where loose buds of one strain can be a dozen item types ([Modpack Guide](Modpack-Guide)).
- **A comparator** reads a jar as it reads a shulker box: 0 empty, 1 with one item, 15 full. It counts items, not slots, so a jar whose slots are all taken by a bud or two reads low though it takes no new strain.

None of these open the jar: no puff, and no smell for creepers.

## Christmas

From **24 to 26 December**, the days vanilla's chests are gift-wrapped, every Stash Jar is wrapped in a red ribbon with a gold-knotted bow, placed and in the inventory. The bow lifts with the lid. This follows your own computer's date.

Opened by hand on those days, by the server's date, a jar holding **any pinene** (Ruderalis buds, however few) adds the epic jar's double helix, trichome glints and chime to its own puff. The lid still lifts for the jar's true quality. It is only a look: nothing is given, and nothing stays after the day.

## Creepers smell a stash

Buds smell. A shut jar keeps the smell in; taking buds out lets it out, and creepers come for it.

### An opened stash

- **A Stash Jar you take buds out of by hand smells for two minutes.** Each take-out starts the two minutes again.
- **So does any other storage you take buds or schwag out of**: a chest (a double chest is one stash), a barrel, a shulker box, a hopper, a furnace, another mod's crate. It smells as an opened jar does, with no puff and no sound to warn you.
- **Every creeper within 8 blocks, plus 4 for each full stack inside, up to 24**, may come for it: a full Stash Jar is noticed from 16 blocks, a full Gilded jar or anything bigger from 24, at any height. Each creeper checks once a second; one stack draws one within seconds, four stacks draw every creeper in reach, and a lone bud draws about one creeper in three over the two minutes. There is no limit on how many come.
- **It walks to the stash as far as it can find a way, and waits there**, at the door or under the window, until the smell fades. Then it is an ordinary creeper again. It still only attacks a player it can see.

What never smells: **putting buds in**, opening a chest and looking, **hoppers, pipes** and machines, **the ender chest** (what is in it is yours, not the block's), storage you use without a menu (drawers), and a chest on a minecart, a boat or a donkey. Nothing of this is saved: an unloaded chunk or a server restart shuts every stash, and rejoining shuts the jars you carry.

### Loose buds give you away

Buds and schwag carried loose, anywhere in your inventory, the offhand and the cursor included, **let a creeper notice you sooner, within its usual 16 blocks**. The most visible change: **sneaking no longer hides a player carrying buds**, who is noticed at the full 16 blocks. Behind a creeper head, a creeper notices you at 10 blocks with a bud and 12 with a stack, instead of 8. Buds never take a creeper's reach past 16 blocks, and the creeper still has to see you.

**Bags leak.** Buds in a bundle count as loose, and so do buds in the backpacks of the mods the pack lists, carried or worn on the back ([Modpack Guide](Modpack-Guide)).

**Containers hold the smell in.** Buds in a Stash Jar, or in a chest, barrel or shulker box carried as an item, stay hidden. The one exception: when you take buds out of a jar you carry, every jar on you counts as loose for the next two minutes. Packed smokeables, hash, kief and edibles never smell.

All of this sits under the switch that sends creepers into hemp fields: `creepersSeekHemp` in the config, or the game rule `hempdustry:mobs_drawn_to_hemp` for one world ([Configuration](Configuration)).

## Advancements

On the Strains tab, **Good Stash** comes with your first jar of any kind, and **Apothecary**, a challenge, with a jar holding the buds of every strain ([Advancements](Advancements#the-strains-tab)).

---

**See also:** [Genetics](Genetics) · [Growing Hemp](Growing-Hemp) · [Strains](Strains) · [Items and Blocks](Items-and-Blocks) · [Advancements](Advancements)
