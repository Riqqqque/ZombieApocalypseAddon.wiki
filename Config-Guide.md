# Config Guide

The config file is:

```text
config/zombieapocalypseaddon-common.toml
```

Start the server once to generate the file. Every setting with its default and allowed range is listed in the [[Config Reference|Config-Reference]]. For complete setups with commands and config values, see the [[Setup Guides|Setup-Guides]].

- In-game `/za` commands save right away and never reset other settings, so they are the easiest way to change things.
- Edits to the file are picked up while the game runs, and operators see an "Applied N changes from the config file" message. Editing with the server stopped, or from the title screen in singleplayer, is still the safest way.
- If you save a file with a typo while the game runs, the mod names the broken line, tells operators, and keeps the settings already in use. If the game starts with a broken line, only that line is left out and the original file is kept as `zombieapocalypseaddon-common.toml.broken`. Files saved as "UTF-8 with BOM" are read normally.
- `/za config reset <section>` puts one section back to its defaults, and `/za config reset all` resets everything.

## Easiest Setup

You do not need to edit TOML for a normal setup. Run one of these in game:

```mcfunction
/za preset casual
/za preset standard
/za preset hardcore
```

- `casual` lowers pressure, delays daytime waves and scheduled hordes until day 10, keeps random blood moons away until day 7, and disables baby zombies. Lit bases stay protected, as in Standard.
- `standard` restores the recommended core balance.
- `hardcore` increases wave pressure, event pressure, and scaling speed, and ignores block light, so torches no longer protect bases.

Presets turn custom and daytime waves on and change spawning (including the night cap, which goes back to the day cap), events (including the blood moon start day), and basic scaling. They also restore a safe spawn range, minimum distance, attempt count, and open-sky rule, so an old impossible distance setup cannot break a preset. They never change block breaking, block placing, towering, animal hunting, gear tiers, scaling steps, extra zombies per wave, or advanced attribute values.

Check the result with `/za status`.

Feature `on` commands keep your values. They turn on anything the feature depends on and fix only a value that would leave it doing nothing, such as a 0% chance. Features with a start day wait for it: `/za towering on` waits for day 20 by default, and `/za towering dayone` starts it today.

## What to Edit First

Normal servers should focus on these sections:

1. `[dayspawning]`: wave timing, chance, size, cap, distance, daytime/night-only mode, daylight grace, and light protection.
2. `[variants]`: Husk, Drowned, baby zombie, and Zombie Villager chances.
3. `[horde]`: scheduled high-pressure events.
4. `[bloodmoon]`: random high-pressure nights.
5. `[scaling]`: basic difficulty growth over world days.

Usually leave these alone:

- `[compatibility]`
- `[attributes]`
- `[attributes.variants]`
- `[attributes.contexts]`

## How Values Work

- `20` ticks equals one second.
- Chances use `0.0` through `1.0`. For example, `0.25` means 25%.
- A multiplier of `1.0` means no change, `1.25` means 25% stronger, and `0.8` means 20% weaker.
- A start day of `0` means the feature can work immediately when enabled.
- Change one performance-heavy setting at a time and test with the expected player count.

## Compatibility Defaults

The `[compatibility]` section is already configured for the safest mixed-mod behavior. Keep every `respect...` option and `preserveExistingZombieEquipment` enabled unless you deliberately want systems to stack.

Most modded zombies work automatically. Only unusual infected mobs that do not extend Minecraft's `Zombie` class need an exact ID:

```toml
additionalZombieEntityTypes = "examplemod:infected,examplemod:walker"
```

Exclude a boss or friendly zombie from every addon system with:

```toml
excludedZombieEntityTypes = "examplemod:zombie_boss,examplemod:friendly_zombie"
```

Exclusions always win. See [[Mod Compatibility|Compatibility]] before changing this section.

## Settings New Players Usually Want

### Make Custom Spawning Night-Only

Use:

```toml
enableDaytimeSpawning = false
```

This permanently blocks the addon's custom waves during daytime in the Overworld and other dimensions with a normal day/night cycle. Normal night waves, blood moons, and dusk hordes (the default) still work, and manual hordes can only be started at night. If `hordeStartsAtDusk` is false, scheduled dawn hordes pause in night-only mode. The Nether, End, and other fixed-time dimensions still use `netherSpawning` and `endSpawning`.

The matching live command is:

```mcfunction
/za spawn daytime off
```

