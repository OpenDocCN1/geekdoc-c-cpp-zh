
```
ContourPlot3D[
Sin[x]Sin[y]Sin[z] + Sin[x]Cos[y]Cos[z]+
Cos[x]Sin[y]Cos[z] + Cos[x]Cos[y]Sin[z]==0,
{x, -2Pi, 2Pi}, {y, -2Pi, 2Pi}, {z, 2Pi, -2Pi},
PlotPoints -> 10,
Axes -> False,
Boxed -> False,
Mesh -> None,
BoundaryStyle -> None]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_52_0.png)

This is an even more complex surface and it appears to be made up of three dimensional saddles. It too is an object of beauty. So, as you can see, ContourPlot3D is a very powerful rendering tool.

## Module

The Module function in its most general and simple form, contains a list of relevant variables { x, y = y0, z... } and some expression, or set of expressions, within it. The key important fact about Module is that variables and expressions are named and reside only within it. This is very important for scripts that act as stand alone programs that can be called to do operations on data. As we move from using Mathematica as an interactive assistant toward using it as a programming language, the use of Module becomes central to that process.

We will use a simple example first to explore the use of Module in calculating, plotting and graphing. Let's say we are interested in exploring the function f [ x, y ] = Sin [ a x ] Cos [ b y ]. We have two functions Sin and Cos making up one function with two parameters and two variables { a, b, x, y }. We can say that the behavior of f [ x, y ] is parametric in a and b. We can specify the two parameters and then calculate values for f [ a, b, x, y ] and the repeat with a new pair of parameter values to learn how they affect the functional output, which is to say we can experiment with the function's behavior. One way to understand functional behavior is by visualization. To visualize f [ a, b, x, y ] it is logical to examine it over a couple of cycles in the x and y directions, say from - 2 pi to +2 pi, and then we can look at the surface that this generates for any set of { a, b }. We know intuitively that when the parameters are equal we will observe a symmetric "hill and valley" surface.

To start, let's plot this function interactively to be sure we know what we are seeking to do. To visualize f [ x, y ] we will use Plot3D in this way:

```
a = 1; b = 1; Plot3D[ Sin[ a x ] Cos[ b y ], { x, -2 Pi, 2 Pi }, { y, -2 Pi, 2 Pi }]
```

```
a = 1; (* Set parameter *)
b = 1; (* Set parameter *)
f[ a_, b_, x_, y_ ]=Sin[ a x ] Cos[ b y ]
(* Define function with parameters {a, b} and variables {x, y} *)
Plot3D[ f[ a, b, x, y ], { x, -2 Pi, 2 Pi }, { y, -2 Pi, 2 Pi }]
(* Plot function *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_54_0.png)

If we increase the parameter values of a and b, we see that the oscillations increase as expected and the function takes on a spiky structure:

