
![](img/2b5b059d88b6dd261650731fcdce517a_44_0.png)

Figure 1-15: IDLE's text editor

"Hey!" I hear you say. "The text editor looks just like IDLE's Python shell." Well, yes it does, but there is one really big difference. The new window doesn't even have a command prompt (>>>) at the beginning of each line.

Let's see what that means. On the first line of the text editor, type this code and press ENTER:

```
print(2 + 2)
```

Did you expect something to happen? Pressing ENTER doesn't run the code here—it just creates a new line. Because the text editor doesn't run code when you press ENTER, you can write as many lines as you want before running them. Let's add a few more lines. This is what your file should look like when you're done:

```
print(2 + 2)
print("M" + "o" * 20)
print("PYTHON!")
print("<<<")
print("Minecraft")
```

Before you run your Python code from IDLE's text editor, you need to save it. To save the program, click File, then Save As. Create a folder in your Minecraft Python folder called Setting Up. Save this program as pythonLovesMinecraft.py in the Setting Up folder.

Now let's run it. Go to RUN on the menu and click Run Module. The shell window will open and your program will run in it. The output is shown in Figure 1-16.

![](img/2b5b059d88b6dd261650731fcdce517a_45_0.png)

Figure 1-16: The output of the Python program

Unlike in the shell, commands run from the text editor will not automatically output their results. This is why you use print() to output the results of your code. Don't worry too much about the details now—you'll learn all about this later in the book.

Whenever you run programs from IDLE's text editor, the shell will open to run the program. Even though you write the program in a separate window, IDLE always uses the shell to run your program.

## WHEN TO USE THE PYTHON SHELL AND WHEN TO USE THE TEXT EDITOR

Now that you've seen the difference between IDLE's Python shell and IDLE's text editor, you might be wondering when it's better to use one over the other. As a general rule, I use the Python shell when I only want to test a few lines and I don't intend to reuse them. As you follow along with this book, I recommend that you run the short examples using the Python shell. I use the text editor for programs that have quite a few lines of code or that I want to reuse. All of the missions in this book use the text editor so you can save your progress, but you can always play around in the shell whenever you want to try something out quickly.

## THE PROMPTS USED IN THIS BOOK

Throughout this book, whenever you see a piece of code that is written in IDLE's Python shell, it will begin with the command prompt (>>>) like this:

```
>>> print("Wooooo Minecraft")
```

I recommend that you copy the code into IDLE as you read so that you can familiarize yourself with it. Any output from the shell will be written on the next line:

```
>>> print("wooooo Minecraft")
Wooooo Minecraft
```

Code that's written in the text editor won't begin with the command prompt, like so:

```
print("Adventures")
```

The output for the code won't automatically display on your computer. To show you what the output should look like when you run it, I'll either explain it or display it in a new box. For example, running the code above should output:

Adventures

To make it easier for you to follow the explanations of the code in the book, I've included markers to point out what I'm talking about. Whenever you see one in the code, there'll be a corresponding explanation in the text, and vice versa. The markers look like this:

![](img/2b5b059d88b6dd261650731fcdce517a_46_0.png)

## TESTING YOUR MINECRAFT PYTHON SETUP

Let's make sure you have all of the software installed correctly. To do this, we'll take a quick dive into a very basic Python program that will interact with Minecraft.

First things first: If you're using a PC or a Mac, you need to open three pieces of software. Follow these steps:

- 1. Open Spigot by going to your Minecraft Tools folder and clicking Start_Server.
- 2. Open Minecraft and connect to the Spigot server by selecting Minecraft Python World from the multiplayer menu.
- 3. Hit ESC on your keyboard to free your cursor from the Minecraft window, and then open a Python shell in IDLE.

You'll need to have these three pieces of software open whenever you write programs that interact with Minecraft.

If you're using a Raspberry Pi, open IDLE and Minecraft.

Now enter this line into your shell. Make sure that you enter lowercase and uppercase letters to match exactly!

```
>>> from mcpi.minecraft import Minecraft
```

Press ENTER so you're on the next line in the shell. Then enter this line:

```
>>> mc = Minecraft.create()
```

At this point, if you see an error message that looks something like Figure 1-17, there's something wrong.

![](img/2b5b059d88b6dd261650731fcdce517a_47_0.png)

Figure 1-17: An error message that means I haven't started Spigot

Check these things in order: Do you have Minecraft open? Is Spigot running? Are you in the multiplayer world? Are you using the correct version of Python (3, not 2)? If the error occurred after you typed the first line, that means you didn't install the API correctly. Go through the steps to install the API again. If the error happened after the second line, you might not have Java or Spigot installed correctly. Try reinstalling these things one at a time.

If you get an error that says ImportError: No module named 'mcpi', you might be using an older version of Python. Make sure you have the latest version installed!

If you don't get an error message, add this line to the program in IDE:

```
mc.player.setTilePos(0, 120, 0)
```

When you do this, the player will fly high into the air! This code teleports the player to a new position. You'll learn more about this in Chapter 2. Turn the page to get started!

## 2 TELEPORTING WITH VARIABLES

![](img/2b5b059d88b6dd261650731fcdce517a_49_0.png)

Are you ready to control your Minecraft world with the power of Python? In this chapter, you'll take a brief tour through the basics of Python. Then you'll put your new skills to the test and create your own teleportation tour of your Minecraft world!

The concepts described in this chapter aren't specific to Minecraft Python, so you'll be able to use them in any Python program that you create.

### WHAT IS A PROGRAM?

A program is a set of instructions that makes your computer do a specific task or tasks. Imagine a stopwatch app on a mobile phone. The stopwatch program has instructions that tell it what to do when you press start and stop. It also has instructions that display the time on the screen as it's being counted. Some guy or gal programmed that stopwatch to work.

Millions of programs are used every day all around the world. A phone's messaging app is a program, traffic lights are controlled by programs, and even computer games like Minecraft are programs.

In this book, you'll learn the fundamentals of programming and how to write programs to make your ideas come to life in Minecraft.

### STORING DATA WITH VARIABLES

Let's start by learning how to store data with variables. Variables let you store data to use later in a program. Data is any information you might want to record, such as numbers, names, any kind of text, lists of items, and so on. For example, here's a variable called pickaxes that stores the number value 12:

```
>>> pickaxes = 12
```

Variables can store numbers, words, and even complete sentences, such as "Get out of here, Creeper!" You can also change variables, which lets you do some pretty neat things in Minecraft. In fact, shortly you'll use variables to take advantage of the power of teleportation!

To create a variable in Python, you'll use a variable name, an equal sign (=), and a value. Let's say you're about to take off on a grand adventure through many Minecraft biomes; you'll want to bring a lot of food with you. You can represent food as a variable. For example, in the following Python shell, bread is the variable name and 145 is the value:

```
>>> bread = 145
```

The variable's name is always on the left of the equal sign, and the value you want to store is always on the right, as shown in Figure 2-1. This Python code line declares the variable bread and assigns the value 145 to it.

![](img/2b5b059d88b6dd261650731fcdce517a_50_0.png)

Figure 2-1: Parts of a variable declaration. You must be very hungry if you have 145 loaves of bread.

After you've declared a variable and assigned it a value, you can enter the name of the variable into the Python shell to check what it's holding:

```
>>> bread
145
```

You can use almost any name for a variable, but it's best to use a name that describes the variable's purpose so you'll understand what's going on in your program. Although it's not a rule, you should start variable names with a lowercase letter instead of a capital letter. This is a style that Python programmers follow, and it's good practice for you to follow, too, so others can easily read your code if you ever want to share it.
