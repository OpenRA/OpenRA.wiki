**The map scripting feature of OpenRA allows you to create custom shellmaps, minigames, single player/co-op missions and more.**  

The [Lua scripting language](http://lua.org/) is used in OpenRA for scripting maps. There is no need to download Lua from the website; a custom build of Lua is included with recent versions of the game.
A basic guide to Lua can be found on the [`Programming in Lua (first edition)`](http://www.lua.org/pil/contents.html#P1) page.

IDE support
-----------
You can use any programmer's text editor or [Lua supporting IDE](http://lua-users.org/wiki/LuaIntegratedDevelopmentEnvironments) (integrated development environment).

### Visual Studio Code
Download the [OpenRA Visual Studio Code Lua extension](https://marketplace.visualstudio.com/items?itemName=openra.vscode-openra-lua) to get [[Lua-API]] auto-completion and map globals (requires pressing the `Reload` button in the popup at the bottom). You can then leverage the Lua language server for enhanced error detection.

:bulb: **Pro-Tip:** On an empty `.lua` file, press <kbd>CTRL</kbd> + <kbd>SPACE</kbd> then select `New OpenRA mission script` and press <kbd>ENTER</kbd> to get a skeleton of the required functions.

![intelli sense](https://media.discordapp.net/attachments/809254981151752202/900403642048344104/unknown.png)

### ZeroBrane Studio
[ZeroBrane Studio](https://studio.zerobrane.com/) is cross-platform Open Source Lua IDE. Download the 
[openra.lua](https://raw.githubusercontent.com/pkulchenko/ZeroBranePackage/master/openra.lua) file and place it in `ZBS/packages/` or `HOME/.zbstudio/packages`. Then restart and select `Project` - `Lua Interpreter` - `OpenRA`. The file then gets code completion and tooltips based on the [[Lua-API]] definition.

![ZeroBrane Studio OpenRA Lua](https://i.imgur.com/wsh2oKP.png)

Setting up Lua for your map
---------------------------

This guide assumes you have knowledge of creating and editing OpenRA maps (See [[Mapping]]).

Lua script code is to be contained in one or more `.lua` files within the map archive, next to `map.yaml` and `map.bin`. All script files for a particular map must be within the map's archive.

See [Lua-API](https://docs.openra.net/en/release/lua/) for more details.

Examples
--------

- [Single-Player Missions](https://github.com/OpenRA/OpenRA/search?l=lua&q=mission&type=Code)
- [Red Alert Shellmap](https://github.com/OpenRA/OpenRA/tree/bleed/mods/ra/maps/desert-shellmap)
- [Dune 2000 Shellmap](https://github.com/OpenRA/OpenRA/tree/bleed/mods/d2k/maps/shellmap)

#### See also
 - [[Mapping]]
 - [[Custom Paradrops on a Map]]
 - [[Triggers]]
 - [[Setting a patrol]]
 - [[Making Production Buildings on a Map]]
 - [[Tiberian Dawn Mission Manual]] and [[The Red Alert Single Player Mission Creation Guide]] for Details on the original ini Missions (explaining Triggers, Teamtypes, ...)