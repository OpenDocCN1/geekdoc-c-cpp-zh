- The solutions of [3.43] satisfy a priori natural conditions that the numerical solutions must conserve (preservation of the integral \(\int \rho(t,x) \, dx = \int \rho_{init}(x) \, dx, L^\infty\) estimates, etc.).

- The scheme must find the entropic solution and thus the numerical solutions must satisfy a discrete version of the entropic criterion.

Following all this, Figure 3.44 shows the numerical solutions obtained with four different schemes for the *same* Burgers’ equation and starting with the same initial state. These solutions display discontinuities. However, the scheme labeled LxW exhibits strong oscillations and the solution produced by the UpW scheme does not satisfy Lax’s criterion, in contrast to the LxF and EO schemes, which find an admissible solution.

![](bbox=[0.2, 0.36, 0.8, 0.7])

**Figure 3.44.** *Simulations of Burgers’ equation with four different numerical schemes*

# 3.4.1.2. Lax–Friedrichs and Rusanov schemes for scalar conservation laws

The idea here is to draw inspiration from the study of the linear case to decentre the flux in an adequate manner. To this end, we set \(c = \sup_{|u| \le M} |f'(u)|\) and we rewrite the equation in the form

```
\(\partial_t u + \partial_x f(u) = \partial_t u + \frac{1}{2} \partial_x (f(u) - cu) + \frac{1}{2} \partial_x (f(u) + cu) = 0.\)
```