

```
m1 = {{a, b, c, d}, {1, 2, 3, 4}}
```

```
{{a, b, c, d}, {1, 2, 3, 4}}
```

```
m1//MatrixForm
```

⎛a b c d⎞
⎜1 2 3 4⎟
⎝     ⎠

```
Transpose[m1]//MatrixForm
```

⎛a 1⎞
⎜b 2⎟
⎜c 3⎟
⎝d 4⎠

Returning to our example, we can see that by transposing the partitioned set “pdata” we will have the pairs of independent and dependent variables we seek to plot:

```
dataset = Transpose[pdata]
```

```
{{0, 10}, {2, 8.2}, {4, 6.7}, {6, 5.5}, {8, 4.5}, {10, 3.7}, {12, 3}, {14, 2.5}, {16, 2},
{20, 1.4}, {24, 0.9}, {28, 0.6}, {32, 0.4}, {36, 0.3}, {40, 0.2}, {44, 0.1}, {50, 0.1}}
```

Now we have dyads, or pairs, of values of independent and dependent variables. We also learned how lists in Mathematica are matrices and the usual operations on matrices can be performed on our lists. Much of the output from Mathematica that we will see is by default a list, unless, we force it not to be. We can always remind ourselves of this by putting lists into matrix or vector form:

```
dataset//MatrixForm
```

```
( 0 10 )
2 8.2
4 6.7
6 5.5
8 4.5
10 3.7
12 3.
14 2.5
16 2.
20 1.4
24 0.9
28 0.6
32 0.4
36 0.3
40 0.2
44 0.1
50 0.1 )
```

Although we did each step interactively, we can do it all at once as follows:

```
dataset = Transpose[Partition[Join[tim1, dat1], Length[dat1]]]
```

```
{{0, 10}, {2, 8.2}, {4, 6.7}, {6, 5.5}, {8, 4.5}, {10, 3.7}, {12, 3.}, {14, 2.5}, {16, 2.},
{20, 1.4}, {24, 0.9}, {28, 0.6}, {32, 0.4}, {36, 0.3}, {40, 0.2}, {44, 0.1}, {50, 0.1}}
```

We can now use ListPlot to display this data:

```
ListPlot[dataset]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_74_0.png)

Instead of a graph of a function, we now have discrete points corresponding to the paired values of the independent and dependent variables. We can see that this data looks like an exponential decay of the y-values with increasing x. A simple test of this would be to take the natural log of the y-values and plot them against x. Look once again at the paired values in data set. To do this, we want the Log of the second value in each of the pairs.

There are several ways in which we can proceed. We could go back to the set of y-values, dat1, take the log of these and then redo all the steps we did above. That is an acceptable, but inelegant approach. It is acceptable because it works; it is inelegant because we already have the dataset in the form in which we need only take the log of every second value. Therefore a more elegant approach is to operate directly on dataset using the power of Mathematica's rule and function based programming language. In the process of doing this we will use more of the language and we will see why listability is so important.

When we want to take an element from a set it is simply a matter of using the correct syntax. For example to take the fifth element from the dataset we simply type dataset with a five after it in double square brackets:

```
dataset[[5]]
```

{8, 4.5}

If we wanted to take out of dataset the y-value of the 5th point we would type 5 and 2 separately in double square brackets after dataset:

```
dataset[[5]][[2]]
```

4.5

Similarly if we wanted to take out the x-value from the fifth data point in the set:

```
dataset[[5]][[1]]
```

```
8
```

It is clear that we are close to what we need in this function. We could extract all the y-values from dataset by incorporating this syntax into a Table function. For example:

```
Table[dataset[[n]][[2]], {n, 1, Length[dataset]}]
```

```
{10, 8.2, 6.7, 5.5, 4.5, 3.7, 3., 2.5, 2., 1.4, 0.9, 0.6, 0.4, 0.3, 0.2, 0.1, 0.1}
```

Taking the Log of this and using N to evaluate numerically, we can have a vector of the Log of y-values from dataset because it is listable:

```
N[Log[Table[dataset[[n]][[2]], {n, 1, Length[dataset]}]]]
```

```
{2.30259, 2.10413, 1.90211, 1.70475, 1.50408, 1.30833, 1.09861, 0.916291, 0.693147, 0.336472, -0.105361, -0.510826, -0.916291, -1.20397, -1.60944, -2.30259, -2.30259}
```

But, now we have violated our original goal, we have taken dataset apart. We can be even more savvy than this and avoid having to join, partition and transpose again. We do this by writing a function in Mathematica that will do what we want from the start. The syntax for a function in Mathematica or a rule is f[x_] := f[x]. This function will take only single values for x. We have a set of paired values as the argument of our function, so we will follow the dummy variable on the left-hand side by a double underbar instead of a single under bar: g[x__] := g[x]. The function or rule that we want is this in English:

> "Take an element from dataset, keep the x-value as it is,
> but take the Log of the y-value and numerically evaluate it, and
> keep the two values xn and yn paired as they originally were."

Writing this in English first makes it fairly obvious what we need to do; this is our algorithm. In Mathematica we translate this algorithm directly into a rule or function. That rule will look like this for the nth element of any set:

```
lgf[x_]:={x[[n]][[1]], N[Log[x[[n]][[2]]]]}
```

Let's not move too fast on this because this little rule is a program, and it is little rules like this one that form the bricks that we can build larger structures from later. Note the left-hand side has function syntax with the dummy variable followed by a double-underbar and set off from the right-hand side by a colon and equal sign. This is called the *set delayed* structure in *Mathematica*; it means that until a specific argument is given within the brackets, this function is unevaluated, that is its evaluation is delayed until we give it an argument. The form of the function is stored and will work with most any argument, provided we also give it a value for n. On the right-hand side, we find a set of curly brackets around two commands that now should look familiar. The first just takes the x-value of the nth element and pairs it with the log of the y-value of the nth element. If we now put this inside the table function, we can operate on *dataset* from n equals one to the end which occurs at the value of *Length[dataset]*. Here it is:

```
lgdataset = Table[lgf[dataset], {n, 1, Length[dataset]}]
```

```
(* lgdataset is just a name for the data *)
```

```
{{0, 2.30259}, {2, 2.10413}, {4, 1.90211}, {6, 1.70475}, {8, 1.50408}, {10, 1.30833},
{12, 1.09861}, {14, 0.916291}, {16, 0.693147}, {20, 0.336472}, {24, -0.105361},
{28, -0.510826}, {32, -0.916291}, {36, -1.20397}, {40, -1.60944}, {44, -2.30259},
{50, -2.30259}}
```

```
pllgdataset = ListPlot[lgdataset]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_76_0.png)

