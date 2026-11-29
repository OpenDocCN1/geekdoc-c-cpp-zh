

对 \(k = 1,2,\ldots\)。该不等式与

$$
\begin{aligned}
\lim \frac{|\tilde{\phi}(B_{s_k} - C)|}{|B_{cs_k}|} &\le \left(\frac{b}{c}\right)^n \lim \frac{|B_{s_k} - C|}{|B_{s_k}|} \\
&= \left(\frac{b}{c}\right)^n \lim \left[1 - \frac{|C \cap B_{s_k}|}{|B_{s_k}|}\right] = 0
\end{aligned}
$$

蕴含 \(\lim (|D \cap B_{cs_k}|/|B_{cs_k}|) = 1\)。由于序列 \(\{r_k\}\) 是任意的，故等式 \(\Theta(D,0) = 1\) 成立。\(\square\)

## 推论 4.7.4.

设 \(A \subset \mathbb{R}^n\)，并设 \(\phi : A \to \mathbb{R}^n\) 是一个利普希茨同胚。若 \(A\) 属于 \(\mathcal{P}(\mathbb{R}^n)\)，则 \(\phi(A)\) 也属于 \(\mathcal{P}(\mathbb{R}^n)\)，且

\[
\mathbf{P}[\phi(A)] \le (\operatorname{Lip}\phi)^{n-1}\mathbf{P}(A).
\]

若 \(A\) 属于 \(\mathcal{P}_{loc}(\mathbb{R}^n)\)，则 \(\phi(A)\) 也属于 \(\mathcal{P}_{loc}(\mathbb{R}^n)\)。

证明。对于 \(A \in \mathcal{P}(\mathbb{R}^n)\) 的结论可由定理 4.7.3 与不等式 (1.5.1) 得到。若 \(A \in \mathcal{P}_{loc}(\mathbb{R}^n)\)，取 \(x \in \operatorname{cl} A\) 并令 \(y = \phi(x)\)。对 \(r > 0\) 和 \(a = 1/\operatorname{Lip}(\phi^{-1})\)，定理 4.7.3 蕴含

\[
\partial_s \phi(A) \cap U(y,r) = \phi(\partial_s A) \cap U(y,r) \subset \phi[\partial_s A \cap U(x,r/a)].
\]

由不等式 (1.5.1)，

\[
\mathcal{H}^{n-1}[\partial_s \phi(A) \cap U(y,r)] \le (\operatorname{Lip}\phi)^{n-1}\mathcal{H}^{n-1}[\partial_s A \cap U(x,r/a)] < \infty.
\]

由于 \(r\) 任意，\(\phi(A)\) 属于 \(\mathcal{P}_{loc}(\mathbb{R}^n)\)。\(\square\)

# 第5章

# BV函数

本章我们介绍可测集周长的解析方法。我们定义 BV 函数和 BV 集，并建立其主要性质。重点在于 BV 函数 $\textbf{---}$ 与 BV 集的联系由余面积定理给出。Sobolev 不等式和 Poincaré 不等式直接在 BV 函数的框架内证明；并不预先假定它们对 \(C^\infty\) 函数成立。本章中 \(\Omega\) 表示 \(\mathbb{R}^n\) 的一个开子集。

## 5.1. 变差

**定义 5.1.1.** *设* $E \subset \mathbb{R}^n$ *使得* $E \cap \Omega$ *可测。$E$ *在* $\Omega$ *中的变差是广义实数*

$\sup \left\{ \int_\Omega \chi_E \, \mathrm{div} \, v(x) \, dx : v \in Lip_c(\Omega; \mathbb{R}^n)$ and $\|v\|_{L^\infty(\Omega; \mathbb{R}^n)} \leq 1 \right\}$,

*记为* $\mathbf{V}(E,\Omega)$。*若* $E$ *可测，则* $E$ *在* $\mathbb{R}^n$ *中的变差* $\mathbf{V}(E,\mathbb{R}^n)$ *称为* $E$ *的变差，记为* $\mathbf{V}(E)$。

* 可测集* $E \subset \Omega$ *称为*
    - (i) *在* $\Omega$ *中具有* *有界变差* *的集，或* $\Omega$ *中的* BV 集，*若*
    - $|E| + \mathbf{V}(E,\Omega) < \infty$,
    - (ii) *在* $\Omega$ *中具有* *局部有界变差* *的集，或* $\Omega$ *中的* 局部 BV 集，*若*
    - $\mathbf{V}(E,U) < \infty$ *对每个开集* $U \Subset \Omega$。
    - $\Omega$ 中所有 BV 集，或所有局部 BV 集的族，分别记为 $\boldsymbol{\mathbf{BV}}(\Omega)$，或 $\boldsymbol{\mathbf{BV}}_{\mathrm{loc}}(\Omega)$。显然 $\boldsymbol{\mathbf{BV}}(\Omega) \subset \boldsymbol{\mathbf{BV}}_{\mathrm{loc}}(\Omega)$。

