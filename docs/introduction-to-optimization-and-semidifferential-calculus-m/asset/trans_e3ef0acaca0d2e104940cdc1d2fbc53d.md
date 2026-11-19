

等式（3.1）的独特含义即是如此。无论自变量作为另外两个变量的函数如何表达，等式（3.2）都成立，t被消去。微分符号的无价优势正在于无需指定我们视为自变量的变量是什么。16

这段引文赋予微分概念以精确含义。考虑辅助实变量t的向量函数

$$
t \mapsto h(t) \stackrel{\text{def}}{=} (x(t), y(t)) : \mathbb{R} \to \mathbb{R}^2 \quad (3.3)
$$

以及f和h的复合函数g

$$
t \mapsto g(t) \stackrel{\text{def}}{=} f(h(t)) = f(x(t), y(t)) : \mathbb{R} \to \mathbb{R}.
$$

向量函数$h(t) = (x(t), y(t))$将t作为参数，在$\mathbb{R}^2$中定义了一条路径或轨迹。假设（不失一般性）$h(0) = (x, y)$，则轨迹经过点$(x(0), y(0)) = (x, y)$，该点处的切向量为$(x'(0), y'(0))$。在$(x, y)$处的微分存在，当且仅当存在一个线性映射$L : \mathbb{R}^2 \to \mathbb{R}$，使得对于所有经过$(x, y)$的路径$h$，都有$g'(0) = L(h'(0))$。请注意，映射$L$依赖于$(x, y)$，但与路径$h$的选择无关。这就是我们所说的几何观点。它可以很容易地推广到在流形上定义的函数，方法是选择位于该流形上的路径。

如果将路径限制为经过$(x, y)$的直线，则在$(x, y)$处沿方向$(v, w)$得到较弱的方向导数概念，其方法是选择形式为

$$
t \mapsto h(t) \stackrel{\text{def}}{=} (x + tv, y + tw) : \mathbb{R} \to \mathbb{R}^2 \quad (3.4)
$$

的路径，从而得到$t \to g(t) = f(h(t)) = f(x + tv, y + tw) : \mathbb{R} \to \mathbb{R}$。此时等式（3.2）变为

$$
\frac{dg}{dt}(0) = \frac{d(f \circ h)}{dt}(0) = \frac{\partial f}{\partial x}(h(0))v + \frac{\partial f}{\partial y}(h(0))w = \begin{bmatrix} \frac{\partial f}{\partial x}(h(0)) \\ \frac{\partial f}{\partial y}(h(0)) \end{bmatrix} \cdot \begin{bmatrix} v \\ w \end{bmatrix}.
$$

令$L(v, w)$表示该恒等式的右边，并注意它是一个标量积。因此，函数$L : \mathbb{R}^2 \to \mathbb{R}$关于方向$(v, w)$是线性的：对于所有$\alpha, \beta \in \mathbb{R}$以及所有$(v_1, w_1), (v_2, w_2) \in \mathbb{R}^2$，

$$
L(\alpha v_1 + \beta v_2, \alpha w_1 + \beta w_2) = \alpha L(v_1, w_1) + \beta L(v_2, w_2).
$$

从阿达马的引文中保留两个要点：(a) 恒等式（3.2）必须对所有路径$h(t) = (x(t), y(t))$成立，而不仅仅是沿直线；(b) 微分必须关于切向量$h'(0) = (x'(0), y'(0))$是线性的。

我们现在给出两个例子来说明这些考虑。

### 示例 3.1.

令$f(x, y) = x^2 + 2y^2$。很容易验证

$$
\frac{dg}{dt}(0) = 2x x'(0) + 4y y'(0) = \begin{bmatrix} 2x \end{bmatrix} \cdot \begin{bmatrix} x'(0) \\ y'(0) \end{bmatrix}
$$

对于所有由（3.3）给出且满足$h(0) = (x, y)$的路径$h(t) = (x(t), y(t))$均成立。$\square$

### 示例 3.2.

令

$$
f(x, y) \stackrel{\text{def}}{=} \frac{x^3}{x^2 + y^2}, \text{ if } (x, y) \neq (0, 0), \quad f(0, 0) \stackrel{\text{def}}{=} 0. \quad (3.5)
$$

函数$f$在平面上的每一点（包括$(0,0)$）处都是连续的，并且对于所有由（3.3）给出且满足$h(0) = (x, y)$的路径$h$，我们有

$$
\frac{dg}{dt}(0) = \frac{x'(0)^3}{x'(0)^2 + y'(0)^2}.
$$

将路径特化为通过$(x, y) = (0, 0)$沿方向$(v, w)$的直线，

$$
t \mapsto h(t) \stackrel{\text{def}}{=} (tv, tw): \mathbb{R} \to \mathbb{R}^2,
$$

考虑复合函数

$$
g(t) \stackrel{\text{def}}{=} f(h(t)) = \frac{(tv)^3}{(tv)^2 + (tw)^2} = t^2 \frac{v^3}{v^2 + w^2} \Rightarrow \frac{dg}{dt}(0) = \frac{v^3}{v^2 + w^2}.
$$

请注意，映射$(v, w) \mapsto L(v, w) = g'(0): \mathbb{R}^2 \to \mathbb{R}$是定义明确的，并且与路径的选择无关，但它在$(v, w)$中不是线性的。尽管偏导数

$$
\frac{\partial f}{\partial x}(0,0) = 1 \quad \text{and} \quad \frac{\partial f}{\partial y}(0,0) = 0
$$

存在，我们仍得到这一结果。因此，我们本应期望恒等式（3.2）

$$
\frac{dg}{dt}(0) = \begin{bmatrix} \frac{\partial f}{\partial x}(0,0) \\ \frac{\partial f}{\partial y}(0,0) \end{bmatrix} \cdot \begin{bmatrix} \frac{dx}{dt}(0) \\ \frac{dy}{dt}(0) \end{bmatrix} = \begin{bmatrix} \frac{\partial f}{\partial x}(0,0) \\ \frac{\partial f}{\partial y}(0,0) \end{bmatrix} \cdot \begin{bmatrix} v \\ w \end{bmatrix} = \begin{bmatrix} 1 \\ 0 \end{bmatrix} \cdot \begin{bmatrix} v \\ w \end{bmatrix} = v \neq \frac{v^3}{v^2 + w^2}
$$

在$w \neq 0$且$v \neq 0$时成立。然而，缺失的只是线性性质。$\square$

第二个例子清楚地说明，在大于一的维度中使用微分概念，并不总能得到一维导数和高维梯度的等价物。习惯上说第二个例子中的函数在$(x, y)$处不可微，即使存在与通过$(x, y)$的路径无关的微分。因此，有必要仔细审视微分概念，并确定在保持微积分基本要素的前提下，它可以放宽到何种程度。

## 3.2 半微分、微分、梯度与偏导数

本节所采用的优先方法是变分法中的第一变分法，与前一节的几何方法相对。我们从半微分和微分的概念开始。然后，我们将在下一节将它们与前一节的几何微分概念联系起来。在该语境下将出现几位名字：卡尔·魏尔斯特拉斯（Karl Weierstrass，1815–1897），他很可能是第一个给出多元函数微分正确定义的人；奥托·施托尔茨（Otto Stolz，1842–1905）；詹姆斯·皮尔庞特（James Pierpont，1866–1938）；威廉·亨利·杨（William Henry Young，1863–1942）；雅克·阿达马（Jacques Hadamard，1865–1963）；莫里斯·弗雷歇（Maurice Fréchet，1873–1973）；勒内·加托（René Gateaux，1889–1914）；以及保罗·列维（Paul Lévy，1886–1971），他在加托去世后，于第一次世界大战（1914–1918）初期出版了加托的著作。

### 3.2.1 定义

令$f : \mathbb{R}^n \to \mathbb{R}$。从一点$x$和一个方向$^{18} v \in \mathbb{R}^n$出发，我们可以考虑变量$t$的新实值函数

$$
t \mapsto g(t) \stackrel{\text{def}}{=} f(x + tv) : \mathbb{R} \to \mathbb{R} \quad (3.6)
$$

关于实变量$t$，从而回到第2节的框架和条件。然而，还需要一些更强的定义，这些定义将涉及$f$对$t$和$v$两者的变化。

### 定义 3.1.

令$f : \mathbb{R}^n \to \mathbb{R}$，$x \in \mathbb{R}^n$，且令$v \in \mathbb{R}^n$为一个方向。

(i) 如果下述极限存在，则称$f$在点$x$处沿方向$v$半可微：

$$
\lim_{t \searrow 0^+} \frac{f(x+tv) - f(x)}{t}. \quad (3.7)
$$

当极限（3.7）存在时，将其记作$df(x; v)$。根据定义，我们得到$df(x; 0) = 0$以及正齐次性

$$
\forall \alpha \ge 0, \quad df(x; \alpha v) \text{ 存在且 } df(x; \alpha v) = \alpha df(x; v).
$$

- 如果对于所有$v \in \mathbb{R}^n$，$df(x; v)$都存在，则称$f$在点$x$处半可微。
- 如果半微分$df(x; v)$在所有方向$v \in \mathbb{R}^n$中都存在，且映射

  $$
  v \mapsto df(x)(v) \stackrel{\text{def}}{=} df(x; v) : \mathbb{R}^n \to \mathbb{R} \quad (3.8)
  $$

  是线性$^{20}$。
- (ii) 如果下述极限存在，则称$f$在点$x$处沿方向$v$阿达马半可微$^{21}$：

  $$
  \lim_{t\to0^+, w\to v} \frac{f(x + tw) - f(x)}{t} \quad (3.9)
  $$

  当极限（3.9）存在时，将其记作$d_H f(x; v)$。根据定义，我们有$d_H f(x; v) = df(x; v)$。
- 如果对于所有$v \in \mathbb{R}^n$，$d_H f(x; v)$都存在，则称$f$在点$x$处阿达马半可微。
- 如果半微分$d_H f(x; v)$在所有方向$v \in \mathbb{R}^n$中都存在，且映射

  $$
  v \mapsto d_H f(x)(v) \stackrel{\text{def}}{=} d_H f(x; v) : \mathbb{R}^n \to \mathbb{R} \quad (3.10)
  $$

  则称$f$在点$x$处阿达马可微。根据定义，如果$d_H f(x; v)$存在，则$df(x; v)$存在且$d_H f(x; v) = df(x; v)$。然而，即使$df(x; 0)$总是存在且等于$0$，$d_H f(x; 0)$也不总是存在，如示例3.6（图3.5）所示。

### 注释 3.1.

在定义3.1中，检查当$w \to v$且$t \searrow 0$时极限的存在性，等价于使用所有收敛于$v$和$0$的序列$\{w_n\}$和$\{t_n > 0\}$。例如，$df(x; v)$存在，当且仅当存在$q \in \mathbb{R}$，使得对于所有序列$\{t_n > 0\}$，$t_n \to 0$，以及$\{w_n\}$，$w_n \to v$，

$$
\frac{f(x + t_n w_n) - f(x)}{t_n} \to q.
$$

### 示例 3.3.

考虑$\mathbb{R}^n$中$x$的范数$\|x\| = \sqrt{x \cdot x}$的平方$f(x) = \|x\|^2$。它在$\mathbb{R}^n$上是连续的。对于所有$w \to v$以及趋于$0$的$t > 0$，

