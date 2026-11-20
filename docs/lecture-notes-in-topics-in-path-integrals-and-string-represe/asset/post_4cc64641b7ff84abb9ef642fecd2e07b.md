
Moreover $w(t; p_0, q_0)$ is a $C^1$ application of $R^{2DN+1}$ to $R^{2DN}$ (see ref. [1]).

Note that if $V(q^*)$ is a Lipschitzian function on $C^2(R^{DN})$ the theorem necessarily holds true.

We aim at this section point out a simple new mathematical argument of the fundamental eq. (9.18) by means of Hilbert Space Techniques and the R.A.G.E.'s theorem. Let us begin by introducing for each initial condition $q(0), p(0)$, a function $\omega_{q_0, p_0}(t) \equiv (q(t), p(t))$, here $q(t), p(t)$ is the assumed global unique solution of eq. (9.17) with prescribed initial conditions. Let $U_t : L^2(R^{6N}) \to L^2(R^{6N})$ be the unitary operator defined by

$$
(U_t f)(q, p) = f(\omega_{q_0, p_0}(t)) \quad (9.19)
$$

We have the following theorem (Liouville's theorem ([1])).

**Theorem 4.** $U_t$ is a unitary one-parameter group whose infinitesimal generator is $-iL$, where $-iL$ is the essential self-adjoint operator acting on $C_0^\infty(R^{6N})$ defined by the Poisson bracket.

$$
(Lf)(p, q) = \{f, H\}(q, p) = \sum_{i=1}^{3N} \left( \frac{\partial f}{\partial q_i} \frac{\partial H}{\partial p_i} - \frac{\partial f}{\partial p_i} \frac{\partial H}{\partial q_i} \right) (q, p) \quad (9.20)
$$

The basic result we are using to show the validity of the ergodic limit eq. (9.18) is the famous R.A.G.E.'s theorem exposed on section 1.

**Theorem 5.** Let $\phi \in H_c(-i\hat{L})(L^2(R^{6N}))$, here $H_c(-i\hat{L})$ is the continuous subspace associated to self-adjoint operator $-i\hat{L}$. For every vector $\beta \in L^2(R^{6N})$, we have the result

$$
\lim_{T \to \infty} \frac{1}{T} \int_0^T |(\beta, U_t \psi)|^2 dt = 0, \quad (9.21)
$$

or equivalently for every $\psi \in L^2(R^{6N})$ and $\beta \in L^2(R^{6N})$

$$
\lim_{T \to \infty} \frac{1}{T} \int_0^T (\beta, U_t \psi) dt = (\beta, \mathcal{P}_{ker(-i\hat{L})} \psi) \quad (9.22)
$$

where $\mathcal{P}_{ker(-i\hat{L})}$ is the projection operator on the (closed) subspace $ker(-i\hat{L})$.

That eq. (9.22) is equivalent to eq. (9.21) is a simple consequence of the Schwartz inequality below written

$$
\left|\int_0^T (\beta, U_t \psi) dt\right| \le \left(\int_0^T |(\beta, U_t \psi)|^2 dt\right)^{\frac{1}{2}} \left(\int_0^T 1 dt\right)^{\frac{1}{2}} \quad (9.23)
$$

or

$$
\left| \frac{1}{T} \int_0^T (\beta, U_t \psi) dt \right| \le \left( \frac{1}{T} \int_0^T |(\beta, U_t \psi)|^2 dt \right)^{\frac{1}{2}} \quad (9.24)
$$

As a consequence of eq. (9.23), we can see that the linear functional \(\eta(f)\) of the Ergodic theorem is exactly given by (just consider \(\beta(p,q) \equiv 1\) on supp of \(\mathbb{P}_{\ker(-iL)}(\psi)\), for \(\psi \in C_c(\mathbb{R}^{6N})\) arbitrary)

$$
\eta(f) = \int_{\mathbb{R}^{6N}} dq dp \, \mathbb{P}_{\ker(-iL)}(f)(q,p). \quad (9.25)
$$

By the Riesz's theorem applied to \(\eta(f)\), we can re-write (represent) eq. (9.25) by means of a (kernel)-function \(h_{\eta(H)}(q,p)\), namely

$$
\eta(f) = \int_{\mathbb{R}^{6N}} d^{3N}q \, d^{3N}p \cdot f(p,q) \cdot h_{\eta(H)}(p,q) \quad (9.26)
$$

where the function \(h_{\eta(H)}(q,p)\) satisfies the relationship

$$
\{h_{\eta(H)}, L\} = \sum_{i=1}^{3N} \left( \frac{\partial h_{\eta(H)}}{\partial q_i} \frac{\partial H}{\partial p_i} - \frac{\partial H}{\partial q_i} \frac{\partial h_{\eta(H)}}{\partial p_i} \right) = 0 \quad (9.27)
$$

or equivalently \(h_{\eta(H)}(q,p)\) is a "smooth" function of the Hamiltonian function \(H(q,p)\), by imposing the additive Boltzmann behavior for \(h_{\eta(H)}(q,p)\) namely, \(h_{\eta(H_1+H_2)} = h_{\eta(H_1)} \cdot h_{\eta(H_2)}\), one obtains the famous Boltzmann weight as the (unique) mathematical output associated to the Ergodic Theorem on Classical Statistical Mechanics in the presence of a thermal reservoir ([4], [5]).

$$
h_{\eta(H)}(q,p) = \exp\{-\beta H(q,p)\} / \int d^{3N}q \, d^{3N}p \, \exp\{-\beta H(q,p)\} \quad (9.28)
$$

with \(\beta\) a (positive) constant which is identified with the inverse macroscopic temperature of the combined system after evaluating the system internal energy in the equilibrium state. Note that \(||h_{\eta(H)}||_{L^2} = 1\) since \(||\eta(f)|| = 1\).

A last remark should be made related to eq. (9.28). In order to obtain this result one should consider the non-zero value in ergodic limit

$$
\lim_{T \to \infty} \frac{1}{T} \int_0^T dt \, \langle U_t \psi \mid (q,p) h_{\eta(H)}(q,p) = \langle h_{\eta(H)}, \mathcal{P}_{\ker(-iL)}(\psi) \rangle \quad (9.29)
$$

or by a pointwise argument (for every \(t\))

$$
(U_{-t} h_{\eta(H)}) \in \mathcal{P}_{\ker(-iL)}, \quad (9.30)
$$

that is

$$
h_{\eta(H)} \in \mathcal{P}_{\ker(-iL)} \Leftrightarrow Lh = 0. \quad (9.31)
$$

## 9.4 On the invariant ergodic functional measure for non-linear Klein-Gordon wave equations with kinetic trace class operators

Let us start by considering the following initial value non-linear wave equation with a positive trace class operator as a kinetic operator on $\mathbb{R}^D$ ([4]), with $U(x,t) \in C(R^+, L^2(R^N))$ (see Theorem 3 for the discretized case)$^2$

$$
U_{tt}(x,t) = - \left[ \chi_\Omega((-\Delta)^\alpha + m^2)^{-1} \chi_\Omega \right]^{-1} U(x,t) + \frac{\delta V(U)}{\delta U}(x,t) \quad (9.32-a)
$$
$$
U(x,0) = f(x) \in S(\mathbb{R}^D) \quad (9.32-b)
$$
$$
U_t(x,0) = g(x) \in S(\mathbb{R}^D)
$$

Here the Klein-Gordon kinetic operator is given by an important set of inverse class of trace operator on Mathematical Physics of Constructive Field Theory of rigorous path integrals ([4]), and defined by continuum powers of the (strictly positive) Laplacian operator on $R^D$ (or any other strongly uniform elliptic operator) but projected on a given compact domain $\Omega \subset R^D$ through its characteristic function $I_\Omega(x) \equiv \chi_\Omega(x) \equiv \begin{cases} 1 & x \in \Omega \\ 0 & x \in \Omega^c \end{cases}$. The integral kernel of such class is given (defined) by

$$
T_{\Omega, \alpha, m^2} = \chi_\Omega(x)((-\Delta)^\alpha + m^2)^{-1}(x,y)\chi_\Omega(y). \quad (9.33)
$$

The non-negative non-linear term $V(U(x,t))$ on our proposed Klein-Gordon Model eqs. (9.32-a)-(9.32-b) is such that it allows for global solutions of the associated initial value Klein-Gordon problem. Namely

$$
\|\nabla_{R^D} V(q')\|_{R^D} \le C(\|q'\|_{R^D}^2 + \alpha^2)^{1/2}. \quad (9.34)
$$

We now consider the discretized ($N$ particle) wave motion Hamiltonian associated to the non-linear Klein-Gordon wave equation (for $\alpha > \frac{D}{2}$)

$$
H(p_i, q_i) = \sum_{i=1}^N \left\{ \frac{p_i^2}{2} + \lambda x_i^2 q_i^2 + \tilde{V}_N(q_1, \dots, q_N) \right\}. \quad (9.35)
$$

Here

$$
U(x,t) = \sum_{i=1}^\infty q_i(t) \phi_i(x) \quad (9.36-a)
$$

$$
(T_{(\Omega, \alpha, m^2)} \phi_i)(x) = \left(\frac{1}{\Lambda_i}\right) \phi_i(x) \quad (9.36-b)
$$

$$
\tilde{V}_N(q_1, \dots, q_N) = \int_{R^D} V \left( \sum_{i=1}^N q_i(t) \phi_i(x) \right) d^D x \quad (9.36-c)
$$

Note the pointwise convergence for each fixed \( t \in R^+ \)

$$
\lim_{N \to \infty} \left( \tilde{V}_N(q_1, \dots, q_N) \right) = \int_{R^D} V(U(x,t)) d^D x. \quad (9.37)
$$

If \( F \in C_c(R) \), it holds true also

$$
\lim_{N \to \infty} \left\{ \int_{R^D} \left[ F \left( \sum_{i=1}^N q_i(t) \phi_i(x) \right) \right] d^D x \right\} \equiv^{(definition)} \tilde{F}_N(q_1(t), \dots, q_N(t)) \xrightarrow{\text{pointwise convergence for each fixed } t} \int_{R^D} F(U(x,t)) d^D x \quad (9.38)
$$

After these remarks we have our principal result

### Theorem 6. Under the above stated conditions, we have the von Neumann–Birkhoff result in the infinite dimension case

$$
\lim_{T \to \infty} \left\{ \frac{1}{T} \int_0^T \left[ \int_{R^D} F(U(x,t)) d^D x \right] dt \right\} = \int_{R^D} d^D x \left\{ \int (d\mu_{(\Omega, \alpha, m^2)}(\varphi(x)) \left( e^{-\beta \int_{R^D} V(\varphi(x)) d^D x} \right) F(\varphi(x)) \right\} \quad (9.39)
$$

### Proof. Let us apply the already proved ergodic theorem for our \( N \)-particle system with Hamiltonian function eq. (9.35). Namely

$$
\lim_{T \to \infty} \left\{ \frac{1}{T} \int_0^T \tilde{F}_N(q_1(t), \dots, q_N(t)) dt \right\} = \frac{1}{Z} \left\{ \int_{R^{N \cdot D}} \tilde{F}_N(q_1, \dots, q_N) \exp \left[ -\beta \left( \sum_{i=1}^N \Lambda_i^2 q_i^2 + \tilde{V}_N(q_1, \dots, q_N) \right) \right] \right\} \quad (9.40)
