therefore

\(-\frac{2}{3} \partial_t C_{2,H_6}[t] = \partial_t C_{2,H_7}[t] = \partial_t C_{3H_1}[t] = 2 \partial_t C_{H_2}[t]\)

The second order rate constant can be estimated from theoretical considerations that are beyond the scope of this text. Consulting “Kinetics and Mechanism,” by J. W. Moore and R. G. Pearson, pg. 173 the A-factor for this constant (k10) should be about 10^13 per second and the activation energy can be set equal to the bond energy of a carbon-carbon bond. Hence, this very simple model will look as follows:

```
tmax = 4000;
k1o = 10^13;
Co = 3;
k1 = k1oExp[-243000/8.314/800];
(* Ea ≈ BondEnergy *)
eqns = { 2/3 ∂_t C_{2,H_6}[t] == -k1 C_{2,H_6}[t],
∂_t C_{3H_1}[t] == k1 C_{2,H_6}[t],
∂_t C_{2,H_4}[t] == k1 C_{2,H_6}[t] ,
2 ∂_t C_{H_2}[t] == k1 C_{2,H_6}[t],
C_{2,H_6}[0] == Co, C_{3H_1}[0] == 0, C_{2,H_4}[0] == 0,
C_{H_2}[0] == 0 } ;
vars = { C_{2,H_6}[t], C_{3H_1}[t], C_{2,H_4}[t], C_{H_2}[t] } ;
ethane = NDSolve[eqns, vars, {t, 0, tmax}];
cc_{2,H_6}[t_]:=Evaluate[ C_{2,H_6}[t]/.ethane]
cc_{2,H_4}[t_]:=Evaluate[ C_{2,H_4}[t]/.ethane]
c_{3H_1}[t_]:=Evaluate[ C_{3H_1}[t]/.ethane]
c_{H_2}[t_]:=Evaluate[ C_{H_2}[t]/.ethane]
Plot[ C_{2,H_6}[t], {t, 0, tmax}, PlotRange -> All,
PlotLabel -> "C_{2,H_6}[t]"]
Plot[ [c_{2,H_1}[t], {t, 0, tmax}, PlotRange -> All,
```