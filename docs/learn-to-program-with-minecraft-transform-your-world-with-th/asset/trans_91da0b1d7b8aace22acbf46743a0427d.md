

- 6. 将两组 x、y 和 z 变量的值更改为任意数字。你可以通过移动到游戏中的任何位置并记下玩家的坐标（就像本章前面所做的那样）来找到该位置的坐标。

- 7. 保存程序。

- 8. 打开一个 Minecraft 世界并运行代码。

The final result should look like this, with new coordinates filled in:

```
# Connect to Minecraft
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
import time

# Set x, y, and z variables to represent coordinates
x = # fill in
y = # fill in
z = # fill in

# Change the player's position
mc.player.setTilePos(x, y, z)

# Wait 10 seconds
time.sleep(10)

# Set x, y, and z variables to represent coordinates
x = # fill in
y = # fill in
z = # fill in

# Change the player's position
mc.player.setTilePos(x, y, z)
```

The player should teleport to the first location, wait 10 seconds, and then teleport to the second location, as shown in Figure 2-11.

> **BONUS OBJECTIVE: MORE TELEPORTATION**
> 
> Copy the tour.py code to move the player as many times as you want. Replace the 10 in the function time.sleep(10) with a different value. You could even use a different number for each sleep() function so your player waits a different amount of time at each location.
> 
> Then edit the code so that between teleports, only one of the x, y, and z variables changes. You don't have to change every variable every time! Try using floats instead of integers, too.

![](img/2b5b059d88b6dd261650731fcdce517a_64_0.png)

![](img/2b5b059d88b6dd261650731fcdce517a_64_1.png)

Figure 2-11: I've set the coordinates in my program to teleport to my house and then to teleport to the desert.

## DEBUGGING

Everyone makes mistakes; often, even the best programmers don't get their code right the first time. Writing a program that works is just one skill that a good programmer needs. Fixing programs when they don't work is another essential skill. This process is called *debugging*, and each problem in a misbehaving program is called a *bug*. In this section, you'll learn tips and tricks to fix all your future programs.

Bugs can completely stop a program from running, or they can make the program behave in an unexpected way. When a program doesn't run, Python will show you an error message, such as the one in Figure 2-12.

![](img/2b5b059d88b6dd261650731fcdce517a_65_0.png)

Figure 2-12: Python gives me an error message because I didn't stick to Python's syntax.

In Figure 2-12 you can see that I've entered some code in the Python shell, and it has returned an error message. A lot of information is displayed in the error message, but based on the last line `<NameError: name 'x' is not defined>` I can tell that something is wrong with my x variable. Specifically, the x variable has not been defined. To fix this, I need to add an extra line of code that defines the x variable, like so:

```
>>> x = 10
```

This line will fix the error message, but it doesn't mean all errors will be fixed.

Bugs that allow the program to run but cause it to behave strangely won't show an error message, but you'll know something is wrong when your program produces an unexpected result. For example, if you forgot to write a line of code in your teleportation programs, such as `setTilePos(x, y, z)`, the program will run without any errors, but the player won't change position. That's not a very useful teleportation program!

> **WARNING** Typos are among the most common causes of bugs. Spelling something in a way the computer doesn't expect can stop your program from running. Be careful, and make sure your spelling and capitalization are correct!

## MISSION #4: FIX THE BUGGY TELEPORTATION

In this mission, you'll debug two programs. The first program, Listing 2-2, is similar to `teleport.py` (page 34), but this version has five mistakes. Open a new file in the IDLE text editor, copy Listing 2-2 into it, and save it as `teleportBug1.py`.

```
from mcpi.minecraft import Minecraft
# mc = Minecraft.create()

x = 10
y = 11
z = 12
```

### Listing 2-2: A broken version of the teleport program

To debug this program, complete the following steps:

- 1. Run `teleportBug1.py`.
- 2. When you get an error message, read the last line for a hint about what's wrong.
- 3. Correct the bug and run the code again.
- 4. Keep correcting the bugs until the program teleports the player to a new location.

> Don't forget to double-check that you're actually calling the setTilePos() function!

Let's try debugging another program. The version of `teleport.py` in Listing 2-3 runs, but for some reason, the player doesn't teleport to the specified position. Copy Listing 2-3 into an IDLE file and save it as `teleportBug2.py`.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

x = 10
y = 110
z = -12

mc.player.setPos(x, z, y)
```

### Listing 2-3: The teleport program with bugs

Unlike with `teleportBug1.py`, you won't get any error messages when you run the program. To fix this program, you'll need to read the code until you find the mistake. The program should teleport the player to position (10, 110, -12). Run the program and check the coordinates that the player has teleported to. This might help you debug the program and identify the problem with it.

When you've squashed all the bugs in these two programs, add a comment to each to explain what the problems were. Jotting down problems you encounter in debugging can help you remember to watch out for similar bugs in the future.

## WHAT YOU LEARNED

Congratulations! You've written your first Python programs to control a Minecraft player through the power of variables and functions. You explored two data types (integers and floats), controlled time, and debugged broken programs. You also learned two useful functions specific to the Minecraft Python API: setPos() and setTilePos().

In Chapter 3, you'll master the art of speed building in Minecraft, using mathematical operations and functions that set blocks!

## 3. BUILDING QUICKLY AND TRAVELING FAR WITH MATH

![](img/2b5b059d88b6dd261650731fcdce517a_69_0.png)

In Chapter 2, you learned how to create a variable and change its value. In this chapter, you'll learn how to use math in Python to generate any block you want and quickly build complex structures in your Minecraft world. You'll even give yourself superpowers to make the player super jump!

### EXPRESSIONS AND STATEMENTS

When you're having a conversation with someone, you want them to understand what you're telling them. You use short phrases, such as "three diamonds" or "behind a tree," to give information to the person you're talking to. However, the phrases don't make sense on their own unless they're combined into sentences, such as "I found three diamonds behind a tree."

Python programming has concepts similar to phrases and sentences, which are called expressions and statements.

You can combine values, variables, and operators to create small pieces of code called expressions, like 2 + 2. Expressions can be combined into statements, which you learned about in Chapter 2. Statements are single lines or short blocks of code that do something in a program, such as zombies = 2 + 2. In this example, 2 + 2 is an expression and is part of the statement zombies = 2 + 2.

For longer programs that use a text editor instead of the Python shell, be sure to write entire statements. For example, the Python shell and a program written in a text editor will treat the expression 2 + 2 entirely differently. When you're using the Python shell in IDLE, Python will output 4 as the result of 2 + 2, as shown here:

```
>>> 2 + 2
4
```

However, when you're using a text editor, Python won't do anything with the expression because it's not part of a complete statement. To turn this expression into a complete statement, you could assign its value to a variable, like this:

```
zombies = 2 + 2
```

Then print that variable to see its value:

```
print(zombies)
```

When you run this code, it will print 4.

Again, when writing programs in the text editor, it's very important that you use full statements, not just expressions.

### OPERATORS

In math, operators are used to alter and combine numbers. For example, the addition operator lets you add two (or more) numbers, and the subtraction operator is used to subtract one number from another.

Python uses all the basic math operators that you already know—addition, subtraction, multiplication, and division—as well as more advanced operators, like exponents. Let's start with addition.

### ADDITION

In Python, addition looks like you would normally write it using the plus sign (+). For example, if you have two flowers and you pick two more, you could describe that with a statement using addition:

```
>>> flowers = 2 + 2
```

