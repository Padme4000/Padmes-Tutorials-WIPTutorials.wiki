Now create your mesh. I won't show how to create your mesh itself, but here are instructions for import and export from blender.
All I will say it is best to import an existing game mesh to know the proper size proportions you need.

this is the [tool](https://github.com/Befzz/blender3d_import_psk_psa) I use for importing the games PSK's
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

1. Drag your psk into the content browser. If it isn't already open press CTRL + SHIFT + F
![](https://i.imgur.com/BHVXe1I.png)
2. An import window will show
![](https://i.imgur.com/UAVCpNS.png)
3. Change Mypackage if you want
4. Click on the package name so in this case Mypackage
5. Right click on your mesh and go to save
![](https://i.imgur.com/EJN2r31.png)
6. save your mesh
![](https://i.imgur.com/jixpCf6.png)

Creating your PCC
1.Find a PCC you want to use as your base (for example BioG_HMF_HGR_SHP_R if making helmets)
2. Either rename the PCC or make a new one using package editor.

Editing your Default_DLC_MOD_MODNAMEHERE.bin to add your meshes to the game.
1. Copy and paste your .bin into a unique folder. I have a folder I use purely for unpacking .bins
2. Drag this copy over the ME3 Tweaks Mod Manager and it will unpack your .bin into a folder
3. 