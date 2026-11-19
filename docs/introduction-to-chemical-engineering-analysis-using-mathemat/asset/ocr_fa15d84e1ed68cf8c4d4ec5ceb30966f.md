concentration of salt in solution are implicit. To use these equations we would need to measure the actual volume of the solid salt initially and then as a function of time. The initial volume would be easily obtained by using Archimedes principle. Put the salt particles in a non-solvent like hexane and measure the increase in apparent volume. The displaced volume would be the volume of the solid. Density of the solid can be found this way. The measurement of the solid volume during dissolving would be hard to do. So what we really need is an explicit solution in time. To obtain this we must return to the statements of the material balance between the phases.

The salt leaving the solid follows this equation:

\(\rho_{salt} \frac{dV^{II}[r]}{dt} = - K_m A_i \left[ C_{salt}^{salt'd} - C_{salt}^I[r] \right]\)

If we are concerned only with the case in which the total mass of salt transferred is small relative to the volume of solvent and the saturation limit, then the equation becomes:

\(\rho_{salt} \frac{dV^{II}[r]}{dt} = - K_m A_i C_{salt}^{salt'd}\)

This looks as though we should be able to integrate it immediately, but look again! The area between the two phases is the area of the salt particles; it must be changing with time, and quite considerably at that. Therefore we cannot integrate this as of yet. We need a relationship between the volume of the solid at any time and the surface area it projects. But, we can find this. If each particle of solid is the same size and then their initial interfacial areas are the same. We will assume that as the area changes, the particles areas all change the same way. Then we can write for the surface are of each particle:

\(A_t = N A_{t,N} = N \gamma \left( \frac{V^{II}}{N} \right)^{\frac{2}{3}} = N^{\frac{1}{3}} \gamma V^{II^{\frac{2}{3}}}\)

Here **N** is the number of identical particles of solid, and \(\gamma\) is the surface area to volume ratio, or the shape factor which accounts for the geometry of the solid, assuming that it is a regular polytope. Notice that the interfacial area goes as the 2/3 power of the solid volume. That makes sense since area has dimensions of \(L^2\) and volume has dimensions of \(L^3\). This allows us to rewrite the rate of change in solid volume (dropping the notation for t-dependence):

\(\frac{dV^{II}}{dt} = - \frac{K_m N^{\frac{1}{3}} \gamma V^{II^{\frac{2}{3}}} C_{salt}^{salt'd}}{\rho_{salt}}\)

\(\frac{dV^{II}}{V^{II^{\frac{2}{3}}}} = - \frac{K_m N^{\frac{1}{3}} \gamma C_{salt}^{salt'd}}{\rho_{salt}} d t\)