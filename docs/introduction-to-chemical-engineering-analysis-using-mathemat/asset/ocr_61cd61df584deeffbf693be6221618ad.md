```
```
CD'[r]V == +k1CA[r]CB[r]V - k2CD[r]V -
k3CD[r]^2 V,
CP'[r]V == +k2CD[r]V,
COP'[r]V == +k3CD[r]^2 V,
CA[0] == Cao,
CB[0] == Cbo, CD[0] == 0., CP[0] == 0.,
COP[0] == 0.,
{CA[r], CB[r], CD[r], CP[r], COP[r],
{r, 0, tf}};
```
```

```
```
ca[t_]:=Evaluate[CA[r]/.sln];
cb[t_]:=Evaluate[CB[r]/.sln];
cd[t_]:=Evaluate[CD[r]/.sln];
cp[t_]:=Evaluate[CP[r]/.sln];
cop[t_]:=Evaluate[COP[r]/.sln];
```
```

```
```
{Print["Conversion =",
Round[(1 - (cb[tf] / Cbo)), 0.001] 100*"%"}];
```
```

```
```
Print["Selectivity to D =",
Round[(cd[tf]/(cd[tf] + cp[tf] + cop[tf])),
0.0001|100*"%"];
```
```

```
```
Print["Selectivity to P =",
Round[(cp[tf]/(cd[tf] + cp[tf] + cop[tf])), 0.01]
100*"%"];
```
```

```
```
Print["Selectivity to OP =",
Round[(cop[tf]/(cd[tf] + cp[tf] + cop[tf])), 0.01]
100*"%"];
```
```