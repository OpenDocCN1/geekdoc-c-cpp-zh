```
ListPlot[Table[{t, denomCa[r]}, {t, 0, 1700, 10}],
PlotLabel -> " denomCa[t]"];
ListPlot[Table[{t, (numCa[r]/denomCa[r])},
{r, 0, 1700, 10}, PlotLabel -> "Ca[t]"],
PlotStyle -> Hue[0.8];
Show[{%%, %%, %, %,
PlotLabel ->
"numCa[t](red), denomCa[t](blue), Ca[t](purple)"]
```

![](bbox=[0.255, 0.345, 0.795, 0.615])

Thus, we have analytical solutions, but they are unusable at early times. If we drop the points before t = 3000, then the shapes of the functions for concentration are as follows:

```
CAf = 1.;
CAo = 0.;
CBo = .1;
CDo = 0.;
kab = .1;
qA = .001;
```