This is the **changelog for the development branch**, not the [changelog for the current stable release](https://github.com/OpenRA/OpenRA/wiki/Changelog). Archived changelogs from previous releases can be found on the [historical changelogs](https://github.com/OpenRA/OpenRA/wiki/Historical-Changelogs) page.

**Development Branch**
-------------------------

**General improvements**

* Fixed Aircraft with IdleBehavior: ReturnToBase hanging midair when there's no base to return to [[#20406](https://github.com/OpenRA/OpenRA/pull/20406 "Issue20373 aicraft hangs midair")]

**Dune 2000**

* Added a minimum travel distance for the sonic tank beam. [[#20244](https://github.com/OpenRA/OpenRA/pull/20244 "Introduce MinDistance to AreaBeam projectile")]

**Engine and Modding**

* Added `AbortOnResupply` to `AttackFollow` (was `AttackAircraft`) [[#20135](https://github.com/OpenRA/OpenRA/pull/20135 "Move AbortOnResupply from AttackAircraft to AttackFollow")]
* Installer refactor (WIP) [[#20440](https://github.com/OpenRA/OpenRA/pull/20440 "Modular installer part1")]

**Packaging**

* Dispose DependencyContextJsonReader after using [[#20423](https://github.com/OpenRA/OpenRA/pull/20423 "Dispose DependencyContextJsonReader after using")]
