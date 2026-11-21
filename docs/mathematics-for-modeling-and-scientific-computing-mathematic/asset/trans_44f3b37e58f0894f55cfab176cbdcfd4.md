

表示变换矩阵，使得 \(A^T A = P^T \text{diag}(\mu_1, ..., \mu_N) P\)。因此，\((A^T A x)(x) = (P^T \text{diag}(\mu_1, ..., \mu_N) P x)(x) = \sum_{j=1}^N \mu_j y_j^2\)，其中 \(y = Px\)。由于 \(|y|^2 = (Px)(Px) = (P^T P x)(x) = (x)(x) = |x|^2\)，我们由此得出 \(\|A\|^2 = \max\{\mu_j\} = \Sigma\)。对 \(A^{-1}\) 进行同样的推理可得 \((A^{-1})^T A^{-1} = (AA^T)^{-1}\)。我们由此推断 \(\|A^{-1}\|^2 = \sigma\)，从而得到 \(\text{cond}(A)\) 的所述表达式。\(\square\)

## A1.2. 谱半径

谱半径的概念是数值分析中众多结果的关键组成部分。因此，对该主题有清晰的认识是有益的。我们回顾，\(A\) 为 \(\mathcal{M}_N(\mathbb{C})\) 中的矩阵时，谱半径定义为实数

\(\rho(A) = \max \{|\lambda|, \lambda \text{ 为 } A \text{ 的特征值}\}.\)

我们总有

\(\rho(A) \le \|A\|.\)

确实，如果 \(\lambda\) 是 \(A\) 的特征值且 \(x \neq 0\) 是相关特征向量，则有 \(|\lambda x| = |\lambda| |x| = |Ax| \le \|A\| |x|\)，这蕴含了该关系。我们注意到，即使 \(A \neq 0\)，\(\rho(A)\) 也可以为零；例如，对于矩阵

\(A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}.\)

现在假设 \(S\) 是实对称矩阵；它因此在正交基下可对角化，我们可以写出 \(S = P \Lambda P^T\)，其中 \(\Lambda = \text{diag}(\lambda_1, ..., \lambda_N)\)，\(\lambda_j\) 为 \(S\) 的特征值。由此可得

\(|(Sx)(x)| = |(S P^T x)(P^T x)| \le \max_{\lambda \in \sigma(S)} |\lambda| \|P^T x\| \le \rho(S) |x|^2.\)

对于任何矩阵 \(A \in \mathcal{M}_N(\mathbb{R})\)，\(S = A^T A\) 是对称正定的（在 \((Sx)(x) = |Ax|^2 \ge 0\) 的意义上）。我们因此得到

\(0 \le |Ax|^2 = (A^T A x)(x) \le \rho(A^T A) |x|^2,\)

这导致 \(\|A\| \le \sqrt{\rho(A^T A)}\)。然而，如果 \(\mu \ge 0\) 是 \(A^T A\) 的特征值，且 \(x\) 为相关特征向量，则我们得到

\((A^T A x)(x) = \mu |x|^2 = |Ax|^2 \le \|A\|^2 |x|^2,\)

这证明了 \(\rho(A^T A) \le \|A\|^2\)。我们由此得出

\(\|A\|^2 = \rho(A^T A).\)

特别是，如果 \(A\) 是对称的，则 \(A^T A = A^2\) 的谱为 \(\{\lambda^2, \lambda \in \sigma(A)\}\)，由此我们推断出以下结论。

### 引理 A.1.2.– 设 \(A\) 为对称矩阵。因此，对于与欧几里得分量积相关的范数，有 \(\|A\| = \rho(A)\)。

### 引理 A.1.3.– 有 \(\rho(A) = \lim_{k \to \infty} \|A^k\|^{1/k}\)。

### 证明.– 我们已经看到 \(\rho(A) \le \|A\|\)，由此推断出

\(\rho(A^k) = \rho(A)^k \le \|A^k\|.\)

由此可得

\(\rho(A) \le \liminf_{k \to \infty} \|A^k\|^{1/k}.\)

接下来，对于 \(\epsilon > 0\)，我们设

\(A_\epsilon = \frac{A}{\rho(A) + \epsilon}\)

其谱半径满足

\(\rho(A_\epsilon) = \frac{\rho(A)}{\rho(A) + \epsilon} < 1.\)

我们暂时接受该性质意味着 \(\lim_{k \to \infty} A_\epsilon^k = 0\)。由此可知，我们可以找到一个整数 \(k_0\)，使得对于所有 \(k \ge k_0\)，都有 \(\|A_\epsilon^k\| \le 1\)，这意味着

