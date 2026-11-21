

因此，通过令 \( m \to \infty \)，我们得到

\(\lim_{m \to \infty} \int_0^t D(s + t^{\ell^{(v_m)}}) \, ds = 0.\)

由于 \( D(t) \ge 0 \)，根据法图引理，可得

\(D(s + t^{\ell^{(v_m)}}) \xrightarrow[m \to \infty]{} 0 = \sum_{k,j=1}^n a_{j,k} v_k \phi_j \left| \ell_j^\infty(s) - \ell_k^\infty(s) \right|^2.\)

我们假设系数 \(a_{j,k}\) 严格为正，且 Perron–Frobenius 定理保证坐标 \(v_k\) 和 \(\phi_j\) 也严格为正。由此可得 \(\ell_j^\infty(t) = \ell^\infty(t)\) 不依赖于 \(j\)。守恒关系使我们能够识别函数 \(\ell^\infty\)：

\(\sum_{j=1}^n e^{-\rho(t + t^{\ell^{(v_m)}})} y_j(t + t^{\ell^{(v_m)}}) \phi_j = \sum_{j=1}^n e^{-\rho(t + t^{\ell^{(v_m)}})} \frac{y_j(t + t^{\ell^{(v_m)}})}{v_j} v_j \phi_j = y_{\text{init}} \cdot \phi \xrightarrow[m \to \infty]{} \ell^\infty(t) v \cdot \phi\)

得到

\(\ell^\infty(t) = \frac{y_{\text{init}} \cdot \phi}{v \cdot \phi} = y_{\text{init}} \cdot \phi,\)

它不依赖于 \(j\) 或 \(t\)。由于极限被唯一确定，我们已识别出系统在 \(t \to \infty\) 时的渐近行为：当 \(t \to \infty\) 时，\(y(t)\) 的行为类似于 \(e^{\rho t} \ell^\infty v\)。

这种方法可与多种不同的背景相关联：动态系统的 Lyapunov 泛函或偏微分方程系统的“熵泛函”。关于受生物学和种群动力学启发的扩展和应用，读者可参阅 P. Michel 的博士论文 [MIC 05]。

## 1.2.5.3. Perron–Frobenius 定理的证明

在进入以下 Perron–Frobenius 定理的证明之前，我们指出，推论 1.7 可从以下一般结果推导出来。

### 引理 1.8.

设 \(A \in \mathcal{M}_n(\mathbb{C})\)。对于每个多项式 \(P\)，我们有

\(\sigma(P(A)) = \{P(\lambda), \lambda \in \sigma(A)\}.\)

证明。

对于每个 \(\lambda \in \mathbb{C}\)，映射 \(z \in \mathbb{C} \mapsto \lambda - P(z)\) 是一个多项式，可写为

\(\lambda - P(z) = a \prod_{j=1}^m (z - z_j)\)

其中 \(m\) 是多项式的次数，根 \(z_j\) 依赖于 \(\lambda\)。

