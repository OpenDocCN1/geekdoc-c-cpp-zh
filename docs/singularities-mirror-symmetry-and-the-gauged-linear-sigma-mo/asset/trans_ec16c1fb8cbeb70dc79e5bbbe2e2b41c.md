

(partial) compactification $\overline{\mathcal{M}}_B$ of $\mathcal{M}_B$. (In particular, \(q=0\) is in $\overline{\mathcal{M}}_B \setminus \mathcal{M}_B$.) Let $\mathcal{L}^v \to \mathcal{M}_B$ be the complex line bundle over $\mathcal{M}_B$ whose fiber over \(q \in \mathcal{M}_B\) is $\mathcal{L}_q^v = H^0(Y_q, \Omega_{Y_q}^1) \cong \mathbb{C}$; then $\mathcal{L}^v$ is a holomorphic line bundle over $\mathcal{M}_B$, and its dual $\mathcal{L}$ is the vacuum line bundle in the physics literature such as [13] and [4]. The extended moduli space $\overline{\mathcal{M}}_B$ is the total space of the frame bundle of $\mathcal{L}^v$; it parametrizes pairs \((Y_q, \Omega)\), where \(Y_q\) corresponds to a point \(q \in \mathcal{M}_B\) and \(\Omega\) is a nonzero holomorphic 3-form on \(Y_q\). So \(p: \overline{\mathcal{M}}_B \to \mathcal{M}_B\) is a principal $\mathbb{C}^*$-bundle, and \(\dim_\mathbb{C} \overline{\mathcal{M}}_B = \kappa + 1\).

## 3.2. Torelli 空间.

Let \(H\) denote the rank 2 lattice \(\mathbb{Z} \oplus \mathbb{Z}\) equipped with the symplectic form \(\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}\). The Torelli space of \(Y\) is the moduli of the marked Calabi-Yau threefold \((Y_q, \gamma)\), where \(Y_q\) corresponds to a point \(q \in \mathcal{M}_B\) and the marking \(\gamma\) is an isomorphism from \(H^{\text{even}+1}\) to \(H^3(X_q, \mathbb{Z})/\text{Tor}\). Forgetting the marking \(\gamma\) defines a covering map \(\pi: \mathcal{T} \to \mathcal{M}_B\), which is a principal \(\text{Sp}(2\kappa+2, \mathbb{Z})\)-bundle. Let \(\widetilde{\mathcal{T}}\) be the fiber product:

![](img/7f7c40051ee673381f85912431adc094_204_0.png)

Then \(\widetilde{\mathcal{T}} \to \mathcal{T}\) is a principal $\mathbb{C}^*$-bundle that is the frame bundle of \(\pi^*\mathcal{L}^v\), and \(\widetilde{\mathcal{T}} \to \widehat{\mathcal{M}}_B\) is a covering map that is a principal \(\text{Sp}(2\kappa+2; \mathbb{Z})\) bundle.

## 3.3. Hodge 束 \(\mathbb{H}_\mathbb{C}\) 和 Gauss-Manin 连接.

Let \(\mathbb{H}_\mathbb{Z}\) be the local system of lattices on \(\mathcal{M}_B\) whose fiber over \(q \in \mathcal{M}_B\) is \(H^3(Y_q, \mathbb{Z}) \cong \mathbb{Z}^{2\kappa+2}\). Then \(\mathbb{H}_\mathbb{R} = \mathbb{H}_\mathbb{Z} \otimes \mathbb{R}\) (resp. \(\mathbb{H}_\mathbb{C} = \mathbb{H}_\mathbb{Z} \otimes \mathbb{C}\)) is a flat real (resp. complex) vector bundle of rank \(2\kappa+2\) whose fiber at \(q \in \mathcal{M}_B\) is \(H^3(Y_q, \mathbb{R})\) (resp. \(H^3(Y_q, \mathbb{C})\)); the flat connection is known as the Gauss-Manin connection.

More explicitly, let

$$
\nabla : \Omega^0(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) = C^\infty(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) \longrightarrow \Omega^1(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) = C^\infty(\mathcal{M}_B, T^*\mathcal{M}_B \otimes \mathbb{H}_\mathbb{C})
$$

be the Gauss-Manin connection. Let \(U\) be an open subset on \(\mathcal{M}_B\) such that \(\mathbb{H}_\mathbb{Z}|_U\) is trivial; we choose a trivialization of \(\mathbb{H}_\mathbb{Z}|_U\), or equivalently, a symplectic basis \(\{\alpha_i, \beta^i : i=0, 1, \dots, \kappa\}\) of \(H^3(Y_q, \mathbb{Z}) \cong H^{\text{even}+1}\) for \(q \in U\):

$$
\int_{Y_q} \alpha_i \cup \alpha_j = \int_{Y_q} \beta^i \cup \beta^j = 0, \quad \int_{Y_q} \alpha_i \cup \beta^j = - \int_{Y_q} \beta^j \cup \alpha_i = \delta_{ij}.
$$

