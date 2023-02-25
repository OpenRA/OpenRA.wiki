This is the changelog for the **next stable release**. The [[changelog for the development branch|Changelog (bleed)]] can be found separately.  Additionally, changes from earlier releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Next Release**
-------------------------

**General improvements**

* Fix asset browser not picking up assets with non-lowercase extensions. [[#20685](https://github.com/OpenRA/OpenRA/pull/20685 "Make minor AssetBrowser fixes")]
* Changed clicking sounds' `InterruptType` from `Interrupt` to `Overlap`. [[#20686](https://github.com/OpenRA/OpenRA/pull/20686 "Change click sound InterruptType to Overlap")]

**Tiberian Dawn**

* Updated the maps `Matchpoint` and `Tiberium Rift`. [[#20687](https://github.com/OpenRA/OpenRA/pull/20687 "TD Map Pool Update")]

**Engine and Modding**

* Fluent based translation system. [[#20684](https://github.com/OpenRA/OpenRA/pull/20684 "Fixed displayed audio length in the AssetBrowser")]

**Playtest 20230218**
-------------------------

**General improvements**

* Fixed a crash related to pathfinding. [[#20615](https://github.com/OpenRA/OpenRA/pull/20615 "Fix Locomotor cache coherency for disabled or paused mobile actors.")]
* Fixed a crash related to translations. [[#20638](https://github.com/OpenRA/OpenRA/pull/20638 "Fix an NRE in ConnectionLogic and throw an ArgumentException when trying to translate null keys")]
* Fixed a crash related to excessively large order packets. [[#20637](https://github.com/OpenRA/OpenRA/pull/20637 "Reduce impact of max order length checks")]
* Fixed issues with playing videos in the radar widget. [[#20640](https://github.com/OpenRA/OpenRA/pull/20640 "Fix playing videos in the radar widget")]
* Fixed replays not stopping after a desync. [[#20670](https://github.com/OpenRA/OpenRA/pull/20670 "Fix replays continuing after desync
")]

**Red Alert**

* Fixed the descriptions of the parabomb and paradrop support powers. [[#20633](https://github.com/OpenRA/OpenRA/pull/20633 "Fixed RA parabomb/paradrop support power tooltips")]

**Dune 2000**

* Fixed Deviators being able to take over friendly vehicles. [[#20617](https://github.com/OpenRA/OpenRA/pull/20617 "Apply Deviator ChangeOwner warhead only for Enemy and Neutral targets.")]
* Improved some descriptions in the Encyclopedia. [[#20650](https://github.com/OpenRA/OpenRA/pull/20650 "Adjust D2k encyclopedia descriptions for light and heavily armored units")]
* Polished the Encyclopedia [[#20669](https://github.com/OpenRA/OpenRA/pull/20669 "Minor D2k encyclopedia UI polish"), [#20679](https://github.com/OpenRA/OpenRA/pull/20679 "Polish encyclopedia descriptions")]

**Engine and Modding**

* Added a MacOS-specific Utility launcher. [[#20647](https://github.com/OpenRA/OpenRA/pull/20647 "Add MacOS Utility executable")]
* Fixed the map editor not being able to resave .oramap files with subfolders. [[#20620](https://github.com/OpenRA/OpenRA/pull/20620 "Prevent folders from getting replaced with files when renaming zipped maps")]
* Fixed `Capture` Lua command crashing when provided with an invalid target [[#20618](https://github.com/OpenRA/OpenRA/pull/20618 "Add an option to check if an actor can be captured via Lua")]
* Fixed the Makefile check for MacOS architectures. [[#20651](https://github.com/OpenRA/OpenRA/pull/20651 "Fixed Makefile check of MacOS architecture")]

**Packaging**

* Fixed uninstalling on Windows leaving leftover entries in registry. [[#20610](https://github.com/OpenRA/OpenRA/pull/20610 "Fix for Windows uninstaller to remove reg entries from the 64 bit registry")]
* Remove dependency on VCRUNTIME140.dll [[#20662](https://github.com/OpenRA/OpenRA/pull/20662 "Remove dependency on VCRUNTIME140.dll.")]


**Playtest 20230110**
-------------------------

**General improvements**

* Added tooltips to some game settings. [[#20607](https://github.com/OpenRA/OpenRA/pull/20607 "Clarify the wording and explain the meaning of some labels in settings")]
* Fixed audio not working on Linux. [[#20587](https://github.com/OpenRA/OpenRA/pull/20587 "Downgrade OpenAL-soft to 1.10.1 and fix Linux audio backends")]
* Fixed Discord party invites not working. [[#20606](https://github.com/OpenRA/OpenRA/pull/20606 "Fixed Discord party invites being blocked")]
* Refactored internal game loop, OrderManager and netcode. [[#20596](https://github.com/OpenRA/OpenRA/pull/20596 "Remove custom network frame counting from ReplayConnection")]

**Red Alert**

* Removed bogus bridge tiles from the temperate tileset. [[#20604](https://github.com/OpenRA/OpenRA/pull/20604 "Remove bogus bridge tiles from temperate tileset")]

**Dune 2000**

* Fixed engineer being unable to capture repair pads [[#20588](https://github.com/OpenRA/OpenRA/pull/20588 "Specify targetable offsets for the repair pad in Dune 2000")]

**Engine and Modding**

* Added missing update rules for the DomainIndex removal and the ControlGroups addition. [[#20591](https://github.com/OpenRA/OpenRA/pull/20591 "Added missing update rules for DomainIndex removal and ControlGroups addition")]
* Fixed update rules for `BaseBuilderBotModule` and `SquadManagerBotModule`. [[#20593](https://github.com/OpenRA/OpenRA/pull/20593 "Fix update rules UnhardcodeSquadManager and UnhardcodeBaseBuilderBotModule")]
* Improved palette linting support. [[#20608](https://github.com/OpenRA/OpenRA/pull/20608 "Added ITilesetSpecificPaletteInfo for linting")]

**Hotfix 20221224**
-------------------------

**General improvements**

* Fixed map actors not being spawned with the correct owner [[#20579](https://github.com/OpenRA/OpenRA/pull/20579 "Fix map actors not being spawned with the correct owner")]
* Fixed the pseudo-fullscreen window size on macs with a notch. [[#20568](https://github.com/OpenRA/OpenRA/pull/20568 "Fix pseudo-fullscreen window size on macs with a notch.")]

**Playtest 20221223**
-------------------------

**General improvements**

* Fixed carryalls not removing influence on take off [[#20505](https://github.com/OpenRA/OpenRA/pull/20505 "Fix carryables vanishing when another unit is picked up")]
* Fixed the version string not being properly written to error logs. [[#20500](https://github.com/OpenRA/OpenRA/pull/20500 "Remove a stray $ from infront of the version string when writing logs")]
* Fixed double clicks not always being handled properly. [[#20570](https://github.com/OpenRA/OpenRA/pull/20570 "Bubble unhandled double-click events to OnClick.")]
* Fixed contrail end color not always being set properly [[#20563](https://github.com/OpenRA/OpenRA/pull/20563 "Fix contrail using the wrong colors")]
* Fixed actors without existing owners not showing up ingame and in the map editor. [[#20444](https://github.com/OpenRA/OpenRA/pull/20444 "Fixed map editor keeping removed owners on actors")]
* Implement state prediction for server controlled checkboxes. [[#20569](https://github.com/OpenRA/OpenRA/pull/20569 "Implement state prediction for lobby checkboxes.")]
* Refactored pathfinder API. [[#20498](https://github.com/OpenRA/OpenRA/pull/20498 "HPF handles searches from unreachable source cells into cut off areas."), [#20499](https://github.com/OpenRA/OpenRA/pull/20499 "Fix PathFinderOverlay crash when deselecting actor moving along waypoints")]

**Red Alert**

* Fixed mission Siberian Conflict 3 not requiring all soviet forces be destroyed [[#20529](https://github.com/OpenRA/OpenRA/pull/20529 "Misc mission fixes")]
* Fixed mission Soviet 11b requiring all longbows be destroyed [[#20529](https://github.com/OpenRA/OpenRA/pull/20529 "Misc mission fixes")]

**Dune 2000**

* Added the community maps `Side Step 03`, `Sunstroke`, `Spice mesa`, `Source` and `Stone Plateaus`. [[#20524](https://github.com/OpenRA/OpenRA/pull/20524 "Update D2k map pool")]
* Added Carryalls to spectator Economy statistics. [[#20566](https://github.com/OpenRA/OpenRA/pull/20566)]
* Changed TerrainType of tile 9 from Clear to Rough [[#20572](https://github.com/OpenRA/OpenRA/pull/20572 "Change tile 9 to Rough TerrainType")]

**Map Editor**

* Fixed map editor sliders keeping focus after the actor edit dialogue is closed. [[#20513](https://github.com/OpenRA/OpenRA/pull/20513 "Fix map editor sliders stealing focus"), [#20558](https://github.com/OpenRA/OpenRA/pull/20558 "Fix the actor edit panel not always getting closed properly")]

**Engine and Modding**

* Package macOS releases as a universal binary and added support for arm64 non-packaged development builds on both macOS and Linux. [[#20559](https://github.com/OpenRA/OpenRA/pull/20559 "Package macOS releases as a universal binary.")]
* Fixed MiniYaml source locations being lost when merging. [[#20576](https://github.com/OpenRA/OpenRA/pull/20576 "Fix MiniYaml source locations being lost when merging.")]

**Playtest 20221203**
-------------------------

**General improvements**

* Fixed map-player bots not working on dedicated servers. [[#19418](https://github.com/OpenRA/OpenRA/pull/19418 "Fix map-player bots not working on dedicated servers.")]
* Fixed suicides counting as kill in the game score. [[#19625](https://github.com/OpenRA/OpenRA/pull/19625 "Fixed suicides counting as kill in the game score")]
* Fixed player color in the introduction panel not getting applied. [[#19631](https://github.com/OpenRA/OpenRA/pull/19631 "Fixed player color in the introduction panel not getting applied")]
* Fixed custom map previews failing to load on the multiplayer server list. [[#19322](https://github.com/OpenRA/OpenRA/pull/19322 "Limit resource center queries to 50 maps at a time.")]
* Fixed AI trying to order around all air unit types. [[#19758](https://github.com/OpenRA/OpenRA/pull/19758 "Fixed AI trying to order around all air unit types and protection targets being hardcoded")]
* Fixed aircraft not dropping targets when all valid weapons are out of ammo. [[#18511](https://github.com/OpenRA/OpenRA/pull/18511 "Drop FlyAttackRun targets when we don't have valid armaments against them")]
* Fixed weather particle physics. [[#19596](https://github.com/OpenRA/OpenRA/pull/19596 "Fix weather particle physics.")]
* Fixed crashes related to special unicode character and Lua scripting. [[#19160](https://github.com/OpenRA/OpenRA/pull/19160 "Fixed problems with Eluant cutting off special character unicode strings")]
* Fixed a rare crash if a unit is killed while collecting a level-up crate. [[#19305](https://github.com/OpenRA/OpenRA/pull/19305 "Fix a crash in LevelUpCrateAction")]
* Fixed Move jumpy-ness and occasional facing mismatch. [[#19220](https://github.com/OpenRA/OpenRA/pull/19220 "Fix Move jumpy-ness and occasional facing mismatch"), [#19349](https://github.com/OpenRA/OpenRA/pull/19349 "Fix Move regression")]
* Fixed possible endless loop in replay recorder while opening save file. [[#19209](https://github.com/OpenRA/OpenRA/pull/19209 "Fix possible endless loop in replay recorder while opening save file.")]
* Fixed a crash when using legacy GL. [[#19369](https://github.com/OpenRA/OpenRA/pull/19369 "Fix a crash when using legacy GL.")]
* Fixed that server could freeze under certain circumstances. [[#19429](https://github.com/OpenRA/OpenRA/pull/19429 "Replace server Select loop with individual client threads.")]
* Fixed inconsistencies with text fields yielding keyboard focus when pressing `esc`. [[#19484](https://github.com/OpenRA/OpenRA/pull/19484 "Make text fields yield keyboard focus on 'Esc' in a consistent way"), [#19722](https://github.com/OpenRA/OpenRA/pull/19722 "Yield keyboard focus upon leaving the ingame chat tab")]
* Fixed `LockHandicap` having no effect. [[#19462](https://github.com/OpenRA/OpenRA/pull/19462 "Fix/lock handicap")]
* Fixed music playing silent until next track. [[#19660](https://github.com/OpenRA/OpenRA/pull/19660 "Fix OpenAlSound.Complete being incorrect when OpenAl source is reused.")]
* Fixed icons on KDE environments. [[#19553](https://github.com/OpenRA/OpenRA/pull/19553 "Set _KDE_NET_WM_DESKTOP_FILE x11 window property.")]
* Fixed multiplayer servers lingering on the public game list after they have shut down. [[#19627](https://github.com/OpenRA/OpenRA/pull/19627 "Remove games from the server list when the host presses leave")]
* Fixed renderer initialization failing on OSX Catalina 10.15.7. [[#19675](https://github.com/OpenRA/OpenRA/pull/19675 "Move OpenGL context creation to the main thread"), [#19698](https://github.com/OpenRA/OpenRA/pull/19698 "Restore threaded renderer.")]
* Fixed kill statistics including walls and non-player actors. [[#19773](https://github.com/OpenRA/OpenRA/pull/19773 "Fix kill statistics regarding walls and neutral/creep actors")]
* Fixed the default production scaling with multiple production buildings not providing a linear production speed-up. [[#19791](https://github.com/OpenRA/OpenRA/pull/19791 "Fix bumps in the production scaling")]
* Fixed a crash when exits of dead buildings were determined. [[#19709](https://github.com/OpenRA/OpenRA/pull/19709 "Fixed a crash when exits were determined from dead buildings")]
* Fixed `Launch.Map` not accepting map names. [[#19602](https://github.com/OpenRA/OpenRA/pull/19602 "Adding map name support to parameter Launch.Map=<map-name-or-uid>")]
* Fixed launch scripts not running from other working directories. [[#19799](https://github.com/OpenRA/OpenRA/pull/19799 "Allow launcher scripts to run from other working directories.")]
* Fixed `RevealsMap` not revoking for allied players. [[#19148](https://github.com/OpenRA/OpenRA/pull/19148 "Fix RevealsMap's effect not being removed for non-owners.")]
* Fixed AIs always using the same direction for sending in support powers. [[#19856](https://github.com/OpenRA/OpenRA/pull/19856 "Make AI airstrike power aircraft spawns randomly at map edges")]
* Fixed projectile shadow rendering. [[#19920](https://github.com/OpenRA/OpenRA/pull/19920 "Fix projectile shadow Alpha calculation")]
* Fixed aircraft which don't take off after being produced blocking the exit. [[#19918](https://github.com/OpenRA/OpenRA/pull/19918 "Fix aircraft with TakeOffOnCreation=false not freeing exit")]
* Fixed trails overlapping when actors change direction. [[#18503](https://github.com/OpenRA/OpenRA/pull/18503 "Fixed LeavesTrails overlapping when vehicle change direction")]
* Fixed new maps requiring a reload of the game to be shown. [[#19885](https://github.com/OpenRA/OpenRA/pull/19885 "Add map refresh"), [#20005](https://github.com/OpenRA/OpenRA/pull/20005 "Fix crash when non-host exits map chooser and update MapCache when non-host exits MapChooser"), [#20031](https://github.com/OpenRA/OpenRA/pull/20031 "Add map update tracking to MapCache"), [#20127](https://github.com/OpenRA/OpenRA/pull/20127 "Fix ChooseInitialMap"), [#20198](https://github.com/OpenRA/OpenRA/pull/20198 "Fix crash when selecting the same map"), [#20123](https://github.com/OpenRA/OpenRA/pull/20123 "Make map editor aware of dynamic map updates"), [#20238](https://github.com/OpenRA/OpenRA/pull/20238 "Fix MapCache mapUpdates")]
* Fixed actors trying to find paths outside of map. [[#20001](https://github.com/OpenRA/OpenRA/pull/20001 "Gracefully handle trying to find paths outside the map."), [#20199](https://github.com/OpenRA/OpenRA/pull/20199 "HierarchicalPathFinder.PathExists checks the locations are in map bounds."), [#20200](https://github.com/OpenRA/OpenRA/pull/20200 "Consistently apply LastModifiedMap")]
* Fixed impassable obstacles being ignored by the path finder. [[#20189](https://github.com/OpenRA/OpenRA/pull/20189 "Teach HierarchicalPathFinder about Immovable actors")]
* Fixed starting units game crash. [[#20043](https://github.com/OpenRA/OpenRA/pull/20043 "Ensure SpawnStartingUnits initializes after Locomotor.")]
* Fixed a crash when loading empty video files. [[#20006](https://github.com/OpenRA/OpenRA/pull/20006 "Fixed a crash when loading empty video files")]
* Fixed replays crashing when two players disconnect at the same time [[#20392](https://github.com/OpenRA/OpenRA/pull/20392 "Fix replay player disconnect handling")]
* Fixed games starting with only spectators. [[#20086](https://github.com/OpenRA/OpenRA/pull/20086 "Disallow starting a game without players")]
* Fixed actors with `AttackFollow` ignoring their current target when ordered to attack move. [[#20038](https://github.com/OpenRA/OpenRA/pull/20038 "Fix actors with AttackFollow moving away from their targets on amove")]
* Fixed radar crashing when dealing with large heights on isometric maps. [[#19800](https://github.com/OpenRA/OpenRA/pull/19800 "Prevent radar crash when dealing with map height.")]
* Fixed the game sometimes crashing when a player was kicked [[#20057](https://github.com/OpenRA/OpenRA/pull/20057 "Fix a crash with BlockingCollection in Connection")]
* Fixed the game UI allowing empty input fields. [[#20272](https://github.com/OpenRA/OpenRA/pull/20272 "Disallow Join button without IP address input"), [#20273](https://github.com/OpenRA/OpenRA/pull/20273 "Disallow saving game with an empty name field") [#20274](https://github.com/OpenRA/OpenRA/pull/20274 "Disallowed Save Map without Title and Author Input")]
* Fixed a crash when trying to pathfind from unusable custom movement layers. [[#20213](https://github.com/OpenRA/OpenRA/pull/20213)]
* Fixed carryalls not removing influence on take off [[#20212](https://github.com/OpenRA/OpenRA/pull/20212 "Fix landed aircraft above ground level not removing influence on take off"), [#20489](https://github.com/OpenRA/OpenRA/pull/20489 "Remove exception throwing from AddInfluence and have PickupUnit always run a TakeOff activity")]
* Fixed game kicking the player from the multiplayer lobby when starting via checkboxes with unavailable map. [[#20101](https://github.com/OpenRA/OpenRA/pull/20101 "Prevent game from starting via checkboxes with unavailable map")]
* Fixed repairing harvesters triggering `Harvester under attack!` notifications. [[#20302](https://github.com/OpenRA/OpenRA/pull/20302 "don't notify players a Harvester is under attack when it's healing")]
* Fixed FAQ and Logs not opening on windows [[#20301](https://github.com/OpenRA/OpenRA/pull/20301 "Use SDL.SDL_OpenURL instead of Process.Start to open FAQ and Logs")]
* Fixed the give-cash dev command not reporting an error when entering invalid values. [[#20379](https://github.com/OpenRA/OpenRA/pull/20397 "Fixed /givecash defaulting to 20000 $ when entering invalid values")]
* Fixed turret tracking units that go invisible after attacking. [[#20214](https://github.com/OpenRA/OpenRA/issues/20214 "Fix for turret tracking invisible pillbox")]
* Fixed a crash when flood filling tiles outside of the map. [[#20430](https://github.com/OpenRA/OpenRA/issues/20430 "Fixed a crash when flood filling tiles outside of the map")]
* Fixed gaps in the UI allowing misclicks through it. [[#20455](https://github.com/OpenRA/OpenRA/pull/20455 "fix misclicks through sidebar")]
* Fixed a crash when generating detailed exception reports. [[#20471](https://github.com/OpenRA/OpenRA/pull/20471 "ExceptionHandler, fix npe.")]
* Fixed install content error messages not mentioning the host from which the download failed. [[#20477](https://github.com/OpenRA/OpenRA/pull/20477 "Fixed error message not mentioning the host from which the download failed")]
* Fixed display bounds when running on macbooks with a notch. [[#20484](https://github.com/OpenRA/OpenRA/pull/20484 "Fix display bounds when running on macbooks with a notch.")]
* Added a random faction indicator in the in-game player list. [[#18980](https://github.com/OpenRA/OpenRA/pull/18980 "Add player random faction info in the objectives panel")]
* Added a "structure sold" notification when selling buildings. [[#19043](https://github.com/OpenRA/OpenRA/pull/19043 "Added a 'structure sold' notification")]
* Added configurable tooltips to the Discord integration. [[#19831](https://github.com/OpenRA/OpenRA/pull/19831 "Added configurable tooltips to the Discord integration")]
* Added option to hide UI feedback messages from the in-game chat. [[#18905](https://github.com/OpenRA/OpenRA/pull/18905 " Split chat lines into pools and allow the player to filter them")] [[#19794](https://github.com/OpenRA/OpenRA/pull/19794 "Use mission notifications pool with appropriate chat line template")]
* Added a panel displaying the lobby options to the ingame menu. [[#19461](https://github.com/OpenRA/OpenRA/pull/19461 "Display lobby options in-game on a dedicated tab")]
* Added text notifications to the bottom left of the screen. [[#19458](https://github.com/OpenRA/OpenRA/pull/19458 "Add a dedicated widget for transient notifications"), [#19869](https://github.com/OpenRA/OpenRA/pull/19869 "Add selected actors count to feedback notification text"), [#19872](https://github.com/OpenRA/OpenRA/pull/19872 "Add transient text notifications matching speech notifications"), [#20458](https://github.com/OpenRA/OpenRA/pull/20458 "Remove dead code inside SupportPower.cs")]
* Added support for non-overlapping speech, voice and sound notifications. [[#19667](https://github.com/OpenRA/OpenRA/pull/19667 "Add support for non-overlapping sound notifications "), [#19838](https://github.com/OpenRA/OpenRA/pull/19838 "Fixed recently introduced notifications related null reference exceptions"), [#19843](https://github.com/OpenRA/OpenRA/pull/19843 "Fixed inconsistent code in unit voices"), [#20039](https://github.com/OpenRA/OpenRA/pull/20039 "Clear cached notifications when initializing a new map/mod"), [#20363](https://github.com/OpenRA/OpenRA/pull/20363 "Allow cash ticking sound to overlap")]
* Added a script triggers overlay. [[#19745](https://github.com/OpenRA/OpenRA/pull/19745 "Added a script triggers overlay")]
* Added l10n support to server messages. [[#19847](https://github.com/OpenRA/OpenRA/pull/19847 "Added l10n support to server messages"), [#19989](https://github.com/OpenRA/OpenRA/pull/19989 "Fixed master server respond in the lobby not being localized")]
* Added settings for many previously hardcoded hotkeys. [[#19460](https://github.com/OpenRA/OpenRA/pull/19460 "Rebinding Chat Hotkeys"), [#19673](https://github.com/OpenRA/OpenRA/pull/19673 "Move selection hotkeys out of world interaction widget"), [#19666](https://github.com/OpenRA/OpenRA/pull/19666 "Make control group hotkeys configurable"), [#20030](https://github.com/OpenRA/OpenRA/pull/20030 "Change macOS control group defaults back to Cmd."), [#20029](https://github.com/OpenRA/OpenRA/pull/20029 "Add more map editor hotkeys"), [#20033](https://github.com/OpenRA/OpenRA/pull/20033 "Add support for readonly hotkeys and expose chat input hotkeys")]
* Added an option to disable chat in replays. [[#20076](https://github.com/OpenRA/OpenRA/pull/20076 "Add an option to disable chat in replays")]
* Added an anti-flooding mechanism for when several messages are sent in a short time span. [[#20125](https://github.com/OpenRA/OpenRA/pull/20215 "Path-debug is incredibly performance heavy")]
* Added per player mutes. [[#20100](https://github.com/OpenRA/OpenRA/pull/20100 "Add per player mutes")]
* Added user dialog to map editor when saving on top of other maps [[#20123](https://github.com/OpenRA/OpenRA/pull/20123 "Make map editor aware of dynamic map updates")]
* Added `.png` to UID generation when saving maps as format `12`. [[#19891](https://github.com/OpenRA/OpenRA/pull/19891 "Update uid generation to include map.png and update map format"), [#20368](https://github.com/OpenRA/OpenRA/pull/20368 "Fix a typo in the undefined MapFormat exception message")]
* Added an option to limit FPS to logic tick rate. [[#19595](https://github.com/OpenRA/OpenRA/pull/19595 "Add option to limit render fps to game tick rate")]
* Added observer vision stats. [[#18746](https://github.com/OpenRA/OpenRA/pull/18746 "Added observer vision stats")]
* Added mouse scrolling to the production sidebar. [[#20383](https://github.com/OpenRA/OpenRA/pull/20383 "Add mouse scroll to ProductionPaletteWidget")]
* Added an option to sort maps by date in map chooser [[#20404](https://github.com/OpenRA/OpenRA/pull/20404 "Order maps by date")]
* Added the ability to reset rally points [[#20431](https://github.com/OpenRA/OpenRA/pull/20431 "Use Stop button on (production) buildings to reset rally point fixes …")]
* Improved tooltip display for long map names in the server list, lobby and map chooser. [[#19544](https://github.com/OpenRA/OpenRA/pull/19544 "Fix a couple of tooltip issues with map previews"), [#19543](https://github.com/OpenRA/OpenRA/pull/19543 "Show a tooltip for titles and author in map chooser")]
* Improved the error message displayed when fetching the battlefield news fails. [[#19776](https://github.com/OpenRA/OpenRA/pull/19776 "Display error message instead of stack trace in battlefield news when failing to fetch news")]
* Made range modifiers apply to AreaBeam projectile. [[#20023](https://github.com/OpenRA/OpenRA/pull/20023 "Make range modifiers apply to AreaBeam projectile.")]
* Made game timer in replays only blink on pause. [[#20116](https://github.com/OpenRA/OpenRA/pull/20116 "Make game timer only blink on pause")]
* Moved the game speed lobby dropdown before the time limit dropdown. [[#20242](https://github.com/OpenRA/OpenRA/pull/20242 "Move game speed lobby dropdown before time limit dropdown")]
* Polished the spectator UI for mission replays and multiplayer missions. [[#19635](https://github.com/OpenRA/OpenRA/pull/19635 "Fix three issues with the spectator UI")]
* Polished contrail colors and length. [[#19089](https://github.com/OpenRA/OpenRA/pull/19089 "Fix Contrail solid delay of 4 &color fix")]
* Changed harvesters to only search for refineries when needing to unload. [[#18586](https://github.com/OpenRA/OpenRA/pull/18586 "Let harvesters only search for refineries when needing to unload.")]
* Changed force setting a rallypoint to changing the closest production building to Primary. [[#19493](https://github.com/OpenRA/OpenRA/pull/19493 "Set the closest production to Primary when force-targeting rallypoints.")]
* Changed the default game name to `player's game`. [[#19626](https://github.com/OpenRA/OpenRA/pull/19626 "Set the game name to player's game by default")]
* Changed the power prerequisite name to `Any Power Generation` to reduce confusion. [[#20108](https://github.com/OpenRA/OpenRA/pull/20108 "Changed `anypower` tag name to Any Power Generation to reduce confusion.")]
* Removed unnecessary chrome yaml declarations. [[#18436](https://github.com/OpenRA/OpenRA/pull/18436 "Remove unneeded chrome yaml declarations")]
* Removed global fallback to software cursors on error in favor of per-cursor fallback. [[#19387](https://github.com/OpenRA/OpenRA/pull/19387 "Remove global fallback to software cursors on error."), [#19590](https://github.com/OpenRA/OpenRA/pull/19590 "Don't throw an exception when creating a hardware cursor fails")]
* Removed superfluous tooltips from dummy actors. [[#19440](https://github.com/OpenRA/OpenRA/pull/19440 "Remove superfluous Buildable traits from dummy helper actors")]
* Removed hacks around checking sync while disposing the shellmap. [[#19714](https://github.com/OpenRA/OpenRA/pull/19714 "Remove hacks around checking sync while disposing the shellmap"), [#19741](https://github.com/OpenRA/OpenRA/pull/19741 "Fix sync assertions failing when changing OrderGenerators")]
* Removed deprecated parts of the Lua API [[#20034](https://github.com/OpenRA/OpenRA/pull/20034 "Remove deprecated parts of the Lua API")]
* Reduced the amount of player experience obtained from supply trucks, infiltrating, capturing and repairing. [[#20110](https://github.com/OpenRA/OpenRA/pull/20110 "Nerf supply truck XP gain"), [#20421](https://github.com/OpenRA/OpenRA/pull/20421 "Nerf player experience")]
* Defenses can now target during their construction animation. [[#19731](https://github.com/OpenRA/OpenRA/pull/19731 "Allow Targetting While Defenses are in the Construction Animation")]
* Performance improvements. [[#17837](https://github.com/OpenRA/OpenRA/pull/17837 "Remove DisableWindowsRenderThread and always use the threaded renderer"), [#18792](https://github.com/OpenRA/OpenRA/pull/18792 "Activity, fixes."), [#18806](https://github.com/OpenRA/OpenRA/pull/18806 "Server DispatchOrdersToClients create frame once for all clients."), [#19056](https://github.com/OpenRA/OpenRA/pull/19056 "Remove ScriptTriggers from indestructible map deco actors"), [#19066](https://github.com/OpenRA/OpenRA/pull/19066 "Improve shroud performance"), [#19095](https://github.com/OpenRA/OpenRA/pull/19095 "Change renderables to class to avoid boxing"), [#19166](https://github.com/OpenRA/OpenRA/pull/19166 "Miscellaneous trait look-up reductions"), [#19173](https://github.com/OpenRA/OpenRA/pull/19173 "Improve Health.InflictDamage performance"), [#19210](https://github.com/OpenRA/OpenRA/pull/19210 "Minor optimization. Save a call to `IsAlliedWith` if not disguised. #…"), [#19223](https://github.com/OpenRA/OpenRA/pull/19223 "Add readonly to structs"), [#19242](https://github.com/OpenRA/OpenRA/pull/19242 "Remove PathHash and CellIsEvacuating optimisation"), [#19264](https://github.com/OpenRA/OpenRA/pull/19264 "Update Log to use worker thread"), [#19300](https://github.com/OpenRA/OpenRA/pull/19300 "Make SpriteFont.Measure take zero allocations"), [#19269](https://github.com/OpenRA/OpenRA/pull/19269 "Reduce excessive logging in debug.log and perf.log"), [#19342](https://github.com/OpenRA/OpenRA/pull/19342 "Update Log to wait for items in worker thread"), [#18670](https://github.com/OpenRA/OpenRA/pull/18670 "Pause rendering when the window is minimized"), [#19425](https://github.com/OpenRA/OpenRA/pull/19425 "OrderIO performance improvement"), [#19443](https://github.com/OpenRA/OpenRA/pull/19443 "Use cached transforms for images in widgets"), [#19521](https://github.com/OpenRA/OpenRA/pull/19521 "CellLayer.Index inline CPos.ToMPos."), [#19558](https://github.com/OpenRA/OpenRA/pull/19558 "Map.Contains check grid type once."), [#19524](https://github.com/OpenRA/OpenRA/pull/19524 "PathGraph, skip closed cells early."), [#19546](https://github.com/OpenRA/OpenRA/pull/19546 "Defer rollover checks while generating selection decorations"), [#19581](https://github.com/OpenRA/OpenRA/pull/19581 "PathGraph, skip closed cells early. Fix #19579."), [#19560](https://github.com/OpenRA/OpenRA/pull/19560 "Trivial Mobile/movement optimizations"), [#19598](https://github.com/OpenRA/OpenRA/pull/19598 "Replace Thread.CurrentThread.ManagedThreadId with Environment.Current…"), [#19525](https://github.com/OpenRA/OpenRA/pull/19525 "FindAndDeliverResources, trivial optimizations."), [#19603](https://github.com/OpenRA/OpenRA/pull/19603 "CallFunc, avoid null check."), [#19606](https://github.com/OpenRA/OpenRA/pull/19606 " RunUnsynced, do not recalculate sync hash on reentry."), [#19682](https://github.com/OpenRA/OpenRA/pull/19682 "Locomotor, PathGraph, trivial optimizations."), [#19691](https://github.com/OpenRA/OpenRA/pull/19691 "Speed up Map.Contains checks for non-flat maps."), [#19729](https://github.com/OpenRA/OpenRA/pull/19729 "Change GetCustomMovementLayers to expose an array, not a dictionary."), [#19749](https://github.com/OpenRA/OpenRA/pull/19749 "Avoid allocation in PackageEntry.HashFilename"), [#19736](https://github.com/OpenRA/OpenRA/pull/19736 "World, SyncHash, cache per tick."), [#19786](https://github.com/OpenRA/OpenRA/pull/19786 "Reduce MiniYaml allocations"), [#19815](https://github.com/OpenRA/OpenRA/pull/19815 "Remove path caching"), [#19833](https://github.com/OpenRA/OpenRA/pull/19833 "Fix Move.PathSearchOrder"), [#19912](https://github.com/OpenRA/OpenRA/pull/19912 "Clean up usage of DomainIndex"), [#19906](https://github.com/OpenRA/OpenRA/pull/19906 "Reuse object arrays in FieldLoader Parse methods"), [#19907](https://github.com/OpenRA/OpenRA/pull/19907 "Preallocate dictionary size in ToDictionaryWithConflictLog"), [#19908](https://github.com/OpenRA/OpenRA/pull/19908 "Use more efficient search in MergeIntoResolved"), [#19909](https://github.com/OpenRA/OpenRA/pull/19909 "Cache the global mix database in MixLoader"), [#19557](https://github.com/OpenRA/OpenRA/pull/19557 "WorldRenderer, replace ActorsWithTraits with ApplyToActorsWithTrait."), [#19976](https://github.com/OpenRA/OpenRA/pull/19976 "Add CA1847: compare against chars instead of single character strings"), [#20020](https://github.com/OpenRA/OpenRA/pull/20020 "Minor performance and style improvements"), [#20040](https://github.com/OpenRA/OpenRA/pull/20040 "Fix fatal radar sound bug"), [#20099](https://github.com/OpenRA/OpenRA/pull/20099 "PathSearch, make TargetPredicate a readonly private field."), [#20098](https://github.com/OpenRA/OpenRA/pull/20098 "CellLayer TryGetValue. Return a value if within cell layer bounds."), [#20129](https://github.com/OpenRA/OpenRA/pull/20129 "TooltipWidgetContainer, load tooltip ui only when visible."), [#20151](https://github.com/OpenRA/OpenRA/pull/20151 "Widget, avoid copying child list when reverse iterating."), [#20131](https://github.com/OpenRA/OpenRA/pull/20131 "Demolishable, trivial optimization."), [#20156](https://github.com/OpenRA/OpenRA/pull/20156 "Update frozen actors only when required."), [#20182](https://github.com/OpenRA/OpenRA/pull/20182 "Fix actors not being visible when created within sight range of an enemy"), [#19599](https://github.com/OpenRA/OpenRA/pull/19599 "Shroud, combine IsVisible and IsExplored into a single function.") & [#20245](https://github.com/OpenRA/OpenRA/pull/20245 "ShroudRenderer, fix, render Shroud if fog disabled."), [#20253](https://github.com/OpenRA/OpenRA/pull/20253 "ShroudRenderer, fix, no shroud or fog in editor.") [#20150](https://github.com/OpenRA/OpenRA/pull/20150 "ScriptActorInterfaces, unbind on actor destroy."), [#20237](https://github.com/OpenRA/OpenRA/pull/20237 "Fix Fog color on Radar."), [#20209](https://github.com/OpenRA/OpenRA/pull/20209 "Fix frozen actors lacking tooltips if they have the cloak ability.") [#20259](https://github.com/OpenRA/OpenRA/pull/20259 "GpsDotEffect, ShouldRender, optimization.") [#20165](https://github.com/OpenRA/OpenRA/pull/20165 "HitShape, query trait via actor cached targetable positions."), [#20282](https://github.com/OpenRA/OpenRA/pull/20282 "Selection, cache DeveloperMode trait."), [#20290](https://github.com/OpenRA/OpenRA/pull/20290 "Use CachedTransform in ImageWidget"), [#20356](https://github.com/OpenRA/OpenRA/pull/20356 "Add a workaround for unbinding script members on Mono"), [#20361](https://github.com/OpenRA/OpenRA/pull/20361 "Reduce casts of traits that are already known to be IDisabledTraits"), [#19534](https://github.com/OpenRA/OpenRA/pull/19534 "SpriteRenderer, do not copy vertex array data each flush")]
* Overhauled MapPreview rule loading. [[#19317](https://github.com/OpenRA/OpenRA/pull/19317 "Overhaul MapPreview rule loading")]
* Overhauled player color logic. [[#19335](https://github.com/OpenRA/OpenRA/pull/19335 "Overhaul player color logic")], [[#19474](https://github.com/OpenRA/OpenRA/pull/19474 "Fix a collection of color picker issues"), [#19497](https://github.com/OpenRA/OpenRA/pull/19497 "Fixed a crash when opening map Chernobyl with the editor")]
* Overhauled settings panel layout. [[#19677](https://github.com/OpenRA/OpenRA/pull/19677 "Overhaul settings panel layout "), [#19980](https://github.com/OpenRA/OpenRA/pull/19980 "Allow scrolling of hotkey list while hovering a header"), [[#19900](https://github.com/OpenRA/OpenRA/pull/19900 "Add contexts for hotkey validation"), [#19979](https://github.com/OpenRA/OpenRA/pull/19979 "Add hotkey filtering functionality (by name and by context)")]]
* Unified debug slash command names. [[#19414](https://github.com/OpenRA/OpenRA/pull/19414 "Unified debug slash command names")], [[#19597](https://github.com/OpenRA/OpenRA/pull/19597 "Renamed the instant-charge debug command to fast-charge")]
* Added templates for up to five ingame menu tabs. [[#19490](https://github.com/OpenRA/OpenRA/pull/19490 "Fix ingame menu tab display.")]
* Disabled chat for the first 5s (configurable) after joining a server. [[#19486](https://github.com/OpenRA/OpenRA/pull/19486 "Disable chat for the first 5s (configurable) after joining a server."), [#19754](https://github.com/OpenRA/OpenRA/pull/19754 "Fix disabled chat focus issues."), [#20424](https://github.com/OpenRA/OpenRA/pull/20424 "Don't disable chat in replays")]
* Reworded lobby option tooltips to consider both disabled and enabled states. [[#19754](https://github.com/OpenRA/OpenRA/pull/19754 "Fix disabled chat focus issues.")]
* Streamlined sizes of several UI panels. [[#19681](https://github.com/OpenRA/OpenRA/pull/19681 "Streamline sizes of several UI panels")]
* Polished the coloring of input labels. [[#19938](https://github.com/OpenRA/OpenRA/pull/19938 "Change color of labels that correspond to disabled inputs")]
* Removed Huntable from support aircraft. [[#19854](https://github.com/OpenRA/OpenRA/pull/19854 "Fixed support aircraft being huntable")]
* Removed `RemoveFromControlGroupHotkeyLogic` from spectators. [[#19923](https://github.com/OpenRA/OpenRA/pull/19923 "Make remove from control group hotkey available only to players")]
* Refactored `CheckboxWidget`. [[#20081](https://github.com/OpenRA/OpenRA/pull/20081 "Refactor checkbox")]
* Refactored `ScrollItemWidget`. [[#20218](https://github.com/OpenRA/OpenRA/pull/20218 "Refactor ScrollItemWidget to use stateful image names"), [#20231](https://github.com/OpenRA/OpenRA/pull/20231 "Fix shroud selector dropdown"), [#20303](https://github.com/OpenRA/OpenRA/pull/20303 "Add pressed state to D2K ScrollItemWidget"), [#20304](https://github.com/OpenRA/OpenRA/pull/20304 "Add pressed state to RA and TS ScrollItemWidget"), [#20285](https://github.com/OpenRA/OpenRA/pull/20285 "Polish TD ScrollItem UI"), [#20328](https://github.com/OpenRA/OpenRA/pull/20328 "Rename the remaining properties in ScrollItemWidget")]
* Refactored widget image search functions. [[#20283](https://github.com/OpenRA/OpenRA/pull/20283 "Refactor image search functions to use Get and TryGet terminology")]
* Fixed a crash when missions have no briefing text. [[#20134](https://github.com/OpenRA/OpenRA/pull/20134 "Fix a crash when there is no briefing text")]

**Red Alert**

* Fixed paratroopers showing two shadows. [[#19315](https://github.com/OpenRA/OpenRA/pull/19315 "Fix RA infantry shadow being visible when parachuting")]
* Fixed ore mines overlapping the artwork of Service Depots. [[#19137](https://github.com/OpenRA/OpenRA/pull/19137 "Lower Z-Offsets of decorations that overlap FIX")]
* Fixed haystacks being selectable. [[#19499](https://github.com/OpenRA/OpenRA/pull/19499 "Fixed haystacks being selectable buildings")]
* Fixed sonar pulse being deployable on land. [[#17982](https://github.com/OpenRA/OpenRA/pull/17982 "Fixed sonar pulse getting deployed on land")]
* Fixed Phase Transports not uncloaking while unloading [[#19659](https://github.com/OpenRA/OpenRA/pull/19659 "Fix Phase Transports not uncloaking while unloading")]
* Fixed a typo in the briefing of the first ant mission. [[#19702](https://github.com/OpenRA/OpenRA/pull/19702 "Fix typo in rules.yaml")]
* Fixed issues on the Europe map. [[#19742](https://github.com/OpenRA/OpenRA/pull/19742 "Fix Europe Map")]
* Fixed the terrain types of several straight bridge tiles [[#19910](https://github.com/OpenRA/OpenRA/pull/19910 "Change terrain type of clear straight bridge tiles")]
* Fixed anti-ground missiles damaging air units and anti-air hitting ground units. [[#20340](https://github.com/OpenRA/OpenRA/pull/20340 "Fix RA anti-ground missiles damaging air units and vice versa")]
* Added missions Allies 05b, 05c and 10a. [[#19119](https://github.com/OpenRA/OpenRA/pull/19119 "Add Allies05b"), [#19155](https://github.com/OpenRA/OpenRA/pull/19155 "Add Allies05c"), [#19336](https://github.com/OpenRA/OpenRA/pull/19336 "Add Allies10a"), [#19859](https://github.com/OpenRA/OpenRA/pull/19859 "Update Allies10a to work with Lua cleanup")]
* Added missions Soviet 10, 11a and 11b. [[#19158](https://github.com/OpenRA/OpenRA/pull/19158 "Add Soviet 11a"), [#19165](https://github.com/OpenRA/OpenRA/pull/19165 "Add Soviet11b"), [#19191](https://github.com/OpenRA/OpenRA/pull/19191 "Add Soviet10")]
* Added Counterstrike mission `Fall of Greece 2: Evacuation`. [[#19179](https://github.com/OpenRA/OpenRA/pull/19179 "Add Counterstrike mission Fall of Greece 2: Evacuation")]
* Added Counterstrike mission `Siberian Conflict 3: Wasteland`. [[#18997](https://github.com/OpenRA/OpenRA/pull/18997 "Add Counterstrike mission Siberian Conflict 3: Wasteland")]
* Added Ant campaign mission 03. [[#19042](https://github.com/OpenRA/OpenRA/pull/19042 "Add Ant 03"), [#19863](https://github.com/OpenRA/OpenRA/pull/19863 "Fix mission completion regression in Ant03")]
* Added Aftermath mission `In the Nick of Time`. [[#19081](https://github.com/OpenRA/OpenRA/pull/19081 "Add Aftermath mission In the Nick of Time")]
* Added naval unit rewards for crates collected in the water. [[#19266](https://github.com/OpenRA/OpenRA/pull/19266 "'Fix' RA wood crate colors and add shadow to TD wood crate")]
* Added twinkle effects to the gems. [[#18711](https://github.com/OpenRA/OpenRA/pull/18711 "Added twinkle effects to the gems")]
* Added smooth aircraft rotation by interpolating facings. [[#19889](https://github.com/OpenRA/OpenRA/pull/19889 "Adding Rotation Logic to Renderer for use with Interpolated Facings")]
* Adjusted Ant campaign mission 01 'Hard' difficulty to be less nightmarish. [[#19472](https://github.com/OpenRA/OpenRA/pull/19472 "Adjust Hard difficulty level in Ant01")]
* Polished barrel explosions. [[#19127](https://github.com/OpenRA/OpenRA/pull/19127 "BarrelExplode visual improvements"), [#19549](https://github.com/OpenRA/OpenRA/pull/19549 "Use FireClusterWarhead with barrels")]
* Polished several miscellaneous aspects in some missions. [[#19120](https://github.com/OpenRA/OpenRA/pull/19120 "Miscellaneous mission improvements"), [#19169](https://github.com/OpenRA/OpenRA/pull/19169 "Miscellaneous mission improvements 2"), [#19273](https://github.com/OpenRA/OpenRA/pull/19273 "Rework objectives in Situation Critical"), [#19292](https://github.com/OpenRA/OpenRA/pull/19292 "Miscellaneous mission improvements 3"), [#19350](https://github.com/OpenRA/OpenRA/pull/19350 "Split RA expansion mission categories"), [#19392](https://github.com/OpenRA/OpenRA/pull/19392 "Miscellaneous mission improvements 4"), [#19531](https://github.com/OpenRA/OpenRA/pull/19531 "Polish and standardize Allies01"), [#19738](https://github.com/OpenRA/OpenRA/pull/19738 "Cleaned up the Lua missions code"), [#19968](https://github.com/OpenRA/OpenRA/pull/19968 "Load campaign and utils Lua scripts before map scripts"), [#20388](https://github.com/OpenRA/OpenRA/pull/20388)]
* Polished mission difficulty dropdowns. [[#19426](https://github.com/OpenRA/OpenRA/pull/19426 "Polish issues with mission difficulty dropdowns")]
* Changed Technicians to have their own selection class. [[#19251](https://github.com/OpenRA/OpenRA/pull/19251 "Add Selectable Class to technicians")]
* Changed unit speeds to account for movement code fix. [[#19348](https://github.com/OpenRA/OpenRA/pull/19348 "Updated RA unit speeds to account for move jumpy-ness fix.")]
* Lowered selection priority of Thief. [[#19301](https://github.com/OpenRA/OpenRA/pull/19301 "Add SelectableSupportUnit to Thief")]
* Added voice lines to the Thief. [[#20017](https://github.com/OpenRA/OpenRA/pull/20017 "Added more thief voice lines")]
* Balance changes [[#19792](https://github.com/OpenRA/OpenRA/pull/19792 "Add RAGL balance changes"), [#20007](https://github.com/OpenRA/OpenRA/pull/20007 "Add RAGL S12 balance")]
  * Longbow anti-ground reload delay 34 (up from 30), burst delay 10 (up from 7)
  * Radar Dome cost 1500 (down from 1800)
  * Ranger speed 160 (down from 170), vision 7c0 (down from 8c0)
  * Tanya cost 1500 (up from 1200)
  * Dog chew time 20 (down from 45)
  * Dog jump 3c0 (up from 2c0)
  * Iron Curtain duration is 400 ticks (down from 500)
  * SAM missile max range 11c0 (up from 9c0)
  * Husks are restored with 15% health (down from 25%)
  * Demo truck health 2800 (down from 5000), speed 75 (down from 85)
  * Mine health 5000 (down from 10000)
  * Parabombs come from a single badger (down from 3), with health 40000 (up from 30000) and 10 bombs (up from 5)
    * Each bomb has range 6c0 (up from 3c0), fall speed 50 (up from 40), spread 1000 (up from 768), damage vs none 40 (up from 30) and vs wood 60 (up from 30)
  * Pillbox attack speed decreased from 30 to 35
  * Flame Tower attack speed decreased from 65 to 70
  * Infantry prone duration reduced from 100 to 50 (from 4 to 2 seconds)

**Tiberian Dawn**

* Fixed civilian field terrain overlapping the artwork of Repair Facilities. [[#19137](https://github.com/OpenRA/OpenRA/pull/19137 "Lower Z-Offsets of decorations that overlap FIX")]
* Fixed and improved several smaller issues in various missions. [[#19139](https://github.com/OpenRA/OpenRA/pull/19139 "Improve AI responsiveness in Nod03a and 03b"), [#19412](https://github.com/OpenRA/OpenRA/pull/19412 "Use correct TD mission overrides")]
* Fixed visceroids collecting crates. [[#19395](https://github.com/OpenRA/OpenRA/pull/19395 "Remove crate crushing from visceroids in TD and TS")]
* Fixed dinosaurs not collecting crates. [[#20365](https://github.com/OpenRA/OpenRA/pull/20365)]
* Added missions GDI 05c and 08b. [[#19355](https://github.com/OpenRA/OpenRA/pull/19355 "Add mission GDI 8b"), [#19353](https://github.com/OpenRA/OpenRA/pull/19353 "Add GDI 05c")]
* Polished mission difficulty dropdowns. [[#19426](https://github.com/OpenRA/OpenRA/pull/19426 "Polish issues with mission difficulty dropdowns")]
* Polished unit voice lines. [[#19067](https://github.com/OpenRA/OpenRA/pull/19067 "Correct Tiberian Dawn voice lines audio."), [#19746](https://github.com/OpenRA/OpenRA/pull/19746 "Fixed a crash in mission GDI04b "), [#19779](https://github.com/OpenRA/OpenRA/pull/19779 "Fix TD voice patch regressions")]
* Polished mission lua code [[#20275](https://github.com/OpenRA/OpenRA/pull/20275 "Tiberian Dawn Lua code cleanup")]
* Changed unit speeds to account for movement code fix. [[#19371](https://github.com/OpenRA/OpenRA/pull/19371 "Updated TD unit speeds to account for move jumpy-ness fix.")]
* Changed the in-game chat to be styled with faction colors. [[#19488](https://github.com/OpenRA/OpenRA/pull/19488 "Style TD in-game chat with faction colors"), [#19501](https://github.com/OpenRA/OpenRA/pull/19501 "Fixed a crash when opening the Tiberian Dawn map editor or joining as spectator"), [#19503](https://github.com/OpenRA/OpenRA/pull/19503 "Fix faction suffix chrome issues")]
* Removed the unused multi-directional landing craft. [[#19153](https://github.com/OpenRA/OpenRA/pull/19153 "Remove OLDLST campaign overrides.")]
* Removed 'Civilian killed' EVA notification. [[#19285](https://github.com/OpenRA/OpenRA/pull/19285 "Remove CivilianKilled notification default from TD")]
* Map Pool updated [[#20353](https://github.com/OpenRA/OpenRA/pull/20353), [#20377](https://github.com/OpenRA/OpenRA/pull/20377)]
  * Added: CrackPoint, Mountain Town Madness, Matchpoint, A New Winter, WarZoneX, Lockdown, Blue Mountains
  * Updated: Armageddon, Tiberium Forest, Tiberium Rift, Desert Mountains
  * Removed: Lost Souls, Reasonable Doubt, Tiberium War, Model 150
* Balance changes [[#19778](https://github.com/OpenRA/OpenRA/pull/19778 "TD Balance Fall 2021"), [#20375](https://github.com/OpenRA/OpenRA/pull/20375 "TD Fall 2022 Balance")]
  * Orca: Health increased from 9000 to 10000; AA missile speed increased from 298 to 341.
  * Apache: AA damage vs Light armour increased from 50% to 55%; Reload count increased from 1 to 2; Reload delay increased from 40 to 70.
  * Chinook: Health increased from 9000 to 12500.
  * Artillery: Damage vs Wood armour decreased from 120% to 100%; Damage vs None decreased from 150 to 140.
  * Stealth Tank: CloakDelay decreased from 90 to 85.
  * Advanced Guard Tower: Burst increased from 1 to 2; BurstDelays from 5 to 8; ReloadDelay decreased from 15 to 30; Damage increased from 2500 to 3000.
  * Hand of Nod: Backup exit added.
  * Concrete armour has been added to defences and concrete walls. Equivalent to heavy armour, but flames and grenades do more damage.
  * Concrete Wall: Health decreased from 25000 to 20000; BuildTime decreased from 330 to 230.
  * Turret: Damage vs wood increased from 25% to 50%.
  * MRLS: Vision increased from 5c0 to 6c0.
  * Commando: Cost decreased from 1800 to 1500.
  * Mammoth Tank: Turn Speed (and Turret) increased from 12 to 14.
  * Hum-vee: Damage increased from 1000 to 1150, Light decreased from 80% to 70%.
  * Light Tank: Health decreased from 34000 to 32000.
  * Rocket Soldier: ReloadDelay decreased from 50 to 55.
  * Veterancy: Elite Damage/Armor bonuses doubled: FirepowerMultiplier increased from 125% to 150%; DamageMultiplier increased from 80% to 65%; Exp requirement decreased from 750 to 700.
  * MCV: Build requirements removed.

**Dune 2000**

* Fixed a crash if a Carryall is killed at the same instant it is unloading. [[#19587](https://github.com/OpenRA/OpenRA/pull/19587 "Fix a NRE in DeliverUnit.ReleaseUnit.OnFirstRun")]
* Fixed a script error in Harkonnen 08. [[#19344](https://github.com/OpenRA/OpenRA/pull/19344 "Fix Lua error in Har8 when Merc HFac is captured after Palace is killed.")]
* Fixed visual glitches on several buildings. [[#19409](https://github.com/OpenRA/OpenRA/pull/19409 "Fix Atreides silo damaged sequence"), [#19439](https://github.com/OpenRA/OpenRA/pull/19439 "Fix d2k crumble-overlay and add a ZOffset to buildings which have an extra overlay")]
* Fixed the impact sound of the Devastator's warhead. [[#19411](https://github.com/OpenRA/OpenRA/pull/19411 "Correct Harkonnen Devastator warhead impact sound")]
* Fixed the cloak crate animation not being played. [[#19550](https://github.com/OpenRA/OpenRA/pull/19550 "Update misc.yaml")]
* Fixed wrong animation frames on 'Hide Map' crate effect. [[#19552](https://github.com/OpenRA/OpenRA/pull/19552 "Update misc.yaml")]
* Fixed handicap modifiers changing terrain damage to buildings. [[#19695](https://github.com/OpenRA/OpenRA/pull/19695 "Ignore modifiers when applying initial placement damage.")]
* Fixed a crash when building placements are moved out of the map. [[#19732](https://github.com/OpenRA/OpenRA/pull/19732 "Fixed a crash when building placements are moved out of the map")]
* Fixed a crash in the legacy map import when walls are present. [[#19954](https://github.com/OpenRA/OpenRA/pull/19954 "Add missing PlayerReferences in D2k map import")]
* Fixed worms respawning instantly in campaign missions. [[#20344](https://github.com/OpenRA/OpenRA/pull/20344 "Fix infinite worm re-spawn in campaign")]
* Added original faction colors in single-player campaign. [[#19954](https://github.com/OpenRA/OpenRA/pull/19954 "Add missing PlayerReferences in D2k map import")]
* Added Force-Move undeploy to Thumper Infantry. [[#19945](https://github.com/OpenRA/OpenRA/pull/19945 "Add Force-Move undeploy to D2k Thumper Infantry")]
* Added directional targeting support to Ornithopter strikes. [[#20148](https://github.com/OpenRA/OpenRA/pull/20148 "Add directional support to D2K ornithopters")]
* Added an in-game encyclopedia [[#19506](https://github.com/OpenRA/OpenRA/pull/19506 "Added an in-game encyclopedia to Dune 2000")]
* Aligned weapons to better match the original. [[#20137](https://github.com/OpenRA/OpenRA/pull/20137 "Align weapons to better match original d2k")]
* Added a minimum travel distance for the sonic tank beam. [[#20244](https://github.com/OpenRA/OpenRA/pull/20244 "Introduce MinDistance to AreaBeam projectile")]
* Changed "Battlefield Control" label for system messages to "Mentat". [[#18044](https://github.com/OpenRA/OpenRA/pull/18044 "Allow custom system chat labels")]
* Vehicles under 50% health now move at 75% speed. [[#19468](https://github.com/OpenRA/OpenRA/pull/19468 "Slower damaged units for Dune 2k mod")], [[#19720](https://github.com/OpenRA/OpenRA/pull/19720 "Exempt D2k Harvesters from slowness modifiers applied when damaged")]
* Production overlay for multiple Heavy and Light Factories will only display on the primary building. [[#19507](https://github.com/OpenRA/OpenRA/pull/19507 "Fixed production overlay being enabled for all selfsame factories")]
* Auto-Concrete will no longer spawn on the Freman Sietch actor. [[#20016](https://github.com/OpenRA/OpenRA/pull/20016 "Use Building instead of D2kBuilding for the Sietch actor")]
* Made Ornithopters targetable by anti-air units. [[#20139](https://github.com/OpenRA/OpenRA/pull/20139 "Make ornithopter targetable by anti-air units")]
* Made carryalls visible below fog. [[#20299](https://github.com/OpenRA/OpenRA/pull/20299 "Minor adjustment for D2k")]
* Added a rallypoint to the Palace. [[#20299](https://github.com/OpenRA/OpenRA/pull/20299 "Minor adjustment for D2k")]
* Increased camera reveal duration for super powers. [[#20299](https://github.com/OpenRA/OpenRA/pull/20299 "Minor adjustment for D2k")]
* Changed harvesters to no longer need to be destroyed in the campaign to win. [[#20299](https://github.com/OpenRA/OpenRA/pull/20299 "Minor adjustment for D2k")]

**Map Editor**

* Fixed invalid tiles being saved to disk. [[#18927](https://github.com/OpenRA/OpenRA/pull/18927 "Replace invalid map tiles with the default on load.")]
* Fixed owners not updating properly. [[#19766](https://github.com/OpenRA/OpenRA/pull/19766 "Fix some issues regarding actor ownership and editor preview/brushes")]
* Fixed actors which don't occupy space being placable outside of the map. [[#20432](https://github.com/OpenRA/OpenRA/pull/20432 "Fixed multiplayer spawn being allowed outside of the map in the editor")]
* Added an unbuildable area overlay to the editor. [[#18434](https://github.com/OpenRA/OpenRA/pull/18434 "Added an unbuildable area overlay to the editor"), [#19469](https://github.com/OpenRA/OpenRA/pull/19469 "Allow mod code to access BuildableTerrainOverlay"), [#19893](https://github.com/OpenRA/OpenRA/pull/19893 "Fix buildable overlay not updating and make ramps appear unbuildable")]
* Added an error message when saving a map that exceeds the maximum player limit. [[#18781](https://github.com/OpenRA/OpenRA/pull/18781 "Fix ability to create maps exceeding the maximum player count and show warning in lobby")]
* Copy/paste will no longer clear brush each paste. [[#19508](https://github.com/OpenRA/OpenRA/pull/19508 "Fixed map editor resetting the brush each paste"), [#19624](https://github.com/OpenRA/OpenRA/pull/19624 "Fixed editor also pasting on mouse up")]
* Grouped overlay options in a dropdown. [[#19895](https://github.com/OpenRA/OpenRA/pull/19895 "Create overlays dropdown"), [#19901](https://github.com/OpenRA/OpenRA/pull/19901 "Make editor overlay dropdown optional and crash when BuildableTerrainOverlay trait is missing"), [#20235](https://github.com/OpenRA/OpenRA/pull/20235 "UI code fixes")]

**Engine and Modding**

* Added a loader for MEG V3 files. [[#18443](https://github.com/OpenRA/OpenRA/pull/18443 "Introduce loader for Meg V3 file format")]
* Added a loader for Microsoft ADPCM WAV files. [[#19125](https://github.com/OpenRA/OpenRA/pull/19125 "Add MSADPCM audio format decoding support")]
* Added a loader for MP3 files. [[#19431](https://github.com/OpenRA/OpenRA/pull/19431 "Added support for .mp3 files")]
* Added a loader for OGG files. [[#19495](https://github.com/OpenRA/OpenRA/pull/19495 "Added support for .ogg vorbis files")]
* Added sprite loaders for C&C Remastered Collection. [[#18543](https://github.com/OpenRA/OpenRA/pull/18543 "Add sprite loaders for C&C Remastered Collection")]
* Added engine support for RGBA remap hue/saturation colour shifts. [[#19367](https://github.com/OpenRA/OpenRA/pull/19367 "Add engine support for RGBA remap hue/saturation colour shifts.")]
* Added a loader for WSA files. [[#17984](https://github.com/OpenRA/OpenRA/pull/17984 "Added a .wsa file reader"), [#19498](https://github.com/OpenRA/OpenRA/pull/19498 "Fixed .shp icons not being displayed in the asset browser")]
* Added terrain orientation support for Mobile. [[#19569](https://github.com/OpenRA/OpenRA/pull/19569 "Add terrain orientation support for Mobile. ")]
* Added support for super weapon detected notifications on support powers. [[#19811](https://github.com/OpenRA/OpenRA/pull/19811 "Added support for super weapon detected notifications")]
* Added support for always showing detection circles. [[#19899](https://github.com/OpenRA/OpenRA/pull/19899 "Add the possibility to always show detection circles")]
* Added multi-sheet/palette rendering to TerrainSpriteLayer. [[#18982](https://github.com/OpenRA/OpenRA/pull/18982 "Add multi-sheet/palette rendering to TerrainSpriteLayer")]
* Added alpha support to TerrainSpriteLayer. [[#19172](https://github.com/OpenRA/OpenRA/pull/19172 "Add alpha support to TerrainSpriteLayer")]
* Added support for displaying voxels in the asset browser. [[#17803](https://github.com/OpenRA/OpenRA/pull/17803 "Added voxel support to the assetbrowser")]
* Added a scale slider to the asset browser. [[#19143](https://github.com/OpenRA/OpenRA/pull/19143 "Made some slight improvements to the AssetBrowser")]
* Added audio playback support to the asset browser. [[#19143](https://github.com/OpenRA/OpenRA/pull/19143 "Made some slight improvements to the AssetBrowser")]
* Added filtering by asset type in the AssetBrowser. [[#20025](https://github.com/OpenRA/OpenRA/pull/20025 "Added filtering by asset type in the AssetBrowser")]
* Added support for custom settings panels. [[#18948](https://github.com/OpenRA/OpenRA/pull/18948 "Split settings panels logic and add support for custom panels")]
* Added support to detect game installations by uninstaller location. [[#18916](https://github.com/OpenRA/OpenRA/pull/18916 "Added support to detect game installations by uninstaller location")]
* Added `Cursor` override for buttons and new `ButtonCursor`, `DefaultCursor`, `WorldSelectCursor`, `WorldDefaultCursor` chrome metric properties. [[#18458](https://github.com/OpenRA/OpenRA/pull/18458 "Added UI cursor configuration to chrome metric"), [#20450](https://github.com/OpenRA/OpenRA/pull/20450 "Fix cloned widgets not having default cursor set")]
* Added alpha support to sequences. [[#19122](https://github.com/OpenRA/OpenRA/pull/19122 "Add alpha support to sequences.")]
* Added support to RgbaColorRenderer for BlendMode to be changed. [[#18565](https://github.com/OpenRA/OpenRA/pull/18565 "Allow BlendMode to be changed for RgbaColorRenderer")]
* Added a Fluent based translation system. [[#18965](https://github.com/OpenRA/OpenRA/pull/18965 "Added a Fluent based translation system"), [#19573](https://github.com/OpenRA/OpenRA/pull/19573 "Don't add empty Translations nodes to maps."), [#19975](https://github.com/OpenRA/OpenRA/pull/19975 "Fixed client crashing when joining a game directly after asset installation"), [#19974](https://github.com/OpenRA/OpenRA/pull/19974 "Fixed dedicated server log missing translations"), [#20003](https://github.com/OpenRA/OpenRA/pull/20003 "Ported to Linguini"), [#20122](https://github.com/OpenRA/OpenRA/pull/20122 "Fix lobby error messages from the server being untranslated"), [#20142](https://github.com/OpenRA/OpenRA/pull/20142 "Extracted in-game UI strings to Fluent"), [#20048](https://github.com/OpenRA/OpenRA/pull/20048 "Extracted UI strings to Fluent"), [#20254](https://github.com/OpenRA/OpenRA/pull/20254 "Fixed 'bots' not getting translated in Lobby dropdowns"), [#20269](https://github.com/OpenRA/OpenRA/pull/20269 "Misc fluent fixes") [#20262](https://github.com/OpenRA/OpenRA/pull/20262 "Fixed untranslated strings in skirmish objectives"), [#20327](https://github.com/OpenRA/OpenRA/pull/20327 "Fixed No Players No Bots No Spectators label overlapping"), [#20320](https://github.com/OpenRA/OpenRA/pull/20320 "Fix the incompatible replay dialogue translations"), [#20295](https://github.com/OpenRA/OpenRA/pull/20295 "Improve translation of power/silo usage tooltip"), [#20380](https://github.com/OpenRA/OpenRA/pull/20380 "Extracted Debug Notification strings to Fluent"), [#20393](https://github.com/OpenRA/OpenRA/pull/20393 "Exposed game speeds to localisation"), [#20391](https://github.com/OpenRA/OpenRA/pull/20391 "Add OpenRA and OS language to exception messages"), [#20464](https://github.com/OpenRA/OpenRA/pull/20464 "Manually add game speeds to the linter."), [#20477](https://github.com/OpenRA/OpenRA/pull/20477 "Fixed error message not mentioning the host from which the download failed")]
* Added a hidden `Game.EnableDiscordService` setting to disable the Discord client integration. [[#19343](https://github.com/OpenRA/OpenRA/pull/19343 "GameSettings, EnableDiscordService."), [#19537](https://github.com/OpenRA/OpenRA/pull/19537 "Do not start DiscordService client if disabled.")]
* Added EngineRootPath csproj property to simplify SDK inheritance. [[#19413](https://github.com/OpenRA/OpenRA/pull/19413 "Add EngineRootPath csproj property to simplify SDK inheritance.")]
* Added ValidRelationships checks to BlocksProjectiles and Gate. [[#18796](https://github.com/OpenRA/OpenRA/pull/18796 "Add ValidRelationships checks to BlocksProjectiles and Gate")]
* Added support for mod defined flash images. [[#19444](https://github.com/OpenRA/OpenRA/pull/19444 "Mod defined flash image.")]
* Added disabled HitShape rendering to the "Show Combat Geometry" debug rendering. [[#19467](https://github.com/OpenRA/OpenRA/pull/19467 "Improve HitShape debug overlays")]
* Added support for specifying the type and amount of resources destroyed by `DestroyResourceWarhead`. [[#18795](https://github.com/OpenRA/OpenRA/pull/18795 "Update DestroyResourceWarhead to support ResourceType and amount parameters")]
* Added support for TS-style tinted target flashes. [[#19479](https://github.com/OpenRA/OpenRA/pull/19479 "Add support for TS-style tinted target flashes")]
* Added support for mod defined application titles. [[#19533](https://github.com/OpenRA/OpenRA/pull/19533 "Added support for mod defined application titles")]
* Added support for having the Discord Rich Presence button link to a website. [[#19676](https://github.com/OpenRA/OpenRA/pull/19676 "Add Rich Presence button with link to website"), [#19719](https://github.com/OpenRA/OpenRA/pull/19719 "Initialize the Discord rich presence with an empty presence")]
* Added support for twinkle effects on resources. [[#18711](https://github.com/OpenRA/OpenRA/pull/18711 "Added twinkle effects to the gems")]
* Added logging for exceptions when the server list query fails. [[#19628](https://github.com/OpenRA/OpenRA/pull/19628 "Log exceptions when the server list query fails")]
* Added support for gapless looping music. [[#19629](https://github.com/OpenRA/OpenRA/pull/19629 "Added support for gapless looping music")]
* Added an `EngineCreditsFile` overwrite option to `mod.yaml`. [[#19739](https://github.com/OpenRA/OpenRA/pull/19739 "Fixed Credits view crashing and unhardcoded AUTHORS file name/path"), [#19858](https://github.com/OpenRA/OpenRA/pull/19858 "Fix highlighting of the credits tabs")]
* Added support for a disabled click sound in scrollbar widget. [[#19851](https://github.com/OpenRA/OpenRA/pull/19851 "Add support for disabled click sound in scrollbar widget")]
* Added Lua scripting support for Carryalls. [[#19312](https://github.com/OpenRA/OpenRA/pull/19312 "Add Lua Scripting for Carryall.")]
* Added sprites to `Cloak` and previous `CloakTypes` is now `DetectionTypes`. [[#19881](https://github.com/OpenRA/OpenRA/pull/19881 "Add enter-cloak & exit-cloak effect for Cloak")]
* Added support for overriding the `CannotPlaceNotification` per queue. [[#19944](https://github.com/OpenRA/OpenRA/pull/19944 "Add ability to override CannotPlaceNotification per queue")]
* Added support for Tiberian Sun style forest fires via the `SpreadsCondition` trait. [[#18730](https://github.com/OpenRA/OpenRA/pull/18730 "Added Tiberian Sun burning trees")]
* Added a backward moving option for `Mobile`. [[#19393](https://github.com/OpenRA/OpenRA/pull/19393 "Add a backward moving option for mobile")]
* Added `MissileImage` to `NukePower`. [[#19955](https://github.com/OpenRA/OpenRA/pull/19955 "Split NukePower MissileImage from MissileWeapon and make it optional")]
* Added building variant support to `BaseBuilderBotModule`. [[#19941](https://github.com/OpenRA/OpenRA/pull/19941 "Add place variant building for BaseBuilderBotModule.")]
* Added a `NotBefore` TraitInfo tag for expressing optional dependencies. [[#19928](https://github.com/OpenRA/OpenRA/pull/19928 "After NotBefore<> support to control initialization order."), [#20004](https://github.com/OpenRA/OpenRA/pull/20004 "On Locomotor initialization, update blocked cells.")]
* Added support for mods to replace UnitOrderGenerator with their own default. [[#19504](https://github.com/OpenRA/OpenRA/pull/19504 "Allow mods to replace UnitOrderGenerator with their own default.")]
* Added automatic documentation generation for sequences. [[#19986](https://github.com/OpenRA/OpenRA/pull/19986 "Unhardcoded SpriteSequence properties"), [#20087](https://github.com/OpenRA/OpenRA/pull/20087 "Rework sequence documentation plumbing"), [#20268](https://github.com/OpenRA/OpenRA/pull/20268 "Add sprite sequence documentation generation")]
* Added enum types to documentation generation. [[#20284](https://github.com/OpenRA/OpenRA/pull/20284 "Added enum export to documentation generation")]
* Added a sequence check to `PaletteFromEmbeddedSpritePalette` [[#20111](https://github.com/OpenRA/OpenRA/pull/20111 "Added a missing SequenceReferenceAttribute")]
* Added support for specifying defenses in `BaseBuilderBotModule`. [[#20155](https://github.com/OpenRA/OpenRA/pull/20155 "Unhardcode defenses in BaseBuilderBotModule")]
* Added additional performance graph colors. [[#20160](https://github.com/OpenRA/OpenRA/pull/20160 "Additional performance graph colors")]
* Added Tiberian Sun Orca Carryall and Transport exhaust effects [[#18608](https://github.com/OpenRA/OpenRA/pull/18608 "Added Orca Carryall and Transport exhaust effects")]
* Added support for conditional `Demolition`. [[#20341](https://github.com/OpenRA/OpenRA/pull/20341 "Make demolition conditional")]
* Fixed various spelling errors. [[#19839](https://github.com/OpenRA/OpenRA/pull/19839 "Run spell check over solution")]
* Fixed passing of target line color and a wrong comment in `Land` activity. [[#19865](https://github.com/OpenRA/OpenRA/pull/19865 "Update an outdated comment in Land.cs")]
* Fixed odd sprite size "frame hopping". [[#19610](https://github.com/OpenRA/OpenRA/pull/19610 "Fixed odd sprite size 'frame hopping'.")]
* Fixed bogus `SpriteFrameType` channel handling. [[#18938](https://github.com/OpenRA/OpenRA/pull/18938 "Fix bogus SpriteFrameType channel handling"), [#18990](https://github.com/OpenRA/OpenRA/pull/18990 "Fix png regressions")]
* Fixed several depth buffer issues. [[#19561](https://github.com/OpenRA/OpenRA/pull/19561 "Fix several depth buffer issues."), [#19622](https://github.com/OpenRA/OpenRA/pull/19622 "Fix rendering glitches with EnableDepthBuffer disabled.")]
* Fixed Nullable type handling in Lua docs. [[#19201](https://github.com/OpenRA/OpenRA/pull/19201 "Fix Nullable type handling in Lua docs.")]
* Fixed a crash when `GrantExternalConditionWarhead` was granted on an invalid target. [[#19306](https://github.com/OpenRA/OpenRA/pull/19306 "fix AreaBeam + GrantExternalConditionWarhead bug")]
* Fixed AI protection targets being hardcoded. [[#19758](https://github.com/OpenRA/OpenRA/pull/19758 "Fixed AI trying to order around all air unit types and protection targets being hardcoded")]
* Fixed `Aircraft` idle speed ignoring speed modifiers. [[#19453](https://github.com/OpenRA/OpenRA/pull/19453 "Fix aircraft idle speed and turn speed inconsistencies")]
* Fixed `WithIdleOverlay` PlayerPalette editor rendering. [[#19517](https://github.com/OpenRA/OpenRA/pull/19517 "Fix WithIdleOverlay PlayerPalette editor rendering.")]
* Fixed duplicate Actor ID detection in the map editor. [[#19530](https://github.com/OpenRA/OpenRA/pull/19530 "Fix duplicate ActorIDs")]
* Fixed an edge case where the wrong sheet may be mapped to a depth sprite. [[#19563](https://github.com/OpenRA/OpenRA/pull/19563 "Fix an edge case where the wrong sheet may be mapped to a depth sprite.")]
* Fixed formatting issues in the trait/Lua/weapon documentation outputs. [[#19403](https://github.com/OpenRA/OpenRA/pull/19403 "Removed HTML tags from Markdown trait export"), [#19664](https://github.com/OpenRA/OpenRA/pull/19664 "Fixed hashset being translated into set of arrays")]
* Fixed a crash when a capturable actor replaces itself with a non-capturable actor while being captured. [[#19617](https://github.com/OpenRA/OpenRA/pull/19617 "Crash on capture fix")]
* Fixed incorrect path-finding logic around neighbouring cells on different heights. [[#19692](https://github.com/OpenRA/OpenRA/pull/19692 "Fix some incorrect logic in PathGraph.GetConnections")]
* Fixed several issues with audio format implementations. [[#19143](https://github.com/OpenRA/OpenRA/pull/19143 "Made some slight improvements to the AssetBrowser")]
* Fixed the map editor defaulting to save system maps into user directories. [[#19904](https://github.com/OpenRA/OpenRA/pull/19904 "Fixed map saving into writable system directories")] 
* Fixed projectile shadows not being rendered properly with player palettes. [[#19917](https://github.com/OpenRA/OpenRA/pull/19917 "Suffix projectile shadow palette with player name if IsPlayerPalette = true")]
* Fixed `ZRamp` only allowing integer values. [[#19942](https://github.com/OpenRA/OpenRA/pull/19942 "Fix ZRamp only allowing integer values")]
* Fixed the Lua Flash function. [[#19943](https://github.com/OpenRA/OpenRA/pull/19943 "Update variables for Flash lua function.")]
* Fixed `LineBuild`s custom segment checks and the use of `Replacable` with `LineBuild`. [[#19946](https://github.com/OpenRA/OpenRA/pull/19946 "Fix LineBuild custom segment checks and use of Replacable with LineBuild")]
* Fixed Army Spectator tab not using `FactionImages`. [[#19956](https://github.com/OpenRA/OpenRA/pull/19956 "Fix Army Spectator tab not using FactionImages")]
* Fixed tab completion to work for all available commands. [[#20147](https://github.com/OpenRA/OpenRA/pull/20147 "Fix tab completion to work for all available commands.")]
* Fixed faction names not getting truncated inside menu's [[#20176](https://github.com/OpenRA/OpenRA/pull/20176 "Add truncation to FactionLabel"), [#20196](https://github.com/OpenRA/OpenRA/pull/20196 "Truncate faction lobby tooltip"), [#20221](https://github.com/OpenRA/OpenRA/pull/20221 "Adjust faction label width in lobby to fit better when truncated")]
* Fixed `WithMuzzleOverlay` not counting as decoration. [[#20211](https://github.com/OpenRA/OpenRA/pull/20211 "WithMuzzleOverlay is decoration")]
* Fixed some bugs in the internal LongBitSet logic. [[#20314](https://github.com/OpenRA/OpenRA/pull/20314 "Fix some bugs in LongBitSet")]
* Fixed units visually jumping when moving from a custom layer to the ground layer. [[#20334](https://github.com/OpenRA/OpenRA/pull/20334 "Fix subterranean units teleporting to surface and jump jets to ground")]
* Fixed SupportPowers ClockAnimation value being ignored [[#20374](https://github.com/OpenRA/OpenRA/pull/20374 "Fixed SupportPowers ClockAnimation being ignored")]
* Fixed ProductionPalette ClockAnimation and NotBuildableAnimation being ignored. [[#20382](https://github.com/OpenRA/OpenRA/pull/20382 "Fix ProductionPalette ClockAnimation and NotBuildableAnimation being ignored")]
* Fixed weapons with no damage warheads never firing. [[#20349](https://github.com/OpenRA/OpenRA/pull/20349 "Allow weapons with no damage warheads to be fired")]
* Fixed the `HarvesterBotModule` commanding harvesters that cannot be ordered. [[#20465](https://github.com/OpenRA/OpenRA/pull/20465 "HarvesterBotModule should not command harvesters that cannot be ordered")]
* Significantly overhauled map resources and rendering. [[#19059](https://github.com/OpenRA/OpenRA/pull/19059 "Add shadow rendering for resource sprites."), [#19080](https://github.com/OpenRA/OpenRA/pull/19080 "Fix an compiler error on bleed"), [#19090](https://github.com/OpenRA/OpenRA/pull/19090 "Refactor ResourceLayer and implement proper TS Tiberium and Veins logic"), [#19321](https://github.com/OpenRA/OpenRA/pull/19321 "Made the resource layer optional in the map editor"), [#19656](https://github.com/OpenRA/OpenRA/pull/19656 "Fix d2k map editor crash if spice is placed at the edge of map."), [#19789](https://github.com/OpenRA/OpenRA/pull/19789 "Fix a crash in the TSResourceLayer neighbour validation")]
* Replaced hardcoded tilesets with mod-defined tileset loaders. [[#18728](https://github.com/OpenRA/OpenRA/pull/18728 "Replace hardcoded tilesets with mod-defined tileset loaders")]
* Replaced custom placement preview palettes with explicit alpha values. [[#18942](https://github.com/OpenRA/OpenRA/pull/18942 "Remove custom palettes from building placement previews. ")]
* Replaced projectile, `WithParachute` and `WithShadow` shadow palettes with `ShadowColor`. [[#19012](https://github.com/OpenRA/OpenRA/pull/19012 "Remove shadow palette from projectiles and WithShadow")]
* Replaced last uses of 'seconds' with ticks in world simulation. [[#19265](https://github.com/OpenRA/OpenRA/pull/19265 "Replace last uses of 'seconds' with ticks in world simulation"), [#19295](https://github.com/OpenRA/OpenRA/pull/19295 "Use real (milli)seconds for intervalled notifications")]
* Replaced `F` extension with string interpolation. [[#19372](https://github.com/OpenRA/OpenRA/pull/19372 "Replace F extension with string interpolation")]
* Refactored pathfinder API. [[#19814](https://github.com/OpenRA/OpenRA/pull/19814 "Rearrange various API surfaces related to pathfinding."), [#19911](https://github.com/OpenRA/OpenRA/pull/19911 "Fix the shape of the IPathFinder interface, ensure all path searches use it"), [#19993](https://github.com/OpenRA/OpenRA/pull/19993 "Split out a base class for PathGraph."), [#19994](https://github.com/OpenRA/OpenRA/pull/19994 "Add CellCostChanged event to Locomotor."), [#20032](https://github.com/OpenRA/OpenRA/pull/20032 "Fix issues preventing suboptimal path searches."), [#20183](https://github.com/OpenRA/OpenRA/pull/20183 "Fix Harvester to Refinery pathfinding"), [#20399](https://github.com/OpenRA/OpenRA/pull/20399 "Pathing considers reachability of source cells consistently"), [#20494](https://github.com/OpenRA/OpenRA/pull/20494 "Add cell reference HPF crash messages")]
* Refactored internal game loop, OrderManager and netcode. [[#19359](https://github.com/OpenRA/OpenRA/pull/19359 "Cleanup in OrderManager"), [#19398](https://github.com/OpenRA/OpenRA/pull/19398 "Move ConnectionTarget to its own file"), [#19402](https://github.com/OpenRA/OpenRA/pull/19402 "Remove FrameData and update OrderManager"), [#19404](https://github.com/OpenRA/OpenRA/pull/19404 "Replace .F in OrderManager"), [#19422](https://github.com/OpenRA/OpenRA/pull/19422 "Fix crash in OrderManager"), [#19447](https://github.com/OpenRA/OpenRA/pull/19447 "Refactor server orders"), [#19489](https://github.com/OpenRA/OpenRA/pull/19489 "Remove 'X has joined the game.' notification when starting a Skirmish."), [#19451](https://github.com/OpenRA/OpenRA/pull/19451 "Fix NRE with ConnectionStateChanged"), [#19374](https://github.com/OpenRA/OpenRA/pull/19374 "Refactor send and receive Orders loop"), [#19608](https://github.com/OpenRA/OpenRA/pull/19608 "Cleanup in Connection"), [#19634](https://github.com/OpenRA/OpenRA/pull/19634 "Improve separation between OrderManager and Connection."), [#19646](https://github.com/OpenRA/OpenRA/pull/19646 "Update DropClient to always drop Connection"), [#19632](https://github.com/OpenRA/OpenRA/pull/19632 "Move order latency control to the server"), [#19653](https://github.com/OpenRA/OpenRA/pull/19653 "Make the editor use an EchoConnection instead of a local server"), [#19657](https://github.com/OpenRA/OpenRA/pull/19657 "Follow up to making the editor use an EchoConnection"), [#19640](https://github.com/OpenRA/OpenRA/pull/19640 "Overhaul player disconnect plumbing."), [#19650](https://github.com/OpenRA/OpenRA/pull/19650 "Overhaul client ping plumbing."), [#19694](https://github.com/OpenRA/OpenRA/pull/19694 "Minor order protocol revisions"), [#19733](https://github.com/OpenRA/OpenRA/pull/19733 "Add Tick scale plumbing"), [#19958](https://github.com/OpenRA/OpenRA/pull/19958 "Fix network desync"), [#19995](https://github.com/OpenRA/OpenRA/pull/19995 "Return an empty path when a search with no locations is made."), [#20084](https://github.com/OpenRA/OpenRA/pull/20084 "Fix the desync related to owner changes"), [#19607](https://github.com/OpenRA/OpenRA/pull/19607 "Add mediator and remove AddTextNotification from OrderManager"), [#19752](https://github.com/OpenRA/OpenRA/pull/19752 "Netcode time sync"), [#20324](https://github.com/OpenRA/OpenRA/pull/20324 "Fix crash in OrderBuffer") [#20394](https://github.com/OpenRA/OpenRA/pull/20394), [#20486](https://github.com/OpenRA/OpenRA/pull/20486 "Serialize orders for all clients")]
* Refactored and fixed sprite offset/ZRamp/depth handling. [[#19559](https://github.com/OpenRA/OpenRA/pull/19559 "Change DrawSprite calls to provide scales instead of sizes.")]
* Randomized AI idle harvester scan intervals. [[#19194](https://github.com/OpenRA/OpenRA/pull/19194 "Randomize AI idle harvester scan intervals")]
* Completed transition of internal "player stance" terminology to "player relationship". [[#19129](https://github.com/OpenRA/OpenRA/pull/19129 "Rename remaining Stance references to PlayerRelationship.")]
* Improved support for zip files created by external tools. [[#18945](https://github.com/OpenRA/OpenRA/pull/18945 "Updated SharpZipLib")]
* Improved performance of `BlankLoadScreen`. [[#18895](https://github.com/OpenRA/OpenRA/pull/18895 "Improved BlankLoadScreen performance")]
* Improved performance of `FieldLoader`. [[#19205](https://github.com/OpenRA/OpenRA/pull/19205 "FieldLoader, use dictionary for `GetValue` to make it twice as fast.")]
* Improved error handling for aud files with unsupported compression modes. [[#18911](https://github.com/OpenRA/OpenRA/pull/18911 "Removed dead code in the .aud reader"), [#18937](https://github.com/OpenRA/OpenRA/pull/18937 "Parse .aud file metadata correctly")]
* Improved UPnP port-forwarding behaviour. [[#19021](https://github.com/OpenRA/OpenRA/pull/19021 "Fix. Call EndGame in one place of server main loop. Ensure UPnP port …"), [#19114](https://github.com/OpenRA/OpenRA/pull/19114 "Ported back to Mono.Nat and made discovery async")]
* Improved handling of game speed options. [[#19297](https://github.com/OpenRA/OpenRA/pull/19297 "Refactor parts of the GameSpeed system")]
* Improved minimap creation. [[#19572](https://github.com/OpenRA/OpenRA/pull/19572 "Ts minimap polish")]
* Improved the `launch-game.sh` zenity mod selector. [[#19703](https://github.com/OpenRA/OpenRA/pull/19703 "Replace zenity select dropdown with a list")]
* Improved pathfinder performance for long travel distance. [[#19591](https://github.com/OpenRA/OpenRA/pull/19591 "Hierarchical Path Finder"), [#20239](https://github.com/OpenRA/OpenRA/pull/20239 "Fix HierarchicalPathFinder considering some unreachable cells as reachable") [#20312](https://github.com/OpenRA/OpenRA/pull/20312 "Fix crushables and parachuted crates causing HPF to crash."), [#20333](https://github.com/OpenRA/OpenRA/pull/20333 "Fix CrushableBy considering IsAtGroundLevel"), [#20367](https://github.com/OpenRA/OpenRA/pull/20367 "Make the exit cells of the GDI Barracks transient"), [#20401](https://github.com/OpenRA/OpenRA/pull/20401 "Fix Aircraft not updating influence when changing height"), [#20403](https://github.com/OpenRA/OpenRA/pull/20403 "Fix carryall not removing influence when cancelling land activity"), [#20452](https://github.com/OpenRA/OpenRA/pull/20452 "Fix Locomotor IsMoving checks.")]
* Improved weapon documentation. [[#20219](https://github.com/OpenRA/OpenRA/pull/20219 "Add descriptions to all projectiles and warheads")]
* Added documentation to TeslaZap. [[#20249](https://github.com/OpenRA/OpenRA/pull/20249 "Added documentation to TeslaZap")]
* Removed unused code from .aud reader. [[#18911](https://github.com/OpenRA/OpenRA/pull/18911 "Removed dead code in the .aud reader")]
* Removed the incomplete MiniYaml based translation system. [[#18959](https://github.com/OpenRA/OpenRA/pull/18959 "Remove vestigial translation plumbing.")]
* Removed requirement for a palette to be defined for 32bpp assets. [[#19445](https://github.com/OpenRA/OpenRA/pull/19445 "32bpp assets dont need a palette to be defined."), [#19476](https://github.com/OpenRA/OpenRA/pull/19476 "32bpp bullets no longer crash without palette.")]
* Removed requirement for a palette to be defined for terrain. [[#19446](https://github.com/OpenRA/OpenRA/pull/19446 "32bpp terrain does not need a palette.")]
* Removed own implementations of ReadOnlyList and Dictionary. [[#19252](https://github.com/OpenRA/OpenRA/pull/19252 "Remove own impls of Readonlylist and dict")]
* Removed highlight, disabled, and iron curtain palettes. [[#18550](https://github.com/OpenRA/OpenRA/pull/18550 "Remove highlight, disabled, and iron curtain palettes")]
* Removed hard-coded .vqa assumptions from the engine. [[#18773](https://github.com/OpenRA/OpenRA/pull/18773 "Removed hard-coded .vqa assumptions from the engine")]
* Removed obsolete `GenericSelectTarget` base order generator. [[#18820](https://github.com/OpenRA/OpenRA/pull/18820 "Remove GenericSelectTarget")]
* Removed the enforcement of StyleCop rules in thirdparty mods. [[#19615](https://github.com/OpenRA/OpenRA/pull/19615 "Do not enforce mods to use stylecop.")]
* Changed renderer to downscale framebuffer resolution for large world viewports. [[#18940](https://github.com/OpenRA/OpenRA/pull/18940 "Downscale framebuffer resolution for large world viewports.")]
* Updated code style rules. [[#19058](https://github.com/OpenRA/OpenRA/pull/19058 "Turn off 'Add braces (IDE0011)'"), [#19747](https://github.com/OpenRA/OpenRA/pull/19747 "Add an analyzer rule against unused using directives"), [#19801](https://github.com/OpenRA/OpenRA/pull/19801 "Code style rules cleanup"), [#19871](https://github.com/OpenRA/OpenRA/pull/19871 "Added more code style rules"), [#19890](https://github.com/OpenRA/OpenRA/pull/19890 "Code style rules readonly"), [#19894](https://github.com/OpenRA/OpenRA/pull/19894 "Code style rules - object initializers"), [#19896](https://github.com/OpenRA/OpenRA/pull/19896 "Ensure editorconfig naming styles align with StyleCop SA13XX style rules."), [#19953](https://github.com/OpenRA/OpenRA/pull/19953 "Removed unused parameters"), [#20263](https://github.com/OpenRA/OpenRA/pull/20263 "Avoid unneccessary use of LINQ"), [#20264](https://github.com/OpenRA/OpenRA/pull/20264 "Avoid more unneccessary LINQ"), [#20278](https://github.com/OpenRA/OpenRA/pull/20278 "Removed unread private members"), [#20306](https://github.com/OpenRA/OpenRA/pull/20306 "Removed unnecessary value assignments"), [#20364](https://github.com/OpenRA/OpenRA/pull/20364 "Simplify 'default' expression (IDE0034)"), [#20584](https://github.com/OpenRA/OpenRA/pull/20584 "Enforce use of 'var' instead of explicit type")]
* Changed to use pattern matching. [[#19018](https://github.com/OpenRA/OpenRA/pull/19018 "Use pattern matching in FieldSaver"), [#19200](https://github.com/OpenRA/OpenRA/pull/19200 "Change to use pattern matching")]
* Changed BuildingInfluence to track overlapping buildings in the same cell. [[#19294](https://github.com/OpenRA/OpenRA/pull/19294 "Allow BuildingInfluence to track overlapping buildings in the same cell. ")]
* Changed SupportPower descriptors. [[#19669](https://github.com/OpenRA/OpenRA/pull/19669 "Changed SupportPower descriptors")]
* Changed the documentation repository structure [[#20342](https://github.com/OpenRA/OpenRA/pull/20342 "Adapted the documentation build to the new repository structure")]
* Moved sprite scaling support from RenderSprites to Sequences. [[#18986](https://github.com/OpenRA/OpenRA/pull/18986 "Move sprite scaling support from RenderSprites to Sequences")]
* Moved Text notification handling from Game to its own class. [[#19436](https://github.com/OpenRA/OpenRA/pull/19436 "Move Text handling to its own class")]
* Moved a using into the Mono specific code path. [[#19796](https://github.com/OpenRA/OpenRA/pull/19796 "Move a using into the Mono specific code path")]
* Made ISpriteLoader aware of the source file name. [[#19228](https://github.com/OpenRA/OpenRA/pull/19228 "Make ISpriteLoader aware of the source file name.")]
* Made `WithDockingAnimation` optional for sprite harvesters. [[#19940](https://github.com/OpenRA/OpenRA/pull/19940 "Make WithDockingAnimation optional for sprite harvesters")]
* Made `PortableChrono` pausible by conditions. [[#19952](https://github.com/OpenRA/OpenRA/pull/19952 "Make PortableChrono PausibleConditional")]
* Updated code to C#7.3 conventions. [[#18995](https://github.com/OpenRA/OpenRA/pull/18995 "Replace Webclient with HttpClient"), [#19189](https://github.com/OpenRA/OpenRA/pull/19189 "Use expression body syntax"), [#19199](https://github.com/OpenRA/OpenRA/pull/19199 "Nameof syntax"), [#19222](https://github.com/OpenRA/OpenRA/pull/19222 "Replace terniary null checks with coalescing."), [#19998](https://github.com/OpenRA/OpenRA/pull/19998 "Handle exceptions thrown by HttpClient.GetAsync.")]
* Specify interaction bounds relative to the mod tile size. [[#19174](https://github.com/OpenRA/OpenRA/pull/19174 "Specify interaction bounds relative to the mod tile size.")]
* Corrected synchronization between `StartBurstReport` and `FireDelay`. [[#19931](https://github.com/OpenRA/OpenRA/pull/19931 "Corrected StartBurstReport sound synchronisation when used with FireDelay")]
* Trait Changes:
   * `ActorSpawnManager`: Added random range support to `SpawnInterval`. [[#18794](https://github.com/OpenRA/OpenRA/pull/18794 "feat: ActorSpawnManager.SpawnInterval supports 1 or 2 values")]
   * `Carryall`: Added `InitialActor` property for default cargo. [[#19068](https://github.com/OpenRA/OpenRA/pull/19068 "Add InitialActor to Carryall."), [#19620](https://github.com/OpenRA/OpenRA/pull/19620 "Fix Carryall InitialActor creation.")]
   * `Chronoshiftable`: Restrict trait to `Mobile` and `Husk` actors. [[#19243](https://github.com/OpenRA/OpenRA/pull/19243 "Restrict Chronoshiftable trait to Mobile and Husk actors.")]
   * `GrantConditionWhileAiming`: Fixed that condition wasn't revoked after attack stopped for non-turreted actors. [[#19215](https://github.com/OpenRA/OpenRA/pull/19215 "Fixed aiming not propertly stopped.")]
   * `SmokeTrailWhenDamaged`: Trait has been removed. Use `LeavesTrails` instead. [[#19152](https://github.com/OpenRA/OpenRA/pull/19152 "Remove SmokeTrailWhenDamaged")]
   * `WithAimAnimation`: Fixed that it would continue to aim after attack stopped. [[#19215](https://github.com/OpenRA/OpenRA/pull/19215 "Fixed aiming not propertly stopped.")]
   * Renamed `SpawnMPUnits` to `SpawnStartingUnits`, `MPStartUnits` to `StartingUnits`, `MPStartLocations` to `MapStartingLocations`, and `CreateMPPlayers` to `CreateMapPlayers`. [[#18836](https://github.com/OpenRA/OpenRA/pull/18836 "Rename several MP traits")]
   * Renamed `VeteranProductionIconOverlay` to `ProductionIconOverlayManager` and added support for multiple overlays [[#19916](https://github.com/OpenRA/OpenRA/pull/19916 "Implement further customisation options for ProductionIconOverlays."), [#20260](https://github.com/OpenRA/OpenRA/pull/20260)]
   * Added condition support to `Contrail`. [[#19076](https://github.com/OpenRA/OpenRA/pull/19076 "Make Contrail conditional and public")]
   * Added condition support to `ExplosionOnDamageTransition`. [[#19207](https://github.com/OpenRA/OpenRA/pull/19207 "ExplosionOnDamageTransition now Conditional.")]
   * Added condition support to `ActorLostNotification`. [[#19246](https://github.com/OpenRA/OpenRA/pull/19246 "Add condition support to ActorLostNotification.")]
   * Added condition support to `Harvester`. [[#19373](https://github.com/OpenRA/OpenRA/pull/19373 "Make Harvester conditional.")]
   * Added condition support to `WithVoxelWalkerBody`. [[#19932](https://github.com/OpenRA/OpenRA/pull/19932 "Make WithVoxelWalkerBody PausableConditional.")]
   * Added `WithMakeOverlay` trait. [[#19131](https://github.com/OpenRA/OpenRA/pull/19131 "Implement 'glow in the dark' TS animations")]
   * Added facing support to `WithAttackOverlay`. [[#19131](https://github.com/OpenRA/OpenRA/pull/19131 "Implement 'glow in the dark' TS animations")]
   * Added custom palette support to `WithSpriteBody`. [[#19131](https://github.com/OpenRA/OpenRA/pull/19131 "Implement 'glow in the dark' TS animations")]
   * Added `TransparentIndex` to `PaletteFromFile`. [[#19131](https://github.com/OpenRA/OpenRA/pull/19131 "Implement 'glow in the dark' TS animations")]
   * Added `AmmoUsage` property to `Armament` and `Minelayer`. [[#19362](https://github.com/OpenRA/OpenRA/pull/19362 "Allow each armament to define ammo used")]
   * Added `GrantConditionOnTileSet` trait and applied it to igloos in RA and TD. [[#19502](https://github.com/OpenRA/OpenRA/pull/19502 "Fixed igloos being labeled as haystacks")]
   * Added per actor name `CarryableConditions` to `Carryall`. [[#19842](https://github.com/OpenRA/OpenRA/pull/19842 "Add CarryableConditions to Carryall.")]
   * Added `GrantExternalConditionPower` footprint sequence to linting and docs. [[#19884](https://github.com/OpenRA/OpenRA/pull/19884 "Added GrantExternalConditionPower footprint sequence to linting and docs")]
   * Added palette `PaletteFromGreyscale` [[#20044](https://github.com/OpenRA/OpenRA/pull/20044 "Palette enhancements")]
   * Added support for multiple `AttackBase` traits to `With(Turret)AimAnimation` [[#20064](https://github.com/OpenRA/OpenRA/pull/20064 "Make With(Turret)AimAnimation support multiple AttackBase traits")]
   * Added `WithAircraftLandingEffect` [[#18608](https://github.com/OpenRA/OpenRA/pull/18608 "Added Orca Carryall and Transport exhaust effects")]
   * Added start/end color parameters to `Contrail` and bullet/missile trails. [[#20220](https://github.com/OpenRA/OpenRA/pull/20220 "Add contrail color customisation"), [#20420](https://github.com/OpenRA/OpenRA/pull/20420 "Fix RenameContrailProperties UpdateRule")]
   * Added `TrailDelay` to `Contrail`. [[#20220](https://github.com/OpenRA/OpenRA/pull/20220 "Add contrail color customisation")]
   * Fixed field `RemapIndex` requiring a value in `paletteColorPickerPalette`, `FixedColorPalette`, `IndexedPlayerPalette`, `PlayerColorPalette` [[#20044](https://github.com/OpenRA/OpenRA/pull/20044 "Palette enhancements")]
   * Fixed `GrantConditionOnPowerState` not being usable on player actors. [[#20027](https://github.com/OpenRA/OpenRA/pull/20027 "Fix GrantConditionOnPowerState not being usable on player actors")] 

**Utility**

* Fixed memory leaks during map lint checks. [[#19649](https://github.com/OpenRA/OpenRA/pull/19649 "Make yaml check utility load each map separately to reduce memory usage.")]
* Fixed sequences on the world actor not being checked. [[#20112](https://github.com/OpenRA/OpenRA/pull/20112 "Fix sequences only being checked on actors with RenderSprites")]
* Fixed utility exiting with 0 on error. [[#20330](https://github.com/OpenRA/OpenRA/pull/20330 "Fixed utility exiting with 0 on error")]
* Improved lint check error handling. [[#20082](https://github.com/OpenRA/OpenRA/pull/20082 "Report proper errors instead of NREs during trait and weapon linting"), [#20188](https://github.com/OpenRA/OpenRA/pull/20188 "Added try/catch for TypeDictionary errors in Lint code")]
* Added a lint check for trait placement on hardcoded actor names. [[#19239](https://github.com/OpenRA/OpenRA/pull/19239 "Added a lint check for trait placement on hardcoded actor names")]
* Added a lint check for invalid tile definitions. [[#18927](https://github.com/OpenRA/OpenRA/pull/18927 "Replace invalid map tiles with the default on load.")]
* Added a lint check for invalid mouse cursor definitions. [[#17933](https://github.com/OpenRA/OpenRA/pull/17933 "Added a lint check for mouse cursor definitions"), [#19351](https://github.com/OpenRA/OpenRA/pull/19351 "Added a lint check for the harvest cursor"), [#19388](https://github.com/OpenRA/OpenRA/pull/19388 "Improve yaml configuration and lint checks for move cursors")]
* Added a lint check for the Dune 2K building placement preview. [[#19437](https://github.com/OpenRA/OpenRA/pull/19437 "Added linting for the Dune 2000 building placement preview")]
* Added a lint check for maps without playable player. [[#20095](https://github.com/OpenRA/OpenRA/pull/20095 "Add a lint check for maps without playable player")]
* Added a lint check for duplicated palettes. [[#20294](https://github.com/OpenRA/OpenRA/pull/20294 "Make CheckPalettes report duplicate palettes")]
* Added option to run in VSCode. [[#20009](https://github.com/OpenRA/OpenRA/pull/20009 "Added launch profiles for the Utility project")]
* Added EmmyLua export. [[#19763](https://github.com/OpenRA/OpenRA/pull/19763 "Added EmmyLua export")]
* Added ability to run commands directly from utility.cmd on Windows. [[#20010](https://github.com/OpenRA/OpenRA/pull/20010 "Added an option to run utility.cmd programatically")]

**Packaging**

* Added a workaround for a bug in `appimaged` via a fake url parameter. [[#20280](https://github.com/OpenRA/OpenRA/pull/20280 "Added a fake .zsync suffix parameter to pass appimaged linting")]
* Added install rules for Unix man pages. [[#20041](https://github.com/OpenRA/OpenRA/pull/20041 "Fixed man pages missing install rule")]
* Changed toolchain and release packages to use .NET 6 by default. [[#18947](https://github.com/OpenRA/OpenRA/pull/18947 "Update MasterServerPinger to modern approach"), [#17989](https://github.com/OpenRA/OpenRA/pull/17989 "Add support for net 5 for Windows"), [#18955](https://github.com/OpenRA/OpenRA/pull/18955 "Port macOS and Linux release packages to .NET 5"), [#19045](https://github.com/OpenRA/OpenRA/pull/19045 "Fix missing System.Threading.Tasks.Parallel in packaged net5 builds."), [#19026](https://github.com/OpenRA/OpenRA/pull/19026 "Switch macOS and Linux default toolchain to .NET 5."), [#19225](https://github.com/OpenRA/OpenRA/pull/19225 "Fix self-contained packaging."), [#19293](https://github.com/OpenRA/OpenRA/pull/19293 "Remove rcedit after building windows packages."), [#19325](https://github.com/OpenRA/OpenRA/pull/19325 "Move projects properties to Directory.Build.props "), [#19379](https://github.com/OpenRA/OpenRA/pull/19379 "Setup makefile and tasks.json to support vscode debug"), [#19389](https://github.com/OpenRA/OpenRA/pull/19389 "Change makefile/packaging 'RUNTIME=dotnet' to 'RUNTIME=net5'."), [#19687](https://github.com/OpenRA/OpenRA/pull/19687 "Require an explicit launch path for mod registrations."), [#19737](https://github.com/OpenRA/OpenRA/pull/19737 "Fixed the Windows make script always building in Release"), [#19836](https://github.com/OpenRA/OpenRA/pull/19836 "Fixed a null reference exception in make test"), [#19780](https://github.com/OpenRA/OpenRA/pull/19780 "Update to .NET 6"), [#19887](https://github.com/OpenRA/OpenRA/pull/19887 "Apple M1: Point towards arm libraries"), [#19902](https://github.com/OpenRA/OpenRA/pull/19902 "Updated documentation action to .NET 6"), [#20008](https://github.com/OpenRA/OpenRA/pull/20008 "Replace custom MONO symbol with compiler-provided NET5_0_OR_GREATER."), [#20054](https://github.com/OpenRA/OpenRA/pull/20054 "Fixed self contained dotnet builds getting executed by Mono")]
* Modding documentation now requires Python 3. [[#19948](https://github.com/OpenRA/OpenRA/pull/19948 "Rework trait and weapon docs page generation")]
* Fixed several issues with the macOS compatibility build. [[#19539](https://github.com/OpenRA/OpenRA/pull/19539 "Fix several issues with the macOS compatibility build"), [#19886](https://github.com/OpenRA/OpenRA/pull/19886 "Rename macOS compat packages to mono.")]
* Fixed the deduplication mechanism used when building MacOS packages. [[#20070](https://github.com/OpenRA/OpenRA/pull/20070 "MacOS buildpackage: Fix deduplication")]
* Updated the Apple notarisation to XCode 13. [[#20487](https://github.com/OpenRA/OpenRA/pull/20487 "Updated Apple notarisation to XCode 13")]
* Improved Makefile robustness. [[#20069](https://github.com/OpenRA/OpenRA/pull/20069 "Makefile: More robust check-scripts")]
* Improved error handling in shell scripts. [[#20059](https://github.com/OpenRA/OpenRA/pull/20059 "Error handling in shell scripts"), [#20470](https://github.com/OpenRA/OpenRA/pull/20470 "Fixed notarisation stalling the build process")]
* Disabled markup in the error dialogue error messages. [[#20072](https://github.com/OpenRA/OpenRA/pull/20072 "Scripts: Disable markup in error messages")]
* Updated several dependencies to newer versions. [[#19679](https://github.com/OpenRA/OpenRA/pull/19679 "Bump SharpZipLib from 1.3.1 to 1.3.3"), [#19846](https://github.com/OpenRA/OpenRA/pull/19846 "Bumped dependency versions"), [#19897](https://github.com/OpenRA/OpenRA/pull/19897 "Update SDL to 2.0.20"), [#19983](https://github.com/OpenRA/OpenRA/pull/19983 "Update Mono.NAT to version 3.0.3")]
