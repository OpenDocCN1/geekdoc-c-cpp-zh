
Depending on what you are doing in your worksheet, one or more of these buttons may appear grayed out. If you let your mouse hover over each of the buttons on the palette, you will see a description of the button's function.

## The Math Palette

![](img/fc7b42e05f5134f23c6670046af93d32_963_0.png)

The Math Palette may automatically be displayed at the top of the screen. If not, just select View, Toolbars, Math and it will appear. The buttons and their functions are described below:

- Calculator
- Graph
- Vector and Matrix
- Evaluation
- Calculus
- Boolean
- Programming
- Greek Symbol
- Symbolic Keyword

Click on one of these buttons to bring up the full palette. You can use the palettes to insert math symbols and operations directly into your Mathcad worksheet.

## ENTERING TEXT AND MATHEMATICAL OPERATIONS

### Entering Text

To create a text region, click in a blank area of the screen to position the red crosshair cursor and type a double quote ["] . Now you can type whatever you like, just as in a word processor. As the region grows, a black box appears around the text. The box has resizing "handles" on the right and bottom edges of the rectangle. Once you are done, click outside the text region to go back to inputting math operations. The black selection box disappears when you are no longer working in the text region.

### Mathematical Operations

| Type | See on Screen |
|---|---|
| 1+ | [1 + ] |

Click somewhere in the upper-left-hand corner of the worksheet, and the red crosshair should move to where you click. After you type the number 1 and the + sign you will see a little black box delimited by blue editing lines. In Mathcad this black box is called a placeholder. If you continue typing, whatever you type next will appear in the placeholder. For example, type 2 in the placeholder, then press the equals key ( = ) to see the result.

1 + 2 = 3

The basic arithmetic operators are listed below, along with their keystrokes and Calculator Palette button equivalents.

| Operation | Keystroke | Palette | Example |
| :--- | :--- | :--- | :--- |
| Addition | + | + | 2 + 2 = 4 |
| Subtraction | - | - | 2 - 2 = 0 |
| Multiplication | * | x | 2 · 2 = 4 |
| Division | / | ÷ | 2/2 = 1 |
| Exponentiation | ^ | x^y | 2^2 = 4 |

Notice that operations in a Mathcad worksheet appear in familiar notation—multiplication as a dot, division with a fraction bar, exponents in a raised position, and so on. Calculations are computed internally to 15 places, but you can show fewer places in the answer. To change the default display of numerical and symbolic results in a worksheet, click in a blank area of the worksheet. Then select Result from the Format menu to display the Result Format dialog box, and choose your default settings. Make sure that the button labeled “Set as default” is checked, and click OK. If you just want to change the display of a particular result, click on the equation, and follow the same steps.

Here are a few more examples that demonstrate Mathcad features.

\(\sqrt{\frac{1.837 \cdot 10^3}{100 + 3^5}} = 2.3142353232\)

Most standard engineering and mathematical functions are built in.

\(\log(1347.2) \cdot \sin\left(\frac{3}{5} \cdot \pi\right) = 2.976\)

Mathcad's functions and operators easily handle complex numbers.

\((2.3 + 4.7i)^3 + e^{3+2i} = -148.613 - 47.498i\)

## MATHEMATICAL FUNCTIONS AND VARIABLES

The definition symbol := is used to define a function or variable in Mathcad. For example, click an empty worksheet to position the red crosshair in a blank area and type:

| Type | See on Screen |
| :--- | :--- |
| f(x):=x^2 | f(x) = x^2 |

The definition symbol is also located on the Evaluation selection of the Math Palette. When you change a definition function or variable, Mathcad immediately recalculates any new values that depend on it. Once you've defined a function like f(x), you can use it in a number of ways, for example:

```
f(x) := x^2
```

Now you can insert a numerical value as the argument of f(x)

```
f(10) = 100
```

or define a variable and insert it in as the argument of f(x).

```
x := 3
```

```
f(x) = 9
```

You can even define another function in terms of f(x).

```
g(y) := f(y) + 6
```

```
g(x) = 15
```

Note that you can define a function using expressions you build up from the keyboard or from the palettes of math operators. You can also include any of Mathcad's hundreds of built-in functions. To see a list of built-in functions along with brief descriptions, select Function from the Insert menu, or click on the f(x) button. You can also type the name of any built-in function directly from the keyboard. The following are just a few examples that use some of Mathcad's built-in functions.

### Trig and Logs

```
ln(26) = 3.258   csc(45 deg) = 1.414
```

### Matrix Functions

```
identity(3) = [ 1 0 0 ; 0 1 0 ; 0 0 1 ]
```

### Probability Distributions

```
pnorm(2,0.1) = 0.977
```

### Range Variables

In Mathcad you will find yourself wanting to work with a range of values for many applications—for example, to define a series of values to plot. Mathcad therefore provides the range operator ( . . ), which can be entered by typing a semicolon ( ; ) at the keyboard. The first and last numbers establish the endpoints of the range variable, and the second number sets the increment. For example,

| Type | See on Screen |
|---|---|
| z:0,0.5;2 | z:=0, 0.5..2 |
| z = | 0 |
| | 0.5 |
| | 1 |
| | 1.5 |
| | 2 |

### Matrix Computations and Operations

To enter a matrix, click on the 3 × 3 matrix icon in the Matrix Palette (or choose Matrix from the Insert menu), choose the number of rows and columns, then fill in the placeholders. For example,

```
A := [ 4 5 1 ]
    [ 5 0 -12 ]
    [ -7 2 8 ]
```

To compute the inverse,

| Type | See on Screen |
|---|---|
| A^-1= | A^-1 = [ 0.074 -0.117 -0.184 ] |
| | [ 0.135 0.12 0.163 ] |
| | [ 0.031 -0.132 -0.077 ] |

Mathcad has a comprehensive set of commands to perform various matrix operations. For example, to find the determinant, type a vertical bar ( | ) or use the button on the Matrix Palette.

```
|A| = 326
```

### Units

Mathcad can also handle units. To see the built-in units, choose Unit from the Insert menu, or click on the appropriate toolbar button. Let's start with a simple example. Open a new worksheet in Mathcad and type Mass := 75 kg [Enter]. You should see

```
Mass := 75 kg
```

You could also have typed Mass := 75 * kg [Enter], multiplying the quantity times the unit.

Now, enter g := 9.8 m/s^2 and you should have

g := 9.8 m/s^2

To see how Mathcad manages the units with calculations, enter Mass * g = and the result should be displayed with combined units as

Mass · g = 735 N

Mathcad uses the SI unit system by default, but you can change that from Tools, Worksheet Options, Unit System. Alternate systems include CGS, MKS, and US. Instead of typing in the unit, you can also insert it from a list. Try the following. Type Temp := 273.16 K then click on Insert, Unit. Select Temperature from the upper box and Kelvin(K) from the lower box and click OK.

## NUMERICAL METHODS FUNCTION

Mathcad has a number of special built-in functions that perform a variety of numerical operations of particular interest to readers of this book. Examples of the development and application of these functions are described in detail in the text. Here we will provide a brief list of some of the more important functions just to give you an overview of the capabilities. We illustrate their use in the relevant sections of this book.

| Function Name | Use |
|---|---|
| root | Solves f(x) = 0 |
| polyroots | Finds all roots of a polynomial |
| find | Solves a system of nonlinear algebraic equations |
| minerr | Returns a minimum error solution of a system of equations |
| lsolve | Solves a system of linear algebraic equations |
| linterp | Linear interpolation |
| cspline | Cubic spline interpolation |
| regress | Polynomial regression |
| genfit | General nonlinear regression |
| fft | Fourier transform |
| ifft | Inverse Fourier transform |
| rkfixed | Solves a system of differential equations using a fixed stepsize fourth-order Runge-Kutta method |
| radapt | Solves a system of differential equations using a variable stepsize fourth-order Runge-Kutta method |
| sbval | Solves a two-point boundary value problem |
| eigenvals | Finds eigenvalues |
| eigenvecs | Finds eigenvectors |
| relax | Solves Poisson's equation for a square domain |
