Offsets are two byte values, specifying the difference between two points in the ROM. Often times it describes how far into a [[PRG Bank]] [[Level Data | level structure]] or [[Enemy and Item Data | Enemies and Items]] is located, based on the [[Object Set]] of the level.

See the example calculation [[here | https://github.com/mchlnix/SMB3-Foundry/wiki/Level-Structure#location-of-level-information-in-the-rom]].

But also specific data, like the list of [[Overworld Structure Blocks | Overworld Structure Block]] can be accessed using offsets.

Note that offsets differ from [[Addresses | Address]], as used in this wiki, by being relative to another value. Addresses are absolute values, exceeding the two byte limit of offsets, and describe where in the ROM something is located, starting from 0.

Also note that offsets are stored as little-endian in the ROM. Meaning an offset `0xABCD` is stored as `CD AB` in the ROM.