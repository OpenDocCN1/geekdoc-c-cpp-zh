Here is a list of commonly used escape sequences:

| Character | Escape Sequence |
|---|---|
| tab | \\t |
| double quote | \\" |
| single quote | \\' |
| backslash | \\\\ |

The rest can be found in python's online documentation.

Thus, one way to print out the following

```
Sam says, "Goodbye!"
```

is as follows:

```
print("Sam says, \\"Goodbye!\\"")
```

# Second Way to Denote a String Literal in Python

One way in which python differs from other languagues is that it provides two ways to specify string literals. In particular, instead of using double quotes to begin and end a string literal, one can use single quotes as well. Either is fine. Thus, the message above can be printed out more easily as follows:

```
print('Sam says, "Goodbye!"')
```

From the beginning of the statement, the python interpreter knows that the programmer is using single quotes to denote the start and end of the string literal, and can therefore treat the double quote it encounters as a double quote, instead of the end of the string.

# Automatic newlines between prints

Normally when we run IDLE, we are forced to see the results of a single line of code immediately. Most real computer programs however involve planning a sequence of instructions in advance, and then seeing the results of all of those instructions running, without having to type in each new instruction, one at a time, while the program is running.