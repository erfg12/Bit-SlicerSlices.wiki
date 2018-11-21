If you have a health bar that does not have a number represented this would be a common unknown value to find. Sometimes you can get lucky and these health bars are represented as "100 = full HP and 0 = dead". But, this is not always the case. If you're familiar with find unknown values in Cheat Engine, you will need to forget that method and learn this newer method as it works very different. 

There is a bucket icon in Bit-Slicer and it's used to store in-game values. It sometimes can look empty and sometimes full. This difference in the icon does not matter (maybe it used to?). When you click on the bucket icon and store your in-game values, the text "$StoredValue" will appear in the text box. __Do not delete this!__ This represents your stored in-game values.

**Here is the proper method for searching for an unknown value:**

1. **Click the bucket to store your temporary in-game values.**
2. **Change the in-game value you're trying to find. (getting hit, using ammo, healing, casting a spell, etc.)**
3. **Change the dropdown box to "_is less than_" or "_is greater than_" depending on how the value might have changed.**
4. **Click on the text box with your "$StoredValue" text and hit the Enter key.**

**Repeat steps 1-4 to narrow your results.** 

Once your results reach less than ~15 I would start looking at the values and see if they might be close to what should represent your unknown value. Try adjusting the values slightly and seeing if anything changes in game. _Ex: Raise the value slightly and see if your HP bar gets more full._