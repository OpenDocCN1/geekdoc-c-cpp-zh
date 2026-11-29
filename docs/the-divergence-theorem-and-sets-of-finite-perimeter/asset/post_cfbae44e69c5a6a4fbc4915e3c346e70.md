
so that B ∩ Ω is measurable, and observe that

V(B ∩ Ω, Ω) = V(B, Ω)   and   P(B ∩ Ω, Ω) = P(B, Ω)

according to (5.1.1) and (4.5.1). Thus if V(B, Ω) < ∞ or P(B, Ω) < ∞, then B ∩ Ω ∈ BV(Ω). In this case, the equality V(B, Ω) = P(B, Ω) follows from Theorem 6.5.2. □

**Proposition 6.5.6.** Let E ∈ BV(Ω) and ε > 0. There is an open set U ⊂ Ω such that the following conditions are satisfied:

- 1. ∂_ε E ∩ U = ∂_ε E ∩ Ω;
- 2. P(U) ≤ β[P(E, Ω) + ε] where β = β(n) > 0;
- 3. the sets U and E ∩ U belong to BV(R^n);
- 4. the measures ||Dχ_E|| and ||Dχ_{E∩U}|| coincide on subsets of ∂_ε E ∩ Ω.

**PROOF.** For each x ∈ ∂_ε E ∩ Ω, select 0 < δ_x ≤ 1 with B(x, δ_x) ⊂ Ω. By Lemma 2.2.1, there is a family C of dyadic cubes such that

- a. C is a star cover of ∂_ε E ∩ Ω;
- b. for each C ∈ C there is x_C ∈ C ∩ ∂_ε E ∩ Ω with d(C) < δ_{x_C};
- c. ∑_{C∈C} d(C)^{n−1} ≤ κ[η^{n−1}(∂_ε E ∩ Ω) + ε] where κ = κ(n) > 0.

Let U := int (∪ C). Conditions (a) and (b) imply, respectively, the inclusions ∂_ε E ∩ Ω ⊂ U and U ⊂ Ω. Thus ∂_ε E ∩ Ω = ∂_ε E ∩ U. Since

∪{int C : C ∈ C} ⊂ U ⊂ ∪{C : C ∈ C},

the sets U and ∪C are equivalent. By Theorem 6.5.5 and Propositions 5.1.7,

P(U) = V(∪C) ≤ ∑_{C∈C} V(C) = ∑_{C∈C} P(C) = 2n ∑_{C∈C} d(C)^{n−1}

and (c) shows that (2) is satisfied with β := 2nκ. Thus U ∈ BV(R^n), since (c) implies |U| < ∞. From the inclusion ∂_ε(E ∩ U) ⊂ (∂_ε E ∩ Ω) ∪ ∂_ε U we obtain E ∩ U ∈ BV(R^n). As ∂_ε E ∩ Ω ⊂ ∂_ε(E ∩ U), condition (4) follows. □

Proposition 6.5.6 allows us to derive many properties of sets in BV(Ω) from those in BV(R^n). Accordingly, in the remainder of this book we concentrate on the family BV(R^n).

## 6.6. Properties of BV sets

The additivity of flux, which is trivial for figures (Observation 2.1.1), holds also for BV sets, albeit nontrivially.

**Theorem 6.6.1.** If $A,B\in \mathbb{BV}_{\mathrm{loc}}(\mathbb{R}^n)$ and $|A\cap B|=0$, then

$\int_{\partial_*(A\cup B)} v\cdot \nu_{A\cup B}\,d\mathcal{H}^{n-1}=\int_{\partial_* A} v\cdot \nu_A\,d\mathcal{H}^{n-1}+\int_{\partial_* B} v\cdot \nu_B\,d\mathcal{H}^{n-1}$

for each $v\in L^1(\partial_* A\cup \partial_* B,\mathcal{H}^{n-1};\mathbb{R}^n)$.

**Proof.** From $|A\cap B|=0$, we obtain $\chi_{A\cup B}=\chi_A+\chi_B$ almost everywhere, and hence $D\chi_{A\cup B}=D\chi_A+D\chi_B$. As Theorem 6.5.2 implies

$D\chi_{A\cup B}=[\mathcal{H}^{n-1}\llcorner \partial_*(A\cup B)]\llcorner \nu_{A\cup B},$ $D\chi_A=(\mathcal{H}^{n-1}\llcorner \partial_* A)\llcorner \nu_A,\quad D\chi_B=(\mathcal{H}^{n-1}\llcorner \partial_* B)\llcorner \nu_B,$

the theorem follows by integrating over $\mathbb{R}^n$ the zero extension $\bar v$ of $v$. $\square$

**Remark 6.6.2.** Let $A,B\in \mathbb{BV}_{\mathrm{loc}}(\mathbb{R}^n)$ and $|A\cap B|=0$. Since

