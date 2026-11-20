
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

## 2.11 附录 D：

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
