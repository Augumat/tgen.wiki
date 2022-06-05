# Batch Files
Batch generation was introduced to assist with generating thumbnails for larger events where there are large numbers of matches to iterate through.  To use this feature, create a batch file with your text editor of choice and drag the file into the _Batch Generation_ area in the bottom right corner of the interface.

## Batch File Format
Batch files begin with a single header line that includes the folder or blob file name for a [Core](https://github.com/Augumat/tgen/wiki/All-About-Cores), a [Template](https://github.com/Augumat/tgen/wiki/All-About-Templates), and the event number of the tournament separated by commas `,`. If the Template you are using does not use the event number feature then you may simply omit it.

```
core,template,event number
```

> ℹ️ _Blob files are the `.core` or `.template` files that are generated when the program exits and serve as a compressed format for a full Core or Template. See [All About Cores](https://github.com/Augumat/tgen/wiki/2-All-About-Cores#core-blob-files) or [All About Templates](https://github.com/Augumat/tgen/wiki/3-All-About-Templates#template-blob-files) for more information about these files._

Following the header line is a list of every match to be generated in this batch.

Matches include the match designation (Winners Round 1, Losers Semifinals, Grand Finals, etc.) and the tag, fighter, and costume of both players arranged according to the following format.
```
>match designation
:player tag 1,fighter name,costume id
:player tag 2,fighter name,costume id
```

Additionally, if you want to show that a player used more than one fighter during the set, any fighter name and costume pairs included after the first can be accessed and displayed by a Template using the icon layers. 
This is how it would look;

```
>match designation
:player tag 1,first fighter name,first costume id,second fighter name,second costume id
:player tag 2,fighter name,costume id
```

If the Template used by this batch file does not use the icon layer, this information will simply be ignored.

See [All About Templates](https://github.com/Augumat/tgen/wiki/3-All-About-Templates#icon-layers) for more information on how to use icon layers in your Templates.

As a side note, the parser ignores newlines/tabs/spaces at the ends of each chunk of information (between the separators `>` `:` `,` ), so the entire batch file could be written in one line or in whatever other format you find most aesthetically pleasing so long as it fits the bare minimum structure show below.

`>`(match)`:`(tag)`,`(fighter)`,`(costume)`:`(tag)`,`(fighter)`,`(costume)

## Example Batch File
```
smash_ultimate,slambana,112

>Winners Quarters
:JVL | SweatyLemons,lucina,1
:Isohel,link,0

>Winners Round 2
:Isohel,link,0
:Rogue Juan,metaknight,0

>Losers Finals
:Cyber,olimar,1
:JVL | SweatyLemons,lucina,1

>Winners Semis
:underdogg,snake,2
:VALKYRIE,cloud,1

>Losers Eighths
:Isohel,link,0
:CSS | Kief,ken,1

>Winners Semis
:Cyber,pyramythra,1
:JVL | SweatyLemons,lucina,1
```

Formatting it this way seems to be the simplest and easiest to look at in my opinion, although you may choose to format it differently to better fit your workflow.

***

# Error Messages
Coming Soon!

***

# Running Headless
Coming Soon!
