
答。

(i) 不。事实上，只需考虑以下 lsc 函数 \( f : \mathbb{R} \to \mathbb{R} \)：

```
\( f(x) \stackrel{\text{def}}{=} \begin{cases} 0, & x \in \mathbb{R} \setminus \{0\} \\ -1, & x = 0 \end{cases} \)
```

其平方是 usc 但不是 lsc：

```
\( f(x)^2 \stackrel{\text{def}}{=} \begin{cases} 0, & x \in \mathbb{R} \setminus \{0\} \\ 1, & x = 0. \end{cases} \)
```

按定义，函数 \( f \) 在开集 \( \mathbb{R} \setminus \{0\} \) 上是常数；因此它在那里是连续的。在 \( x = 0 \) 处，对于所有 \( h < f(0) = -1 \)，我们有对于所有 \( x \in \mathbb{R} \)，\( h < -1 \le f(x) \)。选取邻域 \( V(0) = \mathbb{R} \)，\( f \) 在 0 处是 lsc。以类似方式，\( f(x)^2 \) 在开集 \( \mathbb{R} \setminus \{0\} \) 上是连续的。然而，它在 0 处不是 lsc，因为对于 \( h = 1/2 > -1 = f(0)^2 \)，我们有对于所有 \( x \neq 0 \)，\( h = 1/2 \neq 0 = f(x) \)。

(ii) 是的。要证明这一点，在每一点 \( x \in \mathbb{R}^n \) 和对于所有 \( k > e^{-f(x)} \)，存在 \( x \) 的一个邻域 \( V(x) \)，使得对于所有 \( y \in V(x) \)，\( k > e^{-f(y)} \)。由于函数 log 是严格单调递增的，且 \( k > e^{-f(x)} > 0 \)，我们得到 \( \log k > -f(x) \) 或 \( -\log k < f(x) \)。由于 \( f \) 在 \( x \) 处是 lsc，存在 \( x \) 的一个邻域 \( V(x) \)，使得

```
\( \forall y \in V(x), \quad -\log k < f(y). \)
```

如上所述，\( \log k > -f(y) \)，并且，由于指数函数 \( t \mapsto e^t : \mathbb{R} \to \mathbb{R} \) 是严格单调递增的，顺便提一下，我们得到

```
\( \forall y \in V(x), \quad k = e^{\log k} > e^{-f(x)} \)
```

并且，按定义，\( e^{-f(x)} \) 在 x 处是 usc。

(iii) 定义 \( F(x) = e^{-f(x)} \) 并注意 \( F(x) > 0 \)。在每一点 \( a \in \mathbb{R}^n \)，

```
\( \forall k \text{ such that } k > F(a) \implies \log k > \log F(a) = -f(a), \)
```

因为 log 函数是严格递增的。由于 \( -f \) 是 usc，存在一个邻域 \( V(a) \)，使得

```
\( \forall x \in V(a), \quad \log k > \log F(x) = -f(x) \implies k > F(x), \)
```

因为指数函数 \( x \mapsto e^x \) 也是严格递增的。因此，\( F \) 在 \( a \) 处是 usc。

(iv) 按定义，函数 \( F \) 在 \( \mathbb{R} \setminus \{0\} \) 上是 lsc。由于 \( F(0) = f(0) \)，它在 \( x = 0 \) 处是 lsc 当且仅当 \( f(0) \le 0 \)。

## Exercise 10.7

考虑函数

```
\( f(x) = |x|^{17} - x + 3x^2, \quad x \in \mathbb{R}. \)
```

- (i) 在 \( \mathbb{R} \) 中是否存在 \( f \) 的极小点？如果是，请提供证明的要素。

- (ii) 假设 \( f \) 在 \( \mathbb{R} \) 上有极小点，证明它们是正的或零的（\( x \ge 0 \)）。

答。(i) \( f \) 在 \( \mathbb{R} \) 上的极小点的存在。首先，\( f \) 是连续的：

| 条件 | 表达式 |
| :--- | :--- |
| \( x < 0 \) | \( f(x) = \text{多项式之和} \) |
| \( x > 0 \) | \( f(x) = \text{多项式之和} \) |
| 当 \( x = 0 \) 时 | \( \lim_{x \to 0^+} f(x) = 0 = f(0) = 0 = \lim_{x \to 0^-} f(x) \) |

其次，\( \mathbb{R} \) 是闭集。最后，\( f \) 在无穷处具有增长性质：

\( \frac{f(x)}{|x|} = \frac{|x|^{17} - x + 3x^2}{|x|} \ge |x|^{16} - 1 + 3|x| \to +\infty \text{ 当 } |x| \to +\infty \)。

