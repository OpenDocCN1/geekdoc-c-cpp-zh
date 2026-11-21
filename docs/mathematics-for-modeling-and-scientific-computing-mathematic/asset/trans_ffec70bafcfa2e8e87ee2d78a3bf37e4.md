

然而，对于每个 $z \in \mathbb{C}$，我们有 $\text{Re}(z) \le |z|$，当且仅当 $z \in \mathbb{R}^+$ 时取等号。由此可知，对于 $j \ne \ell \in \{1, \dots, n\}^2$，我们有 $\text{Re}(\overline{w_j}w_k) = |w_j||w_k|$ 且 $\overline{w_j}w_j \in \mathbb{R}^+$。我们区分以下两种情况：

- 如果 $w_1 = \dots = w_n = 0$，则 $\theta = 0$ 成立；
- 否则，令 $\ell \in \{1, \dots, n\}$，使得 $w_\ell \ne 0$，且 $\theta \in [0, 2\pi[$，使得 $w_\ell = e^{i\theta}|w_\ell|$。令 $j \ne \ell$。如果 $w_j = 0$，我们总可以写成 $w_j = e^{i\theta}|w_j|$。否则，我们可以写成 $w_j = e^{i\theta_j}|w_j|$，其中 $0 \le \theta_j < 2\pi$，这样，根据上述讨论，我们有

$\text{Re}(\overline{w_j}w_k) = |w_j||w_k| \cos(\theta - \theta_j) = |w_j||w_k|$

这意味着 $\theta - \theta_j$ 的形式为 $2m\pi$，其中 $m \in \mathbb{Z}$。事实上，由此可得 $\theta_j = \theta$。

在两种情况下，我们都找到了一个实数 $\theta \in [0, 2\pi[$，使得对所有 $j \in \{1, \dots, n\}$，都有 $w_j = e^{i\theta}|w_j|$。

对于 $z = (z_1, \dots, z_n) \in \mathbb{C}^n$，我们令 $|z|$ 表示坐标向量 $|z_1|, \dots, |z_n|$。$A|z|$ 的坐标为 $(\sum_{j=1}^n a_{k,j}|z_j|)_{k \in \{1, \dots, n\}}$，而 $|Az|$ 的坐标为 $((\sum_{j=1}^n a_{k,j}z_j)_k)_{k \in \{1, \dots, n\}}$。如果 $Az = A|z|$，则有 $|\sum_{j=1}^n a_{1,j}z_j| = \sum_{j=1}^n a_{1,j}|z_j|$。因此，我们可以将引理 1.9 应用于坐标向量 $w_j = a_{1,j}z_j$，从而存在 $\theta \in [0, 2\pi[$，使得对所有 $j \in \{1, \dots, n\}$，都有 $a_{1,j}z_j = e^{i\theta}|a_{1,j}z_j|$。然而，对于所有 $j \in \{1, \dots, n\}$，$a_{1,j} > 0$，所以 $z_j = e^{i\theta}|z_j|$。反之，如果存在 $\theta \in [0, 2\pi[$，使得对所有 $j \in \{1, \dots, n\}$，都有 $z_j = e^{i\theta}|z_j|$，那么

$\forall k \in \{1, \dots, n\}, \quad \left| \sum_{j=1}^n a_{k,j}z_j \right| = \sum_{j=1}^n a_{k,j}|z_j|$

这证明了 $A|z| = |Az|$ 当且仅当存在 $\theta \in [0, 2\pi[$，使得对每个 $j \in \{1, \dots, n\}$，都有 $z_j = e^{i\theta}|z_j|$。

我们将使用这样一个事实：对于每个向量 $z \in \mathbb{C}^n$，都有

$\left| \sum_{j=1}^n a_{k,j}z_j \right| \le \sum_{j=1}^n a_{k,j}|z_j| \quad \text{对所有 } k \in \{1, \dots, n\} \quad [1.18]$

换言之，$A|z| - |Az| \in \mathbb{C}$。我们知道 $\text{Ker}(A - \rho\mathbb{I})$ 包含一个坐标严格为正的向量 $x$，我们已经假设其归一化使得 $|x| = 1$。我们将论证分解如下：

- 令 $z$ 成为 $A$ 对应于特征值 $\lambda \in \mathbb{C}$ 的特征向量。根据方程 [1.18]，我们有 $|Az| = |\lambda||z| \le A|z|$，这证明了 $|\lambda| \le \rho$。$A$ 的谱包含在半径为 $\rho$ 的圆盘中，因此 $\rho$ 即为谱半径。

- 我们首先假设 $\lambda = \rho$ 且 $z \neq 0$ 满足 $(x|z) = 0$。那么，$|z| \in \mathcal{C} \setminus \{0\}$ 且 $|Az| = \rho|z|$。根据方程 [1.18]，我们有 $A|z| = |Az| = A|z| - \rho|z| \in \mathcal{C}$。然而，我们看到这实际上意味着 $A|z| = \rho|z| = |Az|$。因此我们可以推断存在 $\theta \in [0, 2\pi[$，使得 $z = e^{i\theta}|z|$。回到正交条件，可得 $(x|z) = e^{-i\theta} \sum_{k=1}^n |x_k| = 0$，由于 $x_k$ 严格为正，这是不可能的。因此，我们必然有 $z = 0$。

- 对于每个 $z \in \text{Ker}(A - \rho\mathbb{I})$，我们可以将其分解为 $z = \alpha x + w$，其中 $\alpha \in \mathbb{C}$ 且 $(w|x) = 0$。因此，$w = z - \alpha x \in \text{Ker}(A - \rho\mathbb{I})$，且上述讨论表明 $w = 0$。这样一来，我们推断出

\[
\text{Ker}(A - \rho\mathbb{I}) = \text{Span}\{x\}.
\]

- 最后，令 $\lambda \neq \rho$ 成为一个特征值，使得 $|\lambda| = \rho$，并令 $z$ 成为相关的特征向量。因此，根据方程 [1.18]，$A|z| - |Az| = A|z| - \rho|z| \in \mathcal{C}$。这意味着 $|z| \in \text{Ker}(A - \rho\mathbb{I}) = \text{Span}\{x\}$；此外，存在 $\theta \in [0, 2\pi[$，使得 $z = e^{i\theta}|z|$。由此可得 $z \in \text{Span}\{x\}$，这与 $\lambda \neq \rho$ 矛盾。最后，对于 $A$ 的每个特征值，我们有

\[
|\lambda| < \rho.
\]

令 $v$ 成为属于 $\mathcal{C}$ 且与 $A$ 的特征值 $\lambda$ 相关联的 $A$ 的特征向量，并令 $\phi$ 成为与特征值 $\rho$ 相关联的 $A^T$ 且坐标严格为正的特征向量。$\phi$ 存在是因为 $A$ 和 $A^T$ 有相同的特征值，且 $A^T$ 的系数严格为正：因此对 $A$ 得到的结果也适用于 $A^T$。于是，$\phi^T Av = \lambda \phi^T v = \lambda \phi \cdot v = (A^T \phi)^T v = \rho \phi \cdot v$。然而，由于 $v$ 和 $\phi$ 属于 $\mathcal{C}$ 且 $v \neq 0$，$\phi$ 有严格为正的坐标，且我们有 $\phi \cdot v > 0$。由此可得 $\lambda = \rho$，且

\[
v \in \text{Ker}(A - \rho\mathbb{I}) = \text{Span}\{x\},
\]

这完成了定理 1.113 的证明。

## 推论 1.6 的证明

对于 $n \in \mathbb{N} \setminus \{0\}$，我们令

\[
A^{(n)} = A + \frac{1}{n} E,
\]

其中 $E$ 是所有系数均等于 1 的矩阵。定理 1.13 适用于 $A_n$，因为其系数严格为正。因此，存在 $\rho^{(n)} = \rho(A^{(n)}) > 0$ 和一个坐标严格为正的特征向量 $x^{(n)}$，使得

\[
A^{(n)}(x^{(n)}) = \rho^{(n)}(x^{(n)}), \quad |x^{(n)}| = 1. \quad [1.19]
\]

利用引理 A1.2 中陈述的谱半径单调性性质，我们有

\(\rho(A) \le \rho(A^{(m)}) = \rho^{(m)} \le \rho(A^{(n)}) = \rho^{(n)} \quad \text{对所有 } m \ge n.\)

序列 $(\rho^{(n)})_{n \in \mathbb{N} \setminus \{0\}}$ 是非递增的，并且在 $n \to \infty$ 时有一个极限，记为 $\bar{\rho}$。我们注意到 $\bar{\rho} \ge \rho(A)$。此外，由于序列 $(x^{(n)})_{n \in \mathbb{N} \setminus \{0\}}$ 是有界的，Bolzano-Weierstrass 定理允许我们提取一个收敛子序列：我们记其极限为 $\lim_{\ell \to \infty} x^{(n_\ell)} = \bar{x}$。$\bar{x}$ 的坐标是非负的。最后，通过在方程 [1.19] 中取极限 $\ell \to \infty$，我们得到

\(A\bar{x} = \bar{\rho}\bar{x}, \quad |\bar{x}| = 1.\)

因此，$\bar{x} \neq 0$ 是 $A$ 的一个特征向量，与特征值 $\bar{\rho} \ge \rho(A)$ 相关联，这意味着 $\bar{\rho} = \rho(A)$。

事实上，在这些陈述中，关键概念是 *不可减性*，它与矩阵 $A$ 的图的连通性有关：矩阵 $A \in \mathcal{M}_n$ 与一个由 $n$ 个顶点组成的图相关联，当 $A_{i,j} \neq 0$ 时，一条边连接顶点 $i$ 和 $j$。此外，我们说 $A$ 是不可减的，如果对于每个有序对 $(i,j)$，都存在一条路径（即一系列这样的边）连接 $i$ 到 $j$。表述这一性质的另一种方式是说，对于每个 $i,j$，都存在一个整数 $k(i,j)$，使得 $[A^{k(i,j)}]_{i,j} > 0$。满足该准则的最小整数 $k(i,j)$ 被称为连接 $i$ 到 $j$ 的路径的 *路径长度*。对于具有非负系数的不可减矩阵 $A$，通过展开

\((\mathbb{I} + A)^k = \sum_{m=0}^k C_k^m A^m, \quad C_k^m = \frac{k!}{m!(k-m)!}\)

我们意识到，对于足够大的 $k$，$(\mathbb{I} + A)^k$ 的所有系数都是严格为正：$\mathbb{I} + A$ 是原始的（并且，显然，逆命题也成立）。因此，推论 1.7 适用于 $\mathbb{I} + A$，其谱半径记为 $\rho$。特别是，$\rho - 1$ 是 $A$ 的特征值，相关的特征子空间由一个坐标严格为正的特征向量 $x$ 张成。我们回顾 Perron-Frobenius 定理的证明，$\rho$ 可以由以下方式表征：

\(\rho^k = \max \{ t \ge 0, \text{ 使得存在 } x \in \mathcal{C} \setminus \{0\} \text{ 满足 } (\mathbb{I} + A)^k x - tx \in \mathcal{C} \}.\) [1.20]

我们还注意到 $\rho > 1$。确实，如果 $x$ 指定 $(\mathbb{I} + A)$ 的具有严格为正坐标且由 $\|x\|_\infty = 1$ 归一化的特征向量，并假设 $x_{i_0} = 1$，我们得到，对于足够大的 $k$，

\(\rho^k x_{i_0} = \rho^k \left[ (\mathbb{I} + A)^k x \right]_{i_0} = x_{i_0} + \sum_{m=1}^k \sum_{\ell=1}^n C_k^m [A^m]_{i_0, \ell} x_\ell > x_{i_0} = 1.\)

