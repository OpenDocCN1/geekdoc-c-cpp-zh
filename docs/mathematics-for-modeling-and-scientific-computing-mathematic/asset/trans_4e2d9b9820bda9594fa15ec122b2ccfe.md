

Arrow-Hurwicz 算法：给定 $\mathcal{U}_0$ 和 $p_0$，我们构造由以下关系定义的序列

$$\mathcal{U}_{n+1} = \mathcal{U}_n - \varrho \left[ \mathcal{A}\mathcal{U}_n - \mathcal{F}^{(J)} + \mathcal{B}_k p_n \right], \quad p_{n+1} = p_n + \alpha \mathcal{B}_k^T \mathcal{U}_{n+1}.$$

给定 $\mathcal{U}_n, p_n$，我们沿方向 $\nabla_U \mathcal{L}(\mathcal{U}_n, p_n)$ 以步长 $\varrho$ “下降”来求得 $\mathcal{U}_{n+1}$，然后沿方向 $\nabla_p \mathcal{L}(\mathcal{U}_{n+1}, p_n)$ 以步长 $\alpha \varrho$ “上升”来求得 $p_{n+1}$。该算法依赖于两个参数 $\alpha, \varrho > 0$，它们必须满足某些条件以保证收敛。

## 定理 2.18

设 $\lambda_m > 0$ 为 $\mathcal{A}\mathcal{K}$ 的最小特征值。若

$$0 < \varrho < \frac{2\lambda_m}{\alpha \|\mathcal{B}_k^T\|^2 + \|\mathcal{A}\mathcal{K}\|^2},$$ [2.51]

则序列 $\left(\mathcal{U}_n, p_n\right)_{n \in \mathbb{N}}$ 收敛到 $(\mathcal{U}, P)$，即 [2.50] 的一个解。

### 证明

