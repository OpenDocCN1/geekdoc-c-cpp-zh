```
{Cg[1]'[r] == 2.0273 * 10^-7 + 24000.Cs[1][r] + Cg[1][r](-0.000747 + 240000.Cs[1][r]),
Cs[1]'[r] == 1.00 * 10^-11 Cg[1][r] - 0.01 Cg[1][r] -
0.001 Cs[1][r], Cg[1][0] == 0, Cs[1][0] == 0),
{Cg[1][r], Cs[1][r]}, {r, 0, tmax});
Plot[solns[[1, 1, 2]], {r, 0, tmax}, PlotRange -> All]
```

![](bbox=[0.253, 0.256, 0.796, 0.523])

We see numerical instability in the result. We could explore different methods of numerical solution, i.e. extended Runge-Kutta, and others, but we have another way to handle this problem and that is to non-dimensionalize the equations. By non-dimensionalizing, the parameters are lumped and the equations are often less stiff. Also, the values of the dependent variable functions will fall on the domain between zero and one.

We will begin with the equation for the surface concentration in any cell n:

```
∂t Cs[n][r][t] == ka(CsTot - Cg[n][r][t] Cs[1][r] - kd Cs[1][t]
```

In this case we will first divide through by Cstot, that will give us a new variable that we will call the fractional surface concentration,

```
∂t frs[n][r][t] == (ka Cg[1][r][t] (1 - frs[n][r][t]) - kd frs[n][r][t])
```

Next, we convert the gas phase concentration Cg [n ] [ t ] in a fractional concentration by multiplying it by unity in the form of Cg[0][t] / Cg[0][t], which is the concentration in the supply stream