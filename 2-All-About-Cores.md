# Overview
Cores contain all of the assets for each playable Fighter from a specific game.

Cores are separated from Templates so that the large Fighter render image files (which there are usually a decent number of, especially when Fighters have alternate Costumes) don't have to be repackaged with each individual Template.

**All images used for Fighter Renders and Icons must be PNGs for quality reasons.**

***

## Naming Conventions

### Folder Naming

**All folders should use only lowercase letters or numbers (`a-z`, `0-9`) with no spaces or special characters!**

It is recommended to simply omit any of the excluded characters when creating the folder for a Core or a Fighter.

e.g. `Smash Ultimate` -> `smashultimate` or `Mr. Game & Watch` -> `mrgamewatch`.

### File Naming

There are only 3 different file naming schemes for Cores:

* special files like `manifest.txt` and `costumes.txt` must always have that exact name, since that is how the program identifies them.
* Render files should always consist of a prefix `r` and a unique number to identify the Render with.
* Icon files should always consist of a prefix `i` and the same number as the Render that the Icon represents.

The identifying numbers used for Renders and Icons should start at 0 and count up without skipping any entries.

***

# Core Folder Structure
```
corename
\ fighters
    \ fightername1
        \ costumes.txt
        \ r0.png
        \ i0.png
        \ r1.png
        \ i1.png
        \ ...
    \ fightername2
    \ ...
\ manifest.txt
```
Some important notes about the folder structure:
* there can be any number of Fighters
* each Fighter can have any number of Costumes
* there must be a Render and an Icon image for each Costume

## Manifest File
The `manifest.txt` file in the outermost folder should just contain the full name of the Core (this would usually just be the name of the game that it represents).

## Fighter Folders
Every folder inside of the `fighters` folder represents one playable Fighter that either of the competing players could select.
The display name for each Fighter is defined in `costumes.txt`, which we will go over later in the [costumes](https://github.com/Augumat/tgen/wiki/2-All-About-Cores#costumes-file) section.

Each Fighter folder contains all of the Renders and Icons for that Fighter's Costumes and a text file called `costumes.txt`.

### Render Files
Renders are the large-form images of each Fighter that are displayed on either side of the thumbnail, usually with one mirrored so it faces the other.

All Render images across every Fighter should have the same width and height so the thumbnails that are generated look consistent.
I would also recommend making sure that every Fighter is facing in the same direction for each one of their Renders for consistency.

All Renders should also follow the naming convention outlined in the [naming conventions](https://github.com/Augumat/tgen/wiki/2-All-About-Cores#naming-conventions) section.

### Icon Files
Icons are small images that represent each Fighter and Costume and are used to easily distinguish between the variants when using the program.
It is recommended to use 32x32 pixel images for icons, as this is the resolution that the program will display them at in the interface.

Additionally, a Template can choose to display multiple Fighter icons for a player.
(if they used multiple Fighters during a single set for example)

Click [here](https://github.com/Augumat/tgen/wiki/3-All-About-Templates#icon-layers) to learn more about icon layers and how you can use them in your own Templates.

If you plan to use Icon layers in your Templates and want to use Fighter icons larger than 32x32 pixels, make sure to use a higher resolution for any included Icon files to avoid ugly upscaling artifacts when the Icons are drawn.

### Costumes File
The `costumes.txt` file contains the display names for each different Costume.
Each line should contain a single name, with the first line corresponding to Costume 0, the second Costume 1, etc. These names **can** contain special characters and spaces unlike their simplified names used for the containing folder.

The first Costume (the one associated with the number 0) will be used as the default name and appearance for the Fighter.

Here's an example of what a Fighter folder and its `costumes.txt` file might look like on Windows:

![Example of a Fighter Folder for Bowser Junior](https://github.com/Augumat/tgen/blob/master/wiki/example_fighter_folder.PNG)
```
Bowser Jr.
Larry
Roy
Wendy
Iggy
Morton
Lemmy
Ludwig
```

***

# Core Blob Files
These files are created to cut down on load times and make it easy to archive or share Cores once you're happy with how they look.

Core Blob files will have the `.tgcore` suffix in their filename.