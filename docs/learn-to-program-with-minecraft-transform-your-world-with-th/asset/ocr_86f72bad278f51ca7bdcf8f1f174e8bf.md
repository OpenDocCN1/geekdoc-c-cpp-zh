```
def copyStructure(x1, y1, z1, x2, y2, z2):
    # Sort the highest and lowest x, y, and z values
    x1, x2 = sortPair(x1, x2)
    y1, y2 = sortPair(y1, y2)
    z1, z2 = sortPair(z1, z2)

    width = x2 - x1
    height = y2 - y1
    length = z2 - z1

    structure = []

    print("Please wait...")

    # Copy the structure
    return structure
```

```
def buildStructure(x, y, z, structure):
    xStart = x
    yStart = y

    # Build the structure

    # Get the position of the first corner
    input("Move to the first corner and press enter in this window")
    pos = mc.player.getTilePos()
    x1, y1, z1 = pos.x, pos.y, pos.z

    # Get the position of the second corner
    input("Move to the opposite corner and press enter in this window")
    pos = mc.player.getTilePos()
    x2, y2, z2 = pos.x, pos.y, pos.z

    # Copy the building
    structure = copyStructure(x1, y1, z1, x2, y2, z2)

    # Set the position for the copy
    input("Move to the position you want to create the structure and press ENTER ->")
    pos = mc.player.getTilePos()
    x, y, z = pos.x, pos.y, pos.z
    buildStructure(x, y, z, structure)
```

# Listing 10-10: When the program is finished, it will duplicate buildings.

This program is divided into several parts. First, the sortPair() function sorts a pair of values into a tuple with the lowest value in the first index position and the highest value in the second index position. For example, if given sortPair() the arguments 9 and 3, it would return a tuple with the value of (3, 9) because 3 is less than 9, 1 it use this function to sort pairs of x, y, and z values so the width, length, and depth variables are always positive when calculated.