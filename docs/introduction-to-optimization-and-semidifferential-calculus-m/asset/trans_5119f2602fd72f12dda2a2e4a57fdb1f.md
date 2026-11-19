

## 4.3 域边界点处的下哈达马德半微分

第 4.2 节较为完整地阐述了凸函数 \( f \) 在其定义域 \( \text{dom } f \) 内部点的性质。然而，对于极小值问题，极小值点很可能出现在包含于 \( \text{dom } f \) 的边界 \( \partial(\text{dom } f) \) 的某一部分上，在该部分上半微分 \( df(x; v) \) 不存在（参见第 2 章第 9.1 示例，其中极小值点 \( (0, 0) \in \text{dom } f \cap \partial(\text{dom } f) \)）。

当 \( \text{int}(\text{dom } f) = \emptyset \) 时，第 4.2 节中得到的凸函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 的性质，可通过将函数 \( f \) 视为在 \( \text{aff}(\text{dom } f) \) 上而非在 \( \mathbb{R}^n \) 上的函数，自然地从 \( \mathbb{R}^n \) 中 \( \text{dom } f \) 的内部点扩展到 \( \text{aff}(\text{dom } f) \) 中 \( \text{dom } f \) 的相对内部点 \( \text{ri}(\text{dom } f) \)。回顾，根据第 2 章第 8.2 节（定义 8.2 和引理 8.2），我们可以与 \( f \) 关联如下函数

$$
y \mapsto f_x(y) \stackrel{\text{def}}{=} f(y+x) - f(x) : S(\text{dom } f) \to \mathbb{R} \tag{4.23}
$$

该函数是凸的，其定义域为 \( \text{dom } f_x = \text{dom } f - x \)，其中 \( S(\text{dom } f) = \text{aff}(\text{dom } f) - x \) 是与 \( \text{aff}(\text{dom } f) \) 关联的线性子空间。若 \( \text{dom } f \neq \emptyset \) 不是单点集，则 \( \text{ri}(\text{dom } f) \) 是仿射子空间 \( \text{aff}(\text{dom } f) \) 中的凸开集，前述结果可直接推广至该情形。我们摘录几个性质。

### 定理 4.9.

设 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 为一个定义域 \( \text{dom } f \neq \emptyset\) 且不是单点集的凸函数。

- (i) 对于每个 \( x \in \text{ri}(\text{dom } f) \),

$$
\liminf_{y \to x} f(y) = \lim_{y \in \text{dom } f \to x} f(y) = f(x). \tag{4.24}
$$

- (ii) 对于每个 \( x \in \text{ri}(\text{dom } f) \)，\( df(x; v) \) 在所有方向 \( v \in S(\text{dom } f) \) 中都存在，且

$$
\forall v \in S(\text{dom } f), \quad df(x; v) + df(x; -v) \ge 0 \tag{4.25}
$$

$$
\forall x, y \in \text{ri}(\text{dom } f), \quad f(y) \ge f(x) + df(x; y - x). \tag{4.26}
$$

函数

$$
v \mapsto df(x; v) : S(\text{dom } f) \to \mathbb{R} \tag{4.27}
$$

是正齐次的、凸的、次可加的和利普希茨的。

尽管此结果有趣，极小值点仍可能出现在边界 \( \partial(\text{dom } f) \) 上而非相对内部 \( \text{ri}(\text{dom } f) \) 上。此外，最好避免在子空间 \( S(\text{dom } f) \) 中处理相对内部和方向。

为绕过良好半微分 \( df_H(x; v) \) 略显过于严格（因为它在 \( \text{dom } f \) 的边界点处不存在）这一事实，我们转而采用下半概念 \( d_f f(x; v) \)，它更适合我们的目的，因为作为下极限，它在每个点 \( x \in \text{dom } f \) 处总是存在，且可以是有限或无限的。这可以通过计算第 2 章第 9.1 示例中函数在 \( \text{dom } f \cap \partial(\text{dom } f) \) 的点 (0,0) 处的 \( d_f f((0,0); (x,y)) \) 很容易看出，此时 \( d_H f((0,0); (x,y)) \) 不存在，但对于所有 \( (x,y) \in \text{dom } f \)，\( d_H f((0,0); (x,y)) = 0 \)。

