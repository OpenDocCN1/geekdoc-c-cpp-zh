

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

