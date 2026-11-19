```
cl[0] == clo,

∂r(VII[r]) == -K Ai(csat[a,b,Ksp]-cl[r]) / ρsalt,
VII[0] == VII0;

(* Numerical solutions of the equations and their assignments to functions *)
soln = NDSolve[
eqns,
{VI[t], VII[t], cl[r]},
{t, 0, tmax}];

(* Here we assign the solutions to functions *)

cOne[t_]:=Evaluate[cl[t]/.soln[[1]]]
vOne[t_]:=Evaluate[VI[t]/.soln[[1]]]
vTwo[t_]:=Evaluate[VII[t]/.soln[[1]]]
Plot[N/cOne[t], {t, 0, tmax},
PlotRange -> {{0, tmax}},
{0, cOne[tmax]}],
AxesLabel -> {t, "c'_salt[t] y" },
PlotStyle -> Hue[0.4]]
Plot[vTwo[t]/Ai, {t, 0, tmax},
PlotRange -> {{0, tmax}},
{0, vTwo[0]/Ai}],
AxesLabel -> {t, "TH[t] y" },
PlotStyle -> Hue[0.9],
PlotLabel -> "Change in salt slab thickness, TH/cm"
]
```