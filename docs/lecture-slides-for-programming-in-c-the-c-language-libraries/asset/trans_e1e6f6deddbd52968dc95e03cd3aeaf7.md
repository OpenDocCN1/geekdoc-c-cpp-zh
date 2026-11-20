

## 区间算术的应用

- 数值算法中的舍入误差分析
- 过滤的鲁棒几何谓词
- 鲁棒地查找曲线和曲面的交点
- 光线追踪中更鲁棒的根查找
- 在有界误差下计算几何匹配问题的最优解
- 查找隐式曲线的多边形近似
- 计算机辅助数学证明

在实区间算术中，每个值表示为实区间：

\([a_1, a_2] = \{x \in \mathbb{R} \mid a_1 \le x \le a_2\}\)

加法、减法和乘法定义为：

\(A + B = \{a + b \mid a \in A \land b \in B\}\)
\(A - B = \{a - b \mid a \in A \land b \in B\}\)
\(A \cdot B = \{a \cdot b \mid a \in A \land b \in B\}\)

假设不允许除以包含 0 的区间，除法定义为：

\(A / B = \{a / b \mid a \in A \land b \in B\}\)

- 加法:

$$A + B = [a_1, a_2] + [b_1, b_2] = [a_1 + b_1, a_2 + b_2]$$

- 取反:

$$-B = -[b_1, b_2] = [-b_2, -b_1]$$

- 取反公式源于以下事实：
  - $x \ge b_1 \Rightarrow -x \le -b_1$ 且
  - $x \le b_2 \Rightarrow -x \ge -b_2$

- 减法:

$$A - B = [a_1, a_2] - [b_1, b_2] = [a_1 - b_2, a_2 - b_1]$$

- 减法公式源于加法和取反的组合

## 乘法和除法

- 乘法:

$A \cdot B = [a_1, a_2] \cdot [b_1, b_2] = [\min\{a_1 b_1, a_1 b_2, a_2 b_1, a_2 b_2\}, \max\{a_1 b_1, a_1 b_2, a_2 b_1, a_2 b_2\}]$

（例如，若 $0 \le a_1 \le a_2$ 且 $0 \le b_1 \le b_2$，则 $[a_1, a_2] \cdot [b_1, b_2] = [a_1 b_1, a_2 b_2]$）

- 倒数（假设不允许除以包含 0 的区间）:

$1/B = 1/[b_1, b_2] = [1/b_2, 1/b_1]$

- 倒数公式源于以下事实，由于 $0 \notin [b_1, b_2]$，

$x \in [b_1, b_2], b_1, b_2$ 均具有相同符号（意味着 $b_1 x > 0$ 和 $b_2 x > 0$）并因此：

- $x \ge b_1 \Rightarrow \frac{x}{b_1 x} \ge \frac{b_1}{b_1 x} \Rightarrow 1/b_1 \ge 1/x \Rightarrow 1/x \le 1/b_1$

- $x \le b_2 \Rightarrow \frac{x}{b_2 x} \le \frac{b_2}{b_2 x} \Rightarrow 1/b_2 \le 1/x \Rightarrow 1/x \ge 1/b_2$

- 除法（假设不允许除以包含 0 的区间）:

$A/B = [a_1, a_2]/[b_1, b_2] = [\min\{a_1/b_1, a_1/b_2, a_2/b_1, a_2/b_2\}, \max\{a_1/b_1, a_1/b_2, a_2/b_1, a_2/b_2\}]$

- 除法公式源于以下事实：除法仅仅是乘以倒数

- 考虑允许除以包含零的区间的影响

- 倒数，如果 \( 0 \in [b_1, b_2] \):

\( 1/B = 1/[b_1, b_2] = \left\{ \begin{array}{ll} (-\infty, 1/b_1] & b_1 \neq 0, b_2 = 0 \\ [1/b_2, +\infty) & b_1 = 0, b_2 \neq 0 \\ (-\infty, 1/b_1] \cup [1/b_2, +\infty) & b_1 \neq 0, b_2 \neq 0 \\ \emptyset & b_1 = b_2 = 0 \end{array} \right. \)

- 因此，如果允许除以包含 0 的区间，结果不一定总能用形式

\( [a_1, a_2] = \{x \in \mathbb{R} \mid a_1 \le x \le a_2\} \)

的区间表示

- 特别是，算术运算可能产生对应以下结果：
  - 一端无界的区间
  - 空集
  - 两个分离区间的并集

为了容纳除以包含零的区间，表示以下形式的集合：

$[a_1, a_2] = \{x \in \mathbb{R} \mid a_1 \le x \le a_2\}$
$[a_1, +\infty) = \{x \in \mathbb{R} \mid x \ge a_1\}$
$(-\infty, a_2] = \{x \in \mathbb{R} \mid x \le a_2\}$
$(-\infty, +\infty)$
$\emptyset$

为简单起见，形式 $(-\infty, \beta_1] \cup [\beta_2, +\infty)$（其中 $\beta_1 < \beta_2$）的结果映射到 $(-\infty, +\infty)$

在浮点区间算术中，区间边界是浮点值

即，表示以下形式的区间，其中 F 是机器可表示实数的集合：

\([a_1, a_2] = \{x \in F \mid a_1 \le x \le a_2\}\)

由于浮点值只能表示有限个实数，某些实数无法精确表示

执行算术运算时，结果必须始终舍入为机器可表示的值

处理器通常通过支持多种舍入模式来控制舍入方式，例如：
- 向最近舍入
- 向零舍入
- 向上舍入（即，朝向 \(+\infty\)）
- 向下舍入（即，朝向 \(-\infty\)）

- 必须确保舍入不会导致区间不再包含（精确）实区间算术所得结果
- 需要选择包含（精确）实区间算术所得结果的最短区间
- 结果的下界必须使用向下舍入计算
- 结果的上界必须使用向上舍入计算
- 以这种方式使用舍入可确保生成的区间包含理想化的（精确实）区间

$A + B = [a_1, a_2] + [b_1, b_2] = [a_1 \overset{\triangledown}{+} b_1, a_2 \overset{\triangle}{+} b_2]$

$A - B = [a_1, a_2] - [b_1, b_2] = [a_1 \overset{\triangledown}{-} b_2, a_2 \overset{\triangle}{-} b_1]$

$A \cdot B = [a_1, a_2] \cdot [b_1, b_2]$

| | $b_2 \le 0$ | $b_1 < 0 < b_2$ | $b_1 \ge 0$ |
|---|---|---|---|
| $a_2 \le 0$ | $[a_2 \overset{\triangledown}{\cdot} b_2, a_1 \overset{\triangle}{\cdot} b_1]$ | $[a_1 \overset{\triangledown}{\cdot} b_2, a_1 \overset{\triangle}{\cdot} b_1]$ | $[a_1 \overset{\triangledown}{\cdot} b_2, a_2 \overset{\triangle}{\cdot} b_1]$ |
| $a_1 < 0 < a_2$ | $[a_2 \overset{\triangledown}{\cdot} b_1, a_1 \overset{\triangle}{\cdot} b_1]$ | $[\min\{a_1 \overset{\triangledown}{\cdot} b_2, a_2 \overset{\triangledown}{\cdot} b_1\}, \max\{a_1 \overset{\triangle}{\cdot} b_1, a_2 \overset{\triangle}{\cdot} b_2\}]$ | $[a_1 \overset{\triangledown}{\cdot} b_2, a_2 \overset{\triangle}{\cdot} b_2]$ |
| $a_1 \ge 0$ | $[a_2 \overset{\triangledown}{\cdot} b_1, a_1 \overset{\triangle}{\cdot} b_2]$ | $[a_2 \overset{\triangledown}{\cdot} b_1, a_2 \overset{\triangle}{\cdot} b_2]$ | $[a_1 \overset{\triangledown}{\cdot} b_1, a_2 \overset{\triangle}{\cdot} b_2]$ |

$A/B = [a_1, a_2]/[b_1, b_2]$ where $0 \notin [b_1, b_2]$

| | $b_2 < 0$ | $b_1 > 0$ |
|---|---|---|
| $a_2 \le 0$ | $[a_2 \overset{\triangledown}{/} b_1, a_1 \overset{\triangle}{/} b_2]$ | $[a_1 \overset{\triangledown}{/} b_1, a_2 \overset{\triangle}{/} b_2]$ |
| $a_1 < 0 < a_2$ | $[a_2 \overset{\triangledown}{/} b_2, a_1 \overset{\triangle}{/} b_2]$ | $[a_1 \overset{\triangledown}{/} b_1, a_2 \overset{\triangle}{/} b_1]$ |
| $a_1 \ge 0$ | $[a_2 \overset{\triangledown}{/} b_2, a_1 \overset{\triangle}{/} b_1]$ | $[a_1 \overset{\triangledown}{/} b_2, a_2 \overset{\triangle}{/} b_1]$ |

- 为了容纳除以包含零的区间，表示以下形式的区间

[a_1, a_2] = \{x \in \mathbb{R} \mid a_1 \le x \le a_2\}
[a_1, +\infty) = \{x \in \mathbb{R} \mid x \ge a_1\}
(-\infty, a_2] = \{x \in \mathbb{R} \mid x \le a_2\}
(-\infty, +\infty)
\emptyset

- 算术运算定义如后续幻灯片所示

- 如果任何操作数是 \emptyset，则运算结果也是 \emptyset

## A + B

| | \((-\infty, b_2]\) | \([b_1, b_2]\) | \([b_1, +\infty)\) | \((-\infty, +\infty)\) |
|---|---|---|---|---|
| \((-\infty, a_2]\) | \((-\infty, a_2 \overset{\triangle}{+} b_2]\) | \((-\infty, a_2 \overset{\triangle}{+} b_2]\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) |
| \([a_1, a_2]\) | \((-\infty, a_2 \overset{\triangle}{+} b_2]\) | \([a_1 \overset{\triangledown}{+} b_1, a_2 \overset{\triangle}{+} b_2]\) | \([a_1 \overset{\triangledown}{+} b_1, +\infty)\) | \((-\infty, +\infty)\) |
| \([a_1, +\infty)\) | \((-\infty, +\infty)\) | \([a_1 \overset{\triangledown}{+} b_1, +\infty)\) | \([a_1 \overset{\triangledown}{+} b_1, +\infty)\) | \((-\infty, +\infty)\) |
| \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) |

## A - B

| | \((-\infty, b_2]\) | \([b_1, b_2]\) | \([b_1, +\infty)\) | \((-\infty, +\infty)\) |
|---|---|---|---|---|
| \((-\infty, a_2]\) | \((-\infty, +\infty)\) | \((-\infty, a_2 \overset{\triangle}{-} b_1]\) | \((-\infty, a_2 \overset{\triangle}{-} b_1]\) | \((-\infty, +\infty)\) |
| \([a_1, a_2]\) | \([a_1 \overset{\triangledown}{-} b_2, +\infty)\) | \([a_1 \overset{\triangledown}{-} b_2, a_2 \overset{\triangle}{-} b_1]\) | \((-\infty, a_2 \overset{\triangle}{-} b_1]\) | \((-\infty, +\infty)\) |
| \([a_1, +\infty)\) | \([a_1 \overset{\triangledown}{-} b_2, +\infty)\) | \([a_1 \overset{\triangledown}{-} b_2, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) |
| \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) | \((-\infty, +\infty)\) |

