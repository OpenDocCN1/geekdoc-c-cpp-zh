

因此，

$|u^h - \tilde{u}|_\infty \le ||\Lambda^{-1}||_\infty ||R||_\infty = \frac{1}{8} ||R||_\infty.$

一致性误差因此可以通过利用 \( u \) 的泰勒展开来估计，我们得到 \( |R|_\infty \le h^2 ||u^{(4)}||_\infty/12 \)。请注意，此估计需要解 \( u \) 的高阶导数。这假设解是正则的，超出了上述函数论证所保证的单纯 \( H^1 \) 正则性。

我们为 \( \lambda > 0 \) 的问题提供一个类似的结果。

### 定理 2.9.

设 \( \lambda > 0 \) 和 \( k > 0 \) 为常数。矩阵 \( \mathscr{A} = (\lambda \mathbb{I} + \mathbb{A}) \) 满足 \( ||\mathscr{A}^{-1}||_\infty \le \frac{1}{\lambda k} \)。设 \( x \mapsto u(x) \) 为问题 (2.2) 的解。对于所有 \( J \in \mathbb{N} \setminus \{0\} \)，我们将其与一个向量 \( u \in \mathbb{R}^J \) 关联，其分量为 \( u(x_1), \dots, u(x_J) \)，其中 \( x_i = ih, h = 1/(J+1) \)。设 \( u^h \in \mathbb{R}^J \) 表示线性系统 \( \mathscr{A}u^h = F \) 的解，其中 \( F = (f(x_1), \dots, f(x_J)) \)。则有

\( |u^h - \tilde{u}|_\infty \le \frac{||u^{(4)}||_\infty}{96} h^2. \)

### 证明.

令人惊讶的是，\( \mathscr{A} = \lambda \mathbb{I} + \mathbb{A} \) 的稳定性估计是 \( \lambda = 0 \) 情况的推论。技巧在于写出

\( \mathbb{A}^{-1} - \mathscr{A}^{-1} = \mathbb{A}^{-1} \mathscr{A} \mathscr{A}^{-1} - \mathbb{A}^{-1} \mathbb{A} \mathscr{A}^{-1} = \mathbb{A}^{-1} (\mathscr{A} - \mathbb{A}) \mathscr{A}^{-1} = \lambda \mathbb{A}^{-1} \mathscr{A}^{-1}. \)

现在，根据定理 2.7，\( \mathbb{A}^{-1} \) 和 \( \mathscr{A}^{-1} \) 都是正系数矩阵。因此，\( \mathbb{A}^{-1} - \mathscr{A}^{-1} \) 的所有系数也都是正的，并且，根据引理 2.4 的记号，\( \mathbb{A}^{-1} e \ge \mathscr{A}^{-1} e \)。我们得出结论

\( ||\mathbb{A}||_\infty = ||\mathbb{A}^{-1}e||_\infty \ge |\mathscr{A}^{-1}e|_\infty = ||\mathscr{A}^{-1}||_\infty. \)

最后，还需要分析一致性误差并重现定理 2.8 证明中的论证。

