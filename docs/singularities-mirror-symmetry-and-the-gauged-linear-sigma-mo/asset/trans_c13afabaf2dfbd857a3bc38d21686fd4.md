

$\mathfrak{X}$. 将提升与 $[\overline{M}_{g,n}(\mathfrak{X}(\mathcal{L}), \beta)]^{vir}$ 积分时，积分因维数原因消失。方程 (2.1) 成立于

(2.2) $\int_\beta (c_1(L) + c_1(\mathcal{O}_D(D) \otimes L^\vee)) = \int_\beta c_1(D) > 2(g - 1),$

其中 $\beta$ 被视为 $D_0$ 上的曲线类。因此，我们得出结论：度量条件在修正下不变。然而，递推关系现在使用 $X$ 的不同扭曲不变量。

### 示例 2.1.
当 $X = P^4$，$D$ 为光滑五次超曲面且 $L = \mathcal{O}(1)$ 时，我们得出结论：度数 $d > (2g - 2)/5$ 的五次不变量可由 $P^4$ 经 $\mathcal{O}(-4)$ 和 $\mathcal{O}(-1)$ 扭曲的不变量加上一些较低度的五次不变量递归确定，而“原始”主空间具有与 $P^4$ 经 $\mathcal{O}$ 和 $\mathcal{O}(-5)$ 扭曲的不变量相关的五次不变量。

## 2.2. 五次三重体与 Hurwitz-Hodge 积分.

在本小节中，目前仅适用于存在斜缩 $\pi : \mathfrak{X} \to \overline{\mathfrak{X}}$ 的情况，使得 $X_0 \subset \mathfrak{X}$ 收缩到具有商奇点的一点。也就是说，$\mathfrak{X}$ 与轨道体斜消解 $\overline{\mathfrak{X}} \to \overline{\mathfrak{X}}$ 之间存在 $K$-等价，即斜变换。滥用符号，如文献中通常所做，我们将 $\overline{\mathfrak{X}}$ 与 $\overline{\mathfrak{X}}$ 识别。这是 $P^4$ 内五次三重体的情况，如我们将解释。第一作者与 Longting Wu 的正在进行的项目继续进一步发展。

构造可以从 $X$ 为 $P^4$ 且 $D$ 为五次超曲面时到法范锥的变形 $\mathfrak{X}$ 开始。在此情况下，$X_0 \cong P^4$ 且 $X_{0,\infty}/X = \mathcal{O}_{P^4}(-5)$。因此，局部地（事实上，扎里斯基局部地），$X_0$ 是局部 $P^4$。设 $U$ 为 $X_0$ 的扎里斯基邻域，同构于 $\mathcal{O}(-5)$ 的全空间。众所周知，$\mathcal{O}(-5)$ 是光滑 Deligne-Mumford 堆栈 $[\mathbb{C}^5/\mu_5]$ 的斜消解。特别是，

$U \setminus X_0 \cong [\mathbb{C}^5/\mu_5] \setminus [pt/\mu_5].$

因此，存在一个收缩

$\pi : \mathfrak{X} \to \overline{\mathfrak{X}},$

其中 $X_0$ 被收缩到 $[pt/\mu_5]$。更具体地说，我们在这里所做的只是用 $[\mathbb{C}^5/\mu_5]$ 替换 $U$。

或者，可以按如下方式描述 $\overline{\mathfrak{X}}$。考虑加权射影空间 $P(5,1,1,1,1,1)$。$P^4$ 以如下方式嵌入其中：

$P^4 \cong P(1,1,1,1,1) \subset P(5,1,1,1,1,1).$

可以检查该 $P^4$ 的法丛为 $\mathcal{O}(5)$。考虑五次超曲面 $Q \subset P^4$。$Q$ 在 $P(5,1,1,1,1,1)$ 内的法丛现在为 $\mathcal{O}(5) \oplus \mathcal{O}(5)$。我们声称

$\overline{\mathfrak{X}} \cong Bl_Q P(5,1,1,1,1,1).$

唯一的 $[pt/\mu_5]$ 对应于 $\overline{\mathfrak{X}}$ 中的堆栈点，$P^4$ 的严格变换对应于 $X_\infty$。例外除算子同构于 $Q \times P^1$，并在五次三重体处与 $X_\infty$ 相交。这样的 $Q \times P^1$ 也出现在 $\mathfrak{X}$ 中，作为连接 $Q_0$ 和 $X_\infty$ 的条带。因此，不与 $X_\infty$ 相交的另一端对应于 $\overline{\mathfrak{X}}$ 的 $Q_0$。严格的识别留给读者。

