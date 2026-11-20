
- a) \(\psi[C_{xx}, A_\mu(x)] = \frac{1}{N} \text{Tr } \mathbb{P} \left\{ e^{ig \oint_{C_{xx}} A_\mu(X(\sigma)) dX_\mu(\sigma)} \right\} \quad (1.23)\)

- b) \(\frac{\delta}{\delta X_\mu(\overline{\sigma})} \psi[C_{xx}, A_\mu(x)] = \frac{ig}{N} \text{Tr } \mathbb{P} \left\{ F_{\mu\nu}(X_\sigma(\overline{\sigma})) \frac{dX^\nu(\overline{\sigma})}{d\overline{\sigma}} \right\} \times \exp \left( ig \oint_{C_{xx}} A_\mu(X(\sigma)) dX^\mu(\sigma) \right\} \quad (1.24)\)

- c) \(\frac{\delta^2}{\delta X_\mu(\overline{\sigma}) \delta X^\mu(\overline{\sigma'})} \psi_{SU(N)}[C_{xx}, A_\mu(x)] = \left\{ \left[ \frac{1}{N} ig \text{Tr } \mathbb{P} \left\{ (\nabla F_{\mu\nu})(X^\beta(\overline{\sigma})) \frac{dX^\nu}{d\overline{\sigma}}(\overline{\sigma}) \exp \left( ig \oint_{C_{xx}} A_\mu dX_\mu \right) \right\} \right] \right. + \left[ \frac{(ig)^2}{N} \text{Tr } \mathbb{P} \left\{ (F_{\mu\nu} F_{\mu\nu})(X^\beta(\overline{\sigma})) \right\} \times \left( \frac{dX^\mu}{d\overline{\sigma}} \cdot \frac{dX^\nu}{d\overline{\sigma'}} \right)(\overline{\sigma}) \exp \left( ig \oint_{C_{xx}} A_\mu dX_\mu \right) \right] \right\} \quad (1.25)\)

对于恒规范场构型，eq. (1.25) 右侧第一项 \(\left( \frac{\delta}{\delta X_\mu(\overline{\sigma})} (\text{constant } F_{\mu\nu} = 0) \right)\) 恒等消失。因此，在通过恒规范场构型的路径积分 eq. (1.9) 对 eq. (1.25) 取路径积分平均，并考虑在 \(SU(\infty)\) 下规范不变可观测量乘积的通常路径积分分解，以及在非平凡 \(QCD\) 真空上杨-米尔斯能量取非零值的形成之后，最终得到约化 \(SU(\infty)\) 规范理论在 \(R^4\) 上的量子 Wilson Loop 我们的 Loop 的以下环波方程：

\(\int_0^{2\pi} \left[ \left( \frac{\delta^2}{\delta X_\mu(\overline{\sigma}) \delta X^\mu(\overline{\sigma'})} \right) \psi_{SU(\infty)}[X^\mu(\sigma)] \right] d\overline{\sigma}\)

关于恒规范场 QCD(SU(\infty)) 弦状真空的中心假设：\(\langle \Omega_{vac} | (F_{\mu\nu} F^{\mu\nu}(x)) | \Omega_{vac} \rangle = \int_{vac} \langle \Omega_{vac} | (F_{\mu\nu} F^{\mu\nu}) | \Omega_{vac} \rangle.\)

$(\ge 0)$

$$= \left( - (g_{\infty})_{(0)}^2 \langle 0 | F^2 | 0 \rangle_{SU(\infty)} \right) \times \left( \int_0^{2\pi} |X'_\mu(\vec{\sigma})|^2 \times \psi_{SU(\infty)} [X^\mu(\sigma)] \, d\vec{\sigma} \right) \tag{1.26}$$

这里，我们有 $SU(\infty)$ 欧几里得规范理论参数识别

- a) $(g_{\infty})_{(0)}^2 = \lim_{N \to \infty} (g^2 N)$

- b) $\delta^{\rho \alpha} \langle 0 | F^2 | 0 \rangle_{SU(\infty)} = \lim_{N \to \infty} \left( \frac{1}{N} \text{Tr} \langle 0 | \int d^D x (F_{\mu \rho}(x) F^{\mu \alpha}(x)) | 0 \rangle \right) < 0 \tag{1.27}$

通过将上述参数与静态情况的那些耦合常数进行比较，对于 Spaghetti QCD 非扰动破缺尺度不变真空有效区域与 QCD 值凝聚物，有以下识别：

$\frac{1}{a^{\text{eff}}} = - (\langle 0 | F^2 | 0 \rangle) > 0. \tag{1.28}$

这是一个已经预期的结果 ([7])。

此时我们指出，约化环波方程与自由玻色弦理论相同，具有与约化规范理论在 $SU(\infty)$ 处的弦 Regge 坡识别：

$\frac{1}{(2\pi \alpha')^2} = - (g_{\infty})_{(0)}^2 \langle 0 | F^2 | 0 \rangle \tag{1.29}$

因此，人们应该期望在大 $N_c$ 和极低能连续 QCD($SU(\infty)$)（由恒定 $SU(\infty)$ 规范场表示）之间的现象学路径积分表示，与光锥规范上的自由玻色（创建过程）弦路径积分：

$\langle \psi [C_{xx}, A_{\mu}(x)] \rangle_{SU(\infty)} = G(C_{xx}, A \text{ low-energy}) = \int_0^\infty dA \{ \int_{X^\mu(\sigma, 0)=C_\mu}^{X^\mu(\sigma, \sigma)=C_\mu(\sigma)} D F[X^\mu(\sigma) | \sigma] \} \times \exp \left\{ -\frac{1}{2} \int_0^A dt \int_0^{2\pi} d\sigma \left[ (\partial_\tau X^\mu)^2 + \frac{1}{(2\pi \alpha')^2} (\partial_\sigma X^\mu)^2 \right] \right\} \tag{1.30}$$

$$G_{\text{string}}(C_{xz}, 0) = G_{\text{string}}(C_{xz}, \infty) = 0 \quad (1.31)$$

此时值得注意的是，我们的光锥弦路径积分传播子：

$$G_{\text{string}}(C_{xz}, A) = \int_{X^\mu(\sigma, 0) = C_{xz}(\sigma)} D^F[X^\mu(\sigma, \pi)] \times \exp \left\{ - \frac{1}{2} \int_0^A d\tau \int_0^{2\pi} d\sigma \left[ (\partial_\tau X^\mu)^2 + \frac{1}{(2\pi \alpha')^2} (\partial_\sigma X^\mu)^2 \right] \right\} \quad (1.32)$$

满足面积-扩散欧几里得薛定谔环函数方程：

$$\frac{\partial G_{\text{string}}(C_{xz}, A)}{\partial A} = \left\{ \int_0^{2\pi} d\sigma \left( \frac{\delta^2}{\delta X_\mu(\sigma) \delta X^\mu(\sigma)} - \frac{1}{(2\pi \alpha')^2} [X_\mu'(\sigma)]^2 \right) G_{\text{string}}(C_{xz}, A) \right\} \quad (1.33)$$

以及边界条件：

$$G_{\text{string}}(C_{xz}, 0) = G_{\text{string}}(C_{xz}, \infty) = 0. \quad (1.34)$$

现在让我们详细评估 $R^D$ 中一般 Nambu-Goto 弦路径积分的夸克-反夸克势：

$$\psi[C_{(R,T)}] = \int D^C[X^\mu(\sigma, \zeta)] \times \exp \left\{ - \frac{1}{2\pi \alpha'} \left[ \int_0^T d\zeta \int_0^R d\sigma \sqrt{\det(h(X^\mu(\sigma, \zeta)))} \right] \right\} \quad (1.35)$$

这里，正交动态弦向量位置被视为由 $C_{(R,T)}$ 轨迹的静态夸克-反夸克的闭合量子 iemic 波动，即：

- a) $$X^\mu(\sigma, \zeta) = \zeta \hat{e}_1 + \sigma \hat{e}_2 + \sqrt{\pi \alpha'} Y^\mu(\sigma, \zeta)$$

- b) $$\begin{cases} Y^\mu(\sigma, \zeta \pm T) = Y^\mu(\sigma, \zeta) \\ Y^\mu(0, \pm T) = Y^\mu(0, 0) \\ \mu = 2, 3, ..., D-2 \end{cases}$$

- c) $$h_{00}(X^\mu(\sigma, \zeta) = (\partial_\zeta X^\mu \partial_\zeta X_\mu)(\sigma, \zeta) = 1 + \pi \alpha' (\partial_\zeta Y^\mu \partial_\zeta Y^\mu)(\sigma, \zeta)$$

- d) $$h_{01}(X^\mu(\sigma, \zeta) = \pi \alpha' (\partial_\alpha Y^\mu \partial_\zeta X^\mu)(\sigma, \zeta)$$

- e) $$h_{11}(X^\mu(\sigma, \zeta) = 1 + \pi \alpha' (\partial_\alpha Y^\mu \partial_\alpha X^\mu)(\sigma, \zeta) \quad (1.36)$$

因此，我们对弦路径积分权重 eq. (1.35) 有以下显式的一环阶近似：

$$\frac{1}{2\pi \alpha'} \sqrt{h(X^\mu(\sigma, \zeta))} = \frac{1}{2\pi \alpha'} \left[ 1 + \pi \alpha' \left( \frac{\partial Y^\mu}{\partial \zeta} \frac{\partial Y^\mu}{\partial \zeta} + \frac{\partial Y^\mu}{\partial \sigma} \frac{\partial Y^\mu}{\partial \sigma} \right) \right] \times O((\alpha')^2) \quad (1.37)$$

将 eq. (1.36) 代入 eq. (1.37) 的结果，得到以下待评估的闭合玻色弦高斯路径积分：

$$\psi[C_{(R,T)}] = \int_{Y^\mu(\sigma, \zeta=T)=Y^\mu(\sigma, \zeta)} D^F[Y^\mu(\sigma, \zeta)] \times \exp \left\{ \left( -\frac{RT}{2\pi \alpha'} \right) - \frac{1}{2} \int_0^T d\zeta \int_0^R d\sigma (Y^\mu(-\Delta)'_{(R,T)} Y_\mu)(\sigma, \zeta) \right\} = e^{-\frac{RT}{2\pi \alpha'}} \left( \det \left( \frac{-D^2}{4\pi} (-\Delta)'_{(R,T)} \right) \right) \quad (1.38)$$

其中，矩形 \(C_{(R,\pm 1)}\) 上的拉普拉斯算子 \(-\Delta'_{(R,T)}\) 具有狄里克莱边界条件，并被视为从零模式投影出来。

文献中已对其进行了完全评估 ([8])：

$$\det \left[ \frac{-D^2}{4\pi} (-\Delta'_{(R,T)}) \right] = \left[ \left( \frac{R}{T} \right)^{\frac{D-2}{2}} e^{\mp \frac{\pi}{12} \frac{T}{R} (D-2)} \times \left( \prod_{n=1}^\infty \left( 1 - e^{\mp \frac{n T}{R}} \right)^{-2(D-2)} \right) \right] \quad (1.39)$$

此时，可以轻松验证夸克-反夸克势的弦结果：

$$V(R) = \lim_{T \to \infty} \left( -\frac{1}{T} \ln \psi[C_{(R,T)}] \right) = \frac{1}{2\pi \alpha'} R - \frac{(D-2)\pi}{6} \cdot \frac{1}{R} \underbrace{}_{\text{Luscher correction}} \quad (1.40)$$
