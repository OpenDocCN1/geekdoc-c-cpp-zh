

法范丛 $N_{S/X}$. 由于 $X$ 是满足 $K_X = \mathcal{O}_X$ 的3-重，由附加公式可得

$N_{S/X} = K_X$.

将 $N_{S/X}$ 中的零截面收缩，我们得到一个关于 $S$ 的锥，其局部方程为

$x^3 + y^3 + z^3 + w^3 = 0$.

对该方程进行变形，我们得到一个光滑形

$x^3 + y^3 + z^3 + w^3 = t \quad (t \neq 0)$,

它是 $\mathbb{C}^4$ 中的一个 cubic 3-重。紧化两边，我们取 $X' := \mathbb{P}(K_S \oplus \mathcal{O})$，且 $Y'$ 是 $\mathbb{P}^4$ 中的一个 cubic 3-重。这是 cubic 极值跃迁的局部模型。

### 备注。

考虑局部模型的原因在于，局部模型通常是托里克的，因此可以使用标准的定位方法进行计算。当局部模型被理解后，自然的下一步是使用退化技术将局部结果全局化。这种方法已在许多著作中被采用。

### 示例 4.2.

[2] 中出现的 cubic 极值跃迁的全局例子通过如下方式得到。令 $Y_0$ 为 $\mathbb{P}^4$ 中由以下方程定义的光滑五次超曲面：

$x_0^2(t x_0^3 + x_1^3 + x_2^3 + x_3^3 + x_4^3) + x_0 f(x_1, \cdots, x_4) + g(x_1, \cdots, x_4) = 0$,

其中 $t \neq 0$，且 $f, g$ 分别是次数为 4 和 5 的通用齐次多项式。$Y_0$ 可变形为 $\overline{Y}_0$，这是由以下方程定义的奇异品种：

$x_0^2(x_1^3 + x_2^3 + x_3^3 + x_4^3) + x_0 f(x_1, \cdots, x_4) + g(x_1, \cdots, x_4) = 0$.

由于 $f$ 和 $g$ 是通用的，$\overline{Y}_0$ 在 $P := [1:0:0:0:0]$ 处有一个唯一奇点（三重点）。令 $X_0$ 为在 $P$ 处对 $\overline{Y}_0$ 的爆破，则 $X_0 \to \overline{Y}_0$ 是一个 crepant 分辨率，收缩一个 cubic 曲面。因此，过程 $X_0 \to \overline{Y}_0 \rightsquigarrow Y_0$ 是 Calabi-Yau 3-重之间 cubic 极值跃迁的一个例子。

### 示例 4.3.

人们还可以考虑次数为 4 的 Type II 极值跃迁的局部模型，其中双理性图将一个次数-4 的 del Pezzo 曲面收缩到一个具有 (2,2) 完全交集奇点的点。令 $E$ 为 Calabi-Yau 3-重 $X$ 内部的一个次数-4 del Pezzo 曲面，在 $\pi$ 下它被收缩到一个点。考虑 $E$ 周围的一个管状邻域，它可以与其法范丛 $N_{E/X}$ 相识别。由附加公式可得 $N_{E/X} \simeq K_E$。在双理性态射 $\pi$ 下，分子被收缩到一个点，其奇点由两个具有二次主项的多项式的完全交集给出。局部消去该奇点可得到 $\mathbb{P}^5$ 中的一个 (2,2) 完全交集。我们紧化 $N_{E/X} \simeq K_E$ 并取 $X' := \mathbb{P}(K_E \oplus \mathcal{O})$，而 $Y'$ 是 $\mathbb{P}^5$ 中的一个 (2,2) 完全交集。从 $X'$ 到 $Y'$ 的过程是次数为 4 的 Type II 极值跃迁的局部模型。

### 示例 4.4.

我们可以构造一个次数为 4 的 Type II 极值跃迁的 Calabi-Yau 例子。我们从两个形成完全交集的二次齐次多项式 $f(x_1, x_2, x_3, x_4, x_5), g(x_1, x_2, x_3, x_4, x_5)$ 开始。令 $Y_1$ 为 $\mathbb{P}^5$ 中由以下两个方程定义的射影品种：

$f(x_1, x_2, x_3, x_4, x_5) + t x_0^2 = 0$,

