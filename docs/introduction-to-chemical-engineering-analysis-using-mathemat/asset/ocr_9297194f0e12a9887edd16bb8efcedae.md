```
cH2[t_]:=Evaluate[CH2[t]/.ethane];
cCH3[t_]:=Evaluate[CCH3[t]/.ethane];
cC2H6[t_]:=Evaluate[CC2H6[t]/.ethane];
cH[t_]:=Evaluate[CH[t]/.ethane];
```

```
{Plot[{cCH3[t]*10^8, cC2H6[t]*10^8, cH[t]*10^8},
{t, 0, tmax}, PlotRange -> All,
PlotLabel -> {"cCH3[t]", Hue[0], "cC2H6[t]",
Hue[0.3], "cH[t]", Hue[0.6]},
PlotStyle -> {Hue[0], Hue[0.3], Hue[0.6]},
AxesLabel -> {{"t(sec)"}, {"(mol/L)*10^8"}}],
```

```
Plot[{cC2H6[t], .98cC2H6[t], cCH[t], cCH[t]},
{t, 0, tmax}, PlotRange -> All,
PlotLabel -> {"cC2H6[t]", Hue[0], "cC2H6[t]",
Hue[0.6], "cCH[t]", Hue[0.5], "cCH[t]",
Hue[0.8]},
PlotStyle -> {Hue[0], Hue[0.6], Hue[0.5],
Hue[0.8]},
AxesLabel -> {{"t(sec)"}, {"(mol/L)*10^8"}}],
```

```
Plot[{Co * 30, cC2H6[t] * 30, .98cC2H6[t] * 28,
cCH3[t] * 16, cH2[t] * 2, cCH3[t] * 15, cC2H6[t] * 29,
cH[t] * 1}, {t, 0, tmax}, PlotRange -> All,
PlotLabel ->
"mC2H6[t],mC2H6[t],mCH3[t],mH2[t],mCH3[t],mC2H6[t],
t,mH[t]"],
AxesLabel -> {{"t(sec)"}, "mi (g)"},
```