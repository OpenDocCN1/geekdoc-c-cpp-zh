
By combining (C-15) with (C-14) and coming back to the real coupling constant \( g \), we obtain the final expression for the Jacobian (8a) after integrating the differential equation (C-12)

\(\log \det \mathcal{D}(B_\mu, A_\mu^{(n)}) - \log \det \mathcal{D}(B_\mu = 0, A_\mu^{(n)})\)
\(= \frac{g^2}{\pi} \int d^2x \frac{1}{2}(\partial u)^2 + \frac{g}{\pi} \int d^2x \varepsilon_{\mu\nu} F_{\mu\nu}(A_\mu^{(n)})u\)
\(- igC(\sum_{l=1}^n \int d^2x \chi_{(0),l}^+(x)u(x)\psi_{(0),l}(x))\) (C-16)

where we have used the unitarity of the matrix \(\exp\{ig\gamma_5 u\}\) to evaluate (C-16) and \(C(\varepsilon)\) is the usual infrared divergence contribution for the zero-mode term, which can be made finite by a multiplicative renormalisation of the Thirring coupling constant \( g \).

The generating functional thus takes the simple form

\(Z[\eta, \bar{\eta}, A_\mu^{(n)}]\)
\(= \int \widehat{\mathcal{D}}[u] \exp \{ - \frac{1}{2} \int d^2x \left[ \left( 1 - \frac{g^2}{\pi} \right) (\partial u)^2 \right] (x)\)
\(- \frac{g}{\pi} \int d^2x (\varepsilon_{\mu\nu} F_{\mu\nu}(A_\mu^{(n)})u(x))\)
\(\times \exp \left( - ig \int d^2x \chi_{(0),l}^+(x)u(x)\psi_{(0),l}(x) \right) \} Z_{(0)}[\eta, \bar{\eta}, A_\mu^{(n)}, u]\) (C-17)

with \(Z_{(0)}[\eta, \bar{\eta}, A_\mu^{(n)}, u]\) being the generating functional for the fermions in the pure vortex field configuration

\(Z_{(0)}[\eta, \bar{\eta}, A_\mu^{(n)}, u] = \int D[\chi] D[\bar{\chi}]\)
\(\times \exp \left( - \int d^2x (\bar{\chi} \mathcal{D}(A_\mu^{(n)})\chi + \bar{\chi} \exp ig\gamma_5 u \eta + \bar{\eta} \exp ig\gamma_5 u \chi) \right) .\) (C-18)

Let us exemplify our approach by calculating the two-point fermion correlation function for an external vortex field with topological charge 1. By functional differentiation of \(Z_{(0)}[\eta, \bar{\eta}, A_\mu^{(n)}, u]\) twice, we get

\((\bar{\chi} \exp ig\gamma_5 u)_\alpha(x)(\exp ig\gamma_5 u \chi)_\beta(y)\)
\(= [\exp(ig\gamma_5 u(x)) S^{(1)}(x-y) \exp(ig\gamma_5 u(y))]_{\alpha\beta} \times \det(\mathcal{D}(A_\mu^{(n)}))\) (C-19)

where \( S^{(1)}(x-y) \) is the Euclidean Green function of the Dirac operator \( /D(A_\mu^{(n)}) \) for \( n=1 \) which is given explicitly by [4]

```
\( S^{(1)}(x-y) = \frac{1}{2\pi} \left[ \begin{array}{cc} 0 & \left( \frac{1+yz}{1+z^2} \right)^{1/2} \frac{x_1 - ix_2 - (y_1 - iy_2)}{(x-y)^2} + \frac{(y_1 - iy_2)}{(1+z^2)^{1/2}(1+z^2)^{1/2}} \\ -\left( \frac{1+yz}{1+z^2} \right)^{1/2} \frac{x_1 + ix_2 - (y_1 + iy_2)}{(x-y)^2} + \frac{(y_1 + iy_2)}{(1+z^2)^{1/2}(1+z^2)^{1/2}} & 0 \end{array} \right] \).
```

