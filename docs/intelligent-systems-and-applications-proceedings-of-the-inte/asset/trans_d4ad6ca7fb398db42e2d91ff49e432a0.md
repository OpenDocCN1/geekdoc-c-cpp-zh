

对 $k$ 进制字符串（$k \ge 3$）进行前缀块互换，或设计一个近似算法来解决二进制字符串上的前缀块互换距离问题。

## References

- 1. Chitturi, B., Sudborough, H.: 字符串和排列中前缀转置距离的界定. 《计算机科学理论》421, 15-24 (2012)
- 2. Christie, D. A., Irving, R. W.: 通过反转和转置对字符串进行排序. 《SIAM离散数学杂志》14, 289-300 (2001)
- 3. Dutta, A. K., Hasan, M., Rahman, M. S.: 二进制字符串上的前缀转置. 《信息处理快报》113, 265-270 (2013)
- 4. Fertin, G., Labarre, A., Rusu, I., Tannier, E., Vialette, S.: 基因组重排的组合数学. MIT出版社, 麻省剑桥 (2009)
- 5. Garey, M. R., Johnson, D. S.: 计算机与不可处理性：NP-完全性理论指南. W. H. Freeman, 旧金山, CA, (1979)
- 6. Hurkens, C. A. J., Iersel, L. van, Keijsper, J., Kelk, S., Stougie, L., Tromp, J.: 二进制和三进制字符串上的前缀反转. 《SIAM离散数学杂志》21, 592-611 (2007)
- 7. Radcliffe, A. J., Scott, A. D., Wilmer, E. L.: 有限字母表上的反转和转置. 《SIAM离散数学杂志》19, 224-244 (2006)
- 8. Sankoff, D.: 基因和基因组重复. 《遗传与发育当前观点》11, 681-684 (2001)

## 基于加权径向基函数核的多光谱磁共振脑图像分类支持向量机

Clayton Chi-Chang Chen$^{1,2}$, Shih-Yu Chen$^{1}$, Hsian-Min Chen$^{4}$, Bor-Hung Lin$^{5}$, Yen-Chieh Ouyang$^{6}$, Jyh-Wen Chai$^{1,7}$, Ching-Wen Yang$^{1}$, San-Kan Lee$^{1}$, and Chein-I Chang$^{8}$

$^{1}$台中荣民总医院放射科, 台中, 台湾
$^{2}$中台科技大学放射技术系, 台中, 台湾
$^{3}$国立云林科技大学计算机科学与信息工程系, 云林, 台湾
sychen@yuntech.edu.tw
$^{4}$台中荣民总医院医学研究部, 台中, 台湾
$^{5}$国立中兴大学电机工程学系, 台中, 台湾
$^{6}$中国医药大学医院放射科, 台中, 台湾
$^{7}$台中荣民总医院计算机中心, 台中, 台湾
$^{8}$马里兰大学巴尔的摩县分校计算机科学与电气工程系, 巴尔的摩, MD 21250

**摘要。** 核支持向量机（SVM）方法中常用的一种核是径向基函数（RBF）。本文通过将SVM使用的RBF核扩展为加权RBF（WRBF）核，在RBF核中引入加权矩阵 $\Lambda$ 来开发一种加权RBF（WRBF）-SVM，从而无需确定SVM中使用的参数的最优值，这是实现SVM时长期存在的问题。实现WRBF核成功的关键是设计不同的适当加权矩阵来实现WRBF核。特别感兴趣的三种加权矩阵是协方差矩阵、相关系数矩阵和类内散射矩阵。实验结果表明，WRBF核在SVM分类中显著优于未加权的RBF核。最重要的是，WRBF-SVM相对于基于核的SVM（KSVM）提供了显著优势，即无需确定SVM所用参数的最优值。

**关键词：** 径向基函数（RBF）核。加权RBF（WRBF）。支持向量机（SVMs）。

## 1 引言

基于核的分类器通常使用非线性核来解决线性不可分问题。最著名的例子是基于核的支持向量机（SVM），近年来备受关注 [1-13]。然而，为了使SVM有效运行，核的选择在其成功中起着关键作用。在所有可用的核中，径向基函数（RBF）是最广泛使用的核。但是，确定其用户参数（即核的宽度）的值至关重要。在过去，寻找合适核值的一般方法有些试错性质。本文提出了一种加权RBF核（WRBF）方法，WRBF核的思想可以追溯到工作 [14]。有趣的是，其在RBF核上的应用是新的，此前未被研究或探索过。它将使用RBF的SVM作为其特例，其中常用的RBF被视为均匀加权。WRBF核可以带来两个优势。一是引入加权矩阵以考虑用于形成RBF核的数据样本的重要性。二是通过一组训练样本来确定参数的值。[14]中导出的三种矩阵，即协方差矩阵、相关系数矩阵和类内散射矩阵，可用于设计WRBF核。根据我们进行的实验，使用WRBF核的SVM通常优于仅使用RBF的SVM。

## 2 使用加权RBF核的SVM

### SVM中使用的核

