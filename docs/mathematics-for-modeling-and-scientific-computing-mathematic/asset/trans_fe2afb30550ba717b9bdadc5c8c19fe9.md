

仅在短时间跨度内提供相关结果。用辛格式计算的哈密顿量在理论值附近振荡，轨迹保持在有界域内，相对接近理论预测的椭圆。我们注意到辛格式也保持动量矩。通过写 \(\ell = q \wedge p\)，我们有

```
\ell^{n+1} = (q^n + \Delta t p^n) \wedge \left( p^n - \Delta t \mathscr{M} \frac{q^{n+1}}{|q^{n+1}|^3} \right) p^n
- \Delta t \mathscr{M} (q^n + \Delta t p^n) \wedge \frac{q^n - \Delta t p^n}{|q^n - \Delta t p^n|^3} = \ell^n.
```

显式欧拉法和RK2格式不保持此量，这可以通过数值验证。

![](img/37e215dcb7e89ca3a6f4fef860ad1174_145_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_145_1.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_145_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_145_3.png)

图 1.20. 线性摆问题的显式欧拉、隐式欧拉、辛欧拉和RK2数值解比较：\(\theta_L\)（粗线）和 \(\xi_L\)（点线）作为时间的函数

![](img/37e215dcb7e89ca3a6f4fef860ad1174_146_0.png)

图 1.21. 线性摆问题的显式欧拉、隐式欧拉、辛欧拉和RK2数值解比较：相平面上的轨迹

![](img/37e215dcb7e89ca3a6f4fef860ad1174_146_1.png)

图 1.22. 线性摆问题的显式欧拉、隐式欧拉、辛欧拉和RK2数值解比较：离散哈密顿量作为时间函数的演化

![](img/37e215dcb7e89ca3a6f4fef860ad1174_147_0.png)

图 1.23. 长期线性摆模拟：RK2和辛欧拉格式比较 – 哈密顿量（由辛欧拉格式近似）和相平面上的轨迹

![](img/37e215dcb7e89ca3a6f4fef860ad1174_147_1.png)

图 1.24. 线性摆：相平面上的轨迹 – 精确解

![](img/37e215dcb7e89ca3a6f4fef860ad1174_148_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_148_1.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_148_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_148_3.png)

图 1.25. 线性摆：相平面上的轨迹，欧拉显式、隐式、辛和RK2格式比较。初始值由矩形指示，最终解由圆圈指示

![](img/37e215dcb7e89ca3a6f4fef860ad1174_148_4.png)

图 1.26. 线性摆：误差评估（对数坐标）作为 ln(Δt) 的函数 – 显式欧拉（粗线）、隐式欧拉（点线）、辛欧拉（点划线）和RK2（短虚线）

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_1.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_3.png)

图 1.27. 非线性摆：显式欧拉、辛欧拉和RK2格式的哈密顿量随时间的评估

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_4.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_5.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_149_6.png)

图 1.28. 非线性摆问题的显式欧拉、辛欧拉和RK2数值解比较：\(\theta_L\)（粗线）和 \(\xi_L\)（点线）作为时间的函数

![](img/37e215dcb7e89ca3a6f4fef860ad1174_150_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_150_1.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_150_2.png)

图 1.29. 非线性摆问题的显式欧拉、辛欧拉和RK2数值解比较：\(\theta_L\)（粗线）和 \(\xi_L\)（点线）作为时间的函数

![](img/37e215dcb7e89ca3a6f4fef860ad1174_150_3.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_150_4.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_150_5.png)

图 1.30. 大时间下非线性摆的模拟：辛欧拉和RK2格式比较；哈密顿量演化和相平面上的轨迹

![](img/37e215dcb7e89ca3a6f4fef860ad1174_151_0.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_151_1.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_151_2.png)

![](img/37e215dcb7e89ca3a6f4fef860ad1174_151_3.png)

图 1.31. 长时间非线性摆的模拟：辛欧拉和RK2格式比较 – 解作为时间的函数和相平面上的轨迹

![](img/37e215dcb7e89ca3a6f4fef860ad1174_151_4.png)

图 1.32. 非线性摆：误差评估（对数坐标）作为 ln(Δt) 的函数：显式欧拉（粗线）、辛欧拉（点划线）和RK2（短虚线）

![](img/37e215dcb7e89ca3a6f4fef860ad1174_152_0.png)

图 1.33. 开普勒问题：位置表示

![](img/37e215dcb7e89ca3a6f4fef860ad1174_152_1.png)

图 1.34. 开普勒问题：哈密顿量随时间的演化

## 静止偏微分方程数值模拟：椭圆问题

### 2.1. 引言

在本章中，我们将研究 *静态* 方程；即，那些只有一个空间变量 \( x \in \Omega \subset \mathbb{R}^D \) 的方程，与演化问题不同，在演化问题中，未知量也依赖于时间变量 \( t \ge 0 \)。在以下内容中，域 \( \Omega \) 要么是整个 \( \mathbb{R}^D \)，要么是一个正则有界开集，其边界由正则函数（例如 \( C^\infty \) 类）给出。为简化起见，在这种情况下，在每个点 \( x \in \partial \Omega \) 处，我们可以定义一个向量 \( v(x) \)，它在 \( x \) 处垂直于 \( \partial \Omega \) 并指向 \( \Omega \) 的外部。一般来说，我们关心形式的偏微分方程\(^1\)的形式

