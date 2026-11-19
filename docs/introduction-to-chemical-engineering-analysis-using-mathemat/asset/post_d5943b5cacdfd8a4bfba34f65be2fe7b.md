
| | | |
|---|---|---|
| 0 | 1 | 2 |
| 0 | 0 | 0 |
| 0 | 0 | 0 |
| 0 | 1 | 2 |
| 1 | 1 | 1 |
| 0 | 0 | 2 |
| 0 | 1 | 2 |
| 2 | 2 | 2 |
| 0 | 2 | 4 |

```
b == % (* Test of validity *)
```

```
True
```

The power and versatility of the Table function underlies the ease of use and applicability of Mathematica for many different kinds of calculations. We have only touched the surface of what lies beneath its utility.

## Do

The Table function is one of the major differences that Mathematica provides versus a purely procedural language like Fortran, or C, wherein this kind of computation is done with a Do function or the Do loop. Let's linger here to see how Do works versus the Table function so that we understand their similarities and differences.

The Do function in its simplest form has this syntax, Do[ expression, n], which evaluates the expression n times. When we do this here is what happens:

```
Do[x, 3]
```

There is no evidence that anything has happened because we did not specify an output. To observe what the Do function has done, we typically use the Print command, so that we can observe an output. In this case we specify and index the function g[i]:

```
Do[Print[g[i]], {i, 1, 4}]
```

```
g[1]
g[2]
g[3]
g[4]
```

Next, we can let g be specified and in this case we make it x^2:

```
g = x^2
```

```
Do[Print[g[i]], {i, 1, 4}]
```

```
g
x^2
x^2[1]
x^2[2]
x^2[3]
x^2[4]
x^2
```

Notice that because we specified g with the set equals sign, the output was x^2 of the index and not the square of the index. To obtain the square of the index, we write that explicitly into the Print statement:

```
g=. (* This clears g *)
```

```
Do[Print[i^2], {i, 1, 4}]
```

```
1
4
9
16
```

This is explicit, but it is not as powerful as having used the Table function to generate the squares. Let's see why:

```
b = Table[i^2, {i, 1, 4}]
```

```
{1, 4, 9, 16}
```

We see that the output from the Table function is not just the numbers, but it is an ordered list, enclosed in brackets. Furthermore, because we set it equal to b, we can immediately use that list for other purposes as it has been assigned to b. To do this, all we have to do is to call for b.

b

```
{1, 4, 9, 16}
```

We can accomplish this with the Do function also, but it takes more to do it. The command structure to be used is this one

```
b = { }; Do[AppendTo[b, i^2], {i, 1, 4}]; b
```

This says define b as a set { } that has no elements, initially, then AppendTo that set the value of i^2, and then repeat this four times with 1, 2, 3, and 4, and finally show b. We put this into action:

```
b=. (* Clear b *)
```

```
b = { }; Do[AppendTo[b, i^2], {i, 1, 4}]; b
```

```
{1, 4, 9, 16}
```

In many cases we want pairs of the number that was the index and the value of the function, dyads. Here we do this with the Table function and with the Do function:

```
Table[{i, i^2}, {i, 1, 4}]
```

```
(* Table of dyadic pairs *)
```

```
{{1, 1}, {2, 4}, {3, 9}, {4, 16}}
```

```
b=. (* Clear b *)
```

```
t=. (* Clear t *)
```

```
t = {};
```

```
Do[AppendTo[t, {i, i^2}], {i, 1, 4}];
```

```
t (* Do version for dyadic pairs *)
```

```
{{1, 1}, {2, 4}, {3, 9}, {4, 16}}
```

Without seeing the code that underlies the Table function, we can see that because it provides an ordered list output that it embodies the script that we just created for the Do function to also create such a list. Both the Do and the Table are very powerful. The Do function is more versatile and less specific, but it requires writing more code to make it useful. We need to know how to use both of them.

## Plot, Plot3D, and ContourPlot

