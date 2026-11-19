

那么 $f$ 在 $U$ 上属于 $C^{(2)}$ 类，

\(\forall y \in U, \forall v, w \in \mathbb{R}^n, d^2 f(y; v; w) = d^2 f(y; w; v), \quad \partial_j(\partial_i f(y)) = \partial_i(\partial_j f(y)), \quad (3.66)\)

且 Hessian 矩阵 $Hf(y)$ 是对称的。

定理 3.11 的证明。定义

\(C_{s,t} \stackrel{\text{def}}{=} f(x+sv+tw) - f(x+sv) - f(x+tw) + f(x).\)

我们给出 $C_{s,t}$ 的两种不同表达式。对于足够小的 $s>0$ 和 $t>0$，$x, x+sv, x+sv+tw$ 均在 $U$ 中。我们有

\(C_{s,t} = g(x+tw) - g(x), \quad \text{where} \quad g(z) \stackrel{\text{def}}{=} f(z+sv) - f(z).\)

根据泰勒定理（定理 2.6），利用一阶展开，存在 $\alpha_1 \in ]0, 1[$ 使得

\(C_{s,t} = dg(x + \alpha_1 tw; tw).\)

根据 $g$ 的定义，该恒等式可以改写为关于 $df$ 的函数：

\(C_{s,t} = df(x + \alpha_1 tw + sv; tw) - df(x + \alpha_1 tw; tw).\)

再次应用泰勒定理（定理 2.6）得到一个 $\alpha_2 \in ]0, 1[$：

\(C_{s,t} = d^2 f(x + \alpha_1 tw + \alpha_2 sv; tw, sv) = st \, d^2 f(x + \alpha_1 tw + \alpha_2 sv; w, v)\)

利用正齐次性。以类似方式，交换 $s$ 和 $t$ 的角色，我们得到

\(\exists \alpha_3, \alpha_4 \in ]0, 1[, \quad C_{s,t} = st \, d^2 f(x + \alpha_3 tw + \alpha_4 sv; v; w).\)

因此，

\(d^2 f(x + \alpha_1 tw + \alpha_2 sv; w, v) = d^2 f(x + \alpha_3 tw + \alpha_4 sv; v, w).\)

当 $s \to 0$ 且 $t \to 0$ 时，根据 $d^2 f$ 的连续性，我们得到 $d^2 f(x; w; v) = d^2 f(x; v; w).$

## 4 凸函数与半凸函数

回顾第 2 章第 7.1 和 7.4 定义：$\mathbb{R}^n$ 的凸子集 $U$ 以及在凸集 $U$ 上的凸函数和严格凸函数 $f : \mathbb{R}^n \to \overline{\mathbb{R}}$。

### 4.1 方向可微凸函数

**定理 4.1.** 设 $U \subset \mathbb{R}^n$ 是 $\mathbb{R}^n$ 的凸开子集，$f : \mathbb{R}^n \to \overline{\mathbb{R}}$ 在 $U$ 上方向可微$^{52}$。

$^{52}$ 按照定义 3.1(iii) 的意义，即对于所有 $v \in \mathbb{R}^n$，微分商的极限

\(\lim_{t \to 0} \frac{f(x+tv) - f(x)}{t}\)

当 $t \to 0$ 时存在。该条件等价于：对于所有 $v \in \mathbb{R}^n$，$df(x; v)$ 存在且 $df(x; -v) = -df(x; v)$。

- (i) $f$ 在 $U$ 上凸当且仅当

\(\forall x, y \in U, \quad f(y) \ge f(x) + df(x; y-x). \quad (4.1)\)

- (ii) 此外，若 $f$ 在 $U$ 上加托可微，则 $f$ 在 $U$ 上凸当且仅当

\(\forall x, y \in U, \quad f(y) \ge f(x) + \nabla f(x) \cdot (y-x). \quad (4.2)\)

证明。(i) ($\Rightarrow$) 对于所有 $\lambda \in ]0, 1[$，

\( f(\lambda y + (1-\lambda)x) \le \lambda f(y) + (1-\lambda)f(x) \)
\(\Rightarrow f(x + \lambda(y-x)) - f(x) \le \lambda(f(y) - f(x))$.

两边除以 $\lambda > 0$ 并令 $\lambda \to 0$，我们得到

\( df(x; y-x) \le f(y) - f(x) \).

($\Leftarrow$) 反之，对 $\lambda \in ]0, 1[$ 和 $x, y \in U$ 两次应用条件 (4.1)：

\( f(x) \ge f(x + \lambda(y-x)) + df(x + \lambda(y-x); -\lambda(y-x)) \)
\( f(y) \ge f(x + \lambda(y-x)) + df(x + \lambda(y-x); (1-\lambda)(y-x)) \).

将第一个不等式乘以 $1-\lambda$，第二个乘以 $\lambda$。相加它们。由于 $U$ 是凸集，$x + \lambda(y-x) \in U$，且根据齐次性，$df(x + \lambda(y-x); -(y-x)) = -df(x + \lambda(y-x); y-x)$。这得出

\( (1-\lambda)f(x) + \lambda f(y) \ge f(x + \lambda(y-x)) \)

以及 $f$ 在 $U$ 上的凸性。

(ii) 由于 $f$ 是加托可微的，其梯度存在且 $df(x; v) = \nabla f(x) \cdot v$。将其代入部分 (i) 的表达式中。

**定理 4.2.** 设 $U \subset \mathbb{R}^n$ 是 $\mathbb{R}^n$ 的凸开子集，$f : \mathbb{R}^n \to \mathbb{R}$ 在 $U$ 上方向可微。

- (i) $f$ 在 $U$ 上严格凸当且仅当

\(\forall x, y \in U, \quad x \neq y, \quad f(y) > f(x) + df(x; y-x). \quad (4.3)\)

- (ii) 此外，若 $f$ 在 $U$ 上加托可微，则 $f$ 在 $U$ 上严格凸当且仅当

\(\forall x, y \in U, \quad x \neq y, \quad f(y) > f(x) + \nabla f(x) \cdot (y-x). \quad (4.4)\)

证明。(i) 若 $f$ 在 $U$ 上严格凸，则由定理 4.1 得到 (4.1)。因此，对于 $U$ 中所有满足 $x \neq y$ 且 $t \in ]0, 1[$ 的 $x$ 和 $y$，

\( df(x; t(y-x)) \le f(x + t(y-x)) - f(x). \)

根据正齐次性，$tdf(x; y-x) = df(x; t(y-x))$。由于 $f$ 是严格凸的，$f(x + t(y-x)) - f(x) = f((1-t)x + ty) - f(x) < (1-t)f(x) + tf(y) - f(x) = t[f(y) - f(x)] \Rightarrow tdf(x; (y-x)) < t[f(y) - f(x)]$。

两边同时除以 $t$，我们得到 (4.3)。逆命题的证明与定理 4.1 相同，但需令 $\lambda \in ]0, 1[$ 且 $x \neq y$。

(ii) 由于 $f$ 是加托可微的，其梯度存在且 $df(x; v) = \nabla f(x) \cdot v$。代入部分 (i)。

对于下一个定理，回顾第 2 章的定义 5.3。

**定义 4.1.** 一个对称矩阵 $A$ 称为 *正定*（分别，*半正定*）如果 $\forall x \in \mathbb{R}^n, x \neq 0, (Ax) \cdot x > 0$（分别，$\forall x \in \mathbb{R}^n, (Ax) \cdot x \ge 0$）。

该性质将记作 $A > 0$（分别，$A \ge 0$）。

**定理 4.3.** 设 $U \subset \mathbb{R}^n$ 为开凸集，$f : \mathbb{R}^n \to \mathbb{R}$ 在 $U$ 上属于 $C^{(2)}$ 类。

- (i) $f$ 在 $U$ 上凸当且仅当对所有 $y \in U$ 有 $Hf(y) \ge 0$。
- (ii) 若存在 $x \in U$ 使得 $Hf(x) > 0$，则存在 $x$ 的一个凸邻域 $V(x)$，使得 $f$ 在 $V(x)$ 上严格凸。

**注 4.1.** 定理 4.3 部分 (ii) 的逆命题不成立。确实，考虑定义在 $\mathbb{R}$ 上的函数 $f(x) = x^4$。其二阶导数由 $f^{(2)}(x) = 12x^2$ 给出。在 $x = 0$ 处，$f$ 为零，即使 $f$ 在 $x = 0$ 的任何邻域上都是严格凸的。

定理 4.3 的证明。我们再次使用泰勒定理（定理 2.6）应用于函数 $g(t) = f(x + t(y-x))$。对于 $U$ 上的所有 $x, y$，存在 $\alpha \in ]0, 1[$ 使得 $f(y) = f(x) + \nabla f(x) \cdot (y-x) + \frac{1}{2} Hf(x + \alpha(y-x))(y-x) \cdot (y-x)$。

- (i) 若 $f$ 在 $U$ 上凸，由定理 4.1，$0 \le f(y) - f(x) - \nabla f(x) \cdot (y-x) = \frac{1}{2} Hf(x + \alpha(y-x))(y-x) \cdot (y-x)$。

但是，由于 $U$ 是开集，存在 $r > 0$ 使得 $B_r(x) \subset U$。因此，$Hf(x + rb)b \cdot b \ge 0, \forall b \in B_1(0)$。

由于 $f$ 属于 $C^{(2)}$ 类且 $\|rb\| < r$，当 $r \to 0$ 时，$Hf(x)b \cdot b \ge 0, \forall b \in B_1(0) \Rightarrow \forall v \in \mathbb{R}^n, Hf(x)v \cdot v \ge 0$ 且对所有 $x \in U$ 有 \( Hf(x) \ge 0 \)。反之，对于所有 $x, y \in U$，存在 \(\alpha \in ]0, 1[\) 使得
\( f(y) - f(x) - \nabla f(x) \cdot (y - x) = \frac{1}{2} Hf(x + \alpha(y - x))(y - x) \cdot (y - x) \ge 0 \)
因为 \( x + \alpha(y - x) \in U \) 且根据假设 \( Hf(x + \alpha(y - x)) \ge 0 \)。根据定理 4.1，函数 \( f \) 于是凸。

- (ii) 若对某些 $x \in U$ 有 $Hf(x) > 0$，则根据连续性，存在 $r > 0$ 使得
\( \overline{B_r(x)} \subset U \) 且 \(\forall y \in B_r(x), Hf(y) > 0\)。

现在在 \( B_r(x) \) 中使用泰勒定理（定理 2.6）。那么，对于所有 \( y, z \in B_r(x) \)，\( y \neq z \)，存在 \(\alpha \in ]0, 1[\) 使得
\( f(y) - f(z) - \nabla f(z) \cdot (y - z) = \frac{1}{2} Hf(z + \alpha(y - z))(y - z) \cdot (y - z) > 0 \)
因为 \( z + \alpha(y - z) \in B_r(x) \) 且根据假设 \( Hf(z + \alpha(y - z)) > 0 \)。因此，对于所有 \( y, z \in B_r(x) \)，\( y \neq z \)，
\( f(y) - f(z) - \nabla f(z) \cdot (y - z) > 0 \)
且根据定理 4.2，$f$ 在 \( B_r(x) \) 上严格凸。

## 4.2 凸函数的半可微性与连续性

凸函数是研究最多的函数族之一。一般来说，紧凸集 \( U \) 上的凸函数不一定连续，也不一定在 \( U \) 的所有点都有半微分，如图 3.9 所示，对应于示例 4.1 中的两个函数的图像。

![](img/5414775b3c1dab235750c9da1042cf00_135_0.png)

图 3.9. 示例 4.1 中在 \([0, 1]\) 上的两个凸函数 \( g_1 \) 和 \( g_2 \)。

### 示例 4.1.

考虑以下凸不连续函数 \( g_1 : [0, 2] \to \mathbb{R} \)：

\( g_1(x) \stackrel{\text{def}}{=} \begin{cases} 3/2, & \text{if } x = 0 \\ 1 - 1/x, & \text{if } 0 < x < 2 \\ 1, & \text{if } x = 2. \end{cases} \)

可以轻易验证 \( dg_1(0; 1) = -\infty \) 且 \( dg_1(2; -1) = -\infty \)。

