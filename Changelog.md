This is the changelog for the **next stable release**. The [[changelog for the development branch|Changelog (bleed)]] can be found separately.  Additionally, changes from earlier releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Development Branch**
-------------------------

- Fixed not all Lua errors being displayed in in-game menu. [[#22717⁠](https://github.com/OpenRA/OpenRA/pull/22717 "Fix missing ErrorMessage assignment")]
- Fixed typos in DamageNotifier and update rule names. [[#22643](https://github.com/OpenRA/OpenRA/pull/22643 "Fix typos in DamageNotifier and update rule names")]
- Fixed invalid packets crashing the player clients. [[#22751](https://github.com/OpenRA/OpenRA/pull/22751 "Log disconnected player orders rather than crash")]
- Fixed crashes in `ordos07` `cnc64gdi01` and `fort-lonestar`. [[#22693](https://github.com/OpenRA/OpenRA/pull/22693 "Fix IdleHunt crash in D2k ordos-07")]
- Fixed lag spikes and freezes in Red Alert mission `exodus`. [[#22701](https://github.com/OpenRA/OpenRA/pull/22701 "Fix recursive YakAttack in Exodus")]
- Fixed at the start of a CnC mission build tabs being disabled. [[#22729](https://github.com/OpenRA/OpenRA/pull/22729 "Fix CnC producers with blocked tabs in missions")]
- Fixed in Dune 2000 harvesters and mcv's being unable to crush infantry. [[#22680](https://github.com/OpenRA/OpenRA/pull/22680 "Fix Harvester and Mcv cannot crush infantry.")]
- Fixed Dune 2000 sandworms in missions not attacking certain factions. [[#22732](https://github.com/OpenRA/OpenRA/pull/22732 "Fix pacifist sandworms")]
- Fixed some combat tanks in Dune 2000 campaign not crushing. [[#22764](https://github.com/OpenRA/OpenRA/pull/22764 "Add more D2k campaign script annotations")]
- Fixed in Dune 2000 campaign not intedded amount of units being used for defense. [[#22692](https://github.com/OpenRA/OpenRA/pull/22692 "Use D2k defender count")]
- Fixed GDI victory music playing in NOD missions `eviction-notice`, `nod10a`, `nod10b` and `the-tiberium-strain`. [[#22700](https://github.com/OpenRA/OpenRA/pull/22700 "Fix GDI victory music on Nod missions")]
- Fixed settings documentation printing field names instead of values [[#22712](https://github.com/OpenRA/OpenRA/pull/22712 "Fix documentation printing field names instead of values")]
- Fixed base providers on map edges not providing buildable area. [[#22690](https://github.com/OpenRA/OpenRA/pull/22690 "Fix place building on the map edge")]
- Fixed a possible crash when generating maps with hidden map previews. [[#22755](https://github.com/OpenRA/OpenRA/pull/22755 "Fix Map.Save throwing when there are multiple staged map files")]
- Updated macos github runner. [[#22711](https://github.com/OpenRA/OpenRA/pull/22711 "Update macOS runner to 15")]

**Playtest 20261026**
-------------------------

- Fixed a crash when joining a multiplayer lobby with a non-downloaded map selected. [[#22632](https://github.com/OpenRA/OpenRA/pull/22632 "Disable lobby UI that requires map ruleset if ruleset is not available.")]
- Fixed a crash in replays and game saves with bots. [[#22661](https://github.com/OpenRA/OpenRA/pull/22661 "Fix resolve of DefenseCenter in BaseBuilderBotModule.")]
- Fixed game save/load tooltips drawing behind the window in game. [[#22644](https://github.com/OpenRA/OpenRA/pull/22644 "Fix game save/load tooltips drawing behind the window + empty player name.")]
- Fixed a warning repeating in Dune 2000 missions `harkonnen-6a` and `harkonnen-6b`. [[#22650](https://github.com/OpenRA/OpenRA/pull/22650 "Fix repeating message in harkonnen missions 6a and 6b")]
- Fixed Dune 2000 mission `ordos-06b` preview. [[#22630](https://github.com/OpenRA/OpenRA/pull/22630 "Fix map preview on ordos-06b")]
- Added support for interpreting immutable arrays to Lua API. [[#22660](https://github.com/OpenRA/OpenRA/pull/22660 "Add support for immutable arrays when documenting the Lua API")]
- Fixed `RemoveEditorSelectionLayerPropertie` update rule. [[#22640](https://github.com/OpenRA/OpenRA/pull/22640/changes "Remove EditorSelectionLayer entirely in its update rule")]
- Fixed update rule `RemoveBuildingInfoAllowPlacementOnResources` prematurely failing. [[#22641](https://github.com/OpenRA/OpenRA/pull/22641 "Run RemoveBuildingInfoAllowPlacementOnResources last in its update path")]

**Playtest 20261011**
-------------------------

**General improvements**

- Fixed attack move sometimes ignoring unit attack preferences. [[#22471](https://github.com/OpenRA/OpenRA/pull/22471 "Fix autotarget ignoring target validity")]
- Added username/password login for the forums account. [[#22324](https://github.com/OpenRA/OpenRA/pull/22324 "Move forum account linking to Settings menu.")]
- Added order state cancellation when releasing `shift` after queueing an order. [[#22243](https://github.com/OpenRA/OpenRA/pull/22243 "Added check to cancel order state when releasing shift after queueing")]
- Fixed fuzzy edges when using `Furthest` zoom on low-DPI displays. [[#22528](https://github.com/OpenRA/OpenRA/pull/22528 "Round viewport rendering to integer (screen-space) pixels.")]
- Added game window size presets. [[#22428](https://github.com/OpenRA/OpenRA/pull/22428 "Add a drop-down in Settings > Display to quickly fill the two 'Window size' fields with resolutions presets.")]
- Overhauled game save and load interfaces. [[#22368](https://github.com/OpenRA/OpenRA/pull/22368 "Enhance the Load Game and Save Game UIs"), [#22476](https://github.com/OpenRA/OpenRA/pull/22476 "Fix Load Game faction filter showing internal names instead of display names")]
- Added Game QuickSave hotkey. [[#22457](https://github.com/OpenRA/OpenRA/pull/22457 "Implemented quicksave hotkey")]
- Fixed units in missions sometimes getting stuck on immovable actors. [[#22599](https://github.com/OpenRA/OpenRA/pull/22599 "Fix scripted Move/AttackMove being blocked by immobile actors.")]
- Added a hotkey to disable game UI. [[#21999](https://github.com/OpenRA/OpenRA/pull/21999 "Add a hotkey for disabling the User Interface")]
- Adjusted map preview to show team number instead of player spawn letter. [[#22511](https://github.com/OpenRA/OpenRA/pull/22511 "MapPreviewWidget: show team number instead of spawn letter on map preview when spawn and team are both selected.")]
- Added extra information to map spawn tooltips. [[#22596](https://github.com/OpenRA/OpenRA/pull/22596 "Spawn selector tooltip: show spawn letter next to team number")]
- Added options for hiding map previews and player spawns. [[#22465](https://github.com/OpenRA/OpenRA/pull/22465 "Add options for hiding map previews")]
- Fixed map generator default option for checkboxes being inverted. [[#22536](https://github.com/OpenRA/OpenRA/pull/22536 "Fix boolean map generator option inverted defaults")]
- Fixed map generator not saving settings correctly and improved handling of incorrect settings. [[#22524](https://github.com/OpenRA/OpenRA/pull/22524 "Defer map generator options-to-parameters compilation until generation.")]
- Map generator improvements. [[#22395](https://github.com/OpenRA/OpenRA/pull/22395 "Fix sand cliffs misplacement in D2K map generator"), [#22435](https://github.com/OpenRA/OpenRA/pull/22435 "Reduce spawn resource bias for RA and CnC RMGs"), [#22474](https://github.com/OpenRA/OpenRA/pull/22474 "Limit map generator option scroll panels to 10 items."), [#22479](https://github.com/OpenRA/OpenRA/pull/22479 "Show appropriate error for incompatible generated maps"), [#22559](https://github.com/OpenRA/OpenRA/pull/22559 "Validate stored or untrusted map generator options")]
- Fixed replays in maximum speed skipping rendering frames. [[#22526](https://github.com/OpenRA/OpenRA/pull/22526 "Revert Avoid occasional 'busy wait' for next render time in main loop")]
- Fixed FPS after when replay ends. [[#22582](https://github.com/OpenRA/OpenRA/pull/22582 "Restore FPS when replay ends.")]
- Fixed APM updating for defeated players. [[#22443](https://github.com/OpenRA/OpenRA/pull/22443 "Fix APM for non-playing players")]
- Fixed server-side map pools. [[#22516](https://github.com/OpenRA/OpenRA/pull/22516 "Fix FormatValue for FrozenSet<string> inputs.")]
- Fixed screen drift after ScreenShaker effects expires. [[#22349](https://github.com/OpenRA/OpenRA/pull/22349 "Fix screen drift after ScreenShaker effects expire")]
- Fixed AI aircraft being unable to properly rearm ammo, and improved survivability. [[#22373](https://github.com/OpenRA/OpenRA/pull/22373 "Fix bot aircraft unable to load ammo")]
- Improved AI defence placement. [[#22371](https://github.com/OpenRA/OpenRA/pull/22371 "Fix bot defence failed to place")]
- Fixed an issue with harvester docking [[#22525](https://github.com/OpenRA/OpenRA/pull/22525 "Docking: use forward path search (1->N) when finding closest dock")]
- Fixed harvesters getting stuck in narrow paths around refineries. [[#22487](https://github.com/OpenRA/OpenRA/pull/22487 "Fix units not moving aside to avoid deadlocks.")]
- Fixed Map Editor sometimes generating player factions in the wrong order. [[#22627](https://github.com/OpenRA/OpenRA/pull/22627 "Preserve player definition order in MapPlayers")]
- Fixed actor selection in Map Editor not prioritising from actor center. [[#22424](https://github.com/OpenRA/OpenRA/pull/22424 "Fix selection priority being from top left")]
- Performance improvements. [[#22300](https://github.com/OpenRA/OpenRA/pull/22300 "Speedup pixel processing."), [#22498](https://github.com/OpenRA/OpenRA/pull/22498 "RenderUtil, RotateQuadInto, avoid array allocation."), [#22581](https://github.com/OpenRA/OpenRA/pull/22581 "Restore normal blend mode after drawing."),[#22319](https://github.com/OpenRA/OpenRA/pull/22319 "Rewrite trigonometry functions for maximum speed."), [#22427](https://github.com/OpenRA/OpenRA/pull/22427 "Allow to batch render interleaved blend modes"), [#22564](https://github.com/OpenRA/OpenRA/pull/22564 "Add texture subdata uploads"), [#22557](https://github.com/OpenRA/OpenRA/pull/22557 "In MiniYaml.FromLines, use GetAlternateLookup to avoid string allocations."), [#22556](https://github.com/OpenRA/OpenRA/pull/22556 "Move to float2 and float3 to Vector2 and Vector3"), [#22569](https://github.com/OpenRA/OpenRA/pull/22569 "Color hash is nonesense"), [#22570](https://github.com/OpenRA/OpenRA/pull/22570 "No need for a Color Func"), [#22572](https://github.com/OpenRA/OpenRA/pull/22572 "Use BitOperations intrinsic for power of two functions"), [#22573](https://github.com/OpenRA/OpenRA/pull/22573), [#22574](https://github.com/OpenRA/OpenRA/pull/22574), [#22577](https://github.com/OpenRA/OpenRA/pull/22577 "Use SIMD color"), [22575](https://github.com/OpenRA/OpenRA/pull/22575 "Optimize the Radar Tick method"), [#22584](https://github.com/OpenRA/OpenRA/pull/22584 "Parse from spans, not strings."), [#22594](https://github.com/OpenRA/OpenRA/pull/22594 "Fix flush invalidating blend spans")]
- Fixed dropdowns not closing when opening the ingame menu. [[#22380](https://github.com/OpenRA/OpenRA/pull/22380 "Make sure open dropdowns are closed when opening the ingame menu #22380")]
- Fixed reset settings panel showing translation placeholders. [[#22562](https://github.com/OpenRA/OpenRA/pull/22562 "Translate settings panel title in reset confirmation dialog - #22562")]
- Fixed Steam files not being detected on certain linux disributions. [[#22475](https://github.com/OpenRA/OpenRA/pull/22475 "Fix location of Steam directory on GNU/Linux")]
- Added `EnableDiscordService` toggle to advanced settings. [[#22513](https://github.com/OpenRA/OpenRA/pull/22513 "Add EnableDiscordService toggle to settings")]

**Red Alert**

- Added Chronosphere idle animation. [[#22392](https://github.com/OpenRA/OpenRA/pull/22392 "Add Chronosphere idle animation")]
- Fixed a desync with Sonar support power. [[#22623](https://github.com/OpenRA/OpenRA/pull/22623 "Fix Sonar Pulse multiplayer shroud desync")]
- Fixed mines revealing their owner in RA missions. [[#22440](https://github.com/OpenRA/OpenRA/pull/22440 "Hide owner row of campaign mines")]
- Adjustemented `Infiltration` to make it less confusing. [[#22351](https://github.com/OpenRA/OpenRA/pull/22351 "Add lab guard player, minor fixes to Infiltration")]
- Adjusted `allies-06b` difficulty. [[#22358](https://github.com/OpenRA/OpenRA/pull/22358 "Adjust allies-06b difficulty")]
- Added missing events in `soviet-07`. [[#22354](https://github.com/OpenRA/OpenRA/pull/22354 "Add missing soviet-07 events and reorganize")]
- Adjusted the difficulty of `allies-07` and added missing events. [[#22355](https://github.com/OpenRA/OpenRA/pull/22355 "Adjust allies-07 difficulty, add missing events")]
- Adjusted `allies-5 a-c` to have deliberate tanya shouts. [[#22353](https://github.com/OpenRA/OpenRA/pull/22353 "Shuffle, pad allies-05abc Tanya speeches")]
- Fixed RA mission `Shock Therapy` unit spawns and civilian objectives. [[#22352](https://github.com/OpenRA/OpenRA/pull/22352 "Fix Shock Therapy spawns and civilian objective")]
- Fixed RA1 map importer incorrectly placing STEK. [[#22350](https://github.com/OpenRA/OpenRA/pull/22350 "Add STEK offset to RA1 importer")]

**Dune 2000**

- Adjusted official map pool: [[#22417](https://github.com/OpenRA/OpenRA/pull/22417 "Map pool update 2026")]
   - Added TournamentSpice
   - Added ButterflyRocks
   - Updated Source
   - Deleted Jacaratu
- Adjusted terrain types to better match vanilla. [[#22393](https://github.com/OpenRA/OpenRA/pull/22393 "Arrakis tileset fixes/adjustments")]
- Adjusted terrain speed modifiers to match the original D2K. [[#22397](https://github.com/OpenRA/OpenRA/pull/22397 "Fix D2k terrain speed modifiers")]
- Dune 2000 Balance Adjustments: [[#22415](https://github.com/OpenRA/OpenRA/pull/22415 "D2k fixes and balance feedback")]
  - Fixed wrong area of effect on heavy machine gun.
  - Fixed wrong sell value on spice refinery.
  - Fixed wrong Adjacent in `RequiresBuildableArea` for concrete from 3 to 2
  - Fixed sound weapon not triggering infantry prone.
  - Fixed missing animation in exploding siege tanks.
  - Set explosive debris area of effect damage to 2 cells.
  - Removed force fire targetting ground from missile tank.
  - Removed gas leaks from Deviator husk.
  - Increased Trike sight from 5.5 to 6 cells.
  - Increased Raider, Stealth Raider: sight from from 5.5 to 5.75 cells
  - Increased Trike cost from 300$ to 375$
  - Reduced Raider cost from 330$ to 325$
  - Reduced Stealth Raider cost from 400$ to 350$
  - Reduced Quad cost from 400$ to 350$
  - Increased Trooper range from 3c870 ti 3c624.
  - Decreased Siege tank 155mm weapon reload time from 105 to 90.
  - Siege hitpoints increased from 11500 to 12000.
  - Changed missile tank projectile inaccuracy regardless of range.
  - Reduced Devastator cost from $1200 to $1050.
  - Decreased Deviator hit points from 12500 to 12000.
  - Decreased light factory:
    - cost from 600$ to 500$
    - build time from 390 to 355
  - Decreased Barracks HP from 32000 to 30000.
  - Reducedd Deviator sight from 6 to 5.75 cells.
  - Reducedd siege tank, missile tank sight from 6c756 to 6c256.
  - Increased Harkonnen combat tank hit points from 28500 to 29000.
  - Reduced combat tanks sight from 5c756 to 5c512.
  - 80mm tank projectile damaged reduced from 2800 to 2700.
  - Decreased Atreides tank range from 5c112 to 5c0.
  - Reduced Harkonnen tank speed penalty when damaged from 25 % to 20 %.
  - Play notification "Building lost" to old owner when building is captured by engineer.
  - Increased barracks upgrade building time: from 260 to 700.
  - Increased light upgrade building time: from 330 to 800
  - Increased heavy upgrade building time: from 600 to 900
  - Increased High-tech upgrade building time: from 937 to 1100
  - Changed build time reduction per additional factory from 100, 66, 50 to 100, 75, 50.
  - Increased vehicles and tanks speed on concrete from 100 to 110.
  - Adjusted D2K terrain speed modifiers to match the original D2K. [[#22397](https://github.com/OpenRA/OpenRA/pull/22397 "Fix D2k terrain speed modifiers")]
  - Fixed Spice Harvester and MCV not using wheeled locomotor. [[#22485](https://github.com/OpenRA/OpenRA/pull/22485 "Fix wrong locomotor on harvester and mcv")]
- Improved AI crush target selection in missions. [[#22445](https://github.com/OpenRA/OpenRA/pull/22445 "Fix target selection in crush logic")]
- Added mission `Atreides 6a` [[#21889](https://github.com/OpenRA/OpenRA/pull/21889 "Add misssion atreides-6a")]
- Added mission `Atreides 6b` [[#21895](https://github.com/OpenRA/OpenRA/pull/21895 "Add mission Atreides-6b"), [#22591](https://github.com/OpenRA/OpenRA/pull/22591 "Fix duplicated keys")]
- Added mission `Atreides 07` [[#22374](https://github.com/OpenRA/OpenRA/pull/22374 "Add Mission Atreides-07")]
- Added mission `Atreides 08` [[#22388](https://github.com/OpenRA/OpenRA/pull/22388 "Add mission Atreides-08")]
- Added mission `Atreides 9a` [[#22378](https://github.com/OpenRA/OpenRA/pull/22378 "Add Mission Atreides-9a")]
- Added mission `Atreides 9b` [[#22385](https://github.com/OpenRA/OpenRA/pull/22385 "Add mission Atreides-9b")]
- Added mission `Ordos 06b` [[#22429](https://github.com/OpenRA/OpenRA/pull/22429 "Mission Ordos 06b")]
- Added mission `Ordos 07` [[#22446](https://github.com/OpenRA/OpenRA/pull/22446 "Mission ordos 07")]
- Added mission `Ordos 08` [[#22450](https://github.com/OpenRA/OpenRA/pull/22450 "Mission ordos 08"), [#22592](https://github.com/OpenRA/OpenRA/pull/22592 "Fix ordos 8 title")]
- Added mission `Ordos 09a` [[#22451](https://github.com/OpenRA/OpenRA/pull/22451 "Mission ordos 09a")]
- Added mission `Ordos 09b` [[#22452](https://github.com/OpenRA/OpenRA/pull/22452 "Mission Ordos 09b")]
- Fixed saboteur in mission `Harkonnen 8` not choosing a new target. [[#22413](https://github.com/OpenRA/OpenRA/pull/22413 "Fix potential Saboteur stuck in mission Harkonnen 8")]
- Fixed `Harkonnen 8` Atreides talking after death. [[#22396](https://github.com/OpenRA/OpenRA/pull/22396 "Fixes in mission Harkonnen 8")]
- Fixed reinforcements in `Harkonnen 07` on hard being too plentiful. [[#22389](https://github.com/OpenRA/OpenRA/pull/22389 "Fix wrong reinforcements in Harkonnen 07 mission")]
- Fixed AI airstrike attacking even after airstrike provider was captured in Harkonnen missions. [[#22403](https://github.com/OpenRA/OpenRA/pull/22403 "Fix Airstrike AI logic in D2k missions")]
- Fixed thumper sometimes crashing the game. [[#22532](https://github.com/OpenRA/OpenRA/pull/22532 "Fix a crash when worm is on top of target")]
- Fixed a crash in `Ordos 4` and `Ordos 5`. [[#22394](https://github.com/OpenRA/OpenRA/pull/22394 "Fix crash in missions Ordos 4 and 5")]
- Fixed a crash in `Harkonnen 03a` and `03b` [[#22391](https://github.com/OpenRA/OpenRA/pull/22391 "Fix crash in mission Harkonnen 03a and 03b")]
- Fixed a crash in `Harkonnen 04`. [[#22423](https://github.com/OpenRA/OpenRA/pull/22423 "Fix potencial crash in Harkonnen 04 mission")]
- Fixed a crash in `Harkonnen 9a` [[#22362](https://github.com/OpenRA/OpenRA/pull/22362 "Fix crash in D2k Harkonnen mission 9a")]
- Fixed in missions units sometimes getting stuck. [[#22442](https://github.com/OpenRA/OpenRA/pull/22442 "Mission AI - stop hunt function after some time inside defence perimenter routine")]
- Fixed D2K enyclopedia mistakes. [[#22357](https://github.com/OpenRA/OpenRA/pull/22357 "Trim D2k repair pad text from factory upgrade")]

**Engine and Modding**
- Added `OnSupportPowerActivated` lua trigger. [[#22616](https://github.com/OpenRA/OpenRA/pull/22616 "Add OnSupportPowerActivated lua trigger.")]
- Reworked Cheats menu and commands. [[#22399](https://github.com/OpenRA/OpenRA/pull/22399 "Debug cheats enhancements")]
- Added Tiberian Sun Map Generator. [[#22192](https://github.com/OpenRA/OpenRA/pull/22192 "Add Tiberian Sun Map Generator"), [#22434](https://github.com/OpenRA/OpenRA/pull/22434 "Add \"Ramp Edge Fix\" LAT definitions for TS RMG")]
- Fixed Tiberium Sun minimap not covering cells outside of the playable area. [[#22610](https://github.com/OpenRA/OpenRA/pull/22610 "Cover radar cells outside projected map bounds")]
- Fixed `BulkProductionQueue` delivery not being instant when the using fast build dev toggle. [[#22386](https://github.com/OpenRA/OpenRA/pull/22386 "D2K mod: Make the starport delivery instant when the \"Instant build speed\" deb…")]
- Fixed `PayUpFront` production not having accurate production bars. [[#22514](https://github.com/OpenRA/OpenRA/pull/22514 "Use time instead of cost to calculate progress bars")]
- Fixed subterranean units getting damaged by veins. [[#22421](https://github.com/OpenRA/OpenRA/pull/22421 "Fix vein affects subterrain units")]
- Fixed a crash when a content source does not exist. [[#22510](https://github.com/OpenRA/OpenRA/pull/22510 "Fix crash in CopySourceAction")]
- Fixed smudges not getting removed on destroyed bridges. [[#22418](https://github.com/OpenRA/OpenRA/pull/22418 "Remove smudges when the terrain changes.")]
- Added an option to hide map generator options in the lobby. [[#22473](https://github.com/OpenRA/OpenRA/pull/22473 "Hide some map generator options in map chooser")]
- Fixed default stance for computer-controlled actors in the map editor. [[#22439](https://github.com/OpenRA/OpenRA/pull/22439 "Show default stance for bot units in editor")]
- Fixed outdated trait documentation. [[#22356](https://github.com/OpenRA/OpenRA/pull/22356 "Fix mentions of LaysTerrain & MPStartUnits")]
- Fixed DateTime unit tests. [[#22343](https://github.com/OpenRA/OpenRA/pull/22343 "FieldLoaderTest DateTime fix.")]
- Adjusted fluent keys. [[#22493](https://github.com/OpenRA/OpenRA/pull/22493 "Chrome: decouple Fluent string for main menu title from credits tab button")]
- Hardened order parsing. [[#22612](https://github.com/OpenRA/OpenRA/pull/22612 "Reject oversized actor reference counts in orders")]
- Hardened multiplayer lobby command parsing. [[#22613](https://github.com/OpenRA/OpenRA/pull/22613 "Contain malformed lobby command errors"), [#22614](https://github.com/OpenRA/OpenRA/pull/22614 "Reject lobby order frames before game start")]
- Made Map Editor Path Tiler restrictions looser. [[#22375](https://github.com/OpenRA/OpenRA/pull/22375 "Constrain Path Tiler's automatic start and end directions based on type"), [#22408](https://github.com/OpenRA/OpenRA/pull/22408 "Allow end point deviation in Path Tiler tool")]
- Trait changes:
   - Removed `Immobile` requirement from Trait `ChangesTerrain`. [[#22369](https://github.com/OpenRA/OpenRA/pull/22369 "ChangesTerrain trait: remove requirement on Immobile and limit affected terrain types")]
   - Added property `TerrainTypes` to trait `ChangesTerrain`. [[#22369](https://github.com/OpenRA/OpenRA/pull/22369 "ChangesTerrain trait: remove requirement on Immobile and limit affected terrain types")]

**Packaging/Runtimes**
- Updated to .NET 10. [[#22505](https://github.com/OpenRA/OpenRA/pull/22505 "Fix Unix system dependency installation"), [#22163](https://github.com/OpenRA/OpenRA/pull/22163 "Upgrade to .NET 10.0")]
- Added support and package installers for Windows on Arm. [[#22538](https://github.com/OpenRA/OpenRA/pull/22538 "Build on ARM for Windows"), [#22540](https://github.com/OpenRA/OpenRA/pull/22540 "Package ARM for Windows"), [#22617](https://github.com/OpenRA/OpenRA/pull/22617 "Fix OpenRA.WindowsLauncher build on ARM")]
- Added package aarch64 appimages. [[#22590](https://github.com/OpenRA/OpenRA/pull/22590 "Package aarch64 appimages")]
- Improved AppImages metadata for app image previews. [[#22618](https://github.com/OpenRA/OpenRA/pull/22618 "Package AppStream metadata with AppImages.")]
- Improved compression of macOS disk images. [[#22433](https://github.com/OpenRA/OpenRA/pull/22433 "Improve macos packaging")]
- Removed project root directory from exception file paths. [[#22431](https://github.com/OpenRA/OpenRA/pull/22431 "Don't use build environment paths in the final build")]
- Fixed Windows signing workflow uploading unsigned exes. [[#22628](https://github.com/OpenRA/OpenRA/pull/22628 "Fix unsigned .exe getting uploaded")]

**Playtest 20260222**
-------------------------

**General improvements**

- Improved the smoothness of start game transition. [[#21799](https://github.com/OpenRA/OpenRA/pull/21799 "Improve the first frames of a match starting")]
- Improved map scrolling behaviour. [[#21988](https://github.com/OpenRA/OpenRA/pull/21988 "Add smooth scrolling"), [#21989](https://github.com/OpenRA/OpenRA/pull/21989 "Add smooth minimap to world movement"), [#22057](https://github.com/OpenRA/OpenRA/pull/22057 "Add smooth shellmap movement"), [#22223](https://github.com/OpenRA/OpenRA/pull/22223 "Fix PauseShellmap not pausing"), [#22264](https://github.com/OpenRA/OpenRA/pull/22264 "Fix viewport zoom repositioning ignoring map bounds"), [#22268](https://github.com/OpenRA/OpenRA/pull/22268 "Account for fractional offsets in world-px to view-px conversion."), [#22269](https://github.com/OpenRA/OpenRA/pull/22269 "Fix animations having wrong offsets"), [#22276](https://github.com/OpenRA/OpenRA/pull/22276 "Make sure trimmed frames never have floating point offset frames")]
- Added new "Other RTS" mouse input mode. [[#22144](https://github.com/OpenRA/OpenRA/pull/22144 "Add mouse control style to match other, non-C&C, RTS games")]
- Fixed mouse double-click cancelling various order modes. [[#22144](https://github.com/OpenRA/OpenRA/pull/22144 "Add mouse control style to match other, non-C&C, RTS games")]
- Moved settings around to make more sense. [[#22253](https://github.com/OpenRA/OpenRA/pull/22253 "Gameplay settings")]
- Improved pathfinding accuracy over small distances. [[#21901](https://github.com/OpenRA/OpenRA/pull/21901 "When pathing, prefer optimal paths over short distances.")]
- Fixed units continuing to follow unattackable targets. [[#21636](https://github.com/OpenRA/OpenRA/pull/21636 "Avoid unit continuing to follow the unattackable target around #21636"), [#22054](https://github.com/OpenRA/OpenRA/pull/22054/ "Fix aircraft failing to reload")]
- Fixed a rare desync in the pathfinder when playing against AI. [[#22301](https://github.com/OpenRA/OpenRA/pull/22301 "Fix a desync in HierarchicalPathFinder.")]
- Added silent notifications when your units are attacked. [[#21884](https://github.com/OpenRA/OpenRA/pull/21884 "Notify when units attacked")]
- Added procedural map generator to skirmish game modes. [[#21855](https://github.com/OpenRA/OpenRA/pull/21855 "Add Generate Map tab to the lobby map chooser."), [#21975](https://github.com/OpenRA/OpenRA/pull/21975 "Refine lobby map generation logic"), [#22159](https://github.com/OpenRA/OpenRA/pull/22159 "Fixed up lobby map generator"), [#22254](https://github.com/OpenRA/OpenRA/pull/22254 "Save map generation args in replays/saves instead of full map."), [#22279](https://github.com/OpenRA/OpenRA/pull/22279 "Fixes handling of unselecting game saves"), [#22284](https://github.com/OpenRA/OpenRA/pull/22284 "Fix map generation timeouts on dedicated servers.")]
- Performance improvements. [[#21758](https://github.com/OpenRA/OpenRA/pull/21758 "Some improvements for SpatiallyPartitioned."), [#21843](https://github.com/OpenRA/OpenRA/pull/21843 "MiniYaml.From* methods support deferred execution."), [#21759](https://github.com/OpenRA/OpenRA/pull/21759 "Initialise VertexBuffers immediately"), [#21861](https://github.com/OpenRA/OpenRA/pull/21861 "Change Map.MapSize from int2 to Size."), [#21729](https://github.com/OpenRA/OpenRA/pull/21729 "Improve HD sheet creation"), [#21954](https://github.com/OpenRA/OpenRA/pull/21954 "DensePathGraph, only traverse layers if enabl…"), [#21961](https://github.com/OpenRA/OpenRA/pull/21961 "TraitContainer, use span to iterate actors and traits."), [#21885](https://github.com/OpenRA/OpenRA/pull/21885 "Remove redundant world checks"), [#21867](https://github.com/OpenRA/OpenRA/pull/21867 "Reduce memory allocations"), [#22009](https://github.com/OpenRA/OpenRA/pull/22009 "Significantly improve actor placement speeds"), [#21953](https://github.com/OpenRA/OpenRA/pull/21953 "Avoid occasional 'busy wait' for next render time in main loop."), [#22123](https://github.com/OpenRA/OpenRA/pull/22123 "Make map grid immutable"), [#22188](https://github.com/OpenRA/OpenRA/pull/22188 "Remove Exts.Enum<T>"), [#22202](https://github.com/OpenRA/OpenRA/pull/22202 "Improve audio parsing performance."), [#22168](https://github.com/OpenRA/OpenRA/pull/22168 "Add FieldLoader/Saver support for ImmutableArray, FrozenSet, FrozenDictionary"), [#22222](https://github.com/OpenRA/OpenRA/pull/22222 "Fix invalid cast."), [#22226](https://github.com/OpenRA/OpenRA/pull/22226 "Freeze non-mutable readonly static dictionaries."), [#22228](https://github.com/OpenRA/OpenRA/pull/22228 "Amortize allocations when sorting renderables."), [#22233](https://github.com/OpenRA/OpenRA/pull/22233 "Reduce allocations in main game loop."), [#22234](https://github.com/OpenRA/OpenRA/pull/22234 "Stopped syncing IsTraitPaused/Disabled"), [#22242](https://github.com/OpenRA/OpenRA/pull/22242 "Fix usage of MapGeneratorMultiChoiceOption.Default"), [#22237](https://github.com/OpenRA/OpenRA/pull/22237 "Tweaks for map generator performance."), [#22283](https://github.com/OpenRA/OpenRA/pull/22283 "Fix tileset templates to appear in the map editor in their order in YAML."), [#22297](https://github.com/OpenRA/OpenRA/pull/22297 "Rewrite PNG parsing for minimal allocations"), [#2234](https://github.com/OpenRA/OpenRA/pull/22341 "CellLayer, use span.")]
- Added auto-save capabilities for singleplayer. [[#21693](https://github.com/OpenRA/OpenRA/pull/21693 "Initial support for AutoSave for #21555"), [#22310](https://github.com/OpenRA/OpenRA/pull/22310 "Move load and save notifications to transient")]
- Added scroll bars to graphs in observer mode. [[#21966](https://github.com/OpenRA/OpenRA/pull/21966 "ScrollableLineGraphWidget")]
- Improved the behavior of centering to player base in observer mode. [[#22292](https://github.com/OpenRA/OpenRA/pull/22292 "Improves observer camera focus fallback when the player's (or bot's) Construction Yard is destroyed")]
- Added OpenRA Account tooltip to multiplayer lobby chat messages. [[#22322](https://github.com/OpenRA/OpenRA/pull/22322 "Add registered player tooltip to lobby chat names.")]
- Fixed longer player names not being truncated. [[#22118](https://github.com/OpenRA/OpenRA/pull/22118 "Truncate less of the player name, add a tooltip"), [#22271](https://github.com/OpenRA/OpenRA/pull/22271 "Fix d2k crash when opening menu with spectators")]
- Improved map preview loading. [[#21868](https://github.com/OpenRA/OpenRA/pull/21868 "Prevent remote map searches overwriting local or generated state.")]
- Fixed lobby option UI misbehaving when maps become unavailable. [[#22153](https://github.com/OpenRA/OpenRA/pull/22153 "Fix lobby option handling when unknown maps become available.")]
- Fixed skirmish lobby failing if you were faster than the server could prepare the game for you. [[#22251](https://github.com/OpenRA/OpenRA/pull/22251 "Fix force start crash")]
- Fixed menu effects not applying to health bars and other UI overlays [[#22274](https://github.com/OpenRA/OpenRA/pull/22274 "Fix menu effects ignoring annotations")]
- Fixed cancel notification not playing when production gets cancelled by loss of prerequisites. [[#21991](https://github.com/OpenRA/OpenRA/pull/21991 "Notify player when an unbuildable item is cancelled.")]
- Fixed bot Rush squad stealing units from other squads. [[#22035](https://github.com/OpenRA/OpenRA/pull/22035 "Avoid AI add other squad unit to Rush squad")]
- Fixed bot Protection squad stealing units from other squads. [[#22036](https://github.com/OpenRA/OpenRA/pull/22036 "Protection squad use idle unit instead of unit around conyard "), [#22162](https://github.com/OpenRA/OpenRA/pull/22162 "Fix suqadmanager crashing on ProtectOwn")]
- Fixed refunds being counted as income in statistics panel. [[#22037](https://github.com/OpenRA/OpenRA/pull/22037 "Don't count refunds as income and deduct them from expenses.")]
- Fixed bots failing to repair structures. [[#22207](https://github.com/OpenRA/OpenRA/pull/22207 "Allow bot repairs all buildings.")]
- Fixed AI being unable to construct tech structures when given infinite cash. [[#22196](https://github.com/OpenRA/OpenRA/pull/22196 "Fix AI only builds production line with enough cash (simpler)")]
- Improved bot aircraft threat avoidance. [[#22040](https://github.com/OpenRA/OpenRA/pull/22040 "Fix Airstate indice and use map bounds"), [#22136](https://github.com/OpenRA/OpenRA/pull/22136 "Airstate danger avoidance: check the aircraft nearest target actor")]
- Fixed Itch integration overwriting player name when no Itch service exists in introduction prompt. [[#22212](https://github.com/OpenRA/OpenRA/pull/22212 "Fix Itch integration overwriting player name when no itch service exists")]
- Fixed several rare crashes where aircraft were ordered to land again. [[#22249](https://github.com/OpenRA/OpenRA/pull/22249 "Fix crash when Land activity runs on an already-landed aircraft.")]
- Fixed a rare crash when a shroud creator changes owner. [[#22191](https://github.com/OpenRA/OpenRA/pull/22191 "Revert \"In RemoveCellsFromPlayerShroud, don't call RemoveSource unless required.\"")]
- Fixed button order in game save and load browsers. [[#21912](https://github.com/OpenRA/OpenRA/pull/21912 "Fix button order in save browser.")]
- Fixed certain dropdowns being able to be offscreen in certain screen resolutions. [[#22325](https://github.com/OpenRA/OpenRA/pull/22325 "Shift Color Picker panel left if it would extend beyond the right edge of the screen")]
- Fixed scripted support powers not activating the building's animation. [[#21969](https://github.com/OpenRA/OpenRA/pull/21969 "Use support sequences for scripted powers")]
- Translation support. [[#21876](https://github.com/OpenRA/OpenRA/pull/21876 "Replace Tileset id with Environment name (and expose to Fluent)"), [#21891](https://github.com/OpenRA/OpenRA/pull/21891 "Rewrite CheckFluentReferences lint check"), [#22158](https://github.com/OpenRA/OpenRA/pull/22158 "Fix client fluent messages being resolved by the server"), [#21526](https://github.com/OpenRA/OpenRA/pull/21526 "Expose mission briefings to localisation"), [#21829](https://github.com/OpenRA/OpenRA/pull/21829 "Localise DummyBo"), [#22304](https://github.com/OpenRA/OpenRA/pull/22304 "Deduplicate observer translation strings"), [#22311](https://github.com/OpenRA/OpenRA/pull/22311 "Deduplicate ingame player fluent strings")]
- Removed map save dialog when creating a new map. [[#21777](https://github.com/OpenRA/OpenRA/pull/21777 "Remove save dialog when creating a new map.")]
- Removed default hotkey binding for relationship colors. [[#22044](https://github.com/OpenRA/OpenRA/pull/22044 "Remove default hotkey binding for relationship colors")]
- Removed pinging master server in skirmish games. [[#22052](https://github.com/OpenRA/OpenRA/pull/22052 "Don't ping the master server in skirmish")]
- Added exceptions logs for dedicated servers. [[#22048](https://github.com/OpenRA/OpenRA/pull/22048 "Log exceptions for dedicated servers")]

**Red Alert**

- Added the Counterstrike's `Proving Grounds` mission. [[#21894](https://github.com/OpenRA/OpenRA/pull/21894 "Add Proving Grounds mission (RA, scu31ea)")]
- Fixed Minelayer not getting experience when mines kill enemies. [[#21291](https://github.com/OpenRA/OpenRA/pull/21291 "Give XP to minelayer")]
- Added civilian idle sequences. [[#21782](https://github.com/OpenRA/OpenRA/pull/21782/ "Add civilian idle sequences")]
- Added explosion effects to bridge destruction. [[#21783](https://github.com/OpenRA/OpenRA/pull/21783 "Add explosion effects to RA bridges")]
- Added prolonged animations to smoke and fire. [[#21441](https://github.com/OpenRA/OpenRA/pull/21441 "Damaged buildings VFX for D2k + WithDamageOverlay refactor")]
- Fixed smoke playing reverse animation when dissapearing. [[#21441](https://github.com/OpenRA/OpenRA/pull/21441 "Damaged buildings VFX for D2k + WithDamageOverlay refactor")]
- Fixed spies being able to disguise as themselves. [[#21632](https://github.com/OpenRA/OpenRA/pull/21632 "Don't allow actors to disguise themselves as themselves")]
- Added sophisticated base expansion behaviour to bots. [[#22116](https://github.com/OpenRA/OpenRA/pull/22116 "AI MCV Expansion: MORE accurate expansion")]
- Polished `Situation Critical` mission. [[#22130](https://github.com/OpenRA/OpenRA/pull/22130 "Add grace period & polish to Situation Critical")]
- Added missing campaigns bots to missions. [[#21803](https://github.com/OpenRA/OpenRA/pull/21803 "Add missing campaign bots")]
- Fixed a crash in `Fall of Greece 1`. [[#21923](https://github.com/OpenRA/OpenRA/pull/21923 "Add IsDead checks to Fall of Greece 1")]
- Fixed AI in `allies-08` targeting the tech center instead of power plants on easy/normal difficulty. [[#21970](https://github.com/OpenRA/OpenRA/pull/21970 "allies-08ab: Remove tech center as bomber target")]
- Fixed typo in `soviet-04b` mission description. [[#21908](https://github.com/OpenRA/OpenRA/pull/21908 "Fix typo in soviet 04b mission description")]
- Adjusted the map `Europe` to reduce the chance of AI building naval in impossible spots. [[#21940](https://github.com/OpenRA/OpenRA/pull/21940 "Add 2 obstacles to europe to help AI")]

**Tiberian Dawn**

- Added `The Tiberium Strain` mission. [[#21784](https://github.com/OpenRA/OpenRA/pull/21784 "Add The Tiberium Strain (CnC, scb31ea)")]
- Added civilian idle sequences. [[#21782](https://github.com/OpenRA/OpenRA/pull/21782/ "Add civilian idle sequences")]
- Added attack move to civilians. [[#21781](https://github.com/OpenRA/OpenRA/pull/21781 "Add AutoTarget & Selectable to CnC civilians")]
- Added prolonged animations to smoke and fire. [[#21441](https://github.com/OpenRA/OpenRA/pull/21441 "Damaged buildings VFX for D2k + WithDamageOverlay refactor")]
- Fixed smoke playing reverse animation when dissapearing. [[#21441](https://github.com/OpenRA/OpenRA/pull/21441 "Damaged buildings VFX for D2k + WithDamageOverlay refactor")]
- Added sophisticated base expansion behaviour to bots. [[#22116](https://github.com/OpenRA/OpenRA/pull/22116 "AI MCV Expansion: MORE accurate expansion")]
- Fixed FMV player in mission browser not covering over mission options. [[#22247](https://github.com/OpenRA/OpenRA/pull/22247 "Engine fixes to support new content chooser.")]
- Removed the Jungle tileset: [[#21824](https://github.com/OpenRA/OpenRA/pull/21824 "Remove TD Jungle tileset.")]
   - Removed Master of the Jungle book 2v2
   - Removed Media Control 2v2
   - Removed Tropical Expanse 2v2
   - Removed Botany 2v2
   - Removed Jungle Conflict 3v3
   - Removed Tiberian Falls 4v4
- Added maps: [[#22227](https://github.com/OpenRA/OpenRA/pull/22227 "Update TD map pool")]
   - Blue Winter 1995 by J MegaTank 1v1
   - Dead in Motion by Psydev 1v1
   - Heroic Warriors by J MegaTank 2v2
   - Kane's Revenge by J MegaTank 2v2
   - Desert 3 Wayz by Master, 010010, MegaTank 3v3
   - Fortresses II Remastered by Insert Name 3v3
   - Renegades by The Echo of Damnation 3v3
   - Triarchs Axiom by The Echo of Damnation 3v3
   - Valley of Gold by Irnub,MegaTank,Master 6v6
   - MegaOutdoorTrails by CRLF/MegaTank/Master 7v7
- Updated maps: [[#22227](https://github.com/OpenRA/OpenRA/pull/22227 "Update TD map pool"), [#22308](https://github.com/OpenRA/OpenRA/pull/22308 "Update TD map African Gambit.")]
   - CrackPoint
   - Desert Mandarins
   - Manufacturing Consent
   - Pirates & Emperors
   - Tiberium Forest
   - Tiberium Rift
   - WarZoneX
   - Fight Win Prevail
   - African Gambit
- Fixed typos in `nod07a` and `nod08a` mission descriptions. [[#21949](https://github.com/OpenRA/OpenRA/pull/21949 "Fix 07a mission description"), [#21951](https://github.com/OpenRA/OpenRA/pull/21951 "Fix typo in NOD08a mission description")]
- Fixed encyclopedia typos. [[#21971](https://github.com/OpenRA/OpenRA/pull/21971 "Fixes #21920 - Typo fix")]
- Updated encyclopedia images. [[#22239](https://github.com/OpenRA/OpenRA/pull/22239 "Revise several TD encyclopedia images.")]
- Unified rules with TDHD. [[#21816](https://github.com/OpenRA/OpenRA/pull/21816 "Unify default TD rules with TDHD"), [#21825](https://github.com/OpenRA/OpenRA/pull/21825 "Remove redundant rtib sprites")]
- Made tile MiniYaml ID's consistent with tileset ids. [[#21700](https://github.com/OpenRA/OpenRA/pull/21700 "Fix tileset MiniYaml keys to be consistent with Ids")]
- Fixed an incorrect tile definition in the WINTER tileset. [[#21836](https://github.com/OpenRA/OpenRA/pull/21836 "Fix incorrect tile definition")]

**Dune 2000**
- Added batches to D2k Starport. [[#21424](https://github.com/OpenRA/OpenRA/pull/21424 "D2k Starport"), [#21985](https://github.com/OpenRA/OpenRA/pull/21985 "Fix atreides-05 frigate reinforcement"), [#22133](https://github.com/OpenRA/OpenRA/pull/22133 "fix harkonnen logo")]
- Updated sonic tank spread damage to match the vanilla balance. [[#21432](https://github.com/OpenRA/OpenRA/pull/21432 "SonicBlast projectile")]
- Added a new sonic tank projectile that better matches the vanilla visuals. [[#21817](https://github.com/OpenRA/OpenRA/pull/21817 "Implement sonic blast rendering effect."), [#21817](https://github.com/OpenRA/OpenRA/pull/21817 "Implement sonic blast rendering effect.")]
- Adjusted Trike muzzle animations to better match the original. [[#21900](https://github.com/OpenRA/OpenRA/pull/21900 "Fix trike stuck")
- Improved the centering of the footprint cursor when placing structures. [[#21827](https://github.com/OpenRA/OpenRA/pull/21827 "Fix PBOG offset not accounting for zoom.")]
- Added Thumpers now synchronizing their deployment when selected together. [[#21690](https://github.com/OpenRA/OpenRA/pull/21690 "Add smart deploy")]
- Fixed units being picked up by Carryalls after they no longer require transport. [[#21821](https://github.com/OpenRA/OpenRA/pull/21821 "Fix units being picked up when they no longer want it"), [#22250](https://github.com/OpenRA/OpenRA/pull/22250 "Fix Carryalls attempting to deliver units that they aren't carrying.")]
- Added missing campaigns bots to `ordos-06a`. [[#21803](https://github.com/OpenRA/OpenRA/pull/21803 "Add missing campaign bots")]
- Added damaged effects to structures. [[#21441](https://github.com/OpenRA/OpenRA/pull/21441 "Damaged buildings VFX for D2k + WithDamageOverlay refactor")]
- Added sound effects for Ornibombs, Devastator meltdowns and Saboteurs. [[#21834](https://github.com/OpenRA/OpenRA/pull/21834 "Add SoundFX for Ornibomb, Devastator meltdown and Saboteur")]
- Fixed smoke not re-appearing on vehicles after getting damaged again. [[#21902](https://github.com/OpenRA/OpenRA/pull/21902 "Add ResetOnDamaged to FloatingSpriteEmitter")]
- Adjusted campaign balance for the new balance patch. [[#21878](https://github.com/OpenRA/OpenRA/pull/21878 "Adjust Dune 2000 missions difficulty")]
- Balance patch: [[#21930](https://github.com/OpenRA/OpenRA/pull/21930 "D2k balance patch 2025"), [#22129](https://github.com/OpenRA/OpenRA/pull/22129 "Fix extra prereq for D2k pad/MCV in missions"), [#22131](https://github.com/OpenRA/OpenRA/pull/22131 "Fix typos in encyclopedia")]
    - Removed RevealOnFire from all units.
    - New Starting unit option: MCV + Carryall.
    - Added Carryall into light and heavy support unit mix.
    - Building repair step from 500 to 300 per step.
    - Construction yard: power from 30 to 50.
    - Wind trap: Hp from 30000 to 28000.
    - Barracks: BuildDuration from 268 to 290. Cost from 225$ to 300$, Power from -30 to -50.
    - Refinery: Armor type from heavy to building.
    - Light factory: BuildDuration from 321 to 390. Cost from 500$ to 600$. Power from -125 to -100.
    - Heavy factory: cost from 1000$ to 1200$.
    - Outpost: RevealsShroud from 5c768 to 11c0. Detect Cloaked withing 6c0 radius. Power from -125 to -75.
    - Repair pad doesn’t require heavy upgrade as prerequisite.
    - Upgrade Build Durations: Barrack Upgrade from 208 to 260, light.upgrade from 268 to 330, heavy.upgrade from 468 to 600.
    - Medium Turret: Hp from 27000 to 24000. BuildDuration from 268 to 310. Detected clock from 1c768 to 4c768. Armor type from heavy to wall. Range from 5c0 to 6c0. Armor modifiers: None from 30 to 65, Wood from 60 to 80, Heavy from 80 to 30.
    - Rocket turret: HP from 30000 to 27000. BuildDuration from 312 to 380. Detected clock from 1c768 to 4c768. Armor type from heavy to wall. Range from 5c512 to 7c0. Range limit from 7c614 to 10c0. Armor modifiers: Wood from 65 to 55, Light from 90 to 80.
    - Wall cost from 20$ to 100$.
    - Infantry prone damage reduction from 50% to 20%.
    - Carryall: Cost from 1100$ to 1000$. Speed from 144 to 170. Idle speed 115. IdleTurn: 5. HP from 48000 to 20000.
    - Light infantry: Range from 2c512 to 3c112, Spread from 480 to 512. Armor modifiers: None from 110 to 115, Wood from 75 to 65, Light from 40 to 35, Heavy from 18 to 13, Harvester from 25 to 23.
    - Trooper: Cost from 90$ to 100$. BuildDuration from 85 to 124. Range from 3c0 to 3c870. Inaccuracy from 140 to 130. Spread from 1c0 to 870. Armor modifiers: None from 15 to 10, Wood from 45 to 55, Harvester from 50 to 60.
    - Sardaukar: M_LMG range from 3c512 to 4c0, M_HMG: Range from 3c512 to 4c0.
    - Grenadier: Range from 4c0 to 4c225. Spread from 2c0 to 1c512.
    - Engineer: BuildDuration from 125 to 150.
    - MCV prerequisite doesn’t require heavy factory upgrade.
    - Trike: RevealsShroud from 4c768 to 5c512. range from 3c0 to 3870.
    - Raider: HP from 10000 to 9200. BuildDuration from 225 to 255. Cost from 350$ to 330$.
    - Stealth Raider: BuildDuration 225 to 275.
    - Quad: Range from 3c512 to 4c225. Reload delay from 30 to 50. Burst from 1 to 2. Armor modifiers: Wall from 100 to 70, Harvester: from 50 to 55.
    - Atreides combat tank: HP from 21000 to 22000. Range from 4c0 to 5c112. Damage from 2700 to 2800.
    - Harkonnen combat tank: HP from 27000 to 28500. Range from 4c0 to 4c624. Damage from 2700 to 2800.
    - Ordos combat tank: HP from from 18000 to 19000. Range from 4c0 to 4c624. Damage from 2700 to 2800. Reload from 45 to 44.
    - Siege tank: Cost from 700$ to 800$. Build Duration from 375 to 475. HP from 12000 to 11500. Speed from 43 to 40. Explode when killed. Range from 5c512 to 6c900. Reload from 80 to 105. Versus wall armor from 100 to 70. Spread from 2c0 to 1c800. Damage vs none armor from 125 to 100.
    - Missile tank: speed from 64 to 60. Range from 6c0 to 7c900. Armor modifiers:, Wood from 65 to 55, Light from 90 to 80.
    - Sonic Tank: Cost from 1000 to 1100$. Range from 5c0 to 6c0.
    - Devastator: cost from 1050$ to 1200$. Spread 1c0 to 1c225. Self destruct cannot be triggered when devastator is captured by Deviator. RevealsShroud 4c768 to 5c512 Self destruction time from 240 to 150.
    - Deviator: HP from 11000 to 12500. RevealsShroud from 5c512 to 6c0. Captured units are no longer automatically targeted by the former allies. They are targeted only when captured unit attack first. Add gas leaks from deviator husk, that can capture units within 1 cell radius. Gas leaks disappears when husk is destroyed. Husk can be targeted by enemy without force fire. Self destruct spread from 3c0 to 6c0. Self destruct destroy resource in 5 cell radius.
   - Deathhand support power: can kill any building/defenses (expect cy) in 6x6 cells.
   - Airstrike support power: can kill any building/defenses (expect cy) in 7x3 cells
   - Saboteur support power: replaced temporary cloak with a permanent one. Add self destruction option that detonates a plasma explosion weapon with 6c0 radius effect. When a building/vehicle is demolished the plasma explosion is applied. Does not use prone.
   - Fremen support power: Spawn 5 Fremens instead of 2.

**Map Editor**
- Added procedural map generator. [[#21637](https://github.com/OpenRA/OpenRA/pull/21637 "Add experimental RA procedural map generator"), [#21702](https://github.com/OpenRA/OpenRA/pull/21702 "Add CnC map generator support"), [#21965](https://github.com/OpenRA/OpenRA/pull/21965 "Add D2K random map generator")]
- Added path auto-tiling tool. [[#21904](https://github.com/OpenRA/OpenRA/pull/21904 "Add path auto-tiling tool to map editor"), [#21917](https://github.com/OpenRA/OpenRA/pull/21917 "Add additional MultiBrush segments for RA and CnC"), [#21939](https://github.com/OpenRA/OpenRA/pull/21939 "Remove empty Path Tiling Tool dropdown tooltips"), [#21929](https://github.com/OpenRA/OpenRA/pull/21929 "Fix Path Tiling tool rally confusion and crash"), [#21934](https://github.com/OpenRA/OpenRA/pull/21934 "Add pathtiling tool into d2k"), [#21978](https://github.com/OpenRA/OpenRA/pull/21978 "Improve editor path tool"), [#22015](https://github.com/OpenRA/OpenRA/pull/22015 "Fix tile path dropdown overflow when there are many choices."), [#22016](https://github.com/OpenRA/OpenRA/pull/22016 "Remove Inner types from various MultiBrush segments"), [#22017](https://github.com/OpenRA/OpenRA/pull/22017 "Adjust point sequences for RA beach segments"), [#22209](https://github.com/OpenRA/OpenRA/pull/22209 "Fix templete palette overwrites not working")]
- Replaced top-of-the-screen labelled buttons with glyphs. (copy, paste, undo, redo) [[#22305]("Replace labels on Map Editor buttons by glyphs (copy, paste, undo, redo)")]
- Improved tool previews. [[#21905](https://github.com/OpenRA/OpenRA/pull/21905 "Preview clipboard when copy-pasting in the map editor"), [#21914](https://github.com/OpenRA/OpenRA/pull/21914 "Small Editor improvement"), [#21913](https://github.com/OpenRA/OpenRA/pull/21913 "Improve editor resource brush"), [#22010](https://github.com/OpenRA/OpenRA/pull/22010 "Fix TS copy-paste")]
- Improved history display. [[#22043](https://github.com/OpenRA/OpenRA/pull/22043 "Refer to editor marker tiles by their color."), [#22175](https://github.com/OpenRA/OpenRA/pull/22175 "Make copy paste message more accurate"), [#22265](https://github.com/OpenRA/OpenRA/pull/22265 "Fix empty move commands being commited")]
- Fixed resources being copy/pasted onto invalid terrain. [[#22176](https://github.com/OpenRA/OpenRA/pull/22176 "Fix illegal resources being placed by pasting")]
- Added the ability to edit script tags. [[#21977](https://github.com/OpenRA/OpenRA/pull/21977 "Add script tags to map editor actor properties")]
- Fixed large sprites not being properly scalled in the sidebar. [[#22055](https://github.com/OpenRA/OpenRA/pull/22055 "Fix editor scalling")]
- Fixed UI glitch when specifying an invalid actor id. [[#22267](https://github.com/OpenRA/OpenRA/pull/22267 "Fixup actor edit panel")]

**Engine and Modding**
- Added procedural map generator. [[#21704](https://github.com/OpenRA/OpenRA/pull/21704 "Fix map generator failures due to broken TilingPath edge extension"), [#21707](https://github.com/OpenRA/OpenRA/pull/21707 "Fix an out-of-bounds CellLayer access in RaMapGenerator"), [#21705](https://github.com/OpenRA/OpenRA/pull/21705 "Generate more elaborate roads"), [#21717](https://github.com/OpenRA/OpenRA/pull/21717 "Fix bounding of circle drawing in CellLayerUtils"), [#21718](https://github.com/OpenRA/OpenRA/pull/21718 "Remove floating points from map generation"), [#21727](https://github.com/OpenRA/OpenRA/pull/21727 "Fix overflow when calculating array quantile index"), [#21728](https://github.com/OpenRA/OpenRA/pull/21728 "Fix illegal ore rings popping up around spawns in generated maps"), [#21721](https://github.com/OpenRA/OpenRA/pull/21721 "Refine map generator spawn placement rules"), [#21737](https://github.com/OpenRA/OpenRA/pull/21737 "Yield focus for map generator text settings"), [#21739](https://github.com/OpenRA/OpenRA/pull/21739 "Add decorative civilian buildings to random maps"), [#21744](https://github.com/OpenRA/OpenRA/pull/21744 "Add tooltips to some map generator settings"), [#21773](https://github.com/OpenRA/OpenRA/pull/21773 "Adjust map generator API"), [#21808](https://github.com/OpenRA/OpenRA/pull/21808 "Fix CnC generated map oceans becoming debris-filled"), [#21849](https://github.com/OpenRA/OpenRA/pull/21849 "Rewrite map generator settings UI logic."), [#21845](https://github.com/OpenRA/OpenRA/pull/21845 "Support relaxed end points in TilingPath"), [#21850](https://github.com/OpenRA/OpenRA/pull/21850 "Simplify map generator Player and Symmetry options"), [#21846](https://github.com/OpenRA/OpenRA/pull/21846 "Use MultiBrush as the input and output of TilingPath"), [#21847](https://github.com/OpenRA/OpenRA/pull/21847 "Add map-generated beaches to more CnC tilesets"), [#21865](https://github.com/OpenRA/OpenRA/pull/21865 "Improve map-generated roads for awkward symmetries"), [#21863](https://github.com/OpenRA/OpenRA/pull/21863 "Skip dropdowns that have no valid options."), [#21859](https://github.com/OpenRA/OpenRA/pull/21859 "Split IMapGeneratorInfo into core backend and editor frontend."), [#21869](https://github.com/OpenRA/OpenRA/pull/21869 "Require map generators to specify valid tilesets."), [#21870](https://github.com/OpenRA/OpenRA/pull/21870 "Move map installed check to LobbyLogic."), [#21871](https://github.com/OpenRA/OpenRA/pull/21871 "Dynamically populate map chooser tabs."), [#21882](https://github.com/OpenRA/OpenRA/pull/21882 "Fix resource calculation in map generator"), [#21860](https://github.com/OpenRA/OpenRA/pull/21860 "Fix invalid CachedTransform uses of MapPreview."), [#21877](https://github.com/OpenRA/OpenRA/pull/21877 "Polish map generator settings."), [#21922](https://github.com/OpenRA/OpenRA/pull/21922 "Support PickAny templates in MultiBrushes"), [#21928](https://github.com/OpenRA/OpenRA/pull/21928 "Convert Direction.cs to enums and extensions"), [#21932](https://github.com/OpenRA/OpenRA/pull/21932 "Check for and fix non-unit MultiBrush segment steps"), [#21935](https://github.com/OpenRA/OpenRA/pull/21935 "Avoid denoising unbiased resources in map generator"), [#21938](https://github.com/OpenRA/OpenRA/pull/21926 "Fix copy-paste editor crash for RectangularIsometric"), [#21924](https://github.com/OpenRA/OpenRA/pull/21924 "Respect MultiBrush weights when path tiling"), [#21926](https://github.com/OpenRA/OpenRA/pull/21926 "Fix TilingPath bugs affecting non-RA/CnC mods"), [#21957](https://github.com/OpenRA/OpenRA/pull/21957 "Refactor ExperimentalMapGenerator into reusable methods"), [#22024](https://github.com/OpenRA/OpenRA/pull/22024 "Optimize Terraformer.PartitionPath"), [#22018](https://github.com/OpenRA/OpenRA/pull/22018 "Add watercliff support to ExperimentalMapGenerator"), [#22008](https://github.com/OpenRA/OpenRA/pull/22008 "Reduce MersenneTwister memory allocation
"), [#22166](https://github.com/OpenRA/OpenRA/pull/22166 "Fix rare PointsChirality infinite loop"), [#22167](https://github.com/OpenRA/OpenRA/pull/22167 "Relax TilingPath constraints on segments that don't make immediate progress"), [#22169](https://github.com/OpenRA/OpenRA/pull/22169 "Fix Path Tiler UI positioning for RectangularIsometric"), [#22172](https://github.com/OpenRA/OpenRA/pull/22172 "Improve MultiBrush collection shorthands"), [#22173](https://github.com/OpenRA/OpenRA/pull/22173 "Fix various map generator bounds and size related issues"), [#22171](https://github.com/OpenRA/OpenRA/pull/22171 "Create coordinate system conversion wrapper around Mirror"), [#22170](https://github.com/OpenRA/OpenRA/pull/22170 "Add basic Path Tiling for TS"), [#22273](https://github.com/OpenRA/OpenRA/pull/22273 "Add \"Plots\" terrain type for RA and CnC map generation"), [#22288](https://github.com/OpenRA/OpenRA/pull/22288 "Place map generator spawns more intuitively"), [#22293](https://github.com/OpenRA/OpenRA/pull/22293 "Rename \"Experimental\" map generator to \"Classic\""), [#22339](https://github.com/OpenRA/OpenRA/pull/22339 "Polish map related error messages")]
- Moved `TileSize` definition from `MapGrid` to terrain info. [[#21822](https://github.com/OpenRA/OpenRA/pull/21816 "Move TileSize definition to terrain info.")]
- Added the option for maps to set a limit on the size of the viewport. [[#21624](https://github.com/OpenRA/OpenRA/pull/21624 "Allow maps to override the player viewport size.")]
- Added code completion comments to the mod-defined `.lua` scripts. [[#21741](https://github.com/OpenRA/OpenRA/pull/21741 "Annotate campaign.lua")]
- Added `actor-map` debug overlay for testing actor influence. [[#22124](https://github.com/OpenRA/OpenRA/pull/22124 "Add ActorMapOverlay")]
- Added a minimal iso9660 package reader. [[#22215](https://github.com/OpenRA/OpenRA/pull/22215 "Add a minimal iso9660 package reader #22215")]
- Added world tick to PerfDebug panel. [[#22263](https://github.com/OpenRA/OpenRA/pull/22263 "PerfDebugLogic: show world tick in addition to local tick")]
- Added time info and rolling average to PerfGraphWidget. [[#22326](https://github.com/OpenRA/OpenRA/pull/22326 "Collect and show perf sample totals in widget")]
- Added a command history to save debug commands. [[#22344](https://github.com/OpenRA/OpenRA/pull/22344 "Add a \"command history\" to save commands typed in single-player and multiplayer games")]
- Added SDL `TryOpenUrl` API. [[#22247](https://github.com/OpenRA/OpenRA/pull/22247 "Engine fixes to support new content chooser.")]
- Fixed incorrect cell conversion edge cases with isometric terrain. [[#22005](https://github.com/OpenRA/OpenRA/pull/22005 "Fix MPos projection")]
- Change `Bridge` to use adjust terrain, rather than overlaying it. [[#21826](https://github.com/OpenRA/OpenRA/pull/21826 "Use the TerrainRenderer for rendering template-based bridges.")]
- Fixed `FixedColorPalette` not being included in the asset editor. [#21825](https://github.com/OpenRA/OpenRA/pull/21825 "Remove redundant rtib sprites")]
- Fixed issues with MiniYaml merging of removed nodes. [[#21839](https://github.com/OpenRA/OpenRA/pull/21839 "MiniYaml applies removal during merging as well as inheritance.")]
- Fixed `BodyOrientation` not handling `QuantizedFacings: 0`. [[#21842](https://github.com/OpenRA/OpenRA/pull/21842 "Prevent crash when using QuantizedFacings: 0 on BodyOrientation.")]
- Fixed aircraft trying to dock with different dock structures when unavailabe. [[#21854](https://github.com/OpenRA/OpenRA/pull/21854 "Docking: fix aircraft clients trying to dock with different host than expected")]
- Fixed random disappearing of tabs when working with conditional production queues. [[#21906](https://github.com/OpenRA/OpenRA/pull/21906 "missing tabs in production sidebar")]
- Fixed infinite building production failing to notify. [[#21983](https://github.com/OpenRA/OpenRA/pull/21983 "Fixes infinite building production notification bug")]
- Fixed `FireProjectilesOnDeath` projectiles being spawned from underground. [[#21959](https://github.com/OpenRA/OpenRA/pull/21959 "Fix FireProjectilesOnDeath not working for aircraft husks")]
- Fixed `CashTrickler` showing cash ticks when the actor is hidden by a cloak. [[#21687](https://github.com/OpenRA/OpenRA/pull/21687 "Don't show cash trickler when cloaked")]
- Fixed `terrain-geometry` overlay crashing on tall maps. [[#22119](https://github.com/OpenRA/OpenRA/pull/22119 "Fix editor grid overlay height coloring calculation")]
- Fixed build queue spammiing text notifications when sound device is not available. [[#22285](https://github.com/OpenRA/OpenRA/pull/22285 "Fix duplicated text notifications when sound device is not available.")]
- Fixed a potential crash when reading `.mix` files. [[#20042](https://github.com/OpenRA/OpenRA/pull/20042 "Fix possible underflow in BlowfishKeyProvider.LenBigNum()")]
- Fixed a rare crash in LayMines when the minelayer dies. [[#22296](https://github.com/OpenRA/OpenRA/pull/22296 "Fix a crash in LayMines.LayMine INotifyMineLaying")]
- Fixed custom map loading from relative Engine.SupportDir paths. [[#22151](https://github.com/OpenRA/OpenRA/pull/22151 "Fix custom map loading from relative Engine.SupportDir paths.")]
- Mods no longer need to define a `World` actor. [[#21898](https://github.com/OpenRA/OpenRA/pull/21898 "Lint mod content")]
- Made wavreader more robust. [[#21916](https://github.com/OpenRA/OpenRA/pull/21916 "Wavreader robustness #21916")]
- Moved content mod switching to `IFileSystemExternalContent` interface. [[#22214](https://github.com/OpenRA/OpenRA/pull/22214 "Move content mod switching to IFileSystemExternalContent interface.")]
- Unified yaml parsing error messages. [[#22182](https://github.com/OpenRA/OpenRA/pull/22182 "Add tests for FieldLoader and FieldSaver")]
- Implemented modular settings. [[#22219](https://github.com/OpenRA/OpenRA/pull/22219 "Implement modular and mod-specific settings backend.")]
- Reduced coupling between ModData and related classes. [[#22216](https://github.com/OpenRA/OpenRA/pull/22216 "Reduce coupling between ModData and related classes #22216")]
- Trait changes:
   - Added `ViewportHeight` to `MapOptions` trait. [[#21624](https://github.com/OpenRA/OpenRA/pull/21624 "Allow maps to override the player viewport size.")]
   - Added `ZOffset` to `TeslaZap` projectile. [[#21685](https://github.com/OpenRA/OpenRA/pull/21685 "Add z offset to TeslaZap")]
   - Added `SonicBlast` projectile. [[#21432](https://github.com/OpenRA/OpenRA/pull/21432 "SonicBlast projectile")]
   - Added `SonicBlastRenderer` trait. [[#21817](https://github.com/OpenRA/OpenRA/pull/21817 "Implement sonic blast rendering effect.")]
   - Added 'Sound' to `CapturableProgressBlink` trait. [[#21686](https://github.com/OpenRA/OpenRA/pull/21686 "Add sound to capturable blink #21686")]
   - Added `EnterCursorOverrides` property to `DockClientManager` trait. [[#21814](https://github.com/OpenRA/OpenRA/pull/21814 "DockClientManager: enter cursor per DockHost's DockType")]
   - Renamed `BaseAttackNotifier` trait to `DamageNotifier` and added `ValidTargets` and `InvalidTargets` properties. [[#21884](https://github.com/OpenRA/OpenRA/pull/21884 "Notify when units attacked")]
   - Added `DeathTypes` and `MinimumDamage`/`MaximumDamage` to `FireProjectilesOnDeath`. [[#21689](https://github.com/OpenRA/OpenRA/pull/21689 "Add extra configuration to FireProjectilesOnDeath")]
   - Added `Parent` option to property `DamageSource` of trait `FireWarheadOnDeath`. [[#21291](https://github.com/OpenRA/OpenRA/pull/21291 "Give XP to minelayer")]
   - Added `BulkProductionQueue` trait. [[#21424](https://github.com/OpenRA/OpenRA/pull/21424 "D2k Starport")]
   - Added `ProductionBulkAirdrop` trait. [[#21424](https://github.com/OpenRA/OpenRA/pull/21424 "D2k Starport")]
   - Added `BetweenUnloadDelay` property to `Cargo` trait. [[#21424](https://github.com/OpenRA/OpenRA/pull/21424 "D2k Starport")]
   - Removed `AllowPlacementOnResources` property from `Building` trait. [[#21907](https://github.com/OpenRA/OpenRA/pull/21907 "Remove AllowPlacementOnResources in Building and use TerrainTypes only"), [#22000](https://github.com/OpenRA/OpenRA/pull/22000 "Fix the check in AllowResourceAt() method of the ResourceLayer class")]
   - Added `ResetOnDamaged` property to `FloatingSpriteEmitter` trait. [[#21902](https://github.com/OpenRA/OpenRA/pull/21902 "Add ResetOnDamaged to FloatingSpriteEmitter")]
   - Added `SmartDeploy` property to `GrantConditionOnDeploy` trait. [[#21690](https://github.com/OpenRA/OpenRA/pull/21690 "Add smart deploy")]
   - Added `PowerDownBotModule` trait. [[#22045](https://github.com/OpenRA/OpenRA/pull/22045 "Add a simple PowerDownBotModule")]
   - Included `DefaultCach` property value of `PlayerReousrces` trait into `SelectableCash` property. [[#22252](https://github.com/OpenRA/OpenRA/pull/22252 "Fix lobby crash if a map's DefaultCash isn't Selectable.")]
   - Removed `AlwaysVisible` trait. [[#22038](https://github.com/OpenRA/OpenRA/pull/22038 "Remove AlwaysVisible")]
   - Added AI expansions. [[#22116](https://github.com/OpenRA/OpenRA/pull/22116 "AI MCV Expansion: MORE accurate expansion"), [#22132](https://github.com/OpenRA/OpenRA/pull/22132 "Fix bot MCV not persisting when failed to deploy."), [#22145](https://github.com/OpenRA/OpenRA/pull/22145 "Fix McvExpansionManagerBotModule on CheckCurrentLocation mode."), [#22128](https://github.com/OpenRA/OpenRA/pull/22128 "Fix bot traits crashing on missing ResourceMapBotModule"), [#22174](https://github.com/OpenRA/OpenRA/pull/22174 "Increase McvExpansionManagerBotModule enemy base avoidance weight"), [#22204](https://github.com/OpenRA/OpenRA/pull/22204 "Fix the wrong parameter passing on bot's GetNearbyIndicesThreat"), [#22245](https://github.com/OpenRA/OpenRA/pull/22245 "Add cash constrain to bot expansion and build refinery")]
      - Added `McvExpansionManagerBotModule` trait.
      - Added `ResourceMapBotModule` trait.
   - Smarter `BaseBuilderBotModule`. [[#22116](https://github.com/OpenRA/OpenRA/pull/22116 "AI MCV Expansion: MORE accurate expansion"), [#22126](https://github.com/OpenRA/OpenRA/pull/22126 "Fix D2k bots always crash"), [#22134](https://github.com/OpenRA/OpenRA/pull/22134 "Allow Bots to build units in early game"), [#22128](https://github.com/OpenRA/OpenRA/pull/22128 "Fix bot traits crashing on missing ResourceMapBotModule")]
      - Removed `VehiclesFactoryTypes` and `BarracksTypes`.
      - Added `TechTypes`.
      - Added `CheckBestResourceLocationInterval`.
      - Added `SellRefineryInterval`.
      - Added `SellRefineryTooCloseCellDistance`.
      - Added `SellRefineryNoResourceDistance`.
      - Added `MaxRefineryPerIndice`.
      - Added `ExpansionTolerate`.
      - Added `ForceExpansionTolerate`.
   - Smarter `HarvesterBotModule`. [[#22116](https://github.com/OpenRA/OpenRA/pull/22116 "AI MCV Expansion: MORE accurate expansion"), [#22128](https://github.com/OpenRA/OpenRA/pull/22128 "Fix bot traits crashing on missing ResourceMapBotModule")]
      - Added `ScanForLowEffectHarvestersInterval`.
      - Added `ResourceCellsPerHarvester`.
      - Added `InitialHarvesters`.
   - Added `LoopCount` and `InitialDelay` properties to `WithDamageOverlay` trait. [[#21441](https://github.com/OpenRA/OpenRA/pull/21441 "Damaged buildings VFX for D2k + WithDamageOverlay refactor")]
   - Renamed `IdleSequence` property to `StartSequence` of `WithDamageOverlay` trait. [[#21441](https://github.com/OpenRA/OpenRA/pull/21441 "Damaged buildings VFX for D2k + WithDamageOverlay refactor")]
   - Added `ActorMapOverlay` trait. [[#22124](https://github.com/OpenRA/OpenRA/pull/22124 "Add ActorMapOverlay")]
- Lua changes:
   - Added `Trigger.OnBuildingPlaced` lua trigger. [[#22164](https://github.com/OpenRA/OpenRA/pull/22164 "Add OnBuildingPlaced lua trigger.")]

**Packaging**
- Upgraded from .NET 6 and Mono runtimes to .NET 8. [[#21682](https://github.com/OpenRA/OpenRA/pull/21682 "Eradicate ☠ Mono ☠"), [#21703](https://github.com/OpenRA/OpenRA/pull/21703 "Use covariant return types."), [#21683](https://github.com/OpenRA/OpenRA/pull/21683 "Upgrade to .NET 8.0"), [#21994](https://github.com/OpenRA/OpenRA/pull/21994 "Removed msbuild reference from Makefile")]
- Upgraded to C# 12. [[#21749](https://github.com/OpenRA/OpenRA/pull/21749 "Update LangVersion to C# 12.")]
- Update C# style rules. [[#21745](https://github.com/OpenRA/OpenRA/pull/21745 "Enable Net 7 and Net 8 style rules."), [#21755](https://github.com/OpenRA/OpenRA/pull/21755 "Fix CA2024"), [#21757](https://github.com/OpenRA/OpenRA/pull/21757 "Fix RCS1257, RCS1258, RCS1261, RCS1262, RCS1265, RCS1266, RCS1267"), [#21754](https://github.com/OpenRA/OpenRA/pull/21754 "Fix IDE0200"), [#21771](https://github.com/OpenRA/OpenRA/pull/21771 "Show current pan behaviour & zoom modifier in input settings."), [#21772](https://github.com/OpenRA/OpenRA/pull/21772 "Enable collection expressions style rules"), [#21832](https://github.com/OpenRA/OpenRA/pull/21832 "Silence IDE0290."), [#21963](https://github.com/OpenRA/OpenRA/pull/21963 "Fix error IDE0028: Collection initialization can be simplified."), [#22160](https://github.com/OpenRA/OpenRA/pull/22160 "Fix sprite sequence docs failing to lookup property names."), [#22178](https://github.com/OpenRA/OpenRA/pull/22178 "Style fixes (.NET 10 SDK)")]
- Removed FreeBSD packaging. [[#21682](https://github.com/OpenRA/OpenRA/pull/21682 "Eradicate ☠ Mono ☠")]
- Updated SDL to 2.32.10 [[#22315](https://github.com/OpenRA/OpenRA/pull/22315 "Update SDL to 2.32.10 #22315")]
- Improved FlatHub appearance. [[#21765](https://github.com/OpenRA/OpenRA/pull/21765 "Define AppStream brand colors")]
- Reduce dependency on `Newtonsoft.Json`. [[#21967](https://github.com/OpenRA/OpenRA/pull/21967 "Reduce dependency on Newtonsoft.Json"), [#21972](https://github.com/OpenRA/OpenRA/pull/21972 "Drop dependency on Newtonsoft.Json for utility commands"), [#21974](https://github.com/OpenRA/OpenRA/pull/21974 "Removed NewtonSoft.Json dependency in editor marker tiles")]
- CI improvements. [[#21770](https://github.com/OpenRA/OpenRA/pull/21770 "Quiet the chocolatey install")]
- CI updates. [[#21943](https://github.com/OpenRA/OpenRA/pull/21943 "Update Windows server image")]
- Enabled Dependabot. [[#21897](https://github.com/OpenRA/OpenRA/pull/21897 "Enable Dependabot for GitHub Actions")]
- Fixed AppImage build. [[#21968](https://github.com/OpenRA/OpenRA/pull/21968 "Fix AppImage build")]

**Documentation**
- Added links to GitHub source code in the online documentation. [[#21694](https://github.com/OpenRA/OpenRA/pull/21694 "Added link to GH source code to online documentation"), [#21714](https://github.com/OpenRA/OpenRA/pull/21714 "Fix bleed documentation")]
- Fixed resource density not displayed as `Byte` like the map format. [[#21779](https://github.com/OpenRA/OpenRA/pull/21779 "Enforce stricter resource API")]
- Improved documentation scripts. [[#21696](https://github.com/OpenRA/OpenRA/pull/21696 "Improve utility documentation extraction")]
- Shortened trait requirement prefix. [[#22231](https://github.com/OpenRA/OpenRA/pull/22231 "Shorten trait requirement prefix #22231")]
- Reworked PBD reader. [[#21875](https://github.com/OpenRA/OpenRA/pull/21875 "Rework PDB info reading")]

**Utility**
- Added links to the source code to engine documentation. [[#21692](https://github.com/OpenRA/OpenRA/pull/21692 "Add filenames to Trait/Weapon/SpriteSequence docs metadata.")]
- Added fuzzer `--fuzz-map-generator` for map generator testing. [[#21713](https://github.com/OpenRA/OpenRA/pull/21713 "Add fuzzer for map generator testing")]
- Added an `[AUTHOR]` parameter for importing maps that were not created by Westwood Studios. [[#21691](https://github.com/OpenRA/OpenRA/pull/21691)]
- Added colored output for map/mod upgrade rules. [[#21899](https://github.com/OpenRA/OpenRA/pull/21899 "Add colors to utility commands")]
- Added dumping of cursor and tilesets sheets. [[#21719](https://github.com/OpenRA/OpenRA/pull/21719 "Improve dump sheet command")]
- Added the ability to extract translations from a single map to `--extract-yaml-strings`. [[#22161](https://github.com/OpenRA/OpenRA/pull/22161 "Allow to extract translations from a single map")]
- Added a `MockUpdateRule` that can be used to to lint test the update rule mechanism. [[#22022](https://github.com/OpenRA/OpenRA/pull/22022 "Add a lint test for testing update rule yaml loading"), [#22238](https://github.com/OpenRA/OpenRA/pull/22238 "Add line numbers to the mock update rule linter errors")]
- Improved `--check-yaml` robustness against bogus maps. [[#21918](https://github.com/OpenRA/OpenRA/pull/21918 "Improve --check-yaml robustness against bogus maps.")]
- Fixed map `--check-yaml` lint not properly testing custom actors sequences. [[#22306](https://github.com/OpenRA/OpenRA/pull/22306 "Fix sequence lint checks for map-defined actors. ")]
- Fixed `--dump-sequence-sheets` utility command generating empty sheets. [[#21370](https://github.com/OpenRA/OpenRA/pull/21370 "Don't allocate empty sheets"), [#21980](https://github.com/OpenRA/OpenRA/pull/21980 "Avoid DefaultTileCache in interfaces"), [#21981](https://github.com/OpenRA/OpenRA/pull/21981 "Replace ITileCache with IDumpSheetsTerrainInfo.")]
- Fixed references of multiple sequences not allowing for empty definitions. [[#21947](https://github.com/OpenRA/OpenRA/pull/21947 "Allow null sequence arrays")]
- Removed 20210321 update path. [[#21945](https://github.com/OpenRA/OpenRA/pull/21945 "Dispose of old update rules")]
- Removed `OpenRA.Utility(1,1):` prefix for warnings and errors. [[#21946](https://github.com/OpenRA/OpenRA/pull/21946 "Make rules lint utility cleaner")]

**Dedicated Server**
- Added an option to disable advertising on LAN. [[#21950](https://github.com/OpenRA/OpenRA/pull/21950 "Add server setting 'AdvertiseOnLocalNetwork'")]
- Fixed dropped clients sending another order crashing the server. [[#22049](https://github.com/OpenRA/OpenRA/pull/22049 "Fix dropped clients sending another order crashing the server")]