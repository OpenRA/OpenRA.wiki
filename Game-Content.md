Automatic installation (recommended)
-----

On the first run the game will ask whether you want to download a stripped down version automatically as both the full motion video and music soundtrack are optional. For the full experience you should install the complete asset set from the original game CD.

OpenRA can automatically copy this additional content if you have the original games installed via C&C The Ultimate Collection on Origin (Windows only), or insert/mount a CD/DVD/disc image of the original freeware or The First Decade releases. Open "Manage Content" from the main game menu and press the "Detect Disc or Installation" button.

-----
### Downloading Original Game CDs
Red Alert and Tiberian Dawn have been released by EA Games as freeware. Download the CD-Images here:

TD + Covert Operations (3 files), Red Alert + Aftermath + Counterstrike (4 files), Tiberian Sun + Firestorm (1 file)
* [CNCNZ.com](http://www.cncnz.com/features/freeware-classic-command-conquer-games/) (8 files)

Red Alert (no expansions)
* [Archive - EA.com](http://web.archive.org/web/20080913232303/http://www.ea.com/redalert/news-detail.jsp?id=62) (2 files)
* [ppmsite.com](http://www.ppmsite.com/forum/viewtopic.php?t=36408) (2 files)
  
Tiberian Dawn (no expansion)
* [ModDB.com](http://www.moddb.com/games/cc-gold/downloads/cc-gold-full-game) (1 file)
* [ppmsite.com](http://www.ppmsite.com/forum/viewtopic.php?t=36407) (2 files)

Please keep in mind that the CD extracting algorithm is hard-coded to those CD-Images. Localized installation CDs and expansion packs will not work. The BitLocker drive encryption feature has been reported to cause issues with the CD detection, so try removing any encrypted external drives if you encounter problems. OpenRA can also copy the assets from the games installed via EA's Origin client.

### Game media within Linux (normal installation)
When running OpenRA directly without sandboxing, and adding the original game content from a game ISO image, you have multiple path options:
- `/media/openra`
- `/media/{user}/openra`
- `/mnt/openra`

Example:
```
$ mount -o loop CD1_ALLIED_DISC.ISO /media/openra
```
 
### Game media within Linux Flatpak installation
By default the [OpenRA Flatpak](https://flathub.org/apps/details/net.openra.OpenRA) has no access to files on your system; it is sandboxed. When trying to add the original game content from a game CD or .ISO image this poses a problem: OpenRA cannot find those files. This can be solved by allowing the OpenRA Flatpak access to a path on your system where you make the game content available.

After extracting the downloaded archives you end up with .ISO CD image files. These can be mounted to make the files available. There are multiple way to do this, one of the most simple is right-clicking the .ISO file in your file manager and selecting "Open with Disk Image Mounter". The disc image is now mounted and made available in your system's file tree. On Fedora this is usually somewhere within `/run/media` and on Ubuntu usually within `/media`. 

Now you can allow the OpenRA Flatpak access to this path by opening a terminal, checking where the files are and typing a single instruction for the Flatpak's permission system. Let's see where the files of the RA Allied CD are made available on my Fedora system:

```
$ mount | grep iso9660 | cut -d' ' -f3
/run/media/<username>/CD1
```

This can be multiple paths when you mounted multiple images at once. The important part is the path they all share: `/run/media` in my case. Let's instruct Flatpak to allow OpenRA access to that path:
```
$ sudo flatpak override --filesystem=/run/media net.openra.OpenRA
```

I (re)started OpenRA after this and it was now able to automatically find and install the game content files.

### Linux Snap
We assume that OpenRA has been installed by:

```
$ sudo snap install openra
```

In this case, OpenRA is also sandboxed and can't access the Game CD or .ISO image. This can be resolved with the following command

```
$ sudo connect openra:removable-media
```

## Manual installation
An [unofficial guide to installing the files manually](https://gist.github.com/abcdefg30/a4fe1110c2727c3960e340ae2ce45bc0) is available, bu this procedure is not recommended.