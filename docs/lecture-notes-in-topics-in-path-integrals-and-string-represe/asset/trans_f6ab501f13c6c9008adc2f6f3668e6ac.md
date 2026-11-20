

现变为

```
I_2 = \exp \left\{ \frac{1}{4} \tilde{G}_0^{c_0} \tilde{G}_0^{c_0} \tilde{G}_0^d \tilde{G}_0^d \mathcal{L}_{abel} \frac{(g^2 V) \times (g^2 V)^{-1/2}}{[g^2 V + (g^2 s^2)]^{N/2}} \right\} \quad \text{(A.6)}
```

注意 \( N \to \infty \)，我们有主渐近极限

```
\frac{(g^2 V)^{1/2}}{[g^2 V + (g^2 s^2)]^{1/2}} \sim \frac{(g^2 V)^{1/2}}{(g^2 V)^{1/2}} \to 1. \quad \text{(A.7)}
```

值得回顾的是

```
\prod_{a=1}^{N^2-N} (d\tilde{G}_0^a d\tilde{G}_1^a) = \left\{ [g^2 V + \frac{(g^2 S)^2}{N/2}]^{-\frac{(N^2-N)}{4}} \right\} \left( \prod_{a=1}^{N^2-N} d\tilde{G}_0^a d\tilde{G}_1^a \right) \quad \text{(A.8)}
```

```
\prod_{\substack{a=1 \\ \mu \neq 0}}^{N^2-A} dG_\mu^a = \left\{ (g^2 V)^{-\frac{(N^2-N)}{4}(D-2)} \right\} \times \left( \prod_{\substack{a=1 \\ \mu \neq 0}}^{N^2-A} \tilde{G}_\mu^a \right) \quad \text{(A.9)}
```

我们还补充了关于恒规范场非阿贝尔Stokes定理的评论

```
W[C] = \text{Tr}_{SU(N)} \left( \mathbb{P} \left\{ e^{ig \oint_c A_\mu dx_\mu} \right\} \right)
= \frac{1}{N} \text{Tr}_{SU(N)} \left( \mathbb{P} \left\{ e^{ig \oint F_{\mu\nu} (dx^{\mu\nu})} \right\} \right)
= \frac{1}{N} \text{Tr}_{SU(N)} \left( \mathbb{P} \left\{ e^{(i)g} g[A_\mu, A_\nu] - S \right\} \right) \{ \delta_{\theta 0} \delta_{\theta 1} \}
= \frac{1}{N} \text{Tr}_{SU(N)} \left\{ -1 g^2 S[A_0, A_1]_- + \frac{(g^2 S)^2}{2} [A_0, A_1]^2 + ... \right\}
N \sim \exp \left\{ + \frac{(g^2 S)^2}{2N} \text{Tr}_{SU(\infty)} ([A_0, A_1]^2) \right\} \quad \text{(A.10)}
```

作为我们在大N下对Wilson环评估的最后一点，在恒规范场构型的背景下，我们指出在D = 2（二维情况，无需考虑耦合常数的维度跃迁现象，上述评估直接导出Wilson环的面积行为。（评论原始来自Bollini-Giambiagi）。然而，重要的是要牢记，使用轴向规范 \( A_0^a = 0 \) 可以相当直接地得到这样的结果，并且更重要的是，它显示了二维纯杨-米尔斯量子（扰动）理论的非动力学行为。在D = 3时，我们的SU(∞)-恒规范场模型产生电荷屏蔽而非色荷禁闭（Wilson环的长度行为）。最后，对于D > 4，我们有一个无限体积消失的Wilson环，这反过来表明R^D（D > 4）中的杨-米尔斯理论是一个平凡的QFT，取代了通常错误但始终被争论的D > 4杨-米尔斯理论的不可重整化性。

## 1.6 参考文献

- [1] Luiz C.L. Botelho - “QCD(U(Nc)) 弦的临界弦波方程。（一些评论）”, Int. J. Theor. Phys. (2009) 48 - 2715-2725.
- [2] Luiz C.L. Botelho - “Polyakov紧致QED中R^n的电荷禁闭”, Int. J. Theor. Phys. (2009) 48 - 1695-1700.
- [3] Luiz C.L. Botelho - “玻色和费米路径积分表示方法 - 量子场理论中的连续随机几何”, Nova Science, New York - (2008).
- [4] T. Eguchi 和 H. Kawai - “大N规范理论中动力学自由度的约简”, Phys. Rev. Lett., vol. 48, 1063 (1982).
- [5] Luiz C.L. Botelho - “QCD(SU(∞))的禁闭行为和渐近自由 - 恒规范场路径积分分析”, Eur. Phys. J. 44, 267-276 (2005).
- [6] Luiz C.L. Botelho - “平凡性 - 外部强U(∞)味恒定噪声场存在下SU(Nc)费米子年代学的量子退相干”, Int. J. Theor. Phys. (2010) 49 - 1684-1692.
- [7] M.N. Chernodub 等 - “关于杨-米尔斯真空的色电（超）导率”, arXiv: 1212.3168 v 1 [hep-ph], 2012年12月13日.
- [8] Claude Itzykson & Jean-Michel Drouffe - “统计场理论”, 第2卷, Cambridge Monographs on Mathematical Physics, 1991.

