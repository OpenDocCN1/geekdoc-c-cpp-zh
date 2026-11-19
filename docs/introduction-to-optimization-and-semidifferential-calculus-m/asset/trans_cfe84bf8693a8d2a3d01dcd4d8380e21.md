

这意味着 y 是 y' 和 z 的凸组合，而 z 是 y 和 z' 的凸组合：

```
y = \frac{\|y - z\|}{\|y' - y\| + \|y - z\|} y' + \frac{\|y' - y\|}{\|y' - y\| + \|y - z\|} z

z = \frac{\|z - z'\|}{\|y - z\| + \|z - z'\|} y + \frac{\|y - z\|}{\|y - z\| + \|z - z'\|} z'.
```

使用与第一个凸组合相关的半凸性不等式 (4.34)，

```
f(y) - \frac{\|y - z\|}{\|y' - y\| + \|y - z\|} f(y') - \frac{\|y' - y\|}{\|y' - y\| + \|y - z\|} f(z)
\le \frac{\|y' - y\|}{\|y - z\|} \frac{\|y' - y\|}{\|y' - y\| + \|y - z\|} \omega(\|y' - z\|)\|y' - z\|
\le \frac{\|y - z\| + \|y' - y\|}{\|y' - y\| + \|y - z\|} \omega(\|y' - z\|)
\Rightarrow \frac{\|y - z\|}{\|y' - y\| + \|y - z\|} (f(y) - f(y')) + \frac{\|y' - y\|}{\|y' - y\| + \|y - z\|} (f(y) - f(z))
\le \frac{\|y - z\| + \|y' - y\|}{\|y' - y\| + \|y - z\|} \omega(\|y' - z\|)
\Rightarrow \frac{f(y) - f(y')}{\|y' - y\|} + \frac{f(y) - f(z)}{\|y - z\|} \le \omega(\|y' - z\|)
\Rightarrow \frac{f(y) - f(z)}{\|y - z\|} \le \omega(\|y' - z\|) - \frac{f(y) - f(y')}{\|y' - y\|} \le \omega(3R) + \frac{M - m}{R}.
```

同样，对于第二个凸组合，

```
\frac{f(z) - f(y)}{\|y - z\|} + \frac{f(z) - f(z')}{\|z - z'\|} \le \omega(\|y - z'\|)
\Rightarrow \frac{f(y) - f(z)}{\|y - z\|} \ge -\omega(\|y - z'\|) + \frac{f(z) - f(z')}{\|z - z'\|} \ge -\omega(3R) - \frac{M - m}{R}.
```

最后，对于所有 y, z \in B_R(x)，

```
|f(y) - f(z)| \le \left( \omega(3R) + \frac{M - m}{R} \right) \|y - z\|.
```

d_H f(x; v) 的存在性以及恒等式 d_H f(x; v) = df(x; v) 现在是针对 Lipschitz 函数的部分 (i) 和定理 3.5 的直接结果。

(ii) 由部分 (ii) 可知，d_H f(x; v) 存在，并且由于 f 在 B_R(x) 上是局部 Lipschitz 的，\bar{d}_C f(x; v) 存在。根据定义，

```
\bar{d}_C f(x; v) = \limsup_{t \searrow 0 \atop t \searrow 0} \frac{f(y + tv) - f(y)}{t} \ge \limsup_{t \searrow 0} \frac{f(x + tv) - f(x)}{t} = df(x; v).
```

还需要证明另一方向的不等式。给定 v \neq 0，选择 \rho > 0 使得 \rho < \min\{R/(1 + \|v\|), 1\} 这样对于所有 \theta，0 < \theta \le \rho，以及 y \in B_\rho(x)，

```
\|y + \theta v - x\| \le \|y - x\| + \theta \|v\| < \rho + \rho \|v\| < R \Rightarrow y + \theta v \in B_R(x).
```

与证明部分 (i) 时使用的相同技术，对于所有 \(\theta, 0 < \theta < \rho < 1\)，
\[
\frac{f(y+\theta v)-f(y)}{\theta} \le \frac{f(y+\rho v)-f(y)}{\rho} + \left(1-\frac{\theta}{\rho}\right) \omega(\rho\|v\|)\|v\|
\]
\[
\le \frac{f(y+\rho v)-f(y)}{\rho} + \omega(\rho\|v\|)\|v\|.
\]

由于在 \(B_R(x)\) 上的 Lipschitz 连续性，
\[
\frac{f(x+\rho v)-f(x)}{\rho} \ge \frac{f(y+\rho v)-f(y)}{\rho} - \frac{2c}{\rho}\|y-x\|,
\]

