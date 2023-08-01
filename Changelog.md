This is the changelog for the **next stable release**. The [[changelog for the development branch|Changelog (bleed)]] can be found separately.  Additionally, changes from earlier releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Unreleased Hotfix**
-------------------------

**General improvements**

* Fixed return fire logic ignoring `AutoAttack` priorities. [[#20736](https://github.com/OpenRA/OpenRA/pull/20736 "Fix return fire logic ignoring AutoAttack priorities")]
* Fixed stance icon not updating after loading a save. [[#20759](https://github.com/OpenRA/OpenRA/pull/20759 "fix stance icon not updating when selecting units")]
* Fixed issues with pathfinding. [[#20767](https://github.com/OpenRA/OpenRA/pull/20767 "Fix reversed path searches from inaccessible locations.")]
* Fixed input issues on macOS. [[#20798](https://github.com/OpenRA/OpenRA/pull/20798 "Downgrade SDL to 2.0.22.")]
* Removed the `:` suffix when <kbd>TAB</kbd> completing a nickname in chat. [[#20747](https://github.com/OpenRA/OpenRA/pull/20747)]
* Added a quit button to connection lost panel. [[#20748](https://github.com/OpenRA/OpenRA/pull/20748)]

**Red Alert**

* Fixed paratrooper colors in campaign missions. [[#20732](https://github.com/OpenRA/OpenRA/pull/20732)]
* Added player names next to the super weapon timers. [[#20722](https://github.com/OpenRA/OpenRA/pull/20722 "Add player names to support weapon timers")]

**Engine and Modding**

* Fixed enabling the MP3 format disabling all other formats. [[#20778](https://github.com/OpenRA/OpenRA/pull/20778 "Fixed MP3 detection")]
* Changed how player color remapping works. [[#20708](https://github.com/OpenRA/OpenRA/pull/20708 "Fix colors in gamma space being treated as if they were in linear space"), [#20721](https://github.com/OpenRA/OpenRA/pull/20721 "Add support for dark player colors")]
* Reduced memory usage of dedicated servers. [[#20704](https://github.com/OpenRA/OpenRA/pull/20704 "When running a server, don't load minimap previews into memory.")]

**Packaging**

* Added an option to prefer the dedicated GPUs on Linux laptops when starting via the `.desktop` menu entry. [[#20706](https://github.com/OpenRA/OpenRA/pull/20706 "Add PrefersNonDefaultGPU flag to Desktop Entry")]
* Updated the server launch scripts. [[#20783](https://github.com/OpenRA/OpenRA/pull/20783 "Server launch scripts")]
