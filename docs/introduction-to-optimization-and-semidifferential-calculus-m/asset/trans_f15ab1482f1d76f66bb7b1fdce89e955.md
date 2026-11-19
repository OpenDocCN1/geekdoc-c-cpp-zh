

两个函数的和 f + g 不一定是下半连续凸，而对于对偶问题，

```
\sup_{x \in \mathbb{R}^n} [-g^*(x^*) - f^*(-x^*)] = - \inf_{x \in \mathbb{R}^n} [g^{**}(x) + f^{**}(-x)], \quad \text{lsc convex} \quad (9.45)
```

和 g^*(x*) + f^*(-x*) 是下半连续凸。因此，如果 g^* 和 f^* 易于计算，且原问题的最优值等于对偶问题的最优值，则原问题的下确界可以由两个下半连续凸函数之和的下确界得到。

Proof. (i) 从前面的讨论出发，但应用于 g** 而非 g，

```
\inf_{x \in \mathbb{R}^n} [g^{**}(x) + f^{**}(x)] \ge \sup_{x^* \in \mathbb{R}^n} [-g^*(x^*) - f^*(-x^*)],
```

因为 g* = (g**)*。而且，由于 g** <= g 且 f** <= f，

```
\inf_{x \in \mathbb{R}^n} (f + g)^{**}(x) = \inf_{x \in \mathbb{R}^n} [f(x) + g(x)] \ge \inf_{x \in \mathbb{R}^n} [g^{**}(x) + f^{**}(x)]. \quad (9.46)
```

(ii) 由于 g* = (g**)* 且 f* = (f**)*，由对 g** 和 f** 应用部分 (i) 得，

```
\sup_{x \in \mathbb{R}^n} [-g^*(x^*) - f^*(-x^*)] = \sup_{x^* \in \mathbb{R}^n} [-(g^{**})^*(x^*) - (f^{**})^*(-x^*)]
\le \inf_{x \in \mathbb{R}^n} [g^{**}(x) + f^{**}(x)].
```

当 (9.42) 中取等号时，将上述最后不等式与不等式 (9.46) 结合，可得恒等式 (9.43)。

由于 Fenchel-Legendre 变换不区分函数 g 及其下半连续凸化 g**，对偶问题最多只能给出以下下半连续凸问题的解：

```
\inf_{x \in \mathbb{R}^n} [g^{**}(x) + f^{**}(x)], \quad (9.47)
```

它如部分 (i) 所示介于原问题和对偶问题之间。当 (9.42) 中取等号时，它们全部相等。

例如，取 g = 0，此时若 x* = 0 则 g^*(x*) = 0，若 x* != 0 则 g^*(x*) = +infinity。这给出

```
-f^*(-x^*) - g^*(x^*) = \begin{cases} -f^*(0), & \text{if } x^* = 0 \\ -\infty, & \text{if } x^* \neq 0 \end{cases}
```

```
\Rightarrow \sup_{x^* \in \mathbb{R}^n} [-f^*(-x^*) - g^*(x^*)] = -f^*(0) = \inf_{x \in \mathbb{R}^n} f(x) = \inf_{x \in \mathbb{R}^n} [f(x) + g(x)],
```

因为，根据 f^* 的定义，inf_{x \in \mathbb{R}^n} f(x) = -f^*(0)。在这种情况下，对于 g = 0 且 g* 非恒等于零的函数，在 (9.41) 中取等号！恒等于零的函数无非就是 R^n 上的指示函数 I_{R^n}。

规律现在已清晰。给定 g = I_U，即非空闭凸集 U 的指示函数，以及在 U 上待最小化的目标函数 f : R^n -> R，我们有

```
\inf f(U) = \inf_{x \in \mathbb{R}^n} [f(x) + I_U(x)].
```

\( I_U \) 的 Fenchel–Legendre 变换是 \( U \) 的支持函数：

\(\sigma_U(x^*) \stackrel{\text{def}}{=} I_U^*(x^*) = \sup_{x \in \mathbb{R}^n} [x^* \cdot x - I_U(x)] = \sup_{x \in U} x^* \cdot x \quad (9.48)\)