$\Theta(A\cup B,x)=\Theta(A,x)+\Theta(B,x)$

for each $x\in\mathbb{R}^n$, using Corollary 6.4.4, (2), it is easy to show that the sets $\partial_*(A\cup B)$ and $\partial_* A\triangle \partial_* B$ are $\mathcal{H}^{n-1}$ equivalent. By the uniqueness of polar decomposition, the equalities

$\nu_{A\cup B}\llcorner(\partial_* A-\partial_* B)=\nu_A\llcorner(\partial_* A-\partial_* B),$ $\nu_{A\cup B}\llcorner(\partial_* B-\partial_* A)=\nu_B\llcorner(\partial_* B-\partial_* A),$ $\nu_A\llcorner(\partial_* A\cap \partial_* B)=-\nu_B\llcorner(\partial_* A\cap \partial_* B)$

hold $\mathcal{H}^{n-1}$ almost everywhere. From this we see that the geometric reasons for the additivity of flux for BV sets are the same as those for figures.

The next proposition provides a useful and intuitive identity.

**Proposition 6.6.3.** If $A,B\in \mathbb{BV}(\mathbb{R}^n)$ and $B\subset A$, then

$P(A-B)=P(A)+P(B)-2\mathcal{H}^{n-1}(\partial_* A\cap \partial_* B).$

**Proof.** If $E\in \mathbb{BV}_{\mathrm{loc}}(\mathbb{R}^n)$, then Proposition 6.3.7 and Corollary 6.4.4, (2) imply that for $\mathcal{H}^{n-1}$ almost all $x\in\mathbb{R}^n$, the density $\Theta(E,x)$ attains only the values $0, 1/2,$ and $1$. Since

$\Theta(A-B,x)=\Theta(A,x)-\Theta(B,x)$

for each $x\in\mathbb{R}^n$, a direct calculation shows that the sets $\partial_*(A-B)$ and $(\partial_* A-\operatorname{cl}_* B)\cup(\operatorname{int}_* A\cap \partial_* B)$ are $\mathcal{H}^{n-1}$ equivalent. As $\partial_* A\cap \operatorname{int}_* B=\emptyset$ and $\partial_* B\subset \operatorname{cl}_* A$, we obtain

$(\partial_* A-\operatorname{cl}_* B)\cup(\operatorname{int}_* A\cap \partial_* B)=(\partial_* A-\partial_* B)\cup(\partial_* B-\partial_* A)$ and the proposition follows. $\square$

**Proposition 6.6.4.** Let E ∈ **BV**(ℝⁿ). If C ⊂ ℝⁿ is a convex set, then
**P**(E ∩ C) ≤ **P**(E).

PROOF. With no loss of generality, we may assume that C is open. Enumerate C ∩ ℚⁿ as {x₁, x₂, …}, and let p ≥ n+1 be the least integer such that the convex hull of {x₁, …, xₚ} is a polytope (see the paragraph following Lemma 4.6.9). Denote by Cₖ the convex hull of {x₁, …, xₚ₊ₖ}, and observe that {Cₖ} is an increasing sequence of polytopes whose union contains C ∩ ℚⁿ. As C is an open set, each x ∈ C has a neighborhood U(x,r) ⊂ C. Since U(x,r) ∩ ℚⁿ contains a set {xᵢ₀, …, xⱼ} whose convex hull contains x, it is clear that C = ⋃ₖ Cₖ. Thus

**P**(E ∩ C) ≤ liminf **P**(E ∩ Cₖ) ≤ **P**(E)

by Propositions 4.6.10 and 5.1.7 and Theorem 6.5.2. □

A different proof of Proposition 6.6.4 is given in [51, Corollary 19.4]. It is based on calculating perimeters via the (n−1)-dimensional integral-geometric measure; see [46, Section 5.14] or [47, Section 2.4].

**Proposition 6.6.5.** If E ∈ **BV**_loc(ℝⁿ), then
**P**(E) ≤ ∑ᵢ₌₁ⁿ ∫_{Πᵢ} J⁰[∂^{Lᵤ}(Lᵤ ∩ E)] dℒⁿ⁻¹(u),
**P**(E) ≥ ∫_{Πᵢ} J⁰[∂^{Lᵤ}(Lᵤ ∩ E)] dℒⁿ⁻¹(u), i = 1, …, n.

PROOF. Since Theorem 4.6.6 and Proposition 4.6.7 imply
∫_E div v(x) dx ≤ ∑ᵢ₌₁ⁿ ∫_{Πᵢ} J⁰[∂^{Lᵤ}(Lᵤ ∩ E)] dℒⁿ⁻¹(u)
for each v ∈ Lip(ℝⁿ;ℝⁿ) with ‖v‖_{L∞(ℝⁿ;ℝⁿ)} ≤ 1, the first inequality follows directly from Definition 5.1.1 and Theorem 6.5.5. The second inequality is a mere reformulation of inequality (4.6.1). □