因此，\( f \) 具有有界下截集。根据第 2 章定理 5.3(i)，

\( \exists a \in \mathbb{R} \text{ 使得 } f(a) = \inf_{x \in \mathbb{R}} f(x) \)。

- (ii) 极小点 \( x^* \) 满足 \( x^* \ge 0 \)。如果 \( x^* < 0 \)，则

\( f(x^*) = |x^*|^{17} - x^* + 3|x^*|^2 = |x^*|^{17} + |x^*| + 3|x^*|^2 > 0 \)。

但 \( f(0) = 0 \)，这与 \( f \) 在 \( x = x^* \) 处的极小性矛盾。由于全局极小点确实存在，我们必然有 \( x^* \ge 0 \)。

另一种证明。对于每个 \( x < 0 \)，

\( f(-x) = |-x|^{17} - (-x) + 3(-x)^2 = |x|^{17} + x + 3x^2 = f(x) + 2x < f(x) \)。

对于每个点 \( x < 0 \)，关联点 \( -x > 0 \)，使得 \( f(-x) < f(x) \)。因此，没有一点 \( x < 0 \) 可以是全局极小点，必然有 \( x^* \ge 0 \)。\(\square\)

## Exercise 10.8

设 \( A \) 是一个 \( n \times n \) 矩阵，\( b \) 是 \( \mathbb{R}^n \) 中的一个向量。定义函数

\( f(x) \stackrel{\text{def}}{=} \frac{1}{2} A x \cdot x + b \cdot x, \quad x \in \mathbb{R}^n \)。

- (i) 给出 \( A \) 和 \( b \) 的必要且充分条件，使得 \( f \) 在 \( \mathbb{R}^n \) 上是凸的。

- (ii) 给出 \( A \) 和 \( b \) 的必要且充分条件，使得 \( f \) 在 \( \mathbb{R}^n \) 上有唯一的极小点。

- (iii) 给出 \( A \) 和 \( b \) 的必要且充分条件，使得 \( f \) 在 \( \mathbb{R}^n \) 上有极小点。

- (iv) 与以下矩阵 \( A \) 和向量 \( b \) 关联的函数 \( f \) 是否在 \( \mathbb{R}^2 \) 上是凸的：
  - \( A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, b = \begin{bmatrix} -2 \\ 1 \end{bmatrix} \text{ 和 } A = \begin{bmatrix} 2 & 4 \\ 4 & 1 \end{bmatrix}, b = \begin{bmatrix} -1 \\ 1 \end{bmatrix} \)？

答。首先注意，矩阵 \( A \) 可以被其对称化矩阵 \( (A + A^\top)/2 \) 替换而不改变函数 \( f \)。因此，为了证明的目的，可以假设 \( A \) 是对称的。

(i) 按定义，\( f \) 是凸的，当且仅当对于所有 \(\lambda \in [0, 1]\) 和所有 \( x, y \in \mathbb{R}^n \)，

\(f(\lambda x + (1-\lambda)y) - \lambda f(x) - (1-\lambda)f(y) \le 0.\)

由于项 \( b \cdot x \) 关于变量 \( x \) 是线性的，它消失了，\( f \) 上的条件等价于 \( A \) 上的以下条件：

\(f(\lambda x + (1-\lambda)y) - \lambda f(x) - (1-\lambda)f(y)\)
\(= A(\lambda x + (1-\lambda)y) \cdot (\lambda x + (1-\lambda)y) - \lambda(Ax) \cdot x - (1-\lambda)(Ay) \cdot y\)
\(= (\lambda^2 - \lambda)Ax \cdot x + [(1-\lambda)^2 - (1-\lambda)]Ay \cdot y + 2\lambda(1-\lambda)Ax \cdot y\)
\(= -\lambda(1-\lambda)[Ax \cdot x + Ay \cdot y - 2Ax \cdot y]\)
\(= -\lambda(1-\lambda)A(x-y) \cdot (x-y) \le 0.\)

由于不等式

\(-\lambda(1-\lambda)A(x-y) \cdot (x-y) \le 0\)

必须对所有 \(\lambda \in [0, 1]\) 和所有 \( x, y \in \mathbb{R}^n \) 成立。取 \(\lambda = 1/2\) 和 \( y = 0 \)，我们得到

\(\forall x \in \mathbb{R}^n, \quad Ax \cdot x \ge 0\)

且 \( A \ge 0 \) 是半正定的。线性项 \( b \cdot x \) 上没有条件。反之，如果 \( A \ge 0 \) 是半正定的，那么，根据前面的计算，