\( P(x, \partial_x)u = f \quad \text{for} \quad x \in \Omega, \)

其中 \( \partial_x = (\partial_{x_1}, ..., \partial_{x_D}) \)，且对于任何给定的 \( x, \xi \in \mathbb{R}^D \mapsto P(x, \xi) \) 是一个多项式。该问题由 \( \partial \Omega \) 边界上的任何合适条件完成。基于对 \( P \) 的某些结构假设，分析定理提供了一个功能框架，我们可以在此框架内证明此类方程解的存在性和唯一性。在某些情况下，我们还具有定性信息：解满足的估计、相对于数据的正则性增益等。数值解应尽可能复现这些属性。更具体地说，我们将关注以下模型问题（这是一个典型的 *椭圆问题*）：

\( \lambda u - \nabla \cdot (k(x)\nabla u) = f \quad \text{for} \quad x \in \Omega, \quad [2.1] \)

\(^1\) 在以下内容中，我们不加区分地写 \( \partial_{x_i} \) 或 \( \frac{\partial}{\partial x_i} \) 作为第 \( i \) 方向的微分算子。

其中 \(\lambda \ge 0\)，\(f\) 是给定的，例如在 \(L^2(\Omega)\) 中，函数 \(k : x \in \Omega \mapsto k(x) \in \mathcal{M}_N(\mathbb{R})\) 满足存在 \(\kappa, K > 0\)，使得对所有 \(x \in \Omega, \xi \in \mathbb{R}^N\)

\(k(x)|\xi \cdot \xi| \ge k|\xi|^2, \quad |k(x)|\xi| \le K|\xi|.\)

当 \(\lambda = 0\) 时，方程 [2.1] 称为 *泊松方程*（当系数 \(k\) 作为位置 \(x\) 的函数变化时，它是非齐次的）。我们使用以下微分算子：

- 梯度：对于函数 \(u : x \in \mathbb{R}^D \mapsto u(x) \in \mathbb{R}\)，\(\nabla u(x)\) 是 \(\mathbb{R}^D\) 中的向量，其分量为偏导数 \(\frac{\partial u}{\partial x_j}(x)\)；
- 散度：对于函数 \(V : x \in \mathbb{R}^D \mapsto V(x) = (V_1(x), \dots, V_D(x)) \in \mathbb{R}^D\)，\(\nabla \cdot V(x)\) 是标量 \(\sum_{j=1}^D \frac{\partial}{\partial x_j} V_j(x)\)。（这是在 \(x\) 处计算的 \(V\) 的雅可比矩阵的迹。）

在分量中，方程 [2.1] 写为 \(\lambda u - \sum_{i,j=1}^D \frac{\partial}{\partial x_i} \left( k_{ij}(x) \frac{\partial}{\partial x_j} u \right) = f\)。一个有趣的特殊情况假设 \(k(x) = k\mathbb{I}\)，其中 \(k > 0\)；此时方程变为

\(\lambda u - k\Delta u = f\)

其中 \(\Delta\) 表示 *拉普拉斯* 微分算子

\(\Delta u(x) = \left( \frac{\partial^2 u}{\partial x_1^2} + \dots + \frac{\partial^2 u}{\partial x_D^2} \right)(x).\)

该问题通过在边界 \(\partial \Omega\) 上规定条件来完成。我们考虑以下特定情况：

- （齐次）狄利克雷条件：\(u|_{\partial \Omega} = 0\)；
- （齐次）诺伊曼条件：\(k \partial_\nu u|_{\partial \Omega} = k \nabla u \cdot \nu|_{\partial \Omega} = 0\)，其中我们回顾 \(\nu(x)\) 表示在点 \(x \in \partial \Omega\) 处垂直于 \(\partial \Omega\) 的单位外法向量。

直接使用一般泛函分析定理并结合建立适当的框架，确保了 [2.1] 解的存在性和唯一性。更准确地说，Lax–Milgram 定理（参见 [GOU 11, corollary 5.27]）保证，对于所有 \(\lambda \ge 0\) 且采用狄利克雷条件，或对于所有 \(\lambda > 0\) 且采用诺伊曼条件，[2.1] 有一个唯一解 \(u \in L^2(\Omega)\)，且 \(\nabla_x u \in L^2(\Omega)\)。此外，如果此类数据、系数和右端项更规则，即 \(k \in C^m(\Omega)\)，并且 \(f\) 满足对于每个 \(D\)-元组 \(\alpha = (\alpha_1, \dots, \alpha_D) \in \mathbb{N}^D\) 且 \(|\alpha| = \alpha_1 + \dots + \alpha_D \le m\)，有 \(\partial^\alpha f = \partial_{x_1}^{\alpha_1} \dots \partial_{x_D}^{\alpha_D} f \in L^2(\Omega)\)，则解 \(u\) 满足对于每个长度 \(|\beta| \le m + 2\) 的 \(D\)-元组，\(\partial^\alpha u \in L^2(\Omega)\)（参见 [EVA 98, Chapter 6.3]）。最后，我们可以

