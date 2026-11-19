

- b. \( V = \mathbb{R}^4 \text{ 和 } U = \{[a + b, a, a - b, b] : a, b \in \mathbb{R} \} \text{ 和 } v = [1, 2, 0, -1]. \)

- c. \( V = \mathbb{R}^4 \text{ 和 } U = \{[a, b, 2a - b, c] \mid a, b, c \in \mathbb{R} \} \text{ 和 } v = [1, -2, 1, -1]. \)

- d. \( V = P_2 \text{ 和 } U = \{(a + b) + ax - bx^2 : a, b \in \mathbb{R} \} \text{ 和 } v = 1 - x - x^2. \)

- e. \( V = M_{22} \text{ 和 } U = \left\{ \begin{bmatrix} a & b \\ 0 & 0 \end{bmatrix} : a, b \in \mathbb{R} \right\} \text{ 和 } v = I. \)

- f. \( V = P_1 \text{ 和 } U = \{a - 2ax \mid a \in F \} \text{ 和 } v = 1 - x. \)

- g. \( V = M_{22} \text{ 和 } U \text{ 是 } V \text{ 中非对角线元素之和为零的矩阵，且 } v = \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}. \)

- 3. 通过求解适当的线性方程组，如示例 5.28 所做的那样，重做练习 2。

- 4. 证明 \(\operatorname{proj}_u v\) 的模等于 \(|\operatorname{comp}_u v|\)。

- 5. 证明如果 U 是内积空间 V 的有限维子空间，则 \(V/U \simeq U^\perp\)。

- 6. 设 V 为具有内积
\[
(f|g) = \int_{-1}^{1} f(x)g(x) \, dx.
\]
的连续实值函数构成的内积空间。令 U 等于所有奇函数构成的子空间，即对所有 \(x \in \mathbb{R}\) 有 \(f(-x) = -f(x)\)。证明 \(U^\perp\) 是所有偶函数构成的子空间，即对所有 \(x \in \mathbb{R}\) 有 \(f(-x) = f(x)\)。

提示：首先证明 (1) 每个偶函数都在 \(U^\perp\) 中，然后 (2) 每个函数都可以写成一个偶函数加一个奇函数（这与我们证明每个方阵是一个对称矩阵加一个反对称矩阵的证明非常相似）。

- 7. 对于学习过第 4.9 节并参考第 5.1 节练习 8 的读者，证明对于内积空间的子空间 U，\(V = U^\perp\) 当且仅当 \(v^* \in U^\circ\)（从某种意义上证明了两种不同环境下消元子名称的合理性）。

- 8. 证明命题 5.1 的 b 和 c 部分。

## 5.7 实对称矩阵

在本节中，我们将证明一些关于实对称矩阵的事实，这些事实将在本文后续的应用章节中大量使用。在本节中，A 是一个 n×n 的对称矩阵，其元素为实数。我们现在将注意力集中在它们的特征值和特征向量上。

### 定理 5.9

a. 实对称矩阵的所有特征值都是实数，并有相应的实特征向量。更具体地说，如果 \(\lambda\) 是对称矩阵的一个复特征值，对应的复特征向量为 \(w = u + vi\)，则 \(\lambda \in \mathbb{R}\)，且 \(u\) 或 \(v\) 中至少有一个是 \(\lambda\) 对应的特征向量。

b. 任何实对称矩阵都有一个实特征值及其相应的实特征向量。

### 证明 5.16

对于部分 a，设 \(\lambda\) 是实对称矩阵 \(A\) 的一个（可能是）复特征值，对应的复特征向量为 \(w = u + vi\)。由于 \(Aw = \lambda w\)，对该方程取共轭，我们得到 \(\overline{A}w = \overline{\lambda}w\) 或等价地，\(\overline{A}\overline{w} = \overline{\lambda}\overline{w}\)。由于 \(A\) 的元素为实数，我们得到 \(A\overline{w} = \overline{\lambda}\overline{w}\)。注意

\[
\lambda \overline{w}^T w = \overline{w}^T \lambda w = \overline{w}^T A w = \overline{w}^T A^T w = (A\overline{w})^T w = (\overline{A}\overline{w})^T w = (\overline{\lambda}\overline{w})^T w = \overline{\lambda}\overline{w}^T w.
\]

