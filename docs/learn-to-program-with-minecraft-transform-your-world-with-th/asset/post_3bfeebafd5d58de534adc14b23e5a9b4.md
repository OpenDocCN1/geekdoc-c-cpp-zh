
## GLOBAL AND LOCAL VARIABLES

When you're defining functions, you have a new challenge to deal with, namely the scope of a variable. The scope of a variable describes how your program can access its data. The best way to learn about scope is to see it in action, so let's look at some code. Let's say you're using the following code, which increases the number of eggs you have for a party:

```
eggs = 12

def increaseEggs():
    eggs += 1
    print(eggs)

increaseEggs()
```

Two variables are named eggs, one outside the function ① and another inside the function ②. Nothing looks terribly wrong, but Python will throw an error. Here's part of the error message:

```
UnboundLocalError: local variable 'eggs' referenced before assignment
```

The problem is that the eggs variable is defined outside the function, but when you try to add to it inside the function, Python can't see the variable. To Python, the variable inside the function is totally different from the one outside the function, even though they have the same name. Python does this on purpose to stop variables inside different functions from accidentally sharing the same names and causing unexpected bugs.

In Python code, you have two ways to approach the variables in a file: you can either make a variable global, which means it affects an entire program or file, or make a variable local, which means it can be seen only by the code in a particular function or loop. In other words, you can use the same variable inside and outside a function, or you can make two different variables that affect different parts of the code.

A global variable will be treated as the same variable inside and outside the function. Any changes to the variable inside the function will affect the variable that was defined outside the function and vice versa. To make a global variable, use the global keyword ③:

```
eggs = 12

def increaseEggs():
    global eggs
    eggs += 1
    print(eggs)

increaseEggs()
```

In this example, the value of eggs will be 13 when it is printed.

You can treat the variable as a local variable instead to produce a different effect. In this case, the variables inside and outside the function will be treated as different variables. Changes to the variable inside the function will not affect the variable outside the function and vice versa. So you could change the code to make the variable a local variable ①, like this:

```
eggs = 12

def increaseEggs():
    ① eggs = 0
    ② eggs += 1
    ③ print(eggs)

increaseEggs()
④ print(eggs)
```

When the value of eggs in the function is printed ②, it will be 1 because the value of the eggs variable outside the function does not affect the local variable inside the function. The value of eggs inside the increaseEggs() function is 1, and the global eggs variable still has the value of 12 ④.

## MISSION #46: A MOVING BLOCK

A while ago, I thought it would be cool to make a block move around the Minecraft world by itself. Every second it would move forward. If it hit a wall, a tree, or something tall, it would turn and make its way in a different direction. If it fell in a hole, however, it would get stuck and wouldn't be able to escape.

Listing 8-5 is the start of a program to make a magical block that moves on its own.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

import time

def calculateMove():
    """ Changes the x and z variables for a block. If the block
    in front of the block is less than 2 blocks higher, it will move
    forward, otherwise it will try to move left, then backward,
    then finally right. """
    # Create global variables here

    currentHeight = mc.getHeight(x, z) - 1
    forwardHeight = mc.getHeight(x + 1, z)
    rightHeight = mc.getHeight(x, z + 1)
    backwardHeight = mc.getHeight(x, z - 1)
    leftHeight = mc.getHeight(x, z - 1)

    if forwardHeight - currentHeight < 3:
        x += 1
    elif rightHeight - currentHeight < 3:
        z += 1
    elif leftHeight - currentHeight < 3:
        z -= 1
    elif backwardHeight - currentHeight < 3:
        x -= 1
    y = mc.getHeight(x, z)
```

```
pos = mc.player.getTilePos()
x = pos.x
z = pos.z
y = mc.getHeight(x, z)
```

```
while True:
    # Calculate block movement
    calculateMove()
    # Place block
    mc.setBlock(x, y, z, 103)
    # Wait
    time.sleep(1)
    # Remove the block
    mc.setBlock(x, y, z, 0)
```

Listing 8-5. Unfortunately, this code won't work until global variables are added.

But this code won't run yet because the variables in the calculateMove() function aren't global.

Your mission is to finish the code in Listing 8-5. Copy it into IDLE and save it as movingBlock.py in the functions folder. Add code to the start of the function to make the x, y, and z variables global. The global definitions should be placed at 1.

After you've declared some global variables, run the program. Your block should move around. Figure 8-6 shows the block move up to a wall and then start to move around it.

## BONUS OBJECTIVE: A MORE INTELLIGENT MELON BLOCK

When you run the movingBlock.py program, you might notice that the block moves forward along the x axis the most, sometimes causing it to get stuck in a loop between two blocks. The reason is that the code doesn't take into account the directions that the block has already moved in and will always try to move along the x axis first. Can you work out how to store the last direction that the block moved in and change the if statement to move in that direction first?

![](img/2b5b059d88b6dd261650731fcdce517a_187_0.png)

*Figure 8-6: It was fun watching the melon move forward and then try to move around the wall.*

## WHAT YOU LEARNED

Hooray! In this chapter, you learned how to create and call functions. With return statements you can make functions return values, and you can write loops and if statements inside functions. In Chapter 9, you'll learn about lists, which allow you to store several pieces of data in a single variable.

## HITTING THINGS WITH LISTS AND DICTIONARIES

![](img/2b5b059d88b6dd261650731fcdce517a_189_0.png)

We use lists, such as shopping lists or lists of instructions, to remember a group of items or to work through steps in a certain order. Lists in Python are very similar: they're used to store a collection of data within a sequence.

A list can store several types of data, including strings, numbers, Booleans, and even other lists.

Normally, variables can hold only one value. Lists are useful because they allow you to store several values in a single variable, such as the numbers from 1 to 100 or your friends' first names. In other programming languages, lists are sometimes called arrays.

You can use lists of block IDs, coordinates, or a variety of other things to gain lots of power over your Minecraft world. Because lists can store several kinds of values in a single variable, they give you flexibility that a regular variable can't offer.

In this chapter, you'll learn how to use lists with the Minecraft Python API to create a mini-game for recording height, make a progress bar, and write a program that randomly slides the player around the game.

## USING LISTS

Making a list with Python is straightforward. To define a list, use square brackets around any number of values—or no values at all, which is called an *empty* list. Each item in a list needs to be separated by a comma.

For example, a list of ingredients for noodle soup might look like this:

```
>>> noodleSoup = ["water", "soy sauce", "spring onions", "noodles", "beef"]
```

The `noodleSoup` list contains several items and all of them are strings. You can create an empty list like this:

```
>>> emptyList = []
```

Use an empty list when you want to add values later in your program. You can store any data type in your list and even mix different data types. For example, you could have a list that contains integers and strings:

```
>>> wackyList = ["cardigan", 33, "goofballs"]
```

Sometimes your lists will be very long, making them difficult for humans to read. But you can format long lists across several lines in Python so programmers can read them easily. Using several lines for items has no effect on how the Python code runs. For example, the following format for soup ingredients works the same as the earlier `noodleSoup` list:

```
>>> noodleSoup = ["water",
"soy sauce",
"spring onions",
"noodles",
"beef"]
```

Next, we'll look at how you can access and change items in a list.

## ACCESSING A LIST ITEM

To access a value in a list, reference the item's position in the list, which is known as its *index*. Using the noodle soup example, you can access the first item in the list like this:

```
>>> print(noodleSoup[0])
```

water
