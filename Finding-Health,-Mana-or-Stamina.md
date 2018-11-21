Health, mana and stamina can sometimes be represented in an integer value somewhere on the hud, on a character information menu or in a debug console somewhere. These values can be search for as "32-bit integer" values.

## RPG Games
If these values are ONLY represented in bar form and no where as a numerical value and you're playing an RPG game with a level structure, you can expect these values to change per level and be [unknown values](https://github.com/erfg12/Bit-SlicerSlices/wiki/Finding-Unknown-Values). 

## Fighting Games
If you're playing a fighting game, these bars can sometimes be represented as "100 = full hp and 0 = dead" usually as a "Float" or "Double" value.

## First Person Shooter Games
Sometimes games do not represent health, mana or stamina as numerical values or in bar form. Games like the Call of Duty series only show your screen becoming bloody or dirty when you're injured. These values could be represented by "100 = full hp and 0 = dead" but not always. This is another situation where you will need to search for an [unknown value](https://github.com/erfg12/Bit-SlicerSlices/wiki/Finding-Unknown-Values). 

But, sometimes games will have another numerical value stat feature like ammo for example that can help us. If you find your [ammo value](https://github.com/erfg12/Bit-SlicerSlices/wiki/Infinite-Ammo) and "Show in memory viewer", then get injured in the game, you might see some nearby bytes changing when you get hit. This is because sometimes some games store all the character's stats in 1 structure. If this is true, we can now select our changing bytes that are possibly our health value and add the address to our slice and label it as such. This can be repeated for finding other unknown values like mana, stamina, character's x y and z positions, run speed, etc.