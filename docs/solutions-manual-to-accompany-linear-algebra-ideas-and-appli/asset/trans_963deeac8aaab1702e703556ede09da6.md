

这些 \(3 \times 3\) 行列式均为零。例如，

```
\(\begin{vmatrix} 6 & 7 & 8 \\ 10 & 11 & 12 \\ 14 & 15 & 16 \end{vmatrix} = 6 \begin{vmatrix} 11 & 12 \\ 15 & 16 \end{vmatrix} - 7 \begin{vmatrix} 10 & 12 \\ 14 & 16 \end{vmatrix} + 8 \begin{vmatrix} 10 & 11 \\ 14 & 15 \end{vmatrix}\)
\(= 6[(11 \cdot 16) - (15 \cdot 12)] - 7[(10 \cdot 16) - (14 \cdot 12)] + 8[(10 \cdot 15) - (11 \cdot 14)]\)
\(= 0\)
```

因此，答案是零。

公式 (4.3) 似乎表明在计算行列式时第一行起着特殊作用。情况并非如此，原因是以下 **行互换性质**，该性质将在本节末尾证明。

## 定理 4.1 (行互换性质)

设 \(A\) 为一个 \(n \times n\) 矩阵，假设 \(B\) 是通过交换 \(A\) 的两行得到的。则 \(\det B = -\det A\)。

因此，例如，

```
\(\begin{vmatrix} 6 & 7 & 8 \\ 9 & 10 & 11 \\ 12 & 13 & 14 \end{vmatrix} = - \begin{vmatrix} 9 & 10 & 11 \\ 6 & 7 & 8 \\ 12 & 13 & 14 \end{vmatrix}\)
\(= - \left( 9 \begin{vmatrix} 7 & 8 \\ 13 & 14 \end{vmatrix} - 10 \begin{vmatrix} 6 & 8 \\ 12 & 14 \end{vmatrix} + 11 \begin{vmatrix} 6 & 7 \\ 12 & 13 \end{vmatrix} \right) \quad (4.4)\)
```

其结果与之前一样为 0。

方程 (4.4) 的最后一行是将行列式展开过程应用于第二行所得结果的负值：

```
\(9 \det \begin{bmatrix} 6 & 7 & 8 \\ 9 & 10 & 11 \\ 12 & 13 & 14 \end{bmatrix} - 10 \det \begin{bmatrix} 6 & 7 & 8 \\ 9 & 10 & 11 \\ 12 & 13 & 14 \end{bmatrix} + 11 \det \begin{bmatrix} 6 & 7 & 8 \\ 9 & 10 & 11 \\ 12 & 13 & 14 \end{bmatrix}\)
```

行互换性质可用于证明：在一般情况下，如果沿任何偶数行展开，得到的是行列式的负值。

行互换性质还意味着，如果沿奇数行展开，得到的是行列式本身：

```
\(\begin{vmatrix} 6 & 7 & 8 \\ 9 & 10 & 11 \\ 12 & 13 & 14 \end{vmatrix} = 12 \begin{vmatrix} 7 & 8 \\ 10 & 11 \end{vmatrix} - 13 \begin{vmatrix} 6 & 8 \\ 9 & 11 \end{vmatrix} + 14 \begin{vmatrix} 6 & 7 \\ 9 & 10 \end{vmatrix}\)
```

以下定理是对前面讨论的一般性陈述。证明见本节末尾。

## 定理 4.2

设 \(A\) 为一个 \(n \times n\) 矩阵。则对于每个 \(i\)，

\(\det A = (-1)^{i+1}(a_{i1} \det A_{i1} - a_{i2} \det A_{i2} + \dots + (-1)^{i-1}a_{in} \det A_{in}) \quad (4.5)\)

其中 \(A_{ik}\) 如定义 4.1 所定义。

## 示例 4.3

通过沿第二行展开，重做示例 4.1。

解答。由于我们使用第二行，首先减去第一个乘积，之后交替符号。因此，

\(\begin{vmatrix} 2 & 0 & 1 \\ 6 & 1 & 7 \\ 4 & 5 & 9 \end{vmatrix} = -6 \begin{vmatrix} 0 & 1 \\ 5 & 9 \end{vmatrix} + 1 \begin{vmatrix} 2 & 1 \\ 4 & 9 \end{vmatrix} - 7 \begin{vmatrix} 2 & 0 \\ 4 & 5 \end{vmatrix}\)
\(= 30 + 14 - 70 = -26\)

根据前面的计算，如果将第二行中的每个元素加倍，行列式的值也会加倍。因此，无需任何额外工作，我们可以说

\(\begin{vmatrix} 2 & 0 & 1 \\ 12 & 2 & 14 \\ 4 & 5 & 9 \end{vmatrix} = -52\)

由于我们可以沿任何行展开，将矩阵的任何一行乘以一个常数，会使行列式乘以同一个常数：

## 定理 4.3 (行标量性质)

假设 \(n \times n\) 矩阵 \(B\) 是通过将 \(A\) 中第 \(i\) 行的每个元素乘以某个标量 \(c\) 得到的。则 \(\det B = c \det A\)。

证明。与之前一样，我们令 \(B_{ik}\) 和 \(A_{ik}\) 分别为从 \(A\) 和 \(B\) 中删除第 \(i\) 行和第 \(k\) 列所得到的矩阵。由于 \(B\) 与 \(A\) 仅在第 \(i\) 行不同，因此对所有 \(k\) 都有 \(B_{ik} = A_{ik}\)。沿第 \(i\) 行展开 \(\det B\) 可得

