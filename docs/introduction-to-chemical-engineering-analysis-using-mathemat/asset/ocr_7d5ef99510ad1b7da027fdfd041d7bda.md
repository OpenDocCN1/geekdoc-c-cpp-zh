```
Ao = 0.1 A;
g = 9.8;
ho = 10;
tmax = 100;
Vo = Aho;
γ = 9;
cso = 0.5;
ρ[t_]:=ρo + γ cs[t]
a5 = NDSolve[{
∂t[V[r][t][r]] == ρoql - ρ[t][r] β Ao,
V[0] == Vo,
∂t[cs[r][V[t][r]]] == -cs[t][r] β Ao,
cs[0] == cso,
∂t[cl[t][V[t][r]]] == ρoql - cl[t][r] β Ao,
cl[0] == ρ[0] - cs[0]
{V[t][r], cs[t][r], cl[t][r]},
{t, 0, tmax}];
Vn[t_]:=Evaluate[V[t][r] /. a5]
pia5V = Plot[{Vn[t] / Vo}, {t, 0, tmax},
PlotLabel -> "Vn[t] / Vo vs t",
PlotStyle -> {{Dashing[{0.15, 0.05}], Hue[.6]}},
PlotRange -> {{0, tmax}, {0, 1.2}}, Frame -> True];
csn[t_]:=Evaluate[cs[t][r] /. a5]
cln[t_]:=Evaluate[cl[t][r] /. a5]
pia5C = Plot[{cln[t], csn[t][r]}, {t, 0, tmax},
PlotStyle -> {{Dashing[{0.15, 0.05}], Hue[0.3]},

```