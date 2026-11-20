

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

