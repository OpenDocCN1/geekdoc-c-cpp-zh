

= 1 + [(a_1 + a_2)(b_1 + b_2)]x = 1 + (a_1b_1 + a_1b_2 + a_2b_1 + a_2b_2)x

与属性 a 的右侧

\[
T \begin{bmatrix} a_1 & 0 \\ 0 & b_1 \end{bmatrix} + T \begin{bmatrix} a_2 & 0 \\ 0 & b_2 \end{bmatrix} = 1 + (a_1b_1)x + 1 + (a_2b_2)x
\]
\[
= 2 + (a_1b_1 + a_2b_2)x.
\]

此处无需特定的反例，因为该属性的失效普遍成立。确实，在第一个计算中常数项系数始终为 1，而在第二个计算中始终为 2。

### 示例 4.8
考虑映射 \( T : M_{nn} \longrightarrow \mathbb{R} \) 由 \( T(A) = |A| \)。我们展示属性 a 不成立。令 \( n = 2 \) 并观察到 \( T(E_{11} + E_{22}) = T(I_2) = 1 \)，而 \( T(E_{11}) + T(E_{22}) = 0 + 0 = 0 \)。

本节以线性变换的一些基本性质结束。首先，让我们建立一个方便的记号。设 \( V \) 和 \( W \) 为向量空间。则

\[
L(V, W) = \{T : V \longrightarrow W \mid T \text{ 是线性变换} \}.
\]

### 定理 4.1
设 \( V \) 和 \( W \) 为向量空间，其中 \( v_1, v_2, \dots, v_n \in V \)，\( S, T \in L(V, W) \)，标量 \( a, a_1, \dots, a_n \)。则

- i. \( T(0v) = 0w \)。
- ii. \( T(-v) = -T(v) \)。
- iii. \( T(a_1v_1 + \cdots + a_nv_n) = a_1T(v_1) + \cdots + a_nT(v_n) \)。
- iv. \( S + T \in L(V, W) \)，其中 \( S + T \) 是由 \( (S + T)(v) = S(v) + T(v) \) 定义的映射。
- v. \( aT \in L(V, W) \)，其中 \( (aT)(v) = aT(v) \)。

### 证明 4.1
我们证明其中一些项目，其余留作练习。要证明 i，注意

\[
T(0v) = T(00v) = 0T(0v) = 0w.
\]

iii 的证明通过归纳法。要证明 v，我们需要验证 \( aT \) 的线性变换定义的两个部分。对于部分 a，

\[
(aT)(v_1 + v_2) = aT(v_1 + v_2) = a(T(v_1) + T(v_2))
\]
\[
= aT(v_1) + aT(v_2) = (aT)(v_1) + (aT)(v_2).
\]

对于部分 b，

\[
(aT)(bv) = aT(bv) = a(bT(v)) = (ab)T(v)
\]

\[
(ba)T(v) = b(aT(v)) = b(aT)(v).
\]

### 推论 4.1
设 $V$ 和 $W$ 为向量空间。定义加法和标量乘法如定理 4.1 i、v 所示。则 $L(V, W)$ 也是一个向量空间。

### 证明 4.2
我们需要验证向量空间的九个公理。性质 0 由定理 4.1 i、iv、v 得出。其余公理的证明与我们对 $\mathcal{F}$ 所做的一样（不过需要指出，在后续的一个练习中需要证明 $0(v) = 0_W$ 是一个线性变换——这是验证性质 3 所必需的）。

我们希望读者能看到最终在推论 4.1 中达到高潮的复杂性进展：我们从向量空间 $V$ 和 $W$ 开始；由此定义一个线性变换 $T : V \rightarrow W$，进而产生一个由 $V$ 到 $W$ 的所有线性变换组成的向量空间 $L(V, W)$。

