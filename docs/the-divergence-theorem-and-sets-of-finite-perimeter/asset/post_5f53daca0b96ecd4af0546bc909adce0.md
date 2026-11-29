
By (4), the value $\mathcal{H}^s(E)$ depends on $\mathbb{R}^n$ only to the extent to which $\mathbb{R}^n$ defines the metric in $E$. In particular, if $1 \le m < n$ is an integer, then $\mathcal{H}^s$ restricted to the subsets of $\mathbb{R}^m$ is the $s$-dimensional Hausdorff measure in $\mathbb{R}^m$.

### Proposition 1.4.2.
Given $E \subset \mathbb{R}^n$, there is a $G_\delta$ set $B \subset \mathbb{R}^n$ such that $E \subset B$ and $\mathcal{H}^s(E) = \mathcal{H}^s(B)$. In particular, $\mathcal{H}^s$ is a Borel regular measure.

PROOF. Assume $\mathcal{H}^s(E) < \infty$, since otherwise it suffices to let $B := \mathbb{R}^n$. Fix $k \in \mathbb{N}$. By Remark 1.4.1, (3), there are open sets $U_{k,j} \subset \mathbb{R}^n$ such that $d(U_{k,j}) < 1/k$ for $j = 1,2,\dots$, $U_k = \cup_{j=1}^\infty U_{k,j}$ contains $E$, and

$$ \mathcal{H}^s_{1/k}(U_k) \le \sum_{j=1}^\infty \alpha(s)\left[\frac{d(U_{k,j})}{2}\right]^s < \mathcal{H}^s(E) + 1/k. $$

The first inequality follows directly from the definition of $\mathcal{H}^s_{1/k}$. The intersection $B = \cap_{k=1}^\infty U_k$ is a $G_\delta$ set containing $E$, and

$$ \mathcal{H}^s_{1/k}(B) \le \mathcal{H}^s_{1/k}(U_k) < \mathcal{H}^s(E) + 1/k. $$

Letting $k \to \infty$ yields $\mathcal{H}^s(B) \le \mathcal{H}^s(E)$. $\square$

### Proposition 1.4.3.
Let $E \subset \mathbb{R}^n$, and let $0 \le s < t$. If the measure $\mathcal{H}^s \ll E$ is $\sigma$-finite, then $\mathcal{H}^t(E) = 0$. Moreover, $\mathcal{H}^s \equiv 0$ for each $s > n$.

PROOF. In proving the first claim, we may assume that $\mathcal{H}^s(E) < \infty$. Given $\delta > 0$, there is a sequence $\{C_k\}$ of subsets of $\mathbb{R}^n$ of diameters smaller than $\delta$ such that $E \subset \cup_{k=1}^\infty C_k$ and

$$ \sum_{k=1}^\infty \alpha(s)\left[\frac{d(C_k)}{2}\right]^s < \mathcal{H}^s(E) + 1. $$

Consequently

$$ \mathcal{H}^t_\delta(E) \le \sum_{k=1}^\infty \alpha(t)\left[\frac{d(C_k)}{2}\right]^t \le \left(\frac{\delta}{2}\right)^{t-s} \frac{\alpha(t)}{\alpha(s)} \sum_{k=1}^\infty \alpha(s)\left[\frac{d(C_k)}{2}\right]^s \le \left(\frac{\delta}{2}\right)^{t-s} \frac{\alpha(t)}{\alpha(s)}[\mathcal{H}^s(E) + 1], $$

and it suffices to let $\delta \to 0$.

If $s > n$, it suffices to show that $\mathcal{H}^s(Q) = 0$ for a 0-cube $Q$. For $k \in \mathbb{N}$, each $k$-cube has diameter $\delta_k := 2^{-k}\sqrt{n}$, and $Q$ is the union of $2^{kn}$ such cubes. Thus

$$ \mathcal{H}^s_{\delta_k}(Q) \le \alpha(s)2^{kn}\left(\frac{\delta_k}{2}\right)^s = \alpha(s)\left(\frac{\sqrt{n}}{2}\right)^s 2^{k(n-s)}, $$

and letting $k \to \infty$ yields the desired result. $\square$

Next we relate Hausdorff measures in $\mathbb{R}^n$ to covers consisting of dyadic cubes. Recall that for $k \in \mathbb{Z}$, the family of all $k$-cubes is denoted by $\mathcal{D}_k$.

### Proposition 1.4.4.
Let $s \ge 0$ and $E \subset \mathbb{R}^n$. Given $\varepsilon > 0$ and $p \in \mathbb{Z}$, there is a family $\Omega \subset \bigcup_{k\ge p} \mathcal{D}_k$ such that $E$ meets each $Q \in \Omega$, $E \subset \operatorname{int}(\bigcup \Omega)$, and

$$ \sum_{Q\in\Omega} d(Q)^s \le \beta[\mathcal{H}^s(E)+\varepsilon] $$

where $\beta=\beta(n)>0$.

PROOF. If $s>n$, the proposition holds with $\beta=1$; the proof is analogous to that of the second part of Proposition 1.4.3. Hence assume $s\le n$, and choose $\varepsilon>0$ and $p\in\mathbb{Z}$. There is a cover $\{C_j\}$ of $E$ such that the diameter of each $C_j$ is smaller than $\delta=2^{-p}$, and

