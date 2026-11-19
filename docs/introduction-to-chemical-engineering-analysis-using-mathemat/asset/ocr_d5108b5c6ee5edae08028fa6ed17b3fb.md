This can be solved numerically for specific value of the parameters. We then evaluate this the new definition of h [ t ] and call it hsin [ t ] to distinguish it from the earlier work we have done. We make similar changes to the plot names. The value for qo is taken as 20 to be that same and the constant flow case. The magnitudes of α and β are taken to be the same as they were in Chapter 2.

```
Clear[α, β, g, q, qo, b, Ao, A, h]
r = 2;
A = N [π r^2 ];
Ao = 0.01 A;
b = 1;
g = 9.80;
qo = 2;
α = .25;
β = .01;
tmax = 10000;
soln0 =
NDSolve
{ ∂h[r] == (qo(1 + αSin[βt]) - bAo√(2gh[r])) / A,
h[0] == 0, h[r], {t, 0, tmax}];
hsin[t_]:=Evaluate[h[r]/.soln0]
qin[r_]:=qo(1 + αSin[βt])
qexsin[t_]:= bAo
plqsinin = Plot[qin[r], {t, 0, tmax},
AxesLabel -> {"t/sec", "qin[t]/m sec^-1"},
PlotStyle -> Hue[0.6], PlotRange -> {{0, tmax}, {0, 3}},
PlotRange -> All]
plhsin = Plot[hsin[r], {t, 0, tmax},
```