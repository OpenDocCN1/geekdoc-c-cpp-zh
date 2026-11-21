

由柯西-施瓦茨不等式对范数 \(N_A(x) = Ax \cdot x\) 所保证的正性：\(|Ay^{(k-1)} \cdot e^{(k)}| \le N_A(y^{(k-1)})N_A(e^{(k)})\)。由此我们推导出如下估计

\[
\varepsilon^{(k+1)} \le \varepsilon^{(k)} - \frac{1}{2} \frac{|e^{(k)} \cdot e^{(k)}|^2}{Ae^{(k)} \cdot e^{(k)}}
\le \varepsilon^{(k)} - \frac{1}{2} \frac{A^{-1}e^{(k)} \cdot e^{(k)} (e^{(k)} \cdot e^{(k)})^2}{A^{-1}e^{(k)} \cdot e^{(k)} Ae^{(k)} \cdot e^{(k)}}
\le \varepsilon^{(k)} \left( 1 - \frac{(e^{(k)} \cdot e^{(k)})^2}{A^{-1}e^{(k)} \cdot e^{(k)} Ae^{(k)} \cdot e^{(k)}} \right).
\]

我们用 \(\underline{\lambda}, \bar{\lambda} > 0\) 表示 \(A\) 的极端特征值。我们回顾一下

\[
\underline{\lambda}|e^{(k)}|^2 \le Ae^{(k)} \cdot e^{(k)} \le \bar{\lambda}|e^{(k)}|^2 \quad \text{and} \quad \frac{1}{\bar{\lambda}}|e^{(k)}|^2 \le A^{-1}e^{(k)} \cdot e^{(k)} \le \frac{1}{\underline{\lambda}}|e^{(k)}|^2.
\]

由此我们得出

\[
\varepsilon^{(k+1)} \le \varepsilon^{(k)}(1 - \underline{\lambda}/\bar{\lambda}).
\]

这一关系证明了算法的收敛性；当比值 \(\underline{\lambda}/\bar{\lambda}\) 越接近 1 时，算法收敛越快，即当矩阵 \(A\) 条件良好时。

## 附录 2

### 数值积分

在实践中，我们很少知道如何显式计算

\[
I[f] = \int_a^b f(t) \, dt
\]

给定定义在 \([a, b]\) 上的“任意”函数 \(f\)，其中 \(a, b\) 为两个固定整数。我们希望从对函数 \(f\) 在若干点 \(a = \xi_1 < \xi_2 < ... < \xi_n < \xi_{n+1} = b\) 上的求值出发，定义 \(I[f]\) 的一个近似。我们期望使用的点越多，近似效果越好。作为近似表达式，我们可以使用如下形式的公式

\[
I_n[f] = \sum_{j=1}^{n+1} \omega_j f(\xi_j)
\]

[A2.1]

因此我们寻求权重 \(\omega_1, ..., \omega_{n+1}\)，使得 \(\lim_{n \to \infty} I_n[f] = I[f]\)。

最简单的例子由*矩形公式*给出，它实际上构成了黎曼积分定义的基础：

\[
I_n^{\text{Rect}}[f] = \sum_{j=1}^n f(\xi_j)(\xi_{j+1} - \xi_j).
\]

换句话说，若 \(j \in \{1, ..., n\}\)，则 \(\omega_j = \xi_{j+1} - \xi_j\)，且 \(\omega_{n+1} = 0\)。