其中 \(c\) 是 f 在 \(B_R(x)\) 上的 Lipschitz 常数。结合上述两个不等式：对于所有 \(y \in B_\rho(x)\) 和 \(0 < \theta \le \rho\)，
\[
\frac{f(x+\rho v)-f(x)}{\rho} \ge \frac{f(y+\theta v)-f(y)}{\theta} - \omega(\rho\|v\|)\|v\| - \frac{2c}{\rho}\|y-x\|.
\]

选择任意 \(\varepsilon\) 使得 \(0 < \varepsilon < 2c\)。然后对于任何 \(\delta, 0 < \delta < \varepsilon \rho / (2c)\)，我们有 \(\delta < \rho\) 且
\[
\frac{f(x+\rho v)-f(x)}{\rho} \ge \sup_{\substack{|y-x|<\varepsilon \\ 0<\theta<\delta}} \frac{f(y+\theta v)-f(y)}{\theta} - \omega(\rho\|v\|)\|v\| - \varepsilon
\]
\[
\Rightarrow \lim_{\delta \searrow 0} \frac{f(x+\rho v)-f(x)}{\rho} \ge \lim_{\delta \searrow 0} \sup_{\substack{|y-x|<\varepsilon \\ 0<\theta<\delta}} \frac{f(y+\theta v)-f(y)}{\theta} - \varepsilon.
\]

由于两个极限都存在，通过让 \(\varepsilon\) 趋于零，
\[
df(x; v) = \lim_{\delta \searrow 0} \frac{f(x+\rho v)-f(x)}{\rho} \ge \limsup_{\delta \searrow 0} \frac{f(y+\delta v)-f(y)}{\delta} = \overline{d}_C f(x; v).
\]

(iv) 根据半凸性性质，对于 \(0 < t < 1\)
\[
f(x+t(y-x))-f(x) \le t[f(y)-f(x)+(1-t)\omega(\|y-x\|)\|y-x\|]
\]
\[
\liminf_{y \to x} f(y)-f(x) \le \liminf_{y \to x} f(x+t(y-x))-f(x)
\]
\[
\le \liminf_{y \to x} t[f(y)-f(x)+(1-t)\omega(\|y-x\|)\|y-x\|] = 0.
\]

同样根据半凸性性质，对于 \(0 < t < 1\)，
\[
\frac{f(x+t(y-x))-f(x)}{t} \le f(y)-f(x)+(1-t)\omega(\|y-x\|)\|y-x\|
\]
\[
\underline{d}_H f(x; y-x) \le \liminf_{t \searrow 0} \frac{f(x+t(y-x))-f(x)}{t}
\]
\[
\le \liminf_{t \searrow 0} f(y)-f(x)+(1-t)\omega(\|y-x\|)\|y-x\|
\]
\[
= f(y)-f(x)+\omega(\|y-x\|)\|y-x\|.
\]

(v) 根据定理 3.4(ii)。\(\square\)

### **注释 4.2.**

部分 (i)、(ii) 以及 (iii) 的最后部分的证明遵循 P. Cannarsa 和 C. Sinestrari [1, Thm. 3.2.1, 第 55 页，以及 Thm. 2.1.7, 第 33 页] 的证明。部分 (iv) 适用于在 P. Cannarsa 和 C. Sinestrari [1, Thm. 2.1.12, 第 37 页] 的假设下与 *f* 的前后复合。

## 5 ▶ 参数化极值的半微分

本节讨论了依赖于一组参数的下确界（下包络）或上确界（上包络）的半可微性这一重要问题。我们已经在定理 3.3(ii) 中见过有限函数族的下包络和上包络的规则。现在我们将其推广到无限函数族，代价是做出一些假设。

适合这种表述的一个问题是 J. L. Lagrange [1] 于 1770 年提出并后来由 T. Clausen [1] 在 1849 年研究的柱子最优形状问题。它包括寻找垂直柱子的最佳轮廓以防止屈曲。这是最早的最优设计问题之一。自 Lagrange 以来，许多作者提出了解决方案，但直到 1992 年 S. J. Cox 和 M. L. Overton [1] 才使用广义梯度给出了完整的理论和数值解。其他与柱子相关的问题已在 S. J. Cox [1, 2] 和 S. J. Cox 与 C. M. McCarthy [1] 的一系列论文中重新探讨。这个问题也可以通过使用 Hadamard 半微分来解决（参见 M. C. Delfour 和 J.-P. Zolésio [1] 的章节）。本节给出的定理和显式公式可以直接应用于求取离散版本的 *Euler 屈曲载荷* 的 Hadamard 半微分，它只不过是一个取决于柱子形状参数的特征值。

本节关于参数化对称矩阵最小和最大特征值的半微分的专门化内容将在第 4 章第 2.2 节中给出。

### 5.1 关于参数的下确界的半微分

