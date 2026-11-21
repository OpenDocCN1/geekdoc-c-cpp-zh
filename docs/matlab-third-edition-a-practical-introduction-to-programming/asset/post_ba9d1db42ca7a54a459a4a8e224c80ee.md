
identifier is passed to this function it writes to the file; otherwise, if no arguments are passed it writes to the screen. The function tempcon calls a subfunction that converts one temperature in degrees F to C using the formula: C = (F - 32) * 5/9. Here is an example of executing the script; in this case, the user chooses the Screen button:

```
>> ftocmenu
32F is 0.0C
42F is 5.6C
52F is 11.1C
62F is 16.7C
```

```
ftocmenu.m
choice = menu('Choose output mode','Screen','File');
if choice == 2
fid = fopen('yourfilename.dat','w');
tempcon(fid)
fclose(fid);
else
tempcon
end
```

Write the function tempcon and its subfunction.

- 17. Write a function that will receive the radius r of a sphere. It will calculate and return the volume of the sphere (4/3 * π * r³). If the function call expects two output arguments, the function will also return the surface area of the sphere (4 * π * r²).

- 18. A basic unit of data storage is the byte (B). One B is equivalent to eight bits. A nibble is equivalent to four bits. Write a function that will receive the number of bytes and will return the number of bits. If two output arguments are expected, it will also return the number of nibbles.

- 19. In quantum mechanics, Planck's constant, written as h, is defined as h = 6.626 * 10⁻³⁴ joule-seconds. The Dirac constant hbar is given in terms of Planck's constant: hbar = h / 2π. Write a function planck that will return Planck's constant. If two output arguments are expected, it will also return the Dirac constant.

- 20. Most lap swimming pools have lanes that are either 25 yards long or 25 meters long; there's not much of a difference. A function 'conversions' is to be written to help swimmers calculate how far they swam. The function receives as input the number of yards. It calculates and returns the equivalent number of meters, and, if (and only if) two output arguments are expected, it also returns the equivalent number of miles. The relevant conversion factors are:
- 1 meter = 1.0936133 yards
- 1 mile = 1760 yards

- 21. Write a function `unwind` that will receive a matrix as an input argument. It will return row vector created columnwise from the elements in the matrix. If the number of expected output arguments is two, it will also return this as a column vector.

- 22. The built-in function **date** returns a string containing the day, month, and year. Write a function (using the `date` function) that will always return the current day. If the function call expects two output arguments, it will also return the month. If the function call expects three output arguments, it will also return the year.

- 23. Write a function that will receive a variable number of input arguments: the length and width of a rectangle, and possibly also the height of a box that has this rectangle as its base. The function should return the rectangle area if just the length and width are passed, or also the volume if the height is also passed.

- 24. Write a function to calculate the volume of a cone. The volume V is V = AH where A is the area of the circular base (A = $\pi r^2$ where r is the radius) and H is the height. Use a nested function to calculate A.

- 25. The two real roots of a quadratic equation ax$^2$ + bx + c = 0 (where a is nonzero) are given by

$$ \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} $$

where the discriminant D = b$^2$ - 4ac. Write a function to calculate and return the roots of a quadratic equation. Pass the values of a, b, and c to the function. Use a nested function to calculate the discriminant.

- 26. A recursive definition of $a^n$ where a is an integer and n is a non-negative integer follows:

$a^n = 1 \quad \text{if } n = 0\\
= a * a^{n-1} \quad \text{if } n > 0$

Write a recursive function called `mypower`, which receives a and n and returns the value of $a^n$ by implementing the previous definition. Note that the program should not use ^ operator anywhere; this is to be done recursively instead! Test the function.

- 27. What does this function do?

```
function outvar = mystery(x,y)
if y == 1
outvar = x;
else
outvar = x + mystery(x,y-1);
end
```

Give one word to describe what this function does with its two arguments.

The Fibonacci numbers is a sequence of numbers 0, 1, 1, 2, 3, 5, 8, 13, 21, 34... The sequence starts with 0 and 1. All other Fibonacci numbers are obtained by adding the previous two Fibonacci numbers. The higher up in the sequence that you go, the closer the fraction of one Fibonacci number divided by the previous you go to the golden ratio. The Fibonacci numbers can be seen in an astonishing number of examples in nature, for example, the arrangement of petals on a sunflower.

- 28. The Fibonacci numbers is a sequence of numbers F_i:

```
0 1 1 2 3 5 8 13 21 34 ...
```

