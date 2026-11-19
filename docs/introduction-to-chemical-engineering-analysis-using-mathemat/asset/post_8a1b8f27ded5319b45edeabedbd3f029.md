
which Galileo died and Isaac Newton was born. That means that Torricelli was working on this problem prior to the Calculus and Newtonian physics. So let's attack this problem from the "experimental" side and try to piece together the findings that may have led to Torricelli's Law. How Torricelli measured time in his experiments is an interesting question; perhaps, he may have used his pulse as did Galileo for certain observations.

In the Table are collected data from several experiments with different starting levels, but all with the same orifice area, and all done in the same cylindrical tank. Let's look at the data for some clues as to the behavior of this system. Note that it takes 60 seconds to drain the tank from an initial level of 10 cm. When the initial level is set to 50 cm, it takes 130 seconds for the tank to drain.

| t/sec | 10 | 20 | 30 | 40 | 50 |
|---|---|---|---|---|---|
| Level/cm | | | | | |
| 0 | 6.8 | 15.4 | 24.2 | 33.3 | 42.5 |
| 10 | 4.2 | 11.3 | 19.1 | 27.2 | 35.6 |
| 20 | 2.3 | 7.9 | 14.6 | 21.8 | 29.3 |
| 30 | 0.9 | 5.1 | 10.7 | 16.9 | 23.6 |
| 40 | 0.2 | 2.9 | 7.3 | 12.7 | 18.5 |
| 50 | 0 | 1.3 | 4.7 | 9.0 | 14.1 |
| 60 | 0 | 0.4 | 2.6 | 6.0 | 10.2 |
| 70 | 0 | 0 | 1.1 | 3.6 | 7.0 |
| 80 | 0 | 0 | 0.3 | 1.8 | 4.4 |
| 90 | 0 | 0 | 0 | 0.7 | 2.4 |
| 100 | 0 | 0 | 0 | 0 | 1.0 |
| 110 | 0 | 0 | 0 | 0 | 0.2 |
| 120 | 0 | 0 | 0 | 0 | 0 |
| 130 | 0 | 0 | 0 | 0 | 0 |

We raised the initial level by a factor of five, and so too the volume that must be drained, and, yet, it took only twice the total time to complete the process. Looking even more closely at the data, we note that in the same experiment for which the initial level was 50 cm, when the level in that experiment had fallen to 10 cm, it took another 60 seconds to completely drain the tank. In other words once the level gets to 10 cm it takes the same time to completion as if the experiment had begun at 10 cm. Therefore the first 40 cm flowed (fell) out of the tank in 70 seconds, but the final 10 cm took another 60 seconds to flow out. Looking across the data sets we see the same thing in each. The time required to go completion beginning at 20 cm is the same as the time required to empty the tank after having reached 20 cm beginning at 40 cm. But the time required to go from an initial level of 40 cm to 20 cm is just 30 seconds, or less than half the time required to drain the second 20 cm worth of fluid! This behavior had to have been very intriguing to Torricelli and the analysis must not have been obvious, at least at the outset of the work.

The relationships that we have just described in words are much easier to see if we plot the data as level versus time and do so all on one graph. We can use a few Mathematica functions to pull this all together. The data in the table has been entered as a matrix of levels at each time called “totdat”:

```
totdat =
{{0, 10, 20, 30, 40, 50},
{10, 6.8, 15.4, 24.2, 33.3, 42.5},
{20, 4.2, 11.3, 19.1, 27.2, 35.6},
{30, 2.3, 7.9, 14.6, 21.8, 29.3},
{40, 0.9, 5.1, 10.7, 16.9, 23.6},
{50, 0.2, 2.9, 7.3, 12.7, 18.5},
{60, 0, 1.3, 4.7, 9.0, 14.1},
{70, 0, 0.4, 2.6, 6.0, 10.2},
{80, 0, 0, 1.1, 3.6, 7.0},
{90, 0, 0, 0.3, 1.8, 4.4},
{100, 0, 0, 0, 0.7, 2.4},
{110, 0, 0, 0, 0, 1},
{120, 0, 0, 0, 0, 2},
{130, 0, 0, 0, 0, 0}};
```

The matrix form of the data needs to be transformed into data sets having each time and each level in pairs. We can do this in one small program as follows and the new data set will be called “sepdat” for the separated data:

