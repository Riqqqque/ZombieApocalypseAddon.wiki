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
- every registered item ID for zombie gear tiers, and the items already in a tier when removing

Suggestions are permission-aware, so players without permission level 2 only see read-only choices. `true` and `false` remain accepted for old command blocks and scripts, but `on` and `off` are easier to read.

Run a setting without a value to check it. For example, `/za spawn chance` shows the current chance; `/za spawn chance 0.25` changes it.

## Main Dashboard and Presets

| Command | What it does |
|---|---|
| `/za` | Shows the short gameplay dashboard. |
| `/za status` | Shows the same dashboard. |
| `/zombieapocalypse` | Long alias for `/za`. |
| `/za preset` | Lists the three safe gameplay presets. |
| `/za preset casual` | Applies lower pressure, a 10-day daylight grace, no baby zombies, light-protected bases, and no random blood moons before day 7. |
| `/za preset standard` | Applies the recommended balance. A fresh install already uses it. |
| `/za preset hardcore` | Applies faster waves, larger events, and quicker scaling. |
| `/za config` | Shows the config path, the sections normal servers should use, and how to edit safely. |
| `/za config reset <section>` | Puts every setting in one section (for example `blockbreaking` or `dayspawning`) back to its default and lists what changed. |
| `/za config reset all` | Puts the whole config back to its defaults. |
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
| `/za gear` | `/zgear` |
| `/za stats` | `/zstats` |
| `/za breaking` | `/zblockbreak` |
| `/za placing` | `/zblockplace` |
| `/za towering` | `/ztower` |
| `/za hunt` | `/zhunt` |
| `/za attributes` | `/zattr` |
| `/za compatibility` | `/zcompat` |
| `/za burn` | `/zburn` |
| `/za kill` | `/zkill` |
| `/za cleanup` | `/zcleanup` |

Both forms run the same code. Existing server scripts and command blocks do not need to change. One difference: `/za bloodmoon` with no arguments shows event status like the other topics, while bare `/zbloodmoon` still starts a blood moon for admins so old command blocks keep working.

Presets turn daytime custom waves on and change custom spawning (including the night cap, which goes back to the day cap), events (including the blood moon start day), and basic difficulty scaling. They do not enable block breaking, block placing, towering, or animal hunting, and they do not overwrite advanced attribute values. The [[Setup Guides|Setup-Guides]] list exactly what a preset replaces.

## Quick Feature Switches

These main `on` commands turn a feature on and keep every other setting as you set it:

```mcfunction
/za spawn on
/za events on
/za bloodmoon on
/za scaling on
/za attributes on
/za breaking on
/za placing on
/za towering on
/za compatibility on
```

What `on` changes besides the switch:

- A switch the feature depends on. Hordes and blood moons turn custom waves back on, and an attribute option turns the attribute system on.
- A value that would leave the feature doing nothing: a 0% chance, a night multiplier of 1.0, a minimum spawn distance larger than the spawn range allows, a placing block that is missing or unsafe, or a group of bonuses that are all 0.

Every extra change is listed in the command's reply. Features with a start day (breaking, placing, towering, hunting, and scaling, plus random blood moons) wait for it, and the reply says when they start. `dayone` turns breaking, placing, or towering on and sets its start day to 0. Before 2.7.0 / 1.10.0, `on` loaded a fixed preset over the whole section; it no longer does.

Use the matching `off` command to disable a feature. `enabled on`, `true`, and `false` inputs are still accepted for older scripts, but Tab completion shows the simpler `on` and `off` choices.

## Help Topics

| Command | Topic |
|---|---|
| `/za help` or `/zhelp` | Quick starting commands. |
| `/za help start` | Installation and first setup. |
| `/za help spawning` | Waves, intervals, light protection, and baby zombies. |
| `/za help events` | Hordes, blood moons, and morning titles. |
| `/za help difficulty` | Day counter and scaling. |
| `/za help gear` | Zombie armor and weapon tiers, modded items, and drop chance. |
| `/za help bases` | Block breaking, placing, and towering. |
| `/za help hunt` | Animal hunting, eating, growth, and horses. |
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
| `/zburn status` | Same as `/zburn`. |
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
| `/zcompat on` | Turns automatic modded-zombie recognition back on. `/za config reset compatibility` restores every safeguard. |
| `/zcompat off` | Disables automatic modded-zombie recognition. |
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
| `/zday` | Shows the current apocalypse day and the time as a clock with its phase, for example `19:30 (night)`. |
| `/zday status` | Same as `/zday`. |
| `/zday set <day>` | Sets the apocalypse day counter without changing the time of day. Event scheduling is reset if the day changed. |

