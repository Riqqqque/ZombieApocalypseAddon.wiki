# Zombie Apocalypse Addon Wiki

Zombie Apocalypse Addon turns Minecraft into a configurable zombie survival world. It can add daytime zombie pressure, hordes, blood moons, long-term difficulty growth, optional base attacks, and support for modded zombies.

A fresh install already uses the recommended Standard setup, so you never have to touch the advanced settings.

New here? Read [what a fresh install does](#what-a-fresh-install-does), then the [[FAQ]]. Every setting is listed in the [[Config Reference|Config-Reference]].

[Download on Modrinth](https://modrinth.com/mod/apocolypseaddon/versions) | [Download on CurseForge](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files) | [Report a problem](https://github.com/Riqqqque/ZombieApocalypseAddon/issues/new/choose)

## Current builds

| Loader | Minecraft | Mod version | File name |
|---|---:|---:|---|
| NeoForge | 1.21.1 | 2.14.0 | `zombieapocalypseaddon-2.14.0.jar` |
| NeoForge | 1.20.1 | 1.17.0 | `zombieapocalypseaddon-neoforge-1.20.1-1.17.0.jar` |
| Forge | 1.20.1 | 1.17.0 | `zombieapocalypseaddon-forge-1.20.1-1.17.0.jar` |

Install only the file matching your game and loader.

## Minecraft 26.1.2

Version 3.1.0 targets **NeoForge 26.1.2.130 and Java 25**. Its file is `zombieapocalypseaddon-neoforge-26.1.2-3.1.0.jar`. The three builds above remain available for older worlds.

### Upgrading from 1.21.1

1. On Minecraft 1.21.1, record the day, event settings, block list and kill totals. Stop the server or close the world. Back up the entire instance, including the world, config, mods and loader. Keep that backup untouched.
2. Prepare a separate 26.1.2 instance with Java 25, NeoForge 26.1.2.130 and matching versions of your other mods and data packs. Copy the world and config into it. Replace the 1.21.1 jar with the 3.1.0 jar in the new instance only.
3. Open the copy. Compare `/za day status`, `/za events status`, `/za breaking blocks list` and `/za stats status` with your original settings. Check player progress and builds, save, restart and check again.

**Rollback** requires the original instance. Stop the 26.1.2 copy and restore the untouched 1.21.1 world, config, loader and mods together. Never open a converted world in 1.21.1. Changes made after the backup stay in the newer copy.

## What A Fresh Install Does

A fresh install uses the Standard preset:

- **First day:** daytime is safe on day 0 so players can gather gear. From day 1, waves can come day and night.
- **Waves:** every 6 seconds each survival player has a 50% chance of a wave of 2 zombies at least 12 blocks away within a 30-block range, up to 50 zombies around that player. Nights raise the chance by half.
- **Lit bases are safe:** custom waves need complete block darkness, so torches and lanterns protect an area.
- **No sunlight burning:** zombies walk around in daylight.
- **Hordes:** every 5th day there is a 50% chance of a horde at dusk. It lasts about the whole night, checks for waves every second at three times the chance, and sends 5 zombies per wave.
- **Blood moons:** 15% of nights. Five times the wave chance and 4 zombies per wave until dawn.
- **Getting harder:** from day 3 to day 50 zombies gain up to 20% speed and 10 health (5 hearts), and up to 30% wear armor and 20% carry weapons, with better tiers later on.
- **Variants:** husks 15%, drowned 10%, zombie villagers 5%, baby zombies 5%. Deserts favor husks, water favors drowned, and mushroom fields are safe.
- **After a death:** spawns near that player are halved for 30 seconds.
- **Extras:** kill tracking, milestones, spawn sounds and particles, and bonus drops are on.
- **Off until you turn them on:** block breaking, block placing, towering, animal hunting, and Nether and End spawning.

## Install

1. Back up the world.
2. Put the correct jar in the server `mods` folder.
3. Start the server.
4. Join as an operator.
5. Run `/za`.

Multiplayer players do not need the mod on their clients. Singleplayer users install it on the client because singleplayer runs a local server.

## Pick A Setup

A fresh install is already a good Standard world. For something different, follow one of the [[Setup Guides|Setup-Guides]]:

| I want... | Guide |
|---|---|
| Zombies without stress for a group of friends | [Casual Co-op](Setup-Casual-Coop) |
| The hardest survival possible | [Hardcore Apocalypse](Setup-Hardcore-Apocalypse) |
| Safe days, dangerous nights | [Night-Only Zombies](Setup-Night-Only) |
| Calm most of the time, with big announced zombie nights | [Event Nights](Setup-Event-Nights) |
| Zombies that break into bases | [Siege and Base Defense](Setup-Siege-Server) |
| A world that gets harder over months | [Slow-Burn Long-Term World](Setup-Slow-Burn) |
| Many players without lag | [Big Server Performance](Setup-Big-Server) |
| Other zombie mods in the same pack | [Modpacks and Other Zombie Mods](Setup-Modpacks) |

## Fast Setup

Run one preset:

```mcfunction
/za preset casual
/za preset standard
/za preset hardcore
```

A fresh install already uses Standard.

| | Casual | Standard (fresh install) | Hardcore |
|---|---|---|---|
| Wave checks | every 9 s, 25% chance | every 6 s, 50% chance | every 4 s, 75% chance |
| Zombies per wave / cap near each player (day and night) | 1 / 30 | 2 / 50 | 3 / 80 |
| Daytime waves start on | day 10 | day 1 | day 0 |
| Lit areas | any light blocks waves | any light blocks waves | light is ignored |
| Night spawn chance | x1.25 | x1.5 | x2.0 |
| Baby zombies | 0% | 5% | 8% |
| Hordes (at dusk) | every 7 days, 25% chance, 6 min | every 5 days, 50% chance, 10 min | every 3 days, 75% chance, 12 min |
| Horde strength | x2.0 chance, 3 per wave | x3.0 chance, 5 per wave | x4.0 chance, 8 per wave |
| Blood moons | 5% of nights from day 7, x3.0, 2 per wave | 15% of nights, x5.0, 4 per wave | 25% of nights, x6.0, 6 per wave |
| Difficulty scaling | day 10 to 75 | day 3 to 50 | day 1 to 40 |
| Full-strength bonuses | +10% speed, +6 health, 15% armor, 10% weapon | +20% speed, +10 health, 30% armor, 20% weapon | +30% speed, +16 health, 45% armor, 35% weapon |

All three keep block breaking, block placing, towering, and animal hunting as you set them, and leave advanced attribute values alone. A preset replaces the settings in this table, so apply it first and tune afterward.

Presets also repair the spawn range, minimum distance, attempt count, and open-sky rule so an old impossible setup cannot break the preset.

Check the result with:

```mcfunction
/za status
```

## Commands to Remember

```mcfunction
/za
/za help
/za spawn
/za events
/za scaling
/za gear
/za compatibility
```

- `/za` is the main dashboard.
- `/za help` lists short help topics. `/zhelp` is a shorter alias.
- Press Tab after `/za` to browse every feature, valid value, player, key, and block choice.
- Run a setting without a value to read its current value.
- Use `on` and `off` for switches. `true` and `false` still work in existing scripts.
- `/za help start` explains first setup again.
- `/za help all` lists every command family.

## Common Tweaks

Most questions are one command away:

| I want to... | Run this |
|---|---|
| Keep zombies out of my torch-lit base | Nothing - lit areas are protected by default. `/za spawn maxlight -1` disables it. |
| Stop custom spawns during the day | `/za spawn daytime off` |
| Have hordes arrive at dawn instead of nightfall | `/za events dusk off` (hordes arrive at dusk by default) |
| Make the first day dangerous too | `/za spawn daylightstart 0` (day 0 is safe in daylight by default) |
| Skip time without resetting the apocalypse day | Use `/za day set <day>` to change the apocalypse day without moving the clock. To skip half a day, use `/time of minecraft:overworld add 12000` on 26.1.2 or `/time add 12000` on 1.21.1 and 1.20.1. Setting the clock directly can reset the day counter. |
| Make zombies jump in strength after every horde | `/za scaling steps 10` with `/za events interval 10` |
| Get bigger waves as the days go on | `/za scaling extrazombies 4` |
| Keep zombies getting stronger after the last scaling day | `/za scaling endless 1` (+1% strength per day, forever; `0` is off) |
| Give nights their own zombie cap (lower or higher) | `/za spawn nightmax 20` (`0` uses the normal cap) |
| Give blood moons their own zombie cap | `/za spawn bloodmoonmax 100` (`0` uses the night cap) |
| Make nights more dangerous | `/za spawn nightmultiplier 2.0` (default `1.5`) |
| No random blood moons before a certain day | `/za bloodmoon startday 10` |
| Let zombies break or build only during hordes and blood moons | `/za breaking events on` or `/za placing events on`, plus a high `startday`. See [Siege Nights](Config-Guide#siege-nights). |
| Remove baby zombies | `/za spawn babychance 0` |
| Make it easier or harder overall | `/za preset casual` or `/za preset hardcore` |
| Give husks a faster break time | Run `/za breaking profiles set minecraft:husk 40` for two seconds at 20 ticks per second. Check `/za breaking profiles list`. |
| Limit damage to glass and oak planks | Start with an empty list. Run `/za breaking blocks add minecraft:glass`, `/za breaking blocks add minecraft:oak_planks` and `/za breaking duration 60` before `/za breaking on`. |
| Let zombies break stone and ores | `/za breaking on`, then `/za breaking toolblocks on` and `/za breaking hardness 50` |
| Have zombies hunt animals and grow stronger | `/za hunt on` |
| Make tower zombies stand on each other instead of sitting | `/za towering pose stand` (`/za towering pose sit` goes back) |
| Give zombies armor or weapons from another mod | Hold the item and run `/za gear add <tier>`, then `/za gear preview <tier>` |
| Change how often zombie gear drops | `/za gear dropchance 0.25` (default `0.085`) |
| Keep my settings for every new world | Nothing - the common config applies to all worlds automatically. |

## If the World Is Too Hard

Use the Casual preset first:

```mcfunction
/za preset casual
```

Or change only one setting:

```mcfunction
/za spawn chance 0.25
/za spawn interval 180
/za spawn daylightstart 10
/za spawn daytime off
/za spawn babychance 0
/za spawn max 30
```

`0.25` means 25%. `180` ticks means 9 seconds. `max 30` caps the zombies around each player at 30 instead of 50. Use `daytime off` for permanent night-only custom spawning; use `daylightstart` only for a temporary grace period. Lit areas are already protected by default; keep `maxlight` at `0` for the most protection.

## Optional Base Pressure

These features are separate and disabled by default:

```mcfunction
/zblockbreak
/zblockplace
/ztower
/zhunt
```

Each bare command shows its status. Use `on` to turn the feature on with your current settings (it waits for its start day), `dayone` to also start it today, `off` to disable and clean up the feature, or `startday <day>` to change when it begins. Add `events on` to also allow the feature during hordes and blood moons before that day. Smart towers ignore ordinary ground combat and normal jumps, follow genuinely raised or blocked targets, and separate gradually onto safe floor positions when climbing is no longer useful. `/za towering unlimited` is available for intentionally unrestricted passenger chains. Read the command page before enabling destructive or unlimited behavior on an important world.

## Config

The config file is:

```text
config/zombieapocalypseaddon-common.toml
```

The file begins with a **START HERE** section. In-game commands save right away and never reset other settings. File edits are picked up while the game runs, but editing with the server stopped is safest. `/za config reset <section>` restores defaults on purpose.

Normal servers should focus on:

- `[dayspawning]`
- `[variants]`
- `[horde]`
- `[bloodmoon]`
- `[scaling]`

Leave compatibility and advanced attributes at their defaults unless you have a specific reason to change them.

## Safe Removal

Before removing the mod, run:

```mcfunction
/zcleanup uninstall
```

Then stop the server and remove the jar. See [[Safe Uninstall|Safe-Uninstall]] for details.

## Getting Help

1. Check [[Troubleshooting]] for the common spawning, difficulty, protection, compatibility, and performance fixes.
2. Run `/za status` and the bare command for the affected system.
3. Use the matching [GitHub issue form](https://github.com/Riqqqque/ZombieApocalypseAddon/issues/new/choose) if the problem remains.

Include the exact Minecraft version, loader, mod version, config, complete mod list, and `logs/latest.log`. Remove server addresses, tokens, and private player information before posting.

## Wiki Pages

- [[Setup Guides|Setup-Guides]]: complete setups for common kinds of worlds and servers
- [[FAQ]]: short answers to common questions
- [[Commands]]: every command, example, and valid range
- [[Config Guide|Config-Guide]]: important settings and safe examples
- [[Config Reference|Config-Reference]]: every setting with its default and range
- [[Mod Compatibility|Compatibility]]: supported mods and conflict safeguards
- [[Troubleshooting]]: common symptoms and fixes
- [[Safe Uninstall|Safe-Uninstall]]: remove the mod cleanly
- [[Release Notes|Release-Notes]]: version changes
