

且

d^2 f(x; v; w) = \left( \frac{1}{2} [A + A^\top] w \right) \cdot v.

黑森矩阵为

Hf(x) = \frac{1}{2} [A + A^\top].

因此，根据第3章第3.11定理的推论1，f在 R^n 上也是 C^{(2)} 类。

由于函数 f 是 C^{(2)}，我们可以使用第3章第2.6定理。由于 Hf 是常数矩阵，对于所有 x, y \in R^n，

f(y) = f(x) + \nabla f(x) \cdot (y - x) + \frac{1}{4} [A + A^\top] \cdot (y - x).

由此得出

f(y) - f(x) - \nabla f(x) \cdot (y - x) = \frac{1}{4} [A + A^\top] (y - x) \cdot (y - x).

根据第3章第4.1(ii)定理，

- f \text{ 是凸的} \iff \forall x, y \in \mathbb{R}^n, f(y) - f(x) - \nabla f(x) \cdot (y - x) \ge 0
- \iff \forall x, y \in \mathbb{R}^n, [A + A^\top] (y - x) \cdot (y - x) \ge 0
- \iff \forall y \in \mathbb{R}^n, [A + A^\top] y \cdot y \ge 0
- \iff [A + A^\top] \ge 0.

- (iii) 根据第3章第4.2(ii)定理，当且仅当对于所有 x \neq y，f 是严格凸的，

f(y) - f(x) - \nabla f(x) \cdot (y - x) > 0.

根据(ii)部分末尾的计算，这等价于 [A + A^\top] > 0.

- (iv) 检查 f 的凸性只需考虑 A + A^\top：

A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, \quad \frac{A + A^\top}{2} = \begin{bmatrix} 3 & 0 \\ 0 & 2 \end{bmatrix} > 0 \Rightarrow f \text{ 凸}.

对于第二个矩阵

A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, \quad \frac{A + A^\top}{2} = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}.

相关的双线性形式为

\frac{A + A^\top}{2} v \cdot v = 2v_1^2 + 8v_1v_2 + v_2^2 = (v_2 + 4v_1)^2 - 16v_1^2 + 2v_1^2 = (v_2 + 4v_1)^2 - 14v_1^2.

因此，当 v_2 + 4v_1 = 0 且 v_1 \neq 0 时，\frac{A + A^\top}{2} \ngeq 0（只需取 v_1 = 1 和 v_2 = -4 即可）。所以，相关函数 f 不是凸的。

## 练习 7.3

设 \( f(x) = |x|^n \)，其中 \( x \in \mathbb{R} \)，\( n \ge 1 \) 为整数。

- (i) 确定 \( f \) 在 \( \mathbb{R} \) 上可导的 \( n \) 的取值。

- (ii) 若存在，给出 \( f \) 在 \( x=0 \) 处的方向导数作为 \( n \ge 1 \) 的函数。否则，给出半微分。

- (iii) 确定 \( f \) 在 \( \mathbb{R} \) 上凸的 \( n \ge 1 \) 的取值。

答。(i) 函数 \( f \) 在 \( ]0, \infty[ \) 上是 \( C^{(\infty)} \) 类，即无限可导，且

\(\forall x > 0, f(x) = x^n, \frac{df}{dx}(x) = nx^{n-1}.\)

同样，\( f \) 在 \( ]-\infty, 0[ \) 上是 \( C^{(\infty)} \) 类，且

\(\forall x < 0, f(x) = (-x)^n, \frac{df}{dx}(x) = -n(-x)^{n-1}.\)

在 \( x=0 \) 处可能出现问题：确实商

\( q(t) = \frac{f(tv) - f(0)}{t} = \frac{|tv|^n}{t} = (\text{sign } t)|t|^{n-1}|v|^n. \)

对于 \( n \ge 2 \),

\(\lim_{t \to 0} q(t) = 0, \text{ 且 } v \mapsto df(0; v) = 0\)

是线性的，且 \( f \) 在 0 处是 Gateaux 可导的。对于 \( n=1 \)，差商的极限不存在，因为当 \( t \) 以正值或负值趋向 0 时，它趋向不同的值：

\(\lim_{t \to 0, t > 0} q(t) = |v|, \lim_{t \to 0, t < 0} q(t) = -|v|.\)

因此，对于 \( n=1 \)，\( f \) 在 0 处不是 Gateaux 可导的，更不用说 Fréchet 可导了。

由于在一维空间中导数和 Gateaux 微分重合，\( f \) 对于 \( n \ge 2 \) 在 \( \mathbb{R} \) 上处处可导，且

\(\frac{df}{dx}(x) = nx|x|^{n-2}, \forall x \in \mathbb{R}.\)

(ii) 根据部分 (i)，对于 \( n \ge 2 \)，对所有 \( x \in \mathbb{R} \),

