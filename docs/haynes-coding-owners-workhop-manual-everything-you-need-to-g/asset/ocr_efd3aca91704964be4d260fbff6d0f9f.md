Can't we just use a single one like in line 1? Well, no. You see, the **single** equals sign always means an **assignment** – placing a number or text string into a variable.

If we used a single equals sign on line 3, it wouldn't be clear whether we're trying to perform an assignment (put the number 2 into 'a') or perform a comparison. Indeed, with a single equals sign, Python could think: ah, this 'if' line is checking to see if the assignment works. And Python will be unsure and show an error message.

# Our first code block

So whenever we perform a **comparison**, checking to see if the variable on the left matches the number or string on the right, we always use **two** equals signs. We end the 'if' line with a colon (:) character, which tells Python to get ready for a new bunch of code (aka a 'code block') that should only be run if the 'if' condition is true.

But we have to be careful: in order to tell Python which code belongs to this specific 'if' condition, we use indentation – moving the code slightly to the right. This makes it more readable for us, and makes it clear to

# Indentation: tabs vs spaces

We use four spaces to indent code in this book, as that's the style recommended by the developers of Python. But some coders prefer to use tabs instead, which are typically eight spaces wide in most text editors. If you'd much rather use tabs in your programs, that's fine, but the most important thing is to stay consistent! Don't try to mix combinations of tabs and spaces inside a single code block.

On a related note, coding style is a hotly debated issue not just across Python but many other programming languages. Should you use capital letters in variable names? Should you break up long comments across multiple lines? How long should lines of code be before they become unwieldy? For the official Python stance on these questions (and others), see the Style Guide for Python Code at www.python.org/dev/peps/pep-0008/. It covers a lot of topics we haven't looked at yet, but it's worth bookmarking for later reference.

Python which bits of code belong where. So on line 4, we precede our 'print' instruction with four spaces, and this line will only be run if 'a' contains the number 2.

On line 6, we have a separate 'print' instruction, but because this has not been indented with spaces, and isn't part of the code block belonging to the 'if', Python will always execute it. So try running the program – it will just display the text on line 6. Then edit line 1 so that 'a' starts off containing the number 2, and run it again: at this time the 'print' instruction in line 4 will be executed as well.

# Multiple comparisons

In the previous program we compared a variable with a numerical value, but it's also possible to compare strings as well. On top of that, we can put one 'if' code block inside another. Both of these features are demonstrated in Listing 17:

```
LISTING 17:
1 a = 2
2 name = "Bob"
3
4 if a == 2:
5     print("a is 2")
6         if name == "Bob":
7             print("And name is Bob")
```

Here's our first encounter with a 'nested if' – that is, an 'if' inside another 'if'. When we run this program, Python checks on line 4 whether the 'a' variable contains the number 2. All of the code underneath is indented, as a code block, to make it clear that it all belongs to the 'if' statement on line 4.

But look at what happens on line 6: we then introduce another 'if' statement, which compares the 'name' variable with the string 'Bob'. If that condition is true, we open a new code block that belongs to line 6's 'if', with another level of indentation – eight spaces instead of four. Then we print the message on line 7.

So look again at the indentation here: line 6's 'if' is already part of the code block that starts with line 4's 'if'. So if 'a' doesn't contain 2, Python won't even look at the following lines of indented code, and as there's nothing after that code, Python will end the program. If 'a' does contain 2, however, then the 'if' comparison on line 6 will be executed – and if that matches as well, both 'print'