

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

