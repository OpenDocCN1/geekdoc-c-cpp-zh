The tank has a volume of 1000 ft³. If the tank had straight sides, it would be rectangular and the volume would be 2 W L H or 2000 ft³. The next step is to create a function for the level and another for the volume. We will call these “htt” and “vtt” where the t stands for triangular trough. Then we can plot the level in the tank as a function of time with a linear rise for comparison and the maximum level marked:

```
htt[t_] := Sqrt[H Q t / (W L)]
vtt[t_] := W L / H htt[t]^2
(* This is the plot of the level in the triangular trough *)
plhtt = Plot[htt[t], {t, 0, 200],
PlotStyle -> Hue[0.06],
AxesLabel -> {"t / min", "h[t] / ft"}];
Show[plhtt, Graphics[Line[{{0, 0}, {200, 100}]]],
Graphics[{Dashed, Line[{{0, 0}, {200, 100}}]}]]
]
```

![](bbox=[0.15, 0.52, 0.8, 0.82])

The Show command in the last script, combines the plot of htt[t] with a horizontal line indicating the highest level in the tank and with a line that corresponds to a linear filling of the