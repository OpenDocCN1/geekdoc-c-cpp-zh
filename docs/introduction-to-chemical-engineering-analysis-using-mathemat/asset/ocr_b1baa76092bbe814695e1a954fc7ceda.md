![](bbox=[0.236, 0.083, 0.803, 0.453])

On a computer, you will notice that as you slide the button, the value of ka is automatically updated. It is possible to add as many function variables as you desire and to make sliders of all of them. When done in this way, this code moves from a model to a simulation and even to a simple simulator of sorts.

We can modify the code to show the effect of the variation in ka on the concentration of the adsorbed species:

```
ads4[ka_]:=
Module[{max = 500000, kd = 1/10^5, Cstot = 1/10^9,
qf = 1500, q = 1500, Mw = 16, Pfi = 1.1, R = 82.05,
T = 300, ε = 0.4, V = 2 * 10^6, ρs = 2., As = 1.2 * 10^7,
b, ρgo, ρfi, ρfi, pi, ρpi, ρpj, ρpj, cj, ccj, res},
ρgo = MwPfi / RT;
ρfi = 0.9MwPfi / RT;
ρfj = 0.1MwPfi / RT;
```