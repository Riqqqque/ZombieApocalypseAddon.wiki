# Mod Compatibility

ZombieApocalypseAddon is server-side and does not require optional mods as dependencies. Compatibility features activate only when relevant entities or mods are present.

## What Compatibility Means

Recognized modded zombies can participate in:

- nearby zombie caps
- `/zkill` and `/zcleanup`
- kill statistics and milestone advancements
- optional extra drops
- day and attribute difficulty scaling

Compatible `Zombie` subclasses can also use sunlight protection and the optional block-breaking, block-placing, and towering systems when those features are enabled.

The addon's own custom waves still choose its normal Zombie, Husk, Drowned, and Zombie Villager variants. Other mods remain responsible for spawning their own custom entities.

## Break times for modded zombies

Check `/za compatibility` and use tab completion after `/za breaking profiles set` to find the exact entity ID. Replace `minecraft:husk` in `/za breaking profiles set minecraft:husk 40` with that ID. At 20 ticks per second, 40 ticks means two seconds of continuous work after a successful attempt.

Tab completion lists all registered entities. A profile only affects an eligible `Zombie` subclass when breaking is enabled. Adding a mob to an include list cannot give it the required base class. Existing exclusions, external AI rules and block protections still apply.

## Built-In Support

- Zombie Awareness
- Zombie Horse Spawn
- Mo' Zombies Wave
- More Zombie Villagers
- Zombies Reworked
- Zombie Villagers From Spawner
- Zombie Variants
- Zombies+
- Zombie Proof Doors
- Undead Nights
- The Hordes
- Improved Mobs
- In Control!
- Bad Mobs
- Giant Spawn

Some mods alter vanilla zombies instead of adding a new zombie entity. Those mods still benefit from the conflict safeguards even when `/zcompat status` has no extra entity to list.

## Safe Defaults

Run:

```mcfunction
/zcompat status
```

The default safeguards do the following:

- recognize modded `Zombie` subclasses automatically
- let external spawn-control mods reject addon spawns
- avoid optional addon AI on entities managed by supported AI overhauls
- avoid addon scaling on entities managed by supported difficulty systems
- preserve existing weapons and armor
- respect per-zombie door-breaking permission

Leave these enabled unless you have tested a deliberate stacked setup.

## Spawn-Control Mods

The addon fires the official loader spawn-placement, position, and finalization events for its custom waves. In Control! and Bad Mobs can therefore reject addon spawns. The addon's own daylight behavior stays intact because a neutral external result does not re-enable vanilla darkness rules.

Block breaking and placing also use the official mob-griefing and loader protection hooks so claim or protection mods can reject changes.

No-AI zombies never start the addon's optional siege behavior. When breaking, placing, and towering are enabled together, one zombie can complete at most one addon action in the same tick. Existing addon-owned tower riders are still maintained or safely released when settings change.

## Add An Unusual Zombie

Most modded zombies are automatic. If an infected mob does not extend Minecraft's `Zombie` class, add its exact entity ID in the config:

```toml
additionalZombieEntityTypes = "examplemod:infected,examplemod:walker"
```

This allows generic systems such as caps, cleanup, kills, drops, and compatible difficulty attributes. Zombie-only behavior cannot be applied safely to an entity that is not a `Zombie` subclass.

## Exclude A Boss Or Friendly Mob

Use:

```toml
excludedZombieEntityTypes = "examplemod:zombie_boss,examplemod:friendly_zombie"
```

Excluded IDs are ignored by every addon system. Exclusions override automatic subclass recognition, entity tags, and the additional list.

## Datapack Tags

Datapacks can do everything the config lists do, which is handy for packs that already ship a datapack. All tags use the `zombieapocalypseaddon` namespace.

| Tag | Type | Effect |
|---|---|---|
| `zombieapocalypseaddon:zombie_class` | entity type | Treat these mobs as zombie-class, like `additionalZombieEntityTypes`. |
| `zombieapocalypseaddon:externally_managed_ai` | entity type | Another mod owns these mobs' AI, so the addon's breaking, placing, and towering skip them while `respectExternalZombieAi` is on. |
| `zombieapocalypseaddon:externally_managed_difficulty` | entity type | Another mod owns these mobs' stats, so the addon's scaling skips them while `respectExternalDifficulty` is on. |
| `zombieapocalypseaddon:zombie_hunt_target` | entity type | Zombies may hunt these mobs when animal hunting is on. |
| `zombieapocalypseaddon:never_zombie_hunt_target` | entity type | Zombies never hunt these mobs. Wins over every other hunt rule. |
| `zombieapocalypseaddon:zombie_food` | item | Food zombies pick up and eat when animal hunting is on. |

Folder names differ by Minecraft version:

| Minecraft | Entity type tags | Item tags |
|---|---|---|
| 26.1.2 | `data/zombieapocalypseaddon/tags/entity_type/` | `data/zombieapocalypseaddon/tags/item/` |
| 1.21.1 | `data/zombieapocalypseaddon/tags/entity_type/` | `data/zombieapocalypseaddon/tags/item/` |
| 1.20.1 | `data/zombieapocalypseaddon/tags/entity_types/` | `data/zombieapocalypseaddon/tags/items/` |

Example `zombie_class.json` that adds one mob and keeps working when its mod is missing:

```json
{
  "replace": false,
  "values": [
    { "id": "examplemod:infected", "required": false }
  ]
}
```

`excludedZombieEntityTypes` in the config still wins over the `zombie_class` tag.

## Live Controls

See the `/zcompat` section on [[Commands]]. Config comments explain the same settings next to each value in `config/zombieapocalypseaddon-common.toml`.
