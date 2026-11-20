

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

