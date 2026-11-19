
Another type of equation that we are likely to encounter is a linear first order differential equation (LFODE). An example is given below:

```
Clear[C1, y, y0, x]
```

```
DSolve[{∂x y[x] + C1 y[x] == g[x], y[0]==y0}, y[x], x]
```

```
y[x], x]
```

```
{{{y[x] -> e^(-C1 x) (y0 + ∫[0 to x] e^(C1 K[1]) g[K[1]] dK[1])}}}
```

This solution is implicit, meaning that it is not fully evaluated. We can see that this is so from the fact that on the right-hand side we have an integral that is over the function g and is left in terms of the dummy variable K[1]. Also we see that the exponential involves this variable as well. Until g[x] is specified, we cannot find the full solution to this problem. We can see what happens when g[x] = x^2 or Sin[x], that is for specific functional forms:

```
Clear[C1, y0]
```

```
DSolve[{∂x y[x] + C1 y[x] == x^2, y[0]==y0}, y[x], x]
```

```
(* Let g[x] = x^2 *)
```

```
{{{y[x] -> e^(-C1 x) (-2 + 2 e^(C1 x) - 2 C1 e^(C1 x) + x^2 C1 e^(C1 x) + x^2 C1^2 y0) / C1^2}}}
```

```
Clear[C1, y0]
```

```
DSolve[{∂x y[x] + C1 y[x] == Sin[x], y[0]==y0}, y[x], x](* Let g[x] = Sin[x] *)
```

```
{{{y[x] -> e^(-C1 x) ((1 + y0 + C1^2 y0 - e^(C1 x) Cos[x] + C1 e^(C1 x) Sin[x]) / (1 + C1^2))}}}
```

These solutions are involved and so it is critical that we verify them before applying them.

```
Clear[C1, y0]
```

```
y1[x] := e^(-C1 x) (-2 + 2 e^(C1 x) - 2 C1 e^(C1 x) + x^2 C1 e^(C1 x) + x^2 C1^2 y0) / C1^2
```

```
(* Assign y[x] *)
```

```
Simplify[∂x y1[x] + C1 y1[x] == x^2]
```

```
(* Test the validity *)
```

True

```
Clear[C1, y0]
```

```
y2[x_]:= \frac{e^{-C1x}((1+y0)C1^2y0 - e^{C1x}Cos[x] + C1 e^{C1x} Sin[x])}{1+C1^2}
```

```
Simplify [∂x y2[x] + C1 y2[x] == Sin[x]]
```

True

Finally, given a set of parameter values for C1 and y0, we can Plot the two solutions simultaneously, with red (mid gray in the print version) for y1 and blue (dark gray in the print version) for y2 to see how they behave with increasing x in a specific range:

```
C1 = 1;
```

```
y0 = 10;
```

```
Plot[{y1[x], y2[x]}, {x, 0, 10},
PlotStyle -> {Hue[0], Hue[0.6]},
PlotLabel -> {"red = y1[ x ]", "blue = y2[ x ]"},
AxesLabel -> {x, "yn[x]"}]
```

{red = y1[ x ], blue = y2[ x ]}

![](img/569f825c09fd7a09537e25a7bcf35cf2_111_0.png)

As expected, we can see that the two solutions overlap considerably at small x values up to about 2 and then their behaviors deviate markedly. If we want to get a sense of parametric sensitivity, we can drop the value of C1 by 10^2 and then raise it by 10 and replot the graphs for these two cases:

```
C1 = .01;
y0 = 10;
Plot[{y1[x], y2[x]}, {x, 0, 10},
PlotStyle -> {Hue[0], Hue[0.6]},
PlotLabel -> {"red = y1[x]=", "blue = y2[x]="},
AxesLabel -> {x, "yn[x]"}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_112_0.png)

```
C1 = 10;
y0 = 10;
Plot[{y1[x], y2[x]}, {x, 0, 10},
PlotStyle -> {Hue[0], Hue[0.6]},
PlotLabel -> {"red = y1[x]=", "blue = y2[x]="},
AxesLabel -> {x, "yn[x]"}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_113_0.png)

```
Remove[y1, y2, y0, C1, C2, g, g0, x1, x2]
```

## NDSolve

We turn now to NDSolve for the numerical solution of differential equations. A good starting point would be to begin to solve the equations that we just solved symbolically with DSolve. Instead of simply solving the equation, we are going to name the solution, we can call it y2:

```
Clear[C1, y0, soln, y, y0]
(* Clear all parameters *)
y0 = 10;
(* Set parameters *)
C1 = 1;
(* Specify the equation, initial conditions and variable range *)
soln = NDSolve[{y'[x] + C1 y[x] == Sin[x], y[0] == y0} ,
y[x], {x, 0, 10}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_113_1.png)

What we find is that the numerical solution is presented in the form of an Interpolation function, which is valid over the range of integration. This is much cleaner than having a table or list of values. To use the interpolated function we must assign it a function name and then we can apply it and explore the numerical solution's behavior. To do this we use a command structure that we have utilized before; it looks like this:

```
ny2[x_]:=Evaluate[y[x]/.soln]
```

```
(* This command assigns a new function to the interpolating function *)
```

What this says in simple terms is to assign to ny2[x] the interpolating function y[x] found in the solution called y2. This function can now be plotted:

```
Plot[ny2[x], {x, 0, 10}]
```

```
(* Plot the interpolating function *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_114_0.png)