下一个定理推广了定理 4.1 的重要性质 (4.1)。

### 定理 4.10.

设 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 为凸函数，\( \text{dom } f \neq \emptyset \)。

- (i) 对于每个 \( x \in \text{dom } f \)，\( \forall y \in \mathbb{R}^n, d_H f(x; y - x) \le f(y) - f(x) \) (4.28)

除非 \( \text{dom } f = \{x\} \) 且 \( y = x \)，此时 \( d_H f(x; 0) = +\infty > 0 \)。

- (ii) 对于每个 \( x \in \text{ri}(\text{dom } f) \) 和所有 \( v \in S(\text{dom } f) \),

$$
d_H f(x; v) = \lim_{\substack{t \downarrow 0 \\ w \in S(\text{dom } f) \to v}} \frac{f(x + tw) - f(x)}{t} \tag{4.29}
$$

是有限的。

证明。(i) 对于 \( y \in \mathbb{R}^n, 0 < t < 1 \) 和 \( z \neq y \)，根据 \( f \) 的凸性，

$$
\frac{f(x + t(z - x)) - f(x)}{t} \le f(z) - f(x).
$$

若 \( y = x \)，则 \( \|x + t(z - x)) - x\| = \|t(z - x)\| > 0 \)；若 \( y \neq x \)，则 \( (x + t(z - x)) - x\| \ge t\|y - x\| - t\|z - y\| \)，当 \( z \to y \) 时该表达式严格大于零。因此，当 \( t \to 0 \) 且 \( z \to y \) 时，\( x + t(z - x) \neq x \) 且

$$
d_H f(x; y - x) = \liminf_{\substack{t \downarrow 0 \\ z \to y, z \to x}} \frac{f(x + t(z - x)) - f(x)}{t} \le \liminf_{z \to y} f(z) - f(x).
$$

根据第 2 章第 7.2 引理，\( \liminf_{z \to y} f(z) \le f(y) \)，除非 \( \text{dom } f = \{x\} \) 且 \( y = x \)。

- (ii) 由前一节得出，当 \( f \) 限制在 \( \text{aff}(\text{dom } f) \) 上时。

## 4.4 半凸函数与哈达马德半可微性

为了使本书与当前的现代研究保持一致，我们通过引入半凹函数来完善本节关于凸性的内容，半凹函数在汉密尔顿-雅可比方程的研究和最优控制问题中起着关键作用（例如，参见 P. CANNARSA 和 C. SINESTRARI 的书 [1]）。与凹性概念的情况一样，若 \(-f\) 是半凹的，则函数是半凹的，反之亦然。结果表明，半凸函数是哈达马德半可微的。此外，半凸函数的哈达马德半可微性与第 3.5 节简要介绍的广义方向导数 (3.38) 一致。

