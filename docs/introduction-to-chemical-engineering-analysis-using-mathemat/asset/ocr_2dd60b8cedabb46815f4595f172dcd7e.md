```
fns = Table[Evaluate[hx[t/.solns[[n]]]][[1]],
{n, 1, Length[sols]}];
plots = Table[Plot[fns[[n]]], {t, 0, tmax},
PlotRange -> {{0, tmax}, {0, 20}}, PlotStyle -> Hue[n/10]]
], {n, 1, Length[sols]}];
```

```
Show[plots]
```

![](bbox=[0.2, 0.28, 0.82, 0.58])

This set of plots shows that as the magnitude of K increases the deviation of level around the mean value decreases. As beautiful as this visualization is, it is easier to see the effect by showing the plots for K equal to zero and K equal to 2.5:

```
Show[Plot[fns[[1]]], {t, 0, tmax},
PlotRange -> {{0, tmax}, {0, 20}},
PlotStyle -> Hue[1/10]],
Plot[fns[[Length[sols]]]], {t, 0, tmax},
PlotRange -> {{0, tmax}, {0, 20}},
PlotStyle -> Hue[Length[sols]/10]],
PlotLabel -> "Blue=Controlled"]
```