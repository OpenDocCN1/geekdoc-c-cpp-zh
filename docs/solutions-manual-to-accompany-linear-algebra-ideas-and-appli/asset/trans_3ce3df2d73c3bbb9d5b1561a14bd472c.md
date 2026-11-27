

注记。若 m×n 矩阵 B 满足对所有使 |i − j| ≥ b 的 i 和 j 有 b_{ij} = 0，则称 B 为带宽为 b 的带矩阵。例如，一般 4×6 带宽为 2 的矩阵形式如下

```
B = \begin{bmatrix} * & * & 0 & 0 & 0 & 0 \\ * & * & * & 0 & 0 & 0 \\ 0 & * & * & * & 0 & 0 \\ 0 & 0 & * & * & * & 0 \end{bmatrix} \quad (6.96)
```

在 b = 2 的情况下，B 也可称为三对角矩阵。练习 6.136.d 中的矩阵 C 是一个上三角三对角矩阵，满足 A' = M_f C Q。若 C = V D U' 是 C 的 RSVD，则 A' = (M_f V) D (U Q)' 是 A' 的 RSVD。因此，我们使用 Householder 矩阵将 A 的 RSVD 计算简化为上三角三对角矩阵的 RSVD 计算。一般情况下也可进行类似的约化。练习 6.137 是这种约化的另一个例证。

### 6.137 本练习是练习 6.136 的延续。

- (a) 对于下方左侧的矩阵 A，求一个向量 P_1 ∈ ℝ³ 和一个标量 a'，使得 M_{P_1} A 为下方右侧形式的矩阵 A'。不要计算 M_{P_1} 或 M_{P_1} A。我们只需要 P_1 和 a'。

```
A = \begin{bmatrix} a & b & c \\ d & e & f \\ g & h & i \end{bmatrix}, \quad A' = \begin{bmatrix} a' & b' & c' \\ 0 & e' & f' \\ 0 & h' & i' \end{bmatrix}
```

- (b) 对于下方左侧的矩阵 B，求一个向量 P_2 ∈ ℝ² 和一个标量 b''，使得 B M_{P_2} 为下方右侧形式的矩阵 B'。不要计算 M_{P_2} 或 B M_{P_2}。我们只需要 P_2 和 b''。

```
B = \begin{bmatrix} b' & c' \\ e' & f' \\ h' & i' \end{bmatrix}, \quad B' = \begin{bmatrix} b'' & 0 \\ e'' & f'' \\ h'' & i'' \end{bmatrix},
```

- (c) 采用与 (a) 和 (b) 部分相同的记号，证明存在标量 a'' 和 b''，使得

```
M_{P_1} A \begin{bmatrix} 1 & \mathbf{0} \\ \mathbf{0} & M_{P_2} \end{bmatrix} = \begin{bmatrix} a'' & b'' & 0 \\ 0 & e'' & f'' \\ 0 & h'' & i'' \end{bmatrix}
```

- (d) 对于下方左侧的矩阵 C，求一个向量 P_3 ∈ ℝ² 和一个标量 e'''，使得 M_{P_3} C 为下方右侧形式的矩阵 C'。不要计算 M_{P_3} 或 M_{P_3} C。我们只需要 P_3 和 e'''。

\( C = \begin{bmatrix} e''' & f''' \\ h''' & i''' \end{bmatrix}, \quad C' = \begin{bmatrix} e''' & f''' \\ 0 & i''' \end{bmatrix} \)

- (e) 采用与 (a)–(d) 部分相同的记号，证明存在标量 a''' 和 b'''，使得

