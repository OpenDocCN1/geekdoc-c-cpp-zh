
**定理 5.6.** 设 $U, \emptyset \neq U \subset \mathbb{R}^n$ 为闭集，且 $f : U \to \mathbb{R} \cup \{+\infty\}$ 在 $U$ 上为下半连续（lsc）。则 $\text{argmin } f(U)$ 是闭集（可能为空）。此外，若 $f$ 在 $U$ 上有有界下截集，则 $\text{argmin } f(U)$ 是紧集且非空。

**证明.** 由于 $U$ 是闭集且 $f$ 是下半连续的，(5.3) 中的下截集 $\{F_k\}$ 是闭集，且 $\text{argmin } f(U)$ 作为闭集的交集也是闭集。此外，若 $f$ 有有界下截集（存在 $k_0$ 使得 $F_{k_0}$ 非空且有界），则闭集 $F_{k_0}$ 是紧集。因此，极小点集 $\text{argmin } f(U) = \bigcap_{k>m} F_k \subset F_{k_0}$ 作为紧集 $F_{k_0}$ 的闭子集是紧集。\(\square\)

**示例 5.9.** 回到 $U, \emptyset \neq U \subset \mathbb{R}^n$ 的示例 5.2 和 5.3。给定 $x \in \mathbb{R}^n$，已证得 $d_U(x) = d_U^*(x)$ 且存在 \(\bar{x} \in \overline{U}\) 使得 \(d_U^*(x) \overset{\text{def}}{=} \inf_{y \in \overline{U}} \|x - y\| = \|x - \bar{x}\|.\) (5.10)

为建立该结果，我们考虑了连续函数 $f$ 在 $\overline{U}$ 上的距离平方下确界 \(\inf_{y \in U} f(y), \quad f(y) \overset{\text{def}}{=} \|y - x\|^2$，其中 $f$ 在 $\overline{U}$ 上有有界下截集。根据定理 5.6，$\text{argmin } f(\overline{U})$ 非空且紧。$\text{argmin } f(\overline{U})$ 的点是 $x$ 在 $\overline{U}$ 上的投影。记该集合为 $\Pi_U(x)$。若 $x \in \overline{U}$，则 $\Pi_U(x) = \{x\}$ 是单点集。\(\square\)

## 6 ▶ 埃克兰变分原理

埃克兰变分原理$^8$ 于 1974 年提出（I. EKELAND [1]），是在缺乏紧性时获得近似极小点存在性的基本工具。其主要影响在于函数空间的语境中。本节给出了有限维版本及其一些推广。

**定理 6.1.** 设 $f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}, \text{dom } f \neq \emptyset$ 为下半连续且下有界函数。则对任意 $\varepsilon > 0$，存在 $x_\varepsilon$ 使得 \(\inf_{x \in \mathbb{R}^n} f(x) \le f(x_\varepsilon) < \inf_{x \in \mathbb{R}^n} f(x) + \varepsilon\) (6.1)

且对任意 $\eta > 0$，存在 $y$ 使得 \(\|y - x_\varepsilon\| < \eta, \quad f(y) \le f(x_\varepsilon) - \frac{\varepsilon}{\eta} \|y - x_\varepsilon\|.\) (6.2)

且 \(\forall x \in \mathbb{R}^n, x \neq y, \quad f(y) < f(x) + \frac{\varepsilon}{\eta} \|y - x\|.\) (6.3)

$^8$Ivar Ekeland (1944- ).

这意味着，若 \( f(x_\epsilon) > \inf f(\mathbb{R}^n) \)，则在 $x_\epsilon$ 的任意邻域中，存在一点 $y$ 使得 \( f(y) < f(x_\epsilon) \)。

**证明.** 在定理假设下，下确界有限，且对任意 \( \varepsilon > 0 \)，存在 \( x_\epsilon \in \text{dom } f \) 使得

\(\inf_{x \in \mathbb{R}^n} f(x) \le f(x_\epsilon) < \inf_{x \in \mathbb{R}^n} f(x) + \varepsilon\)

故 \( f(x_\epsilon) \) 也是有限的。给定 \( \eta > 0 \)，考虑新的下半连续函数

\( g_{\varepsilon/\eta}(y) \stackrel{\text{def}}{=} f(y) + \frac{\varepsilon}{\eta} \|y - x_\epsilon\|. \)

下截集

