So you've probably come across people talking about Patching mods for other mods. And you may be thinking why? or even How? This mini tutorial is in the hopes to teach you both.

Before I can explain why or how let's first learn what Mounts are.

# Mounts

So by now you probably know in ME we install our mods via Content first and then textures but some will be coming from other games and asking what load order should they install content mods. 

This is where Mounts come in. A mount is sort of similar to load order except you don't have to do anything, the mount itself determines what gets priority. The higher the mount number the higher priority it has.

So if you have two mods. Mod A1 mounts at 4500 and Mod B1 mounts at 6000. Mod B will get priority. So if Mod A1 has BioP_Nor and Mod B1 has BioP_Nor, Mod B1's will override Mod A's BioP_Nor. So any edits done in A1 will not appear in game, instead only Mod B1's will only show.

So unless a mod specifically says to install it first before others then generally the Mount will sort what has priority.

When creating a mod in ME3 Tweaks Mod Manager's DLC Mod Starter Kit on the right hand side is Existing Known DLC, the numbers to the left of their name are the Mount Priority. The example image below points from the section where you put your mount number to already existing ones on the right. That are in the database.

![](https://i.imgur.com/rYgTRAI.png)
[Image Example 1](https://i.imgur.com/rYgTRAI.png)

[Known DLC Mods](https://me3tweaks.com/mods/known_dlc_mods)
You can also see them here. Any marked in red are mounting at the same mount number so in this case the last one installed would have the priority. And one would need updating to a new mount number in order for both to work.

# Why?

Now we come onto the why we make patches, so in my example above if a user wanted to use both Mod A1 and Mod B1's version of BioP_Nor a patch would be required by the highest Mounted mod. In this case Mod B1 would be the mod that would need to make the patch as being the higher mounted mod it overrides any edits done by the lower mounted mod.

So if Mod A1 has open patch permissions, Mod B1 could create a patch for it with the DLCRequirement of needing the other mod installed in order to use that install option.

So why do we make patches? So users can use mods together that edit the same files.

For example the biggest example of mods that need patches right now are mods that edit meshes of characters that share the same Package file (PCC)

# How

So first how do you know if your mod needs a patch for another? Personally I keep a list of my mods mount numbers in an excel spreadsheet so its just quicker for me to check my mounts.

Now if a user comments on your mod asking for a patch you know your mod mount number but then want to check the other mods mount number.

First if it has already been added to the database you can go here
[Known DLC Mods](https://me3tweaks.com/mods/known_dlc_mods)
and click on the tab that pertains to you. To see what mount the other mod mounts at. 

If it is higher than yours, then that mod is the one that would require to make the patch. Best to make a note on your main page what mods are not compatible with yours and an extra note if you are fine with them making a patch for your mod. If yours is higher then theirs, yours is the one that needs to make the patch. 

However do not do so without finding out if the other modder is okay with a patch, in some cases a mod may have files that they do not have permission to give permission for being in other mods files. Or if your mod has many files it may just be too much work for them to implement the patch. Everyone has the right to say no, and really they don't need to explain the why though most do. Just remember be polite and try to be understanding.

A recent example for me is for my Garrus No Visor LE2 mod which mounts at 4445, I was asked by user if I could make a patch for LE2 Alternative Bodies that mounts at 2600. As both our mods edit BioD_EndGm1_110ROMGarrus.pcc in order for their mods edits to work with mine I had to create the edits from my mod to their BioD_EndGm1_110ROMGarrus.pcc so my patch install option would include both our edits.
