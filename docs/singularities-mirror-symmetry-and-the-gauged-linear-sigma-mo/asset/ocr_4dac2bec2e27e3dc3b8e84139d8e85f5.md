# PROPOSITION 1.3. There exists a unique series

\( R(t, z) = 1 + \sum_{k=1}^{\infty} R_k(t) z^k, \quad R_k(t) \in \text{End}(\mathbb{C}^N), \)

such that

\(\nabla \left( \Psi(t) R(t, z) e^{U(t)/z} \right) = 0,\)

where \( U(t) \) is a diagonal matrix with diagonal entries \( u_1(t), \dots, u_N(t) \). The series satisfies the symplectic condition \( R(t, z)R(t, -z)^\text{T} = 1 \), where \( ^\text{T} \) is the transpose with respect to the Frobenius pairing.

# 1.3. Quantization formalism.

Given a vector space \( H \) equipped with a non-degenerate pairing \( (\cdot, \cdot) \) and a vector \( e \in H \), we construct the vector space \( \mathcal{H} := H[[z]] \) of formal Laurent series in \( z \) with coefficients in \( H \). The form

\(\Omega(f_1, f_2)(z) = \text{Res}_{z=0} (f_1(-z), f_2(z)) dz\)

turns \( \mathcal{H} \) into a symplectic vector space.

Let \( \{\phi^\alpha\}_{\alpha=1}^N \subset H \) be the basis dual to \( \{\phi_\alpha\}_{\alpha=1}^N \) with respect to the pairing \( (\cdot, \cdot) \). Then the following linear functions

\( p_{k, \alpha}(f) := \Omega(f, \phi_\alpha z^k), \quad q_{k, \alpha}(f) := \Omega(\phi^\alpha(-z)^{-k-1}, f) \)

are Darboux coordinates on \( \mathcal{H} \). Finally, let us introduce also the *Fock space*

\(\mathbb{C}_\hbar[q_{k, \alpha} + \delta_{1, \alpha} c_a (1 \le a \le N, k \ge 0)],\)

where \( \mathbb{C}_\hbar \) is the field of formal Laurent series in \( \hbar^{\frac{1}{2}} \) and the constants \( c_a \) are the coordinates of \( e \) in the basis \( \{\phi_\alpha\} \), that is, \( e = \sum_{\alpha=1}^N c_\alpha \phi_\alpha \). The quantization formalism consists of two projective representations of the Fock space. The first one is defined on the Poisson Lie algebra of quadratic Hamiltonians on \( \mathcal{H} \) and the second one on the Lie algebra of infinitesimal symplectic transformations of \( \mathcal{H} \).

+   1) Suppose that \( h \in \mathbb{C}[p_{k, \alpha}, q_{k, \alpha}] \) is an arbitrary formal series. Then we define

\(\widehat{h} := h(\widehat{p}, \widehat{q}) \text{ ,}\)

where

\(\widehat{p}_{k, \alpha} = \sqrt{\hbar} \frac{\partial}{\partial q_{k, \alpha}}, \quad \widehat{q}_{k, \alpha} = \frac{1}{\sqrt{\hbar}} q_{k, \alpha}\)

and \( : : \) is the normal ordering, i.e., where differentiation is applied first. Note that \( \widehat{h} \) is a formal differential operator. In general, it might fail to act on the Fock space.

+   2) Suppose now that \( A \in \text{End}(\mathcal{H}) \) is an infinitesimal symplectic transformation, i.e.,

\(\Omega(Af_1, f_2) + \Omega(f_1, Af_2) = 0, \quad \forall f_1, f_2 \in \mathcal{H}.\)

Then the map \( f \mapsto Af \) can be viewed as a linear Hamiltonian vector field on \( \mathcal{H} \) with Hamiltonian

\( h_A(f) = \frac{1}{2} \Omega(Af, f). \)