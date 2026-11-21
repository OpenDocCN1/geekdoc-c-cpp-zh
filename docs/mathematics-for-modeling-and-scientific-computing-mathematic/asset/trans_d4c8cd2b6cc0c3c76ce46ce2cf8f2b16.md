

$L^1$ 中数值的时间连续性通过变量变换和调用勒贝格定理来证明。确实，我们写出以下不等式：

```
\(\int_\mathbb{R} |u(t, x) - u(t_0, x)| \, dx\)
\(= \int_\mathbb{R} |u_\text{init}(X(0; t, x))J(0; t, x) - u_\text{init}(X(0; t_0, x))J(0; t_0, x)| \, dx\)
\(\le \int_\mathbb{R} |u_\text{init}(X(0; t, x)) - u_\text{init}(X(0; t_0, x))|J(0; t, x) \, dx\)
\(+ \int_\mathbb{R} |u_\text{init}(X(0; t_0, x))| \left| \frac{J(0; t, x)}{J(0; t_0, x)} - 1 \right| J(0; t_0, x) \, dx\)
\(\le \int_\mathbb{R} |u_\text{init}(y) - u_\text{init}(X(0; t_0, X(t; 0, y)))| \, dy\)
\(+ \int_\mathbb{R} |u_\text{init}(y)| \left| \frac{J(0; t, X(t_0; 0, y))}{J(0; t_0, X(t_0; 0, y))} - 1 \right| \, dy.\)
[3.18]
```

因此，我们回顾一下，对于固定的 $t_0$ 和 $y$，一方面，我们有

```
\(\lim_{t \to t_0} X(0; t_0, X(t; 0, y)) = X(0; t_0, X(t_0; 0, y)) = X(0; 0, y) = y\)
```

另一方面，我们可以建立

```
\(\lim_{t \to t_0} J(0; t, X(t_0; 0, y)) = \lim_{t \to t_0} \exp \left( \int_{t_0}^t (\partial_x a)(\sigma, X(\sigma; t, X(t_0; 0, y))) \, d\sigma \right)\)
\(= \exp \left( \int_{t_0}^0 (\partial_x a)(\sigma, X(\sigma; t_0, X(t_0; 0, y))) \, d\sigma \right)\)
\(= J(0; t_0, X(t_0; 0, y))\)
\(= \exp \left( \int_{t_0}^0 (\partial_x a)(\sigma, X(\sigma; 0, y)) \, d\sigma \right) = \frac{1}{J(t_0; 0, y)}.\)
```

因此，[3.18] 中的被积函数确实在 \(t \to t_0\) 时趋向于 0。此外，当 \(t_0 \in \mathbb{R}\) 固定，而 \(t\) 在例如 \([t_0 - 1, t_0 + 1]\) 内变化，\(y\) 在 \(\mathbb{R}\) 的一个紧集 \(K\) 内（恰好是 \(u_\text{init}\) 的支集）时，量 \(\frac{J(0; t, X(t_0; 0, y))}{J(0; t_0, X(t_0; 0, y))} = J(0; t, X(t_0, 0, y))J(t_0, 0, y)\) 被一个常数界定（该常数依赖于紧集 \(K\)）。最后，\(\{y \in \mathbb{R}, X(0; t, X(t; 0, y)) \in K, t_0 - 1 \le t \le t_0 + 1\} = \{y \in \mathbb{R}, X(t, 0, y) \in X(t_0; 0, K), t_0 - 1 \le t \le t_0 + 1\} = \{X(0; t, X(t_0, 0, K)), t_0 - 1 \le t \le t_0 + 1\}\) 又是 \(\mathbb{R}\) 的一个紧集。这些说明确保了应用勒贝格定理所需的主导性，我们由此推断 [3.17] 对具有紧支集的连续 \(u_{\text{init}}\) 成立，并最终对 \(u_{\text{init}} \in L^1(\mathbb{R})\) 成立。

然后我们通过计算来证明 \(u\) 是弱解：

```
\int_0^\infty \int_\mathbb{R} u(t,x) (\partial_t \phi(t,x) + a(t,x) \partial_x \phi(t,x)) \, dx \, dt
= \int_0^\infty \int_\mathbb{R} u_{\text{init}}(X(0; t, x)) (\partial_t \phi(t,x) + a(t,x) \partial_x \phi(t, x)) J(0; t, x) \, dx \, dt
= \int_0^\infty \int_\mathbb{R} u_{\text{init}}(y) (\partial_t \phi(t, X(t; 0, y)) + a(X, X(t; 0, y)) \partial_x \phi(t, X(t; 0, y))) \, dy \, dt
= \int_\mathbb{R} u_{\text{init}}(y) \left( \int_0^\infty \frac{d}{dt} [\phi(t, X(t; 0, y))] \, dt \right) dy
= \int_\mathbb{R} u_{\text{init}}(y) \phi(0, y) \, dy.
```

为了证明唯一性，我们必须证明如果 \(u\) 在 \(u_{\text{init}} = 0\) 时满足弱 formulation，则 \(u\) 几乎处处为零。这一结论基于对偶性论证，有时称为 Holmgren 方法。令 \(\psi \in C_c^\infty((0, +\infty) \times \mathbb{R})\)，使得对于 \(t \ge T\) 有 \(\psi(t, \cdot) = 0\)。我们求解带有末端数据 \(\phi|_{\sigma=T} = 0\) 的 \(\partial_t \phi + a \partial_x \phi = \psi\)。更精确地说，通过沿特征线积分，我们得到

```
\phi(t,x) = \int_t^T \psi(\sigma, X(\sigma; t, x)) d\sigma \in C_c^1([0, +\infty) \times \mathbb{R}).
```

然后我们可以在弱形式中使用这个测试函数，从而得到

```
\int_0^\infty \int_\mathbb{R} u(t,x) \psi(t,x) dx dt = 0.
```

由于这对所有 \(\psi \in C_c^\infty((0, +\infty) \times \mathbb{R})\) 都成立，我们由此得出 \(u(t,x) = 0\) 几乎处处成立。\(\square\)

## 3.2.3. 上风原理：上风格式

如前所述，[3.13] 数值格式的构建旨在“复制”控制体上的质量守恒。因此，困难在于定义界面 \(x_{j+1/2}\) 上通量的适当近似。上风通量将根据方程寻找信息来源：如果 \(a(t,x) \ge 0\)，则来自左侧；如果 \(a(t,x) \le 0\)，则来自右侧。因此，格式通过设置来适应信息传播的方向

\(F_j^{n+1/2} = \begin{cases} a(t^n, x_{j+1/2}) U_{j+1}^n & \text{if } a(t^n, x_{j+1/2}) \le 0, \\ a(t^n, x_{j+1/2}) U_j^n & \text{if } a(t^n, x_{j+1/2}) \ge 0, \end{cases} \quad [3.19]\)

### 引理 3.4.

上风格式 (3.19) 在 CFL 条件 \(||a||_\infty \frac{\Delta t}{\Delta x} \le 1/2\) 下保持正性：如果对所有 \(j\) 有 \(u_j^n \ge 0\)，则对所有 \(n,j\) 有 \(u_j^n \ge 0\)。

### 证明。

由于线性性质，只需证明当 \(u_{j-1}^n, u_j^n, u_{j+1}^n\) 为正时，\(u_j^{n+1}\) 保持正。我们设 \(a_{j+1/2}^n = a(t^n, x_{j+1/2})\)。我们回顾记号

\([a]_+ = \max(a,0) = \frac{a+|a|}{2}, \quad [a]_- = \min(a,0) = \frac{a-|a|}{2},\)

使得 \(a = [a]_+ + [a]_-\) 且 \(|a| = [a]_+ - [a]_-\)。格式表示为

\(u_j^{n+1} = u_j^n - \frac{\Delta t}{h_j} \left( [a_{j+1/2}^n]_+ u_j^n + [a_{j+1/2}^n]_- u_{j+1}^n - [a_{j-1/2}^n]_+ u_{j-1}^n - [a_{j-1/2}^n]_- u_j^n \right)\)
\(= u_j^n \left( 1 - \frac{\Delta t}{h_j} [a_{j+1/2}^n]_+ + \frac{\Delta t}{h_j} [a_{j-1/2}^n]_- \right) - \frac{\Delta t}{h_j} [a_{j+1/2}^n]_- u_{j+1}^n + \frac{\Delta t}{h_j} [a_{j-1/2}^n]_+ u_{j-1}^n.\)

涉及 \(u_{j-1}^n\) 和 \(u_{j+1}^n\) 的项贡献为正。此外，我们有

\(0 \le [a_{j+1/2}^n]_+ + [a_{j-1/2}^n]_- \le 2 ||a||_\infty.\)

因此，CFL 约束确保

\(\left( 1 - \frac{\Delta t}{h_j} [a_{j+1/2}^n]_+ + \frac{\Delta t}{h_j} [a_{j-1/2}^n]_- \right) \ge 0,\)

这从而意味着 \(u_j^{n+1} \ge 0\)。

### 注释 3.4.

证明表明，在速度 \(a\) 符号恒定的特定情况下，上风格式在 CFL \(||a||_\infty \frac{\Delta t}{\Delta x} \le 1\) 下是 \(L^\infty\)-稳定的。在这种情况下，我们实际上表明如果对所有 \(j\) 有 \(m \le u_j^n \le M\)，则对所有 \(n,j\) 有 \(m \le u_j^n \le M\)，这与连续问题的情况相同。当 \(a\) 的符号是变化时，保证正性保持的条件略为严格。

## 3.2.4. 恒速线性输运：FD 和 FV 格式的分析

在本节中，我们描述速度 \(a(t, x) = c \in \mathbb{R}\) 为常数的特殊情况。因此 [3.13] 的解简单为

\(u(t, x) = u_{\text{init}}(x - ct)\).

当然，由于解已显式知晓，该问题的数值模拟本身兴趣不大。然而，对这一简单情况的详细分析以及数值解与精确解的直接比较揭示了一些指导原则，这些原则将支配更复杂问题的数值方法设计。

从有限差分角度看，未知值 \(\hat{u}_j^n\) 被解释为 \(u(n\Delta t, x_j)\) 的近似。起初，使用带有空间变量中心离散的欧拉格式似乎相当自然：

\(\frac{\hat{u}_j^{n+1} - \hat{u}_j^n}{\Delta t} = -c \frac{\hat{u}_{j+1}^n - \hat{u}_{j-1}^n}{x_{j+1} - x_{j-1}}.\) [3.20]

在此背景下，FD-上风格式采用如下形式

\(\frac{\hat{u}_j^{n+1} - \hat{u}_j^n}{\Delta t} = \left\{ \begin{array}{ll} -c \frac{\hat{u}_j^n - \hat{u}_{j-1}^n}{h_{j-1/2}} & \text{if } c > 0, \\ -c \frac{\hat{u}_{j+1}^n - \hat{u}_j^n}{h_{j+1/2}} & \text{if } c < 0. \end{array} \right.\) [3.21]

我们将注意到与 FV-上风格式的区别，后者使用相同的公式，但其中 \(h_j = x_{j+1/2} - x_{j-1/2}\) 取代了 \(h_{j+1/2} = x_{j+1} - x_j\)（参见 [3.12]）。然而，在网格大小恒定的均匀网格情况下，两种格式一致。这些有限差分格式分析的第一个要素在于一致性概念，它推广了引理 3.1 中引入的定义。

### 定义 3.3.

我们说一个格式

\(u_j^{n+1} = \Phi(\Delta t, u_{j-k}^n, \dots, u_{j+k}^n, h_{j-k+1/2}, \dots, h_{j+k+1/2})\)

与方程 (E) 一致（在有限差分意义下），如果给定 (E) 的正则解 \(u: (t, x) \mapsto u(t, x)\)，则由以下定义的序列

\(e_j^n = \frac{u(t^{n+1}, x_j) - \Phi(\Delta t, u(t^n, x_{j-k}), \dots, u(t^n, x_{j+k}), h_{j-k+1/2}, \dots, h_{j+k+1/2})}{\Delta t}\)

