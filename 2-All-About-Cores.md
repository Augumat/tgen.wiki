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
The `manifest.txt` file in the root directory should just contain the full name of the Core (this would usually just be the name of the game that it represents)

## Fighters
stub

## Costumes
stub

The `fighters` folder can contain any number of fighters.

***

# Core Blob Files
These files are created to cut down on load times and make it easy to archive or share Cores once you're happy with how they look.
