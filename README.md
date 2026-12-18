# TrajectoryPreview

Projectile trajectory preview for Minecraft Bedrock on Android — a native mod for [LeviLauncher](https://github.com/LiteLDev/LeviLaunchroid), built, released, and installable as a [`lip`](https://github.com/LiteLDev/lip) package from **this repository**.

## Introduction

TrajectoryPreview is a standalone native mod for Minecraft Bedrock on Android, made for LeviLauncher and Preloader. It started as a full copy of [BetterTools](https://github.com/VENOM-P2-GM/BetterTools) and was reduced to a single module: **Projectile Trajectory**, the projectile landing preview (PTP) port for Bedrock. All other BetterTools modules (ArmorHUD, Inventory HUD, Crosshair, Hitbox, HitRange, Block Outline, Wings, Jump Circle, Damage Circle, Hit Sound, Command Hotkey) were removed.

This repository is where TrajectoryPreview is packaged and published: every version is a GitHub release of `TrajectoryPreview.mcmod` here, and the package id is `github.com/VENOM-P2-GM/TrajectoryPreview`.

## Installation

### With lip

```sh
lip install github.com/VENOM-P2-GM/TrajectoryPreview
```

### Manually

1. Install [LeviLauncher](https://github.com/LiteLDev/LeviLaunchroid).
2. Download `TrajectoryPreview.mcmod` from the [latest release](https://github.com/VENOM-P2-GM/TrajectoryPreview/releases/latest) of this repository.
3. Import the package from LeviLauncher's mod manager and enable it.
4. Launch Minecraft through LeviLauncher.

Do not enable TrajectoryPreview and BetterTools at the same time — both install hooks into the same native game functions.

## Module

**Projectile Trajectory** draws the predicted flight path of the projectile you are holding, both in the world and through walls:

- **Bow** (scales with draw time), **Crossbow**, **Trident**
- **Snowball**, **Egg**, **Ender Pearl**, **Experience Bottle**, **Ice Ball**
- **Fishing Rod**, **Wind Charge**

Per-item toggles let you limit the preview to specific projectiles. The trajectory line has configurable color (with optional rainbow animation), pulse, thickness, opacity, animation speed, distance fade, and maximum simulation steps. Each projectile type has its own power value and a shared gravity multiplier, matching the Java Modrinth PTP physics (arrow-style `Position → Drag → Accel` and throwable-style `Accel → Drag → Position` ticking). Origin can be switched between eye/crosshair and hand/muzzle with adjustable forward/right/down hand offsets.

Block hits are highlighted with a configurable outline box, and entity hits with an optional entity box. The preview is drawn only in single-player worlds.

## System Requirements

- Android 9 or newer
- 64-bit ARM device (`arm64-v8a`)
- [LeviLauncher](https://github.com/LiteLDev/LeviLaunchroid)
- A Minecraft Bedrock version supported by the TrajectoryPreview release you are using

## Configuration

Settings are stored in the mod's LeviLauncher directory as `config/config.json` (default `/sdcard/games/TrajectoryPreview/config.json`) and can be changed live from LeviLauncher's mod menu. Only the **Projectile Trajectory** module is written under the `Modules` object.

## Development Setup

Requirements: Android NDK r28c, xmake, Python 3.

Build for Android ARM64:

```sh
xmake f -y -p android -a arm64-v8a -m release --ndk=/path/to/android-ndk-r28c --ndk_sdkver=28 --ndk_stdcxx=c++_shared
xmake -r -y
```

The release build produces `libTrajectoryPreview.so` and `TrajectoryPreview.mcmod` in the xmake target directory. The package includes a root `manifest.json` generated from `include/bettertools/Version.hpp` (the internal `bettertools` include path and namespace are kept for source compatibility with the original codebase).

Releases are built automatically: pushing a `v*` tag runs the [release workflow](.github/workflows/release.yml), which builds `TrajectoryPreview.mcmod` and attaches it to the GitHub release. The tag must match `version` in [`lip.toml`](lip.toml).

Public C++20 headers are still available under `include/bettertools/` (`bettertools::Name`, `bettertools::Version`, and the `TrajectoryPreview_GetApi` entry point in `libTrajectoryPreview.so`).

## Usage Guidelines

Do not use LeviLauncher or TrajectoryPreview to violate Mojang or Microsoft's user agreements.

**Disclaimer:** The authors and contributors of TrajectoryPreview and LeviLauncher are not responsible for bans, damages, or issues arising from the use of this software. Use it at your own risk and in accordance with Minecraft's terms of service.

## Credits & Acknowledgements

TrajectoryPreview is maintained, packaged, and released by **VENOM P2 GM** from this repository. It is based on [BetterTools](https://github.com/VENOM-P2-GM/BetterTools), continuing the project originally credited to [RadiantByte](https://github.com/RadiantByte) (via [QYCottage/BedrockTools](https://github.com/QYCottage/BedrockTools)). The Projectile Trajectory module is a Bedrock port of the Java [Projectile Trajectory Preview (PTP)](https://modrinth.com/mod/ptp) mod by maDU59_.

Special thanks to [dreamguxiang](https://github.com/dreamguxiang) for helping make the original mod possible.

Built for [LeviLauncher](https://github.com/LiteLDev/LeviLaunchroid).

## Contact

Discord: [discord.gg/rMgdpTFFVg](https://discord.gg/rMgdpTFFVg)

**Report issues:** [open an issue](https://github.com/VENOM-P2-GM/TrajectoryPreview/issues) in this repository.

## License

TrajectoryPreview is licensed under the [MIT License](LICENSE).