Examples:

```mcfunction
/zday status
/zday set 10
```

Use `/za day set <day>` to change the apocalypse day without moving the clock. To skip half a day, use `/time of minecraft:overworld add 12000` on 26.1.2 or `/time add 12000` on 1.21.1 and 1.20.1. Setting the clock directly can reset the day counter.

## Difficulty Scaling

| Command | What it does |
|---|---|
| `/zscaling` or `/zscaling status` | Shows the current world day, scaling factor, and related systems. |
| `/zscaling on` | Turns day-based scaling on with your current start day, full-strength day, and bonuses. |
| `/zscaling off` | Disables day-based difficulty progression. |
| `/zscaling enabled <on/off>` | Same as `/zscaling on` and `/zscaling off`. |
| `/zscaling startday <0-1000000>` | Sets the first day where scaling begins to rise. |
| `/zscaling maxday <1-1000000>` | Sets the day where scaling reaches full strength. If it is not later than `startday`, scaling reaches full strength immediately at the start day. |
| `/zscaling steps <0-1000000>` | `0` (default) raises strength a little every day. Any other value raises it only once every that many days, on the morning after each step: `10` raises it on days 11, 21, 31, and so on. Match it to the horde interval so each jump follows a horde. |
| `/zscaling extrazombies <0-50>` | Adds up to this many zombies to every custom wave at full strength, including horde and blood moon waves. It grows with the scaling strength. Default `0`. |
| `/zscaling endless` | Shows the endless scaling rate. |
| `/zscaling endless <0.0-100.0>` | Endless scaling: after `maxday`, strength keeps rising by this percent every day, forever. `1` gives 150% fifty days after `maxday` and 200% after a hundred. Health, speed, attribute scaling, and `extrazombies` keep growing (extra zombies up to +100); armor and weapon chances stay at their full-strength values. `0` (default) stops at 100%. |
| `/zscaling speed <0.0-1.0>` | Sets the full-strength legacy movement-speed bonus. `0.2` means 20%. |
| `/zscaling health <0-40>` | Sets the full-strength legacy health bonus in health points. Two points equal one heart. |
| `/zscaling armorchance <0.0-1.0>` | Sets the full-strength armor chance. |
| `/zscaling weaponchance <0.0-1.0>` | Sets the full-strength weapon chance. |

## Zombie Gear

Scaled zombies draw armor and weapons from four tiers. Tier 1 is the most common on early days, and later days shift the odds toward tiers 3 and 4. By default the tiers hold vanilla leather, chainmail, iron, and diamond gear. Items from any mod can be added.

| Command | What it does |
|---|---|
| `/zgear` or `/zgear status` | Shows each tier, today's armor and weapon chances, today's tier odds, and the drop chance. |
| `/zgear list` | Shows the same overview. |
| `/zgear list <1-4>` | Shows every item in a tier by slot, how often duplicates are listed, and any skipped entries. |
| `/zgear add <1-4>` | Adds the item in your main hand. Only the item type is saved, not enchantments or other item data. |
| `/zgear add <1-4> <item>` | Adds an item by ID. Tab completion lists every registered item. Adding an item again makes it more likely. |
| `/zgear remove <1-4> <item>` | Removes every copy of an item from a tier. |
| `/zgear clear <1-4>` | Empties a tier. It uses its vanilla gear until you add items. |
| `/zgear reset <1-4>` | Restores a tier's vanilla items. |
| `/zgear reset all` | Restores every tier's vanilla items. |
| `/zgear dropchance <0.0-1.0>` | Sets the chance each gear piece drops when a player kills the zombie. Default `0.085`, the vanilla rate. |
| `/zgear preview <1-4>` | Spawns a normal hostile zombie wearing one item per slot from a tier. Not available on Peaceful. |