这意味着 \((\lambda - \overline{\lambda})\overline{w}^T w = 0\)。由于 \(w \neq 0\)，必有 \(\overline{\lambda} = \lambda\)，因此 \(\lambda \in \mathbb{R}\)。

现在我们证明 \(w\) 可以选在 \(\mathbb{R}^n\) 中。由于 \(Aw = \lambda w\)，这意味着 \(A(u + vi) = \lambda(u + vi) = \lambda u + \lambda vi\)。比较系数得 \(Au = \lambda u\) 和 \(Av = \lambda v\)。由于 \(w \neq 0\)，要么 \(u \neq 0\)，要么 \(v \neq 0\)，因此 \(u\) 或 \(v\) 中至少有一个是 \(A\) 对应于实特征值 \(\lambda\) 的实特征向量。

对于部分 b，考虑特征多项式 \(p_A(t)\)。根据代数基本定理，\(p_A(t)\) 有一个复根，因此 \(A\) 有一个特征值。根据部分 a，该特征值必须是实数，并有相应的实特征向量。

### 定理 5.10

实对称矩阵不同特征值对应的特征向量正交。

### 证明 5.17

设 \(Av_1 = \lambda_1 v_1\) 和 \(Av_2 = \lambda_2 v_2\)，其中 \(v_1, v_2 \neq 0\) 且 \(\lambda_1 \neq \lambda_2\)。注意

\[
\lambda_1(v_1 \cdot v_2) = (\lambda_1 v_1) \cdot v_2 = (Av_1) \cdot v_2 = (Av_1)^T v_2 = v_1^T A^T v_2 = v_1^T Av_2 = v_1^T \lambda_2 v_2 = \lambda_2 v_1^T v_2 = \lambda_2(v_1 \cdot v_2).
\]

这意味着 \((\lambda_1 - \lambda_2)(v_1 \cdot v_2) = 0\)。由于 \(\lambda_1 \neq \lambda_2\)，这意味着 \(v_1 \cdot v_2 = 0\)。

### 定理 5.11

一个实对称 \(n \times n\) 矩阵有 \(n\) 个对应于实特征值的正交实特征向量。

### 证明 5.18

设 \(V = \mathbb{R}^n\)，\(A\) 为实对称 \(n \times n\) 矩阵，并定义 \(T_A \in L(V)\) 为 \(T_A(v) = Av\)。注意 \(T_A\) 和 \(A\) 的特征值和特征向量相同。我们将通过对 \(V\) 的维度进行归纳来证明此结果。

当 n = 1 时，根据定理 5.9.b，A 有一个实特征值及其相应的实特征向量 v。这个单一向量即作为所需的 1 个正交实特征向量。

现在假设该定理在维度小于 n > 1 的向量空间中成立。再次根据定理 5.9.b，A 有一个实特征值 \(\lambda\)，其相应的实特征向量 \(v_1, \dots, v_k\) 构成特征空间 \(E_\lambda\) 的一组基。对 \(v_1, \dots, v_k\) 应用 Gram-Schmidt 过程，得到 \(E_\lambda\) 的一组正交基，记为 \(v_1, \dots, v_k\)。如果 k = n，则证明完成；否则，令 \(U = E_\lambda^\perp\)，并根据定理 5.7，写出 \(V = U \oplus U^\perp\)。

我们声称，如果 \(w \in U^\perp\)，则 \(Aw \in U^\perp\)。要验证这一点，只需证明对于 \(i = 1, \dots, k\) 有 \(Aw \cdot v_i = 0\)。确实，

\[
Aw \cdot v_i = (Aw)^T v_i = w^T A^T v_i = w^T Av_i = w^T \lambda v_i = \lambda(w^T v_i) = \lambda(w \cdot v_i) = 0.
\]

因此 \(T_\lambda\) 是 \(U^\perp\) 上的一个线性算子。现在 \(\dim U^\perp < n\)，所以根据归纳假设，\(T_\lambda\) 进而 \(A\) 有正交实特征向量及其实特征值，记为 \(v_{k+1}, \dots, v_n\)。由于 \(v_{k+1}, \dots, v_n \in U^\perp\)，这意味着 \(v_1, v_2, \dots, v_n\) 正交。

根据定理 5.11，我们有以下推论：

### 推论 5.3

实对称矩阵可通过正交矩阵相似于一个实对角矩阵。换句话说，如果 A 是实对称矩阵，则存在一个对角矩阵 D 和一个矩阵 P，使得 \(P^T P = I\) 且 \(P^T A P = D\)。

