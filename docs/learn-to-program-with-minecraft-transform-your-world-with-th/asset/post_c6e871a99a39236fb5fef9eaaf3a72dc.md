
![](img/2b5b059d88b6dd261650731fcdce517a_102_0.png)

Figure 4-7: The distance I traveled is displayed when the program finishes.

If you have the program running but you're finding it difficult to switch between the command line and Minecraft fast enough, try adding a three-second countdown before step 2. Post this countdown to the chat.

## BONUS OBJECTIVE: AS THE CROW FLIES

At this point, the program displays the distance traveled along each axis separately: the x direction, the y direction, and the z direction. How would you create and display the distance traveled as a single integer, that is, as the crow flies? Hint: You'll need to use trigonometry, specifically the Pythagorean theorem. If you're not sure how to do this now, don't worry; you'll see a similar program with code to calculate the distance traveled as a single integer in Mission #40 (page 141).

## WHAT YOU LEARNED

Congratulations! You've learned a lot in this chapter. You created strings, displayed strings using print statements, and joined them using concatenation. You wrote programs that accept user input, changed the data types of values, and handled exceptions. Along the way, you applied your Python knowledge to make your Minecraft chat more lively.

In Chapter 5, you'll learn how to control the flow of the program and tell your programs how to make decisions.

## 5

## FIGURING OUT WHAT'S TRUE AND FALSE WITH BOOLEANS

![](img/2b5b059d88b6dd261650731fcdce517a_103_0.png)

You ask yes-or-no questions all the time: Is it raining? Is my hair too long? Once you know whether the answer is yes or no, you can decide what to do next: bring an umbrella, or not; trim your hair, or not. In all these situations, what you do depends on whether the answer to the question is yes or no. Deciding what to do based on the answer to a question is also important in programming. In this chapter, you'll learn how to ask questions in Python.

In programming, the questions you ask are usually about comparing values. Is one value equal to another? Is a value bigger or smaller than another? The yes-or-no question is called a condition, and the answer isn't yes or no but True or False. Say you ask the question “Do I have more gold blocks than my friend?”, or in other words, “Is my gold stash greater than my friend’s gold stash?” To make that question into a condition that Python can understand, we have to phrase it as a statement (such as “My gold stash is greater than my friend’s”) that can be true or false.

Testing whether a condition is true or false is so useful in Python that there's a special data type just for storing the values True and False. So far you've seen a few other data types: integer, float, and string data types. The data type that stores True and False values is the Boolean data type. Booleans can only be True or False. When you use Python to ask questions, the result is either True or False. When a condition is true or false, programmers say that it evaluates to True or evaluates to False.

In this chapter you'll use Booleans, comparison operators, and logical operators to test different conditions involving values. Then you'll be ready for Chapter 6, where you'll use the answers to questions to make decisions about what to do next in a program.

## BOOLEAN BASICS

A Boolean is a bit like a light switch: it is either True (on) or False (off). In Python, you can declare a Boolean variable like this to represent that the light is on:

```
light = True
```

Here you assign the value True to the variable light. To turn the light off, you could assign the value False to light:

```
light = False
```

Always capitalize the first letter of True and False. If you don't, Python won't recognize the value as a Boolean and will throw an exception instead of evaluating your calculation!

In the next mission, you'll use Booleans to stop the player from smashing blocks in the game world.

## MISSION #17: STOP SMASHING BLOCKS!

In Minecraft, it's easy to smash blocks, which is great when you want to mine for resources. But it's annoying to spend ages building a really cool structure and then accidentally smash and destroy it! In this mission, you'll make your Minecraft world indestructible.