### Make Daytime Safer At The Start

Use:

```toml
daylightSpawnStartDay = 10
```

This means custom daytime spawning starts on day 10. Night spawning and blood moons can still happen before then. Scheduled hordes also wait for day 10, including dusk hordes in night-only mode. This is a temporary grace period, not permanent night-only mode.

### Torch Protection For Bases

Lit areas are protected by default:

```toml
maxBlockLightForSpawning = 0
```

Custom spawns only happen in complete block darkness, so torches, lanterns, glowstone, campfires, and similar blocks keep bases safe. Raise the value to allow spawns in dimmer spots, or set `-1` to ignore block light entirely.

Important: this setting only checks block light. It does not disable daytime waves; use `enableDaytimeSpawning = false` for that.

### Allow Covered And Cave Spawns

Use:

```toml
requireOpenSkyForOverworldSpawns = false
```

The mod then searches near each player's height for valid interiors, caves, and covered spaces before falling back to the surface. `maxBlockLightForSpawning` still protects bright covered areas.

### Disable Baby Zombies

Use:

```toml
babyZombieChance = 0.0
```

This disables new baby zombie-class spawns from this mod.

### Give Nights Their Own Zombie Cap

Use:

```toml
maxNightZombiesPerPlayer = 20
```

This setting is in `[nightspawning]`. At night, custom waves stop once 20 zombie-class mobs are near a player, hordes included, and blood moons too unless they have their own cap (below). `0` (default) uses `maxDayZombiesPerPlayer` at night too. It can also be higher than the day cap for busier nights. A daytime thunderstorm counts as night here, as it does for vanilla mob spawning, and fixed-time dimensions such as the Nether always use the day cap. Presets set it back to `0`.

The matching live command is:

```mcfunction
/za spawn nightmax 20
```

### Give Blood Moons Their Own Zombie Cap

Use:

```toml
maxBloodMoonZombiesPerPlayer = 100
```

This setting is in `[bloodmoon]`. While a blood moon is active, custom waves stop once 100 zombie-class mobs are near a player. `0` (default) uses the night cap, or `maxDayZombiesPerPlayer` when no night cap is set. It can be lower or higher than the other caps. Presets set it back to `0`.

The matching live command is:

```mcfunction
/za spawn bloodmoonmax 100
```

### Zombie Block Breaking

Block breaking is disabled by default. Leave it off if you do not want zombies damaging player builds.

The important settings are under `[blockbreaking]`:

```toml
enableZombieBlockBreaking = false
zombieBlockBreakingStartDay = 10
zombieBlockBreakingDuringEvents = false
zombieBlockBreakingAllowedBlocks = ""
zombieBlockBreakingDuration = 0
zombieBlockBreakingProfiles = ""
zombieBlockBreakingInterval = 100
zombieBlockBreakingChance = 0.2
zombieBlockBreakingRange = 1
zombieBlockBreakingMaxHardness = 3.0
zombieBlockBreakingDropBlocks = false
zombieBlockBreakingRequireTarget = true
zombieBlockBreakingRequireObstacle = true
zombieBlockBreakingRespectMobGriefing = true
zombieBlockBreakingAllowBlockEntities = false
zombieBlockBreakingAllowToolRequiredBlocks = false
zombieBlockBreakingAllowLightBlocks = false
```

Default `100` ticks means each zombie checks at most once every 5 seconds, then has a 20% chance to try. Containers, machines, light sources, blocks requiring tools, unloaded areas, world-border blocks, and unbreakable blocks remain protected by default.

To limit damage to glass and oak planks, replace the two default values under `[blockbreaking]` with these lines.

```toml
zombieBlockBreakingAllowedBlocks = "minecraft:glass,minecraft:oak_planks"
zombieBlockBreakingDuration = 60
```

Use one comma-separated string of exact block IDs. Invalid IDs never match. A blank string removes the filter. Listed blocks must still pass all protection checks.

The duration accepts 0 to 72000 ticks. A successful attempt breaks immediately at 0. At 60 the zombie must keep working on the same block for three seconds at 20 ticks per second. Chance applies once at the start. Existing configs use a blank filter and 0 ticks by default.

To give ordinary zombies 50 seconds and husks two seconds per block at 20 ticks per second, edit this line under `[blockbreaking]`.

```toml
zombieBlockBreakingProfiles = "minecraft:zombie=1000,minecraft:husk=40"
```

