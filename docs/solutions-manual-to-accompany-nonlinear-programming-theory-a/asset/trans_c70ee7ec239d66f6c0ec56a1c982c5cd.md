

注意，\(\vec{x} + \frac{1}{\lambda_n} y \in S_1, z \in S_2, \text{且 } x_n \in conv(S), \forall n\)。此外，令 \(\{z_n\} \to 0^+\)，则得到 \(\{x_n\} \to y + z \equiv x\)，因此根据定义 \(x \in cconv(S)\)。证明完毕。\(\square\)

### 2.21 a.
\(S\) 的极点由两个定义约束的交点确定，求解 \(x_1\) 和 \(x_2\) 关于 \(x_3\) 得到

\(x_1 = -1 \pm \sqrt{5-2x_3}, x_2 = \frac{3-x_3 \mp \sqrt{5-2x_3}}{2}, \text{where } x_3 \le \frac{5}{2}.\)

为刻画 \(S\) 的极方向，首先注意，对于任何固定的 \(x_3\)，\(S\) 都是有界的。因此，任何极方向都必须满足 \(d_3 \neq 0\)。此外，\(x_3\) 在 \(S\) 上的最大值容易验证为有界。因此，我们可以设 \(d_3 = -1\)。再者，若 \(\bar{x} \equiv (0,0,0)\) 且 \(d = (d_1, d_2, -1)\)，则 \(\bar{x} + \lambda d \in S, \forall \lambda > 0\) 意味着

\(d_1 + 2d_2 \le 1 \quad (1)\)

且 \(4\lambda d_2 \ge \lambda^2 d_1^2\)，即 \(4d_2 \ge \lambda^2 d_1^2, \forall \lambda > 0\)。因此，若 \(d_1 \neq 0\)，则会有 \(d_2 \to \infty\)，所以（对于有界方向分量）必须有 \(d_1 = 0\) 且 \(d_2 \ge 0\)。因此结合 (1)，对于极方向，我们可以取 \(d_2 = 0\) 或 \(d_2 = 1/2\)，从而得到 \((0,0,-1)\) 和 \((0, \frac{1}{2}, -1)\) 作为 \(S\) 的极方向。

### b.
由于 \(S\) 是 \(R^3\) 中的多面体，其极点由三个线性无关的定义超平面的交点确定的可行解给出，其中一个必须是等式限制 \(x_1 + x_2 = 1\)。在剩余四个定义约束中选取两个的六种可能选择中，我们得到由四种这样的选择定义的极点（易验证），从而得到 \((0, 1, \frac{1}{2}), (1, 0, \frac{3}{2}), (0,1,0)\) 和 \((1,0,0)\) 作为 \(S\) 的四个极点。\(S\) 的极方向由 \(D \equiv \{(d_1, d_2, d_3) : d_1 + d_2 + 2d_3 \le 0, d_1 + d_2 = 0, d_1 + d_2 + d_3 = 1, d \ge 0\}\) 的极点给出，而 \(D\) 为空。因此，\(S\) 没有极方向（即，\(S\) 是有界的）。

### c.
从 \(S\) 的图中容易看出，\(S\) 的极点由 \((0, 0)\)，加上圆边界 \(x_1^2 + x_2^2 = 2\) 上位于点 \((-\sqrt{2/5}, 2\sqrt{2/5})\) 和 \((\sqrt{2/5}, 2\sqrt{2/5})\) 之间的所有点（包括两个端点）给出。此外，由于 \(S\) 是有界的，它没有极方向。

### 2.24
通过作图（或检查成对的线性无关活跃约束），可知 \(S\) 的极点由 \((0, 0), (3, 0)\) 和 \((0, 2)\) 给出。此外，\(S\) 的极方向由 \(D = \{(d_1, d_2) : -d_1 + 2d_2 \le 0, d_1 - 3d_2 \le 0, d_1 + d_2 = 1, d \ge 0\}\) 的极点给出，容易得到为 \((\frac{2}{3}, \frac{1}{3})\) 和 \((\frac{3}{4}, \frac{1}{4})\)。现在，令

