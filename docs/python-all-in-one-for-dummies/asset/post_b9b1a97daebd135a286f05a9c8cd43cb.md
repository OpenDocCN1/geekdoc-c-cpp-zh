
Python functions generally have the syntax:

```
variablename = function_name([param,param])
```

Because most functions return some value, you typically start by defining a variable to store what the function returns. Follow that with the = sign and the function name, followed by a pair of parentheses. Inside the parentheses you may pass zero or more values (called parameters) to the function.

For example, the abs() function accepts one number and returns the absolute value of that number. If you’re not a math nerd, this just means that if you pass it a negative number, it returns that same number as a positive number. If you pass it a positive number, it returns the same number you passed it. In other words, the abs() function simply converts negative numbers to positive numbers.

As an example, in Figure 1-1 (which you can try out for yourself hands-on in a Jupyter notebook, at the Python prompt, or in a .py file in VS Code), we created a variable named x and assigned it the value -4. Then we created a variable named y and assigned it the absolute value of x using the abs() function. Printing x shows its value, -4, which hasn’t changed. Printing y shows 4, the absolute value of x as returned by the abs() function.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_87_0.png)

FIGURE 1-1: Trying out the abs() function.

Even though a function always returns one value, some functions accept two or more values. For example, the round() function takes one number as its first argument. The second argument is the number of decimal places to which you want to round that number, for example, 2 for two decimal places. In the example in Figure 1-2, we created a variable, x, with a whole lot of digits after the decimal point. Then we created a variable named y to return the same number rounded to two decimal places. Then we printed both results.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_88_0.png)

FIGURE 1-2: Trying out the round() function.

Python has many built-in functions for working with numbers, as shown in Table 1-1. Some may not mean much to you if you're not into math in a big way, but don't let that intimidate you. If you don't understand what a function does, chances are it's not doing something relevant to the kind of work you do. But if you're curious, you can always search the web for python followed by the function name for more information. For a more extensive list, search for python 3 built-in functions.

## TABLE 1-1 Some Built-In Python Functions for Numbers

| Built-In Function | Purpose |
| :--- | :--- |
| abs(x) | Returns the absolute value of number x (converts negative numbers to positive). |
| bin(x) | Returns a string representing the value of x converted to binary. |
| float(x) | Converts a string or number x to the float data type. |
| format(x, y) | Returns x formatted according to the pattern specified in y. This older syntax has been replaced with f-strings in current Python versions. |
| hex(x) | Returns a string containing x converted to hexadecimal, prefixed with 0x. |
| int(x) | Converts x to the integer data type by truncating (not rounding) the decimal portion and any digits after it. |
| max(x, y, z, ...) | Takes any number of numeric arguments and returns whichever is the largest. |
| min(x, y, z, ...) | Takes any number of numeric arguments and returns whichever is the smallest. |
| oct(x) | Converts x to an octal number, prefixed with 0o to indicate octal. |
| round(x, y) | Rounds the number x to y number of decimal places. |
| str(x) | Converts the number x to the string data type. |
| type(x) | Returns a string indicating the data type of x. |

Figure 1-3 shows examples of proper Python syntax for using the built-in math functions.

```
: pi=3.141592653589793
x=-128
y=999.9999999999999
z=-999.999
print(int(x))
print(int((x)))
print(int(abs(x)))
print(int(abs(z)))
print(bin(x))
print(bin(x))
print(oct(x))
print(hex(x))
print(max(x,y,z))
print(min(x,y,z))
print(round(pi,x,y,z))
print(type(pi))
print(type(x))
print(type(str(x)))
print(type(str(z)))
999.9999
999
999
0b10000000
0o200
0xffffff80
-128
128
999.999
<class 'float'>
<class 'int'>
<class 'str'>
```

FIGURE 1-3: Playing around with built-in math functions at the Python prompt.

You can also nest functions — meaning that you can put functions inside functions. For example, when z = -999.999, the expression print(int(abs(z))) prints the integer portion of the absolute value of z, which is 999. The original number is converted to positive, and then the decimal point and everything to its right are chopped off.

## Still More Math Functions

In addition to the built-in functions covered so far, there are still others that you can import from the math module. If you need them in an app, put import math near the top of the .py file or Jupyter cell to make those functions available to the rest of the code. Or to use them at the command prompt, first enter the import math command.

One of the functions in the math module is the sqrt() function, which gets the square root of a number. Because it's part of the math module, you can't use it without importing the module first. For example, if you enter the following, you'll get an error because `sqrt()` isn't a built-in function:

```
print(sqrt(81))
```

Even if you do two commands like the following, you'll still get an error because you're treating `sqrt()` as a built-in function:

```
import math
print(sqrt(81))
```

To use a function from a module, you have to import the module *and* precede the function name with the module name and a dot. So let's say you have some value, x, and you want the square root. You have to import the math module and use `math.sqrt(x)` to get the correct answer, as shown in Figure 1-4. Entering that command shows 9.0 as the result, which is indeed the square root of 81.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_90_0.png)

FIGURE 1-4: Using the `sqrt()` function from the math module.

The `math` module offers a lot of trigonometric and hyperbolic functions, powers and logarithms, angular conversions, and constants such as `pi` and `e`. We don't delve into all of them because advanced math isn't relevant to most people. You can check them all out anytime by searching the web for `python 3 math module functions`. Table 1-2 offers examples that may prove useful in your own work.

The constants `pi`, `e`, and `tau` aren't typical functions into which you pass a value. That's why the parentheses are empty, as in `tau()`. Each is a constant that always returns the same value. You can assign the value returned by any constant to a variable of your choosing. Figure 1-5 shows some examples of using constants from the `math` module.

## TABLE 1-2 Some Functions from the Python Math Module

| Built-in Function | Purpose |
|---|---|
| math.acos(x) | Returns the arccosine of x in radians |
| math.atan(x) | Returns the arctangent of x, in radians |
| math.atan2(y, x) | Returns the arc tangent of y divided by x in radians |
| math.ceil(x) | Returns the ceiling of x, the smallest integer greater than or equal to x |
| math.cos(x) | Returns the cosine of x radians |
| math.degrees(x) | Converts angle x from radians to degrees |
| math.e | Returns the mathematical constant e (2.718281 ...) |
| math.exp(x) | Returns e raised to the power x, where e is the base of natural logarithms |
| math.factorial(x) | Returns the factorial of x |
| math.floor(x) | Returns the floor of x, the largest integer less than or equal to x |
| math.isnan(x) | Returns True if x is not a number; otherwise returns False. More specifically, this function returns True if x contains NaN, a special value in Python used as a placeholder for numeric variables that don't contain a number. |
| math.log(x, y) | Returns the logarithm of x to base y |
| math.log2(x) | Returns the base-2 logarithm of x |
| math.pi | Returns the mathematical constant pi (3.141593 ...) |
| math.pow(x, y) | Returns x raised to the power y |
| math.radians(x) | Converts angle x from degrees to radians |
| math.sin(x) | Returns the sine of x, (when x is expressed in radians) |
| math.sqrt(x) | Returns the square root of x |
| math.tan(x) | Returns the tangent of x radians |
| math.tau() | Returns the mathematical constant tau (6.283185 ...) |
