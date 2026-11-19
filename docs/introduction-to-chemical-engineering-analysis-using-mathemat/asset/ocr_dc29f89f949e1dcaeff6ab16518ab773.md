z [ 0 ] = c = z_o

This leaves us with this equation to solve for the thickness as a function of time. By rearranging it we can see that it is a non-linear differential equation and we must treat it accordingly:

\(\delta [ t ] v_z + (v_z t + z_o) \frac{d\delta[t]}{dt} = \frac{\dot{m}_{in}}{2(r + L Tan[\alpha])\rho_{polymer}}\)
\((v_z t + z_o) \frac{d\delta[t]}{dt} = \frac{\dot{m}_{in}}{2(r + L Tan[\alpha])\rho_{polymer}} - \delta [ t ] v_z\)
\(\frac{d\delta[t]}{\left( \frac{\dot{m}_{in}}{2(r + L Tan[\alpha])\rho_{polymer}} - \delta[t]v_z \right)} = \frac{dt}{(v_z t + z_o)}\)

\(\frac{dx}{(c1 - bx)} = \frac{dt}{(at + z_o)}\)

This shows us that the equation is separable and the form of both sides indicates that the antiderivatives will involve the log function. These two sides can be integrated indefinitely to give:

```
DSolve[{ {(v_z t + z_o) \partial_t \delta[t] == K - \delta[t]v_z, \delta[0] == 0 } },
\delta[t], t]
```

\(\left\{ \left\{ \delta[t] \rightarrow \frac{Kt}{t + z_o} \right\} \right\}\)

Thus the thickness of the coating will be proportional to the mass flow out of the nozzle and inversely proportional to the speed at which the substrate moves under the nozzle. With the initial position of the substrate being z_o = 0, we have:

\(\delta = \frac{K}{v_z} = \frac{\dot{m}_{in}}{2v_z(r + L Tan[\alpha])\rho_{polymer}}\)

This problem boils down to just two terms. We should check the dimensions.

\(length = \frac{\left( \frac{mass}{time} \right)}{\left( \frac{length}{time} \right) (length) \left( \frac{mass}{length^3} \right)}\)