**定理 A2.1** – 令 \(h_n = \max \{ \xi_{j+1} - \xi_j, j \in \{1, ..., n\} \}\)。我们假设 \(\lim_{n \to \infty} h_n = 0\)。因此，对于所有连续函数 \(f\)，我们有 \(\lim_{n \to \infty} I_n^{\text{Rect}}[f] = I[f]\)。此外，如果 \(f\) 是 \(C^1\) 类函数，则实际上有不等式 \(|I[f] - I_n^{\text{Rect}}[f]| \le (b - a) \|f'\|_\infty h_n\)。

证明.- 我们必须计算

\[
|I[f] - I_n^{\text{Rect}}[f]| = \left| \sum_{j=1}^n \int_{\xi_j}^{\xi_{j+1}} (f(y) - f(\xi_j)) \, dy \right|.
\]

由于 \(f\) 是连续的，它在紧集 \([a, b]\) 上一致连续：对于所有 \(\epsilon > 0\)，存在 \(\eta(\epsilon) > 0\)，使得如果 \(\xi, \zeta\) 是 \([a, b]\) 的两个点且满足 \(|\xi - \zeta| \le \eta(\epsilon)\)，则 \(|f(\xi) - f(\zeta)| \le \epsilon\)。现在，我们大概可以找到 \(N(\epsilon)\)，使得如果 \(n \ge N(\epsilon)\)，则 \(h_n \le \eta(\epsilon)\)。由于 \(0 < \xi_{j+1} - \xi_j < h_n\)，由此我们推断出，对于所有 \(y \in [\xi_j, \xi_{j+1}]\)，当 \(n \ge N(\epsilon)\) 时，有 \(|f(y) - f(\xi_j)| \le \epsilon\)。因此，我们得到

\[
|I[f] - I_n^{\text{Rect}}[f]| \le \sum_{j=1}^n \epsilon(\xi_{j+1} - \xi_j) = (b - a)\epsilon
\]

当 \(n \ge N(\epsilon)\) 时。

当 \(f\) 是 \(C^1\) 类函数时，其导函数是连续的，因此在紧集 \([a, b]\) 上有界，我们得到

\[
|f(y) - f(\xi_j)| = \left| \int_{\xi_j}^y f'(z) \, dz \right| \le \|f'\|_\infty |y - \xi_j| \le \|f'\|_\infty h_n.
\]

由此可得

\[
|I[f] - I_n^{\text{Rect}}[f]| \le \|f'\|_\infty h_n \sum_{j=1}^n \int_{\xi_j}^{\xi_{j+1}} dy = (b - a) \|f'\|_\infty h_n.
\]

**注释 A2.1** – 矩形公式是显式欧拉方案设计的基础。如果我们使用“右端点”矩形公式 \(I_n^{\text{Rect,dr}}[f] = \sum_{j=1}^n f(\xi_{j+1})(\xi_{j+1} - \xi_j)\)，也会得到相同的结果，该公式出现在隐式欧拉方案中。

我们提出一种性质相同但略有不同的近似，首先引入点 \(a = \xi_{1/2} < \xi_{3/2} < ... < \xi_{n-1/2} < \xi_{n+1/2} = b\)。然后，对于 \(j \in \{1, ..., n\}\)，我们设

\[
\xi_j = \frac{\xi_{j+1/2} + \xi_{j-1/2}}{2} , \quad \bar{h}_j = \xi_{j+1/2} - \xi_{j-1/2} , \quad \omega_j = \bar{h}_j ,
\]

\[
I_n^{\text{PM}}[f] = \sum_{j=1}^n \omega_j f(\xi_j) .
\]

这称为*中点*公式。这些复杂的符号仅仅意味着我们用 \(\bar{h}_j f(\xi_j)\) 来近似 \(f\) 在 \([\xi_{j-1/2}, \xi_{j+1/2}]\) 上的积分。该公式给出了更精确的近似（假设 \(f\) 具有更强的正则性）。

**定理 A2.2** – 令 \(h_n = \max \{ \bar{h}_j, j \in \{1, ..., n\} \}\)。因此，存在一个与 \(n\) 无关的常数 \(C\)，使得对于所有 \(C^2\) 类函数 \(f\)，我们有不等式 \(|I[f] - I_n^{\text{PM}}[f]| \le C ||f''||_\infty h_n^2\)。

**证明** – 我们再次将待评估的差写成求和形式

\[
I[f] - I_n^{\text{PM}}[f] = \sum_{j=1}^n \int_{\xi_{j-1/2}}^{\xi_{j+1/2}} (f(y) - f(\xi_j)) \, dy.
\]

我们使用泰勒公式

\[
f(y) - f(\xi_j) = f'(\xi_j)(y - \xi_j) + \int_0^1 (1-t) f''(\xi_j + t(y - \xi_j)) (y - \xi_j)^2 \, dt.
\]

现在，我们有

\[
\int_{\xi_{j-1/2}}^{\xi_{j+1/2}} f'(\xi_j)(y - \xi_j) \, dy = f'(\xi_j) \int_{\xi_j - \bar{h}_j/2}^{\xi_j + \bar{h}_j/2} (y - \xi_j) \, dy = 0.
\]

此外，\(f''\) 在 \([a, b]\) 上有界。因此我们得到

\[
|I[f] - I_n^{\text{PM}}[f]| \le \sum_{j=1}^n \int_{\xi_{j-1/2}}^{\xi_{j+1/2}} \left( h_n^2 ||f''||_\infty \int_0^1 (1-t) \, dt \right) dy \le \frac{b-a}{2} h_n^2 ||f''||_\infty . \square
\]

更一般地，我们考虑一个划分 \(a = \xi_1 < \xi_2 < ... < \xi_n < \xi_{n+1} = b\)。步长 \(h = \max \{ \xi_{j+1} - \xi_j, j \in \{1, ..., n\} \}\) 衡量该划分的精细程度，我们将其与某个数值积分公式 \(\mathscr{I}_n[f]\) 关联起来。上面讨论的例子（其中 \(\mathscr{I}_h\) 采用特殊形式 [A2.1]）引出了以下概念，用于量化近似的质量。

**定义 A2.1** – 我们说数值积分公式 \(\mathscr{I}_h\) 是 \(p\) 阶的，如果存在常数 \(C\)，使得对于所有 \(C^p\) 类函数 \(f\)，我们有 \(|I[f] - \mathscr{I}_h[f]| \le C \max_{x \in [\dots]} ||f^{(p)}||_\infty h^p\)。

因此，矩形法是一阶的，中点法是二阶的。为了分析更一般的数值积分方法，我们将待评估的积分在划分的区间上分解

\[
\int_a^b f(x) \, dx = \sum_{j=1}^n \int_{\xi_j}^{\xi_{j+1}} f(x) \, dx = \sum_{j=1}^n (\xi_{j+1} - \xi_j) \int_0^1 f(\xi_j + \tau(\xi_{j+1} - \xi_j)) \, d\tau .
\]

[A2.2]

因此，问题归结为近似 \([0, 1]\) 上 \(\tau \mapsto f(\xi_j + \tau(\xi_{j+1} - \xi_j))\) 的积分。为此，假设我们有一个针对函数 \(g : [0, 1] \to \mathbb{R}\) 定义的 [A2.1] 类型方法：

\[
I_M(g) = \sum_{m=1}^M \omega_m g(\tau_m).
\]

[A2.3]

因此，我们用以下公式近似 \(\int_a^b f(x) dx\)：

\[
\mathscr{S}_h[f] = \sum_{j=1}^n (\xi_{j+1} - \xi_j) \sum_{m=1}^M \omega_m f(\xi_j + \tau_m(\xi_{j+1} - \xi_j)).
\]

[A2.4]

因此，数值积分方法不仅涉及划分点 \(\xi_1, \dots, \xi_{n+1}\)，还涉及形式为 \(\xi_j + \tau_m(\xi_{j+1} - \xi_j)\) 的中间点。

显然，我们不需要数值积分方法来计算多项式函数的积分。尽管如此，我们将看到可以将数值积分方法的近似阶与其对多项式的行为联系起来。

**定义 A2.2** – 我们说一个数值积分公式是 \(\mathbb{P}_r-\)精确的，如果对于所有次数小于或等于 \(r\) 的多项式 \(P\)，我们有 \(\mathscr{S}_h(P) = 0\)。

我们很容易发现，矩形法是 \(\mathbb{P}_0-\)精确的（对常数精确），中点法是 \(\mathbb{P}_1-\)精确的（对线性函数精确）。以下陈述给出了确定数值积分方法阶数的实用标准。

**定理 A2.3** – 如果积分公式 [A2.3] 是 \(\mathbb{P}_r-\)精确的，那么积分公式 [A2.4] 是 \(r+1\) 阶的。

**证明 -** 得益于关系 [A2.2]，我们首先注意到

\[
I[f] - \mathscr{S}_h[f] = \sum_{j=1}^n (\xi_{j+1} - \xi_j) \left( \int_0^1 f(\xi_j + \tau h_{j+1/2}) d\tau - \sum_{m=1}^M \omega_m f(\xi_j + \tau_m h_{j+1/2}) \right).

