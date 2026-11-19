```
Ticks -> {{0, tf/2, tf}, Automatic}],

Plot[{cd r[V]}, {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Hue[0.4]},
PlotLabel -> {"cd", Hue[0.4]},
AxesLabel -> {"t,sec", "N_D[t]"},
Ticks -> {{0, tf/2, tf}, Automatic}],

Plot[{cp r[V]}, {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Hue[0.5]},
PlotLabel -> {"cp", Hue[0.5]},
AxesLabel -> {"t,sec", "N_p[t]"},
Ticks -> {{0, tf/2, tf}, Automatic}],

Plot[{cop r[V]}, {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Dashed, Hue[0.6]},
PlotLabel -> {"cop", Hue[0.6]},
AxesLabel -> {"t,sec", "N_op[t]"},
Ticks -> {{0, tf/2, tf}, Automatic}]
}
}
```

We will let the concentration of B in the reactor be 0.1 M, the volume will be 10000L and the feed of A will be 0.1 M also. We will feed 2 L per second. Here we see that the conversion is almost 100% of B and the yield of P is 97%.

```
Cao = 10^-10;
CAf = 0.1;
q = 2;
Cbo = .1;
```