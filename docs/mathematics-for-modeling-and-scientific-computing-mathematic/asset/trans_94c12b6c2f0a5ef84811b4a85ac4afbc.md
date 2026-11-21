

当 \(\theta = 0\) 时，\(\varphi_0\) 只是恒等变换。由此可见，当 \(\theta\) 接近 0 时，\(\det(\nabla \varphi_\theta(x)) > 0\)。我们进行变量变换 \(y = \varphi_\theta(x)\)。只要 \(0 \le \theta < \theta_0\)，当 \(x\) 描述球 \(B(0, 1)\) 时，新变量 \(y\) 仍然描述球 \(B(0, 1)\)，且有 \(dy = \det(\nabla \varphi_\theta(x)) dx\)。我们因此得到

\[
\mathscr{V}(\theta) = \int_{B(0,1)} dy = |B(0,1)|, \quad \text{for all } 0 \le \theta < \theta_0.
\]

回到 [A4.1]，我们注意到，对于固定的 \(x\)，\(\theta \mapsto \det(\nabla \varphi_\theta(x))\) 是次数至多为 \(N\) 的多项式。因此，\(\theta \mapsto \mathscr{V}(\theta)\) 也是一个多项式函数。我们刚刚看到，该函数在区间 \([0, \theta_0]\) 上是常数；因此它在整个 \([0, 1]\) 上都是常数：

\[
\mathscr{V}(\theta) = \int_{B(0,1)} dy = |B(0,1)|, \quad \text{for all } 0 \le \theta \le 1. \tag{A4.2}
\]

矛盾来自这样一个事实：\(\varphi_1 = \varphi\) 的值在单位球面上。确实，通过对关系式

\[
|\varphi_1(x)|^2 = 1
\]

求导，我们得到

\[
\nabla \varphi_1(x) \varphi_1(x) = 0,
\]

其中 \(\varphi_1(x) \neq 0\)，因为它是球面上的一个元素。换句话说，0 是矩阵 \(\nabla \varphi_1(x)\) 的一个特征值，\(\varphi_1(x)\) 为其对应的特征向量。特别是，这意味着 \(\det(\nabla \varphi_1(x)) = 0\)，从而 \(\mathscr{V}(1) = 0\)，这与 [A4.2] 矛盾。

我们可以直接将定理 A4.1 推广到 \(C\) 是 \(\mathbb{R}^N\) 中单位球 \(B(0, 1)\) 的同胚凸集的情况。通过用 \(h\) 表示同胚映射 \(C \to B(0, 1)\)，映射 \(g = h \circ f \circ h^{-1}\) 是从 \(B(0, 1)\) 到 \(B(0, 1)\) 的连续映射。因此它有一个不动点 \(y \in B(0, 1)\)，而 \(x = h^{-1}(y) \in C\) 是 \(f\) 的一个不动点。为了处理一般情况，我们必须使用以下结果。

### LEMMA A4.2

设 \(C\) 是 \(\mathbb{R}^N\) 的一个凸、紧、非空集合。那么，要么 \(C\) 退化为一个点，要么存在一个整数 \(M \le N\)，使得 \(C\) 与 \(\mathbb{R}^M\) 的单位球同胚。

### PROOF

我们注意到，一般来说，\(\mathbb{R}^N\) 的一个凸、闭、紧集并不与 \(\mathbb{R}^N\) 的单位球同胚，\(\mathbb{R}^2\) 中一条简单线段的反例即可说明这一点。当然，如果 \(C\) 退化为一个点，且 \(f\) 是 \(C\) 在 \(C\) 上的连续映射（!），那么 \(f\) 在 \(C\) 中有一个不动点。这种情况没有意义。接下来我们区分两种情况：要么 \(C^\circ \neq \emptyset\)，要么不是。

我们首先考虑 \(C^\circ \neq \emptyset\) 的情况。不失一般性，我们可以假设 \(0 \in C\)。存在 \(r, R > 0\)，使得

\[
B(0, r) \subset C \subset B(0, R)
\]

