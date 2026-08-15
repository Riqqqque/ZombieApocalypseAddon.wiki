# Commands

Anyone can read dashboards, help, stats, feature status, and current setting values. Changing a value, applying a preset, controlling an event, clearing data, or running cleanup requires OP level 2.

Run `/za` first. It is the shortest way to understand the current setup.

## Tab Completion

Press Tab after `/za` to browse every system. Keep pressing Tab after each part of a command to see valid choices.

The command tree suggests:

- command paths and help topics
- `on` and `off` states
- the current value and common safe values for numbers
- online player names
- attribute keys and their current value
- every registered block ID for zombie block placing

Suggestions are permission-aware, so players without permission level 2 only see read-only choices. `true` and `false` remain accepted for old command blocks and scripts, but `on` and `off` are easier to read.

Run a setting without a value to check it. For example, `/za spawn chance` shows the current chance; `/za spawn chance 0.25` changes it.

## Main Dashboard and Presets

| Command | What it does |
|---|---|
| `/za` | Shows the short gameplay dashboard. |
| `/za status` | Shows the same dashboard. |
| `/zombieapocalypse` | Long alias for `/za`. |
| `/za preset` | Lists the three safe gameplay presets. |
| `/za preset casual` | Applies lower pressure, day-10 daylight grace, no baby zombies, and light-protected bases. |
| `/za preset standard` | Applies the recommended default balance. |
| `/za preset hardcore` | Applies faster waves, larger events, and quicker scaling. |
| `/za config` | Shows the config path and sections normal servers should use. |
| `/za help` | Shows quick help. |
| `/za help <topic>` | Shows focused help for one system. |
| `/za commands` | Lists every command family. |

## Everything Under `/za`

| Short route | Existing command |
|---|---|
| `/za spawn` | `/zdayspawn` |
| `/za events` | `/zhorde` |
| `/za bloodmoon` | `/zbloodmoon` |
| `/za day` | `/zday` |
| `/za scaling` | `/zscaling` |
| `/za stats` | `/zstats` |
| `/za breaking` | `/zblockbreak` |
| `/za placing` | `/zblockplace` |
| `/za towering` | `/ztower` |
| `/za attributes` | `/zattr` |
| `/za compatibility` | `/zcompat` |
| `/za burn` | `/zburn` |
| `/za kill` | `/zkill` |
| `/za cleanup` | `/zcleanup` |

Both forms run the same code. Existing server scripts and command blocks do not need to change.

Presets turn daytime custom waves on and change custom spawning, events, and basic difficulty scaling. They do not enable block breaking, block placing, or towering, and they do not overwrite advanced attribute values.

## Help Topics

| Command | Topic |
|---|---|
| `/za help` or `/zhelp` | Quick starting commands. |
| `/za help start` | Installation and first setup. |
| `/za help spawning` | Waves, intervals, light protection, and baby zombies. |
| `/za help events` | Hordes, blood moons, and morning titles. |
| `/za help difficulty` | Day counter and scaling. |
| `/za help bases` | Block breaking, placing, and towering. |
| `/za help admin` | Stats, cleanup, sunlight, and maintenance. |
| `/za help advanced` | Attributes and compatibility. |
| `/za help all` | Every command family. |

## Most Useful Commands

| Command | What it does | When to use it |
|---|---|---|
| `/za` | Shows the main dashboard. | First setup and quick checks. |
| `/za preset standard` | Applies the recommended balance. | Fast setup without editing TOML. |
| `/za help` | Shows short topic-based help. | When you forget where a setting belongs. |
| `/zcompat status` | Shows detected supported mods and compatibility safeguards. | First check for a mixed zombie modpack. |
| `/zdayspawn` | Shows important spawn settings and impossible-distance warnings. | First spawn troubleshooting step. |
| `/zscaling` | Shows day scaling status. | Check how strong zombies should be. |
| `/zhorde` | Shows event status. | Check hordes, blood moons, and multipliers. |
| `/zcleanup uninstall` | Clears leftovers and disables gameplay systems. | Before removing the mod temporarily. |
| `/zblockbreak status` | Shows zombie block-breaking rules. | Check whether zombies can damage bases. |
| `/zblockplace status` | Shows zombie block-placing rules. | Check whether zombies can build steps or bridges. |
| `/ztower status` | Shows zombie towering rules and its day gate. | Check whether a zombie crowd can climb over defenses. |

## General

