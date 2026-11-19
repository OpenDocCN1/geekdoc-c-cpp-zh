```
cdss[t_] := (CAf q Ar + CDo V) / (q Ar + V);
```

```
Plot[{cbss[r], cdss[r]},
(r, 0, tmax),
PlotRange -> All,
PlotStyle -> {{Dashed, Hue[0.6]},
{Dashed, Hue[0.9]}},
AxesLabel -> {t, "Ci[t]"},
PlotLabel -> "Blue=Cb,Purple=Cd"]
]
semi[20000]
```

![](bbox=[0.25, 0.45, 0.8, 0.75])

And now we can compare the steady state to the full analytical solutions that we derived before.

```
Show[semi[20000], analytical[20000]]
```