\(\|A^k\|^{1/k} \le \rho(A) + \epsilon.\)

我们由此推断

\(\limsup_{k \to \infty} \|A^k\|^{1/k} \le \rho(A) + \epsilon\)

对所有 \(\epsilon > 0\) 都成立，通过令 \(\epsilon\) 趋向于 0 即可得出结论。\(\square\)

为完善论证，仍需证明以下引理。

### 引理 A.1.4.– \(\lim_{k \to \infty} A^k = 0\) 当且仅当 \(\rho(A) < 1\)。

### 证明.– 由 \(\rho(A^k) = \rho(A)^k \le \|A^k\|\) 推断，如果 \(\rho(A) > 1\)，则 \((\|A^k\|)_{k \in \mathbb{N}}\) 不能趋于 0。为建立逆命题，我们使用若尔当分解，如引理 3.2 的证明中所述。

本节最后通过建立谱半径的单调性性质来结束。

### 引理 A.1.5.– 设 \(A\) 和 \(B\) 为两个实矩阵，使得对于所有索引 \(i, j\)，都有 \(0 \le A_{ij} \le B_{ij}\)。因此，有 \(\rho(A) \le \rho(B)\)。

直接递推表明，对于所有索引 \(i, j\) 和所有整数 \(k\)，我们又有 \(0 \le [A^k]_{ij} \le [B^k]_{ij}\) 且 \(\|A^k\|_\infty \le \|B^k\|_\infty\)。由于函数 \(t \mapsto t^{1/k}\) 是单调递增的，我们由此推断

\(\rho(A) = \lim_{k \to \infty} \|A^k\|_\infty^{1/k} \le \lim_{k \to \infty} \|B^k\|_\infty^{1/k} = \rho(B).\)

## A1.3. 共轭梯度法

不论如何，线性系统的求解是用于寻找复杂问题近似解的计算算法的核心。因此，深入了解能够求解

\(Ax = b \in \mathbb{R}^N.\)

的方法的基础非常重要。

我们将读者引向 [LAS 04] 的第 4 章和第 7 章，以获取这些方法（包括直接法和迭代法）的非常详细的介绍。在此，我们假设：

矩阵 \(A\) 是对称正定的

并且仅介绍以如下方式工作的共轭梯度算法。

我们任意选择一个向量 \(x^{(0)}\) 并设置 \(e^{(0)} = y^{(0)} = b - Ax^{(0)}\)（通常非零！）。然后，使用 \(x^{(k)}\)、\(y^{(k)} \neq 0\)、\(e^{(k)} \neq 0\)：

- 设置，

\(\beta^{(k)} = \frac{e^{(k)} \cdot y^{(k)}}{Ay^{(k)} \cdot y^{(k)}}, \quad x^{(k+1)} = x^{(k)} + \beta^{(k)} y^{(k)}, \quad e^{(k+1)} = b - Ax^{(k+1)}, \quad [\text{A1.1}]\)

- 如果 \(e^{(k+1)} = 0\)，我们已找到 \(Ax = b\) 的解且算法停止；否则设置

\(\alpha^{(k)} = - \frac{Ay^{(k)} \cdot e^{(k+1)}}{Ay^{(k)} \cdot y^{(k)}}, \quad y^{(k+1)} = e^{(k+1)} + \alpha^{(k)} y^{(k)}. \quad [\text{A1.2}]\)

向量 \(e^{(k)}\) 评估第 \(k\) 阶段产生的误差。事实上，我们可以证明梯度算法在最多 \(N\) 次迭代内收敛（参见 [LAS 04, Corollary 15]）。然而，在实践中，当误差 \(|e^{(k)}|\) 低于预先设定的某个阈值 \(0 < \epsilon \ll 1\) 时，我们停止算法；我们希望这个停止条件能在“较少”的迭代次数 \(k\) 下得到满足。由于算法一次迭代的代量级为 \(N^2\) 次运算，我们因此在计算时间上获得了优势，而基于 \(LU\) 分解的方法代量级为 \(N^3\) 次运算。我们将看到矩阵 \(A\) 的条件数在共轭梯度算法性能分析中所起的作用。

分析的一个关键点在于利用矩阵 \(A\) 和 \(A^{-1}\) 允许定义标量积这一事实。我们有

\(Ay^{(k)} = Ae^{(k)} + \alpha^{(k-1)} Ay^{(k-1)}.\)

首先，由此可得

\(Ay^{(k)} \cdot y^{(k-1)} = Ae^{(k)} \cdot y^{(k-1)} + \alpha^{(k-1)} Ay^{(k-1)} \cdot y^{(k-1)} = 0\)