\(\det B = (-1)^{i+1}(ca_{i1} \det A_{i1} - ca_{i2} \det A_{i2} + \dots + (-1)^{i-1}ca_{in} \det A_{in})\)
\(= c \left( (-1)^{i+1}(a_{i1} \det A_{i1} - a_{i2} \det A_{i2} + \dots + (-1)^{i-1}a_{in} \det A_{in}) \right)\)
\(= c \det A\)

## 示例 4.4

在不计算行列式的情况下，A 和 B 的行列式有何关系？

![](img/424a3dbd3bb34a79d970369378aa2955_264_0.png)

解答。我们对 B 使用标量性质和互换性质，得出结论

![](img/424a3dbd3bb34a79d970369378aa2955_264_1.png)

我们也可以通过沿列展开来计算行列式。同样，沿偶数列展开得到的是行列式的负值。该定理也将在本节末尾证明。

## 定理 4.4

设 A 为一个 \( n \times n \) 矩阵。则对于每个 \( j \),

![](img/424a3dbd3bb34a79d970369378aa2955_264_2.png)

其中 \( A_{ik} \) 如定义 4.1 所定义。

## 示例 4.5

通过沿任何行或列展开来计算 det A：

![](img/424a3dbd3bb34a79d970369378aa2955_264_3.png)

解答。由于第二列只有一个非零项，我们使用它。由于我们沿偶数列展开，第一项被减去：

![](img/424a3dbd3bb34a79d970369378aa2955_264_4.png)

![](img/424a3dbd3bb34a79d970369378aa2955_264_5.png)

我们沿第二行展开这个 \(3 \times 3\) 行列式：

\(-5 \begin{vmatrix} -1 & 2 \\ 6 & -9 \end{vmatrix} + 3 \begin{vmatrix} 1 & 0.700 \\ 1 & -9.000 \end{vmatrix} = 34.5\)

回顾一下，如果主对角线下方的所有元素均为零，则称该矩阵为上三角矩阵。计算上三角矩阵的行列式很简单。

## 示例 4.6

求下列矩阵的行列式

\(A = \begin{bmatrix} 2 & 7 & -1 & 16 \\ 0 & 3 & -2 & 9 \\ 0 & 0 & 4 & 8 \\ 0 & 0 & 0 & 6 \end{bmatrix}\)

解答。沿第一列展开行列式，我们看到

\(\begin{vmatrix} 2 & 7 & -1 & 16 \\ 0 & 3 & -2 & 9 \\ 0 & 0 & 4 & 8 \\ 0 & 0 & 0 & 6 \end{vmatrix} = 2 \begin{vmatrix} 3 & -2 & 9 \\ 0 & 4 & 8 \\ 0 & 0 & 6 \end{vmatrix}\)
\(= 2 \cdot 3 \begin{vmatrix} 4 & 8 \\ 0 & 6 \end{vmatrix}\)
\(= 2 \cdot 3 \cdot 4 \cdot 6 = 144\)

因此，行列式就是主对角线上元素的乘积。

如果使用与上面示例相同的推理，证明以下结果并不困难：

## 定理 4.5

上三角矩阵的行列式是主对角线上元素的乘积。

在第 4.2 节中，我们将描述比目前所介绍的更高效的行列式计算方法。这些技术基于我们下面将描述的一些行列式的一般性质。

## 定理 4.6 (行加法性质)

设 $U$、$V$ 和 $A_i$ 为 $1 \times n$ 行矩阵，其中 $i = 2, 3, ..., n$。则

\[ \det \begin{bmatrix} U+V \\ A_2 \\ A_3 \\ \vdots \\ A_n \end{bmatrix} = \det \begin{bmatrix} U \\ A_2 \\ A_3 \\ \vdots \\ A_n \end{bmatrix} + \det \begin{bmatrix} V \\ A_2 \\ A_3 \\ \vdots \\ A_n \end{bmatrix} \]

其他行也存在类似的等式。

**证明。** 设 $A$ 为前面等式左边的矩阵。令 $A_{in}$ 如定义 4.1 所定义。沿第一行展开可得

\[ \begin{aligned} \det A &= (u_1 + v_1) \det A_{11} - (u_2 + v_2) \det A_{12} + (u_3 + v_3) \det A_{13} + \cdots \\ &\quad + (-1)^{n-1}(u_n + v_n) \det A_{1n} \\ &= u_1 \det A_{11} - u_2 \det A_{12} + u_3 \det A_{13} + \cdots + (-1)^{n-1}u_n \det A_{1n} \\ &\quad + v_1 \det A_{11} - v_2 \det A_{12} + v_3 \det A_{13} + \cdots + (-1)^{n-1}v_n \det A_{1n} \\ &= \det B + \det C \end{aligned} \]

其中 $B$ 和 $C$ 分别是加法性质陈述中右边的第一个和第二个矩阵。

这证明了第一行的结果。其他行的有效性可以类似地得出，因为我们可以沿任何行展开行列式（定理 4.2）。

## 示例 4.7

已知

\[ \begin{vmatrix} 1 & 2 & 3 \\ 0 & 2 & 2 \\ 1 & 0 & 0 \end{vmatrix} = -2 \]

计算

\[ \begin{vmatrix} 1 & 2 & 3 \\ 0 & 2 & 2 \\ 1 & 0 & 5 \end{vmatrix} \]

**解答。** 我们将把加法性质应用于第三行。我们注意到

[1, 0, 5] = [1, 0, 0] + [0, 0, 5]

