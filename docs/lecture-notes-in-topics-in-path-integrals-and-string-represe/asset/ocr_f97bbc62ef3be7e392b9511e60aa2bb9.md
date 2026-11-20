$(T_{(\Omega, \alpha, m^2)} \phi_i)(x) = \left(\frac{1}{\Lambda_i}\right) \phi_i(x)$ (9.36-b)

$\tilde{V}_N(q_1, \dots, q_N) = \int_{R^D} V \left( \sum_{i=1}^N q_i(t) \phi_i(x) \right) d^D x$ (9.36-c)

Note the pointwise convergence for each fixed \( t \in R^+ \)

$\lim_{N \to \infty} \left( \tilde{V}_N(q_1, \dots, q_N) \right) = \int_{R^D} V(U(x,t)) d^D x.$ (9.37)

If \( F \in C_c(R) \), it holds true also

$\lim_{N \to \infty} \left\{ \int_{R^D} \left[ F \left( \sum_{i=1}^N q_i(t) \phi_i(x) \right) \right] d^D x \right\} \equiv^{(definition)} \tilde{F}_N(q_1(t), \dots, q_N(t)) \xrightarrow{\text{pointwise convergence for each fixed } t} \int_{R^D} F(U(x,t)) d^D x$ (9.38)

After these remarks we have our principal result

# **Theorem 6.** Under the above stateg conditions, we have the Von-Neumann Birkoff result in the infinite dimension case

$\lim_{T \to \infty} \left\{ \frac{1}{T} \int_0^T \left[ \int_{R^D} F(U(x,t)) d^D x \right] dt \right\} = \int_{R^D} d^D x \left\{ \int (d\mu_{(\Omega, \alpha, m^2)}(\mu(\varphi(x))) \left( e^{-\beta \int_0^D V(\varphi(x)) d^D x} \right) F(\varphi(x)) \right\}$ (9.39)

# **Proof.** Let us apply the already proved ergodic theorem for our \( N \)-particle system with Hamiltonian function eq. (9.35). Namely

$\lim_{T \to \infty} \left\{ \frac{1}{T} \int_0^T \tilde{F}_N(q_1(t), \dots, q_N(t)) dt \right\} = \frac{1}{Z} \left\{ \int_{R^{N \cdot D}} \tilde{F}_N(q_1, \dots, q_N) \exp \left[ -\beta \left( \sum_{i=1}^N \Lambda_i^2 q_i^2 + \tilde{V}_N(q_1, \dots, q_N) \right) \right] \right\}$ (9.40)