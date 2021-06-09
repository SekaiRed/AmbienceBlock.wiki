## Features
This tab allows you to edit the conditions.<br />
When turned on, blocks will only play if all specified conditions are met.
## Main Window
You have access to a list of all conditions, you can click to select one and scroll if needed.
### Edit
Takes you to the editing GUI for the selected condition.
### Add
Adds the default condition. (always_true)
### Del
Delete the selected condition.
### Up
Moves the selected condition up in the list.
### Down
Moves the selected condition down in the list.
## Editing GUI
The edit button let's you change the type of condition being edited, the name of the current one is displayed next to this button.<br />
The conditions parameters can be changed underneath.
## Conditions
### `always_true`
Always returns true.
### `player.pos.axis`
Returns true if the player's position is equal/above/below the specified value, the position can be relative to the block or absolute as a world position.
### `player.health`
Returns true if the player's health is equal/above/below the specified value.
### `player.hunger`
Returns true if the player's hunger is equal/above/below the specified value.
### `player.gamemode`
Returns true if the player's gamemode is equal/unequal the specified type.
### `player.gamemode`
Returns true if the player's gamemode is equal/unequal the specified type.
### `world.weather`
Returns true if the world's weather is equal/unequal the specified type.
### `world.daytime`
Returns true if the world's daytime is equal/above/below the specified value.
### `world.redstone`
Returns true if the world's block is powered by redstone or not.
### `ambience.priority`
Returns true if the ambience max priority is equal/above/below the specified value on the chosen channel.
### `ambience.isplaying`
Returns true if an ambience with the sound ResourceLocation is being played or not.
_Note : It actually checks if the id contains the specified string so you could for example only input minecraft to validate any sound in the default domain._