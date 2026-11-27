![](bbox=[0.13, 0.09, 0.85, 0.34])

FIGURE 23.13 Underdamped ($R^2 - 4LC < 0$) oscillatory charge, where $q(t) \in [0.5, 1.5]$ as $t \to \infty$, for $u(t) = A\sin(t) + 1, A = 0.5, L = 1 = C = R, 1, x(0) = [q(0), q'(0)]^T = [2, 0]^T$, and $\delta t = 10^{-3}$ s.

where the mass $m$, spring constant $k$, and damping coefficient $b$ of the mechanical system are equivalent to the inductance $L$, the inverse of the capacitance $1/C$, and the resistance $R$, respectively, as may be observed by comparison with (23.21). If $q(t) = e^{rt}$ is substituted in (23.32), then the following characteristic equation is obtained:

```
$$r^2 + \frac{R}{L}r + \frac{1}{LC} = 0$$
```

with roots

```
$$r_{1,2} = \frac{1}{2L} \left( -R \pm \sqrt{R^2 - \frac{4L}{C}} \right)$$
```

The same analytic procedure as earlier may be followed to yield the underdamped ($R^2 - 4LC < 0$), critically damped ($R^2 - 4LC = 0$), and overdamped ($R^2 - 4LC > 0$) cases, whose graphs will be of the same shape as those of the mechanical system if the initial conditions $x(0) = [q(0), q'(0)]^T = [Q, 0]^T$ are chosen, where $Q = 2f(0)$ is the initial charge, $i(0) = q(0) = 0(2)$ is the initial current, and an input voltage $u(t) = 1$ V is selected. In fact, if an alternating voltage source is supplied in conjunction with the unit voltage source, i.e., if $u(t) = A\sin(t) + 1$, where $A = 0.5$, then the charge and hence current will alternate about unity with amplitude $A$, as shown in Figure 23.13, since the homogenous solution component would tend to zero.

# ## 23.6.4 COMPUTING A COUPLED LINEAR SYSTEM

A coupled linear system is one that involves two or more input-output relationships that are interconnected usually by indirect feedback loops. Consider the following (simple demonstrative) coupled linear system.

```
$$x_2(t) = x_0(t) - \alpha x_3(t)$$
```