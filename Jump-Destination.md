The jump destination of a [[Level | Level structure]] describes another level the player will be transported to, if they enter a pipe, a door, climb up a vine, etc in the current level.

The data necessary to load that level is defined in the [[Level Header]] of the level the player exits.

It is also possible to jump to the same level, while entering it at a different point. This is done by specifying that information using a [[Jump Object]].

The player is not transported to the jump destination if they end the level via the [[Ending Object]], collecting the [[Orb]], or collecting a [[Treasure Chest]], if it was set to end the level.

Jumps are also not followed if the pipe ends level flag is set in the level header.

While multiple jump objects in a level can lead to different starting positions in the jump destination, there can only be one jump destination set per level.