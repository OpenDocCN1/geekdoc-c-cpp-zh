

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

