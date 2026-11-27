

然而，由于函数 \( f_2(x) \) 和 \( f_3(x) \) 取正值，且目标函数需最小化，我们可以将等式约束替换为不等式 \( x_0 \ge f_3(x) \)，因为该约束在最优时会自动以等式形式满足。此外，由于 \( f_2(x) \) 对任何正 \( x \) 均为正，\( x_0 \) 亦然。这使我们可以将问题改写如下：

Minimize \(\{f_1(x) + x_0^a f_2(x) : x_0^{-1} f_2(x) \le 1, x > 0\}.\) (1)

最后，请注意，若函数 \( h(x) \) 是 \( x_1, ..., x_n \) 的 posynomial，且 \( x_0 > 0 \)，则对任何实数 \( a \)，\( x_0^a h(x) \) 是 \( x_0, x_1, ..., x_n \) 的 posynomial。另外，posynomial 函数的和也是 posynomial。因此，由 (1) 给出的问题属于标准 posynomial 几何规划形式。

数值示例可重述如下：

Minimize \( 2x_1^{-1/3} x_2^{1/6} + x_0^{1/4} x_1^{-4/3} x_2^{-1/3} \) subject to \( \frac{3}{5} x_0^{-1} x_1^{1/2} x_2^{3/4} + \frac{2}{5} x_0^{-1} x_2^{-1/2} x_1^{-2} \le 1 \) \( x > 0 \).

因此，我们有：

\( M = 4, J_0 = \{1, 2\}, J_1 = \{3, 4\}, n = 3 \)（即 \( DD = 0 \)），\( \alpha_1 = 2, \alpha_2 = 1, \alpha_3 = 3/5, \alpha_4 = 2/5 \)，\( a_1^t = [0 -1/3 1/6], a_2^t = [1/2 3/4 -1/3], a_3^t = [-1 1/2 3/4] \)，以及 \( a_4^t = [-1 2/3 1] \).

## 步骤 1. 求解对偶问题：

由于 DD = 0，对偶问题具有唯一可行解，由问题 DGP 的以下约束给出，用 \( \delta_i, i = 1, ..., 4 \) 和 \( u_1 \) 表示：

\( \frac{1}{2} \delta_2 - \delta_3 - \delta_4 = 0 \) \( -\frac{1}{3} \delta_1 + \frac{3}{4} \delta_2 + \frac{1}{2} \delta_3 + \frac{2}{3} \delta_4 = 0 \)

\frac{1}{6}\delta_1 - \frac{1}{3}\delta_2 + \frac{3}{4}\delta_3 + \delta_4 = 0
\delta_1 + \delta_2 = 1
\delta_3 + \delta_4 - u_1 = 0

该系统的唯一解，因此也是对偶问题的唯一最优解，由以下给出：

\delta_1 = \frac{35}{51}, \delta_2 = \frac{16}{51}, \delta_3 = \frac{34}{51}, \delta_4 = \frac{-26}{51}, \text{and } u_1 = \frac{8}{51}. (2)

请注意，\( \delta_4 < 0 \)，因此对偶问题不可行。事实上，(11.53) 不存在 KKT 解。要了解这一点，请注意 (11.53) 由以下给出：

Minimize \ln[r_1 + r_2]
subject to \ln[r_3 + r_4] \le 0.

将 \( u_1 \) 表示为拉格朗日乘数，KKT 系统由以下给出：

\frac{r_1 a_1 + r_2 a_2}{(r_1 + r_2)} + \frac{u_1 [r_3 a_3 + r_4 a_4]}{(r_3 + r_4)} = 0 (3)

u_1 \ge 0, (r_3 + r_4) \le 1, u_1 [r_3 + r_4 - 1] = 0. (4)

将 \( \delta_1 = \frac{r_1}{r_1 + r_2}, \delta_2 = \frac{r_2}{r_1 + r_2}, \delta_3 = \frac{u_1 r_3}{r_3 + r_4} \) 和 \( \delta_4 = \frac{u_1 r_4}{r_3 + r_4} \) 表示如 (11.57) 所示，由 (3) 可得 \( \sum_{k=1}^4 \delta_k a_k = 0 \)，其中 \( \delta_1 + \delta_2 = 1 \)，且 \( u_1 = \delta_3 + \delta_4 \)。但这导致了唯一解 (2)，其中 \( \delta_4 < 0 \)，产生矛盾。（请注意，当 \( u_1 = 0 \) 时，(3) 得出 \( a_1 \delta_1 + a_2 \delta_2 = 0 \)，进而得出 \( \delta_1 = \delta_2 = 0 \)，这与 \( \delta_1 + \delta_2 = 1 \) 矛盾。）因此，不存在 KKT 解。

