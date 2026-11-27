In this case, we have used the physical intuition that the pencils \(X_{\mathcal{O}, \psi}\) have the same mirror, in the sense of Greene–Plesser–Roan, to extract arithmetic consequences. Since all of the pencils listed in Table 1 are invertible, one may ask whether this phenomenon holds for other cases of the BHK mirror construction: if \(X_{A^T}\) and \(X_{B^T}\) have common properties, do \(X_A\) and \(X_B\) share arithmetic properties? The results of [DKSSVW18] show that for projective invertible pencils, one can detect common properties using only the matrices \(A^T\) and \(B^T\):

THEOREM 4.1. [DKSSVW18] Let \(X_{A, \psi}\) and \(X_{B, \psi}\) be invertible pencils of Calabi-Yau \((n-1)\)-folds in \(\mathbb{P}^n\). Suppose \(A\) and \(B\) have the same dual weights \((q_0, ..., q_n)\), and let \(d^2 = q_0 + \cdots + q_n\). Then for each \(\psi \in \mathbb{F}_q\) such that \(\gcd(d, q(n+1)d^2) = 1\) and the fibers \(X_{A, \psi}\) and \(X_{B, \psi}\) are nondegenerate and smooth, the polynomials \(P X_{A, \psi}(T)\) and \(P X_{B, \psi}(T)\) have a common factor \(R_\psi(T) \in \mathbb{Q}[T]\) with \(\deg R_\psi(T) \ge D(q_0, ..., q_n)\).

where \(D(q_0, ..., q_n)\) is the degree of the Picard-Fuchs equation for the holomorphic form.

By results of Gährs in [Gäh13], the Picard-Fuchs equation for the holomorphic form depends only on the dual weights, and is hypergeometric. The proof of Theorem 4.1 uses this fact together with Dwork’s \(p\)-adic cohomology theory. Though the details of the proof depend on properties of exponential sums, the intuition is that the zeta function can be calculated as the characteristic polynomial of the Frobenius action on \(p\)-adic cohomology, and that one can identify a subspace of this cohomology space corresponding to the holomorphic form and its derivatives.

One may also use \(A^T\) and \(B^T\) to detect coincidences of unit roots. This gives less information about the structure of the zeta function, but requires fewer conditions on the field \(\mathbb{F}_q\).

PROPOSITION 4.2. [DKSSVW18] Let \(F_A(x)\) and \(F_B(x)\) be invertible polynomials in \(n+1\) variables satisfying the Calabi-Yau condition. Suppose \(A^T\) and \(B^T\) have the same weights. Then for all \(\psi \in \mathbb{F}_q\) and in all characteristics (including when \(p | d^T\)), either the unit root of \(X_{A, \psi}\) is the same as the unit root of \(X_{B, \psi}\), or neither variety has a nontrivial unit root.

COROLLARY 4.3. [DKSSVW18] Let \(F_A(x)\) and \(F_B(x)\) be invertible polynomials in \(n+1\) variables satisfying the Calabi-Yau condition. Suppose \(A^T\) and \(B^T\) have the same weights. Then for any fixed \(\psi \in \mathbb{F}_q\) and in all characteristics (including \(p | d^T\)) the \(\mathbb{F}_q\)-rational point counts for fibers \(X_{A, \psi}\) and \(X_{B, \psi}\) are congruent as follows:

\(\# X_{A, \psi} \equiv \# X_{B, \psi} \pmod q.\)

In these cases, the unit root is determined by a formal power series depending on

\(D F_{D-1} \left( \alpha_i | \beta_j | (\prod q_k^{-q_k}) \psi^{-d} \right)\)

where the parameters \(\alpha_i\) and \(\beta_j\) depend only on the dual weights \(q_i\). This follows from results of Miyatani in [Miy15] when \(X_{A, \psi}\) is smooth and \(\psi \neq 0\), or Adolphson and Sperber in [AS16], in general. Thus, there is a truncated hypergeometric formula for \(\# X_\psi(\mathbb{F}_q) \pmod q\), generalizing the results of Igusa for the Legendre family.