```
kd = 0.001;
q = 1.;
Δz = 633./nmax;
Acr = 3160.;
Cg[0][r] = 4 10^-4;
θ = Acr Δz / q nmax;
frg[0][r] = 1;
des = Table[{δ, frg[n][r] == (frg[n - 1][r] - frg[n][r]) -
(1 - ε / e) (kaθ ρAs AsCstotfrg[n][r] (1 - frs[n][r]) -
kdθ ρAs Cstot frs[n][r] / Cg[0][r]),
∂, frs[n][r] ==
(kaθ Cg[0][r][frg[n][r](1 - frs[n][r]) -
kdθ frs[n][r]),
frg[n][0] == 0, frs[n][0] == 0}, {n, 1, nmax}];
vars = Flatten[Table[{frg[n][r], frs[n][r]},
{n, 1, nmax}]];
cstrs = Flatten[des];
solns = NDSolve[cstrs, vars, {t, 0, tmax}];
gfr = Table[Plot[solns[[1, n, 2]], {t, 0, tmax},
PlotRange -> {{0, tmax}, {0, 1.1}}],
AxesLabel -> {t, frg[n]}, {n, 1, 2nmax, 2}]
sfr = Table[Plot[solns[[1, n, 2]], {t, 0, tmax},
PlotRange -> {{0, tmax}, {0, 1.1}}],
AxesLabel -> {t, frs[n]}, PlotStyle -> Hue[0.1]],
{n, 2, 2nmax, 2}]
```