一个 **线性算子** 只是一个满足 $V = W$ 的线性变换 $T \in L(V, W)$。由于 $V = W$，我们使用简写记号 $T \in L(V)$。也许正是在这种环境下，这些函数获得了 **变换** 这一名称。因为，正如我们将在下面的示例中看到的，线性算子在某种意义上变换了向量空间的形状。

### 示例 4.9
定义 $T \in L(\mathbb{R}^2)$ 由 $T[a, b] = [b, a]$（可以轻松检查这确实是一个线性变换）。几何上，$T$ 是将 $\mathbb{R}^2$ 中的每个点关于直线 $y = x$ 反射。表达 $T$ 公式的另一种方式是

\[
T[a, b] = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix} \begin{bmatrix} a \\ b \end{bmatrix}.
\]

反射（和旋转）的集合是一组重要的线性算子。有关此主题的更深入讨论，请参见第 5 章第 5.3 节。

## 练习

- 1. 对于以下每个映射 $T : \mathbb{R}^n \longrightarrow \mathbb{R}^m$，判断它是否为线性变换，如果是，则将映射表示为某个矩阵 $A \in M_{mn}$ 的形式 $T(v) = Av$
- a. $T : \mathbb{R}^2 \longrightarrow \mathbb{R}^3$ 由 $T[a, b] = [a + b, 2a, b - a]$。
- b. $T : \mathbb{R}^3 \longrightarrow \mathbb{R}^2$ 由 $T[a, b, c] = [a + b, c^2]$。
- c. \( T: \mathbb{R}^2 \longrightarrow \mathbb{R}^2 \) 由 \( T[a, b] = [2b - a, 3a + 5b] \)。
- 2. 判断以下每个映射是否为线性变换：
- a. \( T: M_{nn} \longrightarrow M_{nn} \) 由 \( T(A) = A - A^T \)。
- b. \( T: M_{nn} \longrightarrow M_{nn} \) 由 \( T(A) = A^2 + A \)。
- c. \( T: \mathcal{F} \longrightarrow P_1 \) 由 \( T(f) = f(0) + f(1)x \)。
- d. \( T: \mathbb{R}^2 \longrightarrow P_2 \) 由 \( T[a, b] = a + bx + (a+b)x^2 \)。
- e. \( T: \mathbb{R}^n \longrightarrow \mathbb{R} \) 由 \( T(v) = u \cdot v \)，其中 \( u \in \mathbb{R}^n \) 为固定向量。
- f. \( T: P_1 \longrightarrow M_{nn} \) 由 \( T(a + bx) = aA + bB \)，其中 \( A, B \in M_{nn} \) 为固定矩阵。
- g. \( T: \mathcal{F} \longrightarrow \mathbb{R} \) 由 \( T(f) = f(0)/f(1) \)。
- h. \( T: \mathbb{R}^n \longrightarrow D_{nn} \) 由 \( T(v) = |v|I_n \)（其中 \( |v| \) 是 \( v \) 的模）。
- i. \( T: \mathbb{R}^2 \longrightarrow \mathcal{F} \) 由 \( T[a, b] = ae^{bx} \)。
- j. \( T: \mathcal{F} \longrightarrow \mathbb{R} \) 由 \( T(f) = f(0)f(1) \)。
- k. \( T: M_{nn} \longrightarrow M_{nn} \) 由 \( T(A) = AB - BA \)，其中 \( B \in M_{nn} \) 为固定矩阵。
- l. \( T: U_{22} \longrightarrow P_1 \) 由 \( T \begin{bmatrix} a & b \\ 0 & c \end{bmatrix} = a + (bc)x \)。
- m. \( T: \mathcal{F} \longrightarrow D_{nn} \) 由 \( T(f) = \begin{bmatrix} f(0) & 0 \\ 0 & f(0) \cdot f(1) \end{bmatrix} \)。
- n. \( T: \mathcal{D} \longrightarrow D_{22} \) 由 \( T(f) = \begin{bmatrix} f(0) & 0 \\ 0 & f'(0) \end{bmatrix} \)。
- o. \( T: D_{22} \longrightarrow \mathbb{R} \) 由 \( T \begin{bmatrix} a & 0 \\ 0 & b \end{bmatrix} = a - 2b \)。
- p. \( T: D_{22} \longrightarrow P_1 \) 由 \( T \begin{bmatrix} a & 0 \\ 0 & b \end{bmatrix} = a + (a+b)x \)。
- q. \( T: P_2 \longrightarrow D_{22} \) 由 \( T(a + bx + cx^2) = \begin{bmatrix} a & 0 \\ 0 & bc \end{bmatrix} \)。
- 3. 设 \( \mathcal{D} \) 表示实值可微函数的集合。证明映射 \( T: \mathcal{D} \longrightarrow \mathcal{F} \) 由 \( T(f) = f' \)（导数）是一个线性变换。
- 4. 设 $\mathcal{C}$ 表示实值连续函数的集合。证明映射 $T : \mathcal{C} \longrightarrow \mathcal{F}$ 由 $T(f)$ 等于 $f$ 的原函数（常数 $= 0$）是一个线性变换。
- 5. 设 $T : M_{nn} \longrightarrow \mathbb{R}$ 由 $T(A) = tr(A)$，即 $A$ 的迹。证明 $T$ 是一个线性变换。
- 6. 设 $V$ 为任意向量空间，并定义 $1_V : V \longrightarrow V$ 由 $1_V(v) = v$ 对所有 $v \in V$ 成立。证明这定义了一个线性变换。
- 7. 设 $V$ 和 $W$ 为任意向量空间，分别具有零向量 $0_V$ 和 $0_W$。定义映射 $0 : V \longrightarrow W$ 由 $0(v) = 0_W$ 对所有 $v \in V$ 成立。证明这定义了一个线性变换。
- 8. 选择任意标量 $a$ 并定义 $T : \mathcal{F} \longrightarrow \mathbb{R}$ 由 $T(f) = f(a)$。证明这定义了一个线性变换。
- 9. 设 $U, V, W$ 为向量空间，其中 $S \in L(U, V)$ 和 $T \in L(V, W)$。证明复合映射 $T \circ S \in L(U, W)$。
- 10. 证明如果 $T : W \longrightarrow W$ 是一个线性变换且 $T(v_1), T(v_2), \dots, T(v_n)$ 线性无关，则 $v_1, v_2, \dots, v_n$ 线性无关。
- 11. 固定一个角度 $\theta$ 并定义 $T \in L(\mathbb{R}^2)$ 由
  \[
  T[a, b] = \begin{bmatrix} \cos \theta & -\sin \theta \\ \sin \theta & \cos \theta \end{bmatrix} \begin{bmatrix} a \\ b \end{bmatrix}.
  \]
  几何上描述 $T$ 如何变换 $\mathbb{R}^2$ 中的点（读者可能希望先尝试 $\theta$ 的特定值）。用证明来证明你的答案。
- 12. 证明定理 4.1 的部分 ii、iii 和 iv。

## 4.2 核与像

在本节中，我们介绍两个在线性代数中起重要作用的重要子空间。但首先，我们提醒读者关于函数的一些定义。

### 定义 4.2
设 $f : X \longrightarrow Y$ 是从集合 $X$ 到集合 $Y$ 的函数。

- 1. $f$ 是 **一对一** 的（或 $1$-$1$）如果每当 $f(x_1) = f(x_2)$ 时，则有 $x_1 = x_2$，对于任何 $x_1, x_2 \in X$。换句话说，$f$ 的每个输出都来自 $X$ 中恰好一个输入。
- 2. $f$ 将 $X$ 映射 **到** $Y$ 上（即 $f$ 关于 $Y$ 是满射）如果对于所有 $y \in Y$ 存在一个 $x \in X$ 使得 $f(x) = y$。换句话说，$Y$ 的每个元素都通过 $f$ 来自 $X$ 的一个输入。

