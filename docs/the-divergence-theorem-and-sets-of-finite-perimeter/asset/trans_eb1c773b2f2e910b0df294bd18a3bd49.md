
## 引理 2.3.6

**证明。** 取 $\varphi,\psi \in \operatorname{Adm}(E;\mathbb{R}^m)$ 和 $g \in \operatorname{Adm}(E)$，只需证明 $\varphi+\psi$ 和 $g\varphi$ 属于 $\operatorname{Adm}(E;\mathbb{R}^m)$。由于另一证明类似，我们只证明 $\theta = g\varphi$ 属于 $\operatorname{Adm}(E;\mathbb{R}^m)$。设 $\{r_k\}$ 和 $\{s_k\}$ 是 $(0,1]$ 中的序列，且 $\{A_k\}$ 和 $\{B_k\}$ 是 $E$ 的不相交子集序列，分别按定义 2.3.1 对应于 $\varphi$ 和 $g$。再令 $A_0 := E - \bigcup_{k\in\mathbb{N}} A_k$，$B_0 := E - \bigcup_{k\in\mathbb{N}} B_k$，且 $r_0=s_0=1$。定义

$$ t_{i,j} := \min\{r_i,s_j\} \quad \text{and} \quad E_{i,j} := A_i \cap B_j $$

对 $i,j=0,1,\ldots$，并注意到当 $(i,j)\ne(0,0)$ 时 $0 \le t_{i,j} < 1$，且 $E$ 是不相交族 $\{E_{i,j}: i,j=0,1,\ldots\}$ 的并。由注记 2.3.3，$\varphi$ 和 $g$ 在 $E$ 中均局部有界。直接计算表明，存在函数 $a,b:E\to\mathbb{R}_+$ 使得

$$ H_{t_{i,j}}\theta(x) \le a(x)H_{r_i}\varphi(x)+b(x)H_{s_j}g(x) $$

对每个 $x\in E_{i,j}$ 和 $i,j=0,1,\ldots$ 成立。因此 $\theta$ 在

$$ E_{0,0}=E-\bigcup\{E_{i,j}: i,j=0,1,\ldots \text{ and } (i,j)\ne(0,0)\}, $$

中逐点 Lipschitz，且对每个 $(i,j)\ne(0,0)$，下列条件成立：

- (i) $E_{i,j}$ 是 $\mathcal{G}^{n-1+t_{i,j}}$-$\sigma$-有限的，且对每个 $x\in E_{i,j}$ 有 $H_{t_{i,j}}\theta(x)<\infty$；
- (ii) $\mathcal{G}^{n-1+t_{i,j}}(E_{i,j})>0$ 蕴含对每个 $x\in E_{i,j}$ 有 $H_{t_{i,j}}\theta(x)=0$。

这就验证了 $\theta$ 是容许映射。 $\square$

设 $A$ 是一个二进图形，设 $v\in\operatorname{Adm}(A;\mathbb{R}^n)$，并由公式定义 $f:A\to\mathbb{R}$ 为

$$ f(x):=\begin{cases}\operatorname{div}v(x) & \text{if } x\in\operatorname{int}A \text{ and } v \text{ is differentiable at } x,\\ 0 & \text{otherwise.}\end{cases} $$

对每个 $\varepsilon>0$ 和每个 $\delta:A\to\mathbb{R}_+$，存在一个 $\delta$-细二进划分 $P:=\{\{C_1,x_1\},\ldots,\{C_p,x_p\}\}$ 使得 $[P]=A$ 且

$$ \left|\sum_{i=1}^p f(x_i)|C_i|-\int_{\partial A} v\cdot\nu_A\,d\mathcal{G}^{n-1}\right|<\varepsilon. $$

**证明。** 由注记 2.3.3，通量

$$ F:B\mapsto\int_{\partial B} v\cdot\nu_B\,d\mathcal{G}^{n-1} $$

在所有图形 $B\subset A$ 的族上有定义。根据注记 2.3.2，存在数 $0\le s_k<1$ 和不相交的、可能为空集的集合 $E_k\subset A$，使得 $v$ 在 $A-\bigcup_{k=1}^\infty E_k$ 中逐点 Lipschitz，且对 $k=1,2,\ldots$，下列条件成立：

