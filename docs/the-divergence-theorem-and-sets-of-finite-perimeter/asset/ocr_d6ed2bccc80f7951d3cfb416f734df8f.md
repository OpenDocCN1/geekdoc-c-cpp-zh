result, sufficient for proving a satisfactory integration by parts theorem stated below.

# Theorem 2.3.9 (Integration by parts). Let \( \Omega \subset \mathbb{R}^n \) be an open set, and let both \( v : \Omega \rightarrow \mathbb{R}^n \) and \( g : \Omega \rightarrow \mathbb{R} \) be locally bounded and pointwise Lipschitz almost everywhere in \( \Omega \). Assume \( \text{div}\ v \in L^1_{\text{loc}}(U) \) and \( Dg \in L^1_{\text{loc}}(\Omega; \mathbb{R}^{n}) \). If \( gv \in \text{Adm}(\Omega; \mathbb{R}^n) \) and \( \operatorname{spt}(gv) \subset \bar{\Omega} \), then

\[ \int_{\Omega} g(x)\,\text{div}\ v(x)\,dx = -\int_{\Omega} Dg(x) \cdot v(x)\,dx. \]

**PROOF.** Let \( w = gv \), and let \( A \subset \bar{\Omega} \) be a dyadic figure with \( \operatorname{spt}\ w \subset \operatorname{int}\ A \). By the assumptions, \( v \) and \( g \) are measurable and bounded in \( A \). Thus

\[ \text{div}\ w = g\,\text{div}\ v + Dg \cdot v \]

belongs to \( L^1(A) \). Since \( w \upharpoonright \partial A = 0 \), Theorem 2.3.7 yields

\[ 0 = \int_A \text{div}\ w(x)\,dx = \int_A g(x)\,\text{div}\ v(x)\,dx + \int_A Dg(x) \cdot v(x)\,dx. \quad (\ast) \]

Let \( x \in \Omega - A \). Then \( \text{div}\ v(x) = 0 \), since \( w \) vanishes in the open set \( \Omega - A \). Thus \( g(x)\,\text{div}\ v(x) = -Dg(x) \cdot v(x) \) and either \( g(x) = 0 \) or \( v(x) = 0 \). This shows that \( \operatorname{spt}(g\,\text{div}\ v) \) and \( \operatorname{spt}(Dg \cdot v) \) are subsets of \( \bar{A} \), and the theorem follows from \( (\ast) \).

# Remark 2.3.10. The integration by parts theorem is usually applied when both \( g \) and \( v \) are admissible, and either \( g \) or \( v \) has compact support contained in \( \Omega \); see Proposition 2.3.5.

# 2.4. Convergence of dyadic figures

As figures do too specialized for applications, it is desirable to extend the divergence theorem to a larger family of sets. With the sole purpose of enhancing intuition, we describe the first step of the most obvious approach to this problem. Our main results will be obtained from less obvious but more efficient ideas of R. Caccioppoli [14] and E. De Giorgi [18, 19].

# Lemma 2.4.1. Let \( \{A_i\} \) be a sequence of measurable sets, and let \( E \subset \mathbb{R}^n \) be any set. If \( \lim |E \triangle A_i| = 0 \), then \( E \) is measurable and for each \( f \in L^1(\mathbb{R}^n) \),

\[ \lim \int_{A_i} f(x)\,dx = \int_E f(x)\,dx. \]

**PROOF.** Since \( \lim |E - A_i| = \lim |A_i - E| = 0 \), passing to a subsequence if necessary, we may assume that \( |E - A_i| \leq 2^{-i} \) and \( |A_i - E| \leq 2^{-i} \) for \( i = 1, 2, \dots \). Letting

\[ I := \liminf A_i = \bigcap_{j=1}^{\infty} \bigcup_{i \geq j} A_i \quad \text{and} \quad S := \limsup A_i = \bigcap_{j=1}^{\infty} \bigcup_{i \geq j} A_i, \]

we infer \( |E - I| = |S - E| = 0 \). As \( I \subset S \) implies \( |E \triangle I| = |E \triangle S| = 0 \), the set \( E \) is measurable and \( \lim \|\chi_E - \chi_{A_i}\|_{L^1(\mathbb{R}^n)} = 0 \). Any subsequence \( \{B_j\} \) of \( \{A_i\} \) has a