\(\inf_{x \in \mathbb{R}^n} [f(x) + I_U(x)] \leq \sup_{x^* \in \mathbb{R}^n} [-f^*(-x^*) - \sigma_U(x^*)] = -\inf_{x^* \in \mathbb{R}^n} [f^*(-x^*) + \sigma_U(x^*)].\)

对形式为 \( f+g \) 的函数（其中 \( f \) 和 \( g \) 为关于下确界的适当凸函数）的系统研究导出了 Fenchel 对偶定理，该定理给出了 (9.42) 中取等号的充分条件。显然，要取等号，必须满足

\(\text{either } \dom f \cap \dom g \neq \varnothing \text{ or } \dom g^* \cap (-\dom f^*) \neq \varnothing \quad (9.49)\)

要取等号，因为 \(\dom f \cap \dom g = \varnothing\) 和 \(\dom g^* \cap (-\dom f^*) = \varnothing\) 蕴含

\(+\infty = \inf_{x \in \mathbb{R}^n} [f(x) + g(x)] > -\inf_{x^* \in \mathbb{R}^n} [g^*(x^*) + f^*(-x^*)] = -\infty.\)

但条件 (9.49) 可以加强以得到充分条件。

## **Theorem 9.8.** 设 \( f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 为定义域分别满足 \(\dom f \neq \varnothing\) 和 \(\dom g \neq \varnothing\) 的凸函数。则

\(\inf_{x \in \mathbb{R}^n} [f(x) + g(x)] = -\inf_{x^* \in \mathbb{R}^n} [g^*(x^*) + f^*(-x^*)] \quad (9.50)\)

当

- (a) 要么 \(\ri(\dom f) \cap \ri(\dom g) \neq \varnothing\)，
- (b) 或者 \( f \) 和 \( g \) 为下半连续且 \(\ri(\dom g^*) \cap \ri(-\dom f^*) \neq \varnothing\)，

其中 \(\ri\) 是 \(\mathbb{R}^n\) 子集 \( X \) 的相对内部。

因此，对于凸函数 \( g : \mathbb{R}^n \to \mathbb{R} \)（\(\dom f = \mathbb{R}^n\)）以及满足 \(\ri(\dom f) \neq \varnothing\) 的凸函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，条件 (a) 得到满足。例如，\( f \) 可以是 \(\mathbb{R}^n\) 非空凸子集 \( U \) 的指示函数。

通过引入函数 \(\gamma(x) = -f(-x)\)（其 \(\dom \gamma = \dom f\)，而非 \( f \)），可以得到一个更具对称性的公式，但代价是需要额外的定义：

\(\gamma_*(x^*) \stackrel{\text{def}}{=} \inf_{x \in \mathbb{R}^n} [x^* \cdot x - \gamma(x)] \quad (9.51)\)

切勿与 \(\gamma^*\) 混淆。容易验证

\(f^*(-x^*) = \sup_{x \in \mathbb{R}^n} [-x^* \cdot x - f(x)] = \sup_{x \in \mathbb{R}^n} [-x^* \cdot x + \gamma(x)] = -\inf_{x \in \mathbb{R}^n} [x^* \cdot x - \gamma(x)]\)

\(\Rightarrow \gamma_*(x^*) = -f^*(-x^*)\) 且 \(\dom \gamma_* = -\dom f^*\)。

在对 g 和 f = -gamma 的初始假设下，我们得到

```
\inf_{x \in \mathbb{R}^n} [g(x) - \gamma(x)] \ge \sup_{x^* \in \mathbb{R}^n} [\gamma_*(x^*) - g^*(x^*)] \quad (9.52)
```

然而，这既不增加问题的内容，也无助于求解。这更多是审美和形式主义的问题。

## 定理 9.9. 设 g : R^n -> R U {+infty} 为关于下确界的适当凸函数，gamma : R^n -> R U {-infty} 为关于上确界的适当凹函数。则

```
\inf_{x \in \mathbb{R}^n} [g(x) - \gamma(x)] = \sup_{x^* \in \mathbb{R}^n} [\gamma_*(x^*) - g^*(x^*)] = -\inf_{x^* \in \mathbb{R}^n} [g^*(x^*) - \gamma_*(x^*)] \quad (9.53)
```

当

