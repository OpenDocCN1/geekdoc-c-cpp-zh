

证明。假设 \(\text{argmin} f(U) \neq \emptyset\) 不是单点集。设 \(a_1\) 和 \(a_2\) 属于 \(U\) 是 \(f\) 在 \(U\) 上的两个极小点。由于 \(U\) 的凸性和 \(f\) 在 \(U\) 上的严格凸性，

\[ a = \frac{1}{2}(a_1 + a_2) \in U \Rightarrow f(a) < \frac{1}{2}f(a_1) + \frac{1}{2}f(a_2) = \inf_{x \in U} f(x). \]

这与下确界的定义矛盾。

### 例 7.3.

回到例 5.2 和例 5.9。设 \(U, \emptyset \neq U \subset \mathbb{R}^n\) 为凸闭集。给定 \(x \in \mathbb{R}^n\)，已经证明存在 \(\hat{x} \in U\) 使得

\[ d_U(x) \stackrel{\text{def}}{=} \inf_{y \in U} \|x - y\| = \|x - \hat{x}\|. \] (7.7)

为了建立这一点，我们考虑了极小化问题

\[ \inf_{y \in U} f(y), \quad f(y) \stackrel{\text{def}}{=} \|y - x\|^2. \]

函数 \(f\) 在 \(\mathbb{R}^n\) 上是严格凸且甚至强凸的，且 \(U\) 是凸集。根据定理 7.7，\(\Pi_U(x) = \text{argmin} f(U)\) 是单点集。\(x\) 在闭凸集 \(U\) 上的投影是唯一的，将其记为 \(p_U(x)\)。

从这个例子中，我们将得到以下严格分离定理。14

### 定理 7.8.

设 \(U, \emptyset \neq U \subset \mathbb{R}^n\) 为闭凸集。

- (i) \(x\) 在 \(U\) 上的投影 \(p_U(x)\) 是唯一的，且映射

\[ x \mapsto p_U(x): \mathbb{R}^n \to U \subset \mathbb{R}^n \] (7.8)

定义良好。

- (ii) 如果 \(x \notin U\)，则

\[ \forall y \in U, \quad -\frac{p_U(x) - x}{\|p_U(x) - x\|} \cdot x \ge -\frac{p_U(x) - x}{\|p_U(x) - x\|} \cdot y + \|p_U(x) - x\| \]

且单位法向量 \(n = -(p_U(x) - x)/\|p_U(x) - x\|\) 的超平面严格分离 \(x\) 和 \(U\)。

证明。(i) 设 \(x_1, x_2 \in U\) 且 \(\lambda \in [0, 1]\)。计算

\[ \begin{aligned} \|\lambda x_1 + (1-\lambda)x_2 - x\|^2 &= \|\lambda(x_1 - x) + (1-\lambda)(x_2 - x)\|^2 \\ &= \lambda \|x_1 - x\|^2 + \|(1-\lambda)(x_2 - x)\|^2 + 2\lambda(1-\lambda)(x_1 - x) \cdot (x_2 - x) \\ &= \lambda \|x_1 - x\|^2 + (1-\lambda)\|x_2 - x\|^2 \\ &= (\lambda^2 - \lambda)\|x_1 - x\|^2 + ((1-\lambda)^2 - (1-\lambda))\|x_2 - x\|^2 + 2\lambda(1-\lambda)(x_1 - x) \cdot (x_2 - x) \\ &= -\lambda(1 - \lambda)\|x_1 - x\|^2. \end{aligned} \]

14将集合用超平面分离的问题至少可以追溯到保罗·柯希伯格（Paul Kirchberger，1878–1945）在 1902 年的工作。将“分离超平面”替换为“分离球面”的问题最早由弗雷德里克·阿尔伯特·瓦伦丁（Frederick Albert Valentine）在 1964 年提出。S. R. Lay [1] 中关于柯希伯格型定理的章节非常精彩地涵盖了这一问题及相关主题，包括用直篱笆分隔静止的羊。

