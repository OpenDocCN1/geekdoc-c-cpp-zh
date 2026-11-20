
![](img/2b5b059d88b6dd261650731fcdce517a_236_0.png)

### Figure 10-10: Changing one of the values in a nested list to get a different result

## MISSION #61: PIXEL ART

Pixels are single-colored squares that make up images on your computer. By combining lots of pixels in a grid, your computer can display text, images, videos, and everything else shown on your monitor. All photos and drawings on your computer are displayed using pixels.

Pixel art is quite popular in Minecraft. Using different colored blocks in the Minecraft, players build pictures in Minecraft. Pictures of characters from 2D video games are some of the most popular. You can create pixel art by hand, or of course, you can use a Python program to generate the pixel art.

In this program, you'll use a 2D list and nested loops to create pixel art in Minecraft. Listing 10-6 contains the beginning of the program. Copy it into a new file called pixelArt.py and save it in the forLoops folder.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

pos = mc.player.getTilePos()
x, y, z = pos.x, pos.y, pos.z

blocks = [[35, 35, 35, 35, 35, 35, 35],
          [35, 35, 35, 35, 35, 35, 35],
          [35, 35, 35, 35, 35, 35, 35],
          [35, 35, 35, 35, 35, 35, 35]]
for row in reversed(blocks):
    for block in row:
        mc.setBlock(x, y, z, block)
        x += 1
    y += 1
    x = pos.x
