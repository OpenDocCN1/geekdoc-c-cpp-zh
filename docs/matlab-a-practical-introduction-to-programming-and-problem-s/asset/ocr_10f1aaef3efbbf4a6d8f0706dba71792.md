of variables in the left side of an assignment statement should match the number of output arguments returned by the function.

+   - If arguments are passed to a function in the function call, do not replace these values by using input in the function itself.
+   - Functions that calculate and return value(s) will not normally also print them.
+   - Functions should not normally be longer than one page in length.
+   - Do not declare variables in the Command Window and then use them in a script, or vice versa.
+   - Pass all values to be used in functions to input arguments in the functions.
+   - When writing large programs with many functions, start with the main program script and use function stubs, filling in one function at a time while debugging.

| MATLAB Reserved Words | |
|---|---|
| global | persistent |

| MATLAB Functions and Commands | |
|---|---|
| echo | dbcont |
| dbstop | dbquit |

# Exercises

+   1. Write a function that will receive as an input argument a temperature in degrees Fahrenheit, and will return the temperature in both degrees Celsius and Kelvin. The conversion factors are C = (F - 32) * 5/9 and K = C + 273.15.
+   2. Write a function that will receive as an input argument a number of kilometers (K). The function will convert the kilometers to miles and to U.S. nautical miles, and return both results. The conversions are 1 K = 0.621 miles and 1 U.S. nautical mile = 1.852 K.
+   3. A vector can be represented by its rectangular coordinates x and y or by its polar coordinates r and theta. For positive values of x and y, the conversions from rectangular to polar coordinates in the range from 0 to 2 pi are r = sqrt(x^2 + y^2) and theta = arctan(y/x). The function for arctan is atan. Write a function recpol to receive as input arguments the rectangular coordinates and return the corresponding polar coordinates.
+   4. A vector can be represented by its rectangular coordinates x and y or by its polar coordinates r and theta. For positive values of x and y, the conversions from rectangular to polar coordinates in the range from 0 to 2 pi are r = sqrt(x^2 + y^2) and theta = arctan(y/x).