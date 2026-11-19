

A(\text{adj}(A)) = [a_{ij}][c_{ij}] = \sum_{k=1}^n a_{ik}c_{kj} = \sum_{k=1}^n a_{ik}a'_{jk} =

\begin{bmatrix} |A| & 0 & \cdots & 0 \\ 0 & |A| & \cdots & 0 \\ \vdots & \vdots & \ddots & \vdots \\ 0 & 0 & \cdots & |A| \end{bmatrix} = |A|I.

## 推论 2.6 如果 A 可逆，则 A^{-1} = (1/|A|)adj(A).

## 证明 2.29 这从定理 2.24 可以相当快地得出。由于假设 A 可逆，根据定理 2.21，|A| \neq 0。因此，我们可以将定理 2.24 中的方程两边乘以 1/|A| 以得到

\frac{1}{|A|}\text{adj}(A) \cdot A = I = A \cdot \frac{1}{|A|}\text{adj}(A).

因此，根据定义，\frac{1}{|A|}\text{adj}(A) 是 A 的逆矩阵。

## 示例 2.45 参见前一个示例。可以计算得出 |A| = 12，因此根据推论 2.6，

A^{-1} = \begin{bmatrix} 1/12 & 5/12 & -4/12 \\ -5/12 & -1/12 & 8/12 \\ 7/12 & -1/12 & -4/12 \end{bmatrix}.

在离开矩阵伴随矩阵概念之前，最后评论一下。推论 2.6 给出了计算 2×2 矩阵逆矩阵的一个简洁且易于记忆的公式：如果 A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}，则

A^{-1} = \begin{bmatrix} \frac{d}{|A|} & -\frac{b}{|A|} \\ -\frac{c}{|A|} & \frac{a}{|A|} \end{bmatrix}.

换句话说，对角线上的元素互换位置，对角线外的元素取负，并将所有元素除以 |A|。

## 示例 2.46 对于 A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}，|A| = -2 且

A^{-1} = \begin{bmatrix} \frac{4}{-2} & \frac{-2}{-2} \\ \frac{-3}{-2} & \frac{1}{-2} \end{bmatrix} = \begin{bmatrix} -2 & 1 \\ 3/2 & -1/2 \end{bmatrix}.

本节的最后一个主题是 $\mathbb{R}^n$（仅适用于 $n=2$ 或 $3$）元素的一种新运算，称为叉积（或外积、楔积、向量积）。

## 定义 2.19 设 $u = [d, e, f]$ 和 $v = [g, h, i]$ 为 $\mathbb{R}^3$ 中的两个向量。$u$ 和 $v$ 的叉积，记作 $u \times v$，等于

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_122_0.png)

记忆该公式的一个简单口诀是

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_122_1.png)

## 示例 2.47 设 $u = [1, 2, 3]$ 和 $v = [-1, 0, 2]$。则

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_122_2.png)

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_122_3.png)

叉积也可以对 $\mathbb{R}^2$ 中的向量进行运算，方法是将这些向量视为位于 $\mathbb{R}^3$ 的 $xy$-平面上。即，对于 $u = [a, b]$ 和 $[c, d]$，$u \times v = [a, b, 0] \times [c, d, 0]$。

以下是叉积的一些基本性质，其证明留作练习。

## 定理 2.25 设 $u, v, w \in \mathbb{R}^3$ 且 $a \in \mathbb{R}$。则

- i. $v \times u = -(u \times v)$.
- ii. $a(u \times v) = (au) \times v = u \times (av)$.
- iii. $u \times (v + w) = (u \times v) + (u \times w)$.
- iv. $(u + v) \times w = (u \times w) + (v \times w)$.
- v. $u \cdot (v \times w) = (u \times v) \cdot w$.
- vi. $u \times (v \times w) = (u \cdot w)v - (u \cdot v)w$.
- vii. $|u \times v| = |u||v| \sin \theta$，其中 $\theta$ 的定义与点积中的定义相同。

叉积有一个几何解释。可以证明 $u \times v$ 是一个垂直于包含向量 $u$ 和 $v$ 的平面的向量（参见图 2.1）。利用定理 2.25.vii，可以证明叉积的另外两个几何解释。

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_123_0.png)

图 2.1 叉积的几何解释。

## 推论 2.7 如果 \(u, v \in \mathbb{R}^3\)，则

- i. \(|u \times v|\) 表示以 \(u\) 和 \(v\) 为边的平行四边形的面积。
- ii. \(u\) 和 \(v\) 平行当且仅当 \(u \times v = 0\)。

## 练习

### 1. 考虑以下线性方程组：

```
\begin{cases} 3x - y = -5 \\ 2x + 3y = 4 \end{cases}.
```

- a. 使用克莱姆法则求解该方程组。
- b. 使用系数矩阵的逆矩阵求解该方程组。

### 2. 使用克莱姆法则求过点 \((1, 2)\) 和 \((-1, 4)\) 的抛物线 \(y = x^2 + ax + b\) 的方程。

### 3. 考虑以下矩阵：

```
A = \begin{bmatrix} -7 & 5 & 3 \\ 3 & -2 & -2 \\ 3 & -2 & -1 \end{bmatrix}.
```

- a. 使用高斯消元法求 \(A^{-1}\)。
- b. 已知余子矩阵为

$A' = \begin{bmatrix} -2 & -3 & 0 \\ -1 & & 1 \\ -4 & & -1 \end{bmatrix}$

，使用伴随矩阵求 $A^{-1}$。

### 4. 考虑以下矩阵：

