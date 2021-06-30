Whether you're updating your coalesced edits into the DLC mod format or someone just wanting to make their own DLC coal edits. I hope this tutorial will help you.

First we have to make our DLC mod using [ME3 Tweaks Mod Manager](https://www.nexusmods.com/masseffectlegendaryedition/mods/2)

1. Go to tools > Generate new DLC Mod Starter Kit > Pick the game you're making it for. (See Figure 01 example used is LE2)
![](https://i.imgur.com/CY0ppvx.png)

_Figure 01_

2. Fill in the DLC mod form (See Figure 02) further explanations can be found by hovering over the red exclamation points
   - Right side shows used Mount Numbers from the games as well as Mount Numbers used by mods. 
   - Remember the list needs updating for mods, so may be a good idea downloading others mods to make sure that you know what mount number they use
   - So you can use a unique number
![](https://i.imgur.com/xMGsinF.png)

_Figure 02_

3. Now to quickly go to your DLC mod folder Right click on your mod in the left panel and click open Mod Folder (see Figure 03)
![](https://i.imgur.com/N6utNEk.png)

_Figure 03_

So now it depends on the game you're playing how you will make your coal edits. Let's start with LE2

*LE2 DLC Coal Mods*

1. First you want to unpack the games Coalesced_INT.bin so you have a base to go off of. 
   - For me it is in C:\Program Files (x86)\Origin Games\Mass Effect Legendary Edition\Game\ME2\BioGame\CookedPCConsole
2. Copy it into a folder preferably not your DLC folder
   - For example I put it in D:\MELE\Coalesced Edits
3. Rename the Coalesced_INT.bin just so you know which one it is. So I renamed mine LE2Coalesced_INT.bin
4. Now download Lecoal by doot. [Direct Download](https://github.com/d00telemental/LECoal/releases/download/v1.0.0.3/LECoalLatest-Built.zip)/[From Here](https://github.com/d00telemental/LECoal/releases)
5. Extract LECoalLatest-Built.zip in your Coalesced Edits folder (See Figure 04)
6. Now we are going to make two batch files just to speed up the process a little. (See Figure 04)
   - Right click on the folder > go to new > Text Document
![](https://i.imgur.com/ra6HVqQ.png)

_Figure 04_

7. Now we want to rename the Text document to something like LE2PackCoal.bat (See Figure 05)
![](https://i.imgur.com/ehCe1yy.png)

_Figure 05_

8. Can't see the extension of .txt? Go to View > Tick File name Extensions (see Figure 06)
![](https://i.imgur.com/Z4BltS9.png)

_Figure 06_

9. Now we want to edit our Batch file so we can use it to unpack our LE2 Coal file (see Figure 07)
   - Right click it and click edit or edit with Notepad++ I personally recommend Notepad++ which you can download [here](https://notepad-plus-plus.org/downloads/)![](https://i.imgur.com/uKtAOzj.png)

_Figure 07_

10. In this step I am showing Notepad++
    - once your bat is open type "LeCoal.exe Unpack LE2Coalesced_INT.bin LE2Unpacked" (see Figure 08)
    - Save once you have edited either via File > Save or using Ctrl + S (see Figure 08)
![](https://i.imgur.com/J9W1Uhz.png)

_Figure 08_

11. Now go back to your folder and double click your LE2Unpack.bat, you should now get a folder called LE2Unpacked (see Figure 09)
![](https://i.imgur.com/NO08KtZ.png)

_Figure 10_

*LE3 DLC Coal Mods*

1. First you want to unpack the games Coalesced.bin so you have a base to go off of. 
   - For me it is in C:\Program Files (x86)\Origin Games\Mass Effect Legendary Edition\Game\ME3\BioGame\CookedPCConsole
2. Copy it into a folder preferably not your DLC folder
   - For example I put it in D:\MELE\Coalesced Edits
3. Rename the Coalesced.bin just so you know which one it is. So I renamed mine LE3Coalesced.bin
4. Now drag the LE3Coalesced.bin over the ME3 Tweaks Window (see Figure 0)
![](https://i.imgur.com/A5FrxBE.png)