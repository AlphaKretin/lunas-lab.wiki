Paranormasight is in Unity and so the obvious first step is to use [AssetStudioGUI](https://github.com/Perfare/AssetStudio). There are 35 archives in the StreamingAssets folder in a standard Unity format, however they each have garbage inserted at the beginning of the file - possibly a checksum? These bytes need to be removed so that the `UnityFS` header is at the start of the file to be opened in AssetStudio. I'd keep the original files as backups - I haven't tested loading the game with the header-trimmed archives but I don't expect it would work.

Once you've got the archives open, most assets are easily viewable. However, character sprites are diced, and the atlas to reconstruct them has not yet been located by the community. Instead, sprites have been ripped from the game as it's running using NinjaRipper, however this is not a process I am familiar with.

Filenames related to dialogue and scene scripts seem to indicate its using a dialogue engine called Hazy - or perhaps that's a codename for the game? Notably, Hazy Night is the name of a track on the OST.

## Archive contents
* a000: Backgrounds
* a001: Ayame Tono sprites
* a002: Hideki Araishi sprites
* a003: Harue Shigima sprites
* a004: Hitomi Okuda sprites
* a005: Jun Erio sprites
* a006: Kohei Jonouchi sprites
* a007: Makoto Ashimiya sprites
* a008: Mio Kurosuzu sprites
* a009: Mayu Chozawa sprites
* a010: Richter Kai sprites
* a011: Storyteller sprites
* a012: Shogo Okiie sprites
* a013: Takumi Yumioka sprites
* a014: Tetsuo Tsutsumi sprites
* a015: Yakko Sakazaki sprites
* a016: Yoko Fukunaga sprites
* a017: Yutaro Namigaki sprites
* a018: Hajime Yoshimi sprites
* a019: Michiyo Shiraishi sprites
* a020: MonoBehaviours that seem related to settings and menus
* a021: UI - font, flowchart thumbnails, UI elements, Files and POI images, etc. Also includes misc arms (phone calls and spirit board) and background NPC silhouettes. 
* a022: Map - location photos and duo sprites (e.g. Harue and Richter)
* a023: UI buttons
* a024: Scene scripts, in what looks like a bespoke scripting language. Dialogue seems to be in Japanese
* a025: Music
* a026: Sound effects and some ambiance
* a027: Seems reserved for voice acting, but only has one sample sound named "sample voice" (which isn't a voice)
* a028: More ambiance
* a029-a033 don't exist
* a034: Wipes for scene transitions
* a035: More UI, mostly controller/keyboard buttons
* a036: Credits, license attributions, localisation dictionaries.
* a037: Particle effects, though not many
* a038: More UI again, many images (e.g. the game title) seem to be redundant with other archives, but these might be updated versions?
* Windows: No exportable assets

## Unused content
A summary of unused content, by archive, that hasn't found its way onto TCRF yet.
### a021
* 001, 002, 003: Unfinished portraits of Shogo, Yakko and Ayame
* chara, chara1, chara2, chara3: Placeholder portraits of Shogo for the Persons of Interest files. Used portraits end in an abbreviation of the character's name.
* prepro: UI assets from some sort of combat-focused game. Filename seems to mean "preproduction".
* story: An unused story chart thumbnail, similar to the first scene's (Yoko staring) but without colour tweaks
* story1: Another unused chart thumbnail, this one a solid black colour
* story2, story3: Screenshots of 2 unknown characters (from a different game?) with the appropriate digit scrawled over the top
* zyuei001: Unfinished art of the Taiko of Tsugaru's curse echo

### a022
photo_bg12: A thumbnail of Kurikikyo Cafe for the map navigation screen. I don't believe this is a location you can ever visit in free roam.

### a024
Various test and debug scene scripts, e.g. object_test, test_chara_pose, xeen_miyoshi.

### a026
SampleSE: A synthetic pulse  
Note that I haven't checked the sound effects (or the ambiance in a028) in detail to find unused ones

### a027
SampleVoice: The same sound as SampleSE. Also the only file in this archive, note that the game has no voice acting.

### a034
Are any of these scene transitions unused? Some of them feel kinda tacky so I dunno if they would have been used...

### a036
* Hazy_Localization_JP, Hazy_Localization_EN: While this file is definitely used, some of the text in it is not. It contains achievement names and descriptions, which don't appear in-game, only on Steam.
* scrollTextTest1_JP, scrollTextTest2_EN: A random list of Japanese names that, by the filename, were used to test a text display system. 

