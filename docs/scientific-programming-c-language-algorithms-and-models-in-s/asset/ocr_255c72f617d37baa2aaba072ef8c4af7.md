If we now add and subtract a term with \(\tau = 0\), we have

```
\frac{1}{z} \left( \sum_{\tau=0}^{\infty} z^\tau P_\tau(\vec{x}) - P_0(\vec{x}) \right) = \frac{1}{z} (G(z, \vec{x}) - \delta_{x,0})
```

In other words,

```
\frac{1}{z} (G(z, \vec{x}) - \delta_{\vec{x},0}) = \frac{1}{2D} \sum_{\vec{y}} J_{\vec{x}\vec{y}} G(z, \vec{y})
```

or

```
G(z, \vec{x}) - \frac{z}{2D} \sum_{\vec{y}} J_{\vec{x}\vec{y}} G(z, \vec{y}) = \delta_{\vec{x},0}, \quad (12.9)
```

which is the equation for the generating function of random walks.

![](bbox=[0.3, 0.4, 0.7, 0.55])

Fig. 12.6 Transition from site O to site X.

In order to obtain more information starting from the relation (12.9), we need some more refined mathematical instruments than the ones used up to now. We briefly introduce these techniques, the spectral methods, as they are crucial in many engineering, physical and biological applications. We introduce the Fourier transform, as a simple transformation allowing us to retrieve important result. We refer the reader to textbooks like [Morse and Feshbach (1953)] for further details and for a more general discussion on the general implications of these methods. We also discuss how to derive simple and accurate mathematical predictions in the limit of a large number of steps, i.e., at large times t, which we eventually verify numerically.

We define the discrete Fourier transform (on an infinite lattice) of the generating function as

```
\tilde{G}(z, \vec{q}) \equiv \sum_{\vec{x}} e^{i \vec{q} \cdot \vec{x}} G(z, \vec{x}), \quad (12.10)
```