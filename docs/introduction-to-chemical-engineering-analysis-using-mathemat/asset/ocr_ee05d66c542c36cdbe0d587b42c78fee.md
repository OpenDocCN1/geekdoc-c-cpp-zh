```
AxesLabel -> {"t,sec", "Np[t]"}],

Plot[{cop[r]V}, {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Dashed, Hue[0.6]},
PlotStyle -> {Dashed, Hue[0.6]},
PlotLabel -> ("cop", Hue[0.6]),
AxesLabel -> {"t,sec", "Nop[t]"}]}
]
```

The first run of this model will be done with the concentrations of A and B fixed at 1 M and the volume at 1000 L. The conversion is 95.2% the yield of P is 38% and of OP its 57%. If P is preferred, then this is not a good result (see below).

```
CVBR[1, 1, 1000, 2000]

Conversion ={95.2%}

Selectivity to D ={0.12%}

Selectivity to P ={40.%}

Selectivity to OP ={60.%}

Yield of P ={38.%}

Yield of OP ={57.%}
```