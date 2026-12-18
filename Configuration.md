[Home](Home) › Running a server › Configuration

Every setting in `config/hempdustry.json` and each player's `config/hempdustry-client.json`: what it does, its default and range, and when a change takes effect. For server owners and pack makers. Ready-made presets and what a broken file does are on [Server Guide](Server-Guide); the balance *data* the settings sit on top of is on [Datapacks](Datapacks); the game rules and the start-up log line are on [Server Guide](Server-Guide), the `inspect` and `config` commands on [Commands](Commands), and the grow climate and genetics files on [Datapacks](Datapacks#grow-climate).

> **Tip:** rather click than type? The **[config builder](https://hempdustry.fun/#config-builder)** on the website has every key on this page with its range, the presets from Server Guide, and a file that holds just what you changed, ready to copy or download. Paste your current file into it to pick up where you left off.

**On this page:** [The file](#the-file) · [Three kinds of setting](#three-kinds-of-setting) · [client](#client) · [effects](#effects) · [world](#world) · [infuser](#infuser) · [loot](#loot) · [The config and the datapack data](#the-config-and-the-datapack-data) · [The default file](#the-default-file)

## The file

- **Where:** `config/hempdustry.json`, in the server's folder — or, in single player, in the game's own `config/` folder, where it applies to every world. *New in 2.2:* each player's own choices are in `config/hempdustry-client.json` beside it ([client](#client)).
- **When it is read:** once when the game or server starts, and again by [`/hempdustry reload`](Commands) (permission level 2). In 2.2.0 it is the same file and the same keys on Fabric and NeoForge, Minecraft 26.3, 1.21.11 and 1.21.1. The last builds for other Minecraft versions (2.1.2 and 2.1.0) have the keys not marked *New in 2.2*, and keep the `client` keys in this file; of them, only 26.2's has `world.mildew`.
- **It is rewritten every time it is read in full**: complete, every key present, the keys in alphabetical order with a `_comment` line first in each section. *New in 2.2:* each `_comment` names every key of its section with its default and range, in the form `maxLevel (default 4, 1-10)`. A setting added in a later version appears in your file at its default; there is never a migration step. Your own comments and unknown keys are dropped when it is rewritten.
- **Server-side.** A player's own `effects`, `world`, `infuser` and `loot` sections do nothing on someone else's server. The machine screens are sent the server's timings, so their progress bars are always right, and *from 2.2* so are the JEI and REI pages and the Hemp Press's screw.
- **Values out of range are pulled into range** and logged as a warning (`Config effects.maxLevel was 99, clamped to 10`), and the corrected value is written back.
- ***New in 2.2:* a typo costs only itself.** A value of the wrong type (`"debuffs": "false"` written as a word, a word where a number goes) keeps what was running for that value alone, and every other value applies; the log names it, and so does `/hempdustry reload`. A key the mod does not know, a misspelled `creepersSeekhemp` say, is named in a warning in the log. In both cases the file is left exactly as it is, so the typo can be found and fixed. A file that is not JSON at all applies nothing and is left as it is too; see [Server Guide](Server-Guide#the-config-file). Up to 2.1, one bad value made the whole file count for nothing.
- Types: *switch* is `true` or `false`; *whole number* is an integer; *number* takes decimals (`1.5`); *choice* is one of the words listed.

## Three kinds of setting

- **Switches** turn a mechanic off outright: `greenOut: false` and there are no green-outs.
- **Multipliers** scale a number that the mod or its data sets. `1.0` is as shipped, `2.0` twice as much — twice as long, twice as fast or twice as likely, as the key says — and `0.5` half.
- **Caps** (`maxLevel`, `maxBuffLevel`) are ceilings on effect levels. They can only lower a level; they never raise one above what a strain or edible asks for.

The `infuser` section is the exception: two absolute times in ticks rather than a multiplier, because the Infuser's grading reads both and one has to stay above the other.

> **Note:** nothing here can give an effect that a strain or an edible does not have, or make a raw plant do anything. A few rules are the mod's own and have no setting on purpose: a single bud never greens you out, and a bigger dose never shortens a high.

*New in 2.2:* five switches, `effects.enabled`, `effects.greenOut`, `world.creepersSeekHemp`, `world.mildew` and `world.plantStress`, have a game rule beside them, so one world can turn the feature off for itself alone. A rule only turns off what this file leaves on ([Server Guide](Server-Guide#game-rules)).

## client

Each player's own choices, read by their own game and sent nowhere. *New in 2.2:* they live in `config/hempdustry-client.json`, a file of its own in the same `config/` folder, so a modpack update that replaces `hempdustry.json` no longer resets them. A dedicated server never reads or writes it.

| Key | Type | Default | Range | What it does |
|---|---|---|---|---|
| `updateCheck` | switch | `true` | — | On start-up the game asks the project's update file on GitHub, and Modrinth, whether a newer Hempdustry exists for the Minecraft version and loader you are running, and says so once in chat when you join a world, with a download link. `false` stops it asking at all. Any failure is silent. **Turn it off in a modpack**, where the update it announces cannot be taken anyway |
| `biomeTintStrength` | number | `0.35` | 0–1 | How far the field strains — Purple Kush, Lemon Haze, Industrial Hemp and Ditchweed, Ruderalis, Cherry Wine and Dud Weed, growing, wild and potted — are pulled towards the local grass colour, so a plant does not clash with its biome. `0` draws them exactly as painted, `1` is the full tint vanilla gives grass (and makes them all the same green). The other strains keep their own colours |
| `ripeAroma` | switch | `true` | — | The faint wisps that curl off a ripe plant. `false` hides just these; vanilla's **Particles** setting already thins them (Decreased) or hides them (Minimal) with every other particle |
| `animations` | choice | `auto` | `auto`, `vanilla`, `off` | *New in 2.2.* How your game animates a player drawing on a smokeable, coughing, sniffing a jar or (on 26.3) kicking a footbag. `auto` follows whatever animates the rest of the body (Not Enough Animations, Fresh Animations' player pack, or vanilla), `vanilla` keeps vanilla's rigid style, `off` shows none of it |
| `fanPuffs` | switch | `true` | — | *New in 2.2.* The puffs of air a running Grow Fan lets off down its lane. The fan blows either way |
| `terpenePuffs` | switch | `true` | — | *New in 2.2.* The puff a Stash Jar lets off when a hand opens it. The smell still gets out either way |

Each of these is the player's alone: on a server, the server cannot turn another player's puffs or animations on or off, and other players still see a puff if their own files let them.

**The `client` section of `hempdustry.json` stays**, with the same keys. It no longer changes anything in a running game: it starts a player's `hempdustry-client.json` the first time their game has none, once. So a modpack sets the choices its players start with there (`updateCheck: false`, say), and **should not ship `hempdustry-client.json` itself**. A game updated from 2.1 carries its own `client` section over into the new file the first time it starts.

**Applies:** when the player restarts their game. In single player, or in a game that hosts its own world, `/hempdustry reload` re-reads it too; a new `biomeTintStrength` shows once the chunks are redrawn (**F3 + A**).

## effects

What smoking and edibles do to a player. All of it applies at once on `/hempdustry reload`.

| Key | Type | Default | Range | What it does |
|---|---|---|---|---|
| `enabled` | switch | `true` | — | The master switch. `false` is "hemp only": smoking and edibles apply no effects at all, and there are no green-outs either (see the preset on [Server Guide](Server-Guide#presets)). *New in 2.2:* the game rule `hempdustry:effects` does the same in one world |
| `maxLevel` | whole number | `4` | 1–10 | The highest level any effect from the mod can reach, costs included: Weakness, Mining Fatigue, Hunger and Poison as well as the buffs. The PvP setting |
| `maxBuffLevel` | whole number | `2` | 1–10 | The highest level a **helpful** effect can reach — level II, where a beacon stops. A bud smoked together with a concentrate (a hash spliff, a moon rock) goes one level past it, so III by default. A bud beyond the cap buys time instead: each one adds half the device's duration. Never above `maxLevel`. Raise it for a stronger mod in a kitchen-sink pack |
| `durationMultiplier` | number | `1.0` | 0.05–10 | Scales how long every effect lasts, smoking and edibles alike. *New in 2.2:* it also scales an edible's short Regeneration, and so its heal |
| `cooldownMultiplier` | number | `1.0` | 0–10 | Scales every smokeable's use cooldown, and the minute a full green-out locks you out of smoking. `0` means no cooldown |
| `greenOutChanceMultiplier` | number | `1.0` | 0–100 | Scales the chance of a green-out: `2.0` makes one twice as likely, `0.5` half as likely, `0` never. A single bud still never greens you out |
| `onsetMultiplier` | number | `1.0` | 0.05–10 | Scales when an edible kicks in — each quality's earliest, likeliest and latest moment together. At `0.5` a Perfect edible hits after about 45 seconds instead of a minute and a half |
| `greenOut` | switch | `true` | — | `false`: no green-outs, ever. *New in 2.2:* the game rule `hempdustry:green_outs` does the same in one world |
| `nausea` | switch | `true` | — | `false`: the mod never applies Nausea — not from a harsh hit, a green-out or any strain. An accessibility switch; the green-out keeps its other effects |
| `munchies` | switch | `true` | — | `false`: the mod never applies Hunger |
| `debuffs` | switch | `true` | — | `false`: the mod applies no harmful effect at all — Hunger, Nausea, Slowness, Weakness, Mining Fatigue, Blindness, Poison, and any a datapack strain adds — **and so no green-outs**, which are made of nothing else. *New in 2.2:* it also takes away the effects in the tag `#hempdustry:counts_as_harmful`, which vanilla does not count as harmful: Glowing, as Crimson Weed gives it |

Coughing is only a sound, so no setting changes it; the odds are in the device data ([Datapacks](Datapacks)).

## world

| Key | Type | Default | Range | What it does | Applies |
|---|---|---|---|---|---|
| `cropGrowthMultiplier` | number | `1.0` | 0.05–20 | How fast every strain grows, in fields, Grow Pots and Hydro Trays alike. It scales the chance that a random tick grows the plant, so `2.0` really is twice as fast — up to the point where every random tick grows it. Dry ground still never grows anything, and wild plants do not grow | `/hempdustry reload`, at once |
| `machineSpeedMultiplier` | number | `1.0` | 0.05–20 | How fast the **Decarboxylator** (25 s a tray at 1.0) and the **Hemp Press** (10 s an item) work; `2.0` is twice as fast. The Infuser has its own section below | `/hempdustry reload`, at once |
| `creepersSeekHemp` | switch | `true` | — | Whether creepers now and then wander into grown, open-sky hemp fields and lurk there. `false` makes them ordinary creepers again. *From 2.2* it covers every mob hemp draws: endermen to Ender Haze, drowned to ripe Maui Wowie, a harvested Ender Haze provoking the endermen near it, creepers to an opened Stash Jar or to any storage a player takes buds out of, and the smell of buds carried loose or in a bag giving a player away to them, even sneaking. Which mobs come is set by two entity tags ([Tags](Tags#entity-type-tags)). The key keeps its 2.1 name; its game rule is `hempdustry:mobs_drawn_to_hemp` | `/hempdustry reload`, at once — on mobs already in the world too |
| `mildew` | switch | `true` | — | Whether hemp can catch [powdery mildew](Grow-Climate): rarely in the open, more often under glass or a roof. `false`: no plant catches it, and a plant that has it is clean again on its next random tick. Its game rule is `hempdustry:mildew`. *New in 2.2* on 1.21.11 and 1.21.1; on 26.3 and 26.2, 2.1 already had it, under a roof only | `/hempdustry reload`, at once |
| `plantStress` | switch | `true` | — | *New in 2.2.* Whether flowering hemp can be stressed into seeding its own buds. `false`: no overfeeding, overwatering, dry bed, stagnant tray, bone-dry field or lost light does it, a plant that loses its lamp only falls back to the sun's light, and a stressed plant is healthy again on its next random tick. Its game rule is `hempdustry:plant_stress` | `/hempdustry reload`, at once |

> **Note:** up to 2.1, with `machineSpeedMultiplier` changed on a server, a player's game used **its own** file for two cosmetic things: the rhythm of the Hemp Press's moving screw, and the times printed on the JEI and REI pages. *From 2.2* the server sends its machine times to each player as they join, so both follow the server. After `/hempdustry reload` changes one, the command says so: the viewers keep their old pages until `/reload` or a rejoin. What the machines actually do, and their progress bars, always follow the server.

Whether bees pollinate hemp is not a setting: it is the vanilla tag `#minecraft:bee_growables`, which takes hemp in through `#minecraft:crops`. See [Tags](Tags). The odds of mildew and of each cause of stress are numbers in the grow climate file, a datapack file ([Datapacks](Datapacks#grow-climate)); these two switches turn the whole thing off.

## infuser

The simmer's two clocks, in ticks (20 ticks = 1 second). Both apply at once on `/hempdustry reload`, to batches already simmering as well.

| Key | Type | Default | Range | What it does |
|---|---|---|---|---|
| `minTimeTicks` | whole number | `6000` (5 min) | 20–31980 | The earliest a batch can be taken out. It is also the loading window: hemp dissolves into the batch one item every `minTimeTicks ÷ 24` ticks until then, so a batch holds up to 24 whatever you set |
| `fullTimeTicks` | whole number | `18000` (15 min) | `minTimeTicks` + 20 to 32000 | A full simmer, which Perfect cannabutter needs (along with nothing but washed hemp). If it is not above `minTimeTicks`, it is raised to `minTimeTicks` + 20 |

The ceiling of 32000 ticks (26 min 40 s) is the longest simmer the Infuser's screen can be told about; past it the bar would show nonsense. A batch only simmers while its chunk is loaded.

## loot

The mod's additions to vanilla's loot tables: hemp seeds in tall grass and chests, Beldía in the desert, music discs in dungeons and mansions, hemp in shipwrecks, the fisher's chest and fishing junk, and *from 2.2* buds in treasure, seeds in archaeology and a piglin's barters. The full list is on [Modpack Guide](Modpack-Guide#loot-injection).

| Key | Type | Default | Range | What it does |
|---|---|---|---|---|
| `enabled` | switch | `true` | — | `false`: the mod adds nothing to vanilla's loot tables, whatever the switches below say |
| `chanceMultiplier` | number | `1.0` | 0–10 | Scales every added *chance* — 1% from tall grass becomes 2% at `2.0` — each still capped at 100%. `0` removes everything chance-based. The few additions that go into vanilla's own pools as a *weight* (Beldía from desert brushing, toasted hemp seeds in the fisher's chest, hemp fibre in fishing junk; *from 2.2* also Ruderalis from trail-ruin brushing, weight 1, Maui Wowie from warm-ocean-ruin brushing, weight 2, and the Nether seeds among a piglin's barters, weight 10) are not scaled; `enabled: false` or their own switch removes them |
| `grassSeeds` | switch | `true` | — | *New in 2.2.* Hemp seeds from broken tall grass and large ferns |
| `chestSeeds` | switch | `true` | — | *New in 2.2.* Seed stashes in chests, from dungeons to end cities. Off, most strains that grow wild in one place only can be found only there |
| `chestBuds` | switch | `true` | — | *New in 2.2.* Buds in Ancient City chests, buried treasure and bastion treasure, and schwag in shipwrecks |
| `archaeologySeeds` | switch | `true` | — | *New in 2.2.* Seeds in brushed suspicious sand and gravel, and in a sniffer's dig |
| `barterSeeds` | switch | `true` | — | *New in 2.2.* Nether seeds among a piglin's barters |
| `shipwreckFiber` | switch | `true` | — | *New in 2.2.* Hemp fibre and canvas in shipwreck supply chests |
| `fisherBait` | switch | `true` | — | *New in 2.2.* Toasted hemp seeds in a village fisher's chest |
| `fishingJunk` | switch | `true` | — | *New in 2.2.* Hemp fibre among fishing junk |
| `discs` | switch | `true` | — | *New in 2.2.* The music discs in dungeon and mansion chests |

Each of the nine switches takes away one kind of addition and leaves the others; `enabled: false` still takes everything. Which chests each one reaches is listed on [Modpack Guide](Modpack-Guide#loot-injection).

**Applies:** loot tables are built when the world loads and on `/reload`, so run `/hempdustry reload` and then `/reload` — or restart. *From 2.2*, `/hempdustry reload` reminds you when the loot settings changed, until a `/reload` builds the tables again. A chest that has already been opened keeps what it had.

> **Note:** creepers dropping the two music discs is not part of this. It comes from the discs being in vanilla's `#minecraft:creeper_drop_music_discs` tag, and `enabled: false` leaves it alone.

## The config and the datapack data

The balance has two layers. The **data** — strains, the four device files, the edible bundle and the green-out table, and *from 2.2* the terpenes, the grow climate and the genetics, all datapack files read when the world opens — says what each thing does. The **config** sits on top, server-wide, and has the last word.

| The data says | The config then |
|---|---|
| a device's `duration_ticks`; an edible quality's `duration_ticks` | multiplies it by `durationMultiplier` |
| a device's `cooldown_ticks`; the green-out's `lockout_ticks` | multiplies it by `cooldownMultiplier` |
| the green-out's odds per dose; a device's or strain's `green_out_factor` | divides the odds by `greenOutChanceMultiplier`; `greenOut: false`, `debuffs: false` or `enabled: false` makes them never |
| a device's `nausea_one_in` | `nausea: false` makes it never |
| an edible quality's `onset_ticks` | multiplies them by `onsetMultiplier` |
| any effect's level, from a strain, an edible or a green-out | caps it at `maxLevel`, and a helpful one at `maxBuffLevel` |
| any effect at all | drops it if `enabled`, `munchies`, `nausea` or `debuffs` says so |
| the grow climate's mildew odds | `mildew: false` makes them never |
| the grow climate's stress odds | `plantStress: false` makes them never |

An example: the shipped edible data gives Absorption up to level IV at the top dose, and `maxBuffLevel` holds it at II. Raise `maxBuffLevel` to 4 and the data's IV comes through.

Some numbers are in neither layer's reach: the base growth speed of each strain and the machines' base times are the mod's own (the config's multipliers scale them), recipes decide yields, and tags decide what the Sifting Box takes, what heats the Infuser and the Hemp Press, and what feeds a Grow Pot or Hydro Tray ([Tags](Tags)). [Datapacks](Datapacks), [Recipes, Loot and Worldgen](Recipes-Loot-and-Worldgen) and [Custom Strains](Custom-Strains) cover the data side; data changes need a restart.

## The default file

What the mod writes on first start, 2.2.0 on every line, every line as written. `config/hempdustry.json`:

```json
{
  "client": {
    "_comment": "Moved to hempdustry-client.json in this folder, each game's own file, which a modpack update does not replace. A game with no hempdustry-client.json yet starts one from the values here, once; after that they are read for nothing, and a dedicated server never reads them. So this is where a pack sets the choices its players start with: updateCheck (default true), biomeTintStrength (default 0.35, 0-1), ripeAroma (default true), animations (default auto; auto, vanilla or off), fanPuffs (default true), terpenePuffs (default true). hempdustry-client.json says what each does.",
    "animations": "auto",
    "biomeTintStrength": 0.35,
    "fanPuffs": true,
    "ripeAroma": true,
    "terpenePuffs": true,
    "updateCheck": true
  },
  "effects": {
    "_comment": "enabled (default true): false is 'industrial hemp only': no drug effects anywhere. maxLevel (default 4, 1-10) caps every effect the mod applies; maxBuffLevel (default 2, 1-10) caps only the helpful ones (Speed, Resistance, Absorption...), so a big dose still costs its full Hunger. Raise maxBuffLevel for a stronger mod in a modded pack. durationMultiplier (default 1.0, 0.05-10.0) scales how long the effects last, smoked and eaten alike: an edible's whole high, and Regeneration's own short run with it, so the heal it gives scales too. cooldownMultiplier (default 1.0, 0.0-10.0) scales the use cooldowns; 0 is no cooldown. greenOutChanceMultiplier (default 1.0, 0.0-100.0) scales the odds of a green-out; 0 disables green-outs, as do greenOut=false and enabled=false. onsetMultiplier (default 1.0, 0.05-10.0) scales how long an edible takes to come up. greenOut (default true): false stops a bad hit replacing its effects. nausea (default true): false never applies nausea. munchies (default true): false never applies Hunger. debuffs (default true): false takes away every harmful effect, and the ones in the #hempdustry:counts_as_harmful effect tag (Glowing). A world can turn enabled and greenOut off for itself alone with its game rules hempdustry:effects and hempdustry:green_outs (/gamerule, or the Game Rules screen); false here turns them off in every world, whatever the rules say.",
    "cooldownMultiplier": 1.0,
    "debuffs": true,
    "durationMultiplier": 1.0,
    "enabled": true,
    "greenOut": true,
    "greenOutChanceMultiplier": 1.0,
    "maxBuffLevel": 2,
    "maxLevel": 4,
    "munchies": true,
    "nausea": true,
    "onsetMultiplier": 1.0
  },
  "world": {
    "_comment": "cropGrowthMultiplier (default 1.0, 0.05-20.0) and machineSpeedMultiplier (default 1.0, 0.05-20.0) are speeds: 2.0 is twice as fast. machineSpeed drives the Decarboxylator and the Hemp Press; the Infuser has its own section. Whether bees pollinate hemp is the #minecraft:bee_growables tag, not a setting here. creepersSeekHemp (default true): false stops every mob hemp draws: creepers now and then wandering into grown, open-sky hemp fields, endermen into Ender Haze and drowned to ripe Maui Wowie; a harvested Ender Haze plant provoking the endermen nearby; an opened Stash Jar, or any storage a player takes buds out of, drawing creepers; and the smell of loose buds in a player's inventory, or of buds in a bag, giving them away to creepers, even sneaking. Which mobs come to the fields and to a stash is the entity tags #hempdustry:drawn_to_hemp and #hempdustry:drawn_to_stash (creepers alone by default). The goals are still added to the mobs, they simply never start, so it takes effect on the next /hempdustry reload. mildew (default true): hemp catches powdery mildew rarely in the open, more often under glass or a roof; false keeps it off: no plant catches it, and a plant that has it is clean again on its next random tick. plantStress (default true): false stops flowering hemp being stressed into seeding its own buds: no overfeeding, overwatering, dry bed, stagnant tray, bone-dry field or lost light does it, a plant that loses its lamp only falls back to the sun's light, and a plant that is stressed already is healthy again on its next random tick. A world can turn creepersSeekHemp, mildew and plantStress off for itself alone with its game rules hempdustry:mobs_drawn_to_hemp, hempdustry:mildew and hempdustry:plant_stress; false here turns them off in every world, whatever the rules say.",
    "creepersSeekHemp": true,
    "cropGrowthMultiplier": 1.0,
    "machineSpeedMultiplier": 1.0,
    "mildew": true,
    "plantStress": true
  },
  "infuser": {
    "_comment": "Ticks; 20 ticks = 1 second. minTimeTicks (default 6000, 20-31980) is the earliest a batch can be pulled, 5 minutes; fullTimeTicks (default 18000, 40-32000, and at least minTimeTicks + 20) a full simmer, 15 minutes. The ceiling, 32000 (about 26 minutes), is as long a simmer as the screen can be told about.",
    "fullTimeTicks": 18000,
    "minTimeTicks": 6000
  },
  "loot": {
    "_comment": "The mod's additions to vanilla loot tables, each with a switch of its own. grassSeeds (default true): hemp seeds from broken tall grass and large ferns. chestSeeds (default true): seed stashes in chests: dungeons, mineshafts, mansions, outposts, shipwrecks, plains, taiga and desert village houses, the desert temple, the Nether's fortresses and bastions, end cities, abandoned camps, the Ancient City's ice box and ocean ruins; most strains that grow wild in one place only are found this way too. chestBuds (default true): buds in Ancient City chests, buried treasure and bastion treasure, and schwag in shipwreck supply chests. archaeologySeeds (default true): seeds in brushed suspicious sand and gravel (desert well and temple, trail ruins, warm ocean ruins) and in a sniffer's dig. barterSeeds (default true): Nether seeds among a piglin's barters. shipwreckFiber (default true): hemp fibre and canvas in shipwreck supply chests. fisherBait (default true): toasted hemp seeds in a village fisher's chest. fishingJunk (default true): hemp fibre among fishing junk. discs (default true): the mod's music discs in dungeon and mansion chests. enabled (default true): false removes all of them, whatever the switches say. chanceMultiplier (default 1.0, 0.0-10.0) scales every chance they are added with; each chance stays between 0 and 1. Loot tables are built when the server starts and on /reload, from the settings running then, and /reload does not read this file: after a change here run /hempdustry reload and then /reload, or restart. Creepers dropping the two discs is the #minecraft:creeper_drop_music_discs tag, not a setting here.",
    "archaeologySeeds": true,
    "barterSeeds": true,
    "chanceMultiplier": 1.0,
    "chestBuds": true,
    "chestSeeds": true,
    "discs": true,
    "enabled": true,
    "fisherBait": true,
    "fishingJunk": true,
    "grassSeeds": true,
    "shipwreckFiber": true
  }
}
```

And a game's own `config/hempdustry-client.json`, the first time it starts with the defaults:

```json
{
  "client": {
    "_comment": "This game's own preferences, read by it alone and sent to nobody. A modpack update that replaces hempdustry.json leaves this file alone, so a pack should not ship it: the client section of hempdustry.json starts this file the first time a game has none. updateCheck (default true): false stops this game checking for a newer release on start-up. A modpack turns it off in that client section, since the update it would announce cannot be taken anyway. biomeTintStrength (default 0.35, 0-1): how far hemp growing in the world is pulled towards the local grass colour, so a plant does not clash with the biome around it. 0 paints the crops exactly as drawn, 1 is the full tint vanilla gives grass. A change read by /hempdustry reload reaches plants already drawn only when they are drawn again (F3+A redraws them all). ripeAroma (default true): false stops the wisps that drift off ripe plants; vanilla's Particles setting thins or hides them along with every other particle. animations (default auto; auto, vanilla or off): how this game animates a player smoking, coughing, sniffing a jar or kicking a footbag. auto follows whatever animates the rest of the body (Not Enough Animations, Fresh Animations' player pack, or vanilla), vanilla is always vanilla's rigid style, off shows none of it. fanPuffs (default true): false stops the puffs of air a running Grow Fan lets off down the lane it blows on. terpenePuffs (default true): false stops the puff a Stash Jar lets off when a hand opens it. Both are this game's alone: the fan still blows, the jar's smell still gets out, and other players still see the puffs if their own files let them. /hempdustry reload re-reads this file in a game that hosts its own world.",
    "animations": "auto",
    "biomeTintStrength": 0.35,
    "fanPuffs": true,
    "ripeAroma": true,
    "terpenePuffs": true,
    "updateCheck": true
  }
}
```

On 1.21.1 the sections may come out in another order; the order means nothing, and the keys inside each are the same.

---

**See also:** [Server Guide](Server-Guide) · [Commands](Commands) · [Datapacks](Datapacks) · [Smoking](Smoking)
