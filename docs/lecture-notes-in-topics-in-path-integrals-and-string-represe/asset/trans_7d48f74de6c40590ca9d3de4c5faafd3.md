

## 6.7 模型

让我们通过考虑所提议的阿贝尔轴向（数学）模型的（欧几里得）拉格朗日来开始我们的分析

$\mathcal{L}_1(\psi, \bar{\psi}, \phi) = \bar{\psi}\gamma_\mu(i\partial_\mu - g\gamma_5\partial_\mu\phi)\psi + \frac{1}{2}g^2(\partial_\mu\phi)^2 + V(\phi),$ (B-1)

其中$\psi(x)$表示一个无质量四维铁子场，$\phi(x)$是一个通过伪标量导数相互作用与铁子场相互作用的伪标量场，而$V(\phi)$是一个由以下给出的$\phi$自相互作用势

$V(\phi) = \frac{-g^4}{12\pi^4}\phi(\partial_\mu\phi)^2(-\partial^2\phi) + \frac{g^2}{4\pi^2}(-\partial^2\phi)(-\partial^2\phi).$ (B-2)

上述$\phi$势的存在是使该模型具有精确可解性所必需的，正如我们将在稍后所示[eq. (18)]。

我们使用的厄米$\gamma$矩阵满足（欧几里得）关系

$\{\gamma_\mu, \gamma_\nu\} = 2\delta_{\mu\nu}, \quad \gamma_5 = \gamma_0\gamma_1\gamma_2\gamma_3.$ (B-3)

拉格朗日$\mathcal{L}_1(\psi, \bar{\psi}, \phi)$在全局阿贝尔群和手性阿贝尔群下不变

$\psi \rightarrow e^{i\alpha}\psi, \quad \psi \rightarrow e^{i\gamma_5\beta}\psi, \quad (\alpha, \beta) \in \mathbb{R},$ (B-4)

在经典层面上具有诺特守恒流：

$\partial_\mu(\bar{\psi}\gamma^\mu\gamma^5\psi) = 0, \quad \partial_\mu(\bar{\psi}\gamma_\mu\psi) = 0.$ (B-5)

在路径积分框架内，与拉格朗日$\mathcal{L}_1(\psi, \bar{\psi}, \phi)$相关的数学模型的相关函数生成泛函由以下给出

$Z[J, \eta, \bar{\eta}] = \frac{1}{Z[0, 0, 0]} \times \int D[\phi]D[\psi]D[\bar{\psi}] \times \exp\left(-\int d^4x[\mathcal{L}_1(\psi, \bar{\psi}, \phi) + J\phi + \bar{\eta}\psi + \bar{\psi}\eta](x)\right).$ (B-6)

为了将四维中的手性异常路径积分玻色化技术（如Refs. [2]和[3]中所述）推广开来，我们首先将完整的狄拉克算子重写为以下合适的形式：

$\not{D}[\phi] = i\gamma_\mu(\partial_\mu + ig\gamma_5\partial_\mu\phi) = \exp(ig\gamma_5\phi)(i\gamma_\mu\partial_\mu)\exp(ig\gamma_5\phi).$ (B-7)

现在我们像二维情况一样进行，通过在拉格朗日$\mathcal{L}_1(\psi, \bar{\psi}, \phi)$中进行手性变量变换，将铁子场与伪标量场$\phi(x)$解耦：

$\psi(x) = \exp(ig\gamma_5\phi(x))\chi(x), \quad \bar{\psi}(x) = \bar{\chi}(x)\exp(ig\gamma_5\phi(x)). \quad \text{(B-8)}$

另一方面，由狄拉克算子$D[\phi]$的特征向量定义的铁子测度$D[\psi]D[\bar{\psi}]$在手性变换下不变形，并产生一个非平凡的雅可比行列式，如我们从以下关系中所见

