

意义平稳过程 $\{X(t), -\infty < t < \infty\}$ 及其任何单样本 $\{\overline{X}(t), -\infty < t < +\infty\}$ 时间平均值

$$\lim_{T \to \infty} \frac{1}{2T} \int_{-T}^{T} dt f(\overline{X}(t)) = E\{P_{\text{Ker}(H)}(f(X_0))\} = E\{f(X(t))\} \quad \text{(C-10)}$$

$$\lim_{T \to \infty} \frac{1}{2T} \int_{-T}^{T} dt \overline{X}(t) \overline{X}(t + \zeta) = E\{X(0)X(\zeta)\}$$

$$= E\{X(t)X(t + \zeta)\}$$

$$= R_{XX}(\zeta) \quad \text{(C-11)}$$

## 9.9 参考文献

- [1] W. Humzther, Comm. Math. Phys. 8, 282–299, (1968).
- [2] Luiz C.L. Botelho, Lecture Notes in Applied Differential Equations of Mathematical Physics, World Scientific, Singapore, 2008.
- [3] Ya. G. Sinai, Topics in Ergodic Theory, Princeton University Press (1994).
- [4] Luiz C.L. Botelho, Advances in Mathematical Physics, Volume 2011, Article ID 257916.
- [5] Luiz C.L. Botelho, Random Oper. Stoch. Eq., 301–325, (2010).
- [6] O.A. Ladyzhenskaya, The Boundary Value Problems of Mathematical Physics, Applied Math Sciences, 49, Springer Verlag, (1985).
- [7] Y. Yamasaki, Measures on Infinite-Dimensional Spaces, Series in Pure Mathematics, World Scientific, vol (5), 1985.
- [8] Luiz C.L. Botelho, Random Oper. Stoch. Eq. DOI 10.1515/rose 2011-020.
- [9] V. Rivasseau, From perturbative to constructive renormalization, Princeton University, (1991).
- [10] James Glimm and A. Jaffe, Quantum Physics, a functional integral point of view, Springer Verlag (1981).
- [11] Luiz C.L. Botelho, Mod. Phys. Lett. B35, 391, (1991).
- [12] G. Mackey, The Mathematical Foundations of Quantum mechanics, Benjamin, N.Y., (1963).
- [13] A. Gleason, J. Math. Mech. 6, 885–894, (1957).

本页故意留空

## 关于标量波运动的费曼-卡克路径积分表示的说明

我们提出了可变介质上标量波运动的费曼-卡克路径积分表示。其主要新颖之处在于，它们在趋于无穷小的连续函数空间上具有严格的数学有效性，同时固有地具有因果波场传播的物理性质，从而在数学上解决了该领域长期存在的自动导致因果波传播的问题。

### 10.1 引言

众所周知，严格的费曼-卡克表示为扩散线性问题提供了 $L^2(R^N)$ 解（[1]）。尚不清楚的是如何将费曼-卡克路径积分推广到双曲问题，其中控制偏微分方程关于时间为二阶。尽管已有多次尝试试图得出某些数学上可行的结果，但这些尝试均未产生在路径积分方案中已内置因果（滞后）波传播的路径积分表示。

本文旨在探索费曼-卡克表示，即特罗特-卡托定理，但现在是在 Banach 空间 $E = C_0(R^N)$ 的背景下，通过使用时间上的拉普拉斯变换，提出与一般介质中具有空间变折射率的线性波方程相关的柯西问题的因果费曼-维纳路径积分表示。这些研究在第 2 节和附录 A 中介绍。在附录 B、C、D、E 中，我们提出了一些结果，这些结果可能有助于从计算角度理解我们提出的用于具有变系数的线性波方程的因果费曼-维纳路径积分。

### 10.2 关于路径积分表示

