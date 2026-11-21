

左侧项定义良好，因为 \( x \mapsto \frac{1}{|x|} \) 在 \( \mathbb{R}^3 \) 上局部可积（因为积分 \( \int_0^R \frac{r^2}{r} dr \) 对所有 \( 0 < R < \infty \) 都定义良好），并且可以按如下方式计算

\(\int \frac{1}{|x|} \Delta \varphi(x) \, dx = \lim_{\epsilon \to 0} \int_{|x| \ge \epsilon} \frac{1}{|x|} \Delta \varphi(x) \, dx\)
\(= \lim_{\epsilon \to 0} \left( \int_{|x| \ge \epsilon} \Delta \left( \frac{1}{|x|} \right) \varphi(x) \, dx \right.\)
\(\left. - \int_{|x|=\epsilon} \nabla \left( \frac{1}{|x|} \right) \cdot \nu(x) \varphi(x) \, d\sigma(x) - \int_{|x|=\epsilon} \frac{1}{|x|} \nabla \varphi(x) \cdot \nu(x) \, d\sigma(x) \right).\)

这里 \(\nu(x)\) 表示半径为 \(\epsilon\) 的球面在点 \(x\) 处的单位法向量，且指向域 \(\{|x| \ge \epsilon\}\) 的外侧，也就是说，\(\nu(x) = -\frac{x}{|x|}\)，而 \(d\sigma(x)\) 是该球面上的勒贝格测度，可以表示为 \(\epsilon^2 d\omega\) 的形式，其中 \(\omega = \frac{x}{|x|} \in \mathbb{S}^2\)。此外，对于径向函数 \(f(x) = f(|x|)\)，我们有 \(\Delta f(x) = ((\partial_r^2 + \frac{2}{r} \partial_r) f)(|x|)\)。特别是，对于 \(r \ge \epsilon > 0\)，我们注意到

\(\left( \partial_r^2 + \frac{2}{r} \partial_r \right) \frac{1}{r} = \frac{2}{r^3} + \frac{2}{r} \left( - \frac{1}{r^2} \right) = 0.\)

最后，我们有 \(\nabla (\frac{1}{|x|}) = - \frac{x}{|x|^3}\)。由此可得

\(\int \frac{1}{|x|} \Delta \varphi(x) \, dx = \lim_{\epsilon \to 0} \left( 0 - \epsilon^2 \int_{\mathbb{S}^2} \frac{1}{\epsilon^2} \varphi(\epsilon \omega) \, d\omega - \epsilon^2 \int_{\mathbb{S}^2} \frac{1}{\epsilon} \nabla \varphi(\epsilon \omega) \cdot \omega \, d\omega \right)\)
\(= - |\mathbb{S}^2| \varphi(0) = -4\pi \varphi(0).\)

因此，如果我们将由以下定义的电荷势 \(\Phi\) 与电荷密度 \(\rho\) 关联起来

\(\Phi(x) = \frac{1}{4\pi} \int \frac{\rho(y)}{|x-y|} \, dy\)

则 \(\Phi\) 满足

\(-\Delta \Phi = \rho.\)

在以下内容中，我们将假设电荷分布本身受势影响：玻尔兹曼分布 \(\rho(x) = e^{-\Phi(x)}\) 描述了电荷处于静电平衡状态的情况。因此，\(\Phi\) 是非线性问题的解

\(-\Delta \Phi = e^{-\Phi}.\)

我们在域 \(\Phi|_{\partial \Omega} = 0\) 上用狄利克雷边界条件来完善该问题。能量考虑使我们能够将此问题视为与最小化以下能量泛函相关：

\(\mathscr{J}(\Phi) = \int_{\Omega} \left( \frac{1}{2} |\nabla \Phi|^2 + e^{-\Phi} \right) \, dx.\)

我们将从离散角度研究这种方法。我们使用有限元离散化，其原则总结如下：

- 我们使用问题的变分公式：

\(\int_{\Omega} \nabla \Phi(x) \cdot \nabla \psi(x) \, dx = \int_{\Omega} e^{-\Phi(x)} \psi(x) \, dx,\)

该公式对所有试函数 \(\psi\) 都成立：

- 给定 \(\{\psi_1, \dots, \psi_{N_h}\}\)，所选有限元空间的基（例如，近似 \(\mathbb{P}_1\) 的“帽”函数），\(\Phi\) 由以下近似

