
如果你关心函数在某个包含该区间端点的区间上的连续性，那么你需要考察该端点处的单侧极限。

## 例 22.32

函数 $k(x) = \sqrt{x-2}$ 在区间 $[2, \infty)$ 上连续。
函数 $m(x) = \sqrt{3-x}$ 在区间 $(-\infty, 3]$ 上连续。
函数 $f(x) = \sqrt[3]{x}$ 在 $(-\infty, \infty)$ 上连续。

**注意** 所有多项式函数都在每一点处连续，或在区间 $(-\infty, \infty)$ 上连续。

在所有点处都连续的函数（例如多项式函数）被称为*处处连续*，或简称连续，并称为*连续函数*。有理函数在其定义域上连续。

## 例 22.33

- 求下列每个函数的任何不连续点：
- (a) $f(x) = \frac{x^3-3x^2+17x-5}{x^2-1}$
- (b) $h(x) = \begin{cases} 6 & \text{if } x < 3 \\ x+3 & \text{if } x > 3 \end{cases}$

## 解答

- (a) 可能的不连续点出现在分母为 0 时。当 $x = \pm 1$ 时分母为 0，因此 $f$ 在这两点处无定义。由条件 (a)，如果函数在 $\pm 1$ 处无定义，则它在这两点处不连续。这些是 $f$ 仅有的不连续点。
- (b) 函数 $h$ 在 $x = 3$ 处无定义，因此该函数在此点处不连续。它在 $x$ 的所有其他值处连续。

## 连续函数的性质

我们给出的连续函数的正式定义基于极限。适用于极限的法则帮助我们建立三条适用于连续函数的性质。

连续函数的性质

性质 1：如果 $f$ 和 $g$ 都在点 $c$ 处连续，那么 $f+g$、$f-g$ 和 $f \cdot g$ 也都在 $c$ 处连续。
性质 2：如果 $f$ 和 $g$ 都在 $c$ 处连续且 $g(c) \neq 0$，那么 $f/g$ 也在 $c$ 处连续。
性质 3：如果 $f$ 在 $g(c)$ 处连续且 $g$ 在 $c$ 处连续，那么 $f \circ g = f(g(x))$ 在 $c$ 处连续。

我们在例 22.33a 的解答中使用了性质 2。在那里，我们令 $f$ 为多项式 $x^3 - 3x^2 + 17x - 5$，$g$ 为多项式 $x^2 - 1$。由于 $f$ 和 $g$ 都是多项式，它们处处连续，因此 $f/g$ 在 $g \neq 0$ 处连续，即当 $x \neq \pm 1$ 时。

本节关于连续性的内容到此结束，并完成了你学习微积分的基础。当我们继续发展微积分知识时，极限和连续性都将提供必要的工具。

## 习题组 22.4

- **解习题 1 和 2。**
- 1. 对于下图给出的函数 $f$，求下列极限，或说明该极限不存在。
  - (a) $\lim_{x \to 2^-} f(x)$
  - (b) $\lim_{x \to 2^+} f(x)$
  - (c) $\lim_{x \to 3^-} f(x)$
  - (d) $\lim_{x \to 3^+} f(x)$
- 2. 对于下图给出的函数 $g$，求下列极限，或说明该极限不存在。
  - (a) $\lim_{x \to -1^-} g(x)$
  - (b) $\lim_{x \to -1^+} g(x)$
  - (c) $\lim_{x \to 0^-} g(x)$
  - (d) $\lim_{x \to 0^+} g(x)$
  - (e) $\lim_{x \to \infty} g(x)$
  - (f) $\lim_{x \to -\infty} g(x)$

![](img/dc317dd5d49b1e251f8b6236a66beb18_1065_0.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_1065_1.png)

*在习题 3–14 中，使用表格或图像确定单侧极限。*

- 3. $\lim_{x \to 5^-} (x - 2)$
- 4. $\lim_{x \to 2^-} (x^2 - 1)$
- 5. $\lim_{x \to -2^+} \frac{x^2 - 4}{x + 2}$
- 6. $\lim_{x \to 5^-} \frac{x^2 + 25}{x + 5}$
- 7. $\lim_{x \to 2^-} \frac{|x - 2|}{x - 2}$
- 8. $\lim_{x \to 2^+} \frac{|x - 2|}{x - 2}$
- 9. $\lim_{x \to 2^-} \sqrt{x - 2}$
- 10. $\lim_{x \to -4^+} \sqrt{x + 4}$
- 11. $\lim_{x \to 0^+} \frac{9}{3x}$
- 12. $\lim_{x \to \infty} \frac{-8}{4x}$
- 13. $\lim_{x \to \infty} \frac{1}{2x + 1}$
- 14. $\lim_{x \to \infty} \frac{-5}{9x - 4}$

