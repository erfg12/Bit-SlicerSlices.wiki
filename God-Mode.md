There are several methods to making a God Mode cheat. This list is from easiest (doesn't work in all situations) to most difficult (works in every situation).

## Freeze Health (infinite write loop)

After finding the static address to health value, you can freeze the value by "right click > freeze value". If you were to write this in C, C++, Java, Objective-C or Swift, it would be a loop to write same value to the address an infinite amount of times. However, because of the nature of this method if you were to take damage equivalent to your max HP, your character would still die. Or, if you take damage too quickly before the next looped write happens. This method is not ideal.

## Disabling Damage Write

After finding the address to the health value, "right click > Find what writes". You'll see an instruction that will trigger each time an enemy hits you. _NOTE: If you see an instruction that is writing non-stop, this is not the instruction you want._ If you "nop" the instruction "right click > nop this" you will no longer take damage. **HOWEVER**, 90% of the time games will share this function with other enemies. Try doing damage to another enemy after noping the instruction. If enemies take damage, you're all set! If not, don't use this method.

## Disabling Health Check

This is one of the more reliable methods. In games, when an enemy is going to attack you or deal damage to you, they will typically do a check on your health prior to executing some AI code. For example, if your health is stored as an integer, and death is trigger at 0, they wouldn't want your health going below 0 so they stop the AI to attack and remove the instruction to mov damage to health.

So after finding the address to the health value, "right click > Find what writes and reads". _NOTE: you're looking for an access instruction_ You'll see some "mov" instructions in the list. You will need to browse the Debug memory region and look at these instructions. You might see some instructions nearby like "jnz, jz, etc". These instructions mean to jump to another section if some value is 0 or not 0. You can try reversing the instruction (jnz to jz, or jz to jnz). This might disable a health check and trigger the enemies AI to stop, or stop moving damage to your health.

* jnz = jump to another section if not zero
* jz = jump to another section if zero

It's possible that one of the instructions that are accessing your health could be a health check to see if you're below 0. If you reverse this you can stop the death function from triggering. Or, if you nop out the mov damage to health you might prevent damage variables being sent to your current health variable, thus creating a god mode cheat as well.