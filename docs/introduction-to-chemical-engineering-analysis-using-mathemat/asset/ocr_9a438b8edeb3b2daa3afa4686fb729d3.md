The total and component material balances for this systems are as follows:

Total: \(\frac{d\rho_{soln}V}{dt} = \rho_l q_l - \rho_{soln} q_{soln}\)
Solvent: \(\frac{dC_l V}{dt} = \rho_l q_l - C_l q_{soln}\)
Solute: \(\frac{dC_{s,soln}V}{dt} = - C_{s,soln} q_{soln}\)

It is easy to see that if the wash out is done in such a way that the volume in the tank does not change and the concentration of salt is low enough to ignore the density effect, then the total differential material balance is zero because the volume flow rate is in equal to that out.

Total: \(\frac{d\rho_{soln}V}{dt} = 0\) because \(\rho_l \sim \rho_{soln}\) and \(q_l = q_{soln}\)

Therefore

\(\rho_l q_l = \rho_{soln} q_{soln}\) and \(\rho_l q_l - \rho_{soln} q_{soln} = 0\)

thus

\(\frac{d\rho_{soln}V}{dt} = 0\)

The only equation that we need to solve is the last one for the salt concentration. Once this concentration reaches a specified minimum, the wash-out process is finished. We will, however, solve both the salt and the solvent balances.

Solute: \(\frac{dC_{s,soln}V}{dt} = - C_{s,soln} q_{soln}\)
Solvent: \(\frac{dC_l V}{dt} = \rho_l q_l - C_l q_{soln}\)

```
Remove[a4, qsoln, Vo, t, cs, cso, l];
a4 = DSolve[
{cl'[t] == ((ρ_l - cl[t])*qsoln) / Vo ,
cl[0] == clo,
```