Slots are detected from each item: helmets go on the head, boots on the feet, and swords, axes, or other items in the main hand. Shields and offhand items are rejected. A tier with no item for a slot leaves that slot empty. IDs from mods that are not installed are skipped, and a tier with nothing usable falls back to its vanilla gear.

Example that adds modded armor to the late tiers:

```mcfunction
/zgear list 3
/zgear add 3 example:knight_helmet
/zgear add 4
/zgear preview 4
```

## Events

| Command | What it does |
|---|---|
| `/zhorde on` | Turns scheduled hordes on with your current horde settings. Also turns custom waves on if they were off. |
| `/zhorde off` | Disables scheduled hordes and stops an active horde. |
| `/zhorde start` | Starts a horde immediately. |
| `/zhorde stop` | Stops the active horde. |
| `/zhorde` | Shows horde, blood moon, and multiplier state. |
| `/zhorde status` | Shows horde, blood moon, and multiplier state. |
| `/zhorde enabled <on/off>` | Compatibility form of the scheduled-horde switch. |
| `/zhorde interval <1-1000000>` | Sets the number of days between scheduled horde rolls. |
| `/zhorde chance <0.0-1.0>` | Sets the chance a scheduled horde day starts a horde. |
| `/zhorde dusk <on/off>` | `on` (default): scheduled hordes roll at dusk and arrive with nightfall; they also run in night-only mode. `off`: they roll at dawn instead. |
| `/zhorde duration <1-10080>` | Sets horde length in minutes of play (1200 game ticks each). `10` lasts from dusk to about dawn. |
| `/zhorde multiplier <1.0-20.0>` | Multiplies horde spawn-wave chance. |
| `/zhorde amount <1-100>` | Sets zombies attempted per horde wave. |
| `/zhorde spawninterval <1-200>` | Sets event spawn-check timing in ticks. Shared with blood moons. |
| `/zhorde notifications <on/off>` | Toggles horde and blood-moon title alerts. |
| `/zbloodmoon` | Legacy form kept for old scripts: admins start a blood moon now if it is night, or queue one for tonight. `/za bloodmoon` with no arguments shows status instead. |
| `/zbloodmoon on` | Turns random blood moons on with your current settings. Also turns custom waves on if they were off. |
| `/zbloodmoon off` | Disables random blood moons and clears any active or queued blood moon. |
| `/zbloodmoon start` | Starts a blood moon now if it is night, or queues one for tonight. |
| `/zbloodmoon status` | Shows event status, the same as `/za bloodmoon` and `/za events`. Available to all players. |
| `/zbloodmoon enabled <on/off>` | Compatibility form of the random blood-moon switch. |
| `/zbloodmoon chance <0.0-1.0>` | Sets the chance each night becomes a blood moon. |
| `/zbloodmoon startday` | Shows the first day random blood moons can happen. |
| `/zbloodmoon startday <day>` | Sets the first day random blood moons can happen. `0` (default) allows them from the first night. `/zbloodmoon start` still works on any day. |
| `/zbloodmoon multiplier <1.0-50.0>` | Multiplies blood-moon spawn-wave chance. |
| `/zbloodmoon amount <1-100>` | Sets zombies attempted per blood-moon wave. |
| `/zbloodmoon spawninterval <1-200>` | Sets event spawn-check timing in ticks. Shared with hordes. |
| `/zbloodmoon notifications <on/off>` | Toggles horde and blood-moon title alerts. |

Hordes and blood moons strengthen the mod's custom waves. `/zhorde start` and `/zbloodmoon` will explain what to enable if custom waves are off. In night-only mode, dusk hordes (the default) and blood moons still work, and `/zhorde start` must be used at night. Dawn hordes (`/zhorde dusk off`) pause in night-only mode.

## Stats

| Command | What it does |
|---|---|
| `/zstats` | Shows your stats, or server summary from console. |
| `/zstats status` | Same as `/zstats`. |
| `/zstats on` | Enables kill-stat tracking. Milestone advancements are independent. |
| `/zstats off` | Pauses kill-stat tracking without deleting saved totals or milestone progress. |
| `/zstats <player>` | Shows stats for a specific player. |
| `/zstats all` | Shows server totals. |
| `/zstats clear` | Admin-only. Clears tracked stats, cooldowns, and milestone advancement progress. |

