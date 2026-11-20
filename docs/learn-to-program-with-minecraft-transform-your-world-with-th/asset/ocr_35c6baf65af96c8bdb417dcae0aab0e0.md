# # CONVERTING STRINGS TO INTEGERS WITH INT()

Like the str() function, which converts non-string data types into strings, the int() function converts non-integer data types into integers.

The int() function is useful when used with the input() function. The input() function returns the user input as a string, but you’ll often want to use this input in math operations. To do that, you’ll first have to convert the input to an integer type using int().

Here’s how it works. Suppose we have already assigned an integer value to a variable called cansOfTunaPerCat, and we want a program that tells us how much tuna gets eaten, depending on the number of cats the user has. Here’s an example of a program we could write

```
```python
cansOfTunaPerCat = 4
cats = int(input("How many cats do you have? "))
cats = int(cats)
dailyTunaEaten = cats * cansOfTunaPerCat
```
```

You can do the same thing in a single line by putting one function inside the other:

```
```python
cats = int(input("How many cats do you have? "))
dailyTunaEaten = cats * cansOfTunaPerCat
```
```

Now that you know how to convert input into an integer, you can use it to input block types into Minecraft programs.

# # MISSION #14: CREATE A BLOCK WITH INPUT

There are tons of block types in Minecraft. Although you can choose lots of blocks in creative mode, many others cannot be used. However, the Python API for Minecraft gives you access to all of the block types and lets you set them using the setBlocks() function.

You’ve used the setBlocks() function before, but you had to hardcode the block type into your program. This means you couldn’t change it while your program was running. Now you can use the input() function. By writing a program that accepts input, every time you run the program you can choose the type of block you want to create. You could create a wool block the first time you run the program, then create iron ore the second time.

In this mission, you’ll write a program that lets your user decide which kind of block they want to set. Copy Listing 4-3 into a new file and save it as blockInput.py in your strings folder.

```
```python
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
blockType = # Add input() function here
pos = mc.player.getTilePos()
```
```