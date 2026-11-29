

## 7. 有界向量场

**证明。** 将 $f := w_{i}$ 和 $v := e_{i}$ 代入等式 (7.5.2)，我们得到
$$ D_{i} w_{i}(\Omega)=\int_{\Omega} e_{i} \cdot d(D w_{i})=\int_{\partial \Omega}\left(T w_{i}\right)\left(e_{i} \cdot \nu_{\Omega}\right) d \mathscr{H}^{n-1} $$
其中 $i=1, \ldots, n$。对这些等式求和即可完成证明。 $\square$

**注 7.6.2.** 定理 7.5.3 及其推论适用于比 Lipschitz 域 [75, 定义 5.10.1] 更一般的集合。这类集合的最大族在 [1, 定义 3.20] 中被抽象定义；其元素被称为延拓域（extension domains）。

**注 7.6.3.** 设 $v \in L^{\infty}\left(\mathbb{R}^{n} ; \mathbb{R}^{n}\right)$ 是一个向量场，其分布散度是一个符号测度 $\mu$；具体而言，设 $v$ 满足
$$ \int_{\mathbb{R}^{n}} \varphi \, d \mu=-\int_{\mathbb{R}^{n}} v \cdot D \varphi $$
对所有 $\varphi \in \mathcal{D}\left(\mathbb{R}^{n}\right)$ 成立。已经证明，对于任意有界集 $A \in \mathscr{B V}\left(\mathbb{R}^{n}\right)$，归一化条件为 $A=\mathrm{cl}_{*} A$，向量场 $v$ 有一个“迹” $T v$，它属于 $L^{\infty}\left(\partial_{*} A, \mathscr{H}^{n-1} ; \mathbb{R}^{n}\right)$ 并满足
$$ \mu(A)=\int_{\partial_{*} A}\left(T v\right) \cdot \nu_{A} d \mathscr{H}^{n-1} . $$
这个结果相对较新。它归功于 G.-Q. Chen、M. Torres 和 W.P. Ziemer [15, 16]，以及独立地归功于 M. Silhavy [74]，后者用不同的方法证明了它。

## 第 8 章

# 无界向量场

我们证明，对于在码维数大于 1 且上 Minkowski 内容有限的紧集上无界的容许向量场，散度定理仍然成立。向量场的增长必须与例外集的 Minkowski 内容成比例地受到控制。

## 8.1. Minkowski 内容

设 $E \subset \mathbb{R}^n$ 且 $t \geq 0$。$E$ 的 *t 维上 Minkowski 内容* 是扩展实数
$$\mathcal{M}^{*,t}(E):=\limsup_{r \to 0}\frac{[B(E,r)]}{r^{n-t}}.$$

一般地，函数 $\mathcal{M}^{*,t}:E\mapsto\mathcal{M}^{*,t}(E)$ 不是 $\mathbb{R}^n$ 上的测度；参见例 8.1.3。尽管如此，上 Minkowski 内容提供了关于 $\mathbb{R}^n$ 子集的有用信息。我们仅将其应用于紧集，因为 $\mathcal{M}^{*,t}(E) = \mathcal{M}^{*,t}(\operatorname{cl} E)$，且每当 $E$ 无界时 $\mathcal{M}^{*,t}(E) = \infty$。对于紧集 $K \subset \mathbb{R}^n$，我们有
$$\mathcal{M}^{*,0}(K) = \alpha(n)\mathcal{H}^{0}(K)\quad\text{且}\quad\mathcal{M}^{*,n}(K) = |K|;$$
若 $t > n$，则 $\mathcal{M}^{*,t}(K) = 0$。

**注 8.1.1.** 为了对某些特殊集实现等式 $\mathcal{H}^t(E) = \mathcal{M}^{*,t}(E)$，$\mathcal{M}^{*,t}(E)$ 的定义通常带有一个依赖于 $n$ 和 $t$ 的归一化常数；参见 [46, 第 5.5 节] 和 [33, 第 3.2.37 节]。对我们的目的而言，这是不必要的，因为我们只感兴趣于区分以下情况：
$$\mathcal{M}^{*,t} = 0,\quad 0 < \mathcal{M}^{*,t}(E) < \infty,\quad\mathcal{M}^{*,t}(E) = \infty.$$

