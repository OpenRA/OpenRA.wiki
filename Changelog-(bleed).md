This is the **changelog for the development branch**, not the [the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Development Branch**
-------------------------

**Engine and Modding**
- Added Tiberian Sun Map Generator. [[#22192](https://github.com/OpenRA/OpenRA/pull/22192 "Add Tiberian Sun Map Generator"), [#22434](https://github.com/OpenRA/OpenRA/pull/22434 "Add \"Ramp Edge Fix\" LAT definitions for TS RMG")]
- Added username/password login for the forums account. [[#22324](https://github.com/OpenRA/OpenRA/pull/22324 "Move forum account linking to Settings menu.")]
- Added an option to hide map generator options in the lobby. [[#22473](https://github.com/OpenRA/OpenRA/pull/22473 "Hide some map generator options in map chooser")]
- Fixed subterranean units getting damaged by veins. [[#22421](https://github.com/OpenRA/OpenRA/pull/22421 "Fix vein affects subterrain units")]
- Fixed a crash when a content source does not exist. [[#22510](https://github.com/OpenRA/OpenRA/pull/22510 "Fix crash in CopySourceAction")]
- Fixed APM updating for defeated players. [[#22443](https://github.com/OpenRA/OpenRA/pull/22443 "Fix APM for non-playing players")]
- Fixed smudges not getting removed on destroyed bridges. [[#22418](https://github.com/OpenRA/OpenRA/pull/22418 "Remove smudges when the terrain changes.")]
- Fixed map generator default option for checkboxes being inverted. [[#22536](https://github.com/OpenRA/OpenRA/pull/22536 "Fix boolean map generator option inverted defaults")]
- Performance improvements. [[#22319](https://github.com/OpenRA/OpenRA/pull/22319 "Rewrite trigonometry functions for maximum speed."), [#22427](https://github.com/OpenRA/OpenRA/pull/22427 "Allow to batch render interleaved blend modes"), [#22564](https://github.com/OpenRA/OpenRA/pull/22564 "Add texture subdata uploads"), [#22557](https://github.com/OpenRA/OpenRA/pull/22557 "In MiniYaml.FromLines, use GetAlternateLookup to avoid string allocations."), [#22556](https://github.com/OpenRA/OpenRA/pull/22556 "Move to float2 and float3 to Vector2 and Vector3"), [#22569](https://github.com/OpenRA/OpenRA/pull/22569 "Color hash is nonesense"), [#22570](https://github.com/OpenRA/OpenRA/pull/22570 "No need for a Color Func"), [#22572](https://github.com/OpenRA/OpenRA/pull/22572 "Use BitOperations intrinsic for power of two functions"), [#22573](https://github.com/OpenRA/OpenRA/pull/22573), [#22574](https://github.com/OpenRA/OpenRA/pull/22574), [#22577](https://github.com/OpenRA/OpenRA/pull/22577 "Use SIMD color")]
- Fixed default stance for computer-controlled actors in the map editor. [[#22439](https://github.com/OpenRA/OpenRA/pull/22439 "Show default stance for bot units in editor")]
- Trait changes:
   - Removed `Immobile` requirement from Trait `ChangesTerrain`. [[#22369](https://github.com/OpenRA/OpenRA/pull/22369 "ChangesTerrain trait: remove requirement on Immobile and limit affected terrain types")]
   - Added property `TerrainTypes` to trait `ChangesTerrain`. [[#22369](https://github.com/OpenRA/OpenRA/pull/22369 "ChangesTerrain trait: remove requirement on Immobile and limit affected terrain types")]

**Packaging/Runtimes**
- Updated to .NET 10. [[#22163](https://github.com/OpenRA/OpenRA/pull/22163 "Upgrade to .NET 10.0")]
- Added support and package installers for Windows on Arm. [[#22538](https://github.com/OpenRA/OpenRA/pull/22538 "Build on ARM for Windows"), [#22540](https://github.com/OpenRA/OpenRA/pull/22540 "Package ARM for Windows")]
- Removed project root directory from exception file paths. [[#22431](https://github.com/OpenRA/OpenRA/pull/22431 "Don't use build environment paths in the final build")]
- Improved compression of macOS disk images. [[#22433](https://github.com/OpenRA/OpenRA/pull/22433 "Improve macos packaging")]