关于波传播路径积分表示的最重要结果之一涉及在无穷维函数空间中使用严格的维纳测度（[1]）。在本说明中，我们打算在 Banach 函数空间（即 \(R^N\) 上在点 \(\infty\) 处消失的连续函数空间：\(C_0(R^N) = \{f(x) \in C_0(R^N) \mid \lim_{|x| \to \infty} f(x) = 0\}\)）的背景下介绍这些路径积分结果，而不是通常的 \(L^2(R^N)\) 希尔伯特空间框架（[2]）。

作为首个重要的数学说明，我们回顾到，在 Banach 空间（如 \(C_0(R^N)\)）这一更广泛的背景下，对于所谓的 Banach 空间上的收缩半群类，我们仍然拥有著名的特罗特-卡托乘积公式，参见（[2]）。

> **定理** (Trotter-Kato). 设 \(A\) 和 \(B\) 是给定 Banach 空间 \((E, || ||)\) 上收缩半群的生成元（[1]）。假设与算子和 \(A+B\) 相关的在 \(D(A) \cap D(B)\) 上的闭包在 \((E, || ||)\) 上生成一个收缩半群。那么对于所有固定的 \(x \in E\)（在 Banach 空间范数下强收敛），我们有以下结果
>
> $$\lim_{n \to \infty} \left\| \left\{ \exp(-t(A+B)) - \left[ \exp \left( -\frac{t}{n}A \right) \exp \left( -\frac{t}{n}B \right) \right]^n \right\}(x) \right\|_E = 0 \quad \text{(10.1)}$$

数学结果方程 (10.1) 的直接应用可以用于 \(C_0(R^N)\) 上的扩散问题。让我们定义“正拉普拉斯亚”算子 \(-\frac{1}{2}\Delta\)，作为作用于 Banach 空间 \(E := (C_0(R^N), || ||_{sup})\) 的算子，通过紧态算子 \(-\frac{1}{2}\Delta\) 的闭包定义，该算子最初定义为作用于 \(S(R^N)\)。现在可以证明 \(\exp(-\frac{t}{2}\Delta)\) 是 \(E\) 上的收缩半群（[1]）。关于此主题的另一个结果是，如果给定 \(R^N\) 上的严格正有界连续函数 \(V(x) \in C_0(R^N)\)，\((V(x) \ge V_0 > 0)\)，则 \(-\frac{1}{2}\Delta + V\) 仍在 \(C_0(R^N)\) 上生成一个收缩半群。作为将特罗特-卡托定理应用于拉普拉斯亚算子的直接结果，得到了扩散传播子的费曼结果（对于 $t \ge 0$）

$$\exp(-t(-\frac{1}{2}\Delta + V))(f)(x) \stackrel{\text{(uniform convergence on } R^N\text{)}}{=} \lim_{n \to \infty} \left(\frac{2\pi t}{n}\right)^{-\frac{1}{2}N} \times \left[ \int_{R^{n \times N}} \exp(-S_n(x, x_1, ..., x_n; t)) f(x_n) d^N x_n ... d^N x_1 \right]$$

具有离散欧几里得费曼作用

$$S_n(x, x_1, ..., x_n; t) = \sum_{i=1}^n (t/n) \left[ \frac{1}{2} \left( \frac{|x_i - x_{i-1}|}{t/n} \right)^2 + V(x_i) \right]$$

此时，可以通过费曼-卡克-维纳路径积分严格地表示方程 (10.2)。（使用传播子核的费曼物理记号）

$$\left\langle x \left[ \exp \left( -t \left( -\frac{1}{2} \Delta + V \right) \right) \right] y \right\rangle \stackrel{\text{(pointwise)}}{=} \int_{X(0)=y}^{X(t)=x} \left[ D^F(X(\sigma)) e^{-1/2 \int_0^t \left( \frac{dX}{d\sigma}(\sigma) \right)^2 d\sigma} \right] \times \exp \left( -\int_0^t V(X(\sigma)) d\sigma \right)$$

请注意，（带有两个标记的固定截距点 (x, y) 的）维纳测度以费曼暗示的形式写成连接标记点 (x, y) 的样本轨迹的通常加权勒贝格测度的无穷积，即（[1]）

$$\frac{d\,\text{Wiener}}{d\,\text{Wiener}\,\mu[X(\sigma)]} = \left( \frac{\text{rigorous path measure}}{\text{symbolic math}} \prod_{0 \le \sigma \le t} dX(\sigma) \exp \left( -\frac{1}{2} \int_0^t \left( \frac{dX}{d\sigma} \right)^2 (\sigma) d\sigma \right) \right)$$

我们现在打算将上述严格的数学结果应用于数据在 $C_0(R^N)$ 上的二阶双曲波运动（[3]）。因此，让我们写出控制我们动力学的动态标量波方程：

$$\frac{1}{C^2(x)} \frac{\partial^2}{\partial t^2} U(x, t) = \frac{1}{2} \Delta U(x, t) + F(x, t)$$

$$U(x, 0) = f(x)$$

$$U_t(x, 0) = h(x) \quad \text{(10.6)}$$

这里，空间缓慢变化的波场速度被假设由 $R^N$ 上的连续有界函数给出：$\frac{1}{C^2(x)} = \frac{1}{C_0^2 q(x)}$，其中 $C_0$ 表示参考波速介质，且 $1/q(x) := \frac{C^2(x)}{C_0^2} := 1 + \varepsilon \left(\frac{C^2(x)}{C_0^2}\right)$，其中 $\varepsilon \ll 1$，$C^2(x)$ 表示“扰动”波场速度（$C^2(x) = C_0^2 + \varepsilon C^2(x)$）。

由于我们现在处于 Banach 空间 $C_0(R^N)$ 的背景下，人们自然应考虑与时间相关的拉普拉斯变换问题（从而自动导致时间前向波传播）。可以严格地证明，柯西问题方程 (10.6) 的任何因果解 $U(0, t)$ 在时间上都是指数阶的。

$$\tilde{U}(x, s) = \int_0^\infty e^{-st} U(x, t) \, dt. \quad \text{(10.7)}$$

$$\frac{s^2}{q(x)}\tilde{U}(x, s) = \frac{C_0^2}{2}\Delta \tilde{U}(x, s) + \frac{s}{q(x)}f(x) + \frac{h(x)}{q(x)} + C_0^2 \tilde{F}(x, s). \quad \text{(10.8)}$$

现在请注意，$-\frac{C_0^2}{2}\Delta + \frac{s^2}{q(x)}$ 在 $C_0(R^N)$ 上生成一个收缩半群，其中频率 $s$ 为实数。作为上述说明的结果，有以下算子式费曼-卡克路径积分表示：

$$\tilde{G}(x, y; s) := \left(\frac{s^2}{q(x)} - \frac{C_0^2}{2}\Delta\right)^{-1}(x, y) \stackrel{\text{pointwise}}{=} \int_0^\infty d\zeta \left\langle x \left| \exp \left[ -\zeta \left( \frac{s^2}{q(x)} - \frac{C_0^2}{2}\Delta \right) \right] \right| y \right\rangle \stackrel{\text{pointwise}}{=} \int_0^\infty d\zeta \left\{ \int_{\vec{X}(0)=y}^{\vec{X}(\zeta)=x} D^F[\vec{X}(\sigma)] \exp \left( -\frac{1}{2C_0^2} \int_0^\zeta \left( \frac{d}{d\sigma} \vec{X}(\sigma) \right)^2 d\sigma \right) \right. \left. \exp \left( -s^2 \int_0^\zeta \frac{d\sigma}{q(\vec{X}(\sigma))} \right) \right\} \quad \text{(10.9)}$$

上面写出的费曼-卡克路径积分是我们研究的第一步所寻求的结果。请注意，完整表达式为

