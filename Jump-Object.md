A jump object is a special 3-byte [[Level Object]] that defines jump parameters for a screen of the [[Level | Level Structure]]. Every level object that can jump, e.g. pipes, doors, red note blocks, will jump the the Jump Destination defined by the [[Level Header]], but in the way the jump object of that screen defines.

## Jump parameters

Since domain 7 is reserved exclusively for Jump objects, they can use the rest of their 21 bits to define exactly how the jump to the level in the level header should look like (although the bit after the 3 domain bits is unused).

<img width="343" height="323" alt="image" src="https://github.com/user-attachments/assets/725853bf-441f-40c4-a6a8-5a9de59161ed" />

The last 4 bits of the first byte comprise the screen index. Jumps are only valid for one screen of the level, so the screen number needs to be specified.

The next 4 bits describe the Y position (in a horizontal level) that Mario will appear at. These are predefined positions to save space.

The last 4 bits in the second byte define what action Mario is supposed to do, when entering the jump destination. These are also predefined, although many don't have any specific action associated with their value.

The third byte is a value from 0 to 255, which is the X coordinate that Mario will appear at (in a horizontal level). This can be freely chosen, since the maximum a level can be is 255 blocks.

## Jumpable object position on screen

It can sometimes be tricky to know on what screen an object, that can trigger a jump, is. The screen shots below show it for doors and pipes in a horizontal and vertical level.

<img width="1536" height="864" alt="smb3 nes - jump_horizontal_ref" src="https://github.com/user-attachments/assets/c273551a-88e8-4940-a993-7b46b229e6f8" />

<img width="512" height="1536" alt="smb3 nes - jump_vertical_ref" src="https://github.com/user-attachments/assets/4946387f-c747-4775-a334-13aafa0e95d4" />
