```
block = 24 # sandstone
① height = 10
② levels = range(height)
pos = mc.player.getTilePos()
③ x, y, z = pos.x + height, pos.y, pos.z
④ for level in levels:
⑤     mc.setBlocks(x - level, y, z - level, x + level, y, z + level, block)
y += 1
```

# Listing 10-4: An upside-down pyramid program

Although Listing 10-4 creates a pyramid, it contains a minor bug you need to fix! We store the pyramid’s height in the height variable ①. You can change the value of the height variable to anything you want. The levels variable uses the range() function to create a list that contains one item for each level of the pyramid ②. The height variable is added to the player’s x-coordinate when we set the x, y, and z variables ③. If we didn’t do this, the player would be trapped at the center of the pyramid when it’s built.

The for loop iterates for each level in the levels list ④. The line of code that creates each level of the pyramid uses the level variable to work out the width of each square of blocks that it creates ⑤. The width and length of each pyramid level will always be twice the size of the level variable.

Remember that bug I mentioned earlier? Run the program to see what the problem is. The pyramid is upside down!

To fix this issue and make the pyramid rise side up, you’ll need to use the reversed() function on the levels variable to make a list that gets smaller over time. Or you could be sneaky and call the range() function with a negative value.

Figure 10-4 shows the finished pyramid.

![](bbox=[0.23, 0.6, 0.9, 0.88])

Figure 10-4: A magnificent pyramid