## Spawn Settings

| Command | What it does |
|---|---|
| `/zdayspawn` | Shows the important custom-spawn settings. |
| `/zdayspawn status` | Shows the same short status. |
| `/zdayspawn status all` | Shows every spawn-related toggle and advanced profile state. |
| `/zdayspawn on` | Turns custom day/night waves on with your current settings, fixing only a 0% chance or an impossible minimum distance. |
| `/zdayspawn off` | Stops custom zombie waves and cancels active or queued horde/blood-moon pressure. |
| `/zdayspawn enabled <on/off>` | Compatibility alias for `/zdayspawn on` and `off`. |
| `/zdayspawn daytime <on/off>` | Controls daytime custom waves. `on` allows them again (they still wait for `daylightstart`); `off` is permanent night-only mode. |
| `/zdayspawn chance <0.0-1.0>` | Spawn-wave chance each interval. `0.0` means never, `1.0` means every check. |
| `/zdayspawn interval <1-72000>` | Normal spawn check interval. `20` ticks = 1 second. |
| `/zdayspawn eventinterval <1-200>` | Spawn interval during hordes and blood moons. Same setting as `/zhorde spawninterval`. |
| `/zdayspawn amount <1-50>` | Mobs attempted per successful wave. |
| `/zdayspawn attempts <1-40>` | Position attempts per mob. Higher fills waves better but costs more CPU. |
| `/zdayspawn max <1-500>` | Nearby zombie-class cap per player. |
| `/zdayspawn nightmax` | Shows the nearby cap used at night. |
| `/zdayspawn nightmax <0-500>` | Nearby zombie-class cap per player at night, including hordes at night and blood moons unless `bloodmoonmax` is set. It can be lower or higher than `max`. `0` (default) uses the normal cap. Only custom waves stop at the cap; vanilla spawning is not affected. |
| `/zdayspawn bloodmoonmax` | Shows the nearby cap used during blood moons. |
| `/zdayspawn bloodmoonmax <0-500>` | Nearby zombie-class cap per player while a blood moon is active. It can be lower or higher than the other caps. `0` (default) uses the night cap, or `max` when no night cap is set. |
| `/zdayspawn range <16-128>` | Horizontal spawn range around players. |
| `/zdayspawn mindist <8-64>` | Minimum spawn distance from players. |
| `/zdayspawn daylightstart <0-1000000>` | Sets a grace period: no daytime custom waves and no scheduled hordes until this day. Night waves and blood moons still happen. In night-only mode it still delays scheduled hordes. |
| `/zdayspawn maxlight <-1-15>` | Maximum block light for custom spawns. `0` (default) protects lit areas; `-1` ignores block light. |
| `/zdayspawn sky <on/off>` | Requires open sky for Overworld custom spawns. `off` searches caves and covered spaces near the player. |
| `/zdayspawn babychance <0.0-1.0>` | Baby zombie chance. `0.0` disables new baby zombie-class spawns. |
| `/zdayspawn daycounter <on/off>` | Toggles morning day-counter titles. |
| `/zdayspawn horde <on/off>` | Same as `/zhorde on` and `/zhorde off`. |
| `/zdayspawn hordechance <0.0-1.0>` | Scheduled horde chance. Same setting as `/zhorde chance`. |
| `/zdayspawn bloodmoon <on/off>` | Same as `/zbloodmoon on` and `/zbloodmoon off`. |
| `/zdayspawn scaling <on/off>` | Same as `/zscaling on` and `/zscaling off`. |
| `/zdayspawn attributes <on/off>` | Same as `/zattr on` and `/zattr off`. |
| `/zdayspawn attributescaling <on/off>` | Toggles whether attributes scale with world day difficulty. |
| `/zdayspawn variantprofiles <on/off>` | Toggles per-zombie-type attribute profiles. |
| `/zdayspawn contextprofiles <on/off>` | Toggles biome and dimension attribute multipliers. |
| `/zdayspawn nightboost <on/off>` | Toggles night spawn chance boost. |
| `/zdayspawn nightmultiplier <1.0-10.0>` | Sets the night spawn chance multiplier. `1.5` (default) means 50% more chance at night. Only used while `nightboost` is on. |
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
| `/zblockbreak on` | Turns block breaking on with your current settings. It starts on `startday`. |
| `/zblockbreak off` | Disables block breaking. |
| `/zblockbreak dayone` | Turns block breaking on and starts it today (sets the start day to 0). |
| `/zblockbreak enabled <on/off>` | Compatibility alias for the main feature switch. |
| `/zblockbreak startday <0-1000000>` | Sets the first day zombies may break blocks. |
| `/zblockbreak events <on/off>` | Also lets zombies break blocks during hordes and blood moons before the start day. From the start day on it works all the time. Default `off`. |
| `/zblockbreak blocks` | Shows the saved block filter. |
| `/zblockbreak blocks list` | Same as `/za breaking blocks list`. An empty list allows all otherwise eligible blocks. |
| `/zblockbreak blocks add <block>` | Adds an exact registered block ID such as `minecraft:glass`. Existing protections still apply. |
| `/zblockbreak blocks remove <block>` | Removes an ID. Removing the final ID lifts the filter. |
| `/zblockbreak blocks clear` | Clears the filter. To stop all breaking, use `/za breaking off`. |
| `/zblockbreak profiles` | Lists break times by exact entity ID. |
| `/zblockbreak profiles list` | Same as `/za breaking profiles list`. |
| `/zblockbreak profiles set <entity> <ticks>` | Sets a duration of 0 to 72000 ticks. For example, `/za breaking profiles set minecraft:husk 40` gives husks two seconds at 20 ticks per second. |
| `/zblockbreak profiles remove <entity>` | Restores the global duration for one type. |
| `/zblockbreak profiles clear` | Restores the global duration for all types. |
| `/zblockbreak duration` | Shows the global duration for types without a profile. |
| `/zblockbreak duration <0-72000>` | Sets ticks of continuous work on one block. Default `0` means instant. At 20 ticks per second, `60` takes three seconds. |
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
| `/zblockplace on` | Turns block placing on with your current settings. It starts on `startday`. |
| `/zblockplace off` | Disables block placing. |
| `/zblockplace dayone` | Turns block placing on and starts it today (sets the start day to 0). |
| `/zblockplace enabled <on/off>` | Compatibility alias for the main feature switch. |
| `/zblockplace startday <0-1000000>` | Sets the first day zombies may place blocks. |
| `/zblockplace events <on/off>` | Also lets zombies place blocks during hordes and blood moons before the start day. From the start day on it works all the time. Default `off`. |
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

