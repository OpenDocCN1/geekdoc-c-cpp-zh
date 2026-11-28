
增广矩阵为

| 2 | 3 | -5 |  | 8 |
|---|---|---|---|---|
| 4 | -7 | 22 |  | 15 |

第 3 列和第 4 列之间的虚线并非必需，但常用来表示增广矩阵。

如果两个矩阵具有相同的维数，并且它们的对应元素相等，则这两个矩阵相等。

### 例 19.4

如果 \(\begin{bmatrix} 6 & 4 & 3 & x \\ 2 & 9 & y & -3 \end{bmatrix} = \begin{bmatrix} z & 4 & 3 & -11 \\ 2 & w & 7 & -3 \end{bmatrix}\)，则 \(x = -11\)，\(y = 7\)，\(z = 6\)，且 \(w = 9\)。

### 例 19.5

对于矩阵 \(A = \begin{bmatrix} 1 & 2 & 6 \\ 7 & 8 & 9 \end{bmatrix}\)，\(B = \begin{bmatrix} 1 & 2 & 6 \\ 7 & 8 & 5 \end{bmatrix}\)，以及 \(C = \begin{bmatrix} 1 & 2 \\ 7 & 8 \end{bmatrix}\)，\(A \neq B\)，因为对应元素 \(a_{23} = 9\) 和 \(b_{23} = 5\) 不相等。\(A \neq C\)，因为它们具有不同的维数。

## 矩阵的加法和减法

如果 \(A\) 和 \(B\) 是两个矩阵，且维数均为 \(m \times n\)，那么它们的和（或差）被定义为另一个矩阵 \(C\)，其维数也为 \(m \times n\)，其中 \(C\) 的每个元素都是 \(A\) 和 \(B\) 对应元素的和（或差）。

### 例 19.6

(a) \(\begin{bmatrix} 2 & 3 & 5 \\ 6 & 7 & 8 \end{bmatrix} + \begin{bmatrix} 10 & 11 & 12 \\ 14 & 16 & 22 \end{bmatrix} = \begin{bmatrix} 2+10 & 3+11 & 5+12 \\ 6+14 & 7+16 & 8+22 \end{bmatrix} = \begin{bmatrix} 12 & 14 & 17 \\ 20 & 23 & 30 \end{bmatrix}\)

(b) \(\begin{bmatrix} 4 & 9 \\ -2 & 8 \\ 6 & 1 \end{bmatrix} + \begin{bmatrix} 16 & 21 \\ 2 & -8 \\ 9 & 14 \end{bmatrix} = \begin{bmatrix} 4+16 & 9+21 \\ -2+2 & 8+(-8) \\ 6+9 & 1+14 \end{bmatrix} = \begin{bmatrix} 20 & 30 \\ 0 & 0 \\ 15 & 15 \end{bmatrix}\)

(c) \(\begin{bmatrix} 1 & -5 \\ 4 & 3 \\ 2 & -1 \end{bmatrix} - \begin{bmatrix} 4 & -6 \\ 2 & 1 \\ -3 & 9 \end{bmatrix} = \begin{bmatrix} 1-4 & -5-(-6) \\ 4-2 & 3-1 \\ 2-(-3) & -1-9 \end{bmatrix} = \begin{bmatrix} -3 & 1 \\ 2 & 2 \\ 5 & -10 \end{bmatrix}\)

**注意** 只有当两个矩阵具有相同的维数时，才能对它们进行加法或减法运算。

### 例 19.7

如果 \(A = \begin{bmatrix} 4 & 2 & 7 & 9 \\ 5 & 4 & 6 & 1 \end{bmatrix}\) 且 \(B = \begin{bmatrix} 5 & 3 & 8 & 1 \\ 4 & 6 & 2 & 4 \end{bmatrix}\)，则求 \(A + B\)、\(A - B\) 和 \(B - A\)。

**解答**

\(A + B = \begin{bmatrix} 4+5 & 2+3 & 7+8 & 9+1 \\ 5+4 & 4+6 & 6+2 & 1+4 \end{bmatrix} = \begin{bmatrix} 9 & 5 & 15 & 10 \\ 9 & 10 & 8 & 5 \end{bmatrix}\)

\(A - B = \begin{bmatrix} 4-5 & 2-3 & 7-8 & 9-1 \\ 5-4 & 4-6 & 6-2 & 1-4 \end{bmatrix} = \begin{bmatrix} -1 & -1 & -1 & 8 \\ 1 & -2 & 4 & -3 \end{bmatrix}\)

\(B - A = \begin{bmatrix} 5-4 & 3-2 & 8-7 & 1-9 \\ 4-5 & 6-4 & 2-6 & 4-1 \end{bmatrix} = \begin{bmatrix} 1 & 1 & 1 & -8 \\ -1 & 2 & -4 & 3 \end{bmatrix\)

## 应用：医疗保健

### 例 19.8

在一项实验室实验开始时，对两组各四只老鼠进行计时，以观察它们通过迷宫需要多长时间。夜间通过迷宫的那组老鼠分别用时 8、6、5 和 7 秒。白天通过迷宫的那组老鼠分别用时 22、14、18 和 12 秒。(a) 使用这些信息写出一个 \(2 \times 4\) 矩阵。一周后，这些老鼠再次被送入迷宫。它们按照与上周相同的顺序进入。这一次，夜间组分别用时 4、3、5 和 3 秒完成迷宫，白天组分别用时 9、8、10 和 8 秒。(b) 将这些信息写成一个 \(2 \times 4\) 矩阵，并使用矩阵减法写出一个矩阵，显示每只老鼠完成迷宫所用时间的变化量。

**解答**

(a) 我们将夜间组放在第一行，白天组老鼠放在第二行。结果如下矩阵：

夜间组 \(\begin{bmatrix} 8 & 6 & 5 & 7 \end{bmatrix}\)

白天组 \(\begin{bmatrix} 22 & 14 & 18 & 12 \end{bmatrix}\)

(b) 一周结束时数据的矩阵为

夜间组 \(\begin{bmatrix} 4 & 3 & 5 & 3 \end{bmatrix}\)

白天组 \(\begin{bmatrix} 9 & 8 & 10 & 8 \end{bmatrix}\)

为了找出每只老鼠通过迷宫所用时间的变化量，我们从 (a) 中的矩阵减去最后一个矩阵。

夜间组 \(\begin{bmatrix} 8 & 6 & 5 & 7 \end{bmatrix} - \begin{bmatrix} 4 & 3 & 5 & 3 \end{bmatrix}\)

白天组 \(\begin{bmatrix} 22 & 14 & 18 & 12 \end{bmatrix} - \begin{bmatrix} 9 & 8 & 10 & 8 \end{bmatrix}\)

\(= \begin{bmatrix} 4 & 3 & 0 & 4 \\ 13 & 6 & 8 & 4 \end{bmatrix}\)

## 标量乘法

如果 \(A\) 是一个 \(m \times n\) 矩阵，\(k\) 是一个实数，那么 \(kA\) 是一个 \(m \times n\) 矩阵 \(B\)，其中对 \(A\) 的每个元素都有 \(b_{ij} = ka_{ij}\)。这称为标量乘法，实数 \(k\) 称为标量。

### 例 19.9

如果 \(A = \begin{bmatrix} 3 & 5 \\ 9 & 2 \end{bmatrix}\) 且 \(k = 4\)，则

\(kA = 4 \begin{bmatrix} 3 & 5 \\ 9 & 2 \end{bmatrix} = \begin{bmatrix} 4 \cdot 3 & 4 \cdot 5 \\ 4 \cdot 9 & 4 \cdot 2 \end{bmatrix} = \begin{bmatrix} 12 & 20 \\ 36 & 8 \end{bmatrix}\)

### 例 19.10

如果 \(B = \begin{bmatrix} 2 & 4 \\ -3 & 7 \end{bmatrix}\) 且 \(k = -\frac{1}{2}\)，则

\(kB = -\frac{1}{2} \begin{bmatrix} 2 & 4 \\ -3 & 7 \end{bmatrix} = \begin{bmatrix} -\frac{1}{2} \cdot 2 & -\frac{1}{2} \cdot 4 \\ -\frac{1}{2}(-3) & -\frac{1}{2} \cdot 7 \end{bmatrix} = \begin{bmatrix} -1 & -2 \\ \frac{3}{2} & -\frac{7}{2} \end{bmatrix}\)

这两个例子有助于表明 \(A + A = 2A\)，\(B + B + B = 3B\)，依此类推。

![](img/dc317dd5d49b1e251f8b6236a66beb18_932_0.png)

## 应用：商业

### 例 19.11

一家电脑零售商销售三种类型的电脑：个人电脑（PC）、商务电脑（BC）和工业电脑（IC）。该零售商有两家门店。下面的矩阵显示了每家门店每种电脑型号的库存数量。

### 例 19.11（续）

| | PC | BC | IC |
|---|---|---|---|
| A 店 | 6 | 18 | 12 |
| B 店 | 10 | 22 | 28 |

该零售商计划在不久的将来进行促销。为了在促销开始时每家门店都有足够的电脑库存，它计划订购当前数量的 1.5 倍。每家门店每种电脑应订购多少台？

**解答** 这里标量是 1.5，因此我们要将这个矩阵的每个元素乘以 1.5。结果为

A 店：\(1.5 \begin{bmatrix} 6 & 18 & 12 \end{bmatrix} = \begin{bmatrix} 9 & 27 & 18 \end{bmatrix}\)

B 店：\(1.5 \begin{bmatrix} 10 & 22 & 28 \end{bmatrix} = \begin{bmatrix} 15 & 33 & 42 \end{bmatrix}\)

因此，我们看到零售商需要为 A 店订购 9 台 PC，为 B 店订购 15 台；为 A 店订购 27 台 BC，为 B 店订购 33 台；为 A 店订购 18 台 IC，为 B 店订购 42 台。

在本节中，我们使用了矩阵的以下性质。

## 矩阵性质

如果 \(A\)、\(B\) 和 \(C\) 是三个矩阵，且维数都相同，\(0\) 是零矩阵，\(k\) 是一个实数，则

\(A + B = B + A\)（交换律）

\(A + 0 = 0 + A = A\)（加法的单位元）

\(A + (B + C) = (A + B) + C\)（结合律）

\(k(A + B) = kA + kB\)

## 习题集 19.1

给出习题 1–6 中矩阵的维数。解答习题 7–10。

- 1. \(\begin{bmatrix} 2 & 4 & 5 \\ 3 & 2 & 1 \end{bmatrix}\)
- 2. \(\begin{bmatrix} 3 & 4 & 6 \\ 2 & 5 & 9 \\ 8 & 7 & 2 \end{bmatrix}\)
- 3. \(\begin{bmatrix} 2 & 1 & 0 & 7 & 9 & 6 \\ 3 & 2 & 4 & 8 & 7 & 2 \\ 9 & 6 & 4 & 5 & 0 & 2 \end{bmatrix}\)
- 4. \(\begin{bmatrix} 3 \\ 2 \\ 1 \\ 4 \end{bmatrix}\)
- 5. \(\begin{bmatrix} 3 & 2 \\ 4 & 1 \\ 5 & 3 \\ 7 & 9 \end{bmatrix}\)
- 6. \(\begin{bmatrix} 1 & 2 & 4 & 6 & 9 & 11 & 12 \end{bmatrix}\)
- 7. 已知矩阵 \(A\)，确定元素 \(a_{11}\)、\(a_{24}\)、\(a_{21}\) 和 \(a_{32}\) 的值。

  \(A = \begin{bmatrix} 1 & 2 & 5 & 7 \\ 8 & 9 & 11 & 13 \\ 4 & 6 & 12 & 15 \end{bmatrix}\)

- 8. 已知矩阵 \(B\)，确定元素 \(b_{12}\)、\(b_{21}\)、\(b_{23}\) 和 \(b_{32}\) 的值。

  \(B = \begin{bmatrix} -5 & 0 & 2 \\ 4 & 7 & 9 \\ 5 & -8 & 11 \end{bmatrix}\)

- 9. 已知

  \(\begin{bmatrix} 4 & 3 & 2 & x \\ 5 & 9 & 7 & 11 \\ y & 8 & 3 & 4 \end{bmatrix} = \begin{bmatrix} 4 & 3 & z & 12 \\ w & 9 & 7 & 11 \\ 6 & 8 & 3 & 4 \end{bmatrix}\)

  确定 \(x\)、\(y\)、\(z\) 和 \(w\) 的值。

- 10. 已知

  \(\begin{bmatrix} 3 & 2 & x-2 \\ 4 & y+5 & 9 \\ w & 6 & 11 \end{bmatrix} = \begin{bmatrix} 3z & 2 & 7 \\ 4 & 3 & 9 \\ 7 & 11 & 2p \end{bmatrix}\)

  确定 \(x\)、\(y\)、\(z\)、\(w\) 和 \(p\) 的值。

### 在习题 11–14 中，求指定的和或差。

- 11. \(\begin{bmatrix} 3 & 2 & 1 & -4 \\ 9 & 7 & 6 & -1 \\ 4 & 3 & 5 & 2 \end{bmatrix} + \begin{bmatrix} -6 & 4 & 5 & -4 \\ 3 & 2 & 11 & 1 \\ 5 & -3 & 0 & 8 \end{bmatrix}\)
- 12. \(\begin{bmatrix} 2 & 4 \\ -5 & 1 \\ 3 & 4 \end{bmatrix} + \begin{bmatrix} 5 & -6 \\ 2 & 9 \\ 8 & 2 \end{bmatrix}\)
- 13. \(\begin{bmatrix} 3 & 2 & -1 \\ 9 & 12 & 4 \end{bmatrix} - \begin{bmatrix} 1 & 3 & -5 \\ 4 & 3 & 6 \end{bmatrix}\)
- 14. \(\begin{bmatrix} 3 & 2 & -1 & 5 \\ 4 & 3 & 11 & 9 \\ 16 & 4 & 3 & -8 \\ 12 & 5 & 4 & 6 \\ 2 & 9 & 18 & 7 \end{bmatrix} - \begin{bmatrix} 1 & 2 & -4 & 2 \\ 1 & 3 & 2 & 8 \\ 2 & -4 & 3 & 6 \\ 2 & -5 & 2 & -4 \\ 2 & 3 & -5 & 3 \end{bmatrix}\)

### 在习题 15–22 中，使用矩阵 A、B 和 C 求指定的矩阵，其中

\(A = \begin{bmatrix} 4 & 3 & 2 \\ 5 & 0 & 7 \end{bmatrix}\)，\(B = \begin{bmatrix} -5 & 4 & 2 \\ 3 & 1 & 8 \end{bmatrix}\)，以及 \(C = \begin{bmatrix} 5 & 8 & 4 \\ 6 & -2 & 9 \end{bmatrix}\)

- 15. \(A + B\)    17. \(3A\)    19. \(2B + C\)    21. \(2B - 3A\)
- 16. \(B - C\)    18. \(4B\)    20. \(4A - 3C\)    22. \(4C + 2B\)

### 在习题 23–30 中，使用矩阵 D、E 和 F 求指定的矩阵，其中

\(D = \begin{bmatrix} 4 \\ 2 \\ -1 \\ 5 \end{bmatrix}\)，\(E = \begin{bmatrix} 7 \\ 9 \\ -4 \\ 10 \end{bmatrix}\)，以及 \(F = \begin{bmatrix} 14 \\ 18 \\ -8 \\ 5 \end{bmatrix}\)

- 23. \(D - E\)    25. \(3E\)    27. \(3D + 2E\)    29. \(7D - 2F\)
- 24. \(E + F\)    26. \(F - 2E\)    28. \(2F - 7D\)    30. \(5E - 2F\)
