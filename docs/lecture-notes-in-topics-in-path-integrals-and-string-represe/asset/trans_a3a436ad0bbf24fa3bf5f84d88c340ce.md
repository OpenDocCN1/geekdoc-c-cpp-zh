
小距离下Beltrami-Laplace算子的协变行为

\[
(\Delta_{g=e^{\sigma}\delta_{ab}}^{-1})(\xi, \xi') \sim \frac{1}{2\pi\epsilon} - \frac{1}{2\pi} \lg(e^{\sigma(\xi)}|\xi - \xi'|)
\quad ((\xi-\xi') \to 0)
\]
\[
\sim \frac{1}{2\pi} \left( \frac{1}{\epsilon} \right) - \frac{1}{2\pi} \varphi(\xi) - \frac{1}{2\pi} \lg|\xi - \xi'|.
\]
(2.52)

这引导我们考虑基于Polyakov路径积分的双模型中使用的Green函数的正则化形式

\[
\left( \xi \left| \Delta_{g=e^{\sigma}\delta_{ab}}^{-1} e^{-\xi \Delta_{g=e^{\sigma}\delta_{ab}} \xi} \right| \xi' \right) = \begin{cases} \frac{1}{2\pi} \lg|\xi - \xi'| & \xi \neq \xi' \\ -\frac{1}{4\pi} \ell_g(\frac{1}{2}) + \frac{1}{4\pi} \varphi(\xi) & \xi = \xi' \end{cases}
\]
(2.53)

注意我们已使用以下公式来显式写出一般二维（强）椭圆算子的函数迹（[3]）

\[
A = - \left( g_{11} \frac{\partial^2}{\partial \xi_1^2} + g_{22} \frac{\partial^2}{\partial \xi_2^2} \right) \mathbf{1}_{2 \times 2} - (A_1) \frac{\partial}{\partial \xi_1} - (A_2) \frac{\partial}{\partial \xi_2} - A_0 \tag{2.54-a}
\]

\[
\lim_{t \to 0+} tr(e^{-tA}) = \frac{1}{4\pi t} \left( \int d^2\xi (g_{11}g_{22})^{-\frac{1}{2}} tr(\mathbf{1}) \right)
+ \frac{1}{4\pi} \left\{ \int d^2\xi (g_{11}g_{22})^{-\frac{1}{2}} \left(-\frac{1}{6} R(g^{-1})\right) \right\}
- \frac{1}{2} \int d^2\xi (g_{11}g_{22})^{-\frac{1}{2}} \left( \frac{\partial}{\partial \xi^i} (g_{11}g_{22})^{-\frac{1}{2}} \star A_i \right)
+ \frac{\partial}{\partial \xi_2} \left((g_{11}g_{22})^{-\frac{1}{2}} A_2\right) - \frac{1}{4} \left(\frac{A_1^2}{g_{11}}\right) - \frac{1}{4} \left(\frac{A_2^2}{g_{22}}\right) + A_0 \right\} + O(t) \tag{2.54-b}
\]

## 2.4 随机曲面Nambu-Goto理论的路径积分量子化

为了给象征性的Feynman曲面历史连续和 eq. (2.24-a) 赋予路径积分意义，我们首先将其重写为以下Polyakov形式，但在存在约束的情况下（[1]）

\[
G_{NG}(C) = \int \mathcal{D}[X^\mu(\xi), g_{ab}(\xi)] \exp \left\{ - \frac{1}{2\pi \alpha'} \int_\Omega d^2\xi (\sqrt{g} g^{ab} \partial_a X^\mu \partial_b X_\mu)(\xi) \right\}
\times \delta_{Conf}^{(E)}(g_{ab} - \partial_a X^\mu \partial_b X_\mu) \tag{2.55}
\]

注意我们的约束被重写为协变（微分同胚）不变的三角函数泛函

\[
\delta_{cov}^{(F)}(g_{ab} - \partial_a X^\mu \partial_b X_\mu) = \int D^{cov}[\lambda_{ab}] e^{i \int_\Omega d^2\xi \{ \sqrt{g} (\lambda_{ab} (\partial^\alpha X^\mu \partial^\beta X^\nu - g^{\alpha\beta}) ) \}} \tag{2.56}
\]

其中eq. (2.56)中的协变Feynman-Wiener度量是函数度量的体积元素

\[
ds^2 = ||\delta \lambda_{ab}||^2 = \int (\sqrt{g} \, \delta \lambda_{ab} (g^{aa'} g^{bb'}) \delta \lambda_{a'b'}) (\xi) d^2\xi \tag{2.57}
\]

在域 \(\Omega\) 上再次引入复欧几里得光锥坐标后

\[
\partial_+ = (\partial_{\xi_1} - i \partial_{\xi_2})/2 = \partial_{\bar{z}}
\]
\[
\partial_- = (\partial_{\xi_1} + i \partial_{\xi_2})/2 = \partial_z \tag{2.58}
\]

并施加曲面共形测距 \(g_{ab}(\xi) = \rho(\xi) \delta_{ab}\)，这意味着 \(g_{11} = g_{22} ; g_{12} = g_{21} = 0\)，或者等价地再次使用光锥坐标：

\[
\left\{ \begin{array}{l} \partial_+ X^\mu \partial_+ X_\mu = \partial_- X^\mu \partial_- X_\mu \\ \sqrt{g} = \partial_+ X^\mu \partial_- X_\mu \end{array} \right. (\Leftrightarrow \partial_{\xi_1} X^\mu \partial_{\xi_2} X_\mu = g_{12} = g_{21} = 0) (g_{11} = g_{22} \neq 0) \tag{2.59}
\]

现在考虑到协变函数度量与相关纯Feynman-Wiener-Kac路径度量之间的雅可比关系，得到以下结果：

ref. [1] 第12章的仔细讨论引导我们得到曲面光锥测距 eq. (2.59) 的以下结果

\[
G_{NG}(C) = \int D^F[\vec{\rho}(\xi)] D^F[X^\mu(\xi)]
\times \exp \left\{ - \frac{(26 - D)}{12\pi} \int_\Omega d^2\xi \left[ \frac{1}{2} (\partial \vec{\rho})^2 + \lim_{\epsilon \to 0} \frac{(2 - D)}{2\pi\epsilon} \int_\Omega d^2\xi \vec{\rho}^2 \right] \right\}
\times \exp \left\{ - \frac{1}{2\pi\alpha'} \int d^2\xi (\partial_a X^\mu \partial^a X_\mu) \right\}_{=\partial_+ X^\mu \partial_- X_\mu}
\times \delta^{(F)} \left[ (\vec{\rho})^2(\xi) \delta_{ab} - \hat{h}_{ab}(X^\mu(\xi)) \right] \tag{2.60}
\]

注意在共形测距下，曲面向量位置与辅助度量场 \(g_{ab}(\xi)\) 之间通常的非协变函数“平坦”约束。

在立即评估 $\overline{\mathcal{T}}(\zeta)$ 函数积分后，经过对Regge斜率常数的重整化（$\partial_+ = \partial_z, \partial_- = \partial_{\overline{z}}$）(*)，得到最终结果

\[
G_{NG}(C) = \int \left[ \prod_{(\mu, \xi')} dX^\mu(z, \overline{z}) \sqrt{h(X^\mu(z, \overline{z}))} \right]
\times \delta^{(F)}(\partial_+ X^\mu \partial_+ X_\mu) \delta^{(F)}(\partial_- X^\mu \partial_- X_\mu) \mathcal{D}X^\mu \epsilon^\mu \epsilon'(\xi)
\exp \left\{ - \frac{1}{2\pi \alpha'_{ren}} \int d z \, d\overline{z} (\partial_+ X^\mu) (\partial_- X_\mu)(z, \overline{z}) \right\}
\exp \left\{ - \frac{(26-D)}{48\pi} \int_\Omega d z \, d\overline{z} \left[ \frac{\frac{1}{2} \partial_+ (\partial_+ X^\mu \partial_- X_\mu)}{(\partial_+ X^\mu \partial_- X_\mu)} \times \frac{\partial_- (\partial_+ X^\mu \partial_- X_\mu)}{(\partial_+ X^\mu \partial_- X_\mu)} \right] (z, \overline{z}) \right\} \tag{2.61}
\]

现在我们认识到，必须选择 $D = 26$ 或引入生活在这些Nambu-Goto随机曲面上的本征Majorana铁子，以使不可重整化的Liouville曲面项消失。在 $D = 4$ 中，此类中性Majorana 2D场的数量可能使得 $26 = 4 + m$。注意，此类中性Majorana铁子的复配对会得到生活在随机曲面上的十一个复铁子Dirac场。

值得提请读者注意的是，在曲面光锥测距下的Nambu-Goto路径积分框架中，顶点由以下对象给出：

\[
V = \{ \sqrt{h} h^{[a_1, a_2} ... h^{a_{2m-1}, a_{2m}]} \{ X^\mu(z, \overline{z}) \}
\times \left\{ \partial_{a_1} X^\mu ... \partial_{a_{2m}} X^\mu \right\}^{\text{spin polarization tensor}} \frac{\xi^{\mu_1} ... \xi^{\mu_{2n}}}{\epsilon^{\mu_1} ... \epsilon^{\mu_{2n}}} \cdot e^{i K_\mu X^\mu} (z, \overline{z}) \}
\]

这些顶点不包含塔希昂等……

使用那些不依赖技术的“几何”顶点，对这类Nambu-Goto弦的谱进行完整研究在文献中仍然缺失，留给我们勤奋的读者。

类似分析可以直接应用于外在曲面路径积分权重泛函 eqs. (2.17)-(2.18)。

## 2.5 参考文献

- 1. Luiz C.L. Botelho - 玻色子和铁子路径积分表示方法 - 量子场论中的连续随机几何 - Nova Science - (2007)
- 2. Luiz C.L. Botelho - 数学物理应用微分方程讲义 - World Scientific - 2008.
- 3. J.T. Oden 和 J.N. Reddy - 有限元数学理论导论 - John Willey & Sons - 1976.

## 2.6 附录 A：二维阿贝尔Dirac行列式 关于二维欧几里得Dirac函数行列式的形式评估

让我们在本附录中首先考虑二维时空上的欧几里得Dirac分区泛函

\[
Z[A_\mu] =: \frac{1}{Z[A_\mu = 0]} \times \left\{ \int D\psi D\overline{\psi} e^{-i(\overline{\psi}\not D(A)\psi) i d^2\xi} \right\} =: \det(\not D(A)) = \det^{1/2}((\not D(A))^2)
\]

其中（非自伴）欧几里得Dirac算子显式给出为（包括质量情况！）

\[
\not D(A) = \gamma_\mu(\partial_\mu + g A_\mu) + im.
\]

二维欧几里得矩阵在Dirac算子中满足以下关系

\[
\{\gamma_\mu, \gamma_\nu\} = \gamma_\mu \gamma_\nu + \gamma_\nu \gamma_\mu = 2\delta_{\mu\nu}
\]
\[
\gamma_\mu \gamma_5 = i \epsilon_{\mu\nu} \gamma_\nu, \qquad \gamma^5 = i \gamma_0 \gamma_1
\]
\[
\epsilon_{01} = -\epsilon_{10} = 1
\]

让我们注意欧几里得Dirac算子的更合适的重定义

\[
\widetilde{\not D}(A) = i \not D(A) = e^{\frac{i}{2}\gamma_5 \not D(A)} \left(i (\gamma_\mu \partial_\mu) e^{\frac{i}{2}\gamma_5 \not D(A)}\right)
\]

其中背景阿贝尔测距场配置被选择在兰多测距 \(\partial_\mu A_\mu = 0\)

\[
A_\mu = \epsilon_{\mu\nu} \partial_\nu \varphi
\]

