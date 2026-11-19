Hence, the total area for heat transfer is:

$A_{tot} = Aw + Af = 157 + 19 = 176 \text{ ft}^2$

The rate of heat dissipation is $\dot{q}$ and that is equal to the product of the overall heat transfer coefficient, the total area through which heat may be dissipated and the temperature difference between the inside core of the reactor contents and the outside air in the bulk. We will allow the temperature rise to be 30°C between the inside and the outside:

$\dot{q} = U A \Delta T = 5 \text{ joule} / m^2 / ^\circ C / \text{sec} * (176 \text{ ft}^2 * (39.4 \text{ in/m} * 1 \text{ ft/12 in})^2) (30^\circ C)$

$= 285000 \text{ joules/sec}$

So the system can dissipate 285 000 joules per second. If the heat were generated all at once, the system would require about 76 minutes to come back to room temperature at a constant rate.

$t = (1.3 \times 10^9) / (2.85 \times 10^5) \text{ sec} = 4561 \text{ sec} = 76 \text{ min}$

We can add this heat dissipation rate back to the heat to be generated to compute the temperature that will be reached inside the reactor as a check on the work we have done assuming the heat generated removed:

$\Delta q = q_{rxn} - q_{dissipated} = \text{sp.ht.} * \text{mass} * (T - 25) - \dot{q} \Delta t = \text{sp.ht.} * \text{mass} * (T - 25) - U A (T - 25) \Delta t$

```
NSolve[
3.1 * 10^8 -
(5 * ((1.98/8.314) * 176 * (39.4/12)^2 * (T - 25)) * 4561 / n,
T]/n -> 1
{{T -> 55.0839}}
```

The check shows us that we get the same temperature back, as we should, when we assume that the heat dissipated will match the heat generated, i.e. $\Delta q = 0$.

If we allow the system to go to 55°C, then we should plan on the mixing process to take at least 76 minutes. That means the flow rate into the system should be predicated upon adding the total tank volume over a time of 76-100 minutes, and that gets to the inlet flow rate.

We can assume that the reaction rate is pseudo-first order in the concentration of acid, since for much of the process water is in great excess over the acid. Therefore the rate equation for the acid is:

$\partial_t C_{H2SO4}[t]V[t] = C_{H2SO4}, q_f - k1 C_{H2SO4}[t] C_{H2O}[t]V[t]$
$= C_{H2SO4}, q_f - k1' C_{H2SO4}[t]V[t]$