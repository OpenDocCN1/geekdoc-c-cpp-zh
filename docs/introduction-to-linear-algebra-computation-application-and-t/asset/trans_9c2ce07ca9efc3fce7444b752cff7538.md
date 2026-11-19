

将其重写为矩阵方程式得到

\begin{bmatrix} a_{11} & a_{12} \\ a_{12} & a_{22} \end{bmatrix} \begin{bmatrix} s \\ t \end{bmatrix} = \begin{bmatrix} -a_{13} \\ -a_{23} \end{bmatrix}

注意，该线性系统的系数矩阵是 \(\hat{A}\)。由于 \(|\hat{A}| = \Delta_2 > 0\)，这意味着该系统有唯一解，记为 \((s^*, t^*)\)。为了对这个临界点进行分类，我们计算二阶偏导数 \(\phi_{ss} = 2a_{11}\)、\(\phi_{st} = 2a_{12}\) 和 \(\phi_{tt} = 2a_{22}\)。由于 \(\phi_{ss} = 2\Delta_1 > 0\) 且 \(\phi_{ss}\phi_{tt} - \phi_{st}^2 = 4\Delta_2 > 0\)，这意味着 \((s^*, t^*)\) 是 \(\phi\) 的全局最小值（你不可能有一个局部但不是全局的唯一临界点）。换句话说，对于所有有序对 \((s, t)\)，我们有 \(\phi(s, t) \ge \phi(s^*, t^*)\)。我们现在将证明 \(\phi(s^*, t^*) > 0\)，从而得出结果，因为

### 声明：\(\phi(s^*, t^*) > 0\)

为了看到这一点，我们回到 \((s^*, t^*)\) 是唯一解的系统。换句话说

a_{11}s^* + a_{12}t^* + a_{13} = 0
a_{12}s^* + a_{22}t^* + a_{23} = 0

将上式乘以 \(s^*\)，下式乘以 \(t^*\) 得到

a_{11}(s^*)^2 + a_{12}s^*t^* + a_{13}s^* = 0
a_{12}s^*t^* + a_{22}(t^*)^2 + a_{23}t^* = 0

利用上述最后两个方程，我们计算并化简

\phi(s^*, t^*) = a_{11}(s^*)^2 + a_{22}(t^*)^2 + 2a_{12}s^*t^* + 2a_{13}s^* + 2a_{23}t^* + a_{33} =

[(s^*)^2 + a_{12}s^*t^* + a_{13}s^*] + [a_{12}s^*t^* + a_{22}(t^*)^2 + a_{23}t^*] + [a_{13}s^* + a_{23}t^* + a_{33}] =

0 + 0 + a_{13}s^* + a_{23}t^* + a_{33} = a_{13}s^* + a_{23}t^* + a_{33}

使用克莱姆法则，我们可以直接计算 \(s^*\) 和 \(t^*\) 的值为

s^* = \frac{\begin{vmatrix} -a_{13} & a_{12} \\ -a_{23} & a_{22} \end{vmatrix}}{\Delta_2} \quad \text{and} \quad t^* = \frac{\begin{vmatrix} a_{11} & -a_{13} \\ a_{21} & -a_{23} \end{vmatrix}}{\Delta_2}

将迄今推导的所有内容结合起来，我们有

\Delta_2 \phi(s^*, t^*) = a_{13}s^* \Delta_2 + a_{23}t^* \Delta_2 + a_{33}\Delta_2 = a_{13} \begin{vmatrix} -a_{13} & a_{12} \\ -a_{23} & a_{22} \end{vmatrix} + a_{23} \begin{vmatrix} a_{11} & a_{13} \\ a_{21} & a_{23} \end{vmatrix} + a_{33} \begin{vmatrix} a_{11} & a_{12} \\ a_{12} & a_{22} \end{vmatrix} = a_{13} \begin{vmatrix} a_{12} & a_{13} \\ a_{22} & a_{23} \end{vmatrix} - a_{23} \begin{vmatrix} a_{11} & -a_{13} \\ a_{21} & -a_{23} \end{vmatrix} + a_{33} \begin{vmatrix} a_{11} & a_{12} \\ a_{12} & a_{22} \end{vmatrix} = \Delta_3

因此，根据假设，\(\phi(s^*, t^*) = \frac{\Delta_3}{\Delta_2} > 0\)。由此，声明已被证明，论证的一个方向完成。

