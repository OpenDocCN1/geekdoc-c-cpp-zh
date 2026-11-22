
7

## INTEGERS, FLOATS, AND STRINGS

![](img/3b0a354c7b79ca72ad906e36596b24ff_208_0.png)

In this chapter, you'll learn the difference between expressions and statements, discover how to assign values to variables, and become familiar with the most common types of data in Python: integers, floats, and strings. In the process, you'll likely be surprised by how much programming you can accomplish using simple mathematical operations.

While working through this and the following chapters, I recommend running the code examples rather than just reading them. Typing in the commands will help you to remember them and reduce any apprehension you might feel about coding. I'll be using the console and text editor in Spyder for the examples in this primer. I suggest you do the same so that you can follow along. If you need a refresher on these tools, see Chapter 3 for the Jupyter Qt console and Chapter 4 for the Spyder IDE.

### Mathematical Expressions

In computer science, *expressions* are instructions that evaluate to a single value. The most familiar expressions are mathematical, such as 1 + 2, which evaluates to 3. Using Python, you can incorporate equations into your programs (and even use an interactive console as a calculator). To do so, you'll need to be familiar with the mathematical operators.

### Mathematical Operators

Symbols used to represent an action or process are called *operators*. These perform a function or manipulate values in some way. Common operators are the plus (+) and minus (-) signs, used for addition and subtraction, respectively. Table 7-1 lists some of the available mathematical operators in Python. Most of these should be familiar to you, with a few exceptions that we'll expand on next.

| Operator | Description | Example | Result |
| :--- | :--- | :--- | :--- |
| + | Addition | 5 + 3 | 8 |
| - | Subtraction | 5 - 3 | 2 |
| * | Multiplication | 5 * 3 | 15 |
| / | Division | 5/3 | 1.6666666666666667 |
| // | Division (floor or integer) | 5 // 3 | 1 |
| % | Modulus (remainder) | 5 % 3 | 2 |
| ** | Power | 5**3 | 125 |

Whereas the division operator (/) represents true division, _floor division_ (//) returns an integer with any fractional part ignored. Note that floor division will not round up. If the result is 1.99999, you'll still get 1 as the answer.

If you want only the fraction, or _remainder_, of the division operation, use the _modulo_ operator (%). The remainder may seem like a strange thing to separate out, but it can be useful. For example, you can use it to identify even and odd numbers. Enter the following code in a console:

```
In [1]: 4 % 2
Out[1]: 0
```

> **NOTE** The command for executing the code will depend on what tool you're using. For the Jupyter Qt console, this will be pressing ENTER (or SHIFT-ENTER if you're within indented code) on your keyboard.

In the previous example, dividing 4 by 2 using the modulo operator returned 0, meaning the operation resulted in no remainder and thus 4 is even. Other uses for modulo include instructing your program to do something every nth time and converting seconds to hours, minutes, and seconds.

The power, or _exponent_, operator also has a non-intuitive feature. Not only can you raise numbers to a power, you can also calculate the root by using a decimal value after the `**` operator. For example, to take the square root of 9, enter the following:

```
In [2]: 9**0.5
Out[2]: 3.0
```

To take the cube root of 27, enter:

```
In [3]: 27**(1/3)
Out[3]: 3.0
```

### The Assignment Operator

Using Python as a hand calculator is a bit like calling in an air strike on an ant. For programs to be truly useful, you need to store the output of expressions in a reusable manner. That's where assignment statements, assignment operators, and variables come in.

Whereas expressions evaluate to a single value, statements carry out some action. The assignment statement, for example, creates a new variable. Variables are just references to data stored in memory. In an assignment statement, the equal sign (=) is an assignment operator that assigns a value or expression to a variable (Figure 7-1). A simple example is my_name = 'Lee'.

![](img/3b0a354c7b79ca72ad906e36596b24ff_210_0.png)

Figure 7-1: Rudiments of an assignment statement

In assignment statements, the item to the left of the equal sign is the variable's name. This acts as a label for accessing information in memory. The item on the right is the variable's value. These values don't have to be numeric. Text data, lists of items, even images and music can be stored as variables.

Now that you know about assignment statements, let's use them to make our math expressions more persistent and purposeful by assigning the results to a variable. Because this is such a common programming task, Python helps you out by providing special augmented assignment operators, which we'll talk about next.

### Augmented Assignment Operators

For convenience, you can combine mathematical operators to form augmented assignment operators that let you perform two operations at the same time. Here's an example without an augmented operator:

```
In [4]: x = 5
In [5]: x = x + 5
In [6]: x
Out[6]: 10
```

Note that you can add a variable to itself, and entering the variable name in the console will display its value. In the text editor, you'll need to use print(x) to display the value to the screen.

With an augmented assignment operator (+=), you can add 5 to x without having to repeat x:

```
In [7]: x += 5
In [8]: x
Out[8]: 15
```

To make an augmented assignment operator, just add the mathematical operator (Table 7-1) before the equal sign (=). For example, to multiply x by 2, you could enter the following:

```
In [9]: x *= 2
In [10]: x
Out[10]: 30
```

Notice how, because you assign the result of each expression to the variable x, each expression can build on the one before.

### Precedence

Mathematical expressions in Python use familiar rules of precedence (Table 7-2). Expressions bounded by parentheses are always performed first, and operations within the same precedence level are evaluated left to right.

Table 7-2: Mathematical Precedence

| Level | Operator | Description |
|---|---|---|
| 1 (highest) | () | Parentheses |
| 2 | ** | Power |
| 3 | -n, +n | Negative and positive arguments |
| 4 | *, /, //, % | Multiplication, division, floor division, modulus |
| 5 | +, - | Addition and subtraction |

Here's an example of precedence in action. Follow along in your head and see if you get the same answer as Python:

```
In [11]: 10**2 + (6 - 2) / 2 ** 3
Out[11]: 106.0
```

The precedence level influences how you use whitespace within an expression. For example, the expression that follows will execute, but you might find it less readable than the previous version:

```
In [12]: 10 ** 2 + (6-2)/2**3
Out[12]: 106.0
```

You can find guidelines for improving the readability of expressions in PEP 8 (https://pep8.org/). Although there are some set rules—such as never use more than one space, always have the same amount of whitespace on both sides of a mathematical operator, and surround assignment (=) and augmented assignment operators (like +=) with a single space—you're mostly free to use your own judgement. If you have poor eyesight, you might prefer to use more whitespace than is recommended.

### The math Module

The Python standard library includes a math module that provides access to underlying C library functions. Functions are like mini-programs that perform some task or tasks. They hide the details of these programs from you so that you can write cleaner code.

To use a function, enter the function name followed by parentheses. Values or variables you enter in the parentheses will be input to the function. We look at functions in more detail in Chapter 11, including how to write our own custom versions.

Groups of related functions are often gathered into modules. The math module lets you efficiently perform common and useful mathematical calculations including working with factorials, quadratic equations, and trigonometric, exponential, and hyperbolic functions. It also includes constants including π and e. A subset of the available functions is listed in Table 7-3.

To use the math module, you first must import it using an import statement. Think of this as checking a book out of a library. As there are literally thousands of available modules, you don't want them all to load by default. This would be emptying all the bookshelves in a library onto your desk at once. Instead, you just take down books you need. Importing modules follows this principle with respect to your computer's memory.
