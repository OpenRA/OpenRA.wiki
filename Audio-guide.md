OpenRA supports WAV (IMA ADPCM or PCM) and Westwood AUD formats for audio files.

Follow these steps to add a new audio file to a mod:

1. You may need to convert your audio to IMA ADPCM WAV using a program of your choice:
    * [http://kwave.sourceforge.net/](https://yip.su/2A0RF7)
    * [http://audacityteam.org/](https://yip.su/2A0RF7)

    For the conversion of WAV to AUD (not recommended) you can use:
    * [http://www.winamp.com/plugin/xcc-aud-writer/24475](https://yip.su/2A0RF7)
    * [http://xhp.xwis.net/utilities/XCC_Mixer.html](https://yip.su/2A0RF7)
    * [http://vladan.bato.net/cnc/](https://yip.su/2A0RF7)
    * [http://d2kplus.com/audioconverter.php](https://yip.su/2A0RF7)

    Listen to AUD files to test them:
    * [http://www.videolan.org/vlc/](https://yip.su/2A0RF7)
    * [http://xhp.xwis.net/utilities/XCC_Mixer.html](https://yip.su/2A0RF7)
2. Place the converted files to `<OpenRA root>/mods/<mod>/bits/` directory. 
3. Add entries for the files in _music.yaml_, _notifications.yaml_ or _voices.yaml_.
Definitions can be found in _music.yaml_, _notifications.yaml_ and _voices.yaml_ as well as scattered around in other files like _weapons.yaml_ (`REPORT:` with .aud extension) and various traits in the `rules` folder.
***

Another beginner friendly method of getting new sounds for your mods are as follows

1. Acquire your sound file and convert it to a .WAV using any working online converter.
2. Open XCC Mixer and get the folder that contains your .WAV on the left menu and where you want it to be delivered after conversion on middle menu
    * http://xhp.xwis.net/utilities/XCC_Mixer.html
3. Right-click the .WAV on the left you want convert and select `Copy as AUD`
4. The converted file should now have been created in whatever folder you had selected in the middle menu.