By evaluation of the \( u \) average of (C-19) we finally have the complete expression for \( \langle \bar{\psi}(x)\psi(y) \rangle \):

```
\( \langle \bar{\psi}(x)\psi(y) \rangle = \left[ \exp \left( \frac{1}{2} \frac{1}{1-g^2/\pi} \int d^2z d^2z' J_\mu[z; x,y] \times \Delta_{mn=0}(z - \bar{z}) J_\mu[z; x,y] \right) \right] S^{(1)}(x, y) \).
```

where

```
\( J_\mu[z; x, y] = \left( \frac{g}{\pi} \varepsilon_{\mu\nu} F_{\mu\nu}(A_\mu^{(1)}(z)) - ig \psi_{(0,0)}^{y+}(z) \psi_{(0,0)}^{x+}(z) + \left( ig \gamma_5^y \delta(z-x) + ig \gamma_5^x \delta(z-y) \right) \right) \).
```

with

```
\( \psi_{(0,0)}(z) = \frac{1}{\sqrt{2\pi}} \left( \begin{array}{c} \frac{1}{\sqrt{1+z^2}} \\ 0 \end{array} \right) \).
```

is the only zero mode of \( /D(A_\mu^{(1)}) \).

## 2.10 References

- [1] Botelho L.C.L. (1985) *Phys. Rev.* D **31** 1503; 1986 *Phys. Rev.* D **33** 1195, **34** 3250.
- [2] Botelho L.C.L. (1989) *Phys. Rev.* D **39** 3051.
- [3] Fujikawa K. (1981) *Phys. Rev.* D **21** 2848.
- [4] Rothe K.D. and Schroer B. (1979) *Phys. Rev.* D **20** 3203.

## 2.11 Appendix D:

Several attempts have been made to find a complete solution of two-dimensional quantum chromodynamics with massless fermions ([1], [2], [3]), shortly denoted by (QCD)2. All these approaches were based on integrating out the fermion fields of the model and considering an effective gluonic theory where some interesting phenomena can be easily seen ([2], [3]).

In this appendix we intend to make some clarifying remarks on this effective action for massless (QCD)2.

We start our analysis by considering the generating functional for the model in a Euclidean space-time R^2 with local gauge group SU(2) (the generalization for the case SU(N) is straightforward)

```
$Z[J_\mu, \eta, \bar{\eta}] = \int D[G_\mu] e^{-\frac{1}{4g^2} \int d^2x Tr(G_{\mu\nu}^2(x))} e^{\int d^2x \bar{J}_\mu G_\mu} \left( \int D\psi \cdot D\bar{\psi} e^{-\left( \int d^2x \bar{\psi}(i\Psi(G_\mu) + i\eta + \bar{\eta} + i\psi_0)(x) \right)} \right)$ (D-1)
```

where $\Psi(G_\mu) = i\gamma_\mu(\partial_\mu - iG_\mu)$ denotes the self-adjoint Dirac operator in the presence of the external gauge field $G_\mu$ and the tensor field strength is given by $F_{\mu\nu} = \partial_\mu G_\nu - \partial_\nu G_\mu + i[G_\mu, G_\nu]$.

The hermitian $\gamma$-matrices we are using satisfy the (Euclidean) relations.

```
$\{\gamma_\mu, \gamma_\nu\} = 2\delta_{\mu\nu}; \quad \gamma_5 \gamma_\mu = i\varepsilon_{\mu\nu}\gamma_\nu; \quad \gamma_5 = i\gamma_0\gamma_1$
\(\varepsilon_{01} = -\varepsilon_{10} \quad (\mu, \nu = 0, 1)\) (D-2)
```

The functional measures in (D-1) are normalized to unity and the fermion measure $D\psi D\bar{\psi}$ is defined in terms of the eigenvalues of the self-adjoint Dirac operator $\Psi(G_\mu)$ which insures automatically its gauge invariance.

