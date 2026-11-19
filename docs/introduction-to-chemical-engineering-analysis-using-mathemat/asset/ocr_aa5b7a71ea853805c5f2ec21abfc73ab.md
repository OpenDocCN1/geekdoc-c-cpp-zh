and occupying the (1 - ε) of the reactor volume. We can substitute into these equations the kinetics we just derived:

```
\frac{dC_A \epsilon V}{dt} = (C_{Af} - C_A) q \cdot (1 - \epsilon) \frac{k K_A C_A}{1 + K_A C_A} V \\
\frac{dC_B \epsilon V}{dt} = - C_B q + (1 - \epsilon) \frac{k K_A C_A}{1 + K_A C_A} V
```

The integration of these two equations in time will show us how long it will take the reactor to achieve a steady state conversion of A and production of B.

The first step is to set up a solution to these equations and a graphical display of the results. Using NDSolve, we can solve these time dependent equations to find the concentrations as functions of time. We make a new Module function, cstr4 to handle this.

```
cstr4[k_, K1_, q_, tmax_]:=
Module[
(Caf = 1, V = 1000, Cao = 0, Cbo = 0, ε = .4, solns,
Ca, Cb, CA, CB, r),
solns = NDSolve[{
εCa'[r]==-(Caf - Ca[r]) q/V - (1 - ε) k K1 Ca[r] / (1 + K1 Ca[r]),
εCb'[r]==- Cb[r] q/V + (1 - ε) k K1 Ca[r] / (1 + K1 Ca[r]),
Ca[0]==Cao, Cb[0]==Cbo},
{Ca[r], Cb[r]}, {r, 0, tmax}];
CA[r] = Evaluate[Ca[r]/.solns];
CB[r] = Evaluate[Cb[r]/.solns];
Plot[{CA[r], CB[r]}, {r, 0, tmax},
Ticks -> {{0, tmax/2, tmax}, {0, .5, 1}},
PlotStyle -> {Hue[0], Hue[.6]},
PlotRange->{{0, tmax}, {0, Caf}},
```