*在习题 15–20 中，使用图形计算器、电子表格或绘图软件猜测下列每个极限是否存在。如果极限存在，估计其值。*

- 15. $\lim_{x \to \infty} \frac{2x^2}{x^2 + \sin x}$
- 16. $\lim_{x \to \infty} \frac{5x^2}{2x^2 + \sin^2 x}$
- 17. $\lim_{x \to 0^-} \frac{2x^2}{x^2 - \cos x}$
- 18. $\lim_{x \to 0^+} \frac{2x^2}{x^2 - \tan x}$
- 19. $\lim_{x \to 2^+} \frac{5^x - 5}{2^x - 2}$
- 20. $\lim_{x \to -\infty} \frac{5^x - 5}{2^x - 2}$

在习题 21–28 中，判断哪些函数在 $c$ 处连续。如果函数不连续，给出理由。

- 21. $f(x) = \begin{cases} 3x + 1 & \text{if } x \le 4 \\ x^2 - 3 & \text{if } x > 4 \end{cases} \quad c = 4$
- 22. $g(x) = \begin{cases} 2x - 1 & \text{if } x \le 1 \\ 2x & \text{if } x > 1 \end{cases} \quad c = 1$
- 23. $h(x) = \begin{cases} 3x + 1 & \text{if } x < 1 \\ 3 & \text{if } x = 1 \\ 4x & \text{if } x > 1 \end{cases} \quad c = 1$
- 24. $j(x) = \begin{cases} 5x - 1 & \text{if } x < 1 \\ 4 & \text{if } x = 1 \\ 4x & \text{if } x > 1 \end{cases} \quad c = 1$
- 25. $g(x) = \begin{cases} x^2 & \text{if } x < -2 \\ 3 & \text{if } x = -2 \\ -4x + 2 & \text{if } x > -2 \end{cases} \quad c = -2$
- 26. $h(x) = \begin{cases} x^2 & \text{if } x \le -2 \\ 2x & \text{if } x > -2 \end{cases} \quad c = -2$
- 27. $j(x) = \begin{cases} x^3 - 4 & \text{if } x < 2 \\ 5 & \text{if } x = 2 \\ x^2 & \text{if } x > 2 \end{cases} \quad c = 2$
- 28. $k(x) = \frac{x^2 - 1}{x - 1} \quad c = 1$

在习题 29–36 中，求所有不连续点。

- 29. $f(x) = 2x^2 - 5$
- 30. $g(x) = \frac{4}{x - 5}$
- 31. $h(x) = \frac{x^2 + 3x + 2}{x + 1}$
- 32. $f(x) = \frac{x^2 + x - 6}{x^2 + 5x + 6}$
- 33. $g(x) = \frac{x}{x^2 + 1}$
- 34. $h(x) = \frac{x}{x}$
- 35. $j(x) = \begin{cases} x^2 + 2 & \text{if } x < 2 \\ \sqrt{x - 2} & \text{if } x \ge 2 \end{cases}$
- 36. $k(x) = \begin{cases} \frac{1}{x} & \text{if } x \ne 5 \\ 3 & \text{if } x = 5 \end{cases}$

在习题 37–44 中，确定给定函数连续的区间。

- 37. $f(x) = \frac{x}{x + 3}$
- 38. $g(x) = \frac{x}{x^2 - 1}$
- 39. $h(x) = \frac{x + 2}{x^2 - 4}$
- 40. $f(x) = \sqrt{5 - x}$
- 41. $g(x) = \sqrt{x^2 - 9}$
- 42. $h(x) = \sqrt{x^2 + 4x + 4}$
- 43. $j(x) = \frac{1}{x}$
- 44. $k(x) = \frac{1}{\sqrt{x}}$

解习题 45–54。

- 45. **医学技术** 药物在患者血液中注射后 $t$ 小时的浓度由下式给出
$C(t) = \frac{0.25t}{t^2 + 5}$
求下列各值：(a) $C(0.5)$，(b) $C(2)$，$\lim_{t \to \infty} C(t)$

- 46. **商业** 已确定，在文字处理课程中，某个学生经过 $t$ 周训练后，其打字速度可达
$W(t) = 65 + \frac{70t^2}{t^2 + 15}$ 字/分钟。
我们预计该学生每分钟最多能打多少字；即，$\lim_{t \to \infty} \left( 65 + \frac{70t^2}{t^2 + 15} \right)$ 是多少？

## 47. 商业

海外电话通话的费用（以美元计）由函数给出

$$C(t) = \begin{cases} 4.75 & \text{if } 0 < t \le 3 \\ 0.65t + 2.80 & \text{if } t > 3 \end{cases}$$

其中 $t$ 是通话时长（分钟）。确定下列各值：

- (a) $\lim_{t \to 3^-} C(t)$
- (b) $\lim_{t \to 3^+} C(t)$
- (c) $\lim_{t \to 3} C(t)$

## 48. 金融

某州所得税税率表可由函数给出

$$T(x) = \begin{cases} 0.04x & \text{if } 0 < x \le 12,500 \\ 0.03x + 125 & \text{if } 12,500 < x \le 35,000 \\ 0.02x + 465 & \text{if } x > 35,000 \end{cases}$$

其中 $x$ 是应税收入（美元），$0 < x$，且 $T(x)$ 以美元计。确定下列各值：

- (a) $\lim_{x \to 12,500^-} T(x)$
- (b) $\lim_{x \to 12,500^+} T(x)$
- (c) $\lim_{x \to 12,500} T(x)$
- (d) $\lim_{x \to 35,000^-} T(x)$
- (e) $\lim_{x \to 35,000^+} T(x)$
- (f) $\lim_{x \to 35,000} T(x)$

## 49. 物理

重力加速度 $g$ 随地球表面以上的高度而变化。在地球表面以下，加速度的变化方式不同。已确定，作为距地心距离 $r$ 的函数，$g$ 由下式描述

$$g(r) = \begin{cases} \frac{GMr}{R^3} & \text{for } r < R \\ \frac{GM}{r^2} & \text{for } r \ge R \end{cases}$$

其中 $R \approx 6.371 \times 10^3$ km 是地球半径，$M \approx 5.975 \times 10^{24}$ kg 是地球质量，且 $G \approx 6.672 \times 10^{-11}$ N $\cdot$ m$^2$/kg$^2$ 是引力常数。

- (a) $g$ 是 $r$ 的连续函数吗？解释你的答案。
- (b) 画出 $r = R$ 附近 $g$ 的图像。

## 50. 商业

海外电话通话的费用（以美元计）由函数给出

$$C(t) = \begin{cases} 8.50 & \text{if } 0 < t \le 3 \\ 0.85t + 5.95 & \text{if } t > 3 \end{cases}$$

其中 $t$ 是通话时长（分钟）。$C$ 在 $t = 3$ 处是连续函数吗？

## 51. 金融

最近的一项联邦所得税税率表可由函数给出

$$T(x) = \begin{cases} 0.15x & \text{if } 0 < x \le 23,900 \\ 0.28x - 3,107 & \text{if } 23,900 < x \le 61,650 \\ 0.33x - 6,189.50 & \text{if } 61,650 < x \le 123,790 \end{cases}$$

其中 $x$ 是应税收入（美元），$0 < x \le 123,790$，且 $T(x)$ 以美元计。确定下列各值：

- (a) $\lim_{x \to 23,900^-} T(x)$
- (b) $\lim_{x \to 23,900^+} T(x)$
- (c) $\lim_{x \to 23,900} T(x)$
- (d) $T$ 在 $x = 23,900$ 处连续吗？
- (e) $\lim_{x \to 61,650^-} T(x)$
- (f) $\lim_{x \to 61,650^+} T(x)$
- (g) $\lim_{x \to 61,650} T(x)$
- (h) $T$ 在 $x = 61,650$ 处连续吗？

## 52. 商业

当地燃气公司使用以下函数计算其客户的每月燃气费：

$$C(x) = \begin{cases} 0.47x + 2.95 & \text{if } 0 < x \le 24 \\ 0.89x - 7.13 & \text{if } x > 24 \end{cases}$$

其中 $x$ 是客户使用的热量单位（therms）数，$C(x)$ 是以美元计的费用。确定下列各值：

- (a) $\lim_{x \to 24^-} C(x)$
- (b) $\lim_{x \to 24^+} C(x)$
