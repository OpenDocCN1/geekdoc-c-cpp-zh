the rate of solvent in solution leaving the system, given as \( C_{l, q_{soln}} \). Note again the concentration of liquid leaving the system in solution is the same as the concentration of liquid in solution within the unit itself. This is how the well-mixed assumption manifests itself in the component balance.

The component balance for the solid that will become the solute in the system gives the time rate of change in the solute mass on the left-hand side, that is the time derivative of the mass of solute given as the product of concentration of solute in solution and the volume of the solution, \( C_{s, soln} V \). The right-hand side gives the rate of solute mass flow into the unit minus the mass flow rate of the solute out of the unit in solution, i.e. \( C_{A, soln} q_{soln} \). Here too the consequence of the well-mixed assumption is that the concentration of solute in solution is the same within the unit as it is in the product stream exiting the unit.

What is the difference between this case and the case in the previous section? The difference is solubility of the solid. In the case of the insoluble solid, a mixture is formed, but not a solution. When liquid and an insoluble solid are mixed, the volume of the solid and the liquid may be added, in other words, mixing does not change their volumes. When a solid such as a salt is added to a solvent, such as water, the volumes are not conserved. The volume of the liquid may increase with the addition of the solute, decrease, or stay the same. Understanding solutions, and their behavior so that predictions can be made is a topic in physical chemistry.

# Case 1. Constant densities

If the concentration of the soluble solid does not reach too high a level in the solution, then experiment shows that it is reasonable to assume that the densities of the pure solvent and the solution are similar enough to treat as equal and constant. Doing this transforms the total material balance into:

```
if \(\rho_{soln} = \rho_l\), then \(\frac{dV}{dt} = q_l + \frac{\dot{m}_s}{\rho_{soln}} - q_{soln}\)
```

This can be integrated immediately if the exit flow rate is a constant:

```
\( V[t] = V_0 + [q_l + \frac{\dot{m}_s}{\rho_{soln}} - q_{soln}] t \)
```

Looking at this equation, we see that it is linear with time; the volume in the tank will increase as time increased. If we left the system this way, it would overflow, which would be undesirable. If the system is to come to a steady state before it overflows, we would have to set the maximum volume. If we do that then when we do the integration we would integrate from \( V_0 \) to \( V_{max} \), and the time to reach \( V_{max} \) would be computed.