Then \(\{\alpha_i, \beta^i\}\) is a frame of \(\mathbb{H}_\mathbb{C}|_U\) and

$$
\nabla \alpha_i = \nabla \beta^i = 0, \quad i=0, 1, \dots, \kappa.
$$

Any \(C^\infty\) section \(s \in C^\infty(U, \mathbb{H}_\mathbb{C})\) is of the form

$$
(3.1) \quad s = \sum_{i=0}^\kappa (a^i \alpha_i + b_i \beta^i),
$$

where \(a^i, b_i\) are complex-valued \(C^\infty\) functions on \(U\). Then

$$
\nabla s = \sum_{i=0}^\kappa (da^i \alpha_i + db_i \beta^i),
$$

where \(da^i, db_i \in \Omega^1(U, \mathbb{C})\) are \(C^\infty\) 1-forms on \(U\).

We may write

$$
\nabla = \nabla' + \nabla'',
$$

where \(\nabla' : \Omega^0(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) \to \Omega^{1,0}(\mathcal{M}_B, \mathbb{H}_\mathbb{C})\) is a \((1,0)\)-connection on the \(C^\infty\) complex vector bundle \(\mathbb{H}_\mathbb{C}\) and where \(\nabla'' : \Omega^0(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) \to \Omega^{0,1}(\mathcal{M}_B, \mathbb{H}_\mathbb{C})\) is a \((0,1)\)-connection on \(\mathbb{H}_\mathbb{C}\). The \((0,1)\)-connection \(\nabla''\) defines a holomorphic structure on \(\mathbb{H}_\mathbb{C}\): a section \(s \in C^\infty(U, \mathbb{H}_\mathbb{C})\) is holomorphic iff \(\nabla'' s = 0\) iff

$$
s = \sum_{i=0}^\kappa (a^i \alpha_i + b_i \beta^i),
$$

where \(a^i, b_i\) are holomorphic functions on \(U\).

## 3.4. Hodge 过滤和全纯偏振.

We have the Hodge filtration

$$
0 \subset \mathbb{F}^3 \subset \mathbb{F}^2 \subset \mathbb{F}^1 \subset \mathbb{F}^0 = \mathbb{H}_\mathbb{C},
$$

where

$$
\mathbb{F}_q^p = \oplus_{p \ge i} H^{3-i, i}(Y_q; \mathbb{C}).
$$

The complex vector bundles \(\mathbb{F}^1, \mathbb{F}^2, \mathbb{F}^3\) are (non-flat) holomorphic subbundles of \(\mathbb{F}^0 = \mathbb{H}_\mathbb{C}\) of ranks \(2\kappa+1, \kappa+1, 1\), respectively. In particular, \(\mathbb{F}^3 = \mathcal{L}^\vee\) is the dual of the vacuum line bundle. We also have

$$
\mathbb{H}_\mathbb{C} = \mathbb{F}^2 \oplus \overline{\mathbb{F}^2},
$$

where

$$
\mathbb{F}_q^p = H^{3,0}(Y_q; \mathbb{C}) \oplus H^{2,1}(Y_q; \mathbb{C}), \quad \overline{\mathbb{F}_q^2} = H^{1,2}(Y_q; \mathbb{C}) \oplus H^{0,3}(Y_q; \mathbb{C}).
$$

For each \(q \in U\),

$$
H^3(Y_q; \mathbb{C}) = \mathbb{F}_q^2 \oplus \overline{\mathbb{F}_q^2}
$$

is the holomorphic polarization of the complex symplectic space \(H^3(Y_q; \mathbb{C})\).

## 3.5. 实偏振.

We choose a symplectic basis \(\{A^i, B_i : i = 0, 1, \dots, \kappa\}\) of \((H_3(Y; \mathbb{Z}), \cap)\), where \(\cap\) is the intersection form, and let \(\{\alpha_i, \beta^i : i = 0, 1, \dots, \kappa\}\) be the dual symplectic basis of \((H^3(Y; \mathbb{Z}), Q)\), where

$$
Q(\alpha, \beta) = \int_Y \alpha \cup \beta \in \mathbb{Z} \quad \text{for } \alpha, \beta \in H^3(Y; \mathbb{Z}).
$$

We have

$$
\delta_j^i = A^i \cap B_j = -B_j \cap A^i = \int_Y \alpha_i \cup \beta^j = -\int_Y \beta^j \cup \alpha_i = \int_{A^i} \alpha_j = \int_{B_i} \beta^i.
$$

$$
0 = A^i \cap A^j = B_i \cap B_j = \int_Y \alpha_i \cup \alpha_j = \int_Y \beta^i \cup \beta^j = \int_{A^i} \beta^j = \int_{B_i} \alpha^j.
$$

For any \(\phi \in H^3(Y; \mathbb{R})\) we have

$$
\phi = \sum_{i=0}^\kappa x^i \alpha_i + \sum_{i=0}^\kappa p_i \beta^i,
$$

where

$$
x^i = \int_{A^i} \phi, \quad p_i = \int_{B_i} \phi.
$$

Then \(\{x^i, p_i : i = 0, 1, \dots, \kappa\}\) are Darboux coordinates of the real linear symplectic space \((H^3(Y; \mathbb{R}), Q)\). The linear symplectic form

$$
\sum_{i=0}^\kappa dx^i \wedge dp_i
$$

on \(H^3(Y; \mathbb{R})\) is independent of the choice of a symplectic basis. The integral symplectic basis \(\{\alpha_i, \beta^i : i = 0, 1, \dots, \kappa\}\) extends to a flat frame of \(\mathbb{H}_\mathbb{R}\) on an open neighborhood \(U\) of \(q_0\) in \(\mathcal{M}_B\), and \(\{x^i, p_i : i = 0, 1, \dots, \kappa\}\) are flat fiber coordinates of \(\mathbb{H}_{|\mathcal{U}} \simeq U \times \mathbb{R}^{2\kappa+2}\).

The Gauss-Manin connection is compatible with the symplectic structure \(Q\) on \(\mathbb{H}_\mathbb{C}\): given two \(C^\infty\) sections \(s_1, s_2\) of \(\mathbb{H}_\mathbb{C}\), and a \(C^\infty\) vector field \(\xi\) on \(\mathcal{M}_B\), we have

$$
L_\xi(Q(s_1, s_2)) = Q(\nabla_\xi s_1, s_2) + Q(s_1, \nabla_\xi s_2),
$$

where

$$
L_\xi : C^\infty(\mathcal{M}_B; \mathbb{C}) \to C^\infty(\mathcal{M}_B; \mathbb{C})
$$

$$
\nabla_\xi : C^\infty(\mathcal{M}_B, \mathbb{H}_\mathbb{C}) \to C^\infty(\mathcal{M}_B, \mathbb{H}_\mathbb{C})
$$

is the Lie derivative on \(C^\infty\) functions, and where

is the covariant derivative defined by the Gauss-Manin connection.

## 3.6. 特殊同调坐标和周期映射.

Let \(s : \overline{\mathcal{M}}_B \to p^*\mathcal{L}^\vee\) be the tautological section. Write

$$
s(\xi) = \sum_{i=0}^\kappa (x^i(\xi)\alpha_i + p_i(\xi)\beta^i).
$$

Then \(x^0(\xi), \dots, x^\kappa(\xi)\) are the local holomorphic coordinates on the extended complex moduli \(\overline{\mathcal{M}}_B\) and the local homogeneous coordinates on the complex moduli \(\mathcal{M}_B\); they are called "special homological coordinates" in [13].

Let \(V = (H^{even+1}) \otimes_\mathbb{Z} \mathbb{C}\), which is a complex symplectic vector space of dimension \(2(\kappa+1)\). The isomorphism \(\gamma : H^{even+1} \to H^3(X_q; \mathbb{Z})/\text{Tor}\) extends to an isomorphism \(\gamma : V \to H^3(X_q; \mathbb{C})\) of complex symplectic vector spaces. There is a period map

$$
P_\mathcal{T} : \mathcal{T} \to \mathcal{P}(V) \cong \mathbb{P}^{2\kappa+1}, \quad (X_q, \gamma) \mapsto \gamma^{-1}(H^{3,0}(X_q)).
$$

More explicitly,

$$
P_\mathcal{T}(q) = [x^0(\xi), x^1(\xi), \dots, x^\kappa(\xi), p_0(\xi), p_1(\xi), \dots, p_\kappa(\xi)],
$$

where \(\xi \in \widetilde{\mathcal{T}}\) is any point in the fiber of \(\widetilde{\mathcal{T}} \to \mathcal{T}\) over \(q \in \mathcal{T}\).

Let \(\mathcal{O}_{\mathbb{P}(V)}(-1)\) be the tautological line bundle over \(\mathbb{P}(V)\). Then

$$
P_\mathcal{T}^*\mathcal{O}_{\mathbb{P}(V)}(-1) = \pi^*\mathcal{L}^\vee.
$$

Recall the Euler sequence:

$$
0 \to \mathcal{O}_{\mathbb{P}(V)} \to V \otimes \mathcal{O}_{\mathbb{P}(V)}(1) \to T_{\mathbb{P}(V)} \to 0.
$$

Pulling back the above sequence under \(P_\mathcal{T}\), we obtain

$$
0 \to \mathcal{O}_\mathcal{T} \to V \otimes \pi^*\mathcal{L} \to P_\mathcal{T}^*T_{\mathbb{P}(V)} \to 0.
$$

Here, \(\pi : \mathcal{T} \to \mathcal{M}_B\) is the projection from the Torelli space to the complex moduli as before, and

$$
V \otimes \pi^*\mathcal{L} = \pi^*(\mathbb{H}_\mathbb{C} \otimes \mathcal{L}).
$$