```

### Listing 10-6: A two-dimensional list that draws a smiley face

The program creates a two-dimensional list called blocks that contains block IDs ① and then uses two loops to set the blocks in the Minecraft world ②. To make sure the first row of the list is at the top when it is placed in Minecraft and the bottom row of the list is placed at the bottom, the reversed() function is included with the first for loop ③. If it wasn’t, the image would be upside down compared to the order of the blocks list. At the moment, the blocks are all white wool blocks and don’t display a picture. To finish the program, you need to rewrite the two-dimensional blocks list so it draws a smiley face, as shown in Figure 10-11.

![](img/2b5b059d88b6dd261650731fcdce517a_237_0.png)

### Figure 10-11: A smiley face drawn with blocks

Change the values inside the lists so the output matches Figure 10-11. You’ll need to change some of the values in the lists from wool blocks (block ID 35) to lapis lazuli blocks (block ID 22). For example, change the first line to this:

```
blocks = [[35, 35, 22, 22, 22, 35],
```

You’ll also need to add more rows to the blocks list so the height of the image matches the one in the picture.

### BONUS OBJECTIVE: DRAW IT YOURSELF

Try changing the values in the two-dimensional list in `pixelArt.py` to display a different picture. You can change the lengths of the lists as well. Sketch your designs on graph paper first. Then convert them into two-dimensional lists so you can create them in Minecraft!

## GENERATING 2D LISTS WITH LOOPS

Programs that use random numbers are fun because they behave differently every time you run them. In the past, I’ve created lots of programs that use random numbers in two-dimensional lists to create pictures. Each random number might display a color, or in the case of Minecraft, a different block.

Here’s the beginning of a program that generates random numbers and stores them in a two-dimensional set of lists:

```python
import random
randomNumbers = []
for outer in range(10):
    randomNumbers.append([])
    for inner in range(10):
        number = random.randint(1, 4)
        randomNumbers[outer].append(number)
print(randomNumbers)
```

The program starts with an empty list called `randomNumbers` 1. Every time the outer loop repeats, it adds a new empty list into the `randomNumbers` list 2. In the inner loop, the program then generates a random number between 1 and 5 and stores it in the inner list 3. The inner loop repeats 10 times to generate 10 items in each inner list.

After we add line breaks for readability, the output of the program looks like this (notice the 10 items in the 10 inner lists):

```
[[3, 1, 4, 1, 4, 1, 2, 3, 2, 2],
 [1, 3, 4, 2, 4, 3, 4, 1, 3, 2],
 [4, 2, 4, 1, 4, 3, 2, 3, 4, 4],
 [1, 4, 3, 4, 3, 4, 3, 3, 4, 4],
 [3, 1, 4, 2, 3, 3, 3, 1, 4, 2],
 [4, 1, 4, 2, 3, 2, 4, 3, 3, 1],
 [2, 4, 2, 1, 2, 4, 4, 2, 4, 3],
 [3, 1, 3, 4, 1, 4, 2, 2, 4, 2],
 [4, 3, 1, 2, 4, 2, 2, 3, 4, 1],
 [3, 1, 3, 3, 2, 3, 1, 4, 1, 2]]
```

By incorporating random numbers into your 2D Minecraft creations, you can create some very cool effects that would be difficult to make by hand!

## MISSION #62: A WEATHER-WORN WALL

When I build walls in Minecraft, I don’t use a single block type. By swapping some cobblestone blocks for mossy cobblestone blocks, I can turn a plain wall into a wall that looks damaged, weather-beaten, organic, and cool. As fun as it is to build a wall by hand, I can never get the blocks I’ve added randomly to look random enough. You’ve probably guessed that the solution to making broken walls look more random is to use a Python program.

To generate a weather-worn wall with Python, you need to break down the program into two main steps:

- 1. Create a two-dimensional list and store block values in the list.
- 2. Output the two-dimensional list into the Minecraft world.

To get you started, Listing 10-7 includes the code to copy a random block value, set up the list, and get the player’s position. Copy the listing into a new file called `brokenWall.py` and save it in the `forLoops` folder.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import random

def brokenBlock():
    brokenBlocks = [48, 67, 4, 4, 4, 4]
    block = random.choice(brokenBlocks)
    return block

pos = mc.player.getTilePos()
x, y, z = pos.x, pos.y, pos.z

brokenWall = []
height, width = 5, 10

# Create the list of broken blocks

# Set the blocks
```

### Listing 10-7: The start of the program to create a broken wall

The `brokenBlock()` function returns a random block value that’s used to build the wall. The width and height variables set the width and the height of the wall.

To finish the program, you need to generate a two-dimensional list of block values, then use those values to build the design in Minecraft.

Start with the blank list `brokenWall`. Using a `for` loop nested inside another `for` loop, generate random block values with the `brokenBlock()` function. Store the block values in lists, and store those lists in the `brokenWall` list. Then use another set of nested loops to place the blocks in Minecraft.

When your program is complete, move to where you want to build your weather-worn wall in your Minecraft world and run the code. You can use the program to decorate a castle or create spooky-looking ruins in the forest. Experiment with different locations to see what you like best! Figure 10-12 shows what a wall will look like when you run the program.

![](img/2b5b059d88b6dd261650731fcdce517a_240_0.png)

### Figure 10-12: A wall with randomly generated broken blocks. It looks like it might be haunted!

### BONUS OBJECTIVE: CREATE A COLORFUL WALL

In the brokenWall.py program, change the block values in the brokenBlock() function's brokenBlocks list to create all kinds of walls. Try changing the block values to different colors of wool and see what happens!

## THINKING IN THREE DIMENSIONS

Of course, Minecraft is a game that uses three dimensions. And you've used three dimensions throughout this book. Each of the x, y, and z variables you used in most programs represents a dimension.

You've seen how to put one group of lists inside another to get a two-dimensional list and create cool pixel art and weathered walls. Putting a third group of lists inside a two-dimensional list creates a three-dimensional list, which lets you take your building skills to a whole new dimension!

Three-dimensional lists are extremely useful in Minecraft because you can use them to duplicate 3D structures, such as buildings, sculptures, and lots of other things.

The three-dimensional list in Listing 10-8 has four lists nested inside it. The kicker is that inside each index of those nested lists is another list! Basically, each item in this list is a 2D list. I've added blank comments to make the list easier to read.
