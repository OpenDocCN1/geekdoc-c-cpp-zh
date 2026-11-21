

这意味着 \(\lambda = \frac{b+e}{e \cdot e}\) 且 \(Ax = b - \frac{b \cdot e}{e \cdot e} e\)：该等式右边与 \(e\) 正交。

图 2.30 显示了使用此方法求解以下问题的结果

\(-\frac{d^2}{dx^2}u = e^x - \int_0^1 e^y dy, \quad \frac{d}{dx}u(0) = \frac{d}{dx}u(1) = 0.\)

解为

\(u_{exact}(x) = (e-1)\frac{x^2}{2} + x - e^x + \left(\frac{5}{6}(e-1) - \frac{1}{2}\right).\)

我们发现只有 1 阶精度。要达到 2 阶，有必要在一定程度上修改算法。一方面，我们修改了边界项的处理方式，参见注 2.3。另一方面，此讨论依赖于通过矩形法对 [0, 1] 上积分的近似，因此仅为 1 阶。有必要将乘以 \(e\) 的操作替换为对应于梯形法近似的运算（参见附录 2）。这些处理使我们能够实现 2 阶近似（参见图 2.31）。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_240_0.png)

**图 2.30.** 诺伊曼问题模拟：1 阶方法

## 2.9. 绳索上的电荷分布

我们考虑一根两端固定的紧绳。在静止状态下，绳索处于水平位置，但若向其施加电荷，它会发生变形。若绳索上的张力过大，该电荷可能导致其在固定点处断裂。因此，我们探讨如何最佳地分布电荷，以使张力的影响最小。将要讨论的模型可视为多种工程和材料力学问题的简化版本。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_241_0.png)

**图 2.31.** 诺伊曼问题模拟：2 阶方法。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

绳索被描述为一维介质，对于每个横坐标 \(x \in [0, 1]\)，我们关联相对于平衡位置的位移 \(u(x) \in \mathbb{R}\)。由于绳索两端固定，故有 \(u(0) = 0 = u(1)\)。电荷由单位长度密度 \(x \mapsto f(x)\) 表示。绳索的力学性质由刚度系数 \(x \mapsto k(x) > 0\) 描述，该系数可以是变量（我们将看到这些变化在最优电荷分布中所起的作用）。我们考虑点 \(x\) 和 \(x + dx\) 之间的绳索元素。该元素在静止时的长度仅为 \(dx\)。一旦带电，根据勾股定理（参见图 2.32），该元素的长度接近

\(\sqrt{(u(x+dx)-u(x))^2 + (x+dx-x)^2}\)。与绳索伸长对应的能量与长度增加量成正比：

\(\mathcal{E} = k(x) \left( \sqrt{(u(x+dx)-u(x))^2 + dx^2} - dx \right)\)。

我们假设函数 \(x \mapsto u(x)\) 足够规则，可以使用展开式 \(u(x+dx) - u(x) = \frac{\partial}{\partial x} u(x) dx + dx \epsilon(dx)\)，其中 \(\lim_{h \to 0} \epsilon(h) = 0\)。于是，我们有

\(\mathcal{E} = k(x) \left( \sqrt{\left( \frac{\partial}{\partial x} u(x) + \epsilon(dx) \right)^2 dx^2 + dx^2} - dx \right)\)，

由于我们考虑的是无穷小元素 \(0 < dx \ll 1\)，可以用近似表达式替换 \(\mathcal{E}\)

\(\widetilde{\mathcal{E}} = k(x) \left( \sqrt{\left( \frac{\partial}{\partial x} u(x) \right)^2 + 1} - 1 \right) dx\)。

此外，势能是外力在该位移上所做功的相反数，其表达式为

\(-f(x)u(x) dx\)。

注意，由于 \(f\) 是单位长度的力密度，该量具有“力\(\times\)长度”乘积的量纲，即质量 \(\times \frac{\text{长度}}{\text{时间}^2}\)，这正是能量的量纲。总能量通过对所有无穷小元素求和得到，因此我们写出

\(\mathcal{E}_{\text{Tot}}(u) = \int_0^1 \left\{ k(x) \left( \sqrt{\left( \frac{\partial}{\partial x} u(x) \right)^2 + 1} - 1 \right) - f(x)u(x) \right\} dx\)。

接下来，通过假设位移 \(u\) 及其导数很小，进一步简化表达式。我们采用展开式 \(\sqrt{1+y} = 1 + \frac{1}{2}y + \eta y(y)\)，其中 \(\lim_{y \to 0} \eta(y) = 0\)。最后，在此背景下，我们关注泛函

\(\widetilde{\mathcal{E}}_{\text{Tot}}(u) = \frac{1}{2} \int_0^1 k(x) \left( \frac{\partial}{\partial x} u(x) \right)^2 dx - \int_0^1 f(x)u(x) dx\)。

在电荷 \(f\) 作用下绳索的平衡位置定义为函数 \(x \mapsto u(x)\)，该函数满足边界条件 \(u(0) = 0\) 和 \(u(1) = 0\)，并使 \(\widetilde{\mathcal{E}}_{\text{Tot}}\) 最小。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_243_0.png)

**图 2.32.** 绳索伸长

我们假设数据 $f$ 是连续函数，或 $L^2([0, 1])$ 的一个元素。我们注意到 $\mathscr{E}_{\text{Tot}}(u)$ 对所有 $u \in H_0^1([0, 1])$ 均有定义，这是一个考虑狄利克雷条件的函数空间。更准确地说，我们可以重写

$\mathscr{E}_{\text{Tot}}(u) = \frac{1}{2} a(u, u) - \ell(u)$

其中 $a$ 是在 $H_0^1([0, 1]) \times H_0^1([0, 1])$ 上定义的对称双线性形式，由

$a(u, v) = \int_0^1 k(x) \frac{\partial}{\partial x} u(x) \frac{\partial}{\partial x} v(x) \, \mathrm{d}x$

给出，而 $\ell$ 是在 $H_0^1([0, 1])$ 上定义的线性形式，由

$\ell(u) = \int_0^1 f(x) u(x) \, \mathrm{d}x\)。

命题 2.8.– 函数 $u$ 在 $H_0^1([0, 1])$ 上使 $\mathscr{E}_{\text{Tot}}$ 最小化，当且仅当

\(\text{对所有 } v \in H_0^1([0, 1])，\text{ 有 } a(u, v) = \ell(v).\) [2.36]

证明.– 首先假设 $u$ 使 $\mathscr{E}_{\text{Tot}}$ 最小化。那么，对所有 $h \in H_0^1([0, 1])$ 和所有 $t > 0$，有

\(\mathscr{E}_{\text{Tot}}(u + th) \ge \mathscr{E}_{\text{Tot}}(u).\)

现在，通过展开 $a(u+th)$ 并利用 $a(u, h) = a(h, u)$ 这一事实，我们观察到

\(\mathscr{E}_{\text{Tot}}(u+th) = \mathscr{E}_{\text{Tot}}(u) + t(a(u,h) - \ell(h)) + \frac{t^2}{2}a(h,h).\)

由于 \(\mathscr{E}_{\text{Tot}}(u+th) \ge \mathscr{E}_{\text{Tot}}(u)\)，可得

\(t(a(u,h) - \ell(h)) + \frac{t^2}{2}a(h,h) \ge 0.\)

两边除以 $t > 0$ 并令 $t$ 趋于 $0$，得到 $a(u, h) - \ell(h) \ge 0$。由于该关系对所有 $h \in H_0^1([0, 1])$ 成立，我们可以对 $H_0^1([0, 1])$ 的所有元素 $v$ 分别取 $h = v$ 和 $h = -v$；由此得出 $u$ 满足 (2.36)。

反之，若 $u$ 满足 [2.36]，则得到

\(\mathscr{E}_{\text{Tot}}(u+v) = \mathscr{E}_{\text{Tot}}(u) + \underbrace{a(u,v) - \ell(v)}_{=0} + \underbrace{\frac{1}{2}a(v,v)}_{\ge 0} \ge \mathscr{E}_{\text{Tot}}(u).\)

双线性形式 $a$ 在 $H_0^1([0, 1]) \times H_0^1([0, 1])$ 上是连续的，因为柯西-施瓦茨不等式使得可以估算 \(|a(u,v)| \le \|u\|_\infty \|\partial_x u\|_{L^2} \|\partial_x v\|_{L^2}\)。此外，令 \(\kappa = \min_{x \in [0,1]} k(x) > 0\)，可得 \(a(u,u) \ge \kappa \|\partial_x u\|_{L^2}^2\)。根据庞加莱不等式，\(u \mapsto \|\partial_x u\|_{L^2}^2\) 在 \(H_0^1([0, 1])\) 上定义了一个范数，该范数与 \(H^1\) 上的通常范数等价；因此形式 $a$ 是强制的。拉克斯-米尔格拉姆定理保证了 (2.36) 在 \(u \in H_0^1([0, 1])\) 上存在唯一解，因此它是最小化问题的解。我们得出结论，(2.36) 正是边值问题

\(-\frac{\partial}{\partial x}(k(x)\frac{\partial}{\partial x}u(x)) = f(x) \quad \text{for } 0 < x < 1, \quad u(0) = u(1) = 0.\) [2.37]

的变分式。

因此，对于每个数据 $f$，都对应一个 \(\mathscr{E}_{\text{Tot}}\) 的最小化器 $u$，即 (2.37) 的解。利用该解，我们关联一个由端点 $x = 0$ 和 $x = 1$ 处的法向导数定义的断裂能。更准确地说，我们写出

\(R = \frac{1}{2}(k(0)\frac{\partial}{\partial x}u(0))^2 + \frac{1}{2}(k(1)\frac{\partial}{\partial x}u(1))^2.\)

该量取决于施加的力 $f$。我们将关注具有特定形式（由作用点表征）的力，然后寻找使断裂能最小化的最优位置。