**命题 5.1.2.** *若* $E \subset \Omega$ *是可测集，则*

$\mathbf{V}(E,\Omega) = \mathbf{V}(\Omega - E,\Omega)$.

**证明。** *选取* $v \in Lip_c(\Omega; \mathbb{R}^n)$，*并找到一个二进图形* $A \subset \Omega$ *包含 spt* $v$。*根据注 2.3.8，(1)，等式*

$\int_E \mathrm{div} \, v(x) \, dx + \int_{\Omega - E} \mathrm{div} \, v(x) \, dx = \int_\Omega \mathrm{div} \, v(x) \, dx = 0$

*可由定理 2.3.7 得到。若* $\|v\|_{L^\infty(\Omega;\mathbb{R}^n)} \le 1$，*则*

$$ \int_{\Omega\setminus E} \operatorname{div} [-v(x)]\,dx = \int_E \operatorname{div} v(x)\,dx \le \mathbf{V}(E,\Omega). $$

由 $v$ 的任意性，我们得到 $\mathbf{V}(\Omega-E,\Omega)\le \mathbf{V}(E,\Omega)$。反向不等式由对称性得到。□

若 $E\subset\mathbb{R}^n$ 使得 $E\cap\Omega$ 可测，则

$$ \mathbf{V}(E,\Omega)=\mathbf{V}(E\cap\Omega,\Omega)\le \mathbf{V}(E\cap\Omega). \tag{5.1.1} $$

鉴于等式 $\mathbf{V}(E,\Omega)=\mathbf{V}(E\cap\Omega,\Omega)$，只需在 $E$ 是 $\Omega$ 的可测子集时考虑 $\mathbf{V}(E,\Omega)$。

**命题 5.1.3.** $\mathcal{P}(\mathbb{R}^n)\subset \mathcal{BV}(\mathbb{R}^n)$ 且 $\mathcal{P}_{loc}(\mathbb{R}^n)\subset \mathcal{BV}_{loc}(\mathbb{R}^n)$。

**证明。** 注 4.6.8 蕴含第一个包含关系。设 $E\in\mathcal{P}_{loc}(\mathbb{R}^n)$，并选取开集 $U\Subset\mathbb{R}^n$。若 $V$ 是包含 $U$ 的图形的内部，则由命题 4.5.4，$E\cap V$ 属于 $\mathcal{P}(\mathbb{R}^n)$。因此

$$ \mathbf{V}(E,U)\le \mathbf{V}(E,V)\le \mathbf{V}(E\cap V)<\infty, $$

且 $E\in\mathcal{BV}_{loc}(\mathbb{R}^n)$。□

尽管变差 $\mathbf{V}(E,\Omega)$ 在此时没有明显的几何意义，但我们的目标是证明 $\mathbf{V}(E,\Omega)=\mathbf{P}(E,\Omega)$。由于在完全一般性下证明该等式需要大量努力，因此先考虑 $\Omega=\mathbb{R}^n$ 且 $E$ 是二进图形的情形是有益的。

**例 5.1.4.** 设 $A$ 是一个二进图形。若 $v\in Lip_c(\mathbb{R}^n;\mathbb{R}^n)$，则由定理 2.3.7，

$$ \int_A \operatorname{div} v(x)\,dx = \int_{\partial A} v\cdot \nu_A\,d\mathcal{H}^{n-1}\le \|v\|_{L^\infty(\mathbb{R}^n;\mathbb{R}^n)}\mathcal{H}^{n-1}(\partial A) $$

我们推出 $\mathbf{V}(A)\le \mathbf{P}(A)$。为得到反向不等式，取 $\varepsilon>0$，并在 $A$ 的每个 $(n-1)$ 维面 $A_i$ 中选取一个 $(n-1)$ 维胞腔 $C_i$，使得

- (i) $C_i$ 不与 $A$ 的任何 $(n-2)$ 维面相交，
- (ii) $\mathcal{H}^{n-1}(\partial A-\bigcup_i C_i)\le\varepsilon$。

法向量 $\nu_A$ 限制在 $C=\bigcup_i C_i$ 上是一个利普希茨向量场，它可以延拓为 $w\in Lip(\mathbb{R}^n;\mathbb{R}^n)$，使得 $\|w\|_{L^\infty(\mathbb{R}^n;\mathbb{R}^n)}\le 1$；参见定理 1.5.4。选取包含 $A$ 的开球 $U$，并构造函数 $\varphi\in Lip_c(\mathbb{R}^n)$，使得 $0\le\varphi\le1$ 且对每个 $x\in U$ 有 $\varphi(x)=1$。于是 $v:=\varphi w$ 属于 $Lip_c(\mathbb{R}^n;\mathbb{R}^n)$，$\|v\|_{L^\infty(\mathbb{R}^n;\mathbb{R}^n)}\le1$，且对每个 $x\in C$ 有 $v(x)=\nu_A(x)$。再次应用定理 2.3.7，我们得到

$$
\begin{aligned}
\mathbf{V}(A) &\ge \int_A \operatorname{div} v(x)\,dx = \int_{\partial A} v\cdot \nu_A\,d\mathcal H^{n-1}\\
&= \int_C |\nu_A|^2\,d\mathcal H^{n-1} + \int_{\partial A\setminus C} v\cdot \nu_A\,d\mathcal H^{n-1}\\
&\ge \mathcal H^{n-1}(C) - \mathcal H^{n-1}(\partial A\setminus C)\\
&\ge \mathcal H^{n-1}(\partial A) - 2\varepsilon = \mathbf P(A) - 2\varepsilon.
\end{aligned}
$$

不等式 \(\mathbf V(A)\ge \mathbf P(A)\) 由 \(\varepsilon\) 的任意性得到。

**例 5.1.5.** 假设 \(n=1\)。设 \(E\subset \mathbb R\) 是可测集，使得 \(|E|>0\) 且 \(|\mathbb R\setminus E|>0\)。由定理 4.4.2，存在 \(x\in \operatorname{int}_* E\) 和 \(y\in \operatorname{ext}_* E\)。不妨设 \(x<y\)。给定 \(0<\eta<1\)，取 \(0<\varepsilon<(y-x)/2\)，使得

$$
\frac{|E\cap B(x,\varepsilon)|}{|B(x,\varepsilon)|}\ge 1-\eta \quad\text{and}\quad \frac{|E\cap B(y,\varepsilon)|}{|B(y,\varepsilon)|}\le \eta.
$$

由公式定义的函数 \(\varphi:\mathbb R\to[0,1]\)

$$
\varphi(t):=
\begin{cases}
\frac12(t-x+\varepsilon) & \text{if } x-\varepsilon\le t\le x+\varepsilon,\\
\frac12(-t+y+\varepsilon) & \text{if } y-\varepsilon\le t\le y+\varepsilon,\\
1 & \text{if } x+\varepsilon<t<y-\varepsilon,\\
0 & \text{otherwise}
\end{cases}
$$

是利普希茨的且具有紧支集。由于

$$
\mathbf V(E)\ge \int_E \varphi'(t)\,dt = \frac{1}{2\varepsilon}|E\cap B(x,\varepsilon)| - \frac{1}{2\varepsilon}|E\cap B(y,\varepsilon)|\ge 1-2\eta,
$$

\(\eta\) 的任意性蕴含 \(\mathbf V(E)\ge 1\)。该下界估计不能改进。事实上，若 \(E=[0,\infty)\)，则由注 4.6.8，\(\mathbf V(E)\le \mathbf P(E)=1\)。

我们现在将变差的概念从可测集推广到局部可积函数。

**定义 5.1.6.** 函数 \(f\in L^1_{\operatorname{loc}}(\Omega)\) 在 \(\Omega\) 中的*变差*是广义实数

$$
\sup\left\{\int_\Omega f(x)\operatorname{div}v(x)\,dx : v\in \operatorname{Lip}_c(\Omega;\mathbb R^n) \text{ and } \|v\|_{L^\infty(\Omega;\mathbb R^n)}\le 1\right\},
$$

记为 \(\mathbf V(f,\Omega)\)。若 \(\Omega=\mathbb R^n\)，则 \(f\) 在 \(\mathbb R^n\) 中的变差 \(\mathbf V(f,\mathbb R^n)\) 称为 \(f\) 的*变差*，记为 \(\mathbf V(f)\)。

设 \(f\) 是定义在 \(\Omega\) 上的函数，并设 \(U\subset\Omega\) 是开集。若 \(f\lfloor U\) 属于 \(L^1_{\operatorname{loc}}(U)\)，我们定义

$$
\mathbf V(f,U):=\mathbf V(f\lfloor U,U).
$$

若 \(E\subset\mathbb R^n\) 使得 \(\Omega\cap E\) 可测，则

$$
\mathbf V(E,\Omega)=\mathbf V(\chi_E,\Omega).
$$

