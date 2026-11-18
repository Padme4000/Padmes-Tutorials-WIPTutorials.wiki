# Introduction

Originally we would use the .mem format. However some may not know this but there is a new format for texture modding, and while the mem format still exists the new format has the benefit of not needing to vanilla your game every time you want to install another DLC mod with ME3Tweaks Mod Manager. That format is called [texture override or alternatively m3to](https://github.com/ME3Tweaks/ME3TweaksModManager/blob/staticfiles/documentation/texture_overrides.md). The link takes you to the texture override documentation.

So this guide will:
- explain how to convert your MEM mods to the m3to format. 
  - Those steps also can work for users wanting to convert a mod for personal use. Though do NOT release anything you make if you do NOT have permission for it.
- go over steps on creating texture mods with the new format without an MEM base.

## What you need

- ME3Tweaks Mod Manager
- a DLC mod for the game you're making the M3TO textures for
  - you can learn how to set one up [here](https://github.com/ME3Tweaks/LegendaryExplorer/wiki/How-to-create-your-DLC-mod-base)
- The MEM mods you wish to convert if you are converting
- Textures ready if you are creating a m3to from scratch

## Converting an MEM to M3TO

Currently if you want to convert multiple mems to m3to you want two dlc mods setup. One that will be the mod you're using to install to the game and/or release. The second for using the converter, as currently it overrides any m3to's in the dlc folder.

However if you're only converting one mod to m3to you are fine with one dlc mod.

To use the converter you need to activate developer mode in ME3Tweaks Mod Manager by going to Actions > Settings > Clicking Developer Mode.

<img width="350" alt="2026-11-10_16h22_26" src="https://github.com/user-attachments/assets/be623cc9-1a47-4ceb-92ac-776d9390038b" />

<img width="600" alt="2026-11-10_16h21_16" src="https://github.com/user-attachments/assets/fbff424c-c157-4339-b972-33bdb09e4990" />

Now you want to import the MEM mods you want to convert into the ME3Tweaks Mod Manager. Drag and drop the mem mod over the manager and when it gets a pop up click Import.

<img width="386" height="235" alt="2026-11-16_17h15_23" src="https://github.com/user-attachments/assets/e67db552-c677-431a-961b-bc38d4e3c6d2" />

To use the converter go to Beta > Convert .mem to M3 Texture Override

<img width="424" height="114" alt="2026-11-16_17h12_56" src="https://github.com/user-attachments/assets/b5979eb7-c702-4fc6-be21-94c9cce471e2" />

Now pick the mem mod you want to convert, in my example I am converting my LE2 Black Jeans Dress. Then click Convert.

<img width="450" alt="2026-11-16_17h24_47" src="https://github.com/user-attachments/assets/7b44b6aa-3747-4eba-aa42-9f53ef672601" />

Now select your DLC mod. If only converting one mod it will be the one DLC mod you created. If you plan to convert multiple for the first one you can target the DLC mod you plan to install. After target the alt DLC mod. Then press Select.

<img width="450" alt="2026-11-16_17h27_31" src="https://github.com/user-attachments/assets/c340e622-f9db-4202-b1ab-9b1f4d83d4e3" />

This then pops up.

<img width="450" alt="2026-11-16_17h29_09" src="https://github.com/user-attachments/assets/813f4d81-b537-446b-bdd3-aca6daffc6c4" />

So if your mod does target a DLC mod, you want to do what this popup suggests. If not you can press Restore.

If you have the texture already installed you can press Skip Install otherwise click Install Textures.

<img width="450" alt="2026-11-16_17h30_43" src="https://github.com/user-attachments/assets/967a4f09-1207-4603-828f-8496d7f8fc34" />

Then wait for the conversion to finish.

If you are making more than one conversion copy the created files into your other DLC mod.

## Creating a M3TO from Scratch

For this we want to make our package where your textures will be stored. In Me3TweaksModManager go to Tools > Legendary Explorer (Stable)

<img width="450" alt="2026-11-18_16h26_38" src="https://github.com/user-attachments/assets/6818c273-8d61-4904-b4d6-19a2f37f9cf6" />

Next you want to go to Core Editors in Legendary explorer once it loads and then Package Editor.

<img width="450" alt="2026-11-18_16h29_37" src="https://github.com/user-attachments/assets/1cec2703-7681-470c-aaf6-373e9130e9fa" />

Once that opens go to File > Create new > New empty package or alternatively press Ctrl + N

<img width="450" alt="2026-11-18_16h39_25" src="https://github.com/user-attachments/assets/ff21c0a0-58c7-4e3a-82a0-84276d31a85e" />

Choose the game you're making the texture override for, in this example Legendary edition 2.

<img width="450" alt="2026-11-18_16h40_41" src="https://github.com/user-attachments/assets/ff5a677b-383b-4823-9f56-65d85db56565" />
