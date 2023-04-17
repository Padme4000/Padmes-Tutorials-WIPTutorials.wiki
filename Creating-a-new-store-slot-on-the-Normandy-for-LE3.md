This tutorial shows you how to setup your own new store. Once you have it setup you can follow this tutorial: [Add your assets to the store in LE3](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Adding-your-assets-to-the-Store-in-LE3) to add your items to your new store.

# What you need for this tutorial

- [ME3 Tweaks Mod Manager](https://www.nexusmods.com/masseffectlegendaryedition/mods/2)
- [NotePad ++](https://notepad-plus-plus.org/downloads/) for any line editing this helps so much

#Creating Our Store PCC

So first grab my [new store example](https://www.nexusmods.com/masseffectlegendaryedition/mods/1722) mod so you can use its store package to create your own. 

Once downloaded to the mod manager navigate to:
`ME3TweaksModManager\mods\LE3\New Store Example\DLC_MOD_New_Store_Example\CookedPCConsole`

Copy `SFXGUIData_Store_DLC_MOD_New_Store_Example.pcc` to your mod folder. 

Rename the part that says `DLC_MOD_New_Store_Example` to match your DLC folder `DLC_Mod_insertmodnamehere` so it has less chance of conflict with another mod. For example copy from your folders name as seen in Figure 01

![](https://imgur.com/nVCTjld.png)
_[Figure 01](https://imgur.com/nVCTjld.png)_

Now let's open the PCC up with Package Editor. We end up with the below in figure 01

![](https://imgur.com/INMsznH.png)
_[Figure 02](https://imgur.com/INMsznH.png)_

So what we want to do is like the package change all instances `DLC_MOD_New_Store_Example` to the name of your `DLC_Mod_insertmodnamehere`.

Like figure 02 change to the meta data tab:

![](https://imgur.com/mizoVo3.png)
_[Figure 03](https://imgur.com/mizoVo3.png)_

Highlight `New_Store_Example` as seen in Figure 03 or the full text and replace it either via copy and paste your `DLC_Mod_insertmodnamehere`

![](https://imgur.com/w5FUGNK.png)
_[Figure 04](https://imgur.com/w5FUGNK.png)_

Before moving on to the next instance press Enter in the same Object Name field and press Enter on your keyboard. Figure 05 below will then pop up. Press OK

![](https://imgur.com/WFF12AN.png)
_[Figure 05](https://imgur.com/WFF12AN.png)_

Repeat until all three instances have your `DLC_Mod_insertmodnamehere`

We have now completed prepping your Store package.

# Editing your DLC TLKs

The Highest TLK in base game LE3 is 817979 the very high end is 134217731 so in between these numbers means you should be safe. 
 -  you may notice mine fall under that number, I was lucky I ended up using ones that the game doesn't use for whatever reason. So if you're not checking the vanilla TLK's yourself it is best to stick between or higher than the numbers above.
 - if you wish to look at the games TLK's to find whether one you want to use is used or not use the TLK editor in Lexplorer and locate BioGame_INT.tlk in the CookedPCConsole of LE3

1. Drag and drop each TLK one by one over the me3 tweaks mod manager (batch conversion does not work) 
   - you need to do them all otherwise your mod won't run for these languages. DEU, ESN, FRA, INT, ITA, JPN, POL, RUS
   - you can use an online translator if you wish or just paste your English versions from INT into the others if you prefer not using an online translator
   - Or if you know someone willing to translate in one of the other languages that's great too

2. Once done you will have 8 xml's alongside our 8 tlk's (see Figure 07)

![](https://imgur.com/KPjthQ0.png)

_[Figure 07](https://imgur.com/KPjthQ0.png)_

3. Open them all in NotePad ++ or program of your choice. Though I advise NotePad ++ as it helps find errors that may pop up
4. Go to the one called DLC_MOD_YOURMODNAME_INT.xml this is the international one, though if not translating the others you are safe
5. Under the String with the word Male add two new strings (see Figure 08)
   - one you will use for the name of your outfit and the second for its description
   - do not edit any of the other string IDs
   - again anything in between 817979 and 134217731 should be safe, anything above will be safe too.
   - some mod pages will list the TLK's they use so you won't clash (mine are at the top in my example spreadsheet and again I was very lucky mine didn't clash with vanilla TLK's)
>     <String id="TLK Number goes here">writing goes here</String>

![](https://i.imgur.com/ZI70njQ.png)

_[Figure 08](https://i.imgur.com/ZI70njQ.png)_

6. Copy the lines to each xml under Male in order for your mod to work in those languages.
   - again choose whether you translate them with an online translator or leave them in English
   - or find someone who may be willing to translate your TLKs into another language

7. Once you have finished adding all the ids you need, repack them. So Drag and drop each xml over me3 tweaks mod manager to repack them into .tlk
8. Congrats your TLKs are now done, if you plan on not adding anymore lines right now you can delete the xml versions or move them somewhere else