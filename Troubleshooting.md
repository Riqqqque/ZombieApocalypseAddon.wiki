# Troubleshooting

## My Settings Keep Changing Back To Defaults

Update to 2.12.1 (NeoForge 1.21.1) or 1.15.1 (Forge and NeoForge 1.20.1). Older versions had these causes, all fixed:

- **NeoForge 1.21.1 threw away a file it could not read.** A file saved as "UTF-8 with BOM" (Notepad and some editors do this) or with one typo anywhere was replaced with defaults at startup, so every feature turned off and every value went back. Editing while the game ran could also lose the save. Since 2.12.1 the mod removes the BOM, leaves out only a broken line and names it, and watches the file itself so a save is applied only once it is finished.
- **`on` commands loaded a preset.** `/za events on`, `/za bloodmoon on`, `/za breaking on`, `/za spawn on`, and the other feature `on` and `enabled on` commands used to overwrite the whole section, and some also reset the main spawn settings. Now `on` only turns the feature on and lists anything else it had to fix.
- **1.20.1 missed file edits.** The loader's file watcher on 1.20.1 ignores many normal saves, so edits made while the server ran were not applied until later, and an in-game change on versions before 1.8.1 could write the old values back. The mod now watches its own file and applies each edit once the save has finished.
- **The loader read half-saved files.** If a save was caught halfway, the loader treated the missing settings as new and set them to defaults. The mod now refuses incomplete files on 1.20.1, and on 1.21.1 it puts the reset settings back from memory and tells online operators.

To recover values that were already reset, look in the `config` folder for `zombieapocalypseaddon-common-N.toml.bak` files. They are copies the loader saved before it changed the file. Copy the values you want back with the server stopped, or set them again with commands.

To avoid surprises:

- Prefer in-game commands. They save right away and never touch other settings.
- Edit the file with the server stopped, or from the title screen in singleplayer.
- Use `/za config reset <section>` when you do want defaults.

## The Server Will Not Start After Editing The Config

A line in the file is not valid TOML. The usual causes are text values without quotes (write `zombieBlockPlacingBlock = "minecraft:dirt"`, not `minecraft:dirt`), a stray character, or a missing `=`.

Since 2.12.1 / 1.15.1 the game still starts: the mod leaves out only the broken line, loads every other setting, logs which line it was, and tells the first operator who joins. The setting on that line is back at its default, and the original file is kept as `zombieapocalypseaddon-common.toml.broken`. Fix the value with a command or in the file.

On older versions, Forge 1.20.1 refuses to start and names the file in the error, and NeoForge 1.21.1 replaces the whole file with defaults and keeps the broken copy as a `.bak`. Fix the line, or delete the file to regenerate it, then start again.

## No Zombies Are Spawning

Check these first:

```mcfunction
/za status
/zdayspawn
/zhorde
/zscaling
```

Common causes:

- custom spawning is disabled
- spawn chance is too low
- spawn interval is too high
- nearby zombie cap is already full
- the night cap (`maxNightZombiesPerPlayer`) is lower than the day cap and already full
- during a blood moon, the blood moon cap (`maxBloodMoonZombiesPerPlayer`) is set low and already full
- the player is in a mushroom field (`mushroomSafeZone`)
- the player is in the Nether or End, where custom spawning is off by default
- `enableDaytimeSpawning` is off while testing during the day
- `daylightSpawnStartDay` is delaying daytime spawns
- `maxBlockLightForSpawning` is blocking lit areas
- `requireOpenSkyForOverworldSpawns` is blocking covered areas
- minimum spawn distance is too large to fit inside the spawn range
- the server is on Peaceful
- the player is dead, still on the death screen, in Creative, or in Spectator

`/za` and `/zdayspawn` print a warning when the distance settings are impossible.
For example, range `30` supports a maximum horizontal distance of about `42`
blocks at the square's corners. A minimum of `43` or more pauses custom spawning.

Quick test settings:

```mcfunction
/zdayspawn on
/za spawn daytime on
/zdayspawn chance 1.0
/zdayspawn interval 20
/zdayspawn amount 3
/zdayspawn attempts 40
/zdayspawn max 100
/zdayspawn daylightstart 0
/zdayspawn maxlight -1
/za spawn sky off
/za spawn debug on
```

After testing, turn debug off:

```mcfunction
/za spawn debug off
```

## Zombies Only Spawn Near Villages Or Cleared Areas

This usually means the terrain around the player has fewer valid spawn spaces. Snow layers, water, heavy vegetation, roofs, cliffs, and uneven terrain can reduce valid spots.

