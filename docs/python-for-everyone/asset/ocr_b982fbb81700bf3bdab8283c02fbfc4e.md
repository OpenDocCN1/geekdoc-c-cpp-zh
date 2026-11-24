# Syntax 1.1 print Statement

```
Syntax print()
print(value1, value2, ..., valuen)

All arguments are optional. If no arguments are given, a blank line is printed.

print("The answer is ", 6 + 7, "!")

The values to be printed, one after the other, separated by a blank space.
```

A function is called by specifying the function name and its arguments.

To use, or call, a function in Python, you need to specify

1. The name of the function you want to use (in this case, print).
2. Any values the function needs to carry out its task (in this case, "Hello, World!").

The technical term for such a value is an argument. Arguments are enclosed in parentheses with multiple arguments separated by commas. The number of arguments required depends on the function.

A sequence of characters enclosed in quotation marks

```
"Hello, World!"
```

A string is a sequence of characters enclosed in a pair of single or double quotation marks.

is called a string. You must enclose the contents of the string inside quotation marks to make it clear that you literally mean "Hello, World!". There is a reason for this requirement. Suppose you need to work with the word print. By enclosing it in quotation marks, it is clear that "print" means the sequence of characters p r i n t, not the function named print. The rule is simply that you must enclose all text strings in a pair of either single or double quotation marks.

You can also print numeric values. For example, the statement

```
print(3 + 4)
```

evaluates the expression 3 + 4 and displays the number 7. You can pass multiple values to the function. For example,

```
print("The answer is ", 6 * 7)
```

displays The answer is 42. Each value passed to the print function will be displayed, one after the other in the order they are given and separated by a blank space. By default, the print function starts a new line after its arguments are printed. For example,

```
print("Hello")
print("World")
```

prints two lines of text:

```
Hello
World
```

If no arguments are given to the print function, it starts a new line. This is similar to pressing the "Enter" key in a text editor.