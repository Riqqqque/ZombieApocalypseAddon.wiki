# Release Notes

## 3.1.0 (NeoForge 26.1.2) / 2.14.0 (NeoForge 1.21.1) / 1.17.0 (Forge and NeoForge 1.20.1)

- Set break times by entity type. For example, `/za breaking profiles set minecraft:husk 40` gives husks two seconds per block at 20 ticks per second.
- Use `/za breaking profiles list` to see overrides, `/za breaking profiles remove minecraft:husk` to remove one or `/za breaking profiles clear` to remove them all.
- Existing worlds keep their global duration until you add profiles. The new `zombieBlockBreakingProfiles` setting defaults to an empty string. Compatibility rules and block protections still apply.

## 3.0.1 (NeoForge 26.1.2)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v3.0.1) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Fixes

- A blood moon queued by day with `/zbloodmoon` now starts that night, even if that night already had its random roll (for example after `/time set` or `/za day set`).
- Stopping a horde around the time hordes roll no longer lets another one start right after it. The next horde can roll on the following day.

No settings or commands changed.

## 2.13.1 (NeoForge 1.21.1) / 1.16.1 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.13.1) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Fixes

- A blood moon queued by day with `/zbloodmoon` now starts that night, even if that night already had its random roll (for example after `/time set` or `/za day set`).
- Stopping a horde around the time hordes roll no longer lets another one start right after it. The next horde can roll on the following day.

No settings or commands changed.

## 3.0.0 (NeoForge 26.1.2)

