A level pointer is a data structure that is used in conjunction with [[Overworlds | overworld]]. Level pointers are placed on overworld [[Tiles | Map Tile]] to indicate a [[Level | level structure]] being present and accessible there. They are invisible to the player however.

## Data of a level pointer

A level pointer is made up of six pieces of information

- The screen of the overworld the level pointer appears on (overworlds can be 1 to 4 screens wide)
- The X and Y coordinates of the level pointer on that screen
- The [[Object Set]] of the level it is pointing to
- The [[Level Header]] offset
- The [[Enemies and Items]] offset

## How it's stored in the ROM

The data of a level pointer is not stored in one place, rather it is spread over four distinct lists of values. The screen number and X coordinate are encoded in one byte, like `ssss xxxx`, the Y coordinate and object set are also encoded in one byte, like `yyyy oooo`. The level header offset and enemies/items offset are both stored as two byte values in separate lists.

## How the data is accessed

When the player tries to enter a level from a given tile, the screen they are currently on and their coordinates are collected. The code then goes into the list of screen and X coordinates and traverses it, until it finds a byte that matches both values. It then remembers the index of that byte and looks at the list of object set and Y coordinates. 

It continues traversing that list, starting from the remembered index, until it finds a byte which matches the players Y coordinate. The code has now found the index to the level pointer the player is standing on. It remembers the object set and looks into the level offset and enemy/item offset lists at the same index and collects those values as well.