对于 \(\lambda \in ]0, 1[\) 且 \(x_1 \neq x_2\)，最后一行严格为正，函数 \(\|x\|^2\) 确实是严格凸的。通过设定 \(\lambda = 1/2\)，它也是强凸的：

\(\left\| \frac{x_1 + x_2}{2} - x \right\|^2 = \frac{1}{2} \|x_1 - x\|^2 + \frac{1}{2} \|x_2 - x\|^2 - \frac{1}{4} \|x_1 - x_2\|^2,\)

这对应于定义中选择 \(\delta = 1\)。

(ii) 根据部分 (i)，存在唯一的 \(\hat{x} \in U\) 使得对所有 \(y \in U\) 有 \(\|y - x\|^2 \ge \|\hat{x} - x\|^2\)。由于 \(U\) 是凸集，对所有 \(y\) 和 \(\varepsilon \in ]0, 1]\)，\(\varepsilon y + (1 - \varepsilon)\hat{x} \in U\)，且

\(\begin{aligned} \|\varepsilon y + (1 - \varepsilon)\hat{x} - x\|^2 - \|\hat{x} - x\|^2 \\ = \|\hat{x} - x + \varepsilon(y - \hat{x})\|^2 - \|\hat{x} - x\|^2 = 2\varepsilon (y - \hat{x}) \cdot (\hat{x} - x) + \varepsilon^2 \|y - \hat{x}\|^2 \\ \Rightarrow \frac{2\varepsilon (y - \hat{x}) \cdot (\hat{x} - x) + \varepsilon^2 \|y - \hat{x}\|^2}{2\varepsilon} \ge 0. \end{aligned}\)

当 \(\varepsilon\) 趋于 0 时取极限，

\(\forall y \in U, \quad (y - \hat{x}) \cdot (\hat{x} - x) \ge 0\)

或

\(\forall y \in U, \quad (y - x) \cdot (\hat{x} - x) - \|\hat{x} - x\|^2 \ge 0.\)

如果 \(x \notin U\)，则 \(\|\hat{x} - x\| > 0\)。因此我们可以选择 \(n = -(\hat{x} - x) / \|\hat{x} - x\|\),

\(\forall y \in U, \quad -(y - x) \cdot n - \|\hat{x} - x\| \ge 0 \Rightarrow \forall y \in U, \quad -n \cdot x \ge n \cdot y + \|\hat{x} - x\|\)

且单位法向量 \(n\) 的超平面严格分离 \(x\) 和 \(U\)。

## 8 线性和仿射子空间及相对内部

### 8.1 定义

首先回顾以下定义。

**定义 8.1.** (i) \(\mathbb{R}^n\) 的一个子集 \(S\) 是 \(\mathbb{R}^n\) 的 *线性子空间*，如果

\(\forall \alpha, \beta \in \mathbb{R}, \forall x, y \in S, \quad \alpha x + \beta y \in S.\)

(ii) \(\mathbb{R}^n\) 的一个子集 \(A\) 是 \(\mathbb{R}^n\) 的 *仿射子空间*，如果

\(\forall \alpha \in \mathbb{R}, \forall x, y \in A, \quad \alpha x + (1 - \alpha)y \in A.\)

\(\mathbb{R}^n\) 的线性子空间 \(S\) 是闭集且包含原点，因为 \(0 = x + (-1)x \in S\)。如果说 \(S\) 由 \(S\) 中在 \(\mathbb{R}^n\) 上线性无关的 \(k\) 个向量 \(v_1, v_2, \dots, v_k\) 生成，则称 \(S\) 的 *维数* 为 \(k\)；即，

\(\forall x \in S, \exists \text{ 唯一序列 } \alpha_1, \dots, \alpha_k \in \mathbb{R}, \quad x = \alpha_1 v_1 + \cdots + \alpha_k v_k.\)

