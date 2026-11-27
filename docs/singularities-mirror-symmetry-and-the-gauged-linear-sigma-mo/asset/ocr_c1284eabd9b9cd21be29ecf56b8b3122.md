The most important observation is that \(Ob_{\mathcal{P}/\mathcal{D}_q}\) has a cosection \(\sigma\). It is defined fiberwise as follows: Given a point \(\xi = (C, \mathcal{L}, \varphi, \rho) \in \mathcal{P}\), the fiber of \(Ob_{\mathcal{P}/\mathcal{D}_q}\) over \(\xi\) is

\(Ob_{\mathcal{P}/\mathcal{D}_q}|_\xi = H^1(C, \mathcal{L}^{\otimes 5}) \oplus H^1(C, \mathcal{L}^{-5} \otimes \omega_C).\)

Taking a vector \(v\) in the fiber,

\(v = ((\dot{\varphi}_1, \dots, \dot{\varphi}_5), \dot{\rho}) \in Ob_{\mathcal{P}/\mathcal{D}_q}|_\xi.\)

Define

(5.3) \(\sigma|_\xi((\dot{\varphi}_1, \dots, \dot{\varphi}_5), \dot{\rho}) := \dot{\rho} \sum_{i=1}^5 \varphi_i^5 + 5\rho \sum_{i=1}^5 \varphi_i^4 \dot{\varphi}_i.\)

Why does the cosection take the form above?

Take a function

\(pw = p(x_1^5 + \dots + x_5^5),\)

with each variable considered as a function of the time variable \(t\). If we take the derivative of \(pw\) with respect to \(t\) and use the physics notation, we get the form (5.3) of the cosection.

The degeneracy locus of \(\sigma\), which is the set of points \(\xi\) over which \(\sigma\) is not surjective, is determined by

\(\dot{\rho} \sum_{i=1}^5 \varphi_i^5 + 5\rho \sum_{i=1}^5 \varphi_i^4 \dot{\varphi}_i = 0 \text{ for all } (\dot{\varphi}_1, \dots, \dot{\varphi}_5).\)

We obtain the description of the degeneracy locus as

\(\{\xi \in \mathcal{P} | \sum_{i=1}^5 \varphi_i^5 = 0, \rho = 0\} = \overline{\mathfrak{M}}_g(Q, d).\)

Thus, the degeneracy locus is just the moduli stack is just the moduli stack \(\overline{\mathfrak{M}}_g(Q, d)\) of stable maps to the quintic \(Q\), which is proper. Note that the original moduli stack of \(p\)-fields \(\mathcal{P}\) is not proper due to the presence of sections \(\varphi\) and \(p\).

The relative obstruction sheaf \(Ob_{\mathcal{P}/\mathcal{D}_q}\) admits a map to the absolute obstruction sheaf \(Ob_{\mathcal{P}}\), and the cosection \(\sigma\) can be lifted to a cosection of \(Ob_{\mathcal{P}}\). Using the technique in §4, we can define a localized virtual cycle of \(\mathcal{P}\) as

\([\overline{\mathfrak{M}}_g(\mathbb{P}^4, d)]_{loc}^{vir} \in A_*\overline{\mathfrak{M}}_g(Q, d).\)

If we use this virtual cycle to define an invariant of the quintic \(Q\), denoted by \(N_g(d^p)\), and let \(N_g(d)\) be the Gromov-Witten invariants of the quintic, then we have the following theorem:

# THEOREM 5.1 (Chang-J. Li). The invariants defined by the virtual cycle \([\overline{\mathfrak{M}}_g(\mathbb{P}^4, d)]_{loc}^{vir}\) equal the Gromov-Witten invariants of the quintic \(Q\) up to a sign, that is,

\(N_g(d^p) = (-1)^{5d+1-g} N_g(d).\)

Let's outline the road map of the proof of the theorem.

+   (1) Let \(\overline{\mathfrak{M}}_g\) be the stack of pre-stable curves. Recall that the Gromov-Witten invariants are defined using the virtual cycle from the perfect obstruction theory

\((R\pi_* f^* T_Q)^\vee \to \mathbb{L}_{\overline{\mathfrak{M}}_g(Q, d)/\overline{\mathfrak{M}}_g}^{\bullet -1}\)