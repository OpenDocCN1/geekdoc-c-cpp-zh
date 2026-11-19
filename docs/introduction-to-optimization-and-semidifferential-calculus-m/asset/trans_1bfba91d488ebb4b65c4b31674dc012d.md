
选择目标函数

$$f(x) = \prod_{i=1}^n x_i \tag{4.34}$$

和约束函数

$$g_i(x) \stackrel{\text{def}}{=} -x_i, 1 \le i \le n, \text{and } g_{n+1}(x) \stackrel{\text{def}}{=} \sum_{i=1}^n x_i - a \tag{4.35}$$

对于给定的 $a > 0$。

函数 $f$ 是连续的，集合

$$U = \{x \in \mathbb{R}^n : g_i(x) \le 0, 1 \le i \le n, \text{and } g_{n+1}(x) = 0\}$$

是紧集（$0 \le x_i \le a$）。因此，在 $U$ 中存在 $f$ 的极大化点，同时也是 $-f$ 在 $U$ 中的极小化点。所有函数 $f, g_1, \dots, g_n, g_{n+1}$ 在 $\mathbb{R}^n$ 上都是 $C^1$ 类的。如同在示例 4.1 中，可以轻松验证

$$\nabla g_{n+1}(x) = (1, 1, \dots, 1)$$

并且 $U$ 中的所有点都是 $g_{n+1}$ 的正则点。直接应用定理 4.1(iii)：

$$\exists(\lambda_0, \lambda_1, \dots, \lambda_{n+1}) \neq (0, \dots, 0) \in \mathbb{R} \times \mathbb{R}^n \times \mathbb{R} \tag{4.36}$$

使得 $\lambda_0 \ge 0, \lambda_i \ge 0, 1 \le i \le n, \lambda_{n+1} \in \mathbb{R}$，

$$\lambda_i x_i = 0, x_i \ge 0, 1 \le i \le n, \tag{4.37}$$

$$\sum_{i=1}^n x_i = a \tag{4.38}$$

和

$$-\lambda_0 \nabla f(x) + \sum_{i=1}^{n+1} \lambda_i \nabla g_i(x) = 0$$

或

$$-\lambda_0 \prod_{j=1, j \neq i}^n x_j + \lambda_i + \lambda_{n+1} = 0, 1 \le i \le n. \tag{4.39}$$

若 $\lambda_0 = 0$，

$$\lambda_i = \lambda_{n+1}, 1 \le i \le n$$

由 (4.37) 得，

$$0 = \sum_{i=1}^n \lambda_i x_i = \lambda_{n+1} \sum_{i=1}^n x_i = \lambda_{n+1} a \Rightarrow \lambda_{n+1} = 0.$$

因此所有乘数都为零，这与定理的结论矛盾。因此我们可以取 $\lambda_0 = 1$。将 (4.39) 两边乘以 $x_i$ 并对 $i$ 求和，

$$-n \prod_{j=1}^n x_j - \sum_{i=1}^n \lambda_i x_i + \lambda_{n+1} \sum_{i=1}^n x_i = 0,$$

由 (4.37) 和 (4.38) 得，

$$-n \prod_{j=1}^n x_j + \lambda_{n+1} a = 0 \implies \prod_{j=1}^n x_j = \frac{a}{n} \lambda_{n+1} \tag{4.40}$$

$$\implies \lambda_{n+1} = \frac{n}{a} \prod_{j=1}^n x_j \ge 0. \tag{4.41}$$

将 (4.39) 两边乘以 $x_i$ 并利用恒等式 (4.41)，可得

$$-\prod_{j=1}^n x_j + \lambda_i x_i + \left[ \frac{n}{a} \prod_{j=1}^n x_j \right] x_i = 0 \implies \prod_{j=1}^n x_j \left[ \frac{n}{a} x_i - 1 \right] = 0, \forall i = 1, \dots, n.$$

因此，必须考虑两种情况

$$f(x) = \prod_{j=1}^n x_j \neq 0 \implies x_i = \frac{a}{n}, 1 \le i \le n, \implies f(x) = \left( \frac{a}{n} \right)^n > 0$$

和

$$f(x) = \prod_{j=1}^n x_j = 0 \text{ (至少有一个 } x_j \text{ 为零).}$$

由于我们寻求 $f$ 的全局最大值，最后一种情况可以舍去。只剩下一种可能，

$$x_i = \frac{a}{n} > 0, 1 \le i \le n, \text{ 且 } f(x) = \left( \frac{a}{n} \right)^n > 0,$$

这就是 $f$ 所期望的全局最大值。

现在回到我们最初的问题。若

$$\sum_{i=1}^n x_i = 0 \text{ with } \forall i, x_i \ge 0,$$

那么，对所有 $i, x_i = 0$，且

$$0 = \prod_{i=1}^n x_i = \left[ \frac{1}{n} \sum_{i=1}^n x_i \right]^n \implies \left[ \prod_{i=1}^n x_i \right]^{\frac{1}{n}} = \frac{1}{n} \sum_{i=1}^n x_i.$$

若

$$\sum_{i=1}^n x_i = a > 0, \forall i, x_i \ge 0,$$

那么我们已证明

$$\prod_{i=1}^n x_i \le \left[ \frac{1}{n} \sum_{i=1}^n x_i \right]^n \implies \left[ \prod_{i=1}^n x_i \right]^{\frac{1}{n}} \le \frac{1}{n} \sum_{i=1}^n x_i.$$

这完成了 (4.33) 的证明。

### 示例 4.3。

两座发电厂生产电力的成本分别为 \(c_1(p_1)\) 和 \(c_2(p_2)$（成本 $c_i(p_i)$ 以 K\$ 表示，功率 $p_i \ge 0$ 以 MW 表示）：

$$c_1(p_1) = \begin{cases} 2, & 0 \le p_1 \le 1 \\ 2 + (p_1 - 1)^2, & p_1 > 1 \end{cases}, c_2(p_2) = \begin{cases} 1, & 0 \le p_2 \le 2 \\ 1 + 2(p_2 - 2)^2, & p_2 > 2 \end{cases}.$$

请注意，无论发电厂是否生产，都与之关联有一个初始成本。单位为

$$1 \, \text{MW} = 1\,000\,000 \, \text{Watts}, \quad 1 \, \text{K\$} = 1\,000\$. $$

目标是分配生产量 \(p_1 \ge 0$ 和 \(p_2 \ge 0$ 以满足总需求 $P \ge 0$ MW，同时最小化生产成本之和

$$f(p_1, p_2) \stackrel{\text{def}}{=} c_1(p_1) + c_2(p_2).$$

由于 $p_1 \ge 0, p_2 \ge 0$，且 $p_1 + p_2 = P \ge 0$，我们有 $0 \le p_1 \le P$ 和 $0 \le p_2 \le P$，集合

$$U \stackrel{\text{def}}{=} \{(p_1, p_2) : 0 \le p_1, 0 \le p_2, p_1 + p_2 = P\}$$

是紧集。由于目标函数 $f(p_1, p_2)$ 是连续的，极小化问题

$$\inf_{(p_1, p_2) \in U} f(p_1, p_2)$$

存在全局极小化点。

引入约束函数

$$g_1(p_1, p_2) = -p_1 \le 0, \quad g_2(p_1, p_2) = -p_2 \le 0, \quad g_3(p_1, p_2) = P - p_1 - p_2 = 0.$$

由于所有这些函数以及函数 $c_1$ 和 $c_2$ 都是 $C^1$ 类，定理 4.1(iii) 可与拉格朗日函数一起使用

$$L(p_1, p_2, \lambda_0, \lambda_1, \lambda_2, \mu) \stackrel{\text{def}}{=} \lambda_0[c_1(p_1) + c_2(p_2)] - \lambda_1 p_1 - \lambda_2 p_2 + \mu [P - p_1 - p_2].$$

存在不全为零的乘数，使得

$$p_1 \ge 0, \lambda_1 \ge 0, p_1 \lambda_1 = 0$$
$$p_2 \ge 0, \lambda_2 \ge 0, p_2 \lambda_2 = 0$$
$$p_1 + p_2 = P$$
$$\lambda_0 \frac{dc_1}{dp_1}(p_1) - \lambda_1 - \mu = 0$$
$$\lambda_0 \frac{dc_2}{dp_2}(p_2) - \lambda_2 - \mu = 0.$$

若 $\lambda_0 = 0$，则

$$\lambda_1 = \lambda_2 = -\mu \neq 0 \Rightarrow \lambda_1 > 0 \text{ and } \lambda_2 > 0.$$

这得出 $p_1 = 0 = p_2$，因此 $P = 0$。对于 $P > 0$，我们得到矛盾。

因此，当 $P > 0$ 时，我们可以取 $\lambda_0 = 1$，系统变为

$$p_1 \ge 0, \lambda_1 \ge 0, p_1 \lambda_1 = 0 \quad (4.42)$$
$$p_2 \ge 0, \lambda_2 \ge 0, p_2 \lambda_2 = 0 \quad (4.43)$$
$$p_1 + p_2 = P \quad (4.44)$$
$$\frac{dc_1}{dp_1}(p_1) - \lambda_1 - \mu = 0 \quad (4.45)$$
$$\frac{dc_2}{dp_2}(p_2) - \lambda_2 - \mu = 0. \quad (4.46)$$

将 (4.45) 两边乘以 $p_1$，将 (4.46) 两边乘以 $p_2$：

$$p_1 \frac{dc_1}{dp_1}(p_1) - p_1 \lambda_1 - p_1 \mu = 0$$
$$p_2 \frac{dc_2}{dp_2}(p_2) - p_2 \lambda_2 - p_2 \mu = 0$$
$$\Rightarrow p_1 \frac{dc_1}{dp_1}(p_1) + p_2 \frac{dc_2}{dp_2}(p_2) = P \mu.$$

此时，请注意函数 $c_1$ 和 $c_2$ 的导数非负：

$$\frac{dc_1}{dp_1}(p_1) = \begin{cases} 0, & 0 \le p_1 \le 1 \\ 2(p_1 - 1), & p_1 > 1 \end{cases}, \frac{dc_2}{dp_2}(p_2) = \begin{cases} 0, & 0 \le p_2 \le 2 \\ 4(p_2 - 2), & p_2 > 2 \end{cases}.$$

因此，

$$\mu \ge 0, p_1 \frac{dc_1}{dp_1}(p_1) \ge 0, p_2 \frac{dc_2}{dp_2}(p_2) \ge 0.$$

因此，我们有四种情况需要考虑：

- (a) \(p_1 \frac{dc_1}{dp_1}(p_1) > 0\), \(p_2 \frac{dc_2}{dp_2}(p_2) > 0\)
- (b) \(p_1 \frac{dc_1}{dp_1}(p_1) = 0\), \(p_2 \frac{dc_2}{dp_2}(p_2) > 0\)
- (c) \(p_1 \frac{dc_1}{dp_1}(p_1) > 0\), \(p_2 \frac{dc_2}{dp_2}(p_2) = 0\)
- (d) \(p_1 \frac{dc_1}{dp_1}(p_1) = 0\), \(p_2 \frac{dc_2}{dp_2}(p_2) = 0\)

情况 (a)。

$$p_1 \frac{dc_1}{dp_1}(p_1) > 0$$
$$p_2 \frac{dc_2}{dp_2}(p_2) > 0 \Rightarrow \mu > 0$$
$$p_1 > 1$$
$$p_2 > 2$$
$$\lambda_1 = 0$$
$$\lambda_2 = 0$$
$$2(p_1 - 1) - \mu = 0$$
$$4(p_2 - 2) - \mu = 0$$
$$p_1 = 1 + \frac{\mu}{2}$$
$$p_2 = 2 + \frac{\mu}{4}$$
$$P = p_1 + p_2 = 3 + \frac{3}{4}\mu > 3$$
$$0 < \mu = \frac{4}{3}(P - 3) \Rightarrow P > 3 \text{ and } \begin{cases} p_1 = 1 + \frac{2}{3}(P - 3) \\ p_2 = 2 + \frac{4}{3}(P - 3). \end{cases}$$

情况 (b)。

$$p_1 \frac{dc_1}{dp_1}(p_1) = 0 \qquad p_2 \frac{dc_2}{dp_2}(p_2) > 0 \Rightarrow \mu > 0$$
$$0 \le p_1 \le 1 \qquad p_2 > 2$$
$$\frac{dc_1}{dp_1}(p_1) = 0 \qquad \lambda_2 = 0$$
$$-\lambda_1 - \mu = 0 \qquad 4(p_2 - 2) - \mu = 0$$
$$0 > -\mu = \lambda_1 \ge 0 \qquad p_2 - 2 > 0$$
$$\Rightarrow \text{矛盾.}$$

情况 (c)。

$$p_1 \frac{dc_1}{dp_1}(p_1) > 0 \qquad p_2 \frac{dc_2}{dp_2}(p_2) = 0 \Rightarrow \mu > 0$$
$$p_1 > 1 \qquad 0 \le p_2 \le 2$$
$$\lambda_1 = 0 \qquad \frac{dc_2}{dp_2}(p_2) = 0$$
$$2(p_1 - 1) - \mu = 0 \qquad -\lambda_2 - \mu = 0$$
$$p_1 - 1 > 0 \qquad 0 > -\mu = \lambda_2 \ge 0$$
$$\Rightarrow \text{矛盾.}$$

情况 (d)。

$$p_1 \frac{dc_1}{dp_1}(p_1) = 0 \qquad p_2 \frac{dc_2}{dp_2}(p_2) = 0 \Rightarrow \mu = 0$$
$$0 \le p_1 \le 1 \qquad 0 \le p_2 \le 2 \Rightarrow P = p_1 + p_2 \le 1 + 2 = 3$$
$$\frac{dc_1}{dp_1}(p_1) = 0 \qquad \frac{dc_2}{dp_2}(p_2) = 0$$
$$-\lambda_1 - \mu = 0 \qquad -\lambda_2 - \mu = 0 \Rightarrow \lambda_1 = \lambda_2 = -\mu = 0.$$

情况 (d) 与情况 (a) 类似，即 $0 < P \le 3$。在这种情况下，目标函数是常数，等于 $1 + 2 = 3$。当 $P = 3$ 时，解是唯一的，即 $p_1 = 1$ 和 $p_2 = 2$，但对于 $0 < P < 3$，任何满足 $0 \le p_1 \le 1$ 和 $0 \le p_2 \le 2$ 且 $p_1 + p_2 = P$ 的组合都是极小化点。

由于约束函数是线性或仿射的，根据第 4 章定理 7.13，我们有更强的必要条件，取 $\lambda_0 = 1$。

## 5 练习

### 练习 5.1。

求下列函数的全局极小值

$$f(x) = x_1 + (x_2 - 1)^2$$