设 $\{s_k\}_{k=1}^K$ 为用于训练SVM的支持向量，其中 $s_k$ 是类 i 的第 $k$ 个支持向量。实现核时，通常使用三种核，即RBF核、多项式核和Sigmoid函数核，描述如下。

- 1. 多项式核，\(\left(1 + \mathbf{x}^T \mathbf{y}\right)^p\)，

- 2. RBF核，
- \[ \exp\left( - \frac{1}{2\sigma_{SVM}^2} \| \mathbf{x} - \mathbf{y} \|^2 \right) \] (1)

其中 $\sigma_{SVM}$ 的下标表示参数 $\sigma$ 用于执行SVM。

- 3. Sigmoid函数核，\(\tanh(\beta_0 + \beta_1 \mathbf{x}^T \mathbf{y})\)。

### A.1 白高斯核

由(1)给出的RBF核是最流行的一种，已被许多基于核的方法广泛使用。有趣的是，(1)指数中的 \(\| \mathbf{x} - \mathbf{y} \|^2\) 可以通过多种方式重新表达和重新解释，例如欧氏距离、最小二乘误差、内积、< > 等。具体来说，如果(1)中的 **x** 和 **y** 分别被视为数据样本向量和样本均值，则(1)变为

$$ \exp\left(-\frac{1}{2\sigma^2}(\mathbf{x}-\boldsymbol{\mu})^T(\mathbf{x}-\boldsymbol{\mu})\right) $$ (2)

这是一个独立同分布的高斯随机向量，方差由 $\sigma^2$ 给出。在这种情况下，由(2)描述的核称为白高斯核。

### A.2 彩色高斯核

将样本协方差矩阵 K 引入(2)来扩展白高斯核(2)至彩色高斯核是自然而然的，如下所示。

$$ \exp\left(-\frac{1}{2}(\mathbf{x}-\boldsymbol{\mu})^T \mathbf{K}^{-1}(\mathbf{x}-\boldsymbol{\mu})\right) $$ (3)

如果将样本协方差矩阵 K 替换为 $\sigma^2 I$（其中 I 为单位矩阵），则彩色高斯核(3)将简化为白高斯核(2)。由于(3)的指数，即(3)中的 $(\mathbf{x} - \boldsymbol{\mu})^T \mathbf{K}^{-1} (\mathbf{x} - \boldsymbol{\mu})$ 也是马氏距离，因此彩色高斯核也可称为马氏核。

### Fisher的RBF核

假设有 n 个训练样本向量，$\{ \mathbf{r}_{i_j} \}_{j=1}^{n_j}$ 用于第 $j$ 个类 $C_j, j=1, 2, \cdots, p$，其中 $n_j$ 是 $C_j$ 中的训练样本向量数量。令 $\bar{\mathbf{r}}$ 为整个训练样本向量的全局均值，$\{ \mathbf{r}_{i_j} \}_{j=1}^{n_j}_{i=1}^{n_j} = \{ \mathbf{r}_i \}_{i=1}^n$，记为 $\boldsymbol{\mu}$，其中 $n_i = \sum_{j=1}^p n_j$，$\boldsymbol{\mu}_j$ 为第 $j$ 个类 $C_j$ 中训练样本向量的均值，记为 $\boldsymbol{\mu}_j = (1/n_i) \sum_{\mathbf{r} \in C_j} \mathbf{r}_j$。Fisher线性判别分析（FLDA）旨在找到一组向量，将所有数据样本向量投影到一个新的数据空间（称为特征空间），使得该特征空间中的投影数据样本向量在 $p$ 个类之间具有最大分离度。令 $\mathbf{w}$ 表示投影向量，在该新特征空间中投影的训练样本向量 $\{ \mathbf{r}_{i_j} \}_{j=1}^{n_j}$ 由 $\{ \mathbf{y}_{i_j} \}_{j=1}^{n_j}$ 给出，其中 $\hat{\mathbf{r}} = \mathbf{w}^T \mathbf{r}_i$。最优加权向量 $\mathbf{w}^*$ 应为最大化以下准则（Fisher比率或Rayleigh商）的向量，如下所示

$$ J(\mathbf{w}) = \frac{\mathbf{w}^T \mathbf{S}_b \mathbf{w}}{\mathbf{w}^T \mathbf{S}_w \mathbf{w}} $$ (4)

其中 $\mathbf{S}_b$ 和 $\mathbf{S}_w$ 分别称为类间散射矩阵和类内散射矩阵，并由

$$ \mathbf{S}_b = \sum_{j=1}^p n_j (\boldsymbol{\mu}_j - \boldsymbol{\mu})(\boldsymbol{\mu}_j - \boldsymbol{\mu})^T $$ (5)

和

$$ \mathbf{S}_w = \sum_{j=1}^p \sum_{\mathbf{r} \in C_j} (\mathbf{r}_j - \boldsymbol{\mu}_j)(\mathbf{r}_j - \boldsymbol{\mu}_j)^T $$ (6)

利用(6)并遵循[14]中类似的思想，可以通过在Fisher比率(4)中包含类内散射矩阵 $\mathbf{S}_w$ 来扩展RBF核(1)以推导

