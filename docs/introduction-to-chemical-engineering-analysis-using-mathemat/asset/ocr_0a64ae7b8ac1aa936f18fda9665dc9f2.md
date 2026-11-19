```
As = 1.2 10^7(* cm^2 g^-1 *);
C_stot = 1. 10^-9(* g / cm^2 *);
tmax = 150000
150000
```

We can set up the solution and representation of the solutions graphically as follows. We clear the key variable names. Then we set up the solution of the differential equations. These are entered as we developed them. The initial conditions are that density of the gas in the vessel is based on the pressure being at 1 atm, which gives us \(\rho_{go}\). We have set the initial surface concentration of the adsorbate on the adsorbent surface to zero.

```
Clear[$\rho$g, cs, t]
b = NDSolve[
{
\(\partial_t \rho g[r] == (\frac{\rho f - \rho g[r]}{\epsilon V} q - \frac{(1 - \epsilon) \rho s A s}{\epsilon} (k a \rho g[r] (C_{stot} - c s[r]) - k d c s[r]),
\(\partial_t c s[r] == (k a \rho g[r] (C_{stot} - c s[r]) - k d c s[r]),
\(\rho g[0] == \rho g0,
c s[0] == 0,
{\rho g[r], c s[r]}, {t, 0, tmax}]
\(\rho \rho g[t_] := Evaluate[\rho g[r] /. b]
c c s[t_] := Evaluate[c s[r] /. b]
{{\rho g[r] -> InterpolatingFunction[[]][t], c s[r] -> InterpolatingFunction[[]][t]}}
```

The numerical solutions are given function names, \(\rho \rho g [t]\) and ccs [t]. Three plots of \(\rho \rho g [t]\) are given with a decreasing range of the ordinate to see the behavior. We have included a horizontal line corresponding to the density of the feed gas. With the surface concentration, we plot the actual values of cs [t] and the value ratioed to C_stot. In both graphs the maximum concentrations are included as a horizontal line.

```
b1 = Plot[\(\rho \rho g[t], {t, 0, tmax}],
AxesLabel ->
{"t (s)", "conc in the gas phase (g/cm^3)"},
```