```
a = 10; (* Set parameter *)
b = 10; (* Set parameter *)
f[a_, b_, x_, y_] := Sin[a x] Cos[b y]
(* Define function with parameters {a, b} and variables {x, y} *)
Plot3D[f[a, b, x, y], {x, -2 Pi, 2 Pi}, {y, -2 Pi, 2 Pi}]
(* Plot function *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_55_0.png)

Now, while we may not mind doing this copy and paste approach interactively, sometimes, there are other times that we don’t want to have to copy and paste more than two or three times. This is where the Module approach to writing script comes in. We will write a new function using Module and have that function available to call and use as if it were an internal (preprogrammed) Mathematica function.

We will specify a function named sincos. To do this we will write the Module using a, b, x and y as inputs, and we will declare only one internal variable, f, by which we mean f will be defined functionally and then evaluated only within the Module. What this means is that after we use the Module for sincos, if we then evaluate f, f will not have any residual value or definition. Inside of sincos on the left-hand side, we will use the set-delayed approach to the variables, e.g. a_, and we will wrap the two parameters and two variables in curly brackets { } to indicate they are a set, and all of which must have numerical values for sincos to have a numerical value. Also included is //N, which is necessary to derive numerical output. After the new function is defined and scripted, it is evaluated and then to prove the point, the value of f is tested:

```
sincos[{a_, b__ ,x__ ,y__}]:=Module[{f}, f = Sin[a x] * Cos[b y] // N(* Module function *)
```

```
sincos[{1, 1, 1, 1}](* Parameters and variables, specified *)
```

```
f(* This shows that f was defined only inside the Module *)
```

0.454649

For a = 1, b = 1, x = 1 and y = 1, sincos evaluates to 0.45469 and because f was inside **Module**, it evaluates only to itself and not to Sin [ a x ] Cos [ b y ] and not to the value 0.45469.

This gives us one point for the set of two parameters and two variables. We can also **Map sincos** over a list of values as we can with any internal Mathematica function, because it is **listable**:

```
sincos/@{{1, 1, 1, 1}, {1, 1, 2, 2}, {3, 2, 4, 5}, {10, 10, 10, 10}}
(* Map sincos over a list *)
{0.454649, -0.378401, 0.450223, -0.436649}
```

We can now use sincos as any other internal function and specify two values of a and b and set ranges for the variables and then plot it over the range of x and y values:

```
a = 1; (* Set parameter *)
b = 1; (* Set parameter *)
Plot3D[sincos[{a, b, x, y}], {x, -2 Pi, 2Pi}, {y, -2Pi, 2Pi}]
(* Plot function *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_56_0.png)

We can copy and paste this and change the a and b parameters to see what happens:

```
a = 10; (* Set parameter *)
b = 10; (* Set parameter *)
Plot3D[sincos[{a, b, x, y}], {x, -2Pi, 2Pi}, {y, -2Pi, 2Pi}]
(* Plot function *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_57_0.png)

By increasing the values we get the same results that we have seen before, which reassures us that sincos functions as it should.

Just as we can use sincos to compute one set of points, we can use it inside the Table function to create a list of points. To keep this simple we can specify a and b up front, so they will not change. Then we can let x and y vary from 0 to 2. To see what will happen inside the Table function, we compute three points:

```
sincos[{10, 10, 2, 0}]
sincos[{10, 10, 2, 1}]
sincos[{10, 10, 2, 2}]
```

0.912945
-0.766026
0.372557

Now we compute sincos within the Table function with a and b once again fixed, but letting x and y vary from 0 to 2. The default increment is 1. Hence, this will produce three values for each of the three x values giving us nine in total. These will be grouped into three groups of three values inside one list of the form { { a1, a2, a3 }, { b1, b2, b3 }, { c1 , c2, c3 } }. Here is that result:

```
a = 10; (* Set parameter *)
b = 10; (* Set parameter *)
Table[sincos[{a, b, x, y}], {x, 0, 2}, {y, 0, 2}]
(* Table of values of sincos *)
{{0., 0., 0.}, {-0.544021, 0.456473, -0.222005}, {0.912945, -0.766026, 0.372557}}
```

The first output group within the overall list is { 0, 0, 0 }, which is the result when x is 0 and y is 0, 1, and 2. Then, when x is 1, and y is 0, 1, 2 the result is { -0.544021, 0.456473, -0.222005 } and finally with x equals 2, the result is as we computed before, namely { 0.912945, -0.766026, 0.372557 }. We could do the calculation over the same ranges by nesting one Table function varying over x within one varying over y.

```
a = 10; (* Set parameter *)
b = 10; (* Set parameter *)
Table[
Table[sincos[{a, b, x, y}], {x, 0, 2}],
{y, 0, 2}]
(* Table embedded in a Table *)
{{0., -0.544021, 0.912945}, {0., 0.456473, -0.766026}, {0., -0.222005, 0.372557}}
```

Once again the structure of the output is the same; it is a primary list of three elements, each of which has a secondary list of three elements: {{ { {a1, a2, a3 }, {b1, b2, b3 }, { c1, c2, c3 } }, but we notice that the elements are not the same? Why? In this nested mode first the y value is fixed and the x values are varied. With a little more effort we find that Table [ Table [ { x, y }, { x, a, b } ], { y, a, b } ] gives the Transpose of Table [ { x, y }, { x, a, b }, { y, a, b } ].

With built-in functions such as Sin and Cos, we can compute a number of points and then plot them with ListPlot. When we have two variables in a function, a list of values can be computed and these can be plotted with ListPlot3D. When we do this, each point for ListPlot3D must have 3 values: { x, y, z } where z can be the value of the function, f [ x, y ] = z at x and y. So, we can compute the value of sincos at different x and y values, but we should specify those values along with the function value. In this case this will look like this:

```
Table [ {x, y, sincos [ {a, b, x, y} ] }, {x, -2 Pi, 2 Pi}, {y, - 2 Pi, 2 Pi} ]
```

where the semi-colon at the end suppresses the output. We also notice that the output of the table function has three sets of curly brackets viz. {{ { a1, b1, c1 }, {d1, e1, f1 }, ... { x1, y1, z1 } }, {a2, b2, b2 }, { d2, e2, f2 }, ... { x2, y2, z2 } } ... {a13, b13, c13 }, { d13, e13, f13 }, ... { x13, y13, z13 } }}. So the output is a list with a thirteen elements making up a sublist within which there are thirteen more elements, within which are three elements, for a total of 13 * 13 * 3 or 507 total elements. We can see this by pulling out z [ [ 1 ] ], z [ [ 1, 1 ] ], and z [ [ 1, 1, 1 ] ], and then measuring the Length of each of these elements. We will do each step separately to explain each outcome:

First, we generate the table of values and let it be called z and we do not suppress the output:

```
a = 1; (* Set parameter *)
b = 1; (* Set parameter *)
z = Table[{x // N, y // N, sincos[{a,b,x,y]}], {x, -2 Pi,2 Pi}, {y, - 2 Pi,2 Pi}]
(* This Table provides the values of x and y at each new value of sincos *)
({{-6.28319, -6.28319, 0.}, {-6.28319, -5.28319, 0.}, {-6.28319, -4.28319, 0.}, {-6.28319, -3.28319, 0.}, {-6.28319, -2.28319, 0.}, {-6.28319, -1.28319, 0.}, {-6.28319, -0.283185, 0.}, {-6.28319, 0.716815, 0.}, {-6.28319, 1.71681, 0.}, {-6.28319, 2.71681, 0.}, {-6.28319, 3.71681, 0.}, {-6.28319, 4.71681, 0.}, {-6.28319, 5.71681, 0.}, {-5.28319, -6.28319, 0.841471),