\(\mathbb{R}^n\) 的子集 \(U\) 由 \(\mathbb{R}^n\) 的向量 \(a\) 平移定义为

\( U + a \stackrel{\text{def}}{=} \{x + a : x \in U\}.\) (8.3)

由于加法的交换律，我们也得到记法的交换性

\( a + U \stackrel{\text{def}}{=} \{a + x : x \in U\} = U + a \)
\( U - a \stackrel{\text{def}}{=} \{x - a : x \in U\} = \{-a + x : x \in U\} = -a + U. \)

\(\mathbb{R}^n\) 子集 \(U\) 的正交集为

\( U^\perp \stackrel{\text{def}}{=} \{y \in \mathbb{R}^n : y \cdot x = 0, \forall x \in U\}.\) (8.4)

它是 \(\mathbb{R}^n\) 的一个线性（闭）子空间。当 \(U = S\)，其中 \(S\) 是 \(\mathbb{R}^n\) 的线性子空间时，我们说 \(S^\perp\) 是 \(S\) 的正交补。

仿射子空间是唯一线性子空间的平移。

### 定理 8.1. (i) 给定 \(\mathbb{R}^n\) 的一个仿射子空间 \(A\)，存在 \(\mathbb{R}^n\) 的唯一线性子空间 \(S\) 使得

\( \forall a \in A, \quad A = a + S. \)

特别是，\(A\) 是闭凸集。

(ii) 设 \(\{A_\beta\}_{\beta \in B}\) 是 \(\mathbb{R}^n\) 的仿射子空间族，其中索引集 \(B\) 任意且不一定有限。则 \(\cap_{\beta \in B} A_\beta\) 是一个仿射子空间。

**证明.**

(i) 将 \(a \in A\) 与集合 \(S = A - a\) 关联。对任何 \(\alpha \in \mathbb{R}\) 和 \(x \in S\)，存在 \(x_a\) 使得 \(x = x_A - a\) 且 \(\alpha x = \alpha(x_A - a) + (1 - \alpha)(a - a) = \alpha x_A + (1 - \alpha)a - a \in S\)。对任何 \(x, y \in S\)，存在 \(A\) 中的 \(x_A\) 和 \(y_A\) 使得 \(x = x_A - a\) 且 \(y = y_A - a\)。则

\( \frac{1}{2}(x + y) = \left( \frac{1}{2}x_A + \left( 1 - \frac{1}{2} \right) y_A \right) - a \in S \Rightarrow x + y = 2\left[ \frac{1}{2}(x + y) \right] \in S. \)

所以对 \(\mathbb{R}\) 中的 \(\alpha\) 和 \(\beta\) 以及 \(S\) 中的 \(x\) 和 \(y\)，\(\alpha x \in S\) 且 \(\beta y \in S\)，它们的和 \(\alpha x + \beta y \in S\)。因此，\(S\) 是线性子空间。

还需证明子空间 \(S = A - a\) 与 \(a \in A\) 的选择无关。

考虑另一点 \(a' \in A\) 及其线性子空间 \(S' \stackrel{\text{def}}{=} A - \{a'\}\)。则

\( \forall x' \in S' = A - \{a'\}, \exists x'_A \in A \text{ 使得 } x' = x'_A - a' \)
\( \Rightarrow x' = \underbrace{x'_A - a}_{\in S} + \underbrace{(-1)(a' - a)}_{\in S} \in S \Rightarrow S' \subset S \)

反之亦然

\( \forall x \in S = A - \{a\}, \exists x_A \in A \text{ 使得 } x = x_A - a \)
\( \Rightarrow x = \underbrace{x_A - a'}_{\in S} + \underbrace{(-1)(a - a')}_{\in S} \in S \Rightarrow S \subset S'. \)

所以线性子空间是唯一的，且对所有 \(a \in A\)，\(S = A - a\)。

(ii) 与凸集的定理 7.1(iv) 的证明相同。

