# # Chapter 10

# ## Charges

A charge is a distribution whose continuity properties resemble those of the distributional divergence of a continuous vector field. We define a locally convex topology $\mathcal{T}$ in the space $\mathcal{D}$ of all test functions so that charges are $\mathcal{T}$ continuous, and that the space $BV_c$ of all BV functions with compact support is the sequential completion of $(\mathcal{D}, \mathcal{T})$. In the sense of Mackey-Arens theorem, the space of all charges is in duality with $BV_c$ — a fact we employ in Chapter 11. Some properties of locally convex spaces are stated without proofs. In such cases, we provide references to standard texts.

# ### 10.1. Continuous vector fields

Throughout this section, $\Omega \subset \mathbb{R}^n$ is a fixed open set and

$\mathcal{D}(\Omega) := \{\varphi \in \mathcal{D}(\mathbb{R}^n) : \operatorname{spt}\varphi \subset \Omega\}.$

Thus when $U$ is an open subset of $\Omega$, we write $\mathcal{D}(U) \subset \mathcal{D}(\Omega)$; see (1.1.2).

The distributional divergence of $v \in L^1_{\mathrm{loc}}(\Omega;\mathbb{R}^n)$ is the distribution

$F_v : \varphi \mapsto -\int_{\Omega} v(x)\cdot D\varphi(x)\,dx : \mathcal{D}(\Omega) \to \mathbb{R}$

introduced in Example 3.2.1, (3). For $v \in C(\Omega;\mathbb{R}^n)$ we state the essential continuity property of $F_v$.

**Observation 10.1.1.** Let $F_v$ be the distributional divergence of a vector field $v \in C(\Omega;\mathbb{R}^n)$. Given an open set $U \subset\subset \Omega$ and $\varepsilon > 0$, there is $\theta > 0$ such that

$F_v(\varphi) \le \theta\|\varphi\|_{L^1(U)} + \varepsilon\|D\varphi\|_{L^1(U;\mathbb{R}^n)}$

for each test function $\varphi \in \mathcal{D}(U)$.

**PROOF.** Choose an open set $U \subset\subset \Omega$ and $\varepsilon > 0$. There is $w \in C^1(\Omega;\mathbb{R}^n)$ such that $\|w - v\|_{L^\infty(U;\mathbb{R}^n)} < \varepsilon$. Now select $\theta > \|\operatorname{div} w\|_{L^\infty(U)}$ and a test function $\varphi \in \mathcal{D}(U)$. The following calculation, which involves integration by parts, completes the argument: