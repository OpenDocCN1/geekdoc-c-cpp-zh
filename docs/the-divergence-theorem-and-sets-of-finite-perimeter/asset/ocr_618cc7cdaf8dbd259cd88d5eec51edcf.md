# **Theorem 4.6.3.** Let $A$ be a measurable set, and let $\Pi$ be a hyperplane. For $\mathcal{L}^{n-1}$ almost all $u \in \Pi$ the following conditions hold:

+   1. (i) if $z \in L_u \cap \operatorname{ext}_* A$ and $\delta > 0$, then there are $x \in L_u \cap \operatorname{ext}_* A$ and $y \in L_u \cap \operatorname{int}_* A$ such that $|x-y|<\delta$ and $z \in (xy)$;
+   2. (ii) if $x \in L_u \cap \operatorname{ext}_* A$ and $y \in L_u \cap \operatorname{int}_* A$, then $(xy)\cap \partial_* A \ne \varnothing$.

**PROOF.** With no loss of generality we may assume that $\Pi = \Pi_n$. Let $\pi = \pi_n$, and $x' = x - x_n e_n$ for each $x \in \mathbb{R}^n$. Since $\mathbb{R}^n$ is the disjoint union of $\operatorname{ext}_* A$, $\operatorname{int}_* A$, and $\partial_* A$, the line $L_u$ is the disjoint union of

$X_u := L_u \cap \operatorname{ext}_* A, \quad Y_u := L_u \cap \operatorname{int}_* A, \quad \text{and} \quad Z_u := L_u \cap \partial_* A$

for each $u \in \Pi$. Our proof follows those presented in [33, Theorem 4.5.11] and [29, Section 5.11, Theorem 1]; we denote by $\Pi_0$ the set of all $u \in \Pi$ such that $X_u$, $Y_u$, and $Z_u$ satisfy the assumptions of Lemmas 4.6.1 and 4.6.2, and show that $\mathcal{L}^{n-1}(\Pi-\Pi_0)=0$. We split the argument into four separate claims.

For $u \in \Pi$ and $r > 0$, let $B_{u,r} = \Pi \cap B(u,r)$. Denote by $\Pi_E$ the set of all $u \in \Pi$ for which there exist $\delta_u > 0$ and $z_u \in L_u \cap \partial_* A$ such that

$\{x \in L_u : 0 < |x-z_u| < \delta_u\} \subset \operatorname{ext}_* A.$

Replacing $\operatorname{ext}_* A$ by $\operatorname{int}_* A$, a set $\Pi_I$ is defined similarly. Let

$\Pi_* := \{u \in \Pi : \mathcal{H}^1(L_u \cap \partial_* A) > 0\}$

and $\Pi_1 := \Pi_E \cup \Pi_I \cup \Pi_*$. As $\mathcal{H}^1$ negligible sets contain no segments, the sets $X_u$, $Y_u$, and $Z_u$ satisfy the assumptions of Lemma 4.6.1 for all $u \in \Pi - \Pi_1$.

**Claim 1.** $\mathcal{L}^{n-1}(\Pi_1)=0$.

**Proof.** Fubini's theorem implies $\mathcal{L}^{n-1}(\Pi_*)=0$, since $|\partial_* A|=0$ by Theorem 4.4.5. Seeking a contradiction, we assume $\mathcal{L}^{n-1}(\Pi_E)>0$. For each

$(x,j) \in \mathbb{Q}^n \times \mathbb{N}$, denote by $\Pi_{x,j}$ the set of all $u \in \Pi_E$ such that

$z_u \in U(x,1/j) \quad \text{and} \quad B(x,1/j) \subset U(z_u,\delta_u).$

The set $N_{x,j} = \{z_u : u \in \Pi_{x,j}\}$ is negligible by Fubini's theorem, and

$B(x,1/j) \cap \pi^{-1}(\Pi_{x,j}) - N_{x,j} \subset \operatorname{ext}_* A. \quad (*)$

We fix a pair $(x,j) \in \mathbb{Q} \times \mathbb{N}$ with $\mathcal{L}^{n-1}(\Pi_{x,j})>0$; such a pair exists, because

$\Pi_E = \bigcup\{\Pi_{x,j} : (x,j)\in \mathbb{Q}^n \times \mathbb{N}\}.$

Applying Corollary 4.4.4 to $\Pi = \mathbb{R}^{n-1}$, find a point $w \in \Pi_{x,j}$ with

$\lim_{r\to 0} \frac{\mathcal{L}^{n-1}(B_{w,r}\cap \Pi_{x,j})}{\mathcal{L}^{n-1}(B_{w,r})}=1.$

Let $r > 0$ be so small that the closed cylinder

$C_r := \{y \in \pi^{-1}(B_{w,r}) : |y' - z'_w| \le r\}$