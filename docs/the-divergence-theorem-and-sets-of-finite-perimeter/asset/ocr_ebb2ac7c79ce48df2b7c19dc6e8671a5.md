# 7.1. Approximating from inside

Observe that \( F(B) = \beta|E - B| + \mu(\partial B) \) for each \( B \in \mathcal{E} \), and that the inequality we wish to prove is transformed to

\[ \mu(\partial_* A \cap B_+) \le \mathcal{H}^{n-1}(A \cap \partial B_{s_k}) + \beta|A \cap B_+|. \tag{*} \]

By Lemma 4.5.5, there is an increasing sequence \( \{s_k\} \) of positive numbers such that \( \lim s_k = r \) and \( \mathcal{H}^{n-1}(\partial_* A \cap \partial B_{s_k}) = 0 \) for \( k = 1, 2, \dots \). As \( A \) minimizes \( F \), for \( C_k := A - B_{s_k} \) we obtain

\[ \begin{aligned} \beta|E - A| + \mu(\partial_* A) &= F(A) \le F(C_k) = \beta|E - C_k| + \mu(\partial_* C_k), \\ \end{aligned} \]

and consequently

\[ \begin{aligned} \mu(\partial_* A) &\le \mu(\partial_* C_k) + \beta|A - C_k| \\ &= \mu(\partial_* C_k) + \beta|A \cap B_{s_k}| \le \mu(\partial_* C_k) + \beta|A \cap B_+|. \end{aligned} \]

In addition \( \partial_* A - B_r = \partial_* C_k - B_r \), since \( B_{s_k} \subset \text{int} \, B_r \). Hence

\[ \begin{aligned} \mu(\partial_* A \cap B_r) &= \mu(\partial_* A) - \mu(\partial_* A - B_r) \\ &= \mu(\partial_* C_k) + \beta|A \cap B_+| - \mu(\partial_* C_k - B_r) \\ &= \mu(\partial_* C_k \cap B_r) + \beta|A \cap B_+| \end{aligned} \]

for \( k = 1, 2, \dots \). Thus to prove (\*), it suffices to verify

\[ \lim \mu(\partial_* C_k \cap B_r) = \mathcal{H}^{n-1}(A \cap \partial B_r). \tag{**} \]

To this end, let \( D_k := B_r - B_{s_k} \), and note that \( \mathcal{H}^{n-1}(\partial_* A \cap \partial D_k) = 0 \) by the choice of \( r \) and \( s_k \). In particular,

\[ \begin{aligned} \lim \mathcal{H}^{n-1}(\partial_* A \cap D_k) &= \lim \mathcal{H}^{n-1}(\partial_* A \cap \text{int} \, D_k) = 0. \tag{\dagger} \end{aligned} \]

As \( A = \text{int}_* A \) and \( C_k = A \cap (\mathbb{R}^n - B_{s_k}) \), Corollary 4.2.5 shows that the pairs

\[ \begin{aligned} [\partial_* (A \cap D_k), \quad (\partial_* A \cap D_k) \cup (A \cap \partial D_k)], \tag{\ddagger} \\ [\partial_* C_k, \quad (\partial_* A - B_{s_k}) \cup (A \cap \partial B_{s_k})], \tag{\dagger\dagger\dagger} \end{aligned} \]

consist of \( \mathcal{H}^{n-1} \) equivalent sets. Intersecting the sets of the second pair by \( B_r \) produces a pair \( [\partial_* C_k \cap B_r, \quad (\partial_* A \cap D_k) \cup (A \cap \partial B_{s_k})] \) of \( \mathcal{H}^{n-1} \) equivalent sets. In addition, \( A = \text{int}_* A \) and \( A \subset E \) imply \( A \cap \partial E = \emptyset \). Thus

\[ \begin{aligned} \mu(\partial_* C_k \cap B_r) &= \mu(\partial_* A \cap D_k) + \mu(A \cap \partial B_{s_k}) \\ &= \mu(\partial_* A \cap D_k) + \mathcal{H}^{n-1}(A \cap \partial B_{s_k}). \end{aligned} \]

In view of this equality and \( \dagger \), we prove \( ** \) by establishing

\[ \lim \mathcal{H}^{n-1}(A \cap \partial B_{s_k}) = \mathcal{H}^{n-1}(A \cap \partial B_r). \tag{\diamond} \]

Via mollification, define \( v \in C_1^{1}(\mathbb{R}^n; \mathbb{R}^n) \) so that \( v(y) = (y - x)[y - x]^{-1} \) for every \( y \in \text{cl} \, D_k \), and observe that

\[ v(y) = \begin{cases} \nu_{\text{An} \, D_k}(y) & \text{if } y \in A \cap \partial B_r, \\ -\nu_{\text{An} \, D_k}(y) & \text{if } y \in A \cap \partial B_{s_k}. \end{cases} \]