mine is made of cobblestone, but use any block type you like. Well, you can use anything except for lava, water, or air—those would give you a pretty strange house!

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
pos = mc.player.getPos()
x = pos.x
y = pos.y
z = pos.z
width = 10
height = 5
length = 6
blockType = 4
air = 0
mc.setBlocks(x, y, z, x + width, y + height, z + length, blockType)
```

# Listing 3-8: Code that builds a cuboid of blocks

Notice that I’ve used getPos() ① instead of getTilePos(). The getPos() function is the same as the getTilePos() function, but it returns the coordinates as three floats instead of three integers.

The width, height, and length of this cuboid are 10, 5, and 6 respectively, and I’ve used a block ID of 4 to generate cobblestone ②. You can see the finished building in Figure 3-6.

![](bbox=[0.23, 0.49, 0.89, 0.76])

Figure 3-6: The building that the program creates

However, the house has a slight problem: it’s completely solid! After I ran the program, I punched a hole in the side of the building so you can see that it’s solid in the center. This cuboid is a great start, though, and now you’ll be in charge of hollowing it out so the player can actually go inside.

Your mission is to change the program to create a building with walls, a ceiling, and a floor at the player’s position. To accomplish this, you’ll create