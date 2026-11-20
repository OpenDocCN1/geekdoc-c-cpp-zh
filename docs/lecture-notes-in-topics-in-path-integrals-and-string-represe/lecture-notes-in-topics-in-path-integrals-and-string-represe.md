# 路径积分与弦表示专题讲义







本页故意留空









致我的阿佛洛狄忒、美人鱼和宁芙，包括“汉娜·内尔玛”——我的妻子

本页故意留空

## 前言

从1978-1984年起，强相互作用理论-数学物理学家们一直在通过字符串路径积分来寻求处理非阿贝尔测距理论的解析形式主义，并取得了一定成功。基本思想非常简单：为SU(∞)量子威尔逊环写出环波方程，至少在形式数学层面上，涉及环泛函导数的严格数学含义以及严格（扰动或非扰动）欧几里得量子杨-米尔斯度量——并尝试求解它——至少对某类合适的曲面求解；通过字符串路径积分。

这些想法已在我之前的专著《玻色子和费米子路径积分表示方法——量子场论中的连续随机几何》中得到充分阐述。Nova Science Publishers, Inc. NY, 2009及其中的参考文献。

我在这一系列关于该主题的非正式讲义中的目的是介绍作者在2007年后关于该问题的原创研究和进展；主要基于作者在2007-2015年期间在国际学术期刊上发表的经过修订和扩充的论文。

撰写本系列讲义所采用的方法与我们之前的讲义系列/研究专著([1])相同：我的阐述旨在简洁，并特别旨在发人深思。它是非正式的，面向研究生，应用导向的风格也预期能激发数学家参与解决和分析该主题的问题。

英语使用笨拙，以及无疑存在的打字和拼写错误，反映了作者在使用高级英语语法方面的局限。欢迎读者的批评和意见。

CNPq访问研究员 – 资助164438/2015-7 – IMECC-坎皮纳斯大学，圣保罗，巴西。

- [1] Botelho, Luiz C.L., 玻色子和费米子路径积分表示方法，量子场论中的连续随机几何，Nova Science Publishers, Inc., 纽约，美国，ISBN: 978-1-60456-068, (2009)。

PS. 特别感谢Waldyr Rodrigues教授赞助我在UNICAMP的研究工作。



此页故意留空

# 玻色自由弦与非超对称 QCD(SU(∞))：常规测度场路径积分研究

我们在 QCD(SU(∞)) 的一个约简动力学模型中研究了若干概念，该模型由常规测度场杨-米尔斯路径积分定义，涉及 QCD(SU(∞)) 中弦表示的有效性及禁闭问题。

## 1.1 引言

近年来，人们一直在探索将非超对称量子色动力学重新表述为弦理论 ([1], [2], [3]) 的方法，从而处理强相互作用 QCD 模型中的复合强子结构 ([3])。所有这些尝试的共同思想是将完全有序的非超对称相位因子表示为弦路径积分，这无疑比通常由测度势描述的非阿贝尔测度理论更明确地考虑了其几何背景。

实现 QCD 中 Wilson 环算子这种弦表示的另一种主要协议是使用 't Hooft 对非超对称量子杨-米尔斯理论中颜色数量的尚未完全理解的大数限制。

本章的目的是评估两个异号静电荷之间的静电势，基于常规测度场杨-米尔斯的有效约简量子动力学方法 ([3])，这些结果无疑预期与 E. Witten 关于 QCD(SU(∞)) 动力学由常规测度 SU(∞) 主场配置主导的旧猜想的有效性相关 ([4], [5], [6])。这些研究在本章第 2 节中介绍。在第 3 节中，我们介绍了 QCD(SU(∞)) 约简常规测度场模型的相关 QCD(SU(∞)) 环波方程，并建议将自由玻色弦作为这个约简环波方程的解 ([7])。我们继续研究，并详细计算了基于著名的 Nambu-Goto 弦路径积分 ([8]) 的 Regge 坡弦常数一环近似中的夸克-反夸克静电势。1

最后在第 4 节中，我们还通过介绍向量-标量色单态夸克电流 ([6],[8]) 的路径积分评估研究，展示了该常场模型框架的动态方面的一些研究。

在继续之前，让我们首先重现两段关于当前如何在格点近似之外定量处理杨-米尔斯场问题的启发性论述：

- 1 – 引用自 A. Jaffe 和 Edward Witten。

非阿贝尔测度理论的经典性质在既定数学方法的范围之内，而且，非阿贝尔测度理论在过去二十年里在纯数学中发挥了非常重要的作用，尤其是在三维和四维 ($C^\infty$-可微) 流形的研究中。

另一方面，人们尚未拥有四维时空中量子测度理论的数学完整示例，甚至没有四维非阿贝尔量子测度理论的示例。

- 2 – 与基于 Maldacena 猜想和超弦理论的纯弦全息方法相关，引用 V. Rivasseau (Math-ph/0006017) 关于超弦背后一般哲学的观点似乎很有趣。

当今理论物理的主流观点认为，场论只是一种有效（近似！）理论，而超弦或其变体 M-理论是自然（包括 QCD）基本全局理论的最佳候选者。

然而，这种超弦理论尚未得到直接实验证实；它（无疑）已与数学家开辟了一个新界面，主要集中在几何和拓扑（$C^\infty$-流形）的概念和思想上，代数和几何主导于分析和计算方面。

幸运的是，存在格点测度理论，尽管它在很大程度上仍是现象学的，但它在实验强子质量谱方面产生了一些“精确”结果，正如已被指出的那样。





由 F. Wilczek 提出 (Nature 456, 449, 2008)。仅通过输入一些介子（\(\pi, \mu, \Sigma\)）质量就足够了，即使在 QED 的语境下，只需要精细结构常数 \(\alpha = \frac{e^2}{4\pi\hbar c} \sim \frac{1}{137}\) 作为输入。

再次在本章中，我们试图为 QED 实现一个通用协议，现在将我们的简化模型作为大 \(N_c\) 下的 QCD 有效理论，并将普遍输入参数作为胶子凝聚物 \(\langle 0|\text{Tr}(F^2)|0\rangle_{SU(\infty)}\) ([7])。

## 1.2 连续体上 Eguchi-Kawai 模型的静态束缚势

在 \(R^4\) 上探测 \(SU(N)\) 欧几里得杨-米尔斯玻色子场论的非扰动真空 ([1]) 时，基本的测距不变可观测量是 Wilson 环量子平均值

\(\langle W[C] \rangle = \frac{\int d\mu[A] W[C]}{\int d\mu[A]}\) (1.1)

其中环平行输运的 \(SU(N)\)-值矩阵由以下给出

\(W[C] = \frac{1}{N} \text{Tr}_{SU(N)\mathbb{P}} \left\{ \exp \left[ i g \oint_C A_\mu(x) dx_\mu \right] \right\}\) (1.2)

并且 \(d\mu[A]\) 表示由 Feynman 处方正式给出的杨-米尔斯路径积分度量

\(d\mu[A] = \left( \prod_{x \in R^4} (dA(x)) \right) \times \exp \left( -\frac{1}{4} \int_{R^4} \text{tr}(F_{\mu\nu}^2(A))(x) d^4x \right).\) (1.3)

测距连接 \(A_\mu(x)\) 和场强 \(F_{\mu\nu}(x)\) 明确给出如下

\(F_{\mu\nu}(x) = (\partial_\mu A_\nu - \partial_\nu A_\mu + ig[A_\mu, A_\nu]_-)(x)\)
\(A_\mu(x) = A_\mu^a(x)\lambda_a\) (1.4)

\(SU(N)\) 生成元 \(\{\lambda_a\}_{a=1,\dots,N^2-1}\) 被假设为厄米矩阵，并满足以下著名的矩阵关系

\([\lambda^a, \lambda^b] = if_{abc}\lambda_c\)
\(\text{Tr}(\lambda_a \lambda_b) = \frac{\delta_{ab}}{2}\)
\(f^{abc} f^{ebc} = N \delta^{ad}\) (1.5)

在我们对连续体上 Eguchi-Kawai 模型的提案中，我们引入了静态夸克-反夸克对的时空追踪器 \(C_{(R,T)}\)，它们相距距离 $R$ 并具有（欧几里得）时间演化 $0 \le x_0 \le T$ ($R^4 = \{(x_0, \vec{x}), \vec{x} \in R^3\}$)。因此，我们面临在大 \(N_c\) 极限下 ([5], [6]) 以及在物理时空 \(R^4\) 上，对恒定测距场构型计算路径积分 eq. (1.1) 的问题。

让我们简要回顾我们之前的框架。

我们首先将完整的无限时空 \(R^4\) 缩减为有限体积时空 \(\Omega\)。这一步骤使我们的“缩减”路径积分在数学上定义明确。

这个有限体积时空被假设由 \(p\) 个特征体积（“大小”）\(V = L^4\) 的四维超立方体叠加而成。

我们矩形 \(C_{(R,T)}\) 所围成的面积 \(S[C_{(R,T)}]\) 满足当 \(p\) 很大时 \(S[C_{(R,T)}] \sim qL^2\)。显然 \((S[C])^2 \le \text{vol}(\Omega)\)。因此，我们的整数 \(q\) 和 \(p\) 应满足 \(q \le \sqrt{p}\)，这是后续需要牢记的重要界限。

我们改进的大 \(N\) 极限将以这种方式定义，即已经考虑到强耦合常数的 QCD-杨-米尔斯维度跃迁基本现象，这是一种完全非扰动现象，类似于 Weinberg-Salam 理论中的希格斯质量机制。因此，我们通过我们有限体积时空的关系定义有效的 \(SU(\infty)\) 耦合常数

\(\lim_{N \to \infty} \left( \frac{g^2 N}{L^2} \right) \left( \frac{g}{L^2} \right) < \infty.\) (1.6)

值得注意的是，对于 $p \to \infty$，无限体积极限应根据底层的 \(N_c \to \infty\) 极限来取。即

\(\frac{g}{p} \equiv a \to 0\) (1.7)

\(\lim_{N \to \infty \atop a \to 0} g^2 \left( \frac{Na}{L^2} \right) = (g_\infty)^2_{\text{dim}}\) (1.8)

这里 $L^2$ 是一个物理有限面积参数，预期与著名的 QCD 面条真空 ([7]) 的域面积大小相关。

在这些初步评论之后，我们必须求解下面写出的不变恒定测距场 \( SU(\infty) \) 矩阵路径积分：

\( W_{SU(\infty)}[C_{(R,T)}] = \left\{ \lim_{N \to \infty} \frac{1}{W(0)} \times \left[ \int_{-\infty}^{+\infty} \left( \prod_{a=1}^{N^2-N-1} \prod_{\mu=0}^{D-1} d^D A_\mu^a \right) \right] \right. \)
\( \times \Delta_{Fp}[A_\mu] \exp \left( + \frac{g^2}{4} V \text{Tr} \left( [A_\mu, A_\nu]^2 \right) \right) \)
\( \left. \times \left( \exp \frac{[g^2 S[C_{(R,T)}]]^2}{2} \cdot \frac{1}{N} \text{Tr}_{SU(N)} \left( [A_0, A_1]^2 \right) \right) \right\} \).
(1.9)

为了计算 \( SU(N) \)-不变恒定测距场路径积分 eq. (1.9)，我们使用 Bollini-Giambiagi Cartan 矩阵分解 ([5])

\( A_\mu = B_\mu^a H_a + C_\mu^b E_b \)
(1.10)

其中 \( SU(N) \) 李代数的 Cartan 基 \(\{H_a, E_a\}\) 具有特殊的计算性质 ([5], [6])

- a) 对于 \( a, b = 1, 2, ..., N-1 \)
  \( [H_a, H_b]_- = 0 \)。
  (1.11)

- b) 对于 \( b = \pm 1, \pm ... \pm \frac{N(N-1)}{2} \)
  \( [H_a, E_b]_- = r_a(b) E_b \)。
  (1.12)

- c) 对于 \( a = 1, 2, ..., \frac{N(N-1)}{2} \)。
  \( [E_a, E_{-a}] = \sum_{\ell=1}^{N-1} r_\ell(a) H_a \)。
  (1.13)

- d) 对于 \( a \neq -b, a, b = \pm 1, \pm ... \pm \frac{N(N-1)}{2} \)
  \( [E_a, E_b]_- = N_{ab} E_{a+b} \)。
  (1.14)

在这个杰出的李代数基中，可以通过简单选择连接 eq. (1.10) 上的所有 \( N \)-阿贝尔分量 \( B_\mu^a \) 为零，来轻松固定 \( SU(N) \)-值不变矩阵路径积分上的测距。

\( B_\mu^a = 0 \).
(1.15)

因此，预期 Faddeev-Popov 项 \(\Delta_{FP}[A_\mu]\) 在 \(N \to \infty\) 极限下 eq. (1.16)-eq. (1.8) 处应被淬火，即 ([5])

\(\lim_{N \to \infty} \Delta_{FP}[A_\mu] \to 1\) (1.16)

无论如何，在我们对 \(SU(\infty)\)-矩阵值不变路径积分的这种近似评估中，我们将 Faddeev-Popov 淬火行列式取为单位（注意，评估自由度缩减路径积分的程序通常在处理例如 \(SU(N)\) 格路径积分上的费米子自由度时实现 ([3]))。我们将在此采用该程序。

通过汇总上述所有结果，得到以下结果 eq. (1.9)，从现在起它由一般欧几里得时空 \(R^D\) 上的 \(SU(N)\) 恒定测距场构型定义

\(W[C_{(R,T)}] = \frac{1}{W[0]} \times \left\{ \int_{-\infty}^{\infty} \left[ \prod_{a=1}^{N^2-D-1} \prod_{\mu=0} dG_\mu^a \right] \right.\)
\(\left. \exp \left\{ + \frac{1}{2} G_\mu^a G_\nu^b G_\rho^c G_\sigma^d \mathcal{L}_{abcd} \left[ g^2 V + \left( \delta_{\mu 0} \delta_{\nu 1} \frac{[g^2 S][C_{(R,T)}]}{(\frac{N}{2})} \right) \right] \right\} \right\}\) (1.17)

上述矩阵值路径积分可以通过在大 \(N\) 下的重缩放精确计算：即（详情见附录 A）。

- a) 对于 \(\mu \neq 0, 1\): \(G_\mu^a \to G_\mu^a [g^2 V]^{-\frac{1}{4}}\)。

- b) 对于 \(\mu = 0, 1\):

\(G_\mu^a \to G_\mu^a \left[ g^2 + \frac{[g^2 S(C_{(R,T)})]^2}{(\frac{N}{2})} \right]^{-1/4}\) (1.18)

从而导致精确结果

\(W[C_{(R,T)}] = \lim_{N \to \infty} \left\{ \left[ \left( g^2 V + \frac{(g^2 S(C_{(R,T)}))^2}{\frac{N}{2}} \right) - \left( \frac{N^2 - N}{2} \right) \right] \right\}\)

2
\(\mathcal{L}_{abcd} = \left( \sum_{L, F=1}^{N-1} r_L(a) r_L(c) \delta_{i_L c} \delta_{c - b} \delta_{c - b} \right)\)
\(+ (N_{ab} N_{cd} (1 - \delta_{a-c, b}) (1 - \delta_{c-d}) \delta_{a+b, -(c+d)})\)

\(\times (g^2 V)^{-\frac{[N^2-N](D-2)}{4}} \big/ (g^2 V)^{-\frac{(N^2-N)D}{4}} \} \quad (1.19)\)

因此得出以下 \(N \to \infty\) 极限

\(W[C_{R,T}] = \lim_{N \to \infty} \left( 1 + \frac{g^2 S^2 [C_{R,T}]}{(\frac{N}{2}) V} \right) = \lim_{N \to \infty} \left\{ \exp \left[ - \frac{g^2 (N-1) L^2}{L^2} \left( \frac{S^2}{V} \right) \right] \right\}\) (1.20)

对于 \(D=4\)，在我们提出的 \(SU(\infty)\) 无限体积极限 eqs. (1.6)-(1.8) 的语境下，我们的 \(R^4\) Wilson 环表现出“字符串”行为。

\(W[C_{R,T}] = \exp \{ - \frac{g^2(N-1)}{L^2} L^2 \{ \frac{g^2 L^4}{p L^4} \} \} \stackrel{(N \to \infty)}{=} \exp \{ - \frac{g^2 N}{L^2} (\frac{g}{p}) (q L^2) \} \stackrel{(N \to \infty)}{=} \exp \{ - (g_\infty)^2 R T \}\) (1.21)

从 eq. (1.21)，人们得到束缚夸克-反夸克势

\(V(R) = \lim_{T \to \infty} \left( - \frac{1}{T} \log (W[C_{R,T}]) \right) = (g_\infty)^2 R\) (1.22)

导致一种吸引恒力“束缚”静态夸克对，如 K. Wilson 最初在其格测距建模中 ([8]) 所做的那样。

## 1.3 简化模型上夸克间势的 Luscher 修正

在本节中，我们打算表明我们提出的 \(SU(\infty)\) 恒定测距场理论导致自由弦理论路径积分。因此，我们通过弦路径积分显式计算夸克-反夸克势 eq. (1.22) 的下一个非束缚修正。

为了论证该模型中有效低能 QCD 弦表示，我们将考虑连续体上大 \(N\) 极限下恒定测距场的环方程 ([1])。

因此，让我们首先考虑 \(R^4\) 上的一般环 \(C_{xz} = \{ (X_\mu(\sigma))_{\mu=0,1,2,3} ; 0 \le \sigma \le 2\pi \}\)。众所周知，正式地我们有功能环导数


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



人们得到正则化的固有时字符串传播子

```
W[\overline{X}_\mu(\overline{\sigma})] = \int_\varepsilon^\infty dA \exp \left\{ - \left( \frac{A/3}{2\pi \alpha'} \right) \left( \int_0^{(\pi \alpha') \frac{1}{2} t} \left( \frac{d\overline{X}_\mu(\overline{\sigma})}{d\overline{\sigma}} \right)^2 d\overline{\sigma} \right) - \left( \frac{1}{2\pi \alpha' A} \right) \left( \int_0^{(\pi \alpha') \frac{1}{2} t} (\overline{X}_\mu(\overline{\sigma}))^2 d\overline{\sigma} \right) \right\} \times \left( \det - \frac{D}{2} \left( -\Delta_{(\pi \alpha') \frac{1}{2} t A} \right) \right)
(1.59)
```

为了完整起见，我们注意到波动世界表 \( Z^a \) 拉普拉斯行列式及其在矩形 \(\overbrace{0}^{(\pi \alpha') \frac{1}{2} t} \times \overbrace{0}^{A} s\) 上的格林函数的以下精确表达式：

```
\det \left[ -\Delta_{((\pi \alpha') \frac{1}{2} t, A)} \right] = \left( \prod_{n,m} \left[ \left( \frac{2\pi n}{(\pi \alpha') \frac{1}{2} t} \right)^2 + \left( \frac{2\pi m}{A} \right)^2 \right] \right)^{-D/2}
= \left( \frac{(\pi \alpha') \frac{1}{2} t}{A} \right)^{D/2} \exp \left( \frac{\pi}{6} \left( \frac{A}{(\pi \alpha') \frac{1}{2} t} \right) D \right) \times \left( \prod_{n=1}^\infty \left[ 1 - \exp \left( \frac{2\pi n A}{(\pi \alpha') \frac{1}{2} t} \right) \right]^{-2D} \right);
(1.60-a)
```

```
(-\Delta)^{-1}_{((\pi \alpha') \frac{1}{2} t, A)} (\overline{\sigma}, \overline{\sigma}', s, s')
= -\frac{1}{2} \left\{ \sum_{n,m=-\infty}^{+\infty} \left( \frac{e^{\frac{2 i \pi (n \overline{\sigma} - m \overline{\sigma}')}{(\pi \alpha') \frac{1}{2} t}}}{\left( \frac{2\pi n}{(\pi \alpha') \frac{1}{2} t} \right)^2 + \left( \frac{2\pi m}{A} \right)^2} \right) \right.
\left. \times \left[ \cos \left( \frac{2\pi m}{A} (s - s') \right) - \cos \left( \frac{2\pi m}{A} (s + s') \right) \right] \right\}
(1.60-b)
```

因此，在不考虑函数行列式 eq. (1.60-a) 的贡献，并从现在起考虑 \(\sigma'^a = 1\) 的情况下，我们得到 N 点欧几里得标量介子格林函数：

```
\tilde{G}_{(0)}(P_1^{ik}, \dots, P_N^{i_N k_N}) = -\frac{1}{2} \times \left\{ \int_{1/\Lambda_{QCD}}^\infty \frac{dt}{t} \int_0^t d\sigma_1 \dots \int_0^t d\sigma_N \left[ \int_\varepsilon^\infty dA \right. \right.
\left. \left. \times F \left( (P_k^\mu \cdot P_k^\mu), A, T; \{ \sigma_1, \dots, \sigma_N \} \right) \right] \right\}.
(1.61)
```

其中，来自 eqs. (1.59)、eq. (1.54)（为简化记号取 \(\pi\alpha' = 1\)，并考虑标量情况 \(\frac{dX^{\mu_1}(\sigma_1)}{d\sigma} \dots \frac{dX^{\mu_N}(\sigma_N)}{d\sigma} \to 1\)）的夸克-反夸克谐振子形式因子由以下结果明确给出：

```
\( F((P_k^\mu \tilde{P}_k^\mu), A, t, \{\sigma_1, \dots, \sigma_k\}) \)
\( = \left( \frac{(3+2A)\sqrt{\frac{2}{A}}}{6\pi \sinh(\sqrt{\frac{2}{A}} t)} \right)^{D/2} \times \exp \left\{ - \frac{3\sqrt{A}}{\sqrt{2}(3+2A) \sinh(\sqrt{\frac{2}{A}} t)} \right. \)
\( \times \left[ \sum_{k=1}^N (P_k^\mu \cdot \tilde{P}_k^\mu) \sinh \left( \sqrt{\frac{2}{A}} (t - \sigma_k) \right) \times \sinh \left( \sqrt{\frac{2}{A}} \right) \sigma_k \right] \right\} \quad (1.62)\)
```

非常重要的是要指出，eq. (1.62) 给出的我们的“玩具模型”具有正确的结构，在经分析延续到闵可夫斯基空间后，根据 Hall 和 Wightman 定理 [(9)]（\(2\pi\alpha' = 1\)）可以生成洛伦兹不变散射振幅。即：

```
\( G_{(\lambda QQ_D)}^\dots (P_1^{\mu_1} \dots P_N^{\mu_N}) = F_{(\lambda QQ_D)} (P_k^\mu \tilde{P}_k^\mu) \quad (1.63)\)
```

现在值得读者注意的一点是，在直接应用费曼路径积分 eq. (1.50) 来表示在外部测距场 [(3)] 中具有费米子自由度的粒子的传播子时应当小心。可以通过对费米子行列式求平方并现在使用玻色子有色粒子的明确定义的固有时形式 [(3)] 来避免这种操作性路径积分过程。即（参见 eq. (1.51)）：

```
\( \det \ddagger (D(igA + J) D(igA + J)) \)
\( = \det \ddagger (D^\dagger (igA + J) D(igA + J)) \)
\( \times \det \left( \mathbf{1} - \frac{ig}{4} [\gamma^\mu, \gamma^\nu] (D^* D)^{-1} (igA + J) \times F_{\mu\nu} (igA + J) \right) \quad (1.64)\)
```

由于克莱因-戈登玻色子传播子可以用 \(SU(N)\) 归一化全态因子表示为

```
\( (D^\dagger (igA_\mu + J_\mu) D (igA_\mu + J_\mu)) (x_1, x_2) \)
\( = N \left\{ \int_0^\infty dt \left. \frac{X(t)=x_2}{X(0)=x_1} D[X(\sigma)] e^{-\int_0^t \int_0^\sigma \dot{X}^2(\sigma) d\sigma} \right\} \right. \)
\( \times \psi_{x_1 x_2} [C, A] \times \Phi_{x_1 x_2} [C, J] \quad (1.65)\)
```

这里，非阿贝尔动力学和阿贝尔矢量外源的相位因子明确定义为

```
\(\psi_{x_1 x_2}[C, A] = \left[ \frac{1}{N} \mathbb{P} \left( \exp ig \oint_0^t A_\mu(X(\sigma)) dX^\mu(\sigma) \right) \right]\)

\(\Phi_{x_1 x_2}[C, J] = \left[ \exp \left( \oint_0^t J_\mu(X(\sigma)) dX^\mu(\sigma) \right) \right]\)

(1.66)
```

因此，大 \(N\) 下生成泛函 eq. (1.51) 的最终表达式在取杨-米尔斯路径积分平均之前，很容易用固有时形式写成

```
\(\ell g \left\{ \text{det}^{\frac{1}{2}} \left( D^\mu (igA + J) D (igA + J) \right) \right\}\)

\(= - \frac{1}{N} \left\{ \int_0^\infty \frac{dt}{t} \int d^4 x_1 \int d\mu [C_{x_1 x_2}] \right.\)

\(\left. (\text{Tr}_{SU(N)} \Psi_{x_1 x_2}[C, A]) \Phi_{x_1 x_2}[C, J] \right\}\)

\(- \left\{ \sum_{n=2}^\infty \left( \frac{1}{2} \right)^{n-1} \left( \frac{1}{1/N} \right)^n \right.\)

\(\left. \int d^4 x_1 \dots d^4 x_n \int_0^\infty (dt_1 \dots dt_n) \int d\mu [C_{x_1 x_2}] \right.\)

\(\left. d\mu [C_{x_n x_1}] \times \text{Tr}_{\text{Dirac}} [ (\gamma_{\mu_1} \gamma_{\nu_1}) \dots [ (\gamma_{\mu_n} \gamma_{\nu_n}) ] \right.\)

\(\left. \times \text{Tr}_{SU(N)} \left( \frac{\delta}{\delta \sigma_{\mu_1 \nu_1}(x_1)} (\psi_{x_1 x_2}[C, A] \Phi_{x_1 x_2}[C, A]) \right. \right.\)

\(\left. \left. \dots \dots \frac{\delta}{\delta \sigma_{\mu_n \nu_n}(x_n)} (\psi_{x_n x_1}[C, A] \Phi_{x_n x_1}[C, A]) \right) \right\} \right\}\)

(1.67)
```

这里引入了 Migdal-Makeenko 环导数 ([3])

```
\(\frac{\delta}{\delta \sigma_{\mu\nu}(X(\overline{\sigma}))} = \lim_{\epsilon \to 0} \int_{-\epsilon}^{\epsilon} d\zeta \zeta \frac{\delta^2}{\delta X_\mu(\overline{\sigma} + \frac{\zeta}{2}) \delta X_\nu(\overline{\sigma} - \frac{\zeta}{2})}\)

(1.68)
```

这反过来具有将路径轨迹 \(C_{x_1 x_2}\) 分割的几何含义，这与旧双弦理论中的连接和分割图景非常相似（在取 \(SU(\infty)\) 极限到我们的常数测距场模型中，如本章第 3 节的 eq. (1.31) 或 eq. (1.35) 所示）。

另一个值得注意的点是 eq. (1.67) 中的展开参数是色数 \(N\)，但现在出现于

```
\(\left( \frac{1}{1/N} \right)^{+n} .\)
```

结论：我们可以从这项工作中看到，在 QCD 物理学中又一次寄希望于底层弦动力学能够正确处理欧几里得非阿贝尔测距-阿贝尔测距理论在其禁闭相中的数学-计算方面，这里由非扰动真空的假设非零能量 ($|0\rangle tr(F^2)|0\rangle \neq 0$) 所标志。（关于此假设的解析表达式，参见 eq. (1.27)）

此时，让我们指出，我们对 QCD-Eguchi-Kawai 约简模型的弦表示是一个自由玻色子弦。然而，如果考虑进入完整杨-米尔斯路径积分的测距连接的下一个非恒定全时空变量校正/涨落，就会引导至 $QCD(SU(\infty))$ ([3]) 的自避费米子完整结构，其中外在弦作为 $QCD(SU(\infty))$ 的有效玻色子弦表示（第 3 章）。

最后，我们大致可以说，我们的路径积分在 $SU(\infty)$ 下，但我们当然处于纯量子杨-米尔斯场的某种 $\frac{1}{D}$ 展开的背景下，带有非扰动真空。不幸的是，著名的格点 QCD 的 $\frac{1}{D}$ 展开在连续体上尚未推广甚至尚未被很好理解。我们希望我们的工作应该是朝这个方向迈出的一步。

## 1.5 附录 A

让我们考虑这一项

```
$J_1 = \exp \left\{ \frac{1}{4} G_0^a G_0^b G_0^c G_0^d \mathcal{L}_{abcd} \times \left[ g^2 V + \frac{(g^2 S)^2}{(N/2)} \right] \right\}$ (A.1)
```

重新缩放后

```
$G'_{0,i} = \tilde{G}'_{0,i} \left[ g^2 V + \frac{(g^2 S)^2}{(N/2)} \right]^{-\frac{1}{4}}$ (A.2)
```

结果为

```
$I_1 = \exp \left\{ \frac{1}{4} \tilde{G}_0^a \tilde{G}_0^b \tilde{G}_0^c \tilde{G}_0^d \mathcal{L}_{abcd} \right\}$ (A.3)
```

然而，形式为“混合”项的

```
$I_2 = \exp \left\{ \frac{1}{4} G_0^a G_0^b G_0^c G_0^d \mathcal{L}_{abcd} (g^2 V) \right\}$ (A.4)
```

在重新缩放下

```
$G'_{2f} = \tilde{G}'_{2f} [g^2 V]^{-\frac{1}{4}}$ (A.5)
```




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

# 基于函数积分形式主义的Polyakov量子曲面理论基础及应用

## 2.1 引言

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

## 2.2 经典（玻色）曲面理论的基本结果

给定曲面S，其边界为曲线C并嵌入欧几里得时空R^D，通常由向量场X_\mu(\xi_1, \xi_2) (\mu = 1, ..., D) 和与S拓扑兼容的给定二维域\Omega（在曲面光滑性假设的情况下）来描述。还要求该向量场（今后称为曲面向量位置场）在\Omega边界上受限时应为C的重参数化（X_\mu(\xi_1, \xi_2)_{\partial \Omega} = C）。

与给定曲面向量位置(X_\mu(\xi_1, \xi_2))相关的Nambu-Goto面积泛函由通常的黎曼积分给出，其中(\xi_1, \xi_2) := \xi：

```
A(S_C) = \int_{\Omega} (\det \{h_{ab}(\xi)\})^{1/2} d^2\xi \quad (2.3)
```



with \(h_{ab}(\xi) = (\partial_a X^\mu \partial_b X_\mu)(\xi)\) denoting the metric tensor induced on the surface \(S_C\) (rigorously induced on the surface-manifold tangent bundle) by the parametrization \(\{X_\mu(\xi)\}\).

The most important property of the functional eq. (2.3) is its invariance under the (formal) group of the reparametrizations of \(S\). Namely:

\[
(\xi_1, \xi_2) = (\varphi_1(\xi'_1, \xi'_2), \varphi_2(\xi'_1, \xi'_2))
\]
\[
X'_\mu(\xi') = X_\mu(\varphi(\xi')) \quad (2.4)
\]

here \(\varphi(\xi')\) denotes a two-dimensional intrinsic \(C_1\) vector field on \(\Omega\) with everywhere non-zero Jacobian.

Formal Euler-Lagrange equations associated to the surface action functional eq. (2.3) are easily written and produce the boundary value problem on \(\Omega\) for each \(\mu\)-component (\(\mu = 1, ..., D\))

\[
\Delta_h X^\mu(\xi) = 0
\]
\[
X^\mu(\xi)|_{\xi \in \partial \Omega} = C^\mu \quad (2.5)
\]

where \(\Delta_h\) denotes the second order elliptic operator called Laplace-Beltrami associated to the metric \(h_{ab}(\xi)\) (\(h(\xi) = \text{det}\{h_{ab}(\xi)\}\))

\[
\Delta_h = \left( \frac{1}{\sqrt{h}} \partial_a (\sqrt{h} h^{ab} \partial_b) \right) (\xi) \quad (2.6)
\]

If one now chooses the conformal gauge for the surface \(h_{ab}(\xi) = e^{\varphi(\xi)} \delta_{ab}\), formally one obtains that the surface vector position satisfies the Dirichlet problem in \(\Omega\).

\[
\Delta_{h=\delta_{ab}} X^\mu(\xi) = 0
\]
\[
X^\mu(\xi)|_{\xi \in \partial D} = C^\mu \quad (2.7)
\]

The solution of the above mentioned potential problem can be exactly given by conformal complex variable theory methods ([2] - Chapter 1).

Note that eq. (2.7) produces minimal surfaces (i.e. classical surfaces which minimize the area functional locally) as the associated classical surfaces actions on the Nambu-Goto theory eq. (2.3). Note that all the above displayed discussion remains correct for the case of general topological genera (i.e. \(\chi(S) = -\frac{1}{4\pi} \int_\Omega (\sqrt{g} R(h)) d\xi^2 \neq 0\); here \(R(h)\) denoting the scalar of curvature associated to the induced metric \(h_{ab}(\xi)\)).

However at the classical level, there is a quadratic area functional due to Howe-Brinck-Polyakov equivalent to the above result related to the classical aspects of the Nambu-Goto action. It is the functional associated to a theory of D scalar classical massless fields on \(\Omega\) but interacting with intrinsic (new) dynamical degrees of freedom given by the infinite-dimensional manifold of two-dimensional metrical structures on \(\Omega\).

The classically equivalent area action functional is now given by the massless fields \(\{X^\mu(\xi)\}\) gravitational content

\[
\overline{\mathcal{A}}(S_C) := \frac{1}{2\Omega} \int_\Omega (\sqrt{g} g^{ab} \partial_a X^\mu \partial_b X_\mu)(\xi) d^2\xi \quad (2.8)
\]

where \(\{g_{ab}(\xi)\}_{a,b=1,2}\) belongs to the infinite-dimensional space-manifold of all possible metrics admissible by the surface \(S\) - the famous exactly soluble string Polyakov model.

That more rich (from a dynamical point of view) surface action functional is now invariant (formally) under the extended group of surface reparametrizations (the group of local diffeomorphism of the surface \(S\)).

\[
\xi'_a - \xi_a = \delta \xi_a = \mathcal{E}_a(\xi)
\]
\[
\delta X_\mu(\xi) = \mathcal{E}_a(\xi) \partial^a X_\mu(\xi)
\]
\[
\delta g_{ab}(\xi) = (\nabla_a \mathcal{E}_b + \nabla_b \mathcal{E}_a)(\xi) \quad (2.9)
\]

Here the surface's reparametrization vector fields \(\{\mathcal{E}_a(\xi)\}\) are such that \((\nabla^a \mathcal{E}_a)(\xi) = 0\), a necessary restriction in order to take out from the above written reparametrizations all those which act as simple metrical re-scalings. Note that we have imposed further the vector field \(\mathcal{E}_a(\xi)\) vanishing at the boundary of \(S\) (i.e. \(\mathcal{E}_a(\xi)|_{\partial \Omega} \equiv 0\)). The covariant derivative is usually defined by the Christoffel symbols associated to the given metric tensor \(\{g_{ab}(\xi)\}\).

\[
(\nabla_a \mathcal{E}_b)(\xi) = (\partial_a \mathcal{E}_b - \Gamma_{ab}^c \mathcal{E}_c)(\xi) \quad (2.10\text{-a})
\]
\[
\Gamma_{ab}^c(\xi) = \frac{1}{2} \{g^{cd}(\partial_a g_{bd} + \partial_b g_{ad} - \partial_d g_{ab})\}(\xi) \quad (2.10\text{-b})
\]

In the important case where the metric field \(g_{ab}(\xi)\) has the conformal form \(g_{ab}(\xi) = e^{\varphi(\xi)} \delta_{ab}\), the above written objects take the simple forms below written

\[
\Gamma_{ab}^c(\xi) = \frac{1}{2} \delta^{cd} e^{-\varphi} [\partial_a \varphi \delta^c \delta_{bd} + \partial_b \varphi \delta^c \delta_{ad} - \partial_d \varphi \delta^c \delta_{ab}]
\]
\[
= \frac{1}{2} (\partial_a \varphi) \delta^c_b + \frac{1}{2} (\partial_b \varphi) \delta^c_a - \frac{1}{2} (\partial_c \varphi) \delta_{ab} \quad (2.11\text{-a})
\]
\[
\nabla_a \mathcal{E}_b = \partial_a \mathcal{E}_b - \frac{1}{2} (\partial_a \varphi) \mathcal{E}^c \delta_{ab} - \frac{1}{2} [(\partial_a \varphi) \mathcal{E}_b - (\partial_b \varphi) \mathcal{E}_a] \quad (2.11\text{-b})
\]

Note that one has in addition to the usual reparametrization invariance, one further pivotal (point dependent) new symmetry called the Weyl conformal symmetry which acts solely on the new degree of freedom (with \(\lambda(\xi) > 0\)), crucial for the exactly model solubility.

\[
g_{ab}(\xi) \rightarrow \lambda(\xi)g_{ab}(\xi) \quad (2.12)
\]

The classical motion equations associated to the Howe-Brinck-Polyakov functional are easily written down:

\[
\Delta^{ab} X^\mu(\xi) = 0
\]
\[
X^\mu(\xi)|_{\partial\Omega} = C^\mu
\]
\[
T_{ab}(\xi) = (\partial_a X_\mu \partial_b X^\mu - \frac{1}{2} g_{ab} g^{cd} \partial_c X^\mu \partial_d X_\mu)(\xi) = 0 \quad (2.13)
\]

From the last classical motion equation (2.13) for the intrinsic metric field, one obtains the result

\[
g_{ab}(\xi) = \overline{\lambda}(\xi)(\partial_a X_\mu \partial_b X^\mu)(\xi) \quad (2.14)
\]

where the unknown scale \(\overline{\lambda}(\xi)\) can be formally fixed to be the function \(\overline{\lambda}(\xi) = 1\) on the interior of \(\Omega\).

\[
(g_{ab}(\xi))_{\partial\Omega} = (g_{ab}(\xi))_{\partial\Omega} = \delta_{ab} \quad (2.15)
\]

Another important classical surface functional, probably related to the still not completely understood functional \(F^{QCD}[C]\) on eq. (2.2) is the so-called extrinsic functional which is defined by the square of the surface mean curvature (see eq. (2.6))

\[
(\mathcal{H}^2(S)) = (\Delta_{ab} X^\mu)^2 = \left\{ -\frac{1}{\sqrt{h}} \partial_a (\sqrt{h} h^{ab} \partial_b) (X^\mu) \right\}^2 \quad (2.16)
\]

Namely

\[
\mathcal{F}_{extr}(S) = \int_\Omega \sqrt{h} ((\Delta_{ab} X^\mu)^2(\xi)) d^2\xi \quad (2.17)
\]

In the Polyakov's version of two-dimensional \(\Omega\) quantum gravity, the above functional can be replaced by the fourth-order scalar field action

\[
\mathcal{F}_{extr}[X^\mu(\xi), g_{ab}(\xi)] = \int_\Omega (\sqrt{|g|} \Delta_{ab} X^\mu)^2(\xi) d^2\xi
\]
\[
+ \int_\Omega (\sqrt{g} \lambda^{ab} (g_{ab}(\xi) - h_{ab}(\xi, X^\mu)))(\xi) \quad (2.18)
\]

where \(\lambda^{ab}(\xi)\) denote Lagrange multipliers ensuring that at the classical level \(g_{ab}(\xi) = (\partial_a X^\mu \partial_b X_\mu)(\xi)\).

Boundary conditions to be imposed on the complete action \( A(S) + \mathcal{F}_{ext}(S) \) are mathematically subtle in order to guarantee the good mathematical property of strong ellipticity of the associated boundary value problem ([3] - Chapter 5).

For instance, if one considers the case \( g_{ab} = \delta_{ab} \) and the associated biharmonic operator

\[
(\Delta X^\mu)^2 = \frac{\partial^4 X^\mu}{\partial \xi_1^4} + 2 \frac{\partial^4 X^\mu}{\partial \xi_1^2 \partial \xi_2^2} + \frac{\partial^4 X^\mu}{\partial \xi_2^4} \quad (2.19\text{-a})
\]

one can associate the following system of boundary operators

\[
X^\mu(\xi)|_{\partial \Omega} = C^\mu(\xi) \quad (2.19\text{-b})
\]
\[
-\frac{\partial}{\partial n} X^\mu(\xi)|_{\partial \Omega} = C^\mu(\xi)
\]

Here the meaning of \( C^\mu \) is not so clear as an independent dynamical parameter of the loop \( C \) (string).

In the following discussions we will always regard the fourth-order actions as effective actions coming from the integrating out fermionic intrinsic degrees of freedom ([1]).

We leave it to our readers to prove the Green's formula for the fourth-order problem eq. (2.19)

\[
\int_\Omega (f \Delta^2 g) d^2\xi = \int_\Omega (g \Delta^2 f) d^2\xi + \int_{\partial \Omega} (-f \Delta \frac{\partial g}{\partial n} + \frac{\partial f}{\partial n} \Delta g + g \frac{\partial}{\partial n} \Delta f - \frac{\partial g}{\partial n} \Delta f) \, ds \quad (2.20)
\]

As a further comment and just for the reader's curiosity, one has an analogue of representing (at least locally) two-dimensional harmonic functions on \( \Omega \) by analytic complex variable functions; one still has the following representation (not unique) for biharmonic functions (the Goursat representation - 1898)

\[
\mathcal{V}(\xi_1, \xi_2) = \text{Re}\{ \nabla \varphi(z) + \rho(z) \} \quad (2.21)
\]

where \( z = \xi_1 + i \xi_2 \) and \( (\varphi(z), \rho(z)) \) a pair of complex variable analytic functions on \( \Omega \).

If the surface \( S \) is on \( R^3 \) and given in "nonparametric form" \( X^3 = f(X^1, X^2) \), we can introduce as parametric coordinates \( \xi^1 = X^1, \xi^2 = X^2 \) and obtain as a result convenient for computations (exercises for the diligent reader), the Gauss curvature given explicitly by

\[
R(h_{ab}) = (1 + f_{X^1}^2 + f_{X^2}^2)^{-2} \cdot \text{det}\{f_{ab}(X^1, X^2)\} \quad (2.22\text{-a})




关于平均曲率，有以下结果：

$$H = (1 + f_{X_1}^2 + f_{X_2}^2)^{-3/2} \times \{(1 + f_{X_2}^2)f_{X_1 X_1} - 2 f_{X_1} f_{X_2} f_{X_1 X_2} + (1 + f_{X_1}^2)f_{X_2 X_2}\}$$ (2.22-b)

值得回顾的是，在嵌入于 $R^3$ 的曲面 $S$ 的重要情况下（在曲面统计物理学中有用），但采用一般参数化：

$$X^1 = X^1(\xi_1, \xi_2); X^2 = X^2(\xi_1, \xi_2); X^3 = X^3(\xi_1, \xi_2);$$

面积泛函和曲面外形泛函的表达式可以明确给出（留给勤奋的读者作为练习！）

$$A(S) = \int_\Omega (\sqrt{EG - F^2}) d^2\xi$$ (2.23-a)
$$\mathcal{F}_{ext}(S) = \int_\Omega H^2 d^2\xi$$ (2.23-b)

其中曲面对象由以下给出：

$$E = (\frac{\partial X^\mu}{\partial \xi_1}, \frac{\partial X^\mu}{\partial \xi_1}); F = (\frac{\partial X^\mu}{\partial \xi_1}, \frac{\partial X_\mu}{\partial \xi_2}); G = (\frac{\partial X^\mu}{\partial \xi_2}, \frac{\partial X_\mu}{\partial \xi_2}); H = \frac{1}{(EG - F^2)} (ED'' - 2D'F + DG); D = \frac{1}{\sqrt{EG - F^2}} \begin{vmatrix} X^1_{\xi_1 \xi_1} & X^2_{\xi_1 \xi_1} & X^3_{\xi_1 \xi_1} \\ X^1_{\xi_1} & X^2_{\xi_1} & X^3_{\xi_1} \\ X^1_{\xi_2} & X^2_{\xi_2} & X^3_{\xi_2} \end{vmatrix} D' = \frac{1}{\sqrt{EG - F^2}} \begin{vmatrix} X^1_{\xi_1 \xi_2} & X^2_{\xi_1 \xi_2} & X^3_{\xi_1 \xi_2} \\ X^1_{\xi_1} & X^2_{\xi_1} & X^3_{\xi_1} \\ X^1_{\xi_2} & X^2_{\xi_2} & X^3_{\xi_2} \end{vmatrix} D'' = \frac{1}{\sqrt{EG - F^2}} \begin{vmatrix} X^1_{\xi_2 \xi_2} & X^2_{\xi_2 \xi_2} & X^3_{\xi_2 \xi_2} \\ X^1_{\xi_1} & X^2_{\xi_1} & X^3_{\xi_1} \\ X^1_{\xi_2} & X^2_{\xi_2} & X^3_{\xi_2} \end{vmatrix}$$ (2.23-c)

最后我们指出，可以将上述所有结果轻易推广到初始环境空间 $R^D$ 现在是一般黎曼流形 $(M, G_{\mu\nu}(X^i))$ 的一般情况。在这种情况下，“诱导”曲面度量张量 $h_{ab}(X(\xi)) = \partial_a X^\mu(\xi) \partial_b X_\nu(\xi)$ 将被新的“诱导”张量

$$h_{ab}(X(\xi), [G_{\mu\nu}]) = \partial_a X^\mu(\xi) G_{\mu\nu}(X^\gamma(\xi)) \partial_b X^\nu(\xi)$$

在上述公式中取代。这些曲面 $\sigma$-模型的完整经典和量子理论可参见 [1]。

## 2.3 基于 Polyakov 曲面理论的路径积分量子化（或如何在 2D 量子引力存在下量子化 2D 无质量标量场）

在 1.2 节介绍了一些经典曲面理论的基本概念后，我们现在转向 Feynman-Wiener 路径积分形式论中的量子化这一关键问题。

遵循 R.P. Feynman 在路径积分理论——路径积分——历史求和中的理论，对 eq. (1.2) 中（现在的）欧几里得量子（随机）曲面的连续求和应赋予数学意义，这应分别由 Nambu-Goto 情况和 A.M. Polyakov 的以下路径积分给出（参见 eqs. (2.3)–(2.8)）。

$$
G_{NG}(C) = \int_{X_\mu(\xi)|_{\xi \in \partial \Omega} = C_\mu} d\mu[X^\mu(\xi)] \exp \left\{ -\frac{1}{2\pi \alpha'} A(S_c) \right\} \tag{2.24-a} \\
G_P(C) = \int_{g_{ab}(\xi)|_{\xi \in \partial \Omega} = 0 \atop X_\mu(\xi)|_{\xi \in \partial \Omega} = C_\mu} \mathcal{D}\overline{\mu}[X^\mu(\xi), g_{ab}(\xi)] \exp \left\{ -\frac{1}{2\pi \alpha'} \overline{A}(S_c) \right\} \\
\times \exp \left\{ -\mu_0^2 \int_\Omega \sqrt{g(\xi)} d^2\xi \right\} \tag{2.24-b}
$$

这里，\(\alpha'\) 和 \(\mu_0^2\) 是待与理论中某些物理参数识别的常数。注意，\(\alpha'\) 具有逆质量平方的量纲。并且 \([\mu_0^2] = [\alpha']^{-1}$。重要的是要指出，Feynman-Wiener 路径测度 \(d\mu[X^\mu(\xi)]$ 和 \(\mathcal{D}\overline{\mu}[X^\mu(\xi), g_{ab}(\xi)]$ 必须以这种方式定义，以便在两种描述的局部微分同构群作用下完全不变（参见 eq. (2.4) 和 eq. (2.9)）。

我们现在旨在明确计算 A.M. Polyakov 的积分 eq. (2.24-b)。作为第一步，人们回顾到我们对内在度量场 \(g_{ab}(\xi)$ 施加了“波动”的零 Dirichlet 边界条件 \(g_{ab}(\xi)|_{\partial \Omega} = 0)$。这使我们得到表面动力学权重泛函的有效作用

$$
\overline{A}(S_c) = \frac{1}{2} \int_\Omega (\nabla g X^\mu (-\Delta_g) X_\mu(\xi)) d^2\xi. \tag{2.24-c}
$$

由于在经典层面，度量场解耦（可以将其选为 \(g_{ab} = e^\sigma \delta_{ab}$ 的形式），并考虑通常的经典加量子分解 \(X_\mu(\xi) = X_\mu^{CL}(\xi) + \sqrt{(\pi \alpha')} X_\mu^q(\xi)$，其中量子修正 \(X_\mu^q(\xi)$ 满足 \(X_\mu^q(\xi)|_{\partial \Omega} = 0$。

经过这些初步考虑，人们被引导去评估以下协变路径积分（在忽略路径积分中经典场贡献之后）

$$
I[g_{ab}] = \int d\mu[X^\mu(\xi)] \exp \left\{ -\frac{1}{2} \int_\Omega (\sqrt{g} X^\mu(-\Delta_g) X_\mu(\xi)) d^2\xi \right\}. \quad (2.24\text{-d})
$$

值得回顾的是，存在一个经典项（一个依赖于环边界 C 的泛函），它来自部分积分，以便在 \(g_{ab} = \delta_{ab}$ 的情况下得到 eq. (2.24)，这显然不满足这些非恒定 \(g_{ab}(\xi)$ 的量子波动性质

$$
Classical Term = \int_\Omega (\partial_a X^\mu_{CL} \partial_a X_\mu^{CL}(\xi)) d^2\xi. \quad (2.25)
$$

eq. (2.24-d) 上的 Feynman-Wiener 测度 \(d\mu[X^\mu(\xi)]$ 必须被选择，以便在 eq. (2.99) 下保持不变。唯一的局部候选由“加权”乘积 Feynman 测度给出 ([1])

$$
d\mu[X^\mu(\xi)] := \prod_{\xi \in \Omega} \left( \sqrt{g(\xi)} dX^\mu(\xi) \right) \quad (2.26)
$$

因此，路径积分 eq. (2.24) 证明是高斯的并且依赖于度量。它给出了直接结果：

$$
I[g_{ab}] = \text{det}^{-D/2}(-\Delta_g). \quad (2.27)
$$

因此，我们已将 Polyakov 路径积分的“明确”评估归约为对上述写出的泛函在所有波动度量场上的泛函积分

$$
I = \int d\mu[g_{ab}] \text{det}^{-D/2}(-\Delta_g) e^{-\int_\Omega J_0 \sqrt{g} d^2\xi}. \quad (2.28)
$$

通过使用我们关于黎曼流形上不变积分的理论 ([1])，可以通过将上述提到的度量 \(d\mu[g_{ab}]$ 定义为以下函数度量（所谓的 De Witt 度量）的（函数）体积元素，从而自动确保微分同构群的保持，其中 \(c \neq -\frac{1}{2}$：

$$
||\delta g_{ab}||^2 = \int_\Omega \left[ \sqrt{g} \left\{ (\delta g_{ab}) (g^{aa'} g^{bb'} + c g^{ab} g^{a'b'}) (\delta g_{a'b'}) \right\} \right] (\xi) d^2\xi \quad (2.29)
$$

让我们选择共形测距固定来成功评估上述度量路径积分 ([1])，但已经考虑了度量的正性

$$
\overline{g}_{ab}(\xi) = e^{\sigma(\xi)} \delta_{ab}. \quad (2.30)
$$

结果，函数无穷小位移 \(\delta g_{ab}(\xi)$ 可以在度量 \(\{g_{ab}(\xi)\}$ 的函数流形上（在形式无限维函数切触丛上）写成以下一般形式

$$
\delta g_{ab}(\xi) = \delta \rho [\xi \overline{g}_{ab}(\xi) + (\nabla_a \mathcal{E}_b + \nabla_b \mathcal{E}_a)(\xi)]. \quad (2.31)
$$

让我们以以下形式重写函数 De-Witt 度量

$$
||\delta g_{ab}||^2 = \int_\Omega (\delta g_{ab}(\xi)) \gamma^{(ab,a'b')} [g_{cd}(\xi)] (\delta g_{a'b'}(\xi)) \quad (2.32-a)
$$

$$
\gamma^{(ab,a'b')}[g_{cd}(\xi)] = (\sqrt{g}(g^{aa'}g^{bb'} + c g^{ab}g^{a'b'}))(\xi) \quad (2.32-b)
$$

由于在二维中度量张量 \(g_{ab}(\xi)$ 只有三个独立分量（\(g_{12} = g_{21}$），度量系数 \(\{\overline{\gamma}_{ij}\}_{1 \le i,j \le 3}$ 实际上是内在 2D 度量场函数流形上的一个 \(3 \times 3$ 矩阵

$$
||\delta g_{ab}||^2 = \int_\Omega \left\{ (\delta g_{11}, \delta g_{12}, \delta g_{22}) \overline{\gamma} \begin{pmatrix} \delta g_{11} \\ \delta g_{12} \\ \delta g_{22} \end{pmatrix} \right\} (\xi) d^2\xi
$$
$$
= \int \left\{ (\delta g_{11})(\overline{\gamma}_{11})(\delta g_{11}) + (\delta g_{12})(\overline{\gamma}_{22})(\delta g_{12}) \right.
$$
$$
\left. + (\delta g_{22})(\overline{\gamma}_{33})(\delta g_{22}) - (\delta g_{11})(\overline{\gamma}_{12} + \overline{\gamma}_{21})(\delta g_{12}) \right.
$$
$$
\left. + (\delta g_{11})(\overline{\gamma}_{13} + \overline{\gamma}_{31})(\delta g_{22}) + (\delta g_{12})(\overline{\gamma}_{23} + \overline{\gamma}_{32})(\delta g_{22}) \right\} (\xi) \times d^2\xi \quad (2.33)
$$

这里，有效 \(\overline{\gamma}$-矩阵的显式表达式通过以下结果与 eq. (2.32-b) 中的表达式相关

$$
\overline{\gamma}_{11} = \gamma^{(11,11)} = c e^\rho (e^{-\rho} \delta^{11} e^\rho g^{11} + c e^{-\rho} \delta^{11} e^{-\rho} g^{11}) = (1+c)e^{-\rho};
$$
$$
\overline{\gamma}_{12} = \gamma^{(11,12)} = 0; \quad \overline{\gamma}_{21} = \gamma^{(12,11)} = 0; \quad \overline{\gamma}_{13} = \gamma^{(11,22)} = c e^{-\rho}
$$
$$
\overline{\gamma}_{31} = \gamma^{(22,11)} = c e^{-\rho}; \quad \overline{\gamma}_{23} = \gamma^{(12,22)} = 0; \quad \overline{\gamma}_{33} = \gamma^{(22,22)} = (1+c)e^{-\rho} \quad (2.34)
$$

因此

$$
\det[\gamma^{(ab,a'b')}] = \det[\overline{\gamma}_{ls}] = \frac{(1+c)^2}{e^{4\rho}} - \frac{c^2}{e^{4\rho}} = (1+2c)e^{-3\rho}. \quad (2.35)
$$

所以，2D 上的 De Witt 度量只有在 \((c \neq -\frac{1}{2})$ 时才是非奇异的。




让我们将通用函数位移 eq. (1.31) 代入 eq. (2.3-c)。
首先我们得到（一开始就可以代入 eq. (2.32-b。

```
$||\delta g_{ab}||^2 = \int_\Omega d^2\xi e^{\epsilon(\xi)} \{ (\delta \varphi g_b^a + \nabla^a \mathcal{E}_b + \nabla_b \mathcal{E}^a) \cdot (\delta \varphi g_b^a + \nabla^b \mathcal{E}_a + \nabla_a \mathcal{E}^b) + 4c(\nabla_a \mathcal{E}^c + \delta \varphi^2) \}$ (2.36)
```

让我们分析涉及共形因子的那些项。
注意到 $\nabla_a g_{cd} = \nabla_c g^{ab} = 0$ 且 $(\nabla_a \mathcal{E}_b) g^{ab} g^{bld} (\nabla_b \mathcal{E}_a) = \nabla^c \mathcal{E}_l \nabla^l \mathcal{E}_{c^l}$，再加上 $\nabla^a \mathcal{E}^a = 0$；$\nabla_a (g^{bd} g_{b^l}) = g^{bdl} \nabla_a \mathcal{E}_l = \nabla_a \mathcal{E}^l$；可得下列结果链，写作

```
$||\delta g_{ab}||^2 = \int_\Omega d^2\xi e^{\epsilon(\xi)} \{ (\delta \varphi g_b^a + \nabla^a \mathcal{E}_b + \nabla_b \mathcal{E}^a) \cdot (\delta \varphi g_b^a + \nabla^b \mathcal{E}_a + \nabla_a \mathcal{E}^b) + 4c(\nabla_a \mathcal{E}^c + \delta \varphi^2) \} (\xi)$
$= \int_\Omega d^2\xi e^{\epsilon(\xi)} \{ (\nabla^a \mathcal{E}_a + \nabla_b \mathcal{E}^b) (\nabla^a \mathcal{E}_a + \nabla_b \mathcal{E}^b) - 2(\nabla^d \mathcal{E}^d)^2 + 2(1+2c)(\nabla^d \mathcal{E}^d + \delta \varphi)^2 \} (\xi)$
$= 2(1+2c) \int_\Omega d^2\xi e^{\epsilon(\xi)} (\nabla^d \mathcal{E}^d + \delta \varphi)^2 (\xi) - 2 \int_\Omega d^2\xi e^{\epsilon(\xi)} \{ \mathcal{E}^a (\nabla^d \nabla_d + [\nabla^b, \nabla_a]) \mathcal{E}_b \}$ (2.37)
```

此处我们使用了分部积分的协变法则 $(g|_{\partial \Omega} = 0)$

```
$\int_\Omega d^2\xi \sqrt{g} f (\nabla_a h) = - \int_\Omega d^2\xi \sqrt{g} (\nabla_a f) h.$ (2.38)
```

因此我们得到完整结果

```
$||\delta g_{ab}||^2 = (1+2c) \int_\Omega d^2\xi \sqrt{g(\xi)} (\delta V(\xi))^2 + \int_\Omega d^2\xi \sqrt{g(\xi)} | (\mathcal{E}_1(\xi), \mathcal{E}_2(\xi)) | \tilde{L} \begin{pmatrix} \mathcal{E}_1(\xi) \ \mathcal{E}_2(\xi) \end{pmatrix} |$ (2.39)
```

其中

```
$\delta V(\xi) = \delta \varphi(\xi) + \overbrace{(\nabla^a \mathcal{E}_a(\xi))}^{=0} = \delta \varphi(\xi)$ (2.40)
```

而作用于坐标变换局部群二维向量场生成元的 Faddev-Popov 算子明确给出为

```
$(\widehat{\mathcal{L}}\mathcal{E})_a = - ((\nabla^d \nabla_d \delta_a^b + [\nabla^b, \nabla_a]) \mathcal{E}_b) (\xi)$ (2.41)
```

因此函数体积元写作如下

```
d\mu[g_{ab}(\xi)] = d^{cov}[\varphi(\xi)]d^{cov}[\mathcal{E}_1(\xi)]d^{cov}[\mathcal{E}_2(\xi)]\det^{-1/2}[\mathcal{L}]. \quad (2.42)
```

此处

```
d^{cov}(\varphi(\xi)) = \prod_{(\xi \in \Omega)} e^{\frac{\varphi(\xi)}{2}} \delta\varphi(\xi) = \prod_{\xi \in \Omega} \delta \left( 2 e^{\frac{\varphi(\xi)}{2}} \right) = D^F \left[ e^{\frac{\varphi(\xi)}{2}} \right] \quad d^{cov}[\mathcal{E}_a(\xi)] = \prod_{\xi \in \Omega} d\mathcal{E}_a(\xi) = D^F[\mathcal{E}_a(\xi)] \quad (2.43)
```

仅出于教学目的，让我们详细计算上述公式中 Faddev-Popov 算子的相关项。

例如，我们有如下示例计算

```
\int_\Omega d^2\xi \sqrt{g} [\nabla_a(\nabla_b\mathcal{E}_b + \nabla_b\mathcal{E}_a) g^{ab} g^{bb'} (\nabla_{a'}\mathcal{E}_{b'} + \nabla_{b'}\mathcal{E}_a) \quad = \left( \int d^2\xi \{ (\nabla[\nabla_a\mathcal{E}_b] g^{ab} g^{bb'} (\nabla_a \mathcal{E}_{b'}) \} (\xi) \right) + \text{similar terms} \quad = \int d^2\xi \sqrt{g} \left[ \frac{g^{bb'} \nabla_a \mathcal{E}_a - \nabla_a(g^{ab'} \mathcal{E}_{b'}) \nabla_a e^{kh}}{(\nabla_b \mathcal{E}_b, \nabla_a \mathcal{E}^a)^{cb}} \right. \quad \left. + \nabla_a \mathcal{E}^b \nabla_b \mathcal{E}^a + \nabla_b \mathcal{E}^a \nabla_a \mathcal{E}^b + \nabla_b \mathcal{E}^a \nabla^b \mathcal{E}_a \right] (\xi) \quad = \int d^2\xi \sqrt{g} \left\{ \mathcal{E}_b (-\nabla^a \nabla_a) \mathcal{E}^b - \mathcal{E}^b (\nabla_a \nabla_b) \mathcal{E}^a \right. \quad \left. - \mathcal{E}^a (\nabla_b \nabla_a) \mathcal{E}^b - \mathcal{E}^a (\nabla_b \nabla^b) \mathcal{E}_a \right\} \quad = - \int d^2\xi \sqrt{g} \left\{ 2 \mathcal{E}_b (-\nabla_a \nabla_a) \delta^{cb} - \frac{2 \nabla_a \nabla_a - 2 \nabla_a \nabla_a + 2 [\nabla, \nabla^a]_-}{(\nabla_b \mathcal{E}_b - \nabla_a \mathcal{E}_a) \nabla_b \mathcal{E}_b} \mathcal{E}^a \right. \quad \left. - 2 \int d^2\xi \sqrt{g} \mathcal{E}_a \left[ (\nabla^c \nabla_c) \delta_{ab} + \frac{(\nabla^c \nabla^c)_{(0)}}{(\nabla_b, \nabla_a)} \right] \mathcal{E}_b \right. \quad (2.44)
```

作为勤奋读者的练习，上述椭圆算子在共形测距下的形式如下（作用于二分量对象）

```
\Delta_{(g=e^{\varphi} \delta_{ab})} = e^{-\varphi(\xi)} \partial \partial_{\bar{z}} \quad \widehat{\mathcal{L}}_{(g=e^{\varphi} \delta_{ab})} = e^{-2\varphi(\xi)} \partial_z (e^{\varphi(\xi)} \partial_{\bar{z}}) \quad (2.45)
```

此处我们引入了复平面记法，上述显示的算子现在作用于复函数（与二分量对象 = 向量场同构）

```
\frac{\partial}{\partial z} = \frac{\partial}{\partial \xi_1} - i \frac{\partial}{\partial \xi_2} \quad (i = \sqrt{-1}) \\
\frac{\partial}{\partial \bar{z}} = \frac{\partial}{\partial \xi_1} + i \frac{\partial}{\partial \xi_2} \\
(2.46)
```

在参考文献 [3] 中，我们给出了下面所考虑的形式（j 为正整数）的椭圆算子的显式计算。

```
\mathcal{L}_j = e^{-(j-1)\varphi(\xi)} \partial (\xi) e^{j\varphi(\xi)} \partial_z .
```

结果是

```
\det_F(\mathcal{L}_j) = \exp \left\{ - \frac{1 + 6j(j+1)}{12\pi} \int_\Omega d^2\xi \frac{1}{2} (\partial_a \varphi)^2(\xi) \right. \\
\left. - \lim_{\epsilon \to 0^+} \frac{1}{2\pi \epsilon} \int_\Omega d^2\xi e^{\varphi(\xi)} \right\} \\
(2.47)
```

让我们指出下列关系的有效性

```
\det_F^{-D/2}(\Delta_{g=e^{2\varphi}\delta_{ab}}) = \det_F^{-D/4} (\mathcal{L}_{j=0}) \\
\det^{+\frac{1}{2}} (\bar{\mathcal{L}}_{g=e^{2\varphi}\delta_{ab}}) = \det^{+\frac{1}{2}} (\mathcal{L}_{j=1}) \\
(2.48)
```

作为该协变 Polyakov 路径积分的最终结果，我们得到 2D 诱导量子引力 Liouville 模型

```
I = \int D^F \left[ e^{\frac{\varphi}{2}(\xi)} \right] \exp \left\{ - \frac{(26-D)}{48\pi} \int_\Omega \frac{1}{2} (\partial_a \varphi)^2(\xi) d^2\xi \right\} \\
\times \left\{ e^{-\mu_\varphi^2 c_n} \int_\Omega e^{\varphi(\xi)} d^2\xi \right\}. \\
(2.49)
```

此处 $\mu_\varphi^2 = \mu_0^2 + \lim_{\epsilon \to 0^+} \frac{(2-D)}{8\pi \epsilon}$。

请注意，上述显示的 Liouville 模型上的量子度量并非通常的平坦 Feynman 度量 $\prod_{\xi \in \Omega} d\varphi(\xi) = D^F[\varphi(\xi)]$，这是 A.M. Polyakov 最初错误地假设的。

因此应将其用规范 Goldstone 玻色子场 $\overline{\mathcal{P}}[\xi] = \left| (e^{\varphi(\xi)})^{1/2} \right|$ 重写，这引导我们得到一种“非紧致” $\sigma$-模型，带有“重整化”质量项

```
I = \int D^F[\overline{\mathcal{P}}(\xi)] \exp \left\{ - \frac{(26-D)}{12\pi} \int_\Omega \frac{(\partial_a \overline{\mathcal{P}})^2}{\overline{\mathcal{P}}^2} d^2\xi - \mu_\varphi^2 \int_\Omega \overline{\mathcal{P}}^2(\xi) d^2\xi \right\} \\
(2.50)
```

并标志着共形群的动态破缺（[1]）。

有时可以正式考虑 eq. (2.49) 路径度量中的变量变换

### 函数雅可比

函数雅可比

```
Functional Jacobian
$$D^F\left[e^{\frac{i}{\hbar}\xi(\xi)}\right] = \overbrace{\det_R\left(e^{\frac{i}{\hbar}\xi}\delta_{ab}\delta(\xi-\xi')\right)D^F[\varphi(\xi)]}^{\text{Functional Jacobian}}$$
$$= \left(\lim_{\epsilon \to 0^+} \exp \ Tr \left[\int g\left(e^{\frac{i}{\hbar}\xi}\delta_{ab}\right)e^{-\epsilon \Delta} g=e^{\epsilon^2}\right]\right) \times D^F[\varphi(\xi)]$$
$$= \lim_{\epsilon \to 0^+} \exp \left\{ \int_\Omega d^2\xi e^{\epsilon(\xi)} \left( \frac{\varphi(\xi)}{2} \right) \left[ \frac{1}{h\pi\epsilon} + \frac{1}{12\pi} R(\varphi) \right] \right\}$$
$$\times D^F[\varphi(\xi)]$$
$$= \lim_{\epsilon \to 0^+} \left\{ \exp \left[ \frac{1}{8\pi\epsilon} \int_\Omega e^{\epsilon(\xi)} \varphi(\xi) d^2\xi \right] \right.$$
$$\times \left. \exp \left[ - \frac{1}{24\pi} \int_\Omega (\varphi(-\Delta)\varphi(\xi)) d^2\xi \right] \right\}$$
$$\times D^F[\varphi(\xi)]$$ (2.51)
```

这将导致与 eq. (2.50) 相同的表达式，但“约化”异常共形系数从 26-D 变为 25-D，前提是可以忽略 eq. (2.51) 中的无穷大项，并且“类 Fujikawa”的函数雅可比评估可以进行得更协变。此时，上述 2D-Liouville-Polyakov 路径积分似乎仅在经典层面有意义，这在形式上等同于在 \(D \to -\infty\) 的极限下评估 \(\varphi(\xi)\)-理论中的所有可观测量（[1]）。在考虑重缩放后可以看出这一点

```
$$\varphi \to \sqrt{\frac{48\pi}{26-D}} \varphi$$
$$D^F[e^{i\frac{\varphi}{\hbar}}] \to D^F[e^{i\sqrt{\frac{48\pi}{26-D}}\varphi}] \xrightarrow{D \to -\infty} D^F[e^0] \sim \text{classical}.$$
```

然而我们应当指出，自1981年诞生以来，关于二维量子引力作为一类定义明确的问题的所有这些问题仍未被充分理解（[1]）。

最后，在强相互作用双重模型理论（壳外散射振幅）的应用中，非常重要的是要在共形测距 \(g_{ab}(\xi) = e^{\epsilon(\xi)}\delta_{ab}\) 下为 Beltrami-Laplace 算子的形式 Green 函数提供一个协变正则化形式。根据 Hadamard 参数解奇异解理论，众所周知，人们有以下-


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



请注意（带有不确定的无限相位！）

```
\frac{\det_F \tilde{P}(A))}{\det_F P(0))} = \frac{\det_F \tilde{P}(A))}{\det_F P(0))} \quad \text{(A-6a)}
```

```
\left| \frac{\det_F \tilde{P}(A))}{\det_F P(0))} \right|^2 = \left| \frac{\det_F \tilde{P}(A))}{\det_F P(0))} \right|^2 \quad \text{(A-6b)}
```

由于我们有结果：

```
(\bar{\partial}(A))^2 = - \partial^2 - 2g A_\mu(\xi) \partial_\mu - g^2 A_\mu^2(\xi)
- \frac{g}{4} [\gamma^\mu, \gamma^\nu] \cdot F_{\mu\nu}(A(\xi)) - g(\partial_\mu A_\mu)(\xi) \quad \text{(A-7)}
```

因此

```
\lim_{t \to 0^+} \langle \{ \exp(-t(\bar{\partial}(A))^2) \} \rangle_\xi \sim \frac{1}{4\pi t} 1_{2 \times 2}
+ \frac{1}{4\pi} \left[ g^2 A_\mu^2 + \frac{g}{4} \sigma^{\mu\nu} F_{\mu\nu} + g \partial_\mu A_\mu - \frac{1}{4}(2g A_\mu)^2 - \frac{1}{2} \partial_\mu(2g A_\mu) \right] , \quad \text{(A-8)}
```

可以直接应用 Romanov-Schwartz 定理（[1]）来为正在分析的函数行列式写出以下（形式的）微分方程

```
= \lim_{\epsilon \to 0^+} 4 \left\{ \int d^2\xi \text{TrDirac}(ig\gamma^5 \phi) \left[ \frac{1}{4\pi\epsilon} + \frac{g}{16\pi} \sigma^{[\mu-\nu]} \overleftrightarrow{F}_{\mu\nu} F_{\mu\nu}(A) \right] \right\} \quad \text{(A-9)}
```

此处

```
A^{(\sigma)} = \sigma \epsilon_{\mu\nu} \partial_\nu \varphi \quad \text{(A-10)}
```

由于 TrDirac(\(\gamma_5\)) = 0，可立即得到结果

```
\left( \frac{\det \bar{\partial}(A)}{\det \bar{\partial}} \right) = e^{-\frac{i\pi}{2} \int (d\xi)^2 \partial^2 \xi} = e^{-\frac{i\pi}{2} \int A_\mu^2(\xi) d^2\xi \times \delta^{(1)}(\partial_\mu A_\mu)} \quad \text{(A-11)}
```

在一般非测距固定情况下，可得到结果：

```
\frac{\det(\bar{\partial}(A))}{\det(\bar{\partial})} = \int D^\mu[\omega(x)] e^{-\frac{i}{2\pi} \int A_\mu(+\partial_\mu \omega)^2 d^2\xi}
= e^{-\frac{i}{2\pi} \int d^2\xi \left[ A_\mu \left( \delta_{\mu\nu} - \frac{\partial_\mu \partial_\nu}{-\partial^2} \right) A_\nu \right] (\xi)} \quad \text{(A-12)}
```

让我们详细展示上述计算

```
\int_0^1 (\ell_g \det(\mathcal{D}(A^{(\sigma)}))^2) d\sigma
= \lim_{\epsilon \to 0^+} \{ \int d^2\xi \text{tr} ( i g \gamma_5 \varphi [ \frac{1}{4\pi\epsilon} + \frac{g}{16} \sigma^{\mu\nu} F_{\mu\nu}(A) ] ) \} \times ( \int_0^1 d\sigma \sigma ) .
```

所以

```
\ell_g \left( \frac{\det(\mathcal{D}(A))}{\det(\phi)} \right) = \frac{g^2}{16\pi} \{ \int d^2\xi \text{Tr}_{\text{Dirac}} ( r^5 ( -2i \mathcal{E}_{\mu\nu} ) \gamma_5 \phi \times F_{\mu\nu}(A) ) \}
= \frac{g^2}{4\pi} \int d^2\xi \phi \mathcal{E}_{\mu\nu} F_{\mu\nu}(A)
= \frac{g^2}{2\pi} \int d^2\xi \phi \partial^2 \phi = - \frac{g^2}{2\pi} \int d^2\xi (\partial \phi)^2 = - \frac{g^2}{2\pi} \int d^2\xi (G_\mu)^2 (A-13)
```

需要注意的是，如果使用了以下自伴的欧几里得 Dirac 算子

```
\tilde{\mathcal{D}}(A) = e^{\epsilon \gamma_5 \phi} (r_{jk} \partial_k) e^{\gamma_5 \phi} (A-14)
```

将会为阿贝尔测距场动态生成的质量项获得一个“塔希昂”（虚质量）项

```
\frac{\det_F \tilde{\mathcal{D}}(A)}{\det \phi} = \exp \{ + \frac{g^2}{2\pi} \int d^2\xi (G_\mu)^2 \} (A-15)
```

此时值得回顾 Seeley 渐近展开

```
\lim_{t \to 0^+} \langle \xi | \exp(-tA) | \xi \rangle
= \frac{1}{4\pi t} \mathbf{1}_{2 \times 2} + \frac{1}{4\pi} \left[ V_0 - \frac{V_\mu^2}{4} - \frac{\partial_\mu V_\mu}{2} \right] (A-16)
```

对于形式上的二阶算子，形式如下在 \( R^2 \) 上

```
A = -\partial^2 - V_k \partial_k - V_0 (A-17)
```

## 2.7 附录 B：在费曼伪经典路径积分框架下的阿蒂亚-辛格指数定理 - 作者原话

在 \( R^N \) 上紧可定向流形的现代几何和拓扑领域中，最受赞誉的（纯）数学定理之一就是所谓的指数定理（[1]）。

另一方面，众所周知，获得此类结果的技术极其复杂，并基于封闭紧可定向 N 维流形上椭圆算子理论中最困难的方面（参见 [2]-第 11 章）。

本节的目的是在一定程度上简化作用于微分形式上的拉普拉斯算子的一个非常重要的指数定理（[3]）。

与最后参考文献 [3] 一样，可以认为，N 维黎曼紧可定向流形 \(\mathcal{M}\) 上作用于微分形式的拉普拉斯算子 \(\Delta_F\) 的指数由称为超迹的对象给出，而该对象又可以写作格拉斯曼（超对称）欧几里得路径积分（[1]）：

index(\(\Delta_F\)) := \(\lim_{h \to 0} \left[ \int \left( \frac{\equiv D_{cov}^X[X^a(s)]}{\prod_{0 \le s \le 1, 1 \le N \le N} \det^{\frac{1}{2}}[g_{\mu\nu}(X^a(s))] dX^\mu(s)} \right) X^\mu(0) = X^\mu(1) \right] \times \int \left( \frac{\equiv D_{cov}^\xi[\xi_{(a)}^i(\epsilon)]}{\prod_{0 \le s \le 1, 1 \le N \le 2N} \det^{\frac{1}{2}}[\delta G(X^a(s))] d\xi_{(a)}^i(s) d\xi_{(a)}^{i*}(s)} \right) \exp \left\{ -\frac{1}{\hbar} \int_0^1 ds \left[ \frac{1}{2} g_{\mu\nu}(X^a(s)) \frac{dX^\mu}{ds}(s) \frac{dX^\nu}{ds}(s) + \frac{i}{2} g_{\mu\nu}(X^a(s)) \left( \xi_{(a)}^i(s) \frac{d}{ds} \xi_{(a)}^i(s) \right) + \frac{1}{8} R_{ijkl}(X^a(s)) (\xi_{(1)}^i(s) \xi_{(2)}^j(s) \alpha^k) (\xi_{(1)}^i(s) \xi_{(2)}^j(s)) \right] \right\}\) (B-1)

现在需要做的一个重要说明是，我们可以自行简化。[4] 关于格拉斯曼复合产物 \(\xi_{(1)}^i(s)\xi_{(2)}^j = \sigma^j(s)\) 的“玻色”行为，如下面的计算易于验证 \([a, b]_- = ab - ba; [a, b]_+ = ab + ba - [AB, CD]_- = A[B, C]_+ D - AC[B, D]_+ + AC[B, D]_+ + [AC, B]_+ D - C[A, D]_+ B\)

\([\xi_{(1)}^i \epsilon_{(2)}^j \cdot \xi_{(1)}^i \epsilon_{(2)}^j]_- = [\xi_{(1)}^i \epsilon_{(2)}^j (\xi_{(1)}^i \epsilon_{(2)}^j) \cdot \xi_{(2)}^i \epsilon_{(1)}^j]_- + [\xi_{(1)}^i \epsilon_{(2)}^j \cdot \xi_{(1)}^i \epsilon_{(2)}^j + \xi_{(2)}^i \epsilon_{(1)}^j]\)
\(= \left\{ \xi_{(1)}^i(\epsilon_{(2)}^j \xi_{(2)}^j(\epsilon_{(2)}^j) \xi_{(2)}^i \epsilon_{(1)}^j) - \xi_{(1)}^i(\epsilon_{(2)}^j \xi_{(1)}^i \epsilon_{(2)}^j) \right\}\)
\(+ \left\{ \xi_{(1)}^i(\epsilon_{(2)}^j \xi_{(2)}^j \epsilon_{(2)}^j) - \xi_{(1)}^i(\xi_{(1)}^i \epsilon_{(2)}^j \xi_{(2)}^j) \right\}\)
\(= 0 + 0 + 0\) (B-2)

基于上述说明 eq. (B-2)，可以用“复合玻色算子”的术语重写格拉斯曼路径积分 eq. (B-1)（[4]）

\(\text{index}(\Delta_F) = \lim_{t \to 0} \int_{X^\mu(0)=X^\mu(1)=\overline{X}^\mu} D_{cov}^F[X^\mu(s)] \int_{\xi_a^i(0)=-\xi_a^i(1)} D^F[\xi_a^i(s)]\)
\(\times \int_{\sigma_a(0)=\sigma_a(1)} D_{cov}^F[\overline{\sigma}_a(s)] \int_{\lambda_a(0)=\lambda_a(1)} D^F[\overline{\lambda}_a(s)]\)
\(\times \exp \left\{ \frac{i}{\hbar} \int_0^1 ds \lambda^i (\dot{\xi}_a^i(s) + \dot{\xi}_a^i(s)) - \sigma_{ik}(s) \right\}\)
\(\times \exp \left\{ - \frac{1}{4\hbar} \int_0^1 \left( \frac{1}{2} R_{ijkl} (X^\alpha(s)) \dot{\xi}_k^i(s) \sigma_a^j(s) \right) \right\}\)
(B-3)

在对格拉斯曼变量 \(\{\xi_a^i(s), \dot{\xi}_a^i(s)\}_{1 \leq i \leq N}\) 进行积分后，得到以下写出的函数行列式作为结果（使用定义 \(\theta(0) = 0\) 证明，此处 \(\theta(s)\) 表示 Heaviside 阶跃函数-分布）

\(\text{det}_{cov} \left[ G_{ij}(X^\alpha(s)) \frac{d}{ds} \delta_{ij} + \lambda_{ik}(s) \right] = 1\) (B-4)

现在 \(\sigma_{ik}\) 函数积分是高斯的，并得出结果

\(\exp \left\{ - \frac{1}{2\hbar} \int_0^1 ds \int_0^1 ds' (\lambda_{ik}(s)) \left[ \frac{1}{2} R_{pqrs} (X_a^\alpha) \right]^{-1}_{(ik)(jf)} \delta(s-s') (\lambda_{jf}(s')) \right\}\) (B-5)

在经典极限 \(\hbar \to 0\) 下，闭合周期量子轨迹 \(X^\mu(0) = X^\mu(s) = \overline{X}^\mu\) 全部归约为它们的初始共同点 \(\overline{\mathbb{T}}^\mu\)。因此，在 \(\hbar \to 0\) 时得到。

\(X^\mu(s) \to \overline{X}^\mu\) (B-6)

\(D_{cov}^F(X^\mu(s)) \to \int_\mathcal{M} d^N(\overline{X}) \cdot \text{det}^3 \left[ G_{\mu\nu}(\overline{X}^\alpha) \right]\) (B-7)

\(\int D_{cov}^F(\lambda_{pg}(s)) \exp \left\{ - \frac{1}{\hbar} \int_0^1 ds \int_0^1 ds' (\lambda_{ik}(s)) \right.\)
\(\left. \left[ R_{A(B)}(X^\alpha(s)) \right]^{-1} \left( \lambda_{j\ell}(s') \right) \right\}\)
\(\to \text{det}^{\frac{1}{2}} \left[ R_{AB}(\overline{X}^\mu) \right] ==: P_f(R_{AB}(X^\mu^\alpha))\) (B-8)




将 eqs. (B-6)-(B-8) 组合在一起，可得作用于紧致可定向 N 维流形上定义的微分形式上的拉普拉斯算子的指数，与 M 所赋予的黎曼结构的著名 Chern 指数成普遍正比。具体而言（拓扑细节见参考文献 [3]）。如果流形边界非空（即开流形），则在流形边界上还有类似的诱导项。

```
index(Δ_f) = ξ_Chern(M) = ∫_M { d^N(T)det[z] (G_μν(T^μ) Pfaffian form of the curvature two-form } x P_f(R_AB(T^μ)) } (B-9)
```

通过将球面 S^{N-1}（带有通常的 R^N 嵌入度量）的 Chern 指数或欧拉-庞加莱特征定义为 1 来调整普遍常数（留给我们的微分几何导向读者作为练习！）。现在已知 ξ_Chern(M) 是整数。

在二维中，eq. (B-9) 归约为黎曼曲面的著名高斯定理及其与欧拉拓扑曲面亏格的联系。

```
index(Δ_f) = χ_Chern(Σ) = ∫_Σ (√g R(g))(T^μ)d^2T = 2π(2 - 2g), (B-10)
```

其中 g 是 Σ 的“洞”的数量。

## 2.8 参考文献

- [1] M. Nakahara - 《几何、拓扑与物理》 - 物理研究生丛书 - 英国物理学会，1990 年，英国。
- [2] Luiz C.L. Botelho - 《数学物理应用微分方程讲义》 - 世界科学出版公司 - 2008 年（新加坡）。
- [3] P. Cartier 和 Cecile De Witt-Morette - 《泛函积分——作用与对称性》 - 剑桥数学物理专著 - 2006 年，英国。
- [4] Luiz C.L. Botelho - 《嵌入流形中的弦理论》 - LJTP，第 49 卷，第 8 期，1886-1893 页，DOI = 10.1007/s10773-010-0371-9，（2010 年）。

## 2.9 附录 C：涡旋存在下的 Thirring 模型路径积分玻色化

最近，在路径积分框架内，二维费米子模型的玻色化已被证明是一种强大的非扰动技术，可用于在没有费米子零模态的情况下精确求解这些模型 [1,2]。

本附录的目的是通过在涡旋场构型存在下对阿贝尔 Thirring 模型进行玻色化，来实现非平凡费米子零模态情况下的路径积分玻色化框架。

让我们首先考虑与带有拓扑电荷 n 的涡旋场相互作用的阿贝尔 Thirring 模型，以开始我们的分析。其欧几里得拉格朗日量由以下给出

```
\mathcal{L}_0(\psi, \bar{\psi}, A_\mu^{(n)}) = i\bar{\psi}\gamma_\mu\partial_\mu\psi + \frac{1}{2}g^2(\bar{\psi}\gamma_\mu\psi)^2 + e\bar{\psi}\gamma_\mu A_\mu^{(n)}\psi
```

其中 (g, e) 为正的模型耦合常数。我们使用的欧几里得厄尔米 γ_μ 矩阵满足以下关系

```
\{\gamma_\mu, \gamma_\nu\} = 2\delta_{\mu\nu} \quad \gamma_\mu\gamma_5 = \epsilon_{\mu\nu}\gamma_\nu \quad \gamma_5 = i\gamma_0\gamma_1 \quad \epsilon_{01} = -\epsilon_{10} = 1
```

而拓扑电荷 n（Chern 数）和长度 R 的涡旋场 A_μ^(n)(x) 为

```
A_\mu^{(n)}(x) = n \frac{1}{R} \frac{1}{R^2 + x^2} \epsilon_{\lambda\mu} x_\lambda.
```

因此，与理论 (1) 关联的生成泛函由以下给出

```
Z[\eta, \bar{\eta}, A_\mu^{(n)}] = \int D[\psi]D[\bar{\psi}] \exp \left( - \int d^2x \mathcal{L}_0(\psi, \bar{\psi}, A_\mu^{(n)}) + \bar{\eta}\psi + \bar{\psi}\eta)(x) \right).
```

为了实现路径积分玻色化测距不变技术 [1,2]，我们将费米子相互作用项改写为 Hubbard-Stratonovich 形式：

```
Z[\eta, \bar{\eta}, A_\mu^{(n)}] = \int D[\psi]D[\bar{\psi}] \exp \left( -\frac{1}{2} \int d^2x B_\mu^2(x) \right)
\times \exp \left( - \int d^2x [i\bar{\psi}\gamma_\mu(\partial_\mu + B_\mu - ieA_\mu^{(n)})\psi](x) \right)
\times \exp \left( - \int d^2x (\bar{\psi}\eta + \bar{\eta}\psi)(x) \right).
```

现在，我们如 [1,2] 所示，通过在 (C-5) 中进行（部分）解耦场变换：

```
\(\psi(x) = [\exp(ig\gamma_5 u)]\chi(x) \quad \bar{\psi}(x) = [\chi \exp(ig\gamma_5 u)](x)\)
\(B_\mu(x) = (g\varepsilon_{\mu\nu}\partial_\nu u)(x).\) (C-6)
```

如 Fujikawa [3] 所示，(C-6) 的变换在费米子部门并非没有代价，因为泛函测度 D[ψ]D[ψ̄] 是由在外部（辅助）阿贝尔场 B_μ 和涡旋拓扑场 A_μ^(n) 存在下的狄拉克算子 D/(B_μ, A_μ^(n)) 的归一化特征向量定义的。

此时我们注意到，在手性变换发生后，新的量子费米子真空由存在拓扑涡旋的费米子理论定义；即 D[χ]D[χ̄] 现在由狄拉克算子 D/(A_μ^(n)) 的特征向量定义，而该算子恰好具有 n 个具有定手性的费米子零模态 [4]。它们的显式表达式为

```
\(\psi_{(0),l}(x) = \left( \frac{1}{2\pi R} \right)^{1/2} \left( \frac{x_1 + ix_2}{R} \right)^{l-1} \binom{h_-(x, A_\mu^{(n)})}{0}\) (C-7a)
```

```
\(\gamma_5 \psi_{(0),l}(x) = \psi_{(0),l}(x)\) (C-7b)
```

```
\(h_\pm(x, A) = \exp \left( ie \int d^2 z \Delta_{m=0}(x-z) (\partial_\mu A_\mu^{(n)} \pm i\varepsilon_{\mu\nu} \partial_\mu A_\nu^{(n)})(z) \right)\) (C-7c)
```

与 \(\Delta_{m=0}(z)\)（红外正则化的）无质量 Klein-Gordon 传播子。相关的雅可比行列式由 [1,2] 给出

```
\(D[\psi]D[\bar{\psi}] = D[\chi]D[\bar{\chi}] \frac{\det D(B_\mu, A_\mu^{(n)})}{\det D(B_\mu = 0, A_\mu^{(n)})}\) (C-8a)
```

```
\(D[B_\mu] = D[u] \times \det(-\partial^2).\) (C-8b)
```

因此，我们面临评估带有零模态的两个狄拉克行列式之比的问题。

遵循 [1,2] 的程序，我们首先引入一组一参数连续的狄拉克算子族，以插值纯涡旋狄拉克算子和由以下表达式定义的 D/(A_μ^(n), B_μ) = iγ_μ((∂_μ + gB_μ + ieA_μ^(n)))

```
\(D^{(\sigma)}(B_\mu, A_\mu^{(n)}) = \exp(ig\gamma_5\sigma u) D/(A_\mu^{(n)}) \exp(ig\gamma_5\sigma u) \quad (0 \le \sigma \le 1).\) (C-9)
```

通过使用适当时间处方来定义 P^(σ)(B_μ, A_μ^(n)) 的泛函行列式（在进行解析延拓 g = -ig 后 [2]）。我们得到结果 log det P^(σ) = 1/2 log det(P^(σ)2)|_{g=ig}

```
$$ = - \lim_{\varepsilon \to 0^+} \int_\varepsilon^{1/\varepsilon} \frac{d\zeta}{\zeta} Tr[\exp(-\zeta \mathbb{P}^{(\sigma)2})(\mathbf{1} - \mathbb{P}^{(\sigma)})] \quad \text{(C-10)} $$
```

其中

```
$$ \mathbb{P}^{(\sigma)}(\zeta|\zeta) = \sum_{l=1}^n \langle \zeta | \beta_{(0),l}^{(\sigma)} \rangle \beta_{(0),l}^{\sigma} $$
```

表示对狄拉克算子 P^(σ)(B_μ, A_μ^(n)) 的零模态进行投影。我们注意到，根据 Atiyah-Singer 定理，该算子仍具有 n 个零模态 β_(0),l^σ(x)，它们通过解析延拓的圆形旋转 (C-6) 与 (C-7a) 中的零模态相关：

```
$$ \beta_{(0),l}^\sigma(x) = \exp(-\bar{g}\gamma_5 \sigma u) \beta_{(0),l}(x). \quad \text{(C-11)} $$
```

泛函行列式 (C-10) 满足以下微分方程：

```
$$ \frac{d}{d\sigma} \log \det \mathbb{P}^{(\sigma)}(B_\mu, A_\mu^{(n)}) = -2 \lim_{\varepsilon \to 0^+} Tr[\bar{g}\gamma_5 u \exp(-\zeta \mathbb{P}^{(\sigma)2})(\mathbf{1} - \mathbb{P}^{(\sigma)})] \big|_\varepsilon^{1/\varepsilon} + \lim_{\varepsilon \to 0^+} \int_\varepsilon^{1/\varepsilon} \frac{d\zeta}{\zeta} Tr \left[ \exp(-\zeta \mathbb{P}^{(\sigma)2}) \frac{d}{d\sigma} \mathbb{P}^{(\sigma)} \right]. \quad \text{(C-12)} $$
```

通过注意到，(C-12) 右侧的第二项易于求值

```
$$ \frac{d}{d\sigma} \mathbb{P}^{(\sigma)}|\zeta\rangle = \sum_{l=1}^n \langle \zeta | - \bar{g}\gamma_5 u \beta_{(0),l}^\sigma \rangle + \sum_{l=1}^n \langle \zeta | \beta_{(0),l}^\sigma \rangle - \bar{g}\gamma_5 u \beta_{(0),l}^\sigma \quad \text{(C-13)} $$
```

这给出了行列式 (C-12) 的零模态贡献：

```
$$ \lim_{\varepsilon \to 0^+} \int_\varepsilon^{1/\varepsilon} \frac{d\zeta}{\zeta} Tr \left( \exp(-\zeta \mathbb{P}^{(\sigma)2}) \frac{d}{d\sigma} \mathbb{P}^{(\sigma)} \right) = \lim_{\varepsilon \to 0^+} \left[ 4 \log(\varepsilon) \bar{g} \sum_{l=1}^n \langle \beta_{(0),l}^\sigma u \beta_{(0),l}^\sigma \rangle \right]. \quad \text{(C-14)} $$
```

由于 P^(σ)2 是在正交于其零模态的流形上的自伴可逆算子，我们可以使用通常的 Seeley-De Witt 技术来评估 (C-12) 中的第一项，这产生了通常的结果

```
$$ Tr[\bar{g}\gamma_5 u \exp(-\zeta \mathbb{P}^{(\sigma)2})(\mathbf{1} - \mathbb{P}^{(\sigma)})] \big|_\varepsilon^{1/\varepsilon} = \sigma \frac{1}{\pi} Tr \left( (-ig)u(-ig)^2 \partial^2 u + \frac{\epsilon_{\mu\nu}}{2} F_{\mu\nu} | A_\mu^{(n)} \rangle \right). \quad \text{(C-15)} $$
```



通过将 (C-15) 与 (C-14) 结合并回到真实耦合常数 \( g \)，我们在对微分方程 (C-12) 进行积分后，得到雅可比行列式 (8a) 的最终表达式

\(\log \det \mathcal{D}(B_\mu, A_\mu^{(n)}) - \log \det \mathcal{D}(B_\mu = 0, A_\mu^{(n)})\)
\(= \frac{g^2}{\pi} \int d^2x \frac{1}{2}(\partial u)^2 + \frac{g}{\pi} \int d^2x \varepsilon_{\mu\nu} F_{\mu\nu}(A_\mu^{(n)})u\)
\(- igC(\sum_{l=1}^n \int d^2x \chi_{(0),l}^+(x)u(x)\psi_{(0),l}(x))\) (C-16)

此处我们利用了矩阵 \(\exp\{ig\gamma_5 u\}\) 的幺正性来计算 (C-16)，且 \(C(\varepsilon)\) 是零模项的通常红外发散贡献，可通过 Thirring 耦合常数 \( g \) 的乘法重整化使其有限。

因此，生成泛函采用如下简单形式

\(Z[\eta, \bar{\eta}, A_\mu^{(n)}]\)
\(= \int \widehat{\mathcal{D}}[u] \exp \{ - \frac{1}{2} \int d^2x \left[ \left( 1 - \frac{g^2}{\pi} \right) (\partial u)^2 \right] (x)\)
\(- \frac{g}{\pi} \int d^2x (\varepsilon_{\mu\nu} F_{\mu\nu}(A_\mu^{(n)})u(x))\)
\(\times \exp \left( - ig \int d^2x \chi_{(0),l}^+(x)u(x)\psi_{(0),l}(x) \right) \} Z_{(0)}[\eta, \bar{\eta}, A_\mu^{(n)}, u]\) (C-17)

其中 \(Z_{(0)}[\eta, \bar{\eta}, A_\mu^{(n)}, u]\) 为纯涡旋场构型下费米子的生成泛函

\(Z_{(0)}[\eta, \bar{\eta}, A_\mu^{(n)}, u] = \int D[\chi] D[\bar{\chi}]\)
\(\times \exp \left( - \int d^2x (\bar{\chi} \mathcal{D}(A_\mu^{(n)})\chi + \bar{\chi} \exp ig\gamma_5 u \eta + \bar{\eta} \exp ig\gamma_5 u \chi) \right) .\) (C-18)

让我们通过计算拓扑电荷为 1 的外部涡旋场的两点费米子相关函数来举例说明我们的方法。对 \(Z_{(0)}[\eta, \bar{\eta}, A_\mu^{(n)}, u]\) 进行两次泛函微分，我们得到

\((\bar{\chi} \exp ig\gamma_5 u)_\alpha(x)(\exp ig\gamma_5 u \chi)_\beta(y)\)
\(= [\exp(ig\gamma_5 u(x)) S^{(1)}(x-y) \exp(ig\gamma_5 u(y))]_{\alpha\beta} \times \det(\mathcal{D}(A_\mu^{(n)}))\) (C-19)

其中 \( S^{(1)}(x-y) \) 是 \( n=1 \) 时狄拉克算符 \( /D(A_\mu^{(n)}) \) 的欧几里得 Green 函数，由 [4] 显式给出

```
\( S^{(1)}(x-y) = \frac{1}{2\pi} \left[ \begin{array}{cc} 0 & \left( \frac{1+yz}{1+z^2} \right)^{1/2} \frac{x_1 - ix_2 - (y_1 - iy_2)}{(x-y)^2} + \frac{(y_1 - iy_2)}{(1+z^2)^{1/2}(1+z^2)^{1/2}} \\ -\left( \frac{1+yz}{1+z^2} \right)^{1/2} \frac{x_1 + ix_2 - (y_1 + iy_2)}{(x-y)^2} + \frac{(y_1 + iy_2)}{(1+z^2)^{1/2}(1+z^2)^{1/2}} & 0 \end{array} \right] \)。
```

通过对 (C-19) 的 \( u \) 平均进行求值，我们最终得到 \( \langle \bar{\psi}(x)\psi(y) \rangle \) 的完整表达式：

```
\( \langle \bar{\psi}(x)\psi(y) \rangle = \left[ \exp \left( \frac{1}{2} \frac{1}{1-g^2/\pi} \int d^2z d^2z' J_\mu[z; x,y] \times \Delta_{mn=0}(z - \bar{z}) J_\mu[z; x,y] \right) \right] S^{(1)}(x, y) \)。
```

其中

```
\( J_\mu[z; x, y] = \left( \frac{g}{\pi} \varepsilon_{\mu\nu} F_{\mu\nu}(A_\mu^{(1)}(z)) - ig \psi_{(0,0)}^{y+}(z) \psi_{(0,0)}^{x+}(z) + \left( ig \gamma_5^y \delta(z-x) + ig \gamma_5^x \delta(z-y) \right) \right) \)。
```

其中

```
\( \psi_{(0,0)}(z) = \frac{1}{\sqrt{2\pi}} \left( \begin{array}{c} \frac{1}{\sqrt{1+z^2}} \\ 0 \end{array} \right) \)。
```

是 \( /D(A_\mu^{(1)}) \) 的唯一零模。

## 2.10 参考文献

- [1] Botelho L.C.L. (1985) *物理评论* D **31** 1503; 1986 *物理评论* D **33** 1195, **34** 3250.
- [2] Botelho L.C.L. (1989) *物理评论* D **39** 3051.
- [3] Fujikawa K. (1981) *物理评论* D **21** 2848.
- [4] Rothe K.D. 和 Schroer B. (1979) *物理评论* D **20** 3203.

## 2.11 附录 D

已有多次尝试寻找无质量费米子二维量子色动力学的完整解，简记为 (QCD)2。所有这些方法都基于对模型费米子场进行积分并考虑有效胶子理论，其中一些有趣的现象可以轻易观察到 ([2], [3])。

在本附录中，我们拟对无质量 (QCD)2 的这一有效作用进行一些澄清性说明。

我们的分析从考虑模型在具有局部测距群 SU(2) 的欧几里得时空 R^2 中的生成泛函开始（SU(N) 情况的推广是直接的）

```
$Z[J_\mu, \eta, \bar{\eta}] = \int D[G_\mu] e^{-\frac{1}{4g^2} \int d^2x Tr(G_{\mu\nu}^2(x))} e^{\int d^2x \bar{J}_\mu G_\mu} \left( \int D\psi \cdot D\bar{\psi} e^{-\left( \int d^2x \bar{\psi}(i\Psi(G_\mu) + i\eta + \bar{\eta} + i\psi_0)(x) \right)} \right)$ (D-1)
```

其中 $\Psi(G_\mu) = i\gamma_\mu(\partial_\mu - iG_\mu)$ 表示在外部测距场 $G_\mu$ 存在下的自伴狄拉克算符，张量场强度由 $F_{\mu\nu} = \partial_\mu G_\nu - \partial_\nu G_\mu + i[G_\mu, G_\nu]$ 给出。

我们使用的厄米 $\gamma$ 矩阵满足（欧几里得）关系。

```
$\{\gamma_\mu, \gamma_\nu\} = 2\delta_{\mu\nu}; \quad \gamma_5 \gamma_\mu = i\varepsilon_{\mu\nu}\gamma_\nu; \quad \gamma_5 = i\gamma_0\gamma_1$
\(\varepsilon_{01} = -\varepsilon_{10} \quad (\mu, \nu = 0, 1)\) (D-2)
```

(D-1) 中的泛函测度归一化为单位，费米子测度 $D\psi D\bar{\psi}$ 由自伴狄拉克算符 $\Psi(G_\mu)$ 的特征值定义，这自动保证了其测距不变性。

我们研究 (D-1) 的计划是在 (D-1) 的费米子部门实施一个方便的变量变换，以得到一个有效生成泛函，其中费米子场与测距场 $G_\mu$ 解耦 ([1], [2])。为此分析，我们将使用 Roskies ([1]) 的测距场 $G_\mu$ 的一般分解，这将在下文中说明。

Roskies 在参考文献 [1] 中表明，对于任意测距场构型 $G_\mu(x)$，存在一个取值于 SU(2) 的唯一幺正矩阵 $\Omega(x)$ 和一个取值于轴向测距群 SU(2) 上的厄米矩阵 $V(x) = e^{-\gamma_5 \psi(x) \gamma_5 \hat{J}}$（其李代数由厄米生成元 $\gamma_5 \bar{J}$ 生成，其中 $\bar{J}$ 表示通常的 $SU(2)$ 生成元），使得

```
$i\gamma_\mu \hat{G}_\mu(x) \bar{J} = \gamma_\mu \partial_\mu (V^{-1}\Omega^{-1})(x) \Omega V(x).$
$= -\gamma_\mu (V^{-1}\Omega^{-1})(x) \partial_\mu (\Omega V)(x).$ (D-3)
```

分解 (D-3) 有效性的证明可以通过考虑时空的 $j = -i\gamma_5$ 复化来完成，其记为 $\mathbb{C}$ ($\mathbb{C} = \{z = (x_0, x_1)|z = x_0 + jx_1; \bar{z} = x_0 - jx_1$ 且 $(x_0, x_1) \subset \mathbb{R}^2\}$)。在这个 $\mathbb{C}$ 时空中，我们可以将偏微分方程 (D-3) 改写为一个普通微分方程 ([1])

```
$\hat{G} \cdot \vec{\tau} = -2i(\partial_{\bar{z}}) W^{-1}$ (D-4)
```

其中 $\bar{G}$ 是 $G_\mu$ 的 $j$ 复化 ($\bar{G} = G_0 + jG_1)$，$W$ 是 $SL(2, \mathbb{C})$ 的一个元素（$SU(2)$ 的相关 $j$ 复化）。

方程 (D-4) 正是 $\mathbb{C}$ 上全纯主丛的方程，如微分拓扑中众所周知，所有这样的丛都是平凡的，这意味着 (D-4) 存在一个唯一的全局解 $W$。

为了显式确定该解 $W$，我们注意到 (D-4) 可以轻易积分，得到结果

```
$W((x_0, x_1)) = \mathbb{P} \left\{ e^{-2i \int_{-\infty}^{(x_0, x_1)} \bar{G} d\bar{z}} \right\}$ (D-5)
```

其中 $d\bar{z} = dx_0 - j dx_1$，且 (D-5) 中的 $SU(2)$ 路径有序积分沿连接 $(-\infty)$ 点与 $z = (x_0, x_1)$ 点的（无限）直线段进行。

通过引入轴向测距场

```
$\bar{G}_\mu \cdot \vec{\tau} = (\varepsilon_{\mu\alpha} \bar{G}_\alpha) \cdot \vec{\tau}$ (D-6)
```

我们可以将等式 (D-5) 改写为更清晰的形式

```
$W((x_0, x_1)) = \mathbb{P} \left\{ e^{-2i \left( \int_{-\infty}^{(x_0, x_1)} \bar{G}_\mu \cdot \vec{\tau} dx_\mu - 2\gamma_5 \int_{-\infty}^{(x_0, x_1)} (\varepsilon_{\mu\alpha} \bar{G}_\alpha) \vec{\tau} \right)} \right\}$ (D-7)
```

同样，(D-7) 中的 $SU(2)$ 路径有序积分沿连接 $(-\infty)$ 点与 $(x_0, x_1)$ 点的直线段进行。

继续我们的研究，我们可以看到狄拉克算符 $P(G_\mu)$ 可以改写为合适的形式 ([3], [5])

```
$P(G_\mu) = (\Omega V^{-1})(x) (i\gamma_\mu \partial_\mu) (V^{-1}\Omega^{-1})(x).$ (D-8)
```

这里，矩阵 $\Omega(x)$ 和 $V(x)$ 分别是 $SL(2, \mathbb{C})$ Wu-Yang 因子 (D-7) 的幺正和厄米因子。




为了将费米子场与测距场解耦，我们遵循参考文献([1])，通过进行变量变换。

```
\(\psi(x) = (\Omega \cdot V)(x)\chi(x)\)
\(\bar{\psi}(x) = \bar{\chi}(x)(V \cdot \Omega^{-1})(x)\)
(D-9)
```

这产生了费米子生成泛函

```
\(\tilde{Z}[\eta, \bar{\eta}] = \int D[x]D[\bar{x}]J[G_\mu]e^{-i\int d^2x(\bar{\chi}(x)\eta_\alpha)_\chi + \bar{\eta}(x) \cdot V \cdot \chi + \bar{\chi} \cdot V \cdot \Omega^{-1}\eta)(x)}\)
(D-10)
```

其中，变量变换(D-9)的量子方面通过考虑相关的雅可比 \(J[G_\mu]\) ([1], [2])来考虑。

现在，重要的是要注意，雅可比 \(J[G_\mu]\) 由比值给出

```
\(J[G_\mu] = \frac{\det(\not{D}(G_\mu))}{\det(i\gamma_\mu\partial_\mu)}.\)
(D-11)
```

为了评估(D-11)中的功能费米子行列式，我们引入了一组测距场 \(G_\mu^{(\sigma)}\) (\(0 \le \sigma \le 1\))，它将零场构型 \(G_\mu^{(\sigma=0)} \equiv 0\) 连续插值到(D-11)中考虑的构型 \(G_\mu^{(\sigma=1)} = G_\mu\)，并由关系（参见Eq. (D-3)）定义

```
\(i\gamma_\mu G_\mu^{(\sigma)} = -\gamma_\mu(e^{-\epsilon\gamma_0\phi}\partial^\mu\Omega^{-1})\partial_\mu(\Omega e^{\epsilon\gamma_0\phi\vec{T}}).\)
(D-12)
```

我们注意到，我们隐含地假设正在测距场构型流形的平凡拓扑扇区中计算雅可比 \(J[G_\mu]\)，因为 \(G_\mu\) 与零场构型处于同一同伦类。作为这一事实的结果，在以下内容中我们不考虑算子 \(\not{D}(G_\mu)\) 的零模。

现在，似乎重要的是要指出，为了评估 \(\det(\not{D}(G_\mu^{(\sigma)}))\)，我们可以仅考虑“约简”算子

```
\(\tilde{\not{D}}(G_\mu^{(\sigma)}) = e^{\epsilon\gamma_0\delta\vec{T}}(i\gamma_\mu\partial_\mu)e^{\epsilon\gamma_0\delta\vec{T}}\)
(D-13)
```

因为 \(\tilde{\not{D}}(G_\mu^{(\sigma)})\) 通过由单位矩阵 \(\Omega(x)\) 定义的相似变换与 \(\not{D}(G_\mu^{(\sigma)})\) 相关（参见Eq. (D-8)）。这一结果与雅可比 \(J[G_\mu]\) 的测距不变性直接相关，即只有轴向 \(SU(2)\) 矩阵 \(V(x)\) 对 \(J[G_\mu]\) 有贡献。

为了评估 \(\det(\not{D}(G_\mu^{(\sigma)}))\)，我们按([3], [5])进行。使用适当时间法来定义功能行列式，并利用关系

```
\(\frac{d}{d\sigma}\not{D}(G_\mu^{(\sigma)}) = \gamma^5\gamma^\vec{T}\not{D}(G_\mu^{(\sigma)}) + \not{D}(G_\mu^{(\sigma)})\gamma^5\gamma^\vec{T}\)
(D-14)
```

我们得到以下常微分方程

```
\frac{d}{d\sigma}(\log \det(D(P(G_\mu^{(a)}))^2)) = \lim_{\epsilon \to 0^+} 4 \int d^2x Tr^{(c,D)}
(\gamma^5 \langle \vec{x} | \vec{\sigma} \rangle (x) [x | e^{-\epsilon(P(G_\mu^{(a)})^2)} | x \rangle)
(D-15)
```

其中 \(T^{r(C,D)}\) 表示对Dirac和色指数的迹。

算子的渐近展开

```
\langle x | e^{-\epsilon(P(G_\mu^{(a)})^2)} | x \rangle = [e^{-\epsilon(-(\partial_0 - iG_0^{(a)})^2 + \vec{\gamma} \cdot \gamma_0 \gamma_\mu F_{\mu\nu} - i(G_\mu^{(a)})^2)}] | x \rangle
```

已列表([6])

```
\lim_{\epsilon \to 0^+} \langle x | e^{-\epsilon(P(G_\mu^{(a)})^2)} | x \rangle
= \lim_{\epsilon \to 0^+} \frac{1}{4\pi\epsilon} (1 - \epsilon (\frac{i G_{\mu\nu} \gamma_5}{2} F_{\mu\nu} (-i(G_\mu^{(a)}))))(x). (D-16)
```

将(D-16)代入(D-15)，我们得到结果

```
J[G_\mu] = e^{-\frac{i\sigma}{4} \epsilon_{\mu\nu} \{ \int_0^\sigma d\sigma' \int d^2x Tr^{(c,D)} (\delta F_{\mu\nu} F_{\mu\nu} (-i(G_\mu^{(a)})))(x) \}} (D-17)
```

我们指出，结果(D-17)与Roskies([1])得到的结果一致，因此可以显式地进行 \(\sigma\) 积分，从而产生表达式

```
J[G_\mu] = e^{-\frac{i\sigma}{4} \epsilon_{\mu\nu} \{ \int d^2x (\vec{x} F_{\mu\nu}(G_\mu) (\frac{1}{|y \sinh \sigma|} - \frac{1}{m \sinh \sigma}))(x) \}} (D-18)
```

我们还注意到，通过考虑测距场 \(G_\mu^{(a)} = i\nabla_\mu^{(a)} + \xi \partial_\mu A^{(a)}\) 的向量和轴向分量，我们重新获得了文献([3])和([5])中确立的结果。

最后，费米子场与测距场解耦的模型的有效生成泛函可以写成

```
Z[J_\mu, \beta, \beta] = \int D[G_\mu] e^{-\frac{i\sigma}{4} \int Tr^{(c,D)} (F_{\mu\nu}(x) d^2x \int D^{Haar}[\theta] J[G_\mu^{(a)}]
e^{\int (J_\mu G_\mu^{(a)}) d^2x} (\int D X D \chi e^{-\int d^2x (x (\gamma_\mu \partial_\mu + \bar{\eta} (\Omega) \chi)
+ \bar{\eta} (\Omega) \chi) + \bar{\chi} (\nabla^2 \Omega^{-1}) \eta(x))} (D-19)
```

我们指出，我们必须在(D-19)中固定一个测距。这个测距不一定是Roskies的测距([1], [2])，其选择将意味着在(D-19)中考虑 \(\Omega(x) = \pi\)。

从(D-18)我们可以看到，费米子相关函数的分析归结为计算 \(SL(2, \mathbb{C})\) 中的相互作用

Wu-Yang因子(D-7)与由局部有效胶子作用定义的量子平均（在Roskies测距 \(\Omega = 1\) 中）^2

```
S^{EFF}[G_\mu] = -\frac{1}{4g^2} \int d^2x Tr^{(c)}(F_{\mu\nu}^{(c)}(x)^2) + \ell g J[G_\mu]. \quad \text{(D-20)}
```

例如，两点费米子相关函数由以下给出

```
\langle \psi(x)\bar{\psi}(y) \rangle = \frac{1}{2\pi} \gamma_\mu \frac{x_\mu - y_\mu}{|x-y|^2} \langle W(x)W^{-1}(y) \rangle_{EFF} \quad \text{(D-21)}
```

其中 \(\langle \rangle_{EFF}\) 是由作用(D-20)定义的量子平均；\(W(z)) = W((s_0, z))\) 由Eq. (D-7)给出，\(\frac{1}{2\pi} \gamma_\mu \frac{x_\mu - y_\mu}{|x-y|^2}\) 是自由费米子传播子。

## 2.12 References

- 1. R. Roskies, in 费扎·古尔赛60\(^{th}\) 生日纪念文集, (1982) (未发表).
- 2. R.E. Gamboa Saravi, F.A. Schaposnik 和 J.E. Solomin – Phys. Rev. D - 第30卷, 第6期 (1984).
- 3. Luiz C.L. Botelho 和 M.A. Rego Monteiro, Phys. Rev. D - 第30卷, 第10期 (1984); 2242 Luiz C.L. Botelho, 博士论文, 巴西物理研究中心 (1984).
- 4. H. Gravert, Math. Annalen 135, 266 (1958).
- 5. Orlando Alvares - Nuc. Phys. B238, 61 (1984).
- 6. V.N. Romanov 和 A.S. Schwartz - Teor. Mat. Fiz. 41 (1975), 190.
- 7. Robert J. Kares 和 Myron Bander-Phys. Lett. 96B 第3,4期 (1980), 326.

## 2.13 附录 E: 黎曼面上阿贝尔-Thirring模型的路径积分玻色化 – QCD(SU(N))弦

我们研究了定义在无边界黎曼面（作为二维时空）上的阿贝尔-Thirring模型的路径积分手征玻色化。这种在随机面上的这类2D费米子模型预期是QCD(SU(N))弦——参见第5章。

在Polyakov的方法中，分析定义在黎曼面（作为二维时空）上的量子场模型是弦场理论的一个基本问题 [1,2]。

本信的目的是在手征路径积分框架内精确求解定义在黎曼面上的阿贝尔-Thirring模型 [3]。

我们开始分析，考虑与属 \(g\) 黎曼面 \(D^{(g)}\) 的复结构 $(\theta^a, \phi^a)$ 相关的复自旋场相关的阿贝尔-Thirring模型

```
$$\mathcal{L}(\psi, \bar{\psi})(\theta^a, \phi^a) = i\bar{\psi}\gamma^\mu D_\mu \psi + \frac{c}{2}(\bar{\psi}\gamma^\mu \psi)^2.$$ (E-1)
```

这里Dirac算子由以下给出

```
$$\gamma^\mu D_\mu = i\hat{e}_a^\mu \partial_\mu \partial_\mu$$ (E-2)
```

其中 $\hat{e}_a^\mu$ 是满足拓扑属约束的固定背景二重体

```
$$\int_{D^{(g)}} \sqrt{\hat{g}} R(\hat{g}) = 2\pi(2-2g).$$ (E-3)
```

$R(\hat{g})$ 是与 $\hat{g}_{\mu\nu}$ 相关的标量曲率，$\omega_{ab\hat{g}}(\hat{g})$ 是由关系 $\nabla_\mu \partial_\nu = 0$ 定义的自旋连接。

欧几里得（弯曲）Dirac矩阵 $\gamma^\mu = \hat{e}_a^\mu \gamma_a$ 由以下关系定义 ($\xi \in D^{(g)}$)

```
$$\begin{cases} \{\gamma_\mu, \gamma_\nu\} + (\xi) = 2\hat{g}_{\mu\nu}(\xi), \\ \gamma^\mu(\xi)\gamma_a = i \left( \frac{\epsilon^{\mu\nu}\gamma_\nu}{\sqrt{\hat{g}}} \right)(\xi), \end{cases}$$ (E-4)
```

其中 $\gamma_a$ 是通常的平坦空间Dirac矩阵。

在路径积分框架内，与拉格朗日 eq. (E-1) 相关的（数学）量子场理论的Green函数生成泛函由以下协变函数积分定义 [2]

```
$$Z[\rho, \bar{\rho}] = \int d^c[\psi]d^c[\bar{\psi}] \times \exp \left[ - \int_{D^{(g)}} d^2\xi (\sqrt{\hat{g}} \mathcal{L}(\psi, \bar{\psi}))[\xi] \right] \times \exp \left[ - \int_{D^{(g)}} d^2\xi (\sqrt{\hat{g}} (\bar{\rho}\psi + \bar{\psi}\rho))[\xi] \right].$$ (E-5)
```





值得注意的是，经典作用在公式 (E-5) 中在局部微分同构群下是不变的，而作用于自旋场的全局阿贝尔群和阿贝尔-手性群限制在 $D^{(g)}$ 的任何局部区域 $R$ 上。这些对称性具有相关的 Noether 守恒流

$$\nabla_\mu(\bar{\psi}\gamma^\mu\gamma_5\psi) = 0; \quad \nabla_\mu(\bar{\psi}\gamma^\mu\psi) = 0.$$

为了实现路径积分测度和局部微分同构不变的玻色化，我们通过引入辅助向量场 $A_\mu(\xi)$ 将费米子相互作用项改写为 Hubbard-Stratonovich 形式

$$Z[\rho, \bar{\rho}] = \int d^c[\psi]d^c[\bar{\psi}]d^c[A_\mu]\\
\times \exp \left[ - \int_{D^{(g)}} d^2\xi(\sqrt{g}(\bar{\psi}\gamma^\mu(d_\mu + cA_\mu)\psi + \frac{1}{2}A_\mu A^\mu(\xi)) \right]\\
\times \exp \left[ - \int_{D^{(g)}} d^2\xi\sqrt{g}(\bar{\psi}\psi + \bar{\psi}\rho)(\xi) \right].$$

现在我们按照 [4-6] 的做法，通过对公式 (E-7) 进行局部场变换来继续

$$A_\mu(\xi) = -\left(\frac{\epsilon^{\mu\nu}}{\sqrt{g}}\partial_\nu\eta\right)(\xi) + A_\mu^H(\xi),$$

$$\psi(\xi) = (\exp[i\pi\gamma_5\eta(\xi)])\cdot\chi(\xi),$$

$$\bar{\psi}(\xi) = \bar{\chi}(\xi)\cdot\exp[i\pi\gamma_5\eta(\xi)],$$

其中 $\nabla^\mu(A_\mu - A_\mu^H) \equiv 0$，且 $A_\mu^H(\xi)$ 是 Hodge 拓扑向量场，它由标准阿贝尔微分 $\omega_i$ 及其共轭 $\bar{\omega}_i$ 显式给出 [7]

$$A_\mu^H(\xi) = 2\pi \sum_{i=1}^g (p_i \cdot \alpha_\mu^i(\xi) + r_i \beta_\mu^i(\xi)),$$

$$\alpha_\mu^i(\xi) = -\bar{\Omega}_{ik}(\Omega - \bar{\Omega})^{-1}_{kj} + c.c.,$$

$$\beta_\mu^i(\xi) = (\Omega - \bar{\Omega})^{-1}_{ij}\omega_\mu^j(\xi) + c.c.$$

周期矩阵 $\Omega$ 由以下公式定义

$$\int_{a^i} \omega^j = \delta_{ij}; \int_{b^i} \omega^j = \Omega_{ij},$$

其中 $a^i$ 和 $b^i$ 是 $D^{(g)}$ 上的（标准）同源循环。

如 Fujikawa [5] 所示，公式 (E-9)-(E-10) 的变换并非没有代价，因为函数测度 $d^c[\psi]d^c[\bar{\psi}]$ 是由在辅助向量场 $A_\mu$ 存在下的协变且 $U(1)$ 测度不变的 Dirac 算子公式 (E-2) 的归一化特征向量定义的。

公式 (E-9), (E-10) 相关的 Jacobian 由 [6] 给出
$$d^c[\psi]d^c[\bar{\psi}] = d^c[\chi]d^c[\bar{\chi}] \times \frac{\det[i\gamma^5(D_\mu + cA_\mu)]}{\det[i\gamma^5(D_\mu + cA_\mu^H)]}. \quad \text{(E-15)}$$

在此我们注意到，手性变换发生后，新的量子费米子真空由费米子场 $\chi(\xi)$（与 $\psi(\xi)$ 具有相同的自旋结构）仅在 Hodge 拓扑场 $A_\mu^{(H)}$ 的存在下定义（公式 (E-1)）。

与公式 (E-8) 相关的 Jacobian 是 [7]
$$d^c[A_\mu] = d^c[\eta] \left( (2\pi)^{2g} \prod_{i=1}^g d\mu_i dr_i \right)^{1/2} \times \det \begin{pmatrix} \langle \alpha_\mu^i, \alpha_\mu^i \rangle & \langle \alpha_\mu^i, \beta_\mu^i \rangle \\ \langle \beta_\mu^i, \alpha_\mu^i \rangle & \langle \beta_\mu^i, \beta_\mu^i \rangle \end{pmatrix}. \quad \text{(E-16)}$$

其中 $D^{(g)}$ 向量场空间上的协变标量积由以下公式定义
$$\langle \Sigma_\mu, \theta_\mu \rangle = \int_{D^{(g)}} d^2\xi (\sqrt{g} g^{\alpha\beta} \Sigma_\alpha \theta_\beta)(\xi). \quad \text{(E-17)}$$

我们注意到，根据此定义，有
$$\langle \omega_\mu^i, \omega_\mu^j \rangle = 2\text{Im}\Omega_{ij}. \quad \text{(E-18)}$$

因此，我们面临着计算两个由手性旋转相关联的 Dirac 行列式之比的问题
$$J[A_\mu] = \frac{\det[\exp[ic\gamma_5\eta]\gamma^\mu(D_\mu + cA_\mu)\exp[ic\gamma_5\eta]]}{\det[i\gamma^\mu(D_\mu + cA_\mu^H)]}. \quad \text{(E-19)}$$

遵循参考文献 [6] 的程序，我们首先引入一组一参数 Dirac 算子族，用于插值 Dirac 算子 $i\gamma^\mu(D_\mu + cA_\mu^H) = \mathbb{D}(A_\mu^H)$ 与手性旋转后的 $\exp[ic\gamma_5\eta]\mathbb{D}(A_\mu^H) \cdot \exp[ic\gamma_5\eta]$。
$$\mathbb{D}^{(G)}(A_\mu) = \exp[ic\zeta\gamma_5\eta]\mathbb{D}(A_\mu^H) \cdot \exp[ic\zeta\gamma_5\eta], (0 \le \zeta \le 1). \quad \text{(E-20)}$$

通过使用适当时间处方来定义 $\mathbb{D}^{(G)}$ 的函数行列式（在进行解析延拓 $c = -i\epsilon$ 之后），我们得到 log det $\mathbb{D}^{(\zeta)}$ 的以下微分方程

\(\frac{d}{d\zeta} \log \det \mathbb{D}^{(\zeta)} = -2 \lim_{\epsilon \to 0^+} Tr[\epsilon \gamma_5 \gamma_\mu \exp(-\sigma \mathbb{D}^{(\zeta)})^2 \times (1 - \mathbb{P}^{(\zeta)})]^{1/\epsilon} + \lim_{\epsilon \to 0^+} \int_\epsilon^{1/\epsilon} \frac{d\sigma}{\sigma} Tr \left( \exp(-\sigma \mathbb{D}^{(\zeta)})^2 \frac{d}{d\zeta} \mathbb{P}^{(\zeta)} \right) = I_{(1)}^{(\zeta)}[A_\mu] + I_{(0)}^{(\zeta)}[A_\mu].\)

其中 \(\mathbb{P}^{(\zeta)} = \sum_n \langle \phi_n^{(0)}(\cdot, \zeta) | \phi_n^{(0)}(\cdot, \zeta) \rangle\) 表示对 Dirac 插值算子 \(\mathbb{D}^{(\zeta)}\) 的零模式 \(\phi_n^{(0)}(\cdot, \zeta)\) 的投影。这些零模式通过解析延拓的手性旋转与 \(\mathbb{D}(A_\mu^H)\) 的零模式相关联

\(\phi_n^{(0)}(\cdot, \zeta) = \exp[-\epsilon \gamma_5 \zeta \eta] \cdot \tilde{\phi}_n^{(0)}\)

和

\(\mathbb{D}(A_\mu^H) \cdot \tilde{\phi}_n^{(0)} = 0.\)

由于 \(\mathbb{D}^{(\zeta)2}(A_\mu)\) 是在与零模式生成的子空间正交的流形上的自伴可逆算子，我们可以使用 Seeley-De Witt 技术来计算公式 (E-21) 中的第一项，其结果为

\(I_{(1)}^{(\zeta)}[A_\mu] = \lim_{\epsilon \to 0^+} Tr[\epsilon \gamma_5 \gamma_\mu \exp(-\sigma \mathbb{D}^{(\zeta)})^2 (1 - \mathbb{P}^{(\zeta)})]^{1/\epsilon} = -\frac{2}{\zeta} Tr \left[ -i \epsilon \left( \eta \frac{1}{\sqrt{g}} \partial_\alpha (g^{\alpha \beta} g^{\gamma \delta} \partial_\gamma \eta) \right) + \frac{\epsilon \mu}{2} F^{\mu \nu}(A_\mu^H) \right].\)

公式 (E-21) 左侧的第二项易于计算，结果为

\(I_{(0)}^{(\zeta)}[A_\mu] = \lim_{\epsilon \to 0^+} \int_\epsilon^{1/\epsilon} \frac{d\sigma}{\sigma} Tr \left( \exp(-\sigma \mathbb{D}^{(\zeta)})^2 \frac{d}{d\zeta} \mathbb{P}^{(\zeta)} \right) = \lim_{\epsilon \to 0^+} (4 \log \epsilon \cdot \epsilon) \sum_n \int_{D^{(g)}} d^2 \xi \left( \sqrt{g} \tilde{\phi}_n^{(0)} \cdot \eta \tilde{\phi}_n^{(0)} \right)(\xi).\)

因此，函数行列式之比公式 (E-19) 的最终结果由以下公式给出

\(J[A_\mu] = \frac{(C(R))^2}{\pi} \int_{D^{(g)}} d^2 \xi \frac{1}{\zeta} \left( \sqrt{g} \partial_\alpha \eta g^{\alpha \beta} g^{\gamma \delta} \partial_\gamma \eta \right)(\xi) + \frac{C(R)}{\pi} \int_{D^{(g)}} d^2 \xi \left[ \epsilon_{\mu \nu} F^{\mu \nu}(A_\mu^H) \cdot \eta \right] \sqrt{g}(\xi) - i c^{(R)} \sum_n \int_{D^{(g)}} d^2 \xi \left( \sqrt{g} \tilde{\phi}_n^{(0)} \cdot \eta \tilde{\phi}_n^{(0)} \right)(\xi),\)

这里 \(c^{(R)}\) 是由于零模式项而产生的通常乘积红外耦合常数重整化。

此结果推广并为参考文献 [7] 中推测的函数行列式提供了证明，该行列式是在零模式不存在的特殊情况下推导出的。

因此，生成泛函采用更具不变性的形式

\(Z[\rho, \bar{\rho}] = \int dm(p_i, r_i) Z^{(0)}[\rho, \bar{\rho}, (p_i, r_i)],\)

其中 $(p_i, r_i)$ 参数上的测度由 [7] 给出

\(dm(p_i, r_i) = (2\pi)^n \prod_{l=1}^g dp_l \, dr_l \times \det \begin{pmatrix} (\alpha_\mu^i, \alpha_\mu^i) & (\alpha_\mu^i, \beta_\mu^i) \\ (\beta_\mu^i, \alpha_\mu^i) & (\beta_\mu^i, \beta_\mu^i) \end{pmatrix} \times \exp \left[ -2\pi^2 \int_{D^{(g)}} d^2\xi \sqrt{g} \left\{ \bar{\psi} (p_i \bar{\Omega}_{ik} - r_i) \times (\Omega_{ij})^{-1} (\Omega_{jl} p_l - r_l) \right\} (\xi) \right].\)

（玻色化的）生成泛函显式给出为

\(Z^{(0)}[\rho, \bar{\rho}] = \int d^c[\eta] \exp [i W[\tilde{\phi}_n^{(0)}, \tilde{\phi}_n^{(0)}, A_H^\mu]] \times \int d^c[\chi] d^c[\bar{\chi}] \exp \left[ -\frac{1}{2} \left( 1 - \frac{c^{(R)}}{\pi} \right) \int_{D^{(g)}} d^2\xi \sqrt{g} [\bar{g}^{\alpha\beta} \partial_\alpha \eta \partial_\beta \eta] (\xi) + (\bar{\chi} i \gamma^\mu (D_\mu + c^{(R)} A_H^\mu) \chi) (\xi) + (\bar{\chi} \exp[i c^{(R)} \gamma_5 \gamma_\mu] \rho + \bar{\rho} \exp[i c^{(R)} \gamma_5 \gamma_\mu] \chi) (\xi) \right],\)

其中函数 \(W[\tilde{\phi}_n^{(0)}, \tilde{\phi}_n^{(0)}, A_H^\mu]$ 由与（外部）零模式费米子场 \(\tilde{\phi}_n^{(0)}, \tilde{\phi}_n^{(0)}\) 的相互作用定义

\(W[\tilde{\phi}_n^{(0)}, \tilde{\phi}_n^{(0)}, A_H^\mu] = \int_{D^{(g)}} d^2\xi \sqrt{g} \left[ \left( -i \frac{\pi}{\epsilon} \varepsilon_{\mu\nu} \epsilon^{\mu\nu} (A^H)_\eta \right) + (-c^{(R)} \tilde{\phi}_n^{(0)} \tilde{\phi}_n^{(0)}) \right] (\xi).\)

我们注意到，费米子 \(\chi(\xi)$ 仍然通过最小测度不变相互作用 \(\mathbb{D}(A_H^\mu)$ 与 Hodge 拓扑场 \(A_H^\mu$ 相互作用，并通过与源项的耦合与 \(\eta(\xi)$ 场相互作用。





让我们通过展示双点费米子相关函数的一般结构，来说明我们的主要结果，即公式 (E-29)。

\(\langle \psi_\alpha(\xi_1) \bar{\psi}_\beta(\xi_2) \rangle = \frac{1}{Z[\rho, \bar{\rho}]} \int_{-\infty}^{+\infty} dm(p_1, r_t) \det[i\gamma^\mu(D_\mu + c^{(R)}A_\mu^H)]\)
\(\times \exp \left[ -\frac{1}{2} \frac{c^{(R)2}}{1 - (c^{(R)2}/\pi)} \Delta^{-1}(\xi_1, \xi_2) \right] \mathbb{D}^{-1}(A_\mu^H),\)
(E-31)

其中 \(\Delta^{-1}(\xi_1, \xi_2)\) 是拉普拉斯曲面 \(D^{(g)}\) 的格林函数，而 \(\mathbb{D}^{-1}(A_\mu^H) = (i\gamma^\mu(D_\mu + c^{(R)}A_\mu^H))^{-1}(\xi_1, \xi_2)\) 是在拓扑霍奇向量场 \(A_\mu^H(\xi)|\xi_1\) 存在下，具有自旋结构 \((\theta_1, \phi_1)\) 的狄拉克算子的格林函数。

eq. (E-31) 中的行列式在参考文献 [1] 中被精确求出，并用 \(\vartheta\)-函数表示

\(\det[i\gamma^\mu(D_\mu + c^{(R)}A_\mu^H)] = |l(\Omega)|^2 \cdot \left| \vartheta \left[ \begin{smallmatrix} \frac{1}{2} + \theta' \\ \frac{1}{2} - \phi' \end{smallmatrix} \right] (0|\Omega) \right|.\)
(E-32)

拉普拉斯算子的格林函数可以用 theta-函数表示

\(\Delta^{-1}(\xi_1, \xi_2) = -\frac{1}{4\pi} \log |\vartheta[(\xi_1|\Omega) - \vartheta[(\xi_2|\Omega)]| + \frac{\Im(\xi_1 - \xi_2)^2}{\det(\Im\Omega)}.\)
(E-33)

最后，狄拉克算子格林函数的正式表达式由 [3] 给出

\(\exp \left[ -i \frac{c^{(R)}}{2} \int_{C_{\xi_1, \xi_2}} (A_\mu^H + \gamma_5 \varepsilon_\mu A^{\nu H}) d\xi^\mu \right] \times (i\gamma^\mu D_\mu(A^H))^{-1}_{(\phi^1, \phi^1)}(\xi_1, \xi_2)\)
\(\times \exp \left[ -i \frac{c^{(R)}}{2} \int_{C_{\xi_1, \xi_2}} (A_\mu^H + \gamma_5 \varepsilon_\mu A^{\nu H}) d\xi^\mu \right]\)
(E-34)

其中 \(C_{\xi_1, \xi_2}\) 是黎曼曲面 \(D^{(g)}\) 上的一条任意轮廓，它与 \(D^{(g)}\) 上的每个规范同调循环有非空交集，并连接点 \(\xi_1\) 和 \(\xi_2\)。

正如我们所表明的，即使对于黎曼曲面上的费米子模型，路径积分中的手征变化也为分析这些模型提供了一种快速、在数学和概念上都简单的方法。

## 2.14 参考文献

- [1] Alves-Guam L., Moore G. and Vafa C., *Commun. Math. Phys.*, 106 (1980) 1.
- [2] Belavin A.A. and Knizhnik V.G., *Sov. Phys. JETP*, 64 (1986) 214.
- [3] Botelho Luiz C.L., *Phys. Rev.* D, 34 (1986) 3250.
- [4] Botelho Luiz C.L., *Phys. Rev.* D, 35 (1987) 1515.
- [5] Fujikawa K., *Phys. Rev.*, D, 21 (1980) 2848.
- [6] Botelho Luiz C.L., *Phys. Rev.* D, 39 (1989) 3051.
- [7] Freedman D.Z. and Pilch K., *Phys. Lett.* B, 213 (1988) 331.

备注：对于在固有时（光锥）规范下的随机曲面 \(\{X^\mu(\xi)\}\) 背景

\((\hat{e}_\mu^a e_\nu^b)(\xi) = \rho(\xi)\delta_{\mu\nu}\)

其中

\(\rho(\xi) = (\partial_+ X^\mu)(\partial_- X_\mu)(\xi) \neq 0\)

以及

\((\partial_+ X^\mu)^2 = (\partial_- X^\mu)^2 = 0\)

如第 2 章 §2.4 所述，或许还需加上 Gross-Neveu "质量" 项 \((\bar{\psi}, \psi)^2\)，人们期望由此产生的广义 "Eflin" 字符串路径积分是 QCD 的正确 QFT 定义（另参见目录页 xi 中的参考文献 [19]）。

# 临界字符串波动方程与 QCD(U(Nc)) 字符串

我们给出了一个简单的非数学严格证明，即自避费米子字符串解形式上（在量子力学框架内）求解了用随机环写出的某一类自避曲面的 QCD(U(Nc)) 环波动方程。

## 3.1 引言

本章旨在为色群 U(Nc)（参考文献 [1] 及其中引用的文献）的 Migdal-Makeenko 环波动方程，在某一类自避曲面上提出一个正式的相互作用字符串解。

求解 Migdal-Makeenko 环波动方程的主要工具基于本章第 3.2 节中的评论，其中我们通过应用量子力学算符演算的简单规则，利用字符串泛函积分来解决临界字符串波动方程的问题。因此，我们应用第 3.2 节的结果，为色群 U(Nc) 的这类特殊自交曲面上的 Migdal-Makeenko 环波动方程提出一个字符串泛函积分解。

## 3.2 临界面积-扩散字符串波动方程

本节首先简要回顾我们为玻色非临界字符串 [2] 编写扩散字符串波动方程的一般程序。第一步是考虑在 2D 诱导量子引力字符串量化框架内以下固定面积字符串传播子。

```
\mathcal{G}[C^{out}, C^{in}, A] = \int D^C[g_{ab}]D^C[X_\mu] \times \delta \left( \int_D d\sigma d\tau \sqrt{g(\sigma, \tau)} - A \right) \times \exp(-I_0(g_{ab}, X_\mu, \mu^2 = 0)). (3.1)
```

此处，字符串曲面参数域取为矩形 \( D = \{(\sigma, \tau), -\pi \le \sigma \le \pi, 0 \le \tau \le T\} \)。作用 \( I_0(g_{ab}, X_\mu, \mu^2 = 0) \) 是带有零宇宙项的 Brink-Di Vecchia-Howe 协变作用，而协变泛函测度 \( D^c[g_{ab}]D^c[X_\mu] \) 定义在所有没有孔和柄的圆柱形字符串世界表上，初始和最终字符串构型作为唯一的非平凡边界：即 \( X_\mu(\sigma, 0) = C^{in}, X_\mu(\sigma, T) = C^{out} \)。

为了为 (3.1) 写出面积扩散波动方程，我们利用一个恒等式，该恒等式将其面积变分（字符串的 Mandelstam 面积导数）与在 (3.1) 中通过施加共形规范 \( g_{ab}(\sigma, \tau) = \rho(\sigma, \tau)\delta_{ab} \) 来固定字符串微分同构群时的共形因子测度上的泛函变分相关联（参见参考文献 [1-3]）。此程序由此得出以下面积扩散字符串欧几里得波动方程

```
\(\frac{\partial}{\partial A} G[C^{out}, C^{in}, A] = \int_{-\pi}^{\pi} d\sigma \left( -\frac{\delta^2}{2e_{in}^2(\sigma)\delta C_\mu^{in}(\sigma)\delta C_\mu^{in}(\sigma)} + \frac{1}{2} C_\mu^{in}(\sigma)^2 \right.\)
\(\left. + \frac{26 - D}{24\pi} \lim_{r \to 0^+} (R[\rho(\sigma, \tau)] + C_\infty) \right) \times G[C^{out}, C^{in}, A].\)
(3.2)
```

此时，当 (3.1) 描述的理论处于其临界维数 \( D = 26 \) 时，会出现一个微妙的困难，因为共形场 \( \rho(\sigma, \tau) \) 与理论解耦，使得在 (3.1) 中实现固定面积约束变得微妙。值得指出的是，对于没有孔和柄且具有非平凡边界的圆柱曲面，认为固定面积约束仅仅是固定（托鲁斯）共形规范 \( g_{ab}(\sigma, \tau) = \rho(\sigma, \tau)(dx^2 + \lambda^2(d\tau)^2) \) 的模数 \( \lambda \) 的论点不足以涵盖我们在第 3 节中需要的从真空中"字符串创造"的情况。这是因为在这种情况下 \( \lambda = 0 \) 而字符串世界表仍然具有非零面积。请注意，这种字符串世界表创建过程的拓扑现在是一个半球，这再次使得使用模数 \( \lambda \) 作为面积参数变得不可能。

然而，直接在我们的字符串扩散 (3.2) 中考虑参数 \( D = 26 \) 的极限是有意义的，这复现了通常的临界字符串波动方程（即 (3.2) 取 \( D = 26 \) 和 \( \rho(\sigma, \tau) = 1 \)）。

在本短节中，我们打算展示以下临界字符串传播子

```
$\mathcal{G}[C^{\text{out}}, C^{\text{in}}, A] = \int D^F[X^\mu(\sigma, \tau)]
X^\mu(\sigma, 0) = C_\mu^{\text{in}}(\sigma), \quad X^\mu(\sigma, A) = C_\mu^{\text{out}}(\sigma)
\exp \left\{ -\frac{1}{2} \int_0^A d\tau \int_{-\pi}^{\pi} d\sigma \left[ \left( \frac{\partial X^\mu}{\partial \sigma} \right)^2 + \left( \frac{\partial X^\mu}{\partial \tau} \right)^2 \right] (\sigma, \tau) \right\}$
(3.3)
```

其中内在字符串时间参数 \(A\) 被识别为面积扩散变量，满足字符串临界扩散波动方程。

为了展示这个简单结果，我们通过莱布尼茨法则对 (3.3) 的 \(A\)-导数进行求值

```
\(\frac{\partial}{\partial A} \mathcal{G}[C^{\text{out}}, C^{\text{in}}, A]
= \frac{-1}{2} \left\{ \lim_{\tau \to A} \left\langle \int_{-\pi}^{\pi} d\sigma \left[ \left( \frac{\partial X^\mu}{\partial \sigma} \right)^2 + \left( \frac{\partial X^\mu}{\partial \tau} \right)^2 \right] (\sigma, \tau) \right\rangle \right\}\)
(3.4)
```

其中表面平均 \(\langle \rangle_s\) 由 (3.3) 中的玻色路径积分定义。

为了将路径积分关系 (3.4) 转化为算符语句，我们使用 D 上二维（2D）自由场的通常海森堡对易关系（双维普朗克常数 = 雷格斜率参数设置为 1）

```
\([\Pi_\mu(\sigma, \tau), X_\nu(\sigma', \tau)] = i\delta(\sigma - \sigma')\delta_{\mu\nu}
(3.5)\)
```

及其相关的 \(\tau = A\) 的薛定谔表示（即环导数的量子力学定义 [1]）。

```
\(\Pi_\mu(\sigma, A) = \lim_{\tau \to A} \left\langle \frac{\partial}{\partial \tau} X^\mu(\sigma, \tau) \right\rangle_s = +i \frac{\delta}{\delta C_\mu^{\text{out}}(\sigma)}
(3.6)\)
```

```
\(\left| \frac{dC_\mu^{\text{out}}(\sigma)}{d\sigma} \right|^2 = \lim_{\tau \to A} \left( \frac{\partial X^\mu(\sigma, \tau)}{\partial \tau} \right)^2.
(3.7)\)
```

将 (3.6)-(3.7) 代入 (3.4) 后，我们得到所需的结果

```
\(\frac{\partial}{\partial A} \mathcal{G}[C^{\text{out}}, C^{\text{in}}, A] = - \left( \int_{-\pi}^{\pi} d\sigma \left( - \frac{\delta^2}{2\delta C_\mu^{\text{out}}(\sigma) \delta C_\mu^{\text{out}}(\sigma)} + \frac{1}{2} [C_\mu^{\text{out}'}(\sigma)]^2 \right) \right).
(3.8)\)
```

我们指出，一般字符串波动泛函（理论量子态的薛定谔表示）可以正式展开



基于量子弦哈密顿量（即(3.8)中的弦波动算子）的特征函数

\(-\Delta_c \psi_E[c] = - \left\{ \int_{-\pi}^{\pi} d\sigma \left( - \frac{\delta^2}{2\delta C_\mu(\sigma) \delta C_\mu(\sigma)} \frac{1}{2} [C'_\mu(\sigma)]^2 \right) \right\} \psi_E[c] = E \psi_E[c]\) (3.9)

\(\psi[c] = \sum_{\{E\}} \rho(E) \psi_E[c]\) (3.10)

赋予由以下（形式）内积的泛函

\(\langle \psi[c] | \Omega[c] \rangle = \int D^F[c] \cdot \psi^*[c] \cdot \Omega[c]\) (3.11)

构成一个希尔伯特空间，其中弦拉普拉斯算子 \(-\Delta_c\) 正式上是一个厄米算子。

值得指出的是，格林函数的显式表达式为

\((-\Delta_c)^{-1}(C^{out}, C^{in}) = \sum_{\{E\}} \psi_E[C^{out}] \psi_E^*[C^{in}] / E\)

弦拉普拉斯算子用圆柱弦传播子(3)表示的显式表达式可以轻易获得。

为了推导这个表达式，我们对(3.8)两边关于A变量进行积分。现在考虑渐近行为。

\(\lim_{A \to \infty} \mathcal{G}[C^{out}, C^{in}, A] = 0\) (3.12)

\(\lim_{A \to 0} \mathcal{G}[C^{out}, C^{in}, A] = \delta^F(C^{out} - C^{in})\) (3.13)

我们得到关系式

\(\Delta^F(C^{out} - C^{in}) = -\Delta_c \left( \int_0^\infty dA \mathcal{G}[C^{out}, C^{in}, A] \right)\) (3.14)

从而得到以下恒等式

\((-\Delta_c)^{-1}[C^{out}, C^{in}] = \left( \int_0^\infty dA \mathcal{G}[C^{out}, C^{in}, A] \right)\) (3.15)

## 3.3 作为 QCD(U(Nc)) Migdal-Makeenko 循环方程解的自相互作用玻色子随机表面上的双线性费米子耦合

让我们从考虑Ref. [4]中对于色群 U(Nc) 的量子威尔逊环满足的（非重整化）Migdal-Makeenko 循环方程开始。

\(-\Delta_c(W_U[C_{X(-\pi)X(\pi)}]) = (g^2 N_c) \int_{-\pi}^{\pi} d\sigma' \frac{dX^\mu(\sigma')}{d\sigma'} \cdot \frac{dX^\mu(\sigma')}{d\sigma'}\)
\(\times \delta^{(D)}(X_\mu(\sigma) - X_\mu(\sigma')) W_{Up}[C_{X(-\pi)X(\sigma)}] W_{pl}[C_{X(\sigma)X(\pi)}]\). (3.16)

量子威尔逊环由以下给出

\(= \frac{1}{N_c} \left\langle T_R^C \left( \exp - \int_{-\pi}^{\pi} d\sigma A_\mu(X_\mu(\sigma)) \cdot X'^\mu(\sigma) \right) \right\rangle_{k\ell}.\) (3.17)

通常，\(A_\mu(x)\) 表示通常的 U(N) 色杨-米尔斯场，它还具有由矩阵索引 (\(k, \ell\)) 表示的额外、尚未指定的内禀全局 "Flavor" 群 O(M)。平均值 \(\langle \rangle\) 由 U(N)-色杨-米尔斯场理论给出。

让我们考虑Ref. [5]首先考虑的以下临界非线性相互作用费米子弦理论

\(S[X_\mu(\sigma, \tau), \psi_k(\sigma, \tau)] = \frac{1}{2} \int_0^A d\tau \int_{-\pi}^{\pi} d\sigma \left[ \left( \frac{\partial X^\mu}{\partial \tau} \right)^2 + \left( \frac{\partial X^\mu}{\partial \sigma} \right)^2 \right] (\sigma, \tau)\)
\(+ \int_0^A d\tau \int_{-\pi}^{\pi} d\sigma [\bar{\psi}_k (\gamma^0 \partial_\tau \psi_k)(\sigma, \tau)\)
\(+ \frac{\beta}{2} \int_0^A d\tau \int_0^A d\tau' \int_{-\pi}^{\pi} \frac{d\sigma'}{\pi} \int_{-\pi}^{\pi} \frac{d\sigma''}{\pi}\)
\(\times (\bar{\psi}_k \psi_k)(\sigma, \tau) \times T^{\mu\nu}(X_\alpha(\sigma, \tau)) \delta^{(D)}\)
\(\times (X_\alpha(\sigma, \tau) - X_\alpha(\sigma', \tau')) T_{\mu\nu}(X_\alpha(\sigma', \tau')).\) (3.18a)

记号如下：弦向量位置由 2D 场 \(X_\mu(\sigma, \zeta)\) 描述，具有狄利克雷边界条件 \(X_\mu(\sigma, A) = C_{X(-\pi)X(\pi)}\)；即，我们的自相交曲面世界表 \(S = \{X_\mu(\sigma, \zeta), -\pi \le \sigma \le \pi, 0 \le \zeta \le A\}\) 具有唯一的边界，即(3.16)中的固定环 \(C_{X(-\pi)X(\pi)}\)。定义其上的表面取向张量由以下给出

\(T_{\mu\nu}(X_\mu(\sigma, \tau)) = \frac{\epsilon^{ab}}{\sqrt{2}} \frac{\partial_a X^\mu \partial_b X^\nu}{\sqrt{h}}\) (3.18b)

with \( h = \det\{h_{ab}\} \) 和 \( h_{ab}(\sigma, \tau) = \partial_\sigma X^\mu \partial_\sigma X^\mu \)。注意 \( S \) 具有自相交线，使得 \( X_\mu(\sigma, \tau) = X_\mu(\sigma', \tau') \) 且 \( 0 < |\tau, \tau'| < A \) 具有非平凡自相交线解。对于 \( \tau = A = \tau' \)，\( X_\mu(\sigma, A) = C_\mu^\text{out}(\sigma) \) 仅具有简单孤立的自交点（八字环），然而对于 \( \sigma \neq \sigma' \) 有 \( T^{\mu\nu}(X_\mu(\sigma, A))T_{\mu\nu}(X_\beta(\sigma', A)) = 0 \)（费米子泡利排斥原理）。此外，我们在曲面参数域 \( D = \{(\sigma, \tau), 0 \le \tau \le A; -\pi \le \sigma \le \pi\} \) 上引入了一组单值内禀 Majorana 2D-脊旋量。它们被选择为属于味群 \( O(22) \) 的实表示，因为对于该群，我们精确地消除了理论的符合异常（26 = 4 + 22），这反过来导致与条件因子 \( \rho(\sigma, \zeta) \) 相关的动力学项消失（参见 Ref. [1]）。我们还对这些费米子施加边界条件，即投影到环 \( C_X(-\pi), X(\pi)) \) 上的费米子能量-动量张量消失。我们指出，魏尔对称性使得在我们的理论 (3.16) 中讨论符合异常是有意义的，其在量子水平上的保存反过来将确定弦味群为 "String" Weinberg-Salam 群 \( O(22) \)（参见 Ref. [1]）。

与非线性弦理论 (3.18) 相关，我们考虑固定弦世界表 \(\{X_\mu(\sigma, \tau)\}\) 的以下费米子传播子

\(\tilde{Z}_{kl}[C_{X(-\pi), X(\pi)}; X_\mu(\sigma, \zeta), A]\)
\(= \int D^F[\psi(\sigma, \tau)] (\bar{\psi}_k(-\pi, A) \bar{\psi}_l(\pi, A)\)
\(\times \exp \left\{ - \int_0^A d\tau \int_{-\pi}^{\pi} d\sigma (\bar{\psi}_k(\zeta) \partial_a \psi_k)(\sigma, \tau) \right\}\)
\(\times \exp \left\{ - \frac{\beta}{2} \int_0^A d\tau \int_{-\pi}^{\pi} d\sigma \int_{-\pi}^{\pi} d\sigma' \int_{-\pi}^{\pi} d\sigma'' (\bar{\psi}'_k \psi_k)(\sigma, \tau)\)
\(\times T^{\mu\nu}(X_\alpha(\sigma, \tau)) \delta^{(D)}(X_\alpha(\sigma, \tau) - X_\alpha(\sigma', \tau')) T_{\mu\nu}(X_\alpha(\sigma', \tau')) \right\}. (3.19)\)

我们对 \( QCD(U(N_c)) \) 的弦解的基本思想是对 Ref. [1] 的技术改进，并包括表明表面平均传播子 (3.19)

\(\langle \tilde{Z}_{kl}[C_{X(-\pi), X(\pi)}, X_\mu(\sigma, \tau), A] \rangle_s = \mathcal{G}_{kl}(C_{X(-\pi), X(\pi)}, A)\)

当如 (3.15) 那样对 \( A \) 参数进行积分时，它现在满足完整的 \( U(N_c) \) 非线性 Migdal-Makeenko 循环方程 (3.16)，而不是与 't Hooft 极限 \( N_s \to \infty \) 相关的因式化循环方程。

表面平均 \(\langle \rangle\) 由 (3.18) 的自由玻色子作用片段定义，如第 2 节所述。在此背景下，我们将 \(\mathcal{G}_{kl}(C_{X(-\pi), X(\pi)}, A)\) 视为

描述从弦真空中“创建”环 \( C_{X(-\pi), X(\sigma)} = C^{out} \) 的非线性弦传播子，这里弦真空由表面的“坍缩”点状弦初始配置 \( C^{in} \equiv (x) \) 表示（\( x \) 表示任意点），该表面可被视为该初始弦配置。

因此，让我们计算 \( \mathcal{G}(C_{X(-\pi), X(\sigma)}, A) \) 对 \( A \) 的导数

\(\frac{\partial}{\partial A} (Z_{kk}[C_{X(-\pi), X(\sigma)}, A])_s\)
\(= \int D^F [X'^\mu(\sigma, \tau)] \int D^F [\psi(k)(\sigma, \tau)]\)
\(\times \exp(-S[X_{(k)}(\sigma, \tau), \psi_{(k)}(\sigma, \tau)]) \times \psi_{(k)}(-\pi, A) \bar{\psi}_{(\ell)}(\pi, A)\)
\(\times (-1) \frac{\partial}{\partial A} \{ \int_0^\tau d\tau' \int_{-\pi}^\pi d\sigma [\frac{1}{2} (\partial X^\mu)^2 + \bar{\psi}_{(k)} (\gamma^0 \partial_\sigma) \psi_{(k)}] (\sigma, \tau)\)
\(+ \frac{\beta}{2} \int_0^\tau d\tau' \int_{-\pi}^\pi d\sigma' \int_0^\tau d\tau'' \int_{-\pi}^\pi d\sigma'' (\psi_{(k)} \bar{\psi}_{(k)}(\sigma, \tau) T^{\mu\nu} (X_{(k)}(\sigma, \tau))\)
\(\times \delta^{(D)} (X_{(k)}(\sigma, \tau) - X_{(k)}(\sigma', \tau'')) T_{\mu\nu} (X_{(k)}(\sigma', \tau')) \}.\)
(3.20)

(3.20) 右侧的自由玻色子项导致第 2 节 (3.4) 中的弦拉普拉斯算子。自由费米子项

\(\lim_{\tau \to -A} \bar{\psi}_{(k)}(\sigma, \tau) (\gamma^0 \partial_\sigma) \psi_{(k)}(\sigma, \tau)\)
\(\int D^F [X'^\mu(\sigma, A)] \int D^F [\psi_{(k)}(\sigma, \tau)] \{ \int_{-\pi}^\pi d\sigma' (\delta^{(D)} (X_{(\mu)}(\sigma) - X_{(\mu)}(\sigma'))\)
\(\times \frac{dX'^\mu(\sigma)}{da} \cdot \frac{dX'^\mu(\sigma')}{da'} [\sum_{l=1}^{22} \bar{\psi}_{(k)}(-\pi, A) \cdot \bar{\psi}_{(k)}(+\pi, A) \times (\psi_{(k)}(\sigma, A) \cdot \bar{\psi}_{(k)}(\sigma, A))]\)
\(\times \exp(-S[X_{(\mu)}(\sigma, \tau), \psi_{(k)}(\sigma, \tau)])\)
\(= \beta \int_{-\pi}^\pi d\sigma \int_{-\pi}^\pi d\sigma' \delta^{(D)} (X_{(\mu)}(\sigma) - X_{(\mu)}(\sigma')) \frac{dX'^\mu(\sigma)}{da} \cdot \frac{dX'^\mu(\sigma')}{da'}\)
\(\times (Z_{kk}[C_{X(-\pi)X(\sigma)}, X_{(\mu)}(\sigma, \tau)] \times Z_{\ell\ell}[C_{X(\sigma)X(\tau)}, X_{(\mu)}(\sigma, \tau), A]), (3.21)\)

作为我们对内禀费米子场施加的消失能量-动量张量边界条件的结果而消失。对 \(\beta\)-项的边界极限评估明确要求表面 \(\{X_{(\mu)}(\sigma, \tau)\}\) 不具有类型 \(X_{(\mu)}(\sigma, A) = C^{out}_{ad}(\sigma) = X_{(\mu)}(\sigma', \tau')\) 的自相交。此边界极限评估的结果明确给出


由下式给出 (Ref. [1]-Appendix B)$^1$

\(\sum_{p=1}^{22} \int \left( \prod_{\substack{0 \le \tau \le \sigma \le A \\ 0 \le \xi \le A}} d\psi(\xi, \tau) \right) \exp \left\{ \int_0^A d\tau \int_{-\pi}^{\pi} d\xi (\bar{\psi}_k(\gamma^\alpha \partial_\alpha) \psi_k)(\xi, \tau) \right\} \times \exp \left\{ - \frac{\beta}{2} \int_0^A d\tau \int_0^A d\tau' \int_{-\pi}^{\pi} \frac{d\xi}{-\pi} \int_{-\pi}^{\pi} \frac{d\xi'}{-\pi} d\xi' (\bar{\psi}_k \psi_k)(\xi, \tau) T_{\mu\nu}(\xi, \tau) \right\} \times \delta^{(D)}(X_\alpha(\xi, \tau) - X_\alpha(\xi', \tau')) T^{\mu\nu}(X(\xi', \tau')) \right\} \times (\psi_k(-\pi, A) \bar{\psi}_k(\pi, A) \psi_k(\sigma, A) \bar{\psi}_k(\sigma, A) = \sum_{p=1}^{22} [ \int \left( \prod_{\substack{0 \le \tau \le \sigma \le A \\ 0 \le \xi \le A}} d\psi(\xi, \tau) \right) \times \exp \left\{ \int_0^A d\tau \int_{-\pi}^{\pi} d\xi (\bar{\psi}_k(\gamma^\alpha \partial_\alpha) \psi_k)(\xi, \tau) \right\} (\psi_k(-\pi, A) \bar{\psi}_k(\sigma, A)) \times \exp \left\{ - \frac{\beta}{2} \int_0^A d\tau \int_0^A d\tau' \int_{-\pi}^{\pi} \frac{d\xi}{-\pi} \int_{-\pi}^{\pi} \frac{d\xi'}{-\pi} d\xi' (\bar{\psi}_k \psi_k)(\xi, \tau) T_{\mu\nu}(\xi, \tau) \right\} \times \delta^{(D)}(X(\xi, \tau) - X(\xi', \tau')) T^{\mu\nu}(X(\xi', \tau')) \right\} ] \times [ [ \int \left( \prod_{\substack{0 \le \tau \le \sigma \le A \\ 0 \le \xi \le A}} d\psi(\xi, \tau) \right) \exp \left\{ \int_0^A d\tau \int_{-\pi}^{\pi} d\xi (\bar{\psi}_k(\gamma^\alpha \partial_\alpha) \psi_k)(\xi, \tau) \right\} \times \exp \left\{ - \beta \int_0^A d\tau \int_0^A d\tau' \int_{-\pi}^{\pi} \frac{d\xi}{-\pi} \int_{-\pi}^{\pi} \frac{d\xi'}{-\pi} d\xi' (\bar{\psi}_k \psi_k)(\xi, \tau) T_{\mu\nu}(X(\xi, \tau)) \right\} \times \delta^{(D)}(X(\xi, \tau) - X(\xi', \tau')) T^{\mu\nu}(X(\xi', \tau')) \right\} \times (\psi_k(\sigma, 0) \bar{\psi}_k(\pi, 0)) ]\) (3.22)

$^1$请注意，下述任一关键结果，均源于所选特殊曲面类

\(\lim_{\substack{\epsilon \to 0 \\ \zeta \to 0}} [ \int_0^A d\tau \int_0^A d\tau' \int_{-\pi}^{\pi} \frac{d\xi}{-\pi} \int_{\xi' + \epsilon}^{\xi - \epsilon} d\xi'' (\bar{\psi}_k \psi_k)(\xi, \tau) T_{\mu\nu}(X(\xi, \tau)) \times \delta^{(D)}(X(\xi, \tau) - X(\xi', \tau')) T^{\mu\nu}(X(\xi', \tau')) ] = 0\) (3.21-a)

由于我们的取向张量字符串世界表（$X(\xi, \tau)$）满足对于 \(\xi \neq \xi'\) 且 \(\zeta, \zeta' \in [0, A]\)

\(T^{\mu\nu}(X(\xi, \tau)) \cdot T_{\mu\nu}(X(\xi', \tau')) = 0\) (3.21-b)

(这些“字符串固定时间”环 $X_0(\xi, \zeta) \equiv \int_{\xi'}^{\xi} d\xi''$ 仅具有简单孤立的自交点（“右”环），在这些自交点处的非平凡切线被假设总是相互正交：$T_{\mu\nu}(X(\xi, \zeta))T^{\mu\nu}(X(\xi', \zeta)) = 0$，作为费米子排他泡利原理对这些完整费米子“夸克轨迹”的玻色子片段 $C_P(\xi)$ 仍然作用的残余。)

及其归一化条件为单位

\(\bar{Z}_{pp}[C_{(x-\sigma)X(\sigma)}, X_\mu(\sigma, \xi), A] = 1.\) (3.23)

通过强加识别

\(g^2 N_c = \beta\)

在QCD(U(Nc))测距耦合常数与由(3.3)描述的我们的非线性弦理论之间，我们得到QCD(U(Nc))威尔逊环(3.17)与表面平均费米子传播子(3.19)之间的识别

\(\langle W_{kd}[C_{(x-\sigma)X(\sigma)}, A_\mu(x^\sigma)] \rangle_{\text{Yang-Mills } U(N_c)} = \int_0^\infty dA \langle Z_{kd}[C_{(x-\sigma)X(\sigma)}, X_\mu(\sigma, \xi), A] \rangle_s.\) (3.24)

上述方程是本简报的主要结果，并将我们之前针对Ref. [1]中't Hooft极限所做的研究推广到U(Nc)色群的情况。

最后我们指出，通过在时空上考虑紫外截断 \(\Delta X^\mu(\sigma, \tau) \ge 1/\Lambda$，我们提出的非动态2D费米子（\(\langle (\bar{\psi} \hat{\psi}_k) = \mu = \text{constant}\)）情况下的自避弦理论(3.18)产生了外在弦，其拓扑不变量为弦世界表自交点数，作为所提QCD弦的有效弦理论，正如在第一个Ref. [6-8]中推测的那样（有关此研究及随附附录，参见Ref. [9]）。

最后，值得将(3.19)重写为一种形式，其中出现与外部白噪声高斯辅助反对称张量场的相互作用，如Ref. [1]所建议。即：

\(\exp \left\{ -\frac{\beta}{2} \int_0^A d\tau \int_0^A d\tau' \int_{-\pi}^\pi d\tau (\bar{\psi}(\xi, \tau) \psi(\xi, \tau)) \times T^{\mu\nu}(X_\alpha(\xi, \tau)) \right\} \times \delta^{(D)}(X(\xi, \tau) - X(\xi', \tau')) T_{\mu\nu}(X_\rho(\xi', \tau')) = \int D^F B_{\mu\nu}(x) \exp \left\{ -\frac{1}{2} \int B_{\mu\nu}^2(x) d^D x \right\} \times \exp \left\{ i \int B_{\mu\nu}(x) J^{\mu\nu}(x, S) \right\}\) (3.25)

带有动态弦世界表电流

\(J^{\mu\nu}(x, S) = \beta \left[ \int_{-\pi}^\pi d\xi \int_0^A d\tau T^{\mu\nu}(X(\xi, \tau)) \left( \sum_{p=1}^{22} \bar{\psi}_p \psi_p \right)^{1/2} \times \delta^{(D)}(x - X(\xi, \tau)) \right].\) (3.26)

## 3.4 附录 A：外在弦的简化协变弦模型

本附录的目标非常谦逊：我们为弹性弦编写协变作用，并在Polyakov路径积分框架内对协变书写理论的截断版本进行量子化。

让我们从在符合规范下考虑弹性弦的经典作用开始我们的研究。

$$S_0 = \frac{1}{2\pi\alpha'} \int d^2z \rho + \gamma \int d^2z \rho \left[ \left(-\frac{1}{\rho}\partial^2 X\right)^2 + i\frac{\lambda_{ab}}{\rho}(\partial_a X \partial_b X - g_{ab}) \right].$$ (A-1)

弦表面由 $X = X(z)$ 描述，其中 $X$ 是 $D$ 维欧几里得空间中的表面向量位置；$z_a$ ($a = 1, 2$) 是世界表坐标。(A-1)中的第一项是Nambu项，其弦张力等于 $1/2\pi\alpha$。第二项是外在曲率的平方，其刚度耦合常数表示为 $\gamma$ ($\gamma = \lim_{N_c \to \infty} (g^2(N_c))$)，且 $\lambda^{ab}(z)$ 是拉格朗日乘数，它确保度量 ($g_{ab}$) 与内在度量 ($\partial_a X \partial_b X$) 重合。

让我们通过将 $\rho(z) = g_{ab}(z)$ 提升为动态场来考虑作用(A-1)的协变版本。此程序产生以下作用

$$S_1[X(z), g_{ab}(z), \lambda_{ab}(z)] = \frac{1}{2\pi\alpha} \int d^2z \sqrt{g} + \int d^2z \sqrt{g} [\gamma(-\Delta_g X)^2 + i\lambda_{ab}(g_{ab} - \partial_a X \partial_b X)].$$ (A-2)

这里 $\sqrt{g(z)} = \det(g_{ab}(z))$ 且 $-\Delta g = -\frac{1}{\sqrt{g}}\partial_a(g^{ab}\sqrt{g}\partial_b)$ 是与内在度量 $g_{ab}(z)$ 相关的拉普拉斯-贝尔特拉米算子。

在Polyakov路径积分量子化有效框架中，理论(A-1)的配分泛函应由以下给出

$$Z = \int D^c[g^c]D^c[X]D^c[\lambda_{ab}] \times \exp -S_1[X(z), g_{ab}(z), \lambda_{ab}(z)]$$ (A-3)

其中泛函测度是DeWitt协变泛函测度 [1]。

让我们假设约束场由内在度量 $\lambda_{ab}(z) = \langle \lambda \rangle g_{ab}(z)$ 近似。（通常平均场近似 $\lambda_{ab}(z) = i(\lambda)\delta_{ab}$ 的协变版本，其中 $\langle \lambda \rangle$ 为正固定值。）作为这一假设的结果，我们得到截断理论。

$$Z_{(T)} \equiv D^c[g^c]D^c[X] \exp -S^{(T)}[g_{ab}(z), X(z)]$$ (A-4)

其中截断作用理论写为

$$S^{(T)}[g_{ab}, X] = \frac{1}{2\pi\alpha'} \int d^2z \sqrt{g(z)} + \gamma \int d^2z [(-\Delta_g X)^2] + (\lambda) \int d^2z \sqrt{g} g^{ab} \partial_a X \partial_b X + (\lambda) \int d^2z \sqrt{g(z)}.$$ (A-5)

为了计算(A-4)中的X泛函积分，我们考虑非局部变量变换

$$X_\mu(z) = (-i(\Delta_g)^{1/2}\psi_\mu(z)), \quad \mu = 1, \dots, D.$$

这里 $-i(\Delta_g)^{-1/2}$ 是一个定义良好的自伴（伪微分）算子。截断作用采取以下形式，类似于z域中的标量场

$$S^{(T)}[g_{ab}, \vartheta] = \left( \frac{1}{2\pi\alpha'} - \langle \lambda \rangle \right) \int d^2z \sqrt{g} + 2\langle \lambda \rangle \int d^2z \frac{1}{2} g^2 + 2\gamma \int d^2z \frac{1}{2} (\sqrt{g} \vartheta (-\Delta_g) \vartheta)(z).$$ (A-6)

(协变)泛函测度 $D^c[x]$ 的变化由以下给出

$$D^c[x] = (\text{det}(-\Delta_g)^{-1})^{D/2} \times D^c[\vartheta].$$ (A-7)

我们计算中的主要步骤是将上述写出的泛函行列式定义为 $\text{det}^{-D/2}(-\Delta_g)$。通过选择符合规范 $g_{ab} = e^{\sigma} \delta_{ab}$ 并计算协变高斯 $\vartheta$-泛函积分，我们得到部分结果 [1]

$$Z_{(T)} = \int D[\vartheta] \exp \left( -\frac{26-D}{48\pi} \int \left[ \frac{1}{2} (\partial_a \varphi)^2 + \mu_R^2 e^\sigma e^d z \right] \right) \times \text{det}^{-D/2} (-2\gamma \Delta_g + 2\langle \lambda \rangle)$$ (A-8)

其中

$$\mu_R^2 = \lim_{\epsilon \to 0} \frac{2-D}{4\pi\epsilon} + \frac{1}{2\pi\alpha'} = (\lambda)$$

可被视为裸弦张力 $1/2\pi\alpha'$ 的重整化。我们现在分析未重整化的泛函行列式

$$\exp -S_{EFF}[\varphi] = \text{det}^{-D/2} \left( -\Delta_g + \frac{\langle \lambda \rangle}{\gamma} \right).$$

通过适当时间处方定义，我们得到上述写出作用的反项。显式地

$$S_{EFF}[\varphi] = \lim_{\epsilon \to 0} \frac{D}{2} \int_\epsilon^\infty \frac{dT}{T} Tr \left( \exp -T \left( -\Delta_g + \frac{\langle \lambda \rangle}{\gamma} \right) \right).$$ (A-9)




现在已知，$S_{EFF}[\varphi]$ 的反项由庞大的 Laplace-Beltrami 算符对角部分的渐近展开决定，该展开已列表

$$
\lim_{T \to 0} \operatorname{Tr} \left( \exp \left( -T \left( -\Delta_g + \frac{\langle \lambda \rangle}{\gamma} \right) \right) \right)
= \int d^2z \, \frac{e^\varphi}{2\pi} \lim_{T \to 0^+} \left( \frac{1}{T} \right) - \frac{1}{2\pi} \Delta \varphi + \frac{1}{2\pi} e^\varphi \cdot \frac{\langle \lambda \rangle}{\gamma} (z).
$$

将 (A-10) 代入 (A-9)，我们直接得到与二维固有“质量” $\langle \lambda \rangle / \gamma$ 相关的以下反项

$$
\frac{D}{2} \cdot \frac{1}{2\pi} \cdot \frac{\langle \lambda \rangle}{\gamma} \lg \left( \frac{1}{\varepsilon} \right) \int d^2z \, e^{\varphi(z)}.
$$ (A-11)

因此，基于反项 (A-11)，我们得到刚度逆数 $\beta = 1/\gamma$ 的以下重整化定律（通过选择 $\langle \lambda \rangle = 1$）

$$
\frac{1}{\beta_R} = \frac{1}{\beta_0} - \frac{D}{2} \cdot \frac{1}{2\pi} \lg(\varepsilon).
$$ (A-12)

方程 (A-12) 给出了运行耦合常数 $\beta$ 的固有二维动量依赖性

$$
\beta_R(p^2) = \frac{\beta_0(p^2=0)}{1 - \frac{D}{2} \frac{\beta_0}{2\pi} \cdot \lg \left( \frac{\varepsilon}{p^2} \right)}.
$$ (A-13)

指出 (A-13) 中的 $D/2$ 因子是有启发性的，它在我们的计算中以自然方式出现。

由于天真地期望弦扰动相位 $p^2$-小 ($p \in R^2$) 将对应于底层 QCD 场论在其非扰动相位 $k^2 \to +\infty$ ($k \in R^4$)，可以看出 (A-13) 来自 QCD 的弦表示，对大 $N_c$ 时耦合常数渐近行为的“奇怪”QCD 场论描述给出了自然解释，即

$$
\lim_{k \to \infty} \left( N_c \lim_{N_c \to \infty} (g^2 N_c)_{\mathrm{ren}}(k^2) \right) = 0.
$$ (A-14)

作为一般结论，可以看出在非解析场论连续方法之外的 QCD 中仍然存在大量不完全被理解的现象——格点近似。

## 3.5 附录 B：玻色子 $\lambda\phi^4 - O(N)$ 场论中的环空间方案及 $R^D, D > 4$ 的 QCD 平凡性

让我们通过考虑 $D$ 维欧几里得时空中 \(O(N)\)（对称相）\(\lambda\phi^4\) 场论的（裸）格林函数生成泛函来开始我们的研究

$$
\begin{aligned}
Z[J^a(x)] = \int \prod_{a=1}^N d\mu[\Phi^a(x)] \times \exp \Bigg\{ &- \frac{\lambda_0}{4} \int d^D x \left( \sum_{a=1}^N \Phi^a(x)^2 \right)^2 (x) \\
&- \int d^D x \left( \sum_{a=1}^N J^a(x) \Phi^a(x) \right) \Bigg\}
\end{aligned}
$$ (B-1)

其中 \(\Phi^a(x)\) 表示一个 \(N\) 分量实标量 \(O(N)\) 场，$(\mu_0, \lambda_0)$ 为（裸）质量和耦合参数，(B-1) 中的高斯泛函测度为

$$
\begin{aligned}
\prod_{a=1}^N d\mu[\Phi^a(x)] = \prod_{a=1}^N \left( \prod_{x \in R^D} d\Phi^a(x) \right) \exp \Bigg\{ &- \frac{1}{2} \int d^D x \left( \sum_{a=1}^N (\partial_\mu \Phi^a)^2 \right)^2 (x) \\
&+ \mu_0^2 \sum_{a=1}^N (\Phi^a)^2(x) \Bigg\}
\end{aligned}
$$ (B-2)

现在，为了获得泛函被积项 (B-2) 的有效表达式，以便我们可以计算 $\Phi^a$ 泛函积分，我们将相互作用 $\lambda\phi^4$ 项写成以下形式

$$
\begin{aligned}
\exp \left\{ - \frac{\lambda_0}{4} \int d^D x \left( \sum_{a=1}^N (\Phi^a(x))^2 \right)^2 \right\} \\
= \int d\mu[\sigma] \cdot \exp \left\{ -i \int d^D x \, \sigma(x) \left( \sum_{a=1}^N (\phi^a(x))^2 \right) \right\}
\end{aligned}
$$ (B-3)

其中 $\sigma(x)$ 是一个辅助标量场，(B-3) 中的 $\sigma$ 泛函测度由以下给出

$$
d\mu[\sigma] = \left( \prod_{x \in R^D} d\sigma(x) \right) \exp \left\{ - \frac{1}{2} \int d^D x \, \frac{2}{\lambda_0} \sigma^2(x) \right\}
$$ (B-4)

协方差为

$$
\langle \sigma(x_1) \sigma(x_2) \rangle_\sigma = \int d\mu[\sigma] \, \sigma(x_1) \sigma(x_2) = \frac{\lambda_0}{2} \delta^{(D)}(x_1 - x_2).
$$ (B-5)

最后的结果允许我们将 $\delta(x)$ 场视为噪声强度为 $\frac{\lambda}{2\pi}$ 的随机高斯势。

将 (B-4) 代入 (B-2) 后，由于 $\Phi$ 泛函积分属于高斯类型，我们可以显式地计算它们。因此我们得到结果

$$
\begin{aligned}
Z[J^\alpha(x)] &= \int d\mu[\sigma] \det^{-N/2}(-\Delta + \mu_0^2 - 2i\sigma) \\
&\times \exp \left\{ \frac{1}{2} \int d^Dx \, d^Dy \, J^\alpha(x)(-\Delta + \mu_0^2 - 2i\sigma)\delta_{ab}J^b(y) \right\}.
\end{aligned}
$$ (B-6)

在研究的这个阶段，我们实施主要思想：遵循 Symanzik 的分析，我们将 (B-6) 中的 $\sigma$-泛函被积项表示为定义在随机路径 Feynman-Kac-Wiener 空间中的泛函，通过利用粒子质量为 $\mu_0$ 在外部随机高斯势 $\sigma(x)$ 存在下的非相对论欧几里得传播子的著名随机路径表示

$$
(-\Delta + \mu_0^2 - 2i\sigma)^{-1}(x, y) = \int_0^\infty d\zeta \, G(x, y, \sigma)(\zeta)
$$ (B-7)

$$
\log \det(-\Delta + \mu_0^2 - 2i\sigma) = -\int_0^\infty \frac{d\zeta}{\zeta} \int d^Dx \, F(x, x, \sigma)(\zeta)
$$ (B-8)

其中非相对论传播子由以下给出

$$
G(x, y, \sigma)(\zeta) = \int d\mu\{w_{xy}^{(\zeta)}\} e^{i \int d^D\sigma(z)(w_{xy}^{(\zeta)}(z))}
$$ (B-9)

带有 Feynman-Kac-Wiener 路径测度

$$
d\mu\{w_{xy}^{(\zeta)}\} = \left( \prod_{\substack{0 < \alpha < \zeta \\ w(0)=x \\ w(\zeta)=y}} dw[\alpha] \right) \exp \left\{ -\frac{1}{2} \int_0^\zeta \left( \frac{dw}{d\alpha} \right)^2 - \frac{1}{2} \mu_0^2 \zeta \right\}
$$ (B-10)

以及由以下定义的（随机）世界线电流

$$
j(w_{xu}^{(\zeta)})(z) = \int_0^\zeta \delta^D(z - w_{xu}^{(\zeta)}(\alpha)) \, d\alpha.
$$ (B-11)

因此，我们得到在随机高斯势存在下，将 $\lambda_0^4 O(N)$ 理论重新表述为随机路径 $\{w_{xy}^{(G)}(\alpha)\}$ 理论的提议

$$
\begin{aligned}
Z[J^a(x)] = \int d\mu[\sigma] \times \exp \Bigg\{ & \frac{N}{2} \int_0^\infty \frac{d\zeta}{\zeta} \int d^D x \int d\mu[w_{xx}^{(G)}] \\
& + \exp \left( i \int d^D z \, \sigma(z) \{ j(w_{xx}^{(G)})(z) \} \right) \Bigg\} \\
\times \exp \Bigg\{ & \frac{1}{2} \int d^D x \, \rho^y \sum_{s=1}^N J_a(x) \Bigg[ \int_0^\infty d\zeta' \int d\zeta \, [w_{xy}^{(G)}] \\
& \times \exp \left( i \int d^D z \, \sigma(z) \{ j(w_{xy}^{(G)})(z) \} \right) \delta_{ab} \cdot J_b(y) \Bigg] \Bigg\}.
\end{aligned}
$$ (B-12)

我们将使用随机路径表述 (B-12) 来分析 $\lambda_0^4$ 理论的相关函数。作为一个有用的说明，我们注意到通过使用 (B-12)，一般 $k$ 点（裸）相关函数具有自由场的一般结构

$$
\langle \Phi_{i_1}(x_1) \dots \Phi_{i_k}(x_k) \rangle_\Phi
= \begin{cases}
0 & \text{if } k = 2j + 1 \\
\sum_{(2j+1)} \langle \Phi_{i_1}(x_{t_1}) \Phi_{i_2}(x_{t_2}) \rangle_\Phi \dots \langle \Phi_{i_{k-1}}(x_{t_{k-1}}) \Phi_{i_k}(x_{t_k}) \rangle_\Phi & \text{if } k = 2j \ \text{(pairings)}
\end{cases}
$$ (B-13)

其中 (B-13) 中的量子平均值 $\langle \rangle_\Phi$ 由 $\lambda_0^4$ 分区泛函 $Z[0]$ 定义（参见 (B-1)，其中 $J^a(x) \equiv 0$）。

由于这个结果，我们仅需研究 2 点相关函数的性质

$$
\begin{aligned}
\langle \Phi_{i_1}(x_1) \Phi_{i_2}(x_2) \rangle_\Phi = \delta_{i_1 i_2} \Bigg\langle \int_0^\infty d\zeta \, d\mu[w_{x_1 x_1}^{(G)}] \\
\times \exp \left\{ i \int d^D z \, \sigma(z) \{ j(w_{x_1 x_2}^{(G)})(z) \} \right\} \\
\times \exp \left\{ \frac{N}{2} \int_0^\infty \frac{d\zeta}{\zeta} \int d^D x \int d\mu[w_{xx}^{(G)}] \right. \\
\left. \times \exp \left[ i \int d^D z \, \sigma(z) \{ j(w_{xx}^{(G)})(z) \} \right] \Bigg\}_0 \right\rangle.
\end{aligned}
$$ (B-14)

让我们计算 (B-4) 和 (B-5) 中的 $\sigma$-泛函平均值 $\langle \rangle_\sigma$。对于



在本任务中，我们将“闭合路径项”按 $N$ 的幂进行展开。具体而言

\(\langle \Phi_{i_1}(x) \Phi_{i_2}(y) \rangle = \delta_{i_1 i_2} \sum_{k=0}^\infty \left( \frac{N}{2} \right)^k \left\{ \prod_{l=1}^k \int_0^\infty \frac{d\zeta_l}{\zeta_l} \int d^D x_l \right.\)
\(\times \int d\mu[w_{xx_l}^{(\zeta_l)}] \times \int_0^\infty d\zeta \times \int d\mu[w_{xy}^{(\zeta)}] \right\}\)
\(\times \left\langle \exp \left\{ i \sum_{l=1}^k k \int d^D z \sigma(z) \times j(w_{xx_l}^{(\zeta_l)})(z) \right. \right.\)
\(\left. \left. + i \int d^D \sigma(z) j(w_{xy}^{(\zeta)})(z) \right\} \right\rangle\)
(B-15)

并且，由于 (B-15) 中的 \(\sigma\)-平均值属于高斯类型，我们可以对其进行精确计算。结果如下

\(\langle \Phi_{i_1}(x) \Phi_{i_2}(y) \rangle = \delta_{i_1 i_2} \sum_{k=0}^\infty \left( \frac{N}{2} \right)^k \left\{ \prod_{l=1}^k \int_0^\infty \frac{d\zeta_l}{\zeta_l} \int d^D x_l \int d^D x'_l \int d\mu[w_{xx_l}^{(\zeta_l)}] \right.\)
\(\times \int_0^\infty d\zeta \times \int d\mu[w_{xy}^{(\zeta)}] \times \exp \left\{ -\frac{1}{4} \lambda \left( 2 \sum_{l \neq l'}^k \int_0^{\zeta_l} d\alpha \times \int_0^{\zeta_{l'}} d\alpha' \right.\right.\)
\(\times \delta^{(D)}(w_{xx_l}^{(\zeta_l)}(\alpha_l) - w_{xx_{l'}}^{(\zeta_{l'})}(\alpha_{l'})) \right)\)
\(+ \left( \sum_{l \neq l'}^k \int_0^{\zeta_l} d\alpha_l \int_0^{\zeta_l} d\alpha'_l \delta^{(D)}(w_{xx_l}^{(\zeta_l)}(\alpha_l) - w_{xx_l}^{(\zeta_l)}(\alpha'_l)) \right)\)
\(+ \left( 2 \times \sum_{l=0}^k \int_0^{\zeta_l} d\alpha_l \times \int_0^\zeta d\alpha' \delta^{(D)}(w_{xx_l}^{(\zeta_l)}(\alpha_l) - w_{xy}^{(\zeta)}(\alpha) - w_{xy}^{(\zeta)}(\alpha)) \right)\)
\(+ \left( \int_0^\zeta d\alpha \int_0^\zeta d\alpha' \delta^{(D)}(w_{xy}^{(\zeta)}(\alpha) - w_{xy}^{(\zeta)}(\alpha_1)) \right) \right\} \right\}\)
(B-16)

上述表达式是 \(\lambda \Phi^4 - O(N)\) 理论的两点相关函数，表达为一组相互作用的随机路径系统，在路径自交点处具有排斥性自相互作用。

现在我们可以为 \(D > 4\) 时的理论平凡性现象提供拓扑解释。首先，我们注意到相关函数 (B-17) 将与自由相关函数不同，即

\(\langle \Phi_{i_1}(x) \Phi_{i_2}(y) \rangle^{\text{FREE}} = \delta_{i_1 i_2} \left( \int_0^\infty d\zeta d\mu[w_{xy}^{(\zeta)}] \right)\)
(B-17)

如果 (B-16) 中 delta 函数所暗示的路径交集在 \(R^D\) 时空中是非空集合。我们打算论证，对于维度大于四的时空，这些交集是空的。首先，我们回顾一些拓扑学的著名概念：嵌入在 R^D 中的集合 A 的拓扑豪斯多夫维度为 d（d 为实数），如果覆盖它所需的 D 维球体（半径为 \(\gamma\)）的最小数量在 \(\gamma \rightarrow 0\) 时增长如 \(\gamma^{-d}\)。集合 A 和 B（均嵌入在 R^P 中）的（一般）交集规则由以下给出

\(d(A \cap B) = d(A) + d(B) - D\) (B-18)

众所周知，(B-16) 中随机路径的豪斯多夫维度为 2。直接应用规则 (B-18) 得出，(B-16) 中的交集具有 4 - D 的豪斯多夫维度。因此，对于 D > 4，这些集合是空的，从而导致平凡性现象（参见 (B-17)）。

最后，我们对 D \(\le\) 4 时随机路径表达式 (B-16) 中的发散性分析发表一些评论。首先，我们注意到 (B-16) 中涉及的所有路径积分都可以通过在 \(\lambda_0\) 中进行幂级数展开来精确计算。由此产生的适当时间 \(\zeta\) 积分通常会发散。通过使用正则化（例如对小适当时间进行截断），可以证明这些发散可以通过重整裸质量 \(\mu_0\) 和 (B-16) 中的作用路径项来吸收（或者等价地，在场论表述 (B-1) 中重整波函数和 \(\lambda_0\)-耦合）。

在此评论和说明阶段，值得指出的是，我们用于 QCD 的随机循环空间方法与基于适当超对称 \(\sigma\)-模型表述的无背景共形超弦方法之间没有简单关系，前者中定义弦世界表边界的循环是不可微路径，并严格表示与物质内容 E 相关的函数行列式 [这意味着在我们的方法中，没有物质源就没有纯杨-米尔斯量子理论（没有胶子环）]；后者基于适当超对称 \(\sigma\)-模型表述，用于无背景中的共形超弦（参见 [10] 和 [11]）。请注意，在这种情况下，这种弦/测距场二重性仍然没有从第一原理得到真正的推导。

在我们本说明中提出的玻色子 QCD 弦表示中，可以看到，由（欧几里得）量子弦向量位置采样的连续流形的豪斯多夫维度为四（一个非常粗糙的布朗玻色子表面，填充 R^4 中的任何四维体积）。然而，预计由 2D-费米子场采样的流形的豪斯多夫维度应为负二。结合这些结果，可以看到 QCD 弦世界表的有效豪斯多夫维度为二，从而允许应用所有经典光滑微分拓扑和几何概念。如果所有这些结果都证明是严格的，可以看到，我们的自避费米子弦表示给出了一个“证明”，即 QCD(U(Nc)) 应该预期为维度大于四的时空中的平凡量子场理论（带有红外截断！）。

最后，我们应该指出，我们对 QCD 中弦表示的提议与那些高度依赖弦 Liouville 场理论作为真正的 2D 场理论（如 [12] 所提议）的提议没有明显的重叠，即使在非临界弦理论中经过一些共形施加后，它们可以被解释为额外的（非物理的）五维坐标。

值得注意的是，这些针对 N = 4 超对称 QCD 的 Kaluza-Klein 弦表示可以被视为弦理论中古老优美结果的“现代/几何/拓扑”版本，即带有 U(N) Chan-Paton 因子的弦在消失的 Regge 坡极限的低能极限下正式导致无质量和有质量的杨-米尔斯散射振幅 [13]。

## 3.6 参考文献

- [1] Botelho, L.C.L.: 玻色子和费米子路径积分方法，表示 – 量子场理论中的连续随机几何. Nova Science, New York (2008).
- [2] Botelho, L.C.L.: Phys. Rev. D 40, 660 (1989).
- [3] Botelho, L.C.L.: Phys. Rev. D 41, 3283 (1990).
- [4] Botelho, L.C.L.: Phys. Lett. B 152, 358 (1985).
- [5] Botelho, L.C.L.: Rev. Bras. Fis. 16, 279 (1986).
- [6] Polyakov, A.: Nucl. Phys. B 268, 406 (1986).
- [7] Peliti, L., Leibler, S.: Phys. Rev. Lett. 54, 1690 (1980).
- [8] Duplantier, B.: Commun. Math. Phys. 85, 221 (1982).
- [9] Karakasis, A.I., Ktorides, C.H.: Phys. Lett. B 235, 90 (1990).
- [10] Fradkin, E.S., Tseytlin, A.A.: PLB ISS. 316 (1981).
- [11] Maldacena, M.: Phys. Rev. Lett. 80, 4859 (1988).
- [12] Gubser, S.S.: Klebanov, I.R., Polyakov, A.M.: 来自非临界弦理论的测距理论相关函数. arXiv:hep-th/9802109.
- [13] Botelho, L.C.L.: PRD 35(4), 1515–1518 (1987).

## 第 4 章

# 用于评估夸克间势和非临界弦散射振幅的弦函数积分形式主义

我们对 Polyakov 非临界和 Nambu-Goto 临界弦理论进行了新的路径积分研究。

我们还评估了带有外在项的 Nambu-Goto 弦理论中夸克间势的长距离渐近行为。我们还提出了一种替代性的、全新的带有四阶二维量子引力的协变 Polyakov 弦路径积分观点。

## 4.1 引言

对于强相互作用的物理合理描述，最有前途的数学形式主义之一是量子色动力学。在强相互作用物理学中，可物理探测的介子量子激发的图像，例如，是一对夸克-反夸克束缚连接两者粒子的时空非阿贝利胶子表面出现的量子力学色彩不变概率。

对于数学表述来说，将著名的量子 Wilson 环视为基本测距不变动态变量似乎很诱人，其中环 C（定义非阿贝利全态因子）由夸克-反夸克（时空）Feynman 轨迹给出（[1]、[2]）（另见第 1 章和第 2 章）。

因此，人们正在寻找量子 Wilson 环的循环空间动力学方程（至少在格子上的形式基础上），这支持了对 Q.C.D. 完整弦解的希望，至少在大色数情况下（[1]）（另见第 3 章）。





因此，研究路径积分几何动力学字符串传播子是自然而然的，以便使字符串与QCD之间的这种联系在数学上更加精确（[3]（另见第2章和第3章））。

第4章的组织如下：在第2节中，我们对Nambu-Goto字符串路径积分进行了详细研究。在第3节和附录A及B中，我们将第2节的结果扩展到存在外形几何的情况。在第3节中，我们还通过假设QCD在大距离下由Nambu-Goto外形字符串表示，提出了关于重夸克势大距离渐近行为的新结果。

在第4节和附录C中，我们对Polyakov的非临界字符串提出了一个新建议。

## 4.2 经典玻色子表面理论与Nambu-Goto字符串路径积分的基本结果

让我们首先考虑一个给定的连续可微、全局可定向、紧致曲面 $S_c$，其边界由一条不自交的光滑曲线 $C$ 给出，并且完全沉浸在时空 $R^D$ 中。其数学描述由二维域 $\Omega$ 上的一个 $C^1(\Omega)$ 二维向量场 $X_\mu(\xi_1, \xi_2), (\mu = 1, \dots, D)$ 给出（与 $S$ 的固定规定拓扑兼容）。

Nambu-Goto-Buff-Lovett-Stillinger ([1]) 面积由通常的几何积分给出（$(\xi_1, \xi_2) := \xi$）

\( A(S_c) = \int_\Omega (\det\{h_{ab}(\xi)\})^{1/2} d^2\xi \) (4.1)

with \( h_{ab}(\xi) = (\partial_a X^\mu \partial_b X_\mu)(\xi) \) denotes the metric tensor induced on the surface $S_c$.

请注意曲率标量

\( R(X^\mu) = \{h^{ab}(Ric)_{ab}\}(X^\mu(\xi)); \)

\(\left[ Ric_{ab}(X^\mu(\xi)) \right] = R_{abcd} = \frac{1}{2} \left( \frac{\partial^2 h_{ac}}{\partial x^b \partial x^d} - \frac{\partial h_{bc}}{\partial x^a \partial x^d} - \frac{\partial^2}{\partial x^b \partial x^c} \right. \left. + \frac{\partial^2 g_{cd}}{\partial x^a \partial x^c} + g_{rs}(\Gamma^r_{ad} \Gamma^s_{bc} - \Gamma^r_{ac} \Gamma^s_{bd}) \right) R^c_{acb}(X^\mu(\xi)) = (\partial_c \Gamma^a_{ba} - \partial_b \Gamma^a_{ca} + \Gamma^a_{ba} \Gamma^c_{cd} - \Gamma^a_{ca} \Gamma^c_{bd})(X^\mu(\xi))\)

自然地

\(\Gamma^a_{bc} = \left( \frac{1}{2} h^{ar} \left( \frac{\partial}{\partial \xi^c} h_{rc} + \frac{\partial}{\partial \xi^c} h_{rb} - \frac{\partial}{\partial \xi^r} h_{bc} \right) \right)\)

必须满足源自高斯定理的拓扑约束。对于没有“柄”的无边界紧致曲面的情况

\(\frac{1}{2\pi} \left( \int_\Omega (\sqrt{h} R) X^\mu(\xi) d^2\xi \right) = 2 - 2g,\) (4.2)

其中 g 表示 \(S_c\) 的“洞”的数量。

再次注意，域 \(\Omega\) 必须与曲面拓扑兼容 [4]。

在黎曼曲面 \(S_c\) 上上述泛函的最重要性质是，在曲面 \(S\) 的局部微分同构群下具有局部不变性（我们指出，在对曲面 \(S_c\) 施加上述数学条件并额外假设 \(C^\infty\)-可微性的情况下，作为数学结果，\(S_c\) 现在可以被赋予复结构，使其成为黎曼曲面，由 \(\Omega \subset R^2\) 上的全纯向量场参数化：\(X^\mu(\xi_1, \xi_2) = X^\mu(z)\)，其中 \(z = \xi_1 + i\xi_2, i = \sqrt{-1}\)）。

\(\xi'_a - \xi_a = \delta \xi_a := E_a(\xi)\)
\(\delta X_\mu(\xi) = \epsilon_a(\xi) \partial^a X_\mu(\xi).\) (4.3)

值得注意的是，曲面 \(S_c\) 的微分同构局部群下上述指出的局部不变性可以扩展到全局微分同构情况，仅适用于 g = 0（无“柄”）的平凡拓扑曲面（参见 eq. (4.2)）。

因此，让我们追随 R.P. 费曼在路径积分理论中对量子系统“经典-随机”历史的求和（与经典力学系统的对应物，如我们的情况：量子力学对应原理在起作用），以量化我们的弦理论（曲线 C 可以被视为我们的经典弦，曲面 \(S_c\) 表示其在时空 \(R^D\) 中的欧几里得量子轨迹），通过一个湮灭弦过程。

\(G(C) = \sum_{g=0}^\infty \left\{ \int_{X_\mu(\xi)|_{\xi \in \partial \Omega} = C^\mu = C^\mu(\sigma)} d_h \mu[X_\mu(\xi)] \times \exp \left\{ - \frac{1}{2\pi \alpha'} A(S_c) \right\} \right.\)
\(\times \delta^{(F)} \left( \left[ \int_C K_h(\sigma) d\sigma + \frac{1}{2\pi} \int (\sqrt{h} R) (X^\mu(\xi) - (2-2g)) \right] \right\}.\) (4.4)

这里 \(\alpha'\) 表示Regge斜率参数，其维度为质量平方的逆（在自然单位制 \(h = c = 1\) 中）。这里 \(K_h(\sigma)\) 是曲面边界 C 的测地曲率。

上述非多项式2D量子场理论在其数学扰动计算结构上有些复杂，因为 $d\mu_\mu(X^\mu(\xi))$ 不是通常的费曼乘积度量，而是“加权”费曼乘积度量 [第2章]，以保持几何动力学弦传播子 eq. (4.4) 在主要理论对称性 eq. (4.3) 作用下的不变性。明确地

$$d\mu_\mu[X^\mu(\xi)] := \prod_{\xi \in \Omega} \left( (h(X(\xi)))^{1/4} dX_\mu(\xi) \right). \quad (4.5)$$

上述弦向量位置上的局部微分同构不变泛函度量是从局部微分同构不变泛函黎曼度量得到的

$$||\delta X_\mu||^2 = \int_\Omega (h(X^\mu(\xi)))^{1/2} (\delta X_\mu(\xi)) (\delta X_\mu(\xi)) d^2\xi. \quad (4.6)$$

然而，评估所谓的Nambu-Goto弦路径积分 eq. (4.4) 的第一步是将量化过程视为经典系统运动周围的“量子涨落”（R.P. 费曼）：

$$X_\mu(\xi) = X_\mu^{CL}(\xi) + \left( \sqrt{\pi \alpha'} \right) \overline{X}_\mu(\xi) \quad (\hbar = 1). \quad (4.7)$$

经典动力学由曲面面积泛函在拓扑约束 eq. (4.2) 下的欧拉-拉格朗日方程给出。在继续之前，我们指出，只有在此步骤以及 $\Omega$ 的拓扑形式上才考虑拓扑约束。因此，我们可以明确忽略 eq. (4.4) 上的泛函拓扑约束。我们因此得到经典运动方程（一个狄利克雷非线性问题）

$$\begin{aligned} \Delta_h X_\mu^{CL}(\xi) &= 0 \\ X_\mu^{CL}(\xi)|_{\xi \in \partial \Omega} &= C^\mu. \end{aligned} \quad (4.8)$$

这里 $\Delta_h$ 表示与度量相关的称为拉普拉斯-贝尔特拉米算子的二阶椭圆算子

$$h_{ab}(\xi) = h_{ab}(X_\mu(\xi)) = (\partial_a X^\mu \partial_b X_\mu)(\xi).$$

$$\Delta_h = \left( \frac{1}{\sqrt{h}} \partial_a (\sqrt{h} h^{ab} \partial_b) \right) (\xi). \quad (4.9)$$

此时，必须正式地，至少对于平凡拓扑曲面 $S_c$，使用曲面 \( S_c \) 的局部微分同构群全局扩展的假设，以便在 \( S_c \) 上全局使用共形坐标系

\(\xi'_1 = \xi_1(\xi_1, \xi_2); \quad \xi'_2 = \xi_2(\xi_1, \xi_2).\)
\(h_{ab} X'^\mu(\xi') = \rho(X'^\mu(\xi')) \delta_{ab}.\)
(4.10)

新坐标由以下拉普拉斯-贝尔特拉米方程的全局（或局部）微分同构解给出（\( i = \sqrt{-1} \)）

\(d\xi'_1 + id\xi'_2 = \lambda(\xi_1, \xi_2) \left( \sqrt{h_{11}(X_\mu(\xi))} \, d\xi_1 + \frac{(h_{12}(X_\mu(\xi)) + i \sqrt{h(X_\mu(\xi))})}{\sqrt{h_{11}(X^\mu(\xi))}} \, d\xi_2 \right)\)
(4.11-a)

\(d\xi'_1 - id\xi'_2 = \mu(\xi_1, \xi_2) \left( \sqrt{h_{11}(X_\mu(\xi))} \, d\xi_1 + \frac{(h_{12}(X_\mu(\xi)) - i \sqrt{h(X_\mu(\xi))})}{\sqrt{h_{11}(X^\mu(\xi))}} \, d\xi_2 \right).\)
(4.11-b)

在 \( S_c \) 上的这个新坐标系中 ([4])

\(h_{ab}(X'_\mu(\xi')) = \rho^2(\xi') \delta_{ab} = \left( \frac{1}{|\lambda \rho|(\xi, \xi')} \right) \delta_{ab}.\)
(4.12)

如果现在为曲面 \( S_c \) 选择共形测距 \( h_{ab}(\xi) = e^{\varphi(\xi)} \delta_{ab} (\varphi(\xi) = 2 \ln \rho(\xi))\)，则将弦非线性椭圆问题 eq. (4.8) 归约为 \(\Omega\) 中研究较多的狄利克雷问题

\(\left\{ \begin{array}{l} \Delta_{u=\delta_{ab}} X'_\mu(\xi') = 0 \\ X'_\mu(\xi')|_{\xi \in \partial \Omega} = C'^\mu. \end{array} \right.\)
(4.13)

请注意，该问题的完整解由以下给出

\(X_\mu(\xi) = X'_\mu(\xi'(\xi))\)
(4.14)

eq. (4.13) 的解始终可以通过共形复变方法 ([4], [5]) 进行分析，特别是对于平凡拓扑情况（连通平面 \(\Omega'\)）([4])。

不幸的是，从纯扰动方法在 \(\alpha'\)-幂展开中围绕环展开来看，eq. (4.4)-eq. (4.5) 的结果量子理论（路径积分）似乎仍然是一个开放问题。

然而，在域 \(\Omega_{(R,T)}\) 为大小为 \(0 \le \xi_1 \le R; 0 \le \xi_2 \le T\) 的矩形的简单情况下，可以得到精确的一环结果（注意 \(C = \partial \Omega\)）。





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



上一节公式 (4.23) 的情况

```
A(\rho_1^\mu, \dots, \rho_N^\mu) = \frac{1}{Z} \left\{ \int D^\xi F[X_\mu(\xi)] \right.
\times \exp \left[ -\frac{1}{\pi \alpha'} \int_{R^2} \frac{1}{2} (\partial X_\mu \partial X_\mu)(\xi) d^2\xi \right]
\times \exp \left[ -\gamma^2 \int_{R^2} (\partial^2 X_\mu)(\partial^2 X_\mu)(\xi) d^2\xi \right]
\times \left[ \int_{R^{2N}} d^2\xi_j \left( \prod_{j=1}^N \exp(ip_{\mu j} X_\mu(\xi_j)) \right) \right] \right\}.
```

由于公式 (4.30) 是一个高斯泛函积分，可以得到一个精确结果，这里我们使用了如下结果

```
\left[ \frac{1}{(\pi \alpha')} (-\partial^2) + \gamma (\partial^2)^2 \right]^{-1} (\xi, \xi_1)
:= \pi \alpha' \left[ \left( -\frac{1}{2\pi} \ln |\xi - \xi'| \right) - \frac{1}{2\pi} \left( K_0 \left( \left( \frac{1}{\pi \alpha' \gamma^2} \right)^{1/2} |z - z'| \right) \right) \right].
```

即：

```
A(\rho_1^\mu, \dots, \rho_N^\mu)
= \int_{R^{2N}} d^2\xi_1 \dots d^2\xi_N
\times \left( \prod_{j=1}^N (\xi_i - \xi_j) - \frac{i p_i \cdot p_j}{\pi \alpha'} \right)
\times \left( \exp \left[ -\frac{\alpha'}{2} \sum_{i<j}^N K_0 \left( \left( \frac{1}{\pi \alpha' \gamma^2} \right)^{1/2} |\xi_i - \xi_j| \right) \right] \right).
```

不幸的是，来自弦外形函数的校正似乎并未修改通常的弗内齐亚诺-维拉索罗玻色闭弦谱。但这一不可行结果的明确证明仍然缺失。

此时，我们通过在雷格斜率常数 \(\alpha'\) 中的一环近似，分析了域 \(\Omega_{R,T}\)（即大小为 \(0 \le \xi_1 \le R\)、\(0 \le \xi_2 \le T\) 的矩形）的真空弦能（参见上一节公式 (4.15-a)）。

在这种情况下，我们有精确结果

```
\overline{G}[C(R,T)] = \exp \left\{ -\frac{1}{2\pi\alpha'} RT \right\} \times \left[ \det_{\Omega(k,r)} \left( \gamma^2(-\partial^2) \left( \frac{1}{\gamma^2} + (-\partial^2) \right) \right) \right]^{-\frac{(D-2)}{4}} . (4.33)
```

四阶椭圆算子（狄利克雷边界条件）的求值可以通过如下结果完成

```
\left[ \det_{\Omega(k,r)} \left( \gamma^2(-\partial^2) \left( \frac{1}{\gamma^2} + (-\partial^2) \right) \right) \right]^{-\frac{(D-2)}{4}} = \left[ \left( \frac{\det^{(D-2)}}{\Omega(k,r)} ((-\partial^2)) \right) \times \left( -\frac{\det^{(D-2)}}{\Omega(k,r)} \left[ \frac{1}{\gamma^2} + (-\partial^2) \right] \right) \right] . (4.34)
```

但是泛函行列式已在文献([7])中求得。（参见公式 ([7])。）二阶大质量算子有如下结果

```
- \det^{(D-2)} \left[ (-\partial^2) + \frac{1}{\gamma^2} \right] = \exp \left\{ (D-2)\pi T \left( \frac{1}{6} - \frac{R}{2^2 \pi T} \right) + \left( \frac{R}{2\pi\gamma^2} \right) \ln \left( \frac{4\pi e^{-\gamma}}{R} \right) + \frac{1}{2} \left( \frac{R}{2\pi\gamma^2} \right)^4 \left( \int_0^1 dx(1-x) \sum_{n=1}^\infty \left( n^2 + x \left( \frac{R}{2\pi\gamma^2} \right)^2 \right)^{-5/2} \right) \right\} \times \left\{ \prod_{n=-\infty}^{+\infty} \left[ \left[ 1 - \exp \left( - \frac{2\pi T}{R} \sqrt{ n^2 + \left( \frac{R}{2\pi\gamma^2} \right)^2 } \right) \right] \right] \right\}^{-(D-2)} . (4.35)
```

我们注意到 \(\left(t = \frac{R}{2\pi\gamma}\right)\)（附录 B）

\(\int_0^1 dx(1-x) \left[ \frac{1}{\left(n^2 + x \left(\frac{R}{2\pi\gamma}\right)^2\right)^{3/2}} \right] = -\frac{2}{t^2} \left( \frac{1}{(n^2+t^2)^{1/2}} \right) + \frac{2n^2}{t^4(n^2+t^2)^{1/2}} + \frac{2}{t^2 n} - \frac{2}{t^4}(n^2+t^2)^{1/2}.\) (4.36)

这不幸地导致了外形弦的弦路径积分 \(\overline{G}(C_{R,T})\) 在原则上出现发散。然而，对于大 \(R\) (\(R \to \infty\))，可以得到真空能量（即夸克间势）的某种现象学有限结果

\(E_{Vac}(R) = \lim_{T \to \infty} \left\{ -\frac{1}{T} \ln G(C_{(R,T)}) \right\}.\) (4.37)

关键在于，对于大 \(R\) (\(R \to \infty\))，下面写出的爱泼斯坦求和具有有限渐近行为（详细求值见附录 A），\(s \in R\)

\(S_{epst}(s, a^2) := \sum_{n=1}^\infty \left( \frac{1}{(n^2+a^2)^s} \right) = \frac{1}{\Gamma(s)} \left[ \int_0^\infty du U^{s-1} \cdot e^{-U(a^2)} \left[ Tr \left\{ \begin{matrix} C^2([0,1]) \\ \{f(0)=f(1)=0\} \end{matrix} \right\} \left( e^{U\left(-\frac{d^2}{dx^2}\right)} \right) \right] \right] \sim_{a \to \infty} \left( \frac{1}{4\pi \Gamma(s)} \right) \left[ (a^2)^{-\left(s - \frac{3}{2} + 1\right)} \right].\) (4.38)

作为有限行为公式 (4.38) 的结果，在分布（L. Schwartz 意义）下具有如下渐近

\sum_{n=1}^{\infty} \frac{1}{(n^2 + x (\frac{R}{2\pi\gamma})^2)^2} \sim^{R \to \infty} \frac{1}{2(\pi)^{3/2} x (\frac{R}{2\pi\gamma})^2}. \quad (4.39)

将此（形式）结果代入公式 (4.35)，并考虑（正则化）积分：

\lim_{R \to \infty} \left\{ \frac{1}{2} \left( \frac{R}{2\pi\gamma^2} \right)^4 \left[ \int_0^1 dx(1-x) \left( \sum_{n=1}^{\infty} \frac{1}{(n^2 + x (\frac{R}{2\pi\gamma})^2)^{3/2}} \right) \right] \right\}
= \frac{1}{2} \left( \frac{R}{2\pi\gamma^2} \right)^4 \left[ \int_0^1 dx(1-x) \frac{1}{2\pi^{3/2} x (\frac{R}{2\pi\gamma})^2} \right]
\sim \frac{(\frac{R}{2\pi\gamma})^2}{4\pi^{3/2}} \left( \int_{\epsilon_{QCD}}^1 dx \frac{(1-x)}{x} \right)
= \frac{(\frac{R}{2\pi\gamma})^2}{4\pi^{3/2}} [-(\gamma \epsilon_{QCD}) - 1]
= - \left\{ \frac{(\gamma \epsilon_{QCD} + 1)}{16\pi^{5/2} \gamma^2} \right\} R^2. \quad (4.40)

这里 \(\epsilon_{QCD}\) 是“费曼”参数 x 的基础截断（\(\epsilon_{QCD} \le x \le 1\)）。值得注意的是，正则化参数将被吸收在裸外形耦合常数 \(\gamma^2\) 中（与 \(Q.C.D(SU(\infty))\) 耦合常数 \(\gamma^2 = (g_o)^2([0|F^2|0]S_U(\infty))\) 有一定关系，参见第 1 章）。即：

\frac{1}{\gamma^2_{bare}}(\varepsilon) = \frac{1}{\gamma^2_{bare}} (\ln \epsilon_{QCD} + 1).

这一项对外形弦理论中现象学“夸克间势”的贡献如下精确给出（需加到纯南布-哥托项公式 (4.18) 中）。

```
V^{\text{extrinsic}}(R) = -\left(\frac{(D-2)}{6} \cdot \frac{\pi}{R}\right) + \left(\frac{(D-2)}{2} \cdot \frac{1}{\gamma_{\text{ren}}^2}\right)
\-\left(\left(\frac{(D-2)}{4\pi} \cdot \frac{1}{\gamma_{\text{ren}}^4}\right) R \cdot \ln(4\pi e^{-\gamma})\right)
+\left(\frac{(D-2)}{4\pi} \left(\frac{1}{\gamma_{\text{ren}}^4}\right) (R \ln R)\right)
+\left(\frac{(D-2)}{16\pi^{5/2}} \frac{1}{\gamma_{\text{ren}}^2} \cdot R\right).
(4.41)
```

我们认为公式 (4.41) 是弦表示在 QCD 中应用的一个重要结果，因为它导致一种在 \(R \to \infty\) 时趋于无穷大的增长力，从而束缚静态色夸克电荷，这确实是真正的“夸克禁闭”，与纯南布-哥托情况下由 _恒力_ 产生的“弱禁闭”相反。如果 QCD 弦在大 \(R\) 限度下成立，则夸克确实被禁闭。因此，QCD 点粒子描述应仅是现象学的。

我们还评论说，这种夸克间势的行为与形式 ([8]) 的曼德尔斯塔姆胶子传播子相容

```
D_m(x-y) = \frac{1}{(2\pi)^D} \int d^Dp \cdot e^{ip(x-y)} ([fg(|p|^2)]/|p|^4).
(4.42)
```

## 4.4 高阶聚亚可玻色弦模型中闭散射幅度扰动评价研究

众所周知，带有刚好可解的二维利乌维尔模型（著名的非临界弦）的聚亚可协变弦理论，其主要希望在于抑制通常南布-哥托弦的塔希昂激发（[10]、[11]、[12]）²。

另一方面，鲜为人知的是，聚亚可-利乌维尔有效弦理论在某种程度上是现象学的，因为它已经内置了“弱”二维诱导量子引力的假设，因为人们用其协变路径积分测度 \(D^2\rho[e^{a/2}] \equiv\)



在考虑字符串世界表上的最终有效Liouville-Polyakov场论时，\(\prod_{\xi \in D} d(e^{\varphi/2}(\xi))\) 由通常的Feynman路径测度 \(D F[e^{\varphi/2}(\xi)] \sim D F'[\varphi(\xi)]\) 给出。

因此，在这个非临界字符串的近似方案中（但非常有用（[2]）），我们在本节中（有些教学性质）引入了一种改进的高阶二维Polyakov协变字符串的玩具模型，具有改进的紫外线行为，并展示了由此产生的协变Polyakov路径积分的精确可解性。

让我们通过考虑以下Polyakov玻色字符串通用路径积分定义的理论N点外壳闭合散射振幅来开始我们的分析

```
A(P_1^m, ..., P_N^m) = \int d^{cov} \mu[g_{ab}(\xi)] e^{-\frac{L^2}{2} \int_{R^2} (\nabla g(\xi)) d^2\xi} \times \left[ \frac{-2}{e} \int_{R^2} d^2\xi d^2\xi' \sqrt{g(\xi)} \sqrt{g(\xi')} R(\xi) K_g(\xi, \xi') R(\xi') \right] \times \left[ \int d^{cov} \mu[X^h(\xi)] \exp \left\{ -\frac{1}{2} \int_{R^2} (\sqrt{g} g^{ab} \partial_a X^h \partial_b X^h)(\xi) d^2\xi \right\} \right] \times \left\{ \int_{R^{2N}} \prod_{i=1}^N \left[ \sqrt{g(\xi_i)} \cdot \exp(P_i^m X_{\mu}(\xi_i)) \right] d^2\xi_i \right\}.
```

这里，协变函数测度是与功能黎曼度量（[1]、[2]、[3]）相关的函数体积元素。

```
||\delta g_{ab}||^2 = \int_{R^2} \left[ \sqrt{g}((\delta g_{ab})(g^{aa'} g^{bb'} + c g^{ab} g^{a'b'}) (\delta g_{a'b'})) \right] d^2\xi
||\delta X^\mu||^2 = \int_{R^2} (\sqrt{g} \delta X^\mu \delta X^\mu)(\xi) d^2\xi.
```

在度量 \(g_{ab}(\xi) = e^{\varphi(\xi)}\delta_{ab}\) 的存在下，共形规范中带有已内置协变截断的Laplace-Beltrami算子的Green函数 \(K_\varphi(\xi, \xi')\) 由Riesz-Hadamard公式（[4]、[5]）在 \(R^2\) 上显式给出。

```
\(\begin{array}{ c c }
K_\varphi(\xi, \xi') = \left\{ \begin{array}{ l l }
-\frac{1}{2\pi} \ln(\xi - \xi') & \xi \neq \xi' \\
\frac{1}{2\pi} \left( \frac{1}{\varepsilon} \right) - \frac{1}{2\pi} \varphi(\xi) - \frac{1}{2\pi} \ln(\varepsilon) & \xi = \xi'
\end{array} \right. & \qquad (4.45)
\end{array}\)
```

请注意，公式 (4.3) 是一个直接结果，即在共形规范 \(g_{ab} = e^{\varphi(\xi)}\delta_{ab}\) 中，Laplace-Beltrami算子在 \(\xi \neq \xi'\) 时退化为通常的Laplace算子。对于那些 \(\xi = \xi'\) 的点，应该使用J. 哈达马德对 \(\mathbb{R}^2\) 上Laplace-Beltrami算子的著名参数公式，并考虑到在 \(R^2\) 中赋予共形规范度量的测地距离 \(S(\xi, \xi')\) 在 \(\xi \to \xi'\) 时恰好由 \(S(\xi, \xi') = e^{\varphi(\xi)}|\xi - \xi'|\) 给出这一事实。

换句话说，对于 \(\xi \to \xi'\)，我们在 \(R^N\) 上有（[5]）的正则化渐近行为。

```
\(\begin{array}{ c }
K(\xi, \xi') \sim \lim_{N \to 2} \left\{ \frac{\Gamma(\frac{N}{2})}{2\pi^{N/2}(N-2)} e^{(2-N)\ln(S(\xi, \xi'))} \right\} \\
\xrightarrow[N \to 2]{\varepsilon \to 0} \frac{1}{2\pi} \left( \frac{1}{N-2} \right) - \frac{1}{2\pi} \ln \left( e^{\varphi(\xi)} (|\xi - \xi'|^2 + \varepsilon^2)^{1/2} \right) \\
\xrightarrow{|\xi - \xi'| \to 0} \frac{1}{2\pi \varepsilon} - \frac{\varphi(\xi)}{2\pi} - \frac{1}{2\pi} \ln(\varepsilon). \qquad (4.46)
\end{array}\)
```

为了在平坦度量 \(g_{ab}(\xi) \sim \delta_{ab}\) 附近对公式 (4.1) 进行扰动评估，我们考虑对度量场的由此产生的有效函数测度进行以下近似，通过用其弱

### 度量Feynman测度

\(d\mu[g_{ab}] = D^F[e^{\frac{\varphi}{2}(\xi)}]\)
\(\times \exp \{ - \frac{26}{48} \int_{R^2} \frac{1}{2} (\partial \varphi)^2 (\xi) d^2 \xi \}\)
\(\times \exp \{ - \frac{\mu^2}{2} \int_{R^2} e^{\varphi(\xi)} d^2 \xi \}\)
\(\times \exp \{ - \frac{\gamma}{2} \int_{R^2} (\partial^2 \varphi)^2 (\xi) d^2 \xi \}\)
\((replace \sim by \ D^F[\varphi(\xi)] \exp \{ - \frac{26}{48} \int_{R^2} \frac{1}{2} (\partial \varphi)^2 d^2 \xi \}\)
\(\times \exp \{ - \frac{\gamma}{2} \int_{R^2} (\partial^2 \varphi)^2 (\xi) d^2 \xi \}\)
\(\times \exp \{ - \frac{\mu^2}{2} \int_{R^2} e^{\varphi(\xi)} d^2 \xi \} .\) (4.47)

请注意，我们进一步用下面暴露的简单局部结果替换了四阶（非局部）2D重力项。

\(\exp \{ - \frac{\gamma}{2} \int d^2 \xi d^2 \xi' e^{\varphi(\xi)} e^{\varphi(\xi')} \left( \frac{R(\xi)}{e^{-\varphi(\xi)} \partial^2 \varphi(\xi)} \right)\)
\(\times \frac{\delta^{(2)}(\xi - \xi')}{e^{\varphi(\xi)}} \{ (-\varphi(\xi')) \partial^2 \varphi(\xi) \} \}\)
\(= \exp \{ - \frac{\gamma}{2} \int d^2 \xi d^2 \xi' (\partial^2 \varphi(\xi)) \frac{\delta^{(2)}(\xi - \xi')}{e^{\varphi(\xi)}} (\partial^2 \varphi(\xi')) \}\)
\(\sim \exp \{ - \frac{\gamma}{2} \int d^2 \xi (\partial^2 \varphi)^2 (\xi) \} .\) (4.48)

这里，我们用其数学分布极限 \(\delta^{(2)}_{cov}(\xi - \xi')\) 替换了协变Laplace-Beltrami算子Green函数，但对于背景“弱度量” \(g_{ab}(\xi) = \delta_{ab}\)。

换句话说：

\(\frac{\delta^{(2)}(\xi - \xi')}{e^{\varphi(\xi)}} \sim \frac{\delta^{(2)}(\xi - \xi')}{1 + \varphi(\xi') + \dots} \sim \delta^{(2)}(\xi - \xi') .\)

值得提请读者注意的是，我们完整地保留了Liouville宇宙学项 \(\exp \{ - \frac{\mu^2}{2} \int_{R^2} e^{\varphi(\xi)} d^2 \xi \}\)，因为本节的主要兴趣是展示关于N点外壳闭合散射振幅的扰动计算，这表明这样的重要项不影响那些通常的闭合字符串散射振幅Koba-Nielsen-Virasoro结果的极点奇异性，当 \(\mu^2 = 0\) 时；即使在存在由我们提出的度量四阶项的情况下。

在收集了上述所有结果和评论后，我们被引导对Liouville-Polyakov宇宙学常数 \(\mu^2\) 进行扰动评估，以下述标准Liouville-Polyakov路径积分

\(\bar{A}(P_1, ..., P_N) = \int D^F[\varphi(\xi)] \exp \left\{ - \frac{(26-d)}{48\pi} \int_{R^2} \frac{1}{2} (\partial_\mu \varphi)^2 (\xi) d^2\xi \right\} \times \exp \left\{ - \frac{\mu^2}{2} \int_{R^2} e^{\gamma \varphi(\xi)} d^2\xi \right\} \times \exp \left\{ - \frac{\gamma^2}{2} \int_{R^2} (\partial^2 \varphi)^2 (\xi) d^2\xi \right\} \times \left[ \left[ \prod_{i=1}^N e^{\varphi(\xi_i)} \right] \left[ \prod_{i=1}^N e^{i(P_\mu^i \cdot X_\mu(\xi_i))} \right] \right].\) (4.49)

考虑到字符体激发散射中的动量守恒（\(\sum_{i=1}^N (P_\mu^i)^2 \equiv 0\)）。得到以下不带协变截断的Liouville路径积分

\(\bar{A}(P_1, ..., P_N) = \int_{R^{2N}} d^2\xi_1 ... d^2\xi_N (\exp - [\sum_{i,j=1, i \neq j} (P_\mu^i \cdot P_\mu^j) \times (-\frac{1}{4\pi} \ln |\xi_i - \xi_j|^2)]) \times \{ \int D^F[\varphi(\xi)] \exp (\frac{(26-D)}{48\pi} \int_{R^2} \frac{1}{2} (\partial_\mu \varphi)^2 (\xi) d^2\xi] \times \exp [-\frac{\gamma^2}{2} \int_{R^2} (\partial^2 \varphi)^2 (\xi) d^2\xi] \exp [-\frac{\mu^2}{2} \int_{R^2} e^{\gamma \varphi(\xi)} d^2\xi] \times (\exp [(\sum_{i=1}^N \varphi(\xi_i)) - (\sum_{i=1}^N (P_\mu^i)^2 \frac{\gamma(\xi_i)}{4\pi})]] \}.\) (4.50)

值得指出的是，零阶二维量子度量 \(g_{ab}(\xi) = \delta_{ab}\) (\(\varphi(\xi) = 0\)) 时，Liouville路径积分公式 (4.8) 产生一种结构上与著名的Veneziano-Koba-Nielsen-Virasoro闭合散射振幅相似的散射振幅（在欧几里得时空 $R^N$ 中）

$$\hat{A}_{(0)}(P_1, \dots, P_N)
= \int_{R^{2N}} d^2\xi_1 \dots d^2\xi_N \left( \exp - \left[ \sum_{i,j=1 \atop i \neq j}^N (P_\mu^i \cdot P_\mu^j) - \frac{1}{4\pi} \ln |\xi_i - \xi_j|^2 \right] \right)
= \int_{R^{2N}} d^2\xi_1 \dots d^2\xi_N \left( \prod_{(i,j)=1 \atop i \neq j}^N |\xi_i - \xi_j|^{-\frac{(P_\mu^i \cdot P_\mu^j)}{4\pi}} \right). \quad (4.51)$$

我们研究的关键点是对Polyakov宇宙学常数 \(\mu^2\) 的扰动展开中四阶改进Liouville路径积分的精确路径积分评估。即

$$F_{\text{Liouville}}(P_\mu^2) \equiv \int D^F[\varphi(\xi)] \exp \left[ - \frac{(26-D)}{48\pi} \int_{R^2} \frac{1}{2} (\partial \varphi)^2 (\xi) d^2\xi \right]
\times \exp \left[ - \frac{\gamma^2}{2} \int_{R^2} (\partial^2 \varphi)^2 (\xi) d^2\xi \right]
\times \left( \sum_{n=0}^\infty \left( -\frac{\mu^2}{2} \right)^n \int_{R^{2N}} e^{\varphi(z_1)} \dots e^{\varphi(z_N)} d^2z_1 \dots d^2z_N \right\}
\times \left( \exp \left[ \sum_{l=1}^N \varphi(\xi_l) (1 - \frac{(P_\mu^l)}{4\pi}) \right] \right). \quad (4.52)$$

由于上面写出的路径积分是一个四阶高斯函数积分，其相关函数由以下显式给出

$$\left[ \frac{26-D}{48\pi} (-\partial^2) + \gamma^2 (\partial^2)^2 \right]^{-1} (\xi, \xi') \equiv \mathcal{L}^{-1}(\xi - \xi')
\equiv \frac{48\pi}{26-D} \left[ \left( -\frac{1}{2\pi} \ln |\xi - \xi'| \right) - \frac{1}{2\pi} \left( K_0 \left( \sqrt{\frac{26-D}{48\pi \gamma^2}} \xi - \xi' \right) \right) \right], \quad (4.53)$$

得到以下结果，带有路径积分平均记号，

$$\langle \mathcal{O}(\varphi) \rangle_\varphi = \frac{1}{2} \left\{ \int D^F[\varphi] e^{-\int f(\xi) \mathcal{L}(\xi) \varphi d^2\xi} \Theta(\varphi) \right\}. \quad (4.54)$$





换言之：（对 $\mu^2$ 中的每个扰动阶 $M$）

```
$P_{Liouville}^{(M,N)}(P_\mu^i) = \left\langle \prod_{j=1}^N \prod_{i=1}^M \int_{R^{2N}} < e^{\varphi(z_1)} \dots e^{\varphi(z_N)} > e^{\varphi(\xi_t) \left( 1 - \frac{(P_\mu^i)^2}{4\pi} \right)} \right\rangle_\varphi$

$= \left\{ \left( \prod_{(t,s=1)}^N \exp \left[ +\frac{1}{2} \left( 1 - \frac{(P_\mu^i)^2}{4\pi} \right) \left( 1 - \frac{(P^s)^2}{4\pi} \right) \mathcal{L}^{-1}(\xi_t, \xi_s) \right] \right) \right\}$

$\times \left( \prod_{(h,q)}^M \exp \left[ +\frac{1}{2} \mathcal{L}^{-1}(z_h, z_q) \right] \right)$

$\times \left( \prod_{t=1}^N \prod_{q=1}^M \exp \left[ +\frac{1}{2} \left( 1 - \frac{(P_q^h)^2}{4\pi} \right) \mathcal{L}^{-1}(z_q, z_t) \right] \right). \quad (4.55)$
```

我们现在指出，奇点类型为极点（会修改零阶 Veneziano-Kobe-Nielsen-Virasoro 闭弦玻色弦二元模型的弦子激发将源自“捏合”紫外奇点 $\xi_t \rightarrow \xi_s$！然而，从下面描绘的紫外行为来看

```
$\lim_{\xi_t \rightarrow \xi_s^\prime} \frac{1}{2\pi} K_0 \left( \sqrt{\frac{26-D}{48\pi^2}} |\xi_t - \xi'_s| \right)$

$= \lim_{\xi_t \rightarrow \xi_s^\prime} \left[ \frac{1}{2\pi} \ln |\xi_t - \xi'_s| + \frac{1}{2\pi} \ln \left( \sqrt{\frac{26-D}{96\pi\gamma^2}} - \frac{\psi(1)}{2\pi} \right) \right], \quad (4.56)$
```

可以看出，公式 (4.12) 中的对数项在用于分析弦散射振幅极点的“捏合”点协议中被抵消了。

因此，在每个扰动阶 $M$ 中，预计这些术语不会对玻色闭弦谱（公式 (4.10)）做出贡献。

这是本节的主要结论：Polyakov 提出的量子玻色弦作为 $D$（全部已定义！）个二维无质量标量场与二维诱导 Liouville-Polyakov 量子引力相互作用的理论，（预计对“弱”二维量子引力具有计算有效性），仍然不会改变 Veneziano-Virasoro 二元模型中通常的（塔希昂）旧玻色闭弦，即使采用我们提出的改进的紫外行为。

因此，在 Polyakov 提案中引入诱导量子引力，似乎无法改变玻色弦通常的塔希昂谱，即使考虑某种“高阶” Polyakov-Liouville 诱导 2D 量子引力。因此，人们自然会考虑弦世界表上的进一步费米子（内在的、外在的或超对称的）自由度（[1]、[6]），以获得一个物理上合理的候选者（参见第 3 章）。

## 4.5 附录 A：Epstein 函数的分布极限

让我们尝试计算（在某些尚未发现的渐近分布理论中）所谓 Epstein 函数在 \( S \in R \) 时当 $a$ 很大时的极限

```
\( S_{Epstein}(s, a^2) = \sum_{\mu=1}^{\infty} \frac{1}{(\mu^2 + a^2)^s} \)
\( = \frac{1}{\Gamma(s)} \left( \int_0^\infty U^{s-1} e^{-a^2 U^2} e^{-Un^2} dU \right) \)
\( = \frac{1}{\Gamma(s)} \left( \int_0^\infty U^{s-1} . e^{-a^2 U^2} \cdot Tr \left\{ \begin{matrix} C^2([0, 1]) \\ \text{Dirichlet} \end{matrix} \right\} \left( e^{-U \left( \frac{-d^2}{dz^2} \right)} \right) \right). \)
(A-1)
```

对于 \( a \to \infty \)，在 U 被积函数中必然有 \( U \to 0 \)，且二阶算符 \( -\frac{d^2}{dz^2} \) 的 Seeley 渐近展开成立。

因此：

```
\( S_{eps}(s, a^2) \sim_{a^2 \to \infty} \frac{1}{\Gamma(s)} \left[ \int_0^\infty dU \cdot U^{s-1} e^{-Ua^2} \frac{1}{4\pi U^{1/2}} \right] \)
\( S_{eps}(s, a^2) \sim_{a^2 \to \infty} \frac{1}{4\pi \Gamma(s)} \left[ \int_0^\infty dU \cdot U^{-s - \frac{3}{2}} e^{-Ua^2} \right] \)
\( S_{eps}(s, a^2) \sim_{a^2 \to \infty} \frac{1}{4\pi \Gamma(s)} \left[ \frac{\Gamma(s - \frac{3}{2} + 1)}{(a^2)^{s - \frac{3}{2} + 1}} \right] \)
```

## 4.6 附录 B：积分求值

让我们初等地计算以下积分

\(\int_0^1 dx(1-x)\frac{1}{(a^2+xb)^{3/2}}=\int_0^1\frac{dx}{(a^2+xb)^{3/2}}-\int_0^1dx\frac{x}{(a^2+xb)^{3/2}}\)
\((x=\frac{a^2}{b}-\frac{1}{b})\frac{1}{b}\left(\int_{a^2}^{a^2+b}dv\cdot v^{-\frac{3}{2}}\right)-\frac{1}{b^2}\left(\int_{a^2}^{a^2+b}dv\cdot v^{-\frac{1}{2}}\right)\)
\(-\frac{a^2}{b^2}\left(\int_{a^2}^{a^2+b}dv\cdot v^{-\frac{3}{2}}\right)\)
\(=\left[(a^2+b)^{-\frac{1}{2}}\left(-\frac{2}{b}+\frac{2a^2}{b^2}\right)\right]\)
\(+\left[\frac{2}{ab}+\frac{2a}{b^2}-\frac{2a}{b^2}\right]-\frac{2}{b^2}(a^2+b)^{1/2}\)
\(=\left(-\frac{2b+2a^2}{b^2}\right)\frac{1}{(a^2+b)^{1/2}}+\frac{2}{ab}-\frac{2}{b^2}(a^2+b)^{1/2}.\) (B-1).

因此（\(\mu^2=n^2\)）

\(\int_0^1 dx(1-x)\frac{1}{(\mu^2+xa^2)^{3/2}}=-\left(\frac{2}{a^2}\right)\left(\frac{1}{(\mu^2+a^2)^{1/2}}\right)\)
\(+\frac{1}{a^2}\cdot\frac{2\mu^2}{(\mu^2+a^2)^{1/2}}\)
\(+\frac{2}{a^2\mu}-\frac{2}{a^4}(\mu^2+a^2)^{1/2}.\) (B-2).

## 4.7 附录 C：关于 Polyakov 框架下玻色弦闭弦散射振幅的扰动评估

Polyakov 玻色弦理论（[1]、[2]）中的基本可观测量是闭弦散射振幅，其由协变量明确给出

### 动量空间中二维诱导量子引力路径积分

```
$$\bar{A}(P^1_\mu, \dots, P^N_\mu) = \prod_{j=1}^N \left[ \int d^2\xi_j \times \left( \frac{1}{Z} \int D^F[\bar{\rho}(\xi)] \right. \right. \\
\left. \left. \times \exp \left\{ - \frac{(26-D)}{12\pi} \int_{\mathbb{R}^2} \left( \frac{1}{2} \left( \frac{\partial_a \bar{\rho}}{\bar{\rho}} \right)^2 \right) (\xi) d^2\xi - \frac{1}{2} \frac{1}{R^2} \int_{\mathbb{R}^2} \bar{\rho}^2(\xi) d^2\xi \right\} \right. \right. \\
\left. \left. \times \exp \left\{ \sum_{j=1}^N 2 \ln(\bar{\rho}(\xi_j)) \right\} \right. \right. \\
\left. \left. \times \exp \left\{ - \sum_{i,j=1}^N \left( P^i_\mu \cdot P^j_\mu R^\kappa K^{(\kappa)}(\xi_i, \xi_j) \right) \right\} \right] .$$
```

这里，协变正则化的 Polyakov Green 函数由公式 (4.3) 明确给出（识别 \(\bar{\rho}(\xi) = e^{\kappa(\xi)}\)）。

将公式 (4.3) 代入公式 (C-1) 后，得到的结果现在表示为由真正的 Feynman 测度 \(D^F[\bar{\rho}(\xi)]\) 定义的类似西格玛模型的可扰动重整化路径积分（[1]、[9]）。

因此，我们必须用 \(\frac{1}{D}\)-展开来评估二维量子引力在应用于定义域参数为 \(\mathbb{R}^2\)（闭弦）的量子弦时的自然扰动参数展开（参见脚注）

```
$$\bar{\rho}(\xi) = 1 + \left( \frac{12\pi}{26-D} \right)^{1/2} h(\xi).$$
```

这里我们考虑了我们的经典背景度量，即 \(\mathbb{R}^2\) 上的平坦度量 \(g_{ab}(\xi) = \delta_{ab}\)，这在类似爱因斯坦的引力理论中应当如此。

在一环阶，得到以下路径积分（归一化因子 \(Z = 1\)）。

完整的 \(\frac{1}{D}\) 展开路径积分由以下给出

```
$$Z = \int D^F[h] \exp \left\{ - \frac{1}{2} \int_{\mathbb{R}^2} \left[ (\partial h)^2 \left( \sum_{n=1}^\infty (-1)^{n-1} n e^{-n} h^{n-1} \right) \right] (\xi) d^2\xi \right\} \\
\times \exp \left\{ - \mu^2 \int_{\mathbb{R}^2} h^2(\xi) d^2\xi \right\}$$
```

伴随波动部分 \(h(\xi)\) 相对于平坦 \(\mathbb{R}^2\) 背景的正交约束

```
$$\int_{\mathbb{R}^2} h(\xi) \cdot 1 \cdot d^2\xi = 0.$$
```

从通常的重整化幂次计数来看，形式为 $((\partial h)^2 h^m)(\xi)$ 的相互作用的重整化指数为 $r = \left(\frac{D-2}{2}\right) + b + \frac{(D-1)}{2\pi} f + \delta - D$，适用于一般形式 $g(\partial)^k \phi^a \psi^b F$ 的相互作用。在我们的例子中，$g = \epsilon, D = 2, f = 0, \delta = 2, b = m$，这导致理论在 $\mathbb{R}^2$ 中的重整化性 $r = 0$。

```
\(A(P_\mu^1, \dots, P_\mu^N) = \frac{1}{2} \left\{ \int D^F[h] \exp \left( -\frac{1}{2} \int_{R^2} [(\partial h)^2 + \mu^2 h^2](\xi) d^2\xi \right) \right\}\)
\(\times \left\{ (\varepsilon)^{\left(\sum_{j=1}^N (P_j^i)^2\right)} \times \int_{R^2} \prod_{j=1}^N d^2\xi_j \left( \prod_{i<j} |\xi_i - \xi_j|^{\frac{(P_j^i \cdot P_j^i)}{2\pi} \kappa N} \right) \right\}\)
\(\times \left[ \prod_{j=1}^N \exp \left( 2 \left( \frac{12\pi}{26-D} \right)^{1/2} \left( 1 - \frac{(P_j^i)^2}{4\pi} \right) h(\xi_j) \right) \right].\)
(C-5)
```

这里我们指出对对象 \(\left(\varepsilon = \left(\frac{12\pi}{26-D}\right)^{1/2}\right)\) 使用了一环近似

```
\(\left[ \prod_{j=1}^N (\bar{\rho}(\xi_j))^{2(1 - \frac{(P_j^i)^2}{4\pi})} \right] = \left[ \prod_{j=1}^N e^{2(1 - \frac{(P_j^i)^2}{4\pi}) \ln(1 + \epsilon h(\xi_j))} \right]\)
\(\text{one-loop order} \left\{ \prod_{j=1}^N \exp \left[ 2\varepsilon \left( 1 - \frac{(P_j^i)^2}{4\pi} \right) h(\xi_j) \right] \right\}.\)
(C-6)
```

此时可以看出，在可扰动重整化的“\(\frac{1}{D}\) 展开”（\(D \to -\infty\)）（[1]、[9]）中，Liouville-Polyakov 动力学的贡献是一个如下给出的乘积因子（对于物理弹性弦子激发散射，\(\sum_{j=1}^N (P_j^i)^2 = 0\)）

```
\(\bar{A}(P_\mu^1, \dots, P_\mu^N) = \int_{R^2} d^2\xi_j \left[ \prod_{i<j} |\xi_i - \xi_j|^{\frac{(P_j^i \cdot P_j^i)}{2\pi} \kappa N} \right]\)
\(\exp \left\{ \sum_{i<j=1}^N \frac{\frac{2\pi^2}{24\pi}}{(26-D)} (1 - (P_\mu^i)^2)(1 - (P_\mu^j)^2) \right\}\)
\(\times \left( \frac{1}{2\pi} \kappa_0 (\mu_R |\xi_i - \xi_j|) \right) \right\}.\)
(C-7)
```





通过考虑 $\epsilon \to 0$ ($D \to -\infty$)，人们重新获得了来自旧双重模型的著名 A.M. Virasoro-B. Sakita 闭弦散射。

另一个有用的说明是，eq. (C-5) 在 $\xi_j \to \xi_j$ 时的行为与 Virasoro-Sakita 结果相同，这意味着，仅考虑玻色弦上的 Liouville-Polyakov 自由度并不会改变散射振幅的极点，从而导致与旧理论相同的缺点。

我们得出结论，必须考虑非扰动效应（或其他内在自由度 ([1])），才能从 Polyakov 玻色弦谱中移除塔希昂 ([1])。

## 4.8 参考文献

- [1] Luiz C.L. Botelho, 玻色和费米子路径积分方法, Nova Science Publisher, Inc., 2009.
- [2] A.M. Polyakov, 测距场与弦, Harwood Academic Publisher, Chur., (1987).
- [3] Michio Kaku, 超弦导论, Springer Verlag, 1988.
- [4] Luiz C.L. Botelho, 数学物理应用微分方程讲义, World Scientific, 2008.
- [5] M.J. Duff, 偏微分方程, Toronto Press, (1956).
- [6] M.B. Green, J.H. Schwarz & E. Witten, 超弦理论, vol. 2, Cambridge Monographs on Mathematical Physics, (1996).
- [7] C. Itzykson & J.M. Drouffe, 统计场论, vol. 1, Cambridge Monographs on Mathematical Physics, (1991).
- [8] Luiz C.L. Botelho, 现代物理快报 A, vol. 20, No. 12, (2005).
- [9] Luiz C.L. Botelho, ISRN 高能物理, vol. 2012, Article ID 674985, doi. 10.5402/2012/674985. (研究文章) – 第 1 章.
- [10] J. Teschner, 经典与量子引力, 18, (2001). R153-R222.
- [11] Adel Bilal, F. Ferrari, S. Klevtsov, arXiv 编号 1310.1951v2, [hep-th], (1800–2013).
- [12] Luiz C.L. Botelho, 广义相对论与引力 (研究文章), DOI 10.1007/s10714-012-1372-1, (2012 年 5 月 11 日).

本页故意留空

# \( R^P \times SO(N) \) 中开放玻色 Polyakov 弦在 \( D \to -\infty \) 鞍点谱分析 - \( QCD(SU(\infty)) \) 弦

在本章中，我们研究了手性异常在确定最近考虑的 Polyakov 玻色弦在 \( R^P \times G \) 中（其中 \( K=2 \)，\( G \) 为群流形 \( SO(N) \)）的鞍点近似 \( D \to -\infty\) 下的谱所起的作用。主要结果是，与临界维度相反，在 \( D \to -\infty\) 极限下谱对模型手性异常不敏感。

## 5.1 引言

目前，对在紧致流形中移动的弦的研究有浓厚兴趣，这主要与超弦理论中的维数约简问题相关。

Redlich 和 Schnitzer 提出了一种用于对在空间 \( R^P \times G \) 中移动的闭玻色弦进行量化的形式主义，其中 \( G \) 是与群 \( U(N) \)（或 \( SO(N) \)）相关的群流形。这些模型的一个重要特征是由正整数 \( K\) 表征，该整数与内部紧致维度半径与 Regge 坡参数之比成正比。上述引用作者得到的主要结果是，由于模型手性异常导致弦的临界维度发生变化。

本章的目的是通过分析手性异常在确定鞍点极限 \( D \to -\infty\)（参考文献 10 和 11）下的弦谱所起的作用，对这些紧致弦模型的研究迈出进一步的一步。作为我们的主要结果，我们表明 \( K=2\) 情况下的谱与 \( K=1\) 情况下的谱没有不同，从而得出结论：手性异常不影响弦谱（至少在 Polyakov 框架的自然极限 \( D \to -\infty\) 下 - 第 4 章）。

## 5.2 \( D \to -\infty\) 下的非塔希昂谱和标量振幅

让我们首先考虑群 \( R^D \times SO(N) \)（\( K=2\)）（参见参考文献 8）的开放玻色弦作用，推广到开放弦情况：即，

S[\phi^{(A)}(\xi), e^c_\mu(\xi), \psi^{i,\beta}(\xi), A_\mu(\xi)] = \frac{1}{2} \int_\mathcal{D} d^2\xi \epsilon(\xi) (g^{\mu\nu} \partial_\mu \phi^{(A)}(\xi) \partial_\nu \phi^{(A)}(\xi)
\frac{1}{2} \int_\mathcal{D} d^2\xi \epsilon(\xi) [\bar{\psi}^{i,\beta}(\xi) \bar{\psi}^{i,\beta} e^c_\mu \gamma_a (\partial_\mu + i A_\mu) \psi^{i,\beta}(\xi)] + \mu_0^2 \int_\mathcal{D} d^2\xi \epsilon(\xi) + \lambda_0 \int_{\partial \mathcal{D}} ds.

弦“表面”由三个字段表征：第一，通常的玻色向量位置场 \(\phi^{(A)}(\xi)\) (\(A=1,\dots,D\))；第二，一组 \(O(N) \times O(2)\) 二维 Majorana 脊柱，其分量表示为 \(\{\psi_1^{i,\beta}(\xi), \psi_2^{i,\beta}(\xi)\}\) (\(i=1,\dots,N; \beta=1,2\))，用于描述紧致化的玻色坐标；最后，一个没有动力项的 \(A_\mu - O(2)\) 测距场。带有边界 \(\partial \mathcal{D}\) 的二维参数域 \(\mathcal{D}\) 应以与“玻色弦表面”拓扑一致的方式选取。

二重体 \(e^c_\mu(\xi)\) (\(a=1,2; \mu=1,2\)) 的存在确保上述作用在一般洛伦兹变换和坐标变换下不变。我们使用的欧几里得（曲线）厄米 \(\gamma_\mu(\xi)\) 矩阵满足关系

\{\gamma_\mu, \gamma_\nu\} = 2 g_{\mu\nu}(\xi), \gamma^\mu(\xi) \gamma_5 = i \frac{\epsilon^{\mu\nu}}{\epsilon(\xi)} \gamma_\nu(\xi),
\gamma_\mu(\xi) = e^c_\mu(\xi) \gamma_a, g_{\mu\nu}(\xi) = (e^c_\mu e^c_\nu)(\xi) \delta_{ab},

其中 \(\gamma_a\) 是通常的平坦空间 Dirac 矩阵。

与作用 Eq. (5.1) 描述的 \(SO(N)\) 欧几里得弦理论相关的 \(R^D\) 上弦标量粒子散射的双重 Green 函数，可以通过对生成泛函求变分导数得到（\(\{\Lambda_R\}\) 表示 \(SO(N)\) 李代数的厄米生成元）

\Gamma[J_R(x)] = \langle \exp \left[ - \int_\mathcal{D} d^2\xi \epsilon(\xi) J_R[\phi^{(A)}(\xi)] \times [\psi_1^i(\xi) (\Lambda_R)_{ij} \psi_2^j(\xi)] \right] \rangle.

其中我们已抑制 $O(2)$ 指数并将费米子场视为复场。平均值 $\langle \rangle$ 的定义与参考文献 8 或第 2 章相同，但采用参考文献 10-13 的适当边界条件，且 $J_R(x)$ ($R=1, ..., N$) 是带有 $O(N)$ 指数的外部源。

在计算 $N$ 点非外壳振幅之前，值得注意的是，Eq. (5.3) 是 $SO(N)$ 量子粒子动力学中类似公式的弦推广：

\begin{align*}
\Gamma[J_R(x)] &= \int_{\varphi_i(0)=\varphi_i(T)} d[e(\zeta)] d[\varphi_p(\zeta)] d[\theta_i(\zeta)] e^{-I[J_R(x)]}, \\
I[J_R(x)] &= m \int_0^T d\zeta \left( e(\zeta) \dot{\varphi}_p \mu^2(\zeta) + \frac{1}{e(\zeta)} \right) + i \int_0^T \theta_i(\zeta) \dot{\theta}_i(\zeta) d\zeta \\
&+ \int_0^T d\zeta e(\zeta) J_R[\varphi_p(\zeta)] [\theta_i(\zeta) (\lambda_R)_{ij} \theta_j(\zeta)].
\end{align*}

在测距 $e(\zeta) = \text{const}$ 下，我们发现 $\lim_{J_R(x) \to 0} \delta^2 \Gamma[J_R(x)] / \delta J_{R_1}(x_1) \delta J_{R_2}(x_2)$ 是自由 $SO(N)$ 玻色粒子的量子力学传播子。

现在让我们转向通过相关有效量子 Liouville 理论的相关函数来评估标量 $N$ 点非外壳散射振幅的问题，情况是 $\mathcal{D}$ 为上半平面 $R_+^2 = \{(\xi_1, \xi_2) | \xi_2 \ge 0\}$。在动量空间中，它由以下给出：

\hat{A}_{R_1, ..., R_N}(p_1, ..., p_N) = \left\langle \int_{R_+^2} \prod_{j=1}^N d^2\xi_j^{(H)} e(\xi_j) \exp \left[ i(p_j^{(A)} \cdot \phi^{(A)}(\xi_j)) \right] [\psi^i(\xi_j) (\lambda_R)_{ij} \mu \psi^j(\xi_j)] \right\rangle,

其中 \(\cdot\) 表示洛伦兹指数上的欧几里得点积，且

\prod_{j=1}^N d^2\xi_j^{(H)} = \prod_{j=1}^N \prod_{a \neq b \neq c \neq d} d^2\xi_j |\xi_a - \xi_a|^2 |\xi_c - \xi_b|^2

是 Möbius 不变的 Haar 度量，它考虑了共形测距未固定的射影群的（物理）残余对称性。

物理谱通过考虑表达式 $\hat{A}_{R_1, ..., R_N}(p_1, ..., p_N)$ 的极点以及与相关弦激发的外壳散射振幅相关的残差来确定。

如同参考文献 10-13 所述，通过引入作用于 $R_+^2 = \{Z = \xi_1 + i\xi_2; \xi_2 \ge 0\}$ 上适当二元实函数空间的自伴算子族 $\mathcal{L}_j = e^{-2(j+1)(A(Z,Z') \partial_{Z'} + \partial_Z A(Z,Z'))} \partial_Z$



我们可以在共形测距 \(e_\mu^a(Z, Z'^*) = e^{\delta(Z, Z')} \delta_\mu^a\) 下对标量场进行高斯函数积分。这给出了结果

\[
\det^{-\frac{D}{2}}(\mathcal{L}_0) \exp \left[ - \left( \sum_{i,j=1}^N (p_i^{(A)} \cdot p_j^{(A)}) K^{(\epsilon)}(Z_i, Z_j, 2\delta(Z_i, Z'_i)) \right) \right], \quad (5.6)
\]

where \(K^{(\epsilon)}(Z, Z', 2\delta(Z, Z'))\) denotes the Neumann problem Green's function of the covariant Laplacian conformally regularized on the half-plane \(R^2\). Its expression reads:

\[
K^{(\epsilon)}(Z, Z', 2\delta(Z, Z')) = \begin{cases} -\frac{1}{2\pi} \ln(|Z-Z'||Z-Z'^*|), & Z \neq Z', \\ \delta(\frac{Z-Z'}{2\pi}) - \frac{1}{4\pi} \ln \epsilon - \frac{1}{2\pi} \ln |Z-Z'^*|, & Z = Z': \end{cases} \quad (5.7)
\]

\((e_\mu^a(Z, Z')^* = e_\mu^a(\xi) \partial[\delta(Z, Z')] \delta_\mu^a(\xi)\).

Let us now evaluate the functional integrations over the fermionic compactified string degrees of freedom and also of the \(U(1)\) gauge field \(A_\mu(\xi)\). Therefore, we face the problem of evaluating the functional integrals

\[
W_{R_1 \cdots R_N} [e_\mu^a(\xi)](Z_1, \cdots, Z_N) = \int \mathcal{D}[\psi^i(\xi)] \mathcal{D}[\bar{\psi}^i(\xi)] \mathcal{D}[A_\mu(\xi)] \exp \left( -\frac{1}{2\pi} \int_{R_+^2} d^2\xi [\bar{\psi}^i D(A_\mu) \psi^i(\xi)] \right) \times \left( \prod_{j=1}^N ps^{st}(\xi_j)(\lambda_R)_{ij} \psi_L^j(\xi_j) \right), \quad (5.8)
\]

where \(\mathcal{D}(A_\mu) = i e \gamma^a \eta_a (\partial_\mu + i A_\mu)\) denotes the Dirac operator in the presence of the background \(O(2)\) gauge field.

We evaluate Eq. (5.8) by using the fact that due to the chiral anomaly the fermionic functional measures is not invariant under the chiral transformations. Hence, by making the decoupling variable change in Eq. (5.8) (see chapter 3),

\[
\psi^i(\xi) = e^{\gamma_5 \eta(\xi)} \chi^i(\xi), \quad \bar{\psi}^i(\xi) = \bar{\chi}^i(\xi) e^{\gamma_5 \eta(\xi)}, \quad A_\mu(\xi) = -\frac{\epsilon^{\mu\nu}}{e(\xi)} (\partial_\nu \eta)(\xi), \quad (5.9)
\]

we obtain the result

\[
\begin{aligned} W_{R_1 \cdots R_N}[e_\mu^a(\xi)](Z_1, \cdots, Z_N) \\ = (\det \mathcal{L}_0)^{1/2} \int \mathcal{D}[\chi^i(\xi)] \mathcal{D}[\bar{\chi}^i(\xi)] \mathcal{D}[\eta(\xi)] \\ \exp \left( -\frac{1}{2} \int_{R_+^2} d^2\xi [\bar{\chi}^i(\xi) (i \gamma_a \partial_a) \chi^i(\xi)] \right) \\ \times \exp \left( -\frac{1}{2\pi} \int_{R_+^2} d^2\xi \mathcal{L}(\xi) (g^{\mu\nu} \partial_\mu \eta \partial_\nu \eta)(\xi) \right) \\ \times \left( \prod_{j=1}^N [e^{\epsilon_{\gamma \eta \sigma} Z_j Z_j^*} \chi^i(Z_j, Z_j^*)]_{i(\Lambda R_i)_i u} [\bar{\chi}^i(Z_j, Z_j^*) e^{\epsilon_{\gamma \eta \sigma} Z_j Z_j^*}]_{2} \right). \end{aligned} \quad (5.10)
\]

Since in Eq. (5.10) the \((\eta(\xi), \chi^i(\xi), \bar{\chi}^i(\xi))\) fields are decoupled we can evaluate the corresponding functional integrations, yielding (in the conformal gauge)

\[
\begin{aligned} W_{R_1 \cdots R_N}[\delta(Z, Z^*)](Z_1, \cdots, Z_N) \\ = (\det \mathcal{L}_{-1/2})^{1/4} \left( Tr \sum_{(\sigma)} (\lambda_{R_{(1)}} \cdots \lambda_{R_{(N)}}) \exp \left( - \sum_{i=1}^N \delta(Z_i, Z_i^*) \right) \right. \\ \left. \times \left[ \sum_{(\sigma)} \left( \prod_{(i,j)} \prod_{(a_1, a_2)} (i \gamma_a \partial_a)^{-1}(Z_i, Z_j) \right) \right] \right. \\ \left. \times \exp \left( - \sum_{(i \neq j)}^N K^{(2)}(Z_i, Z_j, 2\delta(Z_i, Z_i^*)) \right) \right), \end{aligned} \quad (5.11)
\]

where \(\sum_{(\sigma)}\) means that we have to sum over all ways of pairing the fermion fields in Eq. (5.10) and \((i \gamma_a \partial_a)^{-1}(Z_i, Z_j)\) denotes the flat Dirac Green's function with the Neumann condition along the real axis.

It is instructive to point out the \(O(N)\) Chan-Paton factor \(Tr \sum_{(\sigma)} (\lambda_{R_{(1)}} \cdots \lambda_{R_{(N)}})\) in the expression quoted above. Additionally \(N\) should be an even number, thus, implying that the \(R^D \times SO(N) K = 2\) bosonic string model possesses a quantum number which is subject to conservation.

Collecting the results of Eqs. (5.6) and (5.11) and evaluating the Faddeev-Popov determinant, we get the final expression conformally

regularized for the scalar \(N\)-point off-shell scattering amplitudes, Eq. (5.5):

\[
\widehat{A}_{R_1 \cdots R_N}(p_1, \dots, p_N) = \left[ Tr \sum_{(\sigma)} (\lambda_{R_{\sigma(1)}} \cdots \lambda_{R_{\sigma(N)}}) \right]
\]
\[
\times \left( \int \mathcal{D}[\delta(Z, Z')] \exp\{-S_{\text{eff}}[\delta(Z, Z')]\} \right.
\]
\[
\times \left\{ \int_{R_+^2} \prod_{j=1}^N d^2\xi_j^{(N)} \exp \left( \sum_{i=1}^N \delta(Z_i, Z_i^*) \right) \right.
\]
\[
\times \exp \left( - \left( \sum_{i=1}^N (p_i^{(A)} \cdot p_i^{(A)}) K^{(c)}(Z_i, Z_i^*, 2\delta(Z_i, Z_i^*)) \right) \right)
\]
\[
\times \exp \left( - \left( \sum_{i \neq j}^N (p_i^{(A)} \cdot p_j^{(A)} + 1) K^{(c)}(Z_i, Z_j, 2\delta(Z_i, Z_i^*)) \right) \right)
\]
\[
\times \left[ \sum_{(\sigma)} \left( \prod_{(i,j)} \prod_{(a_1, a_2)} (i \gamma_a \partial_a)_{(N)}^{-1}(Z_{\sigma(i)}, Z_{\sigma(j)}) \right) \right] \right\}, \quad (5.12)
\]

where the effective Liouville action in the upper half-plane \(R_+^2\) is given by

\[
S_{\text{eff}}[\delta(Z, Z^*)] = \frac{26 - D - (N - 1)}{12\pi} \int_{R_+^2} d^2\xi \left[ \frac{1}{2} (\partial_\alpha \delta)^2 + \mu e^{2\delta}(\xi) \right.
\]
\[
\left. \lambda \int_{-\infty}^{+\infty} d\xi_1 e^{\delta(\xi_1, 0)} - \frac{D}{8\pi} \int_{-\infty}^{+\infty} d\xi_1 (\partial_n \delta)(\xi_1, 0) \right] \quad (Z = \xi_1 + i\xi_2). \quad (5.13)
\]

Since the solution of the Liouville field theory in \(R_+^2\) was not found yet, which would provide the complete solution of Eq. (5.12), we implemented a saddle-point approximation to evaluate Eq. (5.12) as introduced in Ref. 10. By requiring the usual “boundary” restriction \(\lambda = -(5/\sqrt{2})\mu\) [cf. Eq. (3.11) of Ref. 10] (the natural \(D \to -\infty\) solution of the theory described by Eq. (5.13) is the Poincaré metric in \(R_+^2\): namely,

\[
\delta(\xi_1, \xi_2) = \frac{1}{2} \ln \left[ \frac{2}{\mu^2 |Z - Z^*|^2} \right] \quad (Z = \xi_1 + i\xi_2). \quad (5.14)
\]

We remark that this solution renders the action singular. However the action \(S_{\text{eff}}[\delta(Z, Z')]\) does not depend on the points \(Z_i\), so it cancels with the normalization factor of the quantum average.

By substituting Eq. (5.14) in Eq. (5.12), we finally get the \( D \to -\infty \) (or equivalently \( N \to -\infty \)) scalar dual Green's function of the \( R^D \times SO(N) \ K=2 \) string model:

\[
\widehat{A}_{R_1 \cdots R_N}(p_1, \dots, p_N) = [\tilde{g}(\varepsilon, p_i)]^N \left( Tr \sum_{(\sigma)} (\lambda_{R_{\sigma(1)}} \cdots \lambda_{R_{\sigma(N)}}) \right)
\]
\[
\times \int_{R_+^2} \prod_{j=1}^N d^2\xi_j^{(N)} \left( \prod_{j=1}^N |Z_j - Z_j^*|^{\frac{1}{2} - 1} \right)
\]
\[
\times \left( \prod_{i<j} (|Z_i - Z_j| |Z_i - Z_j^*|)^{(p_i^{(a)} \cdot p_j^{(a)} + 1)/\pi} \right)
\]
\[
\times \left( \sum_{(\sigma)} \sum_{(i,j) (i \neq j)} \prod_{(a_1, a_2)} [((i \gamma_a \partial_a)^{-1}(Z_{\sigma(i)}, Z_{\sigma(j)}))]_{a_1 a_2} \right), \quad (5.15)
\]

where the conformally regularized dual coupling constant model is given explicitly by

\[
\tilde{g}(\varepsilon, p_i) = \left( \frac{2}{\mu^2} \right)^{1/2 - (\sum_{i=1}^N p_i^2 / 2\pi N)} e^{\sum_{i=1}^N p_i^2 / 4\pi N}. \quad (5.16)
\]

At this point it is instructive to compare with the similar result obtained for the fermionic string [cf. Eq. (18) of Ref. 11].

In order to determine the associated spectrum we have to find the poles in the external momentum variables \( p_i^2 = (p_i \cdot p_i) \). Such poles occur when \( Z_i \) and \( Z_i^* \) come close together. As a result, (Euclidean) poles exist when \( p_i^2/\pi = -1, -2, \dots \) or \( p_i^2/\pi = 0, -1, -2, \dots \) (5.17)

This fact implies that the spectrum of the \( R^D \times SO(N) \ K=2 \) bosonic string at the \( D \to -\infty \) saddle point is not sensitive to the axial anomaly and coincides with the spectrum of the pure \( D \to -\infty \) fermionic string, a string without tachyons. As another comment, we remark that the absence of the tachyon excitation of these models is entirely due to the covariant treatment of the fermionic degrees which produces the factor \( \exp[-\sum_{i=1}^N \delta(Z_i, Z_i^*)] \) in Eq. (5.11), thus, suppressing the tachyon excitation from the pure bosonic spectrum [cf. Ref. 10, Eq. (9.11)]. Opposite to the usual "ad-hoc" spectrum projection onto an even "G-parity" sector implemented at the string critical dimension \( D_c \) as an operator quantization analysis.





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

# 阿贝尔二阶张量场模型中的电荷禁闭

我们通过路径积分，展示了在 $R^4$ 中阿贝尔二阶张量场模型里电静电荷结合能的威尔逊环评估。

## 6.1 引言

A.M. Polyakov [1]曾认为，紧致量子电动力学真空中磁单极子激发的存在是导致电子激发电荷禁闭或屏蔽的主要原因。

在本章中，我们意图通过在维数正则化框架内对阿贝尔威尔逊环路径积分进行路径积分运算，并通过用低能二阶反对称张量场的有效动力学来现象学地表示理论真空的动力学，来展示在张量场存在下电荷禁闭的一种相似但又不同的动力学（([2]）（关于一些评论，请参见附录）。

## 6.2 夸克间势的评估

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



固定规范，这使得在可观测量评估中求助于形式BRST实现规范不变性，以使结果在物理上可接受。当然，这种在仅以物理玻色子场为输入的理论中使用“无穷小”格拉斯曼参数的有些形式化的技术，必须在矩阵（壳上）散射幅度的严谨评估之外非常小心地应用，而由于严重的红外发散，这种幅度在纯杨-米尔斯理论中并不存在。这就是通过规范不变路径积分重新制定所有规范理论的主要原因，主要目的是在禁闭相中所有评估都应以非扰动方式进行（参见附录以获取补充评论）。

## 6.3 附录 A：QCD(SU(∞))张量场的弦动力学

在本附录中，我们旨在阐述关于非时空超对称随机曲面表示的一些想法和环空间公式，用于玻色子QCD(SU(Nc))（包括Nc -> ∞的t'Hooft平面图极限）。

Alexandre M. Polyakov在参考文献[6]的文章中指出，玻色子QCD(SU(Nc))中威尔逊环的一种可能随机曲面路径积分表示，将由我们的发现给出：数学玻色子弦与SU(3) x SU(2) x U(1)基本表示（以非阿贝尔玻色化形式）中的A Migdal内在费米子弦自由度相互作用，并通过闭合片世界表取向切向张量与二阶反对称张量场相互作用，即([6], [7])。

```
W[C] = \left\langle \sum_{S, \partial S=C} \sum_{\{g\}} \left\{ \exp \left[ - \int d^2\xi \epsilon^{\mu\nu} (X^\beta(\xi)) . Tr(g^{-1} B_{\mu\nu}(X(\xi)g) \right. \right. \right.
\left. \left. \left. \exp[-(\sigma - model action for g with Wess-Zumino-Novikov Topological Term)] \right\} \right\rangle_B
(A-1)
```

参考文献[7]第二组的作者提出论点，认为对$B_{\mu\nu}(x)$的平均（可能代表QCD真空的非平凡随机通量结构）应由一组纯白噪声随机通量来定义。在路径积分语言中([6], [8])，B-平均应由泛函测度定义：

```
\left\langle \right\rangle_B = \int D^c [B_{\mu\nu}(x)] \exp \left\{ - \frac{1}{4(g_\infty^2)^T} \int d^4x B_{\mu\nu}^2(x) \right\} (A-2)
```

其中\(g_\infty^2 = \lim_{N_c \to \infty} (g^2 N_c) < \infty\)表示\(N_c = +\infty\)的t Hooft QCD耦合常数。

现在非常重要的是要指出，公式(A-1)与白噪声随机通量平均公式(A-2)一起，在以下几何假设下精确满足QCD环波方程：定义QCD弦的玻色子表面（弦世界表）应满足自相交正切平面正交约束（\(\xi = (s, \sigma), X^\mu(s, 0^+) = \xi^\mu(s)$）

```
\zeta_{\mu\nu}(X^\beta(s, \sigma)) \cdot \zeta^{\mu\nu}(X^\beta(s', \sigma')) = 0 \quad \text{if } s \neq s'
\zeta^{\mu\nu}(X^\beta(s, \sigma)) \zeta_{\mu\nu}(X^\beta(s', \sigma')) \neq 0 \quad \text{if } s = s' (A-3)
```

请注意，公式(A-3)中的第二个约束意味着允许内在（数学）弦时间方向演化\(0 \le \sigma < \infty\)中具有非平凡拓扑。然而，第一个几何约束可能（尚未证明）与以下事实相关：玻色子环\(X^\mu(s, \bar{\sigma})\)（\(\bar{\sigma}\)固定）在物理上应对应于存在阿贝尔色单态向量源时，费米子夸克泛函行列式上的\(R^4\)时空欧几里得夸克-反夸克轨迹，例如：

```
\ell g \det(\partial(A_\mu) + J_\mu) = - \frac{1}{2} \int_0^\infty \frac{dT}{T} \{ \int d^4 z \bar{\beta} X^{\mu(0)=X^\mu(T)=z} D^F[X(s)]
\exp \left( - \frac{1}{2} \int_0^T ds \cdot X^2(s) \right) \times \exp \left( i e \int_0^T ds J_\mu(X(s)) \right)
\text{Tr} \left[ \mathbb{P} \text{Spin} \left( \exp \frac{g^2}{4i} \int_0^T d\tau [\gamma^\mu, \gamma^\nu] \left[ \frac{\delta}{\delta \sigma_{\mu\nu}(X(s))} \right] \right) \right]
\times \frac{1}{N_c} \text{Tr}_{\text{color}} \mathbb{P} \left[ \left( \exp i g \int_0^T A_\mu(X(s)) dX^\mu(s) \right) \right] \} (A-4)
```

其中\(\frac{\delta}{\delta \sigma_{\mu\nu}(x^\mu)}\)表示形式Mandelstam-Migdal面积泛函导数\(\frac{\delta}{\delta \sigma_{\mu\nu}(X^\beta(s))} = \frac{\delta}{\delta([X_\mu X_\nu - \dot{X}_\nu X_\mu](s))}\)，从而满足泡利不相容原理，后者几何上表现为：在非平凡固有时轨迹的自相交点$X^\mu(s) = X^\mu(s') (0 < s, s' < T)$处，总有$\frac{dX^\mu(s)}{ds} \cdot \frac{dX_\mu(s')}{ds'} \equiv 0$。这一重要的泡利不相容随机曲面可能标志着，与参考文献[7]、[8]中提出的费米子夸克QCD的弦表示相比，标量夸克QCD的弦表示定义不良。

此时，人们可能预期在QCD的极低能量尺度下，可以积分掉所有弦自由度，并得到某种粗糙但局部的有效二阶反对称张量场最简作用公式(A-1)，但加上阿贝尔威尔逊环作为完整非阿贝尔色威尔逊环相位因子的一种残余。请注意，闭合环已经处于固定固有时参数化之下，如公式(A-4)的环空间表达式所示。

一个需要强调的重要点是，如果在夸克-反夸克世界线和弦（旋转）世界表上引入超对称，QCD的环空间/弦方案似乎定义得更好，以直接处理夸克的洛伦兹旋转含义，而不是使用公式(A-1)内部强制性的操作环费曼洛伦兹旋转因子，其操作表达式为：

```
\(\Phi^{\text{Spin}}[\ell] = \mathbb{P}_{\text{Dirac}} \left\{ \exp \left( - \frac{g_s^2}{2} \oint_C ds [\gamma^\mu, \gamma^\nu] \times \left[ \frac{\delta}{\delta \sigma_{\mu\nu}(X^\beta(s, \sigma))} \right]_{\sigma \to 0^+} \right) \right\}\)
```

等价地，通过在弦世界表上引入一组新的内在中性费米子场：\(\{\psi^\mu(\ell)\}_{\mu=0,1,2,3}\)来表示“弦洛伦兹旋转”。即：

```
\(\Phi^{\text{Spin}}_{\alpha \beta}[\ell] = \int [DF^\psi_{\mu\nu}(\xi)] \times \exp \left[ -\frac{1}{2} \int d^2\xi (\psi^\mu(\gamma^\nu \psi_\mu)(\xi) \right] (\psi_\alpha(0,0) \psi_\beta(T,0) \times \exp \left( - \frac{g_s^2}{2} \int d^2\xi (\psi_\alpha[\gamma^\mu, \gamma^\nu]_{\alpha \beta} \psi_\beta)(\xi) \right) \times \text{Tr} \left[ g^{-1}(\xi) \frac{\delta}{\delta \sigma_{\mu\nu}(X^\beta(\xi))} g(\xi) \right] \right)\)
```

希望在QCD旋转、味带电弦理论公式(A-1)-公式(A-5)中的某种孤子/洛伦兹旋转顶点可以作为描述巴里昂物理的候选者，这是环空间框架和其他超对称杨-米尔斯理论中弦表示的全息提议中尚未处理的基本问题。

## 6.4 参考文献

- [1] A.M. Polyakov, 测距场与弦。Harwood Academic Chur, Switzerland, 1987.
- [2] A.M. Polyakov, Particle Phys. B486, 23, (1997).
- [3] P. Gaete, C. Wotzask, Phys. Lett. B 601, 108, (2004).
- [4] Luiz C.L. Botelho, Phys. Rev. 70, 045010, (2004).
- [5] Eichten, Gottfried, T.Kinoshita, K.O. Lane, T.M. Yau, Phys. Rev 170, 3050, (1978).
- [6] Alexandre M. Polyakov, 弦理论与夸克禁闭 – arXiv: hep-th/971100201, 1997年11月1日.
- [7] Luiz C.L. Botelho - CBPF - NF - 051/85 (预印本) - (1985)
  - CBPF - NF - 034/86 (预印本) - (1986)
  - CBPF - NF - 045/86 (预印本) - (1986)
  - Brazilian Journal of Physics, vol. 21, nº 4, (1991)
  - Brazilian Journal of Physics, vol. 19, nº 3, (1989)
  - Caltech preprint 68 - 1444, (1987)
- [8] Luiz C.L. Botelho, J. Math. Phys. 30 (9), 2160, (1989).
- [9] A.M. Polyakov, Nucl. Phys. B 486, 28, (1997)
- [10] L.C.L. Botelho, Phys. Lett. B 152, 358, (1985)
  - Phys. Lett. B 169, 428, (1986)

## 6.5 附录 B：不可重整化四维轴向费米子模型的路径积分玻色化

我们在异常手征路径积分框架内，研究了不可重整化四维轴向费米子模型的玻色化和精确可解性。

## 6.6 引言

在手征异常路径积分框架内研究二维费米子模型已被证明是一种强大的非扰动技术，用于分析二维玻色化现象。

本附录的目的是实施这种非扰动技术，以精确求解一个非平凡且不可重整化的四维轴向费米子模型，该模型将参考文献2中研究的二维模型推广到四维。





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





值得指出的是，算符解 Eq. (B-22) 与 Schroer 在 Ref. [8] 中分析的 \( U(1) \) 向量模型的算符解一致（模型解之间的唯一区别是 Eq. (B-22) 相位中的 \( \gamma_5 \) 因子）。

因此，我们可以遵循 Schroer 的分析得出结论：欧几里得相关函数 Eq. (B-20) 定义了 Wightman 函数，它们是某一类解析测试函数上的分布。但该模型存在时序 Green 函数不存在的问题，这意味着所提出的 Minkowski 时空中的轴向模型不满足爱因斯坦因果性原理。

最后我们指出，所提出的模型在某种程度上比向量模型更不平凡，因为对于非动力学 \( \phi(x) \) 场，相关的 \( S \) 矩阵是非平凡的，并以正则化形式由以下结果给出

```
\( S = T \left[ \exp \left( i \int_{-\infty}^{+\infty} \langle \psi \gamma_\mu \gamma_5 Q_\mu \phi \psi(x) \rangle (x^4 d^4 x) \right) \right] \)
\( = \exp \left[ -i \int_{-\infty}^{+\infty} \phi(x) \left( \frac{\delta}{\delta \phi(x)} J_e[\phi] \right) (x^4 d^4 x) \right] \quad \text{(B-23)}\)
```

其中 \( J_e[\phi] \) 由 Eq. (B-16) 给出。

## 6.8 附录 C

我们现在简要计算二阶正微分椭圆算符的渐近项：

```
\( (\partial^2[\phi])^2 = (-\partial^2) - (g \gamma_{5\zeta} \zeta \partial_\phi \phi) \partial_\mu - \bar{g} \zeta \gamma^2 \partial^2 + (\partial_\mu \phi)^2. \quad \text{(C-1)}\)
```

为此研究，让我们考虑更一般的二阶椭圆四维微分算符（不一定）在 \( L^2(\mathbb{R}^4) \) 的通常范数意义下是厄米的（Ref. [7]）：

```
\( \mathcal{L}_x = -(\partial_x)^2 + a_\mu(x)(\partial_x)_\mu + V(x). \quad \text{(C-2)}\)
```

其演化核 \( K(x, y; \zeta) = \langle x | e^{-\zeta \mathcal{L}} | y \rangle \) 满足热核方程

```
\( \frac{\partial}{\partial \zeta} K(x, y; \zeta) = -\mathcal{L}_x K(x, y; \zeta), \)
\( \lim_{\zeta \to 0^+} K(x, y; \zeta) = \delta^{(D)}(x - y). \quad \text{(C-3)}\)
```

Green 函数 \( K(x, y, \zeta) \) 具有渐近展开式

```
\(\lim_{\zeta \to 0^+} K(x, y; \zeta) \sim K_0(x, y; \zeta) \left( \sum_{n=0}^{\infty} \zeta^n H_n(x, y) \right), \quad \text{(C-4)}\)
```

其中 \( K(x, y, \zeta) \) 是 \( n \) 维拉普拉斯算子 \( (-\partial^2) \) 的演化核。将 Eq. (C-4) 代入 Eq. (C-3) 并取重合极限 \( x \to y \)，我们得到系数 \( H_n(x, x) \) 的以下递推关系：

```
\(\sum_{n=0}^{\infty} \frac{1}{n!} \zeta^n H_{n+1}(x, x) = - \left( \sum_{n=0}^{\infty} \frac{\zeta^n}{n!} (-\partial_x^2) H_n(x, x) \right.\)
\(\left. + a_\mu(x) \sum_{n=0}^{\infty} \frac{\zeta^n}{n!} \partial_\mu H_n(x, x) \right.\)
\(\left. + V(x) \sum_{n=0}^{\infty} \frac{\zeta^n}{n!} H_n(x, x) \right). \quad \text{(C-5)}\)
```

对于 \( D=4 \)，Eq. (C-5) 给出系数

```
\( H_0(x, x) = \mathbf{1}_{4 \times 4}, \)
\( H_1(x, x) = -V(x), \)
\( H_2(x, x) = 2[-\partial_x^2 V(x) + a_\mu(x) \partial_\mu V(x) + V^2(x)]. \quad \text{(C-6)}\)
```

现在将 \( a_\mu(x) = [-\zeta \partial_\mu \phi(x)] \mathbf{1}_{4 \times 4} \) 和 \( V(x) = [(-\zeta \partial_x^2 + \partial_x \phi)^2] \mathbf{1}_{4 \times 4} \) 的值代入 Eq. (C-6)，我们得到正文中引用的结果 Eqs. (B-14) 和 (B-15)。

## 6.9 参考文献

- [1] K. Fujikawa, Phys. Rev. **D 21**, 2848 (1980); R. Roskies and F. Schaposnik, *同上* **23**, 518 (1981).
- [2] L. Botelho, Phys. Rev. **D 31**, 1503 (1985); A. Das and C.R. Hagen, *同上* **32**, 2024 (1985).
- [3] L. Botelho, Phys. Rev. **D 33**, 1195 (1986).
- [4] O. Alvarez, Nucl. Phys. **B 238**, 61 (1984).
- [5] V. Romanov and A. Schwarz, Teor. Mat. Fiz. **41**, 190 (1979).
- [6] K. Osterwalder and R. Schrader, Helv. Phys. Acta **46**, 277 (1973).
- [7] P.B. Gilkey, in *纯数学研讨会论文集*, Stanford, California, 1973, edited by S.S. Chern and R. Osserman (American Mathematical Society, Providence, RI, 1975), Vol. 127, Pt. II, p. 265.
- [8] B. Schroer, J. Math. Phys. 5, 1361 (1964); High Energy Physics and Elementary Particles (IAEC, Vienna, 1965).
- [9] K. Bardakci and B. Schroer, J. Math. Phys. 7, 16 (1966).
- [10] A. Jaffe, Phys. Rev. 158, 1454 (1966).

本页故意留空

# 第 7 章

# 量子场论中的无穷大：泛函积分方法

我们在函数空间上的概率测度-泛函积分形式主义中，分析了欧几里得场论中的无穷大问题。我们还澄清并推广了我们之前关于该主题的已发表研究。

## 7.1 引言

欧几里得量子场论，或一般米氏量子场论中的无穷大问题，自20世纪50年代全面提出以来，已与量子物理的实际计算有着坚实的基础 ([1])。

本章的目的是通过解析正则化的数学严格泛函积分，研究欧几里得量子场论路径积分中紫外线无穷大的性质。该研究在第 1 节中介绍。在第 2 节中，我们通过详细分析所有导致对二维标量相互作用场模型中 QFTs 耦合常数重整化这一著名问题的正确理解的估计，澄清了我们之前关于该主题的研究 ([2], [7])。在第 3 节中，主要出于教学目的，我们介绍了 Wiener-Kac 泛函测度的数学详细构造。在第 4 节中，我们利用第 3 节的数学严格结果，分析了所谓的欧几里得 QFT 上的 Feynman 几何动力学传播的数学结构。

在若干附录中，我们添加了若干有助于理解本章主要内容的计算。

## 7.2 泛函积分形式主义下的量子场论无穷大

欧几里得量子场预期通过将米氏自伴量子场解析延拓到虚时来定义为数学上明确的对象，这种精确的解析延拓通过著名的 Bargmann-Hall-Wightman 定理 ([1]) 得到很好的表达。因此，预期 \( R^D \) 上的欧几里得自伴量子场算符应（从严格数学观点出发）自然地由 L. Schwartz 霍氏分布 \( S'(R^D) \) 上的概率测度 \( d\mu(\phi) \) 构造。还预期以下泛函，即所谓的理论生成泛函 \( Z(j) \in C(S'(R^D), R) \)，应通过恒等式为这种时域解析延拓提供桥梁

```
\langle \Omega_{vac}^{Eucl} | \exp i\phi(j) | \Omega_{vac}^{Eucl} \rangle = Z(j).
```

这里 \( \phi(j) = \langle \phi, j \rangle \) 是分布值欧几里得场算符 \( \phi \)（以下为简化起见，将其视为中性标量场）之间的通常规范配对。

由于 eq. (7.1) 是 \( C(S'(R^D), R) \) 上的 Bochner-Martin 正定泛函，可以应用 Minlos 定理通过 \( S'(R^D) \) 上的概率测度来表示 eq. (7.1)。

```
Z(j) = \int_{S'(R^D)} d\mu(\phi) \exp i\phi(j).
```

例如，\( R^D \) 上的大自由标量场由以下显式生成泛函给出（\( S(R^D) \) 上连续双线性形式的指数）

```
Z(j) = \exp \left( -\frac{1}{2} T_{(-\Delta + m^2)^{-1} j} \right).
```

这里我们的 \( T \)（连续映射）由以下公式给出

```
T: (S(R^D), strong topology) \to (S'(R^D), weak topology) \quad j \to T_{(-\Delta + m^2)^{-1} j}
```

其中对于 \( f \in S(R^D) \)，我们有

```
T_{(-\Delta + m^2)^{-1} j}(f) = \int_{R^D} ((-\Delta + m^2)^{-1} j)(x) f(x) d^D x.
```

作为上述内容的结果，对 eqs. (7.3-a)/(7.3-b) 简单应用 Minlos-Bochner 定理给出了大自由标量



### 欧几里得生成泛函

Z(j) = \exp \left( -\frac{1}{2} T_{(-\Delta + m^2)^{-1} j}(j) \right)
= \exp \left( -\frac{1}{2} (j, (-\Delta + m^2)^{-1} L^{(2)} j^{(R^D)}) \right)
= \int d_{(-\Delta + m^2)^{-1} \mu}(\phi) (\exp i\phi(j)). \quad (7.3-c)

相互作用量子场理论作为围绕标量场的扰动，同样由与先前欧几里得自由标量场 \(d_{(-\Delta + m^2)^{-1} \mu}(\phi)\) 相关的绝对连续测度 \(d\nu(\phi)\) 定义，严格写法如下

d_\epsilon(\nu'(\phi) = (d_{(-\Delta + m^2)^{-1} \mu}(\phi))(e^{-gV(\phi * \rho_\epsilon)}) \quad (7.4)

where \((\phi * \rho_\epsilon)\) denotes the field sampling in eq. (7.3-c) in its regularized form (which are \(C^\infty(R^D)\) functions).

其中 \((\phi * \rho_\epsilon)\) 表示公式 (7.3-c) 中场采样的正则化形式（即 \(C^\infty(R^D)\) 函数）。

Classically \(gV(\phi)\) is a non-linear function of the \(C^\infty\)-regularized distribution \((\phi * \rho_\epsilon)\) and \(g\) is the bare theory's coupling constant.

经典上，\(gV(\phi)\) 是 \(C^\infty\)-正则化分布 \((\phi * \rho_\epsilon)\) 的非线性函数，而 \(g\) 是裸理论的耦合常数。

Note that trying to formalize rigorously eq. (7.4) for \(\epsilon \to 0\) is meaningless, since one expects that if these probabilistic distributional field configurations were described by locally integrable functions, they would be infinite almost everywhere on \(R^D\). It is not difficult to expect such behaviour for scalar neutral free euclidean fields since (for \(D > 1\))^1

请注意，试图严格形式化公式 (7.4) 在 \(\epsilon \to 0$ 时是没有意义的，因为人们预期如果这些概率分布场配置由局部可积函数描述，它们将在 \(R^D\) 上几乎处处无穷大。对于标量中性自由欧几里得场，预期这种行为并不困难，因为（当 \(D > 1$ 时）^1

\int d_{(-\Delta + m^2)^{-1} \mu}(\phi) \phi^2(x) = \lim_{x \to y} \int d_{(-\Delta + m^2)^{-1} \mu}(\phi) \phi(x) \phi(y))
= \frac{1}{(2\pi)^{D/2}} \int d^D k \frac{1}{k^2 + m^2} = +\infty \quad (7.5)

As a consequence it does not make sense to consider interacting euclidean QFT interactions directly from their classical counterpart Lagrangians as usually done in Physics textbooks. For instance, the functional below it holds true the triviality relation on the mentioned field measure space.

因此，直接从经典拉格朗日量考虑相互作用欧几里得QFT相互作用（如物理教科书中常做的那样）是没有意义的。例如，下面的泛函在所述场测度空间上成立平凡性关系。

\exp \left\{ -\frac{\lambda}{4!} \int \phi^4(x) d^D x \right\} = 0 \quad \text{a.e. on } (S'(R^D), d_{(-\Delta + m^2)^{-1} \mu}(\phi)). \quad (7.6)

For interacting field theories as defined as perturbation such "triviality" behavior is also expected.

对于作为扰动定义的相互作用场理论，也预期这种“平凡性”行为。

In order to overcome such mathematical problems, it is used "regularized" forms of the QFT, which in many cases, although useful for computations, they shadow on the famous problems of infinities or the usual Feynman-Dyson perturbative scheme (intrinsic for defining interaction field path measures around free field path integrals).

为了克服这些数学问题，使用了QFT的“正则化”形式，在许多情况下，虽然对计算有用，但它们掩盖了无穷大的著名问题或通常的费曼-戴森扰动方案（这是围绕自由场路径积分定义相互作用场路径测度的固有方案）。

Let us now propose a new form of regularizing euclidean quantum field theories by considering suitable regularization on the Kinetic free operator eq. (3-b).

现在让我们提出一种新的正则化欧几里得量子场理论的形式，通过对动能自由算子公式 (3-b) 进行适当正则化。

We have the following basic theorem of ours ([2]).

我们有以下基本定理（[2]）。

### Theorem 1. Let us consider the \(\alpha\)-power of the Laplacean operator acting on \(H^{2\alpha}(R^D)\). Let us consider also a compact domain \(\Omega \subset R^D\) and \(\chi_\Omega(\tau)\) its characteristic function

### 定理 1. 让我们考虑作用于 \(H^{2\alpha}(R^D)$ 上的拉普拉斯算子的 \(\alpha\)-次幂。让我们也考虑一个紧域 \(\Omega \subset R^D$ 及其特征函数 \(\chi_\Omega(\tau)\)

$$
\left( \chi_\Omega(x) = \begin{cases} 1 & x \in \Omega \\ 0 & x \notin \Omega \end{cases} \right)
$$

then one has:

则有：

- the operator \(\mathcal{L}_{(\alpha, \Omega, m)}\) here defined by its inverse which is given by an integral operator with kernel

- 算子 \(\mathcal{L}_{(\alpha, \Omega, m)}\) 此处由其逆定义，其逆由带有核的积分算子给出

$$
\mathcal{L}_{\alpha, \Omega, m}^{-1}(x, y) = \chi_\Omega(x)[(-\Delta)^\alpha + m^2]^{-1}(x, y)\chi_\Omega(y) \quad (7.7)
$$

is such that it defines a probability measure on the functional space \(L^2(R^D)\) for the parameter range \(\alpha > D/2\)

使得它在参数范围 \(\alpha > D/2$ 上在函数空间 \(L^2(R^D)$ 上定义一个概率测度

$$
Z(j) = \exp \left\{ -\frac{1}{2} \langle j, \mathcal{L}_{(\alpha, \Omega, m)}^{-1} j \rangle_{L^2(R^D)} \right\} = \int_{L^2(R^D)} (d\mathcal{L}_{(-\alpha, \Omega, m)}(\mu) \exp i \langle \phi, j \rangle) \quad (7.8)
$$

Proof: We note that \(\mathcal{L}_{\alpha, \Omega, m}^{-1}\) is a positive definite trace class operator on \(L^2(R^D)\) for \(\alpha > \frac{D}{2}\) (ref. ([2])). Since

证明：我们注意到 \(\mathcal{L}_{\alpha, \Omega, m}^{-1}\) 是 \(L^2(R^D)$ 上的正定迹类算子，当 \(\alpha > \frac{D}{2}$ 时（参考 [2]）。由于

$$
Tr_{L^2(R^D)} \{ \mathcal{L}_{\alpha, \Omega, m}^{-1} \} = \frac{\text{vol}(\Omega)}{(2\pi)^D} \int_{R^D} \frac{d^D k}{k^{2\alpha} + m^2} < \infty \quad \text{if} \quad \alpha > \frac{D}{2} \quad (7.9)
$$

Now the result on the support of the probability measure given by eq. (7.8) as given by the \(L^2(R^D)\) (or \(L^2(\Omega)\)) space is a direct consequence of the Minlos-Bochner theorem on integration theory on Hilbert Spaces setting ([2] – appendix).

现在，由公式 (7.8) 给出的概率测度在 \(L^2(R^D)$（或 \(L^2(\Omega)$）空间上的支撑结果，是希尔伯特空间积分理论中Minlos-Bochner定理的直接结果（[2] – 附录）。

The point now consider finite volume analytically regularized free scalar QFT's is that one can handle directly non-trivial interactions (super renormalizable QFT's) since the field configurations are now the usual real measurable point \( L^2(\Omega) \) functions instead of L. Schwartz distributions.

现在考虑有限体积解析正则化自由标量QFT的要点是，可以直接处理非平凡相互作用（超可重整化QFT），因为场配置现在是通常的实可测点 \( L^2(\Omega) \) 函数，而不是L. Schwartz分布。

For instance, we have the following theorem:

例如，我们有以下定理：

### Theorem 2. The exponential cut-off euclidean \( P_2(\varphi) \) interaction (defined explicitly below) is well defined on the \( (d_{c,(\alpha, m)}^{-1}, \mu(\varphi)), L^2(\Omega)) \) probability functional space for \( \alpha > \frac{D}{2} \)

### 定理 2. 指数截断欧几里得 \( P_2(\varphi) \) 相互作用（如下明确定义）在概率泛函空间 \( (d_{c,(\alpha, m)}^{-1}, \mu(\varphi)), L^2(\Omega)) \) 上定义良好，当 \(\alpha > \frac{D}{2}\)

\( V_{\Omega}(\varphi) = \int_{\Omega \subset R^D} \exp(-\delta \varphi^2(x)) \left[ \sum_{j=even}^{2k} \frac{\lambda_j}{j!} \int \varphi^j(x') dx' \right] d^D x \quad (7.10) \)

here \( \delta > 0, \lambda_j > 0, \text{for } j=0, 2, 4, ..., 2k. \)

这里 \(\delta > 0, \lambda_j > 0, \text{对 } j=0, 2, 4, ..., 2k.\)

**Proof:** An immediate consequence of the fact that if \( \varphi(x) = +\infty \) for \( \varphi \in L^2(\Omega) \) and for some point \( x \in \Omega \), then \( V(\varphi(x)) = 0 \), which means that \( e^{-V(\varphi)} = 1 \). As a result one has the upper bound for all

**证明：** 这是一个直接的结果，即如果 \(\varphi(x) = +\infty$ 对于 \(\varphi \in L^2(\Omega)\) 和某个点 \(x \in \Omega\)，那么 \(V(\varphi(x)) = 0$，这意味着 \(e^{-V(\varphi)} = 1$。因此，对所有

\(\phi \in L^2(\Omega) = \text{supp } d_{c,(\alpha, m)}^{-1} \mu(\varphi) \Rightarrow \exp\{-V_{\Omega}(\phi)\} \le 1. \quad (7.11)\)

Since \( (d_{c,(\alpha, m)}^{-1}, \mu(\phi)) \) is a truly functional probability measure for \( \alpha > \frac{D}{2} \), an application of the Lebesgue dominated theorem gives the finitude of the associated generating functional eq. (7.8) for functional interactions of form eq. (7.10).

由于 \( (d_{c,(\alpha, m)}^{-1}, \mu(\phi)) \) 是 \(\alpha > \frac{D}{2}$ 时的真正泛函概率测度，应用勒贝格主导定理给出了形式为公式 (7.10) 的泛函相互作用的相关生成泛函公式 (7.8) 的有限性。

Note that remains a non trivial problem to evaluate the _n_-point field correlation functions on this proposed scheme of ours. However the same reasoning below can be applied to prove that the exponential regularized _n_-point functions are finite. Namely

请注意，在我们提出的方案中评估 _n_-点场相关函数仍然是一个非平凡问题。然而，下面的相同推理可以应用于证明指数正则化的 _n_-点函数是有限的。即

\(\int_{L^2(\Omega)} (d_{c,(\alpha, m)}^{-1} \mu(\phi)) \exp\{-V_{\Omega}(\phi)\} \times \exp \left( i \int_{\Omega} (e^{-\delta \phi^2(x)} \phi(x)) j(x) d^D x \right) = Z_{(\alpha, \Omega, m, \delta)}(j(x)) \quad (7.12)\) is an analytical functional on $L^2(\Omega)$.

是 \(L^2(\Omega)$ 上的解析泛函。

### Theorem 3. The analytic regularized, finite volume generating functional $Z_{\alpha, \Omega, m}[j]$ is defined now on the Sobolev Space $H_0^\alpha(\Omega)$ (now \(\Omega\) denoting an open set with compact closure) if \(\alpha\) is sufficiently higher ($2\alpha - 2m - D > 0$) and for Dirichlet conditions on the field configurations on the \(\Omega\)-boundary (\(\phi|_{\partial \Omega} \equiv 0$).

### 定理 3. 解析正则化、有限体积生成泛函 \(Z_{\alpha, \Omega, m}[j]\) 现在定义在索博列夫空间 \(H_0^\alpha(\Omega)$ 上（现在 \(\Omega$ 表示具有紧闭的开集），如果 \(\alpha$ 足够大（\(2\alpha - 2m - D > 0$）并且对 \(\Omega\)-边界上的场配置有狄利克雷条件（\(\phi|_{\partial \Omega} \equiv 0$）。

On the light of such theorem, one can use the Sobolev immersion Theorem $H_0^m(\Omega) \subset C^P(\Omega)$, for $P < m - D/2$, to have continuous or even differentiable euclidean field sample configurations on the theory's path integral for higher order free field path integral.

鉴于此定理，可以使用索博列夫嵌入定理 \(H_0^m(\Omega) \subset C^P(\Omega)$，其中 \(P < m - D/2$，以在理论的路径积分中获得更高阶自由场路径积分的连续甚至可微的欧几里得场采样配置。

At this point appears the very difficult problem of cut-off remotions \(\text{vol}(\Omega) \to \infty, \alpha \to 1, \delta^2 \to 0\) or \(m^2 \to 0\) in these analytically “regularized” field theories. In next section one implement the finite volume and the analytically regularized remotion on a class of non trivial massless scalar field theories, just for exemplifying that cut-off remotions on ours proposed regularized path integrals are as possible as well.

此时，在这些解析“正则化”场理论中出现了非常困难的截断移除问题 \(\text{vol}(\Omega) \to \infty, \alpha \to 1, \delta^2 \to 0$ 或 \(m^2 \to 0$。在下一节中，将对一类非平凡无质量标量场理论实现有限体积和解析正则化移除，仅为了说明我们提出的正则化路径积分上的截断移除也是可能的。

Let us point out that theorem 3 can be considered as a sort of generalized Wiener theorem on the continuity of Brownian motions for ours volume-analytically regularized euclidean fields path integrals.

请注意，定理 3 可以被视为一种广义维纳定理，关于我们体积-解析正则化欧几里得场路径积分中布朗运动的连续性。

The proof of Theorem 3 is again a direct result of the Minlos-Bochner theorem ([1], [2], [6]).

定理 3 的证明再次是Minlos-Bochner定理（[1], [2], [6]）的直接结果。

$$\int_{L^2(R^D)} d_{\alpha, \Omega, m}^{-1} \mu(\phi) ||\phi^2||^{H^m(\Omega)} < \infty \quad (7.13-a)$$

if

如果

$Tr H^{m-}(\Omega) [\mathcal{O}_{\alpha, \Omega, m}^{-1}] < \infty. \quad (7.13-b)$

This can be verified by a direct computation

这可以通过直接计算验证

$Tr H^{m-(\Omega)} [\mathcal{O}_{\alpha, \Omega, m}^{-1}] = \frac{1}{\text{vol}(\Omega)} \left\{ \int_{R^D} d^D k \int_{R^D} d^D u \frac{k^{2m}}{u^{2\alpha} + m^2} |f_\Omega(k - u)|^2 \right\} < \infty \quad (7.13-c)$$

if $m + D < \alpha$.

如果 \(m + D < \alpha$。

The reader can check eq. (7.13-c) by means of the finite condition of the integral ²

读者可以通过积分的有限条件 ² 来检查公式 (7.13-c)

$$\int d^D k \frac{k^{2m}}{k^{2\alpha} + m^2} < \infty \text{ if } 2\alpha - 2m - 2D > 0. \quad (7.13-d)$$

²See also Appendix B for a discussion on the sample differentiability of the Euclidean Field Theory Path Integral on Hilbert Spaces.

²另请参见附录 B，讨论希尔伯特空间上欧几里得场理论路径积分的样本可微性。





## 7.3 关于二维欧几里得QFT模型中的截断移除

本节我们首先考虑如下（见参考文献[2]）在有限体积光滑紧致区域 \(\Omega \subset R^2\) 上的（裸的）欧几里得函数积分，适用于 \(\alpha > 1\)，关联于 \(R^2\) 上的实标量场

\[
\begin{array}{ c }
Z_\alpha(j(x)) = \frac{1}{Z_\alpha(0)} \left\{ \int_{L^2(\Omega)} (d_{\mathcal{L}_\alpha^-}\mu)(\varphi) \right\} \\
\times \exp \left( -g_{bare} \int_{R^2} V(\varphi(x)) d^2x \right) \\
\times \exp \left( i \int_{R^2} j(x)\varphi(x) d^2x \right). \\
\end{array} \quad (7.14)
\]

这里，\(\Omega\) 上实可平方积分函数路径空间上的函数测度，记作 \(L^2(\Omega)\)，是通过 Minlos 定理（见第1节）给出的，适用于 \(L^2(R^2)\) 上的实场源 \(j(x)\) 以及参数 \(\alpha\) 的范围 \(\alpha > 1\)。这里 \(m^2\) 是一个质量参数，最终在我们的估计结束时消失，因为我们只关心紫外线场奇异性

\[
\begin{array}{ c }
\exp \left\{ -\frac{1}{2} \int_{R^2 \times R^2} d^2x d^2y j(x)(\chi_\Omega(x)((-\Delta)^\alpha + m^2)(x,y)\chi_\Omega(y))j(y) \right\} \\
= \int_{L^2(\Omega)} (d_{\mathcal{L}_\alpha^{++}}\mu)(\varphi) \exp(i\langle j, \varphi \rangle_{L^2(R^2)}). \\
\end{array} \quad (7.15)
\]

相互作用势是一个在无穷处消失的连续函数，使其具有本质有界的 \(L^1(R)\) 傅里叶变换（例如 \(V(x) = \frac{1}{\pi} e^{-4x^2} x^4\) 等等）。换句话说：

\(||V||_{L^\infty(R)} \le ||\hat{V}||_{L^1(R)} < \infty. \quad (7.16)\)

让我们展示，通过按重整化处方定义裸耦合常数（\(v = \text{vol}(\Omega)\)）

\(g_{bare}(\alpha, v) = \frac{g_{ren}}{(1-\alpha)^{1/2}v} \quad (7.17)\)

函数积分公式 (7.1) 在 \(\alpha \to 1, v \to \infty\) 时具有有限极限，当按 R.P. 费曼意义理解为对重整化常数 \(g_{ren}\) 的展开扰动时。具体来说（见第5章，§5.2，公式 (5.11)，[7]）

\(Z_{\alpha=1}(j(x)) = \lim_{V \to \infty} \left( \lim_{N \to \infty} \left( \lim_{\alpha \to 1} \left( \lim_{m^2 \to 0} I_N(g_{bare}(\alpha, v), [j]) \right) \right) \right). \quad (7.18)\)

### 定理 1. 函数 $I_{N,\alpha}(g_{bare}(\alpha, v), [j])$ 在极限 $\alpha \to 1$ 处满足上界

\[
\lim_{N \to \infty} \left( \lim_{\alpha \to 1} |I_{N,\alpha}(g_{bare}(\alpha, v), [j]|) \right) \le C^2 \exp(C)
\]

其中常数 $C$ 由以下给出

\[
C = (4\pi)^{1/2} g_{ren} \|\tilde{V}\|_{L^\infty(R)}.
\]

**证明：** 注意到 \(\int_{C(\Omega)} (d_{\mathcal{L}_\alpha^{-1}} \mu)(\varphi) \exp(ik\varphi(x)) = 0\)，可得以下结果公式 (7.8)（见[2]），其中我们的“自由”传播子的积分核明确给出如下（对于 \(\alpha > 1\)；见附录A）

\[
\mathcal{L}_{\alpha, m^2=0}^{-1}(x_i, x_j) = \chi_\Omega(x) \left[ \left( \frac{1}{(2\pi)}(|x_i - x_j|^{\alpha(1-1)}) \left( \frac{\Gamma(1-\alpha)}{\Gamma(\alpha)} 2^{2(1-\alpha)} \right) \right] \right] \chi_\Omega(y).
\]

\[
I_{N,\alpha}(g_{bare}(\alpha, v), [j]) = \sum_{n=0}^N \left\{ \frac{(-1)^n}{n!} (g_{bare}(\alpha, v))^n \int^\Omega d^2x_1 \dots d^2x_n \right.
\]
\[
\left. \times \int_R \frac{dk_1}{(2\pi)^{1/2}} \dots \int_R \frac{dk_n}{(2\pi)^{1/2}} (\tilde{V}(k_1) \dots \tilde{V}(k_n)) \right.
\]
\[
\left. \times \left[ \int_{C(\Omega)} (d_{\mathcal{L}_\alpha^{-1}} \mu)(\varphi) \exp \left( \sum_{l=1}^n ik_l \varphi(x_l) \right) \right. \right.
\]
\[
\left. \left. \times \exp \left( i \int_\Omega j(x) \varphi(x) d^2x \right) \right] \right\}
\]

作为“动力”格林函数 \(\mathcal{L}_\alpha^{-1}(x, y)\) 正性的结果，可得

\[
I_{N,\alpha}(g_{bare}(\alpha, v), [j]) \le 1 + \left\{ \sum_{n=1}^N \frac{(\|g_{bare}(\alpha, v)\|)^n}{n!} (\|\tilde{V}\|_{L^\infty(\Omega)})^n \int_\Omega d^2x_1 \dots d^2x_n \right.
\]
\[
\left. \times \left[ -\frac{\text{det}}{[N \times N]} [\mathcal{L}_{\alpha, m^2}^{-1}(x_i, x_j)] \right] \right\}.
\]

需要注意的是，由于红外截断质量参数的连续性，可以直接考虑由格林函数构成的行列式的极限。

此时我们注意到下述对象的泰勒展开

\[
L_N(\alpha, v) = \int_\Omega d^2x_1 \cdots d^2x_N \prod_{1 \le i \le N, 1 \le j \le N}^{-1/2} [\mathcal{L}_\alpha^{-1}(x_i, x_j)]
= (1-\alpha)^{N/2} C_N + (1-\alpha)^{\frac{1}{2} + m_1 N} C_{N+1} + \dots \quad (7.22)
\]

其中

\[
C_N = v^N(4\pi)^{N/2} \left( \det \begin{array}{c} [A_{i,j}] \\ 1 \le i \le N \\ 1 \le j \le N \end{array} \right)^{-1/2} \quad (7.23\text{-a})
\]

矩阵 \([A_{i,j}]\) 按以下规则定义

\[
[A_{ij} = \begin{cases} 0 & \text{if } i=j \\ 1 & \text{if } i \neq j \end{cases} \quad (7.23\text{-b})
\]

因此（[2]，[3]）对于 \(N > 1\)

\[
\lim_{V \to \infty} \left( \lim_{\alpha \to 1} |(g_{bare}(\alpha, v) L_N(\alpha, v))| \right)
= \lim_{V \to \infty} \left\{ \lim_{\alpha \to 1} \left[ \left| \left( \frac{g_{ren}}{(1-\alpha)v} \right)^N L_N(\alpha, v) \right| \right] \right\}
= \lim_{V \to \infty} \left( \lim_{\alpha \to 1} \left\{ \frac{(g_{ren})^N}{v^N [(1-\alpha)^{N/2}]} \right. \right.
\]
\[
\left. \left. \times \left[ (1-\alpha)^{N/2} V^N (4\pi)^{N/2} ((-1)(N-1)(-1)^N)^{-1/2} ] \right\} \right)
= (g_{ren})^N \frac{1}{(N-1)!^{1/2}} (4\pi)^{1/2} N \quad (7.24)
\]

因此，在我们的欧几里得QFT模型中，对“相互作用阶数” \(N\) 有如下一致界

\[
\lim_{V \to \infty} \lim_{\alpha \to 1} (\langle I_{N, \alpha}(g_{bare}(\alpha, v), [j]) \rangle)
\le 1 + \left\{ \sum_{N=2}^M \frac{(4\pi)^{N/2}}{N!} \frac{(g_{ren})^N}{(N-1)!^{1/2}} \right.
\]
\[
\left. \times \|\bar{V}\|_{L^\infty(\Omega)}^N \right\}
\le C^2 \left( \sum_{N=0}^\infty \frac{C^N}{N!} \right)
= C^2 \exp(C) \quad (7.25)
\]

其中

$C = |g_{ren}| \cdot ||\tilde{V}||_{L^\infty(R)}^{1/2}.$ (7.26)

需要注意的是，我们使用了初等估计来得到公式 (7.25)，适用于 \(N > 1\)

$\frac{1}{(N-1)^{1/2}} \le 1, \quad \text{for } N \ge 2.$ (7.27)

我们得出结论，函数路径积分公式 (7.14) 在重整化耦合常数公式 (7.17) 和严格费曼扰动定义公式 (7.18) 下，对于 \(\alpha = 1\) 具有有限极限。

值得注意的是，也可以考虑包含相互作用函数形式的最一般乘法重整化

$g_{bare}(\alpha, v||\tilde{V}||_{L^\infty(\Omega)}) = \frac{g_{ren}}{(1-\alpha)^{1/2}||\tilde{V}||_{L^\infty(\Omega)}}.$ (7.28)

现在允许满足约束 \(\tilde{V}(k) = \lim_{\ell \to \infty} \tilde{V}_\ell(k)\) 的相互作用，其中 \(||\tilde{V}(k)||_{L^\infty(\Omega)} = \ell \in \mathbb{N}^+\)。

值得回顾的是，我们已经证明，完整的生成泛函公式 (7.14) 在 \(\alpha \to 1\) 时，按费曼扰动级数定义：费曼图在裸耦合常数的幂级数展开中逐阶重整化，是有限的，并且是在源空间 \(j(x) \in L^2(\Omega)\) 上的连续泛函。

然而，似乎使用传播子处方

\(\tilde{L}_{\alpha, m^2=0}^{-1}(x_i, x_j) = \chi_\Omega(x) \left( \left[ \frac{1}{4\pi} \frac{\Gamma(1-\alpha)}{\Gamma(\alpha)} 2^{2(1-\alpha)} \right. \right.\)
\(\times |x-y|^{2(\alpha-1)} - \frac{4\pi}{(1-\alpha)} \right) \chi_\Omega(y),\) (7.29),

该处方在 \(\alpha \to 1\) 时，以 L. Schwartz 分布意义在 \(D'(R^2)\) 上收敛于通常的非正定二维拉普拉斯亚格林函数，并不能导出定义明确的欧几里得QFT生成泛函。这一结果早已预期，因为基于在 \(R^2\) 上围绕自由标量无质量场的扰动构建的无质量二维欧几里得QFT理论在数学上没有意义，原因是二维拉普拉斯亚格林函数不属于“可傅里叶变换”的 Tempered 分布空间 \(S'(R^2)\)，这一事实早已被 S. Coleman ([4]) 观察到，并被 G. 't Hooft 在其关于 \((QCD)_2\) 在大色数下可解性的研究中充分利用 ([5])。

本节另一个值得注意的点是，同样的证明适用于一类四维解析正则化的欧几里得


具有通过Minlos定理在有限体积区域\(\Omega \subset R^4\)上定义的“自由动力学算子”的场论

\[
\begin{aligned}
\exp \left\{ -\frac{1}{2} \int_{R^4} d^4x \int_{R^4} d^4y \right. \\
\quad \times j(x) \left\{ \chi_\Omega(x) \left[ (-\Delta^2)^{-\alpha} + m_0^2 \right] \chi_\Omega(y) \right\} j(y) \\
= \int_{d_{\alpha, m_0}^{-1}} \mu(\varphi) \exp \left( i \int_{R^4} \varphi(x) j(x) d^4x \right) \}.
\end{aligned}
\] (7.30-a)

这里，平方\(D\)维拉普拉斯算子的积分核由以下给出（对于\(\alpha > 1\)）

\[
(-\Delta^2)^{-\alpha} = \frac{\Gamma(\frac{D}{2} - \alpha)}{\Gamma(2\alpha) 2^{2\alpha} \pi^{D/2}} (|x-y|^{[4\alpha - D]}).
\] (7.30-b)

最后，我们提请注意，在另一篇出版物中，我们将讨论本节主体中定义的在\(\alpha \to 1\)处生成泛函eq. (7.1)的“可微性”。然而，对于与形式为\(\exp(-\delta \varphi^2(x))\varphi(x)\)的场构型相互作用耦合的源\(j(x)\)，获得这种可微性是直接的。注意，在这种情况下，\(Z[j(x)]\)的\(N\)点Taylor系数显式给出为

\[
\begin{aligned}
\frac{\delta^N Z[j(x)]}{\delta j(x_1) \cdots \delta j(x_N)} |_{j(x)=0} \\
= \int_{C(\Omega)} (d_{\xi^{-1}} \mu)(\varphi) \left( \prod_{\ell=1}^N (\exp(-\delta \varphi^2(x_\ell)) \varphi(x_\ell)) \right) \\
< \infty,
\end{aligned}
\] (7.31)

因为对于\(\alpha > 1\)，上述泛函积分的定义域是\(\Omega\)上的可测平方可积函数空间（且对于\(\delta > 0\)）

\[
\| e^{-\delta \varphi^2(x)} \varphi(x) \|_{L^2(R)} = (\max_{x \in R} [e^{-\delta \varphi^2 x}]) = C < \infty,
\] (7.32)

通过使用勒贝格主导收敛定理，得出eq. (7.31)的有限性。

动量eq. (7.31)中\(\delta \to 0\)的极限将在其他地方出现。

最后，我们希望指出，我们的路径积分中紧平面二维域([8])的非平凡同调拓扑，可以通过本节eq. (7.30-a)上的\(\Omega\)集合指示函数\(\chi_\Omega(\Omega)\)轻易考虑，特别是在傅里叶空间中，通过\(\Omega\)带有内部空洞的\(\Omega\)-域傅里叶形式因子来实现

\[
\hat{I}_k(\Omega) = \left( \int_\Omega d^2\xi \exp(ik\xi) \right);
\] (7.33)

它出现在一般\(R^D\)时空中理论在动量空间上的传播子表达式中

\[
\hat{\mathcal{L}}^{-1}(k, k') = \int_{R^D} \left( \frac{I_Q(k-p)I_Q(p-k')}{p^{2\alpha} + m^2} \right) d^D p \quad (7.34)
\]

从而导致傅里叶空间上的费曼图示生成泛函\(Z[\tilde{j}(k)]/Z[0]\)

\[
= \exp \left\{ - \int_\Omega d^D x \left( V \left( \frac{1}{(2\pi)^{D/2}} \int_{R^D} d^D k e^{+ikx} \left( \frac{\delta}{\delta \tilde{j}(k)} \right) \right) \right) \right\} \times \exp \left\{ - \frac{1}{2} \int_{R^D} dk d\tilde{k} \tilde{j}^*(k) \times \left( \int_{R^D} dp \frac{i(k-p)I(k-p')}{p^{2\alpha} + m^2} \right) \tilde{j}(k') \right\} \quad (7.35)
\]

作为最后的评论，我们推测，与我们的路径积分相关的通常相关函数上的紫外极限\(\alpha \to 1\)应被期望为有限。该论证通过考虑\(||V||_{L^\infty(\Omega)} = 1\)得出，因为\(x \to 0\)，从而得到（例如）扰动阶\(N\)上的两点函数的一般结构

\[
\langle \varphi(x_1)\varphi(x_2) \rangle \sim^{\alpha \to 1} - (\mathcal{L}_{\alpha, m=0}^{-1}(x_1, x_2)) + \sum_{p=1, q=1}^N \left\{ \mathcal{L}_{\alpha, m=0}^{-1}(x_1, x_p) \times [\mathcal{C}_{\alpha}^{-1}(x_i, x_j)]_{pp} \mathcal{L}_{\alpha, m=0}^{-1}(x_q, x_2) \right\} \quad (7.36)
\]

并注意用于求逆传播子矩阵的拉普拉斯公式

\[
[\mathcal{L}_{\alpha}^{-1}(x_i, x_j)]_{pp}^{-1} = \frac{1}{\det_{N \times N} \mathcal{L}_{\alpha}^{-1}(x_i, x_j)} \times (C(x_i, x_j))_{pp}, \quad (7.37)
\]

与\([\mathcal{L}_{\alpha}^{-1}(x_i, x_j)]\)传播子矩阵eq. (7.21)相关的余子矩阵\([C(x_i, x_j)]_{pp}\)。因此，人们期望\(\alpha \to 1\)时行列式\(\det_{N \times N} \mathcal{L}_{\alpha}^{-1}(x_i, x_j) \sim^{\alpha \to 1} (1-\alpha)^{-N}\)的奇异行为，与eq. (7.36)中的因子\(\sum_{p=1, q=1}^N \mathcal{L}_{\alpha, m=0}^{-1}(x_1, x_p)[C(x_i, x_j)]_{pp} \mathcal{L}_{\alpha, m=0}^{-1}(x_q, x_2) \sim (1-\alpha)^{-N}\)相互抵消。

## 7.4 关于维纳测度的构造

在下一节中，我们打算分析泛函空间上有些不同的泛函-路径积分，主要由R.P. 费曼和M. 卡克提出：所谓的固定端点几何动力学场传播子。

然而，为了在数学上定义此类对象，必须回顾著名的维纳路径测度([6]-[7])的构造。这是本短节的目标。

让我们首先引入一些符号和数学对象。

我们首先将实直线\(R\)的一点紧化上的固定时间热方程Green函数，即区间\([-\frac{\pi}{2}, \frac{\pi}{2}]\)，写为\(R\)上紧支撑连续函数\(f\)的连续线性泛函的积分核。因此，令\(\epsilon > 0\)且\(f \in C_c(R)\)

\[
\begin{aligned}
L_\epsilon(f) &= \int_R \frac{\exp[-|x-y|^2/(2\epsilon)]}{(2\epsilon\pi)^{1/2}} f(y)dy \\
&=: G_0(x,y,\epsilon) \\
&= \int_{-\frac{\pi}{2}}^{\frac{\pi}{2}} \left( \frac{\epsilon^{-1}[\tan(\theta_\epsilon)-\tan(\theta)]^2/(2\epsilon)}{(2\pi\epsilon)^{1/2} \cos^2 \theta} \right) f(\tan\theta) d\theta.
\end{aligned}
\] (7.38)

注意\(\text{supp } f(\tan\theta) \subset (-\frac{\pi}{2}, \frac{\pi}{2})\)。对于给定的\(g(\theta) \in C_c((-\frac{\pi}{2}, \frac{\pi}{2}))\)，eq. (7.38)在\(C_0(R)\)上定义了一个正连续线性泛函（\(\bar{f}(\infty) = g(-\frac{\pi}{2}) = g(\frac{\pi}{2}) = 0\)）。

让我们定义以下在\(C_c(\prod_{n=0}^\infty ([-\frac{\pi}{2}, \frac{\pi}{2}]_n))\)上的正线性泛函的投影族，首先在无穷变量空间\(C_c(\prod_{n=0}^\infty R) \equiv C_0((\bar{R}^\infty))\)的\(\sigma\)-代数上定义。对于给定的正整数\(N\)（固定但任意）和\([-\frac{\pi}{2}, \frac{\pi}{2}]\)上的固定点\(\bar{x}\)，我们考虑投影正连续线性泛函（\(\epsilon = \frac{1}{N}\)）：

\[
\begin{aligned}
L_x^{(N)}(f(x_1, \dots, x_N)) &= \int_R dx_1 \dots \int_R dx_N (f(x_1, \dots, x_N)) \\
&\quad \times (\hat{G}_0(x, x_1, \epsilon) \dots \hat{G}_0(x_{N-1}, x_N, \epsilon)) dx_1 \dots dx_N.
\end{aligned}
\] (7.39)

我们指出正连续泛函族\(\{L_x^{(N)}\}\)的“投影”性质：

- a) 对于\(M \le N\)，
\[
L_x^{(M)}(f(x_1, \dots x_M)) = L_x^{(N)}(f(x_1, \dots, x_M)) \quad (7.40)
\]
- b) \( C_{c,\text{finite variables}}(\hat{R}^\infty) = \{f \in C_c(\hat{R}^\infty), \text{但具有有限变量}\} \) 是\( C_c(\hat{R}^\infty) \)的稠密子集（赋予通常的上确界范数）。

上述所有结果表明存在

\[
\lim_{N \to \infty} L_x^{(N)} = L_x^{(\infty)} \text{ on } C_c(\hat{R}^\infty).
\]

由于\(\hat{R}^\infty\)是紧拓扑空间，可以应用Riesz–Markov定理，通过\(\hat{R}^\infty\)上一个定义良好的测度（\(\hat{R}^\infty\)的Borel \(\sigma\)-代数）来表示\(L_x^\infty\)。

注意可以取\(\varepsilon = t/N\)，其中\(t > 0\)为固定实数，从而得到在时间\(t\)处结束于\(\bar{x}\)的著名维纳测度

\[
L_{x(\cdot,t)}^\infty(f) = \int_{\hat{R}^\infty} d_{x(\cdot,t)}^{\text{Wiener}} \mu[\hat{g}(\sigma)] f[g(\sigma)] \quad (7.41)
\]

其中\(g(\sigma) \in \hat{R}^\infty\)与\(\hat{R}\)上所有实函数的集合（"紧化"的维纳路径轨迹）相识别，定义域为\(\sigma \in [0, t]\)。

值得注意的是，在eq. (7.39)中，所有"时间参数"都取相同的值\(t = \varepsilon\)。

在eq. (7.39)上，在一般（不同）时间步长下证明维纳测度\(d_{x(\cdot,t)}\mu[g(\sigma)]\)的存在性和唯一性是一个开放问题。

还值得注意的是，根据Riesz–Markov定理的假设([7])，\(f \in C_c(R^\infty, R)\)。

此时，有人认为上述构造的维纳测度在紧路径空间上的唯一"拉回"到完整\(R\)路径。具体来说，对于\(F \in C_c(C(R, R), R)\)和\(x \in R\)

\[
L_{x(\cdot)}^\infty(F) = \int d_{x(\cdot,t)}^{\text{Wiener}} \mu(X(\sigma)) F(X(\sigma)). \quad (7.42)
\]

上述构造可以直接推广到\(R^D\)（\(D > 1\)）。

因此，我们有以下定理（费曼–维纳–卡克）：设\((-\Delta)\)为作用于\(C_c^\infty(R^D)\)上的通常拉普拉斯算子的基本自伴扩展。

我们有公式(7.7)，对于\(F \in C_c(R^D)\)，在\(C_c(R^D)\)的拓扑意义下

\[
(e^{-\frac{1}{2}\Delta F})(x) = \int (d_{(x,t)}^{\text{Wiener}} \mu(X(\sigma)) F(X(t)). \quad (7.43)
\]

对于一般\(F \in L^2(R^D)\)，eq. (7.43)通过（唯一）扩展得到，因为\(((C_c(R^D))^{L^2(R^D)} = L^2(R^D))\)。





需要注意的是，由于热核 eq. (7.38) 的 \(C^\infty\)-正则化性质，函数积分表示 eq. (7.43) 在 \(L^2(R^D)\) 意义下对于 \(F(w) = \delta^{(D)}(w-y)\) 仍然正确，从而导出了热核的形式布朗桥路径积分测度表示

\(\langle x|e^{-\frac{T}{2}\hat{F}}|y\rangle \equiv \int_{X(0)=y}^{X(T)=y} d^{\text{Wiener}}\mu(X(\sigma))F(X(t)) \quad (7.44\text{-a})\)

或在上述 eq. (7.44-a) 对于 \(L^2(R^D)\) 中的 \(f\) 和 \(g\) 的正确数学意义下

\(\int_{R^D} f(x)\langle x|e^{-\frac{T}{2}\hat{F}}|y\rangle g(y) = \int_{X(0)=y}^{X(T)=y} d^{\text{Wiener}}\mu(X(\sigma))(f(X(T))\bar{g}(X(0))). \quad (7.44\text{-b})\)

## 7.5 几何动力学路径积分

有时，在欧几里得量子场论的计算目的中，为布朗桥维纳路径积分 eqs. (7.44-a)-(7.44-b) 赋予广义意义似乎是有用的，现在称为几何动力学传播子，它连接一个经典观测场构型 \(\phi(x,t_1) = \beta_{in}(x)\) 到另一个最终构型 \(\phi(x,t_2) = \beta_{out}(x)\)，其中 \(t_2 > t_1\)。

让我们为实标量场 \(\phi(x,t)\) 的自由情况制定问题，具有经典作用和在 \(D\) 维时空圆柱流形传播 \(D = \Omega \times [t_1, t_2]\) 上的狄利克雷边界条件，其中 \(A\) 表示 \(\Omega\) 上的可逆正定自伴椭圆算子

\(S[D] = \int_D \frac{1}{2} \left( \beta \left( -\frac{\partial^2}{\partial t^2} + A \right) \beta \right)(x,t)d^{D-1}xdt. \quad (7.45)\)

人们希望为欧几里得费曼-惠勒路径积分赋予严格的数学意义

\(G[(\beta_{in}(x), t_1); (\beta_{out}(x), t_2)] = \int_{\beta(y,t_1)=\beta_{in}(x)}^{\beta(x,t_2)=\beta_{out}(x)} D^\Gamma[\beta(x,t)] \exp\{-S[D]\}. \quad (7.46)\)

为 eq. (7.46) 赋予数学意义的最常用方法是使用 $A$ 的谱定理 ($A\varphi_\mu = \lambda_\mu \varphi_\mu$) 并将 eq. (7.46) 视为布朗桥维纳测度 eq. (7.44-a) 的（可数）无穷积，并在假设进入结果场路径积分测度支撑的所有场构型均为如下形式下

\[
\beta(x,t) = \sum_{\mu=0}^{\infty} C_{\mu}(t)\phi_{\mu}(s) \in C([t_1, t_2], L^2(\Omega)). \quad (7.47)
\]

我们因此将 eq. (7.46) 定义为

\[
G([\beta_{in}(x), t_1], [\beta_{out}(x), t_2]) = \prod_{n=0}^{\infty} \left[ \int_{X(t_1)=\beta_n^{in}}^{X(t_n)=\beta_n^{out}} d^{\text{Wiener}}\mu(X_n(\sigma)) \times \exp \left( -\frac{1}{2} \int_{t_1}^{t_2} (\lambda_n)^2 (X_n(\sigma))^2 \right) \right]. \quad (7.48)
\]

这里

\[
\beta^{in}(x) = \sum_{n=0}^{\infty} \beta_n^{in} \varphi_n(x) \quad (7.49\text{-a})
\]

\[
\beta^{out}(x) = \sum_{n=0}^{\infty} \beta_n^{out} \varphi_n(x). \quad (7.49\text{-b})
\]

让我们注意到，维纳-谐振子测度的可数无穷积在乘积测度空间 $\prod_{n=0}^{\infty} C([t_1, t_2], R)_n$ 上仍然是行为良好的 $\sigma$-测度。请注意，如果使用如第 3 节中那样的实线紧化，则测度空间将为紧空间 $\prod_{n=0}^{\infty} C([t_1, t_2], R)_n$。

在存在外源 $f(t,x) \in C([0, T], L^2(\Omega))$ 时，对于维纳-谐振子路径测度，有通常的费曼闭式表达式，用费曼-维纳记号表示 ([7])

\[
G([\beta^{in}(x), 0); (\beta^{out}(x), T), [j(x, t)]]
= \prod_{n=0}^{\infty} \int_{X_n(0)=\beta_n^{in}}^{X_n(T)=\beta_n^{out}} \left\{ D^F[X_n(\sigma)]\exp \left[ -\frac{1}{2} \int_0^T \left( X_n \left( -\frac{d^2}{d\sigma^2} + \Lambda_n^2 \right) X_n \right)(\sigma) \right] \right\}
\times \exp \left( \int_0^T d\sigma j_n(\sigma) X_n(\sigma) \right)
= \prod_{n=0}^{\infty} \left\{ \sqrt{\frac{\lambda_n}{\sinh(\lambda_n T)}} \right.
\times \exp \left\{ -\frac{\lambda_n}{2\sinh(\lambda_n T)} [(\beta_n^{out})^2 + (\beta_n^{in})^2 \cosh(\lambda_n T) - 2\beta_n^{out} \beta_n^{in}] \right.
\left. - \frac{2\beta_n^{out}}{\lambda_n} \int_0^T d\sigma j_n(\sigma) \sinh(\lambda_n \sigma) \right.
\left. - \frac{2\beta_n^{in}}{\lambda_n} \int_0^T d\sigma j_n(\sigma) \sinh(\lambda_n (T - \sigma)) \right.
\left. - \frac{2}{(\lambda_n)^2} \int_0^T d\sigma \int_0^T d\sigma' j_n(\sigma) j_n(\sigma') \sinh(\lambda_n (T - \sigma)) \right.
\left. \times \sinh(\lambda_n (\sigma')) \right\}
\quad (7.50)
\]

对 eq. (7.46) 的另一种更具吸引力的处方，尤其在弦理论 ([7]) 中有用，是假设几何动力学传播的样本空间由场构型组成，这些场构型是对（固定）经典场构型的随机扰动，如参考文献 [7] 中 §5.3、eqs. (7.41)-(7.47) 所阐述。然而，这种方法似乎不是正则不变的，因为理论中的所有对象都依赖于所选背景场构型，即所选经典场构型，也就是说，对于不同的背景场构型，可能会得到不同的路径积分。

## 7.6 附录 A

让我们回顾由 \( L^2_{loc}(R^D) \) 径向函数 \( f(r) \) 定义的 Tempered distribution \( T_f \) 的以下积分形式的傅里叶变换

\(\mathcal{F}(T_f(r)) = T_{\hat{F}(k)}\) (A-1)

与

\(\hat{F}(k) = (2\pi)^{D/2} \left( \int_0^\infty \frac{f(r)r^{D-1} J_{\frac{D-2}{2}}(kr) dr}{(kr)^{\frac{D-2}{2}}} \right)\) (A-2)

使用我们为复数 \(\mu\) 和 \(\nu\) 以及 \( a > 0 \) 提出的分布公式

\(\int_0^\infty x^\mu J_\nu(ax) dx = 2^\mu a^{-\nu-1} \frac{\Gamma(\frac{1}{2} + \frac{\nu}{2} + \frac{\mu}{2})}{\Gamma(\frac{1}{2} + \frac{\nu}{2} - \frac{\mu}{2})}\) (A-3)

在 \( S'(R^D) \) 意义下，对于 \(\alpha \in \mathbb{C}\)，得到结果

\(\mathcal{F} \left[ T_{\frac{\Gamma(\alpha)}{\pi^{D/2}} 2^{D(1-\alpha)} r^{2(\alpha-1)}} \right] = T_{k^{-2\alpha}}\) (A-4)

完整的分布意义如下给出，对于 \( f(x) \in S(R^D) \)，其中 \(\hat{f}(k) = \mathcal{F}[f(x)]\)

\( T_{|x|^{-2\alpha}} = T_{k^{-2\alpha}} (\hat{f}(k)) \) (A-5)

为了完整起见，让我们在 \( S'(R^2) \) 意义下评估下面的傅里叶变换

\( G_\alpha(x, y, m^2) = \left( \frac{1}{\sqrt{2\pi}} \right)^2 \left( \int_{R^2} d^2k e^{ik(x-y)} \frac{1}{(k^2 + m^2)^\alpha} \right) \ = \frac{1}{2\pi} \left( \int_0^\infty dk \frac{k}{(k^2 + m^2)^\alpha} \overbrace{J_0(kr) + J_0(-kr)}^{2J_0(kr)} \right) \ = \frac{1}{2\pi} r^{2(\alpha-1)} \times \left( \int_0^\infty dp \frac{p J_0(p)}{(p^2 + m^2 r^2)^\alpha} \right) \ = \frac{(mr)^{1-\alpha}}{2^{2-\alpha} \Gamma(\alpha)} K_{1-\alpha}(mr)\) (A-6)

其中我们使用了复参数 \(\mu\) 和 \(\nu\) 以及 \( a, b \ge 0 \) 的分布意义积分关系：

\(\int_0^\infty \frac{J_\nu(ax) x^{\mu+1} dx}{(x^2 + b^2)^{\nu+1}} = \frac{a^{\mu-\nu} b^\mu K_{\mu-\nu}(ab)}{2^\mu \Gamma(\mu+1)}\) (A-7)

为了完整起见，可以使用上述公式来处理 \( S'(R^D) \) 分布 \( (-\Delta)^{-\alpha} \) 的积分核。即

\( (-\Delta)^{-\alpha}(x,y) = \frac{\Gamma(\frac{D}{2} - \alpha)}{\Gamma(\alpha) 2^{2\alpha} \pi^{D/2} (x-y)^{D-2\alpha}}\) (A-8)

## 7.7 附录 B

定理。设 $A$ 为 $L^2(\Omega)$ 上的正定迹类算子，具有谱分解 $A\varphi_n = \lambda_n \varphi_n$，使得对于 $p > 0$ 有 $\sum_{n=0}^\infty \lambda_n^{2p} = +\infty$。还设 $d_A\mu(\varphi)$ 表示通过 Minlos-Bochner 定理应用于双线性源函数 $Z(j) = \exp\{-\frac{1}{2}(j, A_j)_{L^2(\Omega)}\}$ 而与 $A$ 关联的柱测度。

设 $H_p = \{f \in L^2(\Omega) \mid f = \sum c_n \varphi_n \text{ with } \sum_{n=0}^\infty c_n^2 n^{2p} < \infty\}$ 为 $L^2(\Omega)$ 的 "Sobolev" 序列可测子集。那么对于任何 $p > 0\)，我们有

\(\mu(H_p) = 0.\)

粗略地说，这个结果意味着在路径概率空间 $(L^2(\Omega), d_A\mu(\varphi))$ 上，$C^\infty(\Omega)$-光滑路径积分场样本构型构成一个零测度集。证明 ([6])。

使用子集 $H_p$ 的特征函数的以下表示

\(\chi_{H_p}(\varphi) = \lim_{\alpha \to 0} \left\{ \exp \left[ -\frac{\alpha}{2} \sum_{n=0}^\infty c_n^2 n^{2p} \right] \right\},\) (B-1)

我们有恒等式（\(\varphi \in L^2(\Omega); \varphi \stackrel{L^2}{=} \sum_{n=0}^\infty c_n \varphi_n\)）

\(\mu(H_p) = \lim_{\alpha \to 0} \int_{R^N} dj_1 \dots dj_N \times \left( \int d_A\mu(\varphi) \exp \left( i \sum_{n=0}^N j_n c_n \right) \right) \times \exp \left( -\frac{1}{2\alpha} \sum_{n=0}^\infty \frac{j_n^2}{n^{2p}} \right) \times \left[ \prod_{\mu=1}^N (2\pi \alpha N^{2p})^{-\frac{1}{2}} \right]\) (B-2)

对 eq. (B-2) 右侧柱路径积分进行直接评估，得到以下结果

\(\int d_A\mu(\varphi) \exp \left( i \sum_{n=0}^\infty j_n c_n \right) = (2\pi)^{N/2} \exp \left\{ -\frac{1}{2} \sum_{n=0}^\infty \frac{j_n^2}{\lambda_n} \right\}.\) (B-3)





因此，我们关于“索博列夫空间”\( H_p \)的度量得出了最终结果

\[
\begin{aligned} 
\mu(H_p) &= \lim_{\alpha \to 0} \lim_{N \to \infty} \left\{ (2\pi N/2) \left( \prod_{\mu=1}^N (2\pi \alpha \mu^{2p})^{-\frac{1}{2}} \right) \right. \ &\quad \times \left. \left( \prod_{n=1}^N \left( \lambda_n + \frac{1}{\alpha n^{2p}} \right)^{-\frac{1}{2}} \right) \right\} \ &\le \lim_{\alpha \to 0} \left\{ \lim_{N \to \infty} \exp \left( -\frac{1}{2} \alpha \sum_{\mu=1}^N \lambda_n n^{2p} \right) \right\} \ &= \begin{cases} 0 & \text{if } p > 0 \ 1 & \text{if } p = 0 \end{cases} \quad (\text{Milnos-Bochner Theorem}) \quad \text{(B-4)} 
\end{aligned}
\]

这里我们使用了如下直截了当的恒等式

\[
\prod_{n=1}^N \left( \frac{1}{1+\alpha_n} \right)^{1/2} \le \left( \frac{1}{1+\sum_{n=1}^N \alpha_n} \right)^{1/2} \le \exp \left\{ -\frac{1}{2} \sum_{n=1}^N \alpha_n \right\}.
\]

通常可以预期 \( C^\infty(\Omega) \subset \cap_{p=0}^\infty H^p(\Omega) \)（其中 \( H^p(\Omega) \) 表示在 \( \Omega \) 上通常的功能索博列夫空间），本附录的定理表达了这样一个事实：对不足够正则化的欧几里得路径积分进行可微采样构成零度量集。并且，经典光滑场构型仅在形式鞍点（WKB）路径积分评估的领域 \( \mu \) 中有用。因此，不能用大学微积分规则来操纵路径积分被积函数。

对于路径积分采样连续性这一较不严格的条件，必须使用我们对维纳定理 eq. (7.9) 的推广。

在非高斯圆柱测度的一般情况下，应施加以下界限限制，作为合理的技术条件

\[
\sup |Z(j)| \le C \left[ \exp \left\{ -\frac{1}{2}(j, Aj) \right\} \right] \quad \text{(B-5)}
\]

其中 \( A \in \mathfrak{f}_1^+(L^2(\Omega)) \) 为某个正定迹类正算子，\( C > 0 \)，以便获得我们定理——附录B的有效性。

## 7.8 附录 C

在这个有些教学性质的附录中，我们打算提出一种形式的运算函数演算，以将圆柱傅里叶变换写成可逆运算。我们提出这些形式结果，旨在强调在希尔伯特空间中发展纯净分布理论的必要性（[7]）。

让我们考虑一个作用于可分希尔伯特空间 \(H\) 的迹类、可逆且严格正的算子 \(A^{-1}\)。

设 \(f(x) \in L^1(d\mu_H(x))\)，\(H \cap L^\infty(d\mu_H(x), H)\)。由于函数 \(\exp i\langle x, k \rangle\) 对固定且有界的 \(x \in k \in H\)，\(L^1\)-希尔伯特空间傅里叶变换定义良好

\[
\hat{F}(k) = \int_H f(x) \exp i\langle x, k \rangle d\mu_H(x). \tag{C-1}
\]

在物理学家对圆柱测度的运算记号中，\(D^F[x]\) 表示费曼形式（当 \(H\) 实现为某个 \(L^2(\Omega)\) 时）

\[
d\mu_H(x) = \stackrel{\text{def}}{+} A(x) \exp(-\frac{1}{2}\langle x, Ax \rangle_H) D^F[x] \tag{C-2}
\]

在无穷维分析或希达微积分中，为 eq. (C-1) 获得严格的数学反演公式仍是一个开放问题。然而，在更大的向量空间——即 \(H\) 的代数对偶空间 \(H^{alg}\) 中，为 eq. (C-1) 写出反演公式是完全可能的。为完整起见，让我们略述我们的这一结果。作为第一步，引入一个一参数 \(\varepsilon \in ]0, 1[\) 的辅助可逆算子族 \(\varepsilon^{-2}\mathbb{C}(\varepsilon)\) 作用于 \(\mathcal{L}_{\text{bounded}}(H, H)\)，使得 \(\mathbb{C}(0) = \mathbb{I}\)。现在让我们考虑新的（扰动）算子族 \(B(\varepsilon) = (A + \varepsilon^{-2}\mathbb{C}(\varepsilon))^{-1}\)。注意，当 \(\varepsilon\) 足够小时 \(B(\varepsilon)\) 存在，且 \(B^{-1}(\varepsilon) = A + \varepsilon^{-2}\mathbb{C}(\varepsilon)\) 虽然正定，但不属于迹类。但即使在这种情况下，也可以通过与算子 \(B^{-1}(\varepsilon)\) 相关的正定特征函泛在更广阔的空间 \(H^{alg}\) 中定义一个圆柱测度

\[
Z_B[x] = \int_{H^{alg}} d_{B(\varepsilon)}(x) \exp i\langle x, x \rangle = \exp \{-\frac{1}{2}\langle x, (B(\varepsilon))^{-1}x \rangle_H\}. \tag{C-3}
\]

让我们选择我们的有界严格正算子插值族 \(\mathbb{C}(\varepsilon)\)，使得对于 \(\varepsilon > 0\)，\(\text{det}^{-\frac{1}{2}}(\mathbb{C}(\varepsilon)) < \infty\)。现在，在未经证实的假设下，即 \(H\) 是 \(H^{alg}\) 的非零度量子集，我们为每个 \(\varepsilon > 0\) 在 \(H\) 上定义以下（连续）线性泛函

\[
I^{(\varepsilon)}(x, [\hat{F}]) = \det{}^{-\frac{1}{2}} \left( \frac{1}{\varepsilon^2} \mathbb{C}(\varepsilon) \right) \left\{ \int_{H^{alg} \cap H} \hat{F}(k) e^{-ik\langle x \rangle} d_{B(\varepsilon)}[v(k)] \right\}. \tag{C-4}
\]

现在，如果将 eq. (C-4) 代入 eq. (C-1)，并对乘积测度空间 \((H \times H^{alg}; d_A\mu \otimes d_{B(\epsilon)}\nu)\) 应用 Fubini 定理，则得到结果

\[
\begin{aligned} 
I^{(\epsilon)}(z) = & \det{}^{-\frac{1}{2}} \left( \frac{1}{\epsilon^2} \mathbb{C}(\epsilon) \right) \\ 
& \times \left\{ \int_{H^{alg}} \left[ \int_H f(z) e^{i(z,k)} d_A\mu(z) \right] e^{-i(x,k)} d_{B(\epsilon)}\nu(k) = \det{}^{-\frac{1}{2}} (\epsilon^{-2} \mathbb{C}(\epsilon)) \right. \\ 
& \times \left\{ \int_{H^{alg}} \int_H f(z) e^{i(z-x,k)} (d_A\mu(z) d_{B(\epsilon)}\nu(k)) \right\} \\ 
& = \det{}^{-\frac{1}{2}} (\epsilon^{-2} \mathbb{C}(\epsilon)) \times \left\{ \int_H f(z) Z_{B(\epsilon)}(z-x) d_A\mu(z) \right\} \\ 
& = \int_H f(z) e^{-\frac{1}{2}(z-x, A(z-x))_H} \\ 
& \times \left[ \det{}^{-\frac{1}{2}} (\epsilon^{-2} \mathbb{C}(\epsilon)) \exp \left( - \frac{1}{2\epsilon^2} (z-x, \mathbb{C}(\epsilon)(z-x)) \right|_H \right] d_A\mu(z). 
\end{aligned}
\]

此时，我们从希达微积分中采用希尔伯特空间上狄拉克三角函泛的形式定义

\[
\begin{aligned} 
\lim_{\epsilon \to 0^+} \det{}^{-\frac{1}{2}} (\epsilon^{-2} \mathbb{C}) \exp \left[ - \frac{1}{2\epsilon^2} ((z-x), \mathbb{C}(\epsilon)[z-x])|_H \right] \\ 
= \delta_H^{(P)}(z-x) \quad \text{on } S'(H). 
\end{aligned}
\]

因此，人们得到运算结果

\[
\begin{aligned} 
I(x) := \lim_{\epsilon \to 0^+} I^{(\epsilon)}(x) \\ 
= \int_H f(x) \exp \left( - \frac{1}{2} (z-x, A(z-x))_H \right) \\ 
\times \delta_H^{(P)}(z-x) d_A\mu(z) \\ 
:= f(x) e^{-\frac{1}{2} \bullet (A,x)} \stackrel{+}{+} d_A(A). 
\end{aligned}
\]

因此，我们得到了可分希尔伯特空间中傅里叶变换的运算公式。

如果有人拥有通常的圆柱希尔伯特空间变换

\[
\hat{F}(k) := \int_H f(x) \exp(i(x,k)_H) d_A\mu(x)
\]

那么形式上，在 \(H\) 的代数对偶上就有“反演”公式

\[
f(x) = e^{+\frac{i}{2}(x,Ax)} \det(A)^{-\frac{1}{2}} \times \lim_{\epsilon > 0} \int I(\epsilon)(\vec{x}, [\vec{F}]) \quad \text{(C-9)}
\]

无论如何，在数学物理方法中，对 Tempered Schwartz 分布使用数学严格的无穷维傅里叶变换的必要性尚未完全显现。然而，鉴于本文所呈现的结果，进行此类努力的时机可能正在临近（[7]）。

## 致谢

感谢亚利桑那大学数学系 D. Pickrell 教授关于黎曼面上 \( P(\phi)_2 \) 场理论的讨论（ref[8]）。

## 7.9 参考文献

- [1] J. Glimm and A. Jaffe, Quantum Physics, Springer, New York, NY, USA, 2nd edition, 1987. - B. Simon, The \( P(\phi)_2 \) Euclidean (Quantum) Field Theory, Princeton University Press, Princeton, NJ, USA, 1974.
- [2] Luiz C.L. Botelho, Some Comments on Rigorous Finite-Volume Euclidean Quantum Field Path Integrals in the Analytical Regularization Scheme – Hindawi Publishing Corporation, Advances in Mathematical Physics, vol 2011, Article ID 257916, DOI: 10.1155/2011/257916.
- [3] Luiz C.L. Botelho, "A simple renormalization scheme in random surface theory", Modern Physics Letters B, vol 13, No. 6-7, pp. 203-207, 1999.
- [4] Green, M.R., Schwarz, J.L., Witten, E., Superstring Theory, Cambridge Monographs on Mathematical Physics, vol 182, CUP, Cambridge (1996).
- [5] B. Klaiber, in Lectures in Theoretical Physics: Quantum Theory and Statistical Theory, edited by A. O. Barut. Gordon and Breach, New York, 1960, vol XA, pp. 141-176.
- [6] Luiz C.L. Botelho, A note on Feynman-Kac path integral representations for scalar wave motions, Random Operators and Stochastic Equations (print), v. 21, pp. 271–292, (2013).





- Luiz C.L. Botelho, \( R^p \) 和希尔伯特空间中的半线性扩散：一项费曼-维纳路径积分研究, Random Oper. Stoch. Equ. 19 (2011), 第 4 期, 页码 361–386, DOI 10.1515/Rose-2011.020.
- Luiz C.L. Botelho, 波方程的一种积分方法及其在波物理中的一些应用, Random Oper. Stoch. Equ. 18 (2010), 第 4 期, 301-325.
- Luiz C.L. Botelho, 非线性扩散与波阻尼传播：弱解与统计湍流行为, Journal of Advanced Mathematics and Applications, 第 3 卷, 1–11, (2014).
- [7] Luiz C.L. Botelho, 数学物理应用微分方程讲义, World Scientific, (2008), 新加坡 ISBN: 10981-281-457-4.
- [8] Pickrell, Doug, \( P(\phi)_2 \) 量子场理论与塞加尔公理. Commun. Math. Phys. 280, 403-425, (2008).
- [9] Luiz C.L. Botelho, 一类非线性克莱恩-戈登波传播的严格遍历定理, Random Oper. Stoch. Equ. (2015 年 3 月), 第 23 卷, 第 1 期 DOI:10.1515/rose-2014-0029.

# 关于解析正则化方案中严格有限体欧几里得量子场路径积分的一些评论

通过系统地利用 \(R^\infty\) 上圆柱测度支集的 Minlos 定理，我们在由有限体拉普拉斯算子的广义幂定义的高斯自由测度下，产生了若干相互作用欧几里得量子场的数学严格有限体欧几里得路径积分。

## 8.1 引言

自 R.P. 费曼关于通过在函数无穷维空间上进行解析时间延拓积分来表示薛定谔方程初值问题解的结果以来，量子系统的欧几里得函数积分表示已成为分析量子现象和随机系统的数学-运算框架，正如理论物理前几十年研究所示（[1]-[3]）。

欧几里得函数积分数学理论中最重要的未解问题之一，涉及通过有限维近似（而非始终使用的（面向计算机的）时空格点近似）来实现这些无穷维积分的可靠数学近似（参见 [2]、[3] - 第 9 章）。为解决上述问题的第一步，需要在数学上刻画这些函数积分所定义的函数域。

本文旨在通过拓扑向量空间上的 Bochner-Martin-Kolmogorov 定理（[4]、[5] - 定理 4.35），将欧几里得量子场理论表述为函数傅里叶变换，并利用著名的 Minlos 定理（[5] - 定理 4.312 和 [6] - 第 2 部分，详见附录 A）来严格定义和分析函数积分。

因此，我们通过解析正则化方案（[12]），对在一般有限体时空 \(\Omega \subset R^\nu\) (\(\nu = 2, 4, ...$) 中严格定义无穷维量子场路径积分这一难题进行了研究。

## 8.2 解析正则化方案中的一些严格有限体量子场路径积分

因此，让我们首先考虑在 \(L^2(R^2)$ 上由有限体、红外正则化的 \(\alpha\)-幂拉普拉斯算子定义的高斯测度，该算子作为 \(L^2(R^N)$ 上的算子二次型作用（\(j(x) \in L^2(R^N)$））（参见附录 B）

\(Z^{(0)}_{\alpha, \varepsilon_{IR}}[j] = \exp \left\{ -\frac{1}{2} \langle j, (\chi_\Omega((-\Delta)^{-\alpha} + \varepsilon_{IR}^2 I_R)^{-1} \chi_\Omega j) \rangle_{L^2(R^2)} \right\} \equiv \int_{L^2(R^2)} d_{\alpha, \varepsilon_{IR}, \mu}^{(0)}[\varphi] \exp \left( i \langle j, \varphi \rangle_{L^2(R^2)} \right) \quad (8.1-a)\)

这里 \(\chi_\Omega\) 表示由紧区域 \(\Omega \subset R^2\) 的特征函数 \(\chi_\Omega(\alpha)\) 定义的乘法算子，\(\varepsilon_{IR} > 0\) 为相关的红外截断。

值得读者注意的是，由于 Eq. (8.1-a) 中引入的红外正则化，根据附录 A 的 Minlos 定理，高斯测度（[4]、[6]）的定义域由 \(R^2\) 上的可平方积函数空间给出，因为当 \(\alpha > 1\) 时，该算子在 \(L^2(R^2)\) 上定义了一个迹类算子，即

\(Tr_{\ell^2(L^2(R^2))}(\chi_\Omega((-\Delta)^\alpha + \varepsilon_{IR}^2 I_R)\chi_\Omega) = \text{vol}(\Omega) \times \int \frac{d^2p}{|p|^{2\alpha} + \varepsilon_{IR}^2} < \infty \quad (8.1-b)\)

这是我们分析中唯一需要考虑红外截断的点。基于上述说明，我们可以分析我们提出的以下相互作用模型中的紫外重整化方案，该模型由相互作用 \(g_{bare} V(\varphi(x))\) 定义，其中 \(V(x)\) 是一个可积且本质有界可测实函数的傅里叶变换\(^1\)。注意，\(V(x)\) 因此是在无穷远处消失的连续实函数。

让我们展示，通过定义一个紫外重整化耦合常数（内置有限体 \(\alpha\) 截断）。

$$g_{\text{bare}}(\alpha) = \frac{g_{\text{ren}}}{(1-\alpha)^{1/2}} \left( 2^{-\alpha} \pi^{-\frac{1}{4}} \right) \quad (8.2)$$

可以证明相互作用函数

$$\exp \left\{ -g_{\text{bare}}(\alpha) \int_\Omega d^2x V(\varphi(x)) \right\} \quad (8.3)$$

是在 $L^1(L^2(R^2), d_{\alpha,\varepsilon;IR}^{(0)}\mu[\varphi])$ 上的可积函数，并在 \(\alpha \to 1\) 的极限下导出一个定义良好的紫外函数积分。

证明基于以下估计。

由于几乎处处我们有逐点极限

$$\exp \left\{ -g_{\text{bare}}(\alpha) \int d^2x V(\varphi(x)) \right\}$$
$$\lim_{N \to \infty} \left\{ \sum_{n=0}^N \frac{(-1)^n (g_{\text{bare}}(\alpha))^n}{n!} \int_{[-A, \Lambda]} dk_1 \cdots dk_n \tilde{V}(k_1) \cdots \tilde{V}(k_n) \right.$$
$$\left. \times \int_\Omega dx_1 \cdots dx_n e^{ik_1 y(x_1)} \cdots e^{ik_n y(x_n)} \right\} \quad (8.4)$$

我们有以下上界估计成立

$$\left| Z_{\varepsilon;IR}^\alpha[g_{\text{bare}}] \right| \le \sum_{n=0}^\infty \frac{(-1)^n (g_{\text{bare}}(\alpha))^n}{n!} \int_R dk_1 \cdots dk_n \tilde{V}(k_1) \cdots \tilde{V}(k_n)$$
$$\int_\Omega dx_1 \cdots dx_n \int d_{\alpha,\varepsilon;IR}^{(0)}\mu[\varphi] \left| e^{i \sum_{l=1}^n k_l \varphi(x_l)} \right| \quad (8.5\text{-a})$$

与

$$Z_{\varepsilon;IR}^\alpha[g_{\text{bare}}] = \int d_{\alpha,\varepsilon;IR}^{(0)}\mu[\varphi] \exp \left\{ -g_{\text{bare}}(\alpha) \int_\Omega d^2x V(\varphi(x)) \right\} \quad (8.5\text{-b})$$

$^1$ 同样可以考虑形式为 $V_{n,p}(x) = \text{minimum of } (\langle \varphi(x) \rangle^n, p) \text{ with } p \text{ and } n \text{ positive integers}$ 的多项式相互作用。注意，根据假设，$\tilde{V}(k) \in L^1(R) \cap L^\infty(R)$。

$$\left| \int_\Omega \left[ \int e^{ik_p \varphi(x)} \cdot \tilde{V}(k) dk \right] d^2x \right| \le \text{vol}(\Omega) ||\tilde{V}||_{L^1} < \infty$$

因此，在分别实现 $d^2k_i$ 和 $d_{\alpha,\varepsilon;IR}^{(0)}\mu[\varphi]$ 积分后，我们得到更合适的形式$^2$

$\left| Z_{\varepsilon_{IR}=0}^{\alpha}[g_{bare}] \right| \le \sum_{n=0}^{\infty} \frac{(g_{bare}(\alpha))^n}{n!} \left( \| \tilde{V} \|_{L^\infty(R)} \right)^n \left| \int_{R^2} dx_1 \dots dx_n \det^{-\frac{1}{2}} \left[ G_{\alpha}^{(N)}(x_i, x_j) \right]_{1 \le i \le j \le N}^{1 \le i \le j \le N} \right|$ (8.6)

这里 $[G_{\alpha}^{(N)}(x_i, x_j)]_{1 \le i \le j \le N}^{1 \le i \le j \le N}$ 表示一个 $N \times N$ 对称矩阵，其 $(i,j)$ 项由 \(\alpha\)-拉普拉斯算子的正格林函数给出（此处不含红外截断）。

$G_{\alpha}(x_i, x_j) = |x_i - x_j|^{2(\alpha-1)} \frac{\Gamma(1-\alpha)}{\Gamma(\alpha)} \frac{1}{2\pi} 2^{2(\alpha-1)}$ (8.7)

此时，我们提请读者注意，我们有关于 \(\alpha \to 1\) 和 \(\alpha < 1\) 的渐近行为公式（参见参考文献 [12] - 附录 A）。

$\left\{ \lim_{\alpha \to 1 \atop \alpha > 1} \det^{-\frac{1}{2}} [G_{\alpha}^{(N)}(x_i, x_j)] \right\} \sim e^{N^{tr}\alpha} \times (\pi^{\frac{1}{4}} \cdot 2^{N\alpha}) \times (1-\alpha)^N \left( \frac{(+1)}{(-1)^N(N-1)!} \right)$ (8.8)

将 eq. (8.8) 代入 eq. (8.6) 并考虑非线性 $V(k)$ 的紧支集假设后，对于任何 $g_{ren} > 0$ 的值，在没有有限体截断的情况下得到了有界估计，并为该模型中以重整化耦合常数表示的扰动级数收敛性提供了证明

$\lim_{\alpha \to 1} \left| Z_{\varepsilon_{IR}=0}^{\alpha}[g_{bare}(\alpha)] \right| \le \sum_{n=0}^{\infty} \frac{(\| \tilde{V} \|_{L^\infty(R)})^n}{n!} \left( \frac{g_{ren}}{n!} \right)^n \times (1-\alpha)^{n^2/2 \times ((\text{vol}(\Omega))^{\frac{1}{4}})} \le \exp(g_{ren}) \| V \|_{L^\infty(R)}(\text{vol}(\Omega)) < \infty$ (8.9)

另一个重要的严格定义的函数积分是考虑欧几里得时空上的以下 \(\alpha\)-幂克莱恩-戈登算子

$\mathcal{L}_{\Omega}^{-1} = \left( \frac{\lambda_{\Omega}(2\pi)^{n/2}}{\text{vol}(\Omega)} \right) [(-\Delta)^{\alpha} + m^2]^{-1} \times \left( \frac{\lambda_{\Omega}(2\pi)^{n/2}}{\text{vol}(\Omega)} \right)$ (8.10)

$^2$注意：$\int_{\Omega} d^2x_1 \dots d^2x_n e^{-\frac{1}{2} \sum_{i,j} k_i k_j G_{\alpha}(x_i, x_j)} \le \int_{R^2} d^2x_1 \dots d^2x_n e^{-\frac{1}{2} \sum_{i,j} k_i k_j G_{\alpha}(x_i, x_j)}$



与 \( m^2 \) 为正的“质量”参数。

请注意，\( \mathcal{L}^{-1} \) 是 \( L^2(R^d) \) 上的迹类算子，当且仅当下列结果成立时

\( T_{L^2(R^d)}(\mathcal{L}^{-1}) = \int d^d k \frac{1}{k^{2\alpha} + m^2} = \tilde{C}(\nu) m^{(\frac{d}{2} - 2)} \times \left\{ \frac{\pi}{2\alpha} \csc \frac{\nu \pi}{2\alpha} \right\} < \infty \) (8.11)

即当

\( \alpha > \frac{d}{2} \) (8.12)

在这种情况下，让我们考虑泛函定义域为 \( L^2(R^d) \) 的双重泛函积分

\( Z[j, k] = \int d_G^{(0)}[\beta[v(x)]] \times \int d_{\mathcal{L}_0}^{(0)} \mu[\varphi] \times \exp \left\{ i \int d^d x (j(x) \varphi(x) + k(x) v(x)) \right\} \) (8.13)

其中，场 \( V(x) \) 上的高斯泛函积分具有一个由正定核 \( g(|x - y|) \) 的 \( \hat{f}_1 \)-积分算子定义的高斯生成泛函，即

\( Z^{(0)}[k] = \int d_G^{(0)}[\beta[v(x)]] \exp \left\{ i \int d^d x k(x) v(x) \right\} = \exp \left\{ - \frac{1}{2} \int_{\Omega} d^d x \int_{\Omega} d^d y (k(x) g(|x - y|) k(y)) \right\} \) (8.14)

通过简单直接地应用 Fubini-Tonelli 定理对等式 (8.13) 中积分顺序进行交换，得到了有效的类 \( \lambda \varphi^4 \) 的良定义泛函积分表示

\( Z_{eff}[j] = \int d_{\mathcal{L}_0}^{(0)} \mu[\varphi] [\varphi(x)] \exp \left\{ - \frac{1}{2} \int_{\Omega} d^d x d^d y |\varphi(x)|^2 g(|x - y|) |\varphi(y)|^2 \right\} \times \exp \left\{ i \int_{\Omega} d^d x j(x) \varphi(x) \right\} \) (8.15)

请注意，如果从一开始就引入一个依赖于参数 \( \alpha \) 的裸质量参数 \( m_{bare}^2 \)，且始终满足等式 (8.11)，则应再次得到作为 \( L^2(R^d) \) 上良定义度量的等式 (8.15)。当然，等式 (8.10) 上通常的纯拉普拉斯极限 \(\alpha \to 1\) 将需要对该质量参数进行重整化（\(\lim_{\alpha \to 1} m_{bare}^\alpha(\alpha) = +\infty\)），这与以往研究中所做的一样。

让我们继续我们的示例，再次展示精确确定泛函积分定义域的泛函-分布结构的有用性，以便严格构造这些路径积分，而无需复杂的格点极限过程 ([2])。

让我们考虑一个一般的 \(R^d\) 高斯度量，它由 \(S(R^d)\) 上的生成泛函定义，该生成泛函由作用于 \(S(R^d)\) 上的拉普拉斯算子 \(-\Delta\) 的 \(\alpha\)-次幂定义，并带有如等式 (8.1-a) 中考虑的小红外正则化质量参数 \(\mu^2\)

```
\(Z_{(0)}[j] = \exp \left\{ -\frac{1}{2} \langle j, ((-\Delta)^\alpha + \mu_0^2)^{-1} j \rangle_{L^2(R^d)} \right\}\)
\(= \int_{E^{d \times N}(S(R^d))} d_\alpha^0[\mu] \varphi[j] \exp(i\varphi(j))\)
(8.16)
```

\((-\Delta)^\alpha + \mu_0^2\) 的 \(\alpha\)-次幂的格林函数在动量空间中的显式表达式由以下给出

```
\(((-\Delta)^\alpha + \mu_0^2)^{-1}(x - y) = \int \frac{d^d k}{(2\pi)^d} e^{ik(x-y)} \left( \frac{1}{k^{2\alpha} + \mu_0^2} \right)\)
(8.17)
```

这里 \(\bar{C}(\nu)\) 是一个依赖于 \(\nu\) 的（对 \(\nu\) 取值而言是有限的！）归一化因子。让我们假设存在一组可选的 \(\alpha\)-次幂值，以满足以下约束

```
\(\int_{E^{d \times N}(S(R^d))} d_\alpha^0[\mu](\varphi)[\|\varphi\|_{L^2(R^d)}]^{2j} < \infty\)
(8.18)
```

其中 \(j = 1, 2, \cdots, N\)，对于给定的固定整数 \(N\)，是我们多项式场相互作用的最高幂。或者等价地，在实现 \(\varphi\)-高斯泛函积分后，对等式 (8.16) 中待分析相互作用带有时空截断体积 \(\Omega\)

```
\(\left| \int_\Omega d^d x [(-\Delta)^\alpha + \mu_0^2]^{-1}(x, x) \right| \le |vol(\Omega)| \times \left( \int \frac{d^d k}{k^{2\alpha} + \mu_0^2} \right)^j\)
\(= \left| \left[ C_\nu(\mu_0)^{\left(\frac{d}{2} - \alpha\right)} \times \left( \frac{\pi}{2\alpha} \cos \frac{\nu \pi}{2\alpha} \right) \right]^j \right| < \infty\)
(8.19)
```

对于 \(\alpha > \frac{d}{2}\)，根据 Minlos 定理可以看出，高斯度量等式 (8.16) 的度量支撑将由 \( R'^n \) 上可测勒贝格函数的交集 Banach 空间给出，而不是之前的 \( E^{alg}(S(R'^n)) \) ([4]-[6])。

\(\mathcal{L}_{2N}(R'^n) = \bigcap_{j=1}^N (L^2(R'^n))\) (8.20)

在这种情况下，可以得到有限体积 \( P(\varphi)_2 \) 相互作用

\(\exp \left\{ - \sum_{j=1}^N \lambda_{2j} \int_{\Omega} (\varphi^2(x))^j dx \right\} \le 1\) (8.21)

在数学上，它作为可测函数的通常点积是良定义的，且对于正耦合常数值 \( \lambda_{2j} \ge 0 \)。因此，我们在 \( L^1(\mathcal{L}_{2N}(R'^n); d_\alpha^{(0)} \mu[\varphi]) \) 上有一个可测泛函（因为它被函数 1 所界定）。因此，在数学上考虑完整空间 \( R'^n \) 上的良定义路径积分是有意义的，其中幂 \( \alpha \) 的值满足约束等式 (8.17)。

\( Z[j] = \int_{\mathcal{L}_{2N}(R'^n)} d_\alpha^{(0)} \mu[\varphi] \exp \left\{ - \sum_{j=1}^N \lambda_{2j} \int_{\Omega} \varphi^{2j}(x) dx \right\} \times \exp(i \int_{R'^n} j(x)\varphi(x)) \) (8.22)

最后，让我们考虑在紧致时空 \( \Omega \subset R'^n \) 中的相互作用场理论，它由拉普拉斯算子的整数偶次幂 \( 2n \) 定义，并以狄里克莱边界条件作为自由高斯动能作用，即

\( Z^{(0)}[j] = \exp \left\{ -\frac{1}{2} \langle j, (-\Delta)^{-2n} j \rangle_{L^2(\Omega)} \right\} \\
= \int_{W_2^n(\Omega)} d_{(2)}^{(0)} \mu[\varphi] \exp(i \langle j, \varphi \rangle_{L^2(\Omega)}) \) (8.23)

这里 \( \varphi \in W_2^n(\Omega) \) 是阶数为 \( n \) 的索博列夫空间，它是生成泛函 \( Z^{(0)}[j] \) 上柱形傅立叶变换度量的泛函定义域，是在 \( W_2^{-n}(\Omega) \)（\( W_2^n(\Omega) \) 的拓扑对偶）上的一个连续双线性正型式 ([4]-[6])。

通过直接应用著名的索博列夫嵌入定理，我们有，对于以下情况

\( n - k > \frac{n}{2} \) (8.24)

包括 \( k \) 为实数的情况，泛函索博列夫空间 \( W_2^k(\Omega) \) 包含在连续分数可微函数空间 \( C^k(\Omega) \) 中。因此，在等式 (8.24) 的情况下，玻色子泛函积分的定义域可以进一步缩减为 \( C^k(\Omega) \)

\(\displaystyle Z^{[0]}[j] = \int_{C^k(\Omega)} d_{(2n)}^{(0)}\mu[\varphi] \exp\{i(j,\varphi)_{L^2(\Omega)}\}\) (8.25)

这是我们关于 \(n=1, k=\frac{1}{2}\) 和 \(v=1\) 情况下布朗路径维纳定理的新结果

由于等式 (8.25) 上的玻色子泛函定义域由实函数而非分布构成，我们可以直接看出任何形式的相互作用

\(\displaystyle \exp \left\{ -g \int_\Omega F(\varphi(x)) d^n x \right\}\) (8.26)

其中非线性 \(F(x)\) 表示一个下有界的实函数（\(\gamma > 0\)）

\(\displaystyle F(x) \ge -\gamma\) (8.27)

在数学上是良定义的，并且是泛函空间 \((C^k(\Omega), d_{(2n)}^{(0)} \mu[\varphi])\) 上的可积函数，通过直接应用勒贝格定理

\(\displaystyle \left| \exp \left\{ -g \int_\Omega F(\varphi(x)) d^n x \right\} \right| \le \exp\{+\gamma\}\) (8.28)

此时，我们做一个微妙的数学说明，即等式 (8.25)-等式 (8.26) 的无限体积极限非常困难，因为在这些椭圆算子的极限处失去了 Garding-Poincaré 不等式，从而也失去了非常重要的索博列夫定理。在我们的玻色子路径积分中考虑热力学极限的可能正确程序是仅对相互作用项玻色子高斯作用进行体积截断，如等式 (8.22) 中所示，然后寻求 vol(\(\Omega\)) -> \(\infty\) ([7]-[10])。

作为与等式 (8.23) 相关的最后说明，可以看到一种“鱼网”型指数生成泛函

\(\displaystyle Z^{[0]}[j] = \exp \left\{ -\frac{1}{2} \langle j, \exp\{-\alpha \Delta\} j \rangle_{L^2(\Omega)} \right\}\) (8.29)

它具有一个定义在无限可微函数空间 \(C^\infty(\Omega)\) 上的傅立叶变换泛函表示，这在物理上意味着构成该路径积分定义域的所有场配置都表现出类似纯粹良好光滑经典场配置的强行为。

作为本说明的最后重要点，我们展示了关于欧几里得时空上量子自由场的几何刻画的一个重要结果 ([10])。





首先，我们对通常的Minlos定理([4])提出了一个略有改进的版本。

定理3. 设$E$为测试函数的核空间，$d\mu$为其赋有强拓扑的拓扑对偶上的给定$\sigma$-测度。设$\langle \begin{matrix} \\ \\ \end{matrix} \rangle$为$E$中的内积，在其拓扑补全后，诱导出$\mathcal{H}_0 = (E, \langle \begin{matrix} \\ \\ \end{matrix} \rangle)$上的希尔伯特结构。

我们作如下假设：

- a) 在$\mathcal{H}_0$中存在一个连续正定泛函$Z(J)$，关联一个柱测度$d\mu$。
- b) 存在一个希尔伯特-施密特算子$T: \mathcal{H}_0 \to \mathcal{H}_0$；它可逆，使得$E \subset \text{Range}(T)$，$T^{-1}(E)$在$\mathcal{H}_0$中稠密且$T^{-1}: \mathcal{H}_0 \to \mathcal{H}_0$是连续的。

因此，测度的支撑满足如下关系

```
\(\text{support } d\mu \subseteq (T^{-1})^t(\mathcal{H}_0) \subset E^*\) (8.30)
```

在此，我们给出上述定理3的一个非平凡应用。

让我们考虑一个可微可逆算子$\mathcal{L}: S'(R^N) \to S(R^N)$，连同一个正可逆自伴椭圆算子$P: D(P) \subset L^2(R^N) \to L^2(R^N)$。设$\mathcal{H}_\alpha$为以下希尔伯特空间

```
\(H_\alpha = \overline{ \left\{ S(R^N), \left\langle P^\alpha \varphi, P^\alpha \varphi \right\rangle_{L^2(R^N)} = \left\langle \begin{matrix} \\ \\ \end{matrix}, \begin{matrix} \\ \\ \end{matrix} \right\rangle, \text{ for } \alpha \text{ a real number} \right\} }.\) (8.31)
```

可以看出，当$\alpha > 0$时，下列算子

```
\(P^{-\alpha}: L^2(R^N) \to \mathcal{H}_{+\alpha} \quad \varphi \to (P^{-\alpha}\varphi)\) (8.32)
```

```
\(P^\alpha: \mathcal{H}_{+\alpha} \to L^2(R^N) \quad \varphi \to (P^\alpha \varphi)\) (8.33)
```

是在以下子空间之间的等距变换

```
\(\overline{D(P^{-\alpha}), \langle , \rangle_{L^2})} \text{ and } H_{+\alpha}\)
```

因为

```
\(\left\langle P^{-\alpha}\varphi, P^{-\alpha}\varphi \right\rangle_{\mathcal{H}_{+\alpha}} = \left\langle P^\alpha P^{-\alpha}\varphi, P^\alpha P^{-\alpha}\varphi \right\rangle_{L^2(R^N)} = \left\langle \varphi, \varphi \right\rangle_{L^2(R^N)}\) (8.34)
```

且

```
\left\langle P^\alpha f, P^\alpha f \right\rangle_{L^2(R^N)} = \left\langle f, f \right\rangle_{H_{+ \alpha}}
```

若考虑$T$为$H_\alpha$上的给定希尔伯特-施密特算子，则复合算子$T_0 = P^\alpha T P^{-\alpha}$是定义域为$D(P^{-\alpha})$且值域为$\text{Range}(P^\alpha)$的算子。$T_0$显然是可逆算子，$S(R^N) \subset \text{Range}(T)$意味着对于任意$f \in S(R^N)$，方程$(TP^{-\alpha})(v) = f$在$D(P^{-\alpha})$中总有非零解。注意，$T^{-1}(f)$是$\text{Range}(P^{-\alpha})$上的稠密子集的条件意味着

```
\left\langle T^{-1} f, P^{-\alpha} o \right\rangle_{L^2(R^N)} = 0
```

唯一解为$f = 0$。

还假设$T^{-1} : S(R^N) \to H_\alpha$是连续映射，且双线性项$\mathcal{L}^{-1}(j)(j)$在希尔伯特空间$H_{+ \alpha} \supset S(R^N)$中是连续映射，即：若$j_n \xrightarrow{L^2} j$，则$\mathcal{L}^{-1} P^{-\alpha} j_n \xrightarrow{L^2} \mathcal{L}^{-1} P^{-\alpha} j$，其中$\{j_n\}_{n \in \mathbb{Z}}$且$j_n \in S(R^N)$。

通过直接应用Minlos定理，我们得到结果

```
Z(j) = \exp \left\{ - \frac{1}{2} [\mathcal{L}^{-1}(j)(j)] \right\} = \int_{(T^{-1})^* H_\alpha} d\mu(T) \exp(iT(j))
```

此处拓扑空间支撑由以下给出

```
(T^{-1})^* H_\alpha = \left[ (P^{-\alpha} T_0 P^\alpha)^{-1} \right]^* \left( \overline{P^\alpha(S(R^N))} \right) = [(P^\alpha)^* (T_0^{-1})^* (P^{-\alpha})^*] P^\alpha(S(R^N)) = P^\alpha T_0^{-1} (L^2(R^N))
```

在重要情形下，$\mathcal{L} = (-\Delta + m^2) : S'(R^N) \to S(R^N)$且$T_0 T_0^* = \frac{\chi \alpha (2\pi)^{N/2}}{\text{vol}(\Omega)} (-\Delta + m^2)^{2\beta} \propto \chi \in f_\beta(L^2(R^N))$，因为当$\beta > \frac{N}{4}$时，$Tr(T_0 T_0^*) = \frac{1}{2(m^2)^{\beta - \frac{N}{4}}} \frac{\Gamma(N/2 - \beta)}{\Gamma(\beta/2)} < \infty$，选择$P = (-\Delta + m^2)$，我们可以看到，$R^N$上欧氏测度场路径积分表示中测度的支撑可取为下列可测子集

```
supp \{ d_{(-\Delta + m^2)} u(\varphi) \} = (-\Delta + m^2)^{+\alpha} I_\Omega(x) (-\Delta + m^2)^{+\beta} (L^2(R^N))
```

因为对于$\alpha > -1$，$\mathcal{L}^{-1}P^{-\alpha} = (-\Delta + m^2)^{-1-\alpha}$在$L^2(R^N)$中总是有界算子。

因此，每个场构型可被视为可平方积分函数的一种"分数分布式"导数，如下面形式无限体积$\Omega \to R^N$所示。

```
\(\varphi(x) = \left[ (-\Delta + m^2)^{\frac{1}{2} + \epsilon - \frac{1}{4}} f \right](x) \quad (8.40)\)
```

其中$f(x) \in L^2(R^N)$为函数，$\epsilon > 0$为任意给定值，尽管原本所有进入路径积分的场构型都是Schwartz Tempered Distribution Spaces $S'(R^N)$的元素，这些从严格几何角度来看确实是非常"粗糙"的数学对象。

因此，我们进一步将自由大质量欧氏标量场在$S'(R^N)$上的函数域缩减为由eq. (8.30)给出的可测子集，记为$W(R^N)$

```
\(\exp \left\{ -\frac{1}{2} [(-\Delta + m^2)^{-1} j](j) \right\} = \int_{S'(R^N)} d_{(-\Delta + m^2)} \mu(\varphi) e^{i \varphi(j)}\)
\(= \int_{W(R^N) \subset S'(R^N)} d_{(-\Delta + m^2)} \tilde{\mu}(f) e^{i \left\langle f, (-\Delta + m^2)^{\frac{1}{2} + \epsilon - \frac{1}{4}} f \right\rangle_{L^2(R^N)}} \quad (8.41)\)
```

## 8.3 参考文献

- [1] B. Simon, "Functional Integration and Quantum Physics" - Academic Press, (1979).
- [2] B. Simon, "The \(P(\phi)_2\) Euclidean (Quantum) Field Theory" - Princeton Series in Physics, (1974).
- [3] J. Glimm and A. Jaffe, "Quantum Physics" - A Functional Integral Point of View Springer Verlag, (1985).
- [4] Y. Yamasaki, "Measure on Infinite Dimensional Spaces" - World Scientific Vol. 5, (1985).
- [5] Xia Dao Xing, "Measure and Integration Theory on Infinite Dimensional Space" Academic Press, (1972).
- [6] L. Schwartz, "Random Measure on Arbitrary Topological Space and Cylindrical Measures" - Tata Institute - Oxford University Press, (1973).
- [7] K. Symanzik, J. Math., Phys., 7, 510 (1966).
- [8] B. Simon, Journal of Math. Physics, vol. 12, 140 (1971).
- [9] Luiz C.L. Botelho, Phys., Rev. 33D , 1195 (1986).
- [10] E Nelson, Regular probability measures on function space; Annals of Mathematics, (2), 69, 630 - 643, (1959).
- [11] Walter Rudin, Real and Complex Analysis, second edition, Tata McGraw-Hill, Publishing Co Limited, New Delhi, (1979).
- [12] Luiz C.L. Botelho - "A Simple Renormalization Scheme in Random Surface Theory" - Modern Physics Letters, 13B, n°= 6 and 7, 203- 207, (1999).

## 8.4 附录A：关于希尔伯特空间中泛函测度支撑的一些评论

让我们进一步评论Minlos定理在希尔伯特空间中的应用。在这种情况下，有一个非常简单的证明，它在一般Banach空间$(E, || ||)$中成立。

因此，给定Banach空间$E$的代数对偶$E^{alg}$中给出一个柱测度$d^\infty \mu(x)$（[4]-[6]）。

假设函数$||x||$属于$L^1(E^{alg}, d^\infty \mu(x))$。那么该柱测度的支撑将是Banach空间$E$。

证明如下：

设$A$为向量空间$E^{alg}$的一个子集（具有点向收敛拓扑，使得$A \subset E^\circ$（即$|x| = +\infty$））（$E$总可以嵌入为$E^{alg}$的一个柱可测子集——只需使用Hamel向量基即可看出）。设集合$A_n = \{x \in E^{alg} \mid ||x|| \ge n\}$。那么我们有集合包含$A \subset \cap_{n=0}^\infty A_n$，因此其测度满足以下估计：

```
\(\mu(A) \le \liminf_n \mu(A_n)\)
\(= \liminf_n \mu\{x \in E^{alg} \mid ||x|| \ge n\}\)
\(\le \liminf_n \left\{ \frac{1}{n} \int_{E^{alg}} ||x|| d^\infty \mu(x) \right\}\)
\(= \liminf_n \frac{||x||_{L^1(E^{alg}, d^\infty \mu)}}{n} = 0.\) (A-1)
```

这引出了Minlos定理：$E^{alg}$中柱测度的支撑归约为Banach空间$E$本身。

注意，根据一般积分的Minkowski不等式，我们有$||x||^2 \in L^1(E^{alg}, d^\infty \mu(x))$。现在进行初等计算可以看出



如果 \( A^{-1} \notin \mathfrak{f}_1(\mathcal{M}) \)，当 \( E = \mathcal{M} \)，给定的希尔伯特空间，我们有

\(\int_{\mathcal{M} \cong \mathbb{R}^k} d^{\infty x} \mu(x) \cdot ||x||^2 = Tr_{\mathcal{M}}(A^{-1}) < \infty.\)

该结果为 \(\text{supp } d^{\infty x} \mu = \mathcal{M}\)（米尔诺斯定理）提供了另一个判据，当 \( E = \mathcal{M} \) 是希尔伯特空间时。

同样容易看出，如果

\(\int_{\mathcal{M}} ||x|| d^{\infty x} \mu(x) < \infty\)

那么傅里叶变换泛函

\( Z(j) = \int_{\mathcal{M}} e^{i(x, j)_{\mathcal{M}}} d^{\infty x} \mu(x) \)

在 \(\mathcal{M}\) 的范数拓扑中是连续的。

否则，如果 \( Z(j) \) 在原点 \( 0 \in \mathcal{M} \) 处不连续（不失一般性），那么存在序列 \(\{j_n\} \in \mathcal{M}\) 和 \(\delta > 0\)，使得 \(||j_n|| \to 0\) 且

\(\delta \le |Z(j_n) - 1| \le \int_{\mathcal{M}} |e^{i(x, j_n)_{\mathcal{M}}} - 1| d^{\infty x} \mu(x)\)
\(\le \int_{\mathcal{M}} (j_n, x) d^{\infty x} \mu(x)\)
\(\le ||j_n|| \left( \int_{\mathcal{M}} ||x|| d^{\infty x} \mu(x) \right) \to 0,\)

这与 \(\delta > 0\) 矛盾。

最后，让我们考虑从索博列夫空间 \(\mathcal{M}^{-2m}(\Omega)\) 到 \(\mathcal{M}^{2m}(\Omega)\) 的椭圆算子 \( B \)（带逆算子）。然后根据 Eq. (A-2) 给出的判据，如果

\(Tr_{L^2(\Omega)}[(I + \Delta)^{\frac{m}{2q}} B^{-1} (I + \Delta)^{\frac{m}{2q}}] < \infty,\)

我们将有下面写出的路径积分对于 \( x \in \mathcal{M}^{+2m}(\Omega) \) 和 \( j \in \mathcal{M}^{-2m}(\Omega) \) 是定义良好的。即

\(\exp(-\frac{1}{2}(j, B^{-1} j)_{L^2(\Omega)}) = \int_{\mathcal{M}^{+2m}(\Omega)} d_B \mu(x) \exp(i(x, j)_{L^2(\Omega)}).\)

根据索博列夫定理（意味着下面的嵌入是连续的，其中 \(\Omega \subseteq R^d\) 表示光滑域），如果 \(2m - \frac{d}{2} > \alpha\)，可以进一步将测度支持缩减到 \(\Omega\) 上的 Hölder \(\alpha\) 连续函数。

即，我们对索博列夫空间中某些路径积分样本连续性的著名维纳定理有一个简单的证明

\(\mathcal{M}^{2m}(\Omega) \subset C^{\alpha}(\Omega)\)

上述维纳定理对于在更高维空间 \( R^n \) 中构造数学严格的欧几里得路径积分的非平凡示例是基本的，因为根据勒贝格定理，正连续函数 \( V(x) \) 生成在 \(\{\mathcal{M}^{2m}(\Omega), d_B \mu(\varphi)\}\) 中可积的泛函是平凡的推论，形式如下

\(\exp \left\{ - \int_\Omega V(\varphi(x)) dx \right\} \in L^1(\mathcal{M}^{2m}(\Omega), d_B \mu(\varphi)).\) (A-8-b)

作为关于可分希尔伯特空间中柱测度的最后重要说明，让我们指出给读者，上述测度的支持总是在 \(\mathcal{M}\) 的范数拓扑中是一个 \(\sigma\)-紧集。为了看到这一结果，让我们考虑 \(\mathcal{M}\) 的一个给定稠密集，即 \(\{x_k\}_{k \in I^+}\)。让 \(\{\delta_k\}_{k \in I^+}\) 成为一个给定的正实数序列，且 \(\delta_k \to 0\)。让 \(\{\epsilon_n\}\) 成为另一个正实数序列，使得 \(\sum_{n=1}^\infty \epsilon_n < \varepsilon\)。现在可以直接看出 \(\mathcal{M} \subset \bigcup_{n=1}^\infty \overline{B(x_k, \delta_k)} \subset \mathcal{M}\) 并且因此 \(\limsup \mu\{\bigcup_{k=1}^n B(x_k, \delta_k)\} = \mu(\mathcal{M}) = 1\)。作为结果，对于每个 \(n\)，存在一个 \(k_n\)，使得 \(\mu\left(\bigcup_{k=1}^n B(x_k, \delta_k)\right) \ge 1 - \varepsilon\)。

现在集合 \(K_\mu = \bigcap_{n=1}^\infty \left[\bigcup_{k=n}^\infty B(x_k, \delta_k)\right]\) 是闭且全界的，因此它们是在 \(\mathcal{M}\) 中的紧集，且 \(\mu(\mathcal{M}) \ge 1 - \varepsilon\)。现在让我们选择 \(\varepsilon = \frac{1}{n}\) 和相关的紧集 \(\{K_{n,\mu}\}\)。让我们进一步考虑紧集 \(K_{n,\mu} = \bigcup_{p=1}^n K_{p,\mu}\)。我们有对于任何 \(n\)，\(K_{n,\mu} \subset K_{n+1,\mu}\) 且 \(\limsup \mu(K_{n,\mu}) = 1\)。所以，supp \(d\mu = \bigcup_{n=1}^\infty K_{n,\mu}\)，是 \(\mathcal{M}\) 的一个 \(\sigma\)-紧集。

我们现在考虑 \(\mathcal{M}\) 中一个可数的柱测度族 \(\{d\mu_n\}\)，对于任何 \(n \in I^+\) 满足链式包含关系

\(\text{supp } d\mu_n \subset \text{supp } d\mu_{n+1}.\)

现在可以直接看出紧集 \(\{\hat{K}_n^{(n)}\}\)，其中 supp \(d\mu_m = \bigcup_{n=1}^\infty \hat{K}_n^{(n)}\)，满足对于任何 \(m \in I^+\)，supp \(\{d\mu_m\} \subset \bigcup_{n=1}^\infty \hat{K}_n^{(n)}\)。

让我们考虑由该测度序列在任何紧集 \(\hat{K}_n^{(n)}\) 上的限制所诱导的泛函族。即

\(\mu_n \to L_n^{(n)}(f) = \int_{\hat{K}_n^{(n)}} f(x) \cdot d\mu_n(x).\) (A-8-c)

这里 \(f \in C_b(\hat{K}_n^{(n)})\)。注意上述所有在 \(\bigcup_{n=1}^\infty C_b(\hat{K}_n^{(n)})\) 中的泛函都由 1 界定。根据 Alaoglu-Bourbaki 定理，它们在 \(\left(\bigcup_{n=1}^\infty C_b(\hat{K}_n^{(n)})\right)^*\) 的弱*拓扑中形成一个紧集，因此存在一个子序列（或者更好的是整个序列）收敛到一个唯一的柱测度 \(\tilde{\mu}(x)\)。即

\(\lim_{n \to \infty} \int_{\mathcal{M}} f(x) d\mu_n(x) = \int_{\mathcal{M}} f(x) d\tilde{\mu}(x) \qquad \text{(A-8-d)}\)

对于任何 \(f \in \bigcup_{n=1}^\infty C_b(\tilde{K}^{(n)})\)。

## 8.5 附录 B

直接计算给出了 Eq. (A-1) 上积分算子的迹的以下表达式

\(\text{Tr}_{\tilde{K}} \{ \chi_\Omega [(-\Delta)^\alpha + \epsilon^2 \tilde{I}_R]^{-1} \chi_\Omega \} = \int_{-\infty}^{+\infty} \left\{ \int_{-\infty}^{+\infty} \left[ \frac{\tilde{\chi}_\Omega(k-p)\tilde{\chi}_\Omega(p-k)}{(p^{2\alpha} + \epsilon^2 \tilde{I}_R)} \right] dp \right\} dk,\qquad \text{(B-1)}\)

其中

\(\tilde{\chi}_\Omega(p) = \frac{1}{2\pi} \left\{ \int_{-\infty}^{+\infty} \chi_\Omega(x) e^{ipx} d^2x \right\}.\qquad \text{(B-2)}\)

由于根据 Parseval 定理

\(\int_{-\infty}^{+\infty} dk |\tilde{\chi}_\Omega(k-p)|^2 d^2k = \int_{-\infty}^{+\infty} |\chi_\Omega(x)|^2 d^2x = \text{vol}(\Omega)\qquad \text{(B-3)}\)

因此 Eq. (B-1) 中写出的结果是有效的。

本页故意留空

# 关于一类非线性克莱因-戈登波传播的严格遍历定理

我们通过柱测度、严格的数学路径积分以及著名的 Ruelle-Amrein-Georgescu-Enss (R.A.G.E.) 定理（关于自伴算子连续谱的刻画），对非线性克莱因-戈登经典波传播这一难题的遍历定理进行了完整的研究。

## 9.1 引言

在非线性波动的数值研究中，尤其是在二维情况下，最重要的现象之一是：压倒性多数的波动在系统的所有可能相空间中游荡，并且给予足够的时间，可以任意接近（但不完全重合）任何给定的初始条件 ([1])。

这一现象无疑表明，著名的庞加莱复现定理对于受非线性振动作用的有界域所表示的无穷维连续介质力学系统是成立的。

在这个复现现象的背景下，出现了一个基本问题，即关联非线性波动的时间平均的存在，这自然导向了非线性波方程无穷维不变测度的概念 ([1])，这是庞加莱复现定理所依赖的数学现象。

在本文中，我们旨在为多项式非线性和 Lipschitz 波动这一特殊类中著名遍历定理的有效性提供数学方法的严格证明。我们的方法完全基于先前用于研究动力系统的希尔伯特空间方法。





在经典力学中，这反过来极大地简化了在波动运动初始条件的无限维空间上显式构造相关的Birkhoff-Von Neumann不变量测度的任务。

本研究在本文的主要部分（即第4节）中进行阐述，针对的是Klein Gordon波动运动。

在第2节中，我们对RAGE定理给出了非常详细的证明，这是一种基本的函数分析严格方法，用于我们提出的希尔伯特空间对通常有限维Ergodic定理的推广，并在第3节中完整呈现。

在第5节中，我们通过评论随机搅拌下Klein Gordon波动-扩散的重要案例来补充我们的研究。

## 9.2 关于R.A.G.E.定理详细数学证明

在我们研究的这一纯数学的第2节中，我们打算对R.A.G.E.定理给出详细的数学证明（[2]用于我们在第3节中对N粒子哈密顿系统的Ergodic定理的分析证明）。

因此，让我们开始分析，考虑希尔伯特空间(H, (,))上的自伴算子L，其中\(H_c(\mathcal{L})\)表示对L应用谱定理所得到的相关连续子空间。我们有以下结果：

### 提议（RAGE定理）1

设\(\psi \in H_c(\mathcal{L})\)和\(\tilde{\psi} \in H\)。我们有Ergodic极限：

```
\lim_{T \to \infty} \frac{1}{T} \int_0^T |\langle \tilde{\psi}, \exp(it\mathcal{L})\psi \rangle|^2 dt = 0
```

证明：为了证明上述ergodic极限的有效性，让我们用L的谱分解来重写eq. (9.1)，即。

```
I = \frac{1}{T} \int_0^T |\langle \tilde{\psi}, \exp(it\mathcal{L})\psi \rangle|^2 dt = \frac{1}{T} \int_0^T \left[ \int_{-\infty}^{+\infty} e^{+it\lambda} d_\lambda \langle \tilde{\psi}, E_j(\lambda)\psi \rangle \right] \times \left[ \int_{-\infty}^{+\infty} e^{-it\mu} d_\mu \langle \tilde{\psi}, E_j(\mu)\psi \rangle \right]
```

¹参见附录C，了解关于广义平稳随机过程的Ergodic定理的严格数学证明。

这里我们使用了\(\mathcal{L}\)的通常谱表示：

\((g, \mathcal{L}h) = \int_{-\infty}^{+\infty} \lambda d_\lambda(g, E_j(\lambda)h)\) (9.3)

其中\(g \in H\)且\(h \in \text{Dom}(\mathcal{L})\)。

请注意，函数\(\exp(i(\lambda - \mu)t)\)被函数1所主导，而函数1又是在带有乘积测度的域\([0, T] \times R \times R\)上的可积函数：

\(\frac{dt}{T} \otimes d_\lambda(\tilde{\psi}, E_j(\lambda)\psi) \otimes d_\mu(\tilde{\psi}, E_j(\mu)\psi)\) (9.4)

因为

\(\int_0^T \frac{dt}{T} \otimes d_\lambda(\tilde{\psi}, E_j(\lambda)\psi) \otimes d_\mu(\tilde{\psi}, E_j(\mu)\psi) = \langle \tilde{\psi}, \psi \rangle^2 < \infty\) (9.5)

此时，我们可以安全地应用Fubini定理来交换关于\(t\)变量的积分顺序，从而得到以下部分结果：

\(I = \int_{-\infty}^{+\infty} \int_{-\infty}^{+\infty} \left( \frac{e^{i(\lambda - \mu)T} - 1}{i(\lambda - \mu)T} \right) d_\lambda(\tilde{\psi}, E_j(\lambda)\psi) \otimes d_\mu(\tilde{\psi}, E_j(\mu)\psi)\) (9.6)

让我们考虑两种情况。首先，我们取\(\tilde{\psi} = \psi\)。在这种情况下，我们有界限：

\(\left| \frac{e^{i(\lambda - \mu)T} - 1}{i(\lambda - \mu)T} \right| \le \left| \frac{2 \sin(\frac{(\lambda - \mu)T}{2})}{(\lambda - \mu)T} \right| \le 1\) (9.7)

如果我们将自己限制在\(\lambda \neq \mu\)的情况，直接应用Lebesgue收敛定理于极限\(T \to \infty\)得出\(I = 0\)。

另一方面，在\(\lambda = \mu\)的情况下，我们现在打算证明集合\(\mu = \lambda\)是在\(R^2\)上关于测度\(d_\lambda(\tilde{\psi}, E_j(\lambda)\psi) \otimes d_\mu(\tilde{\psi}, E_j(\mu)\psi)\)的零测度集。这可以通过考虑\(R\)上的实函数来看出：

\(f(\lambda) = \langle \psi, E_j(\lambda)\psi \rangle\) (9.8)

我们观察到该函数是连续且非递减的，因为\(\psi \in H_c(\mathcal{L})\)且对于\(\lambda_1 \le \lambda_2\)，range \(E_j(\lambda_1) \subset \) range \(E_j(\lambda_2)\)。现在，\(f(\lambda)\)是在整个实数轴\(R\)上一致连续的函数，因为对于给定的\(\varepsilon > 0\)，存在一个常数\(\tilde{\lambda}\)使得：

\((\psi, E_j(-\infty, -\tilde{\lambda})\psi) < \frac{\varepsilon}{2}\) (9.9)

\(\|\psi\|^2 - \langle \psi, E_j(-\infty, \tilde{\lambda})\psi \rangle < \frac{\varepsilon}{2}\) (9.10)

此外，\(f(\lambda)\)在闭区间\([-\tilde{\lambda}, \tilde{\lambda}]\)上是一致连续的，且\(f(\lambda)\)在\((-\infty, -\tilde{\lambda}]\)和\([+\tilde{\lambda}, \infty)\)上的变化不能大于\(\frac{\varepsilon}{2}\)，同时它在\(R\)上是单调函数。这些论证表明\(f(\lambda)\)在整条直线\(R\)上是一致连续的。因此，对于给定的\(\varepsilon > 0\)，存在一个\(\delta > 0\)使得：

```
\left| (\psi, E_j(\lambda')\psi) - (\psi, E_j(\lambda'')\psi) \right| \le \frac{\varepsilon}{\|\psi\|^2}
```

当

```
\left| \lambda' - \lambda'' \right| \le \delta
```

特别是对于\(\lambda' = \lambda + \delta\)和\(\lambda'' = \lambda - \delta\)

```
(\psi, E_j(\lambda + \delta)\psi) - (\psi, E_j(\lambda - \delta)\psi) \le \frac{\varepsilon}{\|\psi\|^2}
```

因此，我们有如下估计：

```
\int_{-\infty}^{+\infty} d_\lambda(E_j(\lambda)\psi, \psi) \int_{\lambda - \delta}^{\lambda + \delta} d_\mu(\psi, E_j(\mu)\psi)
\le \|\psi\|^2 \times ((\psi, E_j(\lambda + \delta)\psi) - (\psi, E_j(\lambda - \delta)\psi))
\le \|\psi\|^2 \times \frac{\varepsilon}{\|\psi\|^2} \le \varepsilon
```

请注意，对于每个\(\varepsilon > 0\)，存在一个集合\(D_\delta = \{ (\lambda, \mu) \in R^2; |\lambda - \mu| < \delta \}\)，它包含直线\(\lambda = \mu\)，并且根据eq. (9.14)，相对于测度\(d_\lambda(E_j(\lambda)\psi, \psi) \otimes d_\mu(E_j(\mu)\psi, \psi)\)其测度小于\(\varepsilon\)。这表明我们的主张成立，即在我们的特殊情况下\(I = 0\)。

在一般情况下\(\psi \neq \tilde{\psi}\)，我们注意到只有连续子空间\(H_c(\mathcal{L})\)上的正交分量与\(\exp(it\mathcal{L})\psi\)具有非零内积。通过现在使用极化公式，我们将此情况归约为先前分析的\(I = 0\)结果。

此时，我们得到了完整的R.A.G.E定理（[2]）

### 定理2

设\(K\)是\((H, (,))\)上的紧算子。因此，我们有Ergodic极限的有效性：

```
\lim_{T \to \infty} \frac{1}{T} \int_0^T \| K \exp(it\mathcal{L})\psi \|_H^2 dt = 0
```

其中\(\psi \in H_c(\mathcal{L})\)。

我们将此结果证明的细节留给读者，因为任何紧算子都是有限维算子的范数算子极限，并且只需要证明：

```
\lim_{T \to \infty} \frac{1}{T} \int_0^T \| \sum_{n=0}^N c_n e^{it\mathcal{L}} e_n, g_n \|_H dt = 0
```

其中\(c_n\)为常数，\(\{e_n\}, \{g_n\}\)为\((H, (,))\)的有限向量集。

## 9.3 作为R.A.G.E定理结果的经典力学中的Boltzmann Ergodic定理

物理学中最重要的陈述之一是著名的热力学第零定律：“任何系统都趋向于平衡态”。在经典力学框架中，人们从理论的形式元素开始。即，与N经典粒子系统相关的相空间\(R^{6N}\)以及Hamilton方程组：

```
\dot{p}_i = -\frac{\partial H}{\partial q_i}; \dot{q}_i = \frac{\partial H}{\partial p_i}
```

其中\(H(q,p)\)是能量函数。

上述引用的热力学平衡原理成为数学陈述：对于每个紧支撑连续函数\(C_c(R^{6N})\)，著名的ergodic极限应当成立（[3]）。

```
\int_{R^{6N}} \delta^N q(0) d\delta^N p(0) \{ \lim_{T \to \infty} \frac{1}{T} \int_0^T f(q(t); p(t)) dt \} = \eta(f)
```

其中\(\eta(f)\)是\(C_c(R^{6N})\)上的线性泛函，由Boltzmann统计权重精确给出，\(\{q(t), p(t)\}\)表示Hamilton方程（9.12）的（全局）解。

例如：

### 定理3

设\(V(q^i)\)是在\(R^{DN}\)上的一个\(C^2\)函数，且\(||\nabla_{q_i} V(q^i)||_{R^{DN}} \le C(||q||_{R^{DN}}^2 + a^2)^{1/2}\)，其中\(C\)和\(a\)为合适的正非零常数。

设\(H(p^i, q^i) = \sum_{i=1}^{3N} A_{ij} p_i p_j + V(q^i)\)在\(R^{2DN}\)上，其中\(A\)表示一个严格正定矩阵。那么对于任何\((p_0, q_0) \in R^{2DN}\)，存在一个从\(\mathbb{R}\)到\(R^{2DN}\)的唯一\(C^1\)函数，记为\(w(t; p_0, q_0)\)，并带有初始条件\((p_0, q_0)\)全局满足Eq. (9.17)。





此外，$w(t; p_0, q_0)$ 是从 $R^{2DN+1}$ 到 $R^{2DN}$ 的 $C^1$ 映射（参见参考文献 [1]）。

注意，如果 $V(q^*)$ 是 $C^2(R^{DN})$ 上的 Lipschitz 函数，则该定理必然成立。

本节旨在利用希尔伯特空间技术和 R.A.G.E. 定理，指出基本方程 (9.18) 的一个简单新的数学论证。首先，为每个初始条件 $q(0), p(0)$ 引入一个函数 $\omega_{q_0, p_0}(t) \equiv (q(t), p(t))$，这里 $q(t), p(t)$ 是带有规定初始条件的方程 (9.17) 的假设全局唯一解。令 $U_t : L^2(R^{6N}) \to L^2(R^{6N})$ 为由下式定义的幺正算子：

$$
(U_t f)(q, p) = f(\omega_{q_0, p_0}(t)) \quad (9.19)
$$

我们有以下定理（Liouville 定理（[1]））。

**Theorem 4.** $U_t$ 是一个一参数幺正群，其无穷小生成元为 $-iL$，其中 $-iL$ 是由泊松括号定义的作用于 $C_0^\infty(R^{6N})$ 上的基本自伴算子。

$$
(Lf)(p, q) = \{f, H\}(q, p) = \sum_{i=1}^{3N} \left( \frac{\partial f}{\partial q_i} \frac{\partial H}{\partial p_i} - \frac{\partial f}{\partial p_i} \frac{\partial H}{\partial q_i} \right) (q, p) \quad (9.20)
$$

我们用来证明遍历极限方程 (9.18) 有效性的基本结果是第 1 节中阐述的著名 R.A.G.E. 定理。

**Theorem 5.** 设 $\phi \in H_c(-i\hat{L})(L^2(R^{6N}))$，这里 $H_c(-i\hat{L})$ 是与自伴算子 $-i\hat{L}$ 关联的连续子空间。对于每个向量 $\beta \in L^2(R^{6N})$，我们有结果

$$
\lim_{T \to \infty} \frac{1}{T} \int_0^T |(\beta, U_t \psi)|^2 dt = 0, \quad (9.21)
$$

或者等价地，对于每个 $\psi \in L^2(R^{6N})$ 和 $\beta \in L^2(R^{6N})$

$$
\lim_{T \to \infty} \frac{1}{T} \int_0^T (\beta, U_t \psi) dt = (\beta, \mathcal{P}_{ker(-i\hat{L})} \psi) \quad (9.22)
$$

其中 $\mathcal{P}_{ker(-i\hat{L})}$ 是作用在（闭）子空间 $ker(-i\hat{L})$ 上的投影算子。

方程 (9.22) 等价于方程 (9.21) 是下面给出的 Schwartz 不等式的简单结果：

$$
\left|\int_0^T (\beta, U_t \psi) dt\right| \le \left(\int_0^T |(\beta, U_t \psi)|^2 dt\right)^{\frac{1}{2}} \left(\int_0^T 1 dt\right)^{\frac{1}{2}} \quad (9.23)
$$

或

$$
\left| \frac{1}{T} \int_0^T (\beta, U_t \psi) dt \right| \le \left( \frac{1}{T} \int_0^T |(\beta, U_t \psi)|^2 dt \right)^{\frac{1}{2}} \quad (9.24)
$$

作为方程 (9.23) 的结果，我们可以看到遍历定理的线性泛函 \(\eta(f)\) 精确地给出为（只需考虑在 $\mathbb{P}_{\ker(-iL)}(\psi)$ 的支集上 $\beta(p,q) \equiv 1$，其中 $\psi \in C_c(\mathbb{R}^{6N})$ 为任意函数）

$$
\eta(f) = \int_{\mathbb{R}^{6N}} dq dp \, \mathbb{P}_{\ker(-iL)}(f)(q,p). \quad (9.25)
$$

通过对 $\eta(f)$ 应用 Riesz 定理，我们可以用一个（核）函数 $h_{\eta(H)}(q,p)$ 来重写（表示）方程 (9.25)，即

$$
\eta(f) = \int_{\mathbb{R}^{6N}} d^{3N}q \, d^{3N}p \cdot f(p,q) \cdot h_{\eta(H)}(p,q) \quad (9.26)
$$

其中函数 $h_{\eta(H)}(q,p)$ 满足关系式

$$
\{h_{\eta(H)}, L\} = \sum_{i=1}^{3N} \left( \frac{\partial h_{\eta(H)}}{\partial q_i} \frac{\partial H}{\partial p_i} - \frac{\partial H}{\partial q_i} \frac{\partial h_{\eta(H)}}{\partial p_i} \right) = 0 \quad (9.27)
$$

或者等价地，$h_{\eta(H)}(q,p)$ 是哈密顿函数 $H(q,p)$ 的一个 "smooth" 函数，通过对 $h_{\eta(H)}(q,p)$ 强加加性 Boltzmann 行为，即 $h_{\eta(H_1+H_2)} = h_{\eta(H_1)} \cdot h_{\eta(H_2)}$，人们得到著名的 Boltzmann 权重，作为经典统计力学中在热储层存在下遍历定理的（唯一）数学输出（[4], [5]）。

$$
h_{\eta(H)}(q,p) = \exp\{-\beta H(q,p)\} / \int d^{3N}q \, d^{3N}p \, \exp\{-\beta H(q,p)\} \quad (9.28)
$$

其中 $\beta$ 是一个（正）常数，在平衡态下评估系统内能后，它被识别为复合系统的宏观温度的倒数。注意 $||h_{\eta(H)}||_{L^2} = 1$，因为 $||\eta(f)|| = 1$。

关于方程 (9.28) 还应做最后一项说明。为了得到这个结果，应考虑遍历极限中的非零值

$$
\lim_{T \to \infty} \frac{1}{T} \int_0^T dt \, \langle U_t \psi \mid (q,p) h_{\eta(H)}(q,p) = \langle h_{\eta(H)}, \mathcal{P}_{\ker(-iL)}(\psi) \rangle \quad (9.29)
$$

或者通过逐点论证（对每个 $t$）

$$
(U_{-t} h_{\eta(H)}) \in \mathcal{P}_{\ker(-iL)}, \quad (9.30)
$$

即

$$
h_{\eta(H)} \in \mathcal{P}_{\ker(-iL)} \Leftrightarrow Lh = 0. \quad (9.31)
$$

## 9.4 非线性 Klein-Gordon 波方程带动迹类算子的不变遍历泛函度量

让我们首先考虑以下带有正迹类算子作为动力学算子的 $\mathbb{R}^D$ 上的初始值非线性波方程（[4]），其中 $U(x,t) \in C(R^+, L^2(R^N))$（关于离散情况参见定理 3）$^2$

$$
U_{tt}(x,t) = - \left[ \chi_\Omega((-\Delta)^\alpha + m^2)^{-1} \chi_\Omega \right]^{-1} U(x,t) + \frac{\delta V(U)}{\delta U}(x,t) \quad (9.32-a)
$$
$$
U(x,0) = f(x) \in S(\mathbb{R}^D) \quad (9.32-b)
$$
$$
U_t(x,0) = g(x) \in S(\mathbb{R}^D)
$$

这里，Klein-Gordon 动力学算子由严格路径积分的构造性场理论数学物理中的迹类算子逆类的一个重要集合给出（[4]），并由 $R^D$ 上（严格正）拉普拉斯算子（或任何其他强一致椭圆算子）的连续幂定义，但通过其特征函数 $I_\Omega(x) \equiv \chi_\Omega(x) \equiv \begin{cases} 1 & x \in \Omega \\ 0 & x \in \Omega^c \end{cases}$ 投影到给定紧域 $\Omega \subset R^D$ 上。该类的积分核由（定义）如下

$$
T_{\Omega, \alpha, m^2} = \chi_\Omega(x)((-\Delta)^\alpha + m^2)^{-1}(x,y)\chi_\Omega(y). \quad (9.33)
$$

我们提出的 Klein-Gordon 模型方程 (9.32-a)-(9.32-b) 中的非负非线性项 $V(U(x,t))$ 使得相关初始值 Klein-Gordon 问题允许全局解。具体来说

$$
\|\nabla_{R^D} V(q')\|_{R^D} \le C(\|q'\|_{R^D}^2 + \alpha^2)^{1/2}. \quad (9.34)
$$

我们现在考虑与非线性 Klein-Gordon 波方程相关的离散（$N$ 粒子）波运动哈密顿量（对于 $\alpha > \frac{D}{2}$）

$$
H(p_i, q_i) = \sum_{i=1}^N \left\{ \frac{p_i^2}{2} + \lambda x_i^2 q_i^2 + \tilde{V}_N(q_1, \dots, q_N) \right\}. \quad (9.35)
$$

这里

$$
U(x,t) = \sum_{i=1}^\infty q_i(t) \phi_i(x) \quad (9.36-a)
$$

$$
(T_{(\Omega, \alpha, m^2)} \phi_i)(x) = \left(\frac{1}{\Lambda_i}\right) \phi_i(x) \quad (9.36-b)
$$

$$
\tilde{V}_N(q_1, \dots, q_N) = \int_{R^D} V \left( \sum_{i=1}^N q_i(t) \phi_i(x) \right) d^D x \quad (9.36-c)
$$

注意对于每个固定的 \( t \in R^+ \) 存在逐点收敛

$$
\lim_{N \to \infty} \left( \tilde{V}_N(q_1, \dots, q_N) \right) = \int_{R^D} V(U(x,t)) d^D x. \quad (9.37)
$$

如果 \( F \in C_c(R) \)，则也有

$$
\lim_{N \to \infty} \left\{ \int_{R^D} \left[ F \left( \sum_{i=1}^N q_i(t) \phi_i(x) \right) \right] d^D x \right\} \equiv^{(definition)} \tilde{F}_N(q_1(t), \dots, q_N(t)) \xrightarrow{\text{pointwise convergence for each fixed } t} \int_{R^D} F(U(x,t)) d^D x \quad (9.38)
$$

经过这些说明，我们得出主要结果

### Theorem 6. 在上述条件下，我们在无限维情况下具有 von Neumann–Birkhoff 结果

$$
\lim_{T \to \infty} \left\{ \frac{1}{T} \int_0^T \left[ \int_{R^D} F(U(x,t)) d^D x \right] dt \right\} = \int_{R^D} d^D x \left\{ \int (d\mu_{(\Omega, \alpha, m^2)}(\varphi(x)) \left( e^{-\beta \int_{R^D} V(\varphi(x)) d^D x} \right) F(\varphi(x)) \right\} \quad (9.39)
$$

### Proof. 让我们对我们的 $N$ 粒子系统应用已经证明的遍历定理，其哈密顿函数为方程 (9.35)。具体来说

$$
\lim_{T \to \infty} \left\{ \frac{1}{T} \int_0^T \tilde{F}_N(q_1(t), \dots, q_N(t)) dt \right\} = \frac{1}{Z} \left\{ \int_{R^{N \cdot D}} \tilde{F}_N(q_1, \dots, q_N) \exp \left[ -\beta \left( \sum_{i=1}^N \Lambda_i^2 q_i^2 + \tilde{V}_N(q_1, \dots, q_N) \right) \right] \right\} \quad (9.40)



其中 $Z$ 是不变遍历测度归一化因子（通过显式考虑 eq. (9.40) 右侧被积函数给出，其中 $\tilde{F}_N(q_1, \dots, q_N) \equiv 1$）。

此时，我们可以安全地对 eq. (9.40) 右侧的柱测度取 \( N \to \infty \) 的极限。由于算子 \( T_\Omega \) 是 \( L^2(\mathbb{R}^N) \) 上的迹类算子（当 \( \alpha > \frac{N}{2} \) 时），因此根据 Minlos 定理，它在 \( L^2(\mathbb{R}^N) \) 上定义了一个 \( \sigma \)-测度（[4]）。

因此，我们有以下无穷维结果：

\(\lim_{N \to \infty} \left\{ \lim_{T \to \infty} \left[ \frac{1}{T} \int_0^T \tilde{F}_N(q_1(t), \dots, q_N(t)) dt \right] \right\}\)
\( = \int_{R^D} \left\{ \int_{L^2(R^D)} d\tau_{(0,m,\alpha)} \mu(\varphi(x)) \cdot e^{-\beta \int_D V(\varphi(x)) d^D x} F(\phi(x)) \right\} . \quad (9.40-a)\)

可以直观地论证，左侧严格的数学对象是我们哈密顿系统无穷粒子极限下的物理遍历极限，并将其作为我们的定义：

\(\lim_{N \to \infty} \left\{ \lim_{T \to \infty} \left[ \frac{1}{T} \int_0^T \tilde{F}_N(q_1(t), \dots, q_N(t)) dt \right] \right\}\)
\((\text{形式上}) \equiv \lim_{T \to \infty} \left[ \frac{1}{T} \int_0^T \left\{ \lim_{N \to \infty} \tilde{F}_N(q_1(t), \dots, q_N(t)) \right\} dt \right]\)
\((\text{物理定义}) \equiv \lim_{T \to \infty} \left[ \frac{1}{T} \int_0^T \left( \int_{R_D} F(U(x,t)) d^D x \right) dt \right] . \quad (9.41)\)

交换上述 \((N,T)\) 极限的精确数学条件在该领域仍是一个开放问题（[5]）。

在 \( N=1 \) 和 \( \alpha=1 \) 且在 \( C^2([0,\ell] \times R^+) \) 上具有指数截断多项式 Klein-Gordon 方程且质量消失 \( m^2=0 \) 的重要情况下，对于 \( 0 \le x \le \ell$（通常的波方程）

\(\frac{\partial^2 U(x,t)}{\partial^2 t} = \frac{d^2}{dx} (U(x,t)) + \left( \frac{\delta V(U)}{\delta U} \right) (x,t)\)
\( U(0,t) = U(\ell,t) = 0 \)
\( U(x,0) = f(x) \in C^2([0,\ell]); f^{(3)}(x) \)
\( \in L^2([0,\ell]); f(0) = f(\ell) = 0; f^{(2)}(0) = f^{(2)}(\ell) = 0 \)

$$U_t(x, 0) = g(x) \in C^1([0, \ell]); g^{(2)}(x) \in L^2([0, \ell]); g(0) = g(\ell) = 0. \quad (9.42)$$

这里，指数截断相互作用（一个 Lipschitz 函数）由以下给出（$\varepsilon \in \mathbb{R}^1$）

$$V(U(x, t)) = \sum_{j=1}^M (\lambda_j^2)^2 \exp(-\varepsilon(U(x, t))^2)(U(x, t))^{2j}, \quad (9.43)$$

可以将二维 Klein-Gordon 波方程上的 $T_{(\Omega, a, m^2)}$ 算子替换为通常的一维算子 $-\frac{d^2}{dx^2}$，但现在定义在 $H^2(\Omega)$ 上。

这因此导出了重要结果：相关的 Von-Neumann-Birkhoff 不变测度由通常的 Wiener-Kac 路径测度给出，该测度定义在带有标记固定点 $X(0) = X(1) = x$ 的闭 Wiener 轨迹上

$$\lim_{T \to \infty} \left[ \frac{1}{T} \left( \int_{\mathbb{R}} F(U(x, t)) dx \right) dt \right] \int_0^t dx \left\{ \int \frac{\text{Wiener closed trajectories}}{\{C([0, 1]), X(0) = X(1) = X(1) = x\}} d\text{Wiener}_\mu[X(\sigma)] \times \exp \left\{ -\beta \int_0^1 V(X(\sigma)) d\sigma \right\} F(X(\sigma)) \right\} \quad (9.44)$$

需要注意的是，可以考虑 $m=0$ 的情况，因为带有 Dirichlet 边界条件的算子 $\left(-\frac{d^2}{dx^2}\right)^{-1}$ 是 $L^2(\Omega)$ 上的正迹类算子，其中 $\Omega$ 是 $R^1$ 上的任意闭区间。

关于一般空间 $\mathbb{R}^D$ 中具有紧闭域 $\Omega$ 的自由振动相关的 $2m$ 阶强非负椭圆算子 $A$ 的一般情况（满足条件 $U$）（[6]），我们仍然有上述相同的结果

$$U_{tt} = - \left\{ (I \Omega)(A)^+ + m^2]^{-1} I \Omega)^{-1} U \right\} (x, t) + \frac{\delta V(U)}{\delta U} (x, t) \quad U(x, 0) = f(x) \in C^2(\Omega) \cap C^1(\overline{\Omega}) \quad U_t(x, 0) = g(x) \in C^3(\Omega) \cap C^1(\overline{\Omega}). \quad (9.45)$$

这里 $A$ 应满足 Garding 强制性条件，并由以下显式给出

$$A = \sum_{|p| \le m \atop |q| \le m} (-1)^{|p|} D_x^p (A_{pq} D_x^q) \quad (9.46)$$

Garding 条件如下：

\(\text{Real}(Au, u)_{L^2(\Omega)} \ge C_0(\Omega)||u||_{H^{2m}(\Omega)}.\) (9.47)

此时，指出这一点似乎很重要：即使无穷体积极限 \(\chi_\Omega(x) \to 1$ 在 Klein-Gordon 波方程 eq. (9.32a) 上是直接的，这与动力学算子为 \((-\Delta_\Omega)^\alpha(1 - P_{\text{ker}(\Delta_\Omega)})$ 的情况截然不同；该算子由自伴拉普拉斯算子的通常谱幂定义，投影出零模式（$\Omega$ 上的调和函数向量空间）；相关的 Birkhoff-Neumann 遍历不变测度上的无穷体积极限是高度非平凡的，因为在无穷体积情况下（如果存在的话）其支持将完全是 L. Schwartz 分布空间（[4], [7], [8], [9]）以及本论文的附录 A）。

同样的评论也适用于 \(\alpha \to 1$ 的极限。

因此，我们推测 \(\alpha \to 1$ 和 \(\chi_\Omega(x) \to 1$ 的极限应仅在遍历平均中取取，这通常是在构造性场理论中所期望的（[9], [10]）（参见 eq. (9.39) 右侧，定理 6），并且仅在考虑无穷重整化问题之后（[9], [10], [11]）。

## 9.5 班纳赫空间中的遍历定理及其在随机-朗格文动力系统中的应用

在本补充章节 5 中，我们打算通过分析带有多项式项并由白色噪声搅拌驱动的某些形式扩散方程，来介绍我们研究无穷维动力系统长时遍历行为的方法（[5]）。

为了开展此类研究，让我们介绍作者在班纳赫空间 \(X$ 上关于收缩自伴半群 \(T(t)\) 的 R.A.G.E 定理的推广。因此，我们有以下定理。

**定理 7.** 设 \(f \in X$。我们有遍历推广定理

\(\lim_{T \to \infty} \frac{1}{T} \int_0^T dt(e^{-tA}f) = P_{\text{ker}(A)}(f)\) (9.48)

其中 \(A$ 是 \(T(t)$ 的无穷小生成元。

**证明：** 作为第一步，应通过拉普拉斯变换（Hille-Yosida - Dunford 谱演算）将 eq. (9.48) 重写为关于“\(A$ 的解像算子”的形式

\lim_{T \to \infty} \frac{1}{T} \int_0^T dt \left\{ \frac{1}{2\pi i} \int_{-i\infty}^{i\infty} dz e^{zt} ((z+A)^{-1} f) \right\}. (9.49)

现在可以直接应用 Fubini 定理来交换 eq. (9.49) 中积分顺序（dt, dz），从而得到结果

\lim_{T \to \infty} \frac{1}{T} \int_0^T dt (e^{-tA} f) = \lim_{z \to 0+} ((z+A)^{-1} f). (9.50)

eq. (9.50) 中积分的 \(z \to 0-\) 极限（因为 \(\text{Real}(z) \subset \rho(A) \subset (-\infty, 0)$）可以通过对拉普拉斯变换应用鞍点技术来计算。我们有以下结果

\lim_{z \to 0-} ((z+A)^{-1} f)
= \lim_{z \to 0-} \int_0^\infty e^{-zt} (e^{-tA} f) dt
= \lim_{t \to \infty} (e^{-tA} f) = P_{ker(A)}(f). (9.51)

让我们将上述定理应用于朗格文方程。让我们考虑与以下朗格文方程相关的福克-普朗克方程

\frac{dq^r}{dt}(t) = - \frac{\partial V}{\partial q_r}(q^r(t)) + \eta^r(t) (9.52)

其中 \(\{\eta^r(t)\}$ 表示白噪声随机时间过程，代表我们的机械系统与温度为 \(T$ 的热储层之间的热耦合。其二点函数由“涨落-耗散”定理给出

\(\langle \eta^r(t)\eta^q(t')\rangle = kT \delta(t - t').\) (9.53)

与 eq. (9.52) 相关的福克-普朗克方程具有以下显式形式

\frac{\partial P}{\partial t} (q^r, \dot{q}^r; t) = +(kT) \Delta_q P(q^r, \dot{q}^r; t) + \nabla_q \cdot (\nabla_q V \cdot P(q^r, \dot{q}^r; t)) (9.54)

\lim_{t \to 0+} P(q^r, \dot{q}^r; t) = \delta^{(N)}(q^r - \dot{q}^r). (9.55)

注意，我们可以将一个收缩半群与班纳赫空间 \(L^1(\mathbb{R}^{2N})$ 中的初值问题 eq. (9.55) 关联起来，即：

\int P(q^r, \dot{q}^r, t) f(q^r) dq^r = (e^{-tA} f). (9.56)





这里闭正增算子 $A$ 显式给出为

$$-A(\cdot) = kT \Delta_q(\cdot) + \nabla_q [(\nabla_q V)(\cdot)] \quad (9.57)$$

并且首先作用于 $X = C_\infty(R^{3N})$。值得指出的是，在 $C_\infty(R^{3N})$ 上的扰动增算子 $B = \nabla_q \cdot [(\nabla_q V) \cdot (\cdot)]$，其中 $V(q') \in C_c^\infty(R^{3N})$，使得它在 $S(R^{3N})$ 上满足估计 $\|Bf\|_{S(R^{3N})} \le a\|\Delta f\|_{S(R^{3N})} + b\|f\|_{S(R^{3N})}$，其中 $a > 1$ 且对某个 $b$ 成立。因此，$A(\cdot) = kT \Delta_q(\cdot) + (B(\cdot))$ 在 $C_\infty(R^{3N})$ 上生成一个收缩半群，或者通过扩展论证在整个 $L^1(R^{3N})$ 上生成，因为 $C_\infty(R^{3N})$ 的 $L^1$-闭包是 Banach 空间 $L^1(R^{3N})$。

此时我们可以应用我们的定理 7 来获得应用于我们的 Fokker-Planck 方程的 Langevin-Brownian Ergodic 定理

$$\lim_{T \to \infty} \frac{1}{T} \int_0^T dt \left( \int_{R^{3N}} dq (e^{-tA} f)(q) \right) = \int_{R^{3N}} dq \mathcal{P}_{eq(A)}(f)(q) = \int_{R^N} d^N \vec{q}' f(\vec{q}') \mathcal{P}^{eq}(\vec{q}') \quad (9.58)$$

其中平衡概率分布由闭子空间 $\ker(A)$ 中的 **唯一可归一化** 元素显式给出。

$$0 = kT \Delta_q \mathcal{P}^{eq}(\vec{q}') + \nabla_q \cdot [(\nabla_q V) \mathcal{P}^{eq}(\vec{q}')] \quad (9.59)$$

或者确切地说，我们对平衡 Langevin-Brownian 概率分布有 Boltzmann 权重$^3$

$$\mathcal{P}^{eq}(\vec{q}') = \exp \left\{ -\frac{1}{kT} (V(\vec{q}')) \right\}. \quad (9.60)$$

对于本笔记主体中完整相空间 $\{q_i, p_i\}$ 上的一般 Langevin 方程，应重新获得完整的 Boltzmann 统计权重作为平衡 Ergodic 概率分布。

$$\mathcal{P}^{eq}(\vec{q}', \vec{p}') = \frac{1}{Z} \exp \left\{ -kT \left[ \sum_{i=1}^N \frac{1}{2} (p')^2 + V(\vec{q}') \right] \right\} \quad (9.61)$$

带有归一化因子

$$Z = \int_{R^N} d\vec{p}' \int_{R^N} d\vec{q}' \mathcal{P}^{eq}(\vec{q}', \vec{p}') \quad (9.62)$$

让我们将上述结果应用于 $R^D$ ($\alpha > \frac{D}{2}$) 上的初值扩散方程

$$U_t(x, t) = - \{ [\chi_0((-\Delta)^\alpha + m^2)^{-1} \chi_0]^{-1} U \}(x, t) + \left( \frac{\delta V(U)}{\delta U} \right) (x, t) + \eta(x, t)$$
$$U(x, 0) = f(x) \in L^2(R^D)$$
$$\eta(x, t) = \sum_{i=1}^\infty \eta_i(t) \phi_i(x). \quad (9.63)$$

$^3$此结果的概念优势在于直接从 Ergodic 定理解释了 Boltzmann 平衡统计权重。

通过使用第 4 节中相同的离散化特征函数展开，人们得到与非线性扩散方程 (9.63) 相关的不变 Ergodic 度量

$$d^{nm}\mu(\varphi(x)) = (d\tau_{(0, \alpha, n, 2)} \mu(x)) \times e^{-\langle \beta V(\varphi(x)) \rangle} \quad (9.64)$$

## 9.6 附录 A：2D 中某些多项式波运动的存在性和唯一性结果

在本技术附录 A 中，我们给出了一个关于与 eq. (32) - 第 3 节首先以及与 eq. (53) - 第 3 节其次相关的 Hamilton 运动方程在无限体积极限和 $\alpha = 1$ 时的全局存在性和唯一性解的论证。关于二维情况，让我们等价地展示在域 $(-a, a) \times R^+$ 中相关连续非线性多项式波方程的弱存在性和唯一性。

$$\frac{\partial^2 U(x,t)}{\partial t^2} - \frac{\partial^2 U(x,t)}{\partial x^2} + g(U(x,t))^{2k-1} = 0 \quad (A-1)$$
$$U(-a, t) = U(a, t) = 0$$
$$U(x, 0) = U_0(x) \in H^1([-a, a]) \quad (A-2)$$
$$U_t(x, 0) = U_1(x) \in L^2([-a, a]) \quad (A-3)$$

让我们考虑下面给出的 eq. (A-2)- eq. (A-3) 的 Galerkin 逼近函数

$$\overline{U}_n(t) \equiv \sum_{l=1}^n U_l(t) \sin \left( \frac{l\pi}{a} x \right) \quad (A-4)$$

由于存在一个正的 $\gamma_0(a)$ 使得

$$\left( -\frac{d^2}{dx^2} \overline{U}_n, \overline{U}_n \right)_{L^2([-a, a])} \ge \gamma_0(a) (\overline{U}_n, \overline{U}_n)_{H^1([-a, a])} \quad (A-5)$$

我们对任何 $t$ 都有先验估计

$$0 \le \varphi(t) \le \varphi(0) \tag{A-6}$$

其中

$$\varphi(t) = \frac{1}{2} |\overline{U_n}(t)|_{L^2}^2 + \gamma_0(a) |\overline{U_n}|_{H^1}^2 + \frac{1}{2k} |\overline{U_n}|_{L^{2k}}^{2k} \tag{A-7}$$

作为边界 eq. (A-7) 的结果，对于任何给定的 $T$（带有 $A_1$ 常数），我们得到边界

$$\sup_{0 \le t \le T} \text{ess} |\overline{U_n}|_{H^1(-a, a)}^2 \le A_1 \tag{A-8}$$
$$\sup_{0 \le t \le T} \text{ess} |\overline{U_n}|_{L^{2k}(-a, a)}^{2k} \le A_2 \tag{A-9}$$
$$\sup_{0 \le t \le T} \text{ess} |\overline{U_n}|_{L^{2k}(-a, a)}^{2k} \le A_3 \tag{A-10}$$

通过 Banach-Hilbert 空间上弱紧性的常规函数分析定理，人们得到存在一个子序列 $\overline{U_n}(t)$，使得对于任何有限 $T$

$$\overline{U_n}(t) \xrightarrow{weak-star} \overline{U}(t) \text{ in } L^\infty([0, T], H^1(-a, a)) \tag{A-11}$$
$$\overline{U_n}(t) \xrightarrow{weak-star} \overline{\varphi}(t) \text{ in } L^\infty([0, T], L^2(-a, a)) \tag{A-12}$$
$$\overline{U_n}(t) \xrightarrow{weak-star} \overline{p}(t) \text{ in } L^\infty([0, T], L^{2k}(-a, a)) \tag{A-13}$$

此时我们观察到，对于任何 $p > 1$（带有 $A_1$ 常数）和 $T < \infty$，我们有以下关系

$$\int_0^T \|\overline{U_n}\|_{H^1(-a, a)}^p dt \le T(A_1)^p \Leftrightarrow \int_0^T \|\overline{U_n}\|_{L^{2k}(-a, a)}^p \le \tilde{A}_1 \tag{A-14}$$
$$\int_0^T \|\overline{U}\|_{L^{2k}(-a, a)}^p dt \le T(A_2)^p \Leftrightarrow \int_0^T \|\overline{U}\|_{L^{2k}(-a, a)}^p dt \le \tilde{A}_2 \tag{A-15}$$

因为我们有以下连续嵌入

$$H^1(-a, a) \hookrightarrow L^2(-a, a) \tag{A-16}$$
$$L^{2k}(-a, a) \hookrightarrow L^2(-a, a) \tag{A-17}$$

作为 Aubin-Lion 定理 ([4]) 的结果，人们直接得到在 $L^p((0,T), L^{2-\alpha}(a))$ 上的强收敛，以及解候选之间几乎处处点向相等

$$\overline{U_n} \rightharpoonup \overline{U}(t) = \overline{p}(t) = \int_0^t \overline{v}(s) ds \tag{A-18}$$

通过对偶 $(q,k)$ 应用 Hölder 不等式

$$\|U_n - \overline{U}\|_{L^q(-a,a)} \le \|U_n - \overline{U}\|_{L^2(-a,a)}^{1-\theta} \|U_n - \overline{U}\|_{L^{2k}(-a,a)}^\theta \tag{A-19}$$

其中 $0 \le \theta \le 1$

$$\frac{1}{q} = \frac{1-\theta}{2} + \frac{\theta}{2k} \tag{A-20}$$

特别是当 $q = 2k-1$ 时，人们在一般 Banach 空间 $L^\infty((0,T), L^{2k-1}(-a,a))$ 中得到 $U_n(t)$ 的强收敛，其中 $\overline{v} = \frac{1}{k} (\frac{3-2k}{2k-1})$

作为上述所得结果的结果，人们可以安全地对

$$C^\infty((0,T), L^2(-a,a))$$

取弱极限

$$\lim_{n \to \infty} \left\{ \frac{d^2}{dt^2} (\overline{U_n}, v)_{L^2(-a,a)} + \left( -\frac{d^2}{dx^2} \overline{U_n}, v \right)_{L^2(-a,a)} + g(\overline{U_n}^{2k-1}, v)_{L^2(-a,a)} \right\} = \frac{d^2}{dt^2} (\overline{U}, v)_{L^2(-a,a)} + \left( -\frac{d^2}{dx^2} \overline{U}, v \right)_{L^2(-a,a)} + g(\overline{U}^{2k-1}, v)_{L^2(-a,a)} = 0 \tag{A-21}$$

对于任何 $v \in C^\infty((0,T), L^2(-a,a))$

此时我们勾勒了一个相当严谨的论证来证明问题的唯一性。

让我们考虑有限函数的假设

$$a(x,t) = \frac{(\overline{U}^{2k+1}(x,t) - \overline{v}^{2k+1}(x,t))}{(\overline{U}(x,t) - \overline{v}(x,t))} \tag{A-22}$$

在域 $[0,\infty) \times (-a,a)$ 上基本有界，其中 $\overline{U}(x,t)$ 和 $\overline{v}(x,t)$ 表示 2D-多项式波方程 eq. (A-1)-eq. (A-3) 的两个假设解。可以直接看出，其差 $W(x,t) = (\overline{U} - \overline{v})(x,t)$ 满足 "线性" 波方程问题

$$\frac{\partial^2 W}{\partial t^2} - \frac{\partial^2 W}{\partial x^2} + (aW)(x,t) = 0 \tag{A-23}$$
$$W(0) = 0 \tag{A-24}$$
$$W_t(0) = 0 \tag{A-25}$$

此时我们观察到估计（其中 $H^1 \hookrightarrow L^2$！）

$$\frac{1}{2} \frac{d}{dt} \left( \frac{d}{dt} \|W\|_{L^2(-a, a)}^2 + \|W\|_{H^1(-a, a)}^2 \right) \le \|a\|_{L^\infty((0,T) \times (-a, a))} \times \left( \|W\|_{L^2(-a, a)} \times \left\| \frac{dW}{dt} \right\|_{L^2(-a, a)} \right) \le M \left( \left\| \frac{dW}{dt} \right\|_{L^2(-a, a)}^2 + \|W\|_{L^2(-a, a)}^2 \right) \le M \left( \left\| \frac{dW}{dt} \right\|_{L^2(-a, a)}^2 + \|W\|_{H^1(-a, a)}^2 \right) \tag{A-26}$$

在应用 Gronwall 不等式后，这给出了

$$\left( \frac{d}{dt} \|W\|_{L^2(-a, a)}^2 + \|W\|_{H^1(-a, a)}^2 \right)(t) \le \left( \left\| \frac{dW}{dt} \right\|_{L^2(-a, a)}^2(0) + \|W\|_{H^1(-a, a)}^2(0) \right) = 0 \tag{A-27}$$

这证明了问题的唯一性，前提是尚未证明的假设：在二维情况下（至少对于紧支撑无限可微初始条件

$$\sup_{x \in (-a, a) \atop t \in (0, \infty)} \|a(x,t)\| \le M. \tag{A-28}$$

因此预期（但未证明）相关不变度量将由以下给出

$$\int_{-a}^a dv \left\{ \int_{D'((0,1))} \frac{d}{(-\frac{d^2}{dx^2})^{-1}} \mu[X](\sigma) e^{-\beta \int_0^a f_v^c(X(\sigma)^{2\alpha} d\sigma)} F(X(\sigma)) \right\}. \tag{A-29}$$

这里形式分布算子 $(-\frac{d^2}{dx^2})^{-1}$ 通过规则作用于 $D((0,1))$ 到 $D'((0,1))$

$$\left( -\frac{d^2}{dx^2} \right)^{-1} : D((0,1)) \longrightarrow D'_{(-\frac{d^2}{dx^2})^{-1}}((0,1)) \quad f \longrightarrow T[f] \tag{A-30}$$

即

$$T[f](g) = T_{(-\frac{d^2}{dx^2})^{-1} f}(g) = \int_0^1 \int_0^1 \left( f(s) \left( -\frac{d^2}{dx^2} \right)^{-1} (s,t)g(t) \right) dsdt. \tag{A-31}$




请注意，通过 Minlos 定理，已严格证明（[4]）：

\(\exp \left\{ -\frac{1}{2} Tr\left( -\frac{i}{\hbar \delta x} \right)^{-1} (J) \right\} = \int_{D^\prime((0,1))} d_{- \frac{i}{\hbar \delta x} - \mu(X)} \exp \left\{ i X(J) \right\} .\)

(A-32)

上述显示公式是我们对本论文第 4 节最后评论的数学重述。

## 9.7 附录 B：量化波传播的遍历定理

在本附录 B 中，我们打算展示我们关于量子统计案例的结果，仅为了完整地阐述我们的思想和所提数学技术。

在量子理论中，运动方程是关于给定固定自伴哈密顿算子 \(\hat{H}_{op}(\hat{p}_i, \hat{q}_i)\) 的算子方程

\(\frac{d\hat{q}_i(t)}{dt} = \frac{i}{\hbar}[\hat{H}_{op}, \hat{q}_i](t)\) (B-1)

\(\frac{d\hat{p}_i(t)}{dt} = \frac{i}{\hbar}[\hat{H}_{op}, \hat{p}_i](t).\) (B-2)

附加初始算子条件

\(\hat{q}_i(0) = \hat{q}_i^{(0)}; \quad \hat{p}_i(0) = \hat{p}_i^{(0)}.\) (B-3)

完全按照本论文第 3 节的方法，时间演化量子力学算子 \(\hat{L}\) 的自伴无穷小生成元满足迹类算子 \(\hat{f}(\hat{p}_i, \hat{q}_i)\) 系统可观测量代数上的量子力学泊松括号。即

\(L(\hat{f}(\hat{p}_i, \hat{q}_i)) = \hat{f}([\hat{p}_i, \hat{q}_i], \hat{H}_{op}).\) (B-4)

再次对在范数拓扑下作用于迹类算子系统可观测量的线性泛函 \(\hat{\eta}_T\) 的算子核施加加性有界算子玻尔兹曼行为，对于由迹类算子 \(\hat{\mathcal{O}}(\hat{p}^i, \hat{q}^i)\) 描述的给定量子力学系统可观测量，得到 *N*-粒子量子力学遍历定理（[12], [13]）

\(\lim_{T \to \infty} \frac{1}{T} \left\{ \int_0^T Tr\{\hat{\mathcal{O}}(\hat{p}(t), \hat{q}(t))\} dt \right\}\)

\(= Tr_{(\mathcal{H} \otimes \mathcal{H} \otimes \dots \mathcal{H})_n} \left\{ e^{-\beta R(\hat{p}_i, \hat{q}_i)} \hat{\mathcal{O}}(\hat{p}_i, \hat{q}_i) \right\} Tr_{(\mathcal{H} \otimes \mathcal{H} \otimes \dots \mathcal{H})_n} \left\{ e^{-\beta R(\hat{p}_i, \hat{q}_i)} \right\}.\) (B-5)

对于与公式 (A-32)-(B-3) 相关的二次量化 Klein-Gordon 场，波场具有算子展开

\(\hat{U}(x,t) = \sum_{i=1}^N \hat{q}_i(t) \phi_i(x). \quad \text{(B-6)}\)

这里 \(\hat{q}_i(t)\) 是作用于 \(N\) 自由粒子希尔伯特空间 \((\mathcal{H} \otimes \mathcal{H} \dots . \mathcal{H})_N\) 的算子，\(\phi_i(x)\) 是 \(T_{(\Omega, \alpha, m^2)}\) 算子的特征函数（参见公式 (A-36)-(B-6)）。

如同在本论文正文中所做的那样，对于量子遍历定理，得到玻色子 Bell 泛函积分表示 [(11)]

\(\lim_{T \to \infty} \left\{ \int_0^T Tr \{ \hat{\mathcal{U}}(\hat{U}(x,t)) \} dt \right\}\)
\(= \lim_{N \to \infty} \left\{ \lim_{T \to \infty} \int_0^T Tr \{ \hat{\mathcal{U}}(\hat{q}_1(t), \dots, \hat{q}_N(t)) \} dt \right\}\)
\(= \frac{1}{2} \left\{ \int_{L^2((0,\beta] \times \mathbb{R}^D)} d(-\frac{d^2}{dt^2} + T_{\Omega, \alpha, m^2}^{-1}) \cdot \mu(\phi(x,t)) \right.\)
\(\left. \times \exp \left\{ - \left[ \int_0^\beta \left( \int_{\mathbb{R}^D} V(\phi(x,t)) d^D x \right) dt \right] \right\} \times \mathcal{O}(\phi(x,t)) \right\}. \quad \text{(B-7)}\)

这里柱测度 \(d(-\frac{d^2}{dt^2} + T_{\Omega, \alpha, m^2}^{-1}) \cdot \mu(\phi(x,t))\) 由其生成泛函定义

\(Z(j) = \exp \left\{ - \frac{1}{2} \left\langle j, \left( -\frac{d^2}{dt^2} + T_{\Omega, \alpha, m^2}^{-1} \right)^{-1} j \right\rangle_{L^2((0,\beta] \times \mathbb{R}^D)} \right\}\)
\(= \int_{(-\frac{d^2}{dt^2} + T_{\Omega, \alpha, m^2}^{-1})} d\mu(\phi(x,t)) \exp \{ i \langle \phi(x,t), j(x,t) \rangle_{L^2((0,\beta] \times \mathbb{R}^D)} \}. \quad \text{(B-8)}\)

请注意，我们有如下界

\(Tr_{L^2((0,\beta] \times \mathbb{R}^D)} \left\{ \left( -\frac{d^2}{dt^2} + T_{\Omega, \alpha, m^2}^{-1} \right)^{-1} \right\}\)
\(\le \sum_{n=0}^\infty \left[ \left( m^2 + \frac{n^2 \pi^2}{\beta^2} \right)^{-[2\alpha + \frac{D}{2}]} \right] \times \frac{1}{2} B \left( \frac{D}{2}, \alpha - \frac{D}{2} \right) < \infty \quad \text{(B-9)}\)

该级数在 \(\alpha > \frac{D}{2}$ 时收敛，如所假设。

量子案例的更详细分析将在其他地方发表。

## 9.8 附录 C：广义平稳随机过程遍历定理的严格数学证明

让我们首先考虑概率空间 \(\{\Omega, d\mu(\lambda), \lambda \in \Omega\}\) 上的广义意义连续平稳实值过程 \(\{X(t), -\infty < t < \infty\}\)。这里 \(\Omega\) 是事件空间，\(d\mu(\lambda)\) 是基础概率测度。

众所周知，上述广义平稳过程总可以用希尔伯特空间 \(\{L^2(\Omega), d\mu(\lambda)\}\) 上的单元群来表示。即 [在工程术语中，平方平均意义下]

\(X(t) = U(t)X(0) = \int_{-\infty}^{+\infty} e^{iut} d(E(u)X(0)) = e^{iHt}(X(0))\) (C-1)

这里我们使用了著名的谱 Stone 定理，将相关的时间平移单元群用谱过程 \(dE(u)X(0)\) 重写，其中 \(H\) 表示单元群 \(U(t)\) 的无穷小生成元。我们还假设由 \(X(t)\) 过程生成的 \(\sigma\)-代数是整个测度空间 \(\Omega\)，且 \(X(t)\) 是一个可分过程。

因此，让我们考虑希尔伯特（完备）空间 \(\{L^2(\Omega), d\mu(\lambda)\}\) 上的以下线性连续泛函——即 \(\Omega\) 上平方可积随机变量的空间

\(L(Y(\lambda)) = \lim_{T \to \infty} \frac{1}{2T} \int_{-T}^{T} dt E\{Y(\lambda) \overline{X(t, \lambda)}\}.\) (C-2)

通过直接应用 R.A.G.E. 定理，即：

\(\begin{aligned} L(Y(\lambda)) &= \int_{\Omega} d\mu(\lambda) Y(\lambda) \left\{ \lim_{T \to \infty} \frac{1}{2T} \int_{-T}^{T} dt e^{-iut} \overline{d(E(u)X_0(\lambda))} \right\} \\ &= \lim_{T \to \infty} \frac{1}{2T} \int_{-T}^{T} E\{Ye^{-iHt}\overline{X}\} dt \\ &= \int_{\Omega} d\mu(\lambda) Y(\lambda) \overline{dE(0)X(0, \lambda)} \\ &= E\{Y(\lambda) \overline{P_{\text{Ker}(H)}(X(0, \lambda))}\}. (C-3) \end{aligned}\)

这里 \(P_{\text{Ker}(H)}\) 是单元群无穷小生成元 \(H\) 的核上的（正交投影）（参见公式 (C-1)）。

通过直接应用希尔伯特空间上线性泛函的 Riesz 表示定理，可以看出 \(\overline{P_{\text{Ker}(H)}(X(0))} d\mu(\lambda)\) 是与遍历定理陈述相关的所寻求的时间独立遍历不变测度，即：对于任何平方可积的时间独立随机变量 \(Y(\lambda) \in L^2(\Omega, d\mu(\lambda))\)，我们有遍历结果 \((X(0, \lambda) = X(0)\)。

\(\lim_{T \to \infty} \frac{1}{2T} \int_{-T}^T dt E\{X(t)|\overline{Y}\} = E\{P_{\text{Ker}(H)} (X(0))|\overline{Y}\}.\) (C-4)

一般而言，对于任何实有限博雷尔函数，预期得到如下结果（此处未证明）

\(\lim_{T \to \infty} \frac{1}{2T} \int_{-T}^T dt E\{f(X(t))|\overline{Y}\} = E\{P_{\text{Ker}(H)} f(X(0))|\overline{Y}\}.\) (C-5)

对于自相关过程函数，对于固定的平移时间 \(\zeta\)（滞后时间），我们仍有如下结果，这是公式 (C-1) 或过程平稳性性质的直接后果

\(\lim_{T \to \infty} \frac{1}{2T} \int_{-T}^T dt E\{X(t)X(t+\zeta)\} = E\{X(0)X(\zeta)\}.\) (C-6)

需要注意的是，遍历时间平均公式 (C-4)-(C-6) 内部仍包含概率平均。请读者注意，为了得到通常的遍历型定理结果——即公式左侧没有概率平均 \(E\)——我们按[概率教科书中通常做法]分析下列单样本随机变量的概率收敛性[例如]

\(\eta_T = \frac{1}{2T} \int_{-T}^T f(X(t)) dt\) (C-7)

\(R_T(\zeta) = \frac{1}{2T} \int_{-T}^T dt X(t)X(t+\zeta).\) (C-8)

可以直接证明，如果 \(E\{f(X(t))f(X(t+\zeta))\}\) 是关于时间滞后的有界函数，或者，如果下面写出的方差在 \(T \to \infty$ 时趋于零

\(\sigma_T^2 = \lim_{T \to \infty} \frac{1}{4T^2} \int_{-T}^T dt_1 \int_{-T}^T dt_2 E\{X(t_1)X(t_1+\zeta)X(t_2)X(t_2+\zeta) - E\{X(t_1)X(t_1+\zeta)\}E\{X(t_2)X(t_2+\zeta)\}\} = 0,\) (C-9)

则由公式 (C-7)-(C-8) 给出的随机变量在 \(T \to \infty$ 时收敛到公式 (C-4)-(C-6) 的左侧，从而产生关于广义总体概率平均相等性的遍历定理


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

# 关于标量波运动的费曼-卡克路径积分表示的说明

我们提出了可变介质上标量波运动的费曼-卡克路径积分表示。其主要新颖之处在于，它们在趋于无穷小的连续函数空间上具有严格的数学有效性，同时固有地具有因果波场传播的物理性质，从而在数学上解决了该领域长期存在的自动导致因果波传播的问题。

## 10.1 引言

众所周知，严格的费曼-卡克表示为扩散线性问题提供了 $L^2(R^N)$ 解（[1]）。尚不清楚的是如何将费曼-卡克路径积分推广到双曲问题，其中控制偏微分方程关于时间为二阶。尽管已有多次尝试试图得出某些数学上可行的结果，但这些尝试均未产生在路径积分方案中已内置因果（滞后）波传播的路径积分表示。

本文旨在探索费曼-卡克表示，即特罗特-卡托定理，但现在是在 Banach 空间 $E = C_0(R^N)$ 的背景下，通过使用时间上的拉普拉斯变换，提出与一般介质中具有空间变折射率的线性波方程相关的柯西问题的因果费曼-维纳路径积分表示。这些研究在第 2 节和附录 A 中介绍。在附录 B、C、D、E 中，我们提出了一些结果，这些结果可能有助于从计算角度理解我们提出的用于具有变系数的线性波方程的因果费曼-维纳路径积分。

## 10.2 关于路径积分表示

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



我们作为数学假设添加了这样的条件：\(\psi(z, \cdot)\) 是来自紧支集函数傅里叶变换的解析函数（一种“频率”受限的有限信号 - [2]）

```
\(\psi(z, \vec{r}) = \mathcal{F}_{\omega \to z}^{-1}[\tilde{\psi}(\omega, \vec{r})] = \frac{1}{\sqrt{2\pi}} \int_{-\Lambda}^{\Lambda} e^{-i\omega z} \tilde{\psi}(\omega, \vec{r}) d\omega. \quad (10.25)\)
```

这里 \(\Lambda\) 使得 \(\text{supp } \tilde{\psi}(\omega, \cdot) \subset [-\Lambda, \Lambda]\)。

因此，方程 (10.24) 的运算解由数学上定义良好的表达式给出（请注意现在在希尔伯特空间 \(L^2(R^2)\) 意义下的函数相等性）

```
\(\tilde{\psi}(\omega, \vec{r}, \vec{r}') \stackrel{L^2(R^2)}{=} i^+ + i e^{+i\omega z'} \left\{ \vec{r} \left| \left[ \left( \frac{1}{2} \Delta - (V - \omega) \right)^{-1} \right] \right| \vec{r}' \right\}\)
\+ i e^{i\omega z'} \left\{ \int_0^\infty d\zeta \left\langle \vec{r} \left| \left( \exp \zeta \left( \frac{1}{2} \Delta - (V - \omega) \right) \right) \right| \vec{r}' \right\rangle \right\}
```

```
\(L^2(R^2) \stackrel{=}{+} i e^{i\omega z'} \left\{ \int_0^\infty d\zeta e^{-\zeta \zeta} \left[ \int_{\vec{r}(0)=\vec{r}^\prime}^{\vec{r}(\zeta)=\vec{r}} D\vec{r}[\sigma(\alpha)] \right. \right.\)
\(\left. \times \exp \left( -\frac{1}{2} \int_0^\zeta \left( \frac{d\vec{r}}{d\sigma}(\sigma) \right)^2 d\sigma \right) \right.\)
\(\left. \times \exp \left( -\int_0^\zeta V(\vec{r}(\sigma)) d\sigma \right) \right] \right\} \quad (10.26)\)
```

在深度相关记法中，我们将方程 (10.26) 重写为更不变的形式

```
\(\psi[(z, \vec{r}), (z', \vec{r}')]\)
\(= i \frac{1}{\sqrt{2\pi}} \left\{ \int_{-\Lambda}^{\Lambda} d\omega e^{-i\omega(z-z')} \left[ \int_0^\infty d\zeta e^{+i\omega\zeta} \right. \right.\)
\(\left. \times \left( \int_{\vec{r}(0)=\vec{r}^\prime}^{\vec{r}(\zeta)=\vec{r}} D\vec{r}[\sigma(\alpha)] \exp \left( -\frac{1}{2} \int_0^\zeta \left( \frac{d\vec{r}}{d\sigma} \right)^2 (\sigma) d\sigma \right) \right. \right.\)
\(\left. \left. \times \exp \left( -\int_0^\zeta V[\vec{r}(\sigma)] d\sigma \right) \right] \right] \right\}. \quad (10.27)\)
```

由于截断 \(\Lambda\) 是一个有限数，可以应用 Fubini 定理交换 \((\omega, \zeta)\) 积分，从而得到对于至少 \(V(\vec{r}) \in L^2(R^2) + L^\infty(R^2)\) 的更不变的数学严格路径积分表示。

现在如果正式地取去截断的极限 \(\Lambda \to \infty\)，就可以获得下面写出的完整的费曼-卡克路径积分表示。

$$
\lim_{\Lambda \to \infty} \left[ -\frac{1}{\sqrt{2\pi}} \left( \frac{e^{-\Lambda \zeta} e^{-i\Lambda \omega} (1 - e^{2\Lambda \zeta} e^{2i\Lambda \omega})}{(\zeta + i\omega)} \right) \right] := D^{(\mathbb{C})}(\delta((z - z') + i\zeta) . \quad (10.28-a)
$$

因此得到

$$
\psi((z, \vec{\tau}), (z', \vec{\tau}')) = +i \left\{ \int_0^\infty d\zeta \, \delta((z - z') + i\zeta) \right. \times \left[ \int_{\vec{\pi}(0)=\vec{r}'}^{\vec{\pi}(\zeta)=\vec{r}} D^F[\vec{\pi}(\sigma)] \exp \left( -\frac{1}{2} \int_0^\zeta (\frac{d\vec{r}}{d\sigma})^2(\sigma) d\sigma \right) \right. \times \left. \exp \left( -\int_0^\zeta V[\vec{\pi}(\sigma)] d\sigma \right) \right] \right\}. \quad (10.28-b)
$$

如果我们现在通过数学形式关系引入纯虚 \(\sigma\)-时间的形式参数化路径（从而得到所谓的费曼“量子”路径！）

$$
\bar{R}(\sigma) := \bar{\pi}(-i\sigma) \quad (10.29)
$$

就得到通常的运算符号化费曼路径积分，其中我们重新引入了 \(K\)-参数（见准轴方程 (10.22)）

```
\psi((z, \vec{\tau}); (z', \vec{\tau}')) = \int_{\vec{\pi}(iz)=\vec{r}'}^{\vec{\pi}(iz)=r''} D^F[\vec{\pi}(\sigma)] \exp \left( -\frac{1}{2} \int_{iz'}^{iz} (\frac{d\vec{r}}{d\sigma})^2(\sigma) d\sigma \right) \times \exp \left( -\int_{iz'}^{iz} V[\vec{\pi}(\sigma)] d\sigma \right) = \int_{\bar{R}(\zeta)=\vec{r}'}^{\bar{R}(\zeta)=\vec{r}} D^F[\bar{R}(\sigma)]
\times \exp \left( +iK \int_{z'}^z \frac{1}{2} \left( \frac{d\vec{R}(\sigma)}{d\sigma} \right)^2 d\sigma \right)
\times \exp \left( -iK \int_{z'}^z V(R(\sigma)) d\sigma \right) . (10.30)
```

对于势 \(V(\vec{r}, x)\) 的深度相关完整情况，只需遵循 R.P. 费曼，在费曼-卡克路径积分方程 (10.28) 中引入 z-有序乘积

```
\psi((z, \vec{\sigma}); (z', \vec{\sigma}')) = +i \left[ \int_0^\infty d\zeta \delta((z - z') + i\zeta) \right.
\times \int_{\vec{R}(0) = \rho'}^{\vec{R}(\zeta) = \rho} D^F[\vec{R}(\sigma)] \exp \left( -\frac{1}{2} \int_0^\zeta \left( \frac{d\vec{r}}{d\sigma} \right)^2 (\sigma) d\sigma \right)
\times T_\sigma \left\{ \exp \left( - \int_0^\zeta V(\vec{R}(\sigma)) d\sigma \right) \right\} \right] . (10.31)
```

或者在方程 (10.30) 的通常符号化费曼路径积分记法中

```
\psi((z, \vec{\sigma}); (z', \vec{\sigma}'))
= \{ \int_{\vec{R}(z) = \rho'}^{\vec{R}(z) = \rho''} D^F[\vec{R}(\sigma)] \exp \left( +iK \int_{z'}^z \frac{1}{2} \left( \frac{d\vec{R}(\sigma)}{d\sigma} \right)^2 d\sigma \right)
\times T_\sigma \left( \exp \left( -iK \int_{z'}^z V(R(\sigma), \vec{\sigma}) d\sigma \right) \right) . (10.32)
```

这里 \(T_\sigma(...)\) 表示 \(\vec{\sigma}\)-有序乘积运算。\(^2\)

\(^2\)此时读者不应忘记，纯符号化的费曼路径积分仅仅是真正数学有意义对象方程 (10.28-b) 的一串形式符号。

作为教学评论，让我们强调去截断 \(\Lambda \to \infty\) 的严格数学证明。

在参考文献 [1] 的严格数学记法中，用维纳路径积分，我们在 \(L^2(R^2)\) 中定义正二次型

```
\langle f, Q_\lambda^{2-z} g \rangle L^2(R^2)
:= \frac{1}{\sqrt{2\pi}} \{ \int_{-\Lambda}^\Lambda d\omega e^{-i\omega(z-z')} \times \int d\zeta e^{i\omega\zeta}
```

```
x \left[ \int d^W_{\mu} \overline{\mu}[\vec{\sigma}(f)] \hat{f}(\vec{\sigma}(f)) \right. \left. \exp \left( - \int_0^\zeta V(\vec{\tau}(\sigma)) d\sigma \right) g(\vec{\tau}(\zeta)) \right] \}, \quad (10.33)
```

可以证明 \(Q^{\infty}_{z=-z'}\) 是一个可闭半有界二次型。因此存在一组自伴算子 \(\mathcal{H}^{(\Lambda)}\)，使得

```
(f, Q^{\Lambda}_{z=-z'})g)_{L^2(R^2)} = (f, \exp(-(z-z')\mathcal{H}^{(\Lambda)})g)_{L^2(R^2)}.
```

进一步推进，可以证明 \(\mathcal{H}^{(\Lambda)}\) 在强解像意义下收敛到唯一的自伴算子 \(\mathcal{H}^{(\infty)}\)。现在可以看到，费曼路径积分是著名的 E. Nelson 路径积分表示（见 [1] 中的第二个参考文献），用于由 \(\mathcal{H}^{(\infty)}\) 生成的通常 Stone 单酉群

```
(f, Q^{\infty}_{z=-z'})g)_{L^2(R^2)} = \text{Equation (10.30)}. \quad (10.34)
```

作为最后的评论，在一定程度上面向我们上面写出的拟议的费曼-卡克路径积分表示的蒙特卡洛（随机评估），值得注意的是，通过定义一个前势 \(W(x)\)，使其满足一阶弛豫偏微分方程

```
\sum_{t=1}^N \left( \frac{\partial \Phi}{\partial x^t} \frac{\partial \Phi}{\partial x^t} \right) = V(x) \quad (10.35)
```

其中 \(V(x)\) 是 \(C^1(R^N)\) 上的给定势函数，那么我们有常微分随机 Stratonovich 方程组 ([4], [7]) 的解 [注意所有费曼-卡克路径积分都应通过著名的费曼中点规则微积分与随机 Stratonovich 微积分相关联]

```
d_{Strat}X^t(t) = \frac{\partial \Phi}{\partial x^t}(X^t(t))dt + \overbrace{d\vec{W}^t}^{R^N\text{-Brownian drift}} \\ X'(0) = x^i \quad (10.36)
```

定义了一个具有（时间不变）过渡密度的扩散过程，由以下费曼-维纳路径积分 ([4], [5]) 明确给出

```
p((x',0), (y',t)) = \exp(\Phi(x) - \Phi(y)) \\ \times \left\{ \int_{X'(0)=x'}^{X'(t)=y'} \mathcal{D}^F[X'(\sigma)] \exp \left[ -\frac{1}{2} \int_0^t \left( \frac{dX'}{d\sigma} \right)^2 d\sigma - \int_0^t V(X'(\sigma)) d\sigma \right] \right\}. \quad (10.37)
```





## 10.3 附录 A：声学案例

本附录作为本笔记主体部分的补充性内容，旨在为标量波传播写出路径积分表示，适用于密度和速度均可变的更真实介质，并对物理声学标量波传播进行建模（[3]）- 第二参考文献。

在此更一般的现实声学案例中，控制动态波方程初值问题采用以下形式

$$\frac{1}{C^2(x)} \frac{\partial^2}{\partial t^2} P(x,t) = \frac{1}{2} \Delta P(x,t) - \vec{\nabla}(\ell n \rho(x)) \cdot \vec{\nabla} P(x,t) + \frac{F(x,t) - C^2(x)}{K(x)}.$$
(A-1)

此处 \(\rho(x)\) 为空间变化的介质密度，\(K(x)\) 为相关的应力-应变体积模量（均由严格正连续函数建模）。动态变量标量波场为非平衡压力场，而非通常的介质矢量位置（[5]）。

在接下来的内容中，我们将处理更一般的波方程初值问题，现在是在希尔伯特空间 \(L^2(R^N)\) 中，尽管点向班纳赫空间 \(C_0(R^N)\) 可以像本笔记第一部分所做的那样直接处理，但现在初始数据位于更受限的函数空间 \(C_0(R^N)\) 上。

$$\frac{1}{C^2(x)} \frac{\partial^2 U}{\partial t^2}(x,t) = \left[ -\frac{1}{2}(-i\vec{\nabla}_x - \vec{a}(x))^2 - V(x) \right] U(x,t) + F(x,t)$$
$$U(x,0) = f(x) \in L^2(R^N)$$
$$U_t(x,0) = g(x) \in L^2(R^N).$$
(A-2)

注意，方程 (A-1) 可以通过明显的识别写成“测距不变”形式的方程 (A-2)

$$\vec{a}(x) = -i(\vec{\nabla}(\ell n \rho))(x)$$
$$V(x) = \frac{1}{2}(||\vec{\nabla}(\ell n \rho)||_{R^N}^2(x) - \frac{1}{2}(\Delta \ell n \rho)(x))$$
(A-3)

此处所有外部输入（\(\vec{a}, V, \ell, g\)）均为 \(L^2(R^N)\) 上的函数对象，且外部源 \(F(x,t)\) 关于时间 \(t\) 的拉普拉斯变换 \(\tilde{F}(x,s)\) 对每个固定的 \(s\) 均属于 \(L^2(R^N)\)。

我们现在有关于逆拉普拉斯变换算子核的标准结果（[1]，第 V 章）

$$\left\langle x \left| \left[ \left( \frac{1}{2}(-i\vec{\nabla} + \vec{a})^2 + V \right) + \frac{s^2}{C^2(x)} \right]^{-1} \right| y \right\rangle$$
$$L^2(R^{N'}) \cong \int_0^\infty d\zeta \left\{ \int_{\vec{X}(0)=y}^{\vec{X}(\zeta)=x} D^F[\vec{X}(\sigma)] \exp \left( -\frac{1}{2} \int_0^\zeta \left( \frac{d\vec{X}}{d\sigma} \right)^2 (\sigma) \right) \right. \times \exp \left[ -i \int_0^\zeta \vec{a}(\vec{X}(\sigma)) \frac{d\vec{X}}{d\sigma}(\sigma) - \frac{i}{2} \int_0^\zeta (\text{div } \vec{a})(\vec{X}(\sigma)) d\sigma \right. \left. \left. - \int_0^\zeta V(\vec{X}(\sigma)) d\sigma - s^2 \int_0^\zeta \frac{d\sigma}{C^2(\vec{X}(\sigma))} \right] \right\} (A-4)$$

用原始物理介质参数密度表示，可写成如下形式

$G(x, x_s, L^2(R^{N'})) \cong \int_0^\infty d\zeta \left[ \int_{\vec{X}(0)=y}^{\vec{X}(\zeta)=x} D^F[\vec{X}(\sigma)] \exp \left( -\frac{1}{2} \int_0^\zeta \left( \frac{d\vec{X}}{d\sigma}(\sigma) \right)^2 d\sigma \right) \right. \times \left( \frac{p(y)}{p(x)} \right) \times \exp \left( -s^2 \int_0^\zeta \frac{d\sigma}{C^2(\vec{X}(\sigma))} \right) \times \exp \left( +1 \int_0^\zeta (\Delta \ell n p)(\vec{X}(\sigma)) d\sigma \right) \times \exp \left( -\frac{1}{2} \int_0^\zeta ||(\vec{\nabla} \ell n p)||^2 (\vec{X}(\sigma)) d\sigma \right) \right] (A-5)$

此处我们使用了 Stratonovich 公式来实现所需的随机分部积分

$\int_0^\zeta (\vec{\nabla} \ell n p)(\vec{X}(\sigma)) \frac{d\vec{X}}{d\sigma}(\sigma) = \ell n p(\vec{X}(\zeta)) - \ell n p(\vec{X}(0)). (A-6)$

值得回顾的是，如果使用 Itô 随机微积分规则来定义 Feynman-Kac-Wiener 路径积分方程 (A-5) 所依赖的随机积分，在存在向量势 \(\vec{a}\) 时可能导致错误的波方程（参见第一参考文献-[3]）。因此，当涉及外部向量场 \(\vec{a}(x)\) 时，实际上是在路径积分中使用 Stratonovich 处方。即使不是这种情况，换句话说：如果路径积分中仅有标量势，那么使用 Stratonovich-Feynman 温和点规则还是后向 Itô 处方都无所谓。它们在路径积分领域在数学上是等价的。

另一个需要指出的重要点是，方程 (A-5) 中的等式必须在 \( L^2(R^N) \) 中以弱意义理解。具体来说，对于任意向量对 \( (f, g) \in L^2(R^N) \)，都有弱等式

```
\(\langle f | G(x, y, s) | g \rangle\)
\(= \langle f | \text{Path integral expression on the right-hand side of Equation (A-5)} | g \rangle.\) (A-7)
```

## 10.4 附录 B：波传播稳定数值的玩具模型

让我们先考虑一维 \( R^1 \) 中以下速度介质可变波方程来开始本附录（推广到高维空间是直接的（[2]）

```
\(\frac{\partial^2 U}{\partial t^2}(x, t) = \frac{d}{dx} \left( C^2(x) \frac{dU}{dx} \right)\)
\(U(x, 0) = f(x) \in L^2(R)\)
\(U_t(x, 0) = g(x) \in L^2(R).\) (B-1)
```

通过将方程 (B-1) 重写为一阶系统

```
\(\frac{\partial}{\partial t} \begin{pmatrix} U \\ \pi \end{pmatrix}(x, t) = i \begin{pmatrix} 0 & 1 \\ -\frac{d}{dx}(C^2(x)\frac{d}{dx}) & 0 \end{pmatrix} \begin{pmatrix} U \\ \pi \end{pmatrix}(x, t)\)
\(U(x, 0) = f(x)\)
\(\pi(x, 0) = g(x)\) (B-2)
```

对于每个固定的 \( t \)，通过 Stone 定理（[2]）给出了在 \( C([0, t], L^2(R)) \) 中的（弱意义）运算解

```
\(\begin{pmatrix} U \\ \pi \end{pmatrix}(x, t) \in C([0, t], L^2(R)) = \left\{ \exp \left( it \begin{bmatrix} 0 & 1 \\ -\frac{d}{dx}(C^2(x)\frac{d}{dx}) & 0 \end{bmatrix} \right) \right\} \begin{pmatrix} f \\ g \end{pmatrix}(x).\) (B-3)
```

然而，在大多数计算机建模中，初始数据 \( (f, g) \) 是某种“带限”过程。例如，由于 \( -\frac{d}{dx}(C^2(x)\frac{d}{dx}) \) 是 \( L^2(R) \) 上的自伴算子，它具有谱表示

```
\(\langle h, -\frac{d}{dx}(C^2(x)\frac{d}{dx})f \rangle_{L^2(R)} = \int_{-\infty}^{+\infty} \lambda \langle h, dE(\lambda)f \rangle_{L^2(R)}.\) (B-4)
```

因此，应考虑所有属于有限谱范围的初始数据，即，存在 \(\Lambda > 0\)，使得

```
E([-\Lambda, \Lambda])f = f
E([-\Lambda, \Lambda])g = g.
(B-5)
```

所谓有限能量物理初始数据（[2]）。对于缓慢变化的介质速度，可以将谱参数 \(\Lambda\) 取为波向量 \(k\)。

由于在这些固定有限能量的稳定子空间上，方程 (B-3) 中的生成算子群实际上是一个有界算子。因此，对于短时间传播，有严格的结果

```
\left( \frac{U}{\pi} \right)(x, t + \Delta t) - \left( \frac{U}{\pi} \right)(x, t) \stackrel{t \to 0}{=}
i \left( \pi(x, t) \Delta t \left( \frac{U(x + \Delta x, t) + U(x - \Delta x, t) - 2U(x, t)}{(\Delta x)^2} C^2(x) \Delta 2C'(x) C(x) \right) \right.
\times \left( \frac{U(x + \Delta x, t) - U(x, t)}{\Delta x} \right) \Delta t \right).
(B-6)
```

此处

```
U(x, 0) = f(x)
\pi(x, 0) = g(x).
(B-7)
```

引入离散时空 \(R^1 \Leftrightarrow (n\Delta); [0, t] \Leftrightarrow (m\delta); U(n\Delta, m\delta) = U_n^m; \pi(n\Delta, m\delta) = \pi_n^m; U(n\Delta, 0) = f^{(\lambda)}(n\Delta); \pi(n\Delta, 0) = g^{(\lambda)}(n\Delta)\) 后，得到控制离散动态的差分方案

```
\pi_n^{m+1} = i \left[ \left( \frac{C^2(n\Delta) \cdot \delta}{\Delta^2} \right) (U_{n+1}^m + U_{n-1}^m - 2U_n^m) \right.
+ \left. \left( \frac{2C'(n\Delta)C(n\Delta) \cdot \delta}{\Delta} (U_{n+1}^m - U_n^m) \right) \right] + \pi_n^m,
(B-8)
```

该方案在冯·诺依曼稳定性准则下是稳定的，适用于满足“不确定性关系”的网格间距 \((\Delta, \delta)\)

```
\left( \max_{x \in R} |C^2(x)| \right) \frac{\delta}{\Delta^2} < 1
(B-9)
```

```
\Leftrightarrow \Delta t < \frac{1}{(\Delta x)^2 |C^2(x)|_{L^\infty(R)}}.
(B-10)
```





## 10.5 附录 C

在这个有些“高级微积分”的附录中，我们详细展示了如何借助 L. Schwartz 分布理论，在常速波场中对 $R^3$ 上的标量波方程的经典柯西问题进行求解

$$
\frac{1}{C^2} \frac{\partial^2}{\partial t^2} U(x,t) = \Delta U(x,t) + F(x,t) \quad \in S'(R^3 \times R) \\
U(x,0) = f(x) \in S(R^3) \\
U_t(x,0) = g(x) \in S(R^3). \quad (C-1)
$$

由于傅里叶变换在快速衰减分布空间 $S'(R^3)$ 上是拓扑同构，人们很容易得到波场作为 $S'(R^3)$ 上分布的 $L^1_{loc}(R^3 \times R^+)$ 核。即：

$$
\mathcal{F}_{x \to k}[U(x,t)] := \hat{U}(k,t) \stackrel{S'(R^3)}{=} \hat{U}(k,t) \cos(Ct|k|) + \frac{\hat{g}(k) \sin(Ct|k|)}{C|k|} \\
-C^2 \left\{ \int_0^t \frac{\sin(C|k|(t-t'))}{C|k|} \hat{F}(k,t) \right\}. \quad (C-2)
$$

由于在 $S'(R^3)$ 意义下，我们有傅里叶变换公式

$$
\mathcal{F}^{-1} \left[ \frac{\sin(Ct|k|)}{C|k|} \right] \stackrel{S'(R^3)}{=} \frac{1}{2C|x|} \{ \delta(Ct-|x|) - \delta(Ct+|x|) \} := h_1(|x|,t) \quad (C-3)
$$

$$
\mathcal{F}^{-1}[\cos(Ct|x|)] \stackrel{S'(R^3)}{=} \sqrt{\frac{\pi}{2}} \frac{1}{C \cdot |x|} \frac{d}{dt} \{ \delta(|x|-Ct) - \delta(|x|+Ct) \} := h_2(|x|,t), \quad (C-4)
$$

经过人工忽略方程 (C-3)-(C-4) 中的“外出”部分后，得到通常公式

$$
U(x,t) \stackrel{S'(R^3)}{=} (f(x) * h_2^{ret}(|x|,t)) + (g(x) * h_1^{ret}(|x|,t)) \\
-C^2 \int_0^t dt' (F(x,t') * h_1^{ret}(|x|,t')). \quad (C-5)
$$

请注意，上述方程 (C-5) 中的等式必须在分布意义下理解 $S'(R^3)$（对于每个测试函数 $P(x) \in S(R^3)$ 和固定时间 $t$）。

现在值得指出的是，如果初始数据 \( f(x) \) 和 \( g(x) \) 分别被视为索博列夫空间 \( \mathcal{H}^2(R^3) \) 和 \( \mathcal{H}^1(R) \) 上的元素，则可以为方程 (C-2) 赋予点函数的数学意义。

```
\(\begin{aligned} \tilde{U}(k,t) &= (|k|^2 \hat{f}(k)) \left( \frac{\cos(Ct|k|)}{|k|^2} \right) \\ &+ |k| \hat{g}(k) \left( \frac{\sin(Ct|k|)}{|k|} \right) \\ &- C^2 \left\{ \int_0^t \frac{\sin(C|k|(t-t'))}{|k|^2} (|k| \hat{F}(k,t')) \right\}. \end{aligned}\)
(C-6)
```

现在在 \( L^2(R^3) \) 上，有傅里叶变换逆变换公式

```
\(\left( \mathcal{O}(a) \stackrel{D'(R)}{=} \begin{cases} 1 & \text{if } a \ge 0 \\ 0 & \text{if } a < 0 \end{cases} \right)\)
\(\mathcal{F}^{-1} \left[ \frac{\cos(Ct|k|)}{|k|^2} \right] = \frac{1}{2C|k|} \sqrt{\frac{2}{\pi}} \frac{d}{dt} \left( \frac{|x|+Ct}{2} - \left| \frac{|x|-Ct}{2} \right| \mathcal{O}(|x|-Ct) \right) := j_2(|x|,t)\)
(C-7)
```

```
\(\mathcal{F}^{-1} \left[ \frac{\sin(Ct|k|)}{|k|} \right] = \sqrt{\frac{1}{2\pi}} \frac{1}{C|x|} (1 - \mathcal{O}(|x|-Ct)) := j_1(|x|,t)\)
(C-8)
```

由此，我们得到了波场在 \( L^2(R^3) \) 上的解

```
\(\begin{aligned} U(x,t) \stackrel{L^2(R^3)}{=} & \int j_2(|x-x'|,t) \Delta f(x') d^3x' \\ &+ \int_{-\infty}^{\infty} j_1(|x-x'|,t) ((-\Delta)^{1/2} g)(x') d^3x' \\ &- C^2 \left\{ \int_0^t j_1(|x-x'|,t') ((-\Delta)^{1/2} H)(x',t') d^3x' dt' \right\}. \end{aligned}\)
(C-9)
```

请注意，如果 \( g(x) \in \mathcal{H}^2(R^3) \)，则可得到一个完整的 \( L^2(R^3) \) 解，因为现在

```
\(\mathcal{F}^{-1} \left[ \frac{\sin(Ct|k|)}{|k|^2} \right] = \sqrt{\frac{2}{\pi}} \frac{1}{C|x|} \left[ \frac{|x|+Ct}{2} - \left| \frac{|x|-Ct}{2} \right| \mathcal{O}(|x|-Ct) \right].\)
(C-10)
```

关于初始数据和输出在连续函数空间上的情况，请参见第二参考文献 [2] 中的球形平均法。

## 10.6 附录 D：因果传播子——迟相势

在这个简短的附录中，我们将从我们提出的路径积分表示方程 (9) 推导 \( R^3 \) 中的因果迟相势。

我们有如下方程链：

\(\begin{aligned} \tilde{G}(x, y, s) \\ &= \int_0^\infty \left\{ \int_{\mathcal{X}(0)=y}^{\mathcal{X}(\zeta)=x} D^d[X(\sigma)] \exp \left( -\frac{1}{2C_0^2} \int_0^\zeta \left(\frac{d\sigma}{d\sigma}\right)^2 d\sigma \right) \right. \\ &\quad \left. \times \exp \left( -S^2[\zeta] \right) \right\} d\zeta \\ &= \int_0^\infty \overbrace{\left( \frac{1}{2\pi C_0^2 \zeta} \right)^{3/2} \exp \left( -\frac{1}{2C_0^2 \zeta} (x-y)^2 \right) e^{-s\zeta^2}}^{:=\tilde{G}_s(x,y,s)} d\zeta \\ &= \left( \frac{1}{2\pi C_0^2} \right)^{3/2} \int_0^\infty \left\{ \zeta^{-3/2} e^{-s\zeta} e^{-\frac{1}{4C_0^2}} \right\} d\zeta \\ &= \frac{1}{(2\pi)^{3/2}} \cdot \frac{1}{(C_0)^3} \times \left\{ 2 \left( \frac{(x-y)^2}{2C_0^2 S^2} \right)^{-1/4} K_{-1/2} \left( 2 \sqrt{\frac{(x-y)^2}{2C_0^2} S^2} \right) \right\} \\ &= \frac{1}{(2\pi)^{3/2}} \cdot \frac{1}{C_0} \cdot \frac{1}{\sqrt{2\pi}} \cdot \frac{1}{|x-y|} \exp \left( \frac{-\sqrt{2}|x-y|S}{C_0} \right). \end{aligned}\)

由于上述逆拉普拉斯变换在 \( D'(R^+) \) 感义下成立

\(\mathcal{L}_{s \to t}^{-1}\{e^{-as}\} = \delta(t - a).\) (D-2)

我们得到主文中波方程 eq(6) 的最终迟相势

\(G(x, y, t) = \mathcal{L}_{s \to t}^{-1}(\tilde{G}(x, y, s)) = \frac{\delta(ct - |x - y|\sqrt{2})}{2\pi C_0|x - y|}.\) (D-3)

对于通常情况下的方程 (60)，其中纯拉普拉斯算子 \(( +\frac{1}{2}\Delta \rightarrow +\Delta )\)，人们得到最初由 Linard-Wiechert 导出的通常结果

\(\tilde{G}_s(x, y, \zeta) = \left(\frac{1}{2}\right)^{3/2} \left(\frac{1}{2\pi C_0^2}\right)^{3/2} \exp \left( -\frac{(x-y)^2}{4C_0^2} \right).\) (D-4)

\(G_{ret}(x, y, t) = \frac{\delta(C_0t - |x - y|)}{4\pi C_0|x - y|}\) (D-5)

## 10.7 附录 E：因果传播子——阻尼情况

让我们在波方程初值问题中考虑阻尼项的存在。即

```
\begin{cases} \frac{1}{c^2(x,t)} U_{tt} = \frac{1}{2} \Delta U - \nu U_t + F \\ U(x,0) = f(x) \in C_0(R^3) \\ U_t(x,0) = g(x) \in C_0(R^3). \end{cases}
```

这里 \(\nu \in R^+\) 表示阻尼常数。

通过与本说明中先前研究相同的程序，我们得到问题格林函数的固有时表示

```
\tilde{G}(x,y,s) = \left( \frac{1}{2\pi C_0^2} \right)^{3/2} \left\{ \int_0^\infty \zeta^{-3/2} \times \exp[-\zeta(s^2 + \nu s C_0^2)] \right. \times \exp \left( \frac{1}{\epsilon} \left( \frac{(|x-y|^2)}{2C_0^2} \right) \right) = \frac{1}{(2\pi)^{3/2}} \cdot \frac{1}{C_0^3} \times \left. 2 \left( \frac{|x-y|^2}{2C_0^2(x^2 + \nu s C_0^2)} \right)^{-1/4} \times K_{-1/2} \left[ \frac{\sqrt{2}}{C_0} |x-y|(s^2 + \nu C_0^2 s)^{1/2} \right] \right\}
```

通过注意 L. Schwartz 分布拉普拉斯变换结果

```
\mathcal{L}^{-1} \left[ e^{-a\sqrt{s^2+b^2}} \frac{D'(k^t)}{e} \right] e^{-\frac{1}{2}t} \left( -\frac{d}{da} \left( I_0 \left( \frac{b}{\sqrt{t^2-a^2}} \mathcal{O}(t-a) \right) \right) \right)
```

我们得到常介质波传播阻尼情况下因果格林函数的最终表达式

```
\tilde{G}(x,y,t) = \frac{A}{|x-y|} e^{-\frac{c^2\zeta}{4}} \left\{ \frac{d}{da} \left[ I_0 \left( \nu C_0^2 \sqrt{t^2-a^2} \right] \mathcal{O}(t-a) \right\}
```

这里常数 \(A\) 明确给出为

```
A = \left( \frac{1}{(2\pi)^{3/2}} \right) \left( \sqrt{\frac{\pi}{2}} \right) \left( \frac{2^{-\frac{1}{4}}}{C_0^2} \right)
```

## 10.8 参考文献

- 1. Barry Simon, Functional Integration and Quantum Physics, Academic Press, (1979).
  - M. Reed & B. Simon, Methods of Modern Mathematical Physics, Vol II, Academic Press, (1980).
  - Ya. A. Butko, M. Grothous and O. G. Smolyanov, Lagrangian Feynman formulae for second order parabolic equations in bounded and unbounded domains: Inf. Dim. Anal. Quant. Probability, Rel. Top V. 13, No 3, 377-392, (2010).

- 2. Luiz C.L. Botelho, Random Oper. Stoch. Equ 18, 301-325, (2010).
  - Lecture Notes in Applied Differential Equations of Mathematical Physics, World Scientific, (2008).

- 3. L.S. Schulman, Techniques and Applications of Path Integration, A. Wiley, Interscience, (1981).
  - R.B. Scholtmann, Geophysics. J. Int., 353-363, (1999).

- 4. Luiz C.L. Botelho, Int. J. Theor. Phys. 49, 1396-1404 (2010).
  - Methods of Bosonic Path Integrals Representations, Random Systems in Classical Physics, (2006).

- 5. Luiz C.L. Botelho, Physical Review 49E (2), R1003-R1004, (1994).
  - Mod. Phys. Lett B13 (11), 363-370, (1999).
  - J. Phys. A, Math Ycn 34 (12), L131-L137, (2001).
  - Mod. Phys. Lett 16B (21), 793-806, (2002).

- 6. Luiz C.L. Botelho, Modern Physics Letters 14B, No 3, 73-78, (2001).

- 7. Eugene Wony and Bruce Hajek, Stochastic Processes in Engineering Systems, Springer-Verlag, (1985).
  - Zeev Schuss, Theory and Applications of Stochastic Differential Equations, Wiley Series in Probability and Mathematical Statistics, John Wiley & Sons, New York, USA, (1980).





# 关于黎曼流形粒子运动量子化的外相位空间路径积分方法的说明 - Nash嵌入定理的应用

通过对黎曼光滑流形使用Nash嵌入，我们提出了一种用于黎曼流形中单粒子运动量子化的受限相位空间路径积分。

## 11.1 引言

撰写路径积分表示以描述粒子（脊旋量或标量）在黎曼流形中的量子传播的课题，仍然是寻找引力量子化一致框架的核心主题。在过去几十年中，我们看到了该主题上几项重要研究的出现。然而，所有这些工作都充分依赖于传播假设发生的黎曼流形的内在几何属性（参见[1]-[4]作为参考文献的简短示例列表）。

在本说明中，我们提出了一种略有不同的路径积分量子化几何框架，基于Nash的一项深刻定理，该定理大致断言：给定d维 \(C^\infty\)-流形 \(\{M, g_{\mu\nu}(x)\}\) 上的每个黎曼度量，总是可以从适当欧几里得空间中的浸入 \(f^A : M \rightarrow R^{S(d)} (f^A \in C^1(M)\) 且 \(\text{rank } D_z f^A = d\)) 中获得，该空间的维度严格大于 \(d\) (\(S(d) \ge 2d - 1\)) ([5],[6])。其结果是，可以预见将度量场 \(g_{\mu\nu}(x)\) 写为

$$ g_{\mu\nu}(x) = \sum_{A=1}^{S(d)} \frac{\partial f^A}{\partial x^\mu} \frac{\partial f^A}{\partial x^\nu} \stackrel{\text{def}}{=} \frac{\partial f^A}{\partial x^\mu} \frac{\partial f_A}{\partial x^\nu} \qquad (11.1) $$

这里 \(\{x\} \in Dom(f^A)\) 是 \(R^{S(d)}\) 的一个点（其本身包含 \(x\) 所属的流形 \(M\) 的图表）。注意，eq. (11.1) 是针对 \(f^A(x^\gamma)_{\gamma=1,\dots,d}\) 的一组非线性一阶偏微分方程，源项 \(g_{\mu\nu}(x)\) 显式给出作为输入。

## 11.2 相位空间路径积分表示

因此，让我们通过用新的外坐标重写流形上自由运动的拉格朗日量来开始我们的分析。

$$ \overbrace{\mathcal{L}(X^\gamma, \dot{X}^\gamma)}^{\mathcal{L}(Q^A, \dot{Q}^A)} = \overbrace{\frac{1}{2} M g_{ij}(X^\mu(\sigma)) \left( \frac{\partial X^i}{\partial Q^A} \frac{\partial X^j}{\partial Q^B} \right) (\sigma)}^{\frac{1}{2} M \delta_{AB} \left( \frac{dQ^A}{d\sigma} \frac{dQ^B}{d\sigma} \right) (\sigma)} \quad (11.2) $$

其中新的粒子“外”坐标显式给出为

$$ X^A(\sigma) = f^A(X^1(\sigma), ..., X^d(\sigma)) \quad (11.3) $$

与 \(A = 1, ..., S(d)\) 并且我们还假设逆函数关系成立（高等微积分的常规逆定理([2])假设至少局部适用）。即：

$$ X^i(\sigma) = G^i(Q^A(\sigma)) \quad (11.4) $$

加上运动上的 \((S(d) - d)\) 个光滑约束，当在非受限（绝对惯性）参考系 \(R^{S(d)}\) 中观察时

$$ \Phi^\ell(Q^B) = 0 \quad \ell = 1, ..., S(d) - d. \quad (11.5) $$

在经典层面上，由eq. (11.2)给出的黎曼流形 \((M, g_{\mu\nu}(x))\) 中的内在自由运动，完全等价于外空间 \(R^{S(d)}\) 中的经典运动，但现在完全受到eq. (11.5)给出的约束。

因此，我们有自由流形运动方程

$$ \begin{cases} \frac{d}{dt} \left\{ \frac{\partial \mathcal{L}}{\partial (\dot{X}^i)} \right\} = \frac{\partial \mathcal{L}}{\partial X^i} \ X^i(\sigma) = A^i = \vec{A} \ X^i(\sigma) = B^i = \vec{B} \end{cases} \quad (11.6) $$

在数学上等价于现在在外欧几里得空间 \(R^{S(d)}\) 中受约束的运动([4]; 第45-51页)。因此，我们在环境空间 \(R^{S(d)}\) 上有新的欧拉-拉格朗日方程组

$$ \left( \frac{d}{dt} \left\{ \frac{\partial L}{\partial \dot{Q}^A} \right\} - \frac{\partial L}{\partial Q^A} \right) = \left( \sum_{\ell=1}^{S(d)-d} \lambda(Q^B, \sigma) \left\{ \frac{\partial \Phi^\ell}{\partial Q^A}(Q^B, \sigma) \right\} \right) \quad (11.7) $$

其中拉格朗日未定乘数 \(\lambda(Q^B, \sigma)\) 是广义坐标 \((Q^B)\) 和时间 \(\sigma\) 的函数。它们由约束确定，至少在合适的流形图表中局部确定

$$ \sum_{\ell=1}^{S(d)-d} \left( \frac{\partial \Phi^\ell}{\partial Q^A} \cdot \delta Q^A \right) \equiv 0. \tag{11.8} $$

注意，方程组eq. (11.7)-eq. (11.8)必须与初始条件一起添加

$$ Q^A(0) = f^A(\vec{A}) \quad \dot{Q}^A(0) = (\nabla f(\vec{A}), \vec{B})_{R^{S(d)-d}}. \tag{11.9} $$

让我们现在转到我们提出的用于在 \(R^{S(d)}\) 中量化这个受限经典系统的相位空间路径积分（eq. (11.2)-eq. (11.5)）。因此，让我们简要展示关于哈密顿约束路径积分框架的那些基本结果([5])。

首先我们考虑这样一个系统的经典作用泛函。它由以下给出

$$ S = \int_0^T d\sigma \left( \sum_{A=1}^{S(d)} P_A \dot{Q}^A - H(P_A, Q^A) - \sum_{\ell=1}^{S(d)-d} \lambda_\ell(Q^B) \Phi^\ell(Q^B) \right). \tag{11.10} $$

变量集 \(\{P_A, Q^A\}\) 构成相位空间 \(R^{2S(d)}\)，\(\Phi^\ell\) 是约束。它们显然满足泊松代封闭性质（在我们的模型中，所有泊松代结构常数自然消失）。即通过显式检查：

$$ \{H, \Phi^\ell\}_{PB} = \sum_{A=1}^{S(d)} \left( \overbrace{\frac{\partial}{\partial Q^A} \left( \frac{1}{2} P^B P_B \right)}^{=-P_A} \overbrace{\frac{\partial}{\partial Q^A} \left( \Phi^\ell(Q^A) \right)}^{=\nabla \Phi^\ell} \right) - \left( \frac{\partial}{\partial Q^A} \left( \frac{1}{2} P^B P_B \right) \right) \overbrace{\frac{\partial}{\partial P^A} \left( \Phi^\ell(Q^A) \right)}^{=0} \right) = \left( \frac{d Q^A}{d \sigma} \right) \cdot \nabla \Phi^\ell(Q^A) = \frac{d}{d \sigma} \{ \Phi^\ell(Q^A(\sigma)) \} = 0 \tag{11.11} $$

并且还有结果

$$ \{\Phi^A, \Phi^B\}_{PB} = 0. \tag{11.12} $$

这里 \(\{,\}_{PB}\) 表示取泊松括号的常规操作。

关于受限经典动力学这些量子化框架的一个重要结果是，必须固定一种“测距”，仅为了确保在沿物理轨迹评估系统相位空间的物理变量 \(\Omega(Q^A, P^A)\) 时，它们不依赖于拉格朗日乘数的选择，即：必须有

\(\{\Omega, \Phi^\ell\}_{PB} = \sum_\ell d_\ell^\Phi \Phi^\ell\) (11.13)

以及

\(\frac{d\Omega}{d\sigma} = \{H, \Omega\}_{PB} + \sum_\ell \lambda_\ell \{\Phi^\ell, \Omega\}.\) (11.14)

这种测距固定程序可以通过在系统相位空间上引入一组满足以下书写条件的曲面 \(\chi^\ell(Q^A, P^A) = 0\) 来实现-根据参考文献[5] -

- a) \(\{\chi^\ell, \chi^k\}_{PB} = 0\) (11.15)
- b) \(det \left[ \left\{ \{\chi^\ell, \Phi^r\} \right\}_{PB} \right]_{r=1,...,S(d)-d \atop \ell=1,...,S(d)-d} \neq 0.\) (11.16)

如果是这种情况，在我们的情况中总是如此，如易见，可以执行一个正则变换，将测距固定函数 \(\chi^\ell(Q^A, P^A) \equiv \pi^\ell\) 转换为新的正则动量。因此，让 \(Q^i\) 成为与 \(\pi^\ell\) 共轭的坐标，\(Q^*, P^*\) 为剩余的正则变量集。注意，我们总是可以求解系统 \(\Phi^\ell = 0\)，并找到 \(Q^a = Q^a(Q^*, \pi^*)\)。因此，约束条件 \(\Phi^\ell = 0\) 和补充条件 \(\chi^\ell\) 定义了新的物理相位空间 \(\Gamma^*\)。在 \(\Gamma^*\) 内，我们有

\(\pi^\ell \equiv 0 \quad \ell = 1, ..., S(d)-d\)
\(Q^a = Q^a(Q^*, \pi^*).\) (11.17)

本研究将充分使用的主要结果([8])如下：量子力学评估算符的矩阵元素由以下相位空间路径积分显式给出（我们已将势 \(V(X^i) \equiv \tilde{V}(Q^A)\) 重新引入运动拉格朗日量，而无需进一步的数学复杂化）

$$ \left\langle \left( Q_{out}^A, T \right) \left| \exp \left( \frac{iH}{\hbar} T \right) \right| \left( Q_{in}^A, 0 \right) \right\rangle = \int \exp \left\{ \frac{i}{\hbar} \int_0^T d\sigma \left( \sum_{A=1}^{S(d)} P_A \dot{Q}^A - \overbrace{H(P_A, Q^A)}^{P^B P_B + \tilde{V}(Q^A)} \right) (2\pi)^{S(d)-d} \right. \times \left[ \left( \det \left[ \{ \chi^i, \Phi^r \} \right]_{\ell=1, \dots, S(d)-d \atop r=1, \dots, S(d)-d} \right) \times \prod_{\ell=1}^{S(d)-d} \delta \left( \chi^\ell(Q^A, P^A) \right) \right. \times \delta \left( \Phi^r(Q^A) \left( \prod_{\ell=1}^{S(d)} D^{F'}[Q^i(\sigma)] D^{F'}[P^i(\sigma)] \right) \right) \times \delta^{S(d)(d)} \left( Q^A(0) - Q_{in}^A \right) \delta^{S(d)(d)} \left( Q^A(T) - Q_{out}^A \right) \Bigg]. \tag{11.18} $$

注意，（至少在我们的提议中）似乎不存在直接用原始流形变量 \((X_{out}^i, T | X_{in}^i, 0)\) 表示的矩阵元素的路径积分不变表达式。

在我们的方法中，通过充分使用Nash定理，只有当度量流形绝对嵌入框架的外空间 \(R^{S(d)}\) 中的内在几何设置被视为通常的全纯机械约束时，才能在黎曼流形上进行量子力学。

作为有用的说明，可以证明，得到的相位空间路径积分eq. (11.18)不依赖于补充条件 \(\chi^\ell(Q^A, P^A)\) 的具体选择([8])。

作为原始费曼拉格朗日框架中的一个有用点，费曼传播可以轻松地在外空间中重写为在



几何坐标变换的不变形式为

$$
G\left[\left(Q_{out}^A, T\right); \left(Q_{in,0}^A, 0\right)\right]
=\int_{Q^A(0)=Q_{in,0}^A}^{Q^A(T)=Q_{out}^A} \left[ \prod_{0 \le \sigma \le T} dQ^A(\sigma) \right] [W(Q'(\sigma))]
\times \left( \prod_{t=1}^{S(d)-d} \delta\left(\Phi^t(Q^B(\sigma))\right) \right)
\times \left( \exp \left\{ \frac{i}{\hbar} \int_0^T d\sigma \left[ \frac{1}{2} M(Q^A(\sigma)^2 - \bar{V}(Q^A(\sigma)) \right] \right\} \right)
$$

路径测度权重（参见公式 (11.4)）

$$
W[Q'(\sigma)] = \left\{ \prod_{0 \le \sigma \le T} \left[ \left( g_{\mu\nu}(G^*(Q^A(\sigma))) \right)^{\frac{1}{2}} \right] \right\}.
$$

对拉格朗日路径积分公式 (11.20)-公式 (11.21) 的简单分析表明，只有在后牛顿扰动框架内，即对通常欧几里得空间的微小度量偏移，才有可能对内在流形运动进行具有合理结果的解析解耦：\(g_{\mu\nu}(x) = \delta_{\mu\nu} + \frac{1}{C}h_{\mu\nu}^{(1)}(x) + \frac{1}{C^2}h_{\mu\nu}^{(2)}(x) + \dots\)。这里 \(C\) 表示光速 ([6])。

让我们现在将这些相空间路径积分流形运动结果应用于黎曼流形上扩散的重要经典问题，这是流形扩散物理中的一个重要问题。

我们因此考虑空间 \(R^n\) 中通常的线性扩散方程，但现在赋予了度量 \(\{g_{ab}(x)\}_{a,b=1,\dots,n\}\)。即 ([1])，

$$
\begin{cases}
U(t, x) = -\frac{1}{2}(\Delta_g(x))U(x) - (VU)(x) \\
U(x, 0) = f(x) \in L^2(R^n, gd^n x).
\end{cases}
$$

这里 \(V(x)\) 表示 \(\{R^n, g_{ab}(x)\}\) 上的实值函数，即所谓的扩散势。通过遵循关于扩散方程与 \(R^n\) 上薛定谔方程之间联系的先前解析复时延拓论证 ([9])，可以轻松地为解公式 (11.22) 写出一个路径积分（费曼-卡克-维纳）。

$$
U(t, x) = \int_{-\infty}^{+\infty} d^n y \sqrt{|g|} K(x, y, t) f(y)
$$

伴随演化核：

$$
K(x, y, t) = \overline{G}(Q_x, Q_y, t) \bigg|_{\substack{Q^{r,a} = f^a(x^1, \dots, x^n) \\ Q^{v,a} = f^a(y^1, \dots, y^n)}}
$$
(11.23)

其中 \(\overline{G}(Q_x, Q_y, t)\) 是由公式 (11.20) 给出的解析虚时延拓路径积分方程，即

$$
K(x, y, t) = G(f^a(x), it); (f^a(y), 0).
$$
(11.24)

我们最后进入中性标量场扰动框架下的二次量化问题。在这里，必须为在外部（协变耦合）场源存在下的协变流形自由场路径积分赋予意义 ([9])

$$
Z[J(x)] = \frac{1}{\mathfrak{T}(0)} \times \left\{ \int \left( \prod_{x^p \in M} \sqrt{g(x^p)} d\varphi(x^p) \right) \right. \times \exp \left\{ + \frac{i}{\hbar} \int_M \left[ (\varphi - \frac{1}{2} \Delta_g \varphi)(x^a) \sqrt{g(x^a)} d^d x \right] \right\} \times \exp \left\{ + \frac{i}{\hbar} \int_M (J(x^a) \varphi(x^a)) \sqrt{g(x^a)} d^d x \right\}.
$$
(11.25)

在对可精确求解的高斯费曼协变场路径积分进行求值，并利用适当时间方法将结果函数行列式表示出来后，得到与费曼场路径积分公式 (11.26) 相关的非归一化生成泛函的“循环空间”路径积分表示。即：

$$
Z[J(x)] = \text{det}^{-1/2}(-\Delta_g) \exp \left\{ \frac{i}{\hbar} \int_M \sqrt{g(x)} d^d x \int_M \sqrt{g(y)} d^d y J(x^a)(-\Delta_g)^{-1}(x^a, y^a) J(y^a) \right\}
$$
(11.26)

其中包含适当时间运动流形路径积分表示，参见公式 (11.23)-(11.24)。

$$
\ell_g \left[ \text{det}^{\frac{1}{2}}(-\Delta_g) \right] = \int_0^\infty \frac{dt}{2t} \overbrace{\text{Tr} L_{T^c(M, g_x)} \left[ e^{-t(-\Delta_g)} \right]}^{\equiv K(x^a, x^a, t)}
$$
$$
(-\Delta_g)^{-1}(x^a, y^a) = \int_0^\infty dt \left( \frac{K(x^a, y^a, t)}{\langle x, t | e^{t(-\Delta_g)} | y, 0 \rangle} \right).
$$
(11.27)

将公式 (11.26) 重新代入公式 (11.27) 后，我们能够用协变路径积分动力学重写非归一化生成泛函 ([9])。

## 11.3 参考文献

- [1] N. Ogawa, K. Fujii, A. Kobushkin, 黎曼流形上的量子力学, Prog. Theor. Phys. 83, 894 (1990).
- [2] T. Honna, T. Inamoto, T. Miyazaki, 曲面空间超曲面上受限非相对论粒子的薛定谔方程, Phys. Rev. D42, 2049 (1990).
- [3] N. Ogawa, K. Fujii, 子流形量子力学中两种方法的有效汉密尔顿量之差, Prog. Theor. Phys. 87, 513 (1992).
- [4] A. Shimizu, T. Inamoto, T. Miyazaki, 一般超曲面上受限非相对论粒子的路径积分量子化, Nuovo Cim. B107, 973 (1992).
- [5] Sternberg, Shlomo, 《微分几何讲义》, Chelsea Publishing Company; New York, (1983).
- [6] Luiz C.L. Botelho, 《国际理论物理杂志》, 48, 1554-1558, (2009).
- [7] H. Goldstein, 《经典力学》, 第二版, Addison-Wesley Publishing Company (1980).
- [8] L. D. Faddeev and A. A. Slavnov, 《测距场：量子理论导论》, 第二版, Addison-Wesley Publishing Company, (1991).
- [9] Luiz C. L. Botelho, 《玻色子和费米子路径积分表示方法：量子场理论中的连续随机几何》, Nova Science, NY, (2009).

## 索引

- 阿贝尔, 12, 59, 117
- 异常, 38
- 阿蒂亚-辛格, 44
- 行为, 7, 68, 76, 94
- 玻色子的, 1, 45, 67, 71, 107
- 玻色化, 126
- 边界, 26, 71
- 电荷, 117
- 禁闭, 3, 7, 117, 120
- 常场, 1, 22
- 修正项, 7, 92
- 行列式, 42, 46, 50, 93
- 扩散, 65, 208, 224
- 狄拉克, 14, 54, 60, 126, 154
- 狄利克雷, 32, 48, 88, 93
- 电荷, 117, 118
- 遍历的, 174, 176, 180, 184
- 欧拉, 27, 86, 220
- 外形的, 29, 31, 73, 91, 219
- 费曼, 136, 147, 197, 208
- 场论, 76, 123, 133, 137
- 傅里叶, 150, 153, 169, 213
- 生成泛函, 48, 51, 58, 77, 134
- 格林, 30, 52, 97, 216
- 汉密尔顿量, 182, 187
- 希尔伯特, 137, 153, 154, 165, 169, 173
- 指数 (拓扑), 44, 45, 47
- 积分, 5, 10, 32, 46, 84, 97
- 雅可比行列式, 55, 60, 126
- 卡克, 83, 133, 208, 210
- 克莱因-戈登, 173, 180, 182, 192
- 刘维尔, 37, 96, 99, 102, 111
- 循环空间, 7, 14, 16, 69, 225
- 矩阵, 5, 141, 144
- 米尔诺, 134, 165, 168, 182
- 运动, 173, 187, 220
- 南布, 27, 32, 88
- 非线性的, 89, 135, 173, 180, 220
- 路径积分, 3, 9, 32, 45, 101
- 波利亚科夫, 28, 58, 83
- 重整化, 76, 95, 133, 142
- 黎曼, 31, 147, 219, 223
- 波传播, 173
- 维纳, 146-148