- Requires Java 25 and targets NeoForge 26.1.2.130.
- Keeps the 2.13.0 config settings and defaults, including the block list and breaking duration.
- Follow the [upgrade and rollback steps](Home#upgrading-from-1211) on a copy of the world. Keep the original 1.21.1 instance intact.

## 2.13.0 (NeoForge 1.21.1) / 1.16.0 (Forge and NeoForge 1.20.1)

- Choose exactly which blocks zombies can break with `/za breaking blocks`. The list works alongside existing protections.
- Set the time a zombie must spend on one block with `/za breaking duration <ticks>`. Chance applies once at the start.
- Upgrades default to an empty filter and a duration of zero, preserving the previous behavior.

## 2.12.1 (NeoForge 1.21.1) / 1.15.1 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.12.1) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Fixes

- NeoForge 1.21.1: a config file saved as "UTF-8 with BOM" (Notepad and some editors do this) or with one typo anywhere no longer gets replaced with defaults at startup. The mod removes the BOM, leaves out only the broken line, names it in the log and to the first operator who joins, and keeps the original as `zombieapocalypseaddon-common.toml.broken`. Forge and NeoForge 1.20.1 start normally in the same case instead of refusing to start.
- NeoForge 1.21.1: saving the config while the game runs no longer loses the edit when the loader reads it half written. The mod now watches the file itself, like the 1.20.1 builds, and applies a save only once it is finished.
- A command run while the config file has a syntax error no longer saves over the file on NeoForge 1.21.1; it says which line to fix, like the 1.20.1 builds.
- On/off settings written with quotes, like `enableZombieBlockPlacing = "true"`, are read as normal true/false instead of breaking `/za` status commands.
- Config syntax error messages name the line that is wrong.

## 2.12.0 (NeoForge 1.21.1) / 1.15.0 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.12.0) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Endless scaling. `/za scaling endless <0-100>` (`endlessScalingPercentPerDay` in `[scaling]`) keeps zombies getting stronger after the full-strength day, forever. With `1`, strength is 150% fifty days after `maxScalingDay` and 200% after a hundred. Health, speed, attribute scaling, and extra zombies per wave keep growing; armor and weapon chances stay at their full-strength values. `0` (default) keeps strength at 100%. See [[Config Guide|Config-Guide]].

### Changes

- `/za scaling` shows what happens after full strength, and `/za` shows strength above 100% when endless scaling has passed it.
- Extra zombies from `/za scaling extrazombies` can go past the set number while strength is above 100%, up to +100 per wave. The nearby zombie caps still apply.

## 2.11.0 (NeoForge 1.21.1) / 1.14.0 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.11.0) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Blood moon zombie cap. `/za spawn bloodmoonmax <0-500>` (`maxBloodMoonZombiesPerPlayer` in `[bloodmoon]`) sets how many zombie-class mobs can be near each player while a blood moon is active before custom waves stop. `0` (default) keeps using the night cap, or the normal cap when no night cap is set. Day, night, and blood moon caps can now each be set on their own.

### Changes

- `/za`, `/za spawn status all`, and `/za bloodmoon` show the blood moon cap when one is set.
- Presets set the blood moon cap back to `0`.

## 2.10.0 (NeoForge 1.21.1) / 1.13.0 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.10.0) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Night zombie cap. `/za spawn nightmax <0-500>` (`maxNightZombiesPerPlayer` in `[nightspawning]`) gives nights their own limit on zombie-class mobs around each player, including hordes and blood moons at night. It can be lower or higher than the day cap. `0` (default) keeps using the normal cap. It only stops the mod's custom waves; vanilla spawning is not affected.
- Blood moon start day. `/za bloodmoon startday <day>` (`bloodMoonStartDay` in `[bloodmoon]`) keeps random blood moons away until that day. `0` (default) allows them from the first night. `/za bloodmoon start` still works on any day.
- `/za spawn nightmultiplier <1.0-10.0>` changes the night spawn chance multiplier (`nightSpawnMultiplier`) in game.

### Changes

- Presets now set both new settings: the night cap goes back to the day cap, and random blood moons start on day 7 with Casual and from the first night with Standard and Hardcore. If you use Casual, run `/za preset casual` once after updating, or `/za` shows the preset as Custom.
- `/za bloodmoon` with no arguments now shows event status, like `/za events`. The old bare `/zbloodmoon` still starts a blood moon for admins, so existing command blocks keep working.
- New read-only `status` commands: `/za burn status` and `/za stats status`.
- `/za spawn horde`, `/za spawn bloodmoon`, `/za spawn scaling`, and `/za spawn attributes` with `on` or `off` now do exactly the same as `/za events`, `/za bloodmoon`, `/za scaling`, and `/za attributes` with `on` or `off`, including their messages. `/za spawn hordechance` now reports "Scheduled horde chance".
- `/za hunt enabled on` and `off` now work exactly like `/za hunt on` and `off`. `/za hunt on` now says when hunting starts and lists the settings it kept, like the other features.
- The `daylightSpawnStartDay` description now says that it also delays scheduled hordes, including dusk hordes in night-only mode.
- `/za` shows the night cap next to the normal cap, and `/za help` lists the new commands.
- Spawn checks for each player are spread across the interval instead of all landing on one tick, towering does its cheapest checks first, and daylight burn protection only checks sunlight for zombies that caught fire, so busy servers see smaller lag spikes.

### Fixes

- Towers now come apart when their target is back on reachable ground (smart dismount). A timer reset between checks stopped this from ever happening, so towers only came down from the height limit or when the target was lost.
- The `[animalhunting]` config comment pointed at `/za hunting`, which does not exist; it now says `/za hunt`.

### Documentation

- New [[Setup Guides|Setup-Guides]]: step-by-step setups for casual co-op, hardcore, night-only, event nights, siege servers, long-term worlds, big servers, and modpacks.
- The [[Mod Compatibility|Compatibility]] page now lists the datapack tags.
- [[Troubleshooting]] has new sections for hordes and blood moons that never start.

## 2.9.0 (NeoForge 1.21.1) / 1.12.0 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.9.0) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Tower pose. `/za towering pose stand` (`zombieToweringStanding = true`) makes tower zombies stand on each other's heads instead of riding each other in a sitting pose. Sitting stays the default. It is server-side, so players do not need the mod. Still towers look solid; moving standing towers can look slightly wobbly, because the game sends mob positions a few times a second.
- Switching the pose takes existing towers apart, and they re-form in the new pose. Changing the setting in the config file does the same.
- `/za towering` shows the current pose.

### Notes

- Standing towers do not survive a restart or chunk reload: the zombies fall and can tower again. Sitting towers are kept as before.
- When the bottom zombie of a standing tower dies, the zombies above are put down on nearby safe ground, the same way riders are dismounted.

## 2.8.0 (NeoForge 1.21.1) / 1.11.0 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.8.0) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Changes

- Better fresh-install defaults. The first day (day 0) is now safe in daylight so players can gather gear; nights are not. Scheduled hordes now arrive at dusk and last about the whole night (10 minutes) instead of starting at dawn for 5 minutes. Existing configs keep their values; run `/za preset standard` to switch to the new balance.
- Presets now set hordes to arrive at dusk, and their horde lengths cover the night: Casual 6 minutes, Standard 10, Hardcore 12. Casual now protects every lit area like Standard does.
- `/za day` shows the time as a clock with the phase, for example `19:30 (night)`, and warns that vanilla `/time set` resets the day counter.

### Fixes

- Forge and NeoForge 1.20.1: an in-game change made while the config file was missing lines no longer writes defaults for those lines, and a hand edit picked up by an in-game change is now announced to operators like other file edits.
- The `[compatibility]` section comment pointed at `/za compatibility on` for restoring safeguards; it now points at `/za config reset compatibility`.

### Documentation

- New [[Config Reference|Config-Reference]] page with every setting, its default, allowed range, and description, generated from the mod.
- New [[FAQ]] page.
- The README, descriptions, and wiki Home page now list exactly what a fresh install does and compare the three presets value by value.

## 2.7.0 (NeoForge 1.21.1) / 1.10.0 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.7.0) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

This release is about settings staying the way you set them.

### Changes

- Feature `on` commands no longer load presets. `/za events on`, `/za bloodmoon on`, `/za breaking on`, `/za placing on`, `/za towering on`, `/za scaling on`, `/za spawn on`, `/za attributes on`, `/za compatibility on`, the `/za spawn <feature> on` switches, and every `enabled on` form used to overwrite the whole section, and some also reset the main spawn settings such as spawn chance, range, and light protection. Now they only turn the feature on, turn on a switch it depends on, and fix a value that would leave it doing nothing (like a 0% chance). The reply lists every extra change.
- Features with a start day now wait for it when turned on, and the reply says when they start. `dayone` turns the feature on and starts it today.
- `/za towering unlimited` only changes the cap settings it is named for.
- `/za spawn daytime on` no longer resets `daylightSpawnStartDay`.

### Features

- `/za config reset <section>` puts one config section back to its defaults, and `/za config reset all` resets everything. Tab completion lists the sections.
- Operators now get a chat message when edits to the config file are applied, listing what changed.

### Fixes

- Forge and NeoForge 1.20.1: edits to the config file made while the server runs are now applied reliably. The loader's file watcher skipped most normal saves, so edits were often ignored until later. The mod now watches its own file, applies an edit once the save has finished, and never applies a file that does not parse or is missing settings.
- Forge and NeoForge 1.20.1: saving the file while the loader was reading it could reset every setting to its default. In-game changes are now written in one step, and half-written files are ignored.
- NeoForge 1.21.1: an in-game change could undo a file edit that NeoForge had not reloaded yet. Edits on disk are now picked up before every save.
- NeoForge 1.21.1: if the loader resets settings to defaults (after a half-saved read or a typo in the file), the mod puts the previous values back within a couple of seconds and tells operators. For that short moment the defaults are in use.
- A config file with a syntax error no longer breaks in-game changes on 1.20.1 with an unexplained error; the command says what is wrong.

## 2.6.0 (NeoForge 1.21.1) / 1.9.0 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.6.0) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Siege nights: block breaking, block placing, and towering each have a new `events` option (`/za breaking events on`, or `zombieBlockBreakingDuringEvents` and its placing and towering versions). When it is on, zombies can use that ability during hordes and blood moons before its start day, then all the time once the start day is reached. With a start day of 50, zombies only break and build on event nights until day 50.
- Stepped difficulty: `/za scaling steps <days>` (`scalingStepDays`) makes zombie strength rise in jumps instead of a little every day. With `10`, it rises on days 11, 21, 31, and so on, the morning after each 10-day horde.
- Bigger waves over time: `/za scaling extrazombies <count>` (`maxExtraZombiesPerWave`) adds up to that many zombies to every custom wave at full strength, including horde and blood moon waves. It grows with the scaling strength.
- The breaking, placing, and towering dashboards now show whether the feature is active right now and whether it also runs during events. The scaling dashboard shows when strength rises next and the current extra wave size.

All new settings default to off, so existing worlds play the same until you change them. See [Siege Nights](Config-Guide#siege-nights) for a full setup.

## 1.8.1 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v1.8.1) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Fixes

- Changing settings in game on Forge and NeoForge 1.20.1 no longer risks resetting other settings to their defaults. A save could overlap the loader's own config reload, which then "corrected" whole sections such as block breaking or spawning back to defaults and left `.bak` copies in the config folder. Changes are now written to the file and read back from a complete copy, so other settings stay as you set them.

NeoForge 1.21.1 is not affected and stays on 2.5.0.

## 2.5.0 (NeoForge 1.21.1) / 1.8.0 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.5.0) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Zombie gear can now come from any mod. Scaled zombies draw armor and weapons from four tiers, `tier1Gear` to `tier4Gear` in `[scaling]`, which start with the same vanilla gear as before. Tier 1 is the most common on early days, and later days favor tiers 3 and 4.
- Each item's slot is detected automatically: helmets go on the head, boots on the feet, and swords, axes, lances, or other items in the main hand. Shields, offhand items, and animal armor are never used. Listing an item twice makes it twice as likely, IDs from mods that are not installed are skipped, and an empty tier falls back to its vanilla gear.
- Added `/za gear` (`/zgear`): a dashboard with today's tier odds, plus `list`, `add` (the item in your hand, or any item ID with tab completion), `remove`, `clear`, `reset`, and `preview`, which spawns a zombie wearing a tier. `/za help gear` shows examples.
- Added `gearDropChance` (`/za gear dropchance`), the chance each piece of addon-given gear drops when a player kills the zombie. The default `0.085` keeps the vanilla rate.

### Fixes

- Bare family commands such as `/za spawn`, `/za events`, `/za scaling`, `/za stats`, and `/za hunt`, plus `/zombieapocalypse`, now open their dashboards instead of reporting an incomplete command.

## 2.4.1 (NeoForge 1.21.1) / 1.7.1 (Forge and NeoForge 1.20.1)

### Changes

- `maxBlockLightForSpawning` now defaults to `0` instead of `-1`, so torches, lanterns, and other placed lights protect lit areas from custom spawn waves out of the box. Set it to `-1` to restore the old ignore-light behavior, or raise it to allow spawns in dimmer spots.
- The Standard preset and the `/za enable` spawn baseline now match the new light-protected default. The Casual preset still uses `7`, and Hardcore still ignores block light.

## 2.4.0 (NeoForge 1.21.1) / 1.7.0 (Forge and NeoForge 1.20.1)

### Features

- Added optional animal hunting, disabled by default. Enable it with `/za hunt on`, `/zhunt on`, or `enableAnimalHunting = true` in `[animalhunting]`. Zombies hunt animals, seek dropped meat from the `zombieapocalypseaddon:zombie_food` item tag, heal from it, and convert surplus nutrition into permanent bonus max health.
- Fed zombies can persist, drop extra loot-table rolls scaled by gained health, and promote to leaders that call reinforcements and break doors. Each behavior has its own toggle.
- Hunt pressure is bounded by a per-zombie cooldown plus per-zombie and per-dimension daily kill caps. `alwaysHunting` removes the hunger motivation check; `berserkerHunting` also ignores cooldowns and caps.
- Horses killed by zombies can rise as zombie horses that keep their name, owner, saddle, and gear — always on Hard difficulty and half the time on Normal. Tamed horses are protected unless `zombifyTamedHorses` is on, and idle zombies can ride zombie horses with `rideZombieHorses`.
- Added `/zhunt` (`/za hunt`) with a status page and live controls for every hunting setting, plus `/za help hunt` for examples.
- Datapacks can shape hunting with the `zombie_food` item tag and the `zombie_hunt_target` / `never_zombie_hunt_target` entity tags, including non-animal targets. The `additionalHuntTargets` and `excludedHuntTargets` config lists do the same without a datapack.
- Hunt AI respects the existing compatibility system: zombies tagged `externally_managed_ai` or owned by supported AI mods are left alone.

### Fixes

- The `/za` dashboard no longer reports dusk-mode hordes as paused during daytime.
- `/zdayspawn daytime off` now reports that scheduled dusk hordes keep working when dusk mode is enabled.
- Sun-burn tracking no longer runs sky and light lookups for zombies that are already burning or for non-sun fire damage.

## 2.3.0 (NeoForge 1.21.1) / 1.6.0 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.3.0) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Scheduled hordes can now roll their start chance at dusk instead of dawn. Enable it with `/za events dusk on`, `/zhorde dusk on`, or `hordeStartsAtDusk = true` in `[horde]`.
- Dusk-start hordes also work in night-only mode (`/za spawn daytime off`), so servers that keep daytime waves disabled can still run scheduled hordes that arrive as night begins.
- `/zhorde status` now shows whether scheduled hordes roll at dawn or dusk, and no longer reports dusk hordes as paused by night-only mode.

### Fixes

- Fixed the Forge 1.20.1 `/zscaling` output missing the progression window and full-strength armor and weapon chances that the NeoForge version already reported.
- Scheduled hordes that start outside the morning window now show the HORDE INCOMING title instead of starting silently.

## 2.2.37 (NeoForge 1.21.1) / 1.5.31 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.2.37) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Added `/za towering pace <ticks>` as the clearer name for tower growth, safe-dismount, and jump timing. The old `jumpcooldown` command still works.
- Tower growth and separation now happen at a steady configurable pace instead of several zombies changing the stack together.

### Fixes

- Fixed zombie crowds forming towers during ordinary flat-ground combat or because a running player briefly jumped.
- Fixed riders being mounted into ceilings or released inside floors by validating the exact passenger position for each supported Minecraft version.
- Fixed towers clipping through terrain after the bottom zombie was pushed into a block; the tower now moves to safe ground or separates safely.
- Fixed path checks running every tick for active towers; reachable-ground checks are staggered and use a cheap clear-route fast path.
- Smart dismounting now waits for the target to remain reachable and finds a collision-free supported position before releasing each rider.

## 2.2.36 (NeoForge 1.21.1) / 1.5.30 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.2.36) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Towering now uses a smart default height that follows the target's block Y level plus one.
- Added gradual smart dismounting when the target returns to visible, reachable ground.
- Added `/za towering unlimited`, `/za towering dynamic`, `/za towering offset`, and `/za towering smartdismount` controls.
- Tower count and fallback height settings now accept `0` for intentionally unlimited towers.

### Fixes

- Fixed tower riders inheriting hit or knockback velocity and launching when they reached the player.
- Fixed overlapping jump dismounts and made optional jump attacks replace inherited motion instead of adding to it.
- Fixed height changes dropping several riders at once instead of returning them to normal gradually.
- Fixed exposed tower riders briefly appearing to burn when sunlight immunity was enabled, without suppressing external fire.

## 2.2.35 (NeoForge 1.21.1) / 1.5.29 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.2.35) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Raised the configurable tower size from 8 to an engine-safe maximum of 128 zombies.
- Added `/za towering maxperplayer <count>` to limit separate loaded towers targeting each player; `0` is unlimited.
- Added `/za towering jumping <on|off>` and `/za towering jumpcooldown <ticks>` for stack-preserving attack control.
- Added live horde schedule, duration, pressure, and notification commands under `/za events`.
- Added live blood-moon chance, pressure, interval, and notification commands under `/za bloodmoon`.
- Added live scaling progression and basic bonus commands under `/za scaling`.
- Expanded start-day and progression-day settings to support apocalypse days up to 1,000,000.

### Fixes

- Fixed tall towers stopping around three to five zombies because loose zombies could only see supports within 2.5 vertical blocks.
- Fixed rider AI briefly losing its target and splitting the entire passenger chain.
- Fixed all remaining riders jumping off during the same tick cycle after the top zombie dismounted.
- Fixed towers joining nearby stacks that were targeting a different player.
- Fixed malformed or externally modified passenger chains leaving tagged riders stuck indefinitely.
- Fixed Forge and NeoForge 1.20.1 tower maintenance and siege-action priority differing from NeoForge 1.21.1.
- Lowering stack-size, height, or per-player limits now trims loaded towers cleanly instead of breaking the whole chain or leaving invalid state.
- Advanced attribute commands now show and enforce the exact range for the selected key before saving it.

## 2.2.34 (NeoForge 1.21.1) / 1.5.28 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.2.34) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Reworked zombie towering into real bounded passenger stacks that move with the bottom zombie.
- Added maximum stack size and top-zombie dismount distance controls.
- Added balanced `on` presets for spawning, hordes, blood moons, scaling, attributes, compatibility, block breaking, block placing, and towering.
- Added direct `on` and `off` commands for event, scaling, statistics, attribute, and compatibility systems.
- Added subtle color styling to command dashboards, statuses, switches, commands, and warnings.
- Simplified Tab completion to show `on` and `off`; `true` and `false` remain accepted for old scripts.

### Fixes

- Fixed towering behaving like repeated jumping instead of building a visible stack.
- Fixed active tower riders remaining mounted after towering was disabled or its day gate changed.
- Fixed middle stack members dismounting before the top zombie.
- Fixed quick feature switches inheriting zero chances, impossible spawn distances, or future start days that made an enabled feature appear broken.
- Fixed detailed horde and blood-moon toggles leaving active or queued event state behind when switched off.
- Fixed the master custom-spawn switch leaving active or queued event state behind when switched off.
- Fixed advanced attribute toggle keys bypassing the balanced preset and required dependencies.
- Clarified command feedback, in-game help, and generated config descriptions for every quick preset and towering value.

## 2.2.33 (NeoForge 1.21.1) / 1.5.27 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.2.33) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Added every command family below one `/za` command tree while keeping all original `/z...` commands working.
- Added Tab suggestions for command routes, on/off states, current and common numeric values, online players, attribute keys and values, and registered block IDs.
- Running a setting without a value now shows its current value instead of stopping at an incomplete command.
- Added readable `on` and `off` input everywhere; `true` and `false` remain compatible with existing scripts and command blocks.
- Read-only dashboards, status commands, and setting lookups are available without operator permission. Changes and admin actions still require permission level 2.
- `/zattr get <key>` now reads both numeric values and on/off attribute settings.

### Fixes

- Standardized every mutation command on one permission policy and preserved those permissions through `/za` redirects.
- Added useful default output to command roots that previously required users to guess the next argument.
- Updated in-game help, error messages, README, wiki, and store documentation around the same command paths and terminology.

## 2.2.32 (NeoForge 1.21.1) / 1.5.26 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.2.32) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Features

- Added `/zdayspawn daytime <true|false>` for permanent night-only custom spawning without using an artificial future start day.
- Added `enableDaytimeSpawning` to the generated config with plain-language behavior and interaction notes.
- Night-only mode keeps normal night waves and blood moons working while blocking daytime custom waves.

### Event Behavior

- Scheduled dawn hordes pause while night-only mode is enabled.
- Manual hordes can still start at night and now give a clear message when attempted during daytime.
- Hordes that cross dawn remain active for fixed-time dimensions, while Overworld daytime waves stay blocked.
- Nether, End, and other fixed-time dimensions remain controlled by their existing dimension toggles.
- Gameplay presets intentionally turn daytime custom waves back on and now say so.

### Fixes

- Replaced the misleading day-3650 night-only workaround with a permanent setting.
- Clarified command status, dashboard output, config comments, README, store description, and wiki so the master wave switch, permanent night-only mode, and temporary daylight grace are not confused.

## 2.2.31 (NeoForge 1.21.1) / 1.5.25 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.2.31) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Fixes

- Fixed covered spawning so disabling the open-sky requirement actually searches interiors and caves near the player instead of still choosing only surface positions.
- Fixed mushroom-field safe zones being disabled by the unrelated biome variant toggle.
- Fixed night boost permanently affecting Nether, End, and other fixed-time dimensions.
- Fixed horde and blood moon state remaining active or queued while custom waves were disabled; manual event commands now explain the dependency.
- Fixed overlapping horde and blood moon settings so both multipliers stack and the larger event wave size is used.
- Fixed dead players attracting custom spawn waves while they were on the death screen.
- Fixed bonus drops ignoring the vanilla `doMobLoot` gamerule.
- Fixed spawn effects firing once per zombie instead of once per successful wave.
- Fixed progression gates using a destination dimension's time instead of the shared Overworld day counter.
- Fixed extreme combined attribute values exceeding Minecraft's own attribute limits.
- Fixed no-AI zombies running optional siege behavior and prevented one zombie from breaking, placing, and towering in the same tick.

### Improvements

- Gameplay presets now restore safe spawn distance, range, attempt, and open-sky settings so an old invalid setup cannot silently break a preset.
- Disabled siege features now take a faster early-exit path with no compatibility or world checks.
- Config comments, command status, README, Modrinth description, and wiki now explain these dependencies and edge cases.

## 2.2.30 (NeoForge 1.21.1) / 1.5.24 (Forge and NeoForge 1.20.1)

[GitHub release](https://github.com/Riqqqque/ZombieApocalypseAddon/releases/tag/v2.2.30) | [Modrinth versions](https://modrinth.com/mod/apocolypseaddon/versions) | [CurseForge files](https://www.curseforge.com/minecraft/mc-mods/zombieapocalypseaddon/files)

### Usability

- Added `/za` and `/zombieapocalypse` as a short main dashboard.
- Added safe `casual`, `standard`, and `hardcore` gameplay presets.
- Replaced the oversized `/zhelp` output with focused help topics.
- Added the same help topics under `/za help <topic>`.
- Made the read-only `/za`, `/zombieapocalypse`, `/zhelp`, and `/zstats` commands available without OP while keeping every setting change and `/zstats clear` protected.
- Bare `/zdayspawn`, `/zhorde`, and `/zscaling` commands now show useful status.
- Added `on` and `off` shortcuts for custom waves, block breaking, block placing, and towering.
- Split `/zdayspawn` into a short default status and `/zdayspawn status all` for advanced details.
- Command timing now shows ticks and normal seconds.
- Live command changes are now saved as one transaction, preventing rapid presets or toggles from overwriting each other.
- Advanced attribute commands now reject out-of-range values immediately instead of waiting for the config loader to correct them.

### Config and Documentation

- Added a START HERE config header with the shortest setup path, value examples, and beginner sections.
- Simplified advanced config subheadings so profile sections are easier to scan.
- Rewrote the README, Modrinth description, and wiki home around installation, presets, common tasks, and safe defaults.
- Kept every existing command and config key compatible.
- Renamed the displayed mod title to `Zombie Apocalypse Addon` without changing its mod ID.

### Safety

- Presets never enable block breaking, block placing, or towering.
- Presets do not overwrite advanced attribute profile values.
- Existing safe compatibility behavior remains enabled.

## 2.2.29 NeoForge 1.21.1 / 1.5.23 Minecraft 1.20.1

### Features

- Added optional World War Z-style zombie towering without block placement or permanent passenger stacks.
- Added `/ztower` live controls for enablement, start day, interval, chance, target distance, crowd size/radius, movement strength, maximum height, and obstacle rules.
- Added automatic modded `Zombie` subclass recognition plus optional entity tags and exact config include/exclude lists.
- Added `/zcompat` controls for modded difficulty, optional AI features, external spawn rules, external AI/difficulty ownership, door protection, and equipment preservation.
- Added built-in handling for Zombie Awareness, Zombie Horse Spawn, Mo' Zombies Wave, More Zombie Villagers, Zombies Reworked, Zombie Villagers From Spawner, Zombie Variants, Zombies+, Zombie Proof Doors, Undead Nights, The Hordes, Improved Mobs, In Control!, Bad Mobs, and Giant Spawn.
- Added the same feature and command surface to NeoForge 1.21.1, NeoForge 1.20.1, and Forge 1.20.1.

### Compatibility Fixes

- Recognized modded zombies now participate in nearby caps, cleanup, kill tracking, milestone advancements, optional drops, and configured difficulty scaling.
- Existing modded weapons and armor are preserved by default instead of being replaced by the difficulty equipment roll.
- Custom waves now fire both official spawn-rule phases and finalization hooks, allowing spawn-control mods to reject spawns without restoring vanilla darkness requirements.
- Supported external AI and difficulty systems are not duplicated by default.
- Addon block breaking can respect per-zombie door-breaking permission for door-protection mods.
- Forge and NeoForge 1.20.1 jars now package only the correct 1.20.1 entity-tag layout.

### Safety and Performance

- Towering is disabled by default and begins on day 20 when enabled.
- A valid target and nearby zombie crowd are required; creative and spectator players do not qualify.
- Riding, passenger-carrying, swimming, lava-bound, and no-AI zombies are excluded.
- Block headroom is checked before movement, horizontal velocity is capped, and maximum height above the target prevents runaway towers.
- Checks are staggered by entity ID, and the chance roll happens before the bounded nearby-entity lookup.
- `/zcleanup uninstall` now disables towering with the other gameplay systems.

## 2.2.28 NeoForge 1.21.1 / 1.5.22 Minecraft 1.20.1

### Features

- Added optional zombie block placing for one-block bridges and steps.
- Added `/zblockplace` live controls for the material, start day, chance, interval, lifetime limit, target distance, target/obstacle rules, bridge/step behavior, replacement rules, and `mobGriefing`.
- Added placement-count persistence per zombie and `/zblockplace resetcounts`.

### Safety

- Block placing is disabled by default, begins on day 15 when enabled, and defaults to eight blocks per zombie.
- Unsafe materials, occupied positions, unloaded chunks, world-border positions, and unsupported or floating placements are rejected.
- Forge and NeoForge block-place events are always fired so claim and protection mods can cancel placement.

## 2.2.27 NeoForge 1.21.1 / 1.5.21 Minecraft 1.20.1

### Fixes and Performance

- Fixed a horde ending at dawn immediately rolling and starting another horde in the same scheduling window.
- Combined simultaneous dawn, horde-end, and blood-moon-end titles so alerts no longer replace each other.
- Invalid spawn distance settings now show a clear `/zdayspawn status` warning and a one-time server log warning instead of silently producing no custom spawns.
- Disabled zombie block breaking now exits before doing day and start-day work on every zombie tick.
- Cleaned up Forge 1.20.1 advancement resource lookup compatibility.

### Compatibility

- Updated the NeoForge 1.21.1 compile baseline to 21.1.244 while retaining NeoForge 21.1.218 as the minimum.
- Updated the Forge 1.20.1 compile baseline to 47.4.22 while retaining Forge 47.4.18 as the minimum.
- Updated the Gradle wrapper to 9.6.1, ModDevGradle to 2.0.142, and JUnit to 5.14.4.

## 2.2.26 NeoForge 1.21.1 / 1.5.20 Minecraft 1.20.1

### Fixes and Performance

- Zombies no longer break blocks through protected or unbreakable walls.
- Canceled entity spawns are no longer counted as successful waves.
- Reduced per-zombie block-breaking config work by reading full settings only on scheduled attempts.
- Expired death cooldown and fire-tracking data is cleaned automatically.
- Kill counters no longer overflow or load invalid negative totals.
- Fixed blood moon, horde, sunrise, and day-counter notification edge cases.
- Expanded `/zcleanup uninstall` to disable all gameplay systems that should be paused before removal.
- Improved `/zbloodmoon` feedback so it says whether the event started now or was queued for tonight.
- Updated Forge 1.20.1 compilation to Forge 47.4.21 while keeping Forge 47.4.18 as the minimum.

## 2.2.25 NeoForge 1.21.1 / 1.5.19 Minecraft 1.20.1

### Features

- Added configurable zombie block breaking, disabled by default.
- Added `/zblockbreak` controls for timing, chance, range, hardness, drops, targets, obstacles, and protected block types.
- Added a dedicated NeoForge 1.20.1 build alongside NeoForge 1.21.1 and Forge 1.20.1.

## 2.2.24 NeoForge / 1.5.18 Forge

### Fixes

- Custom spawn placement now skips unloaded spawn columns before reading height, block, biome, or light data.
- Nether custom spawning is safer under higher spawn ranges and spawn-attempt settings because it no longer probes unloaded chunks.

### Docs and Build

- Corrected the wiki explanation for `enableStatistics`.
- Added live wiki Markdown table validation to the main build workflow.
- Added scheduled and manual build workflow runs so docs checks can catch wiki formatting problems outside normal code pushes.

## 2.2.23 NeoForge / 1.5.17 Forge

### Features

- Added `/zcleanup`.
- Added `/zcleanup uninstall`.
- Added GitHub wiki documentation for commands, config basics, safe uninstall, troubleshooting, and release notes.

### Fixes and Improvements

- Cleanup now removes loaded zombie-class leftovers and resets apocalypse event state.
- Uninstall cleanup disables custom spawning, hordes, blood moons, scaling, and attribute tuning in the saved config.
- NeoForge metadata now marks the mod as safe for server-side-only multiplayer use.
- Modrinth description and docs now list the cleanup commands.

## 2.2.22 NeoForge / 1.5.16 Forge

### Fixes

- Fixed custom zombie spawns being too picky about terrain.
- Custom spawns now use safer vanilla-style spawn placement checks while still allowing daylight apocalypse spawning.
- Light sources no longer look like they attract spawns.
- Added clearer debug logging showing block light and max block light for successful custom spawns.
- Updated config wording to explain that light can only block spawns, not increase them.
