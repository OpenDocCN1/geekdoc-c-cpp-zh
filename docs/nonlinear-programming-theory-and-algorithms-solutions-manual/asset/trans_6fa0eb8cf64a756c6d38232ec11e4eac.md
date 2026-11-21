

## 8.19

令 \( y \equiv K_k^2 \ge 0 \)，并注意到 \( \alpha > 1 \)，定义 \( g(y) \equiv \frac{y}{(y + \alpha^3)(y + \alpha)} \)。

我们需要证明 \( g(y) \) 在 \( y \ge 0 \) 上在 \( y = \alpha^2 \) 处取得最大值。

对 \( g \) 求导，我们得到

\( g'(y) = \frac{\alpha^4 - y^2}{[(y + \alpha^3)(y + \alpha)]^2} \)。

令其为零唯一地得到 \( y = \alpha^2 \)。此外，我们得到

\( g''(y) = \frac{-2(y + \alpha^3)(y + \alpha)[\alpha^5 + \alpha^7 + y(3\alpha^4 - y^2)]}{[(y + \alpha^3)(y + \alpha)]^4} \)。

因此，至少在 \( 0 \le y \le \sqrt{3}\alpha^2 \) 上，\( g \) 是凹的，所以 \( g \) 在区间 \( [0, \sqrt{3}\alpha^2] \) 上在 \( y = \alpha^2 \) 处取得最大值。但对于 \( y \ge \sqrt{3}\alpha^2 \)，我们得到 \( g'(y) < 0 \)，即 \( g \) 是递减的。因此，\( g \) 在 \( y \ge 0 \) 上在 \( y = \alpha^2 \) 处取得最大值。

## 8.21

首先，让我们建立 Kantorovich 不等式。由于矩阵 \( H \) 是对称正定的，存在矩阵 \( Q \) 和 \( D \)，其中 \( Q \) 是正交的，\( D \) 是对角矩阵，其正对角线元素由 \( H \) 的特征值 \( 0 < d_1 \le d_2 \le ... \le d_n \) 给出，使得 \( H = QDQ' \)。现在，考虑非奇异线性变换 \( x = Qy \)。然后，注意到由于 \( Q \) 是正交的，即 \( Q^{-1} = Q' \)，所以 \( Q'Q = I \)，我们得到

\[
x'x = y'Q'Qy = y'y
\]
\[
x'Hx = y'Q'[QDQ']Qy = y'Dy
\]
和
\[
x'H^{-1}x = y'Q'[QD^{-1}Q']Qy = y'D^{-1}y.
\]

因此 Kantorovich 不等式的左边等于

\( f(y) \equiv \frac{(y'y)^2}{(y'Dy)(y'D^{-1}y)} \) 对于 \( y \in R^n \)。

现在，注意到对于任何 \( \alpha > 0 \) 都有 \( f(\alpha y) = f(y) \)，我们可以不失一般性地将注意力限制在 \( \|y\| = 1 \) 的 \( y \) 上，因此，我们需要等价地证明

\(\min_{\|y\|=1} \left[ \frac{1}{(y^T D y)(y^T D^{-1} y)} \right] \ge \frac{4\alpha}{(1+\alpha)^2}\)

即，\(\max_{\|y\|=1} [(y^T D y)(y^T D^{-1} y)] \le \frac{(1+\alpha)^2}{4\alpha}\)。(1)

对于任何归一化向量 \( y \)，表达式 \( y^T D y = \sum_{i=1}^n d_i y_i^2 \) 只是 \( d_1, ..., d_n \) 的凸组合，也就是说，它表示区间 \( [d_1, d_n] \) 中的某个值，其中 \( d_1 \) 和 \( d_n \) 分别是 \( H \) 的最小和最大特征值。因此，对于任何固定的 \( y \)，存在唯一的 \( \beta \in [0, 1] \) 使得 \( y^T D y = \beta d_1 + (1 - \beta) d_n \)，通过代数，我们有 \( \beta = \sum_i y_i^2 \frac{(d_n - d_i)}{(d_n - d_1)} \)。

同样，\( y^T D^{-1} y = \hat{\beta} (\frac{1}{d_1}) + (1 - \hat{\beta}) (\frac{1}{d_n}) \)，其中 \( \hat{\beta} = \sum_i y_i^2 \left[ \begin{matrix} \frac{1}{d_1} - \frac{1}{d_i} \\ \frac{1}{d_1} - \frac{1}{d_n} \end{matrix} \right] = \sum_i y_i^2 \frac{(d_n - d_i)}{(d_n - d_1)} \cdot \frac{d_1}{d_i} \)。

因此，由于 \( d_i / d_1 \le 1, \forall i \)，我们有 \( \hat{\beta} \le \beta \)。进而，由于 \( \frac{1}{d_1} \ge \frac{1}{d_n} \)，我们得到 \( y^T D^{-1} y \le \beta (\frac{1}{d_1}) + (1 - \beta) (\frac{1}{d_n}) \)。因此，对于 (1) 的左边，我们得到

\(\min_{\|y\|=1} [(y^T D y)(y^T D^{-1} y)] \le \max_{0 \le \beta \le 1} \left[ \beta d_1 + (1 - \beta) d_n \right] \left[ \beta \left( \frac{1}{d_1} \right) + (1 - \beta) \left( \frac{1}{d_n} \right) \right]\)
\(= \max_{0 \le \beta \le 1} \left[ - \frac{(\alpha - 1)^2}{\alpha} \beta^2 + \frac{(\alpha - 1)^2}{\alpha} \beta + 1 \right].\) (2)

其中 \(\alpha \equiv d_n / d_1\)。最后极大化目标中的凹函数在 \(\beta = 1/2\) 时取得最大值，其值为 \(\frac{(\alpha - 1)^2}{4\alpha} + 1 = \frac{(\alpha + 1)^2}{4\alpha}\)，因此由 (2) 可知 (1) 成立。这建立了 Kantorovich 不等式。

对于收敛速率的界，我们随后对任何 \(x \in R^n\) 有
\[
1 - \frac{(x'x)^2}{(x'Hx)(x'H^{-1}x)} \le 1 - \frac{4\alpha}{(1+\alpha)^2} = \frac{1-2\alpha+\alpha^2}{(1+\alpha)^2} = \frac{(\alpha-1)^2}{(\alpha+1)^2}
\]
这从而建立了 (8.18)。\(\square\)

## 8.23 作者注

这是一个适合作为项目练习布置给学生的好问题，因为它很好地说明了部分 a - h 中不同算法方案的数值行为，揭示了病态条件对这些方法的影响。请注意，该问题的最优解由 \((1, 1, ..., 1)\) 给出，目标值等于零。

## 8.27

由于 \(f(x + \lambda d_j)\) 在 \(\lambda \in R\) 上的最小值发生在 \(\lambda = 0\) 处，\(\forall j = 1, ..., n\)，我们有
\[
\frac{d}{d\lambda} f(x + \lambda d_j) \big|_{\lambda=0} = \nabla f(x)' d_j = 0, \forall j = 1, ..., n,
\]
即，\(D \nabla f(x) = 0\)，其中 \(D\) 是一个 \(n \times n\) 矩阵，其行由 \(d'_1, ..., d'_n\) 给出。由于 \(d'_1, ..., d'_n\) 是线性无关的，我们有 \(D\) 是非奇异的，这因此意味着 \(\nabla f(x) = 0\)。然而，这并不意味着 \(f\) 在 \(x\) 处有局部最小值（例如，参见 Figure 4.1，其中 \(x = (0, 0)\)，\(d_1 = (1, 0)\)，\(d_2 = (0, 1)\)）。

## 8.28

由于 \(H\) 是 \(n \times n\) 对称矩阵，它有 \(n\) 个实特征值 \(\lambda_1, ..., \lambda_n\) 及其对应的 \(n\) 个正交（因此线性无关）特征向量或特征向量 \(d_1, ..., d_n\)，使得 \(H d_i = \lambda_i d_i, \forall i = 1, ..., n\)。对于任何 \(i \neq j \in \{1, ..., n\}\)，我们因此有 \(d'_i H d_j = \lambda_j d'_i d_j = 0\)，所以 \(d_1, ..., d_n\) 是 \(H\)-共轭的。

## 8.32

### a.

我们通过归纳法建立此结果。首先，考虑 \(d_1\) 和 \(d_2\)，其中 \(d_1 = a_1\) 且 \(d_2 = a_2 - \left[ \frac{d_1^t H a_2}{d_1^t H d_1} \right] d_1\)。然后，我们有

\[
d_1^t H d_2 = d_1^t H a_2 - \left[ \frac{d_1^t H a_2}{d_1^t H d_1} \right] (d_1^t H d_1) = 0.
\]

此外，\(d_1\) 和 \(d_2\) 是线性无关的，因为 \(a_2\) 不属于由 \(a_1 \equiv d_1\) 张成的一维空间。现在，通过归纳法假设 \(d_1, \dots, d_{k-1}\) 是线性无关的，且 \(d_i^t H d_j = 0, \forall i \neq j \in \{1, \dots, k-1\}\) 对于某些 \(3 \le k \le n\)，并考虑 \(d_k\) 的情况。注意 \(d_1, \dots, d_{k-1}\) 位于由线性无关向量 \(a_1, \dots, a_{k-1}\) 张成的 \((k-1)\) 维空间中，但由于 \(a_k\) 不属于此空间，我们有 \(d_1, \dots, d_k\) 是线性无关的。因此，为了完成证明，我们需要证明 \(d_p^t H d_k = 0, \forall p = 1, \dots, k-1\)。因此，考虑任意 \(p \in \{1, \dots, k-1\}\)。我们有

\[
d_p^t H d_k = d_p^t H a_k - \sum_{i=1}^{k-1} \left( \frac{d_i^t H a_k}{d_i^t H d_i} \right) d_i^t H d_i
\]
\[
= d_p^t H a_k - \left( \frac{d_p^t H a_k}{d_p^t H d_p} \right) d_p^t H d_p
\]
\([\text{因为 } d_p^t H d_i = 0, \forall i \in \{1, \dots, k-1\}, i \neq p]\)。

这建立了 H-共轭结果。

### b.

由于向量 \(a_1 \dots a_n\) 是 \(R^n\) 中的单位向量，且每个 \(d_k\) 是向量 \(a_j\)（\(1 \le i \le k\)）的某个线性组合，我们显然有 \(D\) 是上三角矩阵。此外，\(d_k\) 的第 \(k\) 行中唯一的非零元素来自 \(a_k\)，因此为单位值。因此，\(D\) 在其对角线上具有单位元素。

### c.

在此例中，我们得到 \(d_1 = (1, 0, 0)^t\),

\[
d_2 = \begin{bmatrix} 1 \\ -1 \\ 4 \end{bmatrix} - \begin{bmatrix} d_1^T H a_2 \\ d_1^T H d_1 \end{bmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} = -1 \begin{bmatrix} 1 \\ -4 \end{bmatrix} - \begin{pmatrix} -2 \\ 2 \end{pmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} = \begin{bmatrix} 2 \\ -1 \\ 4 \end{bmatrix}.
\]
\[
d_3 = \begin{bmatrix} 2 \\ -1 \\ 6 \end{bmatrix} - \begin{bmatrix} d_1^T H a_3 \\ d_1^T H d_1 \end{bmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} - \begin{bmatrix} d_2^T H a_3 \\ d_2^T H d_2 \end{bmatrix} \begin{bmatrix} 2 \\ -1 \\ 4 \end{bmatrix},
\]

即，

\[
d_3 = \begin{bmatrix} 2 \\ -1 \\ 6 \end{bmatrix} - \begin{pmatrix} -2 \\ 2 \end{pmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} - \begin{pmatrix} 19 \\ -11 \end{pmatrix} \begin{bmatrix} 2 \\ -1 \\ 4 \end{bmatrix} = \begin{bmatrix} -5/11 \\ 8/11 \\ -10/11 \end{bmatrix}.
\]

### d.

在此例中，\(a_1 = (1, 0, 0)^T\)，\(a_2 = (0, 1, 0)^T\)，且 \(a_3 = (0, 0, 1)^T\)。

因此，我们得到 \(d_1 = (1, 0, 0)^T\),

\[
d_2 = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} - \begin{bmatrix} d_1^T H a_2 \\ d_1^T H d_1 \end{bmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} - \begin{pmatrix} 0 \\ -1/2 \end{pmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix}.
\]

\[
d_3 = \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix} - \begin{bmatrix} d_1^T H a_3 \\ d_1^T H d_1 \end{bmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} - \begin{bmatrix} d_2^T H a_3 \\ d_2^T H d_2 \end{bmatrix} \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix}
\]
\[
= \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix} - \begin{pmatrix} -1 \\ -2 \end{pmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} - \begin{pmatrix} 2 \\ -3 \end{pmatrix} \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} = \begin{bmatrix} 1/2 \\ -2/3 \\ 1 \end{bmatrix}.
\]

请注意，\(D = \begin{bmatrix} 1 & 0 & 1/2 \\ 0 & 1 & -2/3 \\ 0 & 0 & 1 \end{bmatrix}\) 是上三角矩阵，对角线上为 1。

## 8.35

为了记号简洁，下标 \(j\) 被省略，即，我们令 \(D \equiv D_j\)，\(f(y) \equiv \nabla f(y)_j\)，\(q \equiv q_j\)，\(p \equiv p_j\)，\(\lambda \equiv \lambda_j\)，\(\tau \equiv \tau_j\)，且 \(v \equiv v_j\)。

此外，我们令 \(\nabla f(y_+) \equiv \nabla f(y_{j+1})\) 和 \(D_+ \equiv D_{j+1}\)，并记

\(a \equiv \nabla f(y)' \nabla f(y)\)，\(b \equiv \nabla f(y_+)' \nabla f(y_+)\)，且 \(c \equiv q' D q\)。我们需要证明存在一个 \(\phi\) 的值使得 \(D_+ \nabla f(y_+) = 0\)。根据方程 (8.45) 和 (8.46)，我们有