让我们以关于矩阵 \( \mathbb{A} \) 的谱性质的几点评论来结束，在 \( k \) 为常数的情况下。首先，请注意，在 \([0, 1]\) 上具有狄利克雷边界条件的算子 \( -k \frac{d^2}{dx^2} \) 的谱为 \( \{\pi^2 n^2, n \in \mathbb{N} \} \)。确实，设 \( \psi \) 为 \( -k \frac{d^2}{dx^2} \psi = \lambda \psi \) 的解。通过分部积分，我们注意到 \( k \int_0^1 |\psi'(x)|^2 dx = \lambda \int_0^1 |\psi(x)|^2 dx \ge 0 \)，这意味着必然有 \( \lambda \ge 0 \)。现在，\( -k \frac{d^2}{dx^2} \psi = \lambda \psi \) 的解，当 \( \lambda \ge 0 \) 时，形式为 \( A \cos(\sqrt{\lambda/k} x) + B \sin(\sqrt{\lambda/k} x) \)，其中 \( A, B \in \mathbb{R} \)。狄利克雷边界条件保证 \( A = 0 \) 且 \( \sqrt{\lambda/k} = \pi n \) 对于 \( n \in \mathbb{Z} \)。我们得出结论，特征值的形式为 \( k \pi^2 n^2 \)，其中 \( n \in \mathbb{N} \setminus \{0\} \)，相关的特征空间由函数 \( \psi_n : x \mapsto \sin(n \pi x) \) 给出。

设 \( J \in \mathbb{N} \setminus \{0\} \)。对于 \( n, j \in \mathbb{N} \)，我们写 \( \psi_{n,j}^j = \sin(\pi j n / (J+1)) \)，它满足

\( \psi_{n,J}^0 = 0 = \psi_{n,J+1}^{J+1}, \quad \psi_{n,J+1}^{j\ell+(J+1)} = (-1)^\ell \psi_{n,J}^j \quad \text{对任意 } \ell \in \mathbb{N} \)

并且对于 \( j \in \{1, \dots, J\} \)，\( \psi_{n,J}^j = \psi_n(j/(J+1)) \)。

因此，我们在向量 \(\psi_{n,J} = (\psi_{n,J}^1, \dots, \psi_{n,J}^J)\) 上评估矩阵 \(\mathbb{A}\)。我们有

\[
\begin{aligned}
k(J+1)^2(-\psi_{n,J}^{j+1} - \psi_{n,J}^{j-1} + 2\psi_{n,J}^j)
&= k(J+1)^2 \text{Im} \left( 2e^{i\pi j n / (J+1)} \left( 1 - \cos \left( \pi \frac{n}{J+1} \right) \right) \right) \\
&= 4k(J+1)^2 \sin^2 \left( \frac{\pi n}{2(J+1)} \right) \sin \left( \frac{\pi j n}{J+1} \right) \\
&= 4k(J+1)^2 \sin^2 \left( \frac{\pi n}{2(J+1)} \right) \psi_{n,J}^j.
\end{aligned}
\]

因此，矩阵 \(\mathbb{A} \in \mathcal{M}_J\) 有 \( J \) 个不同的特征值

\( \lambda_1 = 4k(J+1)^2 \sin^2 \left( \frac{\pi}{2(J+1)} \right) \dots \lambda_J = 4k(J+1)^2 \sin^2 \left( \frac{J\pi}{2(J+1)} \right) \)

与特征向量 \(\psi_{n,J}, n \in \{1, \dots, J\}\) 相关。

特别是，请注意，当离散步长趋于 0 时，\(\mathbb{A}\) 的条件数会恶化，因为

\( \text{cond}(\mathbb{A}) = \lambda_J / \lambda_1 \underset{J \to \infty}{\sim} 4J^2 / \pi^2. \)

在实践中，条件数差并不一定完全是坏事：我们经常使用“正则”右端项，意思是它们由少量基函数 \(\psi_n\) 描述（也就是说，我们有类型 \(\|f - \sum_{n=0}^N c_j(n)\psi_n\|_{L^2} \le CN^{-r}\) 的估计，其中 \(c_J(n) = \int_0^1 f(x)\psi_n(x) \, dx\)）。因此，稳定性估计远比涉及条件数的估计要有利得多。

### 注记 2.6.

近似的构造可以很容易地推广到更高维度，通过逐个坐标来论证。例如，在二维中，方程

\(-\Delta u = (\partial_x^2 + \partial_y^2)u = f, \quad u|_{\partial \Omega} = 0\)

可以用线性系统近似

\(-\frac{1}{\Delta x^2}(u_{i+1,j}-2u_{i,j}+u_{i-1,j}) - \frac{1}{\Delta y^2}(u_{i,j+1}-2u_{i,j}+u_{i,j-1}) = f(i\Delta x, j\Delta y).[2.20]\)

当问题定义在域 \([0, L] \times [0, M]\) 上，且

\((I+1)\Delta x = L \quad \text{且} \quad (J+1)\Delta y = M,\)

这些方程对 \(i \in \{1, ..., I\}, j \in \{1, ..., J\}\) 成立，并带有狄利克雷边界条件 \(u_{0,j} = u_{I+1,j} = 0 = u_{i,0} = u_{i,J+1}\)。在实践中，我们以通常的矩阵形式构建大小为 \(IJ \times IJ\) 的系统。构造如下：给定量 \(v_{i,j}\)，其中 \(i \in \{1, ..., I\}, j \in \{1, ..., J\}\)，我们通过写 \(V_{i+(j-1)J} = v_{i,j}\) 构建一个向量 \(V \in \mathbb{R}^{IJ}\)，这可以通过写坐标来概括

\(\tilde{V}_j = \begin{pmatrix} v_{1,j} \\ v_{2,j} \\ \vdots \\ v_{I,j} \end{pmatrix} \in \mathbb{R}^I, \quad V = \begin{pmatrix} \tilde{V}_1 \\ \tilde{V}_2 \\ \vdots \\ \tilde{V}_J \end{pmatrix} \in \mathbb{R}^{IJ}\)

我们写 \(K = i + (j-1)J\)，当 \(i\) 和 \(j\) 分别遍历 \(\{1, ..., I\}\) 和 \(\{1, ..., J\}\) 时，它覆盖 \(\{1, ..., IJ\}\)。这样，我们使用值 \(f(i\Delta x, j\Delta y)\) 定义右端项 \(F\)。关系 [2.20] 现在采用通用形式

\(-\frac{1}{\Delta x^2}U_{K-1} - \frac{1}{\Delta x^2}U_{K+1} + 2\left(\frac{1}{\Delta x^2} + \frac{1}{\Delta y^2}\right)U_K - \frac{1}{\Delta y^2}U_{K-J} - \frac{1}{\Delta y^2}U_{K+J} = F_K.\)

最后，我们将其写成矩阵问题 \(\mathbb{A}U = F\)，其中矩阵 \(\mathbb{A}\) 具有分块三对角结构（按行和列有 \(J\) 个块）

![](img/37e215dcb7e89ca3a6f4fef860ad1174_192_0.png)

其中 \(I\) 是 \(\mathbb{R}^I\) 上的单位矩阵，\(B\) 是大小为 \(I \times I\) 的以下矩阵

\(B = \left( \begin{array}{ccccc} b & -\frac{1}{\Delta x^2} & 0 & \cdots & 0 \\ -\frac{1}{\Delta x^2} & & & & 0 \\ 0 & & & & \\ & & & & -\frac{1}{\Delta x^2} \\ 0 & 0 & & -\frac{1}{\Delta x^2} & b \end{array} \right) , \quad b = 2 \left( \frac{1}{\Delta x^2} + \frac{1}{\Delta y^2} \right).\)

右端项的一个示例

\(f(x, y) = 20 \exp \left( -100((x - 0.25)^2 + (y - 0.5)^2) \right) + 15 \exp \left( -120((x - 0.75)^2 + (y - 0.4)^2) \right)\)

如图 2.5 所示

## 2.3. 椭圆方程的有限体积近似

### 2.3.1. 有限体积的离散化原理

我们考虑相同的模型问题 [2.2]，但采用不同的方法：其思想是将方程在控制体积 \(\mathscr{C}_i = [x_{i-1/2}, x_{i+1/2}]\) 上积分，其中

\(0 = x_{1/2} < x_{3/2} < ... < x_{I-1/2} < x_{I+1/2} = 1, \quad i \in \{0, ..., I\}.\)

我们写 \(x_0 = 0\)，\(x_{I+1} = 1\)，并且对于 \(i \in \{1, ..., I\}\)，我们设定

\(\bar{x}_i = \frac{x_{i+1/2} + x_{i-1/2}}{2}\)

这是控制体积 \(\mathscr{C}_i\) 的重心。最后，对于 \(i \in \{1, ..., I\}\)，我们写

\(h_{i+1/2} = x_{i+1} - x_i, \quad h_i = x_{i+1/2} - x_{i-1/2}\)

它们分别是体积 \(\mathscr{C}_i\) 和 \(\mathscr{C}_{i+1}\) 的重心之间的距离，以及体积 \(\mathscr{C}_i\) 的长度。特别是，请注意

\(h_{i+1/2} = \frac{h_i}{2} + \frac{h_{i+1}}{2}. \quad \text{[2.21]}\)

