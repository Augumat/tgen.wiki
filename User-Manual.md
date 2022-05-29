Welcome to the wiki for Aug's Thumbnail Generator!

# Interface Overview
stub



# Directory Structure
stub



# Cores
stub

## Anatomy of a Core
stub



# Templates
stub

## Anatomy of a Template
stub



# Batch Files
Batch generation was introduced to assist with generating thumbnails for larger events where there are large numbers of matches to iterate through.  To use this feature, create a batch file with your text editor of choice and drag the file into the _Batch Generation_ area in the bottom right corner of the interface.

## Batch File Format
Batch files begin with a single header line that includes the [Core](https://github.com/Augumat/tgen/wiki#cores) and [Template](https://github.com/Augumat/tgen/wiki#templates) to use, as well as the event number of the tournament.

After the 

## Example Batch File
```
smashultimate slambana 112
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

Technically, the parser ignores newlines/tabs/spaces at the ends of each chunk of information (between the separators `>` `:` `,` ), so the entire batch file could be written in one line.  Formatting it this way seems to be the simplest and easiest to look at in my opinion, although you can feel free to change it up if you have a different workflow or even if you were generating these template files automatically with a tool you made.
