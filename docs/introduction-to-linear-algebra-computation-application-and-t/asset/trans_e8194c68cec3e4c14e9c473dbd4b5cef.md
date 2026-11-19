

= |u|^2 - 2(u \cdot v) + |v|^2.

将这两个观察结果相等并化简，即可得到所需结果。要证明 v，注意

|u \cdot v| = ||u|||v|| \cos \theta| = |u||v|| \cos \theta| \le |u||v|.

要证明 vi，注意使用 v 我们有

|u + v|^2 = (u + v) \cdot (u + v) = u \cdot u + 2(u \cdot v) + v \cdot v = |u|^2 + 2(u \cdot v) + |v|^2 \le |u|^2 + 2|u||v| + |v|^2 = (|u| + |v|)^2.

现在对两边开平方根，即可得到所需结果。

在定理 1.3.iii 中，u/|u| 被称为 u 的归一化。从几何上讲，u 的归一化是一个与 u 同方向的单位向量。

### 示例 1.4
在 R^3 中设 u = [1, -2, 3]。u 的模为，

|u| = \sqrt{(1)^2 + (-2)^2 + (3)^2} = \sqrt{14},

所以 u 的归一化将是

\begin{bmatrix} \frac{1}{\sqrt{14}}, & \frac{-2}{\sqrt{14}}, & \frac{3}{\sqrt{14}} \end{bmatrix}.

我们现在引入一些新的记号和术语。

### 定义 1.6
设 u 和 v 为 R^n 中的向量。v 沿 u 的分量，记作

comp_u v = |v| \cos \theta,

其中 \theta 如常是 u 与 v 之间的较小角。

分量具有几何解释。需要考虑两种情况：当 \theta 为锐角和钝角时。使用基本三角函数，可以验证 |comp_u v| 对应于图 1.3 中每种情况所指示的较粗线段的长度。

在这种情况下，comp_u v 是一个负量，尽管 -comp_u v 是较粗线段的长度（同样，简单的三角函数可以验证这一点）。现在有一种更简单的方法来计算分量，而无需求出角 \theta。注意

comp_u v = |v| \cos \theta = |v| \left( \frac{u \cdot v}{|u||v|} \right) = \frac{u \cdot v}{|u|}.

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_23_0.png)

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_23_1.png)

### 示例 1.5
我们计算 v = [1, -2, 3] 沿 u = [2, -3, 1] 的分量。

comp_u v = \frac{[2, -3, 1] \cdot [1, -2, 3]}{||[2, -3, 1]||} = \frac{11}{\sqrt{14}}.

请记住 comp_u v 是一个标量（实数）。现在需要第二个定义。

### 定义 1.7
设 u 和 v 为 R^n 中的两个向量。v 沿 u 的投影，记作 proj_u v，是一个长度为 |comp_u v| 且与 u 平行的向量。更准确地说，

proj_u v = (comp_u v) \frac{u}{|u|}.

投影如图 1.4 所示。

同样，我们将计算简化如下：

proj_u v = (comp_u v) \frac{u}{|u|} = \frac{u \cdot v}{|u| |u|} u = \frac{u \cdot v}{|u|^2} u = \frac{u \cdot v}{u \cdot u} u.

请记住 proj_u v 是 R^n 中的一个向量。

### 示例 1.6
在我们之前的示例中，

proj_u v = \frac{[2, -3, 1] \cdot [1, -2, 3]}{[2, -3, 1] \cdot [2, -3, 1]} [2, -3, 1] = \frac{11}{14} [2, -3, 1] = [11/7, -33/14, 1/14].

## 练习

- 1. 设 u = [1, -2] 且 v = [3, 2]，
  - a. 计算 |u|、u \cdot v、-(u \cdot v)u 和 |2u - v|。
  - b. 将 u 和 v 归一化为单位向量。
  - c. 求 u 和 v 之间的较小角。

- 2. 设 u = [2\sqrt{3}, 4, \sqrt{2}] 且 v = [1, 2, \sqrt{2}]。
  - a. 将 u 归一化为单位向量。
  - b. 求 u 和 v 之间的较小角。

- 3. 设 u = [\sqrt{3}, 1, 2] 且 v = [1, -1, 2]，
  - a. 计算 |u|、u \cdot v、2(v \cdot v)v 和 (u \cdot v)3u - 2v。
  - b. 将 u 和 v 归一化为单位向量。
  - c. 求 u 和 v 之间的较小角。

- 4. 对每组给定的向量计算 comp_u v 和 proj_u v。
  - a. u = [1, -2] 且 v = [2, 3]。
  - b. u = [1, 0, -2] 且 v = [1, 1, -1]。

- 5. 设 u = [-\sqrt{5}, 2, \sqrt{3}] 且 v = [0, 2, -\sqrt{3}]。
  - a. 求一个与 u 同方向的单位向量。
  - b. 求 u 和 v 之间的较小角。
  - c. 计算 comp_u v 和 proj_u v。
  - d. 计算 3(u \cdot v)u - |u|v 和 |3u - 4v|。

- 6. 证明以下几何事实：
  - a. 两个向量 u 和 v 垂直当且仅当 u \cdot v = 0。
  - b. 两个向量 u 和 v 平行当且仅当存在某个标量 a \in \mathbb{R} 使得 u = av 或 v = au。
  - c. 向量 -u 指向与 u 相反的方向。

- 7. 证明对于所有 a \in \mathbb{R}，|u + av| \ge |u| 当且仅当 u \cdot v = 0

- 8. 证明对于任何向量 v_1, v_2, \ldots, v_k \in \mathbb{R}^n，|v_1 + v_2 + \cdots + v_n| \le |v_1| + |v_2| + \cdots + |v_k|（提示：归纳法）

- 9. 证明对于任何 u, v \in \mathbb{R}^n，u \cdot v = \frac{1}{4}(|u+v|^2 - |u-v|^2)

- 10. 证明 |u+v| = |u| + |v| 当且仅当 u 和 v 同向（即存在 a > 0 使得 v = au）。

- 11. 证明 |u+v|^2 \le |u|^2 + |v|^2，当且仅当 u \cdot v = 0 时取等号。

- 12. 证明定理 1.2 的性质 i 和 iii。

- 13. 证明定理 1.3 的性质 i-iii。

## 1.3 应用：几何

如前所述，R^n 中的元组及其运算具有几何意义。本节致力于进一步探讨这一观察。简要回顾关于元组的以下几何事实：

- 1. 向量 u 可被物理地视为一个箭头。
- 2. 两个向量 u+v 和 u-v 的和与差构成一个平行四边形的对角线，该平行四边形的相邻边正是这两个向量。
- 3. 向量的模 |u| 对应于表示 u 的箭头的长度。
- 4. 对于向量 u 和 v，有等式 u \cdot v = |u||v| \cos \theta，其中 \theta 是 u 和 v 之间的较小角。
- 5. 两个向量 u 和 v 平行当且仅当存在某个实数 a 使得 u = av 或 v = au。
- 6. 两个向量 u 和 v 垂直当且仅当 u \cdot v = 0。
- 7. 向量 -u 指向与 u 相反的方向。

仅在本节中，我们才允许起点不在原点的向量，以便推导出一些优美的几何结果。在这种情况下，我们说两个向量相等，如果它们长度相同且指向相同方向。

例如，在图 1.5 中，我们描绘了一组彼此相等的向量。

我们需要引入一些记号。如果 A 和 B 是空间中的点，则 \overrightarrow{AB} 表示起点为 A、终点为 B 的向量，如图 1.6 所示。

根据前面关于平行四边形的讨论，很明显，如果 u = [a_1, a_2, ..., a_n] 是终点在 A 处的向量，v = [b_1, b_2, ..., b_n] 是终点在 B 处的向量，那么

\overrightarrow{AB} = v - u = [b_1 - a_1, b_2 - a_2, ..., b_n - a_n].

仅凭这些事实，我们就能证明许多标准的几何结果。

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_26_0.png)

图 1.5 一组相等的向量。

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_26_1.png)

图 1.6 起点为 A、终点为 B 的向量。

### 示例 1.7
我们证明任何四边形的所有边的中点构成一个平行四边形。

### 证明 1.4
考虑一个四边形，其顶点为 P、Q、R 和 S。设 T 为 \overline{PQ} 的中点，U 为 \overline{QR} 的中点，V 为 \overline{RS} 的中点，W 为 \overline{SP} 的中点（见图 1.7）。

![](img/a2c0581029ca0b06e1d5f4e4aaf588f1_27_0.png)

图 1.7 具有平行四边形 TUVW 的四边形 PQRS。

我们将以下事实留作练习：

\overrightarrow{PQ} + \overrightarrow{QR} + \overrightarrow{RS} + \overrightarrow{SP} = 0.

还要注意

\overrightarrow{TU} = \frac{1}{2}\overrightarrow{PQ} + \frac{1}{2}\overrightarrow{QR} \quad \text{and} \quad \overrightarrow{WV} = \frac{1}{2}\overrightarrow{RS} + \frac{1}{2}\overrightarrow{SP}.

但

\overrightarrow{TU} + \overrightarrow{WV} = \frac{1}{2}(\overrightarrow{PQ} + \overrightarrow{QR} + \overrightarrow{RS} + \overrightarrow{SP}) = \frac{1}{2}0 = 0,

这意味着 \overrightarrow{TU} = -\overrightarrow{WV}。最后这个等式证明了一半的结果，因为

- a. \overrightarrow{TU} 的长度 = |\overrightarrow{TU}| = |-\overrightarrow{WV}| = |\overrightarrow{WV}| = \overrightarrow{VW} 的长度，且
- b. \overrightarrow{WV} 是 \overrightarrow{TU} 的标量倍数，意味着 \overrightarrow{VW} 和 \overrightarrow{TU} 平行，因此 \overrightarrow{VW} 和 \overrightarrow{TU} 平行。

以类似的方式，可以推导出向量方程 \overrightarrow{UV} = -\overrightarrow{WT}，从而得到剩下的两组对边长度相等且平行。

## 练习

- 1. 证明如果 u = [a_1, a_2, \dots, a_n] 是终点在 A 处的向量，v = [b_1, b_2, \dots, b_n] 是终点在 B 处的向量，那么

