r_{A \to B, surf} = \frac{k_{A \to B, surf} K_A C_{tot} \left( C_A - \frac{C_B}{K_{eq}} \right)}{1 + C_A K_A + C_B K_B} \text{ (Bring } K_A \text{ out to the front)}
r_{A \to B, surf} = \frac{k_{f,AB} \left( C_A - \frac{C_B}{K_{eq}} \right)}{1 + C_A K_A + C_B K_B} (k_{A \to B, surf} K_A = k_{f,AB})

The product k_{A \to B, surf} K_A C_{tot} is usually taken as the "global" forward rate constant on the surface, k_{f,AB}. Now we can proceed to see how this equation behaves.

Consider a batch reactor of volume V, into which the catalyst that does the conversion of A to B has been placed. The catalyst occupies a fraction (1 - ε) of the reactor volume. The component balances for A and B are:

\frac{d[C_A \epsilon V]}{dt} = - (1 - \epsilon) \frac{k_{f,AB} \left( C_A - \frac{C_B}{K_{eq}} \right)}{1 + C_A K_A + C_B K_B} V
\frac{d[C_B \epsilon V]}{dt} = + (1 - \epsilon) \frac{k_{f,AB} \left( C_A - \frac{C_B}{K_{eq}} \right)}{1 + C_A K_A + C_B K_B} V

In the following cell we compute the two concentrations as functions of time, and in the Epilog we compute the equilibrium levels of A and B and graph horizontal lines corresponding to each. The equilibrium level of reaction in this case is give by:

Keq = \frac{\alpha}{1 - \alpha}

```
Clear["Global`*"]
ε = 0.4;
kf = 10^-1;
Ka = 1; (* Parameters *)
Kb = 10;
Keq = .5;
Cao = 1;
Cbo = 0;
tmax = 50;
```