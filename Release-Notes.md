# Release Notes

## 2.2.23 NeoForge / 1.5.17 Forge

### Features

- Added `/zcleanup`.
- Added `/zcleanup uninstall`.
- Added GitHub wiki documentation for commands, config basics, safe uninstall, troubleshooting, and release notes.

### Fixes and Improvements

- Cleanup now removes loaded zombie-class leftovers and resets apocalypse event state.
- Uninstall cleanup disables custom spawning, hordes, blood moons, scaling, and attribute tuning for the current server session.
- NeoForge metadata now marks the mod as safe for server-side-only multiplayer use.
- Modrinth description and docs now list the cleanup commands.

## 2.2.22 NeoForge / 1.5.16 Forge

### Fixes

- Fixed custom zombie spawns being too picky about terrain.
- Custom spawns now use safer vanilla-style spawn placement checks while still allowing daylight apocalypse spawning.
- Light sources no longer look like they attract spawns.
- Added clearer debug logging showing block light and max block light for successful custom spawns.
- Updated config wording to explain that light can only block spawns, not increase them.