$$ \begin{bmatrix} 4 \\ 1 \end{bmatrix} = \begin{bmatrix} \bar{x}_1 \\ \bar{x}_2 \end{bmatrix} + \bar{\lambda} \begin{bmatrix} 3/4 \\ 1/4 \end{bmatrix}, \text{ where } \begin{bmatrix} \bar{x}_1 \\ \bar{x}_2 \end{bmatrix} = \mu \begin{bmatrix} 3 \\ 0 \end{bmatrix} + (1-\mu) \begin{bmatrix} 0 \\ 2 \end{bmatrix}, $$

对于 \((\mu, \lambda) > 0\)。求解，得到 \(\mu = 7/9\) 和 \(\lambda = 20/9\)，从而得到

$$ \begin{bmatrix} 4 \\ 1 \end{bmatrix} = \frac{7}{9} \begin{bmatrix} 3 \\ 0 \end{bmatrix} + \frac{2}{9} \begin{bmatrix} 0 \\ 2 \end{bmatrix} + \frac{20}{9} \begin{bmatrix} 3/4 \\ 1/4 \end{bmatrix}. $$

### 2.31
线性代数中的以下结果在此证明中非常有用：(*) 具有一行全为 1 的 \((m+1) \times (m+1)\) 矩阵 \(G\) 可逆，当且仅当 \(G\) 的其余 \(m\) 行线性无关。换句话说，若 \(G = \begin{bmatrix} B & a \\ e' & 1 \end{bmatrix}\)，其中 \(B\) 是 \(m \times m\) 矩阵，\(a\) 是 \(m \times 1\) 向量，\(e\) 是 \(m \times 1\) 全 1 向量，则 \(G\) 可逆，当且仅当 \(B\) 可逆。此外，若 \(G\) 可逆，则 \(G^{-1} = \begin{bmatrix} M & g \\ k' & f \end{bmatrix}\)，其中 \(M = B^{-1}(I + \frac{1}{\alpha} ae'B^{-1})\)，\(g = -\frac{1}{\alpha} B^{-1} a\)，\(k' = -\frac{1}{\alpha} e'B^{-1}\)，\(f = \frac{1}{\alpha}\)，且 \(\alpha = 1 - e'B^{-1}a\)。

根据定理 2.6.4，\(n\) 维向量 \(d\) 是 \(D\) 的极点，当且仅当矩阵 \(\begin{bmatrix} A \\ e' \end{bmatrix}\) 可分解为 \([B_D \ N_D]\)，使得 \(\begin{bmatrix} d_B \\ d_N \end{bmatrix}\)，其中 \(d_N = 0\) 且 \(d_B = B_D^{-1} b_D \ge 0\)，其中 \(b_D = \begin{bmatrix} 0 \\ 1 \end{bmatrix}\)。根据上述性质 (*)，矩阵 \(\begin{bmatrix} A \\ e' \end{bmatrix}\) 可分解为 \([B_D \ N_D]\)，其中 \(B_D\) 为非奇异矩阵，当且仅当 \(A\) 可分解为 \([B \ N]\)，其中 \(B\) 是 \(m \times m\) 可逆矩阵。因此，矩阵 \(B_D\) 必然形如 \(\begin{bmatrix} B & a_j \\ e' & 1 \end{bmatrix}\)，其中 \(B\) 是 \(A\) 的 \(m \times m\) 可逆子矩阵。应用上述关于 \(G\) 逆的公式，得到

\( d_B = B_D^{-1} b_D = \begin{bmatrix} -\frac{1}{\alpha} B^{-1} a_j \\ \frac{1}{\alpha} \end{bmatrix} = \frac{1}{\alpha} \begin{bmatrix} -B^{-1} a_j \\ 1 \end{bmatrix}, \)

其中 \(\alpha = 1 - e' B^{-1} a_j\)。注意，\(d_B \ge 0\) 当且仅当 \(\alpha > 0\) 且 \(B^{-1} a_j \le 0\)。此结果结合定理 2.6.6 得出结论：\(d\) 是 \(D\) 的极点，当且仅当 \(d\) 是 \(S\) 的极方向。

因此，为刻画 \(D\) 的极点，我们可以考察 \(\begin{bmatrix} A \\ e' \end{bmatrix}\) 的基，其数量受从 \(n\) 中选取 \((m+1)\) 列的方式数限制，即

\(\binom{n}{m+1} = \frac{n!}{(m+1)!(n-m-1)!},\)

这比定理 2.6.6 的推论中的数量少了 \(\frac{1}{(m+1)}\) 倍。

## 2.42 问题 P：最小化 \(\{c'x : Ax = b, x \ge 0\}\)。

（齐次）问题 D：最大化 \(\{b'y : A'y \le 0\}\)。问题 P 无可行解，当且仅当系统 \(Ax = b, x \ge 0\) 不相容。也就是说，根据 Farkas 定理（定理 2.4.5），这发生当且仅当系统 \(A'y \le 0, b'y > 0\) 有解，即当且仅当对偶问题的齐次版本无界。\(\square\)

## 2.45 考虑下列原始与对偶 LP 对，其中 \(e\) 是 \(\mathbb{R}^m\) 中的全 1 向量：

| | P: 最大化 | D: 最小化 |
|---|---|---|
| | \(e'p\) | \(0'x\) |
| 受约束于 | \(A'p = 0\) | \(Ax \ge e\) |
| | \(p \ge 0\)。 | \(x\) 无限制。 |

那么，系统 2 有解 \(\Leftrightarrow P\) 无界。（取系统 2 的任意可行解，将其乘以标量 \(\lambda\)，并令 \(\lambda \to \infty\)）\(\Leftrightarrow D\) 无可行解（因为 \(P\) 是齐次的）\(\Leftrightarrow \exists\) \(Ax > 0\) 有解 \(\Leftrightarrow \exists\) \(Ax < 0\) 有解。\(\square\)

## 2.47 考虑系统 \( A'y = c, y \ge 0 \)：

- \( 2y_1 + 2y_2 = -3 \)
- \( y_1 + 2y_2 = 1 \)
- \( -3y_1 = -2 \)
- \( (y_1, y_2) \ge 0 \)。

第一个方程与 \( (y_1, y_2) \ge 0 \) 冲突。因此，该系统无解。根据 Farkas 定理，我们得出结论：系统 \( Ax \le 0, c'x > 0 \) 有解。

## 2.49 \((\Rightarrow)\) 我们表明，若系统 2 有解，则系统 1 不相容。假设系统 2 相容，并令 \( y_0 \) 为其解。

若系统 1 有解，设为 \( x_0 \)，则必有 \( x'_0 A' y_0 = 0 \)。然而，由于 \( x'_0 A' = c' \)，此结果导出 \( c' y_0 = 0 \)，从而与 \( c' y_0 = 1 \) 矛盾。因此，系统 1 必不相容。

\((\Leftarrow)\) 在此部分，我们表明，若系统 2 无解，则系统 1 有解。假设系统 2 无解，并令 \( S = \{(z_1, z_0) : z_1 = -A'y, z_0 = c'y, y \in \mathbb{R}^m \} \)。则 \( S \) 是一个非空凸集，且 \( (z_1, z_0) = (0, 1) \notin S \)。因此，存在非零向量 \( (p_1, p_0) \) 和实数 \( \alpha \)，使得对任意 \( (z_1, z_0) \in S \) 有 \( p'_1 z_1 + p_0 z_0 \le \alpha < p'_1 0 + p_0 \)。根据 \( S \) 的定义，这意味着对任意 \( y \in \mathbb{R}^m \) 有 \( -p'_1 A' y + p_0 c'y \le \alpha < p_0 \)。特别是，当 \( y = 0 \) 时，得到 \( 0 \le \alpha < p_0 \)。接下来，注意到由于 \(\alpha\) 非负且 \( (-p'_1 A' + p_0 c')y \le \alpha \) 对任意 \( y \in \mathbb{R}^m \) 成立，则必有 \( -p'_1 A' + p_0 c' = 0 \)（否则可轻易选取 \( y \) 使该不等式被违反）。我们已表明存在向量 \( (p_1, p_0) \)，其中 \( p_0 > 0 \)，使得 \( Ap_1 - p_0 c = 0 \)。令 \( x = \frac{1}{p_0} p_1 \)，则得出 \( x \) 求解了系统 \( Ax - c = 0 \)。这表明系统 1 有解。\(\square\)

