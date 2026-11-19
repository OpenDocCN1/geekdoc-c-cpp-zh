

## 2.2 高斯消元法

我们已准备好介绍一种求解线性方程组的系统方法。该方法简单，在本书余下部分将被频繁使用。首先，回顾一下，每个线性方程组都有一个关联的增广矩阵：

### 示例 2.2 与线性方程组关联的增广矩阵

```
\begin{cases} 2x_1 + x_2 - x_3 = 0 \\ x_1 - 3x_2 + x_3 = 7 \\ -3x_1 + x_2 + x_3 = -5 \end{cases}
```

是

```
\left[ \begin{array}{ccc|c} 2 & 1 & -1 & 0 \\ 1 & -3 & 1 & 7 \\ -3 & 1 & 1 & -5 \end{array} \right]
```

在求解线性方程组时，我们希望在不改变解集的前提下操作方程，并得到一个更“理想”的方程组，以便我们能轻易识别解集。下面的操作实现了这一目标。

### 定义 2.3 以下三种操作称为初等行变换，可应用于线性方程组或其关联的增广矩阵：

- 1. 将第 i 个方程（或增广矩阵的第 i 行）乘以非零标量 a。记法为 aRi。
- 2. 交换第 i 个方程和第 j 个方程（或增广矩阵的第 i 行和第 j 行）。记法为 Ri ↔ Rj。
- 3. 将第 i 个方程的 a 倍加到第 j 个方程上（或将增广矩阵第 i 行的 a 倍加到第 j 行）。记法为 aRi + Rj。

### 示例：我们通过一个例子说明这三种操作。

```
\begin{cases} 2x - y = 6 \\ x + 6y = -1 \end{cases} \xrightarrow{-3R_2} \begin{cases} 2x - y = 6 \\ -3x - 18y = 3 \end{cases} \quad \xrightarrow{R_1 \leftrightarrow R_2} \begin{cases} -3x - 18y = 3 \\ 2x - y = 6 \end{cases} \quad \xrightarrow{4R_2 + R_1} \begin{cases} 5x - 22y = 27 \\ 2x - y = 6 \end{cases}
```

注意，如果对相应的增广矩阵应用相同的操作，则所有信息都保留。我们使用增广矩阵来使过程稍微不那么繁琐。

```
$$
\begin{bmatrix} 2 & -1 & 6 \\ 1 & 6 & -1 \end{bmatrix} \xrightarrow{-3R_2} \begin{bmatrix} 2 & -1 & 6 \\ -3 & -18 & 3 \end{bmatrix}
$$
$$
R_1 + R_3 \xrightarrow{} \begin{bmatrix} -3 & -18 & 3 \\ 2 & -1 & 6 \end{bmatrix} \xrightarrow{4R_3 + R_1} \begin{bmatrix} 5 & -22 & 27 \\ 2 & -1 & 6 \end{bmatrix}
$$
```

当我们想要引用任意初等行变换时，将使用记法 \(\xrightarrow{op}\)。

### 定理 2.2 设 \(AX = B\) 为一个线性方程组，假设线性方程组 \(CX = D\) 是通过对 \(AX = B\) 应用一个初等行变换得到的。那么 \(AX = B\) 和 \(CX = D\) 具有相同的解集。

### 证明 2.2 为证明该定理，我们需要对每种初等行变换验证定理的陈述。我们的策略是表明 \(AX = B\) 的每个解也是 \(CX = D\) 的解，反之亦然。对于 \(R_i \leftrightarrow R_j\)，定理显而易见，因为重新排列方程的顺序不应影响解集。我们将对第一种操作验证该定理，并将第三种操作的证明留作练习。

为此，我们需要 \(AX = B\) 的展开记法：

```
$$
\begin{cases}
a_{11}x_1 + a_{12}x_2 + \cdots + a_{1n}x_n = b_1 \\
a_{21}x_1 + a_{22}x_2 + \cdots + a_{2n}x_n = b_2 \\
\vdots \\
a_{i1}x_1 + a_{i2}x_2 + \cdots + a_{in}x_n = b_i \\
\vdots \\
a_{m1}x_1 + a_{m2}x_2 + \cdots + a_{mn}x_n = b_m
\end{cases}
$$
```

对系统 \(AX = B\) 应用操作 \(aR_i (a \neq 0)\)，我们得到系统 \(CX = D\)：

