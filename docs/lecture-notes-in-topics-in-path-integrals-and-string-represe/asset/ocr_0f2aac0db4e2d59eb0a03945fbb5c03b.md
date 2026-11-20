After these preliminaries considerations one is lead to evaluate the following covariant path integral (after disregarding classical field contributions to the path integral)

```
I[g_{ab}] = \int d\mu[X^\mu(\xi)] \exp \left\{ -\frac{1}{2} \int_\Omega (\sqrt{g} X^\mu(-\Delta_g) X_\mu(\xi)) d^2\xi \right\}. \quad (2.24\text{-d})
```

It is worth recall that there is a classical term (a functional depending on the loop boundary C) coming from the partial integration to arrive at eq. (2.24) for the case \(g_{ab} = \delta_{ab}\), which clearly do not satisfy the quantum-fluctuating nature of these non-constant \(g_{ab}(\xi)\)

```
Classical Term = \int_\Omega (\partial_a X^\mu_{CL} \partial_a X_\mu^{CL}(\xi)) d^2\xi. \quad (2.25)
```

The Feynman-Wiener measure \(d\mu[X^\mu(\xi)]\) on eq. (2.24-d) must be choose in order to be invariant under the eq. (2.99). The only local candidate is given by the “weighted” product Feynman measure ([1])

```
d\mu[X^\mu(\xi)] := \prod_{\xi \in \Omega} \left( \sqrt{g(\xi)} dX^\mu(\xi) \right) \quad (2.26)
```

As a consequence the path integral eq. (2.24) turns out to be Gaussian and metric dependent. It yields the immediate result:

```
I[g_{ab}] = \text{det}^{-D/2}(-\Delta_g). \quad (2.27)
```

We thus, have reduced the “explicitly” evaluation of the Polyakov’s path integral to the functional integration of the above written functional over all fluctuating metric fields

```
I = \int d\mu[g_{ab}] \text{det}^{-D/2}(-\Delta_g) e^{-\int_\Omega J_0 \sqrt{g} d^2\xi}. \quad (2.28)
```

By using the theory of invariant integration on Riemann Manifolds of ours ([1]), one can insures automatically the preservation of the diffeomorphism group by defining the above mentioned metric \(d\mu[g_{ab}]\) as the (functional) element of volume of the following functional metric (so called De Witt metric) with \((\neq \frac{-}{2})\):

```
||\delta g_{ab}||^2 = \int_\Omega \left[ \sqrt{g} \left\{ (\delta g_{ab}) (g^{aa'} g^{bb'} + c g^{ab} g^{a'b'}) (\delta g_{a'b'}) \right\} \right] (\xi) d^2\xi \quad (2.29)
```

Let us choose the conformal gauge fixing to evaluate the above metric path integral successfully ([1]), but already considering the metric positivity

```
\overline{g}_{ab}(\xi) = e^{\sigma(\xi)} \delta_{ab}. \quad (2.30)
```