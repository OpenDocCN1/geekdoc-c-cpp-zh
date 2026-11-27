

此外，Candelas-de la Ossa-Rodriguez Villegas 在 \(X_\psi\) 的算术结构与 Greene-Plesser 镜像 \(Y_\psi\) 的结构之间建立了直接联系。回顾一下，我们可以将有限域上代数簇的点数信息组织在一个生成函数中。

## 定义 1.1. 设 \(X/\mathbb{F}_q\) 为 \(q = p^s\) 元素的有限域上的代数簇。\(X\) 的 zeta 函数为

\[
Z(X/\mathbb{F}_q, T) := \exp \left( \sum_{s=1}^\infty \# X(\mathbb{F}_{q^s}) \frac{T^s}{s} \right) \in \mathbb{Q}[[T]].
\]

对于 \(\mathbb{P}^n\) 中的光滑投影超曲面 \(X\)，我们有

\[
\text{(1.2)} \quad Z(X, T) = \frac{P_X(T)(-1)^n}{(1-T)(1-qT)\cdots(1-q^{n-1}T)},
\]

其中 \(P_X(T) \in \mathbb{Q}[T]\)。\(P_X\) 的次数由 \(X\) 的 Betti 数决定。如果 \(X\) 是 \(\mathbb{P}^n\) 中的卡拉比-雅乌超曲面，则 \(P_X\) 最多有一个是 \(p\)-adic 单位的根，称为 *单位根*。该根的值决定了 \(\# X(\mathbb{F}_q) \pmod q\)。

如果 \(X\) 和 \(Y\) 是镜像卡拉比-雅乌三重，由于 Hodge 数的交换，我们可以期望 \(Z(X/\mathbb{F}_q, T)\) 和 \(Z(Y/\mathbb{F}_q, T)\) 的某些因子的次数之间存在关系。在某些情况下可以更具体。Candelas、de la Ossa 和 Rodriguez Villegas 在 [CDRV01] 中表明，对于 Fermat-Dwork 五次曲铅笔 \(X_\psi\) 和 Greene-Plesser 镜像 \(Y_\psi\)，\(P_{X_\psi}\) 和 \(P_{Y_\psi}\) 共享一个次数为 4 的公因子。

我们将特别关注 K3 表面的详细分析，因此让我们降低一个维度，并注意 K3 表面情况的相应结果。设 \(X_\psi\) 为 Fermat-Dwork 四次曲铅笔。在 [Kad04] 中，Shabnam Kadir 报告了 Xenia de la Ossa 的计算，该计算建立在 Dwork 的结果之上，给出了素数阶域 \(p\) 上的点数：

\[
\text{(1.3)} \quad P_{X_\psi}(T) = R_\psi(T)Q_\psi(T)^2 S_\psi^6(T).
\]

这里（\(\pm\) 的选择取决于 \(p\) 和 \(\psi\)），\(R_\psi(T) = (1 \pm pT)(1 - a_\psi T + p^2 T)\)，\(Q_\psi(T) = (1 \pm pT)(1 \pm pT)\)，当 \(p \equiv 3 \pmod 4\) 时 \(S_\psi(T) = (1 - pT)(1 + pT)\)，否则为 \((1 \pm pT)^2\)。我们将在第 4 节和第 5 节讨论该族在一般 \(\mathbb{F}_q\) 上的点数。

设 \(Y_\psi\) 为 \(\mathbb{P}^3\) 中四次曲的镜像族（使用 Greene-Plesser 和 Fermat 铅笔构造）。然后 de la Ossa 和 Kadir 表明：

\[
\text{(1.4)} \quad Z(Y_\psi/\mathbb{F}_p, T) = \frac{1}{(1-T)(1-pT)^{19}(1-p^2T)R_\psi(T)}.
\]

因子 \(R_\psi(T)\) 对应于全纯形式及其导数的周期，并在镜像对称下保持不变。

可以使用一种称为 Shioda-Inose 结构的自然几何变换将 \(R_\psi(T)\) 与经典算术对象联系起来（参见 [Dol96, ES08, Nas17]）。每个镜像四次曲 \(Y_\psi\) 都允许一个作用 *辛地* 的内同构 \(\iota\)，即保持全纯形式。商 \(Y_\psi/\iota\) 是奇异的。消除奇点得到一个新的 K3 表面。对于一般的 Shioda-Inose 结构，新的 K3 表面是与阿贝尔表面相关的 Kummer 表面。在镜像四次曲的情况下，阿贝尔表面是由 2-isogeny 相关的椭圆曲线 $E_\psi$ 和 $E'_\psi$ 的乘积：

\[
Y_\psi \to Y_\psi/\iota \leftarrow \text{Km}(E_\psi \times E'_\psi).
\]

这样的椭圆曲线对由模态曲线 $X_0(2)/w_2$ 参数化，其中 $w_2$ 是一个 Atkin-Lehner 映射。因此，可以使用模态曲线的性质来研究 \(R_\psi(T)\)。

人们立即会问，Fermat-Dwork 四次曲和五次曲铅笔及其镜像的点计数结果可以推广到何种程度。Daqing Wan 在任何维度上考虑了 Fermat-Dwork 铅笔 $X_\psi$ 及其镜像 $Y_\psi$。在 [Wan06] 中，他表明，对于任何使 \(X_\psi\) 光滑的 \(\psi\)，\(X_\psi\) 和 \(Y_\psi\) 的单位根重合。因此，我们得到点数的同余式：

\[
\text{(1.5)} \quad \#X_\psi(\mathbb{F}_q) \equiv \#Y_\psi(\mathbb{F}_q) \pmod q.
\]

Kadir 在 [Kad04] 和 [Kad06] 中研究了八次卡拉比-雅乌三重的双参数族及其广义 Greene-Plesser 镜像。她表明，在素数阶域上，八次三重及其镜像的 zeta 函数有一个公因子，使用了显式点计数和 toric 变种的技术。在 [Kad06] 中，Kadir 认为，类似的计算将表明，一般来说，如果 $X_{\psi_1, \dots, \psi_r}$ 是 Gorenstein Fano 加权投影空间中卡拉比-雅乌变种的广义 Fermat 铅笔，$Y_{\psi_1, \dots, \psi_r}$ 是 Greene-Plesser 镜像，那么 $Z(X_{\psi_1, \dots, \psi_r}/\mathbb{F}_p, T)$ 和 $Z(Y_{\psi_1, \dots, \psi_r}/\mathbb{F}_p, T)$ 共享一个公因子。

在此类分析的基础上，Kloosterman 在 [Klo07] 中研究了加权投影空间中由除 $x_0 \cdots x_n$ 以外的单项式引起的广义 Fermat 超曲面的变形。他表明，相应的 Picard-Fuchs 方程是广义超几何形式，并利用此结果分析了 zeta 函数的因子分解结构。对角超曲面的更一般变形也出于纯粹算术原因很重要；例如，在 [PT15] 中，Panratz 和 Tuittman 描述了一种算法，使用对角超曲面的一参数变形的 $p$-adic 版本的 Picard-Fuchs 微分方程来计算投影超曲面的 zeta 函数。

Greene-Plesser 镜像对称的算术镜像对称现象的证据引发了这样一个问题：其他镜像构造是否也具有算术含义。在 [MW16] 中，Magyar 和本文作者描述了 Fano toric 变种中卡拉比-雅乌超曲面的实验点计数结果，并给出了满足类似方程 1.5 的同余式的铅笔的推测性表征。[HLYY18] 的作者使用 Hasse-Witt 矩阵来提取关于 toric 卡拉比-雅乌超曲面的单位根的信息。

在以下各节中，我们将讨论 Berglund-Hübsch-Krawitz (BHK) 镜像对称的算术含义。我们首先在第 2 节中回顾 BHK 镜像构造。在第 3 节中，我们描述了来自 [Per13] 的一种组合技巧，用于计算由可逆多项式确定的仿射代数簇上的点数。虽然该方法是初等的，但它以一种暗示更深层次共体学解释的方式借鉴了 BHK 构造的方面。在第 4 节中，我们使用镜像对称的直觉来识别不同卡拉比-雅乌铅笔的 zeta 函数中的公因子。我们的阐述遵循 [DKSSVW18]，尽管我们也讨论了 Kloosterman 在 [Klo18] 中的工作。我们在第 5 节中专注于一组特定的 K3 表面示例；我们利用 Picard-Fuchs 方程和点数的超几何结构来描述这些族的显式动机分解，遵循 [DKSSVW20]。

## 2. Berglund-Hübsch-Krawitz 镜像

让我们回顾 Berglund-Hübsch-Krawitz (BHK) 镜像对称构造的过程。考虑一个多项式 \(F_A\)，它是 \(n+1$ 个变量中的 \(n+1$ 个单项式之和

\[
\text{(2.1)} \quad F_A = \sum_{i=0}^n \prod_{j=0}^n x_j^{a_{ij}}.
\]

我们将 \(F_A$ 视为由整数矩阵 \(A = (a_{ij})$ 确定，因此矩阵的每一行对应一个单项式。

### 定义 2.1. 我们说 \(F_A$ 是 *可逆* 的，如果矩阵 \(A$ 可逆，存在称为 *权重* 的正整数 \(r_j$，使得 \(d := \sum_{j=0}^n r_j a_{ij}$ 对所有 \(i$ 都是同一个常数，并且多项式 \(F_A$ 恰好有一个临界点，即在原点。

### 定义 2.2. 我们说可逆多项式 \(F_A$ 满足 *卡拉比-雅乌 条件*，如果 \(d = \sum_{j=0}^n r_j$。

如果多项式是可逆的并且满足卡拉比-雅乌 条件，则权重确定一个加权投影空间 \(\mathbb{W}\mathbb{P}^n(r_0, \dots, r_n)\)，并且 \(F_A$ 确定该加权投影空间中的一个卡拉比-雅乌 超曲面 \(X_A$。或者，可以将 \(F_A$ 视为从 \(\mathbb{C}^{n+1}$ 到 \(\mathbb{C}$ 的函数；这种观点产生一个 Landau-Ginzburg 模型。

Kreuzer 和 Skarke 在 [KS92] 中证明，任何可逆多项式 \(F_A$ 都可以写成可逆势之和，每个势必须是三种原子类型之一：

\[
\text{(2.2)} \quad W_{\text{Fermat}} := x^\alpha, \quad W_{\text{loop}} := x_1^{a_1} x_2 + x_2^{a_2} x_3 + \dots + x_{m-1}^{a_{m-1}} x_m + x_m^{a_m} x_1, \text{ and } W_{\text{chain}} := x_1^{a_1} x_2 + x_2^{a_2} x_3 + \dots + x_{m-1}^{a_{m-1}} x_m + x_m^{a_m}.
\]

我们将对与 \(F_A$ 相关的托鲁斯 \((\mathbb{C}^*)^{n+1}$ 的三个子组感兴趣。设 \(\text{Aut}(A)$ 为 \(F_A$ 的对角对称，即那些 \((\lambda_0, \dots, \lambda_n) \in (\mathbb{C}^*)^{n+1}$，使得对于所有 \((x_0, \dots, x_n) \in \mathbb{C}^{n+1}$ 都有 \(F_A(\lambda_0 x_0, \dots, \lambda_n x_n) = F_A(x_0, \dots, x_n)$。注意 \(\text{Aut}(F_A)$ 是一个有限阿贝尔群，\(\text{Aut}(F_A)$ 中每个元素的坐标都是单位根。可以通过利用 \(\text{Aut}(F_A)$ 由矩阵 \(A^{-1}$ 的列生成这一事实来计算 \(\text{Aut}(F_A)$；如果 \(r_{ij}$ 是列 \(\rho_j$ 的坐标，那么 \((e^{2\pi i r_{0j}}, \dots, e^{2\pi i r_{nj}})$ 是 \(\text{Aut}(F_A)$ 的相应元素。设 \(SL(F_A) \subset (\mathbb{C}^*)^{n+1}$ 为坐标乘积 \(\lambda_0 \cdots \lambda_n$ 为 1 的 \(F_A$ 的对角对称。设 \(J(F_A)$ 为平凡的对角对称，即作用在 \(\mathbb{W}\mathbb{P}^n(r_0, \dots, r_n)$ 上平凡的 \(SL(F_A)$ 的子组。那么 \(SL(F_A)/J(F_A)$ 在 \(X_A$ 上非平凡地 *辛地* 作用；即，它固定全纯 \(n-1$-形式。

现在，假设我们从与可逆矩阵 \(A$ 对应的卡拉比-雅乌 流形 \(X_A$ 开始。为了构造 \(X_A$ 的 Berglund-Hübsch-Krawitz (BHK) 镜像，我们取转置矩阵 \(A^T$。该矩阵也是可逆的；我们将其权重称为 *对偶权重*。考虑多项式 \(F_{A^T}$。设 \(G^T =\)

