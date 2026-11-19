In that example, we set the value of the volumetric flow rate to 1, if we want to know if the analysis is stable, we can test it with a much larger value of q. Here we use a value of 40,000:

```
Clear[ka, kd, Cg, Cs, Cgo, Cg0, Δz, Acr, q, ρs,
As, Cstot , ε, nmax, solns, frg, frs]
tmax = 750;
nmax = 10;
ρs = 2;
As = 1.210^7;
ε = .5;
Cstot = 10^-9;
ka = 100;
kd = 0.001;
q = 40000;
Δz = 633./nmax;
Acr = 3160.;
Cg[0][t] = 4 10^-4;
θ = \frac{Acr Δz}{q nmax}
frg[0][t] = 1;
des = Table [{δ, frg[n][t]} == ((frg[n - 1][t] - frg[n][t]) -
\left( \frac{1 - ε}{ε} \right) (ka θ ρs As Cstot frg[n][t] (1 - frs[n][t]) - \frac{kd θ ρs As Cstot}{Cg[0][t]} frs[n][t] ),
∂, frs[n][t] == (ka θ Cg[0][t] frg[n][t] (1 - frs[n][t]) - kd θ frs[n][t]),
frg[n][0] == 0, frs[n][0] == 0}, {n, 1, nmax}];
vars = Flatten[Table[{frg[n][t], frs[n][t]},
{n, 1, nmax}]];
cstrs = Flatten[des];
solns = NDSolve[cstrs, vars, {t, 0, tmax}];
gfr = Table[Plot[solns[[1, n, 2]], {t, 0, tmax}],
```