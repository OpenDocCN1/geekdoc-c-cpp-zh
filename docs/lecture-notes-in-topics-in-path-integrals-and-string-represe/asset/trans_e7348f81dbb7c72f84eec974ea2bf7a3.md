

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

## 度量Feynman测度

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

