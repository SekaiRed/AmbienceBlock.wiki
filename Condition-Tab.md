## Features
This tab allows you to edit the conditions.<br />
When turned on, blocks will only play if all specified conditions are met.
They are limited in amount in the config by `maxAmountOfConditions`.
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
## Input Fields
Most text based parameters in conditions use a shared system when checking if a string matches.
### Absolute Selection (#)
Putting the character `#` in front of a word ensures that it checks if the string matches the entirety of the compared string, without this symbol it just checks if it is contained within it.
<br />_Ex : `#minecraft:prismarine` will only return true for Prismarine Blocks but `minecraft:prismarine` will return true for Prismarine bricks too. (minecraft:prismarine_bricks)_
### Inversion (-)
Putting the character `-` in front of a word will invert the output, so if it's contained within the checked field it will return false.
<br />It can work with Absolute Selection by typing `#-<word>` in this order.
### Or (!)
Splitting entries with the character `!` means they will be checked separately and if at least one of them returns true the whole condition succeeds.
### And (/)
Splitting entries with the character `/` means they will be checked separately and if all of them return true the whole condition succeeds.
<br />_Or takes priority over And, so all Or are separated and then each And are checked to see if any of the Or worked._
## Conditions
### `always_true`
Always returns true.
### `and`
Both specified conditions need to return true.
### `or`
At least one of the conditions should return true.
### `player.pos.axis`
Returns true if the player's position is equal/above/below the specified value, the position can be relative to the block or absolute as a world position.
### `player.pos.within.region`
Returns true if the player's position is within the specified region which start at (XS, YS, ZS) and ends at (XF, YF, ZF).
### `player.pos.within.radius`
Returns true if the player's position is equal/above/below the specified radius from the specified point.
### `player.motion.axis`
Returns true if the player's motion is equal/above/below the specified value.
### `player.block`
Check if the block at the specified coordinates matches with the name field.
### `player.block.density`
Counts the number of blocks matching the name field and then can be compared to a specified value.
### `player.health`
Returns true if the player's health is equal/above/below the specified value.
### `player.hunger`
Returns true if the player's hunger is equal/above/below the specified value.
### `player.gamemode`
Returns true if the player's gamemode is equal/unequal the specified type.
### `player.biome`
Returns true if the player is within the specified biome.
### `player.structure`
Returns true if the player is within the specified structure with range enlarging the intersection bounding box.
`Full?` allows you to either detect when you're within the bounding box of the entire structure or just within the pieces that make it up.
_Ex : To avoid detecting mineshafts from random caverns, having the cond set to not full will let you only detect when you're within one of it's hallways and not just the general bounds it spawned in._
_Villages on the other hand won't detect you inside of it until you're in one of the houses so using full is preferable, experiment and see what works best in your situation._
### `player.dimension`
Returns true if the player is within the specified dimension.
### `player.in_battle`
Returns true if the player has been targeted by the relevant entity in the span of the specified time.
Can be turned off by configs (`shouldTrackBattles`) for performance and networking reasons, the time cannot exceed `targetCountdownAmount` as the entity stops being tracked past that time.
It's discouraged to set the time too low as Minecraft will make mobs change target fairly erratically.
### `player.entity_in_range`
Returns true if at least one entity with a matching registry name is found within the specified range.
The maximal range is limited in the configs by `maxEntitySearchRange`.
Maximal radius cannot exceed `maxEntitySearchRange`.
### `player.underwater`
Returns true if the player is considered underwater.
### `player.luminosity`
Returns true if the light level of the block at the player's feet is equal/above/below the specified value.
_Range : 0 to 15_
### `world.weather`
Returns true if the world's weather is equal/unequal the specified type.
### `world.daytime`
Returns true if the world's daytime is equal/above/below the specified value.
### `world.isday`
Returns true during a Minecraft day.
### `world.redstone`
Returns true if the world's block is powered by redstone or not.
Returns false by default if used in a Compendium Entry.
### `ambience.priority`
Returns true if the ambience max priority is equal/above/below the specified value on the chosen channel.
### `ambience.isplaying`
Returns true if an ambience with the sound ResourceLocation is being played or not.
### `ambience.amount`
Compare the amount of matching playing ambience sources to a specified value.
The source of the condition will not count itself.
### `sound.isplaying`
Check if there's at least one sound with the same name playing.