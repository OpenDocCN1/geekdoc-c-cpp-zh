
Open the userChat.py file in the strings folder and then save it as chatLoop.py in the whileLoops folder.

To post a new message every time you want to without rerunning the program, add the following to your code:

- Add an infinite while loop to the program.
- Add an if statement to the loop to check whether the user's input is "exit". If the input is "exit", the loop should break.
- Make sure the userName variable is defined before the start of the loop.

When you've added the changes, save your program and run it. A prompt in the Python shell will ask you to type in a username. Do this and press ENTER. The program will then ask you to enter a message. Type a message and then press ENTER. The program will keep asking you to enter a message until you type exit. Figure 7-8 shows my chat program running.

![](img/2b5b059d88b6dd261650731fcdce517a_162_0.png)

Figure 7-8: I'm chatting with myself.

### BONUS OBJECTIVE: BLOCK CHAT

Expand the chat feature so users can create blocks. For example, if the user enters "wool", the program creates a wool block. You can do this by adding elif statements to your if statement to check user input.

## WHILE-ELSE STATEMENTS

Like an if statement, while loops can have secondary conditions triggered by else statements.

The else statement executes when the condition of a while statement is False. Unlike the body of a while statement, the else statement will execute only once, as shown here:

```python
message = input("Please enter a message.")

while message != "exit":
    print(message)
    message = input("Please enter a message.")
else:
    print("User has left the chat.")
```

This loop repeats as long as the message entered is not equal to "exit". If the message is "exit", the loop will stop repeating, and the body of the else statement will print "User has left the chat."

If you use a break statement in the while statement, the else isn't executed. The following code is similar to the preceding example but includes a nested if statement and a break statement. When the user types abort instead of exit, the chat loop will exit without printing the "User has left the chat." message to the chat.

```python
message = input("Please enter a message.")

while message != "exit":
    print(message)
    message = input("Please enter a message.")
    if message == "abort":
        break
else:
    print("User has left the chat.")
```

The if statement checks whether the message entered is "abort". If this is True, the break statement runs and the loop will exit. Because the break statement was used, the body of the else statement will not run, and "User has left the chat." will not be printed.

## MISSION #40: HOT AND COLD

In this mission, we'll create a Hot and Cold game in Minecraft. If you've never played, the idea is that your friend hides an object and you have to find it. Your friend gives you hints based on how far away from the object you are. If you're close, your friend says "Hot," and if you're far away, they'll say "Cold." When you're right next to the object, they'll say "You're on fire!" and if you're very far away, they'll say "Freezing!"

The object of the game is to find and stand on the diamond block that has been placed randomly in the game world. In this version of the game, you'll play by yourself, and the Python program will tell you how far away from the hidden block you are. The game ends when you stand on the diamond block.

Listing 7-2 places a block in a random location.

```python
from mcpi.minecraft import Minecraft
import math
import time
import random
mc = Minecraft.create()

destX = random.randint(-127, 127)
destY = random.randint(-127, 127)
destZ = mc.getHeight(destX, destZ)
block = 57
mc.setBlock(destX, destY, destZ, block)
mc.postToChat("Block set")

while True:
    pos = mc.player.getPos()
    distance = math.sqrt((pos.x - destX) ** 2 + (pos.z - destZ) ** 2)
    if distance > 100:
        mc.postToChat("Freezing")
    elif distance > 50:
        mc.postToChat("Cold")
    elif distance > 25:
        mc.postToChat("Warm")
    elif distance > 12:
        mc.postToChat("Boiling")
    elif distance > 6:
        mc.postToChat("On fire!")
    else:
        mc.postToChat("Found it")
```

Listing 7-2: The start of the Hot and Cold program

Before randomly placing a block, the program makes sure that the block won't be placed underground. To do so, it uses the getHeight() function, which finds the block that is the highest y-coordinate (that is, on the surface) for any position in the game. Then it places a diamond block at a random position. The code at  calculates the distance to the diamond block. It uses the sqrt() function, which is in the math module—this is why import math is needed at the beginning of the program. The sqrt() function calculates the square root of a number.

