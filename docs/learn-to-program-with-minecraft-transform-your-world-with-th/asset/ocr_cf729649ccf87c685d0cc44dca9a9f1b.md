```
for depth in range(length):
    block = mc.getBlock(x1 + column, y1 + TOW, z1 + depth)
    structure[row][column].append(block)

return structure
```

```
# Get the position of the first corner
input("Move to the first position and press ENTER in this window")
pos1 = mc.player.getTilePos()

x1 = pos1.x
y1 = pos1.y
z1 = pos1.z

# Get the position of the second corner
input("Move to the opposite corner and press ENTER in this window")
pos2 = mc.player.getTilePos()

x2 = pos2.x
y2 = pos2.y
z2 = pos2.z

structure = copyStructure(x1, y1, z1, x2, y2, z2)

# Store the structure in a file
```

# Listing 11-3: Incomplete code to store a building in a file

The copyStructure() function copies an area in the game into a set of three-dimensional lists ①. It takes two sets of coordinates as arguments. I’ve made a slight change in the copyStructure() function compared to duplicateArea.py. I’ve used the getBlockWithData() function instead of the getBlock() function ②. Rather than getting just the block ID for a block at certain coordinates, the getBlockWithData() function also gets the block’s state. This is useful for blocks like stairs, where the direction of the stairs is stored in the block state. When the structure is copied, stairs and other blocks that face a certain way will be built in the correct direction.

I’ve included some neat code so you can use the player’s position to set the coordinates of a building you want to copy. When you run the program, it asks you to move to the first corner of the structure and then press ENTER in the Python shell ③. The program uses the player’s position to get the first set of coordinates for the building. Next, it asks you to move to the opposite corner of the structure and do the same ④. As a result, you can just stand where you want to start copying your building instead of writing coordinates or hard-coding them into your program.

The values of these coordinate variables are passed to the function copyStructure() at ⑤. The returned value is stored in a variable called structure.

To collect the code, you need to open a new file with pickle. Call the new file “pickleFile”. Then write the code to store the building in the file. Do this by using the pickle module to write the value of the structure variable to a file ⑥.