首先，我们介绍一个简单但重要的定理，它将用于求取下确界半微分的公式。通过与另一个属性（例如下确界关于参数的 Lipschitz 连续性）相结合，它得出了下确界更强的 Hadamard 半微分。

考虑函数

$G: [0, \tau] \times X \to \overline{\mathbb{R}}$ (5.1)

对于某些 \(\tau > 0\) 和 \(\mathbb{R}^n\) 的某个子集 \(X\)。对于 \([0, \tau]\) 中的每个 \(t\)，定义

$g(t) \stackrel{\text{def}}{=} \inf \{G(t, x) : x \in X\} \quad \text{and} \quad X(t) \stackrel{\text{def}}{=} \{x \in X : G(t, x) = g(t)\}$. (5.2)

目标是找到极限存在性和表征的条件

$dg(0) \stackrel{\text{def}}{=} \lim_{\substack{\searrow \\ t \searrow 0}} \frac{g(t) - g(0)}{t}$ (5.3)

当对于所有 \(t, 0 \le t \le \tau\)，\(X(t)\) 非空时。

当 \(X(t) = \{x'\}\) 是单子集，\(0 \le t \le \tau\)，并且 \(x\) 的半导数

```
\(\dot{x} = \lim_{\tau \downarrow 0} \frac{x' - x^0}{\tau}\) (5.4)
```

已知时，在函数 \(G(t, x)\) 关于 \(t\) 和 \(x\) 具有一定可微性的条件下，很容易得到 \(dg(0)\)。但当 \(x\) 不易获得或集合 \(X(t)\) 不是单子集时，这种直接方法会失效或变得非常复杂。在本节中，我们提出一个给出 \(dg(0)\) 显式表达式的定理。其独创性在于，\(x'\) 的可微性被替换为集合值函数 \(X(t)\) 的序列半连续性假设以及函数 \(G(t, x)\) 关于参数 \(t\) 的偏导数的半连续性假设。换句话说，这种技术不需要了解关于 \(t\) 的最小化元素 \(x'\) 的导数。

### **定理 5.1.** 设 \(X\) 是 \(\mathbb{R}^n\) 的非空子集，设 \(\tau > 0\)，并设 \(G: [0, \tau] \times X \to \mathbb{R}\)。假设满足以下条件：

- (H1) 对于所有 \(t, 0 \le t < \tau, X(t) \neq \varnothing\);

- (H2) 在每个属于 \(\bigcup_{t \in ]0, \tau]} X(t)\) 的 \(x\) 处，
  \[
  \left\{\begin{array}{ c }
  \partial_t G(t, x) \stackrel{\text{def}}{=} \lim_{s \to 0} \frac{G(s, x) - G(t, x)}{s} \text{ 在每个 } t, 0 < t < \tau \text{ 处存在}, \\
  \partial_t G(0, x) \stackrel{\text{def}}{=} \lim_{s \downarrow 0} \frac{G(s, x) - G(0, x)}{s} \text{ 存在};
  \end{array}\right.
  \]

- (H3) 对于任何序列 \(\{t_n\} \subset ]0, \tau[\)，\(t_n \to t_0 = 0\)，存在 \(x^0 \in X(0)\) 和一个子序列 \(\{t_{n_k}\}\)，对于该子序列存在 \(x_{n_k} \in X(t_{n_k})\) 使得
  - (i) \(x_{n_k} \to x^0\) 且
  - (ii) \(\liminf_{k \to \infty} \partial_t G(t, x_{n_k}) \ge \partial_t G(0, x^0)\);

- (H4) 在每个属于 \(X(0)\) 的 \(x\) 处，
  \[
  \limsup_{t \searrow 0} \partial_t G(t, x) \le \partial_t G(0, x).
  \]

那么存在 \(x^0 \in X(0)\) 使得

```
\( dg(0) = \lim_{t \searrow 0} \frac{g(t) - g(0)}{t} = \inf_{x \in X(0)} \partial_t G(0, x) = \partial_t G(0, x^0). \) (5.5)
```

当 \(X(0)\) 是单子集 \(\{x_0\}\) 时，\(dg(0) = \partial_t G(0, x_0)\)。

### **注释 5.1.**

在文献中，条件 (H3)(i) 被称为集合值函数的序列半连续性。它可以用上 Painlevé–Kuratowski 极限的概念以更优美的方式表达：给定一个序列 \(\{t_n\}\)，使得当 \(n \to \infty\) 时 \(t_n \searrow 0\)，

```
\(\text{Lim sup}_{t_n \searrow 0} X(t_n) \stackrel{\text{def}}{=} \left\{ x \in X : \liminf_{t_n \searrow 0} d_{X(t_n)}(x) = 0 \right\}\) (5.6)
```

