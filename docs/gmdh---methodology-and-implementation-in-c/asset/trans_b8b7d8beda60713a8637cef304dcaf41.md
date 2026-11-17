

- [9] Hastie, T.、Tibshirani, R. 和 Friedman, J. (2001)。《统计学习基础：数据挖掘、推断与预测》，Springer-Verlag，纽约。
- [10] Nikolaev, N.Y. 和 Iba, H. (2003)。用于时间序列建模的多项式谐波GMDH学习网络，《Neural Networks》，16，第1527–1540页。
- [11] Green, D.G.、Reichelt, R.E. 和 Bradbury, R.H. (1988)。GMDH算法的统计行为，《Biometrics》，44，第49–69页。
- [12] Ivakhnenko, A.G. (1970)。工程控制论问题中的启发式自组织，《Automatica》，6，207–219。
- [13] Farlow, S.J. (1984)。《建模中的自组织方法：GMDH类型算法》，Marcel Dekker Inc.，纽约，巴塞尔，第350页。
- [14] Lorenz, E.N. (1969)。自然出现相似物所揭示的大气可预测性，《Journal of the Atmospheric Sciences》，26，第636–646页。
- [15] Lemke, F. 和 Müller, J.-A. (1997)。投资组合交易系统的自组织数据挖掘，《Journal of Computational Intelligence in Finance》，5(6)，第12–26页。
- [16] Müller, J.-A. 和 Lemke, F. (2003)。《自组织数据挖掘：从数据中提取知识》，Trafford Publishing，加拿大。http://knowledgemining-
- [17] Ivakhnenko, G. (2008)。基于相似物复合GMDH算法的短期过程预测，《第二届创新建模国际会议论文集》，2008年9月15–19日，乌克兰基辅，第241–245页。
- [18] openGMDH (2012)。GMDH wiki与代码开发。原网址：http://opengmdh.org [已关闭]。
- [19] 数据处理的群方法。参见：http://en.wikipedia.org/wiki/GMDH。
- [20] Geos Research Group, LLC (2014)。GMDH Shell。参见：http://www.gmdhshell.com。
- [21] Turing, A.M. (1950)。计算机器与智能，《Mind》，59，第433–460页。
- [22] Engelbrecht, A.P. (2001)。《计算智能导论》，第2版，Wiley，奇切斯特。
- [23] Nariman-Zadeh, N.、Darvizeh, A.、Felezi, M.E. 和 Gharababaei, H. (2002)。使用GMDH型神经网络和奇异值分解对金属粉末爆炸压实过程进行多项式建模，《Modeling Simul. Sc. Eng.》，10，727–744。
- [24] Nariman-Zadeh, N.、Darvizeh, A. 和 Ahmad-Zadeh, G.R. (2003)。使用奇异值分解的GMDH型神经网络混合遗传设计，用于预测爆炸切割过程中作用的压力，《Proc. Instn. Mech. Engrs》，217，Part B：第779–790页。
- [25] Onwubolu, G.C. (2007)。用于归纳建模的混合差分进化与数据处理群方法设计，《国际归纳建模研讨会论文集》，捷克布拉格，第87–95页。
- [26] Onwubolu, G.C. (2008)。用于建模与预测的混合差分进化与数据处理群方法网络设计，《Inf. Sci.》178，第18期，第3616–3634页。

## GMDH多层迭代算法（MIA）

Godfrey C. Onwubolu

本章介绍GMDH多层迭代算法（MIA）网络的基本原理，这些原理在文献中已有充分记载。文中还给出了GMDH算法计算的主要步骤。这些函数按其在随附CD中出现的顺序进行描述，为该GMDH变体提供了无差错的计算机代码。使用基本的GMDH-MIA网络求解了两个示例；第一个示例较易建模，取自Farlow的著作[1]；第二个示例取自作者关于刀具磨损估计的实验室实验工作。结果表明，基本的GMDH-MIA网络可用于建模；然而，通过加入一些改进策略可以获得更好的结果。用户可以根据自身具体需求修改代码，从而使GMDH对更广泛的归纳建模社区更加有用。

### 2.1 多层迭代算法（MIA）网络

数据处理群方法（GMDH）由Ivakhnenko提出（详见[1–5]），用于识别输入与输出变量之间的非线性关系。多层迭代（MIA）网络是GMDH的一个变体。对于多输入单输出的自组织网络，其输入与输出之间的MIA关系可以用无限维Volterra-Kolmogorov-Gabor（VKG）多项式表示，形式如下[2]：

\[
y_n = a_0 + \sum_{i=1}^M a_i x_i + \sum_{i=1}^M \sum_{j=1}^M a_{ij} x_i x_j + \sum_{i=1}^M \sum_{j=1}^M \sum_{k=1}^M a_{ijk} x_i x_j x_k + \cdots \tag{2.1}
\]

其中 \(X = (x_1, x_2, ..., x_M)\) 为输入变量向量，\(A = (a_0, a_i, a_{ij}, a_{ijk}, ...)\) 为系数或权重向量。

#### 2.1.1 GMDH层

构建GMDH网络时，会生成所有输入组合并将其送入网络的第一层。随后对该层的输出进行分类和筛选，作为下一层的输入，并将所选输出的所有组合送入第2层。只要后续每一层 \(layer_{(n+1)}\) 比 \(layer_{(n)}\) 产生更好的结果，该过程就会持续进行。当发现 \(layer_{(n+1)}\) 不如 \(layer_{(n)}\) 时，过程即停止。

#### 2.1.2 GMDH节点