我们现在假设 \(Q_A\) 是正定的，并遵循相同的两种情况。首先，考虑 \(x_3 = 0\) 的 \((x_1, x_2, x_3)\)。如上所述，\(Q_{\bar{A}} = Q_A\) 且为正定。因此，由归纳法，\(\Delta_1, \Delta_2 > 0\)。现在考虑 \(x_3 \neq 0\) 的 \((x_1, x_2, x_3)\)。由于 \(\Delta_2 \neq 0\)，利用逆向推导中的部分工作，\(\phi\) 的临界点 \((s^*, t^*)\) 再次存在，且

\(\frac{\Delta_3}{\Delta_2} = \phi(s^*, t^*) = \phi(s^*, t^*)(1)^2 = Q_A(s^*, t^*, 1) > 0\)

因此，由于 \(\Delta_2 > 0\)，可得 \(\Delta_3 > 0\)。

示例 7.5 以下是几个应用主子式判据的示例。

- 1. 设 \(A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}\)。

\(\Delta_1 = 2 > 0, \quad \Delta_2 = \begin{vmatrix} 2 & 1 \\ 1 & 2 \end{vmatrix} = 3 > 0 \text{ and } \Delta_3 = |A| = 6 > 0.\)

因此，根据定理 7.1.a，\(A\) 是正定的。

- 2. 设 \(A = \begin{bmatrix} -1 & 2 & 0 \\ 2 & -5 & 1 \\ 0 & 1 & -2 \end{bmatrix}\)。

\(\Delta_1 = -1 < 0, \quad \Delta_2 = \begin{vmatrix} -1 & 2 \\ 2 & -5 \end{vmatrix} = 1 > 0 \text{ and } \Delta_3 = |A| = -1 < 0.\)

因此，根据定理 7.1.b，\(A\) 是负定的。

- 3. 设 \(A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 0 \end{bmatrix}\)。

\(\Delta_1 = 2 > 0, \quad \Delta_2 = \begin{vmatrix} 2 & 1 \\ 1 & 2 \end{vmatrix} = 3 > 0 \text{ and } \Delta_3 = |A| = 0.\)

因此，根据定理 7.1.c，\(A\) 是半正定的。

- 4. 设 \(A = \begin{bmatrix} -1 & 1 & 1 \\ 1 & -2 & 0 \\ 1 & 0 & -2 \end{bmatrix}\)。

\(\Delta_1 = -1 < 0, \quad \Delta_2 = \begin{vmatrix} -1 & 1 \\ 1 & -2 \end{vmatrix} = 1 > 0 \text{ and } \Delta_3 = |A| = 0.\)

因此，根据定理 7.1.d，\(A\) 是半负定的。

- 5. 设 \(A = \begin{bmatrix} 1 & -1 & 3 & -2 \\ -1 & 3 & 2 & 1 \\ 3 & 2 & 5 & 0 \\ -2 & 1 & 0 & 1 \end{bmatrix}\)。注意

\(\begin{vmatrix} a_{11} & a_{13} \\ a_{31} & a_{33} \end{vmatrix} = \begin{vmatrix} 1 & 3 \\ 3 & 5 \end{vmatrix} = -4 < 0,\)

因此，根据定理 7.1.e，\(A\) 是不定的。

## 练习

- 1. 使用定理 7.1 对以下矩阵进行分类，判断其为正或负、定或半定、或不定：

  - a. 设 \(A = \begin{bmatrix} 2 & 4 & 0 \\ 4 & 1 & 0 \\ 0 & 0 & -6 \end{bmatrix}\)。

  - b. 设 \(B = \begin{bmatrix} -1 & 1 & 1 \\ 1 & -2 & 0 \\ 1 & 0 & -3 \end{bmatrix}\)。

  - c. 设 \(C = \begin{bmatrix} 2 & 0 & 2 \\ 0 & 2 & -1 \\ 2 & -1 & 4 \end{bmatrix}\)。

  - d. 设 \(D = \begin{bmatrix} 1 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 1 \end{bmatrix}\)。

  - e. 设 \( E = \begin{bmatrix} -2 & 1 & 1 \\ 1 & -1 & 1 \\ 1 & 1 & -5 \end{bmatrix} \)。

- 2. 解释为什么以下示例不与定理 7.1 矛盾：

设 \( A = \begin{bmatrix} 1 & -4 \\ 1 & 1 \end{bmatrix} \)。注意 \( \Delta_1 = 1 > 0 \) 且 \( \Delta_2 = 5 > 0 \)，然而 \( Q_A(1,1) = \begin{bmatrix} 1 & 1 \end{bmatrix} \begin{bmatrix} 1 & -4 \\ 1 & 1 \end{bmatrix} \begin{bmatrix} 1 \\ 1 \end{bmatrix} = -1 < 0 \)。