为了提供更多洞察，请注意，若考虑解 \( x_1 = 1/\lambda^{2/5} \) 和 \( x_2 = \lambda \)（其中 \( \lambda > 0 \)），并取 \( x_0 = \frac{3}{5} x_1^{1/2} x_2^{3/4} + \frac{2}{5} x_1^{2/3} x_2 = \frac{3}{5} \lambda^{73/100} + \frac{2}{5} \lambda^{73/75} \)，则这定义了一条可行轨迹，其目标值为

value \( 2\lambda^{27/150} \left[ \frac{3}{5} \lambda^{1/300} + \frac{2}{5} \lambda^{37/150} \right]^{1/2} \)。因此，当 \( \lambda \to 0^+ \) 时，目标值趋近于零，这是 posynomial 的下界，且 \( x_1 \to \infty \) 且 \( x_2 \to 0^+ \)。因此，不存在最优解，尽管 \( x_0 \) 是下确界值。

## 11.48 对于给定问题，我们有 \( M = 5 \) 项和 \( n = 3 \) 变量。因此，难度 DD = 1。要制定对偶规划 DGP，请注意：

\( J_0 = \{1, 2, 3\} \) 和 \( J_1 = \{4, 5\} \)，其中 \( m = 1 \)；\( \alpha_1 = 25, \alpha_2 = 20, \alpha_3 = 30, \alpha_4 = \frac{5}{3} \)，以及 \( \alpha_5 = \frac{4}{3} \)；

\( a_1 = \begin{bmatrix} -2 \\ -1/2 \\ -1 \end{bmatrix}, a_2 = \begin{bmatrix} 2 \\ 0 \\ 1 \end{bmatrix}, a_3 = \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix}, a_4 = \begin{bmatrix} -1 \\ -2 \\ 0 \end{bmatrix}, \text{and } a_5 = \begin{bmatrix} 0 \\ 1/2 \\ -1/2 \end{bmatrix} \).

这得出以下对偶规划：

```
DGP: Maximize \(\sum_{k=1}^5 \delta_k \ln(\alpha_k / \delta_k) + u_1 \ln(u_1)\) (1)
subject to
\(-2\delta_1 + 2\delta_2 + \delta_3 - \delta_4 = 0\) (2)
\(-\frac{1}{2}\delta_1 + 2\delta_3 - 2\delta_4 + \frac{1}{2}\delta_5 = 0\) (3)
\(-\delta_1 + \delta_2 + \delta_3 - 2\delta_5 = 0\) (4)
\(\delta_1 + \delta_2 + \delta_3 = 1\) (5)
\(\delta_4 + \delta_5^2 = u_1\) (6)
\((\delta, u_1) \ge 0.\) (7)
```

由方程 (2) - (6) 可得：

\(\delta_2 = \frac{3}{4}\delta_1 + \frac{1}{16}\delta_3, \delta_3 = \frac{15}{16} - \frac{7}{4}\delta_1, \delta_4 = \frac{17}{16} - \frac{9}{4}\delta_1, \delta_5 = \frac{1}{2} - \delta_1, \text{and } u_1 = \frac{25}{16} - \frac{13}{14}\delta_1.\) (8)

限制条件 \((\delta, u_1) \ge 0\) 结合 (8) 得出：

\(0 \le \delta_1 \le \frac{17}{36}.\) (9)

利用 (8) 和 (9) 将问题 DGP 投影到 \( \delta_1 \) 空间并求解由此产生的问题，可得以下解 \( (\delta^*, u_1^*) \)（使用 (8) 和 (9)）：

$\delta_1^* = 0.06967, \delta_2^* = 0.11475, \delta_3^* = 0.81558, \delta_4^* = 0.90575, \delta_5^* = 0.43033, \text{and } u_1^* = 1.33608,$

目标值为

$v^* = 5.36836.$

利用方程 (11.71a, b)，我们因此得到

-2y_1 - 0.5y_2 - y_3 = -0.5145
2y_1 + y_3 = 0.20763
y_1 + 2y_2 + y_3 = 1.76331
-y_1 - 2y_2 = -0.89956
0.5y_2 - 2y_3 = -1.42062.

上述（一致）系统的解由以下给出

$y_1^* = -0.32792, y_2^* = 0.61374, \text{and } y_3^* = 0.86347.$

利用 \( x_j = e^{y_j} \) 这一事实，我们得到原问题的以下最优解：

$x_1^* = 0.72042, x_2^* = 1.84733, \text{and } x_3^* = 2.37138, \text{with optimal objective value } e^{v^*} = 214.51078 \text{ as given via (10b) (since } v^* = \ln[F(y^*)]).$

## 11.50 给定问题可表述如下：

最小化 \( 2\sqrt{x_1^2 + x_2^2} + 6x_1 + 6x_2 + 4x_3 \)，约束条件为

