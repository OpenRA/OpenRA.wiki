You can create branches and tag releases via the GitHub interface. If you want to do it manually expand the following section. 
<details>

We'll assume the upstream OpenRA repository is aliased to `upstream`.

**Branching off a new stabilization branch while tagging a new playtest**

* `git fetch upstream`
* `git checkout -b prep-YYMM upstream/bleed`
* `git tag playtest-yyyymmdd`
* `git push upstream playtest-yyyymmdd HEAD`

**Tagging a new playtest during stabilization**

* `git fetch upstream`
* `git checkout -B prep-YYMM upstream/prep-YYMM`
* `git tag playtest-yyyymmdd`
* `git push upstream playtest-yyyymmdd`

**Tagging a release**

* `git fetch upstream`
* `git checkout -B prep-YYMM upstream/prep-YYMM`
* `git tag release-yyyymmdd`
* `git push upstream release-yyyymmdd`
</details>

**Warning:** The current `make version` does not use the latest, but the first tag, so we need an extra commit to separate last playtest and new release. Don't forget to update the branches. [GitHub Actions](https://github.com/OpenRA/OpenRA/actions/workflows/packaging.yml) will automatically start building and deploying the packages at [GitHub releases](https://github.com/OpenRA/OpenRA/releases). The following has to be deployed manually:

* Upload the engine to Resource Centre
* [Deploy documentation](https://github.com/OpenRA/OpenRA/actions/workflows/documentation.yml)
* [Deploy itch.io Packages](https://github.com/OpenRA/OpenRA/actions/workflows/itch.yml)

### Update the Resource Center

See the file `/home/resource/resource-site-update-instructions.md` on the server or contact [@abcdefg30](https://github.com/abcdefg30).

### Announce
* [Update the website and battlefield news](https://github.com/OpenRA/OpenRAWebsiteV3#updating-the-site) with the news, including the current playtest/release tags and the in-game notifier.
* Announce on [Forum](https://forum.openra.net/viewforum.php?f=82) and [Discord](https://discord.com/channels/153649279762694144/256063291330265090/)
* Link it on [Facebook](https://www.facebook.com/openra), [Twitter](https://twitter.com/openra), [Bluesky](https://bsky.app/profile/openra.net), [Reddit](https://www.reddit.com/r/openra/), [Mastodon](https://mastodon.social/@openra)
* Copy the announcement on [ModDB](https://www.moddb.com/games/openra/) which also updates IndieDB.

### Optional
* Send false positive reports of .exe files to [Windows Defender](https://www.microsoft.com/en-us/wdsi/filesubmission?persona=SoftwareDeveloper)
* Update [Chocolatey](https://github.com/OpenRA/Chocolatey)
* Update [Flathub](https://github.com/flathub/net.openra.OpenRA)
* Update [WinGet](https://github.com/microsoft/winget-pkgs/tree/master/manifests/o/OpenRA/OpenRA)