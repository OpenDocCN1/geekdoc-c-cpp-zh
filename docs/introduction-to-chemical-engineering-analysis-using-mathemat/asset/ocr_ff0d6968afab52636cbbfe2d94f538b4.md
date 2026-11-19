```
\partial_t(c[r]V[r]) == \rho oql - c[r]b\Ao,
cl[0] == \rho o },
{V[r], cs[r], cl[r]},
{t, 0, tmax}]:
```

These equations define the functions for volume and concentration.

```
Vn[t_]:=Evaluate[V[r]/.a3]
csn[t_]:=Evaluate[cs[r]/.a3]
cln[t_]:=Evaluate[cl[r]/.a3]
```

We plot the time-dependent volume and concentration functions.

```
pla3V = Plot[{Vn[t]/Vo}, {t, 0, tmax},
PlotLabel -> {"Vn[t]/Vo versus t"},
PlotStyle -> {{Dashing[{0.15, 0.05}], Hue[.6]}},
PlotRange -> {{0, tmax}, {0, 1.2}}, Frame -> True]
```

```
pla3C = Plot[{cln[r], csn[r]}, {t, 0, tmax},
PlotStyle -> {{Dashing[{0.15, 0.05}], Hue[0.3]}},
{{Dashing[{0.15, 0.05}], Hue[0.5]}},
PlotLabel -> {y="=y", "green=cl[t],aqua=cs[t]"},
Frame -> True]
```