Each entry pairs an exact entity ID with a duration of 0 to 72000 ticks. The last valid entry for each ID wins. The addon ignores invalid entries. Other eligible zombies use `zombieBlockBreakingDuration`. Leave the string empty to use that duration for every type. Check `/za breaking profiles list` after editing.

For the safest setup, keep range at `1`, keep drops disabled, and keep the container, tool and light permissions false. Protection mods can cancel the loader block-break event when `zombieBlockBreakingRespectMobGriefing` is true.

### Zombie Block Placing

Block placing is separate from block breaking and is also disabled by default. It only makes one-block steps and fills one-block-deep gaps.

The settings are under `[blockplacing]`:

```toml
enableZombieBlockPlacing = false
zombieBlockPlacingStartDay = 15
zombieBlockPlacingDuringEvents = false
zombieBlockPlacingInterval = 100
zombieBlockPlacingChance = 0.15
zombieBlockPlacingBlock = "minecraft:cobblestone"
zombieBlockPlacingMaxPerZombie = 8
zombieBlockPlacingMaxTargetDistance = 32
zombieBlockPlacingRequireTarget = true
zombieBlockPlacingRequireObstacle = true
zombieBlockPlacingRespectMobGriefing = true
zombieBlockPlacingAllowBridges = true
zombieBlockPlacingAllowSteps = true
zombieBlockPlacingReplaceFluids = false
zombieBlockPlacingReplaceReplaceableBlocks = false
```

Default `100` ticks means each zombie checks at most once every 5 seconds. The 15% chance is checked only after the timing, target, distance, and obstacle rules pass.

The block ID must name a stable, solid, breakable block without a block entity. Good choices include `minecraft:cobblestone`, `minecraft:dirt`, and `minecraft:oak_planks`. Air, sand, gravel, fluids, unbreakable blocks, chests, machines, and non-solid blocks are rejected.

For the safest setup, keep the lifetime limit low, require a target and obstacle, protect fluids and replaceable blocks, and keep `zombieBlockPlacingRespectMobGriefing` true. The normal loader block-place event is always fired so claim and protection mods can cancel placement.

### Zombie Towering

Towering is separate from block placing and block breaking. It is disabled by default and uses Minecraft's passenger system to form real moving zombie stacks without changing blocks.

The settings are under `[towering]`:

```toml
enableZombieTowering = false
zombieToweringStartDay = 20
zombieToweringDuringEvents = false
zombieToweringStanding = false
zombieToweringInterval = 20
zombieToweringChance = 0.45
zombieToweringMaxTargetDistance = 32
zombieToweringMinNearbyZombies = 2
zombieToweringCrowdRadius = 2.25
zombieToweringMaxStackSize = 0
zombieToweringMaxTowersPerPlayer = 3
zombieToweringDynamicHeightEnabled = true
zombieToweringTargetHeightOffset = 1
zombieToweringSmartDismountEnabled = true
zombieToweringJumpingEnabled = false
zombieToweringJumpCooldownTicks = 10
zombieToweringDismountDistance = 2.75
zombieToweringVerticalBoost = 0.48
zombieToweringForwardBoost = 0.18
zombieToweringMaxHeightAboveTarget = 8
zombieToweringRequireObstacle = true
```

Default `20` ticks means each unstacked zombie checks at most once per second, with checks staggered by entity ID. The chance roll runs before the nearby-entity lookup. With `zombieToweringRequireObstacle = true`, ordinary ground combat, crowd collisions, and normal player jumps are ignored. A stack needs a valid target, enough nearby zombie-class mobs, safe rider clearance, and either meaningful elevation or a route the bottom zombie cannot navigate normally. Loose zombies prefer the deepest nearby compatible stack and join its actual top. The stack uses its bottom zombie's remembered target through brief AI target loss.

`zombieToweringMaxStackSize` accepts `0-1000000`. `0` means no zombie-count cap and `1` prevents a stack. The default remains bounded by `zombieToweringDynamicHeightEnabled`: the top may reach the target's block Y level plus `zombieToweringTargetHeightOffset`. `zombieToweringMaxTowersPerPlayer` limits separate towers per player; `0` means unlimited.

`zombieToweringSmartDismountEnabled` waits briefly for the target to remain reachable on the ground, then moves one top rider at a time to a nearby collision-free position with a real floor. A blocked position is rejected instead of putting the zombie inside terrain. Each release discards inherited knockback and adds no upward velocity. Optional jump attacks are off by default; when enabled, their configured motion also replaces inherited hit velocity instead of adding to it.

