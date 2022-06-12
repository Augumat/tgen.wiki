# Overview
Cores contain all of the assets for each playable character from a specific game.

Cores are separated from Templates so that the many large character render files don't have to be repackaged with each individual Template.

***

# Core Directory Structure
```
core_name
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
Some important notes about the directory structure:
* there can be any number of fighters
* the number of renders must always match the number of icons

## Manifest
The `manifest.txt` file in the root directory should just contain the full name of the Core (this would usually just be the name of the game that it represents) followed by a `>` and two numbers representing the width and height of the output thumbnail.

Here are some commonly used dimensions with a 16:9 aspect ratio:
* 1280x720
* 1920x1080
* 2560x1440

This list isn't exhaustive, but I wouldn't recommend going higher or lower than this for file size and quality reasons respectively.

Finally, here is a complete example of what `manifest.txt` could look like for a Smash Ultimate Template.
```
SmUsh v1.0
> 1280 720
```

## Fighters
Fighters are the 

The `fighters` folder can contain any number of fighters.

## Costumes
stub

***

# Core Blob Files
These files are created to cut down on load times and make it easy to archive or share Cores once you're happy with how they look.

Core Blob files will have the `.tgcore` suffix in their filename.