$x_0^2(g(x_1, x_2, x_3, x_4, x_5) + tx_0^2) + x_0 g_1(x_1, x_2, x_3, x_4, x_5) + g_2(x_1, x_2, x_3, x_4, x_5) = 0$, 其中 $t \neq 0$，$g_1$ 和 $g_2$ 分别是次数为 3 和 4 的通用齐次多项式。$Y_1$ 可变形为 $\overline{Y}_1$，其定义方程为：$f(x_1, x_2, x_3, x_4, x_5) = 0, x_0^2 g(x_1, x_2, x_3, x_4, x_5) + x_0 g_1(x_1, x_2, x_3, x_4, x_5) + g_2(x_1, x_2, x_3, x_4, x_5) = 0$。由于 $g_1$ 和 $g_2$ 是通用的，我们可以假设 $\overline{Y}_1$ 在 $P := [1 : 0 : 0 : 0 : 0]$ 处有一个唯一奇点。令 $X_1$ 为在 $P$ 处对 $\overline{Y}_1$ 的爆破，则 $X_1 \to \overline{Y}_1$ 将是一个 crepant 分辨率，其中例外分子是一个次数为 4 的 del Pezzo 曲面。因此，过程 $X_1 \to \overline{Y}_1 \rightsquigarrow Y_1$ 是一个次数为 4 的 Type II 极值跃迁的 Calabi-Yau 例子。

### 示例 4.5.

另一个次数为 4 的 Type II 极值跃迁例子以类似方式得到。令 $f, g$ 如示例 4.4 所示。取 $Y_2$ 为 $\mathbb{P}^5$ 中由 $x_0(f(x_1, x_2, x_3, x_4, x_5) + tx_0^2) + f_1(x_1, x_2, x_3, x_4, x_5) = 0, x_0(g(x_1, x_2, x_3, x_4, x_5) + tx_0^2) + g_1(x_1, x_2, x_3, x_4, x_5) = 0$ 定义的射影品种，其中 $t \neq 0$ 且 $f_1, g_1$ 都是次数为 3 的齐次多项式。$Y_2$ 可在 $\mathbb{P}^5$ 内变形为 $\overline{Y}_2$，其定义方程为 $x_0 f(x_1, x_2, x_3, x_4, x_5) + f_1(x_1, x_2, x_3, x_4, x_5) = 0, x_0 g(x_1, x_2, x_3, x_4, x_5) + g_1(x_1, x_2, x_3, x_4, x_5) = 0$。通过通用地选择 $f_1$ 和 $g_1$，我们可以假设 $\overline{Y}_2$ 在 $P := [1 : 0 : 0 : 0 : 0]$ 处有一个唯一奇点。我们随后取 $X_2$ 为在 $P$ 处对 $\overline{Y}_2$ 的爆破，则 $X_2 \to \overline{Y}_2$ 是一个 crepant 分辨率，其中例外分子也是一个次数为 4 的 del Pezzo 曲面。因此，过程 $X_2 \to \overline{Y}_2 \rightsquigarrow Y_2$ 是另一个次数为 4 的 Type II 极值跃迁的 Calabi-Yau 例子。

在 [13, 14] 中，证明了以下定理：

### 定理 4.6.

猜想 3.1 对示例 4.1 至 4.5 成立。

### 备注。

示例 4.1 至 4.5 的共同特征是 $X$ 和 $Y$ 可以分别实现为某些托里克品种 $\tilde{X}$ 和 $\tilde{Y}$ 的完全交集，且 $\tilde{X}$ 可以通过在一点处爆破 $\tilde{Y}$ 得到。在定理 4.6 的证明中，我们使用镜像定理将量子 $D$-模转化为 Picard-Fuchs 方程。定义 $X$ 和 $Y$ 的组合数据之间存在非常紧密的联系，这使我们能够找到 $X$ 和 $Y$ 的 $I$-函数之间的关系。

## 5. 结论

理解 Gromov-Witten 理论在极值跃迁下的变化无疑是镜像对称中一个有趣且重要的研究领域。在提出猜想 3.1 之后，我们期望更多例子将得到验证，并将开辟新的方向来理解高亏格 Gromov-Witten 不变量在极值跃迁下的关系。猜想 3.1 也对镜像手术猜想 [11] 有所启发，我们期望在 B-模型理论中对镜像手术存在类似的陈述。最终，这可能帮助我们更好地理解镜像对称在 Calabi-Yau 3-重之间的极值跃迁下通常是如何被保留的。

## 致谢

