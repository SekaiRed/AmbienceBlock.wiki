## Features
This tab allows you to edit the block's bounds.<br />
Bounds define the block's area where it will play the sound while lowering it's volume accordingly to how far from the origin you are.
## Global
Allows you to change wether or not volume should scale with distance.
## Offset
Allows you to regulate the offset of the block's origin point, cannot be too far from the block itself as it will not play when unloaded.<br />
_Note : The block's origin is centered inside of it and not at it's BlockPos._
## Type
### Sphere
This bound only checks if the player is in the specified radius from the block's origin.
### Cylinder
This bound checks if the player is in the specified radius from the chosen axis and is position on said axis is lower than `origin+length/2` and higher than `origin-length/2`.