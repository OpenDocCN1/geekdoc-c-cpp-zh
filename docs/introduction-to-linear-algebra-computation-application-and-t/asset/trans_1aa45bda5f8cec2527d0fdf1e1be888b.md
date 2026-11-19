

$$ A = \begin{bmatrix} 1 & 1 & -1 \\ 1 & -1 & 1 \\ 1 & 1 & 1 \end{bmatrix} = \begin{bmatrix} 1/\sqrt{3} & 1/\sqrt{6} & -1/\sqrt{2} \\ 1/\sqrt{3} & -2/\sqrt{6} & 0 \\ 1/\sqrt{3} & 1/\sqrt{6} & 1/\sqrt{2} \end{bmatrix} = \begin{bmatrix} \sqrt{3} & 1/\sqrt{3} & 1/\sqrt{3} \\ 0 & 2\sqrt{6}/3 & -2/\sqrt{6} \\ 0 & 0 & \sqrt{2} \end{bmatrix} $$

目前我们假设 $A$ 是一个 $n \times n$ 可逆矩阵，其列向量为 $v_1, v_2, \dots, v_n$。根据定理 3.11，$v_1, v_2, \dots, v_n$ 构成 $\mathbb{R}^n$ 的一组基。利用 Gram-Schmidt 过程，我们可以推导出一组正交基 $w_1, w_2, \dots, w_n$，并通过归一化这组正交基构造出一组标准正交基 $u_1, u_2, \dots, u_n$。我们现在需要一个特定的结果，用以关联这三组基。

## 引理 5.6 考虑 $\mathbb{R}^n$ 上的标准点积。对于上述三组基，以下结论成立：

- 1. 对于 $1 \le k \le n$，$w_k = |w_k| u_k$
- 2. $v_1 = |w_1| u_1.$
- 3. 对于 $k > 1,$ $$ v_{k+1} = |w_{k+1}| u_{k+1} + \sum_{i=1}^k (v_{k+1} \cdot u_i) u_i. $$

## 证明 5.9 对于第一个结论，注意到

$$ |w_k| u_k = |w_k| \frac{w_k}{|w_k|} = w_k. $$

对于第二个结论，如 Gram-Schmidt 过程中所定义，$w_1 = v_1$，结果直接从第一个结论得出。对于第三个结论，回顾在 Gram-Schmidt 过程中，对于 $1 \le k < n,$

$$ w_{k+1} = v_{k+1} - \sum_{i=1}^k \frac{v_{k+1} \cdot w_i}{|w_i|^2} w_i. $$

解出 $v_{k+1}$，我们得到

$$ \begin{aligned} v_{k+1} &= w_{k+1} + \sum_{i=1}^k \frac{v_{k+1} \cdot w_i}{|w_i|^2} w_i \\ &= w_{k+1} + \sum_{i=1}^k \left( \frac{v_{k+1} \cdot |w_i| u_i}{|w_i|} \right) \frac{w_i}{|w_i|} = w_{k+1} + \sum_{i=1}^k (v_{k+1} \cdot u_i) u_i. \end{aligned} $$

我们现在可以介绍 QR 分解的算法。回顾，$A$ 是一个 $n \times n$ 可逆矩阵，其列向量为 $v_1, v_2, \dots, v_n$。定义 $Q$ 为其列向量为 $u_1, u_2, \dots, u_n$ 的矩阵。根据定理 5.2 iv，$Q$ 是一个正交矩阵。现在定义另一个矩阵 $R = [r_{ij}]$ 如下。对于 $1 \le i, j \le n$，

$$ r_{ij} = \begin{cases} u_i \cdot v_j & i < j \\ |u_i|, & i = j \\ 0, & i > j \end{cases} $$

根据其定义，$R$ 是上三角矩阵，而且进一步有 $A = QR$，这就是 QR 分解。我们现在验证 $A = QR$。

## 定理 5.5 考虑如上定义的 $A, Q$ 和 $R$。则 $A = QR$。

## 证明 5.10 设 $R = [c_1 \ c_2 \ \cdots \ c_n]$ 表示为列向量形式。根据引理 1.1，$QR = [Qc_1 \ Qc_2 \ \cdots \ Qc_n]$ 表示为列向量形式。根据引理 1.2 和 5.6.2，

$$ Qc_1 = \sum_{i=1}^n r_{i1} u_i = r_{11} u_1 = |w_1| u_1 = v_1. $$

对于 $1 < j \le n$，根据引理 1.2 和 5.6.3，

$$ Qc_j = \sum_{i=1}^n r_{ij} u_i = \sum_{i=1}^j r_{ij} u_i = \sum_{i=1}^{j-1} r_{ij} u_i + r_{jj} u_j = \sum_{i=1}^{j-1} (u_i \cdot v_j) u_i + |w_j| u_j = v_j. $$

这就证明了 $QR = [v_1 \ v_2 \ \cdots \ v_n] = A$。

## 示例 5.16 我们将在示例 5.15 的矩阵上执行 QR 分解算法，其中