\(\Phi^h(x) = \sum_{n=1}^{N_h} \Phi_n \psi_n(x).\)

我们令 \(A\) 表示与 \(-\Delta\) 的离散化对应的矩阵，也就是说，

\(A_{i,j} = \int_{\Omega} \nabla_x \psi_j(x) \nabla_x \psi_i(x) \, dx.\)

我们引入映射

\(\mathscr{E} : (\Phi_1, \dots, \Phi_{N_h}) \in \mathbb{R}^{N_h} \mapsto \left( \int_{\Omega} \exp \left( - \sum_{n=1}^{N_h} \Phi_n \psi_n(x) \right) \psi_k(x) \, dx, k \in \{1, \dots, N_h\} \right) \in \mathbb{R}^{N_h}.\)

泊松-玻尔兹曼方程采用离散形式

\(A \Phi = \mathscr{E}(\Phi).\)

能量准则使我们能够考虑泛函

\(\mathscr{I} : \Phi \in \mathbb{R}^{N_h} \longmapsto \mathscr{I}(\Phi) = \frac{1}{2} A\Phi \cdot \Phi + b(\Phi)\)

其中

\(b(\Phi) = \int_{\Omega} \exp \big( - \sum_{n=1}^{N_h} \Phi_n \psi_n(x) \big) dx.\)

### 提议 2.7

泛函 \(\mathscr{I}\) 是 \(C^2\) 的，并且存在一个 \(\alpha > 0\)，使得 \(\mathscr{I}\) 在 \(\mathbb{R}^{N_h}\) 上是 \(\alpha-\)凸的。它有一个唯一的最小化子 \(\Phi^*\)，满足 \(A\Phi^* = \mathscr{E}(\Phi^*)\)。

### 证明

首先假设 \(\mathscr{I}\) 是 \(\alpha-\)凸的，也就是说，对于所有 \(\Phi, \Psi \in \mathbb{R}^{N_h}\)，我们有

\(\mathscr{I}(\Phi) \ge \mathscr{I}(\Psi) + \nabla \mathscr{I}(\Psi) \cdot (\Phi - \Psi) + \alpha ||\Phi - \Psi||^2,\)

并首先证明 \(\mathscr{I}\) 有一个唯一的最小化子。令 \((\Phi^{(n)})_{n \in \mathbb{N}}\) 为一个极小化序列，也就是说，满足 \(\lim_{n \to +\infty} \mathscr{I}(\Phi^{(n)}) = \inf \{ \mathscr{I}(\Psi), \Psi \in \mathbb{R}^{N_h} \}\)。特别是，我们有

\(\mathscr{I}(\Phi^{(n)}) \ge \mathscr{I}(\Phi^{(0)}) + \nabla \mathscr{I}(\Phi^{(0)}) \cdot (\Phi^{(n)} - \Phi^{(0)}) + \alpha ||\Phi^{(n)} - \Phi^{(0)}||^2\)
\(\ge \mathscr{I}(\Phi^{(0)}) + ||\Phi^{(n)} - \Phi^{(0)}|| (\alpha ||\Phi^{(n)} - \Phi^{(0)}|| - ||\nabla \mathscr{I}(\Phi^{(0)})||).\)

由于左侧项有界，通过反证法可知序列 \((\Phi^{(n)})_{n \in \mathbb{N}}\) 是有界的。根据博尔查诺-魏尔斯特拉斯定理，我们可以提取一个收敛的子序列 \((\Phi^{(n_k)})_{k \in \mathbb{N}}\)：\(\lim_{k \to +\infty} \Phi^{(n_k)} = \Phi^*\)。然后，根据连续性，我们得到 \(\lim_{n \to +\infty} \mathscr{I}(\Phi^{(n)}) = \mathscr{I}(\Phi^*) = \inf \{ \mathscr{I}(\Psi), \Psi \in \mathbb{R}^{N_h} \}\)。这证明了最小化子的存在性。注意我们也有

\(\nabla \mathscr{I}(\Phi^*) = 0.\)

确实，对于所有 \(t > 0\) 和所有 \(\eta \in \mathbb{R}^{N_h}\)，我们有 \(\mathscr{I}(\Phi^* + t\eta) \ge \mathscr{I}(\Phi^*)\)。由此可知 \(\frac{\mathscr{I}(\Phi^* + t\eta) - \mathscr{I}(\Phi^*)}{t} \ge 0\)。令 \(t\) 趋于 0，我们可以看到对于所有 \(\eta \in \mathbb{R}^{N_h}\)，\(\nabla \mathscr{I}(\Phi^*) \cdot \eta \ge 0\)。这个不等式对所有 \(\eta \in \mathbb{R}^{N_h}\) 的 \(\eta\) 和 \(-\eta\) 都成立，从而推出 \(\nabla \mathscr{I}(\Phi^*) = 0\)。最后，如果我们假设 \(\Phi^*\) 和 \(\Psi\) 都是最小化子，那么我们得到

\(\mathscr{I}(\Psi) \ge \mathscr{I}(\Phi^*) + \nabla \mathscr{I}(\Phi^*) \cdot (\Psi - \Phi^*) + \alpha ||\Psi - \Phi^*||^2 = \mathscr{I}(\Phi^*) + \alpha ||\Psi - \Phi^*||^2.\) 现在，\(\mathscr{J}(\Psi) = \mathscr{J}(\Phi^*)\)，这意味着 \(\|\Phi^* - \Psi\| = 0\)：因此最小化子是唯一的。

为了证明 \(\mathscr{J}\) 是 \(\alpha\)-凸的，我们首先计算其梯度

\(\nabla \mathscr{J}(\Phi) \cdot \eta = A\Phi \cdot \eta - \sum_{k=1}^{N_h} \int_{\Omega} \exp \left( - \sum_{n=1}^{N_h} \Phi_n \psi_n(x) \right) \psi_k(x) \eta_k \, \mathrm{d}x,\)

然后计算其黑塞矩阵

\(D^2 \mathscr{J}(\Phi) \eta^{(1)} \cdot \eta^{(2)} = A\eta^{(1)} \cdot \eta^{(2)}\)
\(+ \sum_{k,l=1}^{N_h} \int_{\Omega} \exp \left( - \sum_{n=1}^{N_h} \Phi_n \psi_n(x) \right) \psi_k(x) \eta_k^{(1)} \psi_l(x) \eta_l^{(2)} \, \mathrm{d}x.\)

由此可得

\(D^2 \mathscr{J}(\Phi) \eta \cdot \eta = A\eta \cdot \eta + \int_{\Omega} \exp \left( - \sum_{n=1}^{N_h} \Phi_n \psi_n(x) \right) \left( \sum_{k=1}^{N_h} \psi_k(x) \eta_k \right)^2 \, \mathrm{d}x \ge A\eta \cdot \eta.\)

矩阵 \(A\) 是正定的；因此泛函 \(\mathscr{J}\) 是 \(\alpha\)-凸的，其中 \(\alpha\) 等于 \(A\) 的最小特征值。

最后，我们注意到根据上述公式，条件 \(\nabla \mathscr{J}(\Phi^*) = 0\) 导致

\((A\Phi^* - b(\Phi^*)) \cdot \eta = 0.\)

这些观察促使我们寻找使用“下降算法”的解：这是一种迭代方法，在每一步中，我们沿着最陡下降方向，即梯度方向。梯度算法如下进行。令 \(\Phi^{(0)} \in \mathbb{R}^{N_h}\) 和 \(\rho > 0\) 固定。我们构造序列

\(\Phi^{(m+1)} = \Phi^{(m)} - \rho \nabla \mathscr{J}(\Phi^{(m)}).\) [2.33]

### 定理 2.13

设 \(\mathscr{J}\) 为一个 \(C^2\)、\(\alpha\)-凸泛函，使得 \(\nabla \mathscr{J}\) 是 \(L\)-利普希茨的。那么，对于所有 \(0 < \rho < 2\alpha/L\)，由 [2.33] 定义的序列 \((\Phi^{(m)})_{m \in \mathbb{N}}\) 收敛于 \(\Phi^*\)；即 \(\mathscr{J}\) 在 \(\mathbb{R}^{N_h}\) 上的唯一最小化子。

### 证明

回顾 \(\nabla \mathscr{J}(\Phi^*) = 0\)，因为 \(\Phi^*\) 是一个最小化子。我们写 \(\delta^{(m)} = \Phi^{(m)} - \Phi^*\)。因此我们有 \(\delta^{(m+1)} = \delta^{(m)} - \rho(\nabla \mathscr{J}(\Phi^{(m)}) - \nabla \mathscr{J}(\Phi^*)).\) 现在，

