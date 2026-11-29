
直接计算可得 $\beta=r(n-1)/(n-r)$，因此

于是令 $\kappa=\beta \gamma$，前面的不等式化为

命题得证，因为

### **定理 11.2.4。**

*存在 $\kappa=\kappa(n, p)>0$，使得对每个 $f \in L^{p}(\Omega)$，$1<p \leq n$，方程 $\operatorname{div} v=f$ 具有弱解 $v \in L^{p^{*}}(\Omega ; \mathbb{R}^{n})$，并满足*

**证明。** 若 $p=n$，则 $p^{*}=\infty$。由 Hölder 不等式和 (GNS) 不等式，

对每个 $\varphi \in \mathcal{D}(\Omega)$；这里 $\kappa=\kappa(n, 1)$。于是 $\|L_{f}\|_{1} \leq \kappa\|f\|_{L^{p}(\Omega)}$，从而 $L_{f} \in \mathcal{D}^{\prime}(\Omega)$。根据推论 11.2.2，方程 $\operatorname{div} v=L_{f}$ 具有弱解 $v \in L^{\infty}(\Omega ; \mathbb{R}^{n})$，使得

若 $1<p<n$，则 $\frac{n}{n-1}<p^{*}<\infty$，且存在 $1<r<n$ 使得 $\frac{1}{r}+\frac{1}{p^{*}}=1$。直接计算表明 $\frac{1}{r}+\frac{1}{p}=1$。给定 $\varphi \in \mathcal{D}(\Omega)$，Hölder 不等式和 (GNS) 不等式给出

其中 $\kappa=\kappa(n, r)$。我们推出 $\|L_{f}\|_{r} \leq \kappa\|f\|_{L^{p}(\Omega)}$，从而 $L_{f}$ 属于 $\mathcal{D}_{r}^{\prime}(\Omega)$。推论 11.2.2 蕴含方程 $\operatorname{div} v=L_{f}$ 具有弱解 $v \in L^{p^{*}}(\Omega ; \mathbb{R}^{n})$，使得

与推论 11.2.2 不同，定理 11.2.4 的充分条件绝非必要条件。

### **例 11.2.5。**

*假设 $n=2$，并令 $\Omega_{a} :=(0, a)^{2}$，其中 $0<a<1$。对 $(\xi, \eta) \in \Omega_{a}$，定义 $f(\xi, \eta)=\xi^{-n}$。若 $1 \leq p \leq 1/a$，我们计算*

因此 $f \in L^{p}(\Omega_{a})$ 当且仅当 $1 \leq p < 1/a$。另一方面，

$$v : (\xi,\eta) \mapsto \begin{pmatrix} \frac{\xi^{1-a}}{1-\eta} \\ 0 \end{pmatrix} : \Omega_{a} \to \mathbb{R}^2$$

属于 $C^\infty(\Omega_{a};\mathbb{R}^2)$，且对每个 $x \in \Omega_{a}$ 有 $\operatorname{div} v(x) = f(x)$。特别地，对于不属于 $L^2(\Omega_{1/2})$ 的函数 $f$，$\operatorname{div} v = f$ 在 $L^\infty(\Omega_{1/2}; \mathbb{R}^2)$ 中具有弱解——这是定理 11.2.4 无法得到的事实。

## 11.3. 连续解

在下文中，我们将 $C(\Omega; \mathbb{R}^n)$ 赋予拓扑，使其成为 $L^\infty_{\text{loc}}(\Omega; \mathbb{R}^n)$ 的子空间。根据第 1.5 节，在此拓扑下 $C(\Omega; \mathbb{R}^n)$ 是 Fréchet 空间。$v \in C(\Omega; \mathbb{R}^n)$ 的分布散度记为 $F_v$；参见例 3.1.2，(3)。由 (10.1.2) 可知存在连续线性映射

$$\Gamma : v \mapsto F_v : C(\Omega; \mathbb{R}^n) \to \text{CH}(\Omega) \qquad (11.3.1)$$

我们将证明 $\Gamma$ 是满射。为此，我们首先证明 $\Gamma$ 的*值域*，即空间 $\big[ C(\Omega; \mathbb{R}^n) \big]$，在 $\text{CH}(\Omega)$ 中稠密。然后我们证明*伴随映射* $\Gamma^* : \text{CH}(\Omega)^* \to C(\Omega; \mathbb{R}^n)^*$ 的值域在 $C(\Omega; \mathbb{R}^n)^*$ 上的强拓扑 $\mathcal{S}^*$ 中是闭的，并由*闭值域定理*（下面的定理 11.3.5）推出 $\Gamma$ 的满射性。

### 引理 11.3.1。

线性空间 $\big[ C(\Omega; \mathbb{R}^n) \big]$ 在 $\text{CH}(\Omega)$ 中稠密。

