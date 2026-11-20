```
\langle W[C_{(R,T)}] \rangle = \int D^F[A_\mu]\delta^{(F)}(\partial_\mu A_\mu) \times \exp \left\{ -\frac{1}{2e^2} \int d^4xd^4y A_\mu(x) [(-\partial^2_\rho)\delta^{(4)}(x-y) - \partial^2_\rho(-\partial^2_\mu)(-\partial^2_x + m^2)^{-1}(x,y)] A^\mu(y) \right\} \times \exp \left( i \int_{C_{(R,T)}} A_\mu(X^\alpha(s)) dX^\mu(s) \right).
```

The searched binding energy takes thus the simple form in a dimensional regularized integral-distributional form

```
E_{bin}(R) = \lim_{T \to \infty} \left\{ -\frac{e^2}{T} \int \frac{d^2k}{(2\pi)^2} f_\mu(k, C_{(R,T)}) D(k^2) f^\mu(-k, C_{(R,T)}) \right\}
```

with the rectangle form factors ([4])

```
f_\mu(k, C_{(R,T)}) = \oint_{C_{(R,T)}} e^{-i(kx_0(s) + k_1 x_1(s))} \frac{dx_\mu(s)}{ds} = \int \int_{S_{(R,T)}} \varepsilon^{\mu\nu} \left[ \frac{\partial}{\partial x_\nu} (e^{-ik_\alpha x_\alpha}) \right] d^2x_\alpha = \left\{ \begin{array}{ll} -\frac{1}{k_1} \sin(\frac{k_1 R}{2}) \sin(\frac{k_2 R}{2}) & \text{for } \mu = 0 \\ + \frac{1}{k_1} \sin(\frac{k_1 R}{2}) \sin(\frac{k_2 R}{2}) & \text{for } \mu = 1 \end{array} \right.
```

The effective electromagnetic propagator, local in momentum space, is explicitly given by

```
D(k^2) = \left[ k^2 - \frac{\partial^2 k^2}{k^2 + m^2} \right]^{-1} = \frac{k^2 + m^2}{k^4 + k^2(m^2 - \partial^2)}.
```

Now one can easily see that for the fine tuning choice \(m = +\theta\), one obtains after straightforwardly calculations ([4]), the expected confining Cornell form ([5]) for the binding energy

```
E_{bind}(R) = \left( -\frac{e^2}{4\pi R} \right) + ((4\pi e^2 m^2) R).
```

It is worth that for \(m \neq \theta\), or \(\theta = i\vec{\partial} (\vec{\nabla} \in R)\), call the reader attention that the binding energy is of the Yukawa form and thus leading to a screening picture for the inter-electronic potential for compaq \(QED\) in \(R^4\).

At this point, let us comment and compare our results with the attempts done in ref.[3] through Hamiltonian methods for a similar quantum field model.