`zombieToweringJumpCooldownTicks` is the legacy config name for the pace between all changes to one tower: adding a rider, safely removing a rider, or making an optional jump attack. Default `10` means half a second. Use `/za towering pace <ticks>` in game; `/za towering jumpcooldown` remains compatible with old command blocks.

When dynamic height is off, `zombieToweringMaxHeightAboveTarget` is the fallback height cap; `0` removes it. `/za towering unlimited` sets count and fallback height to `0`, disables dynamic height and smart collapse, and leaves jump attacks off. Minecraft passenger chains become expensive when extremely tall, so unrestricted mode is an expert option. For normal play, use `/za towering on` and change only the start day or per-player tower cap.

### Animal Hunting

Animal hunting is disabled by default. The whole system sits under `[animalhunting]` and stays off until `enableAnimalHunting = true`. `/za hunt on` toggles it in game.

```toml
enableAnimalHunting = false
huntBabies = false
alwaysHunting = false
berserkerHunting = false
huntStartDay = 0
huntCooldownTicks = 1200
huntCapPerZombiePerDay = 10
huntCapPerLevelPerDay = 20
huntFollowDistanceFactor = 1.0
eatDroppedFood = true
eatCooldownTicks = 40
healthPerNutrition = 1
feedingMaxHealthBoost = 20
feedingMaxHealthBoostHardBonus = 20
rottenFleshGivesResistance = true
foodCombatLockTicks = 100
foodCombatLockDistance = 8.0
persistentAfterEating = false
fedZombiesDropExtraLoot = false
extraLootHealthRatio = 1.0
fedZombiesBecomeLeaders = true
zombifyHorses = false
zombifyTamedHorses = false
rideZombieHorses = false
neverHuntZombieHorses = true
additionalHuntTargets = ""
excludedHuntTargets = ""
```

Hunting is motivation-based: a zombie hunts while injured by more than one heart or still below its feeding health cap. `alwaysHunting` removes the motivation check, and `berserkerHunting` additionally removes the cooldown and both daily caps. `huntCapPerZombiePerDay` and `huntCapPerLevelPerDay` use `0` for no cap.

Dropped-meat eating is the growth loop. Zombies pick up items in the `zombieapocalypseaddon:zombie_food` tag, heal `healthPerNutrition` half-hearts per nutrition point, and convert surplus into permanent bonus max health up to `feedingMaxHealthBoost` (plus `feedingMaxHealthBoostHardBonus` on Hard). Eating rotten flesh gives a short Resistance effect. Recent damage or a close current target suppresses food seeking for `foodCombatLockTicks` within `foodCombatLockDistance` blocks.

`persistentAfterEating` keeps fed zombies from despawning. `fedZombiesDropExtraLoot` grants one extra loot-table roll per `extraLootHealthRatio` times base health gained. `fedZombiesBecomeLeaders` promotes zombies that hit the feeding cap to leaders with reinforcement chance and door breaking.

`zombifyHorses` lets horses killed by zombies rise as zombie horses that keep their name, owner, saddle, and armor; conversion always happens on Hard and half the time on Normal. `zombifyTamedHorses` extends it to tamed horses. `rideZombieHorses` lets idle zombies ride zombie horses, and `neverHuntZombieHorses` protects those mounts from being hunted.

`additionalHuntTargets` and `excludedHuntTargets` take comma-separated entity IDs to force or block targets beyond the animal defaults. The `zombieapocalypseaddon:zombie_hunt_target` and `zombieapocalypseaddon:never_zombie_hunt_target` entity tags do the same for datapacks, including non-animal targets.

### Siege Nights

Each base-pressure feature has a `DuringEvents` setting. When it is true, the feature also runs during hordes and blood moons before its start day, and all the time from the start day on. For a horde every 10th day that lets zombies break and build only on those nights until day 50, with zombies getting stronger and more numerous after each one:

```toml
# [horde]
hordeIntervalDays = 10
hordeStartChance = 1.0
hordeStartsAtDusk = true
hordeDurationMinutes = 10
# [blockbreaking] and [blockplacing]
enableZombieBlockBreaking = true
zombieBlockBreakingStartDay = 50
zombieBlockBreakingDuringEvents = true
enableZombieBlockPlacing = true
zombieBlockPlacingStartDay = 50
zombieBlockPlacingDuringEvents = true
# [scaling]
scalingStepDays = 10
maxExtraZombiesPerWave = 4
```