### 证明 5.19

设 A 为一个实对称 n×n 矩阵。根据定理 5.11，存在 A 的实特征向量（对应于实特征值），它们构成 \(\mathbb{R}^n\) 的一组正交基。将这些向量归一化，并让它们作为正交矩阵 P 的列。证明的其余部分依赖于线性算子的矩阵表示相似这一事实。

### 示例 5.29

在本示例中，我们说明推论 5.3。考虑 3×3 对称矩阵

| 1 | 1 | 3 |
|---|---|---|
| 1 | 3 | 1 |
| 3 | 1 | 1 |

可以计算出 A 的特征值为 -2、2 和 5，对应的特征向量（归一化后）分别为 \([-1/\sqrt{2}, 0, 1/\sqrt{2}]\)、\([1/\sqrt{6}, -2/\sqrt{6}, 1/\sqrt{6}]\) 和 \([1/\sqrt{3}, 1/\sqrt{3}, 1/\sqrt{3}]\)。将这些向量作为列放入，形成正交矩阵

| -1/\sqrt{2} | 1/\sqrt{6} | 1/\sqrt{3} |
|---|---|---|
| 0 | -2/\sqrt{6} | 1/\sqrt{3} |
| 1/\sqrt{2} | 1/\sqrt{6} | 1/\sqrt{3} |

读者可以验证 \(P^T P = I\)，并且 \(P^T A P\) 生成一个对角矩阵，其对角线上的元素为特征值 -2、2 和 5。

## 练习

1. 如同我们在示例 5.29 中所做的那样，用下列每个实对称矩阵来说明推论 5.3：

- a. \( A = \begin{bmatrix} 3 & 1 \\ 1 & 3 \end{bmatrix} \)

- b. \( B = \begin{bmatrix} 3 & 1 & -1 \\ 1 & 3 & -1 \\ -1 & -1 & 5 \end{bmatrix} \)

- c. \( C = \begin{bmatrix} 3 & -2 & 4 \\ -2 & 6 & 2 \\ 4 & 2 & 3 \end{bmatrix} \)

- d. \( D = \begin{bmatrix} 6 & -2 & -1 \\ -2 & 6 & -1 \\ -1 & -1 & 5 \end{bmatrix} \)

- 2. 证明一个对称矩阵是正交矩阵，当且仅当其所有特征值均为 1 或 -1。

## 5.8 奇异值分解

如我们所见，并非每个方阵都可对角化（尽管它们都可三角化）。当然，也不是每个方阵都能像对称矩阵那样，即通过正交矩阵来对角化。矩阵的奇异值分解（SVD）或许是次佳选择。它指出任何（不一定是方阵）矩阵 \( A = QSP \)，其中 \( Q^T Q = I = P^T P \)，且 \( S \) 在主对角线外为零。在本节中，我们将推导该分解并举一些例子。该分解有许多用途。在本节中，我们将看到其在数据压缩中的应用，而在下一章中，我们将把该分解应用于数据分析中称为**降维**的一种技术。

对于 \( A \in M_{mn} \)，考虑对称矩阵 \( A^T A \)。根据定理 5.11，\( A^T A \) 有一组由实特征向量 \( v_1, v_2, \dots, v_n \) 构成的标准正交基，对应的实特征值为 \( \lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_n \)（按降序排列）。我们现在证明 \( A^T A \) 的特征值是非负实数。注意，对于 \( i = 1, 2, \dots, n \)，

\[
|Av_i|^2 = (Av_i)^T(Av_i) = v_i^T A^T A v_i = v_i^T (\lambda_i v_i) = \lambda_i v_i^T v_i = \lambda_i |v_i|^2.
\]

由于 \( |Av_i|^2 \) 和 \( |v_i|^2 \) 都是非负的，因此 \( \lambda_i \) 也是非负的。此外，可以给出类似的论证（留作练习）来证明 \( Av_1, Av_2, \dots, Av_n \) 构成一组正交向量（不一定是基，因为当特征向量 \( v_i \) 对应于零特征值时，某些 \( Av_i \) 可能是零向量）。

注意，如果 \( v_1, v_2, \dots, v_n \) 归一化以构成 \(\mathbb{R}^n\) 的一组标准正交基，它们仍然是 \( A^T A \) 的特征向量，且具有相同的特征值。确实，对于 \( i = 1, 2, \dots, n \),

