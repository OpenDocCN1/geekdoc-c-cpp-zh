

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

