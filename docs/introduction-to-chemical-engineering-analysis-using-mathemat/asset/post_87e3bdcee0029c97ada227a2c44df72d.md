
While doing this one-by-one gives a good understanding of what we are doing, it's much easier to do this automatically with Table and to add many more points. We do this by making the constant, k, a parameter that is incremented as finely as we wish it to be:

```
Clear[crv, surf1, surf2, surf3]

Table[Table[{x, kx, 2 - 0.5x^2}, {x, 0, 2, .05}], {k, 0, 1, 0.05}];
Point/@%;
crv = Graphics3D[%, Axes -> True, AxesLabel -> {x, y, z}]
```

```
Show[edges, crv]
```

The parabolic surface is nicely filled, though we could fill it further by using even smaller increments of k. Now we turn to the two planes forming the two edge surfaces of the region R. Then we would put points on the surface in the xz plane below the parabola and below the parabola on the other plane that divides the xy plane. The script for doing this will take advantage of what we learned earlier about embedding a Table in a Table. In words, this script will compute at a given x and at y = 0 a column of points up to the parabola and not beyond it. Then the x value will be incremented to a slightly higher value and the column of z points will be created up to the parabola at the x value. The calculation is creating a column of points at each x up to the parabola and it steps over to the next x and does it again. As x increases to the right, the parabolic term lessens the z value for each successive column. It takes many more words to explain this than are required to do it. Here is the script to create these positions for the points:

```
Short[Table[
Table[{x, x, z}, {z, 0, 2 - 0.5x^2, 0.05}], {x, 0, 2, 0.05}], 20]
```

```
{{0,0,0},{0,0,0.05},{0,0,0.1},{0,0,0.15},{0,0,0.2},{0,0,0.25},{0,0,0.3},
{0,0,0.35},{0,0,0.4},{0,0,0.45},{0,0,0.5},{0,0,0.55},{0,0,0.6},{0,0,0.65},
{0,0,0.7},{0,0,0.75},{0,0,0.8},{0,0,0.85},{0,0,0.9},{0,0,0.95},{0,0,1.},
{0,0,1.05},{0,0,1.1},{0,0,1.15},{0,0,1.2},{0,0,1.25},{0,0,1.3},{0,0,1.35},
{0,0,1.4},{0,0,1.45},{0,0,1.5},{0,0,1.55},{0,0,1.6},{0,0,1.65},{0,0,1.7},
{0,0,1.75},{0,0,1.8},{0,0,1.85},{0,0,1.9},{0,0,1.95},{0,0,2.},{2,2,0}}}
```

We can see that at the position x = 0 and y = 0, the script is increasing z up to the parabola with a maximum of 2. After that, we Map (/@) Point onto the list and then we view it with Show:

```
x=.

(* This does all that we need to do to get the first surface above the xy plane *)

Point/@
Table[
Table[{x, x, z}, {z, 0, 2 - 0.5x^2, 0.05}], {x, 0, 2, 0.05}];

sidexyz = Graphics3D[%, Axes -> True,
AxesLabel -> {x, y, z}];

surf1 = Show[%]
```

```
x=.
(* This does all that we need to do to get the surface in the xz plane *)
Point/@
Table[
Table[{x, 0, z}, {z, 0, 2 - 0.5*x^2, 0.05}],
{x, 0, 2, 0.05}];
sidexyz = Graphics3D[%, Axes -> True,
AxesLabel -> {x, y, z}];
surf2 = Show[%]
```

We can show the three surfaces together now. By rotation we can see that all the parts join nicely together. But we lack one surface and that is the triangular floor.

```
Show[edges, crv, surf1, surf2]
```

To create the triangular floor, we use the same approach as for the other three surfaces. We know that all the points will be in the xy plane, hence z=0 throughout. We will want to select an x value and then create a column of points up to the x=y line. So at x = 0, y = 0. At x = 1, y=1 at the maximum. So we need points like { 1, 0 }, { 1, 0.25 }, { 1, 0.5 }, { 1, 0.75 }, and many points in between. Again by embedding a Table in a Table we get this:

```
Point/@
Table[
Table[{x, y, 0}, {y, 0, x, 0.05}],
{x, 0, 2, 0.05}];
```

```
sidexyz = Graphics3D[%, Axes -> True,
AxesLabel -> {x, y, z}];
surf3 = Show[%]
```

```
Show[edges, crv, surf1, surf2]
```

Now we could put all this together into one script to use, reuse, and to modify. Here we bring the incrementer in each Table calculation to the top of the script as a set parameter named inc. We also dropped the edges, since they are not needed, and we enlarged the final rendering.

```
inc = 0.02; (* Incrementer *)

(* Provides the Curved surface of the parabolic cylinder *)

Table[
Table[{x, kx, 2 - 0.5x^2},
{x, 0, 2, inc}],
{k, 0, 1, inc}];
```

```
Point/@%;
pcyl = Graphics3D[%, Axes -> True,
AxesLabel -> {x, y, z}];
```

```
(* First surface, above the xy plane *)

Point/@
Table[
Table[{x, x, z}, {z, 0, 2 - 0.5x^2, inc}],
{x, 0, 2, inc}];
```

```
s1 = Graphics3D[%, Axes -> True, AxesLabel -> {x, y, z}];
```

```
(* Second surface, in the xz plane *)

Point/@
Table[
Table[{x, 0, z}, {z, 0, 2 - 0.5x^2, inc}],
{x, 0, 2, inc}];
```

```
s2 = Graphics3D[%, Axes -> True, AxesLabel -> {x, y, z}];
```

```
(* Surface in the xy plane *)

Point/@
Table[
Table[{y, x, 0}, {y, 0, x, inc}],
{x, 0, 2, inc}];
```

```
s3 = Graphics3D[%, Axes -> True, AxesLabel -> {x, y, z}];
```

```
Show[pcyl, s1, s2, s3]
```

## Conclusion

In this primer, we have moved from using the simple scientific calculator-like functions of Mathematica to more advanced topics including graphics, statistics and programming code; yet, we still have barely touched on the full power of this computational tool and environment. Rather than adding more to this chapter, we will close here with the hope and expectation that these examples have given you insight into how Mathematica works, both in terms of its syntax and functionality, and how to make it work. As we move forward, we will begin to examine problems that are more germane to chemical engineering and at the same time we will try to continue to advance the utilization of Mathematica as we do so.

## Elementary single component systems

Elementary single component systems are those that have just one chemical, or component, involved in the process. Filling of a vessel is an example of this kind. The component can be a solid, liquid, or gas. Regardless of the phase of the component, the time dependence of the process, how the system changes, is captured by the same statement of the conservation of mass within a well-defined region of space that we will refer to as the control volume.

In this chapter we will apply the conservation of mass principle to a number of different kinds of systems. While the systems are different, by the process of analysis they will each be reduced to their most common features and we will find that they are more the same than they are different in terms of how they change with time. When we have completed this chapter you will understand the concept of a control volume, the conservation of mass and you will be able to write and solve total material balances for single component systems.

## The conservation of mass principle, the concept of a control volume

The conserved quantities that are of utmost importance are mass, energy, and momentum. It is the objective of this text to teach you how to utilize the conservation of mass in the analysis of units and processes that involve mass flows, mass transfer, and chemical reaction. Each conserved quantity is governed by the same principle – they are neither created nor destroyed. For mass this principle holds for all cases except those involving nuclear reactions. In all other situations, the principle is never violated. So we can use it to the utmost as you will see in developing time dependent and time independent descriptions of various processes.

The principle is so seemingly obvious that you may wonder how it can be so useful to us. How does knowing that mass is neither created nor destroyed relate to a process’ behavior, or to anything else for that matter? The key is that in order to use this principle, we must translate it into mathematics so that we can work with it and derive the descriptions of change that we need.

If mass is neither created nor destroyed, then that means if we detect its depletion in one region of space, this can only be the case if in some other region of space, the same mass was accruing. Simply put, mass does not go missing. In other words, we always inspect some region of space and draw conclusions based on our measurements within that region. If mass is increasing within this space it must be coming from somewhere else. Similarly, if we detect