$x_1 x_2 x_3 \ge 15$ 
$(x_1, x_2, x_3) > 0$.

令 \( x_0 \equiv x_1^2 + x_2^2 + x_3^2 \)，该问题可等价地表述为（参见练习 11.47）以下正多项式几何规划（GP）：

**GP：** 最小化 \( 2x_0^{1/2} + 6x_1 + 6x_2 + 4x_3 \) 
约束条件为 
$15x_1^{-1}x_2^{-1}x_3^{-1} \le 1$ 
$x_0^{-1}x_1^2 + x_0^{-1}x_2^2 \le 1$ 
$(x_0, x_1, x_2, x_3) > 0$.

对于问题 GP，我们有 \( M = 7, n = 4, DD = M - n - 1 = 2, m = 2, J_0 = \{1, 2, 3, 4\}, J_1 = \{5\}, J_2 = \{6, 7\} \)，其中 \( \alpha_1 = 2, \alpha_2 = 6, \alpha_3 = 6, \alpha_4 = 4, \alpha_5 = 15, \alpha_6 = 1, \alpha_7 = 1 \)，以及

\(a_1 = \begin{bmatrix} 1/2 \\ 0 \\ 0 \\ 0 \end{bmatrix}, a_2 = \begin{bmatrix} 0 \\ 1 \\ 0 \\ 0 \end{bmatrix}, a_3 = \begin{bmatrix} 0 \\ 0 \\ 1 \\ 0 \end{bmatrix}, a_4 = \begin{bmatrix} 0 \\ 0 \\ 0 \\ 1 \end{bmatrix}, a_5 = \begin{bmatrix} 0 \\ 0 \\ -1 \\ -1 \end{bmatrix},\) 
\(a_6 = \begin{bmatrix} -1 \\ 2 \\ 0 \\ 0 \end{bmatrix}, \text{ and } a_7 = \begin{bmatrix} -1 \\ 0 \\ 2 \\ 0 \end{bmatrix}.\)

因此，对偶几何规划如下所示：

**DGP：** 最大化 \( \sum_{k=1}^7 \delta_k \ln(\frac{\alpha_k}{\delta_k}) + u_1 \ln(u_1) + u_2 \ln(u_2) \) 
约束条件为 
\(\frac{1}{2}\delta_1 - \delta_6 - \delta_7 = 0\) 
\(\delta_2 - \delta_6 + 2\delta_6 = 0\) 
\(\delta_3 - \delta_5 + 2\delta_7 = 0\) 
\(\delta_4 - \delta_2 = 0\) 
\(\delta_1 + \delta_2 + \delta_3 + \delta_4 = 1\) 
\(u_1 = \delta_5\)

$u_2 = \delta_6 + \delta_7$ 
\((\delta, u) \ge 0.\)

将问题 DGP 投影到 \( (\delta'_1, \delta'_2) \) 空间，可得

\(\delta'_3 = \frac{2}{3} - \delta'_1 - \delta'_2, \delta'_4 = \frac{1}{3} - \delta'_5 = \frac{1}{3}, \delta'_6 = \frac{1}{6} - \frac{1}{2}\delta'_2,\) 
\(\delta'_7 = -\frac{1}{6} + \frac{1}{2}\delta'_1 + \frac{1}{2}\delta'_2, u_1 = \frac{1}{3}, \text{and } u_2 = \frac{1}{2}\delta'_1.\) (1)

求解此投影问题并使用 (1) 可得以下解 \( (\delta^*, u^*) \)：

\(\delta_1^* = 0.12716, \delta_2^* = 0.26975, \delta_3^* = 0.26975, \delta_4^* = 0.33333, \delta_5^* = 0.33333, \delta_6^* = 0.03179, \delta_7^* = 0.03179, u_1^* = 0.33333, \text{and } u_2^* = 0.06358,\) 
目标值为 \( v^* = 3.798999 \)。用于恢复 y 变量的系统 (11.71) 如下所示：

- \frac{1}{2}y_0 = 1.04353
- y_1 = 0.69697
- y_2 = 0.69697
- y_3 = 1.31407
- -y_1 - y_2 - y_3 = -2.70805
- -y_0 + 2y_1 = -0.69315
- -y_0 + 2y_2 = -0.69315.

该系统得出（保留四位小数的一致结果）

\(y_0^* = 2.08706, y_1^* = 0.69697, y_2^* = 0.69697, \text{and } y_3^* = 1.31407.\)

因此，使用 \( x_j = e^{y_j}, \forall j = 0, 1, 2, 3 \)，我们得到

\(x_0^* = 8.06118, x_1^* = 2.00766, x_2^* = 2.00766, \text{and } x_3^* = 3.72129, \text{with objective value } e^{v^*} = 44.65606 (\text{since } v^* = \ln[F(y^*)]).\)

