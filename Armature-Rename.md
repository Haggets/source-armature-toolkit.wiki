Changes the location of the side differentiator (L/R) in a bone's name to be placed at end of it temporarily, allowing Blender to detect bones as pairs and make symmetry options work, like _weight painting_ symmetry _(Do **not** use pose symmetry as it'll mess with the bone's roll value and break animations),_ making it faster to create compatible custom models. After you're done weight painting you can restore the original names and all the weight painting will remain on both sides. _Don't_ forget to restore it or the character's limbs will remain static in game.

Only standard armature bones as well as helper bones will be renamed, any other bone type will remain the same to avoid causing unrecoverable changes.

# Examples (Videos, click to see them)
## Without Armature Rename
[![](https://i.imgur.com/96rAylZ.png)](https://i.imgur.com/kBB9Odd.mp4 "")

## With Armature Rename
[![](https://i.imgur.com/7zL7Mam.png)](https://i.imgur.com/PQPxkSJ.mp4 "")

# Notes
This function is not needed with S&Box or Team Fortress 2 armatures as their side differentiators are already at the end of the bone name, so it's disabled for those armatures.