假设对于每个 \(\mu \in \sigma(A)\)，都有 \(\lambda \neq P(\mu)\)。那么，对于每个 \(j \in \{1, ..., m\}\)，矩阵 \(A - z_j \mathbb{I}\) 可逆（否则，将存在一个 \(j_0\)，使得 \(z_{j_0} \in \sigma(A)\) 且 \(\lambda - P(z_{j_0}) = 0$，这与假设矛盾），并且 \(\lambda \mathbb{I} - P(A)\) 表示为可逆算子的乘积，因此它是可逆的。换句话说，我们有 \(\lambda \notin \sigma(P(A))\)。

对于逆结果，我们提供一个处理无穷维算子情况的一般分析，因为矩阵解情况提供了更快的论证。设 \(\lambda \notin \sigma(P(A))\)：\(\lambda \mathbb{I} - P(A)\) 是可逆的。

- 设 \(x \in \text{Ker}(A - z_j \mathbb{I})\):

\((\lambda \mathbb{I} - P(A))x = a \prod_{k \neq j} (A - z_k \mathbb{I})(A - z_j \mathbb{I})x = a \prod_{k \neq j} (A - z_k \mathbb{I})0 = 0.\)

由于 \(\lambda \mathbb{I} - P(A)\) 是可逆的，可得 \(x = 0$，因此对于每个 \(j\)，算子 \(A - z_j \mathbb{I}\) 是单射的。

- 设 \(y\) 为给定向量。存在一个 \(x\)，使得 \((\lambda \mathbb{I} - P(A))x = y = (A - z_j \mathbb{I})\bar{x}\)，其中 \(\bar{x} = a \prod_{k \neq j} (A - z_k \mathbb{I})x$，这证明了 \((A - z_j \mathbb{I})\) 是满射的。

- 最后，我们可以写成

\(\mathbb{I} = (\lambda \mathbb{I} - P(A))^{-1}(\lambda \mathbb{I} - P(A)) = (\lambda \mathbb{I} - P(A))^{-1} a \prod_{k \neq j} (A - z_k \mathbb{I})(A - z_j \mathbb{I})\)

使得 \((A - z_j \mathbb{I})^{-1} = (\lambda \mathbb{I} - P(A))^{-1} a \prod_{k \neq j} (A - z_k \mathbb{I})\) 作为有界算子的乘积是有界的。

这三点表明，如果 \(\lambda \notin \sigma(P(A))\)，那么对于所有 \(j \in \{1, ..., m\}\)，都有 \(z_j \notin \sigma(A)\)。假设 \(\lambda = P(\mu)\)，其中 \(\mu \in \sigma(A)\)。我们得到 \(\lambda - P(\mu) = 0 = a \prod_{j=1}^m (\mu - z_j)$，因此存在一个索引 \(k\)，使得 \(\mu = z_k$，这将与 \(z_j\) 不在 \(A\) 的谱中的事实相矛盾。我们得出结论，对于所有 \(\mu \in \sigma(A)\)，都有 \(\lambda \neq P(\mu)\)。

然而，我们将始终注意，一般来说我们无法识别特征向量，因为可能存在 \(A\) 的特征值 \(\lambda_1 \neq \lambda_2$，满足 \(\lambda_1^p = \lambda_2^p \in \sigma(A^p)$。尽管如此，如果 Perron–Frobenius 定理适用于 \(A^p$，使得 \(A^p\) 的主特征值 \(\rho\) 是单重的，那么就存在 \(A\) 的一个特征值 \(\lambda\)，使得 \(\lambda^p = \rho\) 且相关特征空间的维数为 1。

### 定理 1.13 的证明。

我们首先注意到，如果矩阵 \(A\) 的所有系数都严格为正，那么对于每个分量非负的 \(x \neq 0\)，\(Ax\) 的分量都严格为正。（逆命题也成立：如果 \(A\) 具有此性质，那么通过将 \(A\) 应用于标准基向量，我们可以证明 \(A\) 的系数 \(A_{k,j}\) 都严格为正）。我们引入集合

\(\mathcal{C} = \{x = (x_j)_{1 \le j \le n} \in \mathbb{R}^n, \text{ such that } x_j \ge 0 \text{ for all } j \in \{1, ..., n\}\},\)

\(\mathcal{E} = \{t \ge 0, \text{ such that there exists } x \in \mathcal{C} \setminus \{0\} \text{ satisfying } Ax - tx \in \mathcal{C}\}.\)

我们将使用以下观察：

- 集合 \(\mathcal{E}\) 根据对 \(A\) 的假设至少包含 0。然后，记 \(e\) 为所有分量均等于 1 的向量，\(Ae\) 具有严格为正的坐标，对于足够小的 \(\varepsilon > 0$，我们有 \(Ae - \varepsilon e \in \mathcal{C}$，因此 \(\varepsilon \in \mathcal{E}$。例如，

\(\varepsilon = \frac{1}{2} \min_{k \in \{1, ..., n\}} \sum_{j=1}^n a_{k,j} > 0\)

成立。因此，\(\mathcal{E}\) 不仅仅是 \(\{0\}\)。

- 设 \(t \in \mathcal{E}, x \in \mathcal{C} \setminus \{0\}\)，使得 \(Ax - tx \in \mathcal{C}$，并设 \(t' \in [0, t]$。因此，\(Ax - t'x = Ax - tx + (t - t')x \in \mathcal{C}$，因为 \(t - t' \ge 0$，且 \(x\) 的坐标非负。这保证了 \(t' \in \mathcal{E}$，因此 \(\mathcal{E}\) 是一个区间。

- 设 \(x \in \mathcal{C} \setminus \{0\}\)。由于 \(a_{k,j}\) 和 \(x_j\) 都是非负的，我们得到

\(0 \le Ax \cdot e = \sum_{k=1}^n \sum_{j=1}^n a_{k,j} x_j = \sum_{j=1}^n \left( \sum_{k=1}^n a_{k,j} \right) x_j\)

\(\le \left( \max_{m \in \{1, ..., n\}} \sum_{k=1}^n a_{k,m} \right) \sum_{j=1}^n x_j = \left( \max_{m \in \{1, ..., n\}} \sum_{k=1}^n a_{k,m} \right) x \cdot e,\)

其中 \(x \cdot e > 0$。设 \(t \in \mathcal{E}$ 和 \(x \in \mathcal{C} \setminus \{0\}$，使得 \(Ax - tx \in \mathcal{C} \setminus \{0\}$。因此，\((Ax - tx) \cdot e \ge 0$，也就是说，\(tx \cdot e \le Ax \cdot e$。由此可得

\(0 \le t \le \max_{j \in \{1, ..., n\}} \sum_{k=1}^n a_{k,j}\)

因此 \(\mathcal{E}\) 是有界的。

最后，设 \((t_p)_{p \in \mathbb{N}}\) 为 \(\mathcal{E}\) 的一个收敛于 \(t \in \mathbb{R}$ 的元素序列。对于每个 \(p \in \mathbb{N}$，存在 \(x_p \in \mathcal{C} \setminus \{0\}$，使得 \(Ax_p - t_p x_p \in \mathcal{C}$。由于 \(x_p\) 非零，我们可以考虑序列 \((y_p)_{p \in \mathbb{N}} = \left(\frac{x_p}{\|x_p\|}\right)_{p \in \mathbb{N}}$，它在有限维空间中有界：根据 Bolzano–Weierstrass 定理，我们可以提取一个收敛于 \(y$ 的子序列 \((y_{p_k})_{k \in \mathbb{N}}$，其中 \(\|y\| = 1$。由于 \(y_p\) 的坐标非负，\(y\) 的坐标也非负，且 \(y \in \mathcal{C} \setminus \{0\}$。因为对于每个 \(k \in \mathbb{N}$，我们有 \(Ay_{p_k} - t_{p_k} y_{p_k} \in \mathcal{C}$，通过取极限，我们推断出 \(Ay - ty \in \mathcal{C}$。因此，\(t \in \mathcal{E}$，且 \(\mathcal{E}\) 是闭集。

由于集合 \(\mathcal{E}\) 是一个闭且有界的区间，且不仅仅是 \(\{0\}$，

\(0 < \rho = \max \mathcal{E} < \infty\)

定义良好且属于 \(\mathcal{E}$。特别是，存在一个分量非负的 \(x \neq 0$，使得 \(Ax \geq \rho x$。如果 \(y = Ax - \rho x \neq 0$，那么 \(y \in \mathcal{C} \setminus \{0\}$，因此 \(Ay$ 具有严格为正的坐标。对于足够小的 \(\epsilon > 0$，我们有 \(Ay - \epsilon Ax = A(Ax) - (\rho + \epsilon)Ax \in \mathcal{C}$。例如，

\(\epsilon = \frac{1}{2} \frac{\min_{j \in \{1, \dots, n\}} (Ay)_j}{\max_{j \in \{1, \dots, n\}} (Ax)_j}\)

成立。因为 \(Ax \in \mathcal{C} \setminus \{0\}$，这与 \(\rho$ 的定义矛盾，我们得出结论，必然有 \(Ax = \rho x$。然而，\(x \neq 0$ 具有非负坐标，因此 \(Ax$ 具有严格为正的坐标。此外，由于 \(\rho > 0$，对于每个 \(j \in \{1, \dots, n\}$，都有 \(x_j > 0$。得到的向量 \(x$ 确实是与特征值 \(\rho$ 相关的 \(A$ 的特征向量，且其所有分量都严格为正。

为了证明 \(\text{Ker}(A - \rho \text{I})\) 的维数为 1，我们将使用以下结果。

### 引理 1.9.

设 \((w_1, \dots, w_n) \in \mathbb{C}^n$，满足 \(|w_1 + \dots + w_n| = |w_1| + \dots + |w_n|$。因此，存在 \(\theta \in [0, 2\pi[$，使得对于每个 \(j \in \{1, \dots, n\}$，都有 \(w_j = e^{i\theta} |w_j|$。

证明。

我们首先注意到，向量 \(w$ 上的假设意味着

\(|w_1 + \dots + w_n|^2 = (w_1 + \dots + w_n)(\overline{w_1 + \dots + w_n})\)
\(= \sum_{k=1}^n |w_k|^2 + 2 \sum_{1 \leq j < \ell \leq n} \text{Re}(\overline{w_j} w_\ell)\)
\(= (|w_1| + \dots + |w_n|)^2 = \sum_{k=1}^n |w_k|^2 + 2 \sum_{1 \leq j < \ell \leq n} |w_j| |w_\ell|.\)

