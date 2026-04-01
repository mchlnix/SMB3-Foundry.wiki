<img width="800" height="240" alt="level header" src="https://github.com/user-attachments/assets/f5677789-6cdb-484f-9eee-bc97f2d3bf28" />

The header of a [[Level | Level Structure]] is a nine byte long chunk of data holding most of the meta data and configuration options of a level. It is well ordered and has holes, showing the way it likely grew with the game and perhaps once encoded information, that was later removed from the game.

## What are bits and bytes?

A bit is a [[Binary | https://simple.wikipedia.org/wiki/Binary]] value of 0 or 1, which encodes one piece of information. For example whether something is present (1), or not (0). Or whether something is true (1), or false (0). This is also sometimes called a flag.

A byte is 8 consecutive bits. It could be a collection of independent flags, or taken together as a number, with values between 0 and 255 in [[Decimal | https://simple.wikipedia.org/wiki/Decimal]], or 0x00 and 0xFF in [[Hexadecimal | https://simple.wikipedia.org/wiki/Hexadecimal]].

Consequently two bytes taken together can form values between 0x0000 and 0xFFFF. This is often used for [[Offsets]] in the ROM.

When referring to the bytes in the level header, we will do so using [[0-Indexing]].

## What is masking?

It would've been possible to give every piece of information in the level header its own byte, however many of the data pieces need way fewer than the possible 256 values a byte could have, so to save space in the ROM, multiple pieces of information were placed together into one byte.

Say for example we wanted to encode eight different power ups Mario could get at the start of a level. This information can be covered by three bits, because `2^3 == 8`. Say additionally we would want to encode whether the P-Wing item is active as well. Since it is only yes or no, this can be encoded into one bit.

It would be economical to encode the information as `0000 PPPW`, where 0 is unused, P stands for the power up index and W or whether the P-Wing is active or not.

In order to be able to check whether the P-Wing is active, we want to compare it to a byte with that flag set, i.e. the bit set to one, so `0000 000W == 0000 0001`. But that only works, if the bits describing the power up are all 0, so they don't interfere with the comparison.

In order to achieve that, we apply a bit mask to the byte. A bit mask is as long as the value we want to mask, in this case 8 bits. It has a value of 1 for every bit we want to keep, and a zero or every bit we want to discard. For example `0000 1011 & 0000 0001 == 0000 0001`. The operand is the ampersand, because this operation is also a logical AND operation.

The same way we can mask out the power up bits, by doing `0000 1011 & 0000 1110 == 0000 1010`

## What is bit shifting?

In the above example, after masking out the power up bits, they are still one bit shifted to the left, since the P-Wing bit still exists, it's only set to 0.

If we would convert the value of the byte into a decimal number now it would be double the value it actually represents.

So in order to have the power up bits reflect their intended value, we have to shift them to the right by as many times as there are unrelated bits to the right of them. In this case only one.

Shifting values to the right in binary divides them by two, while shifting them to the left multiplies them by two.

That way a power up value of `0000 1010 >> 1 == 0000 0101` becomes 5 in decimal.

Note that this was just an example and there's no power up value decoded in the level header.

## What's an index?

To save space or decode more complex information, often the actual values are not stored in the level header itself, but somewhere else in the ROM in a list.

In order to know which of the elements in the list to use, be it an offset, level coordinate etc, we store the position of that element in the list, instead. Note that this is also done using 0-indexing.

So instead of encoding all possible x positions Mario could start a level at, for example, only a few ones are preselected, put into a list somewhere in the ROM and the level header only saves the position of the x position that its particular level will use.

If the index appears in the middle of the byte, it's value will first have to be masked and bit shifted to the right before being usable.

## Byte 0, 1, 2 and 3 - Jump destination offsets

<img width="800" height="240" alt="offset-bytes" src="https://github.com/user-attachments/assets/31d42d7a-4eef-4e30-a367-2926f73cba68" />

Every level header encodes a [[Jump Destination]]. This is a level that the player gets transported to, when they enter a pipe, a door or climb up a vine. This can be any level, even the same one the player is currently in.

Byte 0 and 1 of the level header encode an offset to the level header of the jump destination. However, if the two bytes appear in the form of 0xABCD in the level header, the offset is actually 0xCDAB.

Byte 1 and 2 encode an offset for the [[Enemies and Items]] to be used in the jump destination. This enabled, just like with level pointers, that the same level can be used with different sets of enemies and items, depending on where the player jumps into it from. The same applies here, if the offset in the level header is stored as 0xABCD, then the actual offset is 0xCDAB.

Note: For information on how to set Mario's start position in the jump destination, see also the [[Jump Object]].

## Byte 4 - Start position Y

<img width="800" height="240" alt="start y index" src="https://github.com/user-attachments/assets/d2be3cdd-2d60-4500-9ca8-7e84114a15a3" />

The first three bits of the byte 4 form an index of 8 possible values. The index goes into a list of predetermined Y coordinates which Mario can start a level from. The values of the vanilla ROM are `[0x17, 0x04, 0x00, 0x14, 0x07, 0x0B, 0x0F, 0x18]`. Note that the values are not ordered. 

Encoding the Y coordinate simply as a number would've taken up more space in the level header, so presumably they chose these eight to give them some flexibility, while keeping the level header small.

Although the very next bit ended up unused.

## Byte 4 - Screen count / Level size
<img width="800" height="240" alt="screen count" src="https://github.com/user-attachments/assets/25cb6717-e64c-46b5-ac49-177f6aadbebb" />

The last four bits of the byte 4 form a number, which denotes how many screens the level takes up. In case of a horizontal level, each screen is 16 [[Blocks]] wide, meaning at most a level can be `16 * 16 = 256` blocks wide. Size for vertical levels is a bit more complicated, but follows the same logic. 

Note, while the highest number that four bits can create is 15, a level cannot be zero screens wide, so it starts at one and will add whatever the screen number in the level header turns out to be to its final count.

## Byte 5 - Start position X
<img width="800" height="240" alt="start x index" src="https://github.com/user-attachments/assets/f3fa4a8d-8092-4fc8-9a4a-c0b56e915f66" />

The first bit of byte 5 is unused.

The next two bits form an index into a list of possible x positions Mario can start a level at. The values in the vanilla ROM are `[0x18, 0x70, 0xD8, 0x80]`. Note that these values need to be shifted to the left by 4 bits, before being usable.

## Byte 5 - Enemy and item palette
<img width="800" height="240" alt="enemy palette index" src="https://github.com/user-attachments/assets/7d0853e1-5d99-4990-9d51-d3d1e7524639" />

Bit 3 and 4 constitute a number between 0 and 3. It selects one of four [[Palettes | Color Palette]] which change the color schemes of enemies and items. Note that as of version 1.6 this is not currently reflected in the editor. So to check the colors of enemies, you need to check them in an emulator.

## Byte 5 - Level object palette
<img width="800" height="240" alt="object palette index" src="https://github.com/user-attachments/assets/87943b16-a6d6-4a30-80f9-4bb22a757631" />

The last three bits of byte 5 make up the level object palette number. There are 8 in total to choose from. These can be viewed and edited inside the editor.

## Byte 6 - Jump ends level flag
<img width="800" height="240" alt="pipe ends level" src="https://github.com/user-attachments/assets/4d579de9-fc0a-4f85-8d3b-4ba59182950b" />

The first bit of byte 6 decides whether entering a pipe or door, jumps to the jump destination also defined in the header, or if it should end the level outright, sending the player back to the overworld.

This flag is usually set in transition levels, where the player goes into a pipe in the overworld, enters a small level, then exits that level through a pipe again to appear somewhere else in the overworld. See also the [[Pipe Exit Pair]] object for more information.

## Byte 6 - Camera scroll type
<img width="800" height="240" alt="scroll type" src="https://github.com/user-attachments/assets/8bc9944e-28be-41a0-aacb-d00225e853ae" />

The next two bits decide the way the camera follows the player through the level. Only the first two seem to be well implemented and used in the game, where a value of 0 denotes the camera staying "on the ground" with the player, unless they are climbing a vine or start flying, and 1 let's the camera scroll vertically without any limitation.

## Byte 6 - Vertical level flag
<img width="800" height="240" alt="vertical level" src="https://github.com/user-attachments/assets/46bdfa93-7c88-485f-b240-fdbff93cadab" />

Bit 3 signals whether the level is vertical or not. Instead of levels growing longer, they now grow deeper and the start position coordinates flip.

## Byte 6 - Jump destination object set
<img width="800" height="240" alt="jump object set" src="https://github.com/user-attachments/assets/e80cf778-804d-49d9-b3bb-7c9eaba56024" />

Disjointed from the two necessary offsets, the last four bits of byte 6 describe the [[Object Set]] of the jump destination level. As with a [[Level Pointer]], this information is necessary in order to find the level data we want to load in the first place, so it has to be in the encoded in the current level already.

## Byte 7 - Mario start action
<img width="800" height="240" alt="start action" src="https://github.com/user-attachments/assets/b15ada24-48a3-4c58-ba6b-6e698d53c43d" />

Mario can perform one of eight different actions when entering or starting the level. The first three bits of the byte 7 decide which of these actions, e.g standing, sliding, or coming in from a pipe, is performed.

## Byte 7 - Graphic set
<img width="800" height="240" alt="graphic set index" src="https://github.com/user-attachments/assets/fc3e7fa7-6c62-4b85-8f1f-5e1f23cfd764" />

The last five bits of byte 7 select one of 32 different [[Graphic Sets | Graphic Set]].

While most object sets only have a single graphic set, that they correspond to, it is nonetheless possible to select a different one in the level header. In almost all cases this results in broken looking level objects, since they load [[Tiles]] not meant for them.

## Byte 8 - Time limit
<img width="800" height="240" alt="time index" src="https://github.com/user-attachments/assets/55a1eac3-79b3-41ae-8247-7c682221ced0" />

The first two bits of byte 8 decide the time limit of the level. The possible values are `[300s, 400s, 200s, Unlimited]` in that order.

The next two bits are unused.

## Byte 8 - Music

<img width="800" height="240" alt="music index" src="https://github.com/user-attachments/assets/ed062df7-9ed4-4010-b441-690b997006b9" />

The last four bits of byte 8 and of the level header as a whole is an index into a list of background music, with 16 different themes to choose from.