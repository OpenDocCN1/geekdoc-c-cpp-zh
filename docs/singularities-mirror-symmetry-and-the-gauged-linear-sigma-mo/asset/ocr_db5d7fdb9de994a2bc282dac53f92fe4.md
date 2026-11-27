Unfortunately, though, this definition of orbifold de Rham cohomology captures none of the information of the orbifold structure. More precisely, one has the following theorem.

# THEOREM 1.13 (Satake).

For any orbifold $\mathcal{X}$ with underlying topological space $X$, there is an isomorphism
$H^*_{dR}(\mathcal{X}) \cong H^*(X;\mathbb{R})$.

So, for example, the orbifold de Rham cohomology of $B G$ is simply the cohomology of a point; it sees nothing of the group $G$.

The way out of this sad state of affairs was proposed by Chen and Ruan [5]: one should first define orbifold quantum cohomology, and then restrict to its degree-zero part to obtain a definition of orbifold cohomology that truly takes the orbifold structure into account.

Before discussing Chen-Ruan's definition of orbifold cohomology, we digress to recall the basics of quantum cohomology in the non-orbifold setting.

# 1.3. Review of Gromov-Witten theory and quantum cohomology.

Let $X$ be a smooth projective variety, and for simplicity, fix an embedding $i : X \hookrightarrow \mathbb{P}^r$. For any integers $n, \beta \ge 0$, the moduli space of genus-zero stable maps to $X$ is the parameter space $\overline{\mathcal{M}}_{0,n}(X, \beta)$ of tuples $(C; q_1, \dots, q_n; f)$, where

+   - $C$ is an algebraic curve of (arithmetic) genus zero with at worst nodal singularities;
+   - $q_1, \dots, q_n \in C$ are a collection of distinct smooth points of $C$;
+   - $f : C \to X$ is a morphism for which $i_* f_* [C] = \beta$ as an element of $H_2(\mathbb{P}^r; \mathbb{Z}) \cong \mathbb{Z}$;
+   - the data $(C; q_1, \dots, q_n; f)$ is stable in the sense that it has finitely many automorphisms, or equivalently, any irreducible component of $C$ on which $f$ is constant has at least three “special points,” which are either marked points $q_i$ or nodes.

This moduli space is equipped with evaluation maps

```
ev_i : \overline{\mathcal{M}}_{0,n}(X, \beta) \to X
ev_i(C; q_1, \dots, q_n; f) = f(q_i).
```

From here, the idea of Gromov-Witten invariants is to choose $n$ cohomology classes $\alpha_1, \dots, \alpha_n \in H^*(X)$ and study

```
(1.1) \(\int_{\overline{\mathcal{M}}_{0,n}(X, \beta)} \text{ev}_1^*(\alpha_1) \cdots \text{ev}_n^*(\alpha_n).\)
```

In particular, if $\alpha_1, \dots, \alpha_n$ were Poincaré dual to subvarieties $Y_1, \dots, Y_n$ of $X$, then (1.1) would, naïvely, capture the number of points in $\text{ev}_1^{-1}(Y_1) \cap \cdots \cap \text{ev}_n^{-1}(Y_n)$ — in other words, the number of degree-\(\beta\), genus-zero curves passing through these $n$ subvarieties.$^1$

However, $\overline{\mathcal{M}}_{0,n}(X, \beta)$ can be a very singular space, and it can have different components of different dimensions, so it is in general unclear how to make sense of the integral (1.1) in a meaningful way. It is a deep and difficult foundational fact that, despite its singularity, $\overline{\mathcal{M}}_{0,n}(X, \beta)$ admits a pure-dimensional homology class

1This naïve hope is useful motivation for the definition of Gromov-Witten invariants, but the reader should be warned that it is merely motivation; only in very rare special cases are Gromov-Witten invariants actually equal to such enumerations of curves.