By using setting('world_immutable', True) you can make blocks immutable, which means they can't be changed. The setting() line of code is a function like the setFilePos() and setPos() functions you've seen. Listing 5-1 shows how to make the world immutable.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
mc.setting("world_immutable", True)
```

Listing 5-1: Code that stops blocks from being broken

The setting() function has options that you can set to True to turn them on. One of the options is "world_immutable". To turn a setting() option on, you write True after the name of the setting inside the parentheses.

Type Listing 5-1 into IDLE and save it as immutableOn.py in a new folder called booleans. When you run it, you shouldn't be able to smash most blocks, as shown in Figure 5-1. But what happens when you do want to break blocks again? Copy your program into a new file and change it to allow the player to smash blocks. (Hint: Use a Boolean!) Save the new file as immutableOff.py in the booleans folder.

![](img/2b5b059d88b6dd261650731fcdce517a_105_0.png)

Figure 5-1: No matter how hard I try, the block won't break!

## CONCATENATING BOOLEANS

Like integers and floats, Booleans must be converted to strings before they can be concatenated. For example, you concatenate Booleans and strings when you want to output Booleans using the print() function. To do this, use the str() function:

```
>>> agree = True
>>> print("I agree: " + str(agree))
I agree: True
```

The agree variable stores a Boolean. It is converted to a string on the second line with str(agree), concatenated to the "I agree: " string, and printed.

## COMPARATORS

You are very good at comparing values. You know that 5 is greater than 2, 8 and 8 are the same number, and 6 and 12 are not the same number. A computer is also good at comparing values; you just need to tell it exactly which kind of comparison you want by typing in a symbol called a _comparator_. For example, do you want it to check if one value is bigger than the other, or do you want it to check if it's smaller?

Comparators (or comparison operators) in Python let you compare data. Python uses six comparators:

- Equal to (==)
- Not equal to (!=)
- Less than (<)
- Less than or equal to (<=)
- Greater than (>)
- Greater than or equal to (>=)

Each comparator returns a Boolean value (True or False) that states whether the condition has been met. Let's look at these comparators and explore how to use them!

## EQUAL TO

When you want to find out whether two values are the same, you can use the equal to comparator (==). When the values are the same, the comparison returns the Boolean value True. When the values are different, the comparison returns False.

For example, let's assign the value of two variables and then use the equal to operator to compare them:

```
>>> length = 2
>>> width = 2
>>> length == width
True
```

The result is True because the values of the `length` and `width` variables are the same.

But if they are different, the result is False:

```
>>> length = 4
>>> width = 1
>>> length == width
False
```

You can use the equal to comparator on all variable types: strings, integers, floats, and Booleans.

Notice how I used == to compare `length` and `width` instead of =, which is used to set a variable. Python uses the == operator to tell the difference between a comparison (asking whether two values are equal) and setting a variable (making a variable equal some value). Try to remember this difference to avoid bugs in your code. Don't worry; even I make the mistake of using = instead of == once in a while!

## MISSION #18: AM I SWIMMING?

Now you'll use comparators to make a program that states whether or not you're standing in water. The results will be posted to Minecraft chat.

To find out the block type at certain coordinates, you'll use the `getBlock()` function. This function takes coordinates as three arguments and returns the block type as an integer. For example:

```
blockType = mc.getBlock(10, 18, 13)
```

Here, I stored the result of `mc.getBlock(10, 18, 13)` in a variable called `blockType`. If the block type at coordinates (10, 18, 13) is melon (block value 103), the `blockType` variable will hold a value of 103.

Let's put the `getBlock()` function to work. Listing 5-2 checks whether the player is standing on dry land.

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

pos = mc.player.getPos()
x = pos.x
y = pos.y
z = pos.z

blockType = mc.getBlock(x, y, z)
mc.postToChat(blockType == 0)
```

Listing 5-2: This code checks the block type where the player's legs are.

Here, I get the three coordinates of the player's position and pass those coordinates as arguments to `getBlock()`. I store the result of `mc.getBlock(x, y, z)` in `blockType`. The expression `blockType == 0` checks whether the block is air; if it is air, you know you're just standing somewhere in your Minecraft world, the expression is True, and True is posted to chat. If it's not air, False is posted to chat, so you must be underwater or maybe drowning in sand!

Copy Listing 5-2 and save it as `swimming.py` in the Chapter 5 directory. Then change the code so it checks whether the player is standing in water (block type 9) and run it.

Try standing in water and running the program. Make sure that when the player is in water, the chat displays True. When the player isn't in water, the chat should display False.

The output of the program should look like Figure 5-2.

> **NOTE** At this point, you will not be able to run this program continuously. You must run the program every time you want to check the block below the player. This applies to all the other missions in this chapter as well.
