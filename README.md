# TrajectoryPreview

TrajectoryPreview is a standalone ARM64 Android mod for Minecraft Bedrock. It registers only the **Projectile Trajectory (PTP)** module and is packaged for LeviLauncher as `TrajectoryPreview.mcmod`.

The module implementation comes from [BetterTools PR #22](https://github.com/VENOM-P2-GM/BetterTools/pull/22), branch `arena/237555ac-bettertools`. The shared geometry headers and the standalone runtime/build structure are included as source files; this repository does not import either source repository's Git history.

## Features

- Projectile trajectory lines for bows, crossbows, tridents, snowballs, eggs, ender pearls, experience bottles, fishing rods, wind charges, and ice balls.
- Configurable trajectory physics, power, gravity, colors, opacity, thickness, animation, and distance fade.
- Optional block-hit and entity-hit highlights.
- Configurable hand/eye origin and muzzle positioning.
- A standalone module registry with no BetterF3 HUD or other BetterTools modules registered.

## Installation

### With lip

```sh
lip install github.com/VENOM-P2-GM/TrajectoryPreview
```

### Manually

1. Disable or remove any older TrajectoryPreview package from LeviLauncher.
2. Download `TrajectoryPreview.mcmod` from the [latest release](https://github.com/VENOM-P2-GM/TrajectoryPreview/releases/latest).
3. Import the package through LeviLauncher's mod manager and enable TrajectoryPreview.
4. Restart LeviLauncher completely, then start Minecraft.
5. Enable **Projectile Trajectory** from the module menu after the world has loaded.

TrajectoryPreview and BetterTools install overlapping native game hooks. Keep only TrajectoryPreview enabled when testing this package.

## Configuration

Configuration uses the original BetterTools-style JSON layout under the mod's LeviLauncher directory:

```text
<TrajectoryPreview mod directory>/config/config.json
```

Only the **Projectile Trajectory** module is written under the `Modules` object. Module settings can also be changed through LeviLauncher's mod menu.

## Building

Requirements:

- xmake
- Android NDK r28c
- Python 3

Build the ARM64 release:

```sh
xmake f -y -p android -a arm64-v8a -m release \
  --ndk=/path/to/android-ndk-r28c \
  --ndk_sdkver=28 --ndk_stdcxx=c++_shared
xmake -r -y
```

Outputs:

```text
build/android/arm64-v8a/release/libTrajectoryPreview.so
build/android/arm64-v8a/release/TrajectoryPreview.mcmod
```

The package contains the native library, icon, and Minecraft font resource. Its manifest is generated from [`include/bettertools/Version.hpp`](include/bettertools/Version.hpp).

## Release

The package metadata is in [`lip.toml`](lip.toml). Push a matching version tag to run the Android build and attach the `.mcmod` asset:

```sh
git tag v0.2.0
git push origin v0.2.0
```

The stable release asset URL will be:

```text
https://github.com/VENOM-P2-GM/TrajectoryPreview/releases/download/v0.2.0/TrajectoryPreview.mcmod
```

Experimental device-testing builds use a suffix and are marked as GitHub prereleases. For example:

```text
https://github.com/VENOM-P2-GM/TrajectoryPreview/releases/download/v0.2.0-test.1/TrajectoryPreview.mcmod
```

These builds are for Android ARM64/Minecraft Bedrock Native validation and must not be treated as stable until a world successfully passes `Loading...`.

## Compatibility

- ARM64 Android devices only
- Android 9 or newer is recommended
- Minecraft Bedrock versions matching the included native signatures
- A game update can require refreshed signatures and offsets

## Credits and license

The trajectory implementation is ported from [BetterTools PR #22](https://github.com/VENOM-P2-GM/BetterTools/pull/22). The runtime, SDK, launcher bridge, and build structure are based on the standalone [BetterF3-Android](https://github.com/VENOM-P2-GM/BetterF3-Android) template; the BetterF3 HUD module itself is not included. Source code is released under the MIT License; see [`LICENSE`](LICENSE).
