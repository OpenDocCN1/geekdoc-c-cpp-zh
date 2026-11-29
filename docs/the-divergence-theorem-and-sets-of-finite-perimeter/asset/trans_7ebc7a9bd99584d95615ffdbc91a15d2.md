
## 第 10 章

### 电荷

电荷是一种分布，其连续性性质类似于连续向量场的分布散度。我们在所有测试函数构成的空间 \(\mathcal{D}\) 中定义一个局部凸拓扑 \(\mathcal{T}\)，使得电荷是 \(\mathcal{T}\) 连续的，并且所有具有紧支集的 BV 函数构成的空间 \(BV_c\) 是 \((\mathcal{D}, \mathcal{T})\) 的序列完备化。在 Mackey-Arens 定理的意义下，所有电荷构成的空间与 \(BV_c\) 对偶——这是我们在第 11 章中采用的事实。局部凸空间的一些性质将不给出证明。在这种情况下，我们提供标准教材的参考文献。

### 10.1. 连续向量场

在本节中，\(\Omega \subset \mathbb{R}^n\) 是一个固定的开集，且

\[
\mathcal{D}(\Omega) := \{\varphi \in \mathcal{D}(\mathbb{R}^n) : \operatorname{spt}\varphi \subset \Omega\}.
\]

因此，当 \(U\) 是 \(\Omega\) 的开子集时，我们写 \(\mathcal{D}(U) \subset \mathcal{D}(\Omega)\)；见 (1.1.2)。

\(v \in L^1_{\mathrm{loc}}(\Omega;\mathbb{R}^n)\) 的分布散度是分布

\[
F_v : \varphi \mapsto -\int_{\Omega} v(x)\cdot D\varphi(x)\,dx : \mathcal{D}(\Omega) \to \mathbb{R}
\]

它在例 3.2.1, (3) 中引入。对于 \(v \in C(\Omega;\mathbb{R}^n)\)，我们陈述 \(F_v\) 的本质连续性性质。

**观察 10.1.1.** 设 \(F_v\) 是向量场 \(v \in C(\Omega;\mathbb{R}^n)\) 的分布散度。给定开集 \(U \subset\subset \Omega\) 和 \(\varepsilon > 0\)，存在 \(\theta > 0\)，使得

\[
F_v(\varphi) \le \theta\|\varphi\|_{L^1(U)} + \varepsilon\|D\varphi\|_{L^1(U;\mathbb{R}^n)}
\]

对每个测试函数 \(\varphi \in \mathcal{D}(U)\) 成立。

**证明。** 选取开集 \(U \subset\subset \Omega\) 和 \(\varepsilon > 0\)。存在 \(w \in C^1(\Omega;\mathbb{R}^n)\)，使得 \(\|w - v\|_{L^\infty(U;\mathbb{R}^n)} < \varepsilon\)。现在选取 \(\theta > \|\operatorname{div} w\|_{L^\infty(U)}\) 和测试函数 \(\varphi \in \mathcal{D}(U)\)。以下涉及分部积分的计算完成论证：

\[
\begin{aligned}F_v(\varphi)=&-\int_U w \cdot D \varphi+\int_U(w-v) \cdot D \varphi \\& \leq \int_U \varphi \operatorname{div} w+\varepsilon\|D \varphi\|_{L^{1}\left(U ; \mathbb{R}^{n}\right)} \\& \leq \theta\|\varphi\|_{L^{1}(U)}+\varepsilon\|D \varphi\|_{L^{1}\left(U ; \mathbb{R}^{n}\right)}. \qquad \square\end{aligned}
\]

在不引用特定向量场的情况下表述观察 10.1.1 的连续性性质，引出以下定义。

**定义 10.1.2.** *一个分布* \(F \in \mathcal{D}^{\prime}(\Omega)\) *称为* \(\Omega\) *中的* 电荷\(^1\) *，如果给定开集* \(U \subseteq \Omega\) *和* \(\varepsilon>0\) *，存在* \(\theta>0\) *（使得）*
\[
F(\varphi) \leq \theta\|\varphi\|_{L^{1}(U)}+\varepsilon\|D \varphi\|_{L^{1}\left(U ; \mathbb{R}^{n}\right)}
\]
*对每个测试函数* \(\varphi \in \mathcal{D}(U)\) *成立*。

\(\Omega\) 中所有电荷的线性空间记作 \(CH(\Omega)\)。我们通过半范数在 \(CH(\Omega)\) 中定义一个局部凸拓扑
\[
\|F\|_U:=\sup \left\{F(\varphi): \varphi \in \mathcal{D}(U) \text { and }\|D \varphi\|_{L^{1}\left(U ; \mathbb{R}^{n}\right)} \leq 1\right\} \quad(10.1 .1)
\]
*其中* \(F \in CH(\Omega)\) *且* \(U \subseteq \Omega\) *是开集。仿照例 1.2.2 的论证，可知* \(CH(\Omega)\) *是 Fréchet 空间。当开集* \(\Omega \subset \mathbb{R}^{n}\) *已明确时，我们通常只说“电荷”而不说“\(\Omega\) 中的电荷”。*

观察 10.1.1 断言，连续向量场 \(v: \Omega \rightarrow \mathbb{R}^{n}\) 的分布散度 \(F_v\) 是一个电荷。若 \(U \Subset \Omega\) 是开集，则
\[
F_v(\varphi)=-\int_U v \cdot D \varphi \leq\|D \varphi\|_{L^{1}\left(U ; \mathbb{R}^{n}\right)}\|v\|_{L^{\infty}\left(U ; \mathbb{R}^{n}\right)}
\]
*对每个* \(\varphi \in \mathcal{D}(U)\) *成立*，因此
\[
\left\|F_v\right\|_U \leq\|v\|_{L^{\infty}\left(U ; \mathbb{R}^{n}\right)} . \quad(10.1 .2)
\]

以下例子和命题表明，电荷可能来自连续向量场以外的来源。不过，参见下面的定理 11.3.8。

**例 10.1.3.** *假设* \(n=2\)。*对于* \(\mathbb{R}^{2}\) *中的* \(x=(\xi, \eta)\) *，定义*
\[
v(x):=\begin{cases}|x|^{-3 / 2}(\eta,-\xi) & \text { if }|x|>0, \\ 0 & \text { if }|x|=0 .\end{cases}
\]

> “电荷”一词在文献中被用来描述各种概念。有些与我们的定义 [58] 完全不同，而另一些则相似 [51, 52, 22]。我们所说的“电荷”，在 [22] 中称为“强电荷”，在 [51, 命题 2.1.7] 中未命名地引入。它由 [48] 中定义的“连续可加函数”概念演变而来。

显然 \(v\) 在 \(x=0\) 处不连续，是受控的，且对每个 \(x\neq 0\) 有 \(\operatorname{div} v(x)=0\)：参见例 8.2.9。由于定理 8.3.3 表明对每个 \(\varphi\in\mathcal D(\mathbb R^2)\) 有 \(F_v(\varphi)=0\)，可见 \(F_v\) 是 \(\mathbb R^2\) 中的电荷。

**命题 10.1.4.** 若 \(f\in L^p_{\mathrm{loc}}(\Omega)\)，则
\[
L_f:\varphi\mapsto \int_\Omega f\varphi:\mathcal D(\Omega)\to\mathbb R
\]
是一个电荷。此外，存在常数 \(\gamma=\gamma(n)>0\)，使得
\[
\|L_f\|_U\le \gamma\|f\|_{L^p(U)}
\]
对每个开集 \(U\subseteq\Omega\) 成立。

**证明。** 选取开集 \(U\Subset\Omega\) 和测试函数 \(\varphi\in\mathcal D(\Omega)\)。对于 \(c>0\)，令 \(U_c:=\{x\in U:|f(x)|^n\ge c\}\)。由 Hölder 不等式和 Sobolev 不等式，
\[
\begin{aligned}
L_f(\varphi)&\le c\int_{U-U_c}|\varphi|+\|f\|_{L^n(U_c)}\|\varphi\|_{L^{n/(n-1)}(U_c)}\\
&\le c\|\varphi\|_{L^1(U)}+\gamma\|f\|_{L^n(U_c)}\|D\varphi\|_{L^1(U;\mathbb R^n)}
\end{aligned}
\tag{*}
\]
其中 \(\gamma=\gamma(n)>0\)。注意到 \(\lim_{c\to\infty}|U_c|=0\)，因为 \(\chi_{U_c}\le |f|^n/c\)。因此存在 \(c>0\) 使得 \(\int_{U_c}|f|^n\le(\varepsilon/\gamma)^n\)，于是得到
\[
L_f(\varphi)\le c\|\varphi\|_{L^1(U)}+\varepsilon\|D\varphi\|_{L^1(U;\mathbb R^n)}.
\]
这表明 \(L_f\) 是电荷。由于当 \(c=0\) 时 \(U_c=U\)，
\[
L_f(\varphi)\le \gamma\|f\|_{L^n(U)}\|D\varphi\|_{L^1(U;\mathbb R^n)}
\]
由不等式 \((*)\) 得。命题得证。 \(\square\)

我们的下一个目标是在 \(\mathcal D(\Omega)\) 中定义一个拓扑 \(\mathcal T\)，使得 \(CH(\Omega)\) 是 \((\mathcal D(\Omega),\mathcal T)\) 的对偶空间。这个问题最好在局部凸空间的抽象框架中处理。\(\mathcal T\) 的定义类似于第 3.6 节讨论的内部单射极限拓扑。我们遵循 [21, 第 6 节]、[51, 第 1.2 节] 和 [24, 第 3 节] 中先前提出的思路。

### 10.2. 局部化拓扑

对于集族 \(\mathcal A\) 和集合 \(E\)，我们在第 3.6 节定义了集族
\[
\mathcal A\sqcup E := \{A\cap E : A\in\mathcal A\}.
\]

