```
{Ea, {0, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50,
60, 70, 80]}};
Show[%, PlotRange -> All,
Epilog -> {Line[{{310, 0}, {310, 35}}],
Line[{{320, 0}, {320, 35}}]}]]
```

![](bbox=[0.23, 0.25, 0.79, 0.53])

The most typical way to plot and show the temperature dependence of the rate constant as predicted by the Arrhenius expression, is to show the log of the rate constant against inverse temperature. This results in a linear function of temperature as follows:

```
A = 10^13;
R = 1.99;
Ea=.
Table[Table[{1/T // N, N[-Ea/(RT) + Log[A]]},
{T, 200, 100000, 10}],
{Ea, {0, 5 10, 15 20, 25, 30, 35, 40, 45, 50, 60]}};
ListPlot[%, AxesLabel -> {"T(K)", "Log[ k [ T ] ]"},
PlotRange -> All]
```