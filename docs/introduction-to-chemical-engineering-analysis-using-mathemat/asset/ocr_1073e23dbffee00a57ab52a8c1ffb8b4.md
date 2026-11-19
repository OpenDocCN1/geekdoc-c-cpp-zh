```
Vo = 1000;
qf = .22;
b = 0.0498;
tf = 10000;
slns = NDSolve[
{ρ[r] == ρo + bCH[r],
∂r(CH[r]V[r] == CHq[r] - k1CHS[r]V[r],
∂r(ρ[r]V[r]) == ρHq[r],
∂r(CH[r]V[r]) == +k1CHS[r]V[r],
q[r] == If[CH[r] <= 10, qf, 0], ρ[0]==ρo,
CHS[0] == 0, CH[0] == 10^-7, V[0] == Vo, q[0] == qf} ,
{ρ[r], CHS[r], CH[r], V[r]}, {t, 0, tf}];
ρsol[t_]:=Evaluate[ρ[r]/.slns]
CH2SO4[t_]:=Evaluate[CHS[r]/.slns]
CH+[t_]:=Evaluate[CH[r]/.slns]
Vsol[t_]:=Evaluate[V[r]/.slns]
NSolve[∂tρsol[r] == 0, t]
{{t -> 5200.38}}
```

This provides the functional solutions and the time at which the feed goes to zero, i.e. when the density maximizes at 5200 seconds. Now we need to plot these results to see what they look like.

```
Plot[ρsol[r], {t, 0, tf}, PlotRange -> All,
AxesLabel -> {"t (sec)", "ρ[t ] (g/cm^3)"},
Epilog -> {{Dashed, Line[{{0, 1.525}, {tf, 1.525}}]},
{Dashed, Line[{{5200, 1.02}, {5200, 1.525}}]}}]
Plot[Vsol[r][t], {t, 0, tf}, PlotRange -> All,
```