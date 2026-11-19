

我们可以利用此结果推导出进一步有用的结果。

### Theorem 4.19
设 $V, W$ 为向量空间，$T \in L(V, W)$。则

- 1. $\dim T(V) = \dim T^*(W^*)$
- 2. $T$ 是 $W$ 的满射 当且仅当 $T^*$ 是单射
- 3. $T$ 是单射 当且仅当 $T^*$ 是 $V^*$ 的满射

### Proof 4.31
要证明第一项，利用之前关于维数的结果，

$$\dim T^*(W^*) = \dim W^* - \dim(\ker T^*) = \dim W - \dim T(V)^\circ = \dim W - (\dim W - \dim T(V)) = \dim T(V).$$

第二和第三项由第一项得出，留作练习。

没有什么能阻止我们对对偶再取对偶，而这正是我们现在要做的。我们将看到，在某种意义上，即在同构意义上，这将我们带回到原始向量空间。

### Definition 4.25
对于向量空间 $V, W$ 和 $T \in L(V, W)$

- 1. $V$ 的二重对偶，记作
  $$V^{**} = (V^*)^* = L(V^*, \mathbb{R}) = L(L(V, \mathbb{R}), \mathbb{R}).$$
- 2. $T$ 的二重转置，记作
  $$T^{**} = (T^*)^* \in L(V^{**}, W^{**}) \text{ 且定义为 } T^{**}(v^{**}) = v^{**} \circ T^*.$$
- 3. 对于 $v \in V$，记号 $v^{**} \in V^{**}$ 将被赋予更多含义，即对于固定的 $v \in V$ 和任意 $\phi \in V^*$，我们定义 $v^{**}(\phi) = \phi(v)$。
- 4. 我们接着定义映射 $\Phi: V \to V^{**}$ 由 $\Phi(v) = v^{**}$ 给出，称为规范映射。

注意，对于 $0 \in V$，元素 $0^{**} \in V^{**}$ 是从 $V^*$ 到 $\mathbb{R}$ 的零映射（这个简短的证明留作练习）。

从我们之前的工作中已经知道，当 $V$ 的维数有限时，$\dim V^{**} = \dim V^* = \dim V$，但我们可以对 $V$ 和 $V^{**}$ 之间的关系说得更多，

### Theorem 4.20
如果 $\dim(V)$ 有限，则规范映射 $\Phi$ 是一个向量空间同构，从而使 $V^{**} \simeq V$。

### Proof 4.32
首先我们证明 $\Phi$ 是一个线性变换。

- 1. 对于 \(v_1, v_2 \in V$，\(\Phi(v_1 + v_2) = \Phi(v_1) + \Phi(v_2)\)。

这等价于证明 \((v_1 + v_2)^{**} = v_1^{**} + v_2^{**}\)，要看清这一点，对于任意 \(\phi \in V^*\)，
\((v_1 + v_2)^{**}(\phi) = \phi(v_1 + v_2) = \phi(v_1) + \phi(v_2) = v_1^{**}(\phi) + v_2^{**}(\phi)\)。

- 2. 对于 \(v \in V\) 和 \(a \in \mathbb{R}\)，\(\Phi(av) = a\Phi(v)\)。

这等价于证明 \((av)^{**} = av^{**}\)，要看清这一点，对于任意 \(\phi \in V^*\)，
\((av)^{**}(\phi) = \phi(av) = a\phi(v) = av^{**}(\phi)\)。

因此，\(\Phi\) 是一个线性变换。由于 \(\dim V = \dim V^{**}\)，只需证明 \(\Phi\) 是单射，即通过证明 \(\Phi\) 的核是平凡的来实现。为了证明这一点，我们将依赖一个我们留作练习的结果，即 \(v \in V\) 且对所有 \(\phi \in V^*\) 都有 \(\phi(v) = 0\) 当且仅当 \(v = 0\)。假设这个结果

\(v \in \ker \Phi \text{ 当且仅当 } \Phi(v) = 0 \text{ 当且仅当 } v^{**} = 0^{**} \text{ 当且仅当 } v^{**}(\phi) = 0, \forall \phi \in V^*\)

\(\text{当且仅当 } \phi(v) = 0, \forall \phi \in V^* \text{ 当且仅当 } v = 0\)。

### 练习

- 1. 验证坐标函数确实是一个线性函数。
- 2. 验证特征函数确实是一个线性函数。
- 3. 对于下列每个向量空间和基，计算相应的对偶基：
  - a. \(V = \mathbb{R}^3\) 且基为 \(B = ([1, 1, 0], [1, 0, 1], [0, 1, 1])\)。
  - b. \(V = P_3\) 且基为 \(B = (1-x, x-x^2, 1+x+x^2)\)。
  - c. \(V = M_{22}\) 且基为
    \(B = \left( \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \right)\)
- 4. 对于下列每个向量空间、基和线性变换，说明定理 4.17。注意，练习 3 的解法通常有助于此。
  - a. \(V = \mathbb{R}^3\) 且基为 \(B_1 = ([1, 1, 0], [1, 0, 1], [0, 1, 1])\)，\(W = P_3\) 且基为 \(B_2 = (1-x, x-x^2, 1+x+x^2)\)。
  - b. $V = D_{22}$ 且基为 $B_1 = (E_{11}, E_{11} + E_{22})$ 和 $W = M_{22}$ 且基为 $B_2 = \left( \begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}, \begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix} \right)$
- 5. 在下列每种情况下，计算向量空间子空间的消元子：
  - a. $U = \text{span} \left( \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix} \right)$ 在 $V = D_{22}$ 中。
  - b. $U = \text{span} \left( \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix} \right)$ 在 $V = U_{22}$ 中。
  - c. $U = \text{span} \left( \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix} \right)$ 在 $V = M_{22}$ 中。
- 6. 当我们为 $\mathbb{R}^n$、$P_n$ 和 $M_{mn}$ 使用标准基时，特征函数的另一个名称是什么？请证明你的答案。
- 7. 证明对于向量空间 $V$ 的给定子空间 $U$，$U^\circ$ 是 $V^*$ 的一个子空间。
- 8. 证明如果 $U \subseteq W$ 是向量空间 $V$ 的子空间，则 $W^\circ \subseteq U^\circ$。
- 9. 证明如果 $U$ 是有限维向量空间 $V$ 的子空间且 $v \in V - U$，则存在 $\phi \in U^\circ$ 使得 $\phi(v) \neq 0$。
- 10. 设 $U, W$ 为向量空间 $V$ 的子空间。证明 $U = W$ 当且仅当 $U^\circ = W^\circ$。
- 11. 对于 $0 \in V$，证明元素 $0^{**} \in V^{**}$ 是从 $V^*$ 到 $\mathbb{R}$ 的零映射。
- 12. 给定一个有限维向量空间 $V$，如果 $v \in V$ 且对所有 $\phi \in V^*$ 都有 $\phi(v) = 0$，则 $v = 0$。（提示：对于非平凡方向，利用 $V$ 的一个基和 $V^*$ 的相应对偶基）
- 13. 证明定理 4.19 的最后两部分。

## 内积空间

本章将介绍实内积空间，它推广了点积。正交性、Gram-Schmidt 过程和最佳逼近将被引入。在第 5.1 节中，定义了实内积空间并给出了示例。在第 5.2 节中，定义了垂直向量，并给出了从任何给定基生成标准正交基的方法。给出了集合的消元子，将在本章后续章节中使用。在第 5.3 节中，定义了正交矩阵，并将所有 2x2 正交矩阵分类为二维空间的旋转或反射。第 5.4 节是另一种称为 QR 分解的数值方法应用。在第 5.5 节中，展示了如何将任何方阵与复数域上的三角矩阵相似。在第 5.6 节中，重新引入了分量和投影的概念，以及向量到子空间的正交投影。这些在最佳逼近中起着关键作用。在第 5.7 节中，展示了任何对称矩阵都可以由特征向量对角化。在第 5.8 节中，介绍了奇异值分解。在第 5.9 节中，将最佳逼近技术应用于超定线性方程组、最佳拟合多项式、最佳拟合超平面、欠定线性方程组以及连续函数。

### 5.1 定义、示例和性质

（实）内积空间简单来说是向量空间 $\mathbb{R}^n$ 及其点积的推广。我们的目标是推广点积的定义，并将其与向量空间的其他经典示例关联起来。首先，我们从定义开始：

### Definition 5.1
（实）内积空间是一个向量空间 $V$ 与一个从 $V \times V$ 到 $\mathbb{R}$ 的二元映射（称为内积），将 $(v, w)$ 映射到 $\langle v|w \rangle$，并满足以下性质：

- i. $\langle v|v \rangle > 0$，对于 $0 \neq v \in V$。
- ii. $\langle v|w \rangle = \langle w|v \rangle$，对于所有 $v, w \in V$。
- iii. $\langle u + v|w \rangle = \langle u|w \rangle + \langle v|w \rangle$，对于所有 $u, v, w \in V$。
- iv. $\langle av|w \rangle = a\langle v|w \rangle$，对于所有 $v, w \in V$ 和 $a \in \mathbb{R}$。

如果 $\dim(V) < \infty$，则 $V$ 被称为欧几里得空间。

这些性质都有名称。性质 i 表明 $(*|*)$ 是正定的，ii 是对称性质，而 iii 和 iv 合起来表明 $(*|*)$ 是双线性的。如果对于所有 $w \in V$ 都有 $\langle v|w \rangle = 0$ 则 $v = 0$，则内积被称为非退化的。证明内积必然是非退化的留作练习。

### Example 5.1
下面列出了一些实内积空间的标准示例。

- 1. 设 $V = \mathbb{R}^n$ 并定义
  $\langle a_1, \dots, a_n | [b_1, \dots, b_n] \rangle = a_1 b_1 + \dots + a_n b_n.$
  这是我们在第 1.2 节中见过的标准点积。在该节中，我们证明了点积满足性质 i-iv。

- 2. 设 $V = \mathcal{C}[a, b]$（区间 $[a, b]$ 上的连续实值函数）并定义 $\langle f|g \rangle = \int_a^b f(x)g(x) \, dx$。可以轻松检查这里满足性质 i-iv。

- 3. 设 $V = M_n$ 并定义 $\langle A|B \rangle = tr(B^T A)$。同样，可以检查满足性质 i-iv。

### Example 5.2
设 $V = \mathbb{R}^2$ 并定义
$\langle a_1, a_2 | [b_1, b_2] \rangle = a_1 b_1 - a_1 b_2 - a_2 b_1 + 4a_2 b_2.$

稍加耐心，可以轻松验证性质 ii-iv，但它不是内积，因为它不满足性质 i。

### Example 5.3
设 $V = \{0\}$，即平凡向量空间，且 $\langle 0|0 \rangle = 0$。这恰当地被称为平凡内积空间。在这种情况下，很容易检查满足性质 i-iv。

### Example 5.4
设 $W$ 是一个带有内积 $(*|*)$ 的内积空间，并假设对于另一个向量空间 $V$，$T \in L(V, W)$。为 $u, v \in V$ 定义二元映射 $\langle u|v \rangle_V = (T(u)|T(v))$。可以验证这个映射使 $V$ 成为一个内积空间。

下面列出了内积空间 $V$ 作为其定义的结果的一些性质。

- iii'. $\langle w|u+v \rangle = \langle w|u \rangle + \langle w|v \rangle$，对于所有 $u, v, w \in V$。
- iv'. $\langle w|av \rangle = a\langle w|v \rangle$，对于所有 $v, w \in V$ 和 $a \in \mathbb{R}$。

