## Level parts

A level consists of three components. The [[Level Header]], the [[Level Objects| level object]] and the [[Enemies/Items| enemies and items]].

An additional piece of information is necessary to correctly load a level, however. It's [[Object Set]]. This is encoded in different ways, depending on how the level is accessed. If the level is entered from an [[Overworld]], the object set of the level is encoded in the [[Level Pointer]] the player was standing on. If the player enters a pipe or goes through a door, the level is a [[Jump Destination]] and it's addresses and object set will have been encoded in the level header of the level they are leaving.

## Addresses of a level

The [[address]] of the level header is also called level address, since it holds (almost) all the meta data and configurable data of the level. The level objects also directly follow the level header in memory, so two of the three elements are in one spot.

The enemy and item data is stored together with the enemy and item data of all other levels in the ROM. Therefore, to completely describe the contents of a level, you need both the level address and the enemy and item address.

## Location of level information in the ROM

Since SMB3 uses [[Memory Banks]] to use more memory than the RAM of the NES can hold, it is prudent to keep information that is used together within one memory bank. Therefore code that generates level objects, which are used within specific object sets, is stored in the same memory bank to reduce the need to switch said memory banks unnecessarily.

Therefore levels of the same object set or sets are also place within one memory bank, together with the code to generate their level objects and other special behavior.

This also makes it possible to encode the location of a level in only two bytes. Normally this would only enable the game to place levels within the address range of 0x0000 and 0xFFFF, or around 65KB. But with the knowledge of specific object sets being confined to specific memory banks, this two byte offset now doesn't address the whole ROM, but only within the memory bank.

So to calculate the absolute address of a level header inside the ROM, the formula is `INES-Header Size + Object-Set-Specific Offset + Level-Header Offset`. Or as a concrete example for the stock level 1-1: `0x10 + 0x14000 + 0xbb82 = 0x1fb92`, with `0x14000` being the object set offset for the Plains object set and `0xbb82` being the level header offset used in the ROM to reference level 1-1.

## Accessibility of levels

It is a fact of the game that levels that are not accessible through the world map, as a jump destination or as one of the static levels each world has, might as well not exist.

There is no special value denoting the start or end of a level. The game simply interprets whatever data it is pointed to as a level and the only way to know if that actually is data meant to be parsed as a level is for a human to look at the result after the fact (unless the game just crashes).