Try:

```mcfunction
/za spawn sky off
/zdayspawn attempts 40
/zdayspawn range 40
```

With `sky off`, the mod searches near the player's height for covered spaces and caves. Block-light protection still applies there.

## Horde Or Blood Moon Commands Do Nothing

Check:

```mcfunction
/zdayspawn
/zhorde
```

Hordes and blood moons use custom waves. Turn them on first with `/zdayspawn on`, then start or queue the event again. Turning custom waves off intentionally cancels active and queued spawn-pressure events.

If `/za events start` says daytime waves are off, either wait until night or run `/za spawn daytime on`. Night-only mode keeps dusk hordes (the default); it only pauses hordes you switched to dawn with `/za events dusk off`. `/za bloodmoon` still queues normally during the day and begins at night.

## Hordes Never Start

Check `/za events`. Common causes:

- scheduled hordes are off: `/za events on`
- the day is not a horde day: hordes roll only on days that divide evenly by the interval (5, 10, 15 with interval 5), never on day 0
- the start chance missed: `/za events chance 1` makes every horde day a horde
- `daylightSpawnStartDay` has not been reached: scheduled hordes wait for it, even in night-only mode
- the clock jumped over the roll: it happens between 12000 and 12500 ticks of the day (the first 100 ticks after dawn with `/za events dusk off`), so `/time add` across that window skips the day
- night-only mode with dawn hordes: run `/za events dusk on`
- custom waves are off: `/za spawn on`

`/za events start` starts a horde right away for testing.

## Blood Moons Never Happen

Check `/za bloodmoon`. Common causes:

- random blood moons are off: `/za bloodmoon on`
- the chance is low: the default 15% is about one night in seven
- the start day has not been reached: `/za bloodmoon startday` shows it, and the Casual preset sets it to 7
- custom waves are off: `/za spawn on`

`/za bloodmoon start` forces one; outside night it begins at the next nightfall.

## Zombies Still Spawn In Lit Areas

Lit areas are protected by default: custom waves need complete block darkness. If they are still spawning in lit spots, check the live value:

```mcfunction
/zdayspawn maxlight
```

If it shows `-1`, someone disabled the protection. Restore it with:

```mcfunction
/zdayspawn maxlight 0
```

Remember this only checks block light from torches, lanterns, and similar blocks - it does not check sunlight, and it does not stop daytime waves. Use `/za spawn daytime off` for night-only spawning. To allow spawns in dim spots instead, raise the value (for example `7`).

## Zombies Ignore A Listed Block

1. Check `/za breaking status` for the start day, event rules and protections.
2. Run `/za breaking blocks list`. Glass panes need `minecraft:glass_pane`, even if `minecraft:glass` is listed. Invalid IDs never match. Correct malformed entries in the config.
3. Check hardness, tool requirements, light, block entities, claims and `mobGriefing`. Listing an ID cannot override a protection.
4. Check the interval, chance and duration. Once a zombie starts, it needs uninterrupted time on the same block. Check `/za breaking profiles list` for a duration that overrides the global setting. To restore instant breaks for husks, for example, use `/za breaking profiles set minecraft:husk 0`. The interval and chance checks still apply.

To stop all damage from this feature, run `/za breaking off`. Clearing the list or removing the last ID removes the restriction.

## Zombies Break Wood But Not Stone

Stone, ores, and metal blocks are tool-required blocks and stay protected even when the hardness limit allows them. Allow them through:

```mcfunction
/zblockbreak toolblocks on
```

For tougher materials, also raise the cap:

```mcfunction
/zblockbreak hardness 50
```

Containers and machines are a separate protection; enable them with `/zblockbreak containers on` only if you really want zombies destroying storage.

## Do Settings Carry Over To New Worlds

Yes. `/za` and `/z` commands write to the common config file, so everything you set is saved permanently and applies to every world in that instance automatically. No per-world setup is needed.

## Zombies Are Too Fast Or Too Strong

Check:

```mcfunction
/zscaling status
/zattr status
```

To temporarily turn off scaling:

```mcfunction
/za spawn scaling off
/za spawn attributes off
```

## Zombies Are Not Wearing My Modded Gear

Check what each tier really contains:

```mcfunction
/za gear
/za gear list 4
```

