+   6. Change the values of both sets of x, y, and z variables to any numbers you want. You can find the coordinates for any position in your game by moving there and writing down the player’s coordinates like you did earlier in this chapter.

+   7. Save the program.

+   8. Open a Minecraft world and run the code.

The final result should look like this, with new coordinates filled in:

```
# Connect to Minecraft
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
import time

# Set x, y, and z variables to represent coordinates
x = # fill in
y = # fill in
z = # fill in

# Change the player's position
mc.player.setTilePos(x, y, z)

# Wait 10 seconds
time.sleep(10)

# Set x, y, and z variables to represent coordinates
x = # fill in
y = # fill in
z = # fill in

# Change the player's position
mc.player.setTilePos(x, y, z)
```

The player should teleport to the first location, wait 10 seconds, and then teleport to the second location, as shown in Figure 2-11.

> **BONUS OBJECTIVE: MORE TELEPORTATION**
> 
> Copy the tour.py code to move the player as many times as you want. Replace the 10 in the function time.sleep(10) with a different value. You could even use a different number for each sleep() function so your player waits a different amount of time at each location.
> 
> Then edit the code so that between teleports, only one of the x, y, and z variables changes. You don’t have to change every variable every time! Try using floats instead of integers, too.