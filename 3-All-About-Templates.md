# Overview
Templates describe how the program should arrange and manipulate the match information from the generator and images from the selected Core to generate a thumbnail image.

**All images used for Template Layers must be PNGs for quality reasons.**

***

## Naming Conventions

### Folder Naming

**All folders should use only lowercase letters or numbers (`a-z`, `0-9`) with no spaces or special characters!**

It is recommended to simply omit any of the excluded characters when creating the folder for a Template.

e.g. `House of Paign` -> `houseofpaign`.

### File Naming

TODO: FIX ALL AFTER

There are only 3 different file naming schemes for Cores:

* special files like `manifest.txt` and `costumes.txt` must always have that exact name, since that is how the program identifies them.
* Render files should always consist of a prefix `r` and a unique number to identify the Render with.
* Icon files should always consist of a prefix `i` and the same number as the Render that the Icon represents.

The identifying numbers used for Renders and Icons should start at 0 and count up without skipping any entries.

***

# Template Directory Structure

```
template_name
\ fonts
    \ font1.ttf
    \ font2.ttf
    \ ...
\ layers
    \ layer1.png
    \ layer2.png
    \ ...
\ manifest.txt
```
## Fonts
stub

## Layers
stub

## Manifest
The `manifest.txt` file in the root directory should contain the full name of the Template (this would usually just be the name of the event that it was made for) followed by a `>` and two numbers representing the width and height of the output thumbnail separated by a lowercase `x`.

Here are some commonly used dimensions with a 16:9 aspect ratio:
* 1280x720
* 1920x1080
* 2560x1440

This list isn't exhaustive, but I wouldn't recommend going higher or lower than this for file size and quality loss reasons respectively.

Finally, here is a complete example of what `manifest.txt` could look like for a Smash Ultimate Template.
```
Slambana v1.0
> 1280x720
```

***

# Layers

## Render Layers
stub

## Icon Layers
stub

## Text Layers
stub

## User Defined Layers
stub

***

# Template Blob Files
stub

These files are created to cut down on load times and make it easy to archive or share Templates once you're happy with how they look.