| Command | What it does |
|---|---|
| `/zhelp` | Shows built-in command help. |
| `/zburn` | Shows whether zombies burn in daylight. |
| `/zburn <on/off>` | Controls daylight burning. `on` means vanilla-style burning; `off` gives sunlight immunity. |
| `/zkill` | Removes loaded zombie-class entities from loaded levels. |
| `/zcleanup` | Removes loaded zombie leftovers and resets apocalypse event state. |
| `/zcleanup uninstall` | Runs cleanup, disables the mod's gameplay systems, and saves those settings before removal. |

## Mod Compatibility

The defaults are the safest choice for most modpacks. Run `/zcompat status` before changing them.

| Command | What it does |
|---|---|
| `/zcompat` | Shows detected supported mods and active safeguards. |
| `/zcompat status` | Shows the same compatibility status. |
| `/zcompat modded <on/off>` | Toggles automatic recognition of modded `Zombie` subclasses. |
| `/zcompat difficulty <on/off>` | Toggles addon difficulty scaling for recognized modded zombies. |
| `/zcompat ai <on/off>` | Toggles addon block breaking, placing, and towering for recognized modded `Zombie` subclasses. |
| `/zcompat spawnrules <on/off>` | Lets external spawn-control mods approve or reject addon spawns. |
| `/zcompat externalai <on/off>` | Avoids duplicate addon AI where a supported mod owns zombie AI. |
| `/zcompat externaldifficulty <on/off>` | Avoids stacking addon difficulty with a supported difficulty mod. |
| `/zcompat doors <on/off>` | Respects each zombie's door-breaking permission. |
| `/zcompat equipment <on/off>` | Preserves weapons and armor already supplied by Minecraft or another mod. |

See [[Mod Compatibility|Compatibility]] for the supported-mod list, behavior details, and safe overrides.

## Day Control

| Command | What it does |
|---|---|
| `/zday` | Shows the current apocalypse day. |
| `/zday status` | Shows day and time-of-day. |
| `/zday set <day>` | Sets the apocalypse day counter. Event scheduling is reset if the day changed. |

Examples:

```mcfunction
/zday status
/zday set 10
```

## Events

| Command | What it does |
|---|---|
| `/zhorde start` | Starts a horde immediately. |
| `/zhorde stop` | Stops the active horde. |
| `/zhorde` | Shows horde, blood moon, and multiplier state. |
| `/zhorde status` | Shows horde, blood moon, and multiplier state. |
| `/zbloodmoon` | Starts a blood moon now if it is night, or queues one for tonight. |
| `/zbloodmoon start` | Explicit form of `/zbloodmoon`. |
| `/zbloodmoon status` | Shows event status. This route remains admin-only because `/zbloodmoon` is an event-control command. |

Hordes and blood moons strengthen the mod's custom waves. `/zhorde start` and `/zbloodmoon` will explain what to enable if custom waves are off. In night-only mode, scheduled dawn hordes pause and `/zhorde start` must be used at night; blood moons still work normally.

## Stats

| Command | What it does |
|---|---|
| `/zstats` | Shows your stats, or server summary from console. |
| `/zstats <player>` | Shows stats for a specific player. |
| `/zstats all` | Shows server totals. |
| `/zstats clear` | Admin-only. Clears tracked stats, cooldowns, and milestone advancement progress. |

## Spawn Settings

