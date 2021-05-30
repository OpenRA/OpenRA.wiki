This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Development Branch**
-------------------------

**General improvements**

* Added a random faction indicator in the in-game player list. [[#18980](https://github.com/OpenRA/OpenRA/pull/18980)]
* Added a "structure sold" notification when selling buildings. [[#19043](https://github.com/OpenRA/OpenRA/pull/19043)]
* Added a Fluent based translation system. [[#18965](https://github.com/OpenRA/OpenRA/pull/18965)]
* Fixed map-player bots not working on dedicated servers. [[#19418](https://github.com/OpenRA/OpenRA/pull/19418)]
* Fixed custom map previews failing to load on the multiplayer server list. [[#19322](https://github.com/OpenRA/OpenRA/pull/19322)]
* Fixed aircraft not dropping targets when all valid weapons are out of ammo. [[#18511](https://github.com/OpenRA/OpenRA/pull/18511)]
* Fixed crashes related to special unicode character and Lua scripting. [[#19160](https://github.com/OpenRA/OpenRA/pull/19160)]
* Fixed a rare crash if a unit is killed while collecting a level-up crate. [[#19305](https://github.com/OpenRA/OpenRA/pull/19305)]
* Fixed Move jumpy-ness and occasional facing mismatch. [[#19220](https://github.com/OpenRA/OpenRA/pull/19220), [#19349](https://github.com/OpenRA/OpenRA/pull/19349)]
* Fixed possible endless loop in replay recorder while opening save file. [[#19209](https://github.com/OpenRA/OpenRA/pull/19209)]
* Fixed a crash when using legacy GL. [[#19369](https://github.com/OpenRA/OpenRA/pull/19369)]
* Fixed that server could freeze under certain circumstances. [[#19429](https://github.com/OpenRA/OpenRA/pull/19429)]
* Changed harvesters to only search for refineries when needing to unload. [[#18586](https://github.com/OpenRA/OpenRA/pull/18586)]
* Removed unnecessary chrome yaml declarations. [[#18436](https://github.com/OpenRA/OpenRA/pull/18436)]
* Removed global fallback to software cursors on error in favor of per-cursor fallback. [[#19387](https://github.com/OpenRA/OpenRA/pull/19387)]
* Overhauled MapPreview rule loading. [[#19317](https://github.com/OpenRA/OpenRA/pull/19317)]
* Performance improvements. [[#18792](https://github.com/OpenRA/OpenRA/pull/18792), [#18806](https://github.com/OpenRA/OpenRA/pull/18806), [#19056](https://github.com/OpenRA/OpenRA/pull/19056), [#19066](https://github.com/OpenRA/OpenRA/pull/19066), [#19095](https://github.com/OpenRA/OpenRA/pull/19095), [#19166](https://github.com/OpenRA/OpenRA/pull/19166), [#19173](https://github.com/OpenRA/OpenRA/pull/19173), [#19210](https://github.com/OpenRA/OpenRA/pull/19210), [#19223](https://github.com/OpenRA/OpenRA/pull/19223), [#19242](https://github.com/OpenRA/OpenRA/pull/19242), [#19264](https://github.com/OpenRA/OpenRA/pull/19264), [#19300](https://github.com/OpenRA/OpenRA/pull/19300), [#19269](https://github.com/OpenRA/OpenRA/pull/19269), [#19342](https://github.com/OpenRA/OpenRA/pull/19342), [#18670](https://github.com/OpenRA/OpenRA/pull/18670)]
* Overhauled player color logic. [[#19335](https://github.com/OpenRA/OpenRA/pull/19335)]

**Red Alert**

* Fixed paratroopers showing two shadows. [[#19315](https://github.com/OpenRA/OpenRA/pull/19315)]
* Fixed ore mines overlapping the artwork of Service Depots. [[#19137](https://github.com/OpenRA/OpenRA/pull/19137)]
* Added missions Allies 05b and 05c. [[#19119](https://github.com/OpenRA/OpenRA/pull/19119), [#19155](https://github.com/OpenRA/OpenRA/pull/19155)]
* Added missions Soviet 10, 11a and 11b. [[#19158](https://github.com/OpenRA/OpenRA/pull/19158), [#19165](https://github.com/OpenRA/OpenRA/pull/19165), [#19191](https://github.com/OpenRA/OpenRA/pull/19191)]
* Added Counterstrike mission `Fall of Greece 2: Evacuation`. [[#19179](https://github.com/OpenRA/OpenRA/pull/19179)]
* Added Counterstrike mission `Siberian Conflict 3: Wasteland`. [[#18997](https://github.com/OpenRA/OpenRA/pull/18997)]
* Added Ant campaign mission 03. [[#19042](https://github.com/OpenRA/OpenRA/pull/19042)]
* Added Aftermath mission `In the Nick of Time`. [[#19081](https://github.com/OpenRA/OpenRA/pull/19081)]
* Added naval unit rewards for crates collected in the water. [[#19266](https://github.com/OpenRA/OpenRA/pull/19266)]
* Polished barrel explosions. [[#19127](https://github.com/OpenRA/OpenRA/pull/19127)]
* Polished several miscellaneous aspects in some missions. [[#19120](https://github.com/OpenRA/OpenRA/pull/19120), [#19169](https://github.com/OpenRA/OpenRA/pull/19169), [#19273](https://github.com/OpenRA/OpenRA/pull/19273), [#19292](https://github.com/OpenRA/OpenRA/pull/19292), [#19350](https://github.com/OpenRA/OpenRA/pull/19350), [#19392](https://github.com/OpenRA/OpenRA/pull/19392)]
* Changed Technicians to have their own selection class. [[#19251](https://github.com/OpenRA/OpenRA/pull/19251)]
* Lowered selection priority of Thief. [[#19301](https://github.com/OpenRA/OpenRA/pull/19301)]

**Tiberian Dawn**

* Fixed civilian field terrain overlapping the artwork of Repair Facilities. [[#19137](https://github.com/OpenRA/OpenRA/pull/19137)]
* Fixed and improved several smaller issues in various missions. [[#19139](https://github.com/OpenRA/OpenRA/pull/19139), [#19412](https://github.com/OpenRA/OpenRA/pull/19412)]
* Fixed visceroids collecting crates. [[#19395](https://github.com/OpenRA/OpenRA/pull/19395)]
* Removed the unused multi-directional landing craft. [[#19153](https://github.com/OpenRA/OpenRA/pull/19153)]
* Removed 'Civilian killed' EVA notification. [[#19285](https://github.com/OpenRA/OpenRA/pull/19285)]

**Dune 2000**

* Changed "Battlefield Control" label for system messages to "Mentat". [[#18044](https://github.com/OpenRA/OpenRA/pull/18044)]
* Fixed a script error in Harkonnen 08. [[#19344](https://github.com/OpenRA/OpenRA/pull/19344)]
* Fixed Atreides silo using wrong frames in damaged state. [[#19409](https://github.com/OpenRA/OpenRA/pull/19409)]
* Fixed the impact sound of the Devastator's warhead. [[#19411](https://github.com/OpenRA/OpenRA/pull/19411)]

**Map Editor**

* Fixed invalid tiles being saved to disk. [[#18927](https://github.com/OpenRA/OpenRA/pull/18927)]

**Engine and Modding**

* Added a loader for MEG V3 files. [[#18443](https://github.com/OpenRA/OpenRA/pull/18443)]
* Added a loader for Microsoft ADPCM WAV files. [[#19125](https://github.com/OpenRA/OpenRA/pull/19125)]
* Added sprite loaders for C&C Remastered Collection. [[#18543](https://github.com/OpenRA/OpenRA/pull/18543)]
* Added engine support for RGBA remap hue/saturation colour shifts. [[#19367](https://github.com/OpenRA/OpenRA/pull/19367)]
* Added a loader for WSA files. [[#17984](https://github.com/OpenRA/OpenRA/pull/17984)]
* Added a lint check for trait placement on hardcoded actor names. [[#19239](https://github.com/OpenRA/OpenRA/pull/19239)]
* Added a lint check for invalid tile definitions. [[#18927](https://github.com/OpenRA/OpenRA/pull/18927)]
* Added a lint check for invalid mouse cursor definitions. [[#17933](https://github.com/OpenRA/OpenRA/pull/17933), [#19351](https://github.com/OpenRA/OpenRA/pull/19351), [#19388](https://github.com/OpenRA/OpenRA/pull/19388)]
* Added multi-sheet/palette rendering to TerrainSpriteLayer. [[#18982](https://github.com/OpenRA/OpenRA/pull/18982)]
* Added alpha support to TerrainSpriteLayer. [[#19172](https://github.com/OpenRA/OpenRA/pull/19172)]
* Added support for displaying voxels in the asset browser. [[#17803](https://github.com/OpenRA/OpenRA/pull/17803)]
* Added support for custom settings panels. [[#18948](https://github.com/OpenRA/OpenRA/pull/18948)]
* Added support to detect game installations by uninstaller location. [[#18916](https://github.com/OpenRA/OpenRA/pull/18916)]
* Added `Cursor` override for buttons and new `ButtonCursor`, `DefaultCursor`, `WorldSelectCursor`, `WorldDefaultCursor` chrome metric properties. [[#18458](https://github.com/OpenRA/OpenRA/pull/18458)]
* Added alpha support to sequences. [[#19122](https://github.com/OpenRA/OpenRA/pull/19122)]
* Added support to RgbaColorRenderer for BlendMode to be changed. [[#18565](https://github.com/OpenRA/OpenRA/pull/18565)]
* Added a hidden `Game.EnableDiscordService` setting to disable the Discord client integration. [[#19343](https://github.com/OpenRA/OpenRA/pull/19343)]
* Added EngineRootPath csproj property to simplify SDK inheritance. [[#19413](https://github.com/OpenRA/OpenRA/pull/19413)]
* Added ValidRelationships checks to BlocksProjectiles and Gate. [[#18796](https://github.com/OpenRA/OpenRA/pull/18796)]
* Fixed bogus `SpriteFrameType` channel handling. [[#18938](https://github.com/OpenRA/OpenRA/pull/18938), [#18990](https://github.com/OpenRA/OpenRA/pull/18990)] 
* Fixed Nullable type handling in Lua docs. [[#19201](https://github.com/OpenRA/OpenRA/pull/19201)]
* Fixed a crash when `GrantExternalConditionWarhead` was granted on an invalid target. [[#19306](https://github.com/OpenRA/OpenRA/pull/19306)]
* Significantly overhauled map resources and rendering. [[#19059](https://github.com/OpenRA/OpenRA/pull/19059), [#19080](https://github.com/OpenRA/OpenRA/pull/19080), [#19090](https://github.com/OpenRA/OpenRA/pull/19090), [#19321](https://github.com/OpenRA/OpenRA/pull/19321)]
* Replaced hardcoded tilesets with mod-defined tileset loaders. [[#18728](https://github.com/OpenRA/OpenRA/pull/18728)]
* Replaced custom placement preview palettes with explicit alpha values. [[#18942](https://github.com/OpenRA/OpenRA/pull/18942)]
* Replaced projectile, `WithParachute` and `WithShadow` shadow palettes with `ShadowColor`. [[#19012](https://github.com/OpenRA/OpenRA/pull/19012)]
* Replaced last uses of 'seconds' with ticks in world simulation. [[#19265](https://github.com/OpenRA/OpenRA/pull/19265), [#19295](https://github.com/OpenRA/OpenRA/pull/19295)]
* Replaced `F` extension with string interpolation. [[#19372](https://github.com/OpenRA/OpenRA/pull/19372)]
* Refactored internal game loop and netcode (WIP). [[#19398](https://github.com/OpenRA/OpenRA/pull/19398), [#19402](https://github.com/OpenRA/OpenRA/pull/19402), [#19404](https://github.com/OpenRA/OpenRA/pull/19404), [#19422](https://github.com/OpenRA/OpenRA/pull/19422)]
* Randomized AI idle harvester scan intervals. [[#19194](https://github.com/OpenRA/OpenRA/pull/19194)]
* Completed transition of internal "player stance" terminology to "player relationship". [[#19129](https://github.com/OpenRA/OpenRA/pull/19129)]
* Improved support for zip files created by external tools. [[#18945](https://github.com/OpenRA/OpenRA/pull/18945)]
* Improved performance of `BlankLoadScreen`. [[#18895](https://github.com/OpenRA/OpenRA/pull/18895)]
* Improved performance of `FieldLoader`. [[#19205](https://github.com/OpenRA/OpenRA/pull/19205)]
* Improved error handling for aud files with unsupported compression modes. [[#18911](https://github.com/OpenRA/OpenRA/pull/18911), [#18937](https://github.com/OpenRA/OpenRA/pull/18937)]
* Improved UPnP port-forwarding behaviour. [[#19021](https://github.com/OpenRA/OpenRA/pull/19021), [#19114](https://github.com/OpenRA/OpenRA/pull/19114)]
* Improved handling of game speed options. [[#19297](https://github.com/OpenRA/OpenRA/pull/19297)]
* Removed unused code from .aud reader. [[#18911](https://github.com/OpenRA/OpenRA/pull/18911)]
* Removed the incomplete MiniYaml based translation system. [[#18959](https://github.com/OpenRA/OpenRA/pull/18959)]
* Removed own implementations of ReadOnlyList and Dictionary. [[#19252](https://github.com/OpenRA/OpenRA/pull/19252)]
* Removed highlight, disabled, and iron curtain palettes. [[#18550](https://github.com/OpenRA/OpenRA/pull/18550)]
* Removed hard-coded .vqa assumptions from the engine. [[#18773](https://github.com/OpenRA/OpenRA/pull/18773)]
* Removed obsolete `GenericSelectTarget` base order generator. [[#18820](https://github.com/OpenRA/OpenRA/pull/18820)]
* Changed renderer to downscale framebuffer resolution for large world viewports. [[#18940](https://github.com/OpenRA/OpenRA/pull/18940)]
* Changed style rules to not highlight missing braces for oneliners in VSCode. [[#19058](https://github.com/OpenRA/OpenRA/pull/19058)]
* Changed to use pattern matching. [[#19018](https://github.com/OpenRA/OpenRA/pull/19018), [#19200](https://github.com/OpenRA/OpenRA/pull/19200)]
* Changed BuildingInfluence to track overlapping buildings in the same cell. [[#19294](https://github.com/OpenRA/OpenRA/pull/19294)]
* Moved sprite scaling support from RenderSprites to Sequences. [[#18986](https://github.com/OpenRA/OpenRA/pull/18986)]
* Made ISpriteLoader aware of the source file name. [[#19228](https://github.com/OpenRA/OpenRA/pull/19228)]
* Updated code to C#7.3 conventions. [[#18995](https://github.com/OpenRA/OpenRA/pull/18995), [#19189](https://github.com/OpenRA/OpenRA/pull/19189), [#19199](https://github.com/OpenRA/OpenRA/pull/19199), [#19222](https://github.com/OpenRA/OpenRA/pull/19222)]
* Specify interaction bounds relative to the mod tile size. [[#19174](https://github.com/OpenRA/OpenRA/pull/19174)]
* Trait Changes:
   * `ActorSpawnManager`: Added random range support to `SpawnInterval`. [[#18794](https://github.com/OpenRA/OpenRA/pull/18794)]
   * `Carryall`: Added `InitialActor` property for default cargo. [[#19068](https://github.com/OpenRA/OpenRA/pull/19068)]
   * `Chronoshiftable`: Restrict trait to `Mobile` and `Husk` actors. [[#19243](https://github.com/OpenRA/OpenRA/pull/19243)]
   * `GrantConditionWhileAiming`: Fixed that condition wasn't revoked after attack stopped for non-turreted actors. [[#19215](https://github.com/OpenRA/OpenRA/pull/19215)]
   * `SmokeTrailWhenDamaged`: Trait has been removed. Use `LeavesTrails` instead. [[#19152](https://github.com/OpenRA/OpenRA/pull/19152)]
   * `WithAimAnimation`: Fixed that it would continue to aim after attack stopped. [[#19215](https://github.com/OpenRA/OpenRA/pull/19215)]
   * Renamed `SpawnMPUnits` to `SpawnStartingUnits`, `MPStartUnits` to `StartingUnits`, `MPStartLocations` to `MapStartingLocations`, and `CreateMPPlayers` to `CreateMapPlayers`. [[#18836](https://github.com/OpenRA/OpenRA/pull/18836)]
   * Added condition support to `Contrail`. [[#19076](https://github.com/OpenRA/OpenRA/pull/19076)]
   * Added condition support to `ExplosionOnDamageTransition`. [[#19207](https://github.com/OpenRA/OpenRA/pull/19207)]
   * Added condition support to `ActorLostNotification`. [[#19246](https://github.com/OpenRA/OpenRA/pull/19246)]
   * Added `WithMakeOverlay` trait. [[#19131](https://github.com/OpenRA/OpenRA/pull/19131)]
   * Added facing support to `WithAttackOverlay`. [[#19131](https://github.com/OpenRA/OpenRA/pull/19131)]
   * Added custom palette support to `WithSpriteBody`. [[#19131](https://github.com/OpenRA/OpenRA/pull/19131)]
   * Added `TransparentIndex` to `PaletteFromFile`. [[#19131](https://github.com/OpenRA/OpenRA/pull/19131)]

**Packaging**

* Changed script to remove rcedit after building windows packages. [[#19293](https://github.com/OpenRA/OpenRA/pull/19293)]
* Switched release packages to .NET 5. [[#18947](https://github.com/OpenRA/OpenRA/pull/18947), [#17989](https://github.com/OpenRA/OpenRA/pull/17989), [#18955](https://github.com/OpenRA/OpenRA/pull/18955), [#19045](https://github.com/OpenRA/OpenRA/pull/19045), [#19026](https://github.com/OpenRA/OpenRA/pull/19026), [#19225](https://github.com/OpenRA/OpenRA/pull/19225), [#19325](https://github.com/OpenRA/OpenRA/pull/19325), [#19379](https://github.com/OpenRA/OpenRA/pull/19379)]