- (i*) $\mathcal{G}^{n-1+s_k}(E_k)<\infty$，且对每个 $x\in E_k$ 有 $H_{s_k}v(x)<\infty$；
- (ii*) $\mathcal{G}^{n-1+s_k}(E_k)>0$ 蕴含对每个 $x\in E_k$ 有 $H_{s_k}v(x)=0$。

由 Stepanoff 定理，$A \cup \bigcup_{i=1}^{\infty} E_{k}$ 是不相交集合 $E_{0}$ 和 $D \subset$ int $A$ 的并，使得 $\mathfrak{H}_{\sigma}^{\alpha}(E_{0}) = 0$ 且 $v$ 在每个 $x \in D$ 可微。因此 $A$ 是不相交集合 $D, E_{0}, E_{1}, \ldots$ 的并，并令 $s_{0}=1$。族 $\{(E_{k}, s_{k}): k=0,1,\ldots \}$ 是不相交子族

$$ \{(E_{k}, s_{k}): \mathfrak{H}_{*}^{\alpha-1+s_{k}}(E_{k}) > 0\} \text{ and } \{(E_{k}, s_{k}): \mathfrak{H}_{*}^{\alpha-1+s_{k}}(E_{k}) = 0\}, $$

的不相交并，我们分别将其编号为 $\{(E_{i}^{+}, s_{i}^{+}): i \ge 1\}$ 和 $\{(E_{i}^{0}, s_{i}^{0}): i \ge 1\}$。对 $i, j \in \mathbb{N}$，令

$$ E_{i,j}^{0} := \{x \in E_{i}^{0}: j-1 \le \mathcal{H}_{v_{j}}^{\alpha} v(x) < j\} $$

并定义 $t_{i}^{+} := n-1 + s_{i}^{+}$ 和 $t_{i}^{0} := n-1+s_{i}^{0}$。现在 $A-D$ 是不相交集合 $E_{i}^{+}$ 和 $E_{i,j}^{0}$ 的并。选取 $c_{i} > \mathfrak{H}_{*}^{t_{i}^{+}}(E_{i}^{+})$ 并取 $\varepsilon > 0$。由推论 2.1.3，存在 $\gamma: A \rightarrow \mathbb{R}_{+}$ 使得对每个立方体 $C \subset A$，下列条件满足：

- (1) 若对某个 $x \in D \cap C$ 有 $d(C) < \gamma(x)$，则 $|f(x)C| - |F(C)| \le \varepsilon |C|$，
- (2) 若对某个 $x \in E_{i}^{+} \cap C$ 有 $d(C) < \gamma(x)$，则 $|F(C)| \le \varepsilon 2^{-i} c_{i}^{-1} d(C) t_{i}^{+}$，
- (3) 若对某个 $x \in E_{i,j}^{0} \cap C$ 有 $d(C) < \gamma(x)$，则 $|F(C)| \le 2 \eta j d(C) t_{i}^{0}$。

接着选取 $\delta: A \rightarrow \mathbb{R}_{+}$。不妨设 $\delta \le \gamma$。根据命题 2.2.2，存在 $\delta$-细映射 $P := \{(C_{i}, x_{i}), \ldots, (C_{p}, x_{p})\}$ 使得 $|P| = A$，且对 $\kappa = \kappa(n) > 0$，

$$ \sum_{x_{k} \in E_{i}^{+}} d(C_{k}) t_{i}^{+} \le \kappa c_{i} \quad \text{and} \quad \sum_{x_{k} \in E_{i,j}^{0}} d(C_{k}) t_{i}^{0} \le \varepsilon j^{-1} 2^{-i-j}. $$

由于对每个 $x \in A-D$ 有 $f(x) = 0$，这些不等式、条件 (1)–(3) 以及观察 2.1.1 蕴含该引理：

