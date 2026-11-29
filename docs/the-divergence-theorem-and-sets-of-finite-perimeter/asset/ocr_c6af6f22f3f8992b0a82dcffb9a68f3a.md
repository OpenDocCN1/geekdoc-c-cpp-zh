particular $D_E\phi(x) = D\phi(x)$ for each $x \in \mathrm{int}\,E$. If $A \subseteq E$ and $\phi$ is differentiable at $x \in A \cap \mathrm{int}\,A$ relative to $E$, then the restriction $\phi \mid A$ is differentiable at $x$ relative to $A$ and

$$D_A(\phi \mid A)(x) = D_E\phi(x).$$

**Proposition 7.2.1.** *If the relative derivative exists, it is unique.*

*PROOF.* Let $x \in E \cap \mathrm{int}\,E$, and assume that there exist distinct linear maps $L_1$ and $L_2$ satisfying the following condition: given $\epsilon > 0$, there is $\delta > 0$ such that for each $y \in E \cap U(x, \delta)$ and $k = 1,2$,

$$|\phi(y) - \phi(x) - L_k(y - x)| < \epsilon|y - x|$$

As $L_1 \ne L_2$, the linear map $L := L_1 - L_2$ has a positive norm $N$. Let $\varepsilon := N/4$, and find $\delta > 0$ so that $(\ast)$ holds for each $y \in E \cap U(x, \delta)$. Define open sets

$$S := \{y \in \mathbb{R}^n : |L(y)| > 2\epsilon|y|\} \quad \text{and} \quad T := x + S.$$

If $S = \emptyset$ then $N \le 2\epsilon = N/2$, a contradiction. Being open, the set $S$ has positive measure, and so $0 \in \mathrm{cl}\,S$, so does the intersection $S \cap B(0, 1)$. As $rS = S$ for each $r > 0$, we obtain

$$\lim_{r \to 0} \frac{|S \cap B(0, r)|}{|B(0, r)|} = \frac{|S \cap B(0, 1)|}{|B(0, 1)|} > 0,$$

which means $0 \in \mathrm{cl}_* S$. Consequently $x \in \mathrm{cl}_* T$, and Proposition 4.2.4 yields $x \in \mathrm{cl}_*(T \cap E)$; in particular, $T \cap E \cap U(x, \delta) \ne \emptyset$. However,

$$\begin{aligned} 2\epsilon|y - x| &< |L(y - x)| = |L_1(y - x) - L_2(y - x)| \\ &\le |L_1(y - x) - \phi(y) + \phi(x)| + |\phi(y) - \phi(x) - L_2(y - x)| \\ &< 2\epsilon|y - x| \end{aligned}$$

for each $y \in T \cap E \cap U(x, \delta)$ — a contradiction. \hfill $\square$

Using relatively differentiable maps, we extend Stepanoff's theorem (Theorem 1.3.3) to pointwise Lipschitz maps defined on arbitrary subsets of $\mathbb{R}^n$. The proof is almost identical to that of the original Stepanoff's theorem [33, Theorem 3.1.9]. We begin with a preparatory lemma.

**Lemma 7.2.2.** *Let $E \subset \mathbb{R}^n$, $C \subset E \cap \mathrm{int}\,E$, and let $\phi : E \to \mathbb{R}^m$ satisfy the following conditions:*

+   (i) *there are positive numbers $c$ and $\delta$ such that*

$$|\phi(x) - \phi(y)| \le c|x - y|$$

+   for each $y \in C$ and each $x \in E \cap U(y, \delta)$;

+   (ii) *there is a Lipschitz map $\psi : \mathbb{R}^m \to \mathbb{R}^m$ such that $\psi \mid C = \phi \mid C$.*

*If $\psi$ is differentiable at a point $z \in C \cap \mathrm{int}\,C$, then $\phi$ is relatively differentiable at $z$ and $D_E\phi(z) = D\psi(z)$.*