因为 \(C\) 的内部非空，且 \(C\) 是紧集，因此有界。我们引入映射（称为凸集 \(C\) 的测距）

\[
j : x \longmapsto \inf \left\{ t > 0, \frac{x}{t} \in C \right\}
\]

### 极限

\[
\frac{|x|}{R} \le j(x) \le \frac{|x|}{r}
\]

对所有 \(x \in \mathbb{R}^N\) 都成立。集合 \(C\) 由以下式式表征

\[
C = \{ x \in \mathbb{R}^N, j(x) \le 1 \}
\]

实际上，如果 \(x \in C\) 且 \(t \ge 1\)，则 \(x/t + (1 - 1/t) \times 0 \in C\)，因为 \(C\) 是凸集，\(0, x \in C\) 且 \(1/t \in [0, 1]\)。反之，如果 \(j(x) \le 1\)，我们可以找到一组实数序列 \((\alpha_n)_{n \in \mathbb{N}^*}\)，使得 \(\lim_{n \to \infty} \alpha_n = j(x)\) 且 \(x/\alpha_n \in C\)。我们因此写 \(x = \alpha_n \times \frac{x}{\alpha_n} + (1 - \alpha_n) \times 0\)。如果存在一个下标 \(n_0\) 使得 \(\alpha_{n_0} \le 1\)，那么这就证明了 \(x \in C\)。如果 \(\alpha_n\) 始终大于 1，则 \(j(x) = 1\) 且 \(\lim_{n \to \infty} \frac{x}{\alpha_n} = x \in C\)，因为假设 \(C\) 是闭集。现在让我们考虑两个点 \(x, y \in \mathbb{R}^N\)。我们假设 \(x/\alpha \in C\) 且 \(y/\beta \in C\)。因此，对于所有 \(0 \le \lambda \le 1\)，我们有 \(\frac{\lambda}{\alpha} + \frac{1-\lambda}{\beta} y \in C\)。特别地，当 \(\lambda = \frac{\beta}{\alpha+\beta}\) 时成立，此时 \(\frac{\lambda}{\alpha} = \frac{1-\lambda}{\beta}\)，该关系变为 \(\frac{1}{\alpha+\beta}(x+y) \in C\)。因此，对于所有 \(\alpha \ge j(x)\) 和 \(\beta \ge j(y)\)，我们有 \(\alpha + \beta \ge j(x+y)\)。由此我们推断 \(j\) 是次可加的

\[
j(x + y) \le j(x) + j(y)
\]

我们用 \(x + y = X, y = Y\) 来应用此结论：\(j(X) - j(Y) \le j(X - Y) \le \frac{|X-Y|}{r}\)。同样地，用 \(x + y = Y, x = X\)，我们有 \(j(Y) - j(X) \le j(Y - X) \le \frac{|X-Y|}{r}\)。通过结合这两个关系，我们得到 \(|j(X) - j(Y)| \le \frac{|X-Y|}{r}\)。因此，\(j\) 在 \(\mathbb{R}^N\) 上是连续的（事实上，它甚至是利普希茨连续的，并且我们注意到利普希茨常数依赖于 \(C\) 的内部非空这一事实，通过半径 \(r\) 体现）。配备了对 \(C\) 的这一表征后，我们设定

\[
\Phi : x \longmapsto \frac{j(x)}{|x|} x \quad \text{if } x \neq 0, \text{ and } 0 \text{ if not},
\]
\[
\Psi : y \longmapsto \frac{j(y)}{|y|} y \quad \text{if } y \neq 0, \text{ and } 0 \text{ if not},
\]

