So this tutorial presumes you have your new assets ready to be added to the store. For example if you followed this tutorial [Adding your outfit armour for Shepard as a new asset](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Adding-your-outfit-armour-for-Shepard-as-a-new-asset) to set up your PCC and now all you are planning on doing is adding an option for your stuff to be in the store or just want them in the store.

# Why is this only for LE3? 

Well simply put because LE3 is a lot easier to do this per modder. For LE2 if you want it added to the store all you need to do is get in contact with the maker of this mod [Expanded Shepard Armory (ME2LE)](https://www.nexusmods.com/masseffectlegendaryedition/mods/5) and have an image ready for the store. As LE2 is much more complicated. Your mod will still be on its own page but the code that activates it in the store would then be in ESA. Big thank you to Khaar for making LE2 store additions possible.

# Extra Tip

Before I get into the tutorial I want to mention keeping a record of what ID/conditional/plotbools/tlk numbers for your Name/Description you use really helps for example these are the ones I currently have;

![](https://i.imgur.com/pV95Rxa.png)
 - as a side note please don't use these as it will clash with my mods then
 - but this is a good example of keeping track of everything so you know you won't accidentally clash with your own mods too

# Start of the Tutorial

So this tutorial will be using Clothing/Armour as an example but it is pretty much the same for the other items too. Just compare against a similar item in the store. 

1. We want to make some conditionals for our store items.
2. So we first open ME3 Tweaks Mod Manager and then go to Tools > Legendary Explorer
3. Under Core Editors go to Conditional Editor (see Figure 01)

![](https://i.imgur.com/l3eWYnQ.png)

_[Figure 01](https://i.imgur.com/l3eWYnQ.png)_

4. Once conditional editor is open go to File > New (see Figure 02)

![](https://i.imgur.com/yTGw1Ih.png)

_[Figure 02](https://i.imgur.com/yTGw1Ih.png)_

5. Locate your DLC folder and name your conditional then click save (see Figure 03)
   - So it doesn't clash with any other mods best to name it Conditional then your DLC name
   - For example mine is Conditionals_DLC_MOD_Jacobs_Armour

![](https://i.imgur.com/lDEqbYI.png)

_[Figure 03](https://i.imgur.com/lDEqbYI.png)_

6. Now lets add a new conditional. File > Add New Conditional or Ctrl + Shift + N (see Figure 04)

![](https://i.imgur.com/qzT05lo.png)

_[Figure 04](https://i.imgur.com/qzT05lo.png)_

7. Enter your Conditional ID (see Figure 05)
   - A high number is best not to clash with the games own conditionals
   - 4232 is the highest in the base game so anything above 5000 should be safe

![](https://i.imgur.com/ZG5PbQj.png)

_[Figure 05](https://i.imgur.com/ZG5PbQj.png)

8. Now we want to edit our conditional
  - If wanting the item unlocking for both Femshep and Broshep we will use (plot.bools[26000] == Bool false)
    - We use Bool false so it is not auto unlocked
    - plot.bools 26000 anything above this and unique should work
  - For each item you need a new conditional + plot.bools
    - so if we add the first part to the conditional we are making the item only unlock for Broshep (bool false) or Femshep (Bool true)
so to recap just unlocking for Broshep we'd use

> ((plot.bools[17662] == Bool false) && (plot.bools[26000] == Bool false))

just unlocking for femshep would be

> ((plot.bools[17662] == Bool true) && (plot.bools[26000] == Bool false))

for both Femshep and Broshep

> (plot.bools[26000] == Bool false)

For my mod personally that I am using in this example requires it for both so I will be using the (plot.bools[26000] == Bool false) conditional

9. Once you've made your edits to your bool