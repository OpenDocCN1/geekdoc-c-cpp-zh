# The Parts of a Program

Let's explore the different parts of a program by looking at a simple example. Listing 2-1 shows a program similar to the Greetings.sb program you wrote in Chapter 1. Type this program into the Small Basic Editor, and then click the Run button on the Toolbar (or press F5 on your keyboard) to run it.

```
1 ' Welcome.sb
2 TextWindow.WriteLine("Welcome to Small Basic.")
```

Listing 2-1: Writing a welcome message

The two lines you just typed are the source code of your Welcome.sb program. When you run this code, you'll see an output window that looks like Figure 2-1. (Note that the window's title shows where we saved the file, so yours could be different.)

![](bbox=[0.23, 0.355, 0.55, 0.425])

Figure 2-1: The output window for Welcome.sb

> **NOTE** Your console window will look slightly different from this one, since the window has a black background by default. For the rest of the book, we'll show the output as text, except when it's necessary to see the window.

Small Basic automatically adds the text Press any key to continue... to the window to give you a chance to view the output (there is no any key on your keyboard, so don't look for it). Otherwise, the screen would flash your output and disappear.

# Comments and Statements

The line that starts with a single quote (') is called a comment. You can add comments to explain what your program does, and Small Basic just ignores them. The comment on line 1 is the name of the file that contains your source code.

> **NOTE** You should get into the habit of commenting your code, because you'll often head to the forums or to friends for help, and they'll need to understand what your code is trying to do. Or you might need to share part of your code for others to use in their programs.

The Small Basic Editor shows all comments in green so you can easily tell them apart from lines of actual code, which are called statements. Comments make programs easier to read, and you can add them anywhere! But be