# Introduction

When replacing meshes for characters such as Squadmates or well known characters you have to edit what is called a pcc (package) but sometimes the pcc's are shared between multiple characters. 

So these types of mods do sometimes come with incompatibility problems however that is where [Mounts, Patching, Moddesc oh my](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Mounts,-Patching-and-Moddesc-oh-my) comes in to save the day.

I suggest a read of this tutorial as it gives a good idea of how patching works in Mass Effect modding. However don't be discouraged as modding and seeing your mod in action is a great feeling. 

I also highly suggest to check any patches for the games for files that have been fixed so your mod can include those fixes instead of overriding them. Due to your mod mounting higher than the Patches.

I also suggest the LE3 Community Patch's optional Framework if it has a character you want to edit included.

If you are looking to edit hair colour, eye colour or skin tint then I advise this tutorial: [How To Change Hair, Eye, and Skin Color for NPCS](https://i.imgur.com/GUF9xJk.png)

## Tools We'll Be Using

Legendary Explorer
 - Asset Database
 - Package Editor
 - Mesh Explorer
 - TFC Compactor

ME3 Tweaks Mod Manager
 - ASI Manager (Streaming Levels HUD)

# Getting Started

From this point onwards I will assume you have your meshes ready for import if not follow these tutorials;
 - [How to get your meshes setup for import into a PCC](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/How-to-get-your-meshes-setup-for-import-into-a-PCC) 
 - [A guide for Multiple Material Meshes](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/A-guide-for-Multiple-Material-Meshes)

## Streaming Levels HUD

The Streaming Levels HUD ASI is super handy to help work out what PCC you want to edit.

You can find it in ME3 Tweaks Mod Manager > Mod Management > ASI Mod Manager (see image 01)

![](https://i.imgur.com/8HVUsON.png)
[Image 01](https://i.imgur.com/8HVUsON.png)

Once open click on the game you want to install the ASI for, then click on Streaming Levels HUD and then install ASI (see image 02)

![](https://i.imgur.com/a4XR8Su.png)
<br>[Image 02](https://i.imgur.com/a4XR8Su.png)

Then in game you get to the area you want to edit. On top left you will green and yellow text such as image 03 below. In my case I went to the area Garrus is to see what PCC's are being used there.

![](https://i.imgur.com/GUF9xJk.png)
<br>[Image 03](https://i.imgur.com/GUF9xJk.png)

So why do we do this? We do this to better work out what PCC we may need to edit in the area we go to. So when we use asset database we can compare what we search for there with what is being used in the scene we take screenshots of to see currently used packages in that area/scene. This is especially helpful when you are looking for one specific location/scene to edit.

## Asset Database

Now for companions or others such as Joker or Anderson we need to edit all PCC's their meshes show up in, in order for our edits to show up. Unless you are just editing one instance of them, however its still good to use Asset database. As it is a great tool to use to find these PCC's if you know what you're looking for.

In Legendary Explorer go to the utilities tab and the asset database (see image 04)

![](https://i.imgur.com/ziSnDsn.png)
<br>[Image 04](https://i.imgur.com/ziSnDsn.png)

If you have already scanned the game to create the database for the game you're editing it will look something like this (see image 05)

![](https://i.imgur.com/Kl0zvbt.png)
<br>[Image 05](https://i.imgur.com/Kl0zvbt.png)

For more detailed information on the other tabs we won't be using in this tutorial for Asset Database including setting up the dtatabase see this tutorial [Finding in game assets quickly](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Finding-in-game-assets-quickly-(Asset-Database)) by [Kinkojiro](https://www.nexusmods.com/masseffectlegendaryedition/users/10825753)

### Characters File Names

Some are straight forward but I will still write them, others have unique code names. So this list will show what they are known as usually in packages as well the short hand used in their unique meshes and textures. When not listed it means they don't have a unique mesh/texture and instead use generic outfits that are shared, and/or use morphs to define a unique face.

### **LE3 Character File Names** 

Table below is for LE3, scroll along to find the character you want to search for. It is not a list for all characters as some use the standard head and morphs and therefore aren't in the mesh format for editing.

| Character  | Package  | Assets      |
| ---------- | -------- | ----------- |
| Ashley     | Ashley   | Ash/Ashley  |
| Garrus     | Garrus   | Gar/Garrus  |
| Kaidan     | Kaidan   | Kai/Kaiden  |
| Liara      | Liara    | Lia/Liara   |
| James      | Marine   | San/James   |
| Javik      | Prothean | Prn/Pro     |
| Tali       | Tali     | TLI/Tali    |
| EDI        | EDI      | EDI         |
| Jack       | Jack     | JCK/Jack    |
| Aria       | Aria     | ARA/Aria    |
| Cortez     | N/A      | N/A         |
| Brooks     | Femme    | FTL         |
| Joker      | N/A      | Joker       |

### **LE2 Character File Names** 

Please be aware some characters use outfits with generic names rather than part of their character name. Such as Jacob's armour is called HMM_ARM_MEDe. But if you can locate their files, you are halfway there. Another part of this tutorial will be showing how to find what else they use.

| Character  | Package   | Assets      |
| ---------- | --------- | ----------- |
| Thane      | Assassin  | THN/Thane   |
| Jack       | Convict   | JCK/Jack    |
| Grunt      | Grunt     | GNT/Grunt   |
| Jacob      | Leading   | JCB/Jacob   |
| Legion     | Geth      | LEG/Legion  |
| Garrus     | Garrus    | GAR/Garrus  |
| Samara     | Mystic    | Sam/Samara  |
| Mordin     | Professor | MOR/Mordin  |
| Tali       | Tali      | TLI/Tali    |
| Kasumi     | Thief     | KSM/Kasumi  |
| Zaeed      | Veteran   | Zad/Zaeed   |
| Miranda    | Vixen     | Mir/Miranda |