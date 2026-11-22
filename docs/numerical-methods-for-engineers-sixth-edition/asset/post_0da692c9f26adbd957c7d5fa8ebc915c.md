
of A. This is actually solved as the set of equations A*X=B, a common engineering calculation.

For example, if c is a column vector with values 0.1, 1.0, and 10, the solution of A * x = c, where A has been set above, can be obtained by typing

```
c = [ 0.1 1.0 10 ];
```

```
x = A \ c
```

Try that.

## 3. Use of Built-In Functions

MATLAB and its Toolboxes have a rich collection of built-in functions. You can use on-line help to find out more about them. One of their important properties is that they will operate directly on vector and matrix quantities. For example, try

```
log(A)
```

and you will see that the natural logarithm function is applied in array style, element by element, to the matrix A. Most functions, like sqrt, abs, sin, acos, tanh, exp, operate in array fashion. Certain functions, like exponential and square root, have matrix definitions also. MATLAB will evaluate the matrix version when the letter m is appended to the function name. Try

```
sqrtm(A)
```

A common use of functions is to evaluate a formula for a series of arguments. Create a column vector t that contains values from 0 to 100 in steps of 5,

```
t = [ 0 : 5 : 100 ];
```

Check the number of items in the t array with the Length function,

```
length(t)
```

Now, say that you want to evaluate a formula y = f(t), where the formula is computed for each value of the t array, and the result is assigned to a corresponding position in the y array. For example,

```
y = t .^ 0.34 - log10(t) + 1 ./ t
```

Done! [Note the use of the array operators adjacent decimal points.] This is similar to creating a column of the t values on a spreadsheet and copying a formula down an adjacent column to evaluate y values.

## 4. Graphics

MATLAB's graphics capabilities have similarities to those of a spreadsheet program. Graphs can be created quickly and conveniently; however, there is not much flexibility to customize them.

For example, to create a graph of the t, y arrays from the data above, enter

```
plot(t, y)
```

That's it! You can customize the graph a bit with commands like the following:

```
title('Plot of y versus t')
xlabel('Values of t')
ylabel('Values of y')
grid
```

The graph appears in a separate window and can be printed or transferred via the clipboard (PCs with Windows or Macs) to other programs.

There are other features of graphics that are useful, for example, plotting objects instead of lines, families of curves, plotting on the complex plane, multiple graphs windows, log-log or semilog plots, three-dimensional mesh plots, and contour plots.

## 5. Polynomials

There are many MATLAB functions that allow you to operate on arrays as if their entries were coefficients or roots of polynomial equations. For example, enter

```
c = [ 1 1 1 1 ]
```

and then

```
r = roots(c)
```

and the roots of the polynomial x^3 + x^2 + x + 1 = 0 should be printed and are also stored in the r array. The polynomial coefficients can be computed from the roots with the poly function,

```
poly(r)
```

and a polynomial can be evaluated for a given value of x. For example,

```
polyval(c, 1.32)
```

If another polynomial, 2x^2 - 0.4x - 1, is represented by the array d,

```
d = [ 2 -0.4 -1 ]
```

the two polynomials can be multiplied symbolically with the convolution function, conv, to yield the coefficients of the product polynomial,

```
cd = conv(c,d)
```

The deconvolution function, deconv, can be used to divide one polynomial into another, for example,

```
[ q, r ] = deconv(c,d)
```

The q result is the quotient, and the r result is the remainder.

There are other polynomial functions that may become useful to you, such as the residue function for partial fraction expansion.

## 6. Statistical Analysis

The Statistics Toolbox contains many features for statistical analysis; however, common statistical calculations can be performed with MATLAB's basic function set. You can generate a series of (pseudo)random numbers with the rand function. Either a uniform or normal distribution is available:

```
rand('normal')
n = 0 : 5 : 1000 ;
```

(Did you forget the : !!!)

```
num = rand(size(n)) ;
```

You probably understand why using the semicolon at the end of the commands above is important, especially if you neglected to do so.

If you would like to see a plot of noise, try

```
plot(num)
```

These are supposed to be normally distributed numbers with a mean of zero and variance (and standard deviation) of one. Check by

```
mean(num)
```

and

```
std(num)
```

No one is perfect! You can find minimum and maximum values,

```
min(num)
max(num)
```

There is a convenient function for plotting a histogram of the data:

```
hist(num,20)
```

where 20 is the number of bins.

If you would like to fit a polynomial to some data by least squares, you can use the polyfit function. Try the following example:

```
t = 0 : 5
y = [ -0.45 0.56 2.34 5.6 9.45 24.59 ]
coef = polyfit( t, y, 3 )
```

The values in coef are the fitted polynomial coefficients. To generate the computed value of y,

```
yc = polyval( coef,t )
```

and to plot the data versus the fitted curve,

```
plot( t,yc,t,y,'o' )
```

The plot of the continuous curve is piecewise linear; therefore, it does not look very smooth. Improve this as follows:

```
t1 = [ 0 : 0.05 : 5 ] ;
yc = polyval( coef, t1)
plot(t1, yc, t, y, 'o')
```

## 7. This and That

There are many, many other features to MATLAB. Some of these you will find useful; perhaps others you will never use. We encourage you to explore and experiment.

To save a copy of your session, MATLAB has a useful capability called diary. You issue the command

```
`diary problem1`
```

and MATLAB opens a disk file in which it stores all the subsequent commands and results (not graphs) of your session. You can turn the diary feature off:

```
`diary off`
```

and back on with the same file:

```
`diary on`
```

After you leave MATLAB, the diary file is available to you. It is common to use an editor or word processor to clean up the diary file (getting rid of all those errors you made before anyone can see them!) and then print the file to obtain a hard copy of the important parts of your work session, for example, key numerical results.

Exit MATLAB with the quit or exit commands. It is possible to save the current state of your work with the save command. It is also possible to reload that state with the load command.

## Getting Started with Mathcad

Mathcad has a unique way to handle equations, numbers, text, and graphs. It works like a scratch pad and pencil. The screen interface is a blank worksheet on which you can enter equations, graph data or functions, and annotate operations with text. It uses standard mathematical symbols to represent operators when possible. Therefore, you may find that the Mathcad interface is quite natural and familiar.

Mathcad can solve a wide range of mathematical problems either numerically or symbolically. The symbolic capabilities of Mathcad have relatively little application in this text, although they may be used to check our numerical results. Therefore, they will not be covered in detail in this overview. Mathcad has a comprehensive set of operators and functions that allow you to perform many of the numerical methods covered in this text. It also has a programming language that allows you to write your own multiline procedures and subprograms. The following discussion provides a brief description of the features of Mathcad you will find most useful for this text.

## THE BASICS OF MATHCAD

Applications in this text will require that you be able to create your own worksheets. To facilitate your efforts, let's go over the main features of the Mathcad application window.

### The Main Menu

![](img/fc7b42e05f5134f23c6670046af93d32_962_0.png)

This is your gateway to Mathcad. It also provides commands that handle the details of editing and managing your worksheets. For example, click on the **File** and **Tools** menus to see some of the functionality available to you.

### The Standard Tool Bar

![](img/fc7b42e05f5134f23c6670046af93d32_962_1.png)

Several toolbars should be automatically displayed just below the Main menu. As the name implies, the **Standard** toolbar provides shortcuts for many common tasks, from worksheet opening and file saving to bringing up lists of built-in functions and units.
