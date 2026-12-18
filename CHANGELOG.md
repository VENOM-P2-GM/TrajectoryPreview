# Changelog

All notable changes to TrajectoryPreview are documented here.

## [0.2.0] - 2026-12-18

### Added

- Initial standalone TrajectoryPreview Android package, ARM64 build metadata, `.mcmod` packaging, lip metadata, and release workflow.
- Copied `projectiletrajectory.cpp` and `projectiletrajectory.hpp` from BetterTools PR #22, branch `arena/237555ac-bettertools`.
- Added the shared `blockoutline_geometry.hpp` and `HitboxGeometry.hpp` headers required by the trajectory renderer.
- Registered only `ProjectileTrajectoryModule`; the template's BetterF3 HUD module and its tests are not included.
- Renamed the package, library, exported API, configuration directory, and release assets to TrajectoryPreview while retaining the internal `bettertools` runtime namespace for source compatibility.
