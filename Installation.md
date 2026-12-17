[Home](Home) › Getting started › Installation

Which file to download, what else you need, and how to update, move or remove the mod without losing anything. Written for players; if you run a server, read this and then the [Server Guide](Server-Guide).

**On this page:** [Which file?](#which-file) · [What you need](#what-you-need) · [Where to download](#where-to-download) · [Installing](#installing) · [Recipe viewers](#recipe-viewers) · [The update notice](#the-update-notice) · [Updating from 2.1 or 2.0](#updating-from-21-or-20) · [Moving a world to a newer Minecraft](#moving-a-world-to-a-newer-minecraft) · [Switching loaders](#switching-loaders) · [Uninstalling](#uninstalling)

## Which file?

Pick the file for your Minecraft version and your mod loader. The Fabric and NeoForge files have the same features, with the exceptions in the notes below. Minecraft 1.20.1 has Fabric and Forge files, and 1.18.2 and 1.16.5 a Forge file each, under the table.

**Minecraft 26.3, 1.21.11 and 1.21.1 keep getting updates, and have 2.2.0.** The other versions have a last build: it works and stays up for download, but gets no more fixes and has none of what 2.2 adds. To keep getting them, [move the world up](#moving-a-world-to-a-newer-minecraft) to a version that does.

| Minecraft | Fabric | NeoForge | |
|---|---|---|---|
| **26.3** | `hempdustry-fabric-2.2.0+26.3.jar` | `hempdustry-neoforge-2.2.0+26.3.jar` | updated |
| **1.21.11** | `hempdustry-fabric-2.2.0+1.21.11.jar` | `hempdustry-neoforge-2.2.0+1.21.11.jar` | updated |
| **1.21.1** | `hempdustry-fabric-2.2.0+1.21.1.jar` | `hempdustry-neoforge-2.2.0+1.21.1.jar` | updated |
| **26.2** | `hempdustry-fabric-2.1.2+26.2.jar` | `hempdustry-neoforge-2.1.2+26.2.jar` | last build |
| **26.1.2** | `hempdustry-fabric-2.1.2+26.1.2.jar` | `hempdustry-neoforge-2.1.2+26.1.2.jar` | last build |

A file name reads `hempdustry-<loader>-<mod version>+<Minecraft version>.jar`. The 2.2.0 files are on the [v2.2.0 release](https://github.com/warlon-mhite/hempdustry-java/releases/tag/v2.2.0), the 2.1.2 files on [v2.1.2](https://github.com/warlon-mhite/hempdustry-java/releases/tag/v2.1.2), and the 2.1.0 files on [v2.1.0](https://github.com/warlon-mhite/hempdustry-java/releases/tag/v2.1.0).

> **Minecraft 1.20.1, on Fabric and Forge:** `hempdustry-fabric-2.1.2+1.20.1.jar` and `hempdustry-forge-2.1.2+1.20.1.jar`, the last build for 1.20.1. The same content as 2.1.2 on 1.21.1, on Java 17. A 1.20.1 world opens whole on 1.21.1 or newer with 2.1.1 or newer there, 2.2.0 included.

> **Minecraft 1.18.2, on Forge:** `hempdustry-forge-2.1.0+1.18.2.jar`, the last build for 1.18.2. It is made so a Hemp-Craft or GanjaCraft world can be kept: it opens one and converts it. It runs on Java 17 and goes without the few things Minecraft 1.18.2 cannot hold. Everything about it: [Minecraft 1.18.2 and Hemp-Craft](Minecraft-1.18.2-and-Hemp-Craft).

> **Minecraft 1.16.5, on Forge:** `hempdustry-forge-2.1.0+1.16.5.jar`, the last build for 1.16.5. It is made so a GanjaCraft world can be kept: it opens one and converts it. It runs on Java 8 and goes without the few things Minecraft 1.16.5 cannot hold. Everything about it: [Minecraft 1.16.5 and GanjaCraft](Minecraft-1.16.5-and-GanjaCraft).

Each jar loads only on its own Minecraft version: the 1.21.11 file will not start on 1.21.10 or 1.21.12, nor the 26.2 file on 26.3, and there is no build for 26.1 or 26.1.1, for 1.21.2 to 1.21.10, for 1.20.2 to 1.21, for 1.17 to 1.18.1, for 1.19 to 1.20, for 1.16.4 or older, for Forge on any version but 1.20.1, 1.18.2 and 1.16.5, or for Bedrock. If you are on one of those, see the [FAQ](FAQ#is-there-a-version-for-bedrock-forge-or-an-older-minecraft).

> **Minecraft 26.x.** The 26.x builds run on Java 25 and have a few things the older versions cannot: a footbag, jelly legs, The Munchies, vanilla's sulfur gas against powdery mildew and more. 26.3 has all of them; 26.2 and 26.1.2 are on 2.1.2, and 26.1.2 lacks the footbag, jelly legs and mildew, which need 26.2. [What is different there](Minecraft-26.x).

> **Not on 1.21.1 and 1.20.1.** The **Hemp Shelf** (vanilla has no shelves before 1.21.9), the **Hemp Harness** (the happy ghast arrived in 1.21.6) and bundles made from canvas (on 1.21.1 the bundle is still an experiment). A 1.21.1 or 1.20.1 world moved up to 1.21.11 gains them.

> **2.2 on Minecraft 1.21.1.** 1.21.1 has no pale garden, so **White Widow** grows nowhere wild there: its seeds come from woodland mansion chests. The End has no sky light on 1.21.1, so **Ender Haze** on end stone with nothing over it grows as if by day; under a roof it needs a light like any crop. A **Stash Jar** in the inventory works like 1.21.1's bundle: a right-click takes out the stack put in last. Everything else in 2.2 is the same as on 1.21.11 and 26.3.

## What you need

| | Java | Fabric | NeoForge |
|---|---|---|---|
| **Minecraft 26.3** | 25 or newer | Fabric Loader 0.20.1 or newer, and Fabric API 0.165.0+26.3 or newer | NeoForge 26.3.0.101 or newer |
| **Minecraft 26.2** | 25 or newer | Fabric Loader 0.20.1 or newer, and Fabric API 0.161.0+26.2 or newer | NeoForge 26.2.0.93 or newer |
| **Minecraft 1.21.11** | 21 or newer | Fabric Loader 0.18.2 or newer, and Fabric API 0.139.4+1.21.11 or newer | NeoForge 21.11.45 or newer |
| **Minecraft 1.21.1** | 21 or newer | Fabric Loader 0.16.5 or newer, and Fabric API 0.105.0+1.21.1 or newer | NeoForge 21.1.209 or newer |
| **Minecraft 26.1.2** | 25 or newer | Fabric Loader 0.20.1 or newer, and Fabric API 0.155.3+26.1.2 or newer | NeoForge 26.1.2.126 or newer |
| **Minecraft 1.20.1** | 17 or newer | Fabric Loader 0.15.11 or newer, and Fabric API 0.92.2+1.20.1 or newer | no NeoForge build: **Forge** 47.4.0 or newer |
| **Minecraft 1.18.2** | 17 or newer | no Fabric build | no NeoForge on 1.18.2: **Forge** 40.3.12 or newer |
| **Minecraft 1.16.5** | 8 or newer | no Fabric build | no NeoForge on 1.16.5: **Forge** 36.2.39 or newer |

- **On NeoForge the mod needs nothing else.** On Fabric it needs [Fabric API](https://modrinth.com/mod/fabric-api), which is a separate download.
- **Java 21** is what Minecraft 1.21 runs on anyway, **Java 25** what 26.x runs on, **Java 17** what 1.20.1 and 1.18.2 run on, and **Java 8** what 1.16.5 runs on. The official launcher, and most others, bring their own; you only need to think about it on a server you set up by hand.
- **Install it on both sides.** In single player, your game is both, so one copy in your `mods` folder is all it takes. On a server, the server needs it and so does every player who joins.

If your loader or Fabric API is too old, the loader says so when the game starts, naming the version it wants.

## Where to download

The same files are posted everywhere:

- [GitHub releases](https://github.com/warlon-mhite/hempdustry-java/releases)
- [CurseForge](https://www.curseforge.com/minecraft/mc-mods/ganjacraft) (the listing still carries the mod's old name in its address)
- [NexusMods](https://www.nexusmods.com/minecraft/mods/218)
- Modrinth: [the listing](https://modrinth.com/mod/hempdustry) is still in review, so it is coming but not there yet.

The [website](https://hempdustry.fun/) and the [source code](https://github.com/warlon-mhite/hempdustry-java) are public too.

## Installing

1. Install **Fabric Loader** or **NeoForge** (**Forge** on 1.20.1, 1.18.2 and 1.16.5) for your Minecraft version, using its own installer or your launcher's.
2. **On Fabric**, put the Fabric API jar in your `mods` folder.
3. Put the Hempdustry jar for your loader and version in the same `mods` folder.
4. Start the game. A Hempdustry tab in the creative inventory is the quickest sign that it loaded. (Its two advancement tabs appear only once they have something in them: the Hempdustry tab with your first hemp seed, the Strains tab with your first buds, the way vanilla's tabs wait for their first advancement.)

**On a server** the same jar goes in the server's `mods` folder; there is no separate server file. Each player needs the same jar in their own game.

## Recipe viewers

Optional, but they are the easiest way to learn the mod. Install one alongside it:

| Viewer | Minecraft 26.3 | Minecraft 26.2 | Minecraft 1.21.11 | Minecraft 1.21.1 | Minecraft 1.16.5 |
|---|---|---|---|---|---|
| **JEI** | yes, both loaders | yes, both loaders | yes, both loaders | yes, both loaders | yes (JEI 7) |
| **REI** | yes, both loaders (on NeoForge with Architectury API 22.0.5 or newer) | Fabric only: REI does not run on NeoForge 26.2 | yes, both loaders | yes, both loaders | no |
| **EMI** | no | no | no: EMI has never been released past 1.21.1 | yes, both loaders | no |

On **Minecraft 26.1.2**, JEI and REI work on both loaders (REI with Architectury API beside it); there is no EMI. On **Minecraft 1.20.1**, JEI, REI and EMI all work on both loaders (REI on Forge needs Architectury and Cloth Config). On **Minecraft 1.18.2** the viewers are JEI 10 and REI 8 (REI needs Architectury and Cloth Config beside it); there is no EMI.

With a viewer you get more than the crafting recipes. Hempdustry adds pages for its machines (the Decarboxylator, the Infuser, the Hemp Press and the Sifting Box), for packing a pipe or a bong, for the cauldron steps, and an **In the World** page for the things that have no recipe at all: trimming a plant, rubbing it for charas, cutting a hash bar, and so on. The Grow Pot, Hydro Tray, Grow Lamp and every bong get an information page. None of this is in the vanilla recipe book.

> **On a dedicated server (Minecraft 1.21.11 and 26.x):** since Minecraft 1.21.2 a server no longer sends players its recipes, so JEI shows Hempdustry's crafting recipes only if JEI is installed **on the server too**. The machine and packing pages show either way. On Minecraft 1.21.1 and older the server still sends its recipes, so this does not come up.

## The update notice

When a newer Hempdustry exists, the first world you join after starting the game shows one line in chat:

> *Hempdustry 2.2.0+1.21.11 is available. You have 2.1.2+1.21.11.* **Download it**

Click **Download it** to open the download page. It appears once each time you start the game, never more, and only when there really is something newer.

**Where it looks.** Two places, and it believes whichever offers the newer version:

1. a small file kept in the mod's own GitHub repository, which is the only way to reach players who got the mod from CurseForge or NexusMods (neither site lets a mod ask them, because their APIs need a private key that cannot be shipped inside a jar);
2. Modrinth's public listing, once it is live.

It asks about your Minecraft version and announces only what the project has published for everyone: a beta is not pushed to players on a stable release, but a player on a beta is told when the full release lands. The requests say which version of the mod, which Minecraft version and which loader you run, and nothing else. If neither place answers within five seconds (you are offline, say), it says nothing and tries again next time. A dedicated server never asks: the check runs only in a player's game.

**Turning it off.** *Changed in 2.2:* your own settings live in a file of their own, `config/hempdustry-client.json` in your game folder, so a modpack update no longer puts them back. Set `updateCheck` in its `client` section to `false`:

```json
"client": {
  "updateCheck": false
}
```

It takes effect the next time you start the game (or at once with `/hempdustry reload` in a world you host). The same file holds your other preferences: how strongly hemp takes the biome's colour, the wisps off ripe plants, the smoking animations, and the puffs from a Grow Fan and a Stash Jar ([Configuration](Configuration)). The first time 2.2 starts, it fills this file from the `client` section of `config/hempdustry.json`, so whatever you had set there carries over; after that the old section is no longer read.

**For modpacks.** A pack usually wants the notice off, since the pack decides when the mod updates. Set `updateCheck` to `false` in the `client` section of the `config/hempdustry.json` you ship: a player's game starts its own `hempdustry-client.json` from it. Don't ship `hempdustry-client.json` itself; it is each player's.

## Updating from 2.1 or 2.0

**Swap the jar and open your world. There is nothing else to do.** Since 2.0.2, a world made with any version of Hempdustry 2 opens on every later one, betas included, and so do the datapacks and resource packs that worked with it ([Stability Promise](Stability-Promise)). Keeping a backup before any update is still good sense, with this mod or any other. Your `config/hempdustry.json` keeps your settings; new settings appear in it at their defaults the first time a new version starts.

**From 2.1 to 2.2.** *New in 2.2:* everything already in your world stays as it was, and still stacks with what 2.2 makes:

- **Buds, leaves and hash you already have** read as average: a Mid potency band, the Dank tier and average resin (an old Beldía bud as very resinous), each bud with its strain's chemotype (Beldía balanced), leaves and hash THC-dominant. None of the [genetics](Genetics) changes them.
- **Plants already in the ground** roll their genes the first time they load.
- **Your client settings** move to `config/hempdustry-client.json`, started once from the old `client` section ([above](#the-update-notice)).
- A few things play differently. **Every smokeable is drawn**: hold the use key until it is done, as the bong already was, and let go early to spend nothing. **Water puts out a smoke**: nothing lights with your head under water. **Powdery mildew** can now start in a field too, rarely, on every Minecraft version ([Grow Climate](Grow-Climate)). **Creepers smell a stash** you take buds out of, and loose buds in your inventory give you away ([Stash Jar](Stash-Jar)). **One rosin coats three moon rocks.** The Decarboxylator has an output for each of its three trays, and the Infuser takes four hemp in a 2×2 grid.
- **On a server or in a modpack**: five game rules can turn a feature off in one world, the loot can be switched off one kind at a time, and a creeper from another mod is drawn to hemp only if a pack lists it in `#hempdustry:drawn_to_hemp`. On NeoForge, the loot pools the mod adds to vanilla's tables have new names, which matters only to a script that found them by number ([Server Guide](Server-Guide), [Modpack Guide](Modpack-Guide)).

Everything is in the [2.2.0 release notes](https://github.com/warlon-mhite/hempdustry-java/releases/tag/v2.2.0) and the [changelog](https://github.com/warlon-mhite/hempdustry-java/blob/1.21.11/CHANGELOG.md).

**From 2.0.x to 2.1.** 2.1 is mostly new things: hash and the extraction bench, the Redstone Vaporizer, Beldía, indoor growing, bongs in every colour of glass, schwag, the Hemp Bed and more, and eighteen new advancements. A few things you already know behave differently since. **Three hemp wool over three planks makes a Hemp Bed, not a white bed** (dye it white for the white bed). Level III effects are back, but only when a bud is smoked with a concentrate. Creepers now and then wander into a grown hemp field under open sky. A flowering plant on bone-dry farmland can stress, and now and then a ripe plant gives one of its buds as schwag. The **Hemp Harem Pants** are undyed hemp now (dye them with green and light grey dye together for the old olive), the **Hemp Beanie** and **Flip Flops** no longer take armour trims (a trim already on one stays on the item but is not drawn), and the outfit lasts as long as leather armour. When an edible kicks in depends more on how good the butter was, and Purple Kush is a brighter violet.

> **Known issues in 2.2.0:** Russian is incomplete: everything 2.2 adds, and most of what 2.1 added, shows in English there, until a patch brings the translation in. A hash spliff's name reads one level low: a spliff of two buds and a pinch of hash says II and gives III ([FAQ](FAQ#is-anything-known-to-be-wrong)).

## Moving a world to a newer Minecraft

**Supported**, one step up at a time: **1.20.1 to 1.21.1**, **1.21.1 to 1.21.11**, **1.21.11 to 26.1.2 or 26.2**, **26.1.2 to 26.2 or 26.3**, **26.2 to 26.3**. Each of these steps has been played through on both loaders (from 1.20.1, Forge goes to NeoForge). Use 2.1.1 or newer on the newer side: 2.1.0 there loses some of what a 1.20.1 world saved. Back the world up, install the newer version's jar for the same loader (and on Fabric, Fabric API for that version), and open the world in that Minecraft. Minecraft upgrades the world as it always does between versions, and Hempdustry's things come through whole:

- the **Decarboxylator**, **Infuser** and **Hemp Press** keep what is inside them and the name you gave them on an anvil;
- a **Hemp Boat with Chest** keeps its cargo, and a bong you set down stays packed;
- everything else, from crops to bricks, is simply there.

> **A world played with 2.2 goes up only to versions that have 2.2**: 1.21.1 to 1.21.11, and 1.21.11 to 26.3, skipping 26.1.2 and 26.2. Those two have 2.1.2, and opening a 2.2 world with an older Hempdustry is going back a version, which no release promises: what 2.2 added would be lost.

Coming from 1.21.1 or 1.20.1, the world gains the three things listed [above](#which-file); reaching 26.x, it gains the [26.x extras](Minecraft-26.x) (from 26.1.2 to 26.2 or 26.3, the footbag, jelly legs and mildew). Minecraft can jump several versions at once, but opening the world once at each step is the route that has been tested. A **1.16.5** world, on Forge, moves up to NeoForge 1.21.1 or any newer version, straight there or one version at a time; what to know first, including which Hempdustry version that needs, is on [Minecraft 1.16.5 and GanjaCraft](Minecraft-1.16.5-and-GanjaCraft#moving-on-to-a-newer-minecraft).

Going the other way, to an older Minecraft, is not something Minecraft supports for any world, with or without mods.

## Switching loaders

**Moving a world between Fabric and NeoForge is not promised.** Hempdustry saves its own data the same way on both, but the loaders themselves, and the other mods in your game, may not. If you want to try, back the world up first and keep the same Minecraft version and the same Hempdustry version on both sides. Addons are built for one loader or the other, so they do not move with you.

## Uninstalling

> **Watch out:** back up your world before you remove the mod. Removing it is not reversible for that world.

Minecraft drops what it no longer recognises. When a world is opened without Hempdustry:

- **every Hempdustry block turns to air**: crops, machines, bricks, planks, hempcrete, beds. A house built from hemp loses those walls;
- **every Hempdustry item disappears** from inventories, chests and item frames, along with anything stored inside the mod's machines, Stash Jars and boats;
- **your progress in the Hempdustry advancement tab is forgotten.**

Anything the mod turned into a vanilla item stays, because it is vanilla now: paper, books, string, bundles, and a Hemp Bed or Hemp Harness you dyed into a vanilla one. Effects already running wear off as usual.

Putting the mod back later does not bring back what was lost in any part of the world that was loaded and saved without it. Your `config/hempdustry.json` and `config/hempdustry-client.json` stay in the `config` folder and do nothing; delete them if you like.

---

**See also:** [Getting Started](Getting-Started) · [FAQ](FAQ) · [Server Guide](Server-Guide) · [Stability Promise](Stability-Promise)
