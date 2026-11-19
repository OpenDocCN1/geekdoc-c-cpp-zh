```
ε = .5;
Cstot = 1 * 10^-9;
ka = .01;
kd = 0.001;
Cgo = 10^-9;
q = 1000.;
Δz = 633./nmax;
Acr = 3117 .;
Cg[0][1] = 4 * 10^-4;
q / (Δz Acr);
q / ((Δz Acr))/N;
nmax = 1;
```

```
Table [ ∂zCg[n][1][r] == ((Cg[n - 1][1][r] - Cg[n][1][r])q) / ΔzAcr - (1/ε)(1 - ε)ρs As
(kaCg[n][1][r](Cstot - Cs[n][1][r]) - kdCs[n][1][r]),
{n, 1, nmax}//N//Simplify
```

```
Table [ ∂zCs[n][1][r] == kaCg[n][1][r](Cstot - Cs[n][1][r]) -
kdCs[n][1][r], {n, 1, nmax}//N//Simplify
```

```
{Cg[1.1'[r] == - 2.0273 * 10^-7 + 24000.Cs[1.1][r] + Cg[1.1][r](-0.000746827 +
240000.Cs[1.1][r])}
{Cs[1.1'[r] == Cg[1.1][r](1.0000 * 10^-11 - 0.01Cs[1.1][r]) - 0.001Cs[1.1][r]}
```

The coefficients are very different - orders of magnitude different. This means that this is
a stiff set of equations. We also know from the analytical solution that under some circum-
stances there are jump discontinuities. So, a solution for these equations may be problematic
to implement. Let's see what happens when we have just two equations for one cell.

```
solns =
NDSolve[
```