As we can see this looks quite linear indicating that the data follows an exponential decay. If we want to be more precise about this we can use *Mathematica* to find a fit to the log data. That is we can find the equation for the best fit line to `lgdataset`. Once we have this function we can then plot it and graph it with the data to once again visualize the goodness of fit. We introduce now the Fit command. The syntax for Fit is as follows–The argument consists of three elements, the first is the name of the matrix of data to be fit, the second is enclosed in curly brackets and it states that we want to fit to a linear equation (we can use any polynomial we like), and the last names the independent variable. The output is a line (or polynomial) in x. Since we will want to Plot this, we should give it a function name. We can call it fitlg for fit to the Log of the data and plot it from zero to 50 in x. (Firstly, we do it as such without the function name to show the output and then again with the function name. There is no reason to do this first, except to see the values of the slope and intercept). We can give the plot a name also pfitlg plot of fit lg:

```
(* Here the Fit function takes the data and then fits it to a linear function of x *)
```

```
Fit[lgdataset, {1, x}, x];
```

```
fitlg = Fit[lgdataset, {1, x}, x];
```

```
(* Here the result from the Fit function is assigned the name fitlg *)
```

```
fitlg(* This lets us see fitlg *)
```

```
Table[fitlg, {x, 0, 50}](* this provides values of fitlg at different times *)
```

```
pltfitlg = Plot[fitlg, {x, 0, 50}](* This shows the line that has been fit to the data *)
```

```
2.27476 - 0.0975478 x
```

```
{2.27476, 2.17722, 2.07967, 1.98212, 1.88457, 1.78703, 1.68948, 1.59193, 1.49438, 1.39683,
1.29929, 1.20174, 1.10419, 1.00664, 0.909095, 0.811547, 0.713999, 0.616451, 0.518904,
0.421356, 0.323808, 0.226262, 0.128712, 0.0311646, -0.0663832, -0.163931, -0.261479,
-0.359027, -0.456574, -0.554122, -0.65167, -0.749218, -0.846766, -0.944314,
-1.04186, -1.13941, -1.23696, -1.3345, -1.43205, -1.5296, -1.62715, -1.7247,
-1.82224, -1.91979, -2.01734, -2.11489, -2.21244, -2.30998, -2.40753,
-2.50508, -2.60263}
```

