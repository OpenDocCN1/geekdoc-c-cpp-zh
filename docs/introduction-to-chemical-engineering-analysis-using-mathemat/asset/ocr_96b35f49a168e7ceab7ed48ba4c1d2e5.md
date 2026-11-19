```
c1[t_]:=Evaluate[c[r]/bugs1];
{pa1 = Plot[a1[r], {t, 0, tmax},
PlotStyle -> Hue[0.0],
PlotRange -> {{0, tmax}, {0, b1[0][[1]][1]}}];
pb1 = Plot[b1[r], {t, 0, tmax},
PlotStyle -> Hue[.3];
pc1 = Plot[c1[r], {t, 0, tmax}];
Show[{pa1, pb1, pc1},
PlotLabel -> tmax=" tmax,a[t]; b[t];grn, c[t];blk"]]
```

Here are the parameters that can be varied in microbes[$\mu$, n, K, k, tmax] and we test the function to be sure it provides the expected output:

```
microbes[1, 2, .05, .1, 500][[1]]
```

![](bbox=[0.15, 0.52, 0.8, 0.8])

The Manipulate function allows us to vary any of the parameters in microbes. Here we manipulate small k, the rate constant.