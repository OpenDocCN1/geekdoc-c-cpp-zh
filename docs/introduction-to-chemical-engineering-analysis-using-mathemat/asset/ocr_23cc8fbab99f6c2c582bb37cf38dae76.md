# Net change in salt mass = rate of dissolution - flow out

\frac{dm_{salt}^I}{dt} = V^I \frac{dC_{salt}^I[r]}{dt} = + K_m A_i [C_{salt}^{sat,d} - C_{salt}^I[r]] - C_{salt}^I[r] q_{ex}
\frac{dm_{salt}^{II}}{dt} = \rho_{salt} \frac{dV^{II}[r]}{dt} = - K_m A_i [C_{salt}^{sat,d} - C_{salt}^I[r]]

The interfacial area in this case will be taken to be a constant and well-approximated by the cross sectional area of the unit, \(\pi r^2\). This means we will assume that the salt is removed by a process that removes layers at the same rate of dissolution at every point in the salt slabs surface. The change in salt volume then becomes a one dimensional problem of computing the salt thickness at any time. We can and will come back to this.

If the salt is sparingly soluble, then \(C_{salt}^{sat,d}\) is small in magnitude, and if the product \(K_m A_i\) is relatively large due to good mixing, then the salt concentration is likely to be a constant and close to, but not as large as \(C_{salt}^{sat,d}\), depending on the magnitudes of the parameters. If the salt concentration is taken as a constant, then its rate of change is zero, and the salt in solution is at a steady state. The rate of change of the salt concentration is zero, but the concentration itself is not zero. Even so, the salt mass is changing steadily and constantly as a function of time. Because the rate of dissolution is the same at any point on the upper surface, it is the thickness of the salt slab that is changing. So the concentration of salt is the same, and the thickness of the salt is changing and both are simultaneously true. This is a mixed condition in this two phase system, as a whole and it is said to be in a pseudo-steady state. The reason is that if we could only measure the concentration of salt exiting the reactor, then we would find it to be a constant at constant conditions. But we know the salt is coming from inside the control volume since we are not feeding it. That means, by the principle of conservation of mass, that the salt is emerging from a dissolving source within the control volume, and this mass must be decreasing with time.

The equations work out as follows for the pseudo-steady state. The rate of change in salt concentration with time is zero;

0 = + K_m A_i [C_{salt}^{sat,d} - C_{salt,sst}^I] - C_{salt,sst}^I q_{ex}

therefore:

K_m A_i [C_{salt}^{sat,d} - C_{salt,sst}^I] = C_{salt,sst}^I q_{ex}

and the rate of change in the salt mass and volume are changing with time

\rho_{salt} \frac{dV^{II}[r]}{dt} = C_{salt,sst}^I q_{ex}