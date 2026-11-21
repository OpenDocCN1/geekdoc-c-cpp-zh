
## 6.5.5 Code Cells and Publishing Code

Function stubs allow one to develop code and debug code one function at a time. Similarly, within scripts, one can accomplish this by breaking the code into sections, called *code cells*. With code cells, you can run one cell at a time and you can also publish the code in an HTML format with plots embedded and with formatted equations.

To break code into cells, create comment lines that begin with two % symbols; these become the cell titles. For example, a script from Chapter 3 that plots sin and cos(x) has been modified to have two cells: one that creates vectors for sin(x) and cos(x) and plots them, and a second that adds a legend, title, and axis labels to the plot.

```
sinmcosCells.m
% This script plots sin(x) and cos(x) in the same Figure
% Window for values of x ranging from 0 to 2pi
%% Create vectors and plot
clf
x = 0: 2*pi/40: 2*pi;
y = sin(x);
plot(x,y,'ro')
hold on
y = cos(x);
plot(x,y,'b+')
%% Add legends, axis labels, and title
legend('sin', 'cos')
xlabel('x')
ylabel('sin(x) or cos(x)')
title('sin and cos on one graph')
```

When viewing this script in the Editor, the individual cells can be chosen by clicking the mouse anywhere within the cell. This will highlight the cell with a background color. Then, from the Editor tab, you can choose “Run Section” to run just that one code cell and remain within that cell, or you can choose “Run and Advance” to run that code cell and then advance to the next.

By choosing the “Publish” tab and then “Publish”, the code is published by default in HTML document. For the *sinmcosCells* script, this creates a document in which there is a table of contents (consisting of the two cell titles), the first code block which plots, followed by the actual plot, and then the second code block that annotates the Figure Window, followed by the modified plot.

## Explore Other Interesting Features

- From the Command Window, type help debug to find out more about the debugging, and help dbstop, in particular, to find out more options for stopping code. Breakpoints can be set at specified locations in a file, only when certain condition(s) apply, and when errors occur.
- Investigate the dbstatus function.
- Explore the use of the functions mlock and munlock to block functions from being cleared using clear.
- It is also possible to create code cells in functions. Investigate this.

## Summary

### Common Pitfalls

- Not matching up arguments in a function call with the input arguments in a function header.
- Not having enough variables in an assignment statement to store all of the values returned by a function through the output arguments.
- Attempting to call a function that does not return a value from an assignment statement or from an output statement.
- Not using the same name for the function and the file in which it is stored.
- Not thoroughly testing functions for all possible inputs and outputs.
- Forgetting that persistent variables are updated every time the function in which they are declared is called - whether from a script or from the Command Window.

### Programming Style Guidelines

- If a function is calculating one or more values, return these value(s) from the function by assigning them to output variable(s).
- Give the function and the file in which it is stored the same name.
- Function headers and function calls must correspond. The number of arguments passed to a function must be the same as the number of input arguments in the function header. If the function returns values, the number of variables in the left side of an assignment statement should match the number of output arguments returned by the function.
- If arguments are passed to a function in the function call, do not replace these values by using input or an assignment in the function itself.
- Functions that calculate and return value(s) will not normally also print them.
- Functions should not normally be longer than one page.
- Do not declare variables in the Command Window and then use them in a script, or vice versa.
- Pass all values to be used in functions to input arguments in the functions.
- When writing large programs with many functions, start with the main program script and use function stubs, filling in one function at a time while debugging.

| MATLAB Reserved Words |
|---|
| global | persistent |

| MATLAB Functions and Commands |
|---|
| echo | dbquit |
| dbstop | dbstep |
| dbcont | |

| MATLAB Operator |
|---|
| > path for subfunction | %% code cell title |

## Exercises

1. Write a function that will receive as an input argument a number of kilometers (K). The function will convert the kilometers to miles and to US nautical miles, and return both results. The conversions are 1K = 0.621 miles and 1 US nautical mile = 1.852 K.

2. A vector can be represented by its rectangular coordinates x and y, or by its polar coordinates r and θ. For positive values of x and y, the conversions from rectangular to polar coordinates in the range from 0 to 2π are r = √(x² + y²) and θ = arctan(y/x). The function for arctan is atan. Write a function reciprocal to receive as input arguments the rectangular coordinates and return the corresponding polar coordinates.

3. Write a function to calculate the volume and surface area of a hollow cylinder. It receives as input arguments the radius of the cylinder base and the height of the cylinder. The volume is given by π r² h and the surface area is 2 π r h.

Satellite navigation systems have become ubiquitous. Navigation systems based in space such as the Global Positioning System (GPS) can send data to handheld personal devices. The coordinate systems that are used to represent locations present this data in several formats.

4. The geographic coordinate system is used to represent any location on Earth as a combination of latitude and longitude values. These values are angles that can be written in the decimal degrees (DD) form or the degrees, minutes, seconds (DMS) form just like time. For example, 24.5° is equivalent to 24°30'0". Write a script that will prompt the user for an angle in DD form and will print in sentence format the same angle in DMS form. The script should error-check for invalid user input. The angle conversion is to be done by calling a separate function in the script.

5. Write a function that prints the area and circumference of a circle for a given radius. Only the radius is passed to the function. The function does not return any values. The area is given by \(\pi r^2\) and the circumference is \(2 \pi r\).

6. Write a function that will receive an integer n and a character as input arguments, and will print the character n times.

7. Write a function that will receive a matrix as an input argument and print it in a table format.

8. Write a function that receives a matrix as an input argument and prints a random row from the matrix.

9. Write a function that receives a count as an input argument, and prints the value of the count in a sentence that would read "It happened 1 time." if the value of the count is 1 or "It happened xx times." if the value of count (xx) is greater than 1.

10. Write a function that receives an x vector, a minimum value, and a maximum value, and plots sin(x) from the specified minimum to the specified maximum.

11. Write a function that will print an explanation of temperature conversions. The function does not receive any input arguments; it simply prints.

12. Write a function that prompts the user for a value of an integer n and returns the value of n. No input arguments are passed to this function. Error-check to make sure that an integer is entered.

13. Write a function that prompts the user for a value of an integer n and returns a vector of values from 1 to n. The function should error-check to make sure that the user enters an integer. No input arguments are passed to this function.

14. Write a script that will ask the user to choose his or her favorite science class, and print a message regarding that course. It will call a function to display a menu of choices (using the menu function); this function will error-check to make sure that the user pushes one of the buttons. The function will return the number corresponding to the user's choice. The script will then print a message.

15. Write a script that will prompt the user for the original and final lengths of a thin rod of material as it is stretched or compressed, and calculates the strain as:

\(\Delta x / x_0\)

where \(\Delta x\) is the change in the length (\(x_f - x_0\)). \(x_f\) is the final length, and \(x_0\) is the original length. The script loops to read the original and final lengths, and for each set calls a function that calculates the strain, and then calls a function that prints the result.
