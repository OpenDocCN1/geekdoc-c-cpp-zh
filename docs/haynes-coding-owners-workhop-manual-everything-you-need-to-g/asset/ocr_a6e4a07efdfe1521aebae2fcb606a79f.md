# DO MORE WITH MODULES

# Bundled with Python

The 'sys' module we've just looked at is merely one of many modules that are provided in a regular Python installation. There are plenty of others to explore as well, so in this subsection we'll look at some of the most useful ones and show you how to work with them.

# 'os' module

As you may have gathered from the name, this lets your Python programs interface with the operating system (OS). One especially handy routine that it includes is .os system', which lets you execute a command – just like from the regular command line. For instance, let's say we want to clear the screen at the start of our program. Python provides no specific way to do this, as it's more of an operating system-specific job, so let's get the OS to do it instead.

But then we have a bit of a problem: different OSes use different commands to clear the screen. At the Windows command prompt we use 'cls', whereas in macOS and Linux the command is 'clear'. There's a solution, though! We can use 'sys.platform' to see which OS we're running on, and then execute the appropriate command:

# LISTING 98:

```
import sys, os

print("Clearing screen...")

if sys.platform == "win32":
    os.system("cls")
else:
    os.system("clear")

print("Done!")
```

Notice here on line 1 how we import multiple modules at the same time, by separating them with a comma. On line 5 we check to see if our Python code is being executed on Windows; if not, then it will probably be macOS or Linux, both of which use the 'clear'

command. (Python runs on other operating systems such as Amiga OS, but the vast majority of users run Windows, macOS or Linux.)

Here's another useful routine from the 'os' module: getting the size of the window in which the Python program is being executed. If your program does a lot of work on the screen, you may want to ensure that the command line window is big enough at the start, so that your output doesn't get messed up. The 'os.get_terminal_size' function returns a tuple of two numbers: the width of the screen in characters (i.e. how many columns of characters), and the height in lines.

# LISTING 99:

```
import os

width, height = os.get_terminal_size()

print("Window width:", width)
print("Window height:", height)
```

For a full list of 'os' functions, including routines for managing files, see the Python documentation at https://docs.python.org/3/library/os.html.

![](bbox=[0.51, 0.64, 0.94, 0.92])