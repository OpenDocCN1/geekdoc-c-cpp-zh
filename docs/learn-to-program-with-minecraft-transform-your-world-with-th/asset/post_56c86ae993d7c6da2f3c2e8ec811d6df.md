
Although the value of a variable is stored, it is not saved. The value of a variable is stored in the computer's temporary memory, meaning that when the computer is switched off or the program stops running, the value of the variable is no longer stored. Try closing IDLE and then opening it again. When you try to get the value of bread, what happens?

## THE STRUCTURE OF PROGRAMMING LANGUAGES

Syntax is the set of rules that describes the grammar and punctuation of a programming language, similar to the grammar and punctuation in a human language. Once you understand Python's syntax, you'll be better able to write programs that a computer can follow; however, if you don't use correct syntax, the computer won't understand what you're telling it to do.

Think of a single instruction in your code as a sentence. To end a sentence in English, you use a period (called a full stop in the United Kingdom). Instead of a period, Python uses a new line to indicate the end of an instruction and the start of the next. Each instruction on a new line is called a statement.

For example, say you want to keep track of how many pickaxes, iron ore blocks, and cobblestone blocks you have. In the Python shell, you'd write it like this:

```
>>> pickaxes = 12
>>> iron = 30
>>> cobblestone = 25
```

Figure 2-2 shows what this looks like in the Python shell.

![](img/2b5b059d88b6dd261650731fcdce517a_51_0.png)

Figure 2-2: Entering code in the Python shell

Notice that each statement is on its own line. Because of the new lines, Python will understand that you want to keep track of three different items. But if you don't put each statement on a new line, Python gets confused and gives you a syntax error:

```
>>> pickaxes = 12 iron = 30 cobblestone = 25
SyntaxError: invalid syntax
```

A SyntaxError is Python's way of telling you it doesn't understand. Python won't be able to follow these instructions because it doesn't know where one statement ends and another begins.

Python also won't know what to do if you start lines with a space:

```
>>> iron = 30
SyntaxError: unexpected indent
```

If you look closely, you'll see that the code has spaces at the beginning of the line. When you get an unexpected indent syntax error, like the one here, you'll know that your line of code starts with spaces when it shouldn't. Python is very picky about how you write code. If you get a syntax error when entering the examples in this book, check your work carefully. Most likely, you'll find a small mistake.

## SYNTAX RULES FOR VARIABLES

You need to know a few syntax rules for naming variables so Python can understand them:

- Don't include symbols in your variable names, except for underscores (_), or you'll get a syntax error.
- Don't start a variable name with a number, as in 9bread. Using numbers elsewhere in a variable name is fine, as in bread9.
- You don't need to add spaces on either side of the equal sign: your program will run fine without them. But they do make the code easier to read, so it's a good idea to add them.

Variables are very handy. Next, you'll learn how to change the value of variables, and then you'll be ready to teleport your player!

## CHANGING THE VALUES OF VARIABLES

You can change the value of a variable at any time in the same way you'd declare a variable. For example, say you meet five Minecraft cats and you want to save this value as a variable. First you declare a variable, cats, and assign the value 5 to it, which would look like this in a Python shell:

```
>>> cats = 5
>>> cats
5
```

Later you meet five more cats and decide you want to update this value. What happens if you change the value of cats to 10?

```
>>> cats = 10
>>> cats
10
```

When you ask Python for the new value of cats, it's no longer 5! Now when you use the cats variable in a program, it will use the new value of 10.

There are many types of data that you can store in variables. Data types tell the computer how to work with a particular piece of data. I'll start discussing one of the types you'll use most often: integers. Later in the chapter, I'll also introduce the floats data type.

## INTEGERS

Integers are positive or negative whole numbers. Values such as 10, 32, -6, 194689, and -5 are integers, but 3.14 and 6.025 are not.

You probably use integers every day without even thinking about it, even in Minecraft! For example, you might see 12 cows on a hillside while you're on your way to mine 5 diamonds with 2 fresh apples in your inventory. All those numbers are integers.

Let's say you have five pigs in your Minecraft world and you want to write a program that uses the number of pigs in some way. In Python, you'd declare an integer variable to represent the number of pigs:

```
>>> pigs = 5
```

You can also store negative values in variables. For example, to say the temperature is negative five degrees, you would set a variable like so:

```
>>> temperature = -5
```

To use Python variables and integers with Minecraft, complete the first mission.

## MISSION #1: TELEPORT THE PLAYER

In this mission, you'll explore how variables work by teleporting your player to a new location using integers.

As shown in Figure 2-3, your player has a position in the Minecraft world that is represented by three coordinates: x, y, and z. The letter y represents height, and x and z represent horizontal positions on a flat plane.

![](img/2b5b059d88b6dd261650731fcdce517a_54_0.png)

Figure 2-3: 3D coordinates

If you're using the Raspberry Pi version of the game, the player's position is given by three numbers in the top-left corner of the game window, which can be seen in Figure 2-4. If you're using the desktop edition of the game, you can see the player's coordinates by pressing F3 and finding the first line in the second block of text on the left, labeled XYZ, as shown in Figure 2-5.

Move your player around the game and watch the position numbers change; the coordinates should update in real time as the player walks. Pretty cool, right? But walking long distances takes a long time. Why spend so much time walking when you can change positions instantly using Python? Let's look at how to do this.

![](img/2b5b059d88b6dd261650731fcdce517a_54_1.png)

Figure 2-4: The player's position displayed in Minecraft: Pi Edition

![](img/2b5b059d88b6dd261650731fcdce517a_55_0.png)

Figure 2-5: The player's position displayed in the desktop edition of Minecraft

Switch on your computer or Raspberry Pi and follow these steps:

- Open IDLE and click File ▶ New File (or New Window on some computers). You can see the empty text editor window in Figure 2-6. If you're using a Raspberry Pi or have more than one version of Python installed on your computer, make sure you use Python 3, not Python 2.7.
- When the new window appears, click File > Save As.
- Create a new folder called variables inside the Minecraft Python folder that you created in Chapter 1.
- Open the variables folder, name your file teleport.py, and click Save.

![](img/2b5b059d88b6dd261650731fcdce517a_55_1.png)

Figure 2-6: A new text editor window in IDLE

Now that you're working in IDLE's text editor, add the following two lines of code at the top of your program:

```
from mcpi.minecraft import Minecraft
mc = Minecraft.create()
```

These lines connect your program to Minecraft; you'll use them in every program that interacts with Minecraft. Next, create three integer variables called x, y, and z.

```
x = 10
y = 110
z = 12
```

These variables represent the position that you want to teleport your player to. For now, set these variables to 10, 110, and 12, as shown here. Then enter the following line of code, which will transport the player:

```
mc.player.setTilePos(x, y, z)
```

The setTilePos() part of the program is a function, which is a prewritten and reusable piece of code. The setTilePos(x, y, z) function tells Minecraft to change the player's position using the three variables you just set. The values inside the parentheses are called arguments. You passed the variables you just created to the function as arguments so the function can use the values of x, y, and z when it runs.

> WARNING If you're using a Raspberry Pi, don't use values larger than 127 or smaller than -127 for the x and z variables. The Minecraft Pi world is small, and numbers outside this range will crash the game.

Listing 2-1 contains the full code to teleport your player, which you can also see in Figure 2-7:

```
# Connect to Minecraft
from mcpi.minecraft import Minecraft
mc = Minecraft.create()

# Set x, y, and z variables to represent coordinates
x = 10
y = 110
z = 12
```
