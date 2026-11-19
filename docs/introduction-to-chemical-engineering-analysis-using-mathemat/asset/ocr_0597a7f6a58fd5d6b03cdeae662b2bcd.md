```
CA[t_]:=Evaluate[A[t]/.sln];
CR[t_]:=Evaluate[R[t]/.sln];
COP[t_]:=Evaluate[OP[t]/.sln];
```

```
{Print["Selectivity to R =",
Round[(CR[tf]/(CR[tf] + COP[tf]) .01]100*"%"];
Print["Selectivity to OP =",
Round[COP[tf]/(CR[tf] + COP[tf]) .01]100*"%"];
```

```
a = Plot[CA[t], {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Dashed, Hue[1]},
PlotLabel -> "CA[t]"],
```

```
r = Plot[CR[t], {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Hue[0.25]}, PlotLabel -> "CR[t]"],
```

```
op = Plot[COP[t], {t, 0, tf}, PlotRange -> All,
PlotStyle -> {Hue[0.6]}, PlotLabel -> "COP[t]"],
Show[a, r, op]
}]
```

We begin with a high initial concentration of A and low volume:

```
dileffect[100, 1, 200]
```

Selectivity to R =[13.%]

Selectivity to OP =[87.%]