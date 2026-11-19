Once again the structure of the output is the same; it is a primary list of three elements, each of which has a secondary list of three elements: {{ { {a1, a2, a3 }, {b1, b2, b3 }, { c1, c2, c3 } }, but we notice that the elements are not the same? Why? In this nested mode first the y value is fixed and the x values are varied. With a little more effort we find that Table [ Table [ { x, y }, { x, a, b } ], { y, a, b } ] gives the Transpose of Table [ { x, y }, { x, a, b }, { y, a, b } ]. b ].

With built-in functions such as Sin and Cos, we can compute a number of points and then plot them with ListPlot. When we have two variables in a function, a list of values can be computed and these can be plotted with ListPlot3D. When we do this, each point for ListPlot3D must have 3 values: { x, y, z } where z can be the value of the function, f [ x, y ] = z at x and y. So, we can compute the value of sincos at different x and y values, but we should specify those values along with the function value. In this case this will look like this:

```
Table [ {x, y, sincos [ {a, b, x, y} ] }, {x, -2 Pi, 2 Pi}, {y, - 2 Pi, 2 Pi} ]
```

where the semi-colon at the end suppresses the output. We also notice that the output of the table function has three sets of curly brackets viz. {{ { a1, b1, c1 }, {d1, e1, f1 }, ... { x1, y1, z1 } }, {a2, b2, b2 }, { d2, e2, f2 }, ... { x2, y2, z2 } } ... {a13, b13, c13 }, { d13, e13, f13 }, ... { x13, y13, z13 } }}. So the output is a list with a thirteen elements making up a sublist within which there are thirteen more elements, within which are three elements, for a total of 13 * 13 * 3 or 507 total elements. We can see this by pulling out z [ [ 1 ] ], z [ [ 1, 1 ] ], and z [ [ 1, 1, 1 ] ], and then measuring the Length of each of these elements. We will do each step separately to explain each outcome:

First, we generate the table of values and let it be called z and we do not suppress the output:

```
a = 1; (* Set parameter *)
```

```
b = 1; (* Set parameter *)
```

```
z = Table[{x/N,y/N,sincos[{a,b,x,y]}], {x, -2 Pi,2 Pi}, {y, - 2 Pi,2 Pi}]
```

```
(* This Table provides the values of x and y at each new value of sincos *)
```

```
({{-6.28319, -6.28319, 0.}, {-6.28319, -5.28319, 0.}, {-6.28319, -4.28319, 0.}, {-6.28319, -3.28319, 0.}, {-6.28319, -2.28319, 0.}, {-6.28319, -1.28319, 0.}, {-6.28319, -0.283185, 0.}, {-6.28319, 0.716815, 0.}, {-6.28319, 1.71681, 0.}, {-6.28319, 2.71681, 0.}, {-6.28319, 3.71681, 0.}, {-6.28319, 4.71681, 0.}, {-6.28319, 5.71681, 0.}, {(-5.28319, -6.28319, 0.841471),
```