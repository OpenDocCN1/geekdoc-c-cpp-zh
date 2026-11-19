

那么 $f$ 是凸的，甚至是严格凸的。至于第二种情况，由于对称化矩阵
$$
A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, \quad \frac{A + A^T}{2} = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}
$$

不是对角矩阵，考虑二次型
$$
\frac{A + A^T}{2} \cdot v = 2v_1^2 + 8v_1v_2 + v_2^2
$$
$$
= (v_2 + 4v_1)^2 - 16v_1^2 + 2v_1^2
$$
$$
= (v_2 + 4v_1)^2 - 14v_1^2
$$

当 $v_2 + 4v_1 = 0$ 且 $v_1 \neq 0$ 时，$\frac{A+A^T}{2} \nsucccurlyeq 0$，（只需取 $v_1 = 1$ 和 $v_2 = -4$ 即可）。因此，相关函数 $f$ 不是凸的。$\square$

## 练习 10.9

设 $A$ 是一个对称的 $n \times n$ 正定矩阵，$b$ 是 $\mathbb{R}^n$ 中的一个向量。证明函数
$$
f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x, \quad x \in \mathbb{R}^n
$$
在 $\mathbb{R}^n$ 上是强凸的。

答。由于 $A$ 是正定的，根据第 2 章引理 5.1，存在 $\alpha > 0$ 使得对所有 $v \in \mathbb{R}^n$，$Av \cdot v \ge \alpha \|v\|^2$。函数 $f$ 根据前一练习的第 (i) 部分是凸的。此外，根据前一次计算，取 $\lambda = 1/2$，
$$
f\left(\frac{x+y}{2}\right) - \frac{1}{2}f(x) - \frac{1}{2}f(y) = -\frac{1}{4} A(x-y) \cdot (x-y) \le -\frac{\alpha}{4} \|x-y\|^2
$$
且 $f$ 是强凸的。$\square$

## 练习 10.10

求并证明以下函数的 Fenchel–Legendre 变换：(i) $f(x) = a \cdot x + b$，
$$
f^*(x^*) = \begin{cases} -b, & \text{若 } x^* = a \\ +\infty, & \text{若 } x^* \neq a \end{cases} \quad \text{且} \quad f^{**}(x) = a \cdot x + b = f(x);
$$
以及 (ii) $f(x) = \|x\|$，
$$
f^*(x^*) = \begin{cases} 0, & \text{若 } \|x^*\| \le 1 \\ +\infty, & \text{若 } \|x^*\| > 1 \end{cases} \quad \text{且} \quad f^{**}(x) = \|x\| = f(x).
$$

答。(i) 给定 $x^*$ 和 $x$，
$$
x^* \cdot x - (a \cdot x + b) = (x^* - a) \cdot x - b
$$
$$
\Rightarrow f^*(x^*) = \sup_{x \in \mathbb{R}^n} x^* \cdot x - (a \cdot x + b) = \begin{cases} -b, & \text{若 } x^* = a \\ +\infty, & \text{若 } x^* \neq a. \end{cases}
$$

于是
$$
x \cdot x^* - f^*(x^*) = \begin{cases} x \cdot a + b, & \text{若 } x^* = a \\ -\infty, & \text{若 } x^* \neq a. \end{cases}
$$
$$
\Rightarrow f^{**}(x) = \sup_{x^* \in \mathbb{R}^n} x \cdot x^* - f^*(x^*) = x \cdot a + b.
$$

(ii) 对于 $f(x) = \|x\|$ 和 $x^*$，考虑表达式 $x^* \cdot x - \|x\|$。当 $\|x^*\| \le 1$ 时，
$$
x^* \cdot x - \|x\| \le \|x^*\| \|x\| - \|x\| \le \|x\| - \|x\| = 0 \Rightarrow \sup_{x \in \mathbb{R}^n} x^* \cdot x - \|x\| \le 0
$$

且 $x^* = x/\|x\|$ 取得最大值 0。若 $\|x^*\| > 1$，选取序列 $x_n = n x^*/\|x^*\|$：
$$
x^* \cdot x_n - \|x_n\| = x^* \cdot n \frac{x^*}{\|x^*\|} - n = n (\|x^*\| - 1) \to +\infty
$$
$$
\Rightarrow f^*(x^*) = \sup_{x \in \mathbb{R}^n} x^* \cdot x - \|x\| = +\infty
$$
$$
\Rightarrow f^*(x^*) = \begin{cases} 0, & \text{若 } \|x^*\| \le 1 \\ +\infty, & \text{若 } \|x^*\| > 1. \end{cases}
$$

于是，
$$
f^{**}(x) = x \cdot x^* - f^*(x^*) = \begin{cases} x \cdot x^*, & \text{若 } \|x^*\| \le 1 \\ -\infty, & \text{若 } \|x^*\| > 1 \end{cases}
$$
$$
f^{**}(x) = \sup_{x^* \in \mathbb{R}^n} x \cdot x^* - f^*(x^*) = \sup_{x \in \mathbb{R}^n, \|x^*\| \le 1} x \cdot x^* = \|x\| = f(x).
$$

## 练习 10.11

考虑函数
$$
f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x,
$$
其中 $A$ 是一个 $n \times n$ 对称矩阵，$b \in \mathbb{R}^n$。求并证明当 $A$ 为 (i) 正定和 (ii) 半正定时的 Fenchel–Legendre 变换。

答。(i) 按定义，
$$
f^*(x^*) = \sup_{x \in \mathbb{R}^n} x^* \cdot x - \left( \frac{1}{2} A x \cdot x + b \cdot x \right) = - \inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right).
$$

对于 $A > 0$，我们在第 2 章练习 10.8(ii) 和 (iii) 中已证明，存在唯一解 $\hat{x}$ 满足方程 $A\hat{x} + b - x^* = 0$。由于 $A$ 可逆，$\hat{x} = -A^{-1}(b - x^*)$，且
$$
f^*(x^*) = \frac{1}{2} A^{-1}(x^* - b) \cdot (x^* - b).
$$

(ii) 若 $A \ge 0$，我们在练习 10.8(ii) 中已看到，$\hat{x}$ 为极小点的充要条件是 $\hat{x}$ 满足方程 $A\hat{x} + b - x^* = 0$，即属于集合
$$
A^{-1}(x^* - b) \stackrel{\text{def}}{=} \{z \in \mathbb{R}^n : Az + b - x^* = 0\}.
$$

因此，对所有形式为 $x^* = Ay + b$ 的 $x^*$，
$$
\inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right) = -\frac{1}{2} (Ay) \cdot y, \quad \forall y \in \mathbb{R}^n
$$
$$
\Rightarrow f^*(Ay + b) = \frac{1}{2} (Ay) \cdot y, \quad \forall y \in \mathbb{R}^n.
$$

不难看出该函数定义良好。事实上，若存在 $y_1$ 和 $y_2$ 使得 $Ay_1 + b = x^* = Ay_2 + b$，则 $Ay_1 = Ay_2$，且由 $A$ 的对称性，
$$
f^*(Ay_1 + b) = \frac{1}{2} (Ay_1) \cdot y_1 = \frac{1}{2} (Ay_2) \cdot y_1 = \frac{1}{2} y_2 \cdot Ay_1 = \frac{1}{2} y_2 \cdot Ay_2 = f^*(Ay_2 + b).
$$

若 $A^{-1}(x^* - b) = \varnothing$，即 $b - x^* \notin \text{Im } A = [\text{Ker } A^\top]^\perp = [\text{Ker } A]^\perp$，令 $p$ 为 $b - x^*$ 在线性子空间 Ker A 上的投影，它是极小化问题
$$
\inf_{z \in \text{Ker } A} \|z - (b - x^*)\|^2
$$
的一个解。

解的存在性源于该函数连续且在无穷远处具有增长性质，且 $U = \text{Ker } A$ 是闭集。极小点 $p \in \text{Ker } A$ 是唯一的，因为该函数在凸集 Ker A 上是严格凸的。此外，对所有 $z \in \text{Ker } A$，
$$
0 \le \|z - (b - x^*)\|^2 - \|p - (b - x^*)\|^2 = (z + p - 2(b - x^*)) \cdot (z - p).
$$

将上述不等式中代入 $z = p \pm th$，其中 $t > 0$ 且 $h \in \text{Ker } A$，两边除以 $t$，
$$
0 \le 2(p \pm th - (b - x^*)) \cdot (\pm h).
$$

当 $t \to 0$ 时，
$$
0 \le \pm (p - (b - x^*)) \cdot h \Rightarrow \forall h \in \text{Ker } A, \quad (p - (b - x^*)) \cdot h = 0. \quad (1.1)
$$

由于 $b - x^* \notin [\text{Ker } A]^\perp$，上述不等式得出 $p \neq 0$。现在，选取序列 $x_n = -np$，此时 $Ax_n = -nAp = 0$。由恒等式 (1.1) 取 $h = p$，得
$$
\frac{1}{2} A x_n \cdot x_n + (b - x^*) \cdot x_n = -n(b - x^*) \cdot p = -n \|p\|^2 \to -\infty
$$
$$
\Rightarrow \inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right) = -\infty.
$$

我们得出结论，
$$
f^*(x^*) = - \inf_{x \in \mathbb{R}^n} \left( \frac{1}{2} A x \cdot x + (b - x^*) \cdot x \right) = +\infty
$$

对所有满足 $A^{-1}(x^* - b) = \varnothing$ 的 $x^*$ 成立。

总结，
$$
f^*(Ay + b) = \frac{1}{2} (Ay) \cdot y, \quad \forall y \in \mathbb{R}^n
$$
$$
f^*(x^*) = +\infty, \quad \forall x^* \notin \text{Im } A + b.
$$

对于二重变换，
$$
f^{**}(x) = \sup_{x^* \in \mathbb{R}^n} x \cdot x^* - f^*(x^*) = \sup_{y \in \mathbb{R}^n} x \cdot (Ay + b) - \frac{1}{2} (Ay) \cdot y = \frac{1}{2} (Ax) \cdot x + b \cdot x.
$$

## 练习 10.12

两个正规函数 $f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}$ 的下卷积定义为
$$
(f \square g)(x) \stackrel{\text{def}}{=} \inf_{y \in \mathbb{R}^n} [f(x-y) + g(y)]. \tag{1.2}
$$

- (i) 求 $f \square g$ 的 Fenchel–Legendre 变换。
- (ii) 证明若 $f$ 和 $g$ 都是凸的，则 $f \square g$ 是凸的。
- (iii) 计算 $f(x) = \|x\|_{\mathbb{R}^n}$ 与 $g = I_U$（非空集合 $U \subset \mathbb{R}^n$ 的指示函数）的 $f \square g$。

答。(i) 这只是重写问题。确实，
$$
(f \square g)^*(x^*) \stackrel{\text{def}}{=} \sup_x \left( x^* \cdot x - \inf_y [f(x-y) + g(y)] \right)
$$
$$
= \sup_x \sup_y [x^* \cdot x - f(x-y) - g(y)]
$$
$$
= \sup_x \sup_y [x^* \cdot (x-y) - f(x-y) + x^* \cdot y - g(y)]
$$
$$
= \sup_y \left( x^* \cdot y - g(y) + \sup_x [x^* \cdot (x-y) - f(x-y)] \right)
$$
$$
= \sup_y \left( x^* \cdot y - g(y) + \sup_x [x^* \cdot x - f(x)] \right) = g^*(x^*) + f^*(x^*).
$$