- **Skipped entries:** the list shows anything that was ignored and why. `not installed` usually means a typo or a mod that is not in the pack. `shields, offhand items, and animal armor are not used` is expected for shields and animal armor.
- **Vanilla gear only:** a tier that says it is using vanilla gear has an empty list, or none of its items are installed.
- **Rare gear:** tier 4 is the rarest tier. `/za gear preview <tier>` spawns a zombie wearing a full tier so you can check the look without waiting.
- **No gear at all:** zombies only get gear once difficulty scaling is above 0%. `/za gear` shows today's strength and chances; `/za scaling armorchance` and `/za scaling weaponchance` raise them.
- **Vanilla armor still appears:** Minecraft gives some zombies its own random armor. `/za compatibility equipment off` lets the addon's gear replace it when both use the same slot, but it also affects modded zombies that spawn with their own gear.

## A Modded Zombie Is Missing Or Conflicting

Start with:

```mcfunction
/zcompat status
```

Automatic recognition covers entities that extend Minecraft's normal `Zombie` class. A nonstandard infected mob may need its exact `namespace:path` ID in `additionalZombieEntityTypes`. A boss or friendly zombie can be removed from all addon handling with `excludedZombieEntityTypes`.

Keep external AI, external difficulty, spawn rules, door protection, and equipment preservation enabled unless you intentionally want the systems to stack. If another mod's special zombie loses its weapon, confirm `/za compatibility equipment on`. See [[Mod Compatibility|Compatibility]] for details.

## Baby Zombies Are Annoying

Disable new baby zombie-class spawns:

```mcfunction
/zdayspawn babychance 0.0
```

Or in the config:

```toml
babyZombieChance = 0.0
```

## Players Removed The Mod But Zombies Still Feel Boosted

Those were probably zombies that already existed and had boosted attributes saved into the world.

Best prevention:

```mcfunction
/zcleanup uninstall
```

Run it before removing the jar.

## Zombies Are Breaking Player Builds

Block breaking is disabled by default. Check the live state:

```mcfunction
/zblockbreak status
```

Disable it immediately with:

```mcfunction
/zblockbreak off
```

If you want block breaking but need safer rules, use range `1`, lower the hardness limit, protect containers, tool-required blocks, and lights, and keep `mobGriefing` protection enabled.

## Zombies Are Placing Blocks

Block placing is disabled by default. Check the live state:

```mcfunction
/zblockplace status
```

Disable it immediately with:

```mcfunction
/zblockplace off
```

If it should be enabled but nothing is placed, check the start day, chance, interval, per-zombie limit, target distance, target/obstacle requirements, bridge/step toggles, `mobGriefing`, and any claim or protection mod. The selected block must also be a stable solid block such as `minecraft:cobblestone`.

## Zombies Are Towering

Towering is disabled by default. Check the live state and day gate:

```mcfunction
/ztower status
```

Disable it immediately with:

```mcfunction
/ztower off
```

If it should be enabled but nothing happens, confirm that the start day has been reached, the zombie has a valid target within range, enough zombie-class mobs are inside the crowd radius, and the target is meaningfully raised or the normal route is genuinely blocked. The zombie also needs collision-free rider space. Riders, passenger carriers, swimmers, lava-bound mobs, and no-AI mobs are intentionally excluded.

With `/za towering obstacle on`, zombies should not stack around a player fighting or running on normal flat ground. A normal jump is ignored. Use `/za towering obstacle off` only if you deliberately want towers to form without a useful obstacle.

If a tower stops below `stacksize`, remember that the value is a maximum. The tower can stop early after reaching the player, when no loose zombie is close enough to the tower base, when the next rider has no clear space, or when the per-player tower limit redirects pressure elsewhere. Check:

```mcfunction
/za towering stacksize
/za towering maxperplayer
/za towering dynamic
/za towering offset
/za towering obstacle
```

The default settings stop at the player's block Y level plus one even when `stacksize` is `0`, because `0` removes only the count cap. Use `/za towering dynamic off` plus a finite `/za towering height <blocks>` for a fixed height, or `/za towering unlimited` for no configured count or height cap.

If a tower should remain assembled after the player returns to ground, use `/za towering smartdismount off`. If top zombies leap to attack, use `/za towering jumping off`; jump attacks are off by default. Version 2.2.37/1.5.31 validates exact mount positions, waits for stable reachable ground, and finds a safe supported dismount location, so riders are not dropped into floors or ceilings. Use `/za towering pace <ticks>` to make growth and separation calmer or faster.

## Server Lag

Use safer values:

```mcfunction
/zdayspawn interval 180
/zdayspawn amount 1
/zdayspawn max 30
/zdayspawn nightmax 20
/zdayspawn attempts 5
/zhorde spawninterval 40
/za spawn debug off
```

See [[Big Server Performance|Setup-Big-Server]] for a complete setup for busy servers.
