# USING MATH OPERATORS IN ARGUMENTS

When you use a function, such as setBlock() or setTilePos(), you give the function arguments, which specify the values you want the function to use when it runs.

So far, you've been introduced to the addition and subtraction operators. You can use these operators inside a function's parentheses to set the values of arguments. Let's revisit the stacking blocks in Mission #5 (page 49). We can use the addition operator inside the parentheses of the setBlock() function, as shown in Listing 3-6, and it will add two values together within the parentheses without the need for an extra statement.

```
blockStack1.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

x = 6
y = 5
z = 28
blockType = 103
mc.setBlock(x, y, z, blockType)
mc.setBlock(x, y + 1, z, blockType)
```

Listing 3-6: The block stacking program with an operator in the arguments

Listing 3-6 is the almost same as the stacking blocks program. However, it uses the addition operator in the setBlock() function's parentheses instead of in a separate statement. The last line uses y + 1 as an argument in the function ①. Although the value of this argument is 6 (5 + 1), the value of the y is still 5. The argument lets you add to the y variable without actually changing its value, which is useful if you want to use y again somewhere else in your code.

You can also add two variables together and use them as a single argument. Listing 3-7 is the same as Listing 3-6, but an extra variable named up determines the distance the new block will be placed on the y-axis.

```
blockStack2.py
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

x = 6
y = 5
z = 28
blockType = 103
up = 1
mc.setBlock(x, y, z, blockType)
mc.setBlock(x, y + up, z, blockType)
```

Listing 3-7: Another version of the stacking program that uses an addition operator in the arguments

On the last line, the y and up variables are added together ①. As in Listing 3-6, this makes the setBlock() function's second argument 6. Variables are useful because if you want to place the new block two blocks higher on