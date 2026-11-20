Then click the New button to open a new Editor window, and follow these steps:

+   1. Type the program in Listing 1-1 into the Editor. You'll need to type it exactly as you see it.

```
1 ' Greetings.sb
2 TextWindow.WriteLine("Greetings, Planet!")
```

Listing 1-1: Your first program

> > **NOTE** When you type in a listing to try it out, don't type the line numbers at the left! These numbers are just for reference; they make the code easier to read. You'll see them in your Editor, too, but they aren't part of your code.

+   2. Click the Save button on the Toolbar (or press CTRL+S), browse to the Small Basic folder you just made, and save your program as Greetings.sb.

+   3. Click Run on the Toolbar. If you didn't make any typing mistakes, you'll see an output window like the one in Figure 1-3.

![](bbox=[0.27, 0.42, 0.6, 0.51])

> > **NOTE** When you run this program, your window will have a black background; that is the default background color for the text window. The images in this book were created with a white background to make it easier for you to read them.

Even though it's short, this is a complete Small Basic program! But what does each piece of the program do? Let's dissect it.

# Objects and Methods

The window in Figure 1-4 is the text window, and it can only display text. You told Small Basic to bring up the text window using TextWindow, one of the many objects in the Small Basic library. You can think of an object as a little toolbox for a specific job, such as doing math problems, defining words, or drawing pictures.

Objects in Small Basic can perform predefined tasks, called methods. Methods are like the tools in your object toolbox. To get most methods to do something, you have to give them one or more values to act on. Each value is called an argument.