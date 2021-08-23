If you just want to run a pre-built version of the code, see [[Installation]].

You can download the OpenRA source code either from the Releases page (we suggest using the `-source.tar.bz2`, which are pre-configured with the correct in-game version strings), or using Git.  If you want to modify OpenRA and share your changes with others then we strongly recommend that you follow the instructions in the [contributing guide](https://github.com/OpenRA/OpenRA/wiki/Contributing) to fetch OpenRA using Git.  If you just want to play OpenRA, the tarballs provide a lower barrier to entry.

If you have an old Git version downloaded and `make all` returns errors, execute `make clean` first to fix those ([#16370](https://github.com/OpenRA/OpenRA/issues/16370)).

### Windows

OpenRA includes a helper script called `make.cmd` that can automatically configure and build the source code without requiring external tools.

You can then run `make.cmd` again and choose the `all` option to compile the code.  Run `launch-game.cmd` and select a mod to launch the game.

If you download the source code using Git and want to play online you must run `make.cmd` with the `version` command to set the in-game version string.  This step is not required if you download the source tarball.

If you'd like to edit or compile the source code using Visual Studio:

* Open **OpenRA.sln** with Visual Studio 2019 or newer. Then Build → Build Solution (F6).
* Right click on the OpenRA project (Solution 'OpenRA') in Solution Explorer → Properties. Change Single startup project into "OpenRA.Game".
* Start the game by going to Debug → Start Without Debugging / Start Debugging. (F5)
* To start a specific default mod in the Windows version, you have to right click on the OpenRA project (Solution 'OpenRA') in Solution Explorer → Properties again, open the configuration manager by clicking the button in the top right, select the dropdown ("Release") in the top left and click <New...>. Add a name for your configuration, select to copy the settings from debug and make sure to check create a new configuration. After that, open in the main menu bar Debugging → "Properties of OpenRA.Game", select the configuration you created and set Game.Mod=ra to the default mod you want to start, for example Game.Mod=cnc or Game.Mod=ts. Save the file, close it and start the mod by going to Debug.
* If you want to run the unit tests, go to the NuGet - Solution tab, in the Browse tab, search for "Nunit3TestAdapter" and install it.

### Linux/Mac
OpenRA uses several external libraries to provide low-level functionality.  Most systems will already include these, but if OpenRA fails to compile or run then you should make sure that these are available:

* [Mono framework](http://www.mono-project.com/download/) (macOS: **Do not** install `mono` via `brew`. This installs libraries to the wrong location for OpenRA)
* [SDL 2](http://www.libsdl.org/download-2.0.php) (Linux only: OpenRA includes a custom macOS dylib)
* [Lua 5.1](http://www.lua.org/) with dev libraries (Linux only: OpenRA includes a custom macOS dylib)'
* Make
* FreeType
* OpenAL
* curl or wget
* unzip
* xdg-utils (Linux only)

Check INSTALL.md for the exact package names on a variety of distros.

From a terminal in the OpenRA source directory:
* Build the source with `make all RUNTIME=mono`
* If you want to play online you must run `make version` to set the in-game version string.  This step is not required if you download the source tarball.
* Run the game with `launch-game.sh`. You can also use the [MonoDevelop IDE](https://www.monodevelop.com/) to edit, build and debug much like Visual Studio.