$A = \begin{bmatrix} 1 & 2 & -1 \\ 3 & -1 & 2 \\ 1 & -2 & 0 \end{bmatrix} \qquad A' = \begin{bmatrix} 4 & 2 & -5 \\ 2 & 1 & \\ -5 & -7 & \end{bmatrix}$

补全 $A'$ 的各项并利用它求 $A^{-1}$。

### 5. 考虑以下矩阵：

$A = \begin{bmatrix} 2 & 1 & 4 \\ 3 & 2 & 5 \\ 0 & -1 & 1 \end{bmatrix}$

- a. 通过按行或列展开计算 $|A|$。
- b. 利用 a 部分描述以下线性方程组的解集：

$\begin{cases} 2x + y + 4z = 3 \\ 3x + 2y + 5z = 4 \\ -y + z = 1 \end{cases}$

- c. 使用克莱姆法则求解 b 部分中的方程组。
- d. 利用 a 部分解释为什么 $A^{-1}$ 存在。
- e. 使用伴随矩阵求 $A^{-1}$。
- f. 利用 e 部分求解 b 部分中的方程组。

### 6. 考虑以下矩阵：

$A = \begin{bmatrix} 2 & 1 \\ -3 & -2 \end{bmatrix} \qquad B = \begin{bmatrix} 1 \\ 0 \end{bmatrix}$

- a. 计算 $|A|$ 并解释为什么 $AX = B$ 有唯一解。
- b. 使用克莱姆法则求 $AX = B$ 的解。
- c. 解释为什么 $A^{-1}$ 存在，并使用推论 2.6 之后给出的 $2 \times 2$ 公式求 $A^{-1}$。
- d. 利用 c 部分求 $AX = B$ 的解。

### 7. 应用克莱姆法则求形式为 \(y = x^2 + ax + b\) 且过点 \((2, 11/4)\) 和 \((-1, 7/4)\) 的抛物线方程。

### 8. 对于点 \((-3, 47/6)\) 和 \((1, 7/6)\)，重复上一题。

### 9. 考虑圆的方程 \(x^2 + y^2 + ay + b = 0\)，其中 \(a\) 和 \(b\) 为实数。我们希望找到过点 \((-2, 3)\) 和 \((4, -1)\) 的这样的圆的方程。

- a. 建立求圆的方程组。
- b. 使用系数矩阵的逆矩阵求解 a 部分中的方程组。
- c. 使用克莱姆法则求解 a 部分中的方程组。

### 10. 考虑以下矩阵：

\(A = \begin{bmatrix} -4 & 7 & 6 \\ 3 & -5 & -4 \\ -2 & 4 & 3 \end{bmatrix} \qquad B = \begin{bmatrix} -2 \\ 0 \\ 1 \end{bmatrix}.\)

- a. 计算 \(rk(A)\)。
- b. 利用 a 部分判断 \(A\) 是否可逆。
- c. \(\text{adj}(A)\) 的第 1 行第 3 列的元素是什么？
- d. 将 \(A\) 表示为初等矩阵的乘积。
- e. 通过按第 2 列展开计算 \(|A|\)。
- f. 通过行化为上三角矩阵计算 \(|A|\)。
- g. 从任何前面的部分，可以对 \(AX = B\) 的解集说些什么？
- h. 使用 \(A\) 的逆矩阵求解 \(AX = B\)。

### 11. 对于以下矩阵重复上一题：

\(A = \begin{bmatrix} -7 & 5 & 3 \\ 3 & -2 & -2 \\ 3 & -2 & -1 \end{bmatrix} \qquad B = \begin{bmatrix} -2 \\ 0 \\ 1 \end{bmatrix}.\)

### 12. 考虑以下矩阵：

\(A = \begin{bmatrix} -1 & 2 & 2 \\ -2 & 4 & 2 \\ 4 & -9 & -6 \end{bmatrix}.\)

- a. 通过按行或列展开计算 \(|A|\)。
- b. 利用 a 部分判断 $A$ 是否可逆。
- c. 补全下面的伴随矩阵：

\(\text{adj}(A) = \begin{bmatrix} -6 & -6 & * \\ -4 & -2 & -2 \\ 2 & * & 0 \end{bmatrix}\)

- d. 利用 a 部分和 c 部分求 $A^{-1}$。
- e. 现在使用高斯消元法求 $A^{-1}$。
- f. 利用 d 部分求解以下线性方程组：

\(\begin{cases} -x + 2y + 2z &= 1 \\ -2x + 4y + 2z &= -2 \\ 4x - 9y - 6z &= 1 \end{cases}\)

- g. 现在使用克莱姆法则求解 f 部分中的方程组。

### 13. 考虑以下矩阵：

\(A = \begin{bmatrix} -3 & 6 & 4 \\ -2 & 4 & 2 \\ 4 & -7 & -8 \end{bmatrix}\)

- a. 求 $rk(A)$。
- b. 利用 a 部分判断 $A$ 是否可逆。
- c. 将 $A$ 表示为初等矩阵的乘积。
- d. adj($A$) 的第 3 行第 2 列的元素是什么？
- e. 通过按第 2 列展开计算 $|A|$。
- f. 使用初等行变换计算 $|A|$。

### 14. 考虑以下线性方程组：

\(\begin{cases} 2x + y - z &= 3 \\ x - 2y + z &= -6 \\ -x + 2y - 2z &= 11 \end{cases}\)

- a. 计算系数矩阵的行列式。
- b. 从 a 部分，可以对方程组的解集说些什么？（解释）
- c. 使用克莱姆法则求解该方程组。
- d. 使用高斯消元法求 $A^{-1}$。