Towering is disabled by default. `/ztower on` turns on smart towering with your current settings, which lets crowded zombie-class mobs form moving passenger stacks when a raised target or genuinely blocked route makes climbing useful. Ordinary flat-ground combat and normal player jumps do not trigger towers. The stack follows the target's block height and returns to normal gradually using safe floor positions when the target stays reachable. It does not place or break blocks.

| Command | What it does |
|---|---|
| `/ztower` | Shows all current towering settings. |
| `/ztower status` | Shows all current towering settings and the active day gate. |
| `/ztower on` | Turns smart zombie stacks on with your current settings. It starts on `startday`. The default target is the player's block Y level plus one. |
| `/ztower off` | Disables towering and dismounts the addon's loaded stack riders. |
| `/ztower dayone` | Turns towering on and starts it today (sets the start day to 0). |
| `/ztower unlimited` | Enables unrestricted count and height, and disables smart collapse and jump attacks. Use carefully. |
| `/ztower pose` | Shows whether tower zombies sit or stand. |
| `/ztower pose sit` | Default. Each zombie rides the one below and is drawn sitting; towers move smoothly. |
| `/ztower pose stand` | Tower zombies stand on each other's heads instead. Still towers look solid; moving ones can look slightly wobbly, because the game sends mob positions a few times a second. Switching takes existing towers apart and they re-form in the new pose. Works without the mod on players' computers. |
| `/ztower enabled <on/off>` | Compatibility alias for the main feature switch. |
| `/ztower startday <0-1000000>` | Sets the first day zombies may tower. |
| `/ztower events <on/off>` | Also lets zombies tower during hordes and blood moons before the start day. From the start day on it works all the time. Default `off`. |
| `/ztower interval <1-72000>` | Sets ticks between towering checks for each zombie. `1` is every tick and is expensive in large hordes. |
| `/ztower chance <0.0-1.0>` | Sets the chance that a scheduled check continues. |
| `/ztower distance <4-128>` | Sets the farthest target distance that permits towering. |
| `/ztower crowd <1-16>` | Sets how many other nearby zombies are required. |
| `/ztower radius <0.75-6.0>` | Sets the nearby-crowd search radius. |
| `/ztower stacksize <0-1000000>` | Sets the zombie-count cap. `0` is unlimited and `1` prevents a stack. Dynamic height still applies. |
| `/ztower maxperplayer <0-1000000>` | Sets separate loaded towers allowed to target one player. `0` means unlimited. |
| `/ztower dynamic <on/off>` | Uses the target's block Y level as the normal height limit. |
| `/ztower offset <0-128>` | Adds block levels above the target while dynamic height is on. Default is `1`. |
| `/ztower smartdismount <on/off>` | Moves one top rider at a time to collision-free nearby ground after the target stays reachable. |
| `/ztower jumping <on/off>` | Controls optional top-zombie jump attacks. Off by default, and `unlimited` leaves it off. |
| `/ztower pace <1-1200>` | Sets ticks between growth, safe dismounts, and jump attacks for one tower. Default is `10`. |
| `/ztower jumpcooldown <1-1200>` | Compatibility alias for `/ztower pace`. |
| `/ztower dismount <1.0-8.0>` | Sets how close the top zombie must be before jumping off toward the target. |
| `/ztower vertical <0.1-1.0>` | Sets upward velocity when the top zombie dismounts. |
| `/ztower forward <0.0-0.6>` | Sets target-facing velocity when the top zombie dismounts. |
| `/ztower height <0-1000000>` | Sets the fallback height above the target when dynamic mode is off. `0` is unlimited. |
| `/ztower obstacle <on/off>` | When on, requires a meaningfully raised target or a blocked normal route. Turn it off only to allow flat-ground towers. |

