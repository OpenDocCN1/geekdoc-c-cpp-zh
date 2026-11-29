With \( D = \bigcup_{j=1}^p C_j \) and \( \beta = \max \left\{\left|s_j\right| + \left|S_j\right| : j = 1, \dots, p\right\} \), we obtain

\[ \left| \int_\Omega \varphi \, d\mu_k - \int_\Omega \varphi \, d\mu \right| \leq \sum_{j=1}^p \left| \int_{C_j} \varphi \, d\mu_k - \int_{C_j} \varphi \, d\mu \right| 
\leq \sum_{j=1}^p \left( \left( \left|S_j - s_j\right| \mu_k(C_j) + \left(\left|s_j\right| + \left|S_j\right|\right)\right) \left| \mu_k(C_j) - \mu(C_j) \right| \right) 
\leq \varepsilon \mu_k(D) + \beta \| \mu_k(D) - \mu(D) \|. \]

As \( \mu(\partial D) = 0 \), letting \( k \to \infty \) yields

\[ \left| \lim \int_\Omega \varphi \, d\mu_k - \int_\Omega \varphi \, d\mu \right| \leq \varepsilon \mu(D). \]

The proposition follows from the arbitrariness of \( \varepsilon \). \quad \square

We show that \( \mathbb{R}^n \)-valued measures possess a compactness property with respect to weak convergence. The argument relies on the *Riesz representation theorem*, stated below without proof. The reader interested in proving the Riesz theorem is referred to [29, Section 1.8].

Recall from (1.1.2) that for an open set \( U \subset \Omega \) there is a legitimate inclusion \( C_c(U; \mathbb{R}^m) \subset C_c(\Omega; \mathbb{R}^m) \).

**Theorem 5.4.4 (Riesz).** *Let \( F : C_c(\Omega; \mathbb{R}^m) \to \mathbb{R} \) be a linear functional such that for each open set \( U \in \Omega \),*

\[ \sup \left\{ |F(v)| : v \in C_c(U; \mathbb{R}^m) \text{ and } \|v\|_{L^\infty(U; \mathbb{R}^m)} \leq 1 \right\} < \infty. \]

*There is a unique \( \mathbb{R}^m \)-valued measure \( v \) in \( \Omega \) satisfying*

\[ F(v) = \int_\Omega v \cdot dv \]

*for all \( v \in C_c(\Omega; \mathbb{R}^m) \). In addition, for every open set \( U \in \Omega \),*

\[ \|v\|(U) = \sup \left\{ |F(v)| : v \in C_c(U; \mathbb{R}^m) \text{ and } \|v\|_{L^\infty(\Omega; \mathbb{R}^m)} \leq 1 \right\}. \]

**Remark 5.4.5.** Let \( \mathcal{S} \) be the inductive limit topology in \( C_c(\Omega; \mathbb{R}^m) \) defined in Example 3.6.4. Denote by \( \mathcal{M}(\Omega; \mathbb{R}^m) \) the linear space of all \( \mathbb{R}^m \)-valued measures in \( \Omega \), and observe that for each \( v \in \mathcal{M}(\Omega; \mathbb{R}^m) \), the linear functional

\[ F_v : v \mapsto \int_\Omega v \cdot dv : (C_c(\Omega; \mathbb{R}^m), \mathcal{S}) \to \mathbb{R} \]

is continuous. With this notation, the Riesz theorem can be reformulated as follows.

**Theorem.** *The map \( v \mapsto F_v \) is a linear isomorphism from \( \mathcal{M}(\Omega; \mathbb{R}^m) \) onto the dual space \( (C_c(\Omega; \mathbb{R}^m), \mathcal{S})^* \), and \( \|F_v\|_U = \|v\|(U) \) for each open set \( U \in \Omega \).*