记 $e_n = \mathcal{U}_n - \mathcal{U}$ 和 $r_n = p_n - P$，它们满足 $e_{n+1} = (\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_n - \varrho \mathcal{B}_k r_n$ 和 $r_{n+1} = r_n + \alpha \mathcal{B}_k^T e_{n+1}$。由此可得

$$\|e_{n+1}\|^2 = (\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_n \cdot e_{n+1} - \varrho r_n \cdot \mathcal{B}_k^T e_{n+1}.$$

利用此关系计算

$$\|r_{n+1}\|^2 = \|r_n\|^2 + \alpha^2 \varrho^2 \|\mathcal{B}_k^T e_{n+1}\|^2 + 2\alpha \varrho r_n \cdot \mathcal{B}_k^T e_{n+1}$$
$$= \|r_n\|^2 + \alpha^2 \varrho^2 \|\mathcal{B}_k^T e_{n+1}\|^2 - 2\alpha \|e_{n+1}\|^2 + 2\alpha e_n \cdot ((\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_{n+1}.$$

柯西–施瓦茨不等式结合 $2ab \le a^2 + b^2$ 使得可以对

$$2e_n \cdot ((\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_{n+1} \le 2\|e_n\| \|(\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_{n+1}\| \le \|e_n\|^2 + \|(\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_{n+1}\|^2$$
$$\le \|e_n\|^2 + \|e_{n+1}\|^2 - 2\varrho \mathcal{A}\mathcal{K}e_{n+1} \cdot e_{n+1} + \varrho^2 \|\mathcal{A}\mathcal{K}e_{n+1}\|^2$$
$$\le \|e_n\|^2 + \|e_{n+1}\|^2 - 2\varrho \lambda_m \|e_{n+1}\|^2 + \varrho^2 \|\mathcal{A}\mathcal{K}\|^2 \|e_{n+1}\|^2$$

进行估计，这里我们使用了 $\mathcal{A}\mathcal{K}$ 是对称正定且 $\mathcal{A}\mathcal{K}\xi \cdot \xi \ge \lambda_m \|\xi\|^2$ 对所有 $\xi \in \mathbb{R}^{2J+1}$ 都成立的事实。因此，

$$\|r_{n+1}\|^2 + \alpha \|e_{n+1}\|^2 \le \|r_n\|^2 + \alpha \|e_n\|^2 + \alpha \varrho (\varrho \alpha \|\mathcal{B}_k^T\|^2 + \|\mathcal{A}\mathcal{K}\|^2 - 2\lambda_m) \|e_{n+1}\|^2.$$ [2.52]

当满足条件 (2.51) 时，最后一项起负向作用，使得序列 $\left(\|r_n\|^2 + \alpha \|e_n\|^2\right)_{n \in \mathbb{N}}$ 单调递减。显然，该序列由 0 下界界定。由此可知它收敛。在 [2.52] 中取极限，我们看到当 $n \to \infty$ 时，\(\|e_n\|\) 趋于 0。然后，关系 $e_{n+1} = (\mathbb{I} - \varrho \mathcal{A}\mathcal{K})e_n - \varrho \mathcal{B}_k r_n$ 蕴含 $\mathcal{B}_k r_n$ 也收敛于 0，最后，由于 $\mathcal{B}_k$ 是单射的，$r_n$ 收敛于 0。

该算法最吸引人的地方在于它不需要求解任何方程：连续迭代通过简单的矩阵乘法得到，无需求解大型线性系统。然而，条件 (2.51) 具有限制性。特别是，它蕴含 \(0 < \varrho < \frac{2\lambda_m}{\lambda_M^2}\)，其中 \(\lambda_M\) 表示对称矩阵 \(\mathscr{A}_k\) 的最大特征值。当离散点数增加时，这个上界趋于 0（它的行为类似于 \(J^4\)，参见图 2.46）：对于精细离散，我们必须取较小的 \(\varrho\) 值，从而进行大量迭代。

一种相当相似的方法是定义序列

\(\mathscr{A}_k \mathscr{U}_{n+1} = \mathscr{F}^{(J)} - \mathscr{B}_k p_n, \quad p_{n+1} = p_n + \rho \mathscr{B}_k^T \mathscr{U}_{n+1}.\) [2.53]

这里，给定已知 $\mathscr{U}_n, p_n$，我们将 $\mathscr{U}_{n+1}$ 确定为 $\mathscr{U} \mapsto \mathscr{L}(\mathscr{U}, p_n)$ 的极小化器，然后使用梯度算法的一个步长更新 $p_{n+1}$（沿着 $\nabla_p \mathscr{L}(\mathscr{U}_{n+1}, p_n)$ 的方向，步长为 $\varrho$）。现在只有一个参数 $\varrho > 0$。然而，该方法每次迭代都需要求解一个线性系统。一方面，这些系统的规模相对于 (2.50) 有所减小；另一方面，矩阵 $\mathscr{A}_k$ 的结构可能比完整系统 [2.50] 更有利，从而能够使用更高效的求解方法。这些评论促使引入 Uzawa 迭代算法 [2.53]。

## 定理 2.19

设 $\lambda_m > 0$ 为 $\mathscr{A}_k$ 的最小特征值。若

\(0 < \varrho < \frac{2\lambda_m}{\|\mathscr{B}_k\|^2},\) [2.54]

则由 (2.53) 定义的序列 $(\mathscr{U}_n, p_n)_{n \in \mathbb{N}}$ 收敛到 $(\mathscr{U}, P)$，即 [2.50] 的一个解。

### 证明

写 $e_n = \mathscr{U}_n - \mathscr{U}$ 和 $r_n = p_n - P$，我们有

\(\mathscr{A}_k e_{n+1} + \mathscr{B}_k r_n = 0, \quad r_{n+1} = r_n + \rho \mathscr{B}_k^T e_{n+1}.\)

由此可得

$$\|r_{n+1}\|^2 = \|r_n\|^2 + \rho^2 \|\mathscr{B}_k^T e_{n+1}\|^2 + 2\rho \mathscr{B}_k^T e_{n+1} \cdot r_n$$
$$= \|r_n\|^2 + \rho^2 \|\mathscr{B}_k^T e_{n+1}\|^2 + 2\rho e_{n+1} \cdot \mathscr{B}_k r_n$$
$$= \|r_n\|^2 + \rho^2 \|\mathscr{B}_k^T e_{n+1}\|^2 - 2\rho \mathscr{A}_k e_{n+1} \cdot e_{n+1}.$$

我们由此得到以下估计：

$$\|r_{n+1}\|^2 \le \|r_n\|^2 - \rho(2\lambda_m - \rho\|\mathscr{B}_k^T\|^2)\|e_{n+1}\|^2. \quad [2.55]$$

条件 [2.54] 确保序列 $\|r_n\|^2$ 单调递减，因此具有正或零的极限。在 (2.55) 中令 $n \to \infty$，我们得到 $\lim_{n \to \infty} \|e_n\| = 0$。由于序列 $(p_n)_{n \in \mathbb{N}}$ 有界，它至少有一个极限为 $\bar{p}$ 的收敛子序列，回到 [2.53]，我们有 $\mathscr{A}_k \mathcal{U} + \mathscr{B}_k \bar{p} = \mathscr{F}^{(J)}$。通过回忆 (2.50) 解的唯一性来得出结论：$\bar{p} = P$ 且整个序列收敛于该极限。

另一种方法可以避免引入向量 $P$，它通过惩罚法处理约束。设 $0 < \varepsilon \ll 1$ 为一个给定参数，在实践中设计为“小”。我们确定 $\mathcal{U}_\varepsilon$，作为泛函在 $\mathbb{R}^{2J+1}$ 上的一个极小化器

$$\mathcal{V} \longmapsto \mathcal{J}(\mathcal{V}) + \frac{1}{2\varepsilon} \|\mathcal{B}_k^T \mathcal{V}\|^2.$$

注意，这个泛函 $\mathcal{J}$ 是严格凸的，$\mathcal{U}_\varepsilon$ 是 $\mathcal{J}$ 的一个临界点：它使 $\nabla \mathcal{J}$ 为零，因此是线性系统

$$\mathcal{A}_k \mathcal{U}_\varepsilon + \frac{1}{\varepsilon} \mathcal{B}_k \mathcal{B}_k^T \mathcal{U}_\varepsilon = \mathcal{F}^{(J)}. \quad [2.56]$$

的一个解。

该方法的价值由以下陈述给出。

## 定理 2.20

当 $\varepsilon \to 0$ 时，$\mathcal{U}_\varepsilon$ 在 $\mathbb{R}^{2J+1}$ 中收敛到 $\mathcal{U}$，并且存在一个 $P \in \mathbb{R}^{J+1}$，使得 $(\mathcal{U}, P)$ 是 (2.50) 的一个解。

### 证明

我们计算 [2.56] 与 $\mathcal{U}_\varepsilon$ 的标量积。使用柯西–施瓦茨不等式，我们得到

$$\mathcal{A}_k \mathcal{U}_\varepsilon \cdot \mathcal{U}_\varepsilon + \frac{1}{\varepsilon} \mathcal{B}_k \mathcal{B}_k^T \mathcal{U}_\varepsilon \cdot \mathcal{U}_\varepsilon = \mathcal{F}^{(J)} \cdot \mathcal{U}_\varepsilon \le \|\mathcal{F}^{(J)}\| \|\mathcal{U}_\varepsilon\|.$$