\( \begin{bmatrix} 1 & 0 \\ 0 & M_{P_3} \end{bmatrix} M_{P_1} A \begin{bmatrix} 1 & 0 \\ 0 & M_{P_2} \end{bmatrix} = \begin{bmatrix} a''' & b''' & 0 \\ 0 & e''' & f''' \\ 0 & 0 & i''' \end{bmatrix} \)

## 使用 Householder 矩阵对角化矩阵

### 6.138 设

\( A = \begin{bmatrix} 1 & 3 & 4 \\ 3 & 3 & 2 \\ 4 & 2 & 1 \end{bmatrix} \)

- (a) 求一个 P ∈ ℝ²，使得 M_P([3, 4]') = [5, 0]'，其中 M_P 为第 362 页的 Householder 矩阵 (6.62)。我们只需要 P，而不需要 M_P。（参见第 366 页的练习 6.85。）

- (b) 设 Q 为 3×3 矩阵

\( Q = \begin{bmatrix} 1 & 0 \\ 0 & M_p \end{bmatrix} \quad (6.97) \)

无需计算 M_p，说明为什么 A' = QAQ' 具有如下形式

\( A' = QAQ' = \begin{bmatrix} 1 & a & b \\ 5 & & \\ 0 & & E \end{bmatrix} \quad (6.98) \)

其中

\( E = M_p \begin{bmatrix} 3 & 2 \\ 2 & 1 \end{bmatrix} M_p \)

- (c) 证明在 (6.98) 中，a = 5 且 b = 0。提示：A = A'。

- (d) 假设 SAS^{-1} = D，其中 D 为对角矩阵。证明 TAT^{-1} = D，其中 T = QS。

注记。n×n 矩阵 A 的第一副对角线由条目 A_{i,i-1}（2 ≤ i ≤ n）组成。若 A 位于第一副对角线下方的所有条目均等于零，则称 A 为上 Hessenberg 矩阵——即，A_{ij} = 0，1 ≤ j < i − 1。例如，一般 4×7 上 Hessenberg 矩阵形式如下

![](img/424a3dbd3bb34a79d970369378aa2955_430_0.png)

练习 6.138.b 说明 Householder 矩阵可用于将一般 n×n 矩阵 A 的对角化简化为上 Hessenberg 矩阵 A' 的对角化。练习 6.138.c 说明若 A 为对称矩阵，则 A' 可选为带宽为 2 的对称带矩阵。练习 6.139 说明相同的约化适用于更大的矩阵。

### 6.139 设

![](img/424a3dbd3bb34a79d970369378aa2955_430_1.png)

- (a) 求一个 R ∈ ℝ³，使得 M_R[1, 2, 2]^t = [3, 0, 0]^t。

- (b) 设 Q_1 为 4×4 矩阵

![](img/424a3dbd3bb34a79d970369378aa2955_430_2.png)

无需计算 M_R，说明为什么 B_1 = Q_1 B Q_1^t 具有如下形式

![](img/424a3dbd3bb34a79d970369378aa2955_430_3.png)

其中

![](img/424a3dbd3bb34a79d970369378aa2955_430_4.png)

- (c) 事实上，C = \frac{1}{9}A，其中 A 如练习 6.138 所示。设

\( Q_2 = \begin{bmatrix} 1 & 0 \\ 0 & Q \end{bmatrix} \)

其中 Q 如练习 6.138.b 所示。证明 Q_2 B_1 Q_2' = B_2，其中 B_2 为上三角 Hessenberg 矩阵。

- (d) 利用 A 的对称性证明 B_2 为带宽为 1 的对称带矩阵。

## 6.8 埃尔米特矩阵与酉矩阵

在第 5.3 节中，我们讨论了具有复数项的矩阵。在本节中，我们将更深入地研究此类矩阵。我们使用“埃尔米特几何”，其名称源自法国数学家 Charles Hermite（1822–1901）。

回顾，ℂⁿ 是所有具有复数项的 n×1 矩阵的集合。因此，ℂⁿ 的一般元素为

\( Z = [z_1, z_2, \dots, z_n]^t \) (6.101)

其中

\( z_k = x_k + i y_k \)

且 i = √(−1)。空间 ℂⁿ 是一个复向量空间。（参见第 303 页。）

在第 5.3 节中，我们曾评论 ℂ 可与 ℝ² 识别。具体而言，z = x + iy 与以下内容识别

\( z_r = \begin{bmatrix} x \\ y \end{bmatrix} \)

若 w 为复数，则乘以 w 可用一个 2×2 矩阵来描述。具体而言，若 w = u + iv 且 z = x + iy，则

\(\begin{aligned} wz &= (u + iv)(x + iy) \ &= (ux - vy) + i(vx + uy) \end{aligned}\)

因此

\(\begin{aligned} (wz)_r &= \begin{bmatrix} ux - vy \\ vx + uy \end{bmatrix} = \begin{bmatrix} u & -v \\ v & u \end{bmatrix} \begin{bmatrix} x \\ y \end{bmatrix} \end{aligned}\) (6.102)

其中

< u + i v > = \begin{bmatrix} u & -v \\ v & u \end{bmatrix} \quad (6.103)

证明对于所有复数 z 和 w，均有

< z w > = < z > < w > \quad (6.104)

留作练习。

同样，我们可以将 ℂⁿ 视为 ℝ²ⁿ，通过将上述点 Z 识别为

Z_r = [x_1, y_1, x_2, y_2, \dots, x_n, y_n]^t \quad (6.105)

它属于 ℝ²ⁿ。由公式 (6.102) 可知，若 A 为 m×n 复矩阵，则

(AZ)_r = < A > Z_r \quad (6.106)

其中 < A > 为由以下定义的 2m×2n 实矩阵

< A >= \begin{bmatrix} < a_{11} > & \dots & < a_{1n} > \\ \vdots & \ddots & \vdots \\ < a_{m1} > & \dots & < a_{mn} > \end{bmatrix} \quad (6.107)

而 < a_{ij} > 为由 (6.103) 定义的 2×2 矩阵。以下命题是 (6.104) 的直接结果。

**提议 6.10** 设 A 和 B 分别为复数 m×n 和 n×p 矩阵。则

< A B > = < A > < B >

鉴于 (6.105)，定义 Z 的长度为

|Z| = |Z_r| = \sqrt{x_1^2 + y_1^2 + \cdots + x_n^2 + y_n^2} \quad (6.108)

因此，例如，

| [3 - 4i, 1 + 2i]^t | = \sqrt{3^2 + (-4)^2 + 1^2 + 2^2} = \sqrt{30}

同样，若 W = [w_1, w_2, \dots, w_n]^t ∈ ℂⁿ 且 w_j = u_j + v_j，我们定义

Z \cdot W = Z_r \cdot W_r = x_1 u_1 + y_1 v_1 + \cdots + x_n u_n + y_n v_n \quad (6.109)

遵照第 356 页的定义 6.10，我们称：

### 定义 6.13 n×n 复矩阵 A 是酉矩阵，若

\( |AZ| = |Z| \)

对所有 Z ∈ ℂⁿ 成立。

根据前面的讨论，A 是酉矩阵当且仅当 < A > 是正交矩阵，而这又等价于 < A >' < A > = I。（参见第 359 页的定理 6.19。）

注意

\( < u + iv >' = \begin{bmatrix} u & -v \\ v & u \end{bmatrix}' = \begin{bmatrix} u & v \\ -v & u \end{bmatrix} = < u - iv > \)

因此，对于 w ∈ ℂ，有 < w >' = < \overline{w} >。更一般地，由公式 (6.107) 可知，对于任何 m×n 复矩阵 A

\( < A >' = < \overline{A'} > \) (6.110)

矩阵

\( A^* = \overline{A'} \) (6.111)

称为 A 的 **埃尔米特伴随**。以下定理直接由第 359 页的定理 6.19 和提议 6.10 得出。

### 定理 6.29 设 A 为 n×n 复矩阵。则 A 是酉矩阵当且仅当 A* A = I。

正交矩阵的列向量构成 ℝⁿ 的一组标准正交基。这是第 311 页公式 (6.9) 的结果，该公式指出对于所有 X, Y ∈ ℝⁿ

\( X \cdot Y = Y' X \) (6.112)

该公式在 ℂⁿ 中不成立。

例如，若 Z = [1 + 2i, 3 + 4i]', W = [5 - 6i, 7 + 8i]' ∈ ℂ²，则

\( Z \cdot W = 1 \cdot 5 - 2 \cdot 6 + 3 \cdot 7 + 4 \cdot 8 = 46 \\
W'Z = (1 + 2i)(5 - 6i) + (3 + 4i)(7 + 8i) = 6 + 56i \)

