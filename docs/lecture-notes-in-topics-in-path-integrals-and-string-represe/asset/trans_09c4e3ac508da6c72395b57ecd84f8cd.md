

## 5.3 参考文献

- 1. Peter G.O. Freund, Phys. Lett. **151B**, 387 (1985).
- 2. Goddard, Nucl. Phys. **B116**, 157 (1976).
- 3. C. Lovelace, Phys. Lett. **135B**, 75 (1984).
- 4. J. Maharana and G. Veneziano, Phys. Lett. **169B**, 177 (1986).
- 5. M.B. Green and J. Schwarz, Phys. Lett. **149B**, 117 (1984); **151B**, 21 (1985).
- 6. D. Gross, J. Harvey, E. Martinec, and R. Rohm, Nucl. Phys. **B256**, 253 (1985).
- 7. P. Candelas, G. Horowitz, A. Strominger, and E. Witten, Nucl. Phys. **B258**, 46 (1985).
- 8. A.N. Redlich and Howard J. Schnitzer, Phys. Lett. **167B**, 315 (1986).
- 9. D Nemeschansky and S. Yankielowicz, Phys. Rev. Lett. **54**, 620 (1985); **54**, 1736(E) (1985).
- 10. B. Durhuus, H.B. Nielsen, P. Olesen, and J.L. Petersen, Nucl. Phys. **B196**, 498 (1982).
- 11. Luiz C.L. Botelho, Phys. Lett. **152B**, 358 (1985).
- 12. E.S. Fradkin and A.A. Tseytlin, Phys. Lett. **158B**, 316 (1985).
- 13. B. Durhuus, P. Olesen, and J.L. Petersen, Nucl. Phys. **B198**, 159 (1982).
- 14. S.P. de Alwis, Phys. Lett. **168B**, 59 (1986).
- 15. R.E. Gamboa Saravi, F.A. Schaposnik, and H. Vuetich, Phys. Rev. **D30**, 363 (1984).
- 16. F. Gliozzi, J. Scherk, and D.J. Olive, Nucl. Phys. **B122**, 253 (1977).

## 阿贝尔二阶张量场模型中的电荷禁闭

我们通过路径积分，展示了在 $R^4$ 中阿贝尔二阶张量场模型里电静电荷结合能的威尔逊环评估。

### 6.1 引言

A.M. Polyakov [1]曾认为，紧致量子电动力学真空中磁单极子激发的存在是导致电子激发电荷禁闭或屏蔽的主要原因。

在本章中，我们意图通过在维数正则化框架内对阿贝尔威尔逊环路径积分进行路径积分运算，并通过用低能二阶反对称张量场的有效动力学来现象学地表示理论真空的动力学，来展示在张量场存在下电荷禁闭的一种相似但又不同的动力学（([2]）（关于一些评论，请参见附录）。

### 6.2 夸克间势的评估

让我们因此开始我们的分析，回顾一种用高斯路径积分表示二阶反对称张量的量子场动力学的提议([2])

$$
Z = \int D^F[B_{\mu\nu}] \exp \left\{ - \frac{1}{4e^2} \int d^4x \left[ B_{\mu\nu}^2 + dB \text{ arsinh} \frac{dB}{m^2} + m^2 \sqrt{1 - \left(\frac{dB}{m^2}\right)^2} \right](x) \right\}
$$

$$
\overset{\text{low-energy}}{\underset{m^2 \to \infty}{\sim}} \int D^F[B_{\mu\nu}] \exp \left\{ - \frac{1}{4e^2} \int d^4x \left( B_{\mu\nu} \left[ -(\partial^2) + m^2 \right] B_{\mu\nu} \right)(x) \right\}
$$

(6.1)

其中 \(m^2\) 是一个维数易变（非常重）质量参数，它（现象学地）标志着理论的非扰动效应预期变得相关的能量尺度。

为了考虑外部电磁场动力学的存在，我们通过一种拓扑项来考虑与电磁场的相互作用，即

$$
Z = \int D^F[B_{\mu\nu}] D^F[A_\mu] \delta(\partial_\mu A_\mu) \exp \left( - \frac{1}{4e^2} \int d^4x F_{\mu\nu}^2(A)(x) \right)
$$

$$
\times \exp \left( - \frac{1}{4e^2} \int d^4x (B_{\mu\nu}(-(\partial^2) + m^2) B_{\mu\nu})(x) \right)
$$

$$
\times \exp \left( \theta \int d^4x (B_{\mu\nu} \star F_{\mu\nu}(A))(x) \right)
$$

(6.2)

让我们展示在路径积分方程 (6.2) 描述的有效理论中，在精调值 \(\theta = m\) 的约束下，电荷禁闭的情况。

为了分析这种现象，我们考虑两个带相反电荷信号的探测电静电荷之间的结合能，其时空轨迹描述为 \(C_{(R,T)}\)，矩形 \(S_{R,T} = \left\{ -\frac{T}{2} \le x^0 \le + \frac{T}{2} ; -\frac{R}{2} \le x^1 \le + \frac{R}{2} \right\}\) 的环路边界。

因此，我们得到用规范不变威尔逊环表示的这种结合能的标准结果：

$$
E_{\text{Bin}}(R) = \lim_{T \to \infty} \left\{ - \frac{1}{T} lg \left( \overset{W[C_{(R,T)}]}{\text{exp} \left( i \oint_{C_{(R,T)}} A_\mu(X^\alpha(s) dX^\mu(s)) \right)} \right) \right\}
$$

(6.3)

其中，归一化为单位的欧几里得路径积分平均值由方程 (6.2) 定义。在实现 \(B_{\mu\nu}(x)\) 高斯路径积分后，我们得到了方程 (6.3) 内威尔逊环可观测量的有效 \(U(1)\)-不变路径积分结果。

$$
\langle W[C_{(R,T)}] \rangle = \int D^F[A_\mu]\delta^{(F)}(\partial_\mu A_\mu) \times \exp \left\{ -\frac{1}{2e^2} \int d^4xd^4y A_\mu(x) [(-\partial^2_\rho)\delta^{(4)}(x-y) - \partial^2_\rho(-\partial^2_\mu)(-\partial^2_x + m^2)^{-1}(x,y)] A^\mu(y) \right\} \times \exp \left( i \int_{C_{(R,T)}} A_\mu(X^\alpha(s)) dX^\mu(s) \right).
$$

所求的结合能因此在维数正则化积分-分布形式中采用简单形式：

$$
E_{bin}(R) = \lim_{T \to \infty} \left\{ -\frac{e^2}{T} \int \frac{d^2k}{(2\pi)^2} f_\mu(k, C_{(R,T)}) D(k^2) f^\mu(-k, C_{(R,T)}) \right\}
$$

带有矩形形式因子([4])

$$
f_\mu(k, C_{(R,T)}) = \oint_{C_{(R,T)}} e^{-i(kx_0(s) + k_1 x_1(s))} \frac{dx_\mu(s)}{ds} = \int \int_{S_{(R,T)}} \varepsilon^{\mu\nu} \left[ \frac{\partial}{\partial x_\nu} (e^{-ik_\alpha x_\alpha}) \right] d^2x_\alpha = \left\{ \begin{array}{ll} -\frac{1}{k_1} \sin(\frac{k_1 R}{2}) \sin(\frac{k_2 R}{2}) & \text{for } \mu = 0 \\ + \frac{1}{k_1} \sin(\frac{k_1 R}{2}) \sin(\frac{k_2 R}{2}) & \text{for } \mu = 1 \end{array} \right.
$$

有效电磁传播子，在动量空间中是局部的，明确给出为

$$
D(k^2) = \left[ k^2 - \frac{\partial^2 k^2}{k^2 + m^2} \right]^{-1} = \frac{k^2 + m^2}{k^4 + k^2(m^2 - \partial^2)}.
$$

现在人们可以轻易看到，对于精调选择 \(m = +\theta\)，经过直接计算([4])，人们得到结合能的预期禁闭康奈尔形式([5])

$$
E_{bind}(R) = \left( -\frac{e^2}{4\pi R} \right) + ((4\pi e^2 m^2) R).
$$

值得注意的是，对于 \(m \neq \theta\)，或 \(\theta = i\vec{\partial} (\vec{\nabla} \in R)\)，请读者注意结合能是由川形形式，从而导致 \(R^4\) 中紧致 \(QED\) 的电子间势的屏蔽图景。

此时，让我们评论并将我们的结果与参考文献[3]中通过汉密尔顿方法对类似量子场模型所做的尝试进行比较。

我们觉得这些作品可能由于使用有些繁琐的截断（否则无限）普通积分而没有定义好。例如，在这些参考文献[5]中，已经得到了结合能的以下表达式（参见参考文献[3]中的方程 (17)-(29)，其中 \(R = (\vec{y} - \vec{y}')\)，\(M^2 = m^2 + e^2\) 在参考文献作者的记法中）：

$$
E_{\text{bind}}(R) = V_{(R)}^{(1)} + V_{(R)}^{(2)}
$$

与

$$
V_{(R)}^{(1)} = -\frac{e^2}{2} \int d^3x \int_{\vec{y}}^{\vec{y}'} dz'_i \delta^{(3)}(x - z') \left( \frac{1}{(\nabla_z^2 - M^2)} \nabla_z^2 \right) \left( \int_{\vec{y}}^{\vec{y}'} dz'^i \delta^{(3)}(x - z) \right)

= (e^2 e^{-MR})/4\pi R
$$

和

$$
V^{(2)}(R) = + \frac{e^2 m^2}{2} \int d^3x \int_{\vec{y}}^{\vec{y}'} dz'_i \delta^{(3)}(x - z') \left( \frac{1}{(\nabla_z^2 - M^2)} \right) \int_{\vec{y}}^{\vec{y}'} dz'^i \delta^{(3)}(x - z)

= - \frac{e^2}{4\pi} (e^{-MR}/R) + \frac{e^2 m^2}{8\pi} M R \ell n \left( 1 - \frac{\varepsilon^3}{M^2} \right)
$$

其中 \(\varepsilon\) 是一个需要施加的截断，以使其发散的普通积分有意义。然而，似乎这种处理分布的过程有缺点，因为人们可以轻易地使用屏蔽结果方程 (6.10) 通过简单的算符分解来评估方程 (6.11)

$$
V^{(2)}(R) = \frac{e^2 m^2}{2} \int d^3x \int_{\vec{y}}^{\vec{y}'} dz'_i \delta^{(3)}(x - z') \left( \frac{(\nabla_z)^2}{(\nabla_x)^2 (\nabla_z^2 - M^2)} \right)

\times \left( \int_{\vec{y}}^{\vec{y}'} dz'^i \delta^{(3)}(x - z) \right)

= \frac{e^2 m^2}{2} \left\{ \int d^3x \int_{\vec{y}}^{\vec{y}'} dz'_i \delta^{(3)}(x - z') \left[ -\frac{1}{M^2} \frac{1}{(\nabla_z^2)} + \frac{1}{M^2} \frac{1}{(\nabla_z^2 - M^2)} \right] \right.

\left. \times \left( \int_{\vec{y}}^{\vec{y}'} dz'^i \delta^{(3)}(x - z) \right) = - \frac{e^2 M^2}{2 M^2} \left( \frac{1}{R} \right) + \frac{e^2 m^2}{2 M^2} \left( \frac{e^{-MR}}{4\pi R} \right) \right.
$$

这显然是有限的，并与他们声称的隐含截断禁闭结果不同。此时，让我们建议，使用汉密尔顿形式主义来数学处理规范理论，特别是杨-米尔斯理论及其变体，有些困难，因为人们必须