**证明。** 选取 $\alpha \in \text{CH}(\Omega)^*$，使得对每个 $v \in C(\Omega; \mathbb{R}^n)$ 有 $\alpha(F_v) = 0$。利用定理 10.5.5，找到 $g \in B_{V_{2'}}(\Omega)$ 使得 $\mathcal{E}(g) = \alpha$。由等式 (10.5.4)，

$$0 = \langle \alpha, F_v \rangle = \langle \mathcal{E}(g), F_v \rangle = \langle F_v, g \rangle = - \int_{\Omega} v \cdot d(Dg)$$

对每个 $v \in C(\Omega; \mathbb{R}^n)$。由命题 5.3.11 可知 $Dg \equiv 0$。由于对 $\Omega$ 的每个连通分支 $U$ 都有 $|U - \operatorname{spt} g| > 0$，命题 5.5.9 表明 $g \equiv 0$；参见约定 1.3.2。因此 $\alpha = \mathcal{E}(g) = 0$，引理是 Hahn-Banach 定理 [64, 定理 3.5] 的推论。

设 $U \subset \mathbb{R}^n$ 为开集。$U$ 的*可容许子集*是紧集 $K \subset U$，使得 $U - K$ 的每个连通分支 $V$ 满足 $d(V) = \infty$ 或 $\partial V \cap \partial U \neq \emptyset$。注意，紧集 $K$ 是 $\mathbb{R}^n$ 的可容许子集当且仅当 $\mathbb{R}^n - K$ 连通。

### 引理 11.3.2。

设 $U \subset \mathbb{R}^n$ 为开集。每个紧集 $C \subset U$ 都包含在 $U$ 的某个可容许子集 $K$ 中。

**证明。** 记 $\mathcal{V}$ 为 $U-C$ 的所有满足 $\partial V\subset C$ 的有界连通分支 $V$ 的集合，记 $\mathcal{W}$ 为 $U-C$ 的所有其他连通分支的集合。对 $V\in \mathcal{V}$，

$$\operatorname{dist}(V,\partial U)=\operatorname{dist}(\partial V,\partial U)\ge \operatorname{dist}(C,\partial U)$$

且由于 $V$ 有界，也有 $d(V)=d(\partial V)\le d(C)$。因此

$$\operatorname{dist}\left(\bigcup \mathcal{V},\partial U\right)\ge \operatorname{dist}(C,\partial U)\quad\text{and}\quad d\left(\bigcup \mathcal{V}\right)\le 3d(C).$$

因此 $\bigcup \mathcal{V}$ 是 $U$ 的相对闭子集，其闭包包含在 $U$ 中。于是 $\bigcup \mathcal{V}$ 是紧集，$K=C\cup \bigcup \mathcal{V}$ 也是紧集。若 $W\in \mathcal{W}$ 有界，则 $\partial W$ 是 $\partial(U-C)=\partial U\cup \partial C$ 的子集，但不是 $C$ 的子集。因此每个 $W\in \mathcal{W}$ 要么无界，要么 $\partial W\cap \partial U\ne\emptyset$。由于 $\mathcal{W}$ 由 $U-K$ 的所有连通分支组成，我们得出 $K$ 是 $U$ 的可容许子集。$\square$

### *引理 11.3.3。*

设 $g\in BV(\Omega)$。若 $Dg$ 的支集包含在 $\Omega$ 的某个可容许子集中，则 $g$ 的支集也包含在某个可容许子集中。

**证明。** 假设 $\operatorname{spt} Dg$ 包含在 $\Omega$ 的可容许子集 $K$ 中。取 $\Omega-K$ 的一个连通分支 $V$。若 $V\subset S$，则 $d(V)<\infty$，而 $K$ 的定义导致矛盾：

$$\emptyset\ne \partial V\cap \partial\Omega\subset \operatorname{spt} Dg\subset \Omega.$$

因此 $V-\operatorname{spt} Dg$ 是非空开集，从而 $|V-\operatorname{spt} Dg|>0$。我们推出对几乎所有 $x\in V$ 有 $g(x)=0$，因为由命题 5.5.9，$g$ 在 $V$ 中几乎处处为常数。由于 $\Omega-K$ 只有可数多个连通分支，对几乎所有 $x\in \Omega-K$ 有 $g(x)=0$，引理由约定 1.3.2 得出；参见注 10.5.1。$\square$

### *引理 11.3.4。*

设 $\{g_i\}$ 是 $BV_c(\Omega)$ 中的序列，使得

$$\gamma(B):=\sup\left\{\left|\int_\Omega v\cdot d(Dg_i)\right|:v\in B\ \text{and}\ i=1,2,\ldots\right\}<\infty$$

对每个有界集 $B\subset C(\Omega;\mathbb{R}^n)$。则 $\sup_i\|Dg_i\|(\Omega)<\infty$，且存在紧集 $K\subset \Omega$ 包含每个 $g_i$ 的支集。

**证明。** 由于集合 $C=\{v\in C(\Omega;\mathbb{R}^n):\|v\|_{L^\infty(\Omega;\mathbb{R}^n)}\le 1\}$ 在 $C(\Omega;\mathbb{R}^n)$ 中有界，命题 5.2.3 和定理 5.5.1 表明对 $i=1,2,\ldots$，

$$\begin{aligned}
\|Dg_i\|(\Omega)
&=\sup\left\{\int_\Omega g_i\operatorname{div} v:v\in C\cap C_c^\infty(\Omega;\mathbb{R}^n)\right\}\\
&=\sup\left\{-\int_\Omega v\cdot d(Dg_i):v\in C\cap C_c^\infty(\Omega;\mathbb{R}^n)\right\}\\
&\le \sup\left\{\left|\int_\Omega v\cdot d(Dg_i)\right|:v\in C\right\}\le \gamma(C)<\infty.
\end{aligned}$$

接着找开集 $\Omega_i$ 使得 $\Omega_i \Subset \Omega_{i+1}$ 且 $\bigcup_{i=1}^{\infty} \Omega_i = \Omega$。由引理 11.3.2 和 11.3.3，只需证明存在某个 $j \in \mathbb{N}$，使得对每个 $i \in \mathbb{N}$ 都有 $\operatorname{spt} Dg_i \subset \Omega_j$。假设不然，递归构造 $\{g_i\}$ 和 $\{\Omega_i\}$ 的子列，仍记为 $\{g_i\}$ 和 $\{\Omega_i\}$，使得 $(\Omega_{i+1} - \operatorname{cl}\Omega_i) \cap \operatorname{spt} Dg_i \ne \emptyset$。存在 $v_i \in C(\Omega; \mathbb{R}^n)$ 使得 $\|v_i\|_{L^\infty(\Omega_{i+1} \setminus \Omega_i)} \le 1$，$\operatorname{spt} v_i \subset \Omega_{i+1} - \operatorname{cl}\Omega_i$，且 $a_i = |\int_{\Omega_i} v_i \cdot d(Dg_i)| > 0$。令 $b_i := \max\{a_i^{-1}, \ldots, a_1^{-1}\}$，并注意

$$B := \{v \in C(\Omega; \mathbb{R}^n) : \|v\|_{L^\infty(\Omega_{i+1}\setminus\Omega_i)} \le i b_i \text{ for } i = 1,2,\ldots\}$$

是 $C(\Omega; \mathbb{R}^n)$ 的有界子集，且包含所有 $w_i = (i b_i)v_i$；参见第 1.2 节。另一方面，

$$\gamma(B) \ge \left|\int_{\Omega_i} w_i \cdot d(Dg_i)\right| = i b_i \left|\int_{\Omega_i} v_i \cdot d(Dg_i)\right| \ge i$$

对 $i = 1,2,\ldots$，这与我们的假设矛盾。$\square$

设 $X$ 和 $Y^*$ 分别为局部凸空间 $X$ 和 $Y$ 的对偶。若 $\Phi : X \to Y$ 是连续线性映射，则公式

$$\langle \Phi^*(y^*), x \rangle = \langle y^*, \Phi(x) \rangle, \qquad (11.3.2)$$

其中 $x \in X$ 且 $y^* \in Y^*$，定义了一个线性映射 $\Phi^* : Y^* \to X^*$，称为 $\Phi$ 的伴随映射。回顾弱*拓扑 $\mathcal{W}^*$ 和强拓扑 $\mathcal{S}^*$（均在 $X^*$ 中）在第 1.2 节中定义，其中一些性质在第 10.4 节中讨论过。下一个重要结果称为闭值域定理。

### **定理 11.3.5。**

设 $X$ 和 $Y$ 是 Fréchet 空间。若 $\Phi : X \to Y$ 是连续线性映射，则下列条件等价：

- 1. $\Phi(X)$ 在 $Y$ 中是闭的；
- 2. $\Phi^*(Y^*)$ 在 $(X^*, \mathcal{W}^*)$ 中是闭的；
- 3. $\Phi^*(Y^*)$ 在 $(X^*, \mathcal{S}^*)$ 中是闭的；
- 4. $\Phi^*(Y^*)$ 在 $(X^*, \mathcal{S}^*)$ 中是序列闭的。

**证明。** 条件 (1)、(2) 和 (3) 的等价性在 [27, 定理 8.6.13] 中证明。分析该处蕴含 (3) $\Rightarrow$ (2) 的证明，不难表明 (3) 可以放宽为 (4)。细节请读者参见 [24, 命题 6.8]。$\square$

### **引理 11.3.6。**

$\Gamma[C(\Omega; \mathbb{R}^n)]$ 是 $CH(\Omega)$ 的闭子集。

**证明。** 根据定理 11.3.5，我们考虑伴随映射

$$\Gamma^* : CH(\Omega)^* \to C(\Omega; \mathbb{R}^n)^*,$$

