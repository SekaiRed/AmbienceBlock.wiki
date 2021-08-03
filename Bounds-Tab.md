## Features
This tab allows you to edit the block's bounds.<br />
Bounds define the block's area where it will play the sound while lowering it's volume accordingly to how far from the origin you are.
## Global
Allows you to change wether or not volume should scale with distance.
## Offset
Allows you to regulate the offset of the block's origin point, cannot be too far from the block itself as it will not play when unloaded.<br />
_Note : The actual origin is shifted by (0.5, 0.5, 0.5) to make up for the block position so keep that in mind if you want a sound to be centered between the edges of two blocks._
## Space
Choose whether offset is relative (Rel) to the block or an absolute (Abs) position in the world.
## Type
_Note : All blocks will only play their sound if they're loaded in the player's client even for None Bounds, as a result it will only work up to their render distance._
### Sphere
This bound only checks if the player is in the specified radius from the block's origin.
### Cylinder
This bound checks if the player is in the specified radius from the chosen axis and their position on said axis is lower than `origin+length/2` and higher than `origin-length/2`.
### Capsule
This bound uses the same detection as Cylinder except if the axis position is higher than `origin+length/2` or lower than `origin-length/2`, in which case it's swapped with a Sphere detection located at the tip of the Cylinder.<br />
Of course it's easier to just think of it as Capsule shaped.
### Cubic
This bound checks if the player is within the box defined by (X,Y,Z), this means that from the origin to one edge the distance is actually `axis_value/2`.<br />
_Note : The volume scaling with cubic is particularly inaccurate._
### None
This bound always returns true, as a result this block will play as long as it's still loaded in your world.<br />
_Note : Because of this property, volume scaling will never occur. (It will instead remain fixed at maximum volume.)_