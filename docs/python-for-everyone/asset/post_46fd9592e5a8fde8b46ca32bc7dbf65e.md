

| Function | Returns |
|---|---|
| sqrt(x) | The square root of x. (x >= 0) |
| trunc(x) | Truncates floating-point value x to an integer. |
| cos(x) | The cosine of x in radians. |
| sin(x) | The sine of x in radians. |
| tan(x) | The tangent of x in radians. |
| exp(x) | e^x |
| degrees(x) | Convert x radians to degrees (i.e., returns x * 180/pi) |
| radians(x) | Convert x degrees to radians (i.e., returns x * pi/180) |
| log(x) | The natural logarithm of x (to base e) |
| log(x, base) | The logarithm of x to the given base. |

Table 5 shows additional functions defined in the math module.

While most functions are defined in a module, a small number of functions (such as print and the functions introduced in the preceding section) can be used without importing any module. These functions are called built-in functions because they are defined as part of the language itself and can be used directly in your programs.

| Mathematical Expression | Python Expression | Comments |
|---|---|---|
| (x + y) / 2 | (x + y) / 2 | The parentheses are required; x + y / 2 computes x + y/2. |
| xy / 2 | x * y / 2 | Parentheses are not required; operators with the same precedence are evaluated left to right. |
| (1 + r/100)^n | (1 + r / 100) ** n | The parentheses are required. |
| sqrt(a^2 + b^2) | sqrt(a ** 2 + b ** 2) | You must import the sqrt function from the math module. |
| pi | pi | pi is a constant declared in the math module. |

![](img/750b92790cdabe8df976962ba8bc905d_65_0.png)

- 8. A bank account earns interest once per year. In Python, how do you compute the interest earned in the first year? Assume variables percent and balance both contain floating-point values.
- 9. In Python, how do you compute the side length of a square whose area is stored in the variable area?

- 10. The volume of a sphere is given by

  \( V = \frac{4}{3}\pi r^3 \)

  If the radius is given by a variable radius that contains a floating-point value, write a Python expression for the volume.

- 11. What is the value of 1729 // 10 and 1729 % 10?