根据 \(\alpha^{(k-1)}\) 的定义：向量 \(y^{(k)}\) 和 \(y^{(k-1)}\) 是 \(A\)-正交的。此外，我们还有

\(\begin{aligned} Ay^{(k)} \cdot y^{(k)} &= Ae^{(k)} \cdot y^{(k)} + \alpha^{(k-1)} \times 0 = Ae^{(k)} \cdot e^{(k)} + \alpha^{(k-1)} Ae^{(k)} \cdot y^{(k-1)} \\ &= Ae^{(k)} \cdot e^{(k)} + \alpha^{(k-1)} Ay^{(k)} \cdot y^{(k-1)} - (\alpha^{(k-1)})^2 Ay^{(k-1)} \cdot y^{(k-1)} \\ &= Ae^{(k)} \cdot e^{(k)} - (\alpha^{(k-1)})^2 Ay^{(k-1)} \cdot y^{(k-1)}. \end{aligned}\)

同样，我们观察到

\(e^{(k+1)} = e^{(k)} - \beta^{(k)} Ay^{(k)}\)

这意味着

\(e^{(k+1)} \cdot y^{(k)} = e^{(k)} \cdot y^{(k)} - \beta^{(k)} Ay^{(k)} \cdot y^{(k)} = 0\)

根据 \(\beta^{(k)}\) 的定义：向量 \(e^{(k+1)}\) 和 \(y^{(k)}\) 对于通常的标量积也是正交的。但是，我们还有 \(A^{-1}e^{(k+1)} = A^{-1}e^{(k)} - \beta^{(k)}y^{(k)}\)，这导致

\(\begin{aligned} A^{-1}e^{(k+1)} \cdot e^{(k+1)} &= A^{-1}e^{(k)} \cdot e^{(k+1)} = \beta^{(k)} \times 0 \\ &= A^{-1}e^{(k)} \cdot e^{(k)} - \beta^{(k)} A^{-1}e^{(k)} \cdot Ay^{(k)} \\ &= A^{-1}e^{(k)} \cdot e^{(k)} - \beta^{(k)} e^{(k)} \cdot y^{(k)} \\ &= A^{-1}e^{(k)} \cdot e^{(k)} - \beta^{(k)} e^{(k+1)} \cdot y^{(k)} - (\beta^{(k)})^2 Ay^{(k)} \cdot y^{(k)} \\ &= A^{-1}e^{(k)} \cdot e^{(k)} - (\beta^{(k)})^2 Ay^{(k)} \cdot y^{(k)}. \end{aligned}\)

接下来的想法是评估误差的演变，该误差使用由 \(A^{-1}\) 诱导的标量积相关的范数定义。我们因此引入

\(\varepsilon^{(k+1)} = \frac{1}{2} A^{-1}e^{(k+1)} \cdot e^{(k+1)}\)

我们使用前面的关系来计算

\(\begin{aligned} \varepsilon^{(k+1)} &= \frac{1}{2} A^{-1}e^{(k)} \cdot e^{(k)} - \frac{1}{2} (\beta^{(k)})^2 Ay^{(k)} \cdot y^{(k)} \\ &= \varepsilon^{(k)} - \frac{1}{2} \frac{(e^{(k)} \cdot y^{(k)})^2}{Ay^{(k)} \cdot y^{(k)}} \\ &= \varepsilon^{(k)} - \frac{1}{2} \frac{(e^{(k)} \cdot e^{(k)})^2}{Ay^{(k)} \cdot y^{(k)}} \end{aligned}\)

因为 \(e^{(k)} \cdot y^{(k)} = e^{(k)} \cdot (e^{(k)} + \alpha^{(k-1)}y^{(k-1)}) = e^{(k)} \cdot e^{(k)}\)。我们因此得到

\(\varepsilon^{(k+1)} = \varepsilon^{(k)} - \frac{1}{2} \frac{(e^{(k)} \cdot e^{(k)})^2}{Ae^{(k)} \cdot e^{(k)} - (\alpha^{(k-1)})^2 Ay^{(k-1)} \cdot y^{(k-1)}}\)

现在，我们有

\(\begin{aligned} Ae^{(k)} \cdot e^{(k)} \ge Ae^{(k)} \cdot e^{(k)} - (\alpha^{(k-1)})^2 Ay^{(k-1)} \cdot y^{(k-1)} \\ = Ae^{(k)} \cdot e^{(k)} - \frac{(Ay^{(k-1)} \cdot e^{(k)})^2}{Ay^{(k-1)} \cdot y^{(k-1)}} \ge 0, \end{aligned}\)

