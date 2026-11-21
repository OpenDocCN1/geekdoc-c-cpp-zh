
满足

```
\(\lim_{\Delta t, h \to 0} \sup_{0 \le r \le T} \sup_j |e_j^r| = 0.\)
```

### 注释 3.5
我们以同样的方式定义 \(L^p\) 范数中的一致性概念，即将 \(\sup_j |e_j^r|\) 替换为 \(\sum_j h_j |e_j^r|^p\)。

在以下内容中，我们应当注意，即将进行的一致性分析利用了问题的精确解 \(u\) 的正则性（我们并不总是知道它）。因此，中心格式看起来很有吸引力，因为在均匀网格上，它在空间上是二阶一致，在时间上是一阶一致。确实，令 \(h_{j+1/2} = x_{j+1} - x_j\)，我们得到

```
\(\begin{aligned} e_j^n &= \frac{u(t^{n+1}, x_j) - u(t^n, x_j)}{\Delta t} + c \frac{1}{x_{j+1} - x_{j-1}} (u(t^n, x_{j+1}) - u(t^n, x_{j-1})) \\ &= \frac{1}{\Delta t} \left( \partial_t u(t^n, x_j) \Delta t + \partial_{tt}^2 u(t^n, x_j) \frac{\Delta t^2}{2} \right) \\ &+ c \frac{1}{x_{j+1} - x_{j-1}} \left( \partial_x u(t^n, x_j) (h_{j+1/2} + h_{j-1/2}) \right. \\ &\left. + \partial_{xx}^2 u(t^n, x_j) \frac{h_{j+1/2}^2 - h_{j-1/2}^2}{2} + \partial_{xxx}^2 u(t^n, x_j) \frac{h_{j+1/2}^3 + h_{j-1/2}^3}{6} \right) + R_j^n \quad [3.22] \\ &= \partial_{tt}^2 u(t^n, x_j) \frac{\Delta t}{2} + c \partial_{xx}^2 u(t^n, x_j) \frac{h_{j+1/2}^2 - h_{j-1/2}^2}{2(h_{j+1/2} + h_{j-1/2})} \\ &+ c \partial_{xxx}^2 u(t^n, x_j) \frac{h_{j+1/2}^3 + h_{j-1/2}^3}{6(h_{j+1/2} + h_{j-1/2})} + R_j^n \end{aligned}\)
```

其中最后一项可以通过利用 \(u\) 的正则性来估计：例如，我们有

```
\(|R_j^n| \le c \| \partial_{xxxx}^4 u \|_\infty h^3 + \| \partial_{ttt}^3 u \|_\infty \Delta t^2.\)
```

当网格均匀时 \(h_{j+1/2} - h_{j-1/2} = 0\)，在这种情况下，我们由此推断

```
\(\text{for the centered scheme [3.20] } \sup_j |e_j^n| \le C(h^2 + \Delta t).\)
```

我们对迎风格式进行类似分析，例如，当 \( c > 0 \) 时

```
\(\begin{aligned} c_j^n &= \frac{u(t^{n+1}, x_j) - u(t^n, x_j)}{\Delta t} + c \frac{1}{x_j - x_{j-1}} (u(t^n, x_j) - u(t^n, x_{j-1})) \\ &= \frac{1}{\Delta t} \left( \partial_t u(t^n, x_j) \Delta t + \partial_{tt}^2 u(t^n, x_j) \frac{\Delta t^2}{2} \right) \\ &+ c \frac{1}{h_{j-1/2}} \left( \partial_x u(t^n, x_j) h_{j-1/2} + \partial_{xx}^2 u(t^n, x_j) \frac{h_{j-1/2}^2}{2} \right) + R_j^n \\ &= \partial_{tt}^2 u(t^n, x_j) \frac{\Delta t}{2} + c \partial_{xx}^2 u(t^n, x_j) \frac{h_{j-1/2}}{2} + R_j^n. \end{aligned}\)
[3.23]
```

我们由此推断出一致性一阶的以下估计：

迎风格式 [3.21] \(\sup_j |e_j^n| \le C(h + \Delta t)\)。

在这些估计中，常数 \( C \) 取决于 \( u \) 在 \( C^k \) 中的范数，其中 \( k \) 为合适的值。然而，中心格式受到稳定性缺陷的阻碍，这在模拟中立即显现出来。

## 定理 3.5
中心格式 [3.20] 既不是 \( L^\infty \)-稳定，也不是 \( L^2 \)-稳定。

