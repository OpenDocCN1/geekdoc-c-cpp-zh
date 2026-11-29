A direct calculation reveals $\beta=r(n-1)/(n-r)$, and hence

Thus letting $\kappa=\beta \gamma$, the previous inequality translates to

The proposition follows, since

# **Theorem 11.2.4.** *There is $\kappa=\kappa(n, p)>0$ such that for each $f \in L^{p}(\Omega)$, $1<p \leq n$, the equation $\mathrm{d} i v v=f$ has a weak solution $v \in L^{p^{*}}(\Omega ; \mathbb{R}^{n})$ with*

**PROOF.** If $p=n$ then $p^{*}=\infty$. By the H\"older and (GNS) inequalities,

for every $\varphi \in \mathcal{D}(\Omega)$; here $\kappa=\kappa(n, 1)$. It follows $\|L_{f}\|_{1} \leq \kappa\|f\|_{L^{p}(\Omega)}$, and consequently $L_{f} \in \mathcal{D}^{\prime}(\Omega)$. According to Corollary 11.2.2, the equation div $v=L_{f}$ has a weak solution $v \in L^{\infty}(\Omega ; \mathbb{R}^{n})$ such that

If $1<p<n$, then $\frac{n}{n-1}<p^{*}<\infty$ and there is $1<r<n$ such that $\frac{1}{r}+\frac{1}{p^{*}}=1$. A direct calculation shows that $\frac{1}{r}+\frac{1}{p}=1$. Given $\varphi \in \mathcal{D}(\Omega)$, the H\"older and (GNS) inequalities yield

where $\kappa=\kappa(n, r)$. We infer $\|L_{f}\|_{r} \leq \kappa\|f\|_{L^{p}(\Omega)}$, and consequently $L_{f}$ belongs to $\mathcal{D}_{r}^{\prime}(\Omega)$. Corollary 11.2.2 implies that the equation div $v=L_{f}$ has a weak solution $v \in L^{p^{*}}(\Omega ; \mathbb{R}^{n})$ such that

Unlike in Corollary 11.2.2, the sufficient condition of Theorem 11.2.4 is by no means necessary.

# **Example 11.2.5.** *Assume $n=2$, and let $\Omega_{a} :=(0, a)^{2}$ where $0<a<1$. For $(\xi, \eta) \in \Omega_{a}$, define $f(\xi, \eta)=\xi^{-n}$. If $1 \leq p \leq 1/a$, we calculate*