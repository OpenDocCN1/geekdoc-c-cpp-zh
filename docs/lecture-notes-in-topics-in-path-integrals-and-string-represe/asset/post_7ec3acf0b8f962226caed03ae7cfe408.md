
- a) \(\psi[C_{xx}, A_\mu(x)] = \frac{1}{N} \text{Tr } \mathbb{P} \left\{ e^{ig \oint_{C_{xx}} A_\mu(X(\sigma)) dX_\mu(\sigma)} \right\} \quad (1.23)\)

- b) \(\frac{\delta}{\delta X_\mu(\overline{\sigma})} \psi[C_{xx}, A_\mu(x)] = \frac{ig}{N} \text{Tr } \mathbb{P} \left\{ F_{\mu\nu}(X_\sigma(\overline{\sigma})) \frac{dX^\nu(\overline{\sigma})}{d\overline{\sigma}} \right\} \times \exp \left( ig \oint_{C_{xx}} A_\mu(X(\sigma)) dX^\mu(\sigma) \right\} \quad (1.24)\)

- c) \(\frac{\delta^2}{\delta X_\mu(\overline{\sigma}) \delta X^\mu(\overline{\sigma'})} \psi_{SU(N)}[C_{xx}, A_\mu(x)] = \left\{ \left[ \frac{1}{N} ig \text{Tr } \mathbb{P} \left\{ (\nabla F_{\mu\nu})(X^\beta(\overline{\sigma})) \frac{dX^\nu}{d\overline{\sigma}}(\overline{\sigma}) \exp \left( ig \oint_{C_{xx}} A_\mu dX_\mu \right) \right\} \right] \right. + \left[ \frac{(ig)^2}{N} \text{Tr } \mathbb{P} \left\{ (F_{\mu\nu} F_{\mu\nu})(X^\beta(\overline{\sigma})) \right\} \times \left( \frac{dX^\mu}{d\overline{\sigma}} \cdot \frac{dX^\nu}{d\overline{\sigma'}} \right)(\overline{\sigma}) \exp \left( ig \oint_{C_{xx}} A_\mu dX_\mu \right) \right] \right\} \quad (1.25)\)

For constant gauge fields configurations the first term of the right-hand side of eq. (1.25) \(\left( \frac{\delta}{\delta X_\mu(\overline{\sigma})} (\text{constant } F_{\mu\nu} = 0) \right)\) vanishes identically. So, after taking the path integral average of eq. (1.25) through the path integral of constant gauge fields configurations eq. (1.9) and considering the usual path integral factorization of a product of gauge invariant observable at \(SU(\infty)\), together with the formation of non-vanishing value of the Yang-Mills energy on the non-trivial \(QCD\) vacuum one gets finally the following loop wave equation for the quantum Wilson Loop our Loop in the reduced \(SU(\infty)\) gauge theory on \(R^4\).

