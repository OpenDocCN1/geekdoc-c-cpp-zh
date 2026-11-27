

这些笔记中的证明可能不立即与他的原始论文相似；然而，证明中的所有主要思想都源于吉文塔尔的原始工作。

虽然镜像定理本身是优美且重要的结果，但这些讲座的意图不仅仅是为了历史启示而呈现这两个结果的证明。相反，我们的目标是帮助学生熟悉在两个不同但相关的环境中操纵定位关系的方法。定位是格罗莫夫-威特理论工具箱中仅有的几种计算方法之一，且当前理解高类格罗莫夫-威特和范-贾维斯-鲁安-威特理论的几乎所有方法都利用了在某些辅助模空间上巧妙应用定位。正因如此，我们将属零镜像定理视为一个有用的环境，学生可以通过它今天开始磨练定位技能，以便明天在更具创造性的环境中应用它们，推动该领域的边界。

### 0.1. 目标读者。

这些讲座面向已修读几门代数几何课程的高年级研究生。稍微接触过稳定曲线和稳定映射的模空间当然会很有用；我们建议参考[13, Chapters 22 - 25]以获取关于$\overline{\mathcal{M}}_{g,n}$和$\overline{\mathcal{M}}_{g,n}(X, d)$所需的背景知识。对轨道曲线及其上的线丛有工作性了解也会很有用；一个好的起点是[1]的第1章。

### 0.2. 免责声明。

为了简洁起见，我们选择做出许多省略，并且没有试图使其成为镜像对称的全面叙述。已经存在两部这样的著作，我们强烈推荐它们：[9]和[13]。我们希望这些笔记能作为一个更紧凑的参考，仅强调对证明至关重要的故事方面。

## 1. 等变共体论与定位

在本讲中，我们通过几个具有启发性的例子来介绍等变共体论，这些例子在后续讲座中将至关重要。我们以对镜像定理最适用的形式陈述阿蒂亚和博特的定位定理，并给出定位定理的几个简单应用。

### 1.1. 等变共体论。

在本节中，设$X$为光滑射影品种，设$T = ((t_1, \dots, t_n)) = (\mathbb{C}^*)^n$为在$X$上作用的代数托鲁斯。就像共体环$H^*(X) = H^*(X, \mathbb{Q})$捕捉了$X$的一些交集理论几何一样，_等变共体环_，记作$H_T^*(X)$，捕捉了$X$的一些$T$-等变交集理论几何。正式定义并不立即启人深思，因此我们选择省略它们；基本上，这些讲座证明所需的所有性质都可以从以下例子中窥见。如需更详尽的处理，读者可参阅[2]。

第一个例子涉及几何（因此作用）平凡的情况。

### 示例1.1.1. 设$X = \text{pt}$为一个点。那么$H_T^*(\text{pt})$是一个分级多项式环

$H_T^*(\text{pt}) = \mathbb{Q}[\alpha_1, \dots, \alpha_n]$，

其中\(\deg_T(\alpha_i) = 2\)。解释类\(\alpha_i\)的一种方式是将其视为等变向量丛的切恩类。正式定义的一个标准推论是

\(\alpha_i = c_1(\mathcal{O}_{\alpha_i}).\)

其中$\mathcal{O}_{\alpha_i}$是在$X = \text{pt}$上的几何平凡但纤维上$T$-作用由$v \mapsto t^{-1}v$给出的等变线丛。事实上，点上的任何$T$-等变向量丛（即任何$T$-表示）都唯一地分解为线丛$\mathcal{O}_{\alpha_i}$的张量积的直和，其切恩类可以由切恩类关于张量积和直和的通常性质来确定。

第二个重要例子涉及几何非平凡但作用平凡的情况。

### 示例1.1.2. 设\(T\)在\(X\)上平凡作用。那么

\(H_T^*(X) = H^*(X) \otimes \mathbb{Q}[[\alpha_1, \dots, \alpha_n]].\)

如果\(V\)是在$X$上的（等变平凡的）秩-$r$向量丛，那么$V$的欧勒类是顶切恩类：

\(e(V) := c_r(V) \in H_T^{2r}(X) \subset H_T^{2r}(X).\)

在$V$上施加$T$-作用，例如$v \mapsto t^{-\alpha} v := t_1^{-\alpha_1 v} \cdots t_n^{-\alpha_n v}$，等同于与一个等变线丛张量。$V \otimes \mathcal{O}_\alpha$，其中$\alpha = a_1 \alpha_1 + \cdots + a_n \alpha_n$。在这种情况下，

\(e(V \otimes \mathcal{O}_\alpha) = c_r(V) + c_{r-1}(V)\alpha + \cdots + c_1(V)\alpha^{r-1} + \alpha^r \in H_T^{2r}(X).\)