where F_0 is 0, F_1 is 1, F_2 is 1, F_3 is 2, and so on. A recursive definition is:

```
F_0 = 0
F_1 = 1
F_n = F_{n-2} + F_{n-1} if n > 1
```

Write a recursive function to implement this definition. The function will receive one integer argument n, and it will return one integer value that is the n^{th} Fibonacci number. Note that in this definition there is one general case but two base cases. Then, test the function by printing the first 20 Fibonacci numbers.

- 29. Use fgets to read strings from a file and recursively print them backwards.

- 30. Combinatorial coefficients can be defined recursively as follows:

```
C(n,m) = 1 if m = 0 or m = n
C(n,m) = C(n-1, m-1) + C(n-1, m) otherwise
```

Write a recursive function to implement this definition.

## Advanced Plotting Techniques

| histogram | animation | object-oriented |
|---|---|---|
| stem plot | plot properties | programming |
| pie chart | object | parent/children |
| area plot | object handle | core objects |
| bin | graphics primitives | text box |

- 11.1 Plot Functions ......... 347
- 11.2 Animation .............. 354
- 11.3 3D Plots ............... 355
- 11.4 Customizing Plots ...... 359
- 11.5 Handle Graphics and Plot Properties ... 360
- 11.6 Plot Applications ...... 372
- 11.7 Saving and Printing Plots ............ 377

In Chapter 3, we introduced the use of the function plot in the MATLAB® software to get simple, two-dimensional (2D) plots of x and y points represented by two vectors, x and y. We have also seen some functions that allow customization of these plots. In this chapter we will explore other types of plots, ways of customizing plots, and some applications that combine plotting with functions and file input. Additionally, animation, three-dimensional (3D) plots, and graphics properties will be introduced.

In the latest versions of MATLAB, the PLOTS tab can be used to very easily create advanced plots. The method is to create the variables in which the data are stored and then select the PLOTS tab. The plot functions that can be used are then highlighted; simply clicking the mouse on one will plot the data using that function and open the Figure Window with that plot. For example, by creating x and y variables, and highlighting them in the Workspace Window, the 2D plot types will become visible. If, instead, x, y, and z variables are highlighted, the 3D plot types will become available. These are extremely fast methods for users to create plots in MATLAB. However, as this text focuses on programming concepts, the programmatic methodologies will be explained in this chapter.

### 11.1 PLOT FUNCTIONS

So far, we have used plot to create 2D plots and bar to create bar charts. We have seen how to clear the Figure Window using clf, and how to create and number Figure Windows using figure. Labeling plots has been accomplished using xlabel, ylabel, title, and legend, and we have also seen how to customize the strings passed to these functions using sprintf. The axis function changes the axes from the defaults that would be taken from the data in the x and y vectors to the values specified. Finally, the grid and hold toggle functions print grids or not, or lock the current graph in the Figure Window so that the next plot will be superimposed.

Another function that is very useful with all types of plots is subplot, which creates a matrix of plots in the current Figure Window, as we have seen in Chapter 5. The sprintf function is used frequently to create customized axis labels and titles within the matrix of plots.

The plot function uses linear scales for both the x and y axes. There are several functions that instead use logarithmic scales for one or both axes: the function loglog uses logarithmic scales for both the x and y axes, the function semilogy uses a linear scale for the x-axis and a logarithmic scale for the y-axis, and the function semilogx uses a logarithmic scale for the x-axis and a linear scale for the y-axis. The following example uses subplot to show the difference, for example, between using the plot and semilogy functions, as seen in Figure 11.1.

```
>> subplot(1,2,1)
>> plot(logspace(1,10))
>> title('plot')
>> subplot(1,2,2)
>> semilogy(logspace(1,10))
>> title('semilogy')
```

QUICK QUESTION!

What are some different options for plotting more than one graph? Answer: There are several methods, depending on whether you want them in one Figure Window superimposed (using hold on), in a matrix in one Figure Window (using subplot), or in multiple Figure Windows (using figure(n)).

Besides plot and bar, there are many other plot types, such as histograms, stem plots, pie charts, and area plots, as well as other functions that customize graphs. Described in this section are some of the other plotting functions. The functions bar, barh, area, and stem essentially display the same data as the plot function, but in different forms. The bar function draws a bar chart (as we have seen before), barh draws a horizontal bar chart, area draws the plot as a continuous curve and fills in under the curve that is created, and stem draws a stem plot.
