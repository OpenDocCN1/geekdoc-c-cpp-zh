# # 5 Orthogonality, Transposition, and Dual Cones

# ## 5.1 Orthogonality and Transposition

Recall the definition of the orthogonal set to a subset $U$ of $\mathbb{R}^n$ (see (8.4) in Chapter 2):

$$U^\perp \stackrel{\text{def}}{=} \{ y \in \mathbb{R}^n \text{ such that } y \cdot x = 0, \forall x \in U \}.$$

We have a first set of properties.

# **Theorem 5.1.** Let $U \subset \mathbb{R}^n$.

+   (i) $U^\perp$ is a linear subspace of $\mathbb{R}^n$ and $U \subset (U^\perp)^\perp$.

+   (ii) For any pair $U_1 \subset U_2$, we have $U_2^\perp \subset U_1^\perp$.

+   (iii) $U^\perp = (\text{span } U)^\perp$.

+   (iv) If $U = S$, a nonempty linear subspace of $\mathbb{R}^n$, then
+   $$(S^\perp)^\perp = S.$$

+   (v) For any $U \subset \mathbb{R}^n$, $(U^\perp)^\perp = \text{span } U$.

**Proof.** (i) Indeed, for all $x \in U$ and for all $y_1$ and $y_2$ in $U^\perp$ and $\alpha, \beta$ in $\mathbb{R}$,

$$(\alpha y_1 + \beta y_2) \cdot x = \alpha y_1 \cdot x + \beta y_2 \cdot x = 0$$

and $\alpha y_1 + \beta y_2 \in U^\perp$. Let $x \in U$. By definition of $U^\perp$, for all $y \in U^\perp$, $y \cdot x = 0$. But, by definition of $(U^\perp)^\perp$, $x \in (U^\perp)^\perp$ and $U \subset (U^\perp)^\perp$.

(ii) For all $h \in U_2^\perp$, we have $h \cdot x = 0$ for all $x \in U_2$. Since $U_1 \subset U_2$, we get $h \in U_1^\perp$.

(iii) Since $U \subset \text{span } U$, we have from (ii) $(\text{span } U)^\perp \subset U^\perp$. Conversely, consider a linear combination $\alpha x + \beta y$ of two elements $x, y$ of $U$. We have

$$\forall h \in U^\perp, \quad h \cdot (\alpha x + \beta y) = \alpha h \cdot x + \beta h \cdot y = \alpha 0 + \beta 0 = 0$$

and $h \in (\text{span } U)^\perp$.

(iv) From part (i) we know that $S \subset (S^\perp)^\perp$. In general, the converse is not true, but it is true for a linear subspace. Given an arbitrary $z \in (S^\perp)^\perp$, consider the following minimization problem:

$$\inf_{x \in S} f(x), \quad f(x) \stackrel{\text{def}}{=} \frac{1}{2} \| x - z \|^2.$$

This problem has a solution $x_0 \in S$. Indeed, $f$ has the growth property at infinity (Theorem 5.5, Chapter 2). So it has a compact lower section in $S$ (Theorem 5.4, Chapter 2). Finally, $f$ is also continuous in $\mathbb{R}^n$ and $S$ is closed in $\mathbb{R}^n$. Then, by Theorem 3.1, we have the existence of a minimizer $x_0 \in S$. We now prove that $x_0 = z$. Since $f$ is convex (its Hessian matrix is the identity matrix) and of class $C^{(1)}$ on $\mathbb{R}^n$. By Corollary 1 (i) to Theorem 3.2, the minimizer $x_0$ is completely characterized by (3.7):

$$0 = \nabla f(x_0) \cdot h = (x_0 - z) \cdot h, \quad \forall h \in S. \quad (5.1)$$