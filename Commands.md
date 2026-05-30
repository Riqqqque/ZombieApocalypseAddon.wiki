# Commands

All commands require OP level 2.

## General

| Command | What it does |
|---|---|
| `/zhelp` | Shows built-in command help. |
| `/zburn <true|false>` | Controls whether zombies burn in daylight. |
| `/zkill` | Removes loaded zombie-class entities. |
| `/zcleanup` | Removes loaded zombie leftovers and resets apocalypse event state. |
| `/zcleanup uninstall` | Cleanup plus disables custom spawning, hordes, blood moons, scaling, and attributes for the current server session. |

## Day Control

| Command | What it does |
|---|---|
| `/zday` | Shows the current apocalypse day. |
| `/zday status` | Shows day and time-of-day. |
| `/zday set <day>` | Sets the apocalypse day counter and resets event scheduling state if the day changed. |

## Events

| Command | What it does |
|---|---|
| `/zhorde start` | Starts a horde immediately. |
| `/zhorde stop` | Stops the active horde. |
| `/zhorde status` | Shows horde, blood moon, and multiplier state. |
| `/zbloodmoon` | Starts a blood moon now if it is night, or queues one for tonight. |

## Stats

| Command | What it does |
|---|---|
| `/zstats` | Shows your stats, or server summary from console. |
| `/zstats <player>` | Shows stats for a player. |
| `/zstats all` | Shows server totals. |
| `/zstats clear` | Clears tracked stats, cooldowns, and milestone advancement progress. |

## Spawn Settings

| Command | What it does |
|---|---|
| `/zdayspawn status` | Shows current spawn settings. |
| `/zdayspawn enabled <true|false>` | Toggles custom spawning. |
| `/zdayspawn chance <0.0-1.0>` | Sets spawn-wave chance. |
| `/zdayspawn babychance <0.0-1.0>` | Sets baby zombie chance. `0.0` disables new baby zombie-class spawns. |
| `/zdayspawn interval <ticks>` | Sets normal spawn interval. |
| `/zdayspawn eventinterval <ticks>` | Sets horde and blood moon spawn interval. |
| `/zdayspawn amount <1-50>` | Sets mobs attempted per wave. |
| `/zdayspawn attempts <1-40>` | Sets spawn-position attempts per mob. |
| `/zdayspawn max <1-500>` | Sets nearby zombie cap per player. |
| `/zdayspawn range <16-128>` | Sets spawn range around players. |
| `/zdayspawn mindist <8-64>` | Sets minimum spawn distance from players. |
| `/zdayspawn daylightstart <day>` | Delays daytime custom spawning until a chosen day. |
| `/zdayspawn maxlight <-1-15>` | Sets maximum block light for custom spawns. `-1` ignores block light. |
| `/zdayspawn sky <true|false>` | Requires open sky for overworld custom spawns. |
| `/zdayspawn daycounter <true|false>` | Toggles morning day-counter titles. |
| `/zdayspawn scaling <true|false>` | Toggles day-based scaling. |
| `/zdayspawn attributes <true|false>` | Toggles advanced attribute modifiers. |

## Attribute Tuning

| Command | What it does |
|---|---|
| `/zattr status` | Shows attribute system status. |
| `/zattr keys` | Shows key format help. |
| `/zattr keys all` | Shows all supported numeric and toggle keys. |
| `/zattr get <key>` | Reads a numeric value. |
| `/zattr set <key> <value>` | Sets a numeric value. |
| `/zattr toggle <key> <true|false>` | Changes a supported boolean toggle. |