\(\frac{df}{dx}(x) = \left\{ \begin{array}{ll} nx^{n-1}, & x \ge 0 \\ -n(-x)^{n-1}, & x < 0 \end{array} \right. = nx|x|^{n-2}.\)

对于 \( n=1 \)，在 \( x=0 \) 处的半微分为

\( df(0; v) = \lim_{t \to 0, t > 0} \frac{f(tv) - f(0)}{t} = \lim_{t \to 0, t > 0} \frac{|tv|}{t} = |v| \)

和

$df(x; v) = \begin{cases} \frac{x}{|x|}v, & \text{if } x \neq 0 \\ |v|, & \text{if } x = 0. \end{cases}$

(iii) 对于 \(n=1\)，\(f(x) = |x|\)。由于 \(f\) 在 0 处不可导，使用凸函数的定义：

\(\forall x, y \in \mathbb{R}, \forall \lambda \in [0, 1], \quad |\lambda x + (1 - \lambda)y| \leq |\lambda x| + |(1 - \lambda)y| = \lambda|x| + (1 - \lambda)|y|.\)

对于 \(n=2\),

\(f(x) = x^2, \quad \frac{df}{dx}(x) = 2x \text{ 且 } \frac{d^2f}{dx^2}(x) = 2 > 0,\)

\(f\) 是 \(C^{(2)}\) 类且二阶导数为正。因此，它是凸的。对于 \(n \geq 3\)，我们有

\(x > 0, \qquad \frac{d^2f}{dx^2}(x) = n(n-1)x^{n-2}\)
\(x < 0, \qquad \frac{d^2f}{dx^2}(x) = n(n-1)(-x)^{n-2}.\)

在 \(x=0\) 处，对于 \(t > 0\),

\(\frac{df(0 + tw; v) - df(0; v)}{t} = \frac{n tw |tw|^{n-2}}{t} = |t|^{n-2} n w |w|^{n-2} \to 0\)

且 \((v, w) \mapsto d^2f(0; v; w) = 0\) 确实是双线性的且 \(d^2f/dx^2(0) = 0\)。因此，

\(\forall n \geq 3, \forall x \in \mathbb{R}, \quad \frac{d^2f}{dx^2}(x) = n(n-1)|x|^{n-2} \geq 0\)

并且，根据前面的论证，该公式对 \(n=2\) 也成立。对于 \(n \geq 2\)，函数 \(f\) 在 \(\mathbb{R}\) 上是 \(C^{(2)}\) 类，且由于二阶导数为正，\(f\) 在 \(\mathbb{R}\) 上是凸的。该计算可以通过观察 \(f\) 的导数 \(f'(x) = nx|x|^{n-2}\) 是两个半可导函数的乘积：\(nx\) 和 \(|x|^{n-2}\) 来进行。确实

\(df'(x; v) = nv|x|^{n-2} + nx \begin{cases} (n-2)x^{n-3}v, & x > 0 \\ 0, & x = 0 \\ -(n-2)(-x)^{n-3}v, & x < 0 \end{cases}\)
\(= nv|x|^{n-2} + n(n-2) \begin{cases} x^{n-2}v, & x > 0 \\ 0, & x = 0 \\ -(-x)^{n-2}v, & x < 0 \end{cases}\)
\(= nv|x|^{n-2} + n(n-2)|x|^{n-2}v = n(n-1)|x|^{n-2}v\)

并且，由于它对 \(v\) 是线性的，\(f'\) 是 Gâteaux 可导的，二阶导数存在，且 \(f''(x) = n(n-1)|x|^{n-2} \geq 0\)。

## 练习 7.4

给定整数 \( n \ge 1 \)，定义函数 \( f : \mathbb{R}^n \to \mathbb{R} \):

\( f(x) \stackrel{\text{def}}{=} \sum_{i=1}^n |x_i|. \) (2.4)

- (i) 证明函数 \( f \) 在 \( \mathbb{R}^n \) 上是凸的且 Lipschitz 连续，并给出其半微分 \( df(x; v) \) 的表达式。

- (ii) 对于 \( n = 2 \)，计算点 \( x = (1, 1), (0, 1), (1, 0), (0, 0) \) 处的 \( df(x; v) \)，作为 \( v = (v_1, v_2) \) 的函数。在哪些情况下 \( f \) 是 Gateaux 可导的？

答：(i) 函数 \( f \) 是 \( n \) 个函数 \( f_i(x) = |x_i| \) 的和。因此，只需证明每个函数 \( f_i \) 在 \( \mathbb{R}^n \) 上是凸的且 Lipschitz 连续，并且其半微分存在，因为有限和保持这三个性质。对于绝对值，

\( ||y_1| - |x_1|| \le |y_1 - x_1| \le \left\{ \sum_{i=1}^n |y_i - x_i|^2 \right\}^{1/2} = \|y - x\| \)

且 \( f_i \) 在 \( \mathbb{R}^n \) 上是 Lipschitz 连续的；对于所有 \( \lambda \in [0, 1] \) 和 \( x, y \in \mathbb{R}^n \),

\( |(\lambda x + (1 - \lambda)y)_i| \le |\lambda x_i| + |(1 - \lambda)y_i| = \lambda |x_i| + (1 - \lambda)|y_i| \)

且 \( f_i \) 是凸的。对于半微分，考虑 \( t > 0 \)、\( x \) 和 \( v \) 的差商：

\( \frac{|x_i + tv_i| - |x_i|}{t} \to \begin{cases} \frac{x_i}{|x_i|} v_i, & \text{if } x_i \neq 0 \\ |v_i|, & \text{if } x_i = 0 \end{cases} \)
\( \Rightarrow df(x; v) = \sum_{i=1}^n \begin{cases} \frac{x_i}{|x_i|} v_i, & \text{if } x_i \neq 0 \\ |v_i|, & \text{if } x_i = 0. \end{cases} \)

- (ii) 对于 \( n = 2 \),

\( df(x; v) = \begin{cases} \frac{x_1}{|x_1|} v_1, & \text{if } x_1 \neq 0 \\ |v_1|, & \text{if } x_1 = 0 \end{cases} + \begin{cases} \frac{x_2}{|x_2|} v_2, & \text{if } x_2 \neq 0 \\ |v_2|, & \text{if } x_2 = 0. \end{cases} \)

特别是，

\( df((1, 1); (v_1, v_2)) = v_1 + v_2. \)
\( df((0, 1); (v_1, v_2)) = |v_1| + v_2. \)
\( df((1, 0); (v_1, v_2)) = v_1 + |v_2|. \)
\( df((0, 0); (v_1, v_2)) = |v_1| + |v_2|. \)

- (iii) 根据部分 (i)，\( f \) 在 \( x = (x_1, ..., x_n) \) 处是 Gateaux 可导的，当且仅当所有 \( i \) 的 \( x_i \neq 0 \)。

## 练习 7.5

证明函数 \( f(x) = \sin x + (1+x)^2 \) 在区间 \([0, 1]\) 上是凸的。

答。该函数在 \( \mathbb{R} \) 上是 \( C^2(\mathbb{R}) \) 类，且对于所有 \( x \in \mathbb{R} \),

```
\(\frac{df}{dx}(x) = \cos x + 2(1+x) \quad \frac{d^2f}{dx^2}(x) = -\sin x + 2 \ge 1.\)
```

因此，它在 \( \mathbb{R} \) 上是凸的，且其在 \([0, 1]\) 上的限制也是凸的。

## 第4章的3道练习

### 练习 9.1

证明第4章中的矩阵 (2.9) 是正定的。

答。目标函数是

```
\(J(\tilde{p}) \stackrel{\text{def}}{=} \frac{1}{2} \int_0^1 \left( \sum_{i=0}^n p_i \phi_i(x) - g(x) \right)^2 dx.\)
```

半微分是

```
\(dJ(\tilde{p}; \tilde{v}) = \int_0^1 \left( \sum_{i=0}^n p_i \phi_i(x) - g(x) \right) \left( \sum_{j=0}^n \phi_j(x) v_j \right) dx\)
```

二阶半微分是

```
\(A \tilde{w} \cdot \tilde{v} = d^2 J(\tilde{p}; \tilde{v}; \tilde{w}) = \int_0^1 \left( \sum_{i=0}^n w_i \phi_i(x) \right) \left( \sum_{j=0}^n v_j \phi_j(x) \right) dx.\)
```

容易验证

```
\(\nabla J(\tilde{p}) = A\tilde{p} - \tilde{g} \text{ 且 } H(\tilde{p}) = A,\)
```

其中矩阵 \( A \) 的维度为 \( n+1 \) 且为三对角矩阵（即，\( A \) 的元素在对角线及其两侧相邻对角线上非零）

```
\(A = \begin{bmatrix} a_{0,0} & a_{0,1} & 0 & 0 & \dots & 0 & 0 \\ a_{1,0} & a_{1,1} & a_{1,2} & 0 & \dots & 0 & 0 \\ 0 & a_{2,1} & a_{2,2} & a_{2,3} & \dots & 0 & 0 \\ 0 & \ddots & \ddots & \ddots & \ddots & \ddots & 0 \\ 0 & \ddots & \ddots & a_{n-1, n-2} & a_{n-1, n-1} & a_{n-1, n} & 0 \\ 0 & 0 & \dots & 0 & a_{n, n-1} & a_{n, n} \end{bmatrix} \quad \tilde{g} = \begin{bmatrix} \int_{x_0}^{x_1} g(x)\phi_0(x) dx \\ \vdots \\ \int_{x_{i-1}}^{x_{i+1}} g(x)\phi_i(x) dx \\ \vdots \\ \int_{x_{n-1}}^{x_n} g(x)\phi_n(x) dx \end{bmatrix}.\)
```