Or run these in game, in this order:

```mcfunction
/za events on
/za events interval 10
/za events chance 1
/za events dusk on
/za events duration 10
/za scaling steps 10
/za scaling extrazombies 4
/za breaking on
/za breaking startday 50
/za breaking events on
/za placing on
/za placing startday 50
/za placing events on
```

`hordeDurationMinutes` counts minutes of play (1200 game ticks each), and 10 lasts from dusk to about dawn. Blood moons also count as event nights; set `enableBloodMoon = false` if only scheduled hordes should allow breaking and building.

### Zombie Gear And Modded Armor

Scaled zombies draw armor and weapons from four tiers in `[scaling]`. Tier 1 is the most common on early days, and later days shift the odds toward tiers 3 and 4. The defaults are the vanilla gear the mod has always used:

```toml
gearDropChance = 0.085
tier1Gear = "minecraft:leather_helmet, minecraft:leather_chestplate, minecraft:leather_leggings, minecraft:leather_boots, minecraft:wooden_sword"
tier2Gear = "minecraft:chainmail_helmet, minecraft:chainmail_chestplate, minecraft:chainmail_leggings, minecraft:chainmail_boots, minecraft:stone_sword"
tier3Gear = "minecraft:iron_helmet, minecraft:iron_chestplate, minecraft:iron_leggings, minecraft:iron_boots, minecraft:iron_sword"
tier4Gear = "minecraft:diamond_helmet, minecraft:diamond_chestplate, minecraft:diamond_leggings, minecraft:diamond_boots, minecraft:diamond_sword"
```

The easiest way to add modded gear is in game: hold the item and run `/za gear add <tier>`, then check it with `/za gear preview <tier>`. Editing the TOML works the same way:

- Each tier is a comma-separated list of item IDs from any mod.
- The slot is detected from the item. Helmets go on the head, boots on the feet, and swords, axes, or other items in the main hand.
- Shields and offhand items are skipped.
- Listing an item twice makes it twice as likely.
- IDs from mods that are not installed are skipped, so one list can be shared between modpacks.
- A blank tier, or a tier where nothing is installed, uses its vanilla gear.
- If a tier has no item for a slot, zombies that roll that tier leave the slot empty. To mix modded and vanilla gear, keep the vanilla entries and add to them.

`gearDropChance` is the chance each piece of addon-given gear drops when a player kills the zombie. `0.085` is the vanilla mob rate, `0.0` never drops, and `1.0` always drops. Dropped gear comes off worn, like other mob gear.

`maxArmorChance` and `maxWeaponChance` still decide how often zombies get gear at all. Zombies can also spawn with vanilla's own random armor; with `preserveExistingZombieEquipment = false`, the addon's gear replaces it when both use the same slot. That setting also affects modded zombies that spawn with their own gear.

### Reduce Lag

Change these first:

```toml
daySpawnInterval = 180
zombiesPerSpawn = 1
maxDayZombiesPerPlayer = 30
maxNightZombiesPerPlayer = 20
spawnAttemptsPerZombie = 5
eventSpawnInterval = 40
enableDebugLogging = false
```

See [[Big Server Performance|Setup-Big-Server]] for a complete low-lag setup.

### Fix An Invalid Spawn Distance

`minSpawnDistance` must fit inside the square created by `spawnRange`.
For example, range `30` reaches about `42` blocks at its farthest corners.
Setting the minimum above `42` pauses custom spawning because no valid point exists.

Run this to see a clear warning and the maximum valid minimum:

```mcfunction
/za spawn status
```

Either lower `minSpawnDistance` or raise `spawnRange`.

## What The Big Systems Mean

### Custom Spawning

The mod checks living survival players every interval. Dead, Creative, and Spectator players do not attract custom waves. If the chance roll passes, it tries to place zombie-class mobs nearby.

### Hordes

Hordes are timed events with stronger spawn pressure and bigger waves. They require custom waves to be enabled. The schedule, chance, duration, multiplier, wave amount, event interval, and title notifications can all be changed live under `/za events`. Scheduled hordes roll at dusk by default and last about the night (`hordeDurationMinutes = 10`); set `hordeStartsAtDusk = false` or run `/za events dusk off` to roll at dawn instead. Scheduled hordes also wait for `daylightSpawnStartDay`.

