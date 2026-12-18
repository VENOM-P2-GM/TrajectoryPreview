# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.2.0] - 2026-12-18

### Added

- Imported the full BetterTools source tree (from BetterTools PR #22, branch `arena/237555ac-bettertools`, on top of BetterTools 1.5.11) into this repository as a single snapshot, without its Git history.
- Standalone **Projectile Trajectory** module: trajectory line for bows, crossbows, tridents, snowballs, eggs, ender pearls, experience bottles, fishing rods, wind charges, and ice balls, with block/entity hit highlights and full Mod Menu configuration.

### Changed

- Removed every other BetterTools module (ArmorHUD, Inventory HUD, Crosshair, Hitbox, HitRange, Block Outline, Wings, Jump Circle, Damage Circle, Hit Sound, Command Hotkey) and the core/launcher helpers only they used (HUD item rendering, inventory/item access, UI render pass, overlay bridge, external button refresh, stb_image_write, geometry tests for removed modules).
- The module registry now registers only `ProjectileTrajectoryModule`.
- Renamed the package, library, `.mcmod`, exported API symbol, configuration directory, module IDs, launcher log tag, workflow artifacts, and README to TrajectoryPreview.
- The package description no longer mentions potions or fireworks, which are not handled by the module.

### Removed

- `assets/bettertools.png` and the `third_party/stb` headers, which are no longer used.
- The `glm` build requirement, which was not referenced by any remaining source file.

## [1.5.11] - 2026-12-15

Upstream BetterTools release at the time this repository was forked from it:

- Native mod framework: runtime lifecycle (load/enable/disable/unload), signature resolution and hooking for `libminecraftpe.so`, typed event bus with runtime subscriptions for other native mods.
- LeviLauncher mod-menu integration with persistent configuration.
- Release workflow that builds the `.mcmod` package on every `v*` tag and attaches it to the GitHub release.
