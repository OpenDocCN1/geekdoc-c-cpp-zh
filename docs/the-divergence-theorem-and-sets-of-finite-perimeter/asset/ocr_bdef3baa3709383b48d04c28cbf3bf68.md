180
7. Bounded vector fields

**PROOF.** Substituting $f := w_{i}$ and $v := e_{i}$ into equality (7.5.2), we obtain
$$ D_{i} w_{i}(\Omega)=\int_{\Omega} e_{i} \cdot d(D w_{i})=\int_{\partial \Omega}\left(T w_{i}\right)\left(e_{i} \cdot \nu_{\Omega}\right) d \mathscr{H}^{n-1} $$
for $i=1, \ldots, n$. Summing up these equalities completes the proof. $\square$

**Remark 7.6.2.** Theorem 7.5.3 and its consequences hold for sets that are more general than Lipschitz domains [75, Definition 5.10.1]. The largest family of such sets is defined abstractly in [1, Definition 3.20]; its elements are called the extension domains.

**Remark 7.6.3.** Let $v \in L^{\infty}\left(\mathbb{R}^{n} ; \mathbb{R}^{n}\right)$ be a vector field whose distributional divergence is a signed measure $\mu$; explicitly, let $v$ be such that
$$ \int_{\mathbb{R}^{n}} \varphi \, d \mu=-\int_{\mathbb{R}^{n}} v \cdot D \varphi $$
for each $\varphi \in \mathcal{D}\left(\mathbb{R}^{n}\right)$. It has been shown that for any bounded set $A \in \mathscr{B V}\left(\mathbb{R}^{n}\right)$, normalized by the condition $A=\mathrm{cl}_{*} A$, the vector field $v$ has a “trace” $T v$ which belongs to $L^{\infty}\left(\partial_{*} A, \mathscr{H}^{n-1} ; \mathbb{R}^{n}\right)$ and satisfies
$$ \mu(A)=\int_{\partial_{*} A}\left(T v\right) \cdot \nu_{A} d \mathscr{H}^{n-1} . $$
This result is relatively recent. It is due to G.-Q. Chen, M. Torres, and W.P. Ziemer [15, 16], and independently to M. Silhavy [74], who proved it by a different method.