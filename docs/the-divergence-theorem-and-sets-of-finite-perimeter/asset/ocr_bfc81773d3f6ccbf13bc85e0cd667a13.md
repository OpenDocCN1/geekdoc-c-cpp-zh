# 2.3. Admissible maps

**Definition 2.3.1.** Let $E \subset \mathbb{R}^n$ be any set. A map $\phi : E \to \mathbb{R}^m$ is called *admissible* if there are numbers $0 \le s_k < 1$, and disjoint, possibly empty, sets $E_k \subset E$ such that $\phi$ is pointwise Lipschitz in $E \setminus \bigcup_{k=1}^{\infty} E_k$ and for $k = 1, 2, \ldots,$ the following conditions hold:

+   (i) $E_k$ is $\mathcal{G}^{n-1+s_k}$ $\sigma$-finite, and $\mathcal{H}_{s_k}\phi(x) < \infty$ for each $x \in E_k$;
+   (ii) $\mathcal{H}^{n-1+s_k}(E_k) > 0$ implies $\mathcal{H}_{s_k}\phi(x) = 0$ for each $x \in E_k$.

The family of all admissible maps from the set $E$ to $\mathbb{R}^m$ is denoted by $\mathrm{Adm}(E;\mathbb{R}^m)$, and we write $\mathrm{Adm}(E)$ instead of $\mathrm{Adm}(E;\mathbb{R})$.

Note that in Definition 2.3.1 *no topological restrictions* are placed on the exceptional sets $E_k$.

**Remark 2.3.2.** If $\mathcal{H}^{n-1+s_k}(E_k) = \infty$, then $E_k = \bigcup_{j\in\mathbb{N}} E_{k,j}$ where $E_{k,j}$ are disjoint sets with $\mathcal{H}^{n-1+s_k}(E_{k,j}) < \infty$. Thus replacing each pair $(E_k, s_k)$ with $\mathcal{H}^{n-1+s_k}(E_k) = \infty$ by the collection $\{(E_{k,j}, s_k) : j \in \mathbb{N}\}$, condition (i) of Definition 2.3.1 can be replaced by the condition:

+   (i*) $\mathcal{H}^{n-1+s_k}(E_k) < \infty$, and $\mathcal{H}_{s_k}\phi(x) < \infty$ for each $x \in E_k$.

This observation will simplify future arguments.

**Remark 2.3.3.** Let $E \subset \mathbb{R}^n$ and $\phi \in \mathrm{Adm}(E;\mathbb{R}^m)$. Then $\mathcal{H}_0\phi(x) < \infty$ for all $x \in E$, and $\mathcal{H}_0\phi(x) = 0$ for all $x \in E \setminus T$ where $T \subset E$ is $\mathcal{H}^{n-1}$ negligible. Thus $\phi$ is locally bounded in $E$ and continuous in $E-T$. It follows that if $E$ is $\mathcal{H}^{n-1}$ measurable then so is $\phi$, and if $E$ is compact then $\phi$ is bounded. Since each set $E_k$ is negligible, Stepanoff's theorem implies that $\phi$ is differentiable at almost all $x \in \mathrm{int}\,E$. The restriction $\phi|_B$ belongs to $\mathrm{Adm}(B;\mathbb{R}^m)$ for each $B \subset A$.

**Remark 2.3.4.** A commonly encountered map $\phi : E \to \mathbb{R}^m$ is locally bounded in $E$, continuous outside an $\mathcal{H}^{n-1}$ negligible set $T \subset E$, and pointwise Lipschitz outside an $\mathcal{H}^{n-1}$ $\sigma$-finite set $S \subset E$ [53, Theorem 2.9]. Letting $s_k := 0$ for $k = 1, 2, \ldots,$

$$E_1 := T, \quad E_2 := S - T, \quad \text{and} \quad E_k = \emptyset$$

for $k = 3, 4, \ldots,$ we see that $\phi$ is admissible. Since locally bounded and pointwise Lipschitz are extreme points of the scale represented by Hölder constants, considering admissible maps is natural.

**Proposition 2.3.5.** Let $E \subset \mathbb{R}^n$. With respect to pointwise addition and multiplication, $\mathrm{Adm}(E)$ is a commutative ring, and $\mathrm{Adm}(A;\mathbb{R}^m)$ is a module over $\mathrm{Adm}(E)$.