
![](img/dcee1ad8be3cf272156328b546ca6285_75_0.png)

FIGURE 3-5: All our packages are installed and up-to-date.

## Syntax for importing modules

As we already mentioned, in your own Python code, you must import a module before you can access its capabilities. The syntax for doing so is

```
`import modulename [as alias]`
```

When you see such a chart, always remember four things:

- The code is case-sensitive, meaning you must type `import` and `as` using all lowercase letters, as shown. It won't work if you use uppercase letters.
- Anything in italics is a placeholder for specific information that you'll supply in your own code. For example, there are dozens of modules available to you. In your code, you must replace `modulename` with the exact name of the module you want to import.
- Anything in square brackets is optional, meaning you can type the command with or without that part.
- You never type the square brackets in your code because they are not part of the Python language. They are used only to indicate optional parts in the syntax.

You can type the `import` any place you type Python code: the Python command prompt (`>>>`), in a `.py` file, or in a Jupyter notebook. In a `.py` file you should always put the `import` statements first, so their capabilities are available to the rest of the code.

## Using an alias with modules

As mentioned in the previous section, you can assign an alias, a “nickname,” to any module you import just by following the module name with a space, the word as, and then a name of your own choosing. This is usually a short name that’s easy to type and remember, so you don’t have to type the long name every time you want to access the module’s capabilities.

For example, instead of typing `import random` to import that module, we could import it and give it a nickname like `rnd`, which is shorter:

```
import random as rnd
```

Then, in subsequent code, you wouldn’t use the full name, `random`, to refer to the module. Instead, you’d use the short name, `rnd`, as in the example below:

```
answer = rnd.randint(1,8)
```

It may not seem like a big deal in this short example. But you may come across some modules that have lengthy names, and your code requires referring to that module in many different places. Having the alias name available lets you type just that short name, you don’t need to type the full name.

In previous chapters, we promised lots of hands-on in this book. Telling you all these facts without a lot of guided hands-on practice amounts may seem like cheating, then, we’ve done so, however, because these bits of background knowledge will help you make sense of things as you learn Python, and should help with seeing the big picture and remembering things. But now, without any further ado, it’s time to really apply all you’ve learned so far and start getting your hands dirty with some real Python code. See you in the next chapter.

- Open the Python app file
- Typing and using Python comments
- Understanding Python data types
- Doing work with Python operators
- Creating and using variables
- What syntax is and why it matters
- Putting code together

## Chapter 4
### Building Your First Python Application

So you want to build an application in Python, huh? Whether you want to code a website, analyze data, or create a script for automating something, this chapter gives you all the basics you need to get started on your journey. Most people use programming languages like Python to create application programs, which are often referred to as just applications or just programs or even apps for short. To create apps, you need to know how to write code inside a code editor. You also need to start learning the language (Python, in this book) in which you’ll be creating those apps.

Like any language, you need to understand the individual words so that you can start building sentences and, finally, the blocks of code that will enable your app to work. First, we walk you through creating an app file in which you create your code. You then learn all about the various data types, operators, and variables that are the words of the Python language, and then Python syntax. Along the way, you see how to save your app, catch mistakes with linting, and even how to comment your code so that you and others can understand how you built it and why.

Are you ready?

### Open the Python App File

As we mentioned in the preceding chapters, we’ll be using the ever-popular Visual Studio Code (VS Code) editor in this book to learn Python and to create Python apps. Here we assume you’ve already set up your learning/development environment as described in this chapter, and know how to open the main tools, Anaconda Navigator and VS Code. To follow along hands-on in this chapter, start with these steps:

- 1. Open Anaconda Navigator and launch VS Code from there.
- 2. If your Python 3 workspace doesn’t open automatically, choose File > Open Workspace from the VS Code menu and open the Python 3 workspace you created in Chapter 2.
- 3. Click the hello.py file you created in the previous chapter.
- 4. Select all the text on the first line and delete it, so we can start from scratch here.

At this point, you should have hello.py open in the editor as shown in Figure 4-1. If you still have any other tabs open from before, close those now by clicking the X in each.

![](img/dcee1ad8be3cf272156328b546ca6285_79_0.png)

FIGURE 4-1: The hello.py file, open for editing in VS Code.

### Typing and Using Python Comments

Before you type any code, let's start with a programmer's comment. A programmer's comment (usually called a comment for short) is text in the program that does nothing. Which brings up the question ... "If it doesn't do anything, then why type it in?" As a learner, you can use comments in your code as notes to yourself about what the code is doing. These can help a lot when you're first learning.

Comments in code aren't strictly for beginners. When working in teams, professionals often use comments to explain to team members what their code is doing. Developers will also put comments in their code as notes to themselves, so that if they review the code in the future, they can refer to their own notes for reminders on why they did something in the code. Because a comment isn't code, your wording can be anything you want. However, to be identified as a comment, the text must

- Start with a pound sign
- Or be enclosed in triple quotation marks

If it's a short comment (if it doesn't extend to two or more lines), the leading pound sign is sufficient. Often you'll see that pound sign followed by a space, as in the example below, but that space is optional:

```
# This is a Python comment.
```

To type a Python comment into your own code

- 1. Click next to the 1 in VS Code under the hello.py tab and type # This is a Python comment in my first Python app.
- 2. Press Enter.

The comment you typed appears on line 1 as in Figure 4-2. The comment text will be green if you're using the default color theme. You'll notice that the blinking cursor is now on line 2.

Although we won't use multiline comments just yet, be aware that you can type longer multiline comments in Python by enclosing them in triple quotation marks. These larger comments are sometimes called docstrings and often appear at the top of a Python module, function class, or method definition, which are app building blocks you will learn about a little later in this book. It isn't necessary to type one right now, but here's an example of what one may look like in Python code:

```
"""This is a multiline comment in Python
This type of comment is sometimes called a docstring.
A docstring starts with three double-quotation marks ("") and also ends with
three double quotation marks.
```

![](img/dcee1ad8be3cf272156328b546ca6285_81_0.png)

FIGURE 4-2: A comment in hello.py.

In VS Code, comments are usually colored differently than code. Short comments that start with # are green, whereas docstrings are brown, to help them stand out from the actual Python code that runs when you run the app.

In case you're wondering, there is no limit to how many comments you can put in your code. If you're waiting for something to happen after you type a comment ... don't. When you're working in an editor like this, code doesn't do anything until you run it. Right now, all we have is a comment, so even if we did run this code, nothing would happen because code is for human readers, not computers. Before you go hands-on and start typing actual code, we need to start with the absolute basics, which would be ...

### Understanding Python Data Types

You deal with written information all the time and probably don't think about the difference between numbers and text (that is, letters and words). But there's a big difference between numbers and text in a computer because with numbers,
