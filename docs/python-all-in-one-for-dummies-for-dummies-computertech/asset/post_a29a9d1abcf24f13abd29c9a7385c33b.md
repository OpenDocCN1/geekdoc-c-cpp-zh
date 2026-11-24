
![](img/dcee1ad8be3cf272156328b546ca6285_41_0.png)

FIGURE 1-14: Two ways to run code in a Jupyter cell.

You'll see the number 2 to the right of Out[1], as in Figure 1-15. The Out indicates that you're seeing the output from executing the code in the cell, which of course is 2 because one plus one is two.

![](img/dcee1ad8be3cf272156328b546ca6285_41_1.png)

FIGURE 1-15: Result of running code in a Jupyter Notebook cell.

To close a notebook, you can use either of these methods:

- Close the tab in the browser that's showing the cell.
- Or, choose File > Close and Halt from the toolbar above the cells.

Figure 1-15 shows an example using Chrome as the browser. Your tabs may look different if you're using a different browser. You may be prompted to save your work. For now, you don't need to save because we're just focused on the absolute basics . . . the thing you may be doing every time you want to run some Python code.

Even if you don't specifically save a notebook, you will see an icon for it in the folder in which you created the notebook. Its name will be Untitled, and if you have filename extensions visible, you'll see a .ipynb filename extension. The .ipynb part is short for Python notebook. The i in that extension, in case you're wondering, comes from IPython, which is the name of the app from which Jupyter Notebook was created, and is short for “interactive.”

You can delete a notebook file if you are just practicing and don't want to keep it. Just make sure you close the notebook in the web browser (or just close the whole browser first) — otherwise, you may get an error message stating that you can't delete the file while it's open.

So now you are ready to go. You have a great set of tools set up for learning Python. The simple skills you've learned in this chapter will serve you well through your learning process, as well as your professional programming after you've mastered the basics. Come on over to Chapter 2 in this minibook now and we'll get a bit deeper into Python and using the tools you now have available on your computer.

- IN THIS CHAPTER
- Using the Python interactive mode
- Creating a Python development workspace
- Create a folder for your Python code
- Typing, editing, and debugging Python code
- Writing code in a Jupyter notebook

## Chapter 2

### Interactive Mode, Getting Help, Writing Apps

Now that you have Anaconda and VS Code installed, you're ready to start digging deeper into writing Python code. In this chapter we take you and Jupyter Notebook to build on what you've learned so far. Most of you are probably anxious to get started on more advanced topics like data science, artificial intelligence, robotics, or whatever. But learning that will be easier if you have a good understanding of the many tools available to you, and the skills to use them.

### Using Python Interactive Mode

Many teachers and authors will suggest you try things hands-on at the Python prompt, and assume you already know how to get there. We've seen many frustrated beginners complain that trying activities recommended in some tutorial never work for them. The frustration often stems from the fact that they're typing and executing the code in the wrong place. With Anaconda, the Terminal in VS Code is a great place to type Python code. So in this chapter we'll start with that.

### Opening Terminal

To use Python interactively with Anaconda, we suggest you follow these steps:

- 1. Open Anaconda Navigator, then open VS Code by clicking its Launch button on the Anaconda home page.
- 2. If you don't see the Terminal pane at the bottom of the VS Code window, choose View > Terminal from the VS Code menu bar.
- 3. If the words Terminal isn't highlighted at the top of the pane, click Terminal (circled in Figure 2-1).

![](img/dcee1ad8be3cf272156328b546ca6285_45_0.png)

FIGURE 2-1: Terminal pane in VS Code.

The very first prompt you see is typically for your computer's operating system, and likely shows the user name of the account you're in. For example, on a Mac it may look like Alans-Air:~ alan$ with the name of your computer in place of Alans-Air. In Windows it would likely be C:\Users\Alan> with your user name in place of Alan, and possibly a path that's different from C:\Users.

### Getting your Python version

At the operating system command prompt, you can type this and press Enter to see what version of Python you're using. Note that there is a space before the first hyphen, and no other spaces.

```
python --version
```

You should see something like Python 3.x.x (where the x's are numbers representing the version of Python you're using. If instead you see an error message, you're not quite where you need to be. You want to make sure you start VS Code from within Anaconda, not just from Launchpad or your Start menu. Type python --version in the VS Code Terminal pane, and press Enter again. If it still doesn't work, choose View > Command Palette from the VS Code menu bar, type python, choose Python: Select Interpreter, and then choose the Python interpreter you downloaded with Anaconda.

### COLORS AND ICONS IN VS CODE

By default, the VS Code terminal displays white text against a black background. We will be reversing those colors in this book, just because we think the dark against light works better for print like this. You're welcome to use any color scheme you like. If you just want to switch to black on white, as shown in this book, use either of these methods:

On a Mac choose Code > Preferences > Color Theme > Light (Visual Studio).

In Windows choose File > Preferences > Color Theme > Light (Visual Studio).

If you want your icons in VS Code to match the ones we're using, you'll need to download and install the Material Icon Theme. You may also want to download the Material color theme and try it out. We won't be using it for the book because it doesn't play well when printed on paper. But you may want to take it for a spin. Follow these steps:

- 1. Click Extensions in the left pane.
- 2. Type material, look for Material Icon Theme, and click its Install option.
- 3. Click Reload on any selected extension to install both extensions. If you see a prompt at bottom right asking if you want to activate the icons, click Activate.
- 4. Choose File (in Windows) or Code (on a Mac) then Preferences > File Icon Theme then click Material Icon Theme.
- 5. If you'd like to try out the color theme, open File (in Windows) or Code (on a Mac) and then choose Preferences > Color Theme and click Material Icon Theme.

If at any time you change your mind about the color theme, repeat step 5 above and choose something other than Material Icon Theme.

### Going into the Python Interpreter

When you're able to enter python --version and not get an error, you know you’re ready to work with Python in VS Code. From there you can get into the Python interpreter by entering the command

```
python
```

![](img/dcee1ad8be3cf272156328b546ca6285_47_0.png)

When we, or anyone else, says “enter the command,” that means you have to type the command and then press Enter. Nothing happens until you press Enter. So if you just type the command and wait for something to happen, you will be waiting for a long, long time.

You should see some information about the Python version you’re using, and the >>> prompt, which represents the Python interpreter.

### Entering commands

Entering commands in the Python interpreter is the same as typing it anywhere else. You must type the command correctly, and then press Enter. If you spell something wrong in the command, you will likely see an error message, which is just the interpreter telling you it doesn’t understand what you mean. But don’t worry, you can’t break anything. For example if you enter the command

```
howdy
```

### A NOTE ABOUT PyLint

PyLint is a feature of Anaconda that helps you find and avoid errors in your code. It’s usually turned on by default. Though in the past we’ve gotten different results with different VS Code versions. It’s possible that the first time you try to use Python you’ll see some messages in the lower-right corner of VS Code. Don’t be alarmed if you don’t see them. If you do see any, however, here is how you can respond:

If you see a message about Python Language Server, click Try It Now and then click Reload.

If you see a message that Linter PyLint is Not Installed, click Install.

If you see Select Python Environment near the lower-left corner of VS Code’s window, click that and choose the Anaconda option from the menu that drops down near the top center. If you see multiple Anaconda options, choose the one with the largest version number.