**命题 8.1.2.** *对于每个紧集* $K \subset \mathbb{R}^n$ *和每个* $t \geq 0$，
$$\mathcal{H}^t(K) \leq 2^t\frac{\alpha(t)}{\alpha(n)}\mathcal{M}^{*,t}(K).$$

$^1$用“下极限”（lim inf）代替“上极限”（lim sup）定义了 *t 维下 Minkowski 内容* $\mathcal{M}^{*,t}(E)$ — 本书中未使用此概念。

**证明。** 只需假设 $K \neq \emptyset$ 且 $0 < t < n$ 即可。对于 $r > 0$，*覆盖数* $N(K,r)$ 是最小的 $p \in \mathbb{N}$，使得 $K$ 可以被 $p$ 个半径为 $r$ 的闭球覆盖；而*堆积数* $P(K,r)$ 是最大的 $q \in \mathbb{N}$，使得存在 $q$ 个互不相交的半径为 $r$ 的闭球，其中心位于 $K$ 中。

**断言。** $N(K,2r) \le P(K,r)$ 且 $P(K,r)\alpha(n)r^n \le |B(K,r)|$。

*断言的证明。* 设 $N := N(K,2r)$ 且 $P := P(K,r)$。如果 $N > P$，则存在互不相交的球 $B(x_i,r)$ 其中 $x_i \in K$，并且存在 $x \in K - \bigcup_{i=1}^P B(x_i,2r)$。因此球 $B(x_1,r),\dots,B(x_P,r),B(x,r)$ 是互不相交的，这与定义矛盾。由于 $\bigcup_{i=1}^P B(x_i,r) \subset B(K,r)$，第二个不等式得证。

选取 $\delta > 0$，并用 $N(K,2\delta)$ 个半径为 $2\delta$ 的闭球覆盖 $K$。利用上述断言，我们计算
$$N^t_{c\delta}(K) \le \alpha(t)N(K,2\delta) (2\delta)^t \le 2^t \frac{\alpha(t)}{\alpha(n)} \delta^{t-n} P(K,\delta)\alpha(n)\delta^n$$
$$\le 2^t \frac{\alpha(t)}{\alpha(n)} \cdot \frac{|B(K,\delta)|}{\delta^{n-t}},$$
令 $\delta \to 0$ 即得命题结论。

**例 8.1.3.** 设 $n=2$ 且 $0 < t < 2$。令 $x_0 := (0,0)$，对于 $j \in \mathbb{N}$，令 $x_j := (1/j,2)$ 且 $r_j := \frac{1}{2}|x_j - x_{j+1}|$。考虑紧集 $K := \{x_0, x_1, \dots\}$ 和 $K_I = [0, 1/2] \times \{0\}$。给定 $0 < r \le 1/4$，存在唯一的 $j \in \mathbb{N}$ 使得 $r_{j+1} < r \le r_j$。由于
$$\sum_{k=1}^{j} \frac{|B(x_k,r_{j+1})|}{(r_j)^{2-t}} \le \frac{|B(x_r)|}{r^{2-t}} \le \frac{|B(K_I,r)|}{(r_j)^{2-t}} + \sum_{k=1}^{j} \frac{|B(x_k,r_j)|}{(r_j)^{2-t}},$$
我们计算得到 $0 < \mathcal{M}^{1/2}(K) < \infty$，且
$$\mathcal{M}^{t,I}(K) = \lim_{r \to 0} \sup \frac{|B(K,r)|}{r^{2-t}} = \begin{cases} 0 & \text{若 } t \le 1/2. \\ \infty & \text{若 } t > 1/2. \end{cases}$$
注意对于 $j = 0,1,\dots$，有 $\mathcal{M}^{t,I}(\{x_j\}) = 0$，且 $\mathcal{H}^t(K) = 0$。

**例 8.1.4.** 设 $I \subset \mathbb{R}^n$ 是一个单位长度的闭线段。由于上 Minkowski 体积在旋转和平移下是不变量，我们可以假设
$$I = \{(0,\dots,0,t) \in \mathbb{R}^n : 0 \le t \le 1\}.$$
设 $I_0$ 和 $I_1$ 是 $I$ 中互不相交的闭子线段，长度均为 $1/3$，使得 $I - (I_0 \cup I_1)$ 是一个开线段，必然位于 $I$ 的中间且长度为 $1/3$。对于 $k \in \mathbb{N}$，递归定义互不相交的闭线段 $I_{i_1\cdots i_k}$，$i_j = 0,1$，每个长度为 $3^{-k}$，使得 $I_{i_1\cdots i_{k+1}} \subset I_{i_1\cdots i_k}$ 且
$$I_{i_1\cdots i_k} - (I_{i_1\cdots i_k 0} \cup I_{i_1\cdots i_k 1})$$

![](img/36b4c32b0578ddea9d7da17b31ad6c87_195_0.png)

是一个开线段，必然位于 $I_{i_1 \dots i_k}$ 的中间且长度为 $3^{-k-1}$。$I$ 中的康托尔三元不连续体 [62, 第 2.44 节] 是交集 $D = \bigcap_{k=1}^{\infty} D_k$，其中
$D_k := \bigcup \{ I_{i_1 \dots i_k} : i_j = 0, 1, j = 1, \dots, k \}$.

此外，记 $I_{i_1 \dots i_k}^*$ 为包含 $I_{i_1 \dots i_k}$ 在中间的长度为 $3 \cdot 3^{-k}$ 的闭线段，并设
$D_k^* := \bigcup \{ I_{i_1 \dots i_k}^* : i_j = 0, 1, j = 1, \dots, k \}.$

对于 $E \subset I$ 和 $r > 0$，设 $C(E, r) := \pi_n([B_0, r]) \times E$。给定 $0 < r < 1/3$，找到 $k \in \mathbb{N}$ 使得 $3^{-k-1} \le r < 3^{-k}$。包含关系
$C(D_{k+1}, 3^{-k-1}) \subset B(D, r) \subset B(D_k, r) \subset C(D_k^*, 3^{-k})$

蕴含
$\frac{|C(D_{k+1}, 3^{-k-1})|}{(3^{-k})^{n-t}} \le \frac{|B(D, r)|}{r^{n-t}} \le \frac{|C(D_k^*, 3^{-k})|}{(3^{-k-1})^{n-t}}.$

通过直接计算，
$|C(D_{k+1}, 3^{-k-1})| = 2^{k+1} \cdot 3^{-k-1} \cdot (3^{-k-1})^{n-1} \alpha(n-1)$，
$|C(D_k^*, 3^{-k})| \le 2^k \cdot (3 \cdot 3^{-k}) \cdot (3^{-k})^{n-1} \alpha(n-1).$

现在令 $t := \log 2 / \log 3$。由于 $3^t = 2$，我们得到
$\frac{2}{3^n} \alpha(n-1) \le \frac{|B(D, r)|}{r^{n-t}} \le \frac{3^{n+1}}{2} \alpha(n-1).$

由于此不等式对所有 $0 < r \le 1/3$ 成立，
$\frac{2}{3^n} \alpha(n-1) \le \mathcal{M}^{n,t}(D) \le \frac{3^{n+1}}{2} \alpha(n-1).$

我们注意到，当 $t = \log 2 / \log 3$ 时，$\mathcal{H}^t(D) = \alpha(t)/2^t$。仅涉及 $\mathcal{H}^t$ 定义的这个等式的证明见 [30, 定理 1.14]。

**命题 8.1.5.** *若 $K \subset \mathbb{R}^n$ 是紧集，则对于 $L^1$ 几乎处处 $r > 0$，$B(K, r)$ 属于 $\mathbf{BV}_c(\mathbb{R}^n)$，且*
$\lim_{r \to 0} \inf \frac{|B(K, r)|}{r^{n-1-t}} \le (n-t) \mathcal{M}^{n,t}(K)$
其中 $0 \le t \le n-1$。

**证明。** 选取 $r > 0$，并注意到函数
$f : x \mapsto \min \{ r, \text{dist}(x, K) \} : \mathbb{R}^n \to [0, r]$