作者感谢 Tyler Jarvis、Nathan Priddis 和 Yongbin Ruan 在 Snowbird 组织精彩的研讨会。他感谢编辑提供改进本论文的宝贵意见和建议。

## 参考文献

- [1] Ti-Ming Chiang, Brian R. Greene, Marc M. Gross, 和 Yakov Kantor, 黑洞凝聚与卡拉比-雅乌多重体的网络, Nuclear Phys. B Proc. Suppl. **46** (1996), 82-95. DOI 10.1016/0920-5632(96)00010-2. S-对偶与镜像对称 (Trieste, 1995). MR1411461
- [2] M. Gross, D. Huybrechts, 和 D. Joyce, _卡拉比-雅乌多重体及相关几何_, Universitext, Springer-Verlag, Berlin, 2003. 2001年6月在Nordfjordeid举行的暑期学校讲座. MR1963559
- [3] Mark Gross, _变形卡拉比-雅乌三重_, Math. Ann. **308** (1997), no. 2, 187-220. DOI 10.1007/s002080050072. MR1464900
- [4] Hiroshi Iritani, _自由循环空间上的量子D-模与等变Floer理论_, Math. Z. **252** (2006), no. 3, 577-622. DOI 10.1007/s00209-005-0857-9. MR2207706
- [5] Hiroshi Iritani 和 Ji Xiong, _极值跃迁与量子共调学：托里克轨道化体的例子_, Kyoto J. Math. **56** (2016), no. 4, 873-905. DOI 10.1215/21562261-3664959. MR3568645
- [6] Yuan-Pin Lee, Hui-Wen Lin, 和 Chin-Lung Wang, _卡拉比-雅乌三重锥跃迁中的 Insets A + B 理论_, J. Differential Geom. **110** (2018), no. 3, 495-541. DOI 10.4310/jdg/1542432628. MR3880323
- [7] Yuan-Pin Lee, Hui-Wen Lin, 和 Chin-Lung Wang, _翻转、动机与量子环的不变性_, Ann. of Math. (2) **172** (2010), no. 1, 243-290. DOI 10.4007/annals.2010.172.243. MR2680420
- [8] Yuan-Pin Lee, Hui-Wen Lin, 和 Chin-Lung Wang, _普通翻转下量子环的不变性 I：量子修正与归约到局部模型_, Algebr. Geom. **3** (2016), no. 5, 578-614. DOI 10.14231/AG-2016-026. MR3568338
- [9] Yuan-Pin Lee, Hui-Wen Lin, 和 Chin-Lung Wang, _普通翻转下量子环的不变性 II：一个量子Leray-Hirsch定理_, Algebr. Geom. **3** (2016), no. 5, 615-653. DOI 10.14231/AG-2016-027. MR3568339
- [10] Yuan-Pin Lee, Hui-Wen Lin, 和 Chin-Lung Wang, _双理性态射与跃迁下的量子共调学_, String-Math 2015, Proc. Sympos. Pure Math., vol. 96, Amer. Math. Soc., Providence, RI, 2017, pp. 149-183. MR3751817
- [11] Ai-Min Li 和 Yongbin Ruan, _卡拉比-雅乌3-重的交集手术与Gromov-Witten不变量 I_, Invent. Math. **145** (2001), no. 1, 151-218. DOI 10.1007/s002220100146. MR1839289
- [12] Etienne Mann 和 Thierry Mignot, _托里克 nef 完全交集的量子D-模_, Internat. J. Math. **28** (2017), no. 6, 1750047, 49. DOI 10.1142/S0129167X17500471. MR3663796
- [13] R. Mi, _Cubic 极值跃迁与Gromov-Witten理论_, arXiv:1711.11014 (2017).
- [14] R. Mi, _次数-4 Type II 极值跃迁下的Gromov-Witten理论_, arXiv:1810.07683 (2018).
- [15] Miles Reid, _K = 0 的3-重的模空间尽管如此仍可能是不可约的_, Math. Ann. **278** (1987), no. 1-4, 329-334. DOI 10.1007/BF01458074. MR909231
- [16] P. M. H. Wilson, _Calabi-Yau三重上的Kähler锥_, Invent. Math. **107** (1992), no. 3, 561-583. DOI 10.1007/BF01231902. MR1156062

密歇根大学数学系, 安娜堡, 密歇根州, 48105
_电子邮件地址_: `rongxiao@umich.edu`

