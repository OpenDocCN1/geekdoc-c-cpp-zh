```
# Add the for loop here
# Call the function here
```

# Listing 10-3: A function that creates a pillar

The setPillar() function creates a pillar. It takes four arguments: the x, y, and z-coordinates and the pillar height. To finish the program, add a for loop that calls the setPillar() function. We want to create a row of 20 pillars that are each 5 blocks apart. To do that, use a range() function with three arguments to determine how many pillars will be created and how far apart they will be. By adding the values stored in the for loop's variable to the x or z variable in the setPillar() function call, you can make each pillar an equal distance apart. Figure 10-3 shows some of the pillars.

![](bbox=[0.243, 0.326, 0.906, 0.603])

Figure 10-3: A brilliant row of pillars

# MISSION #58: PYRAMID

Continuing the theme of building awesome stuff with for loops, let's build a pyramid. A pyramid is made up of many levels. The bottom level is the widest, and the top level—the peak—is the narrowest. Each level is a square of blocks. We'll make a pyramid that's two blocks narrower on each level. For example, if the base level is seven blocks wide, the next level would be five blocks wide, then three blocks, and finally the top level would be one block wide.

Listing 10-4 creates a pyramid. Copy it into a new file called pyramid.py and save it in the forLoops folder.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
```