以最简单的形式，函数 \( f : \mathbb{R}^n \to \mathbb{R} \) 在 \( \mathbb{R}^n \) 的凸子集 \( U \) 上是半凸的，如果存在常数 \( c > 0 \) 使得 \( f(x + c\|x\|^2 \) 在 \( U \) 上是凸的。这意味着，对于所有 \( x, y \in U \) 和所有 \( \lambda \in [0, 1] \),

$$
f(\lambda x + (1 - \lambda)y) - \lambda f(x) - (1 - \lambda)f(y) \le \lambda(1 - \lambda)c\|x - y\|^2. \tag{4.30}
$$

若 \( f \) 在 \( \mathbb{R}^n \) 上连续且半凸，则函数

$$
f_c(x) \stackrel{\text{def}}{=} f(x) + c\|x\|^2 \tag{4.31}
$$

在 \( \mathbb{R}^n \) 上是凸且连续的。因此 \( f(x) = f_c(x) - c\|x\|^2 \) 是两个凸连续函数的差。特别是，\( f \) 在所有点 \( x \) 和所有方向 \( v \) 上都是哈达马德半可微的：

$$
d_H f(x; v) = d_H f_c(x; v) - 2c \cdot x \cdot v.
$$

当 \( U \) 不一定是凸集时，我们说 \( f : \mathbb{R}^n \to \mathbb{R} \) 在 \( U \) 上是 *局部半凸* 的，如果存在常数 \( c > 0 \) 使得 \( f(x) + c\|x\|^2 \) 在 \( U \) 的所有凸子集 \( V \) 上都是凸的，如定义 4.2 所述。*半凹性* 和 *局部半凹性* 是通过在半凸性和局部半凸性的定义中将 \( f \) 替换为 \(-f\) 得到的。与半凸情况一样，半凹函数也是两个凸函数的差。

上述定义可以以多种方式削弱以适应特定目的。例如，范数的平方可以替换为范数：\( f \) 在凸集 \( U \) 上是半凸的，如果存在常数 \( c > 0 \) 使得 \( f(x) + c\|x\| \) 在 \( U \) 上是凸的。我们得到一个与 (4.30) 类似的不等式：

$$
\begin{aligned}
f(\lambda x + (1-\lambda)y) - \lambda f(x) - (1-\lambda)f(y)
&\le c [\lambda\|x\| + (1-\lambda)\|y\|] - \|\lambda x + (1-\lambda)y\| \\
&\le c [\lambda(\|x\| - \|\lambda x + (1-\lambda)y\|) + (1-\lambda)(\|y\| - \|\lambda x + (1-\lambda)y\|)] \\
&\le c [\lambda\|x\| - \|\lambda x + (1-\lambda)y\|] + (1-\lambda)\|y\| - \|\lambda x + (1-\lambda)y\|] \\
&\le 2\lambda(1-\lambda)c \|x - y\|.
\end{aligned}
$$

若 \( f \) 在 \( \mathbb{R}^n \) 上连续且半凸，则函数

$$
f_c(x) \stackrel{\text{def}}{=} f(x) + c\|x\| \tag{4.32}
$$

在 \( \mathbb{R}^n \) 上是凸且连续的。因此 \( f(x) = f_c(x) - c\|x\| \) 又是两个凸连续函数的差。特别是，\( f \) 在所有点 \( x \) 和所有方向 \( v \) 上都是哈达马德半可微的，

$$
d_H f(x; v) = d_H f_c(x; v) - d_H n(x; v), \text{ where } n(x) \stackrel{\text{def}}{=} \|x\|,
$$

因为范数是哈达马德半可微的。

半凸函数的定义在文献中已被推广如下（例如，参见 P. CANNARSA 和 C. SINESTRARI [1]）。

### 定义 4.3.

设 \( f : \mathbb{R}^n \to \overline{\mathbb{R}} \) 和 \( U \subset \mathbb{R}^n \)。

- (i) \( f \) 在 \( U \) 上是半凸的，如果存在一个非递减函数\(^{53} \omega : \mathbb{R}_+ \to \mathbb{R}_+ \)，使得当 \( \rho \to 0 \) 时 \( o(\rho) \to 0\) 且

\(^{53}\) P. CANNARSA 和 C. SINESTRARI [1] 定义中额外要求 \( \omega : \mathbb{R}_+ \to \mathbb{R}_+ \) 上半连续的条件已被舍弃，因为它是多余的。如果出于某种原因该属性变得必要，只需用其通常的正则化替换 \( \omega \)

$$
\text{cl usc } \omega(x) \stackrel{\text{def}}{=} \inf_{\substack{y \to x \\ \omega(y) \le \omega(x) \\ \omega \text{ usc on } \mathbb{R}_+}} \tag{4.33}
$$

（参见第 2 章定义 4.3(ii)）。它保留了非递减性、在 0 处的连续性以及 \( \omega \) 的半凸性质 (4.34)，因为根据定义，\( \omega \le \text{cl usc } \omega \)。

