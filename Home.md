###List of interesting vromfs files:
* WarThunder/
 * /ui/*
 * /aces.vromfs.bin
 * /char.vromfs.bin
 * /gui.vromfs.bin
 * /lang.vromfs.bin
 * /mis.vromfs.bin
 * /webUi.vromfs.bin


***

###Content of vromfs files:

**aces.vromfs.bin**:
* DM of planes: `aces.vromfs.bin\gamedata\flightmodels`
* FM of planes: `aces.vromfs.bin\gamedata\flightmodels\fm`
* FM/DM of tanks: `aces.vromfs.bin\gamedata\units\tankmodels`
* weapon settings:
 * planes:
    * guns: `aces.vromfs.bin\gamedata\weapons` (only files inside this folder, not inner)
    * bombs: `aces.vromfs.bin\gamedata\weapons\bombguns`
    * rockets: `aces.vromfs.bin\gamedata\weapons\rocketguns`
    * torpedoes: `aces.vromfs.bin\gamedata\weapons\torpedoes`
 * gun settings of tanks: `aces.vromfs.bin\gamedata\weapons\groundmodels_weapons`

**char.vromfs.bin**:
* all balance settings of planes and tanks: `char.vromfs.bin\config\wpcost.blk`
* unlock conditions for achievements, camos, etc: `char.vromfs.bin\config\unlocks.blk`

**gui.vromfs.bin**:
* gui scripts, written in [Squirrel](https://en.wikipedia.org/wiki/Squirrel_%28programming_language%29)
* css/template markup files

**lang.vromfs.bin**:
* i18n files

**mis.vromfs.bin**:
* mission settings

**webUi.vromfs.bin**:
* web map

**/ui/*vromfs.bin**:
* fonts, in-game slides, icons and other pictures (not plane/tanks textures). Require ddsx unpacking.