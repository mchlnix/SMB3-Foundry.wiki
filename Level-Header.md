<img width="800" height="240" alt="level header" src="https://github.com/user-attachments/assets/f5677789-6cdb-484f-9eee-bc97f2d3bf28" />

The header of a [[Level | Level Structure]] is a nine byte long chunk of data holding most of the meta data and configuration of a level. It is well ordered and has holes, showing the way it likely grew with the game and perhaps once encoded information, that was later removed from the game.

## What are bits and bytes?

A bit is a value of 0 or 1, which encodes one piece of information. For example whether something is present (1), or not (0). Or whether something is true (1), or false (0). This is also sometimes called a flag.

A byte is 8 consecutive bits. It could be a collection of independent flags, or taken together a number between 0 and 255 in [[Decimal]], or 0x00 and 0xFF in [[Hexadecimal]].

Consequently two bytes taken together can form values between 0x0000 and 0xFFFF. This is often used for [[Offsets]] in the ROM.

When referring to the bytes, we will do so using [[0-Indexing]].

## Byte 0, 1, 2 and 3 - Jump destination offsets

<img width="800" height="240" alt="offset-bytes" src="https://github.com/user-attachments/assets/31d42d7a-4eef-4e30-a367-2926f73cba68" />

Every level header encodes a [[Jump Destination]]. This is a level that the player gets transported to, when they enter a pipe, a door or climb up a vine. This can be any level, even the same one the player is currently in.

Byte 0 and 1 of the level header encode an offset to the level header of the jump destination. However, if the two bytes appear in the form of 0xABCD in the level header, the offset is actually 0xCDAB.

Byte 1 and 2 encode an offset for the [[Enemies and Items]] to be used in the jump destination. This enabled, just like with level pointers, that the same level can be used with different sets of enemies and items, depending on where the player jumps into it from. The same applies here, if the offset in the level header is stored as 0xABCD, then the actual offset is 0xCDAB.

## Byte 4, part 1 - Start position Y

<img width="800" height="240" alt="start y index" src="https://github.com/user-attachments/assets/d2be3cdd-2d60-4500-9ca8-7e84114a15a3" />

The first three bits of the byte 4 form an index of 8 possible values. The index goes into a list of predetermined Y coordinates which Mario can start a level from. The values of the vanilla ROM are [0x17, 0x04, 0x00, 0x14, 0x07, 0x0B, 0x0F, 0x18]. Note that the values are not ordered. 

Encoding the Y coordinate simply as a number would've taken up more space in the level header, so presumably they chose these eight to give them some flexibility, while keeping the level header small.

Although the very next bit ended up unused.

## Byte 4, part 2 - Screen count / Level size
<img width="800" height="240" alt="screen count" src="https://github.com/user-attachments/assets/25cb6717-e64c-46b5-ac49-177f6aadbebb" />

The last four bits of the byte 4 form a number, which denotes how many screens the level takes up. In case of a horizontal level, each screen is 16 [[Blocks]] wide, meaning at most a level can be 16 * 16 = 256 blocks wide. Size for vertical levels is a bit more complicated, but follows the same logic. 

Note, while the highest number that four bits can create is 15, a level cannot be zero screens wide, so it starts at one and will add whatever the screen number in the level header turns out to be.