$$ A = \begin{bmatrix} 1 & 1 & -1 \\ 1 & -1 & 1 \\ 1 & 1 & 1 \end{bmatrix}. $$

根据本节使用的记号，

$$ v_1 = [1, 1, 1], v_2 = [1, -1, 1], v_3 = [-1, 1, 1]. $$

现在我们使用 Gram-Schmidt 过程生成一组正交基。可以证明该基为

$$ w_1 = [1, 1, 1], w_2 = [2/3, -4/3, 2/3], w_3 = [-1, 0, 1]. $$

我们接着归一化 $w_1, w_2, w_3$ 以得到

$$ u_1 = [1/\sqrt{3}, 1/\sqrt{3}, 1/\sqrt{3}], u_2 = [1/\sqrt{6}, -2/\sqrt{6}, 1/\sqrt{6}], u_3 = [-1/\sqrt{2}, 0, 1/\sqrt{2}]. $$

因此，

$$ Q = \begin{bmatrix} 1/\sqrt{3} & 1/\sqrt{6} & -1/\sqrt{2} \\ 1/\sqrt{3} & -2/\sqrt{6} & 0 \\ 1/\sqrt{3} & 1/\sqrt{6} & 1/\sqrt{2} \end{bmatrix} . $$

为了得到矩阵 $R$，我们需要计算

$$ r_{11} = |w_1| = \sqrt{3}, \quad r_{12} = u_1 \cdot v_2 = 1/\sqrt{3}, \quad r_{13} = u_1 \cdot v_3 = 1/\sqrt{3}, \\ r_{22} = |w_2| = 2\sqrt{6}/3, \quad r_{23} = u_2 \cdot v_3 = -2/\sqrt{6}, \quad r_{33} = |w_3| = \sqrt{2}. $$

因此，

$$ R = \begin{bmatrix} \sqrt{3} & 1/\sqrt{3} & 1/\sqrt{3} \\ 0 & 2\sqrt{6}/3 & -2/\sqrt{6} \\ 0 & 0 & \sqrt{2} \end{bmatrix} . $$

介绍了 QR 分解后，我们现在展示它在多种数值方法中的应用。首先，我们用它来求解具有唯一解的方阵线性系统。以下是通用算法。给定线性系统 $AX = B$ 及其 QR 分解 $A = QR$，由于 $Q$ 可逆且其逆为 $Q^T$，我们可以通过回代法求解等价系统 $RX = Q^T B$。

## 示例 5.17 考虑线性系统

$$ \begin{cases} x + y - z = -2 \\ x - y + z = 4 \\ x + y + z = 0 \end{cases} . $$

该系统的系数矩阵即为示例 5.15 中的矩阵 $A$。我们已经求得其 QR 分解，其中

$$ Q = \begin{bmatrix} 1/\sqrt{3} & 1/\sqrt{6} & -1/\sqrt{2} \\ 1/\sqrt{3} & -2/\sqrt{6} & 0 \\ 1/\sqrt{3} & 1/\sqrt{6} & 1/\sqrt{2} \end{bmatrix} \quad \text{and} \quad R = \begin{bmatrix} \sqrt{3} & 1/\sqrt{3} & 1/\sqrt{3} \\ 0 & 2\sqrt{6}/3 & -2/\sqrt{6} \\ 0 & 0 & \sqrt{2} \end{bmatrix} . $$

按照算法，我们首先计算

$$ Q^T B = \begin{bmatrix} 1/\sqrt{3} & 1/\sqrt{3} & 1/\sqrt{3} \\ 1/\sqrt{6} & -2/\sqrt{6} & 1/\sqrt{6} \\ -1/\sqrt{2} & 0 & 1/\sqrt{2} \end{bmatrix} \begin{bmatrix} -2 \\ 4 \\ 0 \end{bmatrix} = \begin{bmatrix} 2/\sqrt{3} \\ -10/\sqrt{6} \\ \sqrt{2} \end{bmatrix} . $$

现在我们求解系统 $RX = Q^T B$，即

$$ \begin{cases} \sqrt{3}x + (1/\sqrt{3})y + (1/\sqrt{3})z = 2/\sqrt{3} \\ (2\sqrt{6}/3)y - (2/\sqrt{6})z = -10/\sqrt{6} \\ \sqrt{2}z = \sqrt{2} \end{cases} $$

或等价地（虽然此步骤非必需），

$$ \begin{cases} 3x + y + z = 2 \\ 2y - z = -5 \\ z = 1 \end{cases} $$

回代得 $y = (z-5)/2 = -2$ 且 $x = (2-y-z)/3 = 1$。因此，原系统的解为 $(1, -2, 1)$。

我们也可以利用 QR 分解求行列式，因为若 $A = QR$，则 $|A| = |Q||R| = \pm|R|$，其中 $|R|$ 可通过将其对角线元素相乘得到。因此，我们可以得到矩阵行列式的绝对值。

