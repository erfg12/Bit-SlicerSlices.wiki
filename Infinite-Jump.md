Infinite jumping cheat in games can be easy to make because of how the jumping mechanics in a game are programmed.

Typically when a character is allowed to jump, it is only when your character is standing on the ground. In a game, the "StandingOnGround" flag is set by a boolean.

* 1 = character is on the ground, and can jump (StandingOnGround = true)
* 0 = character is in the air, and cannot jump (StandingOnGround = false)

So this means, search for an 8-byte value of 1 when your character is on the ground, and search for 0 when your character is in the air (falling, jumping, etc).

Once you locate the "StandingOnGround" boolean, "right click > Find what writes". Once you see the instructions that write to the boolean, look nearby the instruction for a "cmp" to 0x0 or 0x1 and try removing it. This usually can lead to an infinite jump because the check for the "StandingOnGround" boolean has been removed.