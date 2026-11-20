But if these values are the same, the comparison returns False:

```
>>> width = 3
>>> length = 3
>>> width != length
False
```

The not equal to comparator also works with strings, integers, floats, and Booleans, just like the equal to comparator.

# MISSION #19: AM I STANDING IN SOMETHING OTHER THAN AIR?

Let's say you want to check whether you're standing in something other than air, such as water, lava, dirt, gravel, or any other type of block. In Mission #18, you checked out the block at your current position was air, and you worked out how to check whether you were standing in water. You could copy and paste the program many times, changing it slightly each time to check for lava, dirt, gravel, and so on, one by one. But that would be very boring. Instead, use the not equal to comparator to check whether you're underground, trapped in sand, at the bottom of the ocean, or even drowning in lava!

Open the program from Mission #18 (swimming.py) and save it as notAir.py in the book3s folder. Delete the last line of the program and replace it with Listing 5-3.

```
notAir = blockType == 0
mc.postToChat('The player is not standing in air: ' + str(notAir))
```

Listing 5-3: Changes to the swimming program

The last line of this code will print whether you're not standing in air. The result of the comparison is stored in the notAir variable. When the comparison evaluates to True, the value of the notAir variable will be True, and when the comparison evaluates to False, the value of the notAir variable will be False.

But the comparison on the first line isn't quite right. It currently checks whether the blockType is equal to air using the equal to comparator (==). Instead it should check whether the blockType variable is not equal to air using the not equal to comparator (!=). Change the first line to use the not equal to comparator instead of the equal to comparator. This will check whether the block at the player's current position is not equal to air.

When you run the program, make sure it works when you're standing in air and when you're underwater, in lava, in gravel, in sand, or teleported into the ground. The message posted to the chat when the condition is true is shown in Figure 5-3.