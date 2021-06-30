Whether you're updating your coalesced edits into the DLC mod format or someone just wanting to make their own DLC coal edits. I hope this tutorial will help you. This page is for LE2 though will work for ME2 OT too.

First we have to make our DLC mod using [ME3 Tweaks Mod Manager](https://www.nexusmods.com/masseffectlegendaryedition/mods/2)

1. Go to tools > Generate new DLC Mod Starter Kit > Pick the game you're making it for. (See Figure 01)
![](https://i.imgur.com/OZd7oox.png)

_Figure 01_

2. Fill in the DLC mod form (See Figure 02) further explanations can be found by hovering over the red exclamation points
   - Right side shows used Mount Numbers from the games as well as Mount Numbers used by mods. 
   - Remember the list needs updating for mods, so may be a good idea downloading others mods to make sure that you know what mount number they use
   - So you can use a unique number
![](https://i.imgur.com/1raWWJG.png)

_Figure 02_

3. Now to quickly go to your DLC mod folder Right click on your mod in the left panel and click open Mod Folder (see Figure 03)
![](https://i.imgur.com/N6utNEk.png)

_Figure 03_

*LE3 DLC Coal Mods*

1. First you want to unpack the games Coalesced.bin so you have a base to go off of. 
   - For me it is in C:\Program Files (x86)\Origin Games\Mass Effect Legendary Edition\Game\ME3\BioGame\CookedPCConsole
2. Copy it into a folder preferably not your DLC folder
   - For example I put it in D:\MELE\Coalesced Edits
3. Rename the Coalesced.bin just so you know which one it is. So I renamed mine LE3Coalesced.bin (see Figure 04)
![](blob:https://imgur.com/29216c1b-9da5-4dac-9a79-aa10f9ee34f1)

_Figure 04_

4. Now drag and drop the LE3Coalesced.bin over the ME3 Tweaks Window (see Figure 05)
![](https://i.imgur.com/ZveDaEq.png)

_Figure 05_

5. you should now have a unpacked folder named LE3Coalesced if you named it like mine (see Figure 06)
![](https://i.imgur.com/dszPlNx.png)

_Figure 06_

6. The folder should have BioGame.ini etc (see Figure 07)
![](https://i.imgur.com/KTpNmqp.png)

_Figure 07_

7. Now in your DLC folder CookedPCConsole drag your .bin over the ME3 Tweaks Window (see Figure 08) like we did for the LE3Coalesced.bin (see Figure 05)
   - mine is D:\MELE\ME3TweaksModManager\mods\LE3\LE3 Increased Distance for Photo Mode\DLC_MOD_LE3PhotoEdits\CookedPCConsole
![](https://i.imgur.com/kNDIjQa.png)

_Figure 08_

**Common Terminology used in LE3 Coalesced Files**

<Value type="2">
 - this is found in LE3/ME3 Coalesced files and is usually the default value.

Values we will use in LE3/ME3 Coalesced edits
 - 4 = Removes the line you are referencing. Must be vanilla in order to be removed
 - 3 = Adds the line you have written

True
 - whether an action is active

False
 - whether an action is inactive

**If you are adding to Armours these values will come in handy:**

bHideHead=True or bHideHead=False
 - If false the head is not hidden, if true the head is hidden.

bHideHair=True or bHideHair=False
 - If false the hair is not hidden, if true the hair is hidden.

bHasBreather=True or bHasBreather=False
 - If false the breather or better known as the radio is not on. If true the breather/radio is on.