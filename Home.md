# Zombie Apocalypse Addon Wiki

Zombie Apocalypse Addon turns Minecraft into a configurable zombie survival world. It can add daytime zombie pressure, hordes, blood moons, long-term difficulty growth, optional base attacks, and support for modded zombies.

You can use the recommended preset and never touch the advanced settings.

[Download on Modrinth](https://modrinth.com/mod/apocolypseaddon/versions) | [Download on CurseForge](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files) | [Report a problem](https://github.com/Riqqqque/ZombieApocalypseAddon/issues/new/choose)

## Current Builds

| Loader | Minecraft | Mod version | File name |
|---|---:|---:|---|
| NeoForge | 1.21.1 | 2.7.0 | `zombieapocalypseaddon-2.7.0.jar` |
| NeoForge | 1.20.1 | 1.10.0 | `zombieapocalypseaddon-neoforge-1.20.1-1.10.0.jar` |
| Forge | 1.20.1 | 1.10.0 | `zombieapocalypseaddon-forge-1.20.1-1.10.0.jar` |

Do not install more than one loader version.

## Install

1. Back up the world.
2. Put the correct jar in the server `mods` folder.
3. Start the server.
4. Join as an operator.
5. Run `/za`.

Multiplayer players do not need the mod on their clients. Singleplayer users install it on the client because singleplayer runs a local server.

## Fast Setup

Run one preset:

```mcfunction
/za preset casual
/za preset standard
/za preset hardcore
```

| Preset | Use it when... |
|---|---|
| Casual | You want fewer zombies, a day-10 daylight grace period, no baby zombies, and torch-protected bases. |
| Standard | You want the recommended default balance. |
| Hardcore | You want faster waves, larger events, and quicker difficulty growth. |

Presets turn daytime custom waves on and change the main spawning, event, and basic scaling settings. They also repair the spawn range, minimum distance, attempt count, and open-sky rule so an old impossible setup cannot break the preset. They never enable block breaking, block placing, or towering.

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
| Have hordes arrive at nightfall | `/za events dusk on` |
| Make zombies jump in strength after every horde | `/za scaling steps 10` with `/za events interval 10` |
| Get bigger waves as the days go on | `/za scaling extrazombies 4` |
| Let zombies break or build only during hordes and blood moons | `/za breaking events on` or `/za placing events on`, plus a high `startday`. See [Siege Nights](Config-Guide#siege-nights). |
| Remove baby zombies | `/za spawn babychance 0` |
| Make it easier or harder overall | `/za preset casual` or `/za preset hardcore` |
| Let zombies break stone and ores | `/za breaking on`, then `/za breaking toolblocks on` and `/za breaking hardness 50` |
| Have zombies hunt animals and grow stronger | `/za hunt on` |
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
/za spawn maxlight 7
```

`0.25` means 25%. `180` ticks means 9 seconds. A max light of `7` lets brighter bases block custom waves. Use `daytime off` for permanent night-only custom spawning; use `daylightstart` only for a temporary grace period.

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

- [[Commands]]: every command, example, and valid range
- [[Config Guide|Config-Guide]]: important settings and safe examples
- [[Mod Compatibility|Compatibility]]: supported mods and conflict safeguards
- [[Troubleshooting]]: common symptoms and fixes
- [[Safe Uninstall|Safe-Uninstall]]: remove the mod cleanly
- [[Release Notes|Release-Notes]]: version changes
