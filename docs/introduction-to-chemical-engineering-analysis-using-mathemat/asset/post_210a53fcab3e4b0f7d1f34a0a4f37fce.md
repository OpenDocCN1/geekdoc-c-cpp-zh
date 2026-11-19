
![](img/569f825c09fd7a09537e25a7bcf35cf2_64_0.png)

This looks somewhat similar to the result we produced with Plot3D, but it is far more jagged and irregular. This is because we have computed only 507 points and ListPlot3D has interpolated between them, whereas in the case of Plot3D, many more points are automatically generated making the graphical output look smoother.

We can see the effect that more points have on the features of the graphical output of ListPlot3D simply by computing more points. The simplest way to accomplish this is to specify the increments between points in the x and y directions. This is done by adding one more term to the ranges for these increments as in { x, -2 Pi, 2 Pi, 0.25 Pi }, { y, -2 Pi, 2 Pi, 0.25 Pi } and then we add the Timing function around ListPlot3D to learn how long it takes to do the computations and rendering. (Note that when appending Timing in this way the output graphic will be initially small. Pull the bottom right corner out with the cursor to expand it to a larger size for inspection.)

```
a = 1; (* Set Parameter *)

b = 1; (* Set parameter *)

Table[{x//N, y//N, sincos[{a, b, x, y]}], {x, -2Pi, 2Pi, 0.25Pi},
{y, -2Pi, 2Pi, 0.25Pi}]; (* Generate the table of 283 sincos values *)
```

```
Flatten[%]//Short(* Remove all curly brackets from the table that form subsets *)
```

```
Partition[%, 3];(* Partition the last set into groups of three values, triads *)
```

```
ListPlot3D[%](* Plot the points *)
```

({-6.28319, -6.28319, ({863}), 6.28319, -2.4492935982947064*^-16})

![](img/569f825c09fd7a09537e25a7bcf35cf2_65_0.png)

This version of the plot looks even better and smoother and that is because we have gone up from 169/3 ~ 56 z points to 865/3 ~ 283 This took about 0.01 seconds to compute (this will vary). What if we ramp this up even further, much further, using increments of 0.025 Pi? We know what will make the surface smoother but how much longer will it take?

```
a = 1;(* Set parameter *)
```

```
b = 1;(* Set parameter *)
```

```
Table[{x//N, y//N, sincos[{a, b, x, y]}], {x, -2Pi, 2Pi, 0.025Pi}, {y, -2Pi, 2Pi, 0.025Pi}];
```

```
(* Generate the table of >25000 sincos values *)
```

```
Flatten[%]//Short(* Remove all curly brackets from the table that form subsets *)
Partition[%, 3]; (* Partition the last set into groups of three values, triads *)
Length[%]
```

