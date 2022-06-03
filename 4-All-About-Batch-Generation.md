# Batch Files
Batch generation was introduced to assist with generating thumbnails for larger events where there are large numbers of matches to iterate through.  To use this feature, create a batch file with your text editor of choice and drag the file into the _Batch Generation_ area in the bottom right corner of the interface.

## Batch File Format
Batch files begin with a single header line that includes the folder or blob file name for a [Core](https://github.com/Augumat/tgen/wiki/All-About-Cores), a [Template](https://github.com/Augumat/tgen/wiki/All-About-Templates), and the event number of the tournament separated by spaces. If the Template you are using does not use the event number feature then you may simply omit it.

_Blob files are the `.core` or `.template` files that are generated when the program exits and serve as a compressed format for a full Core or Template. See [All About Cores](https://github.com/Augumat/tgen/wiki/2-All-About-Cores#distributable-core-files) or [All About Templates](https://github.com/Augumat/tgen/wiki/2-All-About-Templates#distributable-template-files) for more information about these files._

Following the header line is a list of every match to be generated in this batch.

Matches include the match designation (Winners Round 1, Losers Semifinals, Grand Finals, etc.) and the tag, fighter, and costume of both players arranged according to the following format.
```
>match designation
:player tag 1, fighter name, costume id
:player tag 2, fighter name, costume id
```

Technically, the parser ignores newlines/tabs/spaces at the ends of each chunk of information (between the separators `>` `:` `,` ), so the entire batch file could be written in one line or in whatever other format you see fit so long as it satisfies the basic requirements of

`>`(match)`:`(tag)`,`(fighter)`,`(costume)`:`(tag)`,`(fighter)`,`(costume)

## Example Batch File
```
smash_ultimate slambana 112

>Winners Quarters
:JVL | SweatyLemons,lucina,1
:Isohel,link,?

>Winners Round 2
:[Isohel]
:Rogue Juan,metaknight,?

>Losers Finals
:Cyber,olimar,1
:[JVL | SweatyLemons]

>Winners Semis
:underdogg,snake,2
:VALKYRIE,cloud,1

>Losers Eighths
:[Isohel]
:CSS | Kief,ken,1

>Winners Semis
:[Cyber]
:[JVL | SweatyLemons]
```
(the example doesn't include every match from the actual tournament for brevity's sake)

Formatting it this way seems to be the simplest and easiest to look at in my opinion, although you can feel free to change it up if you have a different workflow or even if you were generating these template files automatically with a tool you made.