| Command | What it does |
|---|---|
| `/zdayspawn` | Shows the important custom-spawn settings. |
| `/zdayspawn status` | Shows the same short status. |
| `/zdayspawn status all` | Shows every spawn-related toggle and advanced profile state. |
| `/zdayspawn on` | Enables custom zombie waves. |
| `/zdayspawn off` | Stops custom zombie waves and cancels active or queued horde/blood-moon pressure. |
| `/zdayspawn enabled <on/off>` | Turns custom spawning on or off. Turning it off also cancels spawn-pressure events. |
| `/zdayspawn daytime <on/off>` | Controls daytime custom waves. `off` is permanent night-only mode; night waves and blood moons continue. |
| `/zdayspawn chance <0.0-1.0>` | Spawn-wave chance each interval. `0.0` means never, `1.0` means every check. |
| `/zdayspawn interval <ticks>` | Normal spawn check interval. `20` ticks = 1 second. |
| `/zdayspawn eventinterval <ticks>` | Spawn interval during hordes and blood moons. |
| `/zdayspawn amount <1-50>` | Mobs attempted per successful wave. |
| `/zdayspawn attempts <1-40>` | Position attempts per mob. Higher fills waves better but costs more CPU. |
| `/zdayspawn max <1-500>` | Nearby zombie-class cap per player. |
| `/zdayspawn range <16-128>` | Horizontal spawn range around players. |
| `/zdayspawn mindist <8-64>` | Minimum spawn distance from players. |
| `/zdayspawn daylightstart <day>` | Sets a temporary grace period before daytime custom spawning begins. It is saved but ignored in night-only mode. |
| `/zdayspawn maxlight <-1-15>` | Maximum block light for custom spawns. `-1` ignores block light. |
| `/zdayspawn sky <on/off>` | Requires open sky for Overworld custom spawns. `off` searches caves and covered spaces near the player. |
| `/zdayspawn babychance <0.0-1.0>` | Baby zombie chance. `0.0` disables new baby zombie-class spawns. |
| `/zdayspawn daycounter <on/off>` | Toggles morning day-counter titles. |
| `/zdayspawn horde <on/off>` | Toggles scheduled horde events. |
| `/zdayspawn hordechance <0.0-1.0>` | Scheduled horde chance. |
| `/zdayspawn bloodmoon <on/off>` | Toggles random blood moons. |
| `/zdayspawn scaling <on/off>` | Toggles day-based scaling. |
| `/zdayspawn attributes <on/off>` | Toggles advanced attribute modifiers. |
| `/zdayspawn attributescaling <on/off>` | Toggles whether attributes scale with world day difficulty. |
| `/zdayspawn variantprofiles <on/off>` | Toggles per-zombie-type attribute profiles. |
| `/zdayspawn contextprofiles <on/off>` | Toggles biome and dimension attribute multipliers. |
| `/zdayspawn nightboost <on/off>` | Toggles night spawn chance boost. |
| `/zdayspawn variants <on/off>` | Toggles zombie variants. |
| `/zdayspawn biomes <on/off>` | Toggles biome spawn modifiers. |
| `/zdayspawn nether <on/off>` | Allows custom spawning in the Nether. |
| `/zdayspawn end <on/off>` | Allows custom spawning in the End. |
| `/zdayspawn cooldown <on/off>` | Toggles death cooldown spawn relief. |
| `/zdayspawn effects <on/off>` | Toggles spawn particles and sounds. |
| `/zdayspawn debug <on/off>` | Toggles debug logging. Keep off unless troubleshooting. |

## Zombie Block Breaking

Block breaking is disabled by default. The safe defaults also protect containers, modded machines, light sources, tool-required blocks, and unbreakable blocks.

| Command | What it does |
|---|---|
| `/zblockbreak` | Shows all current block-breaking settings. |
| `/zblockbreak status` | Shows all current block-breaking settings. |
| `/zblockbreak on` | Enables block breaking while keeping its configured start day. |
| `/zblockbreak off` | Disables block breaking. |
| `/zblockbreak dayone` | Enables block breaking and sets its start day to `0`. |
| `/zblockbreak enabled <on/off>` | Turns zombie block breaking on or off. |
| `/zblockbreak startday <0-3650>` | Sets the first day zombies may break blocks. |
| `/zblockbreak interval <20-72000>` | Sets ticks between attempts for each zombie. `20` ticks = 1 second. |
| `/zblockbreak chance <0.0-1.0>` | Sets the chance that a scheduled attempt runs. |
| `/zblockbreak range <1-4>` | Sets how far ahead a zombie checks. `1` is safest. |
| `/zblockbreak hardness <0.0-50.0>` | Sets the maximum block hardness zombies can break. |
| `/zblockbreak drops <on/off>` | Controls whether broken blocks drop items. |
| `/zblockbreak target <on/off>` | Requires a living target before breaking. |
| `/zblockbreak obstacle <on/off>` | Requires a collision or blocked line of sight. |
| `/zblockbreak mobgriefing <on/off>` | Makes `mobGriefing` and loader protection events control breaking. |
| `/zblockbreak containers <on/off>` | Allows or protects containers and block entities. |
| `/zblockbreak toolblocks <on/off>` | Allows or protects blocks that require the correct tool. |
| `/zblockbreak lights <on/off>` | Allows or protects light-emitting blocks. |

Safer example for a world where zombies start damaging soft walls on day 20:

```mcfunction
/zblockbreak on
/zblockbreak startday 20
/zblockbreak range 1
/zblockbreak hardness 2.0
/zblockbreak drops off
```

## Zombie Block Placing

Block placing is disabled by default. When enabled, zombies can fill a one-block-deep gap or place a one-block step. They cannot place floating blocks, blocks with inventories, unsafe materials, blocks in unloaded chunks, or blocks on top of entities.

