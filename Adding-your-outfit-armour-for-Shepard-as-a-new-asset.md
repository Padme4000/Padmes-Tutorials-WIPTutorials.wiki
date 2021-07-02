This tutorial is for creating your outfit/armour as a new asset for Shepard rather than a replacement.
This is more compatible than replacements, currently so is a good way of making new outfits/armours for Shepard.

# Preparation for creating your new asset for Shepard

1. You first want to create your DLC with the starter kit in ME3 Tweaks
   - For LE2 you want to create a BioGame.ini in your DLC folder
   - For LE3 you want to unpack your DLC's coalesced file which will be named something like Default_DLC_MOD_YOURMODNAME.bin
2. You can follow this tutorial for [ME2OT/LE2](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/How-to-make-your-LE2-Coal-Edits-into-the-more-compatible-DLC-Mods) and this one for [ME3OT/LE3](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/How-to-make-your-LE3-Coal-Edits-into-the-more-compatible-DLC-Mods-format) on how to create your DLC folder as well as unpack Coalesced files.
   - Don't worry I will go into what our BioGame.ini/Default_DLC_MOD_YOURMODNAME.bin need to look like in this page as well
3. Have your mesh ready for import into a PCC. You can follow [this tutorial](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/How-to-get-your-meshes-setup-for-import-into-a-PCC) for getting your mesh setup for import
4. Have your textures ready for import into the PCC too

# Creating your new PCC and setting it up ready for your new mesh(es)

1. Open ME3Explorer/Lexplorer (once Lexplorer is released you will be able to use that for LE and OT)
2. Click on Create Mods and then Package Editor (see Figure 01)

![](https://i.imgur.com/o40eAr7.png)

_Figure 01_

3. This is what it will look like once open. Except if you haven't used it before it won't show recently opened items (see Figure 02)

![](https://i.imgur.com/WpujLu0.png)

_Figure 02_

4. Now go to File and then Create new empty package (see Figure 03)

![](https://i.imgur.com/Nx4p45D.png)

_Figure 03_

5. Click on the drop down menu and choose the game you want to make the mod for and then click OK (see Figure 04)

![](https://i.imgur.com/Jy6811y.png)

_Figure 04_

6. Name your PCC and click save (see Figure 05)
   - I follow the same naming conventions as the game so I go with BioG_HMF_N7Slayer_R.pcc
   - BioG stands for BioGame
   - HMF for Human Female
   - N7Slayer is my name for what I am making
   - R 

![](https://i.imgur.com/OepmObg.png)

_Figure 05_

7. This is what your PCC should look like to begin with (see Figure 06)

![](https://i.imgur.com/jcvWjM6.png)

_Figure 06_

8. Now we want to open a new window of package editor (see Figure 07)

![](https://i.imgur.com/o40eAr7.png)

_Figure 07_

9. Now go to File and then Open (see Figure 08)

![](https://i.imgur.com/C9AFgrg.png)

_Figure 08_

10. Now locate the PCC file you want to use to get a base for your mesh (see Figure 09)
    - But good base meshes depends on what the mesh is
    - For casual BIOG_HMM_ARM_CTH_R.pcc / BIOG_HMF_ARM_CTH_R.pcc
    - For Armours BIOG_HMM_ARM_HVY_R.pcc / BIOG_HMM_ARM_SHP_R.pcc / BIOG_HMF_ARM_HVY_R.pcc / BIOG_HMF_ARM_SHP_R.pcc
 a. So 1 locate the PCC, click on it so it appears in the bottom bar like 2 in Figure 09 and then click 3 Open

![](https://i.imgur.com/TyERClb.png)

_Figure 09_

11. Find the mesh in the vanilla PCC then click and drag it over to the first line in your new DLC PCC (see Figure 10)

![](https://i.imgur.com/widvuNx.png)

_Figure 10_

12. I personally use Clone all References as I found this was the best way for the materials also to be copied over without errors (see Figure 11)

![](https://i.imgur.com/5W6J7s5.png)

_Figure 11_