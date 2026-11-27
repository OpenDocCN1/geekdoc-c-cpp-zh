

![](img/7f7c40051ee673381f85912431adc094_195_0.png)

### 示例 2.2. 下图给出了锥面跃迁的一个例子，

$\mathcal{O}_{\mathbb{P}^1}(-1) \oplus \mathcal{O}_{\mathbb{P}^1}(-1)$

![](img/7f7c40051ee673381f85912431adc094_195_1.png)

其中 $\overline{Y} := \{xw - yz = 0\} \subseteq \mathbb{C}^4$ 被称为锥面。态射 $\pi$ 是 $\mathbb{P}^1$ 的双有理收缩。确实，我们有

$\mathcal{O}_{\mathbb{P}^1}(-1) \oplus \mathcal{O}_{\mathbb{P}^1}(-1) = \left\{ (x, y, z, w), [p_0 : p_1]; \begin{pmatrix} x & y \\ p_0 & p_1 \end{pmatrix} = \begin{pmatrix} z & w \\ p_0 & p_1 \end{pmatrix} = 0 \right\} \subset \mathbb{C}^4 \times \mathbb{P}^1,$

并且 $\pi$ 由投影到第一个因子 $\mathbb{C}^4 \times \mathbb{P}^1 \to \mathbb{C}^4$ 诱导。另一方面，可以将 $\overline{Y}$ 视为 2×2 奇异复矩阵的集合。因此 $\overline{Y} \rightsquigarrow SL_2(\mathbb{C})$ 是一个平滑化。

### 注释. 在示例 2.2 中，$\mathcal{O}_{\mathbb{P}^1}(-1) \oplus \mathcal{O}_{\mathbb{P}^1}(-1)$ 在拓扑上是 $S^2$ 上的 $\mathbb{R}^4$-丛，而 $SL_2(\mathbb{C})$ 在拓扑上与 $T^*S^3$ 同胚。因此，锥面跃迁是从 $\mathbb{R}^4 \times S^2$ 到 $S^3 \times \mathbb{R}^3$ 的拓扑外科手术。

### 定义 2.3. 如果双有理收缩 $\pi : X \to \overline{Y}$ 在代数范畴中不能分解，则极值跃迁 $X \to \overline{Y} \rightsquigarrow Y$ 称为原始的。

根据 P.M.H. Wilson [16] 对双有理收缩的分类，原始极值跃迁有三种类型：

- 类型 I（小跃迁）：$\pi$ 收缩一组曲线的并集
- 类型 II：$\pi$ 将一个除子收缩到一个点
- 类型 III：$\pi$ 将一个除子收缩到一条曲线

在他们的开创性工作中，Li-Ruan [11] 研究了通过锥面跃迁相关的两个 Calabi-Yau 3-倍之间 Gromov-Witten 不变量的变化，其中被收缩曲线的法丛为 $\mathcal{O}_{\mathbb{P}^1}(-1) \oplus \mathcal{O}_{\mathbb{P}^1}(-1)$。他们的结果可以直接推广到 Calabi-Yau 3-倍之间所有类型 I 的极值跃迁，因为小跃迁可以形变为一组锥面跃迁，而 Gromov-Witten 不变量是形变不变量。

为了描述 Li-Ruan 的结果，我们首先需要固定符号。回顾，对于任何光滑射影品种 $X$ 和固定类 $\beta \in H_2(X, \mathbb{Q})$，存在一个模空间 $\overline{\mathcal{M}}_{g,n}(X, \beta)$，它参数化稳态射 $f : C \to X$ 的同构类，其中 $C$ 是带有 $n$ 个标记点的属 $g$ 节点曲线，且 $f_*[C] = \beta$。设 ev$_i$ 为第 $i$ 个评价映射，则对于 $\gamma_i \in H^*(X, \mathbb{Q})$，Gromov-Witten 不变量定义为积分

$\langle \gamma_1, \cdots, \gamma_n \rangle_{g,\beta}^X := \int_{[\overline{\mathcal{M}}_{g,n}(X, \beta)]^{vir}} \text{ev}_1^*\gamma_1 \cup \cdots \cup \text{ev}_n^*\gamma_n,$

其中 $[\overline{\mathcal{M}}_{g,n}(X, \beta)]^{vir}$ 是支持在 $H_{2d}(X, \mathbb{Q})$ 上的虚基本类，$d = \int_\beta c_1(X) + (\dim X - 3)(1 - g) + n$ 是虚维数。直观地，上述 Gromov-Witten 不变量可以解释为在 $X$ 上穿过由 $\gamma_i$ 确定的子流形的属 $g$ 节点曲线的计数。然而，Gromov-Witten 不变量通常是有理数。

当目标是一个 Calabi-Yau 3-倍 $X$，即 $c_1(X) = 0$ 且 $H^1(X, \mathcal{O}_X) = 0$ 时，$\overline{M}_{g,0}(X, \beta)$ 的虚维数为零。$X$ 的 Gromov-Witten 不变量可以归约为以下数值：

$N_{g,\beta}^X := \int_{[\overline{M}_{g,0}(X,\beta)]^{vir}} 1.$

如果两个 Calabi-Yau 3-倍 $X$ 和 $Y$ 通过锥面跃迁相关，Li-Ruan [11] 证明了以下定理：

### 定理 2.4. 锥面跃迁诱导了一个满射 $\pi : H_2(X, \mathbb{Q}) \to H_2(Y, \mathbb{Q})$，使得对于所有非零 $\beta \in H_2(Y, \mathbb{Q})$，我们有

