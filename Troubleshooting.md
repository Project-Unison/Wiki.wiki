Make sure you have read this page before reporting any bugs.
# Known Issues
### Issue with particles
Unfortunately this is impossible to fix, and I am working hard to replace NOWP in the near future. Stay tuned!

# Common Troubleshooting
### Some props and textures are missing/There is red ERROR and Purple/black texture!
Since TF2C uses their own assets, some of assets from TF2 might be missing. If you really annoyed by missing assets, open the `gameinfo.txt` inside `sourcemods/tf2classic` directory, uncomment(remove `//`) the following lines:

From
```
//game+mod			"|gameinfo_path|../../common/Team Fortress 2/tf/tf2_textures.vpk"
//game+mod			"|gameinfo_path|../../common/Team Fortress 2/tf/tf2_sound_vo_english.vpk"
//game+mod			"|gameinfo_path|../../common/Team Fortress 2/tf/tf2_sound_misc.vpk"
//game+mod+vgui		        "|gameinfo_path|../../common/Team Fortress 2/tf/tf2_misc.vpk"	
```

To
```
game+mod			"|gameinfo_path|../../common/Team Fortress 2/tf/tf2_textures.vpk"
game+mod			"|gameinfo_path|../../common/Team Fortress 2/tf/tf2_sound_vo_english.vpk"
game+mod			"|gameinfo_path|../../common/Team Fortress 2/tf/tf2_sound_misc.vpk"
game+mod+vgui		        "|gameinfo_path|../../common/Team Fortress 2/tf/tf2_misc.vpk"	
```

Then restart your game. Please note that mounting TF2 assets will result in a longer loading time!

### The download speed is slow! / The Killicons and some features are missing!
Download the [New-Old Weapons Pack!](https://gamebanana.com/mods/40389) ([Direct Download](https://www.dropbox.com/scl/fi/vbhd5ou2qdwxl0t8b2aqj/TF2C_NewOldWeaponsPack-v2.7.5.zip?dl=1)) manually. Move the folder into your tf2classic folder then restart your game.