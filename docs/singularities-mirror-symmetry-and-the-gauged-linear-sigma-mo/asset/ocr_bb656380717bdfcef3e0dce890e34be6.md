where $\{\phi_i\}_{i=1}^N$ is a basis of $H$, and $q$ is a formal variable, and the correlator denotes an orbifold Gromov-Witten invariant (see [9] for more details).

Put

$f_Q(x) = x_1^{a_1} + \cdots + x_n^{a_n} - \frac{1}{Q} x_1 \cdots x_n$

and let $\{a_1, \dots, a_r\}$ be the set of values of $Q$ for which the function has a non-isolated critical point. Let $\Sigma = \mathbb{C}^n \setminus \{0, a_1, \dots, a_r\}$ be the punctured Riemann sphere. Let $\mathbb{F} \to \Sigma$ be the vector bundle on $\Sigma$ whose fiber over $Q \in \Sigma$ is

$\mathbb{F}_Q := \tilde{H}_+(f_Q, \mathbb{C}) := \Omega_{\mathbb{C}^n, [0]}^n / [zd + df_Q \wedge] \Omega_{\mathbb{C}^n, [0]}^{n-1}[z].$

Let us point out that $f_Q$ is a weighted homogeneous polynomial, so the operator $\rho = 0$, that is, the grading operator of any homogeneous opposite subspace, is automatically a Hodge grading operator. The mirror map

$\text{Mir}: \text{F}|\Delta' \to \Delta^* \times H[\mathbb{E}],$

where $\Delta^* := \Delta \setminus \{0\} \subset \mathbb{C}$, is defined by

$\text{Mir}\left(x_1^{\beta_1} \dots x_n^{\beta_n} \frac{dx_1 \dots dx_n}{Q}\right) := S(\tau(Q), 1, -z) I^Q(Q, z).$

Using the divisor equation from Gromov-Witten theory, we can also write

$S(\tau(Q), 1, -z) = S(\tau_\text{tw}(Q), q, -z) e^{-p \log q / z}, \quad q = e^{\tau_0(Q)}.$

# 4.4. Mirror symmetry.

The ancestor Orbifold Gromov-Witten theory of $Y$ defines a Cohomological Field Theory (CohFT)

$\Lambda_{g,n}: H^{\otimes n} \to H^*(\overline{\mathcal{M}}_{g,n}, \mathbb{C})$

by the following formula

$\Lambda_{g,n}(a_1, \dots, a_n) = \sum_{d=0}^\infty q^d \mathfrak{f}_z \left(\text{ev}^*(a_1 \otimes \cdots \otimes a_n) \cap [\overline{\mathcal{M}}_{g,n}(Y, d)]^\text{virt}\right)$

where $\overline{\mathcal{M}}_{g,n}(Y, d)$ is the moduli space of orbifold stable maps to $Y$, while $[\cdot]^\text{virt}$ denotes the virtual fundamental cycle, and ev and ft are respectively the evaluation map and the forgetful map

$\overline{\mathcal{M}}_{g,n}(Y, d) \xrightarrow{\text{ev}} IY^n .$ 
 $\downarrow^{\text{ft}}$ 
 $\overline{\mathcal{M}}_{g,n}$

Recall that the evaluation map ev is defined by evaluating the orbifold map at the marked points, and the forgetful map ft is defined by forgetting the map to the target Y, and the orbifold structure on the domain curve, and by contracting unstable components.

The total ancestor potential of Y is by definition the following generating function of intersection numbers

$\mathcal{A}_{t,d}^Y(\hbar, t) = \exp\left( \sum_{g,n=0}^\infty \frac{\hbar^{g-1}}{n!} \int_{\overline{\mathcal{M}}_{g,n}} \Lambda_{g,n}^t(t(\psi_1), \dots, t(\psi_n)) \right),$