$$ \sum_{j=1}^{\infty} \alpha(s)\left(\frac{d(C_j)}{2}\right)^s \le \mathcal{H}^s_\delta(E)+\varepsilon \le \mathcal{H}^s(E)+\varepsilon. $$

Find an integer $p_j \ge p$ with $2^{-p_j-1} \le d(C_j) < 2^{-p_j}$, and note

$$ d(C_j) < \frac{d(Q)}{\sqrt{n}} = 2^{-p_j} \le 2d(C_j) $$

for every $p_j$-cube $Q$. Select a $p_j$-cube $Q$ with $Q\cap C_j \neq \emptyset$, and denote by $Q_{1,j},\ldots,Q_{3^n,j}$ all $p_j$-cubes which meet $Q$, including $Q$ itself. It follows that $C_j \subset \operatorname{int}(\bigcup_{i=1}^{3^n} Q_{i,j})$, and hence $E \subset \operatorname{int}(\bigcup_{j=1}^{\infty}\bigcup_{i=1}^{3^n} Q_{i,j})$. Moreover,

$$ \sum_{j=1}^{\infty}\sum_{i=1}^{3^n} d(Q_{i,j})^s \le 3^n \cdot (2\sqrt{n})^s \sum_{j=1}^{\infty} d(C_j)^s \le 3^n \frac{(4n)^s}{\alpha(s)} [\mathcal{H}^s(E)+\varepsilon]. $$

Since $0\le s\le n$ implies $\alpha(s)\ge \min\{1,\alpha(n)\}$, the desired inequality holds with $\beta := (12n)^s \max\{1,1/\alpha(n)\}$. Finally, replacing $\Omega$ by a smaller family $\{Q\in\Omega : Q\cap E\neq\emptyset\}$ completes the proof. $\square$

Additional properties of Hausdorff measures in $\mathbb{R}^n$ can be found in [30] and [46]. Hausdorff measures defined in general metric spaces are investigated in [59].

## 1.5. Differentiable and Lipschitz maps

Let $\Omega \subset \mathbb{R}^n$ be an open set. A map $\varphi: \Omega \to \mathbb{R}^m$ is differentiable at $x \in \Omega$ if there is a linear map $L: \mathbb{R}^n \to \mathbb{R}^m$ such that

$$ \lim_{y\to x} \frac{|\varphi(y)-\varphi(x)-L(y-x)|}{|y-x|}=0. $$

If such a map $L$ exists, it is unique. We call it the derivative of $\varphi$ at $x$, denoted by $D\varphi(x)$. If a map $\varphi=(f_1,\ldots,f_n)$ from $\Omega$ to $\mathbb{R}^n$ is differentiable at $x\in\Omega$, then the *divergence* of $\phi$ at $x$ is the real number

$$ \operatorname{div}\phi(x):=\sum_{i=1}^n D_i f_i(x) $$

where $D_i:=\partial/\partial\xi_i$ is the usual *partial derivative operator*.

Let $E\subset\mathbb{R}^n$ be any set, and let $\phi:E\to\mathbb{R}^m$. The *Lipschitz constant* of $\phi$ is the extended real number

$$ \operatorname{Lip}\phi:=\sup\left\{\frac{|\phi(x)-\phi(y)|}{|x-y|}:x,y\in E\text{ and }x\ne y\right\}. $$

When $\operatorname{Lip}\phi<\infty$, the map $\phi$ is called *Lipschitz*. If $\Omega\subset\mathbb{R}^n$ is an open set, we call a map $\phi:\Omega\to\mathbb{R}^m$ *locally Lipschitz* whenever the restriction $\phi\mid U$ is Lipschitz for each open set $U\subset\Omega$. The linear space of all Lipschitz maps $\phi:E\to\mathbb{R}^m$ is denoted by $\operatorname{Lip}(E;\mathbb{R}^m)$. The symbols $\operatorname{Lip}_{lip}(E)$, $\operatorname{Lip}_{loc}(\Omega;\mathbb{R}^m)$, $\operatorname{Lip}_{loc}(\Omega;\mathbb{R}^m)$, etc., have the obvious meaning. For a Lipschitz map $\phi:E\to\mathbb{R}^m$ and $s\ge 0$, we obtain

$$ \mathcal{H}^s[\phi(E)]\le(\operatorname{Lip}\phi)^s\mathcal{H}^s(E).\tag{1.5.1} $$

A bijective Lipschitz map whose inverse is also Lipschitz is called a *lipeomorphism*.

### Observation 1.5.1.
Let $\Omega\subset\mathbb{R}^n$ be an open set. If $\phi\in\operatorname{Lip}_{loc}(\Omega;\mathbb{R}^m)$, then $\phi\mid K\in\operatorname{Lip}(K;\mathbb{R}^m)$ for each compact set $K\subset\Omega$. In particular,

$$ \operatorname{Lip}_{loc}(\Omega;\mathbb{R}^m)\cap C_c(\Omega;\mathbb{R}^m)=\operatorname{Lip}_c(\Omega;\mathbb{R}^m). $$

