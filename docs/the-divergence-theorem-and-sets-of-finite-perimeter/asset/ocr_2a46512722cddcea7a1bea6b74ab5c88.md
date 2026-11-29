for each $r > 0$. From this and inequality $(**)$, we obtain
$$\limsup _{r \rightarrow 0} \frac{1}{\mu\left(B_{r}\right)} \int_{B_{r}}|f(y)-f(x)|^{p} d \mu(y) \leq 2^{p}\left|f(x)-t|^{p}+2^{p} \varepsilon \leq 2^{p+1} \varepsilon\right.$$ 
and the corollary follows from the arbitrariness of $\varepsilon$.

Each point $x \in \Omega$ at which equality (6.2.2) holds is called the **Lebesgue point** of $f \in L^{p}(\Omega, \mu)$.

**Remark 6.2.5.** Since
$$\frac{1}{\mu[B(x, r)]} \int_{B(x, r)} f d \mu-f(x) \mid \leq \frac{1}{\mu\left[B(x, r)\right]} \int_{B(x, r)}|f(y)-f(x)| d \mu(y)\text{,}$$ 
it is clear that equality (6.2.1) holds at every Lebesgue point of $f \in L^{1} \text{loc}(\Omega, \mu)$. However, the converse is false: it suffices to define $f(0)=0$ and $f(x)=x /|x|$ for $x \in \mathbb{R}-\{0\}$, and consider the point $x=0$ with respect to $\mathscr{L}^{1}$.

**Proposition 6.2.6.** Let $\sigma$ and $\mu$ be Radon measures in $\Omega$. If $E \subset \operatorname{spt} \mu$ is a Borel set and
$$\lim _{r \rightarrow 0} \frac{\sigma\left[B(x, r)\right]}{\mu[B(x, r)]}=1$$ 
for each $x \in E$, then $\sigma \perp E=\mu \perp E$.

**PROOF.** By Theorem 1.3.1, it suffices to show $\sigma(K)=\mu(K)$ for each compact set $K \subset E$. Select a compact set $\bar{K} \subset E$, choose $\varepsilon>0$, and find an open set $U$ so that $\bar{K} \subset U \Subset \Omega$. Denote by $\mathscr{B}$ the family of all $B(x, r) \subset U$ such that
$$\sigma\left[B(x, r)\right] \leq(1+\varepsilon) \mu\left[B(x, r)\right]$$ 
for each $x \in \bar{K}$. Besicovitch's theorem shows that there are disjoint balls $B_{1}, B_{2}, \ldots$ in $\mathscr{B}$ such that $\sigma\left(K-\bigcup_{i} B_{i}\right)=0$. Consequently,
$$\sigma(K) \leq \sum_{i} \sigma\left(B_{i}\right) \leq(1+\varepsilon) \sum_{i} \mu\left(B_{i}\right) \leq(1+\varepsilon) \mu(U)$$ 
and $\sigma(K) \leq \mu(K)$ by the arbitrariness of $U$ and $\varepsilon$. As our assumptions imply $E \subset \operatorname{spt} \sigma$, the reverse inequality follows by symmetry.

# **6.3. The reduced boundary**

While the results of Sections 6.3–6.7 are correct in any dimension, the proofs we present assume tacitly that the dimension is greater than one. The proofs in dimension $n=1$ are left to the reader: they are either trivial or follow from Proposition 6.1.1.

Throughout this section we fix a set $E \in \mathcal{B V}_{\text{loc}}(\Omega)$ of positive measure. We let $\mu_{E}:=\|D X_{E}\|$, and define a $\mu_{E}$ almost everywhere unique Borel map