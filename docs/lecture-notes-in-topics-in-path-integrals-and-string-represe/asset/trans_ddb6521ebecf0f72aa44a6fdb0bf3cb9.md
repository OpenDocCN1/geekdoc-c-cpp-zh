
## 1.4 约化QCD作为欧几里得弦路径积分动力学的一些路径积分动力学方面

让我们首先详细写出在外部（欧几里得）阿贝尔测距场和外部标量势存在下，无旋粒子非相对论费曼传播子的运算欧几里得路径积分表达式，以开始本节关于动力学方面的内容。

作为第一步，让我们在欧几里得时空 \( R^4(\hbar = 1) \) 中写出上述引用的费曼传播子

G(x, y, t) = \langle x | \exp \left\{ -t \left[ \frac{1}{2m} \left( -i\nabla - \frac{e}{c} \vec{A} \right)^2 - ie\varphi + gV \right] \right\} | y \rangle \quad (1.41)

然后 \(\vec{A} = (A_1, A_2, A_3)\) 表示时间相关的矢量阿贝尔场，\(\varphi\) 表示场势，\(V(x, t)\) 表示外部势，同样假设为时间相关。

相空间路径积分易写如下

G(x, y, t) = \int_{\vec{X}(0)=\vec{y}}^{\vec{X}(t)=\vec{x}} D^F[\vec{X}(\sigma)] \int D^F[\vec{p}(\sigma)] \times \exp \left\{ +i \int_0^t \left( \vec{P} \cdot \frac{d\vec{X}}{d\sigma} \right)(\sigma) d\sigma \right\} \times \exp \left\{ - \left[ \int_0^t \frac{1}{2m} \left( \vec{P}(\sigma) - \frac{e}{c} \vec{A}(\vec{X}(\sigma)) \right)^2 - ie\varphi(\vec{X}(\sigma), \sigma) + gV(X(\sigma), \sigma) \right] \right\} \quad (1.42)

对等式 (1.42) 进行形式路径积分变量变换后

\(\vec{\tilde{P}}(\sigma) - \frac{e}{c} \vec{A}(\vec{X}(\sigma), \sigma) = \vec{Q}(\sigma) \quad (1.43)\)

我们得到以下结果：

\( G(x,y,t) = \int_{\vec{X}(0)=y}^{\vec{X}(t)=x} D^F[\vec{X}(\sigma)] \int D^F[\vec{Q}(\sigma)] \exp \left\{ i \int_0^t \left( \vec{Q}(\sigma) + \frac{e}{c} \vec{A}(\vec{X}(\sigma), \sigma) \right) \frac{d\vec{X}(\sigma)}{d\sigma} \right\} \exp \left\{ - \frac{1}{2m} \int_0^t (\vec{Q}(\sigma))^2 \right\} \exp \left\{ + ie \int_0^t \varphi(\vec{X}(\sigma), \sigma) d\sigma \right\} \exp \left\{ - \int_0^t V(\vec{X}(\sigma), \sigma) d\sigma \right\} \)
(1.44)

对高斯 \(\vec{Q}(\sigma)\) 泛函积分进行计算后

\(\int D^F[\vec{Q}(\sigma)] \exp \left[ - \frac{1}{2m} \int_0^t (\vec{Q}(\sigma))^2 d\sigma \right] \exp \left[ i \int_0^t \vec{Q}(\vec{X}(\sigma)) \frac{d\vec{X}(\sigma)}{d\sigma} \right] = \exp \left\{ - \frac{m}{2} \int_0^t d\sigma \left( \frac{d\vec{X}}{d\sigma} \right)^2 (\sigma) \right\} .\)
(1.45)

我们得到研究中的欧几里得费曼传播子的测距不变路径积分表达式

\( G(x,y,t) = \int_{\vec{X}(t)=x}^{\vec{X}(0)=y} D^F[\vec{X}(\sigma)] \exp \left[ - \frac{m}{2} \int_0^t \left( \frac{d\vec{X}}{d\sigma} \right)^2 (\sigma) d\sigma \right] \exp \left[ - g \int_0^t V(X(\sigma), \sigma) d\sigma \right] \exp \left[ ie \left( \int_0^t \vec{A}(\vec{X}) \cdot \frac{d\vec{X}}{d\sigma} d\sigma \right) + ie \left( \int_0^t \varphi(\vec{X}(\sigma), \sigma) d\sigma \right) \right] \)
(1.46)

等式 (1.46) 的测距不变性在所有约化周期性测距变换下成立 (\(x \le z \le y ; 0 \le z' \le t\))

\(\begin{cases} \vec{A}(z,t') = (\vec{A} + \vec{\nabla}\Lambda)(z,t') \\ \varphi(z,t') = (\varphi + \frac{\partial \Lambda}{\partial t})(z,t') \\ \Lambda(x,t) = \Lambda(y,0) + \frac{2\pi n}{e} \end{cases}\)
(1.47)

即

\exp \left\{ ie \int_0^t (\bar{\nabla} \Lambda)(\bar{X}(\sigma), \sigma) \frac{dX}{d\sigma} d\sigma + ie \int_0^t \frac{\partial \Lambda}{\partial \sigma} d\sigma \right\}
= \exp \left\{ ie \int_0^t \frac{d}{d\sigma} (\Lambda(\bar{X}(\sigma), \sigma)) d\sigma \right\}
= \exp \{ ie(\Lambda(x, t) - \Lambda(y, 0) \}

在 \(R^D\) 的欧几里得量子场论情况下，必须考虑生成的费米子情况

Z[A_\mu] = \frac{\det \not\partial (D^*(A) D(A))}{\det (\not\partial + \not\partial')},

它可以通过众所周知的适当时间环空间技术重写为环空间D维非相对论传播子

\ell g(Z[A]/Z(A=0)) = -\frac{1}{2} \int_0^\infty \frac{dt}{t} \{ \int_{R^D} d^D x_\mu X_\mu(t)|_{x=x_\mu} X_\mu(0)|_{x=x_\mu} D^F[X_\mu(\sigma)]
\exp \left\{ -\frac{1}{2} \int_0^t (\frac{dX^\mu}{d\sigma})^2 (\sigma) d\sigma \right\}
\mathbb{P}_{spin} \{ \mathbb{P}_{SU(N)} [ \exp ( ie \int_0^t ( A_\mu(X^\mu(\sigma)) ) + \frac{ie}{4} [\gamma^\mu, \gamma^\nu] F_{\mu\nu}(X^\mu(\sigma)) d\sigma ) ] \},

其中符号 \(\mathbb{P}_{spin}\) 和 \(\mathbb{P}_{SU(N)}\) 表示自旋-色彩测距连接相位因子（费米子威尔逊环）的 \(\sigma\)-有序矩阵指数。在非常低能区域，可以将粒子的所有狄拉克自旋自由度视为非动力学的（即冻结为标量值），或者等价地，可以忽略等式 (1.50) 中的自旋轨道强度场耦合 \((\frac{ig}{t_0} [\gamma^\mu, \gamma^\nu] F_{\mu\nu}(X^\beta(\sigma)) \cong 0)\)。

现在让我们应用上述众所周知的评论来近似评估“标量”复合算子夸克-反夸克格林函数。

在非常低能（底层无质量杨-米尔斯理论的强耦合区域）下，矢量夸克电流的有效连通生成泛函由以下环表达式给出

\ell g \left( Z_{QCD}^{eff}(J_\mu) \right) = \ell g \left\langle \det \not\partial \left( D^*(igA_\mu + J_\mu) D(igA_\mu + J_\mu) \right) \right\rangle_{A_\mu}

其中 \(\langle \rangle_{A_\mu}\) 表示完整的杨-米尔斯路径积分，\(A_\mu\) 表示杨-米尔斯场，\(J_\mu(x)\) 表示矢量夸克电流的外部源 \((J_\mu(x)(\bar{\psi}\gamma^\mu\psi)(x))\)。

基于上述讨论，等式 (1.50) 具有以下表达式，其中QCD尺度 \(\Lambda_{QCD}\) 已在大 \(SU(\infty)\) 极限中内置：

\(\ell g \left( Z_{QCD}^{eff}[J_\mu] \Lambda_{QCD} \right) = -\frac{1}{2} \left\{ \int_{1/\Lambda_{QCD}}^{\Lambda_{QCD}} \frac{dt}{t} \right.\)
\(\times \left[ \int d^D z_\mu \int_{X^\sigma(0)=X^\sigma(t)=a^D} D^F(X^\alpha(\sigma)) \exp \left( -\frac{1}{2} \int_0^t \left( \frac{dX}{d\sigma} \right)^2 (\sigma) d\sigma \right) \right.\)
\(\times \left. \left\langle \mathbb{P}_{SU(N)} \left\{ \exp i g \int_0^t \left( A_\mu \frac{dX^\mu}{d\sigma} \right)(\sigma)d\sigma \right\} \right\rangle_{A_\mu} \exp \left( i \int_0^t \left( J_\mu \frac{dX^\mu}{d\sigma} \right) d\sigma \right) \right\}\)
(1.52)

矢量N点双线性夸克电流在动量空间中由以下给出

\(\langle (\overline{\psi} \gamma^{\mu_1} \psi)(x_1) \dots (\overline{\psi} \gamma^{\mu_N} \psi)(x_N) \rangle_{A_\mu}\)
\(= \frac{\delta^2}{\delta J_{\mu_1}(x_1) \dots \delta J_{\mu_N}(x_N)} \left[ \ell g \left( Z_{QCD}^{eff}(J_\mu) \right) \right] \Big|_{J_\mu=0} = G_{P_1 \dots P_N}(x_1, \dots, x_N)\)
(1.53)

或者等价地，在进行适当的傅里叶动量变换后。

\(\tilde{G}_{\Lambda_{QCD}}(P_{\mu_1}, \dots, P_{\mu_N}) = -\frac{1}{2} (i)^N \left\{ \int_{1/\Lambda_{QCD}}^{\Lambda_{QCD}} \frac{dt}{t} \int_0^t d\sigma_1 \dots \int_0^t d\sigma_N \int d^D z_\mu \right.\)
\(\times \int_{X_\mu(t)=z_\mu}^{X_\mu(0)=z_\mu} D^F[X(\sigma)]\)
\(\times \left[ \exp \left( -\frac{1}{2} \int_0^t \left( \frac{dX}{d\sigma} \right)^2 (\sigma) d\sigma \right) \right.\)
\(\left. \times \left( \frac{dX_{\mu_1}}{d\sigma}(\sigma_1) \dots \frac{dX_{\mu_N}}{d\sigma}(\sigma_N) \right) \right]\)
\(\times \left( \exp \left( i \sum_{h=1}^N P_h^k X_h(\sigma_k) \right) \right)\)
\(\left. \times \left\langle e^{i g \oint_0^t A_\mu dX^\mu} \right\rangle_{SU(\infty)} \right\}\)
(1.54)

基于等式 (1.54)，可以设想通过高斯（欧几里得）弦路径积分来评估等式 (1.53)。让我们将这种弦表示视为基于我们先前研究的可行合理假设。

关键点是用环变量 \(X^\mu(\sigma)\) 来评估以下消灭弦路径积分：\(^4\)

\(\begin{aligned} W[X_\mu(\sigma), 0 \le \sigma \le l] = \int_0^\infty dA \Bigg\{ \int_{Y^\mu(\sigma, A)=0}^{Y^\mu(\sigma, 0)=X^\mu(\sigma)} D^F Y^\mu(\sigma, s) \\ \times \exp \left\{ -\frac{1}{2} \int_0^A ds \int_0^l d\sigma \left[ (\partial_s Y^\mu)^2 + \frac{1}{(\pi \alpha')^2} (\partial_\sigma Y^\mu)^2 \right] (\sigma, s) \right\} \Bigg\} \end{aligned}\)

为了精确评估等式 (1.55)，让我们首先考虑标准重缩

\(\begin{aligned} \sigma \longrightarrow \sigma (\pi \alpha')^{1/2} = \overline{\sigma} \\ s \longrightarrow s \\ Y^\mu(\sigma, s) \longrightarrow \overline{Y}^\mu(\overline{\sigma}, s) \equiv (\pi \alpha')^{1/4} (Y^\mu(\sigma, s)) \end{aligned}\)

这正式地将弦速度转化为路径积分权重中的一个总体因子

\(\begin{aligned} W[\overline{X}_\mu(\overline{\sigma})] = \int_0^\infty dA \Bigg\{ \int_{\overline{Y}^\mu(\overline{\sigma}, A)=0}^{\overline{Y}^\mu(\overline{\sigma}, 0)=\overline{X}_\mu(\overline{\sigma})} D^F [\overline{Y}^\mu(\overline{\sigma}, s)] \\ \times \exp \left\{ -\frac{1}{(2\pi \alpha')} \left[ \int_0^A ds \int_0^l d\sigma (\pi \alpha')^{1/2} d\overline{\sigma} \left( \left( \frac{\partial \overline{Y}^\mu}{\partial s} \right)^2 + \left( \frac{\partial \overline{Y}^\mu}{\partial \overline{\sigma}} \right)^2 \right) \right] \right\} \Bigg\} \end{aligned}\)

在考虑“类似布朗桥”的背景环-表面分解之后，其含义是考虑由封闭夸克-反夸克轨迹 \(\overline{X}_\mu(\overline{\sigma})\) 界定的类似托鲁斯的波动闭合弦世界表 \(Z_\mu(\overline{\sigma}, \zeta)\)（\(\overline{X}_\mu(\overline{\sigma}+l) = \overline{X}_\mu(\overline{\sigma})\)，\(t\) 为固定环适当时间）

\(\begin{aligned} \overline{Y}_\mu(\overline{\sigma}, s) = \overline{X}_\mu(\overline{\sigma}) \left( \frac{A-s}{A} \right) + \sqrt{\pi \alpha'} Z^\mu(\overline{\sigma}, s) \\ Z^\mu(\overline{\sigma}, A) = Z^\mu(\overline{\sigma}, 0) = 0 \\ Z^\mu(\overline{\sigma}+t, s) = Z^\mu(\overline{\sigma}, s) \end{aligned}
