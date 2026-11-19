```
cA[z_, t_] := Evaluate[ca[z, r]/.solns[[1]]]
cB[z_, t_] := Evaluate[cb[z, r]/.solns[[1]]]
cD[z_, t_] := Evaluate[cd[z, r]/.solns[[1]]]
cE[z_, t_] := Evaluate[ce[z, r]/.solns[[1]]]
```

```
a = Plot3D[cA[z, r], {z, 0, zmax}, {r, 0, tmax},
AxesLabel -> {"z", "r", "cA"},
ViewPoint -> {1, -2, 2},
PlotPoints -> 20,
Ticks -> {Automatic, Automatic, {0, 0.5, 1}};
```

```
b = Plot3D[cB[z, r], {z, 0, zmax}, {r, 0, tmax},
AxesLabel -> {"z", "r", "cB"},
ViewPoint -> {1, -2, 2}, PlotPoints -> 20,
Ticks -> {Automatic, Automatic, {0, 0.5, 1}};
```

```
d = Plot3D[cD[z, r], {z, 0, zmax}, {r, 0, tmax},
AxesLabel -> {"z", "r", "cD"},
PlotPoints -> 20,
Ticks -> {Automatic, Automatic, {0, 0.5, 1}};
```

```
e = Plot3D[cE[z, r], {z, 0, zmax}, {r, 0, tmax},
AxesLabel -> {"z", "r", "cE"},
PlotPoints -> 20,
Ticks -> {Automatic, Automatic, {0, 0.5, 1}};
```

```
Show[GraphicsGrid[{{a, b}, {d, e}}]]
```