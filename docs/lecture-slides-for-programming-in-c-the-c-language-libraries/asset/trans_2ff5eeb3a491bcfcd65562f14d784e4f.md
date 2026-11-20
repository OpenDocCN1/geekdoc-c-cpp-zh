

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1713_0.png)

- 需要 $\Theta(mn)$ 次工作（这是最优的）
- 在最内层循环中，对 $b$ 的访问可能使用很大的步长
- 对 $b$ 的步长访问可能导致大量缓存未命中
- 如果无法同时将 $b$ 的整列的所有块保留在缓存中，则每次访问 $b$ 都会未命中
- 在这种情况下，最多有 $\lceil mn/L \rceil + 1 + mn$ 次缓存未命中
- 任何矩阵转置算法都必须访问 $a$ 的所有 $mn$ 个元素和 $b$ 的所有 $mn$ 个元素，这最多会导致 $2(\lceil mn/L \rceil + 1)$ 次缓存未命中
- 朴素矩阵转置比此多出 $mn$ 次缓存未命中

## 缓存无关矩阵转置

- 给定 \( m \times n \) 矩阵 \( A \) 和 \( n \times m \) 矩阵 \( B \)，将 \( A^T \) 放入 \( B \)
- 基于分治策略
- 算法将维度 \( m \) 和 \( n \) 中较大的一半对半划分，并递归
- 如果 \( m = \max\{m, n\} \)（即 \( A \) 中行数最大）：
  \( A = [A_1 \quad A_2], \quad B = \begin{bmatrix} B_1 \\ B_2 \end{bmatrix} \)
- 如果 \( n = \max\{m, n\} \)（即 \( A \) 中列数最大）：
  \( A = \begin{bmatrix} A_1 \\ A_2 \end{bmatrix}, \quad B = [B_1 \quad B_2] \)
- 从概念上讲，递归的基本情况发生在 \( m = n = 1 \) 时
- 在实践中，提前停止递归

## 缓存无关矩阵转置示例

[a11 a12; a21 a22], [b11 b12; b21 b22]

[a11 | a12], [b11 / b21]

[a21 | a22], [b12 / b22]

[a11], [b11]

[a12], [b21]

[a21], [b12]

[a22], [b22]

## 缓存无关矩阵转置：性能

- 令 $L$ 表示每个缓存块中的数组元素数量
- 对于 $m \times n$ 矩阵，缓存无关矩阵转置算法：
  - 需要 $\Theta(mn)$ 次工作
  - 导致 $\Theta(1 + mn/L)$ 次缓存未命中
- 任何矩阵转置算法都必须写入 $mn$ 个不同的元素，这些元素至少占据 $\lceil mn/L \rceil = \Omega(1 + mn/L)$ 条缓存行
- 因此，缓存无关算法在渐进意义上是最优的

## 朴素矩阵乘法

朴素矩阵乘法代码具有以下形式：

```
template <class T, int m, int n, int p>
void multiply(const T (&a) [m][n], const T (&b) [n][p],
              T (&c) [m][p]) {
  for (int i = 0; i < m; ++i) {
    for (int j = 0; j < p; ++j) {
      T sum = T(0);
      for (int k = 0; k < n; ++k) {
        sum += a[i][k] * b[k][j];
      }
      c[i][j] = sum;
    }
  }
}
```

- 数组按行主序存储
- 在最内层循环中，b 的访问可能使用很大的步长，这会带来问题
- 在次内层循环中，a 的某一行被连续访问 p 次，如果该行无法放入缓存，这会带来问题
- 在较大的矩阵情况下，很可能导致许多不必要的缓存未命中

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1718_0.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1718_1.png)

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1718_2.png)

- 缓存块存储 B 矩阵的元素
- 最内层循环（k 变化的循环）计算 a 的第 i 行与 b 的第 k 列的点积，得到 c 的第 (i, j) 个元素
- 次内层循环（遍历 j）更改用于与 a 的第 i 行进行点积的 b 的列（重复使用 a 的第 i 行 p 次）
- 需要 Θ(mnp) 次工作，在方阵情况下为 Θ(n³)
- 假设 a 的行和 b 的列无法同时放入缓存，算法会导致 Θ(mnp/B + n²p/B + mp/B) 次缓存未命中，在方阵情况下为 Θ(n³/B)

## 缓存无关矩阵乘法

- 给定 \( m \times n \) 矩阵 \( A \) 和 \( n \times p \) 矩阵 \( B \)，计算 \( AB \)
- 基于分治策略
- 算法将三个维度 \( m, n, p \) 中最大的一半对半划分，并递归
- 如果 \( m = \max\{m, n, p\} \)（即 \( A \) 中行数最大）：
  \( AB = \begin{bmatrix} A_1 \\ A_2 \end{bmatrix} B = \begin{bmatrix} A_1 B \\ A_2 B \end{bmatrix} \)
- 如果 \( n = \max\{m, n, p\} \)（即 \( A \) 的列数和 \( B \) 的行数最大）：
  \( AB = \begin{bmatrix} A_1 & A_2 \end{bmatrix} \begin{bmatrix} B_1 \\ B_2 \end{bmatrix} = A_1 B_1 + A_2 B_2 \)
- 如果 \( p = \max\{m, n, p\} \)（即 \( B \) 中列数最大）：
  \( AB = A \begin{bmatrix} B_1 & B_2 \end{bmatrix} = \begin{bmatrix} AB_1 & AB_2 \end{bmatrix} \)
- 从概念上讲，递归的基本情况发生在 \( m = n = p = 1 \) 时，此时两个元素相乘并加入结果矩阵
- 但在实践中，在更高层级停止递归

## 缓存无关矩阵乘法（示例）

\begin{bmatrix} c_{11} & c_{12} \\ c_{21} & c_{22} \end{bmatrix} = \begin{bmatrix} a_{11} & a_{12} \\ a_{21} & a_{22} \end{bmatrix} \begin{bmatrix} b_{11} & b_{12} \\ b_{21} & b_{22} \end{bmatrix}

[c_{11} \quad c_{12}] = [a_{11} \quad a_{12}] \begin{bmatrix} b_{11} & b_{12} \\ b_{21} & b_{22} \end{bmatrix}

[c_{21} \quad c_{22}] = [a_{21} \quad a_{22}] \begin{bmatrix} b_{11} & b_{12} \\ b_{21} & b_{22} \end{bmatrix}

[c_{11}] = [a_{11} \mid a_{12}] \begin{bmatrix} b_{11} \\ b_{21} \end{bmatrix}
[c_{12}] = [a_{11} \mid a_{12}] \begin{bmatrix} b_{12} \\ b_{22} \end{bmatrix}
[c_{21}] = [a_{21} \mid a_{22}] \begin{bmatrix} b_{11} \\ b_{21} \end{bmatrix}
[c_{22}] = [a_{21} \mid a_{22}] \begin{bmatrix} b_{12} \\ b_{22} \end{bmatrix}

[c_{11}] += [a_{11}][b_{11}]
[c_{11}] += [a_{12}][b_{21}]
[c_{12}] += [a_{11}][b_{12}]
[c_{12}] += [a_{12}][b_{22}]
[c_{21}] += [a_{21}][b_{11}]
[c_{21}] += [a_{22}][b_{21}]
[c_{22}] += [a_{21}][b_{12}]
[c_{22}] += [a_{22}][b_{22}]

- 将 \( m \times n \) 矩阵乘以 \( n \times p \) 矩阵：
  - 需要 \(\Theta(mnp)\) 次工作
  - 导致 \(\Theta \left( m + n + p + \frac{1}{L}(mn + np + mp) + \frac{1}{BM^{1/2}}mnp \right)\) 次缓存未命中
- 将两个方阵相乘（即 \( m = n = p \)）：
  - 需要 \(\Theta(n^3)\) 次工作
  - 导致 \(\Theta \left( \frac{1}{BM^{1/2}}n^3 \right)\) 次缓存未命中
- Hong 和 Kung（1981）已证明这是矩阵乘法缓存未命中的最优界
- 因此，缓存无关算法是最优的

- 给定两个 \( n \times n \) 矩阵 \( A \) 和 \( B \)，其中 \( n \) 是 2 的幂，计算 \( C = AB \)
- 基于分治的方法
- 将 \( A, B \) 和 \( C \) 分区为大小相等的块矩阵：
  \( A = \begin{bmatrix} A_{1,1} & A_{1,2} \\ A_{2,1} & A_{2,2} \end{bmatrix}, \quad B = \begin{bmatrix} B_{1,1} & B_{1,2} \\ B_{2,1} & B_{2,2} \end{bmatrix}, \quad C = \begin{bmatrix} C_{1,1} & C_{1,2} \\ C_{2,1} & C_{2,2} \end{bmatrix} \)
- 定义（仅使用 7 次矩阵乘法，而非 8 次）：
  \( M_1 = (A_{1,1} + A_{2,2})(B_{1,1} + B_{2,2}), \quad M_2 = (A_{2,1} + A_{2,2})B_{1,1}, \)
  \( M_3 = A_{1,1}(B_{1,2} - B_{2,2}), \quad M_4 = A_{2,2}(B_{2,1} - B_{1,1}), \)
  \( M_5 = (A_{1,1} + A_{1,2})B_{2,2}, \quad M_6 = (A_{2,1} - A_{1,1})(B_{1,1} + B_{1,2}), \)
  \( M_7 = (A_{1,2} - A_{2,2})(B_{2,1} + B_{2,2}) \)
- 可按如下方式计算 \( C \)：
  \( C_{1,1} = M_1 + M_4 - M_5 + M_7, \quad C_{1,2} = M_3 + M_5, \)
  \( C_{2,1} = M_2 + M_4, \quad C_{2,2} = M_1 - M_2 + M_3 + M_6 \)
- Strassen 矩阵乘法算法在缓存无关意义上是最优的

## 离散傅里叶变换（DFT）

- n 个复数组成的向量 x 的离散傅里叶变换（DFT）是 n 个复数组成的向量 y，由以下公式给出
  \( y(i) = \sum_{j=0}^{n-1} x(j)\omega_n^{-ij} \quad \text{where } \omega_n = e^{2\pi\sqrt{-1}/n} \)
- 对于 n 的任意分解 n = n_1 n_2，有
  \( y(i_1 + i_2 n_1) = \sum_{j_2=0}^{n_2-1} \left[ \left( \sum_{j_1=0}^{n_1-1} x(j_1 n_2 + j_2) \omega_{n_1}^{-i_1 j_1} \right) \omega_n^{-i_1 j_2} \right] \omega_{n_2}^{-i_2 j_2} \)
- 在上述方程中，内层和外层求和均为 DFT
- 在操作上，上述方程指定的计算可以通过以下步骤执行：
  - 1 计算 n_2 个大小为 n_1 的 DFT（即内层求和）
  - 2 将结果乘以因子 $\omega_n^{-i_1 j_2}$（称为旋转因子）
  - 3 计算 n_1 个大小为 n_2 的 DFT（即外层求和）

