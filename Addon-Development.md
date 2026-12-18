[Home](Home) › Developers › Addon Development

How to write a mod that works with Hempdustry 2: getting it into your build, the four addon events on Fabric, NeoForge and Forge, the types they hand you, strains and components from code, and exactly what you may rely on. For mod authors. If your idea needs no code — a strain, a recipe, a balance change — a datapack does it: see [Datapacks](Datapacks).

**On this page:** [Getting the mod into your build](#getting-the-mod-into-your-build) · [Declaring the dependency](#declaring-the-dependency) · [The addon events](#the-addon-events) · [On Fabric](#on-fabric) · [On NeoForge](#on-neoforge) · [On Forge](#on-forge) · [The types the events hand you](#the-types-the-events-hand-you) · [Strains from code](#strains-from-code) · [Item components from code](#item-components-from-code) · [Ids, tags and data](#ids-tags-and-data) · [What you can rely on](#what-you-can-rely-on)

## Getting the mod into your build

Hempdustry 2 is built for each loader and each Minecraft version separately. The versions still developed carry 2.2.0, on Fabric and NeoForge, with the same features:

| Loader | Minecraft 26.3 | Minecraft 1.21.11 | Minecraft 1.21.1 |
|---|---|---|---|
| Fabric | `hempdustry-fabric-2.2.0+26.3.jar` | `hempdustry-fabric-2.2.0+1.21.11.jar` | `hempdustry-fabric-2.2.0+1.21.1.jar` |
| NeoForge | `hempdustry-neoforge-2.2.0+26.3.jar` | `hempdustry-neoforge-2.2.0+1.21.11.jar` | `hempdustry-neoforge-2.2.0+1.21.1.jar` |

The other versions have a last build, which an addon for them builds against: **26.2** and **26.1.2** on Fabric and NeoForge (`hempdustry-<loader>-2.1.2+26.2.jar`, `…+26.1.2.jar`), **1.20.1** on Fabric and Forge (`hempdustry-fabric-2.1.2+1.20.1.jar`, `hempdustry-forge-2.1.2+1.20.1.jar`), and **1.18.2** and **1.16.5** on Forge (`hempdustry-forge-2.1.0+1.18.2.jar`, `hempdustry-forge-2.1.0+1.16.5.jar`), with none of 2.2 and with what those versions cannot hold left out ([Minecraft 1.18.2 and Hemp-Craft](Minecraft-1.18.2-and-Hemp-Craft), [Minecraft 1.16.5 and GanjaCraft](Minecraft-1.16.5-and-GanjaCraft)). (The 2.0.x releases were Fabric only, named `hempdustry-<version>+<minecraft>.jar`.) **Build against the jar of your own loader and Minecraft version.** A Fabric jar and a NeoForge jar are separate builds of the mod, and an addon compiled against one does not load against the other.

### The release jar (works today)

Download the jar for your loader from [GitHub releases](https://github.com/warlon-mhite/hempdustry-java/releases) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/ganjacraft) and put it in your project, say in `libs/`.

**Fabric, with Loom** — the Fabric jar is in intermediary names like every released Fabric mod, so Loom remaps it to whatever mappings you use:

```gradle
dependencies {
    // Compile against Hempdustry...
    modCompileOnly files("libs/hempdustry-fabric-2.2.0+1.21.11.jar")
    // ...and load it in your development client and server. Fabric API is needed at run time too.
    modLocalRuntime files("libs/hempdustry-fabric-2.2.0+1.21.11.jar")
}
```

Use `modImplementation` instead of the pair if your addon cannot run without Hempdustry.

**Fabric on Minecraft 26.x** — the game ships unobfuscated, Loom for 26.x (`net.fabricmc.fabric-loom`) remaps nothing, and the Fabric jar is in Mojang's names, so it goes on the plain configurations: `compileOnly` and `localRuntime` (or `implementation`), as on NeoForge below.

**NeoForge, with ModDevGradle** — the NeoForge jar is in Mojang's names, which is what NeoForge runs on, so it needs no remapping:

```gradle
configurations {
    // What the development runs load and your published jar does not depend on.
    localRuntime
    runtimeClasspath.extendsFrom localRuntime
}

dependencies {
    compileOnly files("libs/hempdustry-neoforge-2.2.0+1.21.11.jar")
    localRuntime files("libs/hempdustry-neoforge-2.2.0+1.21.11.jar")
}
```

That is the same arrangement Hempdustry's own NeoForge build uses for its recipe viewers. NeoForge needs nothing else at run time.

**Forge, on Minecraft 1.20.1, 1.18.2 and 1.16.5** — the Forge jar is in Forge's own SRG names, as every Forge mod for those versions is, so it goes on a configuration that remaps it: `modCompileOnly` / `modImplementation` with ModDevGradle's legacy plugin or Architectury Loom, `fg.deobf(…)` with ForgeGradle.

### Your local maven, from the source

To build against an unreleased version, or to get the sources jar beside the classes, build the mod yourself ([Building from Source](Building-from-Source)) at the release you want and publish it to your local maven:

```
./gradlew :fabric:publishToMavenLocal
```

That publishes `com.warlonmhite.hempdustry:hempdustry-fabric:<version>`, with the version as the mod reports it (`2.2.0+1.21.11`), plus its sources:

```gradle
repositories {
    mavenLocal()
}

dependencies {
    modImplementation "com.warlonmhite.hempdustry:hempdustry-fabric:2.2.0+1.21.11"
}
```

`./gradlew :neoforge:publishToMavenLocal` does the same for `com.warlonmhite.hempdustry:hempdustry-neoforge:<version>`, and on the 1.20.1, 1.18.2 and 1.16.5 lines `./gradlew :forge:publishToMavenLocal` for `com.warlonmhite.hempdustry:hempdustry-forge:<version>`; depend on those with `implementation` (NeoForge) or your Forge toolchain's remapping configuration.

### Not live yet

- **Modrinth's maven** (`https://api.modrinth.com/maven`), which serves every file uploaded to Modrinth, will work once the [Modrinth listing](https://modrinth.com/mod/hempdustry) clears review. It is still in review. The coordinates will be on this page when they exist; an older snippet naming `maven.modrinth:hempdustry:…` does not resolve today.
- **GitHub Packages**: the build can publish there, but no release has been, and reading from GitHub Packages needs a GitHub token. Don't depend on it yet.

### Names in the snippets

Hempdustry is written in Mojang's names (with Parchment parameter names on 1.21.x, 1.18.2 and 1.16.5; 26.x ships its own), on every loader and every Minecraft version, and so is every snippet on this page. On Minecraft 1.21.11 and 26.x an id is `Identifier`; on 1.21.1 and older it is `ResourceLocation`. On Fabric with Yarn mappings the vanilla names differ (`PlayerEntity` for `Player`, `World` for `Level`); Hempdustry's own names do not.

## Declaring the dependency

Say so in your mod's metadata, so a launcher and the loader can tell a player what is missing. The id is `hempdustry`.

**Fabric**, `fabric.mod.json` — use `depends` for a required dependency, `recommends` or `suggests` for an optional one:

```json
"depends": {
  "hempdustry": ">=2.2.0"
}
```

Fabric's version predicates follow SemVer, where a pre-release sorts before its release: to let a future beta match, write its tag into the bound (`>=2.3.0-beta`), because `>=2.3.0` does **not** match `2.3.0-beta+1.21.11`. Ask for `>=2.2.0` only if you read what 2.2 added (`Strain.Traits`, the facts below); an addon that uses only the events works from `>=2.1.0`.

**NeoForge**, `META-INF/neoforge.mods.toml` (on Forge, `META-INF/mods.toml` with `mandatory = true` in place of `type`):

```toml
[[dependencies.youraddon]]
modId = "hempdustry"
type = "required"          # or "optional"
versionRange = "[2.2.0,)"
ordering = "AFTER"
side = "BOTH"
```

Hempdustry runs on both client and server, so an addon that touches it usually does too.

> **Tip:** for an optional integration, keep every reference to Hempdustry's classes in a class of its own and load that class only when the mod is present — `FabricLoader.getInstance().isModLoaded("hempdustry")` on Fabric, `ModList.get().isLoaded("hempdustry")` on NeoForge. A class that names `HempdustryEvents` fails to load where Hempdustry is not installed.

## The addon events

Four events, the same on every loader, so another mod can react to Hempdustry — or refuse a hit — without a mixin:

| Fabric (`HempdustryEvents`) | NeoForge (posted on `NeoForge.EVENT_BUS`) | When | What you get |
|---|---|---|---|
| `ALLOW_SMOKE` | `AllowSmokeEvent` | before a hit, before anything is spent | player, contents, device stack — **return `false` / cancel the event to refuse the hit** |
| `AFTER_SMOKE` | `AfterSmokeEvent` | after a hit has landed | player, contents, device stack |
| `AFTER_EAT` | `AfterEatEvent` | when a player eats an edible | player, potency tier, quality |
| `AFTER_INFUSE` | `AfterInfuseEvent` | when a batch of Cannabutter is collected from an **Infuser** | level, position, strength, quality |

The details every listener needs:

- **Server thread only.** Every event is fired on the server thread. A listener may read and change the world directly; it must not block.
- **`ALLOW_SMOKE` comes before anything happens.** A refused hit costs the player nothing — no effects, no cooldown, no bud, no durability — and the item simply does nothing, as when it is empty. It is asked once per hit: for a **Bong**, whose hit is held, at the end of the draw. The check is on the server, so a player's arm may still swing.
- **`AFTER_SMOKE` comes last**: effects applied (or a green-out rolled instead of them), sound played, cooldown not yet started. The device stack is still loaded at that point, but a spliff's contents are about to be gone, so **read the contents from the event, not from the stack**. It fires for every spliff, pipe, bong and vaporizer hit.
- **`AFTER_EAT` fires at the moment of eating, not when the edible kicks in.** The effects are queued behind an onset of up to 4:20 (a server can scale it) and then arrive in stages, so a listener that wants to act when the high lands should schedule its own delay. The tier is the edible's potency, 1–4. It fires for the six edibles — **Space Cookie**, **Space Brownie**, a slice of **Space Cake**, **Cannabutter Toast**, **Dawamesk** and **Bucket of Bhang** — and not for an undosed one, or for the plain hemp-seed foods. *Since 2.2* an edible carries a THC tier and a CBD tier, and the event's `tier` is the THC one: an edible made from CBD-dominant or cannabinoid-free hemp, with no THC tier, fires no event, like an undosed one.
- **`AFTER_INFUSE` fires however the batch leaves the tub** — a player, a hopper, a pipe or the tub's own spout. It is the last moment the batch's numbers exist: strength (how much hemp went in, 1–24) and quality. *Since 2.2* the strength counts the hemp by weight, whatever its chemotype: each decarboxylated hemp, washed or not, counts one, and scorched hemp one per four, rounded up. For a THC-dominant batch that is the butter's strength, as in 2.1.
- **Consumption has two doors.** A hit is `AFTER_SMOKE`, an edible is `AFTER_EAT`. A tolerance system that listens only to the first counts every joint and misses every brownie.

### On Fabric

`com.warlonmhite.hempdustry.api.HempdustryEvents`: four Fabric API `Event`s. Register in your mod initializer:

```java
import com.warlonmhite.hempdustry.api.HempdustryEvents;
import net.fabricmc.api.ModInitializer;
import net.minecraft.network.chat.Component;
import net.minecraft.world.level.Level;

public final class YourAddon implements ModInitializer {
    @Override
    public void onInitialize() {
        // A veto: no smoking in the Nether. Any listener returning false refuses the hit.
        HempdustryEvents.ALLOW_SMOKE.register((player, contents, device) ->
                !player.level().dimension().equals(Level.NETHER));

        // After a hit: contents is what was smoked, read from here rather than from the stack.
        HempdustryEvents.AFTER_SMOKE.register((player, contents, device) ->
                player.displayClientMessage(Component.literal(
                        "Dose " + contents.dose() + " of ").append(contents.loadName()), true));

        // An edible eaten: tier 1-4 and the butter's quality.
        HempdustryEvents.AFTER_EAT.register((player, tier, quality) ->
                player.displayClientMessage(Component.literal(
                        "Tier " + tier + ", " + quality.getSerializedName()), true));

        // A batch collected from an Infuser at pos.
        HempdustryEvents.AFTER_INFUSE.register((level, pos, strength, quality) -> {
            // strength: 1-24 hemp; quality: the grade it was collected at
        });
    }
}
```

The listener interfaces are `HempdustryEvents.AllowSmoke` (`boolean allowSmoke(Player, SmokeContents, ItemStack)`), `AfterSmoke` (`void afterSmoke(Player, SmokeContents, ItemStack)`), `EdibleEaten` (`void onEaten(Player, int tier, Quality)`) and `CannabutterInfused` (`void onInfused(Level, BlockPos, int strength, Quality)`), if you prefer a class to a lambda.

### On NeoForge

*New in 2.1.* The same four as NeoForge events in the same package, `com.warlonmhite.hempdustry.api`, posted on `NeoForge.EVENT_BUS` (the game bus, not your mod bus):

| Event | Getters | Cancellable |
|---|---|---|
| `AllowSmokeEvent` | `getPlayer()`, `getContents()`, `getDevice()` | **yes** — cancel it to refuse the hit |
| `AfterSmokeEvent` | `getPlayer()`, `getContents()`, `getDevice()` | no |
| `AfterEatEvent` | `getPlayer()`, `getTier()`, `getQuality()` | no |
| `AfterInfuseEvent` | `getLevel()`, `getPos()`, `getStrength()`, `getQuality()` | no |

```java
import com.warlonmhite.hempdustry.api.AfterEatEvent;
import com.warlonmhite.hempdustry.api.AfterInfuseEvent;
import com.warlonmhite.hempdustry.api.AfterSmokeEvent;
import com.warlonmhite.hempdustry.api.AllowSmokeEvent;
import net.minecraft.network.chat.Component;
import net.minecraft.world.level.Level;
import net.neoforged.bus.api.IEventBus;
import net.neoforged.fml.ModList;
import net.neoforged.fml.common.Mod;
import net.neoforged.neoforge.common.NeoForge;

@Mod("youraddon")
public final class YourAddon {
    public YourAddon(IEventBus modBus) {
        if (ModList.get().isLoaded("hempdustry")) {
            HempdustryHooks.register();
        }
    }
}

final class HempdustryHooks {
    static void register() {
        NeoForge.EVENT_BUS.addListener(HempdustryHooks::onAllowSmoke);
        NeoForge.EVENT_BUS.addListener(HempdustryHooks::onAfterSmoke);
        NeoForge.EVENT_BUS.addListener(HempdustryHooks::onAfterEat);
        NeoForge.EVENT_BUS.addListener(HempdustryHooks::onAfterInfuse);
    }

    private static void onAllowSmoke(AllowSmokeEvent event) {
        if (event.getPlayer().level().dimension().equals(Level.NETHER)) {
            event.setCanceled(true);
        }
    }

    private static void onAfterSmoke(AfterSmokeEvent event) {
        event.getPlayer().displayClientMessage(Component.literal(
                "Dose " + event.getContents().dose() + " of ").append(event.getContents().loadName()), true);
    }

    private static void onAfterEat(AfterEatEvent event) {
        event.getPlayer().displayClientMessage(Component.literal(
                "Tier " + event.getTier() + ", " + event.getQuality().getSerializedName()), true);
    }

    private static void onAfterInfuse(AfterInfuseEvent event) {
        // event.getStrength(): 1-24 hemp; event.getQuality(): the grade
    }
}
```

### On Forge

*Minecraft 1.20.1, 1.18.2 and 1.16.5.* The same four classes, with the same getters, in the same package, posted on Forge's `MinecraftForge.EVENT_BUS`. `AllowSmokeEvent` is `@Cancelable`: `event.setCanceled(true)` refuses the hit. Register as on NeoForge above, with `MinecraftForge.EVENT_BUS.addListener(…)` and `ModList.get().isLoaded("hempdustry")` from `net.minecraftforge`, and in each version's own vanilla names.

## The types the events hand you

The events pass three of the mod's own types. They are covered by the same promise as the events ([below](#what-you-can-rely-on)).

**`com.warlonmhite.hempdustry.item.custom.SmokeContents`** — what is loaded in a spliff, pipe, bong, vaporizer or moon rock; the value of the `hempdustry:smoke_contents` component.

| Member | Gives |
|---|---|
| `entries()` | the list of `SmokeContents.Entry`: each strain and its dose. One entry, or two for a bud with a pinch of hash or a moon rock. *Since 2.2* an entry is `Entry(Holder<Strain> strain, int count, Chemotype stamp, int potency, BudTier tier)`: `potency` is the sum of its buds' potency-band offsets and `tier` its bud tier. `chemotype()` gives what the entry is: a plant's buds are always their strain's chemotype, and `stamp` speaks for the rest (schwag, scorched hemp, the hash family). 2.1's constructor `Entry(strain, count)` still works and means a THC-dominant, Mid, Dank entry |
| `dose()` | the total dose, every entry together |
| `primaryStrain()`, `primaryCount()` | the entry with the most (a tie goes to the plant) and its count — the strain the item is named and tinted after. `null` and `0` only for an empty load, which no event carries |
| `hashAdditive()` | `Optional` of the strain with no plant riding with a plant strain, if there is one |
| `isEmpty()`, `isBlend()` | nothing loaded; more than one entry |
| `color()` | the load's tint, the entries' colours weighted by count |
| `loadName()` | the name of what is loaded, as a translatable `Component` |
| `effects(int durationTicks, boolean onExhale, RandomGenerator random)` | fresh effect instances for one hit of this load, before the server's config |
| `buffBonus()` | 1 when a bud is loaded with a concentrate, else 0 |
| `SmokeContents.of(…)`, `EMPTY`, `CODEC`, `PACKET_CODEC` | building one, and its codecs |

**`com.warlonmhite.hempdustry.strain.Strain`** — one strain, a record in the `hempdustry:strain` registry. Its components are the JSON fields of [a strain file](Datapacks#strains): `translationKey()`, `color()`, `modelIndex()`, `seedItem()` (`Optional<Item>`), `buds()`, `wildFlower()` (`Optional<Block>`), `greenOutFactor()`, `dosePerItem()`, `smokeEffects()` (a list of `Strain.SmokeEffect`), `coughFactor()` and, *since 2.2*, `traits()`. **`wildFlower().isPresent()` is the mod's own test for "this strain grew on a plant"**; hash, rosin, scorched hemp and schwag answer no. `Strain.SmokeEffect` is `effect()`, `baseAmplifier()`, `scales()`, `durationFactor()`, `onExhale()`, `chance()` and `maxAmplifier()`, and *since 2.2* `label()`, what the effect comes from (`EffectLabel.THC`, `CBD`, `STRAIN` or `SMOKE`); an effect written without one takes `THC` if it `scales` and `STRAIN` if not, which is what every 2.1 effect meant; and `doseBuysTime()`, whether every bud past the first lengthens it.

**`com.warlonmhite.hempdustry.item.custom.Quality`** — a Cannabutter grade: `ROUGH`, `STANDARD`, `CLEAN` or `PERFECT`, lowest first. `getSerializedName()` is the name in data (`"rough"` …), `getTranslationKey()` its lang key, `next()` the grade above (`null` at the top). The potency **tier** is a plain `int`, 1–4.

### A strain's traits

*New in 2.2.* Everything a strain gained in 2.2 sits in one block, `Strain.Traits`, read through `strain.traits()`, so `Strain` never needs another constructor when a trait is added later. Each trait is a fact about the strain, the same whether it is the mod's, a datapack's or one of your own:

| `Strain.Traits` | Gives | In the strain file |
|---|---|---|
| `chemotype()` | `Chemotype`: `THC_DOMINANT`, `BALANCED`, `CBD_DOMINANT`, `CBG_DOMINANT` or `CANNABINOID_FREE` | `chemotype` |
| `terpene()` | `Optional<ResourceKey<Terpene>>`, a key in the `hempdustry:terpene` registry (`Terpene.MYRCENE` …) | `terpene` |
| `smokeColor()` | `Optional<Integer>`, the colour its smoke takes when it is not its terpene's (schwag smokes stale hay) | `smoke_color` |
| `potency()` | `Potency`: a Mid bud's worth at the oven (`base()`) and the odds of each `PotencyBand` a plant rolls | `potency` |
| `jarColour()` | `Optional<Integer>`, the colour of its buds' pistils in a Stash Jar when it is not the strain's `color` | `jar_color` |
| `quality()` | `GrowQuality`: the odds of each quality gene, which leans a harvest's bud tier | `plant.grow_quality` |
| `resistances()` | `Resistances`: the odds of each resistance step, per kind of stress | `plant.resistances` |
| `resin()` | `ResinSheet`: the odds of each `ResinStep`, and its `ResinTexture` | `plant.resin` |

Start from `Strain.Traits.DEFAULT`, what a strain naming none of them reads as, and set what differs with the `with…` methods (`withChemotype`, `withTerpene`, `withoutTerpene`, `withSmokeColor`, `withoutSmokeColor`, `withPotency`, `withJarColour`, `withoutJarColour`, `withQuality`, `withResistances`, `withResin`); `strain.withTraits(traits)` gives the strain with them in place:

```java
Strain.Traits traits = Strain.Traits.DEFAULT
        .withChemotype(Chemotype.BALANCED)
        .withTerpene(Terpene.MYRCENE);
```

### What a stack carries

*New in 2.2.* What a bud, a leaf or a piece of hash carries, read with one static call each. A stack with nothing written reads as what every 2.1 item was:

| Call | Gives | Unmarked reads as |
|---|---|---|
| `Chemotype.of(stack)` | the chemotype stamped on hemp matter (leaves, schwag, scorched hemp, hash). A bud carries no stamp: it is its strain's chemotype. `Chemotype.ofMatter(stack, registries)` answers for both, as every machine asks | `THC_DOMINANT` |
| `PotencyBand.of(stack)` | `LOW`, `MID`, `HIGH` or `EXTRA_HIGH`; `offset()` is −1 to +2 | `MID` |
| `BudTier.of(stack)` | `MIDS`, `DANK`, `TOP_SHELF` or `EPIC`; `rank()` orders them | `DANK` |
| `ResinStep.of(stack)` | `VERY_LOW`, `LOW`, `AVERAGE`, `RICH` or `VERY_RICH`; `offset()` is −2 to +2 | `AVERAGE`, or `VERY_RICH` for a bud in `#hempdustry:siftable/resinous` (Beldía) |

**Facts, not rules.** These types say what a strain or a stack *is*. How the mod acts on them (the rolls at planting, the stamps, the doses) lives in `com.warlonmhite.hempdustry.strain.internal`, which no event names and nothing promises: it may change in any release, as balance does.


### The 2.0 bridges

2.1 made a strain's seeds and flower optional, because the hash family has neither. So that an addon built against 2.0 still links, 2.0's members are still there, deprecated:

| 2.0 member (deprecated) | Says | Use instead |
|---|---|---|
| `Strain.seeds()` | the seed item, or `Items.AIR` for a strain with no plant — never `null` | `seedItem()`, an `Optional<Item>` |
| `Strain.flower()` | the wild flower block, or `Blocks.AIR` | `wildFlower()`, an `Optional<Block>` |
| `new Strain(key, color, modelIndex, seeds, buds, flower, effects)` | a plant strain with every 2.1 field at its default | the canonical constructor |
| `Strain.effects(int dose, int durationTicks)`, `SmokeContents.effects(int durationTicks)` | the whole hit — the hit's and the exhale's effects together, every effect with a chance taken as landing (a chance of zero still never does) | `effects(…, boolean onExhale, RandomGenerator)` |

The older constructors of `Strain.SmokeEffect` are kept too. New code should use the 2.1 members.

2.2 keeps 2.1's shapes the same way, with nothing deprecated: 2.1's ten-argument `Strain` constructor still works and gives the strain `Strain.Traits.DEFAULT`, `SmokeContents.Entry(strain, count)` gives a THC-dominant, Mid, Dank entry, and 2.1's `Strain.SmokeEffect` constructor gives the label its `scales` stood for. `Strain.CODEC` reads every 2.1 strain file.

## Strains from code

Strains are a **synced datapack registry**, `Strain.REGISTRY_KEY` (`hempdustry:strain`), loaded when a world opens and sent to every client. Read them through the world's registry access, never cache them across worlds, and remember a datapack may have changed or added any of them.

```java
import com.warlonmhite.hempdustry.strain.Strain;
import net.minecraft.core.Holder;
import net.minecraft.resources.Identifier;
import net.minecraft.resources.ResourceKey;

static final ResourceKey<Strain> PURPLE_KUSH =
        ResourceKey.create(Strain.REGISTRY_KEY, Identifier.fromNamespaceAndPath("hempdustry", "indica"));

// level is any Level, or a server's registryAccess()
Optional<Holder.Reference<Strain>> kush = Strain.registry(level.registryAccess()).get(PURPLE_KUSH);
List<Holder.Reference<Strain>> every = Strain.all(level.registryAccess());     // sorted: model_index, then id
Optional<Holder.Reference<Strain>> fromItem = Strain.fromBuds(level.registryAccess(), stack.getItem());

// In AFTER_SMOKE: did this hit hold Purple Kush?
boolean kushHit = contents.entries().stream().anyMatch(entry -> entry.strain().is(PURPLE_KUSH));
```

**Read a `Holder<Strain>` through `value()` and `is(key)`, never through `unwrapKey().orElseThrow()`.** A strain is not promised to have a registry id: a later version may carry strains written on the seeds and buds themselves, listed in no registry, and an addon that unwraps the key would throw on them.

The strain ids are on [Datapacks](Datapacks#the-shipped-strains) — `indica` is Purple Kush, `sativa` Lemon Haze, `beldia` Beldía. Build the keys yourself as above: the mod's own constants (`ModStrains`) are internal.

**Shipping strains of your own** is data, even from a mod: put the JSON in your jar at `data/<your mod id>/hempdustry/strain/<id>.json`, pointing at your own items ([Datapacks](Datapacks#strains)). Your strain packs into every device with no code. To give its spliff art of its own, use a `model_index` of 100 or more and ship the model, the texture and an entry in the spliff's item definition ([Resource Packs](Resource-Packs#per-strain-art)); 1–99 are Hempdustry's, and the log warns about a clash.

## Item components from code

The component ids are frozen; the class that registers them, `ModComponents`, is not. To read a component without depending on internals, look its type up by id once the game has started:

```java
import com.warlonmhite.hempdustry.item.custom.SmokeContents;
import net.minecraft.core.component.DataComponentType;
import net.minecraft.core.registries.BuiltInRegistries;
import net.minecraft.resources.Identifier;
import net.minecraft.world.item.ItemStack;

@SuppressWarnings("unchecked")
static SmokeContents smokeContents(ItemStack stack) {
    return BuiltInRegistries.DATA_COMPONENT_TYPE
            .getOptional(Identifier.fromNamespaceAndPath("hempdustry", "smoke_contents"))
            .map(type -> stack.get((DataComponentType<SmokeContents>) type))
            .orElse(SmokeContents.EMPTY);
}
```

It answers `SmokeContents.EMPTY` for a stack with nothing loaded. On Minecraft 1.21.1 the id is a `ResourceLocation` (`ResourceLocation.fromNamespaceAndPath`). The components, their value types and what carries them are on [Datapacks](Recipes-Loot-and-Worldgen#data-components): `smoke_contents` (`SmokeContents`), `charges` (`Integer`), `cooldown_until` (`Long`), `strength` (`Integer`), `quality` (`Quality`) and `potency` (`Integer`), and *since 2.2* `cbd_strength` and `cbd_potency` (`Integer`), `chemotype` (`Chemotype`), `potency_band` (`PotencyBand`), `bud_tier` (`BudTier`), `resin_step` (`ResinStep`) and `stash_contents`, a Stash Jar's buds. For the four genetics components, `Chemotype.of`, `PotencyBand.of`, `BudTier.of` and `ResinStep.of` ([above](#what-a-stack-carries)) read them with the right default and need no lookup.

## Ids, tags and data

Much of what an addon wants needs no code at all, and these are as stable as the API:

- **Registry ids** — `hempdustry:indica_buds`, `hempdustry:hemp_press`, `hempdustry:smoke` … — never change or go away. Refer to the mod's content by id rather than by its Java fields.
- **Tags** — another mod's milk in `#hempdustry:milk_buckets`, a forge or crucible in `#hempdustry:heat_sources`, a knife in `#hempdustry:hash_cutters`, a lamp in `#hempdustry:grow_lamps`, siftable plant matter in `#hempdustry:siftable/*`, *since 2.2* buds of your own in `#hempdustry:buds` (and so in a Stash Jar), your mod's creepers in `#hempdustry:drawn_to_hemp` and `#hempdustry:drawn_to_stash`, your bags in `#hempdustry:leaks_the_smell`, and the mod's own items in the `c:` convention tags. The full list: [Tags](Tags).
- **Recipe types** — `hempdustry:decarboxylating`, `infusing` and `pressing` take your items by recipe, the crafting types `infused_shaped` and `infused_shapeless` make your own edibles carry potency and quality, and *since 2.2* `sifting` sets what the Sifting Box takes and `stamped_shaped`, `stamped_shapeless` and `stamped_smelting` carry a chemotype through a craft ([Datapacks](Recipes-Loot-and-Worldgen#recipe-types)).
- **Advancement triggers** — `hempdustry:smoke` and `hempdustry:harvest_hemp`, filterable by strain, device, light and bed, and *since 2.2* `hempdustry:edible_kicks_in` and `hempdustry:hush_avoided_vibration` ([Datapacks](Recipes-Loot-and-Worldgen#advancement-triggers)).
- **Balance data** — devices, edibles and the green-out are datapack files ([Datapacks](Datapacks)), and *since 2.2* so are the grow climate, the genetics and the terpenes ([Datapacks](Datapacks)).

## What you can rely on

- **Frozen: the `com.warlonmhite.hempdustry.api` package, and the types its signatures name** — `SmokeContents` (and its `Entry`), `Strain` (and its `SmokeEffect` and, since 2.2, its `Traits`) and `Quality` — **with every public member they have.** *Since 2.2* that includes the facts they hand out: the `Chemotype`, `PotencyBand`, `BudTier`, `ResinStep`, `Terpene` and `EffectLabel` types and the sheets in `Strain.Traits`, and the `of(stack)` calls on them. From the release that ships it, each is additive-only: members and events may be added, never removed or re-shaped, deprecated bridges included. A release is checked against the last one for exactly this before it goes out.
- **Within a loader.** Fabric's `HempdustryEvents` has been frozen since 2.0; the NeoForge events are frozen from their first public build, 2.1.0, and the Forge events from theirs, 2.1.0 on 1.18.2 and 1.16.5 and 2.1.1 on 1.20.1. They are different builds and the promise is about each loader's own: a Fabric, a NeoForge and a Forge jar are never interchangeable.
- **The same API on every Minecraft version**, written for each one's names. On 1.18.2 and 1.16.5, which have no datapack registries for mods, a strain's `Holder` is the mod's own `com.warlonmhite.hempdustry.registry.Holder` and `effects(…)` takes a `java.util.Random`; and on those and on 1.20.1, since item components came with Minecraft 1.20.5, the component data sits in the stack's tag under the same ids (`hempdustry:smoke_contents` …).
- **Internal: everything else.** `ModItems`, `ModBlocks`, `ModComponents`, `ModStrains`, the rules behind the genetics in `com.warlonmhite.hempdustry.strain.internal`, the smoking and edible code, the block entities, the platform layer — any of it may be renamed or rewritten in any release. **Please don't mixin into it**: a refactor on our side would then break your mod, which is the failure the API exists to prevent. If you need a hook the API does not have, [open an issue](https://github.com/warlon-mhite/hempdustry-java/issues) and ask for it.

What is frozen beyond code — ids, block states, components, data formats, asset paths — is on [Stability Promise](Stability-Promise).

**See also:** [Datapacks](Datapacks) · [Stability Promise](Stability-Promise) · [Building from Source](Building-from-Source) · [Tags](Tags)