- (a) 要么 ri(dom g) ∩ ri(dom gamma) ≠ ∅，
- (b) 或者 g 为下半连续，gamma 为上半连续，且 ri(dom g^*) ∩ ri(dom gamma_*) ≠ ∅，

其中 ri X 是 R^n 子集 X 的相对内部。

## 10 练习

### 练习 10.1.

设 f, g : R^n -> R U {+infty} 为在 R^n 点 a 处下半连续的两个函数。证明以下函数在 a 处下半连续：

- (i) (f+g)(x) 定义为 f(x) + g(x)；以及 (ii) 对任意 alpha >= 0，(alpha f)(x) 定义为 alpha f(x)。

### 练习 10.2.

给定 f : R^n -> R，证明 f 在 a 处连续当且仅当 f 在 a 处既下半连续又上半连续。

### 练习 10.3.

设 f : R^n -> R U {+infty} 和 g : R^n -> R U {+infty} 为在 a 处的两个下半连续函数。证明函数

```
(f \wedge g)(x) \stackrel{\text{def}}{=} \inf \{f(x), g(x)\}
```

在 a 处下半连续。

### 练习 10.4.

设 {f_alpha}_{alpha in A}，f_alpha : R^n -> R U {+infty}，为一族函数，其中索引集 A 可能为无限集。其上包络定义为

```
f(x) \stackrel{\text{def}}{=} \sup_{\alpha \in A} f_\alpha(x), \, x \in \mathbb{R}^n.
```

若对 A 中每个 alpha，f_alpha 在 R^n 的 x0 处下半连续，证明 f 在 x0 处下半连续。

### 练习 10.5.

考虑以下函数：

```
f(x) \stackrel{\text{def}}{=} \begin{cases} 0, & \text{if x is rational} \\ 1, & \text{if x is irrational.} \end{cases}
```

证明 \( f \) 在每个有理数点处下半连续但不上半连续；证明 \( f \) 在每个无理数点处上半连续但不下半连续。

### 练习 10.6.

考虑一个下半连续函数 \( f : \mathbb{R}^n \to \mathbb{R} \)。在以下每种情况下，证明或给出反例。

- (i) 函数 \( f(x)^2 \) 在 \( \mathbb{R}^n \) 上是否下半连续？
- (ii) 函数 \( e^{f(x)} \) 在 \( \mathbb{R}^n \) 上是否下半连续？
- (iii) 函数 \( e^{-f(x)} \) 在 \( \mathbb{R}^n \) 上是否上半连续？
- (iv) 函数（此处 \( n=1 \)）
  \( F(x) \stackrel{\text{def}}{=} \begin{cases} f(x), & \text{if } x \ge 0 \\ 0, & \text{if } x < 0 \end{cases} \)
  在 \( \mathbb{R} \) 上是否下半连续？

### 练习 10.7.

考虑函数

\( f(x) = |x|^{17} - x + 3x^2, \quad x \in \mathbb{R} \).

- (i) \( f \) 在 \( \mathbb{R} \) 上是否存在极小点？若存在，请提供证明的要素。
- (ii) 假设 \( f \) 在 \( \mathbb{R} \) 上存在极小点，证明它们为正或零（\( x \ge 0 \)）。

### 练习 10.8.

设 \( A \) 为一个 \( n \times n \) 矩阵，\( b \) 为 \( \mathbb{R}^n \) 中的向量。定义函数

\( f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x, \quad x \in \mathbb{R}^n \).

- (i) 给出 \( A \) 和 \( b \) 的必要充分条件，使得 \( f \) 在 \( \mathbb{R}^n \) 上凸。
- (ii) 给出 \( A \) 和 \( b \) 的必要充分条件，使得 \( f \) 在 \( \mathbb{R}^n \) 上有唯一极小点。
- (iii) 给出 \( A \) 和 \( b \) 的必要充分条件，使得 \( f \) 在 \( \mathbb{R}^n \) 上有极小点。
- (iv) 与以下矩阵 \( A \) 和向量 \( b \) 关联的函数 \( f \) 是否在 \( \mathbb{R}^2 \) 上凸：
  \( A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, b = \begin{bmatrix} -2 \\ 1 \end{bmatrix} \quad \text{和} \quad A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, b = \begin{bmatrix} -1 \\ 1 \end{bmatrix}? \)