| Command | What it does |
|---|---|
| `/zblockplace` | Shows all current block-placing settings. |
| `/zblockplace status` | Shows all current block-placing settings. |
| `/zblockplace on` | Enables block placing while keeping its configured start day. |
| `/zblockplace off` | Disables block placing. |
| `/zblockplace dayone` | Enables block placing and sets its start day to `0`. |
| `/zblockplace enabled <on/off>` | Turns zombie block placing on or off. |
| `/zblockplace startday <0-3650>` | Sets the first day zombies may place blocks. |
| `/zblockplace interval <20-72000>` | Sets ticks between attempts for each zombie. `20` ticks = 1 second. |
| `/zblockplace chance <0.0-1.0>` | Sets the chance that a scheduled attempt runs. |
| `/zblockplace block <namespace:id>` | Chooses the safe solid block zombies place. |
| `/zblockplace limit <0-256>` | Sets the lifetime placement limit per zombie. `0` is unlimited. |
| `/zblockplace distance <4-128>` | Sets the farthest target distance that permits placement. |
| `/zblockplace target <on/off>` | Requires a valid living target before placing. |
| `/zblockplace obstacle <on/off>` | Requires a collision, covered/raised target, or gap. |
| `/zblockplace mobgriefing <on/off>` | Makes `mobGriefing` and loader protection events control placement. |
| `/zblockplace bridges <on/off>` | Allows or blocks filling one-block-deep gaps. |
| `/zblockplace steps <on/off>` | Allows or blocks one-block steps. |
| `/zblockplace fluids <on/off>` | Allows or protects replaceable fluid blocks. |
| `/zblockplace replaceable <on/off>` | Allows or protects plants, snow, and similar replaceable blocks. |
| `/zblockplace resetcounts` | Resets placement limits for loaded zombie-class mobs. |

Safer example where zombies begin building with cobblestone on day 20:

```mcfunction
/zblockplace on
/zblockplace startday 20
/zblockplace block minecraft:cobblestone
/zblockplace limit 6
/zblockplace mobgriefing on
```

Claim and protection mods can cancel the normal Forge/NeoForge block-place event. Keep `mobgriefing` enabled unless you deliberately want this feature to ignore the vanilla gamerule.

## Zombie Towering

Towering is disabled by default. When enabled, it starts on day 20 and lets crowded zombie-class mobs climb over each other toward an obstructed, covered, or raised target. It does not place or break blocks.

| Command | What it does |
|---|---|
| `/ztower` | Shows all current towering settings. |
| `/ztower status` | Shows all current towering settings and the active day gate. |
| `/ztower on` | Enables towering while keeping its configured start day. |
| `/ztower off` | Disables towering. |
| `/ztower dayone` | Enables towering and sets its start day to `0`. |
| `/ztower enabled <on/off>` | Turns zombie towering on or off. |
| `/ztower startday <0-3650>` | Sets the first day zombies may tower. |
| `/ztower interval <5-72000>` | Sets ticks between towering checks for each zombie. |
| `/ztower chance <0.0-1.0>` | Sets the chance that a scheduled check continues. |
| `/ztower distance <4-128>` | Sets the farthest target distance that permits towering. |
| `/ztower crowd <1-16>` | Sets how many other nearby zombies are required. |
| `/ztower radius <0.75-6.0>` | Sets the nearby-crowd search radius. |
| `/ztower vertical <0.1-1.0>` | Sets upward velocity. |
| `/ztower forward <0.0-0.6>` | Sets target-facing horizontal velocity. |
| `/ztower height <1-32>` | Sets the maximum height above the target. |
| `/ztower obstacle <on/off>` | Requires a collision, barrier, covered target, or raised target. |

Safer example where swarms begin towering on day 30:

```mcfunction
/ztower on
/ztower startday 30
/ztower crowd 2
/ztower obstacle on
```

The defaults require a valid survival target, two nearby zombie-class mobs, enough block clearance, and an obstacle or raised/covered target. Riding, passenger-carrying, swimming, lava-bound, and no-AI zombies cannot tower.

## Attribute Tuning

Advanced attributes are for fine balancing. If you are new, you can ignore this section at first.

| Command | What it does |
|---|---|
| `/zattr status` | Shows attribute system status. |
| `/zattr keys` | Shows key format help. |
| `/zattr keys all` | Shows every supported numeric and toggle key. |
| `/zattr get <key>` | Reads any numeric or on/off attribute setting. |
| `/zattr set <key> <value>` | Sets a numeric value. |
| `/zattr toggle <key> <on/off>` | Changes a supported on/off setting. |

Simple examples:

```mcfunction
/zattr get base.health.multiplier
/zattr set base.health.multiplier 1.15
/zattr set variant.husk.attack.multiplier 1.30
/zattr toggle attributes.contextProfiles off
```