We turn now from the Table and Do commands to Plot. These have nearly identical syntax. One types the command name Plot, then the open square bracket, [, then the function to be evaluated, in this case x^2, a comma separator and then the dependent variable and its range inside of curly brackets { ... }. Let's return to the example of x^2 and x^4 to see how this works:

```
Plot[x^2, {x, 0, 10}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_46_0.png)

```
Plot[x^4, {x, 1, 10}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_46_1.png)

We can spruce these plots up with axes labels and other attributes, but to do so at this point would lead us off the track we are on. Notice that in both cases, we did not specify an increment value. In fact with plot we cannot. The reason is that Mathematica adjusts the increment as it moves through the function, making it smaller when the slope is large and larger when it is small. Hence, we do not have to set the increment; it is handled internally by the routine. We can be sure that in the vicinity of 7.5, the increment begins to become very small for x.

We can also plot in three dimensions. For example if we have a function of two variables, then it is simple matter to see how it looks in space. As an example, we can utilize the product of functions of x and y to see how they will appear in this space. The syntax is similar to the Plot command in that we type Plot3D, then the open square bracket, the function to be visualized and then two sets of ranges, one for each variable, separated by a comma:

```
Plot3D[x^2 y^2, {x, -10, 10}, {y, -10, 10}]
```

```
(* Surface of x^2 y^2 *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_47_0.png)

```
Plot3D[x^3 y^2, {x, -10, 10}, {y, -10, 10}]
```

```
(* Surface of x^3 y^2 *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_48_0.png)

```
Plot3D[x^3 y^3, {x, -10, 10}, {y, -10, 10}]
```

```
(* Surface of x^3 y^3 *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_48_1.png)

```
Plot3D[x Sin[x] y Cos[y], {x, -10, 10}, {y, -10, 10}]
```

```
(* Surface of x Sin[x] * y Cos[y] *)
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_49_0.png)

What we see is that Mathematica has plotted the functions, fitted them with surfaces, placed a grid on the fitted surfaces and enhanced them with coloration. All of this was done by the routine operating in its default mode, i.e. with a minimum of input from us. Here too we could spend time enhancing these graphics, but instead we shall postpone that and move on to the next subject.

The last plotting method that is of direct interest to us is the ContourPlot3D command. In this case the syntax is:

```
ContourPlot3D[function[x, y, z], {x, xmin, xmax}, {y, ymin, ymax}, {z, zmin, zmax}]
```

In differential geometry, solutions to certain partial differential equations are derived that look like functions of three variables the rendering of which leads to minimal surfaces. The structure and curvature of such surfaces are immensely interesting and beautiful. Several such surfaces were derived by Hermann Schwartz. These included the P ("primitive"), the D ("diamond"), the H ("hexagonal"), and the CIP (crossed layers of parallels.) We will look at the P and D minimal surfaces. The functional forms are given as follows:

```
P: Cos[x] + Cos[y] + Cos[z] = 0
D: Sin[x] Sin[y] Sin[z] + Sin[x] Cos[y] Cos[z] +
Cos[x] Sin[y] Cos[z] + Cos[x] Cos[y] Sin[z] = 0
```

They are equal to zero because the mean curvature of each surface is minimized. Let's begin with the P surface. We specify the function for P and then we seek to generate the surface from -2 Pi to 2 Pi. We also will want to know the timing for doing these renderings:

```
ContourPlot3D[Cos[x] + Cos[y] + Cos[z],
{x, -2 Pi, 2 Pi}, {y, -2 Pi, 2 Pi}, {z, -2 Pi, 2 Pi}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_50_0.png)

That gives us good sense of the surface, however, because it is well known, it is obvious that we need more points to render it more accurately. Also, we can suppress the axes and the box around the surface. Likewise we do not need the mesh on the surface, we just want to render the surface in and of itself:

```
ContourPlot3D[
Cos[x] + Cos[y] + Cos[z] == 0,
{x, -2 Pi, 2 Pi}, {y, -2 Pi, 2 Pi}, {z, -2 Pi, 2 Pi},
PlotPoints -> 20,
Axes -> False,
Boxed -> False,
Mesh -> None,
BoundaryStyle -> None]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_51_0.png)

Now this looks like the renderings that are shown for this surface elsewhere. It is a beautiful object. On a computer you will notice that if you hover over the rendering with the cursor and then depress the mouse button, you can rotate it in space to see different viewpoints. As a matter of fact one can set the ViewPoint for the rendering. But we do not need to deal with that here. Instead let's use the very same script for the D minimal surface:
