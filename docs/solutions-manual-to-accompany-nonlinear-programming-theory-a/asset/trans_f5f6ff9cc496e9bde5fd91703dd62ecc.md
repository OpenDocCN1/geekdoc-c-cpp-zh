


- b. 可微函数 \( f(\bar{x}) \) 在 \( \bar{x} \) 处的最陡上升方向可以通过以下问题的最优解 \( \bar{d} \) 得到：

Maximize \(\langle \nabla f(\bar{x})^T d : d^T d \le 1 \rangle,\)

这与第(a)部分考虑的问题（取 \( c = \nabla f(\bar{x}) \）相同。因此，若 \( \nabla f(\bar{x}) \neq 0 \)，则最陡上升方向由 \( \bar{d} = \nabla f(\bar{x}) / \|\nabla f(\bar{x})\| \) 给出。

## 4.10

- a. 为判断可行解 \( \bar{x} \) 是否为 KKT 点，需要检查以下方程组是否存在可行解：

\(\nabla f(\bar{x}) + \sum_{i \in I} \nabla g_i(\bar{x}) u_i = 0, u_i \ge 0 \text{ for } i \in I,\)

其中 \( I \) 是在 \( \bar{x} \) 处处于活跃状态的约束的索引集合。

令 \( c = -\nabla f(\bar{x}) \)，并令 \( A^t = [\nabla g_i(\bar{x}), i \in I] \)。则 KKT 方程组可改写如下：

\( A^t u = c, u \ge 0. \) (1)

因此，\( \bar{x} \) 是 KKT 点当且仅当方程组 (1) 有解。注意，方程组 (1) 是线性的，它有解当且仅当以下问题的最优目标值为零：

Minimize \( c^T y \)
subject to \( A^t u \pm y = c \)
\( u \ge 0, y \ge 0,\)

其中 \( c \) 是全1列向量，\( y \) 是人工变量向量，且 \( \pm y \) 表示 \( y \) 的分量与 \( c \) 的对应分量具有相同的符号。该问题是寻找 \( A^t u = c \) 非负解的第 I 阶段线性规划。

- b. 在存在等式约束 \( h_i(\bar{x}) = 0, i = 1, ..., \ell \) 的情况下，KKT 方程组由以下给出：

\(\nabla f(\bar{x}) + \sum_{i \in I} \nabla g_i(\bar{x}) u_i + \sum_{i=1}^\ell \nabla h_i(\bar{x}) v_i = 0, u_i \ge 0 \text{ for } i \in I,\)

其中 \( I \) 是在 \( \bar{x} \) 处处于活跃状态的不等式约束的索引集合。令 \( A' \) 如第(a)部分所定义，并令 \( B' = [\nabla h_i(\bar{x}), i=1,\dots,\ell] \) 为等式约束在 \( \bar{x} \) 处的 \( n \times \ell \) 雅可比矩阵。则相应的第 I 阶段问题如下：

```
Minimize \( c'y \)
subject to \( A'u + B'v \pm y = c \)
\( u \ge 0, y \ge 0 \)。
```

- c. 在本例中，有 \( \bar{x} = (1, 2, 5)' \)，\( c = -\nabla f(\bar{x}) = -(8, 3, 23)' \)。此外，\( I = \{1, 3\} \)，因此，

\( A' = [\nabla g_1(\bar{x}) \nabla g_3(\bar{x})] = \begin{bmatrix} 2 & -1 \\ 4 & -1 \\ -1 & 0 \end{bmatrix} \)。因此，\( \bar{x} = (1, 2, 5)' \) 是 KKT 点当且仅当以下问题的最优目标值为零：

```
Minimize \( y_1 + y_2 + y_3 \)
subject to \( -2u_1 + u_3 + y_1 = 8 \)
\( -4u_1 + u_3 + y_2 = 3 \)
\( u_1 + y_3 = 23 \)
\( u_1 \ge 0, u_3 \ge 0, y_i \ge 0 \) for \( i=1, 2, 3 \)。
```

然而，该问题的最优解为 \( \bar{u}_1 = 2.5 \)，\( \bar{u}_3 = 13 \)，\( \bar{y}_1 = \bar{y}_2 = 0 \)，\( \bar{y}_3 = 20.5 \)，且最优目标值为正（20.5），因此我们得出结论：\( \bar{x} = (1, 2, 5)' \) 不是 KKT 点。

## 4.12

令 \( y_j = \frac{a_j}{b} x_j \) 且 \( d_j = \frac{c_j a_j}{b} \)，\( j = 1, \dots, n \)。则给定的优化问题等价于以下以更方便形式重写的问题：

```
Minimize \( \sum_{j=1}^n \left| \frac{d_j}{y_j} \right| \)
```

subject to \(\sum_{j=1}^n y_j = 1\)
\(y_j \ge 0 \text{ for } j=1, ..., n.\)

以上问题的 KKT 方程组如下：

\(\frac{-d_j}{y_j^2} + v - u_j = 0 \text{ for } j=1, ..., n\)
\(u_j y_j = 0, u_j \ge 0, \text{ and } y_j \ge 0 \text{ for } j=1, ..., n.\)

显然，对于每个 \(j=1, ..., n\)，\(y_j\) 必须取正值，因此 \(u_j = 0\)，\(\forall j=1, ..., n\)。KKT 方程组由此得出 \(y_j = \frac{\sqrt{d_j}}{\sqrt{v}}\)，\(\forall j\)，

求和并利用 \(\sum_{j=1}^n y_j = 1\) 得到 \(v = \left[ \sum_{j=1}^n \sqrt{d_j} \right]^2\)。因此，\((\overline{y}, \overline{v}, \overline{u})\) 由 \(\overline{y}_j = \frac{\sqrt{d_j}}{\sum_{j=1}^n \sqrt{d_j}}\)，\(\forall j=1, ..., n\)，\(\overline{v} = \left[ \sum_{j=1}^n \sqrt{d_j} \right]^2\)，以及 \(\overline{u}_j = 0\)，\(\forall j=1, ..., n\) 给出，是上述 KKT 方程组的（唯一）解。

因此，原问题的唯一 KKT 点由以下给出：
\(\overline{x}_j = \frac{b \sqrt{a_j c_j}}{a_j \sum_{j=1}^n \sqrt{a_j c_j}}\)，\(\forall j=1, ..., n.\)

## 4.15

考虑问题

最小化 \(\sum_{j=1}^n x_j\)
受约束于 \(\prod_{j=1}^n x_j = b,\)
\(x_j \ge 0\)，\(\forall j=1, ..., n,\)

其中 \( b \) 为正常数。由于可行性要求 \( x_j > 0 \)，\(\forall j = 1, ..., n\)，唯一的活跃约束是等式限制，并且由于线性无关约束资格，KKT 条件是最优性的必要条件。因此，该问题的 KKT 方程组如下：

```
1 + v \prod_{i \neq j}^n x_i = 0 \text{ for } j = 1, ..., n
\prod_{j=1}^n x_j = b.
```

将第 \( j \) 个方程两边乘以 \( x_j \)（\( j = 1, ..., n \)），并注意到 \(\prod_{j=1}^n x_j = b\)，我们得到

```
x_j + vb = 0 \text{ for } j = 1, ..., n.
```

因此，\(\sum_{j=1}^n x_j + nvb = 0\)，这给出了拉格朗日乘数 \( v \) 的唯一值 \( v = - \sum_{j=1}^n x_j / nb \)。将 \( v \) 的此表达式代入每个方程 \( x_j + vb = 0 \)（\( j = 1, ..., n \)）中，我们得到 \( x_j - \frac{1}{n} \sum_{k=1}^n x_k \)（\( j = 1, ..., n \)）。这必然意味着 \( x_j \) 的值全部相同，并且由于 \(\prod_{j=1}^n x_j = b\)，我们有 \(\bar{x}_j = b^{1/n}\)，\(\forall j = 1, ..., n\) 给出唯一的 KKT 解，并且由于 KKT 条件是最优性的必要条件，这给出了上述问题的唯一最优解。因此，\(\frac{1}{n} \sum_{j=1}^n \bar{x}_j = b^{1/n}\) 是最优目标函数值。我们已经证明，对于任何正向量 \( x \) 使得 \(\prod_{j=1}^n x_j = b\)，都有

```
\frac{1}{n} \sum_{j=1}^n x_j \ge \text{minimum} \left\{ \frac{1}{n} \sum_{j=1}^n x_j : \prod_{j=1}^n x_j = b \right\} = b^{1/n} = \left( \prod_{j=1}^n x_j \right)^{1/n}.
```

但是，对于任何给定的正向量 \( x \)，其分量的乘积是一个常数，因此上述不等式意味着 \(\frac{1}{n} \sum_{j=1}^n x_j \ge \left( \prod_{j=1}^n x_j \right)^{1/n}\)。此外，如果任何分量为零，则后一不等式平凡成立。

## 4.27

- a. \( d = 0 \) 是一个可行解，它使目标函数值等于 0。因此，\( z \le 0 \)。

- b. 若 \( \bar{z} < 0 \)，则 \( \nabla f(\bar{x})^T \bar{d} < 0 \)。根据定理 4.1.2，\( \bar{d} \) 是下降方向。此外，由于 \( g_i(x) \) 在 \( \bar{x} \) 处凹性，\( i \in I \)，且 \( g_i(\bar{x}) = 0 \)，存在 \( \delta > 0 \) 使得当 \( \lambda \in (0, \delta) \) 时有 \( g_i(\bar{x} + \lambda \bar{d}) \le \lambda \nabla g_i(\bar{x})^T \bar{d} \)。由于向量 \( \bar{d} \) 是给定问题的可行解，我们必然有 \( \nabla g_i(\bar{x})^T \bar{d} \le 0 \)（\( i \in I \)），因此当 \( \lambda \in (0, \delta) \) 时有 \( g_i(\bar{x} + \lambda \bar{d}) \le 0 \)。其余所有约束函数在 \( \bar{x} \) 处连续，因此再次存在 \( \delta_1 > 0 \) 使得当 \( \lambda \in (0, \delta_{\text{hat}}) \) 时有 \( g_i(\bar{x} + \lambda \bar{d}) \le 0 \)，\(\forall i = 1, ..., m\)。这表明 \( \bar{d} \) 是 \( \bar{x} \) 处的可行下降方向。

- c. 若 \( \bar{z} = 0 \)，则给定线性规划的对偶问题存在目标函数值为零的最优解。该对偶问题可表述为：

```
Maximize
-v1'e - v2'e
subject to
- \sum_{i \in I} \nabla g_i(\bar{x}) u_i - v1 + v2 = \nabla f(\bar{x})
u_i \ge 0 for i \in I, v1 \ge 0, v2 \ge 0,
```

其中 \( e \in \mathbb{R}^n \) 是全1向量。因此，若 \( \bar{z} = 0 \)，则在最优对偶解中 \( v1 \) 和 \( v2 \) 必然等于 0，于是存在非负数 \( u_i \)（\( i \in I \)）使得 \( \nabla f(\bar{x}) + \sum_{i \in I} \nabla g_i(\bar{x}) u_i = 0 \)。因此，\( \bar{x} \) 满足 KKT 条件。

## 4.28

考虑单纯形 \( S = \{y : e'y = 1, y \ge 0\} \)，它本质上是一个 \( (n-1) \) 维体。其中心由 \( y_0 = (1/n, ..., 1/n)' \) 给出。