- 3. 证明引理 7.1.b
- 4. 证明定理 7.1.b
- 5. 证明定理 7.1.c
- 6. 证明定理 7.1.d
- 7. 证明定理 7.1.e

## 7.3 特征值判据

在本节中，我们推导出判断对称矩阵是正、负、定、半定还是不定的第二个测试，称为特征值判据。这一结果依赖于这样一个事实：我们可以对角矩阵进行此判定。

### 定理 7.2 设 \(A\) 为实对称矩阵。则

- 1. \(A\) 是正定的当且仅当 \(A\) 的所有特征值均为正。
- 2. \(A\) 是半正定的当且仅当 \(A\) 的所有特征值均为非负。
- 3. \(A\) 是负定的当且仅当 \(A\) 的所有特征值均为负。
- 4. \(A\) 是半负定的当且仅当 \(A\) 的所有特征值均为非正。
- 5. \(A\) 是不定的当且仅当 \(A\) 既有正特征值又有负特征值。

### 证明 7.3

根据第 5.7 节的推论 5.3，\( P^T A P = D\)，其中 \(P^T P = I\)，且 \(D\) 是由 \(A\) 的实特征值（记为 \(\lambda_1, \lambda_2, ..., \lambda_n\)）组成的对角矩阵。对于任意 \(x = (x_1, x_2, ..., x_n) \in \mathbb{R}^n\)，存在 \(y = (y_1, y_2, ..., y_n) \in \mathbb{R}^n\) 使得 \(x = Py\)（实际上，\(y = P^T x\)）。因此，

\( Q_A(x) = x^T A x = (Py)^T A (Py) = y^T P^T A P y = y^T D y = \lambda_1 y_1^2 + \lambda_2 y_2^2 + \cdots + \lambda_n y_n^2 \)。

要证明第 1 部分（第 2、3、4、5 部分证明类似），首先假设 \(A\) 是正定的。令 \(x = P e_i\)。则对于 \(i = 1, 2, ..., n\)，有 \(0 < Q_A(x) = \lambda_i\)。现在假设 \(\lambda_1, \lambda_2, ..., \lambda_n > 0\)。那么当然，当 \(x \neq 0\) 时，\(Q_A(x) = \lambda_1 y_1^2 + \lambda_2 y_2^2 + \cdots + \lambda_n y_n^2 > 0\)。

### 示例 7.6（来自第 7.1 节的重讨）

- 1. 设 \( A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix} \)。我们计算

\( p_A(t) = \begin{vmatrix} 2-t & 1 & 0 \\ 1 & 2-t & 0 \\ 0 & 0 & 2-t \end{vmatrix} = (2-t) \begin{vmatrix} 2-t & 1 \\ 1 & 2-t \end{vmatrix} = (2-t)[(2-t)^2 - 1] = (2-t)(t^2 - 4t + 3) = -(t-2)(t-1)(t-3). \)

因此，\(p_A(t)\) 的根为 2, 1, 3（均为正）。故，根据定理 7.2.a，\(A\) 是正定的。

- 2. 设 \( A = \begin{bmatrix} -1 & 2 & 0 \\ 2 & -5 & 1 \\ 0 & 1 & -2 \end{bmatrix} \)。

可以证明 \(A\) 的特征值约为 \(-6.04\)、\(-1.87\) 和 \(-0.09\)（均为负）。因此，根据定理 7.2.c，\(A\) 是负定的。

- 3. 设 \( A = \begin{bmatrix} 2 & 1 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 0 \end{bmatrix} \)。

可以证明 \(A\) 的特征值为 1, 3, 0（均为非负）。因此，根据定理 7.2.b，\(A\) 是半正定的。

- 4. 设 \( A = \begin{bmatrix} -1 & 1 & 1 \\ 1 & -2 & 0 \\ 1 & 0 & -2 \end{bmatrix} \)。

可以证明 \(A\) 的特征值为 \(-3\)、\(-2\)、0（均为非正）。因此，根据定理 7.2.d，\(A\) 是半负定的。

- 5. 设 \( A = \begin{bmatrix} 1 & -1 & 3 & -2 \\ -1 & 3 & 2 & 1 \\ 3 & 2 & 5 & 0 \\ -2 & 1 & 0 & 1 \end{bmatrix} \)。

可以证明 \(A\) 的特征值约为 \(-1.98\)、0.47、4.41 和 7.10（既有正值也有负值）。因此，根据定理 7.2.e，\(A\) 是不定的。

本节以对半正定对称矩阵的一个非常好的分类作为结尾。