自组织网络由基本多项式神经元构成，每个神经元只有一对不同的输入 \((x_i, x_j)\)。每一层由生成的节点组成，每个节点在其来源处接受特定的输入组合对。每个节点产生一组系数 \(a_i\)，其中 \(i \in \{0, 1, 2, ..., m\}\)，从而利用*训练*数据估计等式(2.2)。该等式通过使用*测试*数据计算预测值 \(\hat{y}\) 与实际值 \(y\) 的均方误差来检验拟合程度，如等式(2.3)所示：

\[
\hat{y}_n = a_0 + a_1 x_{i_n} + a_2 x_{j_n} + a_3 x_{i_n} x_{j_n} + a_4 x_{i_n}^2 + a_5 x_{j_n}^2 \tag{2.2}
\]

\[
e = \sum_{n=1}^N (\hat{y}_n - y_n)^2 \tag{2.3}
\]

在确定能产生“最佳拟合”的 **a** 值时，对等式(2.3)分别求关于每个常数值 \(a_i\) 的偏导数，并令其等于零：

\[
\frac{\partial e}{\partial a_i} = 0 \tag{2.4}
\]

展开等式(2.4)可得到以下方程组，并使用训练数据集求解：

\[
\sum_{n=1}^N y = \sum_{n=1}^N \left( a_0 + a_1 x_i + a_2 x_j + a_3 x_i x_j + a_4 x_i^2 + a_5 x_j^2 \right) \tag{2.5}
\]

\[
\sum_{n=1}^N y x_i = \sum_{n=1}^N \left( a_0 x_i + a_1 x_i^2 + a_2 x_i x_j + a_3 x_i^2 x_j + a_4 x_i^3 + a_5 x_i x_j^2 \right) \tag{2.6}
\]

\[
\sum_{n=1}^N y x_j = \sum_{n=1}^N \left( a_0 x_j + a_1 x_i x_j + a_2 x_j^2 + a_3 x_i x_j^2 + a_4 x_i^2 x_j + a_5 x_j^3 \right) \tag{2.7}
\]

\[
\sum_{n=1}^N y x_i x_j = \sum_{n=1}^N \left( a_0 x_i x_j + a_1 x_i^2 x_j + a_2 x_i x_j^2 + a_3 x_i^2 x_j^2 + a_4 x_i^3 x_j + a_5 x_i x_j^3 \right) \tag{2.8}
\]

\[
\sum_{n=1}^N y x_i^2 = \sum_{n=1}^N \left( a_0 x_i^2 + a_1 x_i^3 + a_2 x_i^2 x_j + a_3 x_i^3 x_j + a_4 x_i^4 + a_5 x_i^2 x_j^2 \right) \tag{2.9}
\]

\[
\sum_{n=1}^N y x_j^2 = \sum_{n=1}^N \left( a_0 x_j^2 + a_1 x_i x_j^2 + a_2 x_j^3 + a_3 x_i x_j^3 + a_4 x_i^2 x_j^2 + a_5 x_j^4 \right) \tag{2.10}
\]

利用矩阵运算可简化这些方程如下：

\[
Y = (1 \quad x_i \quad x_j \quad x_i x_j \quad x_i^2 \quad x_j^2) \tag{2.11}
\]

\[
X = Y^T Y \tag{2.12}
\]

\[
X = \begin{pmatrix}
1 & x_i & x_j & x_i x_j & x_i^2 & x_j^2 \\
x_i & x_i^2 & x_i x_j & x_i^2 x_j & x_i^3 & x_i x_j^2 \\
x_j & x_i x_j & x_j^2 & x_i x_j^2 & x_i^2 x_j & x_j^3 \\
x_i x_j & x_i^2 x_j & x_i x_j^2 & x_i^2 x_j^2 & x_i^3 x_j & x_i x_j^3 \\
x_i^2 & x_i^3 & x_i^2 x_j & x_i^3 x_j & x_i^4 & x_i^2 x_j^2 \\
x_j^2 & x_i x_j^2 & x_j^3 & x_i x_j^3 & x_i^2 x_j^2 & x_j^4
\end{pmatrix} \tag{2.13}
\]

\[
a = (a_0 \quad a_1 \quad a_2 \quad a_3 \quad a_4 \quad a_5) \tag{2.14}
\]

\[
b = Y^T y \tag{2.15}
\]

这个方程组可以写成：

\[
X a = b \tag{2.16}
\]

该节点现在负责评估*训练*数据集中所有 \(x_{i_1}, x_{j_1}, y_{k_1}\) 数据值，并将其代入 \(\mathbf{X}\) 和 \(\mathbf{b}\)；求解该方程组得到 \(\mathbf{a}\) 即该节点的系数集。使用这些系数代入等式(2.2)，节点随后通过处理*测试*数据集计算等式(2.2)和(2.3)中的误差。该误差即该节点达到的拟合度量。

#### 2.1.3 GMDH连接

GMDH层根据产生的误差对其节点进行排序，保存最佳的 \(N\) 个节点。每个节点生成的 \(y_n\) 值（分类结果）将成为下一层的一组输入，下一层将这些来自上一层节点的所有输出进行组合，分配给新层的节点（见图2.1）。该层必须记住保存了哪些节点，以便提交给网络的其他数据能够沿着相同的生成路径到达输出。

#### 2.1.4 GMDH网络

当GMDH网络完成时，一组原始输入经过各层过滤到达最优输出节点。这就是计算

![](img/2d438f11aab79acde5a004f211ec93df_52_0.png)

图2.1 GMDH前馈功能网络。

