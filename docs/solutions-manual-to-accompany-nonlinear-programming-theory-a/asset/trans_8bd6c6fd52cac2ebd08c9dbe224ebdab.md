

$\le min\{c'x : x \in S_1, y \in S_2, x=y\} = v_1$，其中不等式成立是因为 $S_2 \subseteq \{y : Ay = b\}$。这证明了所述结果，其中 (1) 和 (2) 提供了所需的部分凸壳关系。

## 6.9

首先，我们证明如果 $(d'_u, d'_v) = (0,0)$，则 $(\bar{u}, \bar{v})$ 求解问题 (D)。

问题 (D) 在 $\{(u,v) : u \ge 0\}$ 上寻求凹函数 $\theta(u,v)$ 的最大值，因此 KKT 条件对最优性是充分的。

为了证明 $(\bar{u}, \bar{v})$ 是 (D) 的 KKT 点，我们需要证明存在向量 $z_1$ 使得

```
-\nabla_u \theta(\bar{u}, \bar{v}) - z_1 = 0
-\nabla_v \theta(\bar{u}, \bar{v}) = 0
z_1^T \bar{u} = 0, z_1 \ge 0.
```

根据假设，我们有 $\nabla_v \theta(\bar{u}, \bar{v}) = h(\bar{x}) = 0$，且 $\nabla_u \theta(\bar{u}, \bar{v}) = g(\bar{x})$。

此外，由于 $d_u = 0$，我们必然有 $g(\bar{x}) \le 0$ 且 $g(\bar{x})^T \bar{u} = 0$。

因此，$z_1 = -g(\bar{x})$ 求解了 KKT 系统，这意味着 $(\bar{u}, \bar{v})$ 求解 (D)。(或者，从上面可以注意到，如果 $\bar{x}$ 计算 $\theta(\bar{u}, \bar{v})$，则给定条件意味着 $\bar{x}$ 对 P 可行且 $\bar{u}^T g(\bar{x}) = 0$，因此 $(\bar{x}, \bar{u}, \bar{v})$ 是鞍点，于是根据定理 6.2.5，$\bar{x}$ 和 $(\bar{u}, \bar{v})$ 分别求解 P 和 D，且无对偶间隙。)

接下来，我们需要证明如果 $(d'_u, d'_v) \neq (0,0)$，则 $(d'_u, d'_v)$ 是 $\theta(u,v)$ 在 $(\bar{u}, \bar{v})$ 处的可行上升方向。注意，$v$ 是无约束变量向量，且根据构造，当 $\bar{v}_i = 0$ 时有 $d'_v \ge 0$。因此，$(d'_u, d'_v)$ 是 $(\bar{u}, \bar{v})$ 处的可行方向。为了证明它也是上升方向，让我们考虑 $\nabla \theta(\bar{u}, \bar{v})'d$：

```
\nabla \theta(\bar{u}, \bar{v})'d = \nabla_u \theta(\bar{u}, \bar{v})'d_u + \nabla_v \theta(\bar{u}, \bar{v})'d_v = g(\bar{x})' \tilde{g}(\bar{x}) + h(\bar{x})' h(\bar{x})
= h(\bar{x})' h(\bar{x}) + \sum_{i: \tilde{g}_i > 0} g_i^2(\bar{x}) + \sum_{i: \tilde{g}_i = 0} g_i(\bar{x}) \max\{0, g_i(\bar{x})\}.
```

上述所有项均为非负，且至少有一项为正，否则我们将有 $(d'_u, d'_v) = (0,0)$。因此，\(\nabla \theta(\bar{u}, \bar{v})' d > 0$。这表明 $(d'_u, d'_v)$ 是 $\theta(u, v)$ 在 $(\bar{u}, \bar{v})$ 处的上升方向。

在给定的数值示例中，

\(\theta(u_1, u_2) = \min \{ x_1^2 + x_2^2 + u_1(-x_1 - x_2 + 4) + u_2(x_1 + 2x_2 - 8) : (x_1, x_2) \in R^2 \}.\)

### **第 1 次迭代:** \((u_1, u_2) = (0, 0)\).

在 $(u_1, u_2) = (0, 0)$ 处，我们有 $\theta(0, 0) = 0$，其中 $\bar{x}_1 = \bar{x}_2 = 0$。因此，$d'_1 = \max \{0, 4\} = 4$，且 $d'_2 = \max \{0, -8\} = 0$。因此，我们需要沿着方向 $(4, 0)$ 从 $(0, 0)$ 最大化函数 $\theta(u_1, u_2)$。注意，

\(\theta[(0, 0) + \lambda(4, 0)] = \theta(4\lambda, 0) = \min \{ x_1^2 + x_2^2 + 4\lambda(-x_1 - x_2 + 4) : (x_1, x_2) \in R^2 \} = \min \{ x_1^2 - 4\lambda x_1 : x_1 \in R \} + \min \{ x_2^2 - 4\lambda x_2 : x_2 \in R \} + 16\lambda = -8\lambda^2 + 16\lambda,\)

且 \(\max \{ \theta(4\lambda, 0) : \lambda \ge 0 \}\) 在 \(\lambda^* = 1\) 处取得。因此，新的迭代点是 \((4, 0)\)。

### **第 2 次迭代:** \((u_1, u_2) = (4, 0)\).

在 $(u_1, u_2) = (4, 0)$ 处，我们很容易得到

\(\theta(4, 0) = \min \{ x_1^2 + x_2^2 + 4(-x_1 - x_2 + 4) : (x_1, x_2) \in R^2 \} = 8,\)

其中 $\bar{x}_1 = \bar{x}_2 = 2$。因此，$d'_1 = g'_1(2, 2) = 0$，且 $d'_2 = \max \{0, -2\} = 0$。基于对偶问题的性质，我们得出在 $(u_1, u_2) = (4, 0)$ 处拉格朗日对偶函数 $\theta(u_1, u_2)$ 达到其最大值。因此 $(\bar{u}_1, \bar{u}_2) = (4, 0)$ 是问题 D 的最优解。

## 6.14

令 $\theta_1(v_0, v)$ 为转换问题的拉格朗日对偶函数。

即，$\theta_1(v_0, v) = \inf\{f(x) + v_0^T(g(x) + s) + v^T h(x) : (x, s) \in X'\}$。

上述公式在变量 $x$ 和 $s$ 上是可分的，从而得到 $\theta_1(v_0, v) = \inf\{f(x) + v_0^T g(x) + v^T h(x) : x \in X\} + \inf\{v_0^T s : s \ge 0\}$。

注意，如果 $v_0 \ge 0$，则 $\inf\{v_0^T s : s \ge 0\} = 0$，否则我们得到 $\inf\{v_0^T s : s \ge 0\} = -\infty$。因此，对偶问题寻求 $\theta_1(v_0, v)$ 的无约束最大值，其中

\(\theta_1(v_0, v) = \begin{cases} \inf\{f(x) + v_0^T g(x) + v^T h(x) : x \in X\} & \text{如果 } v_0 \ge 0 \\ -\infty & \text{否则.} \end{cases}\)

$\theta_1(v_0, v)$ 的这种表示表明两个对偶问题是等价的（其中 $v_0 = u$）。

## 6.15

为简化起见，我们转而最小化 $f(x) = -3x_1 - 2x_2 - x_3$。

- a. $\theta(u) = -4u_1 - 3u_2 + \min\{(-3 + u_1)x_1 + (-2 + 2u_1)x_2 + (-1 + u_2)x_3 : x \in X\}$。(1)

集合 $X$ 有三个极点 $x_1 = (0, 0, 0)$、$x_2 = (1, 0, 0)$ 和 $x_3 = (0, 2, 0)$，以及三个极方向 $d_1 = (0, 0, 1)$、$d_2 = (0, \frac{1}{2}, -\frac{1}{2})$ 和 $d_3 = (\frac{1}{3}, 0, \frac{2}{3})$。因此，对于 $\theta(u) > -\infty$，我们必须有（检查极方向）

\(u \in U \equiv \{(u_1, u_2) : u_2 \ge 1, 2u_1 + u_2 \ge 3, u_1 + 2u_2 \ge 5\}.\) (2)

因此，任何满足 $u \ge 0$ 且 $u \in U$ 的 $u$ 都将在极点处达到 (1) 中的最小值，即，

\(\theta(u) = \min\{-4u_1 - 3u_2, -3u_1 - 3u_2 - 3, -3u_2 - 4\}.\) (3)

将 (2) 和 (3) 结合并简化条件，我们得到

\(\theta(u) = \begin{cases} -4u_1 - 3u_2 & \text{如果 } u_1 \ge 3 \text{ 且 } u_2 \ge 1 \\ -3u_1 - 3u_2 - 3 & \text{如果 } \frac{1}{3} \le u_1 \le 3, u_2 \ge 1, 2u_1 + u_2 \ge 3, \text{ 且 } u_1 + 2u_2 \ge 5 \\ -3u_2 - 4 & \text{如果 } u_1 \le \frac{1}{3} \text{ 且 } 2u_1 + u_2 \ge 3 \\ -\infty & \text{否则.} \end{cases}\)

- b. 在这种情况下，我们得到

\(\theta(u) = -2u_1 - 3u_2 + \min_{x \in X} \{ (-3 + 2u_1)x_1 + (-2 + u_1)x_2 + (-1 - u_1 + u_2)x_3 \}\)

即，

\(\theta(u) = -2u_1 - 3u_2 + \min \{ (-3 + 2u_1)x_1 + (-2 + u_1)x_2 : x_1 + 2x_2 \le 4, (x_1, x_2) \ge 0 \} + \min \{ (-1 - u_1 + u_2)x_3, x_3 \ge 0 \}.\)

注意，第一个最小化问题在 $(x_1, x_2)$ 中的多面体极点为 $(0, 0)$、$(4, 0)$ 和 $(0, 2)$，且第二个最小化问题若 $-u_1 + u_2 \ge 1$ 则给出最优目标函数值为零，否则趋于 $-\infty$，我们得到

\(\theta(u) = -2u_1 - 3u_2 + \min \{ 0, -12 + 8u_1, -4 + 2u_1 \} \text{ 如果 } -u_1 + u_2 \ge 1,\)

否则为 $-\infty$。因此，

\(\theta(u) = \begin{cases} -2u_1 - 3u_2 & \text{如果 } u_1 \ge 2 \text{ 且 } -u_1 + u_2 \ge 1 \\ -12 + 6u_1 - 3u_2 & \text{如果 } u_1 \le 4/3 \text{ 且 } -u_1 + u_2 \ge 1 \\ -4 - 3u_2 & \text{如果 } 4/3 \le u_1 \le 2 \text{ 且 } -u_1 + u_2 \ge 1 \\ -\infty & \text{否则.} \end{cases}\)

- c. 我们可以选择那些定义 $X$ 的约束，使得在此集合上的最小化相对容易，例如，当最小化问题分解为有限个更简单、低维、独立的问题时。

## 6.21

令 $\gamma = \inf\{f(x) : g(x) \le 0, h(x) = 0, x \in X\}$。显然，$\gamma$ 是一个有限数，因为 $\overline{x}$ 求解问题 P：最小化 $f(x)$，约束为 $g(x) \le 0, h(x) = 0, x \in X$。此外，系统

\(f(x) - \gamma < 0, g(x) \le 0, h(x) = 0, x \in X\)

无解。根据引理 6.2.3，由此可知存在非零向量 $(\overline{u}_0, \overline{u}, \overline{v})$，使得 $(\overline{u}_0, \overline{u}) \ge 0$，且

\(\overline{u}_0(f(x) - \gamma) + \overline{u}^T g(x) + \overline{v}^T h(x) \ge 0 \text{ 对所有 } x \in X.\) (1)

即，对所有 $x \in X$ 均有 $\phi(\overline{u}_0, \overline{u}, \overline{v}, x) \ge \overline{u}_0 \gamma$。但是，由于 $\overline{x}$ 求解问题 P，我们有 $\gamma = f(\overline{x})$。此外，$h(\overline{x}) = 0$ 且 $g(\overline{x}) \le 0$，因此 $\overline{v}^T h(\overline{x}) = 0$ 且 $\overline{u}^T g(\overline{x}) \le 0$。因此，对于 $X$ 中的任何 $x$

\(\phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x}) \ge \overline{u}_0 f(\overline{x}) + \overline{u}^T g(\overline{x}) + \overline{v}^T h(\overline{x}) = \phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x}).\)

这确立了第二个不等式。为了证明第一个不等式，注意对于任何 $u \ge 0$，我们有

\(\phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x}) - \phi(\overline{u}_0, u, v, \overline{x}) = (\overline{u} - u)^T g(\overline{x}) +\)
\((\overline{v} - v)^T h(\overline{x}) = (\overline{u} - u)^T g(\overline{x}) \ge \overline{u}^T g(\overline{x}).\) (2)

现在，从 (1) 对 $x = \overline{x}$，由于 $f(\overline{x}) = \gamma$，我们得到 $\overline{u}^T g(\overline{x}) + \overline{v}^T h(\overline{x}) \ge 0$，即 $\overline{u}^T g(\overline{x}) \ge 0$。但是由于 $\overline{x}$ 是可行解，$g(\overline{x}) \le 0$，且 $\overline{u} \ge 0$，这必然意味着 $\overline{u}^T g(\overline{x}) = 0$。因此，(2) 意味着对于任何 $u \ge 0$ 和 $v \in R^l$，我们有 $\phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x}) - \phi(\overline{u}_0, u, v, \overline{x}) \ge 0$。\(\square\)

## 6.23

a. $\theta(u) = \min\{-2x_1 + 2x_2 + x_3 - 3x_4 + u_1(x_1 + x_2 + x_3 + x_4 - 8) +$
$u_2(x_1 - 2x_3 + 4x_4 - 2) : x \in X\}$
$= \min\{(-2 + u_1 + u_2)x_1 + (2 + u_1)x_2 :$
$x_1 + x_2 \le 8, x_1 \ge 0, x_2 \ge 0\}$
$+ \min\{(1 + u_1 - 2u_2)x_3 + (-3 + u_1 + 4u_2)x_4 :$
$x_3 + 2x_4 \le 6, x_3 \ge 0, x_4 \ge 0\} - 8u_1 - 2u_2.$