Proof. Suppose there is a compact set $K\subset\Omega$ such that $\phi$ is not Lipschitz in $K$. There are sequences $\{x_k\}$ and $\{y_k\}$ in $K$ such that

$$ |\phi(x_k)-\phi(y_k)|>k|x_k-y_k|>0,\quad k=1,2,\ldots. $$

Passing to subsequences, still denoted by $\{x_k\}$ and $\{y_k\}$, we obtain the limit points $x=\lim_k x_k$ and $y=\lim_k y_k$ in $K$. The continuity of $\phi$ implies

$$ \infty>|\phi(x)-\phi(y)|=\lim|\phi(x_k)-\phi(y_k)|\ge\limsup k|x_k-y_k|, $$

and consequently $x=y$. Since $\phi$ is Lipschitz in a neighborhood of $x$, there is $0<c<\infty$ such that for all sufficiently large $k$,

$$ c|x_k-y_k|\ge|\phi(x_k)-\phi(y_k)|>k|x_k-y_k|>0. $$

A contradiction follows. $\square$

### Proposition 1.5.2.
Let $E\subset\mathbb{R}^n$ and $\phi\in\operatorname{Lip}(E;\mathbb{R}^m)$. There is a map $\psi\in\operatorname{Lip}(\mathbb{R}^n;\mathbb{R}^m)$ such that $\psi(x)=\phi(x)$ for each $x\in E$,

$$ \operatorname{Lip}\psi\le\sqrt{m}\operatorname{Lip}\phi,\quad\text{and}\quad\|\psi\|_{L^\infty(\mathbb{R}^n;\mathbb{R}^m)}\le\|\phi\|_{L^\infty(E;\mathbb{R}^m)}. $$

PROOF. By [29, Section 3.1.1, Theorem 1], there is $\theta \in Lip(\mathbb{R}^{n}; \mathbb{R}^{m})$ such that $\theta(x) = \phi(x)$ for each $x \in E$ and Lip $\theta \le \sqrt{m} \, \mathrm{Lip} \, \phi$. As there is nothing to prove otherwise, assume $c := \|\phi\|_{L^{\infty}(E; \mathbb{R}^{m})}$ belongs to $\mathbb{R}_{+}$. Define $\gamma : \mathbb{R}^{m} \to \mathbb{R}^{m}$ by

![](img/36b4c32b0578ddea9d7da17b31ad6c87_30_0.png)

Since Lip $\gamma = 1$ and $\gamma/L_{\infty}(\mathbb{R}^{m}; \mathbb{R}^{m}) \le c$, the composition $\psi := \gamma \circ \theta$ is the desired extension of $\phi$. $\square$

With a considerable effort, one can improve on Proposition 1.5.2 by showing that Lip $\psi = \text{Lip} \, \phi$. This stronger result is called *Kirchbraun's theorem* [33, Theorem 2.10.43].

The next well-known theorem has several proofs of various levels of sophistication, e.g., [33, Theorem 3.1.6], [1, Theorem 2.14], or [29, Section 6.2, Theorem 2]. For a proof with minimal prerequisites we refer to [29, Section 3.1.2].

### Theorem 1.5.3 (Rademacher).
*Each* $\phi \in \text{Lip}(\mathbb{R}^{n}; \mathbb{R}^{m})$ *is differentiable at almost all* $x \in \mathbb{R}^{n}$.

Let $E \subset \mathbb{R}^{n}$ and $0 \le s \le 1$. The *s-Hölder constant* at $x \in E$ of a map $\phi : E \to \mathbb{R}^{m}$ is the extended real number

![](img/36b4c32b0578ddea9d7da17b31ad6c87_30_1.png)

Clearly, $H_{0}\phi(x) < \infty$ if and only if $\phi$ is bounded in a neighborhood of $x$, and $H_{0}\phi(x) = 0$ if and only if $\phi$ is continuous at $x$. If $H_{s}\phi(x) < \infty$ and $0 \le t < s$, then $H_{t}\phi(x) = 0$. We call

![](img/36b4c32b0578ddea9d7da17b31ad6c87_30_2.png)

the *Lipschitz constant* of $\phi$ at $x$, and say that $\phi$ is *Lipschitz at* $x$ whenever Lip $\phi(x) < \infty$. We say that $\phi$ is *pointwise Lipschitz* in a set $C \subset E$ if it is Lipschitz at each $x \in C$. A pointwise Lipschitz map in $C$ need not be Lipschitz in $C$, even if $C$ is compact [51, Section 1.6].

### Theorem 1.5.4 (Stepanoff).
*Let* $\Omega \subset \mathbb{R}^{n}$ *be an open set, and assume that* $\phi : \Omega \to \mathbb{R}^{m}$ *is pointwise Lipschitz in a set* $E \subset \Omega$. *Then* $\phi$ *is differentiable at almost all* $x \in E$.

For a proof of this generalization of Rademacher’s theorem we refer to [33, Theorem 3.1.9], or to Section 6.2 below where a slightly more general theorem is proved in detail; see Remark 7.2.4.
