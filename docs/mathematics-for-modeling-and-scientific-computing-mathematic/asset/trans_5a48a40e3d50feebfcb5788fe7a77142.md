

![](img/37e215dcb7e89ca3a6f4fef860ad1174_362_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_362_1.png)

这些概念由 R. Courant、K. Friedrichs 和 H. Lewy 在 1928 年提出 [COU 28]，在图 3.34–3.39 中得到说明，其中我们展示了满足和不满足条件 $c\Delta t \le \Delta x$ 时获得的数值结果。对于这些数值测试，$c = 3$ 且初始数据为

$g(x) = \sqrt{10} \exp(-10|x - 5|^2), h(x) = 0.$

我们在区间 $[0, 10]$ 上进行模拟，并为波方程补充齐次狄利克雷边界条件 $u(t, 0) = u(t, 10) = 0$。此处最终时间为 $T = 0.7$。特别是，这个时间足够短，使得集中在位置 $x = 5$ 处的核心初始信息与边界仅有可忽略的相互作用，所得解对应于在整个 $\mathbb{R}$ 上提出的问题的解。当稳定性条件不满足时，我们会看到寄生振荡出现，这些振荡随时间增长并迅速使数值解变得不连贯。

## 波方程的近似解

![](img/37e215dcb7e89ca3a6f4fef860ad1174_363_0.png)

图 3.34. 在稳定性约束下的波方程模拟 (cΔt/Δx = .9)。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

## 波方程的近似解与精确解

![](img/37e215dcb7e89ca3a6f4fef860ad1174_363_1.png)

图 3.35. 在稳定性约束下的波方程模拟 (cΔt/Δx = .9)。与最终时间 T = .7 处的精确解比较。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_364_0.png)

图 3.36. 在稳定性约束下的波方程模拟 (cΔt / Δx = .9)。理论光锥（实线）和数值光锥（叉号）的表示。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_364_1.png)

图 3.37. 超出稳定性约束的波方程模拟 (cΔt / Δx = 1.1)。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_365_0.png)

图 3.38. 超出稳定性约束的波方程模拟 (cΔt / Δx = 1.1)。与最终时间 T = .7 处的精确解比较。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

![](img/37e215dcb7e89ca3a6f4fef860ad1174_365_1.png)

图 3.39. 超出稳定性约束的波方程模拟 (cΔt / Δx = 1.1)。理论光锥（实线）和数值光锥（叉号）的表示。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

波方程的另一种方法是将其写成一个系统的形式

\(\partial_t u + c \partial_x v = 0, \quad \partial_t v + c \partial_x u = 0.\)

确实，对第一个方程求时间导数，对第二个方程求空间导数，我们得到 \(u\) 是 \((\partial_t^2 - c^2 \partial_x^2)u = 0\) 的解。我们令 \(U(t,x) = (u(t,x), v(t,x))\)，波方程因此呈现为一个守恒定律的线性系统

\(\partial_t U + W \partial_x U = 0, \quad W = \begin{pmatrix} 0 & c \\ c & 0 \end{pmatrix}.\)

我们注意到 \(U(t, \cdot)\) 的（空间）傅里叶变换满足

\(\partial_t \widehat{U}(t, \xi) + A(\xi) \widehat{U}(t, \xi) = 0, \quad A(\xi) = \begin{pmatrix} 0 & i c \xi \\ i c \xi & 0 \end{pmatrix}.\)

\(A(\xi)\) 的特征值为 \(\pm i c \xi\)，特征空间由 \((1, \pm 1)\) 张成。由于

\(P^{-1} A(\xi) P = \begin{pmatrix} i c \xi & 0 \\ 0 & -i c \xi \end{pmatrix}, \quad P = \begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix},\)

我们引入 \(V(t, \xi) = P \widehat{U}(t, \xi)\)，它满足对角系统

\(\partial_t V(t, \xi) = \begin{pmatrix} i c \xi & 0 \\ 0 & -i c \xi \end{pmatrix} V(t, \xi).\)

我们用 \(w_+(t,x)\) 和 \(w_-(t,x)\) 表示逆傅里叶变换 \(V(t, \xi)\) 的分量；它们因此是速度为 \(\pm c\) 的输运方程的解：

\(\partial_t w_\pm \pm c \partial_x w_\pm = 0\)

并且我们通过对向量 \((w_+(t,x), w_-(t,x))\) 应用 \(P^{-1}\) 来恢复 \(U(t,x)\)。我们因此得到 \(u = (w_+ + w_-)/2\) 和 \(v = (w_+ - w_-)/2\)，作为以速度 \(\pm c\) 传播的波的组合。以等价的方式，我们通过对角化矩阵 \(W\)，将 \((w_+, w_-)\) 的方程与 \(U = (u, v)\) 满足的方程联系起来。

这种方法激励设计一种基于由 $w_{\pm}$ 满足的输运方程在正/负速度上的迎风离散的方案。具体地，我们设

```
$w_{+j}^{n+1} = w_{+j}^n - \frac{c\Delta t}{\Delta x}(w_{+j}^n - w_{+j-1}^n),$

$w_{-j}^{n+1} = w_{-j}^n + \frac{c\Delta t}{\Delta x}(w_{-j+1}^n - w_{-j}^n).$
```

因此，对 $u, v$ 的相应方案采取如下形式

```
$u_j^{n+1} = (w_{+j}^{n+1} + w_{-j}^{n+1})/2$

$= u_j^n - \frac{c\Delta t}{2\Delta x}(v_{j+1}^n - v_{j-1}^n) + \frac{c\Delta t}{2\Delta x}(u_{j+1}^n - 2u_j^n + u_{j-1}^n)$

$v_j^{n+1} = (w_{+j}^{n+1} - w_{-j}^{n+1})/2$

$= v_j^n - \frac{c\Delta t}{2\Delta x}(u_{j+1}^n - u_{j-1}^n) + \frac{c\Delta t}{2\Delta x}(v_{j+1}^n - 2v_j^n + v_{j-1}^n).$
```

我们因此恢复了一种 Lax-Friedrichs 类型的方案，使用中心有限差分来近似空间导数 $\partial_x$，并加入阶数为 $\Delta x$ 的数值扩散。与有限差分方案的比较见于图 3.40：精确解和 FD 解几乎无法区分，但 Lax-Friedrichs 方案表现出更强的数值扩散（对极值的低估和解的展开）。

## 3.4. 非线性问题：守恒定律

### 3.4.1. 标量守恒定律

显然，带有常系数的线性输运方程的数值模拟本身兴趣有限，因为我们知道精确解！3.2.4 节中提出的讨论的动机正在于，一方面，我们对解有一个简单的显式表达式，以便构建可靠方法的直觉；另一方面，为数值方案的分析奠定理论基础并提供工具。我们可以将这一视角扩展到更相关的非线性情况。我们首先关注未知数 $u$ 为标量值函数的情况。

### 3.4.1.1. 分析要素

守恒定律解分析中得出的一个显著事实是，奇异性可能在有限时间内出现：即使初始数据无限光滑，解也可能在有限时间内变得不连续。这一现象与扩散方程所展示的情况正好相反。确实，我们看到对于热方程，尽管初始数据可以是不连续的，但解会瞬间变得 \( C^\infty \)。对于线性输运方程，正则性被保持：初始 \( C^\alpha \) 数据产生类 \( C^\alpha \) 的解。对于标量守恒定律，一般来说，\( C^\infty \) 数据会产生不连续解！显然，当解甚至不连续时，这一现象使得赋予方程以意义变得困难：我们必须在弱解框架内工作。同样重要的是，要强调与热方程的另一个根本区别。热方程以无限速度传播信息。确实，卷积关系表明，在所有点 \( x \) 和每个时刻，解都依赖于整个初始数据，与其支撑集无关。对于守恒定律，如同输运方程和波方程一样，信息以有限速度传播，在位置 \( x \) 和时间 \( t \) 处的解仅依赖于有限区域内的初始数据值。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_368_0.png)

图 3.40. 波方程模拟：Lax-Friedrichs 类型方案与有限差分方案的比较。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

我们可以尝试复制针对线性输运方程所持的论证，通过定义

```
$$\partial_t \rho + \partial_x f(\rho) = 0$$
```