## 示例 5.18 再次考虑示例 5.15 中的矩阵 $A$ 及其 QR 分解

$$ Q = \begin{bmatrix} 1/\sqrt{3} & 1/\sqrt{6} & -1/\sqrt{2} \\ 1/\sqrt{3} & -2/\sqrt{6} & 0 \\ 1/\sqrt{3} & 1/\sqrt{6} & 1/\sqrt{2} \end{bmatrix} \quad \text{and} \quad R = \begin{bmatrix} \sqrt{3} & 1/\sqrt{3} & 1/\sqrt{3} \\ 0 & 2\sqrt{6}/3 & -2/\sqrt{6} \\ 0 & 0 & \sqrt{2} \end{bmatrix} $$

则 $|A| = |R| = \pm(\sqrt{3})(2\sqrt{6}/3)(\sqrt{2}) = \pm 4$。确实，可以计算得 $|A| = -4$。

我们可以利用 QR 分解求矩阵的逆。确实，若 $A = QR$，则 $A^{-1} = R^{-1}Q^{-1} = R^{-1}Q^T$。因此，问题归约为求 $R$ 的逆，这是一个更容易的问题，因为 $R$ 是上三角矩阵，从而使高斯消元更快。

## 示例 5.19 再次考虑示例 5.15 中的矩阵 $A$ 及其 QR 分解

$$ Q = \begin{bmatrix} 1/\sqrt{3} & 1/\sqrt{6} & -1/\sqrt{2} \\ 1/\sqrt{3} & -2/\sqrt{6} & 0 \\ 1/\sqrt{3} & 1/\sqrt{6} & 1/\sqrt{2} \end{bmatrix} \quad \text{and} \quad R = \begin{bmatrix} \sqrt{3} & 1/\sqrt{3} & 1/\sqrt{3} \\ 0 & 2\sqrt{6}/3 & -2/\sqrt{6} \\ 0 & 0 & \sqrt{2} \end{bmatrix} $$

为了求 $R^{-1}$，我们进行行化简

$$ \begin{bmatrix} \sqrt{3} & 1/\sqrt{3} & 1/\sqrt{3} & 1 & 0 & 0 \\ 0 & 2\sqrt{6}/3 & -2/\sqrt{6} & 0 & 1 & 0 \\ 0 & 0 & \sqrt{2} & 0 & 0 & 1 \end{bmatrix} \text{ to } \begin{bmatrix} 1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} \sqrt{3} & -\sqrt{6}/12 & -\sqrt{2}/4 \\ 0 & \sqrt{6}/4 & \sqrt{2}/4 \\ 0 & 0 & 1/\sqrt{2} \end{bmatrix} . $$

因此，

$$ A^{-1} = \begin{bmatrix} \sqrt{3} & -\sqrt{6}/12 & -\sqrt{2}/4 \\ 0 & \sqrt{6}/4 & \sqrt{2}/4 \\ 0 & 0 & 1/\sqrt{2} \end{bmatrix} \begin{bmatrix} 1/\sqrt{3} & 1/\sqrt{3} & 1/\sqrt{3} \\ 1/\sqrt{6} & -2/\sqrt{6} & 1/\sqrt{6} \\ -1/\sqrt{2} & 0 & 1/\sqrt{2} \end{bmatrix} = \begin{bmatrix} 1/2 & 1/2 & 0 \\ 0 & -1/2 & 1/2 \\ -1/2 & 0 & 1/2 \end{bmatrix} . $$

没有什么能阻止我们将 QR 分解扩展到矩形矩阵，只要该矩阵的列向量线性无关即可。完全相同的过程在此情况下也适用。矩形矩阵情况下的一个良好应用是计算伪逆。因此，如果我们有更快的方法来计算伪逆，那么我们反过来就有更快的方法来求解第 5.9 节中介绍的所有最小二乘法应用。若 $A$ 是一个具有线性无关列向量的 $m \times n$ 矩阵，我们首先写出 $A = QR$，其中 $Q$ 是一个具有标准正交列向量的 $m \times n$ 矩阵，$R$ 是如前定义的 $n \times n$ 上三角矩阵。则

$$ A^\dagger = (A^T A)^{-1} A^T = (R^T Q^T Q R)^{-1} R^T Q^T = (R^T R)^{-1} R^T Q^T = R^{-1} (R^T)^{-1} R^T Q^T = R^{-1} Q^T . $$

注意，对于方阵可逆矩阵我们得到了相同的结果。

## 示例 5.20 考虑以下具有线性无关列向量的矩阵：

$$ A = \begin{bmatrix} 1 & 1 & 1 \\ -1 & 1 & 1 \\ 1 & -1 & 1 \\ -1 & 1 & -1 \end{bmatrix} . $$

根据 QR 分解，我们从以下向量开始

$$ v_1 = [1, -1, 1, -1], v_2 = [1, 1, -1, 1], v_3 = [-1, 1, 1, -1]. $$

现在我们使用 Gram-Schmidt 过程生成一组正交基。可以证明该基为

