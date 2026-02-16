# Things outside of `pak_01dir`
## Game Info
Just edit inside the `gameinfo.txt` The `game` and `tittle` from `MyMod` to the name of your mod. <br>
**NOTE: You will have to restart Steam, so the name changes**


## Icons and stuff
Icons will be located in the `resource` folder. You will need to edit/make the following files: 
* `game.ico` -> **256x256**
* `icon.tga` -> **16x16**
* `icon_big.tga` -> **32x32**

All you have to do is replace them with your own Icons. <br>
**NOTE: You will have to restart Steam, so the Icons change**

## Subtitles and UI
In the `Resource` folder, Your mod should have these:
* `subtitles_english.txt`
* `[NameOfYourMod]_english.txt` (Depends on the mod folder. If it's named `Portal4`, it will be `Portal4_english.txt`)
* `basemodui_english.txt`

In `basemodui_english.txt`, make sure to change `"My Mod"` in the 1709's line. <br> The `subtitles_english.txt` file is just used for subtitles. Currently, see the [VDC page about subtitles](https://developer.valvesoftware.com/wiki/Closed_Captions) to get a better understanding. 

## Replacing the Main Menu Video
In order to do that, you're gonna need [Rad Game Tools](https://www.radgametools.com/bnkdown.htm). Download the first one, and extract it using the password `RAD`. <br>
After installing it, Open "Rad Game Tools", and find your Video file (Without sound). Then just select it, and click on "Bink It!" 
![Settings In Rad Game Tools](https://github.com/CheeseInSpace/Portal2-Example-Mod/blob/master/res/wiki/RadGameToolsSettings.png) <br>
When it's done, place the `.bik` file in the `media/` folder, and change the name, depending on the Act (Look bellow in the "Changing the Main Menu Music" for information about Acts)

# Stuff in the `pak01_dir` folder
Things that will need modifying in the `pak01_dir` folder.
## Changing the Main Menu Music
**Important: `.wav` files can only be used, with the sample rate to 44100Hz. Software like [Audacity](https://www.audacityteam.org/) can be used to export sounds in the `.wav` format.**

Main menu music will be located in `sound/music/mainmenu/` under the names `portal2_background01.wav`, And up for 05. Something important to note, is that Portal 2 has Act's, so if you're in (for Example) sp_a2_bts01, The main menu will use the `portal2_background02.wav` music, and the `menu_act02.bik` video. Just replace the Sound files with your own music.

## Changing the Logo
You're gonna need to have [VTFEdit Reloaded](https://github.com/Sky-rym/VTFEdit-Reloaded/releases) (Or just [VTFEdit](https://developer.valvesoftware.com/wiki/VTFEdit) )

Create an image with the Program you prefer, and set the Width to 512 and Height to 128. Now create your logo.

When you did that, open **VTFEdit Reloaded**, go to File, Create New -> VTF, then pick your saved file (for Example, portal2logo.png). 
In the options, turn off "resize", and in advanced, set the version to 7.5. Then just go to "file" -> "Save As" and set the name to `portal2logo.vtf`. 
Place the VTF in `materials/vgui/`.

## Changing the Spinner
You'll need to Prepare 8 images. After you have them ready, Open **VTFEdit**, Go to "Create New" -> "VTF" and select your images. In my case, it will look something like this
![Image Of VTFEdit Reloaded](https://github.com/CheeseInSpace/Portal2-Example-Mod/blob/master/res/wiki/VTFEdit_Reloaded_example.png) <br>
Make sure you have 7 frames, and go ahead and export it. Place it in `materials/vgui/`, and you should be done.