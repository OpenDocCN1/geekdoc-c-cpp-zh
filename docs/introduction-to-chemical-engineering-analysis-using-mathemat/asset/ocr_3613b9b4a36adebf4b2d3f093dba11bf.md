tions are stable. We can plot the initial times to see just how unstable they are:

```
CAf = 1 .;
CAo = 0.0;
CBo = 0.1;
CDo = 0.0;
kab = .1;
qA = .001;
V = 100;
tmax = 2500;
Table[{r, ca[r], cb[r], cd[r]},
{r, 0.0000000001, tmax, 200}]
Plot[{ca[r], cb[r], cd[r]},
{r, 0.0, tmax}],
PlotStyle -> {Hue[0.3], Hue[0.6], Hue[0.9]},
AxesLabel -> {t, "Ci[t]"},
PlotLabel -> "blue=Cb, purple=Cd, green=Ca",
PlotRange -> {{0, tmax}, {0, 0.3}}]
Plot[{ca[r], cb[r], cd[r]},
{r, 0.0, tmax}],
PlotStyle -> {Hue[0.3], Hue[0.6], Hue[0.9]},
AxesLabel -> {t, "Ci[t]"},
PlotLabel -> "blue=Cb, purple=Cd, green=Ca",
PlotRange -> All]
```

```
{{1. x 10^-10, 1.01915 x 10^-13, 0.1, -1.00017 x 10^-13},
{200., 0.626274, 0.724274, -0.624274},
{400., 4.94404, 5.04004, -4.94004},
{600., 33.6032, 33.6972, -33.5972},
{800., 216.37, 216.462, -216.362},
```