- 12. If n is a positive number, what is (n // 10) % 10?

**Practice It** Now you can try these exercises at the end of the chapter: R2.3, R2.5, P2.4, P2.5.

## Common Error 2.2

### Roundoff Errors

Roundoff errors are a fact of life when calculating with floating-point numbers. You probably have encountered that phenomenon yourself with manual calculations. If you calculate 1 / 3 to two decimal places, you get 0.33. Multiplying again by 3, you obtain 0.99, not 1.00.

In the processor hardware, numbers are represented in the binary number system, using only digits 0 and 1. As with decimal numbers, you can get roundoff errors when binary digits are lost. They just may crop up at different places than you might expect.

Here is an example.

```
price = 4.35
quantity = 100
total = price * quantity   # Should be 100 * 4.35 = 435
print(total)               # Prints 434.99999999999994
```

In the binary system, there is no exact representation for 4.35, just as there is no exact representation for 1/3 in the decimal system. The representation used by the computer is just a little less than 4.35, so 100 times that value is just a little less than 435.

You can deal with roundoff errors by rounding to the nearest integer or by displaying a fixed number of digits after the decimal separator (see Section 2.5.3).

## Common Error 2.3

### Unbalanced Parentheses

Consider the expression

```
((a + b) * t / 2 * (1 - t)
```

What is wrong with it? Count the parentheses. There are three ( and two ). The parentheses are *unbalanced*. This kind of typing error is very common with complicated expressions.

Now consider this expression.

```
((a + b) * t) / (2 * (1 - t)
```

This expression has three ( and three ), but it still is not correct. In the middle of the expression,

```
(a + b) * t) / (2 * (1 - t)
↑
```

there is only 1 ( but two ), which is an error. At any point in an expression, the count of ( must be greater than or equal to the count of ), and at the end of the expression the two counts must be the same.

Here is a simple trick to make the counting easier without using pencil and paper. It is difficult for the brain to keep two counts simultaneously. Keep only one count when scanning the expression. Start with 1 at the first opening parenthesis, add 1 whenever you see an opening parenthesis, and subtract one whenever you see a closing parenthesis. Say the numbers aloud as you scan the expression. If the count ever drops below zero, or is not zero at the end, the parentheses are unbalanced. For example, when scanning the previous expression, you would mutter

```
(a + b) * t) / (2 * (1 - t)
1   0  -1
```

and you would find the error.

## Programming Tip 2.3

### Use Spaces in Expressions

![](img/750b92790cdabe8df976962ba8bc905d_67_0.png)

It is easier to read

```
x1 = (-b + sqrt(b ** 2 - 4 * a * c)) / (2 * a)
```

than

```
x1=(-b+sqrt(b**2-4*a*c))/(2*a)
```

Simply put spaces around all operators (+ - * / %, and so on). However, don't put a space after a unary minus: a - used to negate a single quantity, such as -b. That way, it can be easily distinguished from a binary minus, as in a - b.

It is customary not to put a space after a function name. That is, write sqrt(x) and not sqrt (x).

## Special Topic 2.1

### Other Ways to Import Modules

![](img/750b92790cdabe8df976962ba8bc905d_67_1.png)

Python provides several different ways to import functions from a module into your program. You can import multiple functions from the same module like this:

```
from math import sqrt, sin, cos
```

You can also import the entire contents of a module into your program:

```
from math import *
```

Alternatively, you can import the module with the statement

```
import math
```

With this form of the import statement, you need to add the module name and a period before each function call, like this:

```
y = math.sqrt(x)
```

Some programmers prefer this style because it makes it very explicit to which module a particular function belongs.

## Special Topic 2.2

### Combining Assignment and Arithmetic

![](img/750b92790cdabe8df976962ba8bc905d_67_2.png)

In Python, you can combine arithmetic and assignment. For example, the instruction

```
total += cans
```

is a shortcut for

```
total = total + cans
```

Similarly,

```
total *= 2
```

is another way of writing

total = total + 2

Many programmers find this a convenient shortcut especially when incrementing or decrementing by 1:

count += 1

If you like it, go ahead and use it in your own code. For simplicity, we won't use it in this book.

## Special Topic 2.3

### Line Joining

![](img/750b92790cdabe8df976962ba8bc905d_68_0.png)

If you have an expression that is too long to fit on a single line, you can continue it on another line provided the line break occurs inside parentheses. For example,

```
x1 = ((-b + sqrt(b ** 2 - 4 * a * c)) / (2 * a)) # Ok
```

However, if you omit the outer most parentheses, you get an error:

```
x1 = -b + sqrt(b ** 2 - 4 * a * c) / (2 * a) # Error
```

The first line is a complete statement, which the Python interpreter processes. The next line, / (2 * a), makes no sense by itself.

There is a second form of joining long lines. If the last character of a line is a backslash, the line is joined with the one following it:

```
x1 = (-b + sqrt(b ** 2 - 4 * a * c)) \
/ (2 * a)) # Ok
```

You must be very careful not to put any spaces or tabs after the backslash. In this book, we only use the first form of line joining.

## 2.3 Problem Solving: First Do It By Hand

In the preceding section, you learned how to express computations in Python. When you are asked to write a program for solving a problem, you may naturally think about the Python syntax for the computations. However, before you start programming, you should first take a very important step: carry out the computations by hand. If you can't compute a solution yourself, it's unlikely that you'll be able to write a program that automates the computation.

To illustrate the use of hand calculations, consider the following problem: A row of black and white tiles needs to be placed along a wall. For aesthetic reasons, the architect has specified that the first and last tile shall be black.

Your task is to compute the number of tiles needed and the gap at each end, given the space available and the width of each tile.

![](img/750b92790cdabe8df976962ba8bc905d_68_1.png)

