This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Development Branch**
-------------------------

**General improvements**

* Performance Improvements. [[#20140](https://github.com/OpenRA/OpenRA/pull/20140 "Fly, use rotating buffer over list to store last 5 positions")]
* Fixed start map not working when the select map changes. [[#20101](https://github.com/OpenRA/OpenRA/pull/20101 "Refactor MapPreviewLogic")]
* Added crushing to ground based husks. [[#20338](https://github.com/OpenRA/OpenRA/pull/20338 "Give husks the ability to crush")]

**Red Alert**

* Added missions:
  * Soviet13b [[#19364](https://github.com/OpenRA/OpenRA/pull/19364 "Add Soviet13b")]

**Engine and Modding**

* Added support for using `InstantlyRepairs` via Lua. [[#20980](https://github.com/OpenRA/OpenRA/pull/20980 "Add InstantlyRepairsProperties")]
* Added support for custom sounds for player leave, join and option change. [[#20050](https://github.com/OpenRA/OpenRA/pull/20050 "Added lobby sounds for leave, join and option change")]