\(f(\lambda x + (1-\lambda)y) - \lambda f(x) - (1-\lambda)f(y) = -\lambda(1-\lambda)A(x-y) \cdot (x-y) \le 0\)

且 \( f \) 是凸的。

(ii) 如果存在唯一极小点 \(\hat{x}\)，那么

\(\forall x \neq \hat{x}, \quad 0 < f(x) - f(\hat{x})\)
\(= \frac{1}{2} [Ax \cdot x - A\hat{x} \cdot \hat{x}] + b \cdot (x - \hat{x})\)
\(= A \frac{x + \hat{x}}{2} \cdot (x - \hat{x}) + b \cdot (x - \hat{x}).\)

关联与 \( h \neq 0 \) 的点 \( x = \hat{x} \pm 2h \neq \hat{x} \)：

\(0 < A(\hat{x} + h) \cdot (+2h) + b \cdot (+2h) = 2Ah \cdot h + 2 [A\hat{x} \cdot h + b \cdot h]\)
\(0 < A(\hat{x} - h) \cdot (-2h) + b \cdot (-2h) = 2Ah \cdot h - 2 [A\hat{x} \cdot h + b \cdot h].\)

将两个不等式相加，我们得到

\(\forall h \neq 0, \quad Ah \cdot h > 0\)

且 \( A \) 是正定的。反之，\( f \) 是连续的，因为它是多项式，\( \mathbb{R}^n \) 是闭集。此外，\( f \) 在无穷处具有增长性质，因为根据第 2 章引理 5.1，存在 \( \alpha > 0 \) 使得 \( Ax \cdot x \ge \alpha \|x\|^2 \)：

\(\frac{f(x)}{\|x\|} \ge \frac{\alpha}{2} \|x\| - \|b\| \to \infty \text{ 当 } \|x\| \to \infty.\)

因此，根据第 2 章定理 5.3(i)，存在极小点。至于唯一性，只需观察根据部分 (i)，\( f \) 不仅是凸的，而且是严格凸的，因为根据前面的计算，对于所有 \( \lambda \in ]0, 1[\) 和 \( x \neq y \)，

\( f(\lambda x + (1-\lambda)y) - \lambda f(x) - (1-\lambda)f(y) = -\lambda(1-\lambda)A(x-y) \cdot (x-y) < 0. \)

- (iii) 如果存在极小点 \( \hat{x} \)，那么

\(\forall x, \quad 0 \le f(x) - f(\hat{x}) = A \frac{x + \hat{x}}{2} \cdot (x - \hat{x}) + b \cdot (x - \hat{x}).\)

关联与 \( h \in \mathbb{R}^n \) 的点 \( x = \hat{x} \pm 2h \)。

\(\begin{aligned} 0 &\le 2Ah \cdot h + 2(A\hat{x} + b) \cdot h \\ 0 &\le 2Ah \cdot h - 2(A\hat{x} + b) \cdot h \end{aligned}\)

将两个不等式相加，我们得到

\(\forall h, \quad Ah \cdot h \ge 0\)

且 \( A \) 是半正定的。再次使用 \( x = \hat{x} \pm 2h \) 和 \( t > 0 \)，将两个表达式除以 \( 2t \)：

\(\begin{aligned} 0 &< A(\hat{x} + th) \cdot (+h) + b \cdot (+h) \\ 0 &< A(\hat{x} - th) \cdot (-h) + b \cdot (-h) \end{aligned}\)

当 \( t \) 趋于 0 时，

\(\forall h \in \mathbb{R}^n, \quad 0 \le \pm (A\hat{x} + b) \cdot h \implies A\hat{x} + b = 0.\)

反之，假设 \( A \ge 0 \) 且存在 \( \hat{x} \) 使得 \( A\hat{x} + b = 0 \)。根据部分 (ii) 的计算，对于所有 \( x \)，

\(\begin{aligned} f(x) - f(\hat{x}) &= A \frac{x + \hat{x}}{2} \cdot (x - \hat{x}) + b \cdot (x - \hat{x}) \\ &= (A\hat{x} + b) \cdot (x - \hat{x}) + \frac{1}{2} A(x - \hat{x}) \cdot (x - \hat{x}) \ge 0 \end{aligned}\)

且 \( \hat{x} \) 是 \( f \) 的一个极小点。

- (iv) 为了证明 \( f \) 的凸性，使用 \( A \) 的对称化矩阵：

\( A = \begin{bmatrix} 3 & 1 \\ -1 & 2 \end{bmatrix}, \quad \frac{A + A^T}{2} = \begin{bmatrix} 3 & 0 \\ 0 & 2 \end{bmatrix} > 0. \)
