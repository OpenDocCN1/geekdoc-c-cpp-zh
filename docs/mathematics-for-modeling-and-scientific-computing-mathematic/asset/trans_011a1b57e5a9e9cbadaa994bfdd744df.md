

![](img/37e215dcb7e89ca3a6f4fef860ad1174_301_0.png)

图 3.7. 不满足稳定性条件的不连续数据热方程数值解（有限差分）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

最后，我们通过数值实验回到带有初始条件 [3.9] 的周期框架，进行收敛性分析，该初始条件的解是明确已知的。显然，使用 P$_1$ 方法，我们得到了图 3.3 和 3.4 的结果。隐式和 Crank-Nicolson P$_2$ 方案的误差曲线在图 3.10 中重现。我们清楚地观察到，使用 Crank-Nicolson 方案，收敛阶提高了一阶。这里我们强加一个时间步 \(\Delta t = 4\frac{\Delta x^2}{a}\)。对于隐式方案，误差行为由时间的一致性误差主导，因此与 \(\Delta x^2\) 成正比，而对于 Crank-Nicolson 方案，它仍然由空间误差主导，该误差表现为 \(\Delta x^3\)。然而，对于短时间，Crank-Nicolson 方案可能产生振荡和解的正性损失，这一缺陷在未知量的物理解释及其在耦合问题中的最终使用方面可能变得不可容忍。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_302_0.png)

图 3.8. 不满足 DF 稳定性条件的不连续数据热方程数值解（P1 有限元）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

让我们就这些算法的实现提出一些实际的说明。为了构建刚度矩阵和质量矩阵，我们遵循第 2.4.2 节中解释的程序，并牢记单元质量矩阵的系数由以下积分定义：

```
\int_0^1 \psi_0(x)\psi_0(x) \, dx, \int_0^1 \psi_0(x)\psi_{1/2}(x) \, dx, \int_0^1 \psi_0(x)\psi_1(x) \, dx,
\int_0^1 \psi_{1/2}(x)\psi_0(x) \, dx, \int_0^1 \psi_{1/2}(x)\psi_{1/2}(x) \, dx, \int_0^1 \psi_{1/2}(x)\psi_1(x) \, dx,
\int_0^1 \psi_1(x)\psi_0(x) \, dx, \int_0^1 \psi_1(x)\psi_{1/2}(x) \, dx, \int_0^1 \psi_1(x)\psi_1(x) \, dx,
```

并表示为

```
N_{loc} = \frac{1}{30} \begin{pmatrix} 4 & 2 & -1 \\ 2 & 16 & 2 \\ -1 & 2 & 4 \end{pmatrix} .
```

![](img/37e215dcb7e89ca3a6f4fef860ad1174_303_0.png)

图 3.9. 不满足 DF 稳定性条件的不连续数据热方程数值解（P2 有限元）。此图的彩色版本，请参见 www.iste.co.uk/goudon/mathmodel.zip

要获得与均匀步长 $\Delta x$ 的网格相关的质量矩阵，需通过乘以 $\Delta x$ 进行缩放（而刚度矩阵则除以 $\Delta x$）。尽管满足 Dirichlet 条件并不困难，但周期问题的矩阵构建稍微复杂一些。$\mathbb{P}_2$ 矩阵的（对称）结构复现了这些周期条件，我们得到如下形式的矩阵

![](img/37e215dcb7e89ca3a6f4fef860ad1174_303_1.png)

（每行和每列要么有 3 个要么有 5 个非零系数；对于刚度矩阵，每行的系数之和为零。在此表达式中，第一个坐标对应于横坐标为 0 的节点，最后一个坐标对应于横坐标为 \(2\pi - \Delta x / 2\) 的节点。）

![](img/37e215dcb7e89ca3a6f4fef860ad1174_304_0.png)

图 3.10. 通过 \(\mathbb{P}_2\) 有限元方案模拟热方程的误差曲线（隐式 \(\circ\)，Crank-Nicolson \(\times\)，梯度为 2 的直线）

## 3.2. 从输运方程到守恒定律

### 3.2.1. 引言

有限体积方法特别适合处理守恒定律，因为这些方程正好对应于守恒量（质量、能量等）的平衡，其中域内的增益和损失源于域界面处的交换。

让我们考虑浸没在流体中的被动粒子的例子：粒子（例如，河流中分散的污染物）由其质量密度 \(u(t, x)\) 描述。因此，对于所有域 \(\Omega \subset \mathbb{R}^N\)，积分 \(\int_\Omega u(t, x) dx\) 表示时刻 \(t\) 在域 \(\Omega\) 内包含的质量。流体由速度场 \((t, x) \mapsto a(t, x) \in \mathbb{R}^N\) 描述，这里我们假设该场是已知的。质量的任何变化都归因于边界 \(\partial \Omega\) 处的增益和损失，我们得到以下平衡：

\(\frac{d}{dt} \int_\Omega u(t, x) dx = - \int_{\partial \Omega} u(t, x) a(t, x) \cdot \nu(x) d\sigma(x)\)

其中 \(\nu(x)\) 表示在点 \(x \in \partial \Omega\) 处指向 \(\Omega\) 外的单位向量（使得 \(a(t, x) \cdot \nu(x) > 0\) 对应于从 \(\Omega\) 内部流向外部的通量，即质量损失，这解释了平衡右侧前面的负号，另见注释 3.3）。我们使用 \(d\sigma\) 来表示 \(\partial\Omega\) 上的勒贝格测度。通过分部积分，我们推导出

\(\int_{\Omega} (\partial_t u + \text{div}_x(au))(t,x) \, dx = 0,\)

其中 \(\text{div}_x\) 表示定义在矢量值函数上的微分算子

\(U : x \in \mathbb{R}^N \longmapsto U(x) = (U_1(x), ..., U_N(x_N)) \in \mathbb{R}^N\)

由

\(\text{div}_x(U)(x) = \sum_{j=1}^N \partial_{e_j} U_j(x).\)

由于该关系对所有域 \(\Omega\) 成立，我们因此得到

\(\partial_t u + \text{div}_x(au) = 0.\)

只要速度 \(a\) 是一个“相当正则”的给定函数，对该方程的分析就不存在多大困难。如我们稍后将看到，它可以通过特征法求解，该方法表明存在一个唯一的正则解（例如，对于 \(C^1\) 初始数据，解为 \(C^1\) 类）。当速度依赖于未知量 \(u\) 本身时，会出现相当大的困难。我们将研究该方程的各种数值逼近策略。特别是，有限体积方法与导出该方程的原理非常一致，这是界面处交换平衡的结果。

注释 3.3. 在一维情况下，域 \(\Omega\) 是一条线段 \([\alpha, \beta]\)，平衡关系简单地采用以下形式

\(\frac{d}{dt} \int_{\alpha}^{\beta} u(t,x) \, dx = -(a(t,\beta)u(t,\beta) - a(t,\alpha)u(t,\alpha)).\)

在 \(\beta\) 处为正或在 \(\alpha\) 处为负的速度会导致质量损失。

通常，从现在起我们关注一个标量 \(u : [0, T] \times \mathbb{R} \to \mathbb{R}\)，它满足方程

\(\partial_t u + \partial_x f(u) = 0.\) [3.11]

我们将稍后根据通量 \( u \mapsto f(u) \) 的性质讨论解的性质，线性情况对应于 \( f(u) = a \times u \)，其中 \( a : [0, T] \times \mathbb{R} \to \mathbb{R} \) 为给定函数。两个经典的非线性例子是：

- Burgers 方程，其中 \( f(u) = u^2 \)。这与气体动力学方程的一个非常简化的模型相关（但保留了某些基本困难），由 [BAT 15, BUR 40] 引入。

- 道路交通的 Lighthill–Whitham–Richards 方程 [LIG 55, RIC 56]，其中 \( f(u) = u \times V \)，且 \( V = V_M(1 - u/u_M) \)。

这里，\( u(t, x) \) 表示时刻 \( t \) 和高速公路上位置 \( x \) 处的车辆密度：积分 \( \int_a^b u(t, x) \, dx \) 给出了时刻 \( t \) 在路段 \( [a, b] \) 上存在的车辆数量。函数 \( V \) 描述了这些车辆的速度：如果密度 \( u\) 很低，车辆以接近最大速度 \( V_M > 0\) 的速度行驶；如果密度 \( u\) 接近最大密度 \( u_M > 0\)，速度趋于为零。

在这些例子中，我们不应混淆 \( V(u) \)（例如 \( f(u) = u \times V(u) \)）与通量的导数 \( f'(u) \)。该形式主义也可以调整以适用于系统，其中 \( u \) 成为未知向量量 \( u : [0, T] \times \mathbb{R} \to \mathbb{R}^D \)。我们将特别关注气体动力学的欧拉方程：

- 熵欧拉方程 \( u = (\rho, J) \in \mathbb{R}^2 \)，其中

  \( f(u) = \begin{pmatrix} J \\ J^2/\rho + \kappa \rho^\gamma \end{pmatrix} \)

  其中 \( \kappa > 0 \) 且 \( \gamma > 1 \)（或如果 \( \gamma = 1 \)，则为等温欧拉方程）。

- 可压缩欧拉方程 \( u = (\rho, J, \mathscr{E}) \in \mathbb{R}^3 \)，其中

  \( f(u) = \begin{pmatrix} J \\ J^2/\rho + p(\rho, e) \\ (\mathscr{E} + p(\rho, e))J/\rho \end{pmatrix} \)

  其中 \( p \) 是一个取正值的函数，满足情况物理学所强加的某些性质，且 \( e = \frac{\mathscr{E}}{\rho} - \frac{J^2}{2\rho^2} \)（内能）。