$N_{g,\beta}^Y = \sum_{\pi(\beta')=\beta} N_{g,\beta'}^X.$

### 注释. Li-Ruan 的定理表明，$Y$ 的 Gromov-Witten 不变量可以利用 $X$ 的 Gromov-Witten 不变量来计算，但反之则不行。这体现了极值跃迁的非对称性。虽然计算高属 Gromov-Witten 不变量通常非常困难，但该定理告诉我们，$X$ 和 $Y$ 之间所有高属 Gromov-Witten 不变量都由这个简单公式相关联。

## 3. 极值跃迁的猜想框架

虽然类型 I 极值跃迁在许多著作 [5, 6, 10] 中被研究，但由于缺乏良好的表述，过去二十年中对类型 II 和类型 III 极值跃迁没有进行过此类工作。2017 年，作者在研究立方极值跃迁下的 Gromov-Witten 理论变化 [13] 时取得了新进展，这是类型 II 极值跃迁的第一个例子。有人提出了使用量子 $D$-模语言来描述极值跃迁下 Gromov-Witten 理论变化的猜想框架。该框架随后在涉及 Calabi-Yau 3-倍的几个例子中得到验证（参见第 4 节）。

对于镜像对 $(X, \hat{X})$，镜像对称在 $X$ 的量子连接和 $\hat{X}$ 的 Gauss-Manin 连接之间建立了对应关系。回顾，给定一个光滑射影品种 $X$，并令 $T_1, \cdots, T_r$ 成为 $H^2(X, \mathbb{C}^*)$ 的一组基，坐标为 $q_1, \cdots, q_r$，可以在以下平凡丛上定义一个可积连接，

$H^2(X, \mathbb{C}^*) \times H^{2*}(X, \mathbb{C}) \to H^2(X, \mathbb{C}^*),$ 
\(\nabla_i := q_i \frac{\partial}{\partial q_i} - T_i \star (\dots),\)

其中 $\star$ 是小量子积，是普通杯积的一种形变。小量子积的结构常数是 $X$ 的属零 Gromov-Witten 不变量的生成级数。变量 $q_1, \cdots, q_r$ 被称为量子变量，可以视为 $X$ 扩展 Kähler 模空间的局部坐标。这个可积连接产生一个 holonomic $D$-模，称为 $X$ 的量子 $D$-模。可以将量子 $D$-模视为编码了 $X$ 的属零 Gromov-Witten 理论。

当 $X$ 是 GIT 商中的超曲面或完全交集时（这是大多数已知 Calabi-Yau 3-倍例子的情况），研究扭曲 Gromov-Witten 不变量更为自然，这些可以被视为 $X$ 的 Gromov-Witten 不变量，其共体输入来自环境品种。我们有一个类似的环境部分量子 $D$-模概念，其定义更为复杂。我们这里不会给出完整定义，但仅指出，当存在镜像定理时，这个环境部分量子 $D$-模可以被识别为由 I-函数生成的循环 $D$-模，I-函数通常是 B-模理论中 Picard-Fuchs 方程解所产生的共体值超几何级数。因此，大多数已知 Calabi-Yau 3-倍例子的环境部分量子 $D$-模都可以显式计算。

假设两个光滑射影品种 X 和 Y 通过一个原始极值跃迁相关。令 H(X) 和 H(Y) 分别表示 X 和 Y 的（环境部分）量子 $D$-模。在 [13] 中，提出了以下猜想框架：

> ### 猜想 3.1. 可以对 H(X) 在扩展 Kähler 模空间上进行解析延续，以得到一个 $D$-模 $\bar{\mathcal{H}}(X)$。存在一个除子 $E$ 和一个子模 $\bar{\mathcal{H}}^E(X) \subseteq \bar{\mathcal{H}}(X)$，它具有最大平凡 $E$-单值重续，使得
> $$
> \bar{\mathcal{H}}^E(X)|_E \simeq \mathcal{H}(Y),
> $$
> 
> 其中 $\bar{\mathcal{H}}^E(X)|_E$ 是限制到 $E$。

该猜想基于若干观察。由于极值跃迁的非对称性，我们期望 $\bar{\mathcal{H}}(Y)$ 可以从 $\bar{\mathcal{H}}(X)$ 中恢复，正如 Li-Ruan 的结果（定理 2.5）所暗示的那样。通常 $\bar{\mathcal{H}}(X)$ 的秩高于 H(Y) 的秩，且 H(X) 也会涉及更多量子变量。为了关联量子变量，需要一个解析延续过程，这在翻转的研究中也是如此。因此，H(Y) 的量子变量将被识别为 $\bar{\mathcal{H}}(X)$ 中量子变量的一个子集。由于 $\bar{\mathcal{H}}(X)$ 的秩仍高于 H(Y) 的秩，人们期望找到 $\bar{\mathcal{H}}(X)$ 到一个子模的限制，以便消除额外的量子变量。为了使这个限制起作用，子模必须在与 X 相关的扩展 Kähler 模空间中某个除子 $E$ 周围具有平凡单值重续。结果表明，在许多特定例子中，该子模正是 $E$ 周围的单值重续不变部分。

## 4. 类型 II 极值跃迁的例子

在本节中，我们将给出几个类型 II 极值跃迁的特定例子，其中猜想 3.1 得到验证。

> ### 示例 4.1. 第一个被研究的例子是立方极值跃迁的局部模型。令 X 和 Y 为 Calabi-Yau 3-倍，且 $X \to \bar{Y} \rightsquigarrow Y$ 为一个立方极值跃迁，即 $X \to \bar{Y}$ 将 X 中的一个立方曲面 S 收缩到 $\bar{Y}$ 中的一个三重点。假设 S 上的曲线在 X 的 Mori 锥中生成一个极值射线，那么根据 M. Gross [3] 的结果，Y 总可以平滑化为一个 Calabi-Yau 3-倍 Y。局部模型首先通过考虑局部外科手术获得：取 X 中 S 的一个管状邻域，它可以被识别为