### Blood Moons

Blood moons happen at night and raise spawn pressure heavily. They require custom waves to be enabled. Chance, multiplier, wave amount, event interval, and notifications can be changed live under `/za bloodmoon`. If a horde and blood moon overlap, both multipliers apply and the larger configured event wave size is used. `bloodMoonStartDay` (`/za bloodmoon startday <day>`) keeps random blood moons away until that day; `/za bloodmoon start` still works on any day.

Turning custom waves off cancels active or queued horde and blood-moon pressure. The morning day counter and unrelated systems remain independent.

### Difficulty Scaling

Scaling makes zombies stronger as the world day increases. `/za scaling` can change the start day, full-strength day, speed, health, armor chance, and weapon chance without editing TOML. `/za gear` controls which armor and weapons they get, including modded items. Start and full-strength days support values up to `1000000`. If the full-strength day is not later than the start day, scaling becomes 100% immediately at the start day.

`scalingStepDays` makes strength rise in jumps instead of every day: with `10`, it rises on days 11, 21, 31, and so on. `maxExtraZombiesPerWave` adds zombies to every custom wave as strength rises, including horde and blood moon waves; `maxDayZombiesPerPlayer` (or `maxNightZombiesPerPlayer` at night, when set) still caps the total around each player.

#### Endless Scaling

By default strength stops at 100% on `maxScalingDay`. To keep it rising slowly forever:

```toml
# [scaling]
maxScalingDay = 100
endlessScalingPercentPerDay = 1.0
```

```mcfunction
/za scaling maxday 100
/za scaling endless 1
```

With these values strength is 100% on day 100, 150% on day 150, and 200% on day 200. Past 100%, the health and speed bonuses, the advanced attribute scale settings, and `maxExtraZombiesPerWave` keep growing (extra zombies stop at +100 per wave). Armor and weapon chances and gear tiers stay at their full-strength values. Speed grows too, so keep the rate low: `0.5` to `2` is a slow climb. `scalingStepDays` still applies, so with steps the endless part also rises in jumps. `0` (default) turns it off.

### Advanced Attributes

The attribute system lets you tune health, attack, speed, armor, follow range, and knockback resistance. New users should leave this alone until the basic spawn settings feel good.

## Other Useful Settings

### Zombie Sun Burning

`preventSunBurn` controls whether zombie-class mobs are protected from burning in daylight.

- `true` means zombies do not burn in sunlight.
- `false` means zombies burn like vanilla.

Sunlight protection is applied after vanilla's sun check so exposed tower riders do not briefly appear on fire. Fire from lava, campfires, projectiles, and players is still allowed.

### Extra Drops

`enableExtraDrops` turns bonus zombie drops on or off.

Useful drop chances include:

- `boneChance`
- `stringChance`
- `gunpowderChance`
- `enderPearlChance`
- `phantomMembraneChance`

Set a chance to `0.0` to disable that drop. The vanilla `doMobLoot` gamerule controls both normal mob drops and these bonus drops.

### Night Boost And Safe Biomes

Night boost only applies in dimensions with a real day/night cycle. Fixed-time dimensions such as the Nether and End do not receive a permanent boost. `nightSpawnMultiplier` sets its strength; change it live with `/za spawn nightmultiplier <1.0-10.0>`.

`mushroomSafeZone` is independent of `enableBiomeModifiers`. Turning off biome-based Husk and Drowned weighting does not accidentally enable custom waves in mushroom fields.

### Event Notifications

`enableEventNotifications` controls horde and blood moon screen alerts.

`enableDayCounterAnnouncements` controls the morning day counter title.

### Statistics

`enableStatistics` controls the kill totals shown by `/zstats`.

Milestone advancements keep their own progress so achievements can still work if `/zstats` totals are disabled.

Milestone advancements are awarded at:

- 250 zombie kills
- 1000 zombie kills
- 3000 zombie kills

## Performance Tips

The most expensive settings are:

- low `daySpawnInterval`
- high `zombiesPerSpawn`
- high `maxDayZombiesPerPlayer`
- high `spawnAttemptsPerZombie`
- low `zombieBlockBreakingInterval` when block breaking is enabled
- high `zombieBlockBreakingRange` when block breaking is enabled
- low `zombieToweringInterval` when towering is enabled
- high `zombieToweringCrowdRadius` when towering is enabled
- debug logging left on

For weak servers, keep spawn checks slower and caps lower.
