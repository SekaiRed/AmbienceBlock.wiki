This item grants you access to the compendium screen.
It's saved server side and saved to disk in the world folder in the form of `world\ambience\compendium.json` which should make it easy to transfer from one world to another.

All of the compendium entries will play globally and directly at the player's location, it's possible to combine this with conditions to play music in specific locations or even specific conditions.

Compendium entries, when edited, will not have the [Bounds Tab](https://github.com/SekaiRed/AmbienceBlock/wiki/Bounds-Tab), and by default are played globally and with locateable turned off.

They are limited in amount in the config by `maxAmountOfCompendiumEntries`.