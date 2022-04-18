Joke name aside this tutorial will be showing in general how to find the sound you want to replace/edit. With the end result hopefully making it so you can edit the base [Cabin Music - More Variety](https://www.nexusmods.com/masseffectlegendaryedition/mods/807) mod by [beccatoria](https://www.nexusmods.com/users/24071694) and [myself](https://www.nexusmods.com/users/2651530). That will be easier to edit than some examples in this tutorial as I made sure that package was remade to be easier to edit. I will show what it originally looks like compared to the mods version of the same package. I highly advise only remaking a package if you know what you are doing or testing thoroughly once you've done it.

# Tools We'll Be Using

Legendary Explorer
 - Asset Database
 - Package Editor
 - Sound Explorer
 - AFC Compactor

ME3 Tweaks Mod Manager
 - ASI Manager (Streaming Levels HUD)

# Getting Started

First we need to work out where we want to look at, to do this we want to use the Streaming Levels HUD asi so in game we can see what packages are being streamed, which will give us a good idea of what packages to look at.

## Streaming Levels HUD

The Streaming Levels HUD ASI is super handy to help work out what PCC (package) you want to edit.

You can find it in ME3 Tweaks Mod Manager > Mod Management > ASI Mod Manager (see image 01)

![](https://i.imgur.com/8HVUsON.png)
[Image 01](https://i.imgur.com/8HVUsON.png)

Once open click on the game you want to install the ASI for, then click on Streaming Levels HUD and then install ASI (see image 02)

![](https://i.imgur.com/a4XR8Su.png)
<br>[Image 02](https://i.imgur.com/a4XR8Su.png)

Then in game you get to the area you want to edit. On top left you will see green and yellow text such as image 03 below. 

![](https://i.imgur.com/kOIG6OR.png)
<br>[Image 03](https://i.imgur.com/kOIG6OR.png)

So why do we do this? We do this to better work out what PCC we may need to edit in the area we go to. So when we use asset database we can search for all mentioned packages and open them until we find the one we believe the sound is being streamed from. 

So from my image above we would assume the Cabin music is being streamed from BioD_Nor_101CabinMusic

## Using Asset Database

So since we have a rough idea of which file we want to edit or look at we open Asset Database which can be found Legendary Explorer > Utilities > Asset Database (see image 04)

![](https://i.imgur.com/GJLTrjK.png)
<br>[Image 04](https://i.imgur.com/GJLTrjK.png)

If you have already scanned the game to create the database for the game you're editing it will look something like this (see image 05)

![](https://i.imgur.com/Kl0zvbt.png)
<br>[Image 05](https://i.imgur.com/Kl0zvbt.png)

For more detailed information on the other tabs we won't be using in this tutorial for Asset Database including setting up the database see this guide [Finding in game assets quickly](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/Finding-in-game-assets-quickly-(Asset-Database)) by [Kinkojiro](https://www.nexusmods.com/masseffectlegendaryedition/users/10825753)

However if you want to generate a new database go to Database and generate new database (see image 06)

![](https://i.imgur.com/4GNLKw8.png)
<br>[Image 06](https://i.imgur.com/4GNLKw8.png)

Now in the top right search bar type in the package you want to find, in this case CabinMusic (see image 07)

![](https://i.imgur.com/WTu25cR.png)
<br>[Image 07](https://i.imgur.com/WTu25cR.png)

Now right click the package and click open in windows explorer (see image 08) 

![](https://i.imgur.com/2RUotyo.png)
<br>[Image 08](https://i.imgur.com/2RUotyo.png)

This will open the game folder with the package highlighted (see image 09) so we can copy the package into our dlc folder, this way if we edit anything it won't be editing the basegame file but a copy of it.

![](https://i.imgur.com/PO6W3zN.png)
<br>[Image 09](https://i.imgur.com/PO6W3zN.png)

Now don't close asset database as if we find out we need to edit another file we can search for it and copy that as well.

# Locating the Sound

So now we want to open the package we copied in package editor. Found under Core Editors in Legendary Explorer (see image 10)

![](https://i.imgur.com/J5Dn8kl.png)
<br>[Image 10](https://i.imgur.com/J5Dn8kl.png)

Drag the package you copied into the part of the window of package editor that says welcome to package editor (see image 11)

![](https://i.imgur.com/PhKMluj.png)
<br>[Image 11](https://i.imgur.com/PhKMluj.png)

Open up the folder that says WWise Streaming. Wwise is the format used for the sounds in the game. Now when opened up you will see at the top we have two things that say play and stop, that have a positive number and then a bunch of files that start with negatives. (see image 12)

![](https://i.imgur.com/WrwbQ2G.png)
<br>[Image 12](https://i.imgur.com/WrwbQ2G.png)

If you ever see files that start with negatives this means the files are streaming from another package. If we scroll down this list until we find the ones with shepradio in the name we can see those are negative as well. This means Shepards music in the cabin streams from another package not the CabinMusic package (see image 13)

![](https://i.imgur.com/QI9Ibwv.png)
<br>[Image 13](https://i.imgur.com/QI9Ibwv.png)

Right click on one of the music files and then we want to click on Attempt to find definition of import, as the package editor says it will attempt to find the source of the import. But due to how unreal engine handles memory it may not be the one it uses. So far in most cases it has for me found the one it uses (see image 14)

![](https://i.imgur.com/qySEc6L.png)
<br>[Image 14](https://i.imgur.com/qySEc6L.png)

It will open a package file directly to a asset of the same name of what you wanted to search for. As we can see now the files are not a negative and in upper right it is the BioP_Nor (see image 15)

![](https://i.imgur.com/v6NvaOc.png)
<br>[Image 15](https://i.imgur.com/v6NvaOc.png)

## Sound Explorer

Now if we wanted to straight replace this track or all these tracks we would right click the sound asset and Open in Sound Explorer (see image 16)

![](https://i.imgur.com/jPOxHxf.png)
<br>[Image 16](https://i.imgur.com/jPOxHxf.png)

Now if no other mods edited this file it would be okay, or you would need to make a patch for the other mod that edits it as well. However in this instance the BioP_Nor is used in a very popular mod, [Expanded Galaxy Mod](https://www.nexusmods.com/masseffectlegendaryedition/mods/422). So if we wanted to edit the sound in the BioP_Nor it would override EGM's if mounted above that mod. Or EGM would override ours if we were mounted below. 

However having said that let's continue, as patching would come later once your mod is done. When Soundplorer is open it will look like in Image 17

![Image 17](https://i.imgur.com/ltbwTWR.png)
<br>[Image 17](https://i.imgur.com/ltbwTWR.png)

Now if we wanted to replace this track we would first click Replace (see image 18)

![Image 18](https://i.imgur.com/kz2PpPC.png)
<br>[Image 18](https://i.imgur.com/kz2PpPC.png)

Now locate the track you want to replace the music with, and in the new window (see image 19) change the Sample Rate to 44100 and make sure it picked the correct game under Game then click replace Audio. If you run into issues where the music doesn't play fully click Update Event Lengths on import

![Image 19](https://i.imgur.com/7QQ4XnF.png)
<br>[Image 19](https://i.imgur.com/7QQ4XnF.png)

When you've finished replacing all the sounds you want to replace for your mod you need to use AFC compactor (see Image 20)

![Image 20](https://i.imgur.com/SHfuSdl.png)
<br>[Image 20](https://i.imgur.com/SHfuSdl.png)

This is what afc compactor looks like when it opens (see Image 21)

![Image 21](https://i.imgur.com/6rWF9gT.png)
<br>[Image 21](https://i.imgur.com/6rWF9gT.png)

In the drop down menu change to the game you are working on, in this tutorials example LE3 (see Image 22)

![Image 22](https://i.imgur.com/Hsp6Z4t.png)
<br>[Image 22](https://i.imgur.com/Hsp6Z4t.png)

Now if you have multiple options for your mod in which case you likely have folders outside your DLC_MOD_yourmodname folder. Such as Image 23

![Image 23](https://i.imgur.com/arNorhO.png)
<br>[Image 23](https://i.imgur.com/arNorhO.png)

Before using AFC it is best to move these optional folders into the CookedPCConsole folder within your DLC_MOD_yourmodname folder so afc compactor will compact the edited audio in these as well (see image 24)

![Image 24](https://i.imgur.com/4k7IIMP.png)
<br>[Image 24](https://i.imgur.com/4k7IIMP.png)

Now once you've done this we can go back into afc compactor and click on Select folder and locate your DLC_MOD_yourmodname folder making sure to click on that folder (see Image 25)

![Image 25](https://i.imgur.com/vpmdbaL.png)
<br>[Image 25](https://i.imgur.com/vpmdbaL.png)

Then we click on scan for references (see image 26)

![Image 26](https://i.imgur.com/S6R5qFC.png)
<br>[Image 26](https://i.imgur.com/S6R5qFC.png)

Once it finishes scanning you may need to tick and untick the audio to include for example see image 27

![Image 27](https://i.imgur.com/CM5M2xu.png)
<br>[Image 27](https://i.imgur.com/CM5M2xu.png)

Now if the compact Audio text is not greyed out you can now click on it to compact your DLC afc (see Image 28)

![Image 28](https://i.imgur.com/THIJukf.png)
<br>[Image 28](https://i.imgur.com/THIJukf.png)

Now once its finished compacting and you've tested your mod is working, your mod is finished. Congrats

## Mod Example Cabin Music - More Variety

So this is where we come to why I've done the edits I have done for the Cabin Music - More Variety, I rebuilt the CabinMusic package to still work as it normally does, but to also not be streaming from BioP_Nor instead it directly uses CabinMusic for the music.

So what Cabin Music - More Variety does by having the sounds in that file, is it makes it compatible with EGM. And is why myself and beccatoria also made it so more music could be used via an extra playlist. In fact without beccatoria the second playlist would not be a thing, which is why the mod is as much hers as it is mine.

And also why we made it as a base for anyone who wants to make their own cabin music, though please read the permissions before doing so. As we put a lot of work into this mod to make it as a base for others.

### Adding Not Replacing Sounds

Sadly right now we can't make new sounds, we have to use existing sounds as a base, as sadly wwisebanks are pretty limited currently on what we can edit, and some things in the hex we don't know yet what does what. So maybe in the future you will find its much easier to do, but right now its definitely more complicated.

You can clone in playlists from other packages and use those as a replacement, but you can't really add new songs to the playlists right now. In the case of this mod example we used sequences Beccatoria worked out to have two playlists available to switch between. 

But because we can't add new sounds to existing playlists this was another reason I planned on making a base for others to use, and then got the help of beccatoria with the sounds. We did many tests with the wwisebanks trying to work them out further, but they also changed from the Original Trilogy which made some things more difficult. As its sort of like starting from the starting line again as what you thought worked in OT doesn't in LE.

So right now we're using existing assets to work around the current limitations so in most cases it is just replacing what we have by cloning them or adding extra sounds from other areas.