Listing 7-2 uses a formula called the Pythagorean theorem. The formula uses two sides of a triangle to calculate the length of the third. In this case, I use the distance from the player to the hidden block on the x-axis and the z-axis to calculate the distance to the hidden block in a straight line.

The message that the program displays depends on how far away you are from the block, which you can find out using an if statement and the distance variable. The program displays “Freezing” if you’re very far away and “On fire!” if you’re very close.

Copy Listing 7-2 into a new file in IDLE and save the program as blockHunter.py in the whileLoops folder.

At the moment the program works, but it doesn’t end when you find the block. To finish the code, you need to add a break statement when the player’s distance from the block is 0.

When you’ve completed the program, save it and run it. A random block will be generated, and you’ll need to find it. The program should stop when you find the block and stand on it. Figure 7-9 shows that I’ve just found the block.

![](img/2b5b059d88b6dd261650731fcdce517a_165_0.png)

Figure 7-9: I’ve found the block, and now I just need to stand on it.

### BONUS OBJECTIVE: TIME FOR TIME

The blockHunter.py program gives you as long as you need to find the block. Can you think of a way to display how long it takes the player to find the block or even limit the amount of time they have to play the game?

## WHAT YOU LEARNED

Well done! You’ve learned a lot about while loops. You can create while loops and infinite while loops, and you can use loops with conditions and Boolean operators. Using loops, you can now write programs that repeat code, which will save you lots of time so you can focus on mastering Minecraft. In Chapter 8, you’ll learn another way to make reusable code using functions.

## FUNCTIONS GIVE YOU SUPERPOWERS

![](img/2b5b059d88b6dd261650731fcdce517a_167_0.png)

Functions are reusable blocks of code that perform specific tasks. Say you want to write code that builds a tree in Minecraft. You could rewrite the tree-building code every time you need to use it in your program (or copy and paste it); however, this would be inefficient, especially if you wanted to change it.

Instead of copying and pasting, you could write the tree-building code as a function. Recall that we used some functions in earlier chapters: str(), input(), and int(). They're all functions that are built into Python. You've even been using Minecraft functions, such as the getblocks() and setPos() functions, which come with the Minecraft Python API. In this chapter, you'll create your own functions.

You create and use functions for the following reasons:

- **Reusability** Functions save time. Because you don't have to rewrite the same code over and over again, writing a program is faster and easier.
- **Debugging** By containing tasks in groups of code, it is easier to identify where a problem originates and make changes to fix the problem.
- **Modularity** You can develop different functions to use in the same program independently of one another. This makes it easier to share code with other people and reuse functions in other programs.
- **Scalability** Using functions makes it easier to increase the size of a program and the amount of data it processes.

### DEFINING YOUR OWN FUNCTIONS

Let's look at how you can use functions in your code. In the following example, I make a function called greeting() that simply prints two lines:

```python
def greeting():
    print("Hello")
    print("Nice to meet you")
```

The def keyword, which is an abbreviation for define, tells Python you're writing a function. Anytime you want to write a function, you must first write def followed by the function's name. In this example, greeting is the name of the function. Don't forget to add the parentheses and the colon at the end of the first line. The lines that follow the colon are the body of the function, which is the code that will run when the function is called.

**NOTE** Keep indentation consistent in your code. Always indent the body of the function by using four spaces.

A function can contain as many statements as you want. It can also include if statements, loops, variables, conditions, math operators, and so on. When you reach the end of the function, stop indenting lines so Python knows which statements belong to the function and which statements belong to other parts of your code.

You can create as many functions as you want in a program, as long as they have different names.

### CALLING A FUNCTION

To use, or call, a function, you write the name of the function with any arguments it might require in parentheses. If your function doesn't take any arguments, just write the function's name and a set of empty parentheses.

To call the greeting() function defined earlier, you would use the following code:

```python
greeting()
```
