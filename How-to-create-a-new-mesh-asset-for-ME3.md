For example creating a new Helmet, Armour, Casual for Shepard and their Crew that you don't want to be a replacement.

**What's the difference?**
* A replacement replaces an already existing asset in a existing PCC, where a new asset will have its own PCC and be directed to the game as a new asset where it is needed. 

**So what's the benefit of it being a new asset?**
* Simply put compatibility. Replacement meshes cause all sorts of compatibility issues. In the future LE modding tools creators hope to change this by using merge format. So at the beginning replacement mods will still be incompatible if editing the same PCC's.
* However once things become available to make replacements compatible we do hope people will update their PCC mods.

**Now onto to our tutorial for how to create something as a new asset**

First and foremost you want to create your DLC folder with ME3 Tweaks Mod Manager. Follow the beginning of this tutorial [here](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mass-Effect-3-Tutorial:--Adding-Hair-to-the-Character-Creator) or use this one [here](https://me3tweaks.com/guides/creating_dlc_mods)

Now create your mesh. I won't show how to create your mesh itself, but here are instructions for import and export from blender

this is the tool I use for import
1. extract the tool
2. In blender go to Edit > Preferences > Addons > Install
3. Find io_import_scene_unreal_psa_psk_280.py and click Install Addon
4. Click on the little box to the left of import/export Import Unreal Skeleton Mesh to turn it on. Should get a little tick
5. now in import you should have an import option
6. when importing do not have scale down ticked like the below image. Otherwise you end up with some very tiny meshes once in game. 
![](https://i.imgur.com/U39N96c.png)

[this](https://github.com/DarklightGames/io_export_psk_psa) is the tool I use to export as a psk from blender.
1. To install this tool in latest blender unzip the download
2. Go to your blender addons folder mine is C:\Program Files (x86)\Steam\steamapps\common\Blender\2.93\scripts\addons
3. copy and paste the io_export_psk_psa folder into the addons folder
4. In blender go to Edit > Preferences > Addons
5. Type PSK in the search and Import/Export PSA/PSK Exporter should be there
6. Click on the little box to the left of it to turn it on. Should get a little tick
7. now in export you should have a export option
8. when exporting make sure to only have the mesh selected nothing else

Then convert to UDK using [2015 Unreal Development Kit](https://www.indiedb.com/engines/unreal-development-kit/downloads/february-2015-unreal-development-kit-udk)

Creating your PCC
1.Find a PCC you want to use as your base (for example BioG_HMF_HGR_SHP_R if making helmets)
2. Either rename the PCC or make a new one using package editor.

Editing your Default_DLC_MOD_MODNAMEHERE.bin to add your meshes to the game.
1. Copy and paste your .bin into a unique folder. I have a folder I use purely for unpacking .bins
2. Drag this copy over the ME3 Tweaks Mod Manager and it will unpack your .bin into a folder
3. 