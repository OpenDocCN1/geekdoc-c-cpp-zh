The code for doing all of this is shorter than the description of it. Once it is written we can use it over and over again. We could also put it into non-dimensional form, if we chose to, but instead we will make our comparisons in real time and concentration. Recall that “a” and “b” are the splits – these are entered as fractions, but they must sum to unity.

To check ourselves in the first case, we set the splits to one half each and the volumes are equal. We compare the concentration versus time curve for this case versus that for the one tank. We do all the calculations for the two tank case and then end off with a graph comparing it to the one tank case.

```
Clear[a, b]
Remove[c dye2b]
a = 1/2;
b = 1/2;
c dye2a[t_] := (a eqex V1 m dye (UnitStep[t] - UnitStep[to])) / V1
c dye2b[t_] := (b eqex V1 m dye (UnitStep[t] - UnitStep[to])) / V2
m dye = 10;
q ex = 1;
V1 = 50;
V2 = 50;
to = -5;
pl2 = Plot[{c dye2a[r], c dye2b[r]}, {t, -100, 500],
AxesLabel -> {t, "c dye[t]"},
PlotStyle -> {Hue[0.4], Hue[0.6]}, PlotRange -> All];
pl2b = Plot[((a c dye2a[r] + b c dye2b[r]) / (a + b)), {t, -100, 500],
AxesLabel -> {t, "c dye[t]"}, PlotStyle -> {Hue[0.5]},
PlotRange -> All];
```