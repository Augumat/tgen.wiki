# Overview
Templates describe how the program should arrange and manipulate the match information from the generator and images from the selected Core to generate a thumbnail image.

**All images used for Layers and Masks must be PNGs.**

***

## Naming Conventions

### Folder Naming

**All folders should use only lowercase letters or numbers (`a-z`, `0-9`) with no spaces or special characters!**

It is recommended to simply omit any of the illegal characters when creating the folder for a Template.

e.g. `House of Paign` -> `houseofpaign`.

### File Naming

There are only 3 different file naming schemes for Templates:

* `manifest.txt` and `ordering.txt` are special files and must always have those exact names, since that is how the program identifies them.
* Font files should always consist of a prefix `f` and a unique number to identify the Font with.
* Layer files should always consist of a prefix `l` and a unique number to identify the Layer with.
* Mask files should always consist of a prefix `m` and a unique number to identify the Mask with.

The identifying numbers used for Fonts, Layers, and Masks should start at 0 and count up without skipping any entries.

***

# Template Folder Structure
```
templatename
\ f0.ttf
\ f1.ttf
\ ...
\ l0.png
\ l1.png
\ ...
\ m0.png
\ m1.png
\ ...
\ manifest.txt
\ ordering.txt
```

All Font, Layer, and Mask files should be placed in the main folder together.

## Manifest
The `manifest.txt` file in the main folder should contain the full name of the Template (this would usually just be the name of the event that it was made for) followed by a `>` and two numbers representing the width and height of the output thumbnail separated by a lowercase `x`.

Here are some commonly used dimensions with a 16:9 aspect ratio:
* 1280x720
* 1920x1080
* 2560x1440

This list isn't exhaustive, but I wouldn't recommend going higher or lower than this for file size and quality loss reasons respectively.

Finally, here is a complete example of what `manifest.txt` could look like for a Smash Ultimate Template.
```
House of Paign
> 1280x720
```

## Font Files
Each custom Font's `.ttf` (True Type Font) file should be placed here.

Fonts are actually completely optional, if a custom Font isn't specified for a Text Layer it will just use the default raylib font.
However, if you want to have full control over the look and feel of your Template you're encouraged to include your own Fonts.

Read more about where fonts are used, look to the [Text Layers](https://github.com/Augumat/tgen/wiki/3-All-About-Templates#text-layers) section.

## Layer Files
Each custom Layer's image should be placed here.

Read more about what Layers can do in the [Layers](https://github.com/Augumat/tgen/wiki/3-All-About-Templates#layers) section.

## Ordering
The `ordering.txt` file describes the order that Layers and assets from the selected Core are drawn to the output thumbnail.

Read through [the next section](https://github.com/Augumat/tgen/wiki/3-All-About-Templates#specifying-the-draw-ordering) to learn how to organize your own Template's ordering.

***

# Specifying the Draw Ordering
`ordering.txt` consists of a list of Layers that are draws on top of each other in that order.

Some Layers are built into the generator and can be invoked in the order given in `ordering.txt`, others are provided by the Template creator.
e.g. backdrops, overlays, logos, etc.

## Layers
When using any of the additional arguments that Layers can take they can be provided in any order.

Below is a list of each type of Layer that can be used:

### Render Layers
Render Layers draw Fighter Renders from the currently selected Core.
* `r0` draws the Render for the first player's selected Fighter.
* `r1` draws the Render for the second player's selected Fighter.

Render Layers can also take a number of optional arguments:
* `location` - 2 integers separated by a comma. This argument determines the position of the top left corner of the Render (BEFORE any mirroring). If omitted, the Render will be drawn at `0,0`.
* `mirror` - 1 or 2 characters, the program will recognize any of `x`, `y`, or `xy`/`yx`. This argument tells the program to mirror this Render image over the listed axis or axes. If omitted, the program will not mirror the Render.

### Icon Layers
Icon Layers draw Fighter Icons from the currently selected Core.
* `i0` draws the Icon(s) of the first player's selected Fighter(s).
* `i1` draws the Icon(s) of the second player's selected Fighter(s).

This Layer can also display multiple Icons per player to indicate that they used multiple different Fighters during the set, but that feature is currently unique to thumbnails generated using a [Batch File](https://github.com/Augumat/tgen/wiki/4-All-About-Batch-Generation).

Icon Layers can also take a number of optional arguments:
* `location` - 2 integers separated by a comma. This argument determines the position of the top left corner of the Icon(s) (BEFORE any mirroring). If omitted, the Icon(s) will be drawn at `0,0`.
* `mirror` - 1 or 2 characters, the program will recognize any of `x`, `y`, or `xy`/`yx`. This argument tells the program to mirror this Render image over the listed axis or axes. If omitted, the program will not mirror the Render.
* `direction` - 1 character, either `u` for up, `d` for down, `l` for left, and `r` for right. This makes lists of multiple icons grow in the specified direction instead of horizontally. If this argument is omitted, the icon list will grow to the right.
* `padding` - 1 integer. This is the number of pixels to insert inbetween each icon when there are multiple icons to display. If omitted, this will default to 1.

### Text Layers
Text Layers draw text from the editor.
* `t0` draws the first player's tag.
* `t1` draws the second player's tag.
* `t2` draws the first player's character's display name.
* `t3` draws the second player's character's display name.
* `t4` draws the event title and number.
* `t5` draws the match designation.

Text Layers can also take a number of optional arguments:
* `location` - 2 integers separated by a comma. This argument determines the text's starting position. If omitted, the text will start at `0,0`.
* `align` - 1 character, either `l` for left-to-right, `c` for centered, or `r` for right-to-left. This argument determines how the text will be drawn in relation to the `location`. If this argument is omitted, the text will be centered around its `location`.
* `size` - 1 integer. This is the font size to use. If omitted, size `20` will be used.
* `color` - 3 integers separated by commas. These represent the Red, Green, and Blue values of the color to use for the text, respectively. If omitted, this will default to `0,0,0` (black).
* `font` - 1 integer. This should match the number in the filename of a Font file included with the Template. If omitted, this will default to the basic Raylib font included with the program.

### Custom Layers
To display any user-defined layers, just invoke the filename (without the `.png` extension).

User Defined Layers can also take an optional argument:
* `location` - 2 integers separated by a comma. This argument determines the position of the top left corner of the image. If omitted, the image will be drawn at `0,0`.

### Mask Layers
Mask Layers use a grayscale [mask](https://en.wikipedia.org/wiki/Mask_(computing)#Image_masks) to 
TODO FINISH

Mask Layers can also take an optional argument:
* `location` - 2 integers separated by a comma. This argument determines the position of the top left corner of where the mask will be applied. If omitted, the position will default to `0,0`.

## Example Ordering
With all of the above in mind, here is an example of what an `ordering.txt` file might look like:
```
>l0

>r0

>r1
:location=1280,0
:mirror=x

>l1

>t0
:location=282,50
:size=72
:font=0

>t1
:location=998,50
:size=72
:font=0

>t4
:location=282,50
:size=72
:font=0

>t5
:location=282,50
:size=48
:font=1
```

And here is what a thumbnail generated with that `ordering.txt` looks like:

![The output thumbnail](TODO)

***

# Template Blob Files
These files are created to cut down on load times and make it easy to archive or share Templates once you're happy with how they look.

Template Blob files will have the `.tgtemplate` suffix in their filename.