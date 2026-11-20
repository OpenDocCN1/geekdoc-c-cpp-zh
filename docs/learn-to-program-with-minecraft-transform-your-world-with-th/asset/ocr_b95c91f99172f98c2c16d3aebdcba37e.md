![](bbox=[0.24, 0.06, 0.91, 0.34])

Figure 3-8: A spire created from stone blocks

The program will use a single variable to set the spire’s height. Using multiplication and division, you’ll set different spire heights.

In Listing 3-9, I started the program that creates the spire, but I haven’t used the height variable or math operators to set the height of each part.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z

height = 2
blockType = 1

# Spire sides: should be same as height
mc.setBlocks(x + 1, y, z + 1, x + 3, y + sideHeight - 1, z + 3, blockType)

# Spire point: should be two times the height
mc.setBlocks(x + 2, y, z + 2, x + 2, y + pointHeight - 1, z + 2, blockType)

# Spire base: should be half the height
mc.setBlocks(x, y, x + 4, y + baseHeight - 1, z + 4, blockType)
```

Listing 3-9: The spire-building program