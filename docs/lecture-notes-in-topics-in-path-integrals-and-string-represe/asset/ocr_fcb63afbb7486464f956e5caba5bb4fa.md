As a consequence the functional volume element writes as of

```
d\mu[g_{ab}(\xi)] = d^{cov}[\varphi(\xi)]d^{cov}[\mathcal{E}_1(\xi)]d^{cov}[\mathcal{E}_2(\xi)]\det^{-1/2}[\mathcal{L}]. \quad (2.42)
```

Here

```
d^{cov}(\varphi(\xi)) = \prod_{(\xi \in \Omega)} e^{\frac{\varphi(\xi)}{2}} \delta\varphi(\xi) = \prod_{\xi \in \Omega} \delta \left( 2 e^{\frac{\varphi(\xi)}{2}} \right) = D^F \left[ e^{\frac{\varphi(\xi)}{2}} \right] \quad d^{cov}[\mathcal{E}_a(\xi)] = \prod_{\xi \in \Omega} d\mathcal{E}_a(\xi) = D^F[\mathcal{E}_a(\xi)] \quad (2.43)
```

Just for pedagogical purpose let us evaluate in details the relevant term for the Fadeev-Popov operator in the above formulae.

We have that, for instance, the following sample calculation

```
\int_\Omega d^2\xi \sqrt{g} [\nabla_a(\nabla_b\mathcal{E}_b + \nabla_b\mathcal{E}_a) g^{ab} g^{bb'} (\nabla_{a'}\mathcal{E}_{b'} + \nabla_{b'}\mathcal{E}_a) \quad = \left( \int d^2\xi \{ (\nabla[\nabla_a\mathcal{E}_b] g^{ab} g^{bb'} (\nabla_a \mathcal{E}_{b'}) \} (\xi) \right) + \text{similar terms} \quad = \int d^2\xi \sqrt{g} \left[ \frac{g^{bb'} \nabla_a \mathcal{E}_a - \nabla_a(g^{ab'} \mathcal{E}_{b'}) \nabla_a e^{kh}}{(\nabla_b \mathcal{E}_b, \nabla_a \mathcal{E}^a)^{cb}} \right. \quad \left. + \nabla_a \mathcal{E}^b \nabla_b \mathcal{E}^a + \nabla_b \mathcal{E}^a \nabla_a \mathcal{E}^b + \nabla_b \mathcal{E}^a \nabla^b \mathcal{E}_a \right] (\xi) \quad = \int d^2\xi \sqrt{g} \left\{ \mathcal{E}_b (-\nabla^a \nabla_a) \mathcal{E}^b - \mathcal{E}^b (\nabla_a \nabla_b) \mathcal{E}^a \right. \quad \left. - \mathcal{E}^a (\nabla_b \nabla_a) \mathcal{E}^b - \mathcal{E}^a (\nabla_b \nabla^b) \mathcal{E}_a \right\} \quad = - \int d^2\xi \sqrt{g} \left\{ 2 \mathcal{E}_b (-\nabla_a \nabla_a) \delta^{cb} - \frac{2 \nabla_a \nabla_a - 2 \nabla_a \nabla_a + 2 [\nabla, \nabla^a]_-}{(\nabla_b \mathcal{E}_b - \nabla_a \mathcal{E}_a) \nabla_b \mathcal{E}_b} \mathcal{E}^a \right. \quad \left. - 2 \int d^2\xi \sqrt{g} \mathcal{E}_a \left[ (\nabla^c \nabla_c) \delta_{ab} + \frac{(\nabla^c \nabla^c)_{(0)}}{(\nabla_b, \nabla_a)} \right] \mathcal{E}_b \right. \quad (2.44)
```

As an exercise to our diligent readers, the form of the above elliptic operator in the conformal gauge are given by (action on two-component objects)

```
\Delta_{(g=e^{\varphi} \delta_{ab})} = e^{-\varphi(\xi)} \partial \partial_{\bar{z}} \quad \widehat{\mathcal{L}}_{(g=e^{\varphi} \delta_{ab})} = e^{-2\varphi(\xi)} \partial_z (e^{\varphi(\xi)} \partial_{\bar{z}}) \quad (2.45)
```