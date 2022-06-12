# Overview
Cores contain all of the assets for each playable Fighter from a specific game.

Cores are separated from Templates so that the large Fighter render image files (which there are usually a decent number of, especially when Fighters have alternate Costumes) don't have to be repackaged with each individual Template.

***

# Core Folder Structure
```
corename
\ fighters
  \ fighter1
    \ renders
      \ render1.png
      \ render2.png
      \ ...
    \ icons
      \ icon1.png
      \ icon2.png
      \ ...
    \ costumes.txt
  \ fighter2
  \ ...
\ manifest.txt
```
Some important notes about the folder structure:
* there can be any number of Fighters
* the number of renders must always match the number of icons

## Manifest
The `manifest.txt` file in the outermost folder should just contain the full name of the Core (this would usually just be the name of the game that it represents).

## Fighters
Every folder inside of the `fighters` folder represents one playable Fighter that either of the competing players could select.
I recommend using only the lowercase letters from the Fighter's name with no punctuation or symbols.
Don't worry about making it look nice, since this folder name isn't how the name will be displayed in the program.
The display name for each Fighter is defined in `costumes.txt`, which we will go over in [the next section](https://github.com/Augumat/tgen/wiki/2-All-About-Cores#costumes).

Inside each fighter folder is a `renders` folder, an `icons` folder, and a text file called `costumes.txt`.

### Renders
Renders are the large-form images of each Fighter that are displayed on either side of the thumbnail, usually with one mirrored so it faces the other.

All Render images should be the same size, and 

TODO filenames

### Icons
Icons are small images that represent each Fighter and Costume and are used to easily distinguish between the variants when using the program.
It is recommended to use 32x32 pixel images for icons, as this is the resolution that is used by default in the generator.

TODO filenames

Additionally, a Template can choose to display multiple Fighter icons for a player.
(if they used multiple Fighters during a single set for example)

Click [here](https://github.com/Augumat/tgen/wiki/3-All-About-Templates#icon-layers) to learn more about icon layers and how you can use them in your own Templates.

### Costumes
stub

***

# Core Blob Files
These files are created to cut down on load times and make it easy to archive or share Cores once you're happy with how they look.

Core Blob files will have the `.tgcore` suffix in their filename.