- Luiz C.L. Botelho - 研究文章 - “基于函数积分形式主义的Polyakov量子曲面理论基础及应用”, International Scholarly Research Network ISRN High Energy Physics, vol. 2012, Article ID674985, doi: 10.5402/2012/674985.
- [9] N.N. Bogoliubov, A.A. Logunov 和 I.T. Todorov - “公理化量子场理论导论” - 数学物理专著系列 - Benjamin/Cummings Publishing Company Inc. - 美国, 1978.

本页故意留空

## 基于函数积分形式主义的Polyakov量子曲面理论基础及应用

### 2.1 引言

自七十多年前诞生以来，非阿贝尔规范理论已显示为对强相互作用进行现实描述的最有前途的数学形式主义，甚至其超对称版本的表述也已成为统一物理学的一个有吸引力的尝试。

在强相互作用中，介子量子激发的图像，例如，是分配给一对夸克-反夸克时空轨迹经典构型的波函数泛函，该构型界定了连接两个粒子对的所有时空非阿贝尔胶子通量曲面（所有拓扑类型）：即著名的't Hooft-Feynman平面图（[1]）。

因此，在非阿贝尔规范理论的这一法拉第线框架中，将著名的量子Wilson环或与SU(N_c)杨-米尔斯量子场理论中给定时空Feynman夸克-反夸克闭合轨迹C相关的（量子）全纯因子直接视为动力学变量或波函数，在数学表述中似乎颇具吸引力。即

$$\psi[C] = \langle W[C] \rangle = \left\langle \frac{1}{N_c} \left\{ \text{Tr}_{SU(N_c)}^{(c)} \left[ \text{P} \left( \exp \left( i g \oint_C A_\mu dx_\mu \right) \right) \right] \right\} \right\rangle$$ (2.1)

这里 $\langle \cdot \rangle$ 由杨-米尔斯量子路径积分定义，$A_\mu(x) = A_\mu^i(x)\lambda_c$ 表示量子化的杨-米尔斯（胶子）连接。

因此，为新波函数Eq. (2.1)寻找环空间动力学方程（至少在形式层面上，不考虑那些著名的紫外线“重整化问题”）。然而，格点杨-米尔斯理论已表明，具有符号结构的“弦解”形式为

```
\psi[C] = \sum_{S, \partial S=C} \left[ \left\{ \exp \left( - \frac{1}{2\pi \alpha'} A(S) \right) \right\} \Phi^{QCD}[C] \right\} \quad (2.2)
```

其中 \sum_{S, \partial S=C} 表示对所有由C界定、具有所有拓扑类型的曲面S进行的Feynman-Wiener连续求和；\alpha' 是强相互作用物理的基本常数，称为Regge斜率参数（[1]）；A(S) 是在样本曲面S上“评估”的面积泛函；\Phi[C] 是一个泛函，可能与曲面S上存在（中性）非阿贝尔2D内在费米子结构有关，称为Elitzur费米子泛函（[1]）。

由eq. (2.1)-eq. (2.12)可知，非阿贝尔规范理论（甚至其超对称版本（[2]]））最好重新表述为随机曲面（弦理论）中的动力学。

本章的目的是在充分的技术细节中，结合我们的原创改进，介绍A.M. Polyakov（[1]）的工作，以在2D引力背景下且仅考虑平凡曲面拓扑的情况下，为eq. (2.2)赋予精确的路径积分含义。

我们还详细给出了eq. (2.2)在纯曲面背景下Nambu-Goto通常情况的路径积分含义，所有这些新结果均归功于我们自己（[1]）。

本章组织如下：在§2.2中，我们回顾经典曲面理论的一些基本结果。在§2.3中，我们阐述Polyakov精确可解的物理玩具模型框架。在§2.4中，我们阐述Nambu-Goto理论（我们的结果）。

### 2.2 经典（玻色）曲面理论的基本结果

给定曲面S，其边界为曲线C并嵌入欧几里得时空R^D，通常由向量场X_\mu(\xi_1, \xi_2) (\mu = 1, ..., D) 和与S拓扑兼容的给定二维域\Omega（在曲面光滑性假设的情况下）来描述。还要求该向量场（今后称为曲面向量位置场）在\Omega边界上受限时应为C的重参数化（X_\mu(\xi_1, \xi_2)_{\partial \Omega} = C）。

与给定曲面向量位置(X_\mu(\xi_1, \xi_2))相关的Nambu-Goto面积泛函由通常的黎曼积分给出，其中(\xi_1, \xi_2) := \xi：

```
A(S_C) = \int_{\Omega} (\det \{h_{ab}(\xi)\})^{1/2} d^2\xi \quad (2.3)
```

