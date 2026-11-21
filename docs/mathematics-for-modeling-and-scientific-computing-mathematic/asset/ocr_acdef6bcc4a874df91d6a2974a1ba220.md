provides relevant results only for short time spans. The Hamiltonian computed with the symplectic scheme oscillates around the theoretical value, and the trajectory remains within a bounded domain, relatively close to the ellipse predicted by the theory. We note that the symplectic scheme also preserves the kinetic moment. By writing \(\ell = q \wedge p\), we have

```
\ell^{n+1} = (q^n + \Delta t p^n) \wedge \left( p^n - \Delta t \mathscr{M} \frac{q^{n+1}}{|q^{n+1}|^3} \right) p^n
- \Delta t \mathscr{M} (q^n + \Delta t p^n) \wedge \frac{q^n - \Delta t p^n}{|q^n - \Delta t p^n|^3} = \ell^n.
```

The explicit Euler and RK2 schemes do not preserve this quantity, which can be verified numerically.

![](bbox=[0.106, 0.385, 0.45, 0.56])

![](bbox=[0.55, 0.385, 0.893, 0.56])

![](bbox=[0.106, 0.57, 0.45, 0.745])

![](bbox=[0.55, 0.57, 0.893, 0.745])

Figure 1.20. Comparison of explicit Euler, implicit Euler, symplectic Euler and RK2 numerical solutions for the linear pendulum problem: \(\theta_L\) (bold line) and \(\xi_L\) (dotted line) as a function of time