```
$$
\begin{cases}
a_{11}x_1 + a_{12}x_2 + \cdots + a_{1n}x_n = b_1 \\
a_{21}x_1 + a_{22}x_2 + \cdots + a_{2n}x_n = b_2 \\
\vdots \\
a_{i1}x_1 + a_{i2}x_2 + \cdots + a_{in}x_n = ab_i \\
\vdots \\
a_{m1}x_1 + a_{m2}x_2 + \cdots + a_{mn}x_n = b_m
\end{cases}
$$
```

现在，假设 \([c_1, c_2, \dots, c_n]\) 是 \(AX = B\) 的一个解。这意味着

\(\left\{\begin{array}{l} a_{11}c_1 + a_{12}c_2 + \cdots + a_{1n}c_n = b_1 \\ a_{21}c_1 + a_{22}c_2 + \cdots + a_{2n}c_n = b_2 \\ \vdots \\ a_{i1}c_1 + a_{i2}c_2 + \cdots + a_{in}c_n = b_i \\ \vdots \\ a_{m1}c_1 + a_{m2}c_2 + \cdots + a_{mn}c_n = b_m \end{array}\right.\)

根据等式性质，我们可以将第 \(i\) 个方程乘以 \(a \neq 0\) 以得到

\(\left\{\begin{array}{l} a_{11}c_1 + a_{12}c_2 + \cdots + a_{1n}c_n = b_1 \\ a_{21}c_1 + a_{22}c_2 + \cdots + a_{2n}c_n = b_2 \\ \vdots \\ aa_{i1}c_1 + aa_{i2}c_2 + \cdots + aa_{in}c_n = ab_i \\ \vdots \\ a_{m1}c_1 + a_{m2}c_2 + \cdots + a_{mn}c_n = b_m \end{array}\right.\)

最后这一组方程表明 \([c_1, c_2, \dots, c_n]\) 也是 \(CX = D\) 的一个解。另一方面，假设 \([c_1, c_2, \dots, c_n]\) 是 \(CX = D\) 的一个解。这意味着

\(\left\{\begin{array}{l} a_{11}c_1 + a_{12}c_2 + \cdots + a_{1n}c_n = b_1 \\ a_{21}c_1 + a_{22}c_2 + \cdots + a_{2n}c_n = b_2 \\ \vdots \\ aa_{i1}c_1 + aa_{i2}c_2 + \cdots + aa_{in}c_n = ab_i \\ \vdots \\ a_{m1}c_1 + a_{m2}c_2 + \cdots + a_{mn}c_n = b_m \end{array}\right.\)

由于 \(a \neq 0\)，我们可以将第 \(i\) 个方程乘以 \(1/a\) 以得到

\(\left\{\begin{array}{l} a_{11}c_1 + a_{12}c_2 + \cdots + a_{1n}c_n = b_1 \\ a_{21}c_1 + a_{22}c_2 + \cdots + a_{2n}c_n = b_2 \\ \vdots \\ a_{i1}c_1 + a_{i2}c_2 + \cdots + a_{in}c_n = b_i \\ \vdots \\ a_{m1}c_1 + a_{m2}c_2 + \cdots + a_{mn}c_n = b_m \end{array}\right.\)

最后这一组方程表明 \([c_1, c_2, \dots, c_n]\) 也是 \(AX = B\) 的一个解。\(\square\)

### 推论 2.1 设 $AX = B$ 为一个线性方程组，假设线性方程组 $CX = D$ 是通过对 $AX = B$ 应用有限次初等行变换得到的。那么 $AX = B$ 和 $CX = D$ 具有相同的解集。

### 证明 2.3 证明通过归纳法和定理 2.2 得出，留作练习。$\square$

使用这些初等行变换，我们希望修改增广矩阵，使关联线性方程组的解显而易见。这种修改后的增广矩阵是一种我们现在定义的形式：

### 定义 2.4 矩阵 $A = [a_{ij}] 处于 **简化行阶梯形** 当满足以下矩阵条件时：

- 1. 从左到右读取每一行，每行的第一个非零元素（如果存在）是 1。每个这样的 1 称为 **主元**。
- 2. 每个主元上方和下方的元素均为 0。
- 3. 当 $a_{ij}$ 和 $a_{kl}$ ($i < k$) 为 $A$ 的主元时，则 $j < l$。我们说主元形成“阶梯”。
- 4. 从上到下读取，完全由零组成的行出现在最后。

### 示例 2.3 以下矩阵处于简化行阶梯形：

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_49_0.png)

关于简化行阶梯形的一个重要事实如下：

### 定理 2.3 每个矩阵行归约为唯一的行阶梯形。

我们指出，定理 2.3 的证明将涉及表明不同的简化行阶梯形产生不同的解集（如果我们将这些矩阵视为增广矩阵），然后引用定理 2.2。

现在我们准备好陈述求解任何线性方程组的方法，称为 **高斯消元法**：使用初等行变换将线性方程组的相应增广矩阵转换为简化行阶梯形。下面我们将给出线性方程组三种解集类型各的一个示例。

### 示例 2.4 考虑我们之前介绍的线性方程组：

\begin{cases} 2x_1 + x_2 - x_3 = 0 \\ x_1 - 3x_2 + x_3 = 7 \\ -3x_1 + x_2 + x_3 = -5 \end{cases} .

首先要做的是切换到关联的增广矩阵

\(\begin{bmatrix} 2 & 1 & -1 & | & 0 \\ 1 & -3 & 1 & | & 7 \\ -3 & 1 & 1 & | & -5 \end{bmatrix} .\)

粗略地说，从左到右（按列）工作，我们试图在主对角线上放置主元 1，并在每个 1 的上方和下方放置零：

\(\begin{bmatrix} 2 & 1 & -1 & | & 0 \\ 1 & -3 & 1 & | & 7 \\ -3 & 1 & 1 & | & -5 \end{bmatrix} \xrightarrow{R_1 \leftrightarrow R_2} \begin{bmatrix} 1 & -3 & 1 & | & 7 \\ 2 & 1 & -1 & | & 0 \\ -3 & 1 & 1 & | & -5 \end{bmatrix}\)

\(\xrightarrow{-2R_1 + R_2} \begin{bmatrix} 1 & -3 & 1 & | & 7 \\ 0 & 7 & -3 & | & -14 \\ -3 & 1 & 1 & | & -5 \end{bmatrix} \xrightarrow{3R_1 + R_3} \begin{bmatrix} 1 & -3 & 1 & | & 7 \\ 0 & 7 & -3 & | & -14 \\ 0 & -8 & 4 & | & 16 \end{bmatrix}\)

\(\xrightarrow{1R_3 \rightarrow R_3} \begin{bmatrix} 1 & -3 & 1 & | & 7 \\ 0 & -1 & 1 & | & 2 \\ 0 & -8 & 4 & | & 16 \end{bmatrix} \xrightarrow{(-1)R_2 \rightarrow R_2} \begin{bmatrix} 1 & -3 & 1 & | & 7 \\ 0 & 1 & -1 & | & -2 \\ 0 & -8 & 4 & | & 16 \end{bmatrix}\)

\(\xrightarrow{3R_2 + R_1} \begin{bmatrix} 1 & 0 & -2 & | & 1 \\ 0 & 1 & -1 & | & -2 \\ 0 & -8 & 4 & | & 16 \end{bmatrix} \xrightarrow{8R_2 + R_3} \begin{bmatrix} 1 & 0 & -2 & | & 1 \\ 0 & 1 & -1 & | & -2 \\ 0 & 0 & -4 & | & 0 \end{bmatrix}\)

\(\xrightarrow{(-1/4)R_3} \begin{bmatrix} 1 & 0 & -2 & | & 1 \\ 0 & 1 & -1 & | & -2 \\ 0 & 0 & 1 & | & 0 \end{bmatrix} \xrightarrow{2R_3 + R_1} \begin{bmatrix} 1 & 0 & 0 & | & 1 \\ 0 & 1 & -1 & | & -2 \\ 0 & 0 & 1 & | & 0 \end{bmatrix}\)

\(\xrightarrow{(1)R_2 + R_1} \begin{bmatrix} 1 & 0 & 0 & | & 1 \\ 0 & 1 & 0 & | & -2 \\ 0 & 0 & 1 & | & 0 \end{bmatrix}\)

现在我们已将矩阵化为简化行阶梯形，将其转换回关联的线性方程组，我们就得到了解：