$\int D[\psi]D[\bar{\psi}] \exp \left[ - \int d^4x (\bar{\psi} \mathcal{D}[\phi]\psi)(x) \right] = \det(\mathcal{D}[\phi]) = J[\phi] \int D[\chi]D[\bar{\chi}] \exp \left( - \int d^4x (\bar{\chi}\gamma_\mu\partial_\mu\chi)(x) \right). \quad \text{(B-9)}$

这里$J[\phi] = \det(\mathcal{D}[\phi]) / \det(\mathcal{D}[\phi=0])$是该雅可比行列式的显式表达式。

值得指出的是，该模型表现出轴向异常的出现，这是$J[\phi]$非平凡性的结果，即，$\partial_\mu (\bar{\psi}\gamma_\mu\gamma_5\psi)(x) = (i\delta/\delta\phi J[\phi])(x)$。

因此，为了实现模型Eq. (B-6)的完整玻色化，我们面临着计算$J[\phi]$的问题。

因此，让我们精确计算四维铁子行列式$\det(\mathcal{D}[\phi])$。为了计算它，我们引入一组插值于自由狄拉克算子和相互作用狄拉克算子$D[\zeta|\phi]$的一参数狄拉克算子族：即，

$D^{(\zeta)}[\phi] = \exp(ig\gamma_5\zeta\phi)(i\gamma_\mu\partial_\mu)\exp(ig\gamma_5\zeta\phi) \quad \text{(B-10)}$

与$\zeta \in [0, 1]$。

此时，我们通过在耦合常数$\bar{g} = ig$中进行解析延拓，引入算子$D^{(\zeta)}[\phi]$的厄米延拓。必须执行此过程，以便通过固有时方法定义泛函行列式，因为只有这样$(\mathcal{D}^\zeta[\phi])$才能被视为一个（正）哈密顿量。

该模型耦合常数中这种解析延拓的理由在于，典型的相互作用能量密度（如$\bar{\psi}\gamma^\mu\gamma_\mu\partial^\mu\psi$）在闵可夫斯基时空中是实的，但在欧几里得时空中进行延拓后会变成复数。因此，上述解析耦合延拓必须在狄拉克泛函行列式的固有时正则化中进行。

利用性质

$\frac{d}{d\zeta} \mathcal{D}^{(\zeta)}[\phi] = \bar{g}\gamma_5 \phi \mathcal{D}^{(\zeta)}[\phi] + \mathcal{D}^{(\zeta)}[\phi]\bar{g}\gamma_5\phi, \quad \text{(B-11)}$

我们可以写出泛函行列式的以下微分方程（参见Ref. [4]和第3章）：

$\frac{d}{d\zeta} \ln \text{Det } \mathcal{D}^{(\zeta)}[\phi] = 2 \lim_{\epsilon \to 0+} \int d^4x \text{Tr} \{ \langle x | \bar{g}\gamma_5 \phi \exp\{-(\mathcal{D}^{(\zeta)}[\phi])^2\} | x \rangle \}, \quad \text{(B-12)}$

其中Tr表示对狄拉克指数的迹。

$\exp\{-(\mathcal{D}^{(\zeta)}[\phi])^2\}$的对角部分具有渐近展开式

$\langle x | \exp\{-(\mathcal{D}^{(\zeta)}[\phi])^2\} | x \rangle \sim_{\epsilon \to 0+} \frac{1}{16\pi^2 \epsilon^2} \left( 1 + \epsilon H_1(\phi) + \frac{\epsilon^2}{2!} H_2(\phi) \right) \quad \text{(B-13)}$

其中Seeley系数由以下给出（参见附录）

$H_1(\phi) = \zeta g \gamma_5 \partial^2 \phi - g \zeta^2 (\partial_\mu \phi)^2 \quad \text{(B-14)}$

和

$H_2(\phi) = 2 \partial^2 H_1(\phi) + 2 \zeta \gamma_5 (\partial_\mu \phi) \partial_\mu H_1(\phi) + 2 [H_1(\phi)]^2. \quad \text{(B-15)}$

通过将Eqs. (B-13)-(B-15)代入Eq. (B-12)，我们最终得到了上述雅可比行列式的结果：

$J[\phi] = J_0[\phi, \epsilon] J_1[\phi]. \quad \text{(B-16)}$

这里$J_0[\phi, \epsilon]$是依赖于紫外线截止的雅可比行列式项

$J_0[\phi, \epsilon] = \exp \left( \frac{g^2}{4\pi^2 \epsilon} \int d^4x (-\partial^2 \phi)(x) \right) \quad \text{(B-17)}$

而$J_1[\phi]$是相关的雅可比行列式有限部分

$J_1[\phi] = \exp \left( -\frac{g^2}{4\pi^2} \int d^4x (-\partial^2 \phi) (-\partial^2 \phi)(x) \right) \times \exp \left( \frac{g^4}{12\pi^2} \int d^4x [(\partial_\mu \phi)^2 (-\partial^2 \phi)](x) \right). \quad \text{(B-18)}$

从Eqs. (B-17)和(B-1)可以看出，（裸）耦合常数$g^2$会发生加法（紫外线）重整化。此外，雅可比行列式项与Eq. (B-2)中选定的势$V(\phi)$相互抵消。

作为所有这些结果的后果，我们有解耦铁子的$Z[J, \eta, \bar{\eta}]$的以下表达式：

$Z[J, \eta, \bar{\eta}] = \frac{1}{Z[0, 0, 0]} \int D[\phi] D[\chi] D[\bar{\chi}] \times \exp \left( - \int d^4x [\frac{1}{2} \bar{\chi}(i\gamma_\mu \partial_\mu) \chi + \frac{1}{2} g_R^2 (\partial_\mu \phi)^2 + \bar{\eta} \exp(ig_R \gamma_5 \phi) \chi + \bar{\chi} \exp(ig_R \gamma_5 \phi) \eta + J \phi(x)] \right). \quad \text{(B-19)}$

这个表达式是我们论文的主要结果，应该与Ref. [2]中分析的二维类似生成泛函进行比较。现在我们可以看到，由Eq. (B-6)给出的量子模型，尽管通过通常的幂次计数和费曼图分析是不可重整化的，但它仍然具有非平凡且精确可解的格林函数。例如，两点铁子相关函数很容易计算并产生了以下结果

$\langle \psi_\alpha(x_1) \bar{\psi}_\beta(x_2) \rangle = S^F_{\alpha\beta}(x_1 - x_2; m=0) \propto \exp[-\Delta(x_1 - x_2; m=0)]. \quad \text{(B-20)}$

这里$\Delta(x_1 - x_2; m=0)$是无质量自由标量传播子的欧几里得格林函数。我们注意到，涉及铁子$\psi(x), \bar{\psi}(x)$和伪标量场$\phi(x)$的相关函数也很容易计算（参见Ref. [2]）。

作为我们论文的结论，让我们评论一下我们所提议的数学欧几里得轴向模型在多大程度上描述了闵可夫斯基时空中的算子量子场论。

在算子框架内，场$\psi(x)$和$\phi(x)$满足以下波动方程：

$i \gamma_\mu \partial_\mu \psi = i g \gamma_5 \gamma_\mu (\partial_\mu \phi) \psi, \quad \phi = \partial_\mu (\bar{\psi} \gamma_\mu \gamma_5 \psi) + \frac{\delta \Delta}{\delta \phi}. \quad \text{(B-21)}$

在纯算子框架中精确求解Eq. (B-21)非常困难，因为该模型具有轴向异常$[\partial_\mu (\bar{\psi} \gamma_\mu \gamma_5 \psi) \neq 0]$。然而，路径积分研究Eq. (B-19)表明，Eq. (B-21)的算子解[以自由（正常序）场表示]由以下给出

$\Psi(x) := \exp[i \gamma_5 \phi(x)] \cdot \chi(x) \quad \text{(B-22)}$

因为可以精确计算上述轴向电流的异常散度，从而选择一个合适的模型势$V(\phi)$，这将导致上述简单的解。