（我们已经看到，\(C\) 有界这一事实蕴含对于 \(y \neq 0\) 有 \(j(y) > 0\)）。我们很容易验证 \(\Psi(\Phi(x)) = x\) 且 \(\Phi(\Psi(y)) = y\)。此外，\(|\Phi(x)| = j(x)\)，因此 \(\Phi\) 将 \(C\) 映射到 \(\mathbb{R}^N\) 的球 \(B(0, 1)\) 中，而 \(j(\Psi(y)) = |y|\) 意味着 \(\Psi\) 将 \(B(0, 1)\) 映射到 \(C\) 中。最后，对于非零 \(x, x'\)，我们有

\[
|\Phi(x) - \Phi(x')| = \left| \frac{j(x)}{|x|} (x - x') + x' \left( \frac{j(x)}{|x|} - \frac{j(x')}{|x'|} \right) \right|
\]
\[
\le \frac{j(x)}{|x|} |x - x'| + |j(x) - j(x')| + \frac{j(x)}{|x|} \big| |x| - |x'| \big|
\]
\[
\le \frac{1}{r} |x - x'| + \frac{1}{r} |x - x'| + |x - x'|
\]

并且对于 \(x' = 0\)，\(|\Phi(x) - \Phi(0)| = j(x) \le \frac{1}{r} |x|\)。这证明了 \(\Phi\) 是连续的。类似的论证使我们能够建立 \(\Psi\) 的连续性。我们因此确实构造了 \(C\) 在 \(\mathbb{R}^N\) 的球 \(B(0, 1)\) 中的一个同胚，在 \(C \neq \emptyset\) 的情况下。

我们最后设想 \(C^\circ = \emptyset\) 的情况。在这种情况下，我们在 \(C\) 中找不到 \(N\) 个线性无关的向量，否则 \(C\) 将包含由零向量和这 \(N\) 个向量\(^2\) 生成的单纯形，该集合本身在 \(\mathbb{R}^N\) 中具有非空内部。此外，\(C\) 不退化为点 \(\{0\}\)，因此我们可以找到一个由 \(1 \le M < N\) 个非零线性无关的 \(C\) 中的向量组成的集合。因此凸集 \(C\) 包含由 \(0\) 和这些 \(M\) 个向量生成的单纯形。这个集合是在 \(\mathbb{R}^M\) 中具有非空内部的凸集。因此我们回到这个较低维度中的前面推理。

\(^2\) 如果我们将这 \(N\) 个向量写为 \(e_1, \dots, e_N\)，零向量写为 \(e_0\)，那么问题中的单纯形是点 \(x = \sum_{j=0}^N \lambda_j e_j\) 的集合，其中 \(0 \le \lambda_j \le 1\)，\(\sum_{j=0}^N \lambda_j = 1\)。

## 1 和 2 维中拉普拉斯算子的基本解

我们在 2.7 节中看到，算子 \(-\Delta\) 在 3 维中的基本解是 \(\frac{1}{4\pi}|x|\)。更一般地，我们寻求确定函数 \(x \mapsto E_N(x)\)，使得在 \(\mathbb{R}^N\) 上 \(-\Delta E_N = \delta(x = 0)\)。显然，由于狄拉克测度出现在这个定义中，我们必须使用弱导数的概念。

### A5.1. 1 维

函数 \(x \in \mathbb{R} \mapsto |x|\) 是在 0 处不可微（在通常意义上）的函数的原型。尽管如此，我们可以通过转置在弱意义下定义其导数：对于 \(\varphi \in C_c^\infty(\mathbb{R})\)，我们计算

\[
\int_{\mathbb{R}} |x| \varphi'(x) \, dx = \int_0^\infty x \varphi'(x) \, dx - \int_{-\infty}^0 x \varphi'(x) \, dx
\]

在每个区间 \([0, \infty[\) 和 \(]-\infty, 0]\) 上，我们可以分部积分，从而得到

\[
\begin{aligned}
\int_{\mathbb{R}} |x| \varphi'(x) \, dx &= -\int_0^\infty \varphi(x) \, dx + \int_{-\infty}^0 \varphi(x) \, dx \\
&= -\int_{\mathbb{R}} \text{sgn}(x) \varphi(x) \, dx.
\end{aligned}
\]

我们由此得出 \(\frac{d}{dx}|x| = \text{sgn}(x)\)，这里的导数理解为“在弱意义下”：

\[
\left\langle \frac{d}{dx}|x|, \varphi \right\rangle = -\int_{\mathbb{R}} |x| \varphi'(x) \, dx.
\]

