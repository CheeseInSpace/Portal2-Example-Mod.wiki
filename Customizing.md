# Things outside of `pak_01dir`
## Game Info
`GameInfo.txt` is a [KeyValues](https://developer.valvesoftware.com/wiki/KeyValues) config file that describes a Source mod. In `GameInfo.txt`, You're gonna want to change "MyMod" to the name of your mod, and you should be done. <br>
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

In `basemodui_english.txt`, make sure to change `"My Mod"` in the 1709's line. <br> The `subtitles_english.txt` file is used for subtitles. Currently, see the [VDC page about subtitles](https://developer.valvesoftware.com/wiki/Closed_Captions) to get a better understanding. 

## Replacing Videos
In order to do that, you're gonna need [Rad Game Tools](https://www.radgametools.com/bnkdown.htm). Download the first one, and extract it using the password `RAD`. <br>
After installing it, Open "Rad Game Tools", and find your Video file (Without sound). Then just select it, and click on "Bink It!" 
![Settings In Rad Game Tools](https://github.com/CheeseInSpace/Portal2-Example-Mod/blob/master/res/wiki/RadGameToolsSettings.png) <br>
When it's done, place the `.bik` file in the `media/` folder, and change the name, depending on the Act (Look bellow in the "Changing the Main Menu Music" for information about Acts)

Same Applies for intro movies. The game checks inside `media/startupvids.txt`, and then plays them when launching the game. You can change it from `valve.bik` to whatever `.bik` file you want. Multiple videos can be played on startup. <br>
Example from **Portal Stories: Mel**
```
media/Prism_Studios.bik
media/source.bik
```
## Customizing the "Play Singleplayer"
**IMPORTANT: Make sure to compile `pak01_dir`, even if you haven't edited it yet, since it changes the main menu layout** <br>
Currently, when you go to "Play Singleplayer", you're gonna have "New Game", "Continue" and "Chapter Selection" with only 1 Chapter. To add/remove things, you'll need to edit `scripts/extras.txt`. It's pretty easy to do. You just have to change some stuff. An example:
```
"chapter2"
{
	"title"		"Chapter 2"
	"subtitle"	"Surface"
	"map"   "sp_a2_outside"
	"pic"		"vgui/chapters/chapter2"
}
```

# Stuff in the `pak01_dir` folder
Things that will need modifying in the `pak01_dir` folder.
## Changing the Main Menu Music
**IMPORTANT: `.wav` files can only be used, with the sample rate to 44100Hz. Software like [Audacity](https://www.audacityteam.org/) can be used to export sounds in the `.wav` format.**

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

## Changing the Backgrounds
This is pretty easy, and only requries you to make VTF's again. Something important, is that they have to have the 2 sides the same, even in Widescreen. I'll be going with 2048x2048. You can go with any size you want, as long as it's to the power of 2. <br>
First, I'm gonna replace the contents of `materials/console/`. I'm not gonna explain how to make a texture again, since we already did it a couple of times. You're gonna want everything on the left side ticked off, then export. The files to replace are as followed.
* `portal2_product_1.vtf`
* `portal2_product_1_widescreen.vtf`
* `portal2_product_2.vtf`
* `portal2_product_2_widescreen.vtf` <br>
You can make 2 images, for `portal2_product_1.vtf` and `portal2_product_2.vtf`, but I'm gonna go with only one.

Now for the loading screens in acts, you're gonna have the same things to keep in mind like with the previus one, but now when making the texture, click "No Mipmap" and "No Level Of Detail" on the left, then just export and change the files in `materials\vgui\loading_screens\`. I recommend you opening them in VTFEdit to see how they look, and then replacing them. There are too many of them for me to type out, so like I said, check them out yourself.

# Note
I'm not gonna go in full detail how to replace other materials, since it's pretty easy, and you're lost, I recommend checking out a tutorial on VTF's.
