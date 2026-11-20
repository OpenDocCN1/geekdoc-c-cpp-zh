

标量波场现在通过逆拉普拉斯变换给出，至少在Schwartz分布意义下（[2]）（另见附录D）。

$$
U(x, t) = \mathcal{L}_{D^1(R^+)}^{-1}(\tilde{U}(x, s))
= \mathcal{L}_{D^1(R^+)}^{-1} \left\{ \int_{R^N} \left[ \bar{G}(x, y; s) \left( \frac{s}{q} f + \frac{h}{q} + C_0^2 \tilde{F}(., s) \right) (y) d^N y \right] \right\}
\tag{10.10}
$$

值得再次指出的是，由于存在柯西初值问题，原则上在对所得波场施加因果性方面不存在任何问题。这与以前关于该主题的研究（[3]、[4]和附录C）相反。还要注意，“操作”表示法Equation (10.10)在对时间和空间进行适当离散化后，是面向数值计算机计算的一个很好的候选方案（[4]）。（另见附录B。）

面向数学导向的读者，有一个严格的Wiener路径积分表示（与扩散“正”拉普拉斯算子 \(-\frac{1}{2}\Delta\) 相关），用于求解频域中的波方程Equation (10.6)（关于数学符号，请参见参考文献[1]）。

下面给出的严格数学公式在后续内容中不会使用。

$$
\tilde{U}(x, s) = \int_0^\infty d\zeta \left[ \int_{C([0, \zeta], R^N)} d^{Wiener}_{(x, \zeta)} \mu[\vec{\omega}(\sigma)] \exp \left( -s^2 \int_0^\zeta \frac{d\sigma}{q(C_0 \vec{\omega}(\sigma))} \right) \right]
\times \left[ s \left( \frac{f(C_0 \vec{\omega}(\zeta))}{q(C_0 \vec{\omega}(\zeta))} \right) + \frac{h(C_0 \vec{\omega}(\zeta))}{q(C_0 \vec{\omega}(\zeta))} + C_0^2 \tilde{F}(C_0 \vec{\omega}(.), s) \right]
\tag{10.11}
$$

请注意，截至目前，关于初始数据的完整数学条件，使得每个固定的 \(x \in R^N\) 对应一个允许非分布性逆拉普拉斯变换的s-函数，仍然是一个未解决的问题。当然，如果选择使得 \(\tilde{U}(0, s)\) 在半平面 Real \((s) > \infty\) 中是解析函数 \(s = \sigma + i\zeta\)，在 \(s \to \infty\) 时在所有半平面 Real \((s) > \alpha + \delta (\delta \in R^+)\) 中一致地相对于 arg\((s) = \text{arctg}(\frac{\zeta}{\sigma})\) 趋于零，并且满足以下可积性条件（[2]），则没有问题。

$$
\int_{-\infty}^{+\infty} |U(., \alpha + \sigma + i\zeta)| d\zeta < \infty
$$

为了完善我们的笔记，让我们现在为我们的（已经构建的）因果波传播问题写出一个非严格的Feynman路径积分表示（参见Equation (10.9)和参考文献[3]、[4]）。

$$
\begin{aligned}
\widetilde{G}(x, y, s) &= \left( \frac{s^2}{q(x)} - \frac{C_0^2}{2} \Delta \right)^{-1} (x, y) \\
&= -i \left( \int_0^\infty d\zeta \left\langle x \left| \exp \left[ i\zeta \left( \frac{s^2}{q(x)} - \frac{C_0^2}{2} \Delta \right) \right] \right| y \right\rangle \right) \\
&\underbrace{= -i \int_0^\infty d\zeta \left( \frac{s^2}{q(x)} - \frac{C_0^2}{2} \Delta \right)^{-1}}_{\pi \text{spectral}} \\
&= -i \left( \int_0^\infty d\zeta \left[ \int_{\vec{X}(0)=y}^{\vec{X}(\zeta)=x} D\vec{X}[\sigma] e^{\int_0^\zeta f_{\sigma_0}^2 \left(\frac{d\vec{X}}{d\sigma}\right)(\sigma) d\sigma} \right. \right. \\
&\qquad \left. \left. \times e^{-i \int_0^\zeta f_{\sigma_0}^2 \left(\frac{d\vec{X}}{q(\vec{X}(\sigma))}\right)} \right] \right)
\end{aligned}
\tag{10.12}
$$

在我们的笔记的这一阶段，一些评论似乎对分析操作很有相关性。第一条评论与我们的Feynman-Wiener和Feynman路径积分表示已经表达的结果有关，即从理想化几何光学获得全光学传播的解决方案，其理想化光路由几何光学拉格朗日量的稳态解给出。具体来说（分别参见Equation (10.9)和Equation (10.12)以及[3]中的第二十章第一个参考文献）。

$$
\mathcal{L}_{\text{Wiener}}(\vec{X}(\sigma), \zeta) = \left[ \int_0^\zeta \left( \frac{1}{2C_0^2} \left( \frac{d}{d\sigma} \vec{X}(\sigma) \right)^2 + \frac{1}{q(\vec{X}(\sigma))} \right) d\sigma \right] \tag{10.13}
$$

$$
\mathcal{L}_{\text{Feynman}}(\vec{X}(\sigma), \zeta) = \left[ \int_0^\zeta \left( \frac{1}{2C_0^2} \left( \frac{d}{d\sigma} \vec{X}(\sigma) \right)^2 - \frac{1}{q(\vec{X}(\sigma))} \right) d\sigma \right] \tag{10.14}
$$

第二条评论是，我们的路径积分表示原则上为通过半经典方法和WKB方法理解整个干涉和衍射（焦散）电磁标量（光学）现象提供了很大的可能性（[3]、[5]）（关于波传播声学情况，请参见附录A）。

作为最后一条评论，我们想指出，作为路径积分表示Equation (10.9)的替代方案，与之自然关联的是 \(R^N\) 上的以下初值扩散方程：

$$
\begin{cases} \frac{\partial}{\partial \zeta} U_s(x, \zeta) = \left( + \frac{C_0^2}{2} \Delta - \frac{s^2}{q(x)} \right) U_s(x, \zeta) \\ U_s(x, 0^+) = \delta^{(N)}(x - y) \end{cases} \tag{10.15}
$$

在某些分析背景下，这可能与求解相关的路径积分Equation (10.9)一样有用。

让我们通过在紧致域 \(\Omega\) 中对大时 \(t \to \infty\) 的标量波场 \(U(x,t)\) 写出渐近行为，来展示这些第一组结果的最后断言。首先我们观察到，大时 \(t \to \infty\) 时波场的行为等价于在Equation (10.15)上分析小频率 \(s \to 0^+\)，从而在带有 \(\Omega\) 上Dirichlet条件的“扩散问题”Equation (10.15)上取大“固有时”极限 \(\zeta \to \infty\)，即，

$$
U_s(x, \zeta) \stackrel{\zeta \to \infty}{\sim} e^{-\zeta E_0(s)} \phi_0(x, s) \phi_0^*(y, s) \quad (10.16)
$$

其中 \(E_0(s)\) 自然是 \(\Omega\) 上特征值问题的最小特征值

$$
\left( -\frac{C_0^2}{2} \Delta + \frac{s^2}{q(x)} \right) \phi_k(x, s) = -E_k(s) \phi_k(x, s). \quad (10.17)
$$

$$
\phi_k(x, s)|_{\partial \Omega} = 0.
$$

一次形式的一阶扰动计算使我们得到了结果

$$
E_k^{(1)}(s) = \frac{k^2 C_0^2}{2} + s^2 \hat{C} \quad (10.18-a)
$$

$$
\hat{C} = \int_\Omega d^N x \left( \frac{1}{q(x)} \right) \quad (10.18-b)
$$

$$
\phi_k^{(1)}(x,s) = e^{ikx} + \frac{2s^2}{C_0^2} \left[ \overbrace{\int_\Omega d^N x' \hat{Q}(k' - k) e^{ik'x}}^{:= \phi_k^{(1)}(x)} \right] \quad (10.18-c)
$$

$$
\hat{Q}(k - k') = \int_\Omega d^N x \frac{1}{q(x)} e^{(k - k') \cdot x}. \quad (10.18-d)
$$

因此我们得到了直接的结果（其中 \(C := 1 + \hat{C}\)）

$$
\begin{aligned}
G(x, y, t) \stackrel{t \to \infty}{\sim} \bigg(& \mathcal{L}_{D(R^+)}^{-1} \left[ \frac{1}{\hat{C} s^2 + \frac{k^2 C_0^2}{2}} \right] e^{ik(x-y)} \\
&+ \mathcal{L}_{D(R^+)}^{-1} \left[ \frac{2(\frac{\pi}{x})^2}{\hat{C} s^2 + \frac{k^2 C_0^2}{2}} \right] (e^{-ik_y} \tilde{\psi}_k^{(1)}(x) + e^{ik_x} (\tilde{\psi}_k^{(1)}(y))^* \bigg)
\end{aligned}
$$

$$
\begin{aligned}
= \bigg(& \frac{1}{C_0} \sqrt{\frac{2}{C}} \sin \left( \frac{|k| C_0 t}{\sqrt{2C}} \right) e^{ik(x-y)} \bigg) \\
&+ \bigg( - \frac{\sqrt{2}}{C_0 \sqrt{C}} k \sin \left( \frac{|k| C_0^2 t}{2} + \delta(t) \right) \\
&\qquad \times \left( e^{-iky} \bar{\psi}_k^{(1)}(x) + e^{ikx} (\bar{\psi}_k^{(1)}(y))^* \right) . \bigg)
\end{aligned}
\tag{10.19}
$$

这里 \(\vec{K}\) 是 \(\Omega\) 上定义良好的自由问题谱底部的波向量

$$
- \left( \frac{C_0^2}{2} \Delta \right) (e^{i \vec{K} \cdot \vec{x}}) = \frac{|\vec{K}|^2}{2} C_0^2 (e^{i \vec{K} \cdot \vec{x}}). \quad (10.20)
$$

该直接问题在标量波传播中的广泛应用需要波场散射 \(q(x) = C^2(x)/C_0^2\) 的显式形式，这将留给其他地方发表的面向地球物理学的论文。

最后，我们想讨论使用Feynman-Kac路径积分表示来解决确定来自单色点源并在半空间 \(R_+^3 = \{(x,y,z) | 0 \le z < \infty, (x,y) \in R^2\}\) 中由确定性折射率 \(\eta(x,y,z)\) 特征的介质中传播的电磁场强度 \(E((x,y); z, t)\) 的经典问题的重要应用。在众所周知的准轴近似（[6]）中，该准轴脉冲被假定具有以下明确的结构形式

$$
E_{(k,\eta)}((x,y); z, t) = \text{Real}\{A(x,y); z] e^{i(kz - \omega t)}\} \quad (10.21)
$$

其中，（准轴）振幅 \(A(x,y; z]\) 满足以下二维Schrödinger初值方程，深度坐标 \(z\) 扮演时间变量的角色

$$
\left( i \frac{\partial}{\partial z} + \frac{1}{2k} \Delta_{(x,y)} - k(1 - \eta(x,y,z)) \right) A(x,y; z] = 0. \quad (10.22)
$$

这里，假设已知初始数据条件，即：

$$
A(x,y; z \to 0^+) = B(x,y). \quad (10.23)
$$

与其求解完整的方程组Eqs. (10.22)-(10.23)，不如先在折射率 \(\eta(x,y,z) := \eta(x,y)\) 的深度无关条件下求解它们。为了进行此类分析，让我们考虑与Equation (10.22)相关的类似Feynman传播子的问题（\(k = \frac{1}{2}, \vec{r} = (x,y)\)）

$$
i \frac{\partial \psi}{\partial z} = - \frac{1}{2} \Delta_r \psi + V(\vec{r}) \psi + i \delta(\vec{r} - \vec{r}') \delta(z - z'). \quad (10.24)
$$