### 注释 2.2.
事实上，可以将 \(\mathfrak{X}\) 和 \(\overline{\mathfrak{X}}\) 都实现为在 \(\mathbb{C}^n\) 上关于 \((\mathbb{C}^*)^2\) 的某个作用下的 GIT 商的不变超曲面。斜缩 \(\mathfrak{X} \to \overline{\mathfrak{X}}\) 是稳定性条件变化的结果。\(\overline{\mathfrak{X}}\) 的 GIT 相位出现在我们与 M. Shoemaker 的另一个项目中的一次启发性讨论中。

在 \(\overline{\mathfrak{X}}\) 上，存在从 \(\mathfrak{X}\) 继承的 \(C^*\) 作用。不动点轨迹为 \(Q_0, [\mathfrak{pt}/\mu_5]\) 和 \(X_\infty\)。注意，在 \(\mathfrak{X}\) 的双理性收缩下，$Q_0$ 的一个邻域保持不变。因此，我们可以同样选择曲线类 \(\beta_0 \in \text{NE}(Q_0) \subset \text{NE}(\overline{\mathfrak{X}})\) 并应用定位。设 $d$ 为 $\beta_Q$ 在 $P^4$ 中作为曲线类的度数。在相同的界 $d > (2g - 2)/5$ 下，$Q$ 的不变量可以由 \((\mathbb{C}^5/\mu_5)\) 的 GW 不变量递归确定（\(\mathbb{C}^*$ 作用权重为 \((1, 1, 1, 1, 1)\)）。整个过程与 [9] 完全平行，\(X_\infty\) 的不变量将由于虚拟维数原因而消失。

## 3. 环境空间 \(X\) 的新关系

到目前为止，该技术已被用于寻找超曲面的关系，假设环境空间的数据已知。现在我们颠倒这一思路，表明我们的构造也可在某些有利条件下用于寻找环境空间的关系。这些有利条件的设计旨在使 \(D\) 的 GW 不变量不进入递推关系。本节将展示两个示例。

两个示例使用与之前相同的设置。考虑光滑对 \((X, D)\) 到法范锥的变形，且相同的 \(\mathbb{C}^*\)-作用具有不动点轨迹 \(D_0, X_0, X_\infty\)。然而，曲线类 \(\beta\) 不再来自 \(D_0\)。我们的策略是选择条件，这些条件可能忽略 \((X, D)$ 的几何或曲线类 \(\beta$ 上的数值条件，使得 \(D_0$ 上的 GW 不变量不会出现在递推关系中。

## 3.1. 添加纤维类

设 \(f \in \text{NE}(\mathfrak{X})\) 为例外除算子 \(D_0\) 和 $X_0$ 上纤维对应的曲线类。选择曲线类 $\beta_X \in \text{NE}(X_0) \subset \text{NE}(\mathfrak{X})$。假设 $\alpha_1, \dots, \alpha_n \in H^*(\mathfrak{X})$ 为插入。由于我们只关心 $X_0$ 上的关系，定位于 $\overline{M}_{g,n}(\mathfrak{X}, \beta_X + kf)$ 当

\(\sum_{i=1}^n \deg(\alpha_i) < (1-g)(\dim(X)-2) + \int_{D_0} c_1(\mathcal{O}(-D)) + k + n.\)

时产生一个关系。

由于我们不希望涉及 $D_0$ 上的不变量，必须满足某些条件。例如，如果 $\beta_X + kf$ 与在 $D_0$ 中具有不可约分量的连通曲线在数值上不等价，则可以得到一个关系。如果 $(X, D) = (P^4, \text{五次})$，则当 $k \le 4$ 时是这种情况。) 我们注意到这是一个非常强的条件，限制了我们方法的应用。

### 示例 3.1.
我们试图在以下特殊情况下给出一个完整且自包含的陈述。设 \(X\) 为光滑品种，$D$ 为除算子，使得对任何非零 \(\gamma \in \text{NE}(X)$ 都有 \((\gamma, D) > 1$。固定非零 \(\beta_X \in \text{NE}(X)$，使得

\((\beta_X, c_1(TX) - D) + 1 > 0.\)

设 \(N = \dim(X)$。在扭曲 GW 理论中，我们在扭曲丛上赋予权重-1 的纤维式 \(\mathbb{C}^*$-作用。设 \(\lambda$ 为等变参数。

### 提议 3.2.

(1) \( (D$ 不一定有效) 在上述条件下，我们有 \(\langle \frac{1}{\lambda - D - \psi} \rangle^{X, O(-D)}_{1, 1, \beta_X} = - \frac{1}{24\lambda^2} \langle \lambda \frac{D \cdot c_{N-1}(TX)}{\lambda - D - \psi} \rangle^{X, O(-D)}_{0, 1, \beta_X} - \frac{1}{24\lambda} \langle \frac{c_{N-1}(TX)}{\lambda - D - \psi} \rangle^{X, O(-D)}_{0, 1, \beta_X} .\)

(2) \( 设 \(D$ 为光滑有效除算子；在上述条件下，我们有 \(\langle \frac{D}{\lambda - D - \psi} \rangle^{X, O(-D)}_{1, 1, \beta_X} = - \frac{1}{24\lambda} \langle \lambda \frac{D \cdot c_{N-1}(TX)}{\lambda - D - \psi} \rangle^{X, O(-D)}_{0, 1, \beta_X} - \frac{1}{24} \langle \frac{D \cdot c_{N-1}(TX)}{\lambda - D - \psi} \rangle^{X, O(-D)}_{0, 1, \beta_X} .\)

关系 (2) 在上述设置中使用 \(k=1$ 推导。我们注意到，关系 (1) 然而是通过直接在 \(P_X(\mathcal{O} \oplus \mathcal{O}(D))$ 上定位推导的，因此与我们的讨论没有直接关系。我们将其作为与 (2) 的比较包含在内。

## 3.2. 具有平凡 GW 理论的超曲面

设 \(X$ 为 \(-K_X$ 无基点的 Fano 三重体。如果我们选择 \(D$ 为 \(|-K_X|$ 的光滑元素，则根据附加公式它是 K3 表面，因此除了某些度 0 不变量外，其 GW 不变量消失。原则上，如果选择 \(\beta = \beta_X + kf \in NE(\mathfrak{X})$（\(\beta_X, f$ 如第 3.1 节）和插入 \(\alpha_1, \dots, \alpha_n \in H^*(\mathfrak{X})$ 满足

\( \sum_{i=1}^n \deg(\alpha_i) < (1-g) + k + n. \)

则可以在 \(X$ 上产生关系。

由于它独立于 \(\gamma$ 且 \(k$ 可以任意大，这不是一个非常严格的约束。例如，以下示例关系对所有反正规除算子无基点的 Fano 三重体的 GW 不变量成立。

### 提议 3.3.

如果 \(X$ 是具有无基点反正规除算子的 Fano 三重体且 \(\beta_X \in NE(X)$ 是非零曲线类，则以下关系在没有任何额外条件下成立。

\( \langle \frac{-K_X}{\lambda + K_X - \psi} \rangle^{X, O(K_X)}_{1, 1, \beta_X} = - \frac{1}{24\lambda} \langle \frac{-K_X \cdot c_2(TX)}{\lambda + K_X - \psi} \rangle^{X, O(K_X)}_{0, 1, \beta_X} - \frac{1}{24} \langle \frac{K_X^2}{\lambda + K_X - \psi} \rangle^{X, O(K_X)}_{0, 1, \beta_X} .\)

对于任何 Fano 三重体，可能有更多此类方程。我们希望将来能报告这些方程的一些有趣应用。

## 致谢

我们感谢 T. Jarvis、N. Priddis 和 Y. Ruan，即 Snowbird 会议和学校的组织者，感谢他们受邀参加会议并提交文章以收录于论文集。部分工作是在两位作者均在 Snowbird 期间完成的。我们还感谢 M. Shoemaker 的启发性讨论。

## 参考文献

- [1] M. Bershadsky, S. Cecotti, H. Ooguri, and C. Vafa, Kodaira-Spencer theory of gravity and exact results for quantum string amplitudes, Comm. Math. Phys. **165** (1994), no. 2, 311-427. MR1301851
- [2] Jeffrey Steven Brown, Gromov-Witten invariants of toric fibrations, ProQuest LLC, Ann Arbor, MI, 2010. Thesis (Ph.D.)-University of California, Berkeley. MR2941530
- [3] H.-L. Chang, S. Guo, and J. Li, BCov's Feynman rule of quintic 3-folds (2018). arXiv:1810.00394.

