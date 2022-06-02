![](stub)

***

# Topbar
The topbar of the window simply has a Help button that links to this wiki and a button to close the window.

This may change in the future, but for now that should be sufficient.

***

# Format Selection
This section deals with setting the framework that the player information in the next section will be rendered into.

If there isn't at least 1 valid Core and at least 1 valid Template, you will not be able to generate a thumbnail and the rest of the interface will remain locked.

The generator will attempt to remember the Core and Template you had selected when you last closed the program and automatically select those the next time it opens.  If you are launching the app for the first time or if you deleted the `settings` file in the root directory, it will default to the first Core and first Template that are loaded from the filesystem.

## Core Selection
Use this dropdown box to select which Core to use when rendering the current thumbnail. Cores refer to the list of fighters that a player can choose along with their names, alternate costumes, and icons. These assets are also used to list options in the [Player Information](https://github.com/Augumat/tgen/wiki/1-Interface-Overview#players) section.

See [All About Cores](https://github.com/Augumat/tgen/wiki/2-All-About-Cores) to learn how you can create your own. 

Type into the box while it's selected to narrow the results or use the up and down arrow keys to navigate the current list of options.

## Template Selection
Use this dropdown box to select which Template to use when rendering the current thumbnail. Templates refer to the way that the assets from the current Core are arranged and layered in the final thumbnail.  Templates can also specify custom fonts to be used when drawing each separate text line.

See [All About Templates](https://github.com/Augumat/tgen/wiki/3-All-About-Templates) to learn how you can create your own.

Type into the box while it's selected to narrow the results or use the up and down arrow keys to navigate the current list of options.

## Reload Assets Button
This button will attempt to rebuild and reload all Cores and Templates from their respective folders. This button is meant to enable quick prototyping of new cores and templates, as you can easily edit files in the source folder before switching to the app and using the reload button without having to close and reopen the program.

**Please note that reloading assets will NOT overwrite any existing `.core` and `.template` files with duplicate names!** 

If you want to start editing a Core or Template, make sure you delete or rename the old `.core` or `.template` file first. See [All About Cores](https://github.com/Augumat/tgen/wiki/2-All-About-Cores#distributable-core-files) or [All About Templates](https://github.com/Augumat/tgen/wiki/2-All-About-Templates#distributable-template-files) for more information about these files.

***

# Match Information
stub

## Players
stub

## Match & Tournament
stub

***

# Live Preview
stub

***

# Actions
stub

## Clear Fields
stub

## Generate
stub

***

# Settings
stub

***

# Batch Generation
stub