集合 \(X\) 中的拓扑 \(\mathcal U\) 称为正则的，如果 \(X\) 中每个点 \(x\) 的每个邻域都包含 \(x\) 的一个闭邻域。等价地，如果每个闭集 \(C\subset X\) 和每个点 \(x\in X-C\) 都有不相交的邻域，则 \(\mathcal U\) 是正则的。线性空间中的每个局部凸拓扑都是正则的 [64, 定理 1.10]。

**命题 10.2.1.** *设* \(\mathbf{X}, \mathbf{U}\) *是拓扑空间，并设* \(X\) *是其子集族* \(\mathfrak{E}\) *的并。在* \(X\) *中存在唯一拓扑* \(\mathbf{U_{\mathcal{E}}}\) *，使得*

- (i) *对每个* \(C \in \mathfrak{E}\)，\(\mathbf{U_{\mathcal{E}}} \cup C \subset \mathbf{U} \cup C\)，
- (ii) *给定拓扑空间* \(Y\)，*只要对每个* \(C \in \mathfrak{E}\)，*限制* \(\phi \upharpoonright (C, \mathbf{U} \cup C) \rightarrow Y\) *连续，映射* \(\phi: (X, \mathbf{U_{\mathcal{E}}}) \rightarrow Y\) *就连续*。

*拓扑* \(\mathbf{U_{\mathcal{E}}}\) *具有以下性质：*

- 1. \(\mathbf{U_{\mathcal{E}}} = \{E \subset X : E \cap C \in \mathbf{U} \cup C\) *对每个* \(C \in \mathfrak{E}\}\); *特别地* \(\mathbf{U} \subset \mathbf{U_{\mathcal{E}}}\) *且对每个* \(C \in \mathfrak{E}\)，\(\mathbf{U_{\mathcal{E}}} \cup C = \mathbf{U} \cup C\)。
- 2. \(E \subset X\) *是* \(\mathbf{U_{\mathcal{E}}}\) *闭的，当且仅当对每个* \(C \in \mathfrak{E}\)，*交集* \(E \cap C\) *是* \(\mathbf{U} \cup C\) *闭的*。
- 3. *若* \(Y \subset X\)，*则* \(\mathbf{U_{\mathcal{E}}} \cup Y \subset (\mathbf{U} \cup Y)_{\mathcal{E} \cup Y}\)，*且当* \(Y\) *是* \(\mathbf{U}\) *开或* \(\mathbf{U}\) *闭时等号成立*。

**证明。** 若 \(\mathfrak{S}\) 和 \(\mathfrak{S}'\) 是 \(X\) 中满足条件 (i) 和 (ii) 的拓扑，则

\[
x \mapsto x : (X, \mathfrak{S}) \rightarrow (X, \mathfrak{S}')
\]

是同胚。因此 \(\mathfrak{S} = \mathfrak{S}'\)，这就证明了 \(\mathbf{U_{\mathcal{E}}}\) 的唯一性。直接验证证实性质 (1)，这确立了拓扑 \(\mathbf{U_{\mathcal{E}}}\) 的存在性。

设 \(E \subset X\) 且 \(C \in \mathfrak{E}\)。显然 \(E \cap C\) 是 \(\mathbf{U} \cup C\) 闭的，当且仅当

\[
(X - E) \cap C = C - (E \cap C)
\]

属于 \(\mathbf{U} \cup C\)。由性质 (1) 可知，对每个 \(C \in \mathfrak{E}\)，\(E \cap C\) 是闭的，当且仅当 \(X - E\) 属于 \(\mathbf{U_{\mathcal{E}}}\)，或者等价地，当且仅当 \(E\) 是 \(\mathbf{U_{\mathcal{E}}}\) 闭的。

给定 \(Y \subset X\)，选取任意但固定的 \(C \in \mathfrak{E}\)。选取 \(A \in \mathbf{U_{\mathcal{E}}} \cup Y\)，并找到 \(U \in \mathbf{U_{\mathcal{E}}}\) 使得 \(U \cap Y = A\)。由性质 (1)，存在 \(V \in \mathbf{U}\) 使得

\[
A \cap (C \cap Y) = (U \cap Y) \cap C = (U \cap C) \cap Y = (V \cap C) \cap Y.
\]

由于 \(V \cap C \in \mathbf{U} \cup C\)，交集 \(A \cap (C \cap Y)\) 属于

\[
(\mathbf{U} \cup C) \cup Y = (\mathbf{U} \cup Y) \cup (C \cap Y).
\]

\(C\) 的任意性和性质 (1) 给出 \(A \in (\mathbf{U} \cup Y)_{\mathcal{E} \cup Y}\)。

若 \(Y \in \mathbf{U}\)，则 \(\mathbf{U_{\mathcal{E}}} \cup Y \subset \mathbf{U}\)。选取 \(B \in (\mathbf{U} \cup Y)_{\mathcal{E} \cup Y}\)，并利用性质 (1)，注意到 \(B \cap (C \cap Y) = B \cap C\) 属于 \((\mathbf{U} \cup Y) \cup (C \cap Y)\)。换言之，存在 \(\mathbf{U} \cup Y\) 中的 \(W\)，因而也是 \(\mathbf{U}\) 中的 \(W\)，使得
