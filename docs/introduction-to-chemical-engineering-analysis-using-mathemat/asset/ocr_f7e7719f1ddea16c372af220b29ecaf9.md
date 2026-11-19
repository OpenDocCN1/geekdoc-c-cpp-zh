the rate output:

Rate of Accumulation = { Rate of Input - Rate of Output }

The individual components of this equation for profit can be written in terms of a preset time over which we will evaluate the project, tp, and the relevant parameters and variables of the problems. Let's assume we are still considering the same simple reaction as before and the reactor is a steady state CSTR, then we have the following terms:

+   $ Value of Product = C_B q \frac{\$}{molB} t_p
+   $ Cost of Reactants = C_Af q \frac{\$}{molA} t_p
+   $ Investment in Reactor = V_{reactor}\alpha
+   $ Cost of Reactor Operation = t_p \beta
+   $ Net Profit = C_B q \frac{\$}{molB} t_p - C_Af q \frac{\$}{molA} t_p - V_{reactor}\alpha -t_p \beta
+   C_B = C_Af X_A \quad V_{reactor} = \frac{q X_A}{k(1-X_A)}
+   $ Net Profit = C_Af X_A q \frac{\$}{molB} t_p - C_Af q \frac{\$}{molA} t_p - \frac{q X_A}{k(1-X_A)}\alpha -t_p \beta
+   $ Net Profit = C_Af q t_p (X_A \frac{\$}{molB} - \frac{\$}{molA} - \frac{\beta}{C_{Aq}}) - \frac{\alpha q X_A}{k(1-X_A)}

This equation now allows us to compute an optimum in profit as a function of the conversion, or in other words as a function of the reactor size or holding time.

```
netprofit[Caf_,q_,t_,Sa_,Sb_,k_,$,Sv_,tx_]:=
Caf q t ((xa/(5b)) - 1/Sa) - q(xa)/(k(1-xa)Sv) - t/$
netprofit[Caf, q, t, $a, $b, k, $, $v, t, x]
```

```
SetOptions[Plot, AxesStyle -> {Thickness[0.01]},
PlotStyle -> {Thickness[0.006]},
DefaultFont -> {"Helvetica", 17}];
```