\(\int_0^{2\pi} \left[ \left( \frac{\delta^2}{\delta X_\mu(\overline{\sigma}) \delta X^\mu(\overline{\sigma'})} \right) \psi_{SU(\infty)}[X^\mu(\sigma)] \right] d\overline{\sigma}\)

The central hypothesis about the Constant Gauge Fields QCD(SU(\infty)) stringy vacuum: \(\langle \Omega_{vac} | (F_{\mu\nu} F^{\mu\nu}(x)) | \Omega_{vac} \rangle = \int_{vac} \langle \Omega_{vac} | (F_{\mu\nu} F^{\mu\nu}) | \Omega_{vac} \rangle.\)

$(\ge 0)$

$$= \left( - (g_{\infty})_{(0)}^2 \langle 0 | F^2 | 0 \rangle_{SU(\infty)} \right) \times \left( \int_0^{2\pi} |X'_\mu(\vec{\sigma})|^2 \times \psi_{SU(\infty)} [X^\mu(\sigma)] \, d\vec{\sigma} \right) \tag{1.26}$$

Here, we have the $SU(\infty)$ Euclidean Gauge Theory parameters identification

- a) $(g_{\infty})_{(0)}^2 = \lim_{N \to \infty} (g^2 N)$

- b) $\delta^{\rho \alpha} \langle 0 | F^2 | 0 \rangle_{SU(\infty)} = \lim_{N \to \infty} \left( \frac{1}{N} \text{Tr} \langle 0 | \int d^D x (F_{\mu \rho}(x) F^{\mu \alpha}(x)) | 0 \rangle \right) < 0 \tag{1.27}$

By comparing the above parameters with those coupling constants of the static case, one has the following identification for the Spaghetti QCD non perturbative broken scaling invariance vacuum effective area domain with the QCD value condensate

$\frac{1}{a^{\text{eff}}} = - (\langle 0 | F^2 | 0 \rangle) > 0. \tag{1.28}$

A result already expected ([7]).

At this point we point out that the reduced loop wave equation is the same of a free Bosonic string theory with the string Regge slope identification with the reduced Gauge theory at $SU(\infty)$

$\frac{1}{(2\pi \alpha')^2} = - (g_{\infty})_{(0)}^2 \langle 0 | F^2 | 0 \rangle \tag{1.29}$

As a consequence, one should expects the phenomenological path-integral representation between the large $N_c$ and extreme low energy continuum QCD($SU(\infty)$) (represented by constant $SU(\infty)$ gauge fields), with a free bosonic (creation process) string path integral on the light-cone gauge

$\langle \psi [C_{xx}, A_{\mu}(x)] \rangle_{SU(\infty)} = G(C_{xx}, A \text{ low-energy}) = \int_0^\infty dA \{ \int_{X^\mu(\sigma, 0)=C_\mu}^{X^\mu(\sigma, \sigma)=C_\mu(\sigma)} D F[X^\mu(\sigma) | \sigma] \} \times \exp \left\{ -\frac{1}{2} \int_0^A dt \int_0^{2\pi} d\sigma \left[ (\partial_\tau X^\mu)^2 + \frac{1}{(2\pi \alpha')^2} (\partial_\sigma X^\mu)^2 \right] \right\} \tag{1.30}$$

$$G_{\text{string}}(C_{xz}, 0) = G_{\text{string}}(C_{xz}, \infty) = 0 \quad (1.31)$$

At this point it is worth observe that our light-cone string path integral propagator

$$G_{\text{string}}(C_{xz}, A) = \int_{X^\mu(\sigma, 0) = C_{xz}(\sigma)} D^F[X^\mu(\sigma, \pi)] \times \exp \left\{ - \frac{1}{2} \int_0^A d\tau \int_0^{2\pi} d\sigma \left[ (\partial_\tau X^\mu)^2 + \frac{1}{(2\pi \alpha')^2} (\partial_\sigma X^\mu)^2 \right] \right\} \quad (1.32)$$

satisfies the area-Diffusion euclidean Schrodinger loop functional equation:

$$\frac{\partial G_{\text{string}}(C_{xz}, A)}{\partial A} = \left\{ \int_0^{2\pi} d\sigma \left( \frac{\delta^2}{\delta X_\mu(\sigma) \delta X^\mu(\sigma)} - \frac{1}{(2\pi \alpha')^2} [X_\mu'(\sigma)]^2 \right) G_{\text{string}}(C_{xz}, A) \right\} \quad (1.33)$$

together with the boundary conditions:

$$G_{\text{string}}(C_{xz}, 0) = G_{\text{string}}(C_{xz}, \infty) = 0. \quad (1.34)$$

Let us now evaluate in details the quark-antiquark potential from the general Nambu-Goto string, path integral in $R^D$

$$\psi[C_{(R,T)}] = \int D^C[X^\mu(\sigma, \zeta)] \times \exp \left\{ - \frac{1}{2\pi \alpha'} \left[ \int_0^T d\zeta \int_0^R d\sigma \sqrt{\det(h(X^\mu(\sigma, \zeta)))} \right] \right\} \quad (1.35)$$

Here the orthogonal dynamical string vector position is considered as closed quantum iemic fluctuations from the static quark-antiquark trajected by $C_{(R,T)}$ i.e.:

- a) $$X^\mu(\sigma, \zeta) = \zeta \hat{e}_1 + \sigma \hat{e}_2 + \sqrt{\pi \alpha'} Y^\mu(\sigma, \zeta)$$

- b) $$\begin{cases} Y^\mu(\sigma, \zeta \pm T) = Y^\mu(\sigma, \zeta) \\ Y^\mu(0, \pm T) = Y^\mu(0, 0) \\ \mu = 2, 3, ..., D-2 \end{cases}$$

- c) $$h_{00}(X^\mu(\sigma, \zeta) = (\partial_\zeta X^\mu \partial_\zeta X_\mu)(\sigma, \zeta) = 1 + \pi \alpha' (\partial_\zeta Y^\mu \partial_\zeta Y^\mu)(\sigma, \zeta)$$

- d) $$h_{01}(X^\mu(\sigma, \zeta) = \pi \alpha' (\partial_\alpha Y^\mu \partial_\zeta X^\mu)(\sigma, \zeta)$$

- e) $$h_{11}(X^\mu(\sigma, \zeta) = 1 + \pi \alpha' (\partial_\alpha Y^\mu \partial_\alpha X^\mu)(\sigma, \zeta) \quad (1.36)$$

As a consequence, we have explicitly the following one-loop order approximation for the string path integral weight eq. (1.35):

$$\frac{1}{2\pi \alpha'} \sqrt{h(X^\mu(\sigma, \zeta))} = \frac{1}{2\pi \alpha'} \left[ 1 + \pi \alpha' \left( \frac{\partial Y^\mu}{\partial \zeta} \frac{\partial Y^\mu}{\partial \zeta} + \frac{\partial Y^\mu}{\partial \sigma} \frac{\partial Y^\mu}{\partial \sigma} \right) \right] \times O((\alpha')^2) \quad (1.37)$$

As a result of substituting eq. (1.36) on eq. (1.37), one gets the following closed bosonic string Gaussian path-integral to evaluate

$$\psi[C_{(R,T)}] = \int_{Y^\mu(\sigma, \zeta=T)=Y^\mu(\sigma, \zeta)} D^F[Y^\mu(\sigma, \zeta)] \times \exp \left\{ \left( -\frac{RT}{2\pi \alpha'} \right) - \frac{1}{2} \int_0^T d\zeta \int_0^R d\sigma (Y^\mu(-\Delta)'_{(R,T)} Y_\mu)(\sigma, \zeta) \right\} = e^{-\frac{RT}{2\pi \alpha'}} \left( \det \left( \frac{-D^2}{4\pi} (-\Delta)'_{(R,T)} \right) \right) \quad (1.38)$$

where the Laplacian \(-\Delta'_{(R,T)}\) on the rectangle \(C_{(R,\pm 1)}\) has Dirichlet boundary conditions and considered projected out from the zero modes.

It has been evaluated fully on the literature ([8]):

$$\det \left[ \frac{-D^2}{4\pi} (-\Delta'_{(R,T)}) \right] = \left[ \left( \frac{R}{T} \right)^{\frac{D-2}{2}} e^{\mp \frac{\pi}{12} \frac{T}{R} (D-2)} \times \left( \prod_{n=1}^\infty \left( 1 - e^{\mp \frac{n T}{R}} \right)^{-2(D-2)} \right) \right] \quad (1.39)$$

At this point, one can easily verify the string result for the quark-antiquark potential:

$$V(R) = \lim_{T \to \infty} \left( -\frac{1}{T} \ln \psi[C_{(R,T)}] \right) = \frac{1}{2\pi \alpha'} R - \frac{(D-2)\pi}{6} \cdot \frac{1}{R} \underbrace{}_{\text{Luscher correction}} \quad (1.40)$$
