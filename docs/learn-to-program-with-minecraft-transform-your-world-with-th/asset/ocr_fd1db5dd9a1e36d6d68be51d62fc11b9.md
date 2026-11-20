```
twoDimensionalRainbowList = [[0, 0, 0],
 [1, 1, 1],
 [2, 2, 2],
 [3, 3, 3],
 [4, 4, 4],
 [5, 5, 5]]
```

Look closely and you'll see an opening square bracket on the first line followed by a full list of zeroes and then a comma 1. That is a list inside a list! We can call the main list the outer list and say that it contains nested lists.

In index position 1 is a list that contains three 2s. 2 In index position 2 is another list, this one containing three 3s. This repeats on every line. On the last line is a list of three 5s, followed by a square bracket, which closes the outer list 3. This code shows a list with six items in it, each of which is also a list. This is a two-dimensional list!

You'll better understand two-dimensional lists when you use them in Minecraft. Let's look at an example. By modifying rainbowStack1.py, we can make it work with the two-dimensional list. This new program is named rainbowRows.py:

rainbowRows.py

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

twoDimensionalRainbowList = [[0, 0, 0],
 [1, 1, 1],
 [2, 2, 2],
 [3, 3, 3],
 [4, 4, 4],
 [5, 5, 5]]

pos = mc.player.getTilePos()
x = pos.x
y = pos.y
z = pos.z

startingX = x

for row in twoDimensionalRainbowList:
    for color in row:
        mc.setBlock(x, y, z, 35, color)
        x += 1
    y += 1
    x = startingX
```

Before I explain the code, look at Figure 10-9 to see the output of rainbowRows.py, which is a set of blocks six blocks high on the y-dimension and three blocks wide on the x-dimension.