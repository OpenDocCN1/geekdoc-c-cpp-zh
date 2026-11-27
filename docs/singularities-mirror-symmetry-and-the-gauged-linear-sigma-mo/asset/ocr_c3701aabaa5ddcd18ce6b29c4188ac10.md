We may write

\(\nabla = \nabla' + \nabla'',\)

where \(\nabla' : \Omega^0(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) \to \Omega^{1,0}(\mathcal{M}_B, \mathbb{H}_\mathbb{C})\) is a \((1,0)\)-connection on the \(C^\infty\) complex vector bundle \(\mathbb{H}_\mathbb{C}\) and where \(\nabla'' : \Omega^0(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) \to \Omega^{0,1}(\mathcal{M}_B, \mathbb{H}_\mathbb{C})\) is a \((0,1)\)-connection on \(\mathbb{H}_\mathbb{C}\). The \((0,1)\)-connection \(\nabla''\) defines a holomorphic structure on \(\mathbb{H}_\mathbb{C}\): a section \(s \in C^\infty(U, \mathbb{H}_\mathbb{C})\) is holomorphic iff \(\nabla'' s = 0\) iff

\(s = \sum_{i=0}^k (a^i \alpha_i + b_i \beta^i),\)

where \(a^i, b_i\) are holomorphic functions on \(U\).

# 3.4. Hodge filtration and the holomorphic polarization.

We have the Hodge filtration

\(0 \subset \mathbb{F}^3 \subset \mathbb{F}^2 \subset \mathbb{F}^1 \subset \mathbb{F}^0 = \mathbb{H}_\mathbb{C},\)

where

\(\mathbb{F}_q^p = \oplus_{p \ge i} H^{3-i, i}(Y_q; \mathbb{C}).\)

The complex vector bundles \(\mathbb{F}^1, \mathbb{F}^2, \mathbb{F}^3\) are (non-flat) holomorphic subbundles of \(\mathbb{F}^0 = \mathbb{H}_\mathbb{C}\) of ranks \(2k+1, k+1, 1\), respectively. In particular, \(\mathbb{F}^3 = \mathcal{L}^\vee\) is the dual of the vacuum line bundle. We also have

\(\mathbb{H}_\mathbb{C} = \mathbb{F}^2 \oplus \overline{\mathbb{F}^2},\)

where

\(\mathbb{F}_q^p = H^{3,0}(Y_q; \mathbb{C}) \oplus H^{2,1}(Y_q; \mathbb{C}), \quad \overline{\mathbb{F}_q^2} = H^{1,2}(Y_q; \mathbb{C}) \oplus H^{0,3}(Y_q; \mathbb{C}).\)

For each \(q \in U\),

\(H^3(Y_q; \mathbb{C}) = \mathbb{F}_q^2 \oplus \overline{\mathbb{F}_q^2}\)

is the holomorphic polarization of the complex symplectic space \(H^3(Y_q; \mathbb{C})\).

# 3.5. Real polarization.

We choose a symplectic basis \(\{A^i, B_i : i = 0, 1, \dots, \kappa\}\) of \((H_3(Y; \mathbb{Z}), \cap)\), where \(\cap\) is the intersection form, and let \(\{\alpha_i, \beta^i : i = 0, 1, \dots, \kappa\}\) be the dual symplectic basis of \((H^3(Y; \mathbb{Z}), Q)\), where

\(Q(\alpha, \beta) = \int_Y \alpha \cup \beta \in \mathbb{Z} \quad \text{for } \alpha, \beta \in H^3(Y; \mathbb{Z}).\)

We have

\(\delta_j^i = A^i \cap B_j = -B_j \cap A^i = \int_Y \alpha_i \cup \beta^j = -\int_Y \beta^j \cup \alpha_i = \int_{A^i} \alpha_j = \int_{B_i} \beta^i.\)

\(0 = A^i \cap A^j = B_i \cup B_j = \int_Y \alpha_i \cup \alpha_j = \int_Y \beta^i \cup \beta^j = \int_{A^i} \beta^j = \int_{B_i} \alpha^j.\)

For any \(\phi \in H^3(Y; \mathbb{R})\) we have

\(\phi = \sum_{i=0}^\kappa x^i \alpha_i + \sum_{i=0}^\kappa p_i \beta^i,\)

where

\(x^i = \int_{A^i} \phi, \quad p_i = \int_{B_i} \phi.\)