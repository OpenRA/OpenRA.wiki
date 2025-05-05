# Welcome to the *OpenRA* project.

OpenRA is an open-source reimplementation of Westwood's _Command & Conquer: Red Alert_ game engine, updated to use the hardware acceleration of modern video cards using OpenGL and cross-platform positional sound built upon OpenAL. It runs on Windows, Linux and macOS. Feel free to improve upon OpenRA. The development process is public and open to everyone. We are happy to include your patches after a code review.

* **[[FAQ]]** - Frequently Asked Questions
* [[Installation]] ![Downloads](https://img.shields.io/github/downloads/openra/openra/total) ![Chocolatey](https://img.shields.io/chocolatey/dt/openra?label=Chocolatey) ![Flathub](https://img.shields.io/flathub/downloads/net.openra.OpenRA?label=Flathub) [![Packaging status](https://repology.org/badge/tiny-repos/openra.svg)](https://repology.org/project/openra/versions)
* [[Hotkeys]]
* [[Settings]]
* [[Changelog]]
  * [[development branch|Changelog (bleed)]]
  * [[historical|Historical Changelogs]]
  * [[historical (2015 and older)|Historical Changelogs (2015 and older)]]
* [Community Discord Server](https://discord.openra.net) - Primary communications channel ![Shield](https://img.shields.io/discord/153649279762694144?style=social&logo=discord)
* [[Media]] - A guide on how to use OpenRA media to spread your message

### Community Resources

* [Server Browser](https://openra.net/games/) - List of current OpenRA games ![Master](https://img.shields.io/website?label=master&up_message=online&url=https%3A%2F%2Fmaster.openra.net)
* [Master Server Stats](https://activity.openra.net/) - Player activity graphs ![Master Server Stats](https://img.shields.io/website?label=activitiy&up_message=online&url=https%3A%2F%2Factivity.openra.net)
* [API Reference](https://docs.openra.net) - Documentation for modders [![Documentation Status](https://readthedocs.org/projects/openra/badge/?version=release)](https://docs.openra.net/en/release/?badge=release)
* [OpenRA - Resources](https://resource.openra.net) - Exchange units, maps and replays ![Resources](https://img.shields.io/website?label=resources&up_message=online&url=https%3A%2F%2Fresource.openra.net)
* IRC: [#openra](ircs://irc.libera.chat:6697/openra) on Libera.Chat ([webchat](https://web.libera.chat/#openra))
* [Forums](https://forum.openra.net) - Bulletin Board ![Forums](https://img.shields.io/website?label=forum&up_message=online&url=https%3A%2F%2Fforum.openra.net)
* [X](https://twitter.com/openra) ![Follower](https://img.shields.io/twitter/follow/openra)
* [Reddit](https://www.reddit.com/r/openra/) ![Redditors](https://img.shields.io/reddit/subreddit-subscribers/openra?style=social)
* [YouTube](https://www.youtube.com/c/OpenRA_Engine) ![Subscribers](https://img.shields.io/youtube/channel/subscribers/UCRoiPL1J4K1-EhQeNazrYig)
* [Mastodon](https://mastodon.social/@openra) ![Follow](https://img.shields.io/mastodon/follow/113545619323667788)
* [Facebook](https://facebook.com/openra)
* [Bluesky](https://bsky.app/profile/openra.net)
* [Game Replays](https://www.gamereplays.org/openra/)
* [PC Gaming Wiki](https://pcgamingwiki.com/wiki/OpenRA)
* [OpenRA Editing Forums](https://ppmforums.com/index.php?f=929) at Project Perfect Mod
* [OpenRA 1v1 Ladder](http://oraladder.net/)
* [Red Alert Global League](https://ragl.org)
* [UptimeRobot](https://stats.uptimerobot.com/zDlwMS84DQ) ![Uptime Robot ratio (7 days)](https://img.shields.io/uptimerobot/ratio/7/m795439870-fa67ad094fa91fe56456034c)
* [ModDB](https://www.moddb.com/games/openra) 

<a href="https://www.moddb.com/games/openra" title="View OpenRA on ModDB"><img src="https://button.moddb.com/popularity/medium/games/14718.png" alt="OpenRA"></a>

## Guides

* [[Playing the game]] - Learn the basics of gameplay
* [ORA Academy Discord](http://academy.openra.net/) - Learn how to play competitively
* [[Making maps guide|Mapping]]  - Learn how to make maps with easy and advanced settings
* [[Modding Guide]] - Learn how to make additional mods for the game, beyond RA and C&C
* [[Dedicated Server]] - Instructions on how to run an OpenRA game server
* [[Audio guide]] - How to edit, convert to aud and implement it on maps, units, and mods
* [[Pixelart]] - 3D models to sprite tutorials and other fileformat conversions

## Development Topics

* **[[Development Goals]]** - A description of our philosophy and long-term goals
* **[Documentation](https://docs.openra.net/en/release/)** -  Automatically generated modding reference
* **[[Contributing]]** - Detailed guide on how to contribute to the project ![Contributors](https://img.shields.io/github/contributors/OpenRA/OpenRA)
  * [[Reviewing]]
* **[[Compiling]]** - How to set up your development environment [![Continuous Integration](https://img.shields.io/github/actions/workflow/status/OpenRA/OpenRA/ci.yml)](https://github.com/OpenRA/OpenRA/actions/workflows/ci.yml) 
* [[Branches and Releases]] - Source code organization and schedules ![commits since release](https://img.shields.io/github/commits-since/OpenRA/OpenRA/latest/bleed)
* [License](https://github.com/OpenRA/OpenRA/blob/bleed/COPYING) - Legal blurb about Free/Libre Open-Source Software ![GPL](https://img.shields.io/github/license/OpenRA/OpenRA)
* [[Coding Standard]] - please follow those when contributing patches
* [[Playtest or Release Checklist]] - how to fire up the build server and quality assurance
* [OpenHub Code Metrics](https://www.openhub.net/p/openra) ![Badge](https://www.openhub.net/p/openra/widgets/project_thin_badge.gif)

### Architecture and Notes

* [[Hacking]] - Understand the organization of the source code and some architecture notes
* [[Mod manifest]] - Structure and meaning of `mod.yaml` entries
* [[Sequences]] Introduction and Initialization - How to define sprite animation sequences
* [[Palettes and Remaps]] - How player colors are applied to sprites
* [[World Coordinate System]] - Differences between map and world coordinates
* **[Traits](https://docs.openra.net/en/release/traits/)** - Documentation of the available YAML rules
  * [Traits (playtest)](https://docs.openra.net/en/playtest/sprite-sequences/) - Documentation of the upcoming new YAML rules
  * [Traits (bleed)](https://docs.openra.net/en/bleed/sprite-sequences/) - Documentation of the upcoming new YAML rules
* **[[Map scripting]]** - How to write mission scripts in Lua
  * [Lua API](https://docs.openra.net/en/release/lua/), [Lua API (playtest)](https://docs.openra.net/en/playtest/lua/), and [Lua API (bleed)](https://docs.openra.net/en/bleed/lua/)
* [[Veterancy]] - How the unit promotion system works

### Other Topics

* [[Reverse Engineering]] - Documentation on Westwood game files
* [[Translation]] - Localization
* [[Glossary]] - Abbreviations and developer slang explained