Our plan to study (D-1) is to implement a convenient change of variables in the fermionic sector of (D-1) in order to get an effective generating functional where the fermion fields are decoupled from the gauge field $G_\mu$ ([1], [2]). For this analysis, we are going to use a general decomposition of the gauge field $G_\mu$, due to Roskies ([1]) and this will be explained in the following.

Roskies in Ref. [1], has shown that for any gauge field configuration $G_\mu(x)$, there is a unique unitary matrix $\Omega(x)$ taking values in SU(2) and a hermitian matrix $V(x) = e^{-\gamma_5 \psi(x) \gamma_5 \hat{J}}$ taking value over the axial gauge group SU(2) (whose Lie algebra is generated by the hermitian generators $\gamma_5 \bar{J}$, with $\bar{J}$ denoting the usual $SU(2)$-generators) such that

```
$i\gamma_\mu \hat{G}_\mu(x) \bar{J} = \gamma_\mu \partial_\mu (V^{-1}\Omega^{-1})(x) \Omega V(x).$
$= -\gamma_\mu (V^{-1}\Omega^{-1})(x) \partial_\mu (\Omega V)(x).$ (D-3)
```

The proof of the validity of the decomposition (D-3) can be accomplished by considering the $j = -i\gamma_5$ complexification of space-time, which is denoted by $\mathbb{C}$ ($\mathbb{C} = \{z = (x_0, x_1)|z = x_0 + jx_1; \bar{z} = x_0 - jx_1$ and $(x_0, x_1) \subset \mathbb{R}^2\}$). In this $\mathbb{C}$ space-time, we can re-write the partial differential equation (D-3) into a single ordinary differential equation ([1])

```
$\hat{G} \cdot \vec{\tau} = -2i(\partial_{\bar{z}}) W^{-1}$ (D-4)
```

where $\bar{G}$ is the $j$-complexification of $G_\mu(\bar{G} = G_0 + jG_1)$ and $W$ is an element of $SL(2, \mathbb{C})$ (the associated $j$-complexification of $SU(2)$).

The equation (D-4) is just the equation for a holomorphic principal bundle over $\mathbb{C}$, and, as is well known from differential topology, all such bundles are trivial, which means that a unique global solution $W$ for (D-4) exists.

In order to determine explicitly this solution $W$, we note that (D-4) can be easily integrated, leading to the result

```
$W((x_0, x_1)) = \mathbb{P} \left\{ e^{-2i \int_{-\infty}^{(x_0, x_1)} \bar{G} d\bar{z}} \right\}$ (D-5)
```

where $d\bar{z} = dx_0 - j dx_1$ and the $SU(2)$ path-ordered integral in (D-5) is taken over the (infinite) straight segment joining the $(-\infty)$ point to the $z = (x_0, x_1)$ point.

By introducing the axial gauge field

```
$\bar{G}_\mu \cdot \vec{\tau} = (\varepsilon_{\mu\alpha} \bar{G}_\alpha) \cdot \vec{\tau}$ (D-6)
```

we can re-write Eq. (D-5) in the more transparent form

```
$W((x_0, x_1)) = \mathbb{P} \left\{ e^{-2i \left( \int_{-\infty}^{(x_0, x_1)} \bar{G}_\mu \cdot \vec{\tau} dx_\mu - 2\gamma_5 \int_{-\infty}^{(x_0, x_1)} (\varepsilon_{\mu\alpha} \bar{G}_\alpha) \vec{\tau} \right)} \right\}$ (D-7)
```

where, again, the $SU(2)$ path ordered integral in (D-7) is taken over the straight segment joining the $(-\infty)$ point to the $(x_0, x_1)$ point.

Continuing our study, we can see that the Dirac operator $P(G_\mu)$ can be re-written in the suitable form ([3], [5])

```
$P(G_\mu) = (\Omega V^{-1})(x) (i\gamma_\mu \partial_\mu) (V^{-1}\Omega^{-1})(x).$ (D-8)
```

Here, the matrices $\Omega(x)$ and $V(x)$ are respectively the unitary and hermitean factors of the $SL(2, \mathbb{C})$ Wu-Yang factor (D-7).
