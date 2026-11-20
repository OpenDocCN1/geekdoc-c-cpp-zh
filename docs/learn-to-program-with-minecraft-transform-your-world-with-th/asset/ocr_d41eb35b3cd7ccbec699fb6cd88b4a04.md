# THINKING IN TWO DIMENSIONS

You've learned how to write lists, specifically *one-dimensional* lists. They're called one-dimensional lists because each position in the list contains only one item.

For example, look at the following list, called `oneDimensionalRainbowList`. The formatting of this list is a bit different just to emphasize that each position contains a single item; otherwise, it's the same as other lists you've worked with:

```
oneDimensionalRainbowList = [0,
 1,
 2,
 3,
 4,
 5]
```

There are six items in this list: the numbers 0 to 5. Each item in the list has only one value, making this list a one-dimensional list.

Listing 10-5 displays this list in Minecraft as wool blocks. The program file, `rainbowStack1.py`, is available in the book’s resources. Download the code files from `https://www.nostarch.com/pythonwithminecraft/` or type it yourself and play along!

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

oneDimensionalRainbowList = [0, 1, 2, 3, 4, 5]

pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z

for color in oneDimensionalRainbowList:
    mc.setBlock(x, y, z, 35, color)
    y += 1
```

Listing 10-5: Building a rainbow stack of blocks

The program creates a list of block colors 1 and then uses a for loop to create a stack of wool blocks with colors based on the colors in the list 2.

When you run the program, you’ll get a single stack of wool blocks, as you can see in Figure 10-7. Notice that the stack is six blocks high and one block wide. You’ve used the x, y, and z variables throughout this book. Each of these variables can also be referred to as a *dimension*. This program creates a stack of six blocks on the y-dimension. By changing the x variable on the last line of the code instead of the y variable, you can build a stack of blocks on the x-dimension, which you can see in Figure 10-8.