特别是，只要我们正式逆转类$\alpha$，欧勒类在等变共体论中就是可逆的：

\(e^{-1}(V \otimes \mathcal{O}_\alpha) = \frac{1}{\alpha^r} \sum_{0 \le k \le \dim(X)} \left( \frac{c_1(V)}{\alpha} - \dots - \frac{c_{r-1}(V)}{\alpha^{r-1}} - \frac{c_r(V)}{\alpha^r} \right)^k .\)

更一般地，如果$T$在$X$上平凡作用且$V$是一个等变向量丛，使得

\(X = \text{Tot}(V)^T,\)

那么$e(V)$在$H_T^*(X)$中是可逆的，在正式逆转一些等变参数之后。

最后一个例子涉及射影空间上的标准托鲁斯作用，其中几何和作用都是非平凡的。

### 示例1.1.3. 设$T = (\mathbb{C}^*)^{n+1}$通过

\([x_0, \dots, x_n] \mapsto [t_0 x_0, \dots, t_n x_n].\)

作用于$\mathbb{P}^n$。那么

\(H_T^*(\mathbb{P}^n) = \frac{\mathbb{Q}[H, \alpha_0, \dots, \alpha_n]}{(H - \alpha_0) \cdots (H - \alpha_n)}. \quad (1)\)

在通常共体论中，我们将$H$解释为第一切恩类，$H = c_1(\mathcal{O}_{\mathbb{P}^n}(1))$，这里基本也是如此。回顾$\mathcal{O}_{\mathbb{P}^n}(1)$的总空间可以全局定义为

\(\text{Tot}(\mathcal{O}_{\mathbb{P}^n}(1)) = \frac{(\mathbb{C}^{n+1} \setminus \{0\}) \times \mathbb{C}}{\mathbb{C}^*}, \quad (2)\)

![](img/7f7c40051ee673381f85912431adc094_56_0.png)

图1. $\mathbb{P}^2$的$T = (\mathbb{C}^*)^3$-等变结构。

其中$\mathbb{C}^*$对分子中的$n+2$个坐标进行对角作用；前$n+1$个坐标$(x_0, \dots, x_n)$对应于$\mathbb{P}^n$上的齐次坐标，最后一个坐标$v$对应于纤维坐标。商(2)可以以规范方式变为等变：

$[x_0, \dots, x_n, v] \mapsto [t_0 x_0, \dots, t_n x_n, v],$

并且在$\mathbb{P}^n$的$T$-等变几何中，我们将始终将$\mathcal{O}_{\mathbb{P}^n}(1)$视为带有此$T$-作用的(2)，并定义

$H := c_1(\mathcal{O}_{\mathbb{P}^n}(1)) \in H_T^*(\mathbb{P}^n).$

将$\mathcal{O}_{\mathbb{P}^n}(1)$与$\mathcal{O}_{\alpha_n}$张量，等同于让$T$通过$v \mapsto t^{-1} \alpha_n v$对(2)的最后一个坐标作用。从描述(2)中，我们看到$v = x_r$下降为$\mathcal{O}_{\mathbb{P}^n}(1) \otimes \mathcal{O}_{-\alpha_q}$的一个$T$-等变截面。事实上，$\mathcal{O}_{\mathbb{P}^n}(1) \otimes \mathcal{O}_{-\alpha_q}$的$T$-等变截面集是$v = x_r$的标量倍数。由于顶切恩类通常被解释为一般截面消失的（庞加莱对偶），我们应将$H - \alpha_i$解释为$x_i$的消失：

$H - \alpha_i = [\{x_i = 0\}].$

进一步地，我们解释

$\prod_{i \in I} (H - \alpha_i) = [\{x_i = 0 : \forall i \in I\}],$

并且(1)中的关系有自然解释：$\{x_i = 0 : \forall i\} = \emptyset$。

如果$i_j: p_j \to \mathbb{P}^n$是第$j$个坐标点的嵌入，其中$0 \le j \le n$，那么描述(2)意味着$i_j^* \mathcal{O}_{\mathbb{P}^n}(1) = \mathcal{O}_{\alpha_j}$。因此，通过将$H$限制在固定点上，我们得到

$i_j^* H = \alpha_j.$

同样，将切触丛限制到$p_j$并使用局部坐标$z_k = x_k/x_j$，我们得到

$i_j^* T \mathbb{P}^n = \bigoplus_{k \neq j} \mathbb{C} \left\{ \frac{\partial}{\partial z_k} \right\} = \bigoplus_{k \neq j} \mathcal{O}_{\alpha_j - \alpha_k}.$