This looks identical to the plot we had before based upon the analytical solution. If we need to have a table of values for the function we can get this as follows:

```
Table[{x, ny2[x]}, {x, 0, 10, .5}]//TableForm
```

| 0. | 10. |
| --- | --- |
| 0.5 | 6.16949 |
| 1. | 4.01332 |
| 1.5 | 2.80624 |
| 2. | 2.08374 |
| 2.5 | 1.5617 |
| 3. | 1.08832 |
| 3.5 | 0.609909 |
| 4. | 0.140735 |
| 4.5 | -0.266722 |
| 5. | -0.550544 |
| 5.5 | -0.664194 |
| 6. | -0.593766 |
| 6.5 | -0.364947 |
| 7. | -0.038883 |
| 7.5 | 0.301489 |
| 8. | 0.570951 |
| 8.5 | 0.702386 |
| 9. | 0.662919 |
| 9.5 | 0.461795 |
| 10. | 0.148002 |

It is clear that for relatively simple linear equations such as these, that DSolve and NDSolve duplicate each other. When the equations become non-linear, however, it may not be possible to find an analytical solution. At that point NDSolve no longer merely duplicates, but, rather, it supplants DSolve. For example, if in the last differential equation y[x] appears quadratically rather than linearly, DSolve will not return a solution:

```
Clear[C1, y0]
DSolve[{D[y[x], x] + C1 y[x]^2 == Sin[x], y[0] == y0}, y[x], x]
```

```
DSolve[{C1 y[x]^2 + y'[x] == Sin[x], y[0] == y0} , y[x], x]
```

In contrast NDSolve will do so and it will do it well:

```
Clear[C1, y0]

y0 = 10;

C1 = 0.01;

y3 = NDSolve[{y'[x] + C1 y[x]^2 == Sin[x], y[0] == y0} , y[x], {x, 0, 10}];

ny3[x_]:=Evaluate[y[x]/.y3]

plny3 = Plot[ny3[x], {x, 0, 10}, PlotStyle -> Hue[0.6]]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_116_0.png)

For the sake of learning we can now go back and compare the solution of this non-linear equation to the linear version. To do so numerically, we must solve the equation with the new value of C1 set to 0.01:

```
Clear[C1, y0]

y0 = 10;
```

```
C1 = 0.01;
(* Numerically solve the linear equation *)
y2 = NDSolve[{D[y[x], x] + C1 y[x] == Sin[x], y[0] == y0}, y[x], {x, 0, 10}];
(* Assign the function *)
ny2[x_]:=Evaluate[y[x]/.y2]
plny2 = Plot[ny2[x], {x, 0, 10}, PlotRange -> {{0, 10}, {0, 12}}, PlotStyle -> Hue[0]];
(* Plot the solutions to the linear and the non-linear equations *)
Show[plny2, plny3, PlotLabel -> {"red = ny2=", "blue = ny3"},
AxesLabel -> {x, "ny[x]"}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_117_0.png)

NDSolve is a very powerful method for solving one or a set of differential equations. It can be used for complex ordinary differential equations and to solve partial differential equations. We have used it to solve simple equations and with all of its options set to their default values. However, for more difficult problems, the ability to vary the options makes it even more likely to find solutions. Refer to NDSolve to read about these options and how they can be varied.

## NDSolve

Symbol
NDSolve[eqns, u, {x, x_min, x_max}] finds a numerical solution to the ordinary differential equations eqns for the function u with the independent variable x in the range x_min to x_max.
NDSolve[eqns, u, {x, x_min, x_max}, {y, y_min, y_max}] solves the partial differential equations eqns over a rectangular region.
NDSolve[eqns, u, {x, y} ∈ Ω] solves the partial differential equations eqns over the region Ω.
NDSolve[eqns, u, {t, t_min, t_max}, {x, y} ∈ Ω] solves the time-dependent partial differential equations eqns over the region Ω.
NDSolve[eqns, {u_1, u_2, ...}, ...] solves for the functions u_i.
Documentation Local | Web
Options -> AccuracyGoal -> Automatic ... (16 total)
Attributes {Protected}
Full Name System`NDSolve

## NonlinearModelFit

Another powerful method for modeling is to use the function NonlinearModelFit. With this function we can fit non-linear data to functions of our own choice. The syntax is given as follows:

```
NonlinearModelFit[Data, Model, Parameters, IndependentVariable]
```

As with other functions, there are many different options that can be varied to make the fitting process more robust for any given problem or set of data. To get an idea of how to use NonlinearModelFit, let's go back to the differential equation that we just solved:

```
∂t y[x] + C1 y[x]^2 == Sin[x], y[0] == y0
```

We can use the solution to this equation to generate a data set, then we can fit to a function. In this case, we will fit the data to Fourier Series. By doing this example, we will have a fair grasp of how to do non-linear fitting with Mathematica and we can also learn some other new tricks along the way.

Firstly, we can begin by solving the equation again:

```
(* Clear all parameters and variables *)
```

```
Clear[a0, t, b, c, e, f, ny3]
```

```
Clear[z1, y0]
```
