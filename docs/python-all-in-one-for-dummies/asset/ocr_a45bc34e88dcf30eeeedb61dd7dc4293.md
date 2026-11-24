usual way in Jupyter or VS Code (if you're using a .py file in VS Code). When the code executes, you should see the output, which is just the word Hello, as shown in Figure 5-1.

```
: def hello():
    print('Hello')
hello()
Hello
```

FIGURE 5-1: Writing, and calling, a simple function named hello().

# # Commenting a Function

Comments are always optional in code. But it's customary to make the first line under the def statement a docstring (text enclosed in triple quotation marks) that describes what the function does. It's also common to put a comment, preceded by a # sign, to the right of the parentheses in the first line. Because they're just comments, they don't have any effect on what the code does. Comments are just notes to yourself or to programming team members describing what the code is about. Figure 5-2 shows an example of a couple of comments added to our tiny hello() function in the VS Code editor. The first comment, #Practice function, is next to the function name. The next comment is a docstring enclosed in triple quotation marks.

```
◆ hello.py -->
1 def hello(): # Practice function
2     """ A docstring describing the function """
3
4         print("Hello, world!")
```

FIGURE 5-2: A sample function with a couple of comments added.

# # Passing Information to a Function

You can pass information to a function for it to work on. To do so, enter a parameter name in the def statement for each piece of information you'll be passing to the function. You can use any name for the parameter, as long as it starts with a letter or underscore, followed by a letter, an underscore, or a number. The name should not contain spaces or punctuation. (Parameter names and variable names follow the same rules.) Ideally, the parameter should describe what's being passed in, for code readability, but you can use generic names like x and y, if you prefer.