```
ListPlot3D[%]
(* Plot the points *)
{ -6.28319, -6.28319, {{77759}}, 6.28319, -2.4492935982947064*^-16 }
25921
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_66_0.png)

This looks very smooth and basically just the same as that which we obtained with Plot3D. Note that now have 77763/3 ~ 25,921 z points. It took 1.45 seconds of computing time to do this graphic which is 12/0.01 ~ 120 times more compute time. When we repeat the computation using Plot3D it takes 0.1 seconds, indicating that Plot3D is an efficient algorithm that finds how many points are needed to render the graph "smooth".

```
a = 1; (* Set parameter *)
b = 1; (* Set parameter *)
```

```
Plot3D[sinCos[{a, b, x, y}], {x, -2 Pi, 2Pi}, {y, -2Pi, 2Pi}]
```

> (* Plot the function directly without first generating points *)

![](img/569f825c09fd7a09537e25a7bcf35cf2_67_0.png)

We can take this use of Module even further to visualize the effects of different parameters on the surface formed by Sin [ x ] Cos [ y ]. Now, we will write a Module script that will bundle Plot3D within it like so:

```
Module[ { f = Sin[ a x ]*Cos[ b y ]//N}, Plot3D[ f, { x, -2 Pi, 2 Pi}, { y, -2 Pi, 2 Pi }]]
```

Here is that implementation:

> (* Using the Module function to create SinCos2 with the function calls and other parts implemented locally within the command *)

```
sinCos2[{a_, b_}] := Module[
{f = Sin[a x]*Cos[b y]//N},
Plot3D[f, {x, -2 Pi, 2Pi}, {y, -2Pi, 2Pi},
PlotRange -> {{x, -2 Pi, 2Pi}, {y, -2Pi, 2Pi}]]
]
```

Then we use it with a few different values of a and b interactively to be sure this works as intended:

```
sincos2[{1, 1}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_68_0.png)

This looks fine, therefore let's try it with a = 10 and b = 10:

```
sincos2[{10, 10}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_68_1.png)

The two values of a and b do not have to be equal, nor do they need to be integers:

```
sincos2[{1.33, 5.576}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_69_0.png)

Clearly these Module scripts can do a lot of work for us and quickly. That makes them tremendously important to numerical analysis and visualizations, and so much more.

```
ClearAll[a, b, sincos, sincos2, f]
```

## ListPlot, Fit, and Show

Often we will have data rather than a function and we wish to plot it, so that we can find a function by analysis that describes the data. In such cases, we can manipulate the data by bringing it into a matrix form and then plot it with ListPlot. We also can compare it to the behavior of functions that are meant to represent the data. Let's say that the following is a typical set of data obtained from an experiment. This could have been imported to Mathematica by any number of different means. The first column is the independent variable, say, time and the second column shows the measured value of what will become the dependent variable in our analysis.

| t | Measurement |
|---|---|
| 0 | 10 |
| 2 | 8.2 |
| 4 | 6.7 |
| 6 | 5.5 |
| 8 | 4.5 |
| 10 | 3.7 |
| 12 | 3. |
| 14 | 2.5 |
| 16 | 2. |
| 20 | 1.4 |
| 24 | 0.9 |
| 28 | 0.6 |
| 32 | 0.4 |
| 36 | 0.3 |
| 40 | 0.2 |
| 44 | 0.1 |
| 50 | 0.1 |

Firstly, we write a vector of time values (tim1) at which measurements we made and we do the same with the dependent variable values (dat1) and we input these:

```
tim1 = {0, 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 28, 32, 36, 40, 44, 50}
```

```
(* Assign time values to tim1 *)
```

```
{0, 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 28, 32, 36, 40, 44, 50}
```

```
dat1 = {10, 8.2, 6.7, 5.5, 4.5, 3.7, 3.0, 2.5, 2.0, 1.4, 0.9, 0.6, 0.4, 0.3, 0.2, 0.1, 0.1}
```

```
(* Assign measured values to dat1 *)
```

```
{10, 8.2, 6.7, 5.5, 4.5, 3.7, 3., 2.5, 2., 1.4, 0.9, 0.6, 0.4, 0.3, 0.2, 0.1, 0.1}
```

To plot these we must join these into pairs of x,y values, so that they can be plotted by ListPlot. To do this we will use three commands interactively, they are Join, Partition and Transpose. Here is how it is done in stepwise fashion. First we join the two sets of values into one new list.

```
Join[tim1, dat1]
```

```
{0, 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 28, 32, 36, 40, 44, 50, 10, 8.2, 6.7, 5.5, 4.5, 3.7, 3., 2.5, 2., 1.4, 0.9, 0.6, 0.4, 0.3, 0.2, 0.1, 0.1}
```

The output from this operation is a single vector composed of time values followed by the dependent variable values. As such they have lost their identity. Hence we need to pair them in order to plot them. Thus we first break this vector into two vectors within one. The first is for the time values and the second for the dependent variable values. To get this right we need to partition time only with time values, therefore we need to state how many elements from the list should be in each partition. We can do this if we know the length of the time list. We get this information by asking for the number of elements in `tim1` with `Length`:

```
Length[tim1]
```

```
17
```

So, we have 17 time values and 17 measured values. We need to partition the joined set into two sets.

```
pdata = Partition[Join[tim1, dat1], Length[dat1]]
```

```
{{0, 2, 4, 6, 8, 10, 12, 14, 16, 20, 24, 28, 32, 36, 40, 44, 50},
{10, 8.2, 6.7, 5.5, 4.5, 3.7, 3., 2.5, 2., 1.4, 0.9, 0.6, 0.4, 0.3, 0.2, 0.1, 0.1}}
```

Now, look closely at the result. You notice at the left end and at the right end there are pairs of curly brackets { { and } }. That is because we have two lists in one. Look at the middle of the set and you will see two more curly brackets that are not paired i.e. } { meaning that we really have two lists in one or a matrix. We can see this by adding `//MatrixForm` after the `Partition` command:

```
pdata/MatrixForm
```

| 0 | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 50 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 10 | 8.2 | 6.7 | 5.5 | 4.5 | 3.7 | 3. | 2.5 | 2. | 1.4 | 0.9 | 0.6 | 0.4 | 0.3 | 0.2 | 0.1 | 0.1 |

Since it is a matrix we can do a very simple and yet powerful operation on it – we can transpose it. When we transpose a matrix we exchange the rows for columns. Here is a simple example:
