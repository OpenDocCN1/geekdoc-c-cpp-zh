

不难看出

```
S[\overline{X}^T(\xi_1, \xi_2)] = \frac{1}{2\pi\alpha'}(RT)
+ \frac{1}{2} \int_0^T d\xi_2 \int_0^R d\xi_1 (\partial \overline{X}^T(\xi))^2 + O(\alpha'^2). \quad (4.15-a)

d_h[\overline{X}^T(\xi_1, \xi_2)] = D^F[\overline{X}^T(\xi_1, \xi_2)] + O(\alpha'). \quad (4.15-b)
```

这导出了结果

```
G(C_{[R,T]}) = \exp \left\{ - \frac{1}{2\pi\alpha'} RT \right\}
\times \left( \frac{\det(-\Delta)}{\Omega_{(k,\tau)}} \right)^{\frac{-(D-2)}{2}}. \quad (4.16)
```

注意到在托鲁斯 $\Omega_R(k, \tau)$ 上带有狄利克雷边界条件的拉普拉斯算子函数行列式的显式（非平凡）求值（[7]，第 II 卷）：

```
\left( \frac{\det(-\Delta)}{\Omega_{(k,\tau)}} \right)^{-1/2}
= \frac{1}{(T/R)^{1/2}} \left[ \left( e^{-\frac{4\pi^2 T}{R}} \right)^{-1/24} \right.
\times \left. \prod_{n=1}^{\infty} (1 - e^{-\frac{2\pi n T}{R}})^{-2} \right]. \quad (4.17)
```

可以看出，量子强基态在此一环近似下具有“束缚行为”，其能量为库伦-吕舍项

```
E_{\text{Vacuum}}(R) = \lim_{T \to \infty} \left\{ - \frac{1}{T} \ln G(C_{(R,T)}) \right\} = \left( \frac{R}{2\pi\alpha'} \right) - \left( \frac{\pi(D-2)}{6} \frac{1}{R} \right). \quad (4.18)
```

不幸的是，在此南布-哥托强理论中，这些字符串散射振幅从未以无可争议的形式被求出，除非在 S. Mandelstam 的光锥规范下（[3], [6]）。

作为南布-哥托量子字符串理论上述数学方面的结果，A.M. 波利亚科夫提出了一种新的函数积分方法，以克服上述一些困难。

A.M. 波利亚科夫提案的完整数学阐述将在下一节详细展开（另见第 2 章）。

最后，让我们尝试通过使用等式 (4.12) 给出的符合规范来评估南布-哥托字符串路径积分。在此情况下（即所谓的光锥规范），在引入域 \(\Omega\) 上的复光锥欧几里得坐标后，我们有以下约束

```
\(\partial_+ = \frac{(\partial_{\xi_1} - i\partial_{\xi_2})}{2} = \partial_z \quad \partial_- = \frac{(\partial_{\xi_1} + i\partial_{\xi_2})}{2} = \partial_{\bar{z}}.\)
(4.19)
```

我们有

```
\(\partial_+ X'_\mu \partial_\nu X'_\mu = \partial_- X'_\mu \partial_\nu X'_\mu (\Leftrightarrow \partial_{\xi_1} X'_\mu \partial_{\xi_2} X'_\mu = h_{12} = h_{21} = 0)\)
\(\sqrt{h(X'(\xi'))} = \partial_+ X'_\mu \partial_- X'_\mu (\Leftrightarrow h_{11} = h_{22} = \partial_+ X'_\mu \partial_- X'_\mu).\)
(4.20-a) (4.20-b)
```

在此规范下，对于 \(C = \{\phi\}\)（字符串分区函数）的路径积分等式 (4.4) 采用以下形式（对于简单平凡拓扑曲面 \(g=0\) 的情况）。

```
\(Z = \int d_\mu h[X'_\mu(z)] \exp \left\{ - \frac{1}{2\pi \alpha'} \int_\Omega \left( \frac{dz \wedge d\bar{z}}{2i} \right) \right.\)
\(\times \left. (\partial_+ X'^\mu)(\partial_- X'^\mu)(z, \bar{z}) \right\}\)
\(\times \delta^{(F)}[(\partial_+ X'_\mu \partial_+ X'_\mu)] \times \delta^{(F)}[(\partial_- X'_\mu \partial_- X'_\mu)].\)
(4.21)
```

请注意，在实际使用等式 (4.1) 来评估字符串可观测量平均值时，已经使用了光锥规范等式 (4.20) 上的可观测量，这反过来抑制了上述写出的 delta 泛函的显式使用，确保 Feynman-Wiener 量度 \(d_\mu h[X'_\mu(\xi)]\) 已经在此规范中。

我已证明（[1]），光锥规范上的非线性量度 \(d_\mu h[X'_\mu(\xi)]\) 可以通过 A.M. 波利亚科夫-斯特林格-福川符合异常因子与 Feynman-Wiener 简单加权量度相关联

```
\(d_\mu h[X'_\mu(\xi)] = \left( \prod_{(\mu, z)} d X_\mu(z, z') \right)\)
\(\times \left\{ \frac{\delta^{(4)}(0)}{4} \int_\Omega \ln(h(X_\mu(z, z))) dz d\bar{z} \right\}\)
\(\times \exp \left\{ - \frac{(26-D)}{48\pi} \int_\Omega \frac{dzd\bar{z}}{2} \left[ \frac{\partial_+(\partial_+ X_\mu \partial_- X_\mu) \cdot \partial_-(\partial_+ X_\mu \partial_- X_\mu)}{(\partial_+ X_\mu \partial_- X_\mu)^2} \right] (z, \bar{z}) \right\}.\)
(4.22)
```

因此可以看出，只有在 \(D = 26\) 时，纯玻色子南布-哥托字符串才由字符串域 \(\Omega\) 上的无质量标量场描述，如果正式使用 Bollini-Giambiagi 维数正则化方案为蝌蚪 Feynman 图分配单位值\(^{1)}\) [1]，(4)，通过对 \(\Omega = R^2\) 上二维（数学定义不良）无质量标量场的不完全理解的 Feynman 图论（即所谓的 Coleman 定理 ([1]))。

然而，可以遵循 Virasoro-Sakita 提案，使用标量顶点来评估字符串散射振幅，而无需为规范固定技术细节烦恼（[3]）。

因此，我们使用等式 (4.21) 的路径积分，用于 \(\Omega = R^2\)，以便在 \(D = 26\) 时评估闭合字符串（标量）N 点散射振幅（与 \( \delta^{(2)}(0) = 0 \)）

```
\(\begin{aligned} A(\rho_1^\mu, \cdots, \rho_N^\mu) = \frac{1}{Z} \bigg\{ \int D^r [X_\mu(\xi)] \exp \left[ - \frac{1}{\pi \alpha'} \int_{R^2} (\partial X_\mu \cdot \partial X_\mu)(\xi) d^2 \xi \right] \\ \times \left[ \int_{R^2} d^2 \xi_j \prod_{j=1}^N \exp(i p_\mu^j \cdot X_\mu(\xi_j)) \right] \bigg\}. \end{aligned} \quad (4.23)\)
```

由于等式 (4.23) 正式上是一个高斯泛函积分，我们可以将标量顶点重写为字符串向量位置源（\( i = \sqrt{-1} \)）

```
\(\begin{aligned} \left( \prod_{j=1}^N \exp(i p_\mu^j X_\mu)(\xi_j) \right) \\ = \exp \left\{ i \left[ \sum_{j=1}^N \int_{R^2} (\rho_\mu^j \delta^{(2)}(\xi - \xi_j)) X_\mu(\xi) d^2 \xi \right] \right\}, \end{aligned} \quad (4.24)\)
```

并通过使用维数正则化技术使蝌蚪项消失

```
\(\exp \left\{ - \sum_{j=1}^N (\rho_\mu^j)^2 (-\Delta)^{-1} (\xi_j, \xi_j) \right\} = 1. \quad (4.25)\)
```

得到的结果是在 \( R^{26} \) 中的维内齐亚诺 N 点振幅（[3], [6]）

```
\(\begin{aligned} A(\rho_1^\mu, \cdots, \rho_N^\mu) = \int_{R^N} d^2 \xi_1 \dots d^2 \xi_N \\ \times \prod_{i<j}^N \left( |\xi_i - \xi_j| \frac{(\alpha' p^i \cdot p^j)}{\pi \alpha'} \right) \end{aligned} \quad (4.26)\)
```

## 4.3 南布-哥托外形路径字符串

另一个重要的经典局部微分同胚不变曲面泛函，与量子色动力学 (QCD) ($SU(\infty)$) 字符串（[1]）密切相关，即所谓的外形泛函，它由曲面平均曲率的平方定义（参见等式 (4.9)），与 $\gamma \in R$

```
$$\mathcal{F}_{ext}(S) = \gamma^2 \int_{\Omega} [\sqrt{h}(\Delta_h X_\mu)^2](\xi)d^2\xi. \quad (4.27)$$
```

让我们向面积泛函等式 (4.1) 添加子泛函，并考虑相关的字符串路径积分传播子等式 (4.4)（在曲面 $S_c$ 的平凡拓扑扇区中）。

```
$$\begin{aligned} \overline{\mathcal{G}}(C) &= \int_{X_\mu(\xi)|_{\xi \in \partial C} = C(\sigma)} d_\mu[X_\mu(\xi)] \\ &\times \exp \left\{ - \frac{1}{2\pi \alpha'} \int_{\Omega} (h(X_\mu(\xi)))^{1/2} d^2\xi \right\} \\ &\times \exp \left\{ -\gamma^2 \int_{\Omega} [\sqrt{h}(\Delta_h X_\mu)^2](\xi) d^2\xi \right\}. \end{aligned} \quad (4.28)$$
```

请注意，即使使用光锥字符串坐标系统，仍然存在一个非多项式相互作用的二维 $SO(D)$ 标量场理论。

即

```
$$\begin{aligned} \overline{G}(C) = \int d_h \mu[X'_\mu(z, \bar{z})] \\ \times \exp \left\{ - \frac{1}{\pi \alpha'} \int_{\Omega} dzd\bar{z} \left( \frac{1}{2} (\partial_+ X'^\mu) (\partial_- X'^\mu) \right) (z, \bar{z}) \right\} \\ \times \exp \left\{ -\gamma^2 \int_{\Omega} dzd\bar{z} \left\{ \frac{(\partial_+^2 X'^\mu)(\partial_-^2 X'_\mu)}{(\partial_+ X'^\mu)(\partial_- X'^\mu)} \right\} \right\} \\ \times \delta^{(F)}[(\partial_+ X'^\mu \cdot \partial_- X'^\mu)] \\ \times \delta^{(F)}[(\partial_- X'^\mu \cdot \partial_- X'^\mu)]. \end{aligned} \quad (4.29)$$
```

然而，可以通过将字符串量子轨迹视为平坦度量周围的小扰动，像以前一样正式地评估散射振幅（参见等式 (4.23)）。结果是与南布-哥托相比的下列一环字符串标量散射振幅