**Proposition 6.6.6.** Let E ∈ **BV**_loc(ℝⁿ), and assume **P**(E) < ∞. If {Eₖ} is a sequence in **BV**(ℝⁿ) such that lim **P**(Eₖ) = 0, then
lim **P**(Eₖ ∩ E) = lim **P**(Eₖ − E) = 0.

PROOF. For i = 1, …, n and k = 1, 2, …,
Eₖⁱ := { u ∈ Πᵢ : J⁰[∂^{Lᵤ}(Lᵤ ∩ Eₖ)] > 0 }
= { u ∈ Πᵢ : J⁰[∂^{Lᵤ}(Lᵤ ∩ Eₖ)] ≥ 1 }.
By Theorem 4.6.6, for ℒⁿ⁻¹ almost all u ∈ Πᵢ, the intersection Lᵤ ∩ Eₖ is ℒ¹ equivalent to the union of finitely many open segments. It follows that for $\mathcal{L}^{n-1}$ almost all $u \in \Pi_i - E_k^+$, the set $L_u \cap E_k$ is $\mathcal{L}^1$ negligible, and so is the set $L_u \cap E_k \cap E$. Using this and Proposition 6.6.5,

$$
\begin{aligned}
\int_{\Pi_i} \mathcal{G}^0[\partial_*^{L_u}(L_u\cap E_k\cap E)]\,d\mathcal{L}^{n-1}(u)
&= \int_{E_k^+} \mathcal{G}^0[\partial_*^{L_u}(L_u\cap E_k\cap E)]\,d\mathcal{L}^{n-1}(u)\\
&\le \int_{E_k^+} \mathcal{G}^0[\partial_*^{L_u}(L_u\cap E_k)\cup \partial_*^{L_u}(L_u\cap E)]\,d\mathcal{L}^{n-1}(u) \tag{*}\\
&\le \mathbf{P}(E_k)+\int_{E_k^+}\mathcal{G}^0[\partial_*^{L_u}(L_u\cap E)]\,d\mathcal{L}^{n-1}(u).
\end{aligned}
$$

Applying Proposition 6.6.5 again,

$$
\mathcal{L}^{n-1}(E_k^+) \le \int_{\Pi_i} \mathcal{G}^0[\partial_*^{L_u}(L_u\cap E_k)]\,d\mathcal{L}^{n-1}(u) \le \mathbf{P}(E_k).
$$

According to our assumption, $\lim \mathcal{L}^{n-1}(E_k^+)=0$. As $\mathbf{P}(E)<\infty$,

$$
\lim \int_{E_k^+} \mathcal{G}^0[\partial_*^{L_u}(L_u\cap E)]\,d\mathcal{L}^{n-1}(u)=0.
$$

From this and $(*)$ we obtain

$$
\lim_{n\to\infty}\sum_{i=1}^n \int_{\Pi_i}\mathcal{G}^0[\partial_*^{L_u}(L_u\cap E_k\cap E)]\,d\mathcal{L}^{n-1}(u)=0,
$$

and Proposition 6.6.5 implies $\lim \mathbf{P}(E_k\cap E)=0$. The remaining equality $\lim \mathbf{P}(E_k-E)=0$ follows from the identity $E_k-E=E_k-(E_k\cap E)$ by Observation 4.2.1. $\square$

Considering sets $E=B(0,1)$ and $E_k=\mathbb{R}^n-B(0,1/k)$, we see that Proposition 6.6.6 is false for $E_k\in \mathcal{P}_{\mathrm{loc}}(\mathbb{R}^n)$. The following example shows that the assumption $\mathbf{P}(E)<\infty$ cannot be omitted either.

**Example 6.6.7.** For $j,k\in\mathbb{N}$, let $x_k=(k,0,\ldots,0)$ and

$$
B_{k,j}:=\left\{x\in\mathbb{R}^n:\frac{1}{(2j+1)k}<|x-x_k|^{n-1}<\frac{1}{2jk}\right\}.
$$

Since each sum $\sum_{j=1}^{\infty}\mathbf{P}(B_{k,j})$ diverges, there are integers $p_k\ge 1$ such that $\sum_{j=1}^{p_k}\mathbf{P}(B_{k,j})\ge k$. It follows that $B:=\bigcup_{k=1}^{\infty}\bigcup_{j=1}^{p_k}B_{k,j}$ is a locally BV set with $\mathbf{P}(B)=\infty$. Now $\lim \mathbf{P}[U(x_k,1/k)\cap B]=0$ and

$$
\lim_{k\to\infty}\mathbf{P}[U(x_k,1/k)\cap B]=\lim_{k\to\infty}\sum_{j=1}^{p_k}\mathbf{P}(B_{k,j})=\infty.
$$
