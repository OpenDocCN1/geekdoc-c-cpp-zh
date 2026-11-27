where * is the quantum product, where \(\cup\) is the classical cup product, and where \((\cdot, \cdot)\) is the Poincaré pairing on \(H^*(X)\).

# 2.2. A-model topological open strings: Open Gromov-Witten invariants.

Let \(L \subset X\) be a closed oriented Lagrangian submanifold. Then the tangent bundle of \(L\) is trivial – recall that the tangent bundle of any orientable 3-manifold is trivial. In this paper, we further assume that \(L\) is a rational homology 3-sphere: \(H_*(L; \mathbb{Q}) = H_*(S^3; \mathbb{Q})\).

Then the map \(H_2(X, \mathbb{Q}) \to H_2(X, L; \mathbb{Q})\) is an isomorphism, so \(H_2(X, \mathbb{Z}) \to H_2(X, L; \mathbb{Z})\) has finite kernel and cokernel. Since \(H_1(L; \mathbb{Z})\) is torsion and \(H_0(L; \mathbb{Z}) = \mathbb{Z}\), we have \(H^1(L; \mathbb{Z}) = 0\) by the universal coefficient theorem. In particular, the Maslov class \(\mu(L) \in H^2(L; \mathbb{Z})\) (which is defined for any Lagrangian submanifold in a Calabi-Yau manifold) is zero. Given a pair \((g, h)\), where \(g\) is a nonnegative integer and \(h\) is a positive integer, let \(\overline{\mathcal{M}}_{g,h}(X, L, \beta)\) be the stable compactification of the moduli \(\mathcal{M}_{g,h}(X, L, \beta)\), parametrizing holomorphic maps \(u : (\Sigma, \partial \Sigma) \to (X, L)\), where \(\Sigma\) is a bordered Riemann surface with \(g\) handles and \(h\) holes, and \(u_*[\Sigma] = \beta \in H_2(X, L; \mathbb{Z})\), where the domain \(\Sigma\) is oriented by its complex structure. Then \(\overline{\mathcal{M}}_{g,h}(X, L, \beta)\) is a (usually singular) orbifold whose virtual dimension is zero. In some cases it is possible to define a virtual number \(N_{(g,h), \beta}^{X,L}\) of points in \(\overline{\mathcal{M}}_{g,h}(X, L, \beta)\); in general, \(N_{(g,h), \beta}^{X,L}\) is a rational number (instead of an integer) due to the existence of orbifold points. We define generating functions of open Gromov-Witten invariants of the pair \((X, L)\) by

```
\(F_g^{X,L}(t) = \sum_{\beta \neq 0} N_{(g,h), \beta}^{X,L} \exp(\int_\beta t),\)
```

where the sum is over nonzero relative homology classes \(\beta \in H_2(X, L; \mathbb{Z})\). By assumption, for any \(\beta \in H_2(X, L; \mathbb{Z})\) there exists a positive integer \(r\) such that \(r\beta\) lies in the image of \(H_2(X; \mathbb{Z}) \to H_2(X, L; \mathbb{Z})\), so \(F_{g,h}^{X,L}(t)\) is a formal power series in \(Q_1^{1/r_1}, \dots, Q_k^{1/r_k}\) for some positive integers \(r_1, \dots, r_k\), and it tends to zero at the large radius limit:

```
\(\lim_{Q_i \to 0} F_{g=0}^{X,L}(t) = 0.\)
```

EXAMPLE 2.1. Let \(X\) be a quintic Calabi-Yau threefold with real coefficients, and let \(L\) be the real quintic. Then \(L\) is a Lagrangian submanifold of \(X\), which is diffeomorphic to \(\mathbb{RP}^3\), so it is orientable and is a rational homology sphere. The group homomorphism \(H_2(X; \mathbb{Z}) = \mathbb{Z} \longrightarrow H_2(X, L; \mathbb{Z}) = \mathbb{Z}\) is injective with cokernel \(\mathbb{Z}/2\mathbb{Z}\). In this case \(\kappa = 1\), and

```
\(F_g^{X\text{-quantum}} \in \mathbb{Q}[[Q]], \quad F_{g,(h)}^{X,L} \in \mathbb{Q}[Q^{1/2}],\)
```

where \(Q = Q_1\).

# 3. Preliminaries on moduli of complex structures

# 3.1. The complex moduli and the vacuum line bundle.

\(\mathcal{M}_B\) is the moduli space of complex structures on \(Y\), and that \(\mathcal{M}_B\) is the moduli space of complex structures on \(Y\), and that \(\dim_\mathbb{C} \mathcal{M}_B = \kappa\). Let \(q = (q_1, \dots, q_\kappa)\) be the local holomorphic coordinates on \(\mathcal{M}_B\) such that \(q = 0\) corresponds to a maximal unipotent monodromy point in the boundary of a