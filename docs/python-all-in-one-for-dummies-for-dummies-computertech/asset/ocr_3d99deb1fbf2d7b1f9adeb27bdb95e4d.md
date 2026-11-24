After you press Enter, you see some techie gibberish on the screen that is trying to tell you that it doesn’t know what “howdy” means, so it can’t do that. But again, nothing has broken. You’re just back to another >>> prompt where you can try again, as shown in Figure 2-2.

![](bbox=[0.21, 0.18, 0.86, 0.35])

FIGURE 2-2 Python doesn't know what howdy means.

# Using Python's built-in help

On of the prompts on your screen mentioned that you can type help as a comment in the Python interpreter. Note that you don’t type the quotation marks, just the word help (and then press Enter, as always). This time you see

```
Type help() for interactive help, or help(object) for help about object.
```

Note that this time they’re telling you to type help followed by an empty pair of parentheses, or help with a specific word in parentheses (object is the example given). Even though they use the word “type” at the start of the sentence, they mean to enter the command. .type it and press Enter. Go ahead and enter

```
help()
```

Note that there are no spaces in the line. After you press Enter the screen provides some information about using Python’s interactive help, as shown in Figure 2-3.

Seeing help> at the bottom of the window tells you that you’re no longer in the operating system shell or the Python interpreter (which always shows >>>) but are now in a new area that provides help. Any commands you type here should be ones that the help recognizes. As a beginner you’re not likely to know those. But for future reference know you can use this help prompt for reminders about different parts of Python.