$$
\begin{aligned}
\left| \sum_{k=1}^{p} f(x_{k}) |C_{k}| - \int_{D} v \cdot \nu_{A} d\mathcal{H}^{\alpha-1} \right| & \\
\le \sum_{x_{k} \in D} |f(x_{k})C_{k} - F(C_{k})| + \sum_{x_{k} \in A-D} |F(C_{k})| & \\
\le \varepsilon \sum_{x_{k} \in D} |C_{k}| + \sum_{i \ge 1} \left[ \sum_{x_{k} \in E_{i}^{+}} |F(C_{k})| + \sum_{j=1}^{\infty} \sum_{x_{k} \in E_{i,j}^{0}} |F(C_{k})| \right] & \\
\le \varepsilon |A| + \varepsilon \sum_{i \ge 1} \left[ 2^{-i} c_{i}^{-1} \sum_{x_{k} \in E_{i}^{+}} d(C_{k}) t_{i}^{+} + 2 \eta \sum_{j=1}^{\infty} j \sum_{x_{k} \in E_{i,j}^{0}} d(C_{k}) t_{i}^{0} \right] & \\
\le \varepsilon |A| + \varepsilon \kappa \sum_{i=1}^{\infty} 2^{-i} + 2 \eta \varepsilon \sum_{i,j=1}^{\infty} 2^{-i-j} = \varepsilon (|A| + \kappa + 2 \eta).
\end{aligned}
\quad \square
$$

## 定理 2.3.7

设 $A$ 是一个二进图形。若 $v \in \operatorname{Adm}(A;\mathbb{R}^n)$ 使得 $\operatorname{div} v$ 属于 $L^1(A)$，则

$$ \int_A \operatorname{div} v\, d\mathcal{L}^n = \int_{\partial A} v\cdot \nu_A\, d\mathcal{H}^{n-1}. $$

**证明。** 按引理 2.3.6 定义 $f$，我们有 $f\in L^1(A)$ 且

$$ \int_A f\, d\mathcal{L}^n = \int_A \operatorname{div} v\, d\mathcal{L}^n. $$

取 $\varepsilon>0$，并根据 Henstock 引理选取与 $\varepsilon$ 和 $f$ 相关联的函数 $\delta:A\to\mathbb{R}_+$。由引理 2.3.6，存在 $\delta$-细划分 $P:=\{(C_1,x_1),\ldots,(C_p,x_p)\}$ 使得 $[P]=A$ 且

$$ \left|\int_A \operatorname{div} v\, d\mathcal{L}^n - \int_{\partial A} v\cdot \nu_A\, d\mathcal{H}^{n-1}\right| \le \left|\int_A f\, d\mathcal{L}^n - \sum_{i=1}^p f(x_i)|C_i|\right| + \left|\sum_{i=1}^p f(x_i)|C_i| - \int_{\partial A} v\cdot \nu_A\, d\mathcal{H}^{n-1}\right| < 2\varepsilon. \quad \square $$

### 注记 2.3.8

有必要作一些说明。

- (1) 若 $v\in \operatorname{Lip}(A;\mathbb{R}^n)$，则定理 2.3.7 的假设成立，因为 $\|\operatorname{div} v\|_{L^\infty(A)}\le n\operatorname{Lip} v$。

- (2) 令 $v(0):=0$，且对 $x\in\mathbb{R}^n-\{0\}$ 令 $v(x):=x\cos|x|^{-n-1}$。则 $v\in \operatorname{Adm}(\mathbb{R}^n;\mathbb{R}^n)$，但若 $A$ 是包含 0 的图形，则 $\operatorname{div} v$ 不属于 $L^1(A)$。尽管如此，$v$ 的通量仍可通过一个扩展 Lebesgue 积分的平均过程由 $\operatorname{div} v$ 计算。关于这一现象的更深入分析，我们建议感兴趣的读者参阅 [49, 51]；另见下文第 9 章。

- (3) 假设 $n=1$，并令 $v:\mathbb{R}\to\mathbb{R}$ 几乎处处可微且满足
    $$ \int_a^b v'\, d\mathcal{L}^1 = v(b)-v(a) $$
    对每个二进单元 $[a,b]\subset\mathbb{R}$。由于 [29, 第 2.4.3 节] 蕴含
    $$ \mathcal{H}^s\left(\{x\in\mathbb{R}: H_s v(x)>0\}\right)=0 $$
    对每个 $0\le s<1$，定义 2.3.1 的条件 (ii) 不能省略。Cantor–Vitali 函数（下文例 9.2.5）及其多维类比 [54] 为容许向量场的定义提供了另一理由。

- (4) 显然，使用本质上相同的论证，散度定理可以推广到任意图形。我们采用二进图形只是为了方便。定理 2.3.7 只是一个初步结果