```
sepdat = Table[Table[{totdat[[n]][[1]], totdat[[n]][[m]]}, {n, 1, Length[totdat]}], {m, 2, 5}]
{{(0, 10), (10, 6.8), (20, 4.2), (30, 2.3), (40, 0.9), (50, 0.2), (60, 0), (70, 0), (80, 0),
(90, 0), (100, 0), (110, 0), (120, 0), (130, 0)}, {(0, 20), (10, 15.4), (20, 11.3), (30, 7.9),
(40, 5.1), (50, 2.9), (60, 1.3), (70, 0.4), (80, 0), (90, 0), (100, 0), (110, 0), (120, 0),
(130, 0)}, {(0, 30), (10, 24.2), (20, 19.1), (30, 14.6), (40, 10.7), (50, 7.3), (60, 4.7),
(70, 2.6), (80, 1.1), (90, 0.3), (100, 0), (110, 0), (120, 0), (130, 0)}, {(0, 40), (10, 33.3),
(20, 27.2), (30, 21.8), (40, 16.9), (50, 12.7), (60, 9.0), (70, 6.0), (80, 3.6), (90, 1.8), (100, 0.7),
(110, 0), (120, 0), (130, 0))}
```

And then we can graph this data using ListPlot as follows:

```
ListPlot[Flatten[sepdat, 1],
PlotStyle -> PointSize[0.02],
Epilog -> {RGBColor[1, 0, 0],
Line[{{0, 10}, {120, 10}}]},
AxesLabel -> {"t/s", "h[t]/cm"}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_225_0.png)

For reference the red (mid gray in the print version) line across the data is set at the 10 cm level. With this, we can see that once this level is reached, then independent of the starting point, it takes 50 seconds to finish the process. So the fluid moving out of the vessel has no "memory" of the level at which the process was initiated. What we seek now is a relationship between the rate of change in level and the level in the tank, as suggested by the material balance and shown by the experimental data. We can get to this relationship by computing the rate of change in level as a function of time for each experiment and then plotting this for comparison.

The approximate rate of change can be computed from the data by taking the slope between successive data points and plotting this versus the time at that second point. We can write a function to do this and then plot the data. The algorithm for implementing this procedure on the set “sepdat” is:

Take the nth set of data, from this extract the (m+1) data pair and from this take the second number, subtract from this the second number from the mth data point of the first data set; divide this by the difference between the first number from the (m+1) pair from the nth set and the first number in the mth data pair of the nth set; do this for all n datasets and all m pairs in each set;

This is a good illustration of why natural language is cumbersome compared to the succinctness of mathematical expression. The function to do what is stated above is this:

```
rtot[x___,m_,n_]:= x[n][[m + 1]][[2]] - x[n][[m]][[2]]
x[n][[m + 1]][[1]] - x[n][[m]][[1]]
```

This is a numerical approximation to the derivative of the data level versus time. It is worth understanding because it is such a useful tool when analyzing data. The relationship is written in a general way that can be implemented often in our analyses. To implement this we simply place it inside a pair of nested Table commands. The inside command creates a loop around the m data pairs in each set and the outside command loops over the n data sets. Since we want the slopes associated with times for sepdat we also include a command that takes each of the times and pair it with a slope, that looks like this:

```
{ sepdat[[1]][[m + 1]][[1]], rtot[ sepdat,m,n ] }
```

```
{ time, numerical rate }
```

The following cell puts all of this together and makes a plot of the slopes versus time for each set of data. Each data set corresponds to a different initial level:

```
rtot[x___,m_,n_]:=
x[n][[m + 1]][[2]] - x[n][[m]][[2]]
x[n][[m + 1]][[1]] - x[n][[m]][[1]]
Table[
Table[{sepdat[[1]][[m]][[1]], rtot[sepdat, m, n]},
{m, 1, Length[sepdat[[1]]] - 1}], {n, 1, 4}];
ListPlot[Flatten[Abs[%, 1],
AxesLabel -> {"t/s", "|\frac{\Delta h(t)}{\Delta t}| (cm sec^{-1})"}],
PlotStyle -> PointSize[0.02],
PlotRange -> {(0, 130), (0, 0.7)}]
```

![](img/569f825c09fd7a09537e25a7bcf35cf2_227_0.png)

Now, each data set falls on a line and the slopes of each of these lines are identical. Because this is a plot of numerical rates versus time, the slopes of these plots are the approximate second derivative of the change in level with time.

From the graph we can see that the second derivatives are all constant and are each equal to the same value, or stated more precisely:

\(\frac{\Delta}{\Delta t} \left( \frac{\Delta h[i]}{\Delta t} \right) = \text{constant}\)

(or the second derivative is constant).

The constant we now realize involves the gravitational acceleration, g. Even without knowing this, it would be logical to replot the rate of change in level against the level rather than against the time. Our initial analysis of the system suggested this very approach, since level as a function of time is the key characterizing variable in this system. To do this, we reuse the last cell, but with a change in the table function to make the plot one of rate versus level rather than rate versus time. Hence, the line “sepdat[ { n } ][ { m } ][ { 2 } ].” becomes

```
rttot[x_, m_, n_]:=
x[[n]][[m + 1]][[2]] - x[[n]][[m]][[2]]
x[[n]][[m + 1]][[1]] - x[[n]][[m]][[1]]
```