\( S \stackrel{\text{def}}{=} \{z \in \mathbb{R}^n : g_{\varepsilon/\eta}(z) \le f(x_\epsilon) \} \)

非空，因为 \( x_\epsilon \in S \)，且有界，因为

\( f(z) + \frac{\varepsilon}{\eta} \|z - x_\epsilon\| \le f(x_\epsilon) \)

\(\Rightarrow \inf_{x \in \mathbb{R}^n} f(x) + \frac{\varepsilon}{\eta} \|z - x_\epsilon\| \le f(z) + \frac{\varepsilon}{\eta} \|z - x_\epsilon\| \le f(x_\epsilon)\)

\(\Rightarrow \frac{\varepsilon}{\eta} \|z - x_\epsilon\| \le f(x_\epsilon) - \inf_{x \in \mathbb{R}^n} f(x)\)

且 \( f(x_\epsilon) - \inf_{x \in \mathbb{R}^n} f(x) \ge 0 \) 是有限的。根据定理 5.3(i)，极小点集 \(\text{argmin } g_{\varepsilon/\eta}\) 非空，且根据定理 5.6，它是紧集。由于 $f$ 是下半连续的，根据定理 5.1，存在 \( y \in \text{argmin } g_{\varepsilon/\eta} \) 使得

\( f(y) = \inf_{z \in \text{argmin } g_{\varepsilon/\eta}} f(z) \)

\(\forall x \in \mathbb{R}^n, \quad f(y) + \frac{\varepsilon}{\eta} \|y - x_\epsilon\| \le f(x) + \frac{\varepsilon}{\eta} \|x - x_\epsilon\|.\)

当 \( x = x_\epsilon \) 时，

\( f(y) + \frac{\varepsilon}{\eta} \|y - x_\epsilon\| \le f(x_\epsilon) \Rightarrow f(y) \le f(x_\epsilon) - \frac{\varepsilon}{\eta} \|y - x_\epsilon\| \)

且由 $x_\epsilon$ 的定义，

\( f(y) + \frac{\varepsilon}{\eta} \|y - x_\epsilon\| \le f(x_\epsilon) < \inf_{x \in \mathbb{R}^n} f(x) + \varepsilon \le f(y) + \varepsilon \Rightarrow \|y - x_\epsilon\| < \eta. \)

考虑新函数

\( g(z) \stackrel{\text{def}}{=} f(z) + \frac{\varepsilon}{\eta} \|z - y\|. \tag{6.4} \)

9源自 J. M. Borwein 和 A. S. Lewis [1, Thm. 7.1.2, pp. 153–154] 的证明。

按定义，\(\inf_{z \in \mathbb{R}^p} g(z) \le f(y)\) 且

\[
\forall z \in \mathbb{R}^p, \quad f(z) + \frac{\varepsilon}{\eta} \|z - x_\varepsilon\| \le f(z) + \frac{\varepsilon}{\eta} \|z - y\| + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\|
\]

\[
\Rightarrow f(y) + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\| = \inf_{z \in \mathbb{R}^p} \left[ f(z) + \frac{\varepsilon}{\eta} \|z - x_\varepsilon\| \right]
\]

\[
\le \inf_{z \in \mathbb{R}^p} \left[ f(z) + \frac{\varepsilon}{\eta} \|z - y\| \right] + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\|
\]

\[
\Rightarrow f(y) \le \inf_{z \in \mathbb{R}^p} \left[ f(z) + \frac{\varepsilon}{\eta} \|z - y\| \right] \le f(y) \quad \Rightarrow \quad f(y) = \inf_{z \in \mathbb{R}^p} \left[ f(z) + \frac{\varepsilon}{\eta} \|z - y\| \right].
\]

为完成证明，仍需表明 $y$ 是 $g$ 的唯一极小点。由构造可知，$y$ 是 $f$ 在 \(\argmin g_{\varepsilon/\eta}\) 上的全局极小点。因此，对所有 \(y' \in \argmin g_{\varepsilon/\eta}, y' \neq y\)，

\[
f(y) \le f(y') < f(y') + \frac{\varepsilon}{\eta} \|y' - y\|
\]

且对 \(y' \notin \argmin g_{\varepsilon/\eta}\)，

\[
f(y) + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\| < f(y') + \frac{\varepsilon}{\eta} \|y' - x_\varepsilon\| \le f(y') + \frac{\varepsilon}{\eta} \|y' - y\| + \frac{\varepsilon}{\eta} \|y - x_\varepsilon\|
\]

\[
\Rightarrow \forall y' \notin \argmin g_{\varepsilon/\eta}, \quad f(y) < f(y') + \frac{\varepsilon}{\eta} \|y' - y\|.
\]

结合两个不等式，

\[
\forall y' \in \mathbb{R}^p, y' \neq y, \quad f(y) < f(y') + \frac{\varepsilon}{\eta} \|y' - y\|
\]

且 $y$ 是 $g$ 的唯一极小点。

埃克兰变分原理有许多有趣的推广。

**定理 6.6** (W. Takahashi [1] 存在性定理). 设 \(f : \mathbb{R}^p \to \mathbb{R} \cup \{+\infty\}, \text{dom } f \neq \emptyset\) 为下半连续且下有界函数。假设存在 \(c > 0\)，使得对每个满足 \(f(x) > \inf f(\mathbb{R}^p)\) 的 $x$，

\[
\exists z \neq x \text{ such that } f(z) \le f(x) - c \|z - x\|. \tag{6.5}
\]

则 $f$ 在 \(\mathbb{R}^p\) 上有极小点。

**证明.** 仅需对函数 \(f(x)/c\) 证明该定理，这等价于取 \(c = 1\)。反证法，假设对所有 $x$，\(f(x) > \inf f(\mathbb{R}^p)\)。根据定理假设，

\[
\exists z_x \neq x \text{ such that } f(z_x) < f(x) - \|z_x - x\|.
\]

但根据埃克兰变分原理，存在 $y$ 使得

\[
\forall x \in \mathbb{R}^p, x \neq y, \quad f(y) < f(x) + \|y - x\|
\]

（在定理中取 \(\varepsilon = 1/n\) 和 \(\eta = 1\)）。由于 \(z_y \neq y\)，

\[
f(y) < f(z_y) + \|y - z_y\| \text{ 且 } f(z_y) \le f(y) - \|z_y - y\|.
\]

这产生矛盾。

上述两个定理彼此密切相关，也与以下不动点定理相关。

**定理 6.3** (J. Caristi [1] 的不动点定理).$^{10}$ 设 $F : \mathbb{R}^n \to \mathbb{R}^n$。若存在下半连续且下有界的函数 $f : \mathbb{R}^n \to \mathbb{R}$ 使得

\[
\forall x \in \mathbb{R}^n, \quad \|x - F(x)\| \le f(x) - f(F(x)), \tag{6.6}
\]

则 $F$ 有不动点。

**证明.** 根据定理 6.1 取 \(\epsilon/\eta = 1\)，存在 $y$ 使得

\[
\forall x \in \mathbb{R}^n, x \neq y, \quad f(y) < f(x) + \|x - y\|.
\]

若 $F(y) \neq y$，则

\[
f(y) < f(F(y)) + \|F(y) - y\| \implies f(y) - f(F(y)) < \|F(y) - y\|.
\]

但根据假设，$f(y) - f(F(y)) \ge \|y - F(y)\|$，这产生矛盾。故 $F(y) = y$，且 $y$ 是 $F$ 的不动点。

**示例 6.1.**
对于收缩映射 $F$，

\[
\exists k, 0 < k < 1, \text{ 使得对所有 } x, y \in \mathbb{R}^n, \quad \|F(y) - F(x)\| \le k \|y - x\|,
\]

选取函数

\[
f(x) \stackrel{\text{def}}{=} \|x - F(x)\| / (1 - k)
\]

该函数连续且下界为 0。则

\[
\begin{aligned}
\forall x \in \mathbb{R}^n, \quad \|x - F(x)\| &= (1 - k) f(x) = f(x) - k f(x) \\
\forall x \in \mathbb{R}^n, \quad f(F(x)) &= \frac{\|F(x) - F(F(x))\|}{1 - k} \le \frac{k}{1 - k} \|x - F(x)\| = k f(x) \\
\implies \forall x \in \mathbb{R}^n, \quad \|x - F(x)\| &= (1 - k) f(x) = f(x) - k f(x) \le f(x) - f(F(x)).
\end{aligned}
\]

卡里斯蒂定理的假设得到验证。这就是班赫不动点定理。

## 7 凸性、准凸性、严格凸性与唯一性

### 7.1 凸性与凹性

将引入不同的凸性概念来讨论 $\arg\min f(U)$ 的凸性和极小点的唯一性。对于上确界，其对偶概念是凹性。至于