Safer example where swarms begin towering on day 30:

```mcfunction
/ztower on
/ztower startday 30
/ztower crowd 2
/ztower obstacle on
```

The defaults require a valid survival target, two nearby zombie-class mobs, safe rider clearance, and either meaningful elevation or a route zombies cannot navigate normally. The count cap is unlimited, but dynamic height stops the top at the target's block Y level plus one. At most three separate towers target each player. New zombies prefer the deepest compatible tower, and the full chain remembers the bottom zombie's target through brief AI target loss. When climbing is no longer useful, one rider moves to nearby safe ground at each configured pace interval. Unsafe floor and ceiling positions are rejected. Disabling the feature safely releases all loaded stack riders owned by this addon.

`stacksize` is only a count limit. Dynamic height, nearby zombie supply, block clearance, target state, and per-player limits can stop a tower earlier. `/ztower stacksize 0` keeps dynamic height; `/ztower unlimited` also removes the height cap and automatic collapse. Lowering a finite stack or per-player limit trims extra loaded riders immediately.

## Animal Hunting

Animal hunting is disabled by default. `/zhunt on` lets zombie-class mobs hunt animals, eat dropped meat, and grow permanent bonus health. Every sub-setting can be read without a value and changed with permission level 2.

| Command | What it does |
|---|---|
| `/zhunt` | Shows the current hunting settings. |
| `/zhunt status` | Shows the same hunting settings plus the day gate. |
| `/zhunt on` | Turns animal hunting, eating, and growth on with your current settings. It waits for `startday`, and the reply says when it starts. Horse zombification and riding are separate switches (`zombifyhorses`, `ridehorses`). |
| `/zhunt off` | Disables the feature; bonuses already gained stay on existing zombies. |
| `/zhunt enabled <on/off>` | Same as `/zhunt on` and `/zhunt off`. |
| `/zhunt babies <on/off>` | Lets zombies also hunt baby animals. Off by default. |
| `/zhunt always <on/off>` | Hunts even when a zombie is fully fed and grown. Cooldowns and caps still apply. |
| `/zhunt berserker <on/off>` | Removes motivation checks, cooldowns, and daily caps entirely. Use carefully. |
| `/zhunt startday <0-1000000>` | Sets the first apocalypse day hunting is allowed. `0` means from world start. |
| `/zhunt cooldown <0-72000>` | Sets ticks between successful hunts per zombie. Default `1200` is one minute. |
| `/zhunt daycap <0-100000>` | Sets successful hunts per zombie per day. `0` removes the cap. Default `10`. |
| `/zhunt totalcap <0-100000>` | Sets total hunts per dimension per day. `0` removes the cap. Default `20`. |
| `/zhunt followrange <0.0-64.0>` | Multiplies the zombie's normal follow distance for hunting. Default `1.0`. |
| `/zhunt eat <on/off>` | Lets zombies seek dropped meat and heal or bulk up. On when the feature is on. |
| `/zhunt eatcooldown <0-72000>` | Sets ticks between eaten items per zombie. Default `40`. |
| `/zhunt recovery <0-40>` | Sets half-hearts restored per nutrition point. Default `1`. |
| `/zhunt boostcap <0-1024>` | Sets the feeding max-health cap in half-hearts. Default `20`. |
| `/zhunt hardbonus <0-1024>` | Sets the extra feeding cap on Hard difficulty. Default `20`. |
| `/zhunt fleshresist <on/off>` | Gives a short Resistance effect after eating rotten flesh. |
| `/zhunt lockticks <0-24000>` | Sets how long recent damage suppresses food seeking. Default `100`. |
| `/zhunt lockdist <0.0-64.0>` | Sets how close a current target must be to suppress food seeking. Default `8.0`. |
| `/zhunt persistent <on/off>` | Makes zombies that ate persist instead of despawning. |
| `/zhunt loot <on/off>` | Lets fed zombies drop extra loot scaled by gained health. |
| `/zhunt lootratio <0.1-64.0>` | Sets gained-health per extra loot roll. Default `1.0`x base health. |
| `/zhunt leaders <on/off>` | Lets zombies that hit the feeding cap become reinforcement leaders that break doors. |
| `/zhunt zombifyhorses <on/off>` | Lets horses killed by zombies rise as zombie horses. Always on Hard, 50% on Normal. |
| `/zhunt zombifytamed <on/off>` | Also zombifies tamed horses. Off by default so ridden horses stay safe. |
| `/zhunt ridehorses <on/off>` | Lets idle zombies seek and ride nearby zombie horses. |
| `/zhunt sparehorses <on/off>` | Keeps zombie horses off the hunt list. On by default so mounts survive. |

