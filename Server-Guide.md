[Home](Home) › Running a server › Server Guide

Running Hempdustry 2 on a multiplayer server: installing it, the config files, applying changes, game rules, ready-made presets, what survives a restart, and updating safely. Written for server owners. Every config key is explained on [Configuration](Configuration), and the commands on [Commands](Commands).

**On this page:** [Install](#install) · [Dedicated-server notes](#dedicated-server-notes) · [The config file](#the-config-file) · [Applying changes](#applying-changes) · [Game rules](#game-rules) · [Presets](#presets) · [What survives a logout or a restart](#what-survives-a-logout-or-a-restart) · [In multiplayer](#in-multiplayer) · [Performance](#performance) · [Updating and upgrading worlds](#updating-and-upgrading-worlds) · [Reporting bugs](#reporting-bugs)

## Install

**The server and every player need the mod**, the same jar on both sides. There is no server-only or client-only mode.

| | Fabric | NeoForge |
|---|---|---|
| **Minecraft 26.3** | Fabric Loader 0.20.1+ and Fabric API 0.165.0+26.3 or newer<br>`hempdustry-fabric-2.2.0+26.3.jar` | NeoForge 26.3.0.101+<br>`hempdustry-neoforge-2.2.0+26.3.jar` |
| **Minecraft 1.21.11** | Fabric Loader 0.18.2+ and Fabric API 0.139.4+1.21.11 or newer<br>`hempdustry-fabric-2.2.0+1.21.11.jar` | NeoForge 21.11.45+<br>`hempdustry-neoforge-2.2.0+1.21.11.jar` |
| **Minecraft 1.21.1** | Fabric Loader 0.16.5+ and Fabric API 0.105.0+1.21.1 or newer<br>`hempdustry-fabric-2.2.0+1.21.1.jar` | NeoForge 21.1.209+<br>`hempdustry-neoforge-2.2.0+1.21.1.jar` |
| **Minecraft 26.2** (last build, 2.1.2) | Fabric Loader 0.20.1+ and Fabric API 0.161.0+26.2 or newer<br>`hempdustry-fabric-2.1.2+26.2.jar` | NeoForge 26.2.0.93+<br>`hempdustry-neoforge-2.1.2+26.2.jar` |
| **Minecraft 26.1.2** (last build, 2.1.2) | Fabric Loader 0.20.1+ and Fabric API 0.155.3+26.1.2 or newer<br>`hempdustry-fabric-2.1.2+26.1.2.jar` | NeoForge 26.1.2.126+<br>`hempdustry-neoforge-2.1.2+26.1.2.jar` |

Only 26.3, 1.21.11 and 1.21.1 have 2.2 and keep getting updates. A last build works and stays up for download, but gets no more fixes ([FAQ](FAQ#which-versions-still-get-updates)); what this page marks *New in 2.2* is not in it.

Both sides need **Java 21**, or **Java 25** on 26.x. NeoForge needs nothing else; Fabric needs [Fabric API](https://modrinth.com/mod/fabric-api).

**Minecraft 1.20.1** has a last build on Fabric and **Forge**: `hempdustry-fabric-2.1.2+1.20.1.jar` on Fabric Loader 0.15.11+ and Fabric API 0.92.2+1.20.1 or newer, or `hempdustry-forge-2.1.2+1.20.1.jar` on Forge 47.4.0 or newer, both with Java 17. **Minecraft 1.18.2 and 1.16.5** run on **Forge** instead, with a last build of 2.1.0: `hempdustry-forge-2.1.0+1.18.2.jar` on Forge 40.3.12 or newer with Java 17, and `hempdustry-forge-2.1.0+1.16.5.jar` on Forge 36.2.39 or newer with Java 8. Their own pages are [Minecraft 1.18.2 and Hemp-Craft](Minecraft-1.18.2-and-Hemp-Craft) and [Minecraft 1.16.5 and GanjaCraft](Minecraft-1.16.5-and-GanjaCraft); the config file and `/hempdustry reload` are the same there, as 2.1 has them.

1. Set up a [Fabric](https://fabricmc.net/use/server/) or [NeoForge](https://neoforged.net/) server (Forge on 1.20.1, 1.18.2 and 1.16.5) for your Minecraft version.
2. Put the Hempdustry jar in the server's `mods/` folder, and on Fabric the Fabric API jar beside it.
3. Start the server once. It writes `config/hempdustry.json` with every setting at its default.
4. Give your players the same jar — same loader, same Minecraft version, same Hempdustry version — through a modpack or a download list.

Downloads: [GitHub releases](https://github.com/warlon-mhite/hempdustry-java/releases) · [CurseForge](https://www.curseforge.com/minecraft/mc-mods/ganjacraft) · [NexusMods](https://www.nexusmods.com/minecraft/mods/218) · Modrinth (coming). The player's side of this is on [Installation](Installation).

### A player without the mod cannot join

The mod adds blocks and items, and seven data registries — the strains, their terpenes and the balance data — that the server sends to every player as they log in. A game without the mod has nowhere to put them, so the loader turns the player away at login. Keep everyone on the same Hempdustry version as the server, too.

## Dedicated-server notes

- **A clean boot is quiet.** The mod logs a few info lines as it registers its content and no warnings. A warning or error naming `hempdustry` means something is off — most often a value in the config file, or a datapack — and the line says what.
- ***New in 2.2:* one line says what differs.** When the server has started, the mod writes one INFO line naming every config value off its default, every setting a game rule turns off, and every datapack entry another pack replaced or added; on the mod's defaults it writes nothing. It is the line to look for in a log someone sends you. It is logged at INFO by `hempdustry`, once at start-up (a later `/gamerule` or `/hempdustry reload` is not logged), and reads, for example: `Running with config values changed from their defaults: loot.grassSeeds=false (default true), effects.enabled=false (default true, game rule hempdustry:effects); datapack entries from packs other than the mod's own: hempdustry:grow_climate hempdustry:default replaced by file/greenhouse`. `/hempdustry config` tells the current state at any time ([Commands](Commands#hempdustry-config)).
- **JEI on Minecraft 1.21.11 and 26.x:** since Minecraft 1.21.2 a server no longer sends its recipes to players, so JEI shows Hempdustry's crafting recipes on a dedicated server only if JEI is installed on the server as well. The machine pages and the packing rows show either way, because the mod sends those itself. On 1.21.1 and older the server sends every recipe and none of this applies.
- **The update checker never runs on a server.** It is a client feature (`updateCheck`).
- **A dedicated server never reads or writes `config/hempdustry-client.json`**, each player's own file (*new in 2.2*). The `client` section of `config/hempdustry.json` is still written on the server; what it holds only starts a player's own file, in a modpack that ships it ([The config file](#the-config-file)).
- **Machines that click as a player** (Create's deployer and the like): 2.1.2 fixed a crash on NeoForge 1.21.11 and 1.21.1, where such a machine clicking a Hemp Press, an Infuser or a Decarboxylator brought the server down, again each time its chunk loaded. It now opens no menu there, and on every line a machine that smokes keeps the smoke, the sound and what the strain holds back to itself instead of handing them to the player who set it up.
- **An empty server stands still.** On Minecraft 1.21.11 and 26.x a dedicated server that has had nobody on it for `pause-when-empty-seconds` (60 by default, in `server.properties`) pauses itself, and nothing grows or simmers while it is paused. And on every version, crops and machines only work in loaded chunks: an Infuser in a far-off outpost waits, and loses nothing, until someone comes back.

## The config file

`config/hempdustry.json`, in the server's folder. The mod creates it on first start and **writes it back out every time it reads it in full**: complete, with a `_comment` at the top of each section naming every key with its default and range, and the keys in alphabetical order, so a setting added in a later version shows up in your file at its default.

It has four sections the server decides, `effects`, `world`, `infuser` and `loot`; a player's own copy of them changes nothing on your server. *New in 2.2:* each player's own choices (the update check, the plants' tint, the wisps, the animations and two kinds of puff) live in their own `config/hempdustry-client.json`, which a modpack update does not replace. The `client` section of `hempdustry.json` stays, and starts a player's file the first time their game has none, once: that is where a pack sets the choices its players start with. Up to 2.1 those keys were read from the `client` section itself.

**A broken file never stops the mod or the server from starting.**

| If the file… | the mod |
|---|---|
| is missing | uses the defaults and writes a fresh file |
| is empty | uses the defaults and writes them out in full — the quickest way to reset it |
| leaves out a key or a whole section | uses that key's default, and fills it in when it rewrites the file |
| holds a value outside its range | pulls it into range, logs `Config <key> was <value>, clamped to <value>`, and writes the corrected value back |
| has a word where a number goes, or a section that is not a section | *New in 2.2:* keeps what was running **for that value alone** (the default at start-up, the last good read after a reload), applies everything else, names the value in the log and in `/hempdustry reload`'s reply, and **leaves the file exactly as it is**, so you can fix the typo. 2.1 applied nothing from such a file |
| is not valid JSON | logs an error naming the file, applies **nothing** from it and **leaves the file exactly as it is**. The settings already running stay |
| has keys it does not know, or comments of your own | ignores them, and drops them the next time it rewrites the file. *New in 2.2:* each unknown key, a misspelled `creepersSeekhemp` say, is named in a warning in the log, so read the log after editing |

`config/hempdustry-client.json` is read the same way, by each player's own game.

## Applying changes

| You changed | It takes effect |
|---|---|
| the `effects`, `world` or `infuser` section | at once, with `/hempdustry reload` (permission level 2) — on running Infuser batches and on mobs already in the world too |
| the `loot` section | `/hempdustry reload`, **then** `/reload`, which rebuilds the loot tables — or a restart. Chests already opened keep what they had. From 2.2, `/hempdustry reload` reminds you when the loot settings changed |
| a player's `config/hempdustry-client.json` | it is each player's own file; they restart their game |
| a game rule | at once, with `/gamerule`, in that world only |
| recipes, tags, loot tables or advancements in a datapack | `/reload` |
| strains, terpenes, the device, edible and green-out data, the grow climate or the genetics | **a restart** of the server (in single player, close and reopen the world). Neither `/reload` nor `/hempdustry reload` re-reads them |
| worldgen — biome tags, placed features, NeoForge's biome modifiers | a restart, and only in chunks generated afterwards |

> **Watch out:** a strain or balance file with a mistake in it stops the world from loading, as any broken datapack entry does. A balance file that is simply missing falls back to the built-in numbers. Test datapack changes on a copy of the world.

## Game rules

*New in 2.2.* Five of the config's switches have a game rule beside them, so one world can turn a feature off for itself alone while the config turns it off everywhere. They sit under the heading **Hempdustry** on the Game Rules screen when a world is created (on Minecraft 1.21.1, under **Miscellaneous**), and `/gamerule` sets them in a running world:

```
/gamerule hempdustry:green_outs false
```

| Game rule | Beside the config key | Off, in that world |
|---|---|---|
| `hempdustry:effects` | `effects.enabled` | smoking, vaping and eating hemp give no effects |
| `hempdustry:green_outs` | `effects.greenOut` | nobody greens out |
| `hempdustry:mobs_drawn_to_hemp` | `world.creepersSeekHemp` | no mob is drawn to hemp fields, to an opened Stash Jar or to the smell of buds |
| `hempdustry:mildew` | `world.mildew` | no plant catches powdery mildew, and one that has it is clean on its next random tick |
| `hempdustry:plant_stress` | `world.plantStress` | nothing stresses flowering hemp into seeding its own buds, and a stressed plant heals on its next random tick |

Each defaults to `true`, and **a rule only turns off what the config leaves on**: a feature runs where both the config key and the game rule are on. With `effects.enabled: false` in the file, `/gamerule hempdustry:effects true` brings nothing back. A world keeps its game rules in its save, as vanilla's do.

## Presets

Each block below is a **complete** `config/hempdustry.json`: anything it does not mention stays at its default, and the mod fills in the rest when it rewrites the file. Paste one over your file, or merge sections by hand to combine two, then run `/hempdustry reload`. Every key is explained on [Configuration](Configuration). To do the same in one world only, use its [game rules](#game-rules).

The website's **[config builder](https://hempdustry.fun/#config-builder)** has these presets as buttons: press two and it writes the combined file for you, and every other key is there to fine-tune.

### Hemp only, no drug effects

```json
{
  "effects": {
    "enabled": false,
    "greenOut": false
  }
}
```

Smoking and edibles give no effects at all, and nobody greens out; the building blocks, cloth, hemp-seed food and everything else work as usual. Smoking gear can still be crafted and used — a hit still makes its sound and puff, takes its cooldown and wears the device — and an edible is just food. `enabled: false` on its own already stops green-outs too; the `greenOut: false` beside it changes nothing more, and is what the config builder's preset writes.

### No green-outs

```json
{
  "effects": {
    "greenOut": false
  }
}
```

Everything else about smoking stays. For fewer rather than none, leave `greenOut` on and set `"greenOutChanceMultiplier": 0.5` (half as likely).

### Fast farming

```json
{
  "world": {
    "cropGrowthMultiplier": 2.0,
    "machineSpeedMultiplier": 2.0
  },
  "infuser": {
    "minTimeTicks": 3000,
    "fullTimeTicks": 9000
  }
}
```

Hemp grows twice as fast in fields, **Grow Pots** and **Hydro Trays**; the **Decarboxylator** and the **Hemp Press** work twice as fast; and the **Infuser** can be emptied after 2:30 and finishes a full simmer at 7:30, half its defaults. A batch still holds up to 24 hemp — it simply takes them in faster.

### No loot injection

```json
{
  "loot": {
    "enabled": false
  }
}
```

The mod stops adding anything to vanilla's loot: no hemp seeds in tall grass, chests or village houses, no Beldía in the desert, no music discs in dungeons and mansions, no hemp in shipwrecks, the fisher's chest or fishing junk. Wild plants still grow in the world, and **creepers still drop the two music discs** — that comes from a vanilla tag, not from the loot injection. After `/hempdustry reload`, run `/reload`. *New in 2.2:* to take out one kind of loot and keep the rest, nine switches beside `enabled` do it one at a time ([Configuration](Configuration#loot)). The full list is on [Modpack Guide](Modpack-Guide#loot-injection).

### No creepers in fields

```json
{
  "world": {
    "creepersSeekHemp": false
  }
}
```

Creepers stop wandering into grown hemp fields and behave exactly like vanilla's. *From 2.2* the same switch also stops endermen coming to Ender Haze and drowned to ripe Maui Wowie, and creepers smelling an opened Stash Jar or buds on a player. It applies at once, to mobs already in the world as well.

### No nausea

```json
{
  "effects": {
    "nausea": false
  }
}
```

An accessibility setting: nothing in the mod applies Nausea — not a harsh hit, not a green-out. Every other effect stays.

## What survives a logout or a restart

- **An edible still on its way is saved with the player.** Eat a **Space Cookie** and log out, or have the server restart during the wait, and it still hits: the wait picks up where it left off when the player comes back, and the clock stops while they are away. A trip through the Nether or the End keeps it too. **Dying loses it**, as it always has.
- **Machines keep everything** — the Decarboxylator's trays and fuel, the Infuser's batch and its progress, the Hemp Press's input and output, the Sifting Box's batch, a Dehumidifier's condensate, and any anvil name.
- **A Stash Jar keeps its buds** placed or carried, and a carried one keeps them in a chest, a shulker box or a backpack.
- **Plants and beds keep their state**: a plant's growth, its trims, the light it grew under, whether it stressed or caught mildew, and *from 2.2* its genes, rolled once when it is planted and kept on the plant; a Grow Pot's water and feed; a Hydro Tray's water, fertiliser and pump.
- **A packed device keeps its load** and the hits left in its bowl, wherever it is stored.
- **What is not saved:** a mob's walk to a field or a jar, and the smell of an opened jar. A chunk that loads again starts them afresh.

## In multiplayer

- **Every sound comes from somewhere.** All of the mod's sounds are mono, so a hit, a cough or a simmering Infuser is heard from where it happens and fades with distance, like any vanilla sound. Smoking sounds play under the **Players** volume slider, the machines under **Blocks**.
- **Effects are personal.** A hit or an edible affects the player who took it, never the players around them; each player has their own cooldown.
- **The server decides the numbers.** A player's own config file changes nothing on your server, and the machine screens show the timings the server is actually running. *From 2.2* the server also sends its machine times to each player as they join, so JEI and REI print the server's times and the Hemp Press's screw keeps the server's rhythm.
- **Each player decides what they see.** Particles, the plants' tint and the animations are each player's own, in their own `config/hempdustry-client.json`: the server cannot turn another player's puffs on or off.

## Performance

What the mod costs a server, as far as the code shows:

- **Three machines tick**, the way a furnace does: the Decarboxylator, the Infuser and the Hemp Press. None of them sends anything per tick; their screens update only while a player has one open. The Infuser and the press push their output at a hopper's pace (every 8 ticks) and look for somewhere to push only once a second while there is nowhere.
- **No ticking block entity anywhere else.** The Grow Pot, the Hydro Tray and the Grow Lamp keep what they hold in the block itself. Placed bongs, Hemp Beds, the Sifting Box, the Stash Jar, the Dehumidifier's tank and the record each plant keeps of its genes, on its lowest block, have block entities that never tick.
- **Crops grow on random ticks**, like wheat. The grow climate (air, humidity, a Grow Fan's lane, a Dehumidifier, a UV-C Lamp) is read on a plant's own random ticks, never on a timer of its own.
- **Two blocks look at the world once a second**, as a daylight detector does: a powered UV-C Lamp reads whether it is night, and a Hygrometer reads the air of the plants around it. A Hygrometer tells its comparators only when what they read has changed.
- **Mobs drawn to hemp** (the `creepersSeekHemp` setting): a creeper glances around for a field about once every 12 seconds, reading a handful of blocks, and endermen and drowned at their own wandering pace; about half of all creepers care about a growing field, all of them about a ripe one. A creeper that smells an opened Stash Jar checks once a second, and only while the smell lasts. Nothing of it is saved or sent, and it never loads a chunk.
- **The wisps over ripe plants, the fan's and the jar's puffs** are drawn by each player's game and cost the server nothing.

## Updating and upgrading worlds

**Back up first.** Stop the server and copy the world folder, and `config/` with it. Hempdustry's updates are built not to break worlds (see [Stability Promise](Stability-Promise)), but other mods, the loader and Minecraft itself make no such promise, and a backup costs a minute.

- **2.1 to 2.2:** drop the new jar in, on the server and for every player. The world opens whole: every bud, leaf and hash in it still stacks with what 2.2 makes, and its plants roll their genes the first time they load. Worth telling your players: a smokeable is now drawn by holding the use key; fields can catch powdery mildew in the open (and on 1.21.11 and 1.21.1, mildew is new altogether); creepers can smell an opened stash and loose buds; the Infuser takes four hemp in a 2×2 grid; one rosin coats three moon rocks. Each player's own settings move to `config/hempdustry-client.json` the first time their game starts. For a modpack: on NeoForge the loot pools the mod adds are named by what they hold instead of numbered, so a script that found one by number must use the new name, and a creeper from another mod is no longer drawn to hemp unless the pack lists it in `#hempdustry:drawn_to_hemp` ([Tags](Tags#entity-type-tags)). The [changelog](https://github.com/warlon-mhite/hempdustry-java/blob/1.21.11/CHANGELOG.md) has the full list.
- **2.0.x to 2.1:** drop the new jar in, on the server and for every player. The world opens as it was. A few things play differently: creepers now and then wander into grown fields, plants in a field can stress and give schwag, three hemp wool over three planks makes a **Hemp Bed** rather than a white bed, and the **Hemp Harem Pants** are undyed hemp.
  > **Note:** the first time a player who had the old white-bed recipe in their recipe book joins, the log may show a line about the unrecognised recipe `hempdustry:white_bed`. The game drops it from their book; it is harmless.
- **To a newer Minecraft** (1.21.1 to 1.21.11, 1.21.11 to 26.3): open the world with the newer version's build of the same Hempdustry version or a later one, on the same loader. Minecraft 26.2 and 26.1.2 have no 2.2 build, so a 2.2 world skips them. Machine contents come through with their enchantments and other data, and machines keep their anvil names ([Installation](Installation#moving-a-world-to-a-newer-minecraft)). A 1.16.5 world moves up to NeoForge 1.21.1 or newer ([Minecraft 1.16.5 and GanjaCraft](Minecraft-1.16.5-and-GanjaCraft#moving-on-to-a-newer-minecraft)). Minecraft does not support moving a world back down, and neither does Hempdustry: a 2.2 world does not go back to 2.1.
- **Fabric to NeoForge, or back:** not promised. Hempdustry keeps its own data the same on both, but the loader and your other mods may not.
- **Betas** are held to the same promise as full releases.

## Reporting bugs

Open an issue on [GitHub](https://github.com/warlon-mhite/hempdustry-java/issues), or ask on [Discord](https://discord.gg/2UBEb8PzD3) first if you are not sure it is a bug. These help most:

- the Minecraft version, the loader and its version, and the Hempdustry jar's name;
- everything else in your `mods/` folder;
- `logs/latest.log`, and the crash report if there is one — from 2.2 the start-up line above says what the server runs with;
- your `config/hempdustry.json` and any datapacks, if you changed either; or the output of `/hempdustry config`.

Known issues in 2.2.0: Russian is incomplete, so what 2.2 adds shows in English there, and a hash spliff's name reads one level low (two buds and a pinch says II and gives III) ([FAQ](FAQ#is-anything-known-to-be-wrong)).

---

**See also:** [Configuration](Configuration) · [Commands](Commands) · [Modpack Guide](Modpack-Guide) · [FAQ](FAQ)
