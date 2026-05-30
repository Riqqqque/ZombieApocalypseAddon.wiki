# Safe Uninstall

If you want to remove the mod temporarily, clean up loaded zombie leftovers first.

Run:

```mcfunction
/zcleanup uninstall
```

This removes loaded zombie-class mobs, resets apocalypse event state, and disables custom spawning, hordes, blood moons, scaling, and attribute tuning for the current server session.

Then stop the server, remove the jar, and restart.

## Why This Matters

Zombies that already spawned while the mod was installed can keep boosted stats because Minecraft saves mob attributes into entity data. If those mobs stay alive after the mod is removed, they can still feel like modded/progression zombies.

If the mod is already removed, switch to Peaceful briefly or use vanilla kill commands to clear existing zombie mobs.