### 证明
我们只考虑网格尺寸恒定 \( h_j = h \) 的情况，并研究周期边界条件的情况。我们使用与热方程相同的推理来定义 \( L^2 \) 稳定性：索引 \( j \) 描述 \(\{0, ..., J\}\)，格式通过周期性关系得到补充。由格式定义的序列 \( u_j^n \) 然后与定义在 \([0, 2\pi[\) 上的函数序列相关联，由

```
\(x \mapsto u^n(x) = \sum_{j=0}^J u_j^n \mathbf{1}_{jh \le x < (j+1)h}(x)\)
```

给出，并且我们通过 \( 2\pi \)-周期性将其扩展到 \(\mathbb{R}\)。我们使用 \( L^2_\# \) 表示函数集 \( g : \mathbb{R} \to \mathbb{R} \)，这些函数是 \( 2\pi \)-周期的，并且满足

```
\(\|g\|_{L^2_\#}^2 = \int_0^{2\pi} |g(y)|^2 dy < \infty.\)
```

\( L^2 \)-稳定性意味着对于所有 \( n \in \mathbb{N} \)，我们有

```
\(\|u^n\|_{L^2_\#}^2 \le \|u^0\|_{L^2_\#}^2.\)
```

对于格式 [3.20]，我们有

```
\( 2\pi \widehat{u^{n+1}}(k) = \sum_{j=0}^J \widehat{u}_j^{n+1} e^{-i(j+1/2)kh} \frac{2\sin(kh/2)}{k} \\
= \sum_{j=0}^J \left( \widehat{u}_j^n - \frac{c\Delta t}{2h}(\widehat{u}_{j+1}^n - \widehat{u}_{j-1}^n) \right) e^{-i(j+1/2)kh} \frac{2\sin(kh/2)}{k} \\
= \sum_{j=0}^J \widehat{u}_j^n \left( 1 - c\frac{\Delta t}{2h}(e^{-ikh} - e^{ikh}) \right) e^{-i(j+1/2)kh} \frac{2\sin(kh/2)}{k} \\
= \sum_{j=0}^J \widehat{u}_j^n \left( 1 - 2ic\frac{\Delta t}{2h}\sin(kh) \right) e^{-i(j+1/2)kh} \frac{2\sin(kh/2)}{k}.\)
```

这个计算得出放大因子

\( M(k) = \left( 1 - ic\frac{\Delta t}{h}\sin(kh) \right). \)

其模满足

\( |M(k)| = 1 + c^2 \frac{\Delta t^2}{h^2} \sin^2(kh) \ge 1. \)

因此，该格式在 \( L^2 \) 范数中总是不稳定。在 \( L^\infty \) 范数中，只需观察到，对于初始数据为在节点 \( j_0 \) 处从 1 跳变到 0 的阶跃函数，该格式从第一个时间步开始产生严格大于 1 的值。实际上，我们发现 \( u_{j_0}^n = u_{j_0}^0 - \frac{\Delta t}{2\Delta x}(u_{j_0+1}^n - u_{j_0-1}^n) = 1 - \frac{\Delta t}{2\Delta x}(0-1) = 1 + \frac{\Delta t}{2\Delta x} > 1 \)。图 3.12 说明了这种稳定性缺陷如何显现出来。

## 定理 3.6
在步长 \( h > 0 \) 的均匀网格上，迎风格式 (3.21) 在条件 \( |c|\Delta t/h \le 1 \) 下是 \( L^\infty \)-稳定和 \( L^2 \)-稳定的。

### 证明
格式 [3.21] 的放大因子表示为

\(\text{for } c > 0, \quad M(k) = 1 + 2ic\frac{\Delta t}{h}e^{ikh/2}\sin(kh/2) \\
= 1 - 2c\frac{\Delta t}{h}\sin^2(kh/2) + 2ic\frac{\Delta t}{h}\cos(kh/2)\sin(kh/2),\)

\(\text{for } c < 0, \quad M(k) = 1 - 2i|c|\frac{\Delta t}{h}e^{-ikh/2}\sin(kh/2) \\
= 1 - 2|c|\frac{\Delta t}{h}\sin^2(kh/2) - 2i|c|\frac{\Delta t}{h}\cos(kh/2)\sin(kh/2),\)

由此可得

```
|M(k)|^2 = 1 + 4c^2 \frac{\Delta t^2}{h^2} \sin^4(kh/2)
-4|c|\frac{\Delta t}{h} \sin^2(kh/2) + 4c^2 \frac{\Delta t^2}{h^2} \sin^2(kh/2)(1 - \sin^2(kh/2))
= 1 + 4|c|\frac{\Delta t}{h} \sin^2(kh/2) (|c|\frac{\Delta t}{h} - 1).
```

因此 CFL 条件确保了 $|M(k)| \le 1$。

$L^\infty$ 稳定性源于以下事实：当满足 CFL 条件时，迭代 \(\bar{u}_j^{n+1}\) 表示为 \(u_j^n, \bar{u}_{j-1}^n, \bar{u}_{j+1}^n\) 的凸组合。（如果网格是准均匀但不均匀，则 \(L^\infty\)-稳定性的条件变为 \(\frac{|c|\Delta t}{h} \le 1\)。）

作为这些性质的结果，我们可以建立恒定速度线性输运的迎风格式的收敛性。

## 定理 3.7
设 \(u_{init} \in C_c^2([0, 2\pi])\)。设 \(u\) 为 [3.13] 的相关解，具有恒定速度 \(a(t,x) = c\)。最后，设 \(0 < T < \infty\)。那么，由 (3.21) 定义的序列 \(\bar{u}_j^n\)，对于满足条件 \(\frac{|c|\Delta t}{h} \le 1\) 的准均匀网格族，满足

```
\max_{0 \le n \le T} \sup_j |\bar{u}_j^n - u(t^n, x_j)| \le C T h
```

其中 \(C\) 取决于 \(\|u\|_{C^2}\)。

### 证明
设 \(e_j^n = \bar{u}_j^n - u(t^n, x_j)\)。我们只处理 \(c > 0\) 的情况，负速度的情况证明相同。我们从递推关系

```
\frac{1}{\Delta t} (e_j^{n+1} - e_j^n) + \frac{c}{h_{j-1/2}} (e_j^n - e_{j-1}^n) = -e_j^{n+1}
```

推导出

```
|e_j^{n+1}| \le |e_j^n| \left( 1 - \frac{c \Delta t}{h_{j-1/2}} \right) + \frac{c \Delta t}{h_{j-1/2}} |e_{j-1}^n| + \Delta t |e_j^{n+1}| \le \sup_k |e_k^n| + C \Delta t h.
```

为了得到这个不等式，我们同时使用了 CFL 条件和一致性估计。因此，通过递推论证得出上述断言。

中心格式的一致性分析 [3.22] 揭示了不稳定性的起源，并提供了如何补救的思路。确实，我们可以将 [3.22] 重写为以下方式：

```
e_j^n = \frac{u(t^{n+1}, x_j) - u(t^n, x_j)}{\Delta t} - c \frac{1}{2h} (u(t^n, x_j + h) - u(t^n, x_j - h))
= \left( \partial_t u + c \partial_x u + \frac{\Delta t}{2} \partial_{tt}^2 u \right)(t^n, x_j) + \tilde{R}_j^n(\Delta t, h)
= \left( \partial_t u + c \partial_x u + c^2 \frac{\Delta t}{2} \partial_{xx}^2 u \right)(t^n, x_j) + \tilde{R}_j^n(\Delta t, h)
```

因为 \(\partial_t u = -c \partial_x u\)，因此 \(\partial_{tt}^2 u = -c \partial_x \partial_t u = c^2 \partial_{xx}^2 u\)。在此背景下，剩余项被评估为 \(|\tilde{R}_j^n(\Delta t, h)| \le C(\Delta t^2 + h^2)\)，其中 \(C\) 取决于 \(u\) 在 \(C^4\) 中的范数。这表明格式 [3.20] 定义了 PDE 的二阶时间和空间一致近似

```
\partial_t v + c \partial_x v + c^2 \frac{\Delta t}{2} \partial_{xx}^2 v = 0.
```

这是一个“反扩散”方程，本质上是不稳定的²。对于迎风格式，同样的分析导致

```
e_j^n = \left( \partial_t u + c \partial_x u + \frac{\Delta t}{2} \partial_{tt}^2 u \right)(t^n, x_j) + \tilde{R}_j^n(\Delta t, h)
\stackrel{\partial_t u = -c \partial_x u}{=} \left( \partial_t u + c \partial_x u + \frac{c}{2} (c \Delta t - h) \partial_{xx}^2 u \right)(t^n, x_j) + \tilde{R}_j^n(\Delta t, h).
```

在 CFL 条件下，系数 \(\delta \triangleq \frac{c}{2}(h - c \Delta t)\) 确实为正，该格式与扩散方程在时间和空间上是二阶一致的

```
\partial_t v + c \partial_x v - \delta \partial_{xx}^2 v = 0.
```

在这种论证类型中，我们可以考虑引入一个人工扩散项（在此背景下，我们谈论的是“人工粘度”），以补偿格式 [3.20] 的反扩散特性。我们假设条件 \(|c|\Delta t/h < 1\) 得到满足。我们因此选择 \(\epsilon > 0\) 取决于离散参数，使得 \(c^2 \frac{\Delta t}{2} = (c \Delta t/h) \frac{h^2}{2 \Delta t} \le \frac{h^2}{2 \Delta t} \ge \epsilon\)，并且我们得到修正方程

```
\partial_t \tilde{v} + c \partial_x \tilde{v} - \left( \epsilon - c^2 \frac{\Delta t}{2} \right) \partial_{xx}^2 \tilde{v} = 0.
```

2 我们可以通过检查满足 \(\partial_t \hat{v}(t, \xi) = (ic\xi + k\xi^2)\hat{v}(t, \xi)\) 的解的傅里叶变换 \(\hat{v}\) 来使自己信服，其中 \(k = c^2 \frac{\Delta t}{2}\)。由此可得 \(\hat{v}(t, \xi) = \exp((ic\xi + k\xi^2)t)\hat{v}(0, \xi)\)。由于 \(k > 0\)，我们由此推断 \(\|\hat{v}(t, \cdot)\|_{L^2} = \|v(t, \cdot)\|_{L^2} \to \infty\) 当 \(t \to \infty\) 时，具有指数级快速增长。