Food items come from the `zombieapocalypseaddon:zombie_food` item tag, which datapacks can extend. Hunt targets default to animals and can be forced or blocked per entity type with the `zombie_hunt_target` and `never_zombie_hunt_target` entity tags or the `additionalHuntTargets` and `excludedHuntTargets` config lists.

## Attribute Tuning

Advanced attributes are for fine balancing. If you are new, you can ignore this section at first.

| Command | What it does |
|---|---|
| `/zattr on` | Turns the advanced attribute system on with your current values. |
| `/zattr off` | Disables the advanced attribute pipeline. |
| `/zattr status` | Shows attribute system status. |
| `/zattr keys` | Shows key format help. |
| `/zattr keys all` | Shows every supported numeric and toggle key. |
| `/zattr get <key>` | Reads any numeric or on/off attribute setting. Numeric output includes the exact allowed range. |
| `/zattr set <key> <value>` | Sets a numeric value. |
| `/zattr toggle <key> <on/off>` | Changes a supported on/off setting. Turning one on also turns the attribute system on if it was off. |

Simple examples:

```mcfunction
/zattr get base.health.multiplier
/zattr set base.health.multiplier 1.15
/zattr set variant.husk.attack.multiplier 1.30
/zattr toggle attributes.contextProfiles off
```
