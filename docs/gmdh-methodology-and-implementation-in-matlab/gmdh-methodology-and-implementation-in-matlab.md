# GMDH 方法论及其在 MATLAB 中的实现















## 前言

我们周围的世界正变得越来越复杂、相互依赖、互联和全球化，这是由于不确定性、模糊性以及快速发展对人类产生的根本性影响。在实践中，有许多情况下无法使用经典理论系统分析或常见统计方法创建分析模型，因为涉及的过程知识不完整。相比之下，归纳模型是从真实物理数据中推导出来的，代表了系统中隐含的关系，无需或只需很少了解涉及的物理过程或机制。许多类型的数学模型要求建模者了解系统中通常无法找到的信息。如果建模者被迫对系统变量进行随意猜测，他们几乎不可能期望生成一个在预测方面非常可靠的模型。归纳建模基于全球知名的数据处理组方法（Group Method of Data Handling，GMDH），该方法最初由Ivakhnenko教授于1968年提出，并在过去十年中尤其在许多修改和推广版本中积极发展。这种基于GMDH的方法阻止建模者将偏见带入模型，并鼓励他们开始构建纯粹客观的模型：换句话说，只看数据而不看其他任何东西的模型。

本书专注于GMDH，这是一种用于复杂系统行为预测、建模和分析的归纳建模方法。自Ivakhnenko创立以来，GMDH已成功应用于现实世界应用的建模，涉及以下领域：

- 数据和知识挖掘，关系检测；
- 知识发现工作流自动化，自动数据预处理；
- 包括股票市场和汇率波动在内的时间序列分析与预测；
- 包括静态图像、随机地形（景观）、风浪或非均匀材料成分变化在内的随机场。

GMDH非常稳健，为现实世界应用提供建模解决方案，包括农业、航空、生物工程、化学、土木环境、机械工程系统，生态系统、社会经济系统、太阳活动、医疗数据、技术、生物信息学以及时间和/或空间建模问题；以及语音、音频和视频等信号。

目前，除了"*GMDH: 方法论及C语言实现*"之外，没有任何GMDH书籍能让用户使用这项重要技术*透明*且*可用*。如果你在Google上搜索“GMDH”，你大多只能读到关于“GMDH SHELL”的内容——几乎没有其他可用资料！这本新书填补了这一空白；这是我们的主要目标。

**章节贡献：** 已邀请经验丰富、国际公认的GMDH研究人员编写GMDH的MATLAB代码，从简单的多层版本到混合版本。

**章节格式：** "*GMDH: 方法论及MATLAB实现*"的章节侧重于作者解释用于实现其GMDH代码的每个过程（子程序）。每章的其余部分描述每个过程（子程序），附有少量示例，展示所使用的数据集，以及最终用户必须遵循的步骤以成功运行代码。这些过程（子程序）描述得非常清晰，用户可以理解它们，并在希望时对其进行修改。这是“GMDH: 方法论及MATLAB实现”的主要目标。

**章节组织：** 第1章在GMDH基础的背景下介绍了本书概览。本书分为两个部分：第一部分介绍GMDH的基本版本，第二部分介绍GMDH的混合版本。第2章和第3章介绍基本的GMDH多层算法（通常称为GMDH-MIA），这是实践中最常用的变体。第4章介绍基于GMDH的多项式神经网络（PNN）算法。第5章介绍使用修正的Levenberg-Marquardt技术设计GMDH模型。第6章介绍使用差分进化（DE）的GMDH。最后三章介绍GMDH的混合版本，这些版本产生非常高效的算法，用于解决实践中遇到的非常复杂的现实工程和经济问题。

总之，本书主要介绍GMDH的混合版本，并专注于为准备使用这些代码解决现实问题的最终用户提供可运行（无错误）的MATLAB代码。它补充了同一作者编辑、同一公司出版的早期版本“GMDH: 方法论及C语言实现”。因此，最终用户现在可以使用两种编程语言“C”和“MATLAB”的GMDH代码。

**读者群：** 本书为计算机科学、控制论、应用数学、统计学、工程、生物信息学等专业的高年级本科生和入门级研究生提供教学材料，这些学生正在从事机器学习、人工智能、复杂系统建模与分析、神经网络和优化等领域的工作。希望了解基于经典GMDH的建模方法基础的研究人员会发现本书作为起点非常有用。此外，从业人员会发现本书很有帮助，因为它为那些希望将适用于现实问题的方法应用于其挑战性应用的人提供了材料。

附录：第2-6章的MATLAB语言源代码在线托管于 http://www.worldscientific.com/worldscibooks/10.1142/p982。在决定将代码收录入书之前，已检查所有代码均可正常运行。

Godfrey C. Onwubolu
编辑
加拿大多伦多
2015年夏季

## 关于编辑

戈弗雷·奥努博鲁博士目前在加拿大从事计算机辅助设计、增材制造（3D打印）以及归纳建模的教学与研究工作，并将这些技术应用于加拿大工业。他持有机械工程学士学位，以及英国伯明翰阿斯顿大学的硕士和博士学位。他曾在英国西米德兰兹的多家制造公司工作，并担任制造工程教授，教授设计与制造课程多年。他是英国特许工程师（CEng）以及加拿大专业工程师。他是美国机械工程师学会（ASME）的活跃会员。

他与国际出版公司（如Imperial College Press、Elsevier和Springer-Verlag）出版了多本书籍，并在国际期刊和会议论文集上发表了140多篇文章。




This page intentionally left blank

## LIST OF CONTRIBUTORS

Elaine Inácio Bueno
Instituto Federal de Educação, Ciência e Tecnologia — Campus Guarulhos
Av. Salgado Filho, 3501
07115-000 Guarulhos, SP, Brazil
ebueno@ifsp.edu.br

Donald Davendra
Department of Computer Science, Central Washington University,
400 East University Way, Ellensburg, WA 98926, USA
DonaldD@cwu.edu

Mohammed Abdalla Ayoub Mohammed
Universiti Teknologi Petronas-Perak-Malaysia, Malaysia
abdalla.ayoub@petronas.com.my

Godfrey C. Onwubolu
School of Mechanical and Electrical Engineering & Technology
Sheridan Institute of Technology and Advanced Learning
7899 McLaughlin Road, Brampton, ON, Canada, L6Y 5H9
godfrey.onwubolu@sheridancollege.ca

Iraci Martinez Pereira
Instituto de Pesquisas Energéticas e Nucleares, IPEN — CNEN/SP
Av. Professor Lineu Prestes 2242
05508-000 São Paulo, SP, Brazil
martinez@ipen.br

Maryam Pournasir Roudbaneh
Multimedia University
Malaysia mailing address: Maryam Pournasir,
No. 114, Shohada Street, Lahijan, Guilan 4419776593
Iran
pournasir_maryam@yahoo.com

Antonio Teixeira e Silva
Instituto de Pesquisas Energéticas e Nucleares, IPEN — CNEN/SP
Av. Professor Lineu Prestes 2242
05508-000 São Paulo, SP, Brazil
teixeira@ipen.br

Ivan Zelinka
Department of Computer Science, Faculty of Electrical Engineering and Computer Science, VŠB-Technical University of Ostrava
17. listopadu 15, 708 33 Ostrava-Poruba, Czech Republic
ivan.zelinka@vsb.cz


## A部分

## 基础/标准GMDH

## 第1章

### 引言

戈弗雷·C·昂武博卢

数据处理组合方法（GMDH）[1]是一类用于计算机辅助数学建模和结构识别的算法家族。大多数GMDH算法的特征是采用归纳式自组织过程来获取多参数模型。GMDH的特定行为特性使其在数据挖掘、知识发现、预测、复杂系统建模、优化和模式识别等领域得到成功应用。

假设用GMDH研究的对象由多个输入和至少一个输出表示。还假设该对象可以由*基函数*（1.1）的某个子集的组件来建模：

```
$Y(x_1, ..., x_n) = a_0 + \sum_{i=1}^k a_i f_i, \quad (1.1)$
```

其中，$x$ 为输入，$Y$ 为输出，$a$ 为系数，$f$ 为依赖于不同输入集的初等函数，$k$ 为基函数组件的数量。

GMDH算法需要考虑一些*部分模型*——即基函数（1.1）的组件子集，并选择由*外部准则*的最小值指示的最优模型结构。这种程序的主要优势在于，所识别的模型具有与输入数据噪声水平相匹配的最优复杂度（抗噪声建模）。

多输入单输出自组织网络的输入与输出之间的关系可以用形式[1]的无限沃尔泰拉-科尔莫戈罗夫-加博（VKG）多项式表示：

\(y_n = a_0 + \sum_{i=1}^M a_i x_i + \sum_{i=1}^M \sum_{j=1}^M a_{ij} x_i x_j + \sum_{i=1}^M \sum_{j=1}^M \sum_{k=1}^M a_{ijk} x_i x_j x_k ...,\)
(1.2)

其中，\(X = (x_1, x_2, ..., x_M)\) 是输入变量向量，\(A = (a_0, a_i, a_{ij}, a_{ijk} ...)\) 是系数或权重向量。

这是连续时间沃尔泰拉级数的离散时间类比，可用于近似任何平稳随机物理测量序列。Ivakhnenko表明，VKG级数可以表示为仅使用变量对的二阶多项式级联[1, 2]。相应的网络可以由简单的多项式和延迟元素构建。随着学习过程的演进，可以剪除对特定输出贡献不显著的分支，从而仅允许占优势的因果关系演进。多层GMDH网络算法在节点中构建双变量激活多项式的层级级联，在叶子中构建变量。激活多项式的结果被前馈到其父节点，在父节点中构建部分多项式模型。因此，该算法通过组合分配在网络隐藏节点中的简单且可处理的激活多项式，生成高阶多变量多项式。

在神经网络术语中，由GMDH算法生长的高阶多项式网络本质上是前馈多层神经网络。节点是隐藏单元，叶子是输入，激活多项式系数是权重。到达特定隐藏节点的权重通过普通最小二乘（OLS）拟合估计。

GMDH中最初使用的、最初称为多层归纳程序的顺序是最流行的一种。多层程序等同于具有神经元多项式激活函数的人工神经网络。因此，采用这种方法的算法通常被称为GMDH类型神经网络或多项式神经网络。

GMDH是一种通过训练确定特定结构的多层网络。它的特点是非线性动态表达为数学模型，且多项式可以包含高阶项而不会出现稳定性问题[3]。此外，GMDH用于检测各种模型的输入-输出关系。它旨在寻找一个输出与一组通常很大的可能输入之间的关系。网络决定哪些可能的输入实际上与被识别的系统相关。因此，网络在训练过程中逐层构建。在每一层中，都有仅具有两个输入的神经元；每个神经元的输出是其两个输入的二次函数。二次函数的参数通过线性回归分析获得。在添加新层之前，先训练前一层。在此训练过程中，对于每个唯一的两个输入组合，训练一个神经元，并根据某些选择标准，仅选择表现最好的神经元。然后，添加一个新层，并在该新层上再次执行整个训练过程。如果达到某些停止标准[4]，则添加新层。

基于此基本算法，已进行许多开发研究，将GMDH方法应用于数据挖掘、预测、预估和系统识别、模式识别以及故障检测与隔离（FDI）等各种应用。例如，在系统识别领域，Kondo [5] 将GMDH算法应用于医学图像识别问题。在他的研究中，使用胃部X射线CT图像获得的肝脏形状被自动识别，并使用GMDH算法提取感兴趣区域。使用的图像特征是图像密度的统计量，如均值、标准差、方差、中位数、最小值、最大值和极差。最终的GMDH网络有六层，每层有三个神经元。发现有用的图像特征是均值、标准差和方差。一旦获得GMDH网络，就通过对结果图像进行后处理来提取肝脏区域。最后，GMDH网络的输出图像与



原始图像。研究表明，GMDH 算法在医学图像识别中具有良好的预测精度。Kondo [5] 也将 GMDH 算法应用于非线性模式识别问题。输入变量为 x、y 和 z 坐标，而输出数据为被识别的模式。输入和输出使用 GMDH 算法进行训练。最终网络包含 10 层，每层有三个神经元。通过将数据的实际值与 GMDH 网络的预测数据进行比较来评估网络。所得结果表明，GMDH 网络是解决非线性模式识别问题的一种非常有用的方法。Water 等人 [4] 提出了另一项关于在系统识别中使用 GMDH 的研究。他们在两个已知数学描述的合成示例上应用了 GMDH。第一个示例是合成线性系统，而第二个示例是合成开关随机正弦波系统。研究表明，至少对于这两个示例，GMDH 可用于动态系统的识别。然而，作者指出，合成示例获得的优异结果并不保证对真实系统也有此类结果。

此外，Sakaguchi 等人 [6] 将 GMDH 方法应用于识别大气蒸馏过程系统。输入/输出变量集是从真实实验装置中获得的。网络的输入包括抗成型化学品速率、进料速率、产品 A 的生产速率、产品 B 的生产速率、预馏分塔回流速率、预馏分塔压力和预馏分塔进料温度。训练好的网络包含四层和十一个神经元：第一层五个神经元，第二层三个神经元，第三层两个神经元，最后一层一个神经元。然后通过将预测网络输出与实际输出进行比较来评估网络。所得结果表明，GMDH 可以有效地识别大气蒸馏过程系统。此外，Kondo [7] 提出了一种改进的 GMDH 网络，并将其应用于数学描述已知的非线性系统。该非线性系统使用两种方法进行识别：改进的 GMDH 和常规径向基函数（RBF）神经网络。在第一种方法中，改进的 GMDH 网络使用四个输入和一个输出进行训练。改进的 GMDH 网络具有反馈回路，网络参数（如神经元数量、有用输入变量和反馈回路计算次数）会自动确定，以最小化预测平方和（PSS）准则。

构建的 GMDH 网络仅包含三个输入变量，因为第四个变量与系统无关，隐藏层有四个神经元和三次反馈回路计算。另一方面，在第二种方法中，开发的 RBF 神经网络包含三层、三个输入、一个输出和 20 个隐藏神经元。

神经网络的权重使用回归分析进行估计。最后，比较了改进的 GMDH 网络和常规（RBF）神经网络所获得的结果。研究表明，改进的 GMDH 算法的估计误差和预测误差均小于常规（RBF）神经网络。

因此，改进的 GMDH 算法为非线性系统提供了一种准确的识别方法。神经元架构、筛选程序、精度外部准则和算法的详细内容将在后续章节中讨论。

图 1.1 显示了 GMDH 网络的架构。后续章节中详细介绍了 GMDH、其在系统识别中的应用、外部准则及其算法。

### 1. 数据处理组方法

本节详细介绍了使用 GMDH 算法进行系统识别，包括部分模型构建、筛选程序描述和精度外部准则。本节还概述了 GMDH 网络的实现和算法。

#### 1.1. GMDH 及其应用概述

GMDH 是一种建模技术，为高阶非线性系统的识别提供了一种有效的方法。它最初由 Ivakhnenko [1] 提出。此外，GMDH 是一种归纳自组织代数模型，因为无需事先知道精确的物理模型。

相反，GMDH 在训练过程中自动学习主导系统变量的关系。换句话说，最优神经元结构会自动选择，以最小化预测误差准则的值，并从网络中消除不必要的神经元。因此，GMDH 具有良好的泛化能力，可以拟合非线性系统的复杂性 [5]。

#### 1.2. 部分模型构建

GMDH 网络是一种数据驱动的建模技术。它使用数学函数来表征给定输入/输出数据集之间的复杂非线性关系。GMDH 网络由包含神经元的多个层组成。每个神经元有两个输入和一个单一输出 [8]。每个神经元的输出使用 Eq. (1.1) 中描述的 Ivakhnenko 多项式计算：

```
$$g(x_1, x_2) = w_0 + w_1x_1 + w_2x_2 + w_3x_1x_2 + w_4x_1^2 + w_5x_2^2. \quad (1.1)$$
```

GMDH 神经元架构如图 1.2 所示。

要构建完整的 GMDH 网络，需生成每层中每两个输入变量的组合。然后，对于每个组合及其关联输出，多项式系数将通过最小二乘拟合算法或回归分析进行估计（将在 Sec. 1.5 中稍后描述）。一旦获得多项式系数，则使用精度外部准则对多项式输出进行评估和测试。

#### 1.3. 精度外部准则

外部准则（即规则性准则）用于测试模型的适用性。它通过确定模型中每个神经元实际输出与预测输出之间的均方误差，来评估和测试 GMDH 网络中每个神经元的输出。规则性准则还指示哪个输入组合与网络更相关。此外，规则性准则测试神经元多项式对所需系统输出的能力和适用性。规则性准则越小，神经元多项式对数据的拟合效果越好。规则性准则可用 Eq. (1.2) 表示。

```
$$R^2 = \frac{\sum_{i=1}^N (y_i - g_i)^2}{\sum_{i=1}^N (y_i)^2},$$ (1.2)
```

其中 R 是规则性准则度量，N 是样本数量，y 是所需系统输出，g 是 GMDH 神经元输出。

在 GMDH 网络中，会评估每个神经元输出的规则性准则。

然后，根据下一节描述的筛选程序，用它来确定进入下一层的幸存神经元。

#### 1.4. 筛选程序描述

GMDH 建模是自组织的，因为神经元数量和层数均未预定义。GMDH 每层中表现最佳的神经元将根据前一节描述的精度外部准则进行选择。规则性准则小于预定义阈值的神经元将被选中，而其他神经元将从网络中消除和丢弃。图 1.3 显示了消除不必要神经元后的 GMDH 网络：

![](img/daa8dcd2f00ff4b3696b74df18c75074_30_0.png)

图 1.3. 带有被拒绝神经元的 GMDH 网络。

此外，每层中最小的规则性准则会被保存。

如果下一层中最小的规则性准则大于前一层中最小的规则性准则，则停止添加新层。GMDH 网络的最终输出将是最后一层中规则性准则最小的神经元的输出 [4]。

#### 1.5. GMDH 实现和算法

##### 1.5.1. 基本 GMDH 算法

基本 GMDH 算法包括以下步骤：

- 1. 将数据样本分为 A 和 B 两部分。
- 2. 生成部分模型的结构。
- 3. 使用最小二乘法和样本 A 估计部分模型的系数。
- 4. 使用样本 B 计算部分模型的 *外部准则* 值。
- 5. 选择由准则最小值指示的最佳模型（模型集）。

##### 1.5.2. 外部准则

外部准则是 GMDH 的关键特征之一（见图 1.4）。准则描述了模型的要求，例如最小化最小二乘。它始终使用未用于系数估计的单独数据样本部分进行计算。有几种常用的准则：

- 规则性准则 (CR) — 样本 B 上模型的最小二乘。
- 无偏准则 — CR 值与特殊 CR 的和，其中 A 为 B 且 B 为 A。样本长度比必须为 1:1，即 A 的大小必须与 B 的大小相同。

如果准则未定义外部数据集的观测值数量，则会出现数据划分比例的问题，因为



![](img/daa8dcd2f00ff4b3696b74df18c75074_32_0.png)

图 1.4. 根据正则性CR准则评估的模型最优复杂度，取自[9]。

所识别模型的预测能力很大程度上取决于划分比例。

GMDH算法实现的主要过程分步骤描述。

步骤 1：第一步是将数据分为训练集和检查集。训练数据用于估计GMDH神经元的权重，而检查数据用于组织网络架构。数据划分是通过启发式方法进行的，要么为每个集合选择随机点，要么基于数据方差。例如，方差高的点用于检查集，以确保所选模型具有泛化能力，并能外推到训练集之外的数据[10]。

步骤 2：第二步涉及在所有输入变量中生成所有可能的两个输入组合。组合数量由 n = m(m-1)/2 给出，其中 m 和 n 分别是输入变量的数量和组合的数量。然后，对于每个组合，将输入扩展为二次多项式 Z。

![](img/daa8dcd2f00ff4b3696b74df18c75074_33_0.png)

然后，使用训练数据集，如前面在 Eq. (1.1) 中描述的那样，对训练集中的每个组合估计多项式的系数 (g)。多项式的权重通过最小二乘拟合算法求得，并由 Eq. (1.3) 计算。

```
W = (Z^\text{T} Z)^{-1} Z^\text{T} y. (1.3)
```

步骤 3：第三步是使用检查数据中的数据点评估和测试每个多项式的输出。每个多项式的输出可以使用 Eq. (1.4) 计算。

```
g = Z * W. (1.4)
```

计算每个多项式的输出后，对第一层中每个神经元的正则性准则进行计算。根据正则性准则计算结果，允许正则性准则小于预定义值的神经元进入下一层，所选神经元的输出成为新的输入值。另一方面，剩余的神经元从网络中被消除。

步骤 4：最后，从第二步开始的整个过程重复，直到满足终止GMDH网络的条件。当当前层的最低正则性准则不再小于前一层的最低正则性准则时，GMDH网络将停止。为了获得最终的GMDH模型，需要回溯每层中对应最低正则性准则的神经元路径。描述GMDH算法的流程图如图 1.5 所示。

![](img/daa8dcd2f00ff4b3696b74df18c75074_34_0.png)

图 1.5. GMDH网络流程图。

基本GMDH算法涉及的步骤如算法 1.1 所示。

##### 算法 1.1. 用于构建高阶网络的多层GMDH算法。

### 初始化

给定数据系列 $\mathcal{D} = \{(x_{ij}, y_i)\}, i = 1, 2, ..., n; j = 1, 2, ..., m;$ 其中训练数据的数量为 $n_t$，测试数据的数量为 $n_c$，且 $n_t + n_c = n$。

设层标签为 $l = 1$，最低误差为 $\varepsilon = MaxInt$，激活多项式表示为

```
$p(x_i, x_k) = a_0 + a_1 x_i + a_2 x_k + a_3 x_i x_k + a_4 x_i^2 + a_5 x_k^2$
or \( p(x_i, x_k) = h(x_i, x_k) a \Rightarrow H[h_1, h_2, ..., h_N]^T \)
```

### 网络构建与权重训练

- 步骤 1：生成所有 $c = \binom{m}{2}$ 个变量组合 $(x_i, x_k), l \le i, j \le r$

- 步骤 2：从每个组合生成一个多项式 \( p_c^l(x_i, x_k) \)

  2.1 通过OLS拟合估计其系数 \( a_c \)：

  \( a_c = (H^T H)^{-1} H^T y \)

  2.2 评估多项式的误差或外部准则（EC）：

  \( p_c^l(x_i, x_k) = h a_c \)

  \( \text{EC}_c = \left( \frac{1}{n_l} \right) \sum_{i=1}^{n_l} (y_i - p_c^l(x_i, x_k))^2 \)

  2.3 使用正则化平均误差（RAE）计算模型选择准则：

  \( \text{RAE}_c = f(\text{EC}_c) \)

- 步骤 3：根据RAE\(_c\)对多项式进行排序，并选择准则值较低的 \( r \) 个

- 步骤 4：考虑该层的最低误差：\( \varepsilon^{l+1} = \min\{\text{RAE}_c\} \)

- 步骤 5：如果 \( \varepsilon^{l+1} > \varepsilon \) 则终止，否则设置 \( \varepsilon = \varepsilon^{l+1} \) 并继续

- 步骤 6：多项式输出成为当前变量：\( x_c \equiv p_c^l \)

- 步骤 7：以 \( l = l + 1 \) 重复构建和训练步骤

表 1.1 显示了一些数据挖掘功能以及更合适的自组织（归纳）建模算法和演绎算法来处理这些功能。可以观察到，主要有三种GMDH变体用于处理大多数数据挖掘功能。因此，基于GMDH为不同的数据挖掘功能设计统一系统更加容易。

### 1.6. GMDH型神经网络

选择部分模型考虑顺序有多种不同的方式。最常见的方式是：

- 多层迭代算法（MIA）；
- 组合（COMBI）算法；
- 谐波算法；

#### 表 1.1. 自组织建模算法。

| 数据挖掘功能 | GMDH算法 | 演绎算法 |
| :--- | :--- | :--- |
| 分类 | GMDH, AC | 决策树（C4.5等）神经网络；k-NN 朴素贝叶斯；SVM |
| 聚类 | AC¹, OCA¹ | k-means谱聚类；ISODATA |
| 建模（预测） | GMDH | CART（分类和回归树）回归 贝叶斯信念网络（BBN）贝叶斯分区模型（BPM）贝叶斯MARS模型 贝叶斯多元线性样条（MLS）贝叶斯径向基（RBF） |
| 时间序列预测 | AC, GMDH | CART回归 贝叶斯版本（如上） |
| 序列模式 | AC | |

¹已知的GMDH非参数模型选择方法有：模拟复合（AC）和客观聚类分析（OCA）。

- 客观系统分析（OSA）；
- 客观计算机聚类（OCC）；
- 指向手指（PF）聚类算法；
- 模拟复合（AC）；
- 谐波重离散化；
- 两级（ARIMAD）；
- 乘法-加法（MAA）；
- 基于多层统计决策理论（MTSD）的算法；
- 自适应模型演化组（GAME）。

### 1.7. GMDH与神经网络

GMDH算法可以被视为一种多项式神经网络，其中节点的处理函数是多项式而非Sigmoid函数。因此，GMDH中的优化基于一系列最小二乘拟合，而不是像反向传播神经网络那样通过迭代方法最小化误差。GMDH中的训练是执行线性代数的问题，而不是一种需要大量时间才能收敛的数值方法。GMDH的另一个优势是它不会过度训练。

当给定的点不足且使用过多迭代来训练网络时，神经网络的过度训练可能成为一个问题。由于GMDH模型的训练算法，当达到最佳可能配置时训练停止[11]。

此外，GMDH的最终模型在数学上以高阶多项式表示。然而，神经网络提取的最终模型仍然隐藏并分布在网络中。此外，GMDH算法具有系统的方法，而神经网络模型则基于试错过程[12]。总之，GMDH与神经网络的主要区别在于GMDH能够客观地选择最优模型、避免过拟合问题，并选择最相关的输入变量。表 1.2 总结了GMDH与神经网络建模之间的差异[13]。

### 1.8. 基本GMDH技术的优势

使用输入对的优势在于每个神经元只需计算六个权重（系数）。每层神经元的数量大约随输入数量的平方增加。在每个训练周期中，计算每个神经元的突触权重以最小化预测值与测量值之间的误差范数，并丢弃对神经元输出贡献最小的分支，保留剩余分支，其突触权重此后保持不变。随后添加一个新层，并重复该过程，直到满足指定的终止条件。

可以总结，GMDH型多项式网络影响了当代人工神经网络





#### 表 1.2 GMDH 与神经网络建模的特性对比

| 特性 | GMDH | 神经网络 |
| :--- | :--- | :--- |
| 数据分析<br>分析模型<br>架构 | 结构标识符<br>直接逼近<br>估计过程中生成的有界网络结构 | 通用逼近器<br>间接逼近<br>预选的无界网络结构<br>选择合适的架构需要时间和经验 |
| 网络合成<br>阈值<br>自组织 | 自适应合成结构<br>阈值目标函数<br>归纳法：层数和节点数由外部准则的最小值估计 | 全局优化的固定网络结构<br>阈值传递函数<br>演绎法：需要指定层数和节点数 |
| 参数估计 | 利用所有观测数据通过最大似然技术进行集合估计<br>极短样本 | 要求长样本的递归方式 |
| 在线/离线<br>正则化<br>知识 | 数据通常存储并可重复访问<br>在训练集上估计，在测试集上选择<br>关于任务和系统类别（线性、非线性）的必要知识 | 观测在实时环境中短暂可用<br>无：仅内部信息<br>需要神经网络理论知识 |
| 收敛性 | 存在最优复杂度模型 | 全局收敛难以保证 |
| 优化 | • 快速<br>• 仅包含相关项<br>• 不相关项被消除 | • 对高度多模态曲面进行全局搜索<br>• 结果取决于初始解<br>• 系统要求用户通过试错设置各种算法参数<br>• 耗时 |
| 计算 | 高效：适用于普通计算机和大规模并行计算 | • 高效：适用于使用大规模并行计算的硬件实现<br>• 不足：适用于普通计算机 |
| 先验信息知识 | 直接用于选择参考函数和准则 | 如果未在神经网络世界中转换，则不可用 |
| 特性 | 通用、灵活的线性或非线性、静态或动态参数模型 | 通用、灵活的非线性（尤其是线性）静态或动态非参数模型 |

algorithms with several other advantages [14]:

- (1) 它们提供可针对给定任务定制的自适应网络表示；
- (2) 它们通过标准普通最小二乘（OLS）拟合在单步中快速学习权重，这消除了搜索其值的需求，并由于拟合技术的可靠性而保证找到局部良好权重；
- (3) 这些多项式网络具有稀疏连接性，这意味着最佳发现的网络可以快速训练。

### 1.9. GMDH 技术的局限性

尽管标准 GMDH 提供了系统建模和预测的系统化程序，但它也存在许多不足。Anastasakis 和 Mort [13] 对 GMDH 的不足进行了全面研究：

Selection of Input Arguments: One of the main features of GMDH is its ability to objectively select the most appropriate input arguments amongst a set of candidates. However, the identification of these candidate input arguments is not straightforward and may affect its performance.

输入参数选择：GMDH 的主要特征之一是其能够从一组候选项中客观选择最合适的输入参数。然而，这些候选输入参数的识别并不直接，并可能影响其性能。

Inaccuracies in Parameter Estimation: The method of least square estimates is the most popular method to calculate the coefficients of partial descriptions. If the data matrix is well defined its estimates will be accurate however, in the majority of real world systems the data matrix is ill-defined and the least squares biased.

参数估计不准确：最小二乘估计法是计算部分描述系数最流行的方法。如果数据矩阵定义良好，其估计将是准确的；然而，在大多数现实世界系统中，数据矩阵定义不良，且最小二乘法存在偏差。

Multicollinearity. Another problem found exclusively in multilayer algorithm, which affects the stability of coefficients, is that of multicollinearity.

多重共线性。仅在多层算法中发现的另一个问题是多重共线性，它影响系数的稳定性。

Reduction of Complexity: Another shortcoming found in GMDH approach is a tendency to generate quite complex polynomial (since the complexity of the network increases with each training and selection cycle through addition of new layers) for relatively simple systems (data input); also, an inclination to producing overly complex network (model) when dealing with highly nonlinear systems owing to its limited generic structure (quadratic two-variable polynomial).

复杂度降低：GMDH 方法的另一个不足是倾向于为相对简单的系统（数据输入）生成相当复杂的多项式（因为网络复杂度随着每次训练和选择周期通过添加新层而增加）；此外，在处理高度非线性系统时，由于其有限的通用结构（二元二次多项式），倾向于产生过于复杂的网络（模型）。

Formulas of Partial Descriptions: Despite the wide range of partial descriptions majority of researchers follow the argument that Volterra series are capable of identifying any nonlinear system and therefore have adopted polynomial partial descriptions similar to Ivakhnenko polynomial. However, due to the complexity of the model and the requirement of including the theory behind the object, many modifications have been designed in order to adapt to system's properties.

部分描述公式：尽管部分描述范围广泛，但大多数研究者遵循这样的观点，即 Volterra 级数能够识别任何非线性系统，因此已采用类似于 Ivakhnenko 多项式的多项式部分描述。然而，由于模型的复杂性以及包含对象背后理论的要求，已设计了许多修改以适应系统的特性。

_Over-fitting_: A consequence of complexity is the over-fitting problem and poor generalization.

_过拟合_：复杂性的后果是过拟合问题和泛化能力差。

_Partition of Data_: The objectiveness of GMDH algorithm is based on the utilization of an external criterion to select the optimum model, which requires the partition of the data.

_数据划分_：GMDH 算法的客观性基于利用外部准则选择最优模型，这需要划分数据。

_Low Accuracy in GMDH Method_: In many cases and particularly in applications of long range prediction the GMDH has been observed to be inaccurate.

_GMDH 方法的低精度_：在许多情况下，特别是在长期预测应用中，已观察到 GMDH 不准确。

### 1.10. 在 MATLAB 中使用 GMDH 的理由

GMDH is robust, effective and efficient for modeling complex real-life systems but there have been limited functional codes available for end-users, until the recent book on GMDH in C [15]. The primary goal of this book is to further make available to the public, functional error-free GMDH codes in MATLAB programming language so that they could utilize these codes immediately to solve basic problems and be able to modify the codes for more challenging problems. With this book in the hands of end-users, the hitherto scarce public codes on GMDH are no longer a hurdle.

GMDH 对建模复杂现实系统具有鲁棒性、有效性和高效性，但直到最近出版的关于 C 语言中 GMDH 的书籍 [15] 之前，可供最终用户使用的功能代码有限。本书的主要目的是进一步向公众提供功能完善、无错误的 MATLAB 编程语言 GMDH 代码，以便他们可以立即使用这些代码解决基本问题，并能够修改代码以解决更具挑战性的问题。有了这本书，最终用户手中原本稀缺的公开 GMDH 代码不再是障碍。

### 1.11. GMDH 类神经网络的最新发展

Due to the weaknesses of traditional GMDH, a number of computational intelligence methods [16, 17] have been used to hybridize GMDH, resulting in very efficient and robust hybrid modelers. The most common are (see [23] for details):

由于传统 GMDH 的弱点，许多计算智能方法 [16, 17] 已被用于混合 GMDH，从而产生非常高效和鲁棒的混合建模器。最常见的是（详情见 [23]）：

- GMDH-遗传编程 [18]，
- GMDH-基于遗传算法 [19, 20]，
- GMDH-基于遗传差分进化 [21, 22]，
- GMDH-基于遗传粒子群优化 [23]。

In this book, the native GMDH (MIA) is first presented then the GMDH-Genetic Algorithm-based, and GMDH-Genetic Differential Evolution-based modelers are presented in the second part. Each chapter briefly presents the background of the GMDH variant presented and then detailed code is presented with each step thoroughly explained so that readers can understand how GMDH works. This way is possible for end-users to re-use the codes for their own applications.

在本书中，首先介绍原生 GMDH (MIA)，然后在第二部分介绍基于遗传算法的 GMDH 和基于遗传差分进化的 GMDH 建模器。每章简要介绍所介绍的 GMDH 变体的背景，然后提供详细代码，每个步骤都彻底解释，以便读者了解 GMDH 的工作原理。这样，最终用户可以重用代码用于自己的应用程序。

### 1.12. 使用 GMDH 进行预测建模的数据处理

#### 1.12.1. 数据预处理概念

Noisy data sets require some preprocessing. If original data sets are not processed the results obtained from GMDH may be significantly off tangent. End-users should be aware of this problem, which may give the impression that the problem being solved cannot be handled using GMDH. Like any other modeling method, it is required that some raw data that are noisy need to be pre-processed.

噪声数据集需要一些预处理。如果原始数据集未经处理，从 GMDH 获得的结果可能会显著偏离。最终用户应意识到这个问题，这可能会给人一种印象，即正在解决的问题无法使用 GMDH 处理。与任何其他建模方法一样，要求对一些噪声原始数据进行预处理。

#### 1.12.2. 数据交叉概念

This chapter presents a new concept for data mining, herein referred to as the concept of data *crossover*. In the concept, a number of data sets for a family of products could be mixed in order to use the outcome to predict other members of the family of products which were not used for the simulation. For example, suppose we have three sizes of products belonging to a family. Then we can mix the data set by crossover of different lengths of the data sets, so that we have one new data set having the attributes of the different subcomponents (see Fig. 1.6). Let us consider an example.

本章介绍了一种数据挖掘的新概念，以下称为数据 *交叉* 概念。在该概念中，可以混合一组产品系列的多个数据集，以便利用结果预测未用于模拟的产品系列的其他成员。例如，假设我们有属于一个系列的三种尺寸的产品。然后我们可以通过不同长度的数据集交叉来混合数据集，从而得到一个具有不同子组件属性的新数据集（参见图 1.6）。让我们考虑一个示例。

- Step 1: Design of Experiment (DOE) for input parameters/outputs
- Inputs: for three variants of a family of products
- Output: for three variants of a family of products
- Each data set has 33 data points (33 rows).

- 步骤 1：输入参数/输出的实验设计 (DOE)
- 输入：针对产品系列的三种变体
- 输出：针对产品系列的三种变体
- 每个数据集有 33 个数据点（33 行）。

- Step 2: Testing and recording of results of each variant.

- 步骤 2：测试并记录每种变体的结果。

- Step 3: Crossover the original data sets (three of them) (see Fig. 1.6).

- 步骤 3：交叉原始数据集（其中三个）（参见图 1.6）。





![](img/daa8dcd2f00ff4b3696b74df18c75074_43_0.png)

图 1.6. 交叉数据集。

#### 1.12.3. 使用交叉数据进行预测建模

- 步骤 1：测试并记录交叉数据集的结果。
- 步骤 2：使用交叉数据集的结果对建模者“未见过”的其他变体进行泛化预测。

作者已将此概念应用于解决实际问题：利用少数产品进行交叉来预测一组工业产品，但成功预测了模拟过程中未使用的该产品系列其他成员的行为。所得结果非常令人满意，这种建模方法在工业环境中研究产品系列行为时非常有用。这样，设计师可以预测产品系列中其他成员在实践中的表现，即使它们未经过实际测试，而是依赖于对少量产品的测试——这就是数据挖掘的实际应用。

#### 1.13. 结论

基于 GMDH 的算法和自组织可用于自动化几乎整个知识发现过程，即模型已自适应创建，数据准备将自组织（在特殊情况下估计缺失值并降低维度）。自动化解决方案或多或少基于在名为“机器学习”的学科中开发的技术，该学科是人工智能的重要组成部分。这些是各种技术，通过这些技术，计算机算法可以学习哪些模式实际上存在于数据集中。与人类相比，它们可能不如人类智能，但无错误、一致、速度惊人且不知疲倦。

实验研究表明，多层 GMDH 在非参数回归任务上往往表现不佳；此外，时间序列建模 GMDH 表现出寻找非常复杂多项式的倾向，这些多项式无法很好地建模系列未来未见的振荡。

为了缓解与标准 GMDH 方法相关的问题，许多研究人员已尝试将 GMDH 与一些进化优化技术相结合。这是本书的核心主题。

使用 GMDH 的主要障碍之一是解释该过程的代码非常稀缺，即使有，也已过时。因此，本书致力于提供 MATLAB 代码，以便最终用户可以了解实现 GMDH 涉及的步骤。这是本书的主要目的。希望研究人员通过筛选本书内容，将积极探讨如何使标准 GMDH 在解决复杂的现实问题时变得更加稳健和灵活，而这些问题目前无法使用标准 GMDH 方法解决。

## 参考文献

- [1] Ivakhnenko, A. G. (1971) 复杂系统的多项式理论，IEEE Trans. Syst. Man Cybernet., SMC-1, 364-378.
- [2] Madala, H. R. & Ivakhnenko, A. G. (1994) 复杂系统建模的归纳学习算法，CRC Press Inc., Boca Raton, Ann Arbor, London, Tokyo.
- [3] Korbicz, J. & Mrugalski, M. (2008) GMDH 神经网络置信度估计及其在故障检测系统中的应用，Int. J. Syst. Sci., 39, 783-800.
- [4] Water, P. R., Kerckhofs, J. H. & Welden, D. V. (2000) 基于 GMDH 的动态系统识别中的依赖建模，In: European Simulation Multi-Conference (ESM), pp. 211-218.
- [5] Kondo, T. (1998) GMDH 神经网络的学习算法及其在医学图像识别中的应用，In: Proc. of the 37th SICE Annual Conf., International Session Paper, pp. 1109-1114.
- [6] Sakaguchi, A., Yamamoto, T., Fujii, K. & Monden, Y. (2004) 非线性系统的进化 GMDH 基础识别，In: 2004 IEEE Int. Conf. on Systems, Man and Cybernetics, Vol. 6, pp. 5812-5817.
- [7] Kondo, T. (2004) 使用 PSS 准则的修订型 GMDH 神经网络，The 2004 7th Midwest Symp. Circuits and Systems (MWSCAS ’04), Vol. 3, pp. iii-81-4.
- [8] Ehsan, N., Saeed, B. & Vesal, H. (2004) 二进制编码系统构建模块的进化 GMDH 基础识别，In: 2nd IEEE Int. Conf. Information & Communication Technologies (ICTTA ’06), Damascus, Syria, pp. 1900-1904.
- [9] http://www.gmdh.net — 文章、书籍和软件.
- [10] Onwubolu, G. C. (2007) 归纳建模的混合差分进化与数据处理组方法设计，In: Proc. Int. Workshop on Inductive Modeling, Prague, Czech, pp. 87-95.
- [11] Kondo, T., Ueno, J. and Kondo, K. (2005) 使用 AIC 或 PSS 准则的修订型 GMDH 神经网络及其在医学图像识别中的应用，J. Adv. Comput. Intell. Intell. Inform., 9(3), 257-267.
- [12] Müller, J. A. & Lemke, F. (1999) 基于 GMDH 原理的自组织数据挖掘，In: ESIT ’99, European Symp. Intelligent Techniques, Greece.
- [13] Anastasakis, L. (2001). 自组织技术的发展，In: Modeling: A Review of the Group Method of Data Handling (GMDH), ACSE Research Report No. 813, University of Sheffield, UK.
- [14] Nikolaev, N. Y. & Iba, H. (2003) 时间序列建模的多项式谐波 GMDH 学习网络，Neural Netw., 16, 1527-1540.
- [15] Onwubolu, G. C. (ed.) (2015) GMDH-方法论及 C 语言实现，Imperial College Press, London.
- [16] Turing, A. M. (1950) 计算机器与智能，Mind, 59, 433-460.
- [17] Engelbrecht, A. P. (2001) 计算智能：导论，第 2 版，Wiley, Chichester.
- [18] Iba, H., de Garis, H. & Sato, T. (1994) 使用最小描述长度原理的遗传编程，In: Advances in Genetic Programming, K. E. Kinnear, Jr. (ed.), MIT, Cambridge, pp. 265-284.
- [19] Nariman-Zadeh, N., Darzi, A., Felezi, M. E. & Gharabazai, H. (2002) 使用 GMDH 型神经网络和奇异值分解对金属粉末爆炸压实过程进行多项式建模，Modelling Simul. Sci. Eng. 10, 727-744.
- [20] Nariman-Zadeh, N., Darvizeh, A. & Ahmad-Zadeh, G. R. (2003) 使用奇异值分解对爆炸切割过程进行建模和预测的 GMDH 型神经网络混合遗传设计，Proc. Inst. Mech. Engrs. 217, Part B, 779-790.
- [21] Onwubolu, G. C. (2007) 归纳建模的混合差分进化与数据处理组方法设计，In: Proc. Int. Workshop on Inductive Modeling, Prague, Czech, pp. 87-95.
- [22] Onwubolu, G. C. (2008) 建模和预测的混合差分进化与数据处理组方法网络设计，J. Inform. Sci., 178, No. 18, pp. 3616-3634.
- [23] Onwubolu, G. C. (ed.) (2009) 混合自组织建模系统，Springer-Verlag, Germany, Chapter 9.

## 第 2 章

## GMDH 多层算法

Godfrey C. Onwubolu

本章介绍了文献中有详细记载的基本 GMDH 多层迭代（MIA）网络基础。随后介绍了 GMDH 算法计算的主要步骤。函数的描述与其在 www.worldscientific.com 托管的 zip 文件中出现的方式一致，该文件包含此 GMDH 变体的无错误计算机代码：这是本章的主要目标。使用基本 GMDH-MIA 网络求解了两个示例：第一个更易于建模的示例取自 Farlow 的书 [3]；第二个更难建模的示例取自作者关于刀具磨损估计的实验室实验工作。结果表明，基本 GMDH-MIA 网络对建模有用；然而，通过包含一些改进策略可以获得更好的结果。用户可以修改代码以满足其特定要求，从而使 GMDH 对更广泛的归纳建模社区更加有用。

### 2. MATLAB 中的 GMDH 多层算法

#### 2.1. 多层算法网络

数据处理组方法（或 GMDH）由 Ivakhnenko 引入（详情见 [1–6]），作为一种识别手段



输入和输出变量之间的非线性关系。多层迭代（MIA）网络是 GMDH 的一种变体。多输入单输出自组织网络的输入与输出之间的 MIA 关系可以用无限 Volterra-Kolmogorov-Gabor（VKG）多项式表示，形式为 [1]:

$$y_n = a_0 + \sum_{i=1}^M a_i x_i + \sum_{i=1}^M \sum_{j=1}^M a_{ij} x_i x_j + \sum_{i=1}^M \sum_{j=1}^M \sum_{k=1}^M a_{ijk} x_i x_j x_k \dots, \quad (2.1)$$

其中，$X = (x_1, x_2, \dots, x_M)$ 是输入变量向量，$A = (a_0, a_i, a_{ij}, a_{ijk} \dots)$ 是系数或权重向量。此处 GMDH 框架的表述遵循 [6]。

##### 2.1.1. GMDH 层

构建 GMDH 网络时，会生成所有输入组合并将其送入网络的第一层。然后对该层的输出进行分类和筛选，作为输入送入下一层，同时将所选输出的所有组合送入第 2 层。只要每个后续层 layer_{n+1} 产生的结果优于 layer_n，此过程就会继续。当发现 layer_{n+1} 不如 layer_n 时，过程停止。

##### 2.1.2. GMDH 节点

自组织网络由基本多项式神经元构成，每个神经元仅拥有一对不同的输入 $(x_i, x_j)$。每一层由节点组成，这些节点以输入组合的特定对作为其来源。每个节点生成一组系数 $a_i$，其中 $i \in \{0, 1, 2 \dots m\}$，以便使用训练数据集对 Eq. (2.2) 进行估计。该方程通过使用测试数据集确定预测值 $\hat{y}$ 与实际值 y 的均方误差来测试拟合度，如 Eq. (2.3) 所示。

$$
\hat{y}_n = a_0 + a_1 x_{i_n} + a_2 x_{j_n} + a_3 x_{i_n} x_{j_n} + a_4 x_{i_n}^2 + a_5 x_{j_n}^2, \quad (2.2)
$$

$$
e = \sum_{n=1}^N (\hat{y}_n - y_n)^2. \quad (2.3)
$$

在确定能产生“最佳拟合”的 a 值时，对 Eq. (2.3) 关于每个常数值 a_i 求偏导数并令其等于零：

$$
\frac{\partial e}{\partial a_i} = 0. \quad (2.4)
$$

展开 Eq. (2.4) 得到以下方程组，使用训练数据集求解。

$$
\sum_{n=1}^N y_n = \sum_{n=1}^N a_0 + a_1 x_i + a_2 x_j + a_3 x_i x_j + a_4 x_i^2 + a_5 x_j^2, \quad (2.5)
$$

$$
\sum_{n=1}^N y_n x_i = \sum_{n=1}^N a_0 x_i + a_1 x_i^2 + a_2 x_i x_j + a_3 x_i^2 x_j + a_4 x_i^3 + a_5 x_i x_j^2, \quad (2.6)
$$

$$
\sum_{n=1}^N y_n x_j = \sum_{n=1}^N a_0 x_j + a_1 x_i x_j + a_2 x_j^2 + a_3 x_i x_j^2 + a_4 x_i^2 x_j + a_5 x_j^3, \quad (2.7)
$$

$$
\sum_{n=1}^N y_n x_i x_j = \sum_{n=1}^N a_0 x_i x_j + a_1 x_i^2 x_j + a_2 x_i x_j^2 + a_3 x_i^2 x_j^2 + a_4 x_i^3 x_j + a_5 x_i x_j^3, \quad (2.8)
$$

$$
\sum_{n=1}^N y_n x_i^2 = \sum_{n=1}^N a_0 x_i^2 + a_1 x_i^3 + a_2 x_i^2 x_j + a_3 x_i^3 x_j + a_4 x_i^4 + a_5 x_i^2 x_j^2, \quad (2.9)
$$

$$
\sum_{n=1}^N y_n x_j^2 = \sum_{n=1}^N a_0 x_j^2 + a_1 x_i x_j^2 + a_2 x_j^3 + a_3 x_i x_j^3 + a_4 x_i^2 x_j^2 + a_5 x_j^4. \quad (2.10)
$$

这些方程可以使用矩阵数学简化如下：

$$
Y = (1 \quad x_i \quad x_j \quad x_i x_j \quad x_i^2 \quad x_j^2), \quad (2.11)
$$

$$
X = Y^T Y, \quad (2.12)
$$

$$
X = \left( \begin{array}{ c c c c c c }
1 & x_i & x_j & x_i x_j & x_i^2 & x_j^2 \\
x_i & x_i^2 & x_i x_j & x_i^2 x_j & x_i^3 & x_i x_j^2 \\
x_j & x_i x_j & x_j^2 & x_i x_j^2 & x_i^2 x_j & x_j^3 \\
x_i x_j & x_i^2 x_j & x_i x_j^2 & x_i^2 x_j^2 & x_i^3 x_j & x_i x_j^3 \\
x_i^2 & x_i^3 & x_i^2 x_j & x_i^3 x_j & x_i^4 & x_i^2 x_j^2 \\
x_j^2 & x_i x_j^2 & x_j^3 & x_i x_j^3 & x_i^2 x_j^2 & x_j^4
\end{array} \right), \quad (2.13)
$$

$$
a = (a_0 \quad a_1 \quad a_2 \quad a_3 \quad a_4 \quad a_5), \quad (2.14)
$$

$$
b = Y^T y. \quad (2.15)
$$

该方程组随后可以写成：

$$
a X = b. \quad (2.16)
$$

该节点现在负责为 *训练* 数据集评估所有 $x_{in}, x_{jn}, y_n$ 数据值的 **a** 和 **b**。求解方程组后，**a** 即为节点计算得到的系数集。使用这些系数在 Eq. (2.2) 中，节点随后通过在 Eqs. (2.2) 和 (2.3) 中处理 *测试* 数据集来计算其误差。误差是该节点实现的拟合度量。

##### 2.1.3. GMDH 连接

GMDH 层根据产生的误差对其节点进行排序，保存最佳 **N** 个节点。每个节点生成的 $y_n$ 值（分类）成为下一层使用的一组输入，下一层在合并前一层所有节点的输出并将其分配给新层的节点时会使用这些输入（参见 Fig. 2.1）。该层必须记住保存的节点，以便提交到网络的其他数据将遵循相同的生成路径到达输出。

## GMDH 网络

![](img/daa8dcd2f00ff4b3696b74df18c75074_51_0.png)

图 2.1. GMDH 前馈功能网络。

##### 2.1.4. GMDH 网络

当 GMDH 网络完成时，会有一组原始输入经过层级筛选到达最优输出节点。这就是用于计算预测的计算网络（在我们的应用中，隐含分类）。输入层中的最佳节点（Fig. 2.1 中的星号节点）被保留并构成下一层的输入。第 1 层的输入是通过获取输入层节点存活输出近似值的所有组合而形成的。可以看出，在每一层中，多项式近似的阶数增加两个。用于近似系统输出的第 2 层最佳节点被保留并构成第 3 层的输入。此过程重复，直到当前层的最佳近似不如前一层的最佳近似。

##### 2.1.5. 正则化模型选择

为了避免过拟合，需要模型选择准则；即追求构建不仅准确而且具有预测能力的网络。模型选择准则至关重要，因为它指导网络拓扑的构建，从而影响诱导函数模型的质量。在为避免过拟合设计模型选择函数时，有两个主要问题：

- 通过纳入均方误差子准则来偏好更拟合的网络；以及
- 通过纳入正则化子准则来容忍具有更高泛化潜力的更平滑网络映射。

已知某项中的大权重会显著影响由该项变量确定的维度上的多项式曲面曲率，因此在正则化平均误差（RAE）中纳入了一个考虑权重大小的修正平滑度子准则，如下所示：

$$
RAE = (1/n_t) \left( \sum_{i=1}^{n_t} (y_i - F(x_i, x_k))^2 + \alpha \sum_{j=1}^{W} a_j^2 \right), \quad (2.17)
$$

其中，$\alpha$ 是正则化参数，其适当值通过统计技术确定，$a_j$ 是权重或系数，满足 $1 \le j \le W$ 且 $F(x_i, x_k) = h(x_i, x_k) a$。该公式（2.17）称为权重衰减正则化，并且需要使用正则化最小二乘（RLS）拟合方法来估计权重

$$
a = (X^T X + \alpha I)^{-1} X^T y, \quad (2.18)
$$

其中，$\mathbf{a}$ 是系数向量。正则化最小二乘也称为岭回归。$\alpha \ge 0$ 是控制收缩量的参数。因此，正则化方法的优势在于，由于回归被用作构建模块，正则化技术可以轻松纳入并提供更稳定、更有意义的解，尤其是在存在大量输入变量时。

##### 2.1.6. GMDH 算法

本节介绍了基本 GMDH 算法涉及的步骤，如算法 2.1 所示。

##### 算法 2.1. 用于生成高阶网络的多层 GMDH 算法

### 初始化

给定一个数据系列 $\partial = \{(x_{ij}, y_k)\}, i = 1, 2, \dots, n; j = 1, 2, \dots, m;$ 其中训练数据的数量为 $n_t$，测试数据的数量为 $n_c$，且 $n_t + n_c = n$。

设层标签为 $l = 1$，最低误差为 $\varepsilon = MaxInt$，激活多项式表示为

$$
p(x_i, x_k) = a_0 + a_1 x_i + a_2 x_k + a_3 x_i x_k + a_4 x_i^2 + a_5 x_k^2
$$

或

$$
p(x_i, x_k) = h(x_i, x_k)a \Rightarrow H = [h_1, h_2, \dots, h_N]^T.
$$

### 网络构建与权重训练

- 步骤 1：生成变量 $(x_i, x_k)$ 的所有 $c = \binom{m}{2}$ 组合，$1 \le i, k \le m$

- 步骤 2：从每个组合生成一个多项式 $p'_c(x_i, x_k)$

  - 2.1 通过 OLS 拟合估计其系数 $a_c$：

  $$
  a_c = (H^T H)^{-1} H^T y
  $$

  - 2.2 评估多项式的误差或外部准则（EC）：

  $$
  p'_c(x_i, x_k) = h a_c
  $$

  $$
  \text{EC}_c = (1/n_t) \sum_{i=1}^{n_t} (y_i - p'_c(x_i, x_k))^2
  $$





#### 2.3 使用正则化平均误差（RAE）计算模型选择准则：

RAE_c = f(EC_c)

步骤 3：按 RAE_c 对多项式进行排序，并选择准则值较低的 r 个多项式

步骤 4：考虑该层的最低误差：ε^(l+1) = min{RAE_c}

步骤 5：如果 ε^(l+1) > ε 则终止，否则设 ε = ε^(l+1) 并继续：

步骤 6：多项式输出成为当前变量：x_c = p_c^l

步骤 7：使用 l = l + 1 重复构建和训练步骤

#### 2.2. GMDH-MIA 的计算机代码

GMDH 算法的计算通过以下三个主要步骤进行，与 [6] 中的步骤类似：

- 1. 计算二次多项式树（函数 gmdh）。
- 2. 使用生成的多项式树计算 Ivakhnenko 多项式（函数 comp）。
- 3. 使用回归分析计算 Ivakhnenko 多项式中的系数，使用相同的生成多项式树（函数 coeff）。

这些函数和主函数位于 www.worldscientific.com 托管的 zip 文件的第 2 章文件夹中。

##### 2.2.1. 计算二次多项式树

Function 2.1 中列出的函数 gmdh() 使用输入数据数组 X 和响应数据数组 Y 以及变量 n、m、nt 来计算二次多项式树。数组 X 中有 n 个数据点、m 个自变量和 nt 个训练集中的观测数。因此训练集中的观测数为 (n - nt)。所有自变量每两个取一次，对于这 (m choose 2) 种组合中的每一种，我们找到形式为 y = A + Bu + Cv + Du^2 + Ev^2 + Fuv 的最小二乘多项式，以最佳拟合训练集中的 y_i 观测值，其中 (m) = m(m-1)/2。这些系数用于在 n（所有）数据点上评估多项式。换句话说，我们构造了新变量 z1, z2, ..., z(m)，其中每个新变量都是原始变量 x1, x2, ..., xm 的多项式，其中一些将替换原始变量。目标是保留那些最能估计输出向量 y 的新变量 zi，并使用检查集丢弃其他变量。Function 2.1 gmdh 描述了 GMDH 算法的这一第一步。第一步中有七个阶段，如 Function 2.1 所示：

- 阶段：# 1：[m * (m - 1)/2] 对中的第 1 和第 2 变量，用于训练以定义回归的 xty[] 和 xtx[][]
- 阶段：# 2：使用函数 coeff() 通过回归分析计算系数 yxy[]
- 阶段：# 3：构造新变量 z1, z2, ..., zm(m-1)/2
- 阶段：# 4：使用检查数据集计算优度统计量
- 阶段：# 5：将统计量的值从低到高排序
- 阶段：# 6：生长 Ivakhnenko 多项式树
- 阶段：# 7：确定最小外部准则检查误差和相关系数

还有一个函数调用 gmdh() 函数：即 conv()，用于确定收敛性。与 [6] 中的函数不同，本书方法中系数的评估是在 gmdh() 函数内部执行的。

##### 函数 2.1 gmdh

```
function [itree,tree,iter] = gmdh(n,n,nt,pii,niter,x,y,fout1)
Xitree,tree,iter
q = 0;
rms = pii;
ntpi = nt+1;
nc = n - nt;
niter = niter + 1;
mm = n; % Save n because it may change
iter = 1; % 2layer
q = 1.0E20; % Minimum least square error, LSE
while (q > 0)
l=1;
m=m-1;
% begin loop to compute new m(n-1)/2 variables
for i=1:mm %number of variables
ipl = i + 1;
for j=ipl:m %number of variables
% combining
for ii=1:6
xtx(ii)=0.0;
for jj=1:6
xtx(ii,jj)= 0.0; %initialize 6x6 array, xtx
end %end jj
end %end ii
end %end k,nt
% STEP 1: ...
xtx(1,1) = nt; %number of data points in training set
for k=1:nt %k = 1, nt
xtx(1,2) = xtx(1,2) + x(k,i);
xtx(1,3) = xtx(1,3) + x(k,j);
xtx(1,4) = xtx(1,4) + power(x(k,i),2);
xtx(1,5) = xtx(1,5) + power(x(k,j),2);
xtx(1,6) = xtx(1,6) + power(x(k,i),2);
xtx(2,2) = xtx(2,2) + x(k,i)*x(k,j);
xtx(2,3) = xtx(2,3) + x(k,i)*x(k,j);
xtx(2,4) = xtx(2,4) + power(x(k,i),3);
xtx(2,5) = xtx(2,5) + x(k,i)*power(x(k,j),2);
xtx(2,6) = xtx(2,6) + x(k,i)*x(k,i)*x(k,j);
xtx(3,3) = xtx(3,3) + power(x(k,j),2);
xtx(3,4) = xtx(3,4) + x(k,i)*x(k,j)*x(k,j);
xtx(3,5) = xtx(3,5) + power(x(k,j),3);
xtx(3,6) = xtx(3,6) + x(k,i)*power(x(k,j),2);
xtx(4,4) = xtx(4,4) + power(x(k,i),4);
xtx(4,5) = xtx(4,5) + power(x(k,i),x(k,j)),2);
xtx(4,6) = xtx(4,6) + x(k,i)*power(x(k,i),3);
xtx(5,5) = xtx(5,5) + power(x(k,j),4);
xtx(5,6) = xtx(5,6) + x(k,i)*power(x(k,j),3);
xtx(6,6) = xtx(6,6) + power(x(k,i),x(k,j)),2);
xtx(1) = xtx(1) + y(k);
xtx(2) = xtx(2) + x(k,i)*y(k);
xtx(3) = xtx(3) + x(k,j)*y(k);
xtx(4) = xtx(4) + x(k,i)*x(k,i)*y(k);
xtx(5) = xtx(5) + x(k,j)*x(k,j)*y(k);
xtx(6) = xtx(6) + x(k,i)*x(k,j)*y(k);
end %end k,nt
for ii=2:6 %ii = 2, 6
iml = ii-1;
for jj=1:iml %jj = 1, iml
xtx(jj,jj) = xtx(jj,jj), iml
%fill in lower-half of xtx(.)
end %end jj
end %end ii
% solve regression equation for variables i and j
zzz=xtx\xty; %equivalence of subroutine sys(..) to find coefficients/weights
for iii=1:6
poly(:,iii,1)=zzz(iii); %save weights (coefficients), zzz(,) in poly(:,iii,1)
end
for k=1:n %k = 1, n
ww=0.0;
wv = wv + poly(1,1) + poly(2,1)*x(k,i) + poly(3,1)*x(k,j)...
+ poly(4,1)*power(x(k,i),2) + poly(5,1)*power(x(k,j),2)...
+ poly(6,1)*x(k,i)*x(k,j);
work(k,l) = wv; %Columns of z for m=(n-1)/2 new variables, z1, z2,...
end %k end k=1,n;
ind(l) = 100*(i+10) + (j+10);
if (l == nt)
break; %goto: finish;
end
l = l+1; %Increment counter until m=(n-1)/2
end %i=1,m;
end %j=ipl:m
m=(n-1)/2 %Combinations: (i,j) are two consecutive variables for y
%%%%%%%%%%%%% Construction of m=(n-1)/2 new variables is now completed
%
% STEP 2: Compute the LSE over checking observations, nc
l = l - 1; % Decrement since this would have increased by 1
% finish
for i=1:nc
work(i) = y(nt+i); % save y values over checking observations
end
for j=1:m %consider all m(n-1)/2 data
for i=1:nc
work(i) = work(nt+i); % save x values over checking observations
end %end i=1,nc
compute the goodness of fit statistics
stat=stat(nc,workx,work); %Access subroutine 'stat'
d(j) = stat; % List of all fitness statistics
index(j) = j;
end %end j=1,m;
%
% STEP 3: Replacement Strategy: ordering the column of Z in increasing LSE
% and choosing best columns of Z to replace some x columns
%sort the values of the statistics from low to high
if (l > 20)
[ir,dl]=sorting(d,1,index); %sort all statistics from least to greatest
for j=1:m
    fprintf (fout1,'\n d[Xd] = %8.3f',index(j), d(index(j)) );
    fprintf (fout1,'\n d[Xd] = %8.3f',ir(j), d(index(j)) );
end
W1 = sprintf ( ' d[Xd] = %8.3f',ir(j), d(index(j)) );
disp (W1)
end
end
m=floor(m(1+rms)); %prescribed number of good statistics candidates
%Note: 'm' may change here
if (n > 1) = 1;
end %lim upper upper bound of m=(n-1)/2
%The largest number of var is get to 75
if (n == 75) m = 75;
end %Xinit to maximum of 75
if (m<=m) m = m;
end %Xinit lower bound of initial m
for j=1:m
    itree(iter,j) = ind(ir(j));
    %
    fprintf (fout1,'\n tree[Xd][Xd] = %d',iter, j, ind(index(j)) );
    fprintf (fout1,'\n tree[Xd][Xd] = %d',iter, j, ind(ir(j)) );
    W1 = sprintf ( ' tree[Xd][Xd] = %d',iter, j, ind(ir(j)) );
    disp (W1)
end
for k=1:6
    tree(iter,j,k) = poly(k,ir(j)); %return weights; poly is a 6xm array
    fprintf (fout1,'\n tree[Xd][Xd][Xd] = %g',iter, j, k, tree(iter,j,k) );
    W1 = sprintf ( ' tree[Xd][Xd][Xd] = %g',iter, j, k,tree(iter,j,k));
    disp (W1)
end %end k=1,6
end %end j=1,m
%%%%test for convergence of gmdh algorithm//////
if (niter == 1)
    test = (d(1) - dmin + 1e-4);
    if (test > 0)
        conv(m,iter,nt,x,y,fout1);
        return;
    end
else
    if (iter == niter)
        conv(m,iter,nt,x,y,fout1);
        return;
    end
end
end
dmin = d(1); %save minimum error
fprintf (fout1,'\n Level number = %d',iter );
fprintf (fout1,'\n No. variables saved = %d',m);
fprintf (fout1,'\n rmin [minimum checking set error] value = %8.3f ',dmin);
W11 = sprintf ('\n Level number = %d',iter );
disp (W11)
W11 = sprintf ('\n No. variables saved = %d',m );
disp (W11)
W11 = sprintf ('\n rmin [minimum checking set error] value = %8.3f ',dmin );
disp (W11)
ma(iter) = m; %save number of PDs
iter = iter + 1; %increment layer
% max number of iteration is 11
for i=1:n
for j=1:n %number of current polynomial variables
x(i,j) = work1(i,j); %Replace original independent variable with current polynomial outputs
end
end
sum = 0;
for i=1:nt
sum = sum + y(i);
end
sum = sum/nt; %mean of y
sum1 = 0.0;
sum2 = 0.0;
for i=1:nt
sum1 = sum1 + power((sum - x(i,1)),2); %MSE for 1st dependent variable (best so far)
sum2 = sum2 + power((y(i) - sum),2); %MSE for y
end
sum = sum1/sum2; %MSE for y
fprintf (fout1,'\n sum = %8.3f \n',sum);
W11 = sprintf ('\n sum = %8.3f \n',sum );
disp (W11)
end %while ////////////////repeat 'construction' and 'training' step
% A=[ones(length(x),1)];
% A=[A x x.*];
% for i=1:m
% for j=i+1:m
% A=[A x(:,i).*x(:,j)];
% end
```



让我们以六个输入参数为例（第 2.3.2 节中的示例 2），因此根据关系式 p = m(m - 1)/2（其中 m = 6）我们得到 p = 15 对输入。这些对如下：

(x_{1,1}, x_{1,5}), (x_{1,1}, x_{1,2}), (x_{1,1}, x_{1,3}), (x_{1,1}, x_{1,4}),
(x_{1,2}, x_{1,5}), (x_{1,2}, x_{1,6}), (x_{1,2}, x_{1,3}), (x_{1,2}, x_{1,4}),
(x_{1,2}, x_{1,5}), (x_{1,2}, x_{1,6}), (x_{1,3}, x_{1,4}), (x_{1,3}, x_{1,5}),
(x_{1,3}, x_{1,6}), (x_{1,4}, x_{1,5}), (x_{1,4}, x_{1,6}), (x_{1,5}, x_{1,6})

并且使用索引 (1, 2), (1, 3), ..., (5, 6) 来计算键：ind(l) = 100 * (i + 10) + (j + 10)，使得

```
ind =
1112 1113 1114 1115 1116 1213
1214 1215 1216 1314 1315 1316
1415 1416 1516
```

对于每个层级（层），让前六个最佳目标函数（外部准则）值排列如下：

```
d[10], d[6], d[13], d[7], d[8], d[12]
d[6], d[4], d[1], d[7], d[2], d[3]
d[1], d[8], d[5], d[2], d[4], d[3]
```

例如，在第 1 级中，我们在位置 10、6、13、7、8 和 12 处找到 ind 的值，分别得到 1314、1213、1415、1214、1215 和 1316；在第 2 级中，我们在位置 6、4、1、7、2 和 3 处找到 ind 的值，分别得到 1213、1115、1112、1214、1113 和 1114；在第 3 级中，我们在位置 6、4、1、7、2 和 3 处找到 ind 的值，分别得到 1112、1215、1116、1113、1115 和 1114。利用这两组信息，树的键生成如下：

```
itree =
1314 1213 1415 1214 1215 1316
1213 1115 1112 1214 1113 1114
1112 1215 1116 1113 1115 1114
```

最佳 m 个系数按以下方式存储在每个层级的树结构中：

```
tree[iter][j][k] = poly[k][index][j]; j = 1, ..., 6; k = 1, ..., m
```

##### 2.2.2. 使用生成的多项式树求值伊瓦赫能科多项式

函数 2.2 中列出的函数 comp() 使用 gmdh() 生成的多项式树，对变量 x1、x2、...、xm 的某些值求解伊瓦赫能科多项式（公式 (2.1)）。我们将继续使用 gmdh() 中使用的六个输入参数，即，

```
itree =
1314 1213 1415 1214 1215 1316
1213 1115 1112 1214 1113 1114
1112 1215 1116 1113 1115 1114
```

该子程序主要包含两个步骤：

- 步骤 1：从 'itree' 生成向量 'itr'：Comp6():

访问该子程序时，层级或层的值由 iter = 3 给出。

有一些初始化，例如 itr[1] = 1; i = 1。

- 循环 1：对于 l = 0，nn = 2^(i-1) = 1；n1 = 2^i = 2；nz = 2^(i+1) - 1 = 3；j = n1 = 2；

- 循环 2:

```
jj = itr[nn + l] = itr[1] = 1;
xx = itree[iter][jj] = itree[3][1] = 1112
itr[2] = itree[iter][jj]/100 - 10 = itree[3][1]/100 - 10 = (1112/100) - 10 = 1
iz = itree[iter][jj]/100 = itree[3][1]/100 = (1112/100) = 11
itr[3] = xx - 100 * iz - 10 = 1112 - 100 * 11 - 10 = 2
j = j + 2 = 4
itr[1, 2, 3] = [1 1 2]
```

如果 j < nz，则循环 2 继续；否则 l = l + 1 且循环 1 继续，iter = iter - 1 (= 2)

```
i = i + 1 (= 2)
nn = 2^(i-1) = 2; n1 = 2^i = 4; nz = 2^(i+1) - 1 = 7; j = n1 = 4
jj = itr[nn + l] = itr[2] = 1;
xx = itree[iter][jj] = itree[2][1] = 1213
itr[4] = itree[iter][jj]/100 - 10 = itree[2][1]/100 - 10 = (1213/100) - 10 = 2
iz = itree[iter][jj]/100 = itree[2][1]/100 = (1213/100) = 12
itr[5] = xx - 100 * iz - 10 = 1213 - 100 * 12 - 10 = 3
j = j + 2 = 6
itr[1, 2, 3, 4, 5] = [1 1 2 2 3]
```

如果 j < nz，则循环 2 继续；否则 l = l + 1 且循环 1 继续
（注：j = 6；nz = 7，因此我们仍在循环 2 中：iter = 2 且 i = 2，先前条件成立）

```
nn = 2^(i-1) = 2; n1 = 2^i = 4; nz = 2^(i+1) - 1 = 7; j = n1 = 4
jj = itr[nn + l] = itr[2 + 1] = itr[3] = 2;
xx = itree[iter][jj] = itree[2][2] = 1115
itr[4] = itree[iter][jj]/100 - 10 = itree[2][2]/100 - 10 = (1115/100) - 10 = 1
iz = itree[iter][jj]/100 = itree[2][2]/100 = (1115/100) = 11
itr[5] = xx - 100 * iz - 10 = 1115 - 100 * 11 - 10 = 5
j = j + 2 = 8
itr[1, 2, 3, 4, 5, 6, 7] = [1 1 2 2 3 1 5]
```

如果 j < nz，则循环 2 继续；否则 l = l + 1 且循环 1 继续
（注：j = 8；nz = 7，因此在以下条件之后控制转移到循环 1）

```
iter = iter - 1 (= 1)
i = i + 1 (= 3)
nn = 2^(i-1) = 4; n1 = 2^i = 8; nz = 2^(i+1) - 1 = 15; j = n1 = 8
jj = itr[nn + l] = itr[4] = 2;
xx = itree[iter][jj] = itree[1][2] = 1213
itr[8] = itree[iter][jj]/100 - 10 = itree[1][2]/100 - 10 = (1213/100) - 10 = 2
iz = itree[iter][jj]/100 = itree[1][2]/100 = (1213/100) = 12
itr[5] = xx - 100 * iz - 10 = 1213 - 100 * 12 - 10 = 3
j = j + 2 = 10
```

itr[1, 2, 3, 4, 5, 6, 7, 8, 9] = [1 1 2 2 3 1 5 2 3]

如果 j < nz，则循环 2 继续；否则 l = l + 1 且循环 1 继续（注：j = 10；nz = 15，因此我们仍在循环 2 中：iter = 1 且 i = 3，先前条件成立，且 l = l + 1 = 2）

nn = 2^(l-1) = 4; n1 = 2^i = 8; nz = 2^(l+1) - 1 = 15; j = n1 = 8

jj = itr[nn + l] = itr[4 + 1] = itr[5] = 3;

xx = itree[iter][jj] = itree[1][3] = 1415

itr[10] = itree[iter][jj]/100 - 10 = itree[1][3]/100 - 10 = (1415/100) - 10 = 4

iz = itree[iter][jj]/100 = itree[1][3]/100 = (1415/100) = 14

itr[11] = xx - 100 * iz - 10 = 1415 - 100 * 14 - 10 = 5

j = j + 2 = 12

itr[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11] = [1 1 2 2 3 1 5 2 3 4 5]

（注：j = 10；nz = 15，因此我们仍在循环 2 中：iter = 1 且 i = 3，先前条件成立，且 l = l + 1 = 2）

nn = 2^(l-1) = 4; n1 = 2^i = 8; nz = 2^(l+1) - 1 = 15; j = n1 = 8

jj = itr[nn + l] = itr[4 + 2] = itr[6] = 1;

xx = itree[iter][jj] = itree[1][1] = 1314

itr[12] = itree[iter][jj]/100 - 10 = itree[1][1]/100 - 10 = (1314/100) - 10 = 3

iz = itree[iter][jj]/100 = itree[1][1]/100 = (1314/100) = 13

itr[13] = xx - 100 * iz - 10 = 1314 - 100 * 13 - 10 = 4

j = j + 2 = 14

itr[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13] = [1 1 2 2 3 1 5 2 3 4 5 3 4]

（注：j = 14；nz = 15，因此我们仍在循环 2 中：iter = 1 且 i = 3，先前条件成立，且 l = l + 1 = 3）

nn = 2^(l-1) = 4; n1 = 2^i = 8; nz = 2^(l+1) - 1 = 15; j = n1 = 8

jj = itr[nn + l] = itr[4 + 3] = itr[7] = 5;

xx = itree[iter][jj] = itree[1][5] = 1215

itr[14] = itree[iter][jj]/100 - 10 = itree[1][5]/100 - 10 = (1215/100) - 10 = 2

iz = itree[iter][jj]/100 = itree[1][5]/100 = (1215/100) = 12

itr[15] = xx - 100 * iz - 10 = 1215 - 100 * 12 - 10 = 5

j = j + 2 = 16

itr[1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15] = [1 1 2 2 3 1 5 2 3 4 5 3 4 2 5]

我们注意到数组 'itr' 的值在 1 到 m - 1 的范围内。

- 步骤 2：使用 'itr' 中的信息提取 'itree' 中的系数

访问该子程序时，层级或层的值由 iter = 3 给出。

有一些初始化，如下：

```
iter = 3, nz = 2^(iter-1) = 4; nzz = nz = 4; n1 = 2^iter = 8.
```

让我们先处理第一个层级。回顾 tree[iter][j][k] 的结构，其中 j = 1, ..., m 且 k = 1, ..., 6。我们现在正在进行回归（参见公式 (2.19) 和 (2.20)）。从树结构来看，第一个术语指层级（层），第二个术语指最佳的前 m 个值，最后一个术语指回归所需的六个系数，这意味着我们正在提取回归的最佳系数。系数提取的索引为 'jj1'，而 xi 和 xj 的索引分别为 'jj2' 和 'jj3'。例如，jj1 = itr[nz] = itr[4] = 2；jj2 = itr[n1] = itr[8] = 2；jj3 = itr[n1+1] = itr[9] = 3；这意味着我们需要使用以下信息：

```
tree[1][2][1] = -0.842936
tree[1][2][2] = -10.5842
tree[1][2][3] = 17.7297
tree[1][2][4] = 1.97805
tree[1][2][5] = -1.0362
tree[1][2][6] = -2.34478
```

以及 x 值的第二列和第三列（参见表 2.2，例如第一行使用 2 和 1.5 的值），因此我们现在有估计值：

```
work[1] = -0.842936 - 10.5842 * 2 + 17.7297 * 1.5 + 1.97805 * 2 * 2
-1.0362 * 1.5 * 1.5 - 2.34478 * 2 * 1.5 = 3.1296.
```

nz 和 n1 的值更新为 nz = nz + 1 和 n1 = n1 + 2，因此在第一次迭代后 nz = 5 且 n1 = 10，从而导致



使用以下标志（最后三列）：

| nz | n1 | n1+1 | jj1 | jj2 | jj3 |
|---|---|---|---|---|---|
| 4 | 8 | 9 | 2 | 2 | 3 |
| 5 | 10 | 11 | 3 | 4 | 5 |
| 6 | 12 | 13 | 1 | 3 | 4 |
| 7 | 14 | 15 | 5 | 2 | 5 |

jj1 = itr[nz] = itr[5] = 3; jj2 = itr[n1] = itr[10] = 4; jj3 = itr[n1 + 1] = itr[11] = 5; 这意味着我们需要使用以下信息：

- tree[1][3][1] = 1211.82
- tree[1][3][2] = -20.4177
- tree[1][3][3] = -3.52863
- tree[1][3][4] = 0.084853
- tree[1][3][5] = 0.00730125
- tree[1][3][6] = 0.0285809

以及 x 值的第四列和第五列（参见表 2.2，例如第一行使用 131 和 34.48 的值），以便我们现在得到估计值：

work[2] = 1211.82 - 20.4177 * 131 - 3.52863 * 34.48
+ 0.084853 * 131^2 + 0.00730125 * 34.48^2
+ 0.0285809 * 131 * 34.48 = 9.3732.

在下一次迭代（层级）中，jj1 = 1，jj2 = 3 和 jj3 = 4，这意味着我们需要使用以下信息：

- tree[1][1][1] = -0.551931
- tree[1][1][2] = -14.9265
- tree[1][1][3] = 0.13005
- tree[1][1][4] = -0.904898
- tree[1][1][5] = -0.00157262
- tree[1][1][6] = 0.202222

以及 x 值的第三列和第四列（参见表 2.2，例如第一行使用 1.5 和 131 的值），以便我们现在得到估计值：

work[3] = -0.551931 - 14.9265 * 1.5 + 0.13005 * 131
- 0.904898 * 1.5^2 - 0.00157262 * 131^2
+ 0.202222 * 1.5 * 131 = 4.8077.

在下一次迭代（层级）中，jj1 = 5，jj2 = 2 和 jj3 = 5，这意味着我们需要使用以下信息：

- tree[1][5][1] = -21.5588
- tree[1][5][2] = -6.5823
- tree[1][5][3] = 1.59529
- tree[1][5][4] = 4.3734
- tree[1][5][5] = 0.00797934
- tree[1][5][6] = -0.591555

以及 x 值的第二列和第五列（参见表 2.2，例如第一行使用 2 和 34.48 的值），以便我们现在得到估计值：

work[4] = -21.5588 - 6.5823 * 2 + 1.59529 * 34.48 + 4.3734 * 2^2/2
+ 0.00797934 * 34.48^2 - 0.591555 * 2 * 34.48 = 6.4686

work[i] = [3.1296 9.3732 4.8077 6.4686]，这是第一层级（或层）神经元的输出。然后我们移动到第二层，并将 i 增加 1，使得 i = 2。

此时，iter 的值减 1，使得 iter = 2。

iter = 2, nz = 2^{iter-1} = 2; n1 = 2^{iter} = 4;
nzz = nz = 2; n11 = n1 = 4.

我们现在进入 j 从 2 到 nzz 的循环，这里只执行一次，因为 nzz = 2。让我们按如下方式计算 jj 和 jj1 的标志值：

| j | nz | n1 | n1+1 | jj | jj1 |
|---|---|---|---|---|---|
| 1 | 2 | 4 | 5 | 1 | 1 |
| 2 | 3 | 6 | 7 | 3 | 2 |

我们正在使用树结构中的索引 jj 和 jj1 计算一组新的估计输出，使用以下信息：

- tree[1][1][1] = -0.551931
- tree[1][1][2] = -14.9265
- tree[1][1][3] = 0.13005
- tree[1][1][4] = -0.904898
- tree[1][1][5] = -0.00157262
- tree[1][1][6] = 0.202222

以及 **_work_[ij]** 的第一个和第二个计算值，以便我们现在得到新的估计值 work[n11+1] = work[4+1] = work[5]：

work[5] = -0.551931 - 14.9265 * 3.1296 + 0.13005 * 9.3732
        - 0.904898 * 3.1296^2 - 0.00157262 * 9.3732^2
        + 0.202222 * 3.1296 * 9.3732 = -49.1160

nz = nz + 1 = 3; n1 = n1 + 2 = 6.

因此我们使用以下信息：

- tree[1][2][1] = -0.842936
- tree[1][2][2] = -10.5842
- tree[1][2][3] = 17.7297
- tree[1][2][4] = 1.97805
- tree[1][2][5] = -1.0362
- tree[1][2][6] = -2.34478

以及 **_work_[ij]** 的第三个和第四个计算值，以便我们现在得到新的估计值 work[n11 + 2] = work[4 + 2] = work[6]：

work[6] = -0.842936 - 10.5842 * 4.8077 + 17.7297 * 6.4686
+ 1.97805 * 4.8077^2 - 1.0362 * 6.4686^2
- 2.34478 * 4.8077 * 6.4686 - 7.5993

我们进一步将 iter 减 1，使得 iter = 1。

iter = 1, nz = 2^iter-1 = 1; n1 = 2^iter = 2;
nzz = nz = 1; n11 = n1 = 2.
work[5] = -0.551931 - 14.9265 * -49.1160 + 0.13005 * (-7.5993)
-0.904898 * (-49.1160)^2 - 0.00157262 * (-7.5993)^2
+0.202222 * (-49.1160) * (-7.5993)

当 iter = 0 时，估计值作为 y = work[3] 返回，否则需要按如下方式更新：

work[j] = work[n11 + j]，其中 j = 1, ..., nzz

迄今为止，我们只考虑了数据集的一行。此过程针对测试数据集的数量进行执行。

##### 函数 2.2 comp

```
function [yy,itr]=comp(zz,itree,tree,iter)
it = iter;
iter(1) = 1; % Initialize
i = 1;
q=0; r=0;
%Step 1: Generate vector 'itr' from 'itree'
while (r == 0) %not equal to [I]
n = 0;
ln = power(2,double(i+1));
n1 = power(2,double(i));
nz = power(2,double(i+1))-1;
j = n1;
while (q == 0) %not equal to [II]
jj = floor(itr(m+1));
```

```
xx = floor(itree(iter,j));
itr(j) = floor(itree(iter,j)/100-10); %reconstruction
iz = floor(itree(iter,j)/100);
itr(j+1) = floor(xx -100*iz - 10); %reconstruction
j = j + 2;
if (j>m) break;
else
l = l + 1;
end
end %while q==0 [II]

if (iter==1) break; end
iter = iter - 1;
l = l + 1;
end %while r=0 [I]
```

%Step 2: Extract coefficients in 'tree' using information in 'itr'

```
iter = it;
nz = (power(2,double(iter-1)));
nzz = nz;
nl = (power(2,double(iter)));
for j=1:nz
    wk=0;
    jj2 = itr(nl);
    jj3 = itr(nl+1);
    wk = tree(1,jj1,1) + tree(1,jj1,2)*zz(jj2) +
    tree(1,jj1,3)*zz(jj3) +
    tree(1,jj1,4)*power(zz(jj2),2) +
    tree(1,jj1,5)*power(zz(jj3),2) +
    tree(1,jj1,6)*zz(jj2)*zz(jj3);
    work(j) = wk;
    nz = nz + 1;
    nl = nl + 2;
end
iter = iter - 1;
if (iter ==0)
    yy = work(1);
    iter = it;
end
i = 2;
q=0;
```

```
```matlab
while (q == 0) %not equal to
nz = (power(2,double(iter-1)));
n1 = (power(2,double(iter)));
nzx = nz;
nl1 = nl;

for j=1:nzz
wk=0;
jj1 = 2*j-1;
jj1 = 2*itr(nz);
jj2 = itr(n1);
jj3 = itr(n1+1);
wk = tree(i,jj1,1) + tree(i,jj1,2)*work(jj1) +
tree(i,jj1,3)*work(jj1+1) +
tree(i,jj1,4)*power(work(jj1),2) +
tree(i,jj1,5)*power(work(jj1+1),2) +
tree(i,jj1,6)*work(jj1)*work(jj1+1);
work(jj1+1) = wk;
nz = nz + 1;
nl = nl + 2;
end

iter = iter - 1;

if (iter==0)

YY = max(work);
iter = it;
break;
end
for j=1:nzz
work(j) = work(n1+j);
end
i = i + 1;
end
```
```

##### 2.2.3. 使用生成的同一棵多项式树计算 Ivakhnenko 多项式的系数

该子程序使用在 gmdh() 中生成的同一棵多项式树，仅使用训练数据集来计算 Ivakhnenko 多项式（Eq. (2.1)）中的系数 a0、ai、aij、ajk、...。使用的方程如下：

```
X = \left(\begin{array}{ c c c c }
1 & \sum x_{ki} & \sum x_{kj} & \sum x_{ki}x_{kj} \\
\sum x_{ki} & \sum x_{ki}^2 & \sum x_{ki}x_{kj} & \sum x_{ki}^2x_{kj} \\
\sum x_{kj} & \sum x_{ki}x_{kj} & \sum x_{kj}^2 & \sum x_{ki}x_{kj}^2 \\
\sum x_{ki}x_{kj} & \sum x_{ki}^2x_{kj} & \sum x_{ki}^2x_{kj} & \sum x_{ki}^3x_{kj} \\
\sum x_{ki}^2 & \sum x_{ki}^3 & \sum x_{ki}^2x_{kj} & \sum x_{ki}^3x_{kj} \\
\sum x_{kj}^2 & \sum x_{ki}x_{kj}^2 & \sum x_{kj}^3 & \sum x_{ki}x_{kj}^3 \\
\sum x_{ki}^2 & \sum x_{kj}^2 & \vdots & \vdots \\
\sum x_{ki}^3 & \sum x_{ki}x_{kj}^2 & \vdots & \vdots \\
\sum x_{ki}^2x_{kj} & \sum x_{kj}^3 & \vdots & \vdots \\
\sum x_{ki}x_{kj}^2 & \sum x_{ki}x_{kj}^3 & \vdots & \vdots \\
\sum x_{ki}^4 & \sum x_{ki}^2x_{kj}^2 & \vdots & \vdots \\
\sum x_{ki}^2x_{kj}^2 & \sum x_{kj}^4 & \vdots & \vdots
\end{array}\right),
(2.19)
```

```
Y = \left[\sum y_k \quad \sum x_{ki}y_k \quad \sum x_{kj}y_k \quad \sum x_{ki}^2y_k \right.
\left.\sum x_{kj}^2y_k \quad \sum x_{ki}x_{kj}y_k \right].
(2.20)
```

用于估计权重的正则化最小二乘（RLS）拟合方法给出如下

```
a = (X^T X + \alpha I)^{-1} X^T Y,
(2.21)
```

其中 **a** 是系数向量。有许多可用的方法，例如高斯方法等，可以使用其中任何一种。






##### 2.2.4 主程序

主程序列于函数 2.3 main 中。调用的主要函数为：

```
function [itree,tree,iter] = gmdh(n,m,nt,pii,niter,x,y,foutl) //main function for computing the tree of quadratic polynomials
function [yy,itr]=comp(zz,tree,tree,iter) // for evaluating the Ivakhnenko polynomials and coefficients
```

调用的辅助函数为：

```
function conv(mm,iter,nt,x,y,foutl) // for checking convergence
function st = stat(nc,ywork,xwork) // for statistics
function [ir,d] = sorting(d,1,index) // for sorting statistics
function MeasuredPredicted(Y,Ym,string)// for plotting
function ModelResults(Y,Ym,string) //plots results for series y and y_model
```

##### 函数 2.3 main

```
% Onubolu, G. C.
% GROUP METHOD FOR DATA HANDLING (GMDH): Analysis Applying MATLAB %

% GROUP METHOD FOR DATA HANDLING (GMDH): Analysis Applying MATLAB Toolbox
Version 1.0

% MATLAB's power applied to GMDH
% Commenced: July 24, 2006
% Fully debugged: December 13, 2008

clear all;
close all;

'GMDH' % Display label.
Group Method for Data Handling

global iter;

percent=75; %percentage of total for training, nt: 75% is good
niter=0;
nprnt=1;
pii=0.0;

%data: last column is Y (the response) remaining columns are covariates, X
file.name='input.txt';
aa = load(file.name);
[len, wid] = size(aa);
n = len; % # of data points
m = wid - 1; % # of columns for X
nt = floor((percent/100)*n);
% Program for GMDH algorithm
X = aa(:, 1:m); %copy from 1st to last but one columns of original data into X
y(:,1) = aa(:, wid); %copy from last column of original data into Y
%
%Make a copy of array x(i,j) to ev(i,j), vector y(i) to ysave(i)
for i = 1:n
    ysave(i) = y(i); %save y
    for j = 1:m
        ev(i,j) = x(i,j); %save x
    end
end

%open files
fout1 = fopen('gmdh.txt', 'w+');
fout2 = fopen('observed.txt', 'w+');
fout3 = fopen('estimate.txt', 'w+');

%compute a tree of quadratic polynomials
[itree,tree,iter] = gmdh(n,m,nt,pii,niter,x,y,fout1); %itree,tree,iter
fprintf(fout1, '\n\n # Observed Estimate Diff PercDiffError\n');
fprintf(fout1, '\n===============================================================\n');

for i = 1:nt %===============================//
    for j = 1:m
        zz(j) = ev(i,j); %Read each row of X for processing
    end
    %call subroutine to evaluate the Ivakhnenko polynomial
    [yy,iter] = comp(zz, itree, tree, iter);
    er = abs(ysave(i) - yy); %yy is from comp(zz) and is global
    if (ysave(i) ~= 0 && i > nt)
        perer = abs(100.*er/ysave(i)); %save only testing data
        error(i,1) = power(er,2); error(i,2) = perer; %errors
        %save output in files
        out(i) = yy; % save in array
        diff(i) = er; %save in array
        percent_diff(i) = perer; %save in array
    end

    fprintf(fout1, '\n %8.3f %8.3f %8.3f %8.3f', ysave(i), yy, er, perer);
    fprintf(fout2, '%8.3f\n', ysave(i));
    fprintf(fout3, '%8.3f\n', yy);
end %if
end % for
fprintf(fout1, '\n Testing MSE error =%8.3f\n', mean(error(:,1)));
fprintf(fout1, '\n Testing PDiff error =%8.3f\n', mean(error(:,2)));
%end

% The Ivakhnenko polynomial is printed only if it is a simple quadratic
if (iter == 1)
    fprintf(fout1, '\n Ivakhnenko polynomial\n');
    fprintf(fout1, '\n y = a + bu + cv + duv + eu^2 + fv^2\n ');
    fprintf(fout1, '\n W1 = s = tree(1,1,1), b = tree(1,1,2), c = tree(1,1,3), d = tree(1,1,4), e = tree(1,1,5), f = tree(1,1,6)\n');
    fprintf(fout1, '\n u = x(itr(2)), v = x(itr(3))\n');
    %end
end

%Close files
fclose(fout1);
fclose(fout2);
fclose(fout3);

%print on screen
disp(' # Observed Estimate Diff PercDiffError');
disp(' ------------------------------------------------');
for i = 1:n
    XX = sprintf('%d %8.3f %8.3f %8.3f %8.3f', i, ysave(i), out(i), diff(i), percent_diff(i));
    disp(XX)
end
end

YY1 = sprintf('\n Testing MSE error =%8.3f\n', mean(error(:,1)));
YY2 = sprintf('\n Testing PDiff error =%8.3f\n', mean(error(:,2)));
disp(YY1)
disp(YY2)
% The Ivakhnenko polynomial is printed only if it is a simple quadratic
disp(' Ivakhnenko polynomial ');
disp(' W1 = s = tree(1,1,1), b = tree(1,1,2), c = tree(1,1,3), d = tree(1,1,4), e = tree(1,1,5), f = tree(1,1,6)');
W2 = sprintf('\n u = x(itr(2)), v = x(itr(3))');
disp(W1)
disp(W2)
```

% 绘制观测值和估计值的图表
Plot_Observed_EstimatedValues;
% 程序结束

#### 2.3 案例研究

##### 2.3.1 案例研究 1

此问题摘自 Farlow 的著作：《用于简化 GMDH 模型的 SAS 程序》：Michael H. Prager，第 291-315 页。共有 26 个数据点，包含五个输入变量（未描述）和一个输出变量，如表 2.1 所示。

### 输入

- 自变量数量 = 5
- 数据点数量 = 26
- GMDH 在停止前执行的层数 = 1
- 每次迭代变量数量的分数增加 = 0.2

### 输出

由于有五个输入，两两变量组合的对数为 \(\binom{m}{2} = m(m-1)/2 = 5(5-1)/2 = 10\) 对。因此，数组 \(d\) 中有 10 个目标函数（外部准则值），按非递减顺序排列。理解如何解释 GMDH 算法的输出非常重要，这些输出列为 GMDH _输出信息_。在本示例中，我们使用了总数据集的 70% 进行训练。

从第一次迭代（层级）开始，有五个输入参数，因此根据关系式 \(p = m(m-1)/2\)（其中 \(m = 5\)），我们有 p = 10 对输入。我们可以列出这些对如下：\((x_{i,1}, x_{i,2})\)、\((x_{i,1}, x_{i,3})\)、\((x_{i,1}, x_{i,4})\)、\((x_{i,1}, x_{i,5})\)、\((x_{i,2}, x_{i,3})\)、\((x_{i,2}, x_{i,4})\)、\((x_{i,2}, x_{i,5})\)、\((x_{i,3}, x_{i,4})\)、\((x_{i,3}, x_{i,5})\) 和 \((x_{i,4}, x_{i,5})\)，其中 \(i \in [n_u + 1, n]\) 表示检验数据集。检验误差的最小值为 \(EPI = 0.006\)，而下一个值为 0.007。这些值分别对应 GMDH 网络第一层中的神经元 2 和 8。这表明神经元 2 是最佳的

### 表 2.1. 五输入单输出问题（摘自 Farlow 的著作）。

| # | x1 | x2 | x3 | x4 | x5 | y |
|---|---|---|---|---|---|---|
| 1 | 1.4324 | 21.482 | 1.3957 | 1.4309 | 23.5353 | 22.185 |
| 2 | 0.3434 | 21.6878 | -0.0306 | -4.7577 | 22.1819 | 15.2626 |
| 3 | 0.2527 | 22.2133 | 1.8564 | -4.0028 | 24.1853 | 15.1236 |
| 4 | -1.0725 | 22.8959 | -0.9865 | -1.006 | 23.6404 | 16.1317 |
| 5 | -0.6404 | 23.0648 | -1.9811 | -0.535 | 21.2181 | 15.0551 |
| 6 | -1.0965 | 23.3373 | 0.8944 | 2.819 | 23.4471 | 18.493 |
| 7 | 1.0645 | 24.8361 | -1.4909 | 3.495 | 22.1102 | 15.4711 |
| 8 | 0.6644 | 26.582 | -1.0806 | 0.7533 | 25.8578 | 15.4483 |
| 9 | -0.6407 | 26.9486 | -0.6113 | -7.0433 | 25.5455 | 15.0973 |
| 10 | 0.648 | 27.2197 | 0.4729 | -0.511 | 28.3249 | 16.2165 |
| 11 | -0.8836 | 27.7938 | -1.0194 | 2.3419 | 25.581 | 15.656 |
| 12 | 0.7592 | 28.8897 | 1.83 | -4.83 | 31.906 | 17.2672 |
| 13 | 1.2589 | 29.3235 | 0.6369 | -4.5846 | 27.9323 | 19.076 |
| 14 | -0.2705 | 30.1815 | 0.1823 | -1.4904 | 29.8858 | 15.1402 |
| 15 | -1.0699 | 30.4115 | -1.3615 | 0.1228 | 29.6108 | 15.7351 |
| 16 | -0.6103 | 30.9182 | -0.279 | -5.1598 | 31.744 | 15.6332 |
| 17 | -0.054 | 31.2739 | 1.4213 | -1.8428 | 33.0698 | 15.0727 |
| 18 | -0.0472 | 31.7831 | -0.3899 | 0.0973 | 30.9779 | 14.9354 |
| 19 | 0.2489 | 23.8578 | -1.4783 | 0.0080 | 22.4089 | 15.0456 |
| 20 | 0.0113 | 24.4009 | -0.8482 | 1.0198 | 23.7643 | 15.1338 |
| 21 | -1.2599 | 25.3547 | 1.9878 | 1.4693 | 26.5690 | 21.4214 |
| 22 | -0.9801 | 25.8602 | 1.4458 | 1.2403 | 25.5077 | 18.1862 |
| 23 | 0.8444 | 26.0204 | 1.0789 | 2.3604 | 27.3899 | 17.2739 |
| 24 | 0.9876 | 28.3329 | 1.5969 | -2.4026 | 30.8196 | 18.4304 |
| 25 | -1.1676 | 28.9977 | 0.5527 | -4.3260 | 30.2551 | 18.6360 |
| 26 | -0.6454 | 32.2099 | -0.2656 | -2.0461 | 31.0517 | 15.7772 |

因为它具有最小的 EPI 值 0.006，其次是神经元 8。这意味着在第一层中，神经元 2 连接到 (x1, x2, x4)，而神经元 8 连接到 (x1, x3, x4)。神经元 2 的六个系数给定在 tree[1][1][i] 中，而神经元 8 的系数给定在 tree[1][2][i] 中，对应于用于 Ivakhnenko 多项式的六个系数，其中 i = 1, ..., 6。我们接受对应于神经元 2、8、3、9 和 4 的 50% 最佳解以进入下一层级或迭代。

在 GMDH 网络的第二次迭代（层级）中，检验误差的最小值为 EPI = 0.002。该值对应神经元 1 或 8。这表明神经元 1 或 8 是最佳的。最佳



神经元的顺序为 1、8、5、10 和 3，总体最佳神经元为 1 或 8，因为存在计数。该总体最佳神经元必须连接到第一个（前一）级的神经元 2 和 3。六个系数给定在 \(tree[2][1][i]\) 中，对应于用于 Ivakhnenko 多项式的六个系数。因此，可以看出，使用编码在 \(d[k]; k = 1, ..., p = m(m-1)/2, tree[j][i][k]; j = 1, ..., level; i = 1, ..., m; k = 1, ..., 6\) 中的信息，可以从一级（层）到一级生长 GMDH 网络，包括所有节点连接，并获得将最优输出神经元与中间神经元连接和输入变量相关联的模型。网络信息可以总结为：

\((x_{i,1}, x_{i,3}) \leftarrow 2 (u_{i,2}, u_{i,8}) \leftarrow 1\)
\((x_{i,3}, x_{i,4}) \leftarrow 8 (u_{i,2}, u_{i,3}) \leftarrow 8\)
\((x_{i,1}, x_{i,4}) \leftarrow 3 (u_{i,2}, u_{i,9}) \leftarrow 5\)
\((x_{i,3}, x_{i,5}) \leftarrow 9 (u_{i,2}, u_{i,4}) \leftarrow 10\)
\((x_{i,1}, x_{i,5}) \leftarrow 4 (u_{i,8}, u_{i,3}) \leftarrow 3\)

因此，定义检查数据集模型的方程如下：

\(u = 14.8015 + 0.270268x_1 + 0.647376x_2 + 2.45283x_1^2 - 0.172079x_2^2 + 0.258625x_1x_2,\)
\(v = 16.2969 + 1.16017x_3 + 0.345908x_4 + 0.245674x_3^2 + 0.0378316x_4^2 + 0.240052x_3x_4,\)
\(y = 59.2604 - 1.45536u - 4.55512v + 0.0707519u^2 + 0.144948v^2 - 0.0103056uv.\)

我们可以使用以下脚本验证该模型是否正确（值与表 2.2 中的值一致）：

```
a1 = 59.2604; b1 = -1.45536; c1 = -4.55512; d1 = 0.0707519; e1 = 0.144948; f1 = -0.0103056;
a2 = 14.801535; b2 = 0.270268; c2 = 0.647376; d2 = 2.452825; e2 = -0.172079; f2 = 0.258625;
a3 = 16.2969; b3 = 1.16017; c3 = 0.345908; d3 = 0.245674; e3 = 0.0378316; f3 = 0.240052; c = 0;
```

## 表 2.2. 检查点的观测值、估计值和误差值。

| # | 观测值 | 估计值 | 差值 | 百分比误差 |
|---|---|---|---|---|
| 19 | 15.046 | 14.832 | 0.213 | 1.417 |
| 20 | 15.134 | 14.571 | 0.563 | 3.717 |
| 21 | 21.421 | 20.404 | 1.017 | 4.748 |
| 22 | 18.186 | 17.868 | 0.318 | 1.751 |
| 23 | 17.274 | 17.524 | 0.251 | 1.450 |
| 24 | 18.430 | 17.871 | 0.559 | 3.033 |
| 25 | 18.636 | 17.154 | 1.482 | 7.952 |
| 26 | 15.777 | 15.399 | 0.378 | 2.396 |

第一次迭代后，检查误差减小而决定系数增加；最终值分别为 0.002 和 0.975。GMDH 算法在 2 代后收敛。表 2.2 显示观测值、估计值和误差值。图 2.2 显示测量测试数据与估计测试数据之间的绝对差值，而图 2.3 显示测量测试数据与估计测试数据之间的百分比差值。

## GMDH 输出信息：

- d[2] = 0.006
- d[8] = 0.007
- d[3] = 0.008
- d[9] = 0.008
- d[4] = 0.008
- d[5] = 0.009

```
for i=nt+1:n
c=c+1;
u=a2 + b2*x(i,1) + c2*x(i,3) + d2*x(i,1)*x(i,1) + e2*x(i,3)*x(i,3) + f2*x(i,1)*x(i,3);
v=a3 + b3*x(i,3) + c3*x(i,4) + d3*x(i,3)*x(i,3) + e3*x(i,4)*x(i,4) + f3*x(i,3)*x(i,4);
yc(c)=a1 + b1*u + c1*v + d1*u*u + e1*v*v + f1*u*v;
end
```

## 模型估计 I - GMDH 观测值 vs 估计值

![](img/daa8dcd2f00ff4b3696b74df18c75074_79_0.png)

## 绝对估计误差

![](img/daa8dcd2f00ff4b3696b74df18c75074_79_1.png)

图 2.2. 测量测试数据与估计测试数据之间的绝对差值（Farlow 著作）。

## 模型估计 II - GMDH 观测值 vs 估计值

![](img/daa8dcd2f00ff4b3696b74df18c75074_79_2.png)

## 百分比估计误差

![](img/daa8dcd2f00ff4b3696b74df18c75074_79_3.png)

图 2.3. 测量测试数据与估计测试数据之间的百分比差值（Farlow 著作）。

```
d[1] = 0.011
d[7] = 0.015
d[10] = 0.017
d[6] = 0.021
itree[1][1] = 1112
tree[1][1][1] = 14.8015
tree[1][1][2] = 0.270268
tree[1][1][3] = 0.647376
tree[1][1][4] = 2.45283
tree[1][1][5] = -0.172079
tree[1][1][6] = 0.258625
itree[1][2] = 1113
tree[1][2][1] = 16.2969
tree[1][2][2] = 1.16017
tree[1][2][3] = 0.345908
tree[1][2][4] = 0.245674
tree[1][2][5] = 0.0378316
tree[1][2][6] = 0.240052
itree[1][3] = 1114
tree[1][3][1] = 14.5459
tree[1][3][2] = 0.529278
tree[1][3][3] = -0.118524
tree[1][3][4] = 2.60376
tree[1][3][5] = -0.015543
tree[1][3][6] = -0.0899773
itree[1][4] = 1115
tree[1][4][1] = 5.34507
tree[1][4][2] = 1.89072
tree[1][4][3] = 0.989005
tree[1][4][4] = 0.00540389
tree[1][4][5] = -0.0211966
tree[1][4][6] = -0.0384795
itree[1][5] = 1213
tree[1][5][1] = 17.3266
tree[1][5][2] = -2.23833
tree[1][5][3] = -0.279194
tree[1][5][4] = 2.6447
tree[1][5][5] = 0.0064092
tree[1][5][6] = 0.109679
Level number = 1
No. variables saved = 5
rmin [minimum checking set error] value = 0.006
sum = 0.912

d[1] = 0.002
d[8] = 0.002
d[5] = 0.003
d[10] = 0.003
d[3] = 0.003
d[7] = 0.004
d[4] = 0.005
d[2] = 0.006
d[6] = 0.011
d[9] = 0.013

itree[2][1] = 1112
tree[2][1][1] = 59.2604
tree[2][1][2] = -1.45536
tree[2][1][3] = -4.55512
tree[2][1][4] = 0.0707519
tree[2][1][5] = 0.144948
tree[2][1][6] = -0.0103056
itree[2][2] = 1113
tree[2][2][1] = 92.697
tree[2][2][2] = -3.94332
tree[2][2][3] = -6.75897
tree[2][2][4] = -0.12214
tree[2][2][5] = -0.038118
tree[2][2][6] = 0.52933
itree[2][3] = 1114
tree[2][3][1] = 38.5469
tree[2][3][2] = -1.48666
tree[2][3][3] = -2.42114
tree[2][3][4] = 0.0116821
tree[2][3][5] = 0.0476717
tree[2][3][6] = 0.0958784
itree[2][4] = 1115
tree[2][4][1] = 98.336
tree[2][4][2] = -7.42368
tree[2][4][3] = -3.96332
tree[2][4][4] = 0.0452571
tree[2][4][5] = -0.0631488
tree[2][4][6] = 0.407283
itree[2][5] = 1213
tree[2][5][1] = 68.3656
tree[2][5][2] = -3.79777
tree[2][5][3] = -3.67638
tree[2][5][4] = -0.103583
tree[2][5][5] = -0.121068
tree[2][5][6] = 0.486902
```

级别编号 = 2
保存的变量数量 = 5
rmin [最小检查集误差] 值 = 0.002
sum = 0.977
GMDH 在 2 代后收敛
多重相关性（在训练集上求和）= 0.977

##### 2.3.2. 案例研究 2

此问题取自作者关于刀具磨损的工作。共有 50 个数据点，包含六个输入变量和一个输出变量，如表 2.3 所示。输入变量的描述如下：x1 = 速度 (m/min)；x2 = 刀具牙数 (Z)；x3 = 切削深度，DOC (mm)；x4 = 材料硬度，BHN；x5 = 刀具/工件界面温度 (C)；x6 = 芯片厚度 (mm)；y = 刀具磨损 (µm)。在本示例中，我们使用了总数据集的 75% 进行训练。

## 表 2.3. 六输入单输出刀具磨损问题（实验结果）。

| # | x1 | x2 | x3 | x4 | x5 | x6 | y |
|---|---|---|---|---|---|---|---|
| 1 | 10 | 2 | 1.5 | 131 | 34.48 | 0.324 | 3.2 |
| 2 | 10 | 2 | 2 | 131 | 40.12 | 0.38 | 5.4 |
| 3 | 10 | 2 | 2.5 | 131 | 37.08 | 0.57 | 9.2 |
| 4 | 10 | 2 | 3 | 131 | 37.04 | 0.586 | 17.6 |
| 5 | 10 | 2 | 3.5 | 131 | 39.24 | 0.796 | 18.6 |
| 6 | 10 | 2 | 1.5 | 100 | 40.08 | 0.001104 | 1.4 |
| 7 | 10 | 2 | 2 | 100 | 38.68 | 0.001198 | 2.6 |
| 8 | 10 | 4 | 2.5 | 100 | 39.88 | 0.000544 | 0.6 |
| 9 | 10 | 4 | 3 | 100 | 48.08 | 0.000762 | 2.2 |
| 10 | 10 | 4 | 3.5 | 100 | 49.4 | 0.001156 | 3.8 |
| 11 | 13 | 2 | 1.5 | 131 | 37.21 | 0.258 | 4.4 |
| 12 | 13 | 2 | 2 | 131 | 44.2 | 0.268 | 14.2 |
| 13 | 13 | 2 | 2.5 | 131 | 35.8 | 0.282 | 14.4 |
| 14 | 13 | 2 | 3 | 131 | 39.04 | 0.372 | 14.6 |
| 15 | 13 | 2 | 3.5 | 131 | 35.88 | 0.41 | 15 |
| 16 | 13 | 2 | 1.5 | 100 | 36.6 | 0.000926 | 2.8 |
| 17 | 13 | 2 | 2 | 100 | 35.64 | 0.00083 | 3.4 |
| 18 | 13 | 4 | 2.5 | 100 | 48.84 | 0.000328 | 3.8 |
| 19 | 13 | 4 | 3 | 100 | 43.92 | 0.000518 | 4.4 |
| 20 | 13 | 4 | 3.5 | 100 | 37.84 | 0.0007758 | 5.2 |
| 21 | 19 | 2 | 1.5 | 131 | 35.02 | 0.214 | 4.6 |
| 22 | 19 | 2 | 2 | 131 | 37.84 | 0.25 | 11.4 |
| 23 | 19 | 2 | 2.5 | 131 | 40.96 | 0.256 | 14.8 |
| 24 | 19 | 2 | 3 | 131 | 42.88 | 0.33 | 18 |
| 25 | 19 | 2 | 3.5 | 131 | 35.02 | 0.404 | 18.88 |
| 26 | 19 | 2 | 1.5 | 100 | 34.4 | 0.00076 | 3.6 |
| 27 | 19 | 2 | 2 | 100 | 35.68 | 0.000634 | 4 |
| 28 | 19 | 4 | 2.5 | 100 | 62.96 | 0.000284 | 4.4 |
| 29 | 19 | 4 | 3 | 100 | 56.28 | 0.000428 | 5.6 |
| 30 | 19 | 4 | 3.5 | 100 | 36.12 | 0.000634 | 6.2 |
| 31 | 27 | 2 | 1.5 | 131 | 37.36 | 0.142 | 5 |
| 32 | 27 | 2 | 2 | 131 | 38.68 | 0.162 | 6.4 |
| 33 | 27 | 2 | 2.5 | 131 | 38.28 | 0.194 | 12.4 |
| 34 | 27 | 2 | 3 | 131 | 37.8 | 0.232 | 18.4 |
| 35 | 27 | 2 | 3.5 | 131 | 42.16 | 0.24 | 19.6 |
| 36 | 27 | 2 | 1.5 | 100 | 34.88 | 0.000638 | 4.2 |
| 37 | 27 | 2 | 2 | 100 | 35.36 | 0.000428 | 6 |
| 38 | 27 | 4 | 2.5 | 100 | 38 | 0.00017 | 5 |
| 39 | 27 | 4 | 3 | 100 | 73.32 | 0.000334 | 6.4 |
| 40 | 27 | 4 | 3.5 | 100 | 69.58 | 0.000518 | 7.4 |





表 2.3.（续）

| # | x1 | x2 | x3 | x4 | x5 | x6 | y |
|---|---|---|---|---|---|---|---|
| 41 | 36 | 2 | 1.5 | 131 | 39.8 | 0.022 | 12 |
| 42 | 36 | 2 | 2 | 131 | 38 | 0.076 | 17.2 |
| 43 | 36 | 2 | 2.5 | 131 | 37.6 | 0.116 | 19.2 |
| 44 | 36 | 2 | 3 | 131 | 42.32 | 0.146 | 20.8 |
| 45 | 36 | 2 | 3.5 | 131 | 37.92 | 0.172 | 25.2 |
| 46 | 36 | 2 | 1.5 | 100 | 32.16 | 0.00025 | 7.8 |
| 47 | 36 | 2 | 2 | 100 | 39.12 | 0.000238 | 12 |
| 48 | 36 | 4 | 2.5 | 100 | 38.08 | 0.00006 | 5.8 |
| 49 | 36 | 4 | 3 | 100 | 42.44 | 0.000148 | 8.4 |
| 50 | 36 | 4 | 3.5 | 100 | 43.56 | 0.005514 | 9.2 |

## 输出

由于有六个输入，\(\binom{m}{2} = m(m-1)/2 = 6(6-1)/2 = 15\) 对两两变量组合。因此，向量 d 中有 15 个按非递减顺序排列的客观函数（外部准则值）。在本示例中，我们使用了总数据集的 75% 进行训练。理解如何解释 GMDH 算法的输出（列为 GMDH 输出信息）非常重要。

从第一次迭代（层级）开始，有六个输入参数，因此根据关系式 p = m(m – 1)/2（其中 m = 6）得到 p = 15 对输入。我们可以列出这些对如下：(x1,1, x2,1), (x1,1, x3,1), (x1,1, x4,1), (x1,1, x5,1), (x1,1, x6,1), (x2,1, x3,1), (x2,1, x4,1), (x2,1, x5,1), (x2,1, x6,1), (x3,1, x4,1), (x3,1, x5,1), (x3,1, x6,1), (x4,1, x5,1), (x4,1, x6,1) 和 (x5,1, x6,1)，其中 i ∈ [nt + 1, n] 表示检验数据集。检验误差的最小值由 EPI = 0.157 给出，而下一个值为 0.160。这些值分别对应 GMDH 网络第一层中的神经元 10 和 6。这表明神经元 10 是最佳的，因为它具有最小的 EPI 值 0.157，其次是神经元 6。这意味着在第一层中，神经元 10 连接到 (x1,3, x4,1)，而神经元 6 分别连接到 (x1,2, x1,3)。神经元 10 的六个系数给定在 tree[1][1][i] 中，而神经元 6 的系数给定在 tree[1][2][i] 中，对应于用于 Ivakhnenko 多项式的六个系数，其中 i = 1, ..., 6。我们接受对应于神经元 10、6、13、7、8 和 12 的 50% 最佳解，以进入下一层级或迭代。

在 GMDH 网络的第二次迭代（层级）中，检验误差的最小值为 EPI = 0.151。该值对应于神经元 6。这表明神经元 6 是最佳的。最佳神经元的顺序为 6、4、1、7、2 和 3，总体最佳神经元为 6。该总体最佳神经元必须连接到第一（前一）层级的神经元 10 和 6。六个系数给定在 tree[2][1][i] 中，对应于用于 Ivakhnenko 多项式的六个系数。因此，可以看出，使用编码在 d[k]；k = 1, ..., p；m(n - 1)/2，tree[l][j][i]；l = 1, ..., level；j = 1, ..., m；i = 1, ..., 6 中的信息，可以从一层（层）到下一层生长 GMDH 网络的所有节点连接，并获得将最优输出神经元与中间神经元连接及输入变量相关联的模型。网络信息可总结如下：

- (x_{i,3}, x_{i,4}) ← 10 (u_{i,10}, u_{i,6}) ← 6
- (x_{i,2}, x_{i,3}) ← 6 (u_{i,10}, u_{i,13}) ← 4
- (x_{i,4}, x_{i,5}) ← 13 (u_{i,4}, u_{i,7}) ← 1
- (x_{i,2}, x_{i,4}) ← 7 (u_{i,10}, u_{i,8}) ← 7
- (x_{i,2}, x_{i,5}) ← 8 (u_{i,10}, u_{i,12}) ← 2
- (x_{i,3}, x_{i,6}) ← 12 (u_{i,6}, u_{i,12}) ← 3

因此，定义检验数据集模型的方程如下：

```
u = -0.551931 - 14.9265x_3 + 0.13005x_4 - 0.904898x_3^2 - 0.0015726x_2^4 + 0.20222x_2x_4
v = -0.842936 - 10.5842x_2 + 17.7297x_3 + 1.97805x_2^2 - 1.03626x_3^3 - 2.34478x_2x_3
y = 1.09213 + 0.315835u + 0.106076v + 0.00475923u^2 + 0.00281245v^2 + 0.035183uv
```

我们可以验证该模型是否正确（数值与表 2.2 中的值一致），使用以下脚本：

```
a1 = -0.551931; b1 = -14.9265; c1 = 0.13005; d1 = -0.904898;
e1 = -0.00157262; f1 = 0.202222;
a2 = -0.842936; b2 = -10.5842; c2 = 17.7297; d2 = 1.97805; e2 = -1.0362; f2 = -2.34478;
a3 = 1.09213; b3 = 0.315835; c3 = 0.106076; d3 = 0.00475923; e3 = 0.00281245; f3 = 0.035183;
c=0;
for i = nt+1:n
c=c+1;
u=a1 + b1*x(i,3) + c1*x(i,4) + d1*x(i,3)*x(i,3) + e1*x(i,4)*x(i,4) + f1*x(i,3)*x(i,4);
v=a2 + b2*x(i,2) + c2*x(i,3) + d2*x(i,2)*x(i,2) + e2*x(i,3)*x(i,3) + f2*x(i,2)*x(i,3);
yc(e)=a3 + b3*u + c3*v + d3*u*u + e3*v*v + f3*u*v;
end
```

第一次迭代后，检验误差降低而决定系数增加；最终值分别为 0.151 和 0.903。GMDH 算法在两代后收敛。表 2.2 显示观测值、估计值和误差值。图 2.2 显示测量与估计测试数据之间的绝对差值，而图 2.3 显示测量与估计测试数据之间的百分比差值（另见图 2.4 和 2.5、表 2.4）。

- d[10] = 0.157
- d[6] = 0.160
- d[13] = 0.187
- d[7] = 0.196
- d[8] = 0.206
- d[12] = 0.265
- d[2] = 0.330
- d[15] = 0.351
- d[9] = 0.377
- d[14] = 0.392
- d[11] = 0.393
- d[3] = 0.443

![](img/daa8dcd2f00ff4b3696b74df18c75074_87_0.png)

![](img/daa8dcd2f00ff4b3696b74df18c75074_87_1.png)

### 图 2.4. 测量与估计测试数据之间的绝对差值（作者作品）。

![](img/daa8dcd2f00ff4b3696b74df18c75074_87_2.png)

![](img/daa8dcd2f00ff4b3696b74df18c75074_87_3.png)

### 图 2.5. 测量与估计测试数据之间的百分比差值（作者作品）。

### 表 2.4. 检验点的观测值、估计值和误差值。

| # | 观测值 | 估计值 | 差值 | 百分比误差 |
|---|---|---|---|---|
| 38 | 5.000 | 4.313 | 0.687 | 13.737 |
| 39 | 6.400 | 8.457 | 2.057 | 32.143 |
| 40 | 7.400 | 7.076 | 0.324 | 4.379 |
| 41 | 12.000 | 11.814 | 0.186 | 1.546 |
| 42 | 17.200 | 9.955 | 7.245 | 42.121 |
| 43 | 19.200 | 12.415 | 6.785 | 35.336 |
| 44 | 20.800 | 18.072 | 2.728 | 13.117 |
| 45 | 25.200 | 18.424 | 6.776 | 26.887 |
| 46 | 7.800 | 4.279 | 3.521 | 45.146 |
| 47 | 12.000 | 11.106 | 0.894 | 7.450 |
| 48 | 5.800 | 4.300 | 1.500 | 25.862 |
| 49 | 8.400 | 4.434 | 3.966 | 47.218 |
| 50 | 9.200 | 4.187 | 5.013 | 54.485 |

```
d[1] = 0.448
d[4] = 0.540
d[5] = 1.063
itree[1][1] = 1314
tree[1][1][1] = -37.7575
tree[1][1][2] = -14.9265
tree[1][1][3] = 0.786117
tree[1][1][4] = -0.904898
tree[1][1][5] = -0.00441274
tree[1][1][6] = 0.202222
itree[1][2] = 1213
tree[1][2][1] = -216.135
tree[1][2][2] = 150.885
tree[1][2][3] = 17.7297
tree[1][2][4] = -24.9335
tree[1][2][5] = -1.0362
tree[1][2][6] = -2.34478
itree[1][3] = 1415
tree[1][3][1] = 1042.03
tree[1][3][2] = -17.4237
tree[1][3][3] = -3.52863
tree[1][3][4] = 0.0718921
tree[1][3][5] = 0.00730125
tree[1][3][6] = 0.0285809
itree[1][4] = 1214
tree[1][4][1] = -5.593357
tree[1][4][2] = -3.05544
tree[1][4][3] = 0.00798075
tree[1][4][4] = 0.462909
tree[1][4][5] = 0.00114766
tree[1][4][6] = 0.005330904
itree[1][5] = 1215
tree[1][5][1] = -76.155
tree[1][5][2] = 34.3648
tree[1][5][3] = 1.59529
tree[1][5][4] = -2.45112
tree[1][5][5] = 0.00797934
tree[1][5][6] = -0.5915555
itree[1][6] = 1316
tree[1][6][1] = -5.767677
tree[1][6][2] = 7.56775
tree[1][6][3] = -4.87076
tree[1][6][4] = -1.35347
tree[1][6][5] = -67.1268
tree[1][6][6] = 21.3114
```

层级编号 = 1
保存的变量数 = 6
rmin [最小检验集误差] 值 = 0.157
sum = 0.892

- d[6] = 0.151
- d[4] = 0.156
- d[1] = 0.156
- d[7] = 0.156
- d[2] = 0.158
- d[3] = 0.159
- d[8] = 0.159
- d[10] = 0.184
- d[13] = 0.188
- d[11] = 0.191
- d[9] = 0.205
- d[15] = 0.248
- d[12] = 0.261
- d[14] = 0.264
- d[5] = 0.557

```
itree[2][1] = 1213
tree[2][1][1] = 1.09213
tree[2][1][2] = 0.315835
tree[2][1][3] = 0.106076
tree[2][1][4] = 0.00475923
tree[2][1][5] = 0.00281245
tree[2][1][6] = 0.035183
itree[2][2] = 1115
tree[2][2][1] = 1.62794
tree[2][2][2] = 0.85725
tree[2][2][3] = -0.428741
tree[2][2][4] = -0.00122192
tree[2][2][5] = 0.0273732
tree[2][2][6] = 0.0131112
itree[2][3] = 1112
tree[2][3][1] = -0.314391
tree[2][3][2] = -0.0329745
tree[2][3][3] = 1.17614
tree[2][3][4] = 0.00220945
tree[2][3][5] = -0.137765
tree[2][3][6] = 0.127179
itree[2][4] = 1214
tree[2][4][1] = -5.94933
tree[2][4][2] = 0.17928
tree[2][4][3] = 2.739
tree[2][4][4] = -0.0183785
tree[2][4][5] = -0.18153
```





tree[2][4][6] = 0.0916022
itree[2][5] = 1113
tree[2][5][1] = 2.23792
tree[2][5][2] = 0.844499
tree[2][5][3] = -0.638497
tree[2][5][4] = 0.00155366
tree[2][5][5] = 0.0411527
tree[2][5][6] = 0.00591047
itree[2][6] = 1114
tree[2][6][1] = 4.94246
tree[2][6][2] = 0.615199
tree[2][6][3] = -1.34742
tree[2][6][4] = -0.0220728
tree[2][6][5] = 0.0595322
tree[2][6][6] = 0.0743392
Level number = 2
No. variables saved = 6
rmin [minimum checking set error] value = 0.151
sum = 0.903
d[1] = 0.154
d[8] = 0.154
d[5] = 0.154
d[2] = 0.155
d[4] = 0.155
d[3] = 0.155
d[11] = 0.156
d[10] = 0.156
d[14] = 0.156
d[12] = 0.156
d[13] = 0.159
d[15] = 0.162
d[6] = 0.163
d[7] = 0.165
d[9] = 0.166

itree[3][1] = 1112
tree[3][1][1] = 0.44997
tree[3][1][2] = 1.15671
tree[3][1][3] = -0.251346
tree[3][1][4] = -0.247173
tree[3][1][5] = -0.11188
tree[3][1][6] = 0.363565
itree[3][2] = 1215
tree[3][2][1] = -0.696556
tree[3][2][2] = -7.24703
tree[3][2][3] = 8.3373
tree[3][2][4] = 18.613
tree[3][2][5] = 17.7302
tree[3][2][6] = -36.3466
itree[3][3] = 1116
tree[3][3][1] = -0.34888
tree[3][3][2] = 0.605213
tree[3][3][3] = 0.458668
tree[3][3][4] = 0.140037
tree[3][3][5] = 0.144779
tree[3][3][6] = -0.288377
itree[3][4] = 1113
tree[3][4][1] = -0.451223
tree[3][4][2] = 0.448326
tree[3][4][3] = 0.619906
tree[3][4][4] = 0.268383
tree[3][4][5] = 0.269631
tree[3][4][6] = -0.54262
itree[3][5] = 1115
tree[3][5][1] = 0.464853
tree[3][5][2] = 1.03245
tree[3][5][3] = -0.116239
tree[3][5][4] = -0.300181
tree[3][5][5] = -0.18936
tree[3][5][6] = 0.493379
itree[3][6] = 1114
tree[3][6][1] = -0.237742
tree[3][6][2] = 0.463103
tree[3][6][3] = 0.566683
tree[3][6][4] = 0.262184
tree[3][6][5] = 0.265796
tree[3][6][6] = -0.530991

Testing MSE error = 4.260

Testing PDiff error = 6.989

Ivakhnenko 多项式
y = a + b*u + c*v + d*u*u + e*v*v + f*u*v
a = -37.757461, b = -14.926539, c = 0.786117, d = -0.904898,
e = -0.004413, f = 0.202222
u = x[1], v = x[2]

#### 2.4. 摘要

本章的主要重点是以非常清晰的方式描述基本GMDH多层迭代（MIA）网络的功能，以便最终用户能够轻松理解其工作原理。然后按其在www.worldscientific.com托管的zip文件的第2章文件夹中出现的无错误代码形式呈现和描述计算机代码：使用基本GMDH-MIA网络求解了两个示例；第一个更容易建模的示例取自Farlow的书[3]，而第二个更难建模的示例取自作者关于刀具磨损估计的实验室实验工作。结果表明，基本GMDH-MIA网络对建模有用；然而，通过包含一些改进策略可以获得更好的结果。用户可以修改代码以满足其特定要求，因此GMDH可以对更广泛的归纳建模社区变得更有用。

然而，应当注意基本GMDH多层迭代（MIA）网络具有较高的误差水平，需要通过将GMDH与其他优化技术（如遗传算法、差分进化等）进行混合来进行重大增强。这些在本书中得到应用。

### 参考文献

- [1] Ivakhnenko, A. G. (1971) 复杂系统的多项式理论, IEEE Trans. Syst. Man Cybernetics, SMC-1, 364-378.
- [2] Madala, H. R. & Ivakhnenko, A. G. (1994) 复杂系统建模的归纳学习算法, CRC Press Inc., Boca Raton, Ann Arbor, London, Tokyo.
- [3] Farlow S. J. (ed.) (1984) GMDH型算法建模的自组织方法, Marcel Decker, New York.
- [4] Mueller J.-A., Lemke F. & Ivakhnenko A. G. (1997) 复杂系统建模的GMDH算法, Math. Model. Syst. 4, 275-316.
- [5] Mueller J.-A. & Lemke F. (1999) 自组织数据挖掘, www.knowledgegenerator.net.
- [6] Onwubolu, G. C. (ed.) (2015) GMDH方法及其在C语言中的实现（含光盘）, Imperial College Press.

## 第3章

## MATLAB 中的 GMDH 多层算法

Mohammed Abdalla Ayoub Mohammed

### 引言

两相流现象；即液相和气相，或同义称为多相流（MPF），几乎发生在所有上游石油生产中，以及许多地面下游设施中。从术语学上讲，它可以定义为包含液态烃相（原油或凝析油）、气态相（天然气和非烃气体）、产出水相和固相（蜡、沥青砂，甚至水合物）的流体的并发流。通常，由于固相在流线中的贡献较低，其量可以忽略不计。这一过程引起了核工程和化学工程学科以及石油工程的高度关注。该现象主要由泡点压力控制；每当生产导管内任何一点的压力低于泡点时，气体就会从液体中析出，从该点到地表，就会发生多相气-液流。另一个控制因素是气-液组分及其沿管道长度和配置随温度变化的物理特性。此外，当压力逐渐低于泡点时，会发展出某些流型。流型主要取决于气体和液体的相对速度以及气/液比。不用说，这些流型之间的尖锐区分相当复杂[1]。然而，多相流混合物可以水平、垂直或以任何倾角输送。此外，将所有这些配置的压力剖面定义为一般情况，与液体滞留和流型变化、滑移准则以及摩擦系数确定相关，存在相当大的局限性。除此之外，管道内各相的速度剖面难以确定。

压力降（ΔP）主要发生在井口和分离器设施之间。需要以高精度进行估计，以执行某些设计考虑。此类考虑包括流井的油管尺寸和作业井口压力；地面流线和设备设计计算的直接输入[2]。迫切需要使用简单的程序来估计管道系统中的压力降，以消除繁琐且不准确和笨拙的方法。自五十年代初以来，已尝试了许多方法，试图使用常规方法提出精确的程序来估计多相流管道中的压力降。后者通过应用经验相关性和机制模型[3]来管理。以前的尝试未能提供多相流管道系统中压力降估计的满意精度。这些相关性中的大部分是为两相流推导的，没有一个考虑到水相，这可能会增加建模的难度和精度。尽管这些相关性和机制模型精度较低，但由于没有替代方案，工业界仍在使用它们。常规方法已被证明不适合处理高度复杂的问题。

进行本研究有两个理由；首先，用于推导某些机制模型的经验相关性是由小型设施获得的，对于工业应用不可靠[1]。其次，这些机制模型中的大部分是在有限的实验室条件下开发的，例如小型测试段、小管径和低出口压力（不超过120 psi）[1]。因此，迫切需要使用真实现场数据，在多相流条件下对管道系统中的压力降进行准确建模。这应通过使用最相关的数据和正确的技术来完成。这可以通过应用最新的统计和计算技术来实现，该技术将能够发现相关输入参数与输出之间的高度非线性关系。

### 方法

将采用的方法是通过溯诱归纳机制（AIM）来模拟具有广泛倾角范围的管道系统的压力降。为了克服以前经验模型和机制模型遇到的局限性，一位名为Alexy G. Ivakhnenko的乌克兰科学家开发了一种新方法，这种方法在过去几年中获得了广泛接受，称为数据处理组方法（GMDH）或溯诱归纳机制（AIM），将被采用[12]。

### 研究目标

本研究的总体目标是通过开发用于下游设施（集输管线）压力降确定的代表性模型，利用最相关的输入变量和广泛的倾角范围，最大限度地减少多相管道设计中的不确定性。

为了帮助实现总体目标，将采用溯诱归纳机制（AIM）技术。本研究将使用选定的不同油田的数据。具体目标如下：

- 1. 使用AIM技术构建用于在多相流条件下预测管道系统压力降的模型，适用于广泛的倾角范围。
- 2. 使用从中东油田收集的真实现场数据测试构建的模型。
- 3. 通过进行彻底的趋势分析和与石油天然气行业采用的模型进行全面的比较研究，评估模型的有效性。

### 研究益处

当前研究对石油天然气行业的益处可以总结如下：

- 1. 管道系统中压力降的建模可以为管道工程师和设计师提供合理的设计考虑



在选择与系统物理特性一致的最佳泵送组件方面。

- 2. 确定估算压力降所涉及的最相关且最具影响力的输入参数，可以改进建模流程。这可以通过自动化框架来实现，以挖掘建模数据集中固有的信息，从而利用GMDH方法估算压力降。这有助于减少维度灾难，后者正在极大地影响建模运行时间、过拟合、疑似共线性和数值不稳定性 [16]。

- 3. 探索在该新领域使用AIM技术的潜力，而此前尚未有研究对该特征（通用模型）进行建模。

- 4. 探索在管道系统中估算压力降时，当前最佳经验相关式和机制模型在广泛倾角范围及现场条件下的适用性。

- 5. GMDH模型将作为一种简便且适用的数学相关式，使用与压力降目标最相关的输入参数。

### 1. 文献综述

本部分研究涉及对最常用相关式和机制模型及其在多相流中估算管道压力降时的缺点进行修订。值得指出的是，文献中未找到任何单一研究提出使用归纳网络并在考虑广泛倾角范围的情况下估算多相条件下管道压力降。在本章中，将仅审查对本研究有重大贡献的文献出版物。将特别强调Beggs和Brill相关式，因为它最初设计用于适用于所有管道倾角 [3]。还将对一些机制模型给予额外重视，这些模型在工业界估算压力降方面表现出可靠性能。

#### 1.1. 引言

多相流问题相当复杂，因为该问题没有解析解。众多因素影响着该问题的性质，例如气体相对于油液的滑移、随着压力降低到地表时流型的变化，以及共存相之间质量转移的变化。文献中提出了两种方案来解决此问题，即经验相关式和机制模型。

第一种方法构想于20世纪40年代 [9]。它基于实验观察和有限的实验室数据。该方法的主要目标是满足某些特定的设计考虑因素。第二种（半经验）方法，即机制建模，出现在20世纪80年代初 [6]，它基于将产生的稳态方程与多相流体的实验数据相结合。该方法得到了石油工业的广泛接受，因为它采用了物理现象以及质量和能量守恒原理。

有许多相关式和机制模型用于估算管道压力降。然而，只有少数是为在所有倾角下估算压力降而设计的。研究人员注意到，这些相关式中的大多数是在实验室条件下开发的，因此在放大到油田条件时不准确 [15]。

经验相关式无法解决多相流的真实和复杂行为，因为向最新经验模型添加更多数据并未提高压力降估算和多相系统设计的准确性。将经验相关式应用于广泛数据范围通常会导致压力降预测中出现±20%左右的误差 [4]。

机制方法是一种半经验方法，用于解决多相流的物理现象。多相流的机制是通过数学建模方法建立的。每种流型及其过渡阶段都使用流体动力学进行了全面研究。此类流型在水平、偏斜和垂直流动中呈现 [4]。机制建模技术结合了实验室、现场测量以及影响多相机制的最重要因素。与经验相关式相比，这些模型的预测能力大大增强 [13]。

### 2. 归纳网络理论

#### 2.1. 概述

本部分涉及AIM概念的阐述。它包括基于GMDH的归纳网络的基础和程序、归纳网络的类型。全面的数学表达式将与最常用的算法类型一起呈现。

#### 2.2. GMDH的历史

基于GMDH的归纳网络算法由Alexey G. Ivakhnenko教授于1968年在基辅（乌克兰）控制论研究所开发。引入它的主要目的是识别大型复杂非线性多维系统中的关系、其近似和预测。为了达到当前状态，基于GMDH的归纳网络算法经历了多位研究者的多次更新和修改。然而，日本和波兰科学家对该算法的更新做出了重大贡献 [14]。他们得出结论：“GMDH是解决人工智能问题（识别、随机过程的短期和长期预测以及复杂系统中的模式识别）的最佳方法”。数学GMDH理论表明，回归分析可以描述为GMDH的特例 [7]。大部分更新的GMDH理论已在乌克兰期刊《Automatica》上报道。该期刊明确将GMDH理论的进展划分为五个子时代。主要贡献将如下报告：

- 1968-1971年：这一时期以应用单一正则性准则来解决聚类、模式检测和短期预测问题为特征。作为参考函数，使用了多项式、逻辑网络和贝叶斯概率公式。然而，本时期未研究抗噪性。

- 1972-1975年：这一时期以解决带噪声数据和不完整信息基础的建模问题为特征。提出了多准则选择和利用额外先验信息以提高抗噪性。

- 1976-1979年：这一时期以研究多层GMDH算法的收敛性为标志。表明某些多层算法存在“多层性误差”。提出了使用多层GMDH算法求解客观系统分析问题的方法。

- 1980-1988年：获得了许多重要的理论结果。显而易见，完整的物理模型不适合用于长期预测。证实，GMDH的非物理模型在近似和预测方面比回归分析的物理模型更准确。

- 1989年至今：这一时期以开发用于模糊对象非参数建模的新算法和专家系统的简化学习编程算法为特征。当前进展致力于开发双层多层神经元和多处理器计算机的并行组合算法。

#### 2.3. 基于GMDH的归纳网络的基础和程序

所提算法基于多层结构，使用被称为Kolmogorov-Gabor多项式（Volterra函数级数）的一般形式

```
y = a_0 + \sum_{i=1}^m a_i x_i + \sum_{i=1}^m \sum_{j=1}^m a_{ij} x_i x_j
+ \sum_{i=1}^m \sum_{j=1}^m \sum_{k=1}^m a_{ijk} x_i x_j x_k ..., (2.1)
```

其中外部输入向量表示为X = (x1, x2, ...)，y是相应的输出值，a是权重和系数向量。多项式方程代表完整的数学描述。整个方程组可以使用矩阵形式表示，如下所示(2.2)。

\( X = \begin{bmatrix} x_{11} & x_{12} & \dots & \dots & x_{1M} \\ x_{21} & x_{22} & \dots & \dots & x_{2M} \\ \vdots & \vdots & \vdots & x_{ij} & x_{iM} \\ \vdots & \vdots & \vdots & \vdots & \vdots \\ x_{N1} & x_{N2} & \dots & \dots & x_{NM} \end{bmatrix}, y = \begin{bmatrix} y_1 \\ y_2 \\ \vdots \\ y_N \end{bmatrix} . \quad (2.2) \)

为简化起见，方程(2.1)可以替换为部分多项式系统，如(2.3)所示

\( y = a_0 + a_1 x_1 + a_2 x_j + a_3 x_i x_j + a_4 x_i^2 + a_5 x_j^2, \quad (2.3) \)

其中 \( i, j = 1, 2, ..., M; i \neq j \)。

归纳算法遵循几个系统步骤，最终对输入参数和输出目标之间的固有关系进行建模 [10]。需要研究系统对应的 \( N \) 个观测值和 \( M \) 个自变量的数据样本（如(2.2)所示）；数据将分为训练集 \( A \) 和检查集 \( B(N = N_A + N_B) \)。

首先，所有自变量（由(2.2)表示的 \( X \) 矩阵）每次取两个进行可能的组合，以生成类似于(2.3)所示的新回归多项式，其中 \( p \) 和 \( q \) 是 \( X \) 矩阵的列。

\( y_i = a_{pq} + b_{pq}x_{ip} + c_{pq}x_{iq} + d_{pq}x_{iq}^2 + e_{pq}x_{ip}^2 + f_{pq}x_{ip}x_{iq}, \\ \begin{cases} p = 1, 2, ..., M, & p \neq q, \\ q = 1, 2, ..., M, & p < q, \\ i = 1, 2, ..., N. \end{cases} \quad (2.4) \)

将使用训练数据集A和(2.4)通过参数估计技术对所有部分函数计算一组回归系数。





新的回归系数将存储到一个新矩阵 C 中：

```
C_i = a_{pq} + b_{pq} + c_{pq} + d_{pq} + e_{pq} + f_{pq} : \begin{cases} p = 1, 2, \dots, M, & p \neq q, \\ q = 1, 2, \dots, M, & p \neq q, \\ i = 1, 2, \dots, N. \end{cases} (2.5)
```

根据数学定律，输入对的组合数量由以下公式确定：

```
Number of combinations = \frac{M(M - 1)}{2}. (2.6)
```

每个 N 个数据点上的多项式将被求值，以计算一个称为 z_{pq} 的新估计值，如下所示：

```
z_{i,pq} = a_{pq} + b_{pq}x_{ip} + c_{pq}x_{iq} + d_{pq}x_{ip}^2 + e_{pq}x_{iq}^2 + f_{pq}x_{ip}x_{iq}. (2.7)
```

该过程将以迭代方式重复，直到所有对都被求值，以生成一组新的回归对，这些回归对将存储在一个称为 Z 矩阵的新矩阵中。这一新一代的回归对可以被解释为比原始数据集 X（由 (2.9) 表示）具有更好可预测性的新改进变量：

```
Z = \{z_{ij}\}, \begin{cases} i = 1, 2, \dots, N, \\ j = 1, 2, \dots, \frac{M(M - 1)}{2}, \end{cases} (2.8)
```

```
Z = \begin{bmatrix} z_{11} & z_{12} & \cdots & \cdots & z_{1\frac{M(M-1)}{2}} \\ z_{21} & z_{22} & \cdots & \cdots & \cdots \\ \cdots & \cdots & \cdots & z_{ij} & \cdots & \cdots \\ \vdots & \vdots & \vdots & \vdots & \vdots \\ z_{N1} & z_{N2} & \cdots & \cdots & z_{N\frac{M(M-1)}{2}} \end{bmatrix}. (2.9)
```

这些函数的质量度量将根据使用测试数据集 B 选择的客观规则进行计算。这可以通过将新生成的矩阵 Z 的每一列与因变量 y 进行比较来完成。外部准则在某些地方可能被称为正则性准则（均方根值），并定义如下：

$$r_j^2 = \sum_{i=1}^{nl} \frac{(y_i - z_{ij})^2}{(y_i^2)}, \quad j=1, 2, \dots, \frac{M(M-1)}{2}.$$ (2.10)

整个过程将重复，直到正则性准则不再小于前一层的准则。数据的模型可以通过追踪每一层中对应最低均方误差的多项式路径来计算。

最佳测量函数将被选为最优模型。如果最终结果不满意，则 F 将是将被选出的优于所有其他函数的部分函数的数量（这被称为“选择自由”），并进行进一步分析。自组织 GMDH 算法的示意图如图 2.1 所示。

### 2.4. 诱导网络的类型

各种算法在处理部分函数的方式上有所不同。它们被分为两类：单层算法和多层算法。组合算法是主要的单层算法。多层算法是分层前馈算法。谐波算法使用非倍频谐波，并且在每一层输出误差被前馈到下一层。其他类似多层算法的算法包括客观系统分析以及两级、乘加型和带有误差传播的多层算法 [10]。

本节将简要介绍多层算法。它同义地被称为多项式神经网络。

### 2.5. 多项式神经网络

#### 2.5.1. 层单元

如 AIM 基础和程序部分所介绍，系统由一系列层组成，每个层包含一组与相邻层连接的单元。每个单元都有一个权重值，该值通过应用正则性准则来估计，或者简单地通过应用外部准则来最小化误差。此测量将承担两个任务。首先，它根据与检查数据 $N_B$（总数据集 N 的另一部分）的比较，使单元处于“开启”或“关闭”状态。其次，它反映以实现最优输出响应。被判定为连接到下一层单元的“开启”单元将成为其新的输入。该过程以迭代方式逐层继续。

#### 2.5.2. 多层算法

多层网络是一种并行有界结构，基于基本迭代算法中给出的连接方式构建，具有线性化的输入变量，网络中的信息仅向前流动。每个层根据输入变量的数量包含若干模拟单元。两个输入变量通过每个单元传递。如果有 M 个输入变量，第一层生成 $M_1(= C_M^2)$ 个函数。现在，根据阈值，$F_1(\le M_1)$ 个单元被设为“开启”以进入下一层。这些函数的输出成为第二层的输入，并在第二层重复相同的过程。该过程在连续层中进一步重复，直到误差准则上达到全局最小值 [10]。

#### 2.5.3. 系统的数学描述

系统可以描述为其参数的非线性函数系统，可能包含高阶项和延迟输入：

```
y = f(x_1, x_2 \dots, x_1^2, x_2^2, \dots, x_1 x_2, x_1 x_3 \dots, x_{1(-1)}, \dots, x_{2(-1)} \dots), (2.11)
```

其中 $f()$ 是高次函数，$y$ 是其估计输出。然而，$x$ 的所有参数可以按以下方式计算：

```
y = f(u_1, u_2 \dots, u_M) = a_0 + a_1 u_1 + a_2 u_2 + \dots + a_M u_M, (2.12)
```

其中 $u_i, i = 1, 2, \dots, M$ 是 $x$ 的重构项，$a_k, k = 0, 1, \dots, M$ 是系数，$M$ 是参数的总数。这些 M 个输入变量成为第一层的输入（如前所述）。此层生成的部分函数可以重写如下：

```
\begin{cases}
y_1 = v_{01}^{(1)} + v_{11}^{(1)} u_1 + v_{21}^{(1)} u_2 \\
y_2 = v_{01}^{(2)} + v_{11}^{(2)} u_1 + v_{21}^{(2)} u_3 \\
y_3 = v_{01}^{(3)} + v_{11}^{(3)} u_1 + v_{21}^{(3)} u_4 \\
\vdots \\
y_{M_1} = v_{01}^{(M1)} + v_{11}^{(M1)} u_{(M-1)} + v_{21}^{(M1)} u_M
\end{cases}, (2.13)
```

其中 $M_1 (= c_M^2)$ 是第一层生成的部分函数数量，$y_j$ 和 $v_{01}^{(j)}, j = 1, 2, \dots, M_1, i = 0, 1, 2$ 是函数的估计输出和相应系数。假设有 \(F_1\) 个函数被选入第二层，并且在第二层生成了 \(M_2(= c_{F_1}^2)\) 个部分函数。生成的部分函数可以形式化如下：

```
\(\left[\begin{array}{l} z_1 = v_{02}^{(1)} + v_{12}^{(1)}y_1 + v_{22}^{(1)}y_2 \\ z_2 = v_{02}^{(2)} + v_{12}^{(2)}y_1 + v_{22}^{(2)}y_3 \\ \vdots \\ y_{m2} = v_{02}^{(M2)} + v_{12}^{(M2)}y_{(M-1)} + v_{22}^{(M2)}y_M \end{array}\right],
\]
(2.14)
```

其中 \(z_j\) 和 \(v_{ij}^{(j)}\), \(j=1, 2, ..., M_2\), \(i=0, 1, 2\) 是函数的估计输出和相应系数。遵循同样的趋势，假设 \(F_2\) 个函数被传递到第三层；这意味着在该层生成了 \(M_3(= c_{F_2}^2)\) 个部分函数。生成的部分函数可以数学表达如下：

```
\(\left[\begin{array}{l} v_1 = v_{03}^{(1)} + v_{13}^{(1)}z_1 + v_{23}^{(1)}z_2 \\ v_2 = v_{03}^{(2)} + v_{13}^{(2)}z_1 + v_{23}^{(2)}z_3 \\ \vdots \\ v_{m3} = v_{03}^{(M3)} + v_{13}^{(M3)}z_{(M-1)} + v_{23}^{(M3)}z_M \end{array}\right],
\]
(2.15)
```

其中 \(v_j\) 和 \(v_{i3}^{(j)}\), \(j=1, 2, ..., M_3\), \(i=0, 1, 2\) 是函数的估计输出和相应权重。该过程通过施加阈值水平 \(M \ge F_1 \ge F_2 \ge F_3 \ge ... \ge F_1\) 来重复，以便最终在某一层中选择一个独特的函数。具有五个输入参数和五个选定节点的多层网络结构如图 2.2 所示。

最后，为了获得关于输入参数的最优函数，最终模型可以按以下方式回溯：

```
\(\begin{aligned} v_2 &= f(z_1, z_3) \\ &\equiv f(f(y_1, y_2), f(y_1, y_4)) \\ &\equiv f(u_1, u_2, u_3, u_5) = f(X). \end{aligned}\)
(2.16)
```





![](img/daa8dcd2f00ff4b3696b74df18c75074_108_0.png)

图 2.2. 带有五个输入参数和选定节点的多层网络结构，根据 [10] 重绘。

### 3. 研究方法：利用多项式组合数据处理技术开发和测试管道中通用压力降模型

#### 3.1. 概述

研究方法旨在通过评估和评选最佳 MPF（多相流）经验相关性和机制模型，填补文献中存在的空白。该评估将针对其在利用可用统计和图形技术估算压力降方面的性能。开发模型的性能将与行业使用的最佳可用相关性进行比较。下面的示意图（图 3.1）说明了研究事件的顺序。

![](img/daa8dcd2f00ff4b3696b74df18c75074_109_0.png)

图 3.1. 模型生成的方法论图表。

很明显，数据收集是生成成功建模研究的第一步。然而，数据收集意味着收集与研究过程相关的相关信息。属性应已知对所需输出有贡献。无关信息可能会误导所需目标。除此之外，收集的数据必须回答一个简单问题。收集的数据的质量和数量是否能够为当前问题的解决提供改进？如果不收集有用的数据，没有人能说生成的模型是否仅仅能成功地为所提出的问题提供答案。在估算具有广泛倾斜角度范围的管道压力降的问题中，有许多已知参数有助于压力降的估算。然而，并非所有这些参数都可能对最终输出有显著贡献。有趣的是，由于某些技术问题，这些参数中的一些无法在收集的数据中获得。尽管数据中的这种不足会减少输入到模型的信息，但另一方面，它可能不会显著影响建模过程的精度。此外，由于这些输入参数的范围较低，其中一些已从最终数据选择中移除。

在本研究过程中，总共使用了 335 组数据集用于建模目的（收集数据的范围已在附录 A 中呈现）。相关输入变量是根据行业最常用的经验相关性和机制模型选择的。八个属性被认为对压力降估算有强烈影响，即：油率、水率、气率、管道直径、管道长度、井口压力、井口温度和偏差角。

#### 3.2. 网络性能比较

Beggs 和 Brill 相关性、Gomez et al. 模型、Xiao et al. 模型的压力降计算已使用免费软件 DPDLSystem（Delta Pressure Drop-Length System）进行。该独立系统涉及一种迭代方法，用于预测与压力降值相对应的管道增量长度。该软件允许在选择 PVT（压力-体积-温度）方法、压力降相关性类型（垂直、倾斜和水平）、操作条件和流量类型数据方面具有很大的灵活性。仅对每个选定模型与所提议的 AIM 模型进行了测试数据比较。网络性能比较已使用最关键的统计和分析技术进行。趋势分析、组误差分析以及图形和统计分析是其中的技术。

##### 3.2.1. 趋势分析

对每个生成的模型进行了趋势分析，以检查其在物理上是否正确。可互换地，此分析是敏感性分析的语法。然而，它作为评估模型构建和质量保证的主要成分。为此，准备了合成数据集，在每个数据集中，仅在最小值和最大值之间变化一个输入参数，而其他参数保持在其平均（基准）值不变。这意味着每个输入参数都一次改变一个（Once-At-a-Time, OAT）以检查其对最终输出的影响。这有助于提高结果的可比性（所有“效应”均相对于空间中的同一中心点计算）。

##### 3.2.2. 组误差分析

为了证明所开发模型的鲁棒性，进行了另一种统计分析，即组误差分析。此分析的目的是量化每个输入在基于平均绝对相对误差作为指标分组为若干类时产生的误差。选择平均绝对相对误差的原因是，它是所有经验相关性、机制模型以及新开发的 AIM 模型准确性的良好指标。对所有研究的相关性和机制模型进行这种有效比较，为评估模型性能提供了良好的手段。在此分析中，通过对输入参数分组并绘制每个数据集对应的平均绝对相对误差值，利用了平均绝对相对误差。

##### 3.2.3. 统计误差分析

此误差分析已用于检查模型的准确性。本工作中使用的统计参数包括：平均百分相对误差、平均绝对百分相对误差、最小和最大绝对百分误差、均方根误差、误差标准差和相关系数。这些统计参数以其分析模型性能的能力而闻名，并已被多位作者使用（参见 Ayoub [2]、Osman et al. [11] 和 El-Sebakhy et al. [5]）。

**交叉图。** 在此基于图形的技术中，所有估计值均与测量值绘制在一起，从而形成了一个交叉图。在交叉图上，估计值与实际数据点之间绘制了一条 45° 直线，该直线表示完美相关线。数据点关于单位斜率线的聚集越紧密，实际值与预测值之间的一致性越好。这可能是模型连贯性的良好迹象。

#### 3.3. 构建 AIM 模型

生成 AIM 模型的过程始于选择用于生成先前经验和机制模型的最多输入参数。为此目的使用了免费软件 [8]。该源代码已在 MATLAB 版本 7.1（R14SP3）上进行测试。尽管该软件允许在选择模型参数方面具有很大的灵活性，但它也提供了充足的干扰。

#### 3.4. 局限性

所提议的 AIM 模型的结果可能因数据属性范围的性质而受到限制。所获得的结果可能因用于生成模型的数据类型而出现退化。然而，AIM 模型获得的准确性取决于每个输入变量的范围以及该输入参数（参数）的可用性。尽管主要目的是探索使用 GMDH 技术的潜力，但可以使用属性和变量中的此有限数据范围获得最佳性能。

在将获得的结果应用于用于生成 AIM 模型的数据类型和范围之外时，必须小心。

### 4. 结果与讨论

#### 4.1. AIM 模型的开发

AIM（多项式组合数据处理技术）是一种智能回归类型，它利用三个步骤达到最终输出（表示、选择和停止）。该技术能够在有效预测因子中生成高次多项式。此外，该过程从最初简单的回归关系开始，以便在下一次迭代中推导出更准确的表示。多项式 GMDH 技术通过应用正则性准则，提供了从输入模式到输出的可靠表示。通常，这可以是平均绝对百分误差。它用于减少每一层中实际值和估计目标之间的误差。在添加每一层之前应用一个阈值水平，因为添加新层和神经元取决于此阈值水平。

如在第 3.3 节中最初描述的那样，使用了软件来构建最终的 AIM 模型。构建的模型包含两层。在开始优化之前，第一层最初尝试了总共 28 个神经元。在优化过程结束时，仅包含两个隐藏神经元，它们已被标记为 z1 和 z2。这两个隐藏神经元没有单位，而是在统计上负责映射输入层和输出层之间的关系。默认选择是第二层仅有一个神经元，即压力降目标。包含这些隐藏单元的隐藏层的生成是在优化模型性能后获得的。然而，有三个输入参数对最终压力降估计显示出明显影响，即：井口压力、管道长度和倾斜角。选择这三个输入是自动进行的，没有任何用户干预。它们是根据其在数据集中对压力降值的映射影响选择的。

此拓扑是在通过一系列优化过程监控网络性能直到最佳网络后实现的。





![](img/daa8dcd2f00ff4b3696b74df18c75074_114_0.png)

图 4.1. 提出的 AIM 拓扑结构示意图。

结构已完成。图 4.1 显示了提出的 AIM 拓扑结构示意图。已对每个模型运行进行了趋势分析，以确保建模程序可靠。

##### 4.1.1. 模型方程摘要

如前一节所述，该模型由两层组成，如下所示：

- 总层数：2

### 第 1 层

神经元数量：两个（神经元 z1 和 z2）

```
$z_1 = \alpha_0 + \alpha_1 x_8 + \alpha_2 x_7 + \alpha_3 x_7 x_8 + \alpha_4(x_8)^2 + \alpha_5(x_7)^2$
$z_2 = \alpha_6 + \alpha_7 x_8 + \alpha_8 x_5 + \alpha_9 x_5 x_8 + \alpha_{10}(x_8)^2 + \alpha_{11}(x_5)^2$
```

其中

- $\alpha_0 = -428.13059484218 \qquad \alpha_1 = 3.32804279841806$
- $\alpha_2 = -0.395894375895042 \qquad \alpha_3 = 0.00219488561608562$
- $\alpha_4 = -0.00470613525745107 \qquad \alpha_5 = -0.000813801551583036$
- $\alpha_6 = -404.104040068822 \qquad \alpha_7 = 3.28280927457335$
- $\alpha_8 = -0.00560599702533417 \qquad \alpha_9 = 1.7395894539217e-005$
- $\alpha_{10} = -0.00474009259349089 \qquad \alpha_{11} = 3.53811231021166e-008$

### 第 2 层

神经元数量：一个

```
$y = \sigma_0 + \sigma_1 z_2 + \sigma_2 z_1 z_2 + \sigma_3 z_1 z_2 + \sigma_4(z_2)^2 + \sigma_5(z_1)^2$
```

其中

- $\sigma_0 = 38.6163548411764 \qquad \sigma_1 = -0.357238550745703$
- $\sigma_2 = 0.349279607055502 \qquad \sigma_3 = 0.0477387718410476$
- $\sigma_4 = -0.0185457588736114 \qquad \sigma_5 = -0.0242018021448686$

其中 $x_5$ 为管道长度，单位 ft；$x_7$ 为倾角，单位 degrees；$x_8$ 为井口压力，单位 psia；$y$ 为 AIM 模型模拟的压力降。

#### 4.2. AIM 模型的趋势分析

对每个模型运行进行了趋势分析，以检查所开发模型的物理准确性。取决于模型自动获得的用于估算压力降的最终参数；与其他经验相关性或机制模型所需的至少八个输入参数相比，发现三个输入变量对最终输出有强烈影响。它们是偏角、管道长度和井口压力。将仅研究前两个输入参数的影响，这应与

![](img/daa8dcd2f00ff4b3696b74df18c75074_116_0.png)

图 4.2 倾角对压力降的影响。

一般能量方程的物理现象相容。图 4.2 显示了倾角对压力降的影响。研究了倾角的影响，将所有倾角范围与压力降进行了绘图。该模型能够生成合理的曲线，压力降在 90° 之前已知为递增函数，超过该角度后已知为递减函数。此外，通过趋势分析考察了压力降与管道长度的关系，将管道长度与四种不同倾角下的模拟压力降进行绘图，如图 4.3 所示。

同样，如预期，AIM 模型能够预测正确的现象，即压力降已知为相对于管道长度的递增函数。同样很明显，随着倾角从下坡增加到上坡，压力降是递增函数。同样，AIM 模型能够产生关于角度变化的正确物理趋势。

#### 4.3. AIM 模型与其他所调查模型的组误差分析

为了证明所开发模型的鲁棒性，进行了组误差分析。平均绝对相对误差被用作

![](img/daa8dcd2f00ff4b3696b74df18c75074_117_0.png)

图 4.3. 四种不同倾角下管道长度对压力降的影响。

作为评估所有经验相关性、机制模型以及多项式 GMDH 模型准确性的强大工具。对所有所调查的相关性和机制模型进行这种有效比较，为评估模型性能提供了良好的手段，因为它被用作模型评估的主要标准。在此分析中，通过对输入参数分组并绘制每组相应的平均绝对相对误差值，利用了平均绝对相对误差。图 4.4 和 4.5 展示了不同分组下压力降相关性和模型的统计准确性。图 4.4 显示了按管道长度分组的压力降统计准确性。管道长度已被划分为五组，并与每组各自的平均绝对百分比相对误差进行了绘图。发现多项式 GMDH 模型在获得两个管道长度范围（11901 < L < 16000 和 16001 < L < 25000）的最低平均绝对百分比相对误差方面表现优越。

此外，按倾角分组，多项式 GMDH 模型与其他所调查模型的压力降估计统计准确性在图 4.5 中绘制。数据被划分为四类，以包含所有可能的倾角（下坡、水平、上坡和垂直）。

![](img/daa8dcd2f00ff4b3696b74df18c75074_118_0.png)

图 4.4. 按管道长度分组的多项式 GMDH 模型和其他所调查模型的压力降统计准确性（带有相应数据点）。

如相应图所示，GMDH 模型的性能优越，特别是对于水平管道（0°），并在倾角范围 -7° < θ < -52°（下坡角度）和 90° < θ < 208°（上坡角度）之间实现了最低平均绝对百分比相对误差。

#### 4.4. 多项式 GMDH 模型的统计和图形比较

##### 4.4.1. 统计误差分析

对所有数据集进行了统计误差分析。多项式 GMDH 模型所有数据集（训练、验证和测试）之间的统计比较摘要见表 4.1。

![](img/daa8dcd2f00ff4b3696b74df18c75074_119_0.png)

图 4.5. 按倾角分组的多项式 GMDH 模型和其他所调查模型的压力降统计准确性（带有相应数据点）。

表 4.1. 多项式 GMDH 模型的统计分析结果。

| 统计参数 | 训练 | 验证 | 测试 |
|---|---|---|---|
| Ea (平均绝对百分比相对误差) | 18.5282 | 31.6448 | 19.5921 |
| Ee (平均百分比相对误差) (最大绝对百分比相对误差) | -6.6299 | -21.1243 | -0.9040 |
| Exta (最大绝对百分比相对误差) | 286.9142 | 583.0868 | 130.6760 |
| Extin (最小绝对百分比相对误差) | 0.0862 | 0.2303 | 0.0904 |
| RMSE (均方根误差) | 38.2075 | 90.9291 | 33.5273 |
| R “fraction” (相关系数) | 0.9771 | 0.9544 | 0.9750 |
| STD (标准差) | 12.0291 | 14.0404 | 14.3347 |

##### 4.4.2. 多项式 GMDH 模型的图形误差分析

采用了三种图形分析技术来可视化多项式 GMDH 模型和其他所调查

![](img/daa8dcd2f00ff4b3696b74df18c75074_120_0.png)

图 4.6. 训练集预测与测量压力降的交叉图（多项式 GMDH 模型）。

模型。这些包括交叉图、误差分布和残差分析。

**多项式 GMDH 模型的交叉图：** 图 4.6-4.8 展示了多项式 GMDH 模型（训练、验证和测试集）预测压力降与实际值的交叉图。图 4.5 显示了训练集预测与实际压力降值之间的交叉图，GMDH 模型获得了 0.9771 的相关系数。

GMDH 模型在实际值和估计值之间显示出良好的一致性，尤其是在中间范围（70 至 150 psia）。然而，该指标（相关系数）未被用作评估模型性能的主要标准，因为它可能无法提供实际误差趋势的清晰洞察，而 45° 下方的点可能被同一直线下的其他点所补偿。图 4.6 显示了由验证集创建的另一个交叉图，其中预测压力降与实际值进行了绘图。现在，该模型为此数据集获得了 0.9544。验证集在 GMDH 模型训练期间引入，以避免过训练。





![](img/daa8dcd2f00ff4b3696b74df18c75074_121_0.png)

图 4.7. 验证集预测值与测量值压力降的交叉图（多项式 GMDH 模型）。

![](img/daa8dcd2f00ff4b3696b74df18c75074_121_1.png)

图 4.8. 测试集预测值与测量值压力降的交叉图（多项式 GMDH 模型）。

图 4.7 显示了由 GMDH 模型为测试集创建的估计值与测量压力降值之间的交叉图。该模型在估计值与实际值之间实现了合理的相关系数，得到的值为 0.975。请记住，该相关系数仅使用三个输入参数获得，即倾角、井口压力和管道长度。此外，如果引入了具有广泛测试变量的更多数据集，GMDH 的性能可能会进一步提高。这可能表明，其他被调查模型中使用的大多数输入变量可能充当噪声数据。

利用此技术的主要目的是首次探索将 GMDH 作为工具来预测广泛倾角范围下压力降的潜力。该探索包括在广泛倾角范围下估计压力降时找出最具影响力的输入参数。图 4.8 显示了 GMDH 模型与所有被调查模型的相关系数比较。如图 4.9 所示，Beggs and Brill 模型达到了最高的相关系数。如果将此标准作为选择依据，GMDH 模型排名最后

![](img/daa8dcd2f00ff4b3696b74df18c75074_122_0.png)

图 4.9. 多项式 GMDH 模型与所有被调查模型的相关系数比较。

![](img/daa8dcd2f00ff4b3696b74df18c75074_123_0.png)

图 4.10. 多项式 GMDH 模型与所有被调查模型的平均绝对百分相对误差比较。

作为主要性能指标。然而，用于评估模型性能的主要标准——平均绝对百分相对误差（Average Absolute Percent Relative Error）显示，GMDH 测试集在 AAAPE 方面优于所有被调查模型，数值约为 19.6%，其次是 Beggs and Brill 模型，如图 4.10 所示。多项式 GMDH 模型与所有被调查模型的均方根误差比较如图 4.11 所示。这次，Gomez et al. 模型达到了最低 RMSE（26.04%），而 GMDH 模型排名第三，仅优于较差的模型（Xiao et al. 模型），数值为 33.53%。用于评估模型性能的其他标准包括标准差、均方根误差（RMSE）、最小绝对百分相对误差和最大绝对百分相对误差。GMDH 模型未能提供较低的最大绝对百分相对误差，得到的值为 130.6%。如果将此标准用于评估模型性能，GMDH 模型将被视为其余被调查模型中最差的。相反，如果将最小绝对百分相对误差视为评估模型性能的唯一参数，GMDH 将在所有被调查模型中排名第一，数值为 0.0904。此外，

![](img/daa8dcd2f00ff4b3696b74df18c75074_124_0.png)

图 4.11. 多项式 GMDH 模型与所有被调查模型的均方根误差比较。

![](img/daa8dcd2f00ff4b3696b74df18c75074_124_1.png)

图 4.12. 多项式 GMDH 模型与所有被调查模型的标准差比较。

图 4.9 显示了多项式 GMDH 模型与所有被调查模型的相关系数比较。

均方根误差（RMSE）用于衡量数据离散程度。标准差越小，表示数据的离散程度越低。如图 4.12 所示，GMDH 模型达到了

表 4.2. 拟议 AIM 模型与经验相关性、力学模型的统计分析结果。

| 模型名称 | Ea | Er | EMax | EMin | RMSE | R | STD |
|---|---|---|---|---|---|---|---|
| Beggs and Brill 模型 | 20.076 | -10.987 | 79.00 | 0.3333 | 26.7578 | 0.9805 | 16.9538 |
| Gomez et al. 模型 | 20.802 | -2.046 | 72.65 | 0.525 | 26.0388 | 0.9765 | 17.7097 |
| Xiao et al. 模型 | 30.845 | 29.818 | 71.4286 | 0.0625 | 35.4582 | 0.9780 | 15.7278 |
| 多项式 GMDH 模型 | 19.592 | -0.904 | 130.68 | 0.0904 | 33.5273 | 0.9750 | 14.3347 |

最低标准差，数值为 14.33%，其次是 Xiao et al. 模型（15.73%）。

表 4.2 汇总了所有被调查模型以及多项式 GMDH 模型的性能比较指标。

### 5. 结论与建议

#### 5.1. 结论

从当前研究中可以得出以下结论：

- 1. 本研究的主要目标是探索利用 AIM 技术估计广泛倾角范围内管道压力降的潜力。

- 2. 提出的多项式 GMDH 模型在估计广泛倾角范围内管道压力降方面，以 19.59% 的突出平均绝对百分相对误差，优于行业采用的最佳可用被调查模型。

- 3. 统计分析表明，提出的多项式 GMDH 模型实现了最低平均绝对百分误差、最低标准差和最低最小误差。

- 4. 在对不同管道长度和倾角进行组误差分析时，提出的多项式 GMDH 模型的优势表现得尤为突出，性能卓越。

- 5. 如果实施新的广泛数据集来生成另一个 AIM 模型，可以获得准确结果。因此，在超出原始模型范围外推数据时必须小心。

- 6. 多项式 GMDH 模型有助于降低维度灾难，从而提高其他被调查模型的性能。

- 7. 研究发现，管道长度、倾角和井口压力对在所调查数据范围内估计管道系统压力降有强烈贡献。

- 8. 压力降取决于油、气、水流量相对比例这一常见看法已被证明不切实际且具有误导性。

- 9. 在被调查的旧模型中，未发现任何单一模型可可靠地估计压力降。

#### 5.2. 建议

以下建议可供未来工作参考：

- 1. 可使用从不同领域收集并包含附加输入变量的广泛数据，利用 AIM 技术构建更稳健的模型。

- 2. 可通过使用 OLGA 等智能模拟器对当前模型结果进行双重验证。

- 3. GMDH 模型可以轻松集成到任何商业生产软件中，作为易于编程的工具。

### 参考文献

- [1] Abduvayt, P., Manabe, R. & Arihara, N. (2003) 压力和管道直径对管道中气液两相流行为的影响，在 The SPE 年度技术会议和展览上发表的论文，Denver, CO, USA。

- [2] Ayoub, M. A. (2004) 用于预测垂直多相流中井底压力的人工神经网络模型的开发与测试，硕士论文，King Fahd University of Petroleum and Minerals, Dhahran, Saudi Arabia。

- [3] Beggs, H. D. & Brill, J. P. (1973) 倾斜管道中两相流研究，*石油技术杂志* **25**, 607–617。

- [4] Brill, J. (1987) 井中多相流，*石油技术杂志* **SPE 16242**, 15–21。

- [5] El-Sebakhy, E. A., Sheltami, T., Al-Bokhitan, S. Y., Shaaban, Y., Raharja, P. D., & Kharruazman, Y. (2007年1月). 用于预测原油系统 PVT 性能的支持向量机框架。载于 *SPE 中东石油和天然气展览会和会议*。石油工程师学会。

- [6] Gomez, L. E., Shoham, O., Schmidt, Z., Chokshi, R. N., Brown, A. & Norhug, T. (1999) 井和管道中稳态两相流的统一力学模型：在 SPE 年度技术会议和展览上进行的流型预测，Houston, TX。

- [7] Kachitvichyanukul, A. & Yurachunkul, Y. P. (1986) 基于实验数据的复杂系统建模。Radio i svyaz, Moscow。

- [8] Jakabsons, G., 2010. 适用于 Matlab 的 GMDH 型多项式神经网络。回归软件和数据集。http://www.cr.tsu.lv/jakabsons/。

- [9] Lockhart, R. & Martinelli, R. (1949) 管道中等温两相两组分流数据的拟议相关性，*化学工程进展* **45**(1), 39–48。

- [10] Madalga, H. R. & Ivakhnenko, A. G. (1994) *复杂系统建模的归纳学习算法*。CRC Press, FL。

- [11] Osman, E. A., Abdel-Wahab, O. A., & Al-Marhoun, M. A. (2001年1月1日). 使用神经网络预测油 PVT 性质。石油工程师学会。(SPE 论文#68233) doi:10.2118/68233-MS。

- [12] Osman, E. A. a. R. E. A.-A. (2002) 加性网络：石油和天然气行业的新建模工具，在 SPE 亚太石油和天然气会议和展览上发表的论文，Melbourne, Australia。

- [13] Petalas, N. & Aziz, K. (2000) 管道中多相流的力学模型，*加拿大石油技术杂志* **39**(6)。

- [14] Sawaragi, Y., Soeda, T., Tamura, H., Yoshimura, T., Ohe, S., Chujyo, Y. & Ishihara, H. (1979) 使用非物理模型进行空气污染水平的统计预测。*自动化 (IFAC)*, **15**(4), 441–452。

- [15] Tackacs, G. (2001) 关于油井最佳垂直多相压力降预测模型选择的考察，在生产与作业研讨会上发表的论文，Oklahoma。

- [16] Vereyken, M. & Francisci, D. (2005) 数据挖掘和时间序列预测中的维度灾难，*计算智能与生物启发系统*, 758–770。

## 附录 A. 研究数据

测试集正在用于计算所有被调查模型（Xiao et al. 和 Gomez et al.）以及相关性（Beggs and Brill）的压力降。





### 训练数据范围:

| Property | Pressure drop, psia (y-output) | Diameter of pipe, inches (x1-input) | Wellhead temperature, °F (x2-input) | Oil flow-rate, Bbl/d (x3-input) | Gas flow-rate, MSCF/D (x4-input) | Length of the pipe, ft. (x5-input) | Water flow-rate, Bbl/d (x6-input) | Angle of inclination, degrees (x7-input) | Wellhead pressure, psia (x8-input) |
|---|---|---|---|---|---|---|---|---|---|
| Minimum | 10.00 | 6.065 | 63.00 | 2200.00 | 1078.0 | 500.0 | 0.000 | -52.000 | 160.00 |
| Maximum | 240.00 | 10.02 | 186.00 | 2480.25 | 19024 | 26700.0 | 8335.00 | 208.000 | 540.00 |
| Mean | 68.420 | 8.4492 | 135.756 | 14205.2 | 10204.6 | 11447.4 | 1532.49 | 44.902 | 322.404 |
| Standard Deviation | 56.540 | 1.7412 | 23.2609 | 5743.26 | 3203.1 | 6277.44 | 1927.78 | 39.5522 | 113.655 |

### 验证数据范围:

| Property | Pressure drop, psia (y-output) | Diameter of pipe, inches (x1-input) | Wellhead temperature, °F (x2-input) | Oil flow-rate, Bbl/d (x3-input) | Gas flow-rate, MSCF/D (x4-input) | Length of the pipe, ft. (x5-input) | Water flow-rate, Bbl/d (x6-input) | Angle of inclination, degrees (x7-input) | Wellhead pressure, psia (x8-input) |
|---|---|---|---|---|---|---|---|---|---|
| Minimum | 10 | 6.065 | 82 | 4400 | 3346.6 | 3600 | 0 | -13 | 160 |
| Maximum | 250 | 10.02 | 168 | 25000 | 19278 | 26700 | 8244 | 208 | 540 |
| Mean | 84.120 | 9.3729 | 132.894 | 13234.4 | 7384.11 | 13590.6 | 2924.01 | 72.027 | 265.710 |
| Standard Deviation | 46.209 | 1.14248 | 19.08965 | 4877.89 | 3114.73 | 7399.46 | 2377.77 | 60.04442 | 92.5294 |

### 测试数据范围:

| Property | Pressure drop, psia (y-output) | Diameter of pipe, inches (x1-input) | Wellhead temperature, °F (x2-input) | Oil flow-rate, Bbl/d (x3-input) | Gas flow-rate, MSCF/D (x4-input) | Length of the pipe, ft. (x5-input) | Water flow-rate, Bbl/d (x6-input) | Angle of inclination, degrees (x7-input) | Wellhead pressure, psia (x8-input) |
|---|---|---|---|---|---|---|---|---|---|
| Minimum | 20 | 6.065 | 72 | 38000 | 3239.9 | 47000 | - | - | 170 |
| Maximum | 2500 | 10.02 | 173 | 227000 | 19658.55 | 250000 | 8910 | 128 | 545 |
| Mean | 824.75 | 8.289343 | 138.5833 | 121112.8 | 73458.552 | 11041.1 | 8309.128 | 38.7619 | 354.56 |
| Standard Deviation | 614.4433 | 1.820976 | 20.05066 | 51095.85 | 74283.774 | 51146.26 | 29162.65 | 46.77587 | 142.02 |

## 附录 B. 使用多项式组合数据处理技术的管道压力降模型

The main program in this code is the gmdhbuild.m. The user must have adequate knowledge in GMDH, in general to ease following these steps. The GMDH_script.m is only a subroutine to call all the four functions (gmdhbuild.m, gmdhreg.m, gmdhpredict.m, gmdhtest.m). The concentration will be put on the script file, which is intended to guide the user step by step towards the optimum modeling procedure.

```
clc; % The aim is to clear all input and output from the Command Window display, and to give the user a "clean screen."
clf; % It deletes from the current figure all graphics objects.
clear all; % Clears all variables and other classes of data too.
close all; % It force deletes all figures (hidden and non-hidden).
tic; % To measure the running time "for comparison purposes".
```

The first step is to prepare the data in any supported format by MATLAB. An example is set here using excel file (Microsoft Excel 2007).

![](img/daa8dcd2f00ff4b3696b74df18c75074_130_0.png)

Fig. B.1. Data configuration.

The input file must contain the input parameters and output target. The target set (DP) is in the first column while the rest of input parameters are located in column 2 to column 9, as represented by Fig. B.1.

The second step is to make the data readable by the code; the MATLAB command is shown below. The main data file is called main_data.xlsx and the command is “xlsread”.

```
ndata = xlsread('main_data.xlsx');
```

Inside the excel file, the user can partition the data into three components based on availability. Those are: training, validation and testing. The partitioning ratio among them can be 2:1:1, 3:1:1, 4:1:1, or 5:3:2 (those are the most commonly used by researchers; or any other partitioning ratio). In our case here we used 50% for training, 25% for validation, and 25% for testing (has not been seen during training process).

For-loop has been utilized in this step to read those components (training, validation, and testing). The code reads 168 data sets for training, 83 data sets for validation, and 84 data sets for testing. The code reads:

```
for i=1:168
atr(i,:)=ndata(i,:);
end
```

```
for i=169:251
aval(i-168,:)=ndata(i,:);
end
```

```
for i=252:length(ndata)
test(i-251,:)=ndata(i,:);
end
```

The data step is not finished yet. It is required that the user must “identify” the training input data and its target. The same goes for validation and testing. This step is crucial and needed by the code since the main program gmdhbuild.m utilizes it.

```
Ytr=atr(:,1);
Xtr=atr(:,2:9);
Xtst=test(:,2:9);
Ytst=test(:,1);
Yv=aval(:,1);
Xv=aval(:,2:9);
```

The next step is to call the GMDH's main function, which is gmdhbuild.m. The input parameters for this function can be obtained directly from the definition part of this function. The output of this function is the model and time.

```
[model, time] = gmdhbuild(Xtr, Ytr, 2, 0, 2, 0, 2, 1,
0.9, Xv, Yv,1);
```

The user can select the level of desired accuracy by setting it in gmdheq.m (in this example 3 has been selected).

```
gmdheq(model, 3);
```

Again, calling gmdhpredict.m is necessary to check the performance of each data set. Knowing that this step is necessary for training, validation, and testing will produce Yqtr, Yqval, and Yqtst vectors. Those vectors are the predictors by GMDH code, which will be saved and utilized later for performance comparison.

```
[Yqtr] = gmdhpredict(model, Xtr);
[Yqval] = gmdhpredict(model, Xv);
[Yqtst] = gmdhpredict(model, Xtst);
```

Since we know that the testing set is one that we target, the performance basically will be stressed for it. The code can produce a series of statistical properties as seen by the following:

```
[MSE, RMSE, RRMSE, R2] = gmdhtest(model, Xtst, Ytst);
```

Additional statistical parameters can be derived easily, knowing that the target and the actual data vectors are already available. The code can only produce for training set and this is the reason why we need to do it for the rest of data sets. The following shows these statistical derivations.

Cross plot for the training set is shown in Fig. B.2. The coding for this part follows.

```
% Evaluating Relative Error for training set:
% ============================================================
Yt1=(Ytr-Yqtr)./Ytr*100;
[q,z] = size(Yt1);
figure
plot(Ytr,Yqtr,'o')
grid off
set(gcf, 'color', 'white')
axis square
title('Predicted Pressure Loss vs. Measured Pressure Loss');
xlabel('Measured Pressure Loss "psig"');
ylabel('Predicted Pressure Loss "psig"')
legend('Training set', 'Location', 'Northwest')
% Adding Reference Line with 45 degree slope
line([0 ; 300],[0 ; 300])
%HINT: Select the y-value based on your data limits
hold on;
```

```
% Evaluating the correlation coefficient for training set:
% =======================================================
```

```
Rt1=corrcoef(Ytr,Yqtr);
Rt11=min(Rt1(:,1));
gtext(['correlation coefficient = (' num2str(Rt11) ')']);
hold on;
```

```
% Adding Reference Line with 45 degree slope
```

```
line([0 ; 300],[0 ; 300])
%HINT: Select the y-value based on your data limits
```

![](img/daa8dcd2f00ff4b3696b74df18c75074_133_0.png)

Fig. B.2. Training set performance (crossplot).

Crossplot for the validation set is shown in Fig. B.3. The coding for this part is as follows.

![](img/daa8dcd2f00ff4b3696b74df18c75074_134_0.png)

Fig. B.3. Validation set performance (crossplot).

```
% Evaluating Relative Error for validation set:
%======================================================
Ev=(Yv-Yqval)./Yv*100;
[m,n] = size(Ev);
figure
plot(Yv,Yqval,'o')
grid off
set(gcf, 'color', 'white')
axis square
title('Predicted Pressure Loss vs. Measured Pressure Loss');
xlabel('Measured Pressure Loss "psig"');
ylabel('Predicted Pressure Loss "psig"')
legend('Validation set', 'Location', 'Northwest')
% Adding Reference Line with 45 degree slope
hold on;
line([0 ; 300],[0 ; 300])
%HINT: Select the y-value based on your data limits
```





![](img/daa8dcd2f00ff4b3696b74df18c75074_135_0.png)

图 B.4. 测试集性能（交叉图）。

```
% Evaluating the correlation coefficient for validation set:
% ====================================================
% for the first target Pressure Drop
Rv1=corrcoef(Yval,Yv);
Rv11=min(Rv1(:,1));
gtext(['correlation coefficient = (' num2str(Rv11) ')']);
hold
```

测试集的交叉图如图 B.4 所示。此部分的代码如下。

```
% Evaluating Relative Error for testing set:
% ========================================
% for the first target Pressure Drop
Ett1=(Ytst-Ytstt)./Ytst*100;
[m,n] = size(Ett1);
figure
%
plot(Ytst,Ytstt,'o')
grid off
```

![](img/daa8dcd2f00ff4b3696b74df18c75074_136_0.png)

```matlab
set(gcf, 'color', 'white')
axis square
title('Predicted Pressure Loss vs. Measured Pressure Loss');
xlabel('Measured Pressure Loss "psig"');
ylabel('Predicted Pressure Loss "psig"')
legend('Testing set', 'location', 'Northwest')
% Adding Reference Line with 45 degree slope
line([0 ; 300], [0 ; 300])
% XMIN; Select the y-value based on your data limits
% Evaluating the correlation coefficient for testing set:
%
Rtt1=corrcoef(Ytst,Ytstt);
Rtt1=min(Rtt1(:,1));
gtext(['correlation coefficient = (' num2str(Rtt1) ')']);
hold
```

绘制误差分布直方图可以更好地了解数据集在可能误差范围方面的性能。训练集的直方图如图 B.5 所示。此部分的代码如下。

```
% plotting the histogram of the errors for training set:
%
figure
```

![](img/daa8dcd2f00ff4b3696b74df18c75074_136_0.png)

图 B.5. 训练集性能（直方图-误差分布）。

![](img/daa8dcd2f00ff4b3696b74df18c75074_137_0.png)

图 B.6. 验证集性能（直方图-误差分布）。

```
%histfit(Et1,10)
hist(Et1,10)
h = findobj('gca','Type','patch');
set(h,'FaceColor','w','EdgeColor','k')
title('Error Distribution for Training Set (Polynomial GMDH Model)');
legend('Training set')
xlabel('Error')
ylabel('Frequency')
set(gcf,'color','white')
hold
```

验证集的直方图如图 B.6 所示。此部分的代码如下。

```
% plotting the histogram of the errors for validation set:
% ============================================================
figure
%histfit(Ev1,10)
hist(Ev1,10)
h = findobj('gca','Type','patch');
set(h,'FaceColor','w','EdgeColor','k')
title('Error Distribution for Validation Set (Polynomial GMDH Model)');
legend('Validation set')
xlabel('Error')
ylabel('Frequency')
set(gcf,'color','white')
```

![](img/daa8dcd2f00ff4b3696b74df18c75074_138_0.png)

图 B.7. 测试集性能（直方图-误差分布）。

测试集的直方图如图 B.7 所示。此部分的代码如下。

```
% plotting the histogram of the errors for testing set:
%
figure;
histfit(Etc1,10)
xlabel('Error');
set(findobj(gca,'Type','patch'),...
'FaceColor','w','EdgeColor','k')
title('Error Distribution for Testing Set (Polynomial GMDH Model)');
legend('Testing set')
xlabel('Error');
ylabel('Frequency')
set(gcf, 'color', 'white')
hold
```

估计每个集的残差为检查每个单独数据集的模型性能提供了一种宝贵的图形方法。将计算训练、验证和测试的残差值。训练集的残差如图 B.8 所示。此部分的代码如下。

![](img/daa8dcd2f00ff4b3696b74df18c75074_139_0.png)

图 B.8. 训练集性能（残差-误差分布）。

```
% Estimating the residuals for training set:
% -----------------------------------------------------------
figure
Erro1 = Yqtr-Ytr;
plot(Erro1,'ro');
grid off
set(gcf,'color','white')
title('Error Distribution for Training Set (Polynomial GMDH Model)')
legend('Training Set')
xlabel('Data Point No')
ylabel('Errors')
hold
```

验证集的残差如图 B.9 所示。此部分的代码如下。

```
% Estimating the residuals for validation set:
% -----------------------------------------------------------
figure
Erro1 = Yqval-Yv;
plot(Erro1,'ro');
grid off
set(gcf,'color','white')
title('Error Distribution Graph for Validation Set (Polynomial GMDH Model)')
legend('Validation Set')
xlabel('Data Point No')
ylabel('Errors')
hold
```

![](img/daa8dcd2f00ff4b3696b74df18c75074_140_0.png)

图 B.9. 验证集性能（残差-误差分布）。

测试集的残差如图 B.10 所示。此部分的代码如下。

```
% Estimating the residuals for testing set:
% ============================================
figure
Errorrt1 = Yqtest-Ytest;
plot(Errorrt1,'ro');
grid off
set(gcf,'color','white')
title('Residual Graph for Testing Set (Polynomial GMDH Model)')
xlabel('Testing Set')
xlabel('Data Point No')
ylabel('Errors')
```

剩余的统计分析可以从其数学描述中提取，如下所示：

![](img/daa8dcd2f00ff4b3696b74df18c75074_141_0.png)

图 B.10. 测试集性能（残差-误差分布）。

### 最小绝对百分比相对误差:

\( E_{min} = \min_i |E_i|. \)

### 最大绝对百分比相对误差:

$E_{max} = \max_i |E_i|.$

### 均方根误差（RMSE）:

它衡量围绕零偏差的数据离散程度，定义如下:

$RMSE = \left[ \frac{1}{n} \sum_{i=1}^n E_i^2 \right]^{0.5} .$

### 标准差（STD）:

它是离散程度的一种度量，表示为:

$STD = \sqrt{\left[ \left( \frac{1}{(m-n-1)} \right) \sum_{i=1}^m \left[ \left\{ \frac{(\Delta P_{act} - \Delta P_{est})}{\Delta P_{act}} \right\} 100 \right]^2 \right]}$

其中 $(m - n - 1)$ 表示多元回归中的自由度。标准差越小，表示散射程度越小。

### 相关系数（R）:

它表示回归分析中减少标准差的成功程度，定义如下:

\( R = \sqrt{1 - \frac{\sum_{i=1}^n [(\Delta P)_{act} - (\Delta P)_{est}]}{\sum_{i=1}^n [(\Delta P)_{act} - \overline{\Delta P}]}} \)

其中

\( \overline{\Delta P} = \frac{1}{n} \sum_{i=1}^n [(\Delta P)_{act}]_i \)

三个“R”值的范围在 0 到 1 之间。越接近 1 的值表示完全相关，而 0 表示自变量之间完全无相关。

```
% Training set:
% -----------------------
% Determining the Maximum Absolute Percent Relative Error
MaxErr1 = max(abs(Et1));
```

```
% Evaluating the average error
Etavg1 = 1/z*sum(Et1);
```

```
% Evaluating the standard deviation
STDT1 = std(Error1);
```

```
% Determining the Minimum Absolute Percent Relative Error
MinErr1 = min(abs(Et1));
```

```
% Evaluating Average Absolute Percent Relative Error
% ---------------------------------------------------
AAPET1 = sum(abs(Et1))/z;
```

```
% Evaluating Average Percent Relative Error
% ---------------------------------------------------
APET1 = 1/z*sum(Et1);
```

```
% Evaluating Root Mean Square
%
RMSE1 = sqrt(sum(abs(Err1).^2)/z);
```

验证集和测试集也可以进行相同操作。

最后一步是验证 GMDH 模型能否预测真实的物理行为，这意味着它不是在记忆数据模式，而是通过训练来学习。为此，必须通过在最小值和最大值之间变化输入参数（创建合成数据）且仅更改一个参数并评估目标输出来进行趋势分析。由于模型是使用相同的数据集训练的，因此预计它会给出正确的行为。

此步骤可以通过使用 linspace 函数来完成：

```
%-----------------------------------------------------------
% Simulation: Variation of Length of the Pipe while fixing the other
parameters
%-----------------------------------------------------------
% Length of the Pipe variation
%-----------------------------------------------------------
%linspace(133,130,10); %WELLHEAD TEMPERATURE [min=63
max=186 mean=134.752]
linspace(2000,2000,10); %GAS rate [min=1978 max=19024 mean=76222]
linspace(1527,1527,10); %WATER RATE [min=0.0 max=8335 mean=1527]
linspace(3920.3,18290.3,10); %OIL FLOWRATE [min=2200 max=24600
mean=19220.0]
linspace(500,26700,10); %LENGTH OF THE PIPE [min=500 max=26700
mean=11437]
linspace(7,7,10); %DIAMETER OF THE PIPE [min=6.065 max=10.02 mean=8.6]
linspace(44.6,44.6,10); %ANGLE OF DEVIATION [min=52 max=208 mean=44.6]
linspace(316.8,316.8,10); %WELLHEAD PRESSURE [min=160 max=540
mean=321.6]
```

上一步骤用于生成合成数据。

```
% Now simulate
(Yq_length) = gmdhpredict(model, pst);
% Plot Figures for Length of the Pipe variation
figure
p1=plot(p1(:,1),Yq_length(:,1),'-rs');
set(gca,'Ygrid','off','Xgrid','off')
set(gca,'FontSize',12,'LineWidth',2);
```





set(pr1,'LineStyle','-','LineWidth',1.5,'Color','k','MarkerSize',6)
xlabel('Length of the Pipe (ft)','Fontsize',12)
ylabel('Pressure Drop (psia)','Fontsize',12)

在得出最终模型有效的结论之前，必须重复此步骤，直到通过更改 `gmdhbuild.m` 中的训练参数获得所需的实际行为。

## B 部分

## 混合 GMDH 系统

本页故意留空

## MATLAB 中基于 GMDH 的多项式神经网络算法

Elaine Inácio Bueno, Iraci Martinez Pereira 和 Antonio Teixeira e Silva

### 1. 数据处理组方法与神经网络在实验反应堆温度传感器监测中的应用

#### 1.1. 引言

由于生产过程对质量、可靠性和安全性的需求不断增加，对监测与故障诊断研究的鼓励日益增强。这种兴趣是合理的，因为某些工业过程（如化工行业、发电厂等）非常复杂。在这些过程中，由于某些意外变化导致的生产中断，除了造成经济损失、增加损坏设备维修成本外，还会危及操作人员的安全。基于这两点（经济损失和操作人员安全），实施监测与诊断系统变得必要 [11,16,2,3]。

核电厂需要持续观察大量变量；此外，有必要保证性能和安全性。在故障期间，操作人员通过仪表读数接收大量信息。由于在短时间内信息量激增，操作人员被迫在压力条件下做出一些决策，因此在某些情况下故障诊断变得困难。许多使用人工智能的技术已被应用于监测与故障诊断，目的是帮助核电厂操作人员，包括模糊逻辑 [7]、人工神经网络 (ANNs) [14,15]、数据处理组方法 (GMDH) [12,15]、遗传算法 (AGs) [13,14]。使用这些技术是合理的，因为可以在不使用代数方程的情况下对过程进行建模 [18]，只需使用包含工厂信息的数据库即可。

在使用 ANNs 的应用中，存在许多关于适当变量输入选择的问题。控制室中有数百个受监测变量，指示工厂的运行状态。因此，正确的变量选择很重要，以便选择包含使用 ANN 进行工厂监测所需信息的尽可能少的变量数量。有时，有必要使用专家知识来进行适当的变量输入选择，或者使用不同的先前变量组合进行大量测试，直到达到优异结果。因此，拥有一种无需使用专家知识即可在 ANN 中使用的自动输入选择方法将非常有趣。所获得的结果将是使用输入变量较少的 ANN、更快的训练时间，并放弃使用专家知识来完成这项工作 [17]。

GMDH 算法可用于自动输入变量选择。GMDH 是一种归纳传播的自组织算法，允许从数据库中获得系统的数学模型 [4]。

本工作的目的是将 GMDH 和 ANN 技术结合用于 IPEN 实验反应堆温度传感器监测。GMDH 将用于自动变量选择，神经网络用于建模系统。监测模型通过使用由理论反应堆模型生成的数据库，以离线形式进行多次计算机仿真来实现 [6]。已提及的两种技术之前已分别使用 [1,5]，证明了其应用可行性。

### 2. 数据处理组方法 — GMDH

Ivakhnenko 提出的 GMDH 算法是一种用于预测系统状态、控制器输出和执行器功能的代数方法 [4]。他对许多类型的数学模型需要关于系统的知识（这些知识通常无法找到）这一事实感到沮丧。例如，在渔业建模中，建模者可能需要知道某些鱼类的迁徙模式或某些年龄组的生育水平。如果建模者被迫对这些变量进行随意猜测，他们很难期望生产出在预测方面具有高度可靠性的模型。有必要开始构建纯粹客观的模型：换句话说，直接表征数据的模型。

通常，可用数据是我们系统的输入和输出变量，由输入变量矩阵 $X = \{x_{ij}\}$、输出变量向量 $Y = \{y_i\}$ 表示，其中 $i = 1, 2, ..., n$，$j = 1, 2, ..., m$，$n$ 是观测总数，$m$ 是输入变量总数：

```
$$X = \begin{bmatrix} x_{11} & x_{12} & \cdots & x_{1m} \\ x_{21} & x_{22} & \cdots & x_{2m} \\ \cdots & \cdots & \cdots & x_{ij} \\ \vdots & \vdots & \vdots & \vdots \\ x_{n1} & x_{n2} & \cdots & x_{nm} \end{bmatrix}, \quad Y = \begin{bmatrix} y_1 \\ y_2 \\ \vdots \\ y_i \\ \vdots \\ y_n \end{bmatrix}.$$
```

GMDH 算法的详细信息以及预测 y 作为 $\{x_1, x_2, ..., x_m\}$ 函数的系统程序如下。

第一步是取 X 矩阵的两列并构建以下回归多项式。该过程对所有可能的组合重复，其中 p 和 q 是

![](img/daa8dcd2f00ff4b3696b74df18c75074_150_0.png)

矩阵 X 的列。图 2.1 显示了一个典型的计算节点，图 2.2 显示了 GMDH 算法某一层的计算。

![](img/daa8dcd2f00ff4b3696b74df18c75074_150_1.png)

Fig. 2.1. GMDH 模型结构的一个节点。该节点使用二阶多项式传递函数。

Fig. 2.2. GMDH 算法某一层的计算。

```
$$y_i = a_{pq} + b_{pq} x_{ip} + c_{pq} x_{iq} + d_{pq} x_{ip}^2 + e_{pq} x_{iq}^2 + f_{pq} x_{ip} x_{iq},$$
$$
\begin{cases}
p = 1, 2, \dots, m, & p \neq q, \\
q = 1, 2, \dots, m, & q > p, \\
i = 1, 2, \dots, n.
\end{cases}$$
(2.1)
```

对于自变量（X 矩阵的列）的每个组合，我们将找到一组回归系数，从而得到系数矩阵 C。由于我们有 m 个输入变量，将有 m(m - 1)/2 种不同的输入变量组合，从而得到系数矩阵 C 的 m(m - 1)/2 行：

```
$$C = \{a_{pq}, b_{pq}, c_{pq}, d_{pq}, e_{pq}, f_{pq}\},$$
$$
\begin{cases}
p = 1, 2, \dots, m, & p \neq q, \\
q = 1, 2, \dots, m, & q > p.
\end{cases}$$
```

对于系数的每个组 \(C_{pq}\)（即系数矩阵 \(C\) 的一行），我们在每个 \(n\) 个数据点上评估多项式以计算新的估计值 \(z_{ipq}\)：

\(z_{i,pq} = a_{pq} + b_{pq}x_{ip} + c_{pq}x_{iq} + d_{pq}x_{ip}^2 + e_{pq}x_{iq}^2 + f_{pq}x_{ip}x_{iq}.\) (2.2)

我们对所有系数组和 \(n\) 个数据点重复此评估，生成一个新矩阵 \(Z\)（称为新一代变量），其中每个 \(j\) 对应一对 \((p, q)\)

\(Z = \{z_{ij}\}, \begin{cases} i = 1, 2, ..., n, \\ j = 1, 2, ..., m(m-1)/2, \end{cases}\)

\(Z = \begin{bmatrix} z_{11} & z_{12} & \cdots & \cdots & z_{1,m(m-1)/2} \\ z_{21} & z_{22} & \cdots & \cdots & \cdots \\ \cdots & \cdots & \cdots & z_{ij} & \cdots \\ \vdots & \vdots & \vdots & \vdots & \vdots \\ z_{n1} & z_{n2} & \cdots & \cdots & z_{n,m(m-1)/2} \end{bmatrix}.\)

应将这些新变量解释为比原始一代（\(X\) 矩阵）具有更好可预测性属性的新改进变量。

下一步是将 \(Z\) 的每一列与因变量 \(Y\) 进行比较。也就是说，对于 \(Z\) 的每一列 \(j\)，我们计算均方根值 \(r_j\)：

\(r_j^2 = \frac{\sum_{i=1}^n (y_i - z_{ij})^2}{\sum_{i=1}^n y_i^2}. \quad j = 1, 2, ..., m(m-1)/2.\) (2.3)

我们按 \(r_j\) 递增顺序对 \(Z\) 的列进行排序，然后选择满足某些预定义标准的 \(Z\) 列（例如 \(r_j < R\)，其中 \(R\) 是最小残差值）。应注意，保存的变量数量（记为 \(m_1\)）可以等于、小于或大于原始数量 \(m\)。

这个新矩阵 \(Z\) 将替换原始矩阵 \(X\)。我们将像之前一样从这些新变量中组合它们。也就是说，我们计算 y 与这些新变量（每次两个）之间的所有二次回归方程。这将给我们一组新的 \(m_1(m_1 - 1)/2\)



![](img/daa8dcd2f00ff4b3696b74df18c75074_152_0.png)

用于从新变量预测 $y$ 的回归方程。我们现在从新估计中选择最佳方案，根据所选方程生成新的自变量以替换旧变量，并组合这些新变量的所有配对。我们继续此过程，直到回归方程的预测能力开始不如之前的方程。这是因为我们要用一组新的独立观测值来检验回归方程。换句话说，模型将开始变得过度指定。停止后，我们从该代中选择最佳的二次多项式。

图 2.3 说明预测值会依次传播到算法的更高层，并在连续阶段中不断改进。在近似的每个阶段，$z_{ipq}$ 由该层的输入信号对形成，预测变量的新值成对传播到下一层。迭代持续进行，直到给定输出变量的预测值与测量值之间的均方误差小于所需值。训练期间 GMDH 算法的停止准则如图 2.4 所示。

我们得到的是对 $y$ 的估计，它是两个变量的二次函数，而这两个变量本身又是另外两个变量的二次函数，以此类推。换句话说，如果进行必要的代数替换，我们将得到形式非常复杂的多项式：

![](img/daa8dcd2f00ff4b3696b74df18c75074_153_0.png)

图 2.4. 训练期间 GMDH 算法的停止准则。

$$y = a + \sum_{i=1}^m b_i x_i + \sum_{i=1}^m \sum_{j=1}^m c_{ij} x_i x_j + \sum_{i=1}^m \sum_{j=1}^m \sum_{k=1}^m d_{ijk} x_i x_j x_k + \cdots$$ (2.4)

公式 (2.4) 中的多项式称为 Ivakhnenko 多项式 [4]。

多项式函数集（公式 (2.1））通常足以找到一些感兴趣的关系。各项的函数形式选择取决于系统的物理特性。对于关系形式为有理函数近似的情况，多项式回归方程不够充分。与其提高多项式回归的阶数，不如将公式 (2.1) 的表述推广，以包含输入变量的有理函数和其他非线性函数 [6]。

开发了一种算法来选择公式 (2.4) 各项的不同组合。以系统方式测试所有可能的项组合，例如一对一、两对两、三对三等。

GMDH 方法包括一种代数方法，用于估计系统状态、控制器输出和执行器功能 [9,10]。该方法论可以被视为一种自组织的归纳传播算法，应用于解决许多复杂的实际问题。此外，可以通过观察数据样本来获得过程的数学模型，该模型将用于识别和模式识别，甚至用于描述过程本身。

使用 GMDH 算法构建的网络是一种自适应、受监督的学习模型。多项式网络的架构在训练过程中形成。节点激活函数基于任意阶的初等多项式。此类网络如图 2.5 所示。

![](img/daa8dcd2f00ff4b3696b74df18c75074_154_0.png)

图 2.5. 具有 n 个输入和 k 层的自组织 GMDH 结构。

该方法通过选择程序，并根据提供的准则从一组候选模型中选择模型，来解决模型改进的多维问题。大多数 GMDH 算法使用参考多项式函数。输入与输出之间的一般连接可以用 Volterra 级数函数表示，它是 Kolmogorov-Gabor 多项式的离散类比，如公式 (2.5) 所示：

$$y = a + \sum_{i=1}^m b_i x_i + \sum_{i=1}^m \sum_{j=1}^m c_{ij} x_i x_j + \sum_{i=1}^m \sum_{j=1}^m \sum_{k=1}^m d_{ijk} x_i x_j x_k + \cdots,$$ (2.5)

其中，$\{x_1, x_2, x_3, ...\}$ 为输入，$\{a, b, c, ...\}$ 为多项式系数，$y$ 为节点输出。

输入矩阵的列可以独立变化；此外，有限差分的函数形式或项也可用于其他非线性参考函数。该方法仍允许同时找到模型结构以及输出系统对最重要输入系统值的依赖关系。

#### 2.1. GMDH 算法的一般描述

本节将描述基本 GMDH 算法的实现。以下过程用于给定的 $m$ 个自变量 $\{x_1, x_2, ..., x_m\}$ 的 $n$ 个观测值及其相关的因变量矩阵 $\{y_1, y_2, ..., y_n\}$ [4]。

- 将数据分为两个子集：一个用于训练，另一个用于测试。

- 使用公式 (2.6) 计算回归多项式，针对训练集中每对输入变量 $x_i$ 和 $x_j$ 及其相关输出 $y$，使其最能拟合训练集中的因变量观测值 $y$。从观测值中，将从观测值计算出 $m(m-1)/2$ 个回归多项式。

$$y = A + Bx_i + Cx_j + Dx_i^2 + Ex_j^2 + Fx_ix_j.$$ (2.6)

- 对每次回归，对所有 $n$ 个观测值计算多项式。将这些 $n$ 个新观测值存储到新矩阵 $Z$ 中。$Z$ 的其他列以类似方式计算。$Z$ 矩阵可以解释为比原始代 $x_1, x_2, ..., x_m$ 具有更好预测能力的新改进变量。

- 筛选出最后的有效变量。算法对 Z 矩阵的每一列在测试数据集上计算均方根值（正则性准则 — \(r_j\)）。正则性准则由公式 (2.7) 给出

\(r_j^2 = \frac{\sum_{i=1}^{nt} (y_i - z_{ij})^2}{\sum_{i=1}^{nt} y_i^2}.\) (2.7)

- 按 \(r_j\) 递增顺序对 Z 的列进行排序，然后选择满足 \(r_j < R\)（R 是用户指定的某个值）的 Z 列，以替换 X 的原始列。

- 上述过程重复进行，并获得新的代，直到该方法开始对数据集过拟合。可以绘制每代中计算出的最小 \(r_j\) 值，并将其与最近一代的最小 \(r_j\) 值进行比较，观察其是否开始呈上升趋势。

### 3. 人工神经网络

ANN 是一种由简单处理单元组成的大规模并行分布式处理器，天然适合存储经验知识并使其可用。网络通过学习过程从环境中获取知识，该过程基本上负责调整突触权重以适应环境接收到的刺激。神经网络的基本元素是神经元，它具有多个输入和一个输出，如图 3.1 所示。在神经元中可以识别三个基本元素：一组突触，其中连接到神经元 \(k\) 的突触 \(j\) 输入处的信号 \(x_j\) 乘以突触权重 \(w_{kj}\)；一个加法器，用于对由神经元各自突触加权的输入信号求和；以及一个激活函数，用于限制神经元输出的幅度。神经元还包括外部施加的偏置，记为 \(b_k\)，其作用是根据其正负分别增加或降低激活函数的净输入 [8, 9]。

在本工作中，采用了多层感知器（MLP）神经网络架构。在这种架构中，所有神经信号

![](img/daa8dcd2f00ff4b3696b74df18c75074_157_0.png)

图 3.1. 神经元模型。

从输入层向前通过每个网络层传播到输出层。某一层中的每个神经元从其前一层的神经元接收输入，并将其输出发送到其后续层的神经元。训练使用误差反向传播算法进行，该算法涉及一组连接权重，这些权重基于梯度下降法进行修改，以最小化所需输出值与网络产生的输出信号之间的差异

\( E = \frac{1}{2} \sum_{m=1}^{m} (y_{dj}(n) - y_j(n))^2, \quad (3.1) \)

其中，E 是均方误差，m 是输出层中的神经元数量，ydj 是目标输出，yj 是实际输出，n 是迭代次数。

### 4. IPEN 研究反应堆 IEA-R1

IPEN 核研究反应堆 IEA-R1 是一种池型反应堆，使用水作为冷却和慢化功能，并使用石墨和铍作为反射层。其首次临界发生在 1957 年 9 月 16 日。此后，其额定运行功率为 2 MW。1997 年进行了一次现代化过程，将功率提高到 5 MW，全周期运行时间为 120 小时，以提高其放射性同位素生产能力。图 4.1 显示了 IPEN 核研究反应堆 IEA-R1 的流程图。





![](img/daa8dcd2f00ff4b3696b74df18c75074_158_0.png)

图 4.1. IEA-R1 实验反应堆示意图。

#### 4.1. IEA-R1 数据采集系统

IPEN 反应堆数据采集系统（DAS）监测 58 个运行变量，包括温度、流量、液位、压力、核辐射、核功率和控制棒位置（表 4.1）。DAS 存储所有监测工艺变量的时间历史记录，且不干扰反应堆控制。

### 5. IEA-R1 理论模型

IEA-R1 理论模型是使用 Matlab 工具箱 GUIDE（图形用户界面开发环境）开发的。系统工艺方程基于 IEA-R1 的质量和能量存货平衡，并考虑了长度、管道直径、流量、温度和压力降等物理和运行方面。

| 变量 | 描述 |
| :--- | :--- |
| Z1 | 控制棒位置 [0–1000 mm] |
| Z2-Z4 | 安全棒 1、2 和 3 位置 [0–999 mm] |
| N2-N4 | % 功率（安全通道 1、2 和 3）[%] |
| N5 | 对数功率（对数通道）[%] |
| N6-N8 | % 功率 [%] |
| mp | 主回路流量 [gpm] |
| ms | 副回路流量 [gpm] |
| C1-C2 | 水池水导电率 [µmho] |
| L1 | 水池水位 [%] |
| R1M3-R14M3 | 核剂量率 [mR/h] |
| T1-T3 | 水池水温 [°C] |
| T4-T6 | 衰减罐进出口温度 [°C] |
| T5 | (T4-T3) [°C] |
| T7 | 主回路出口温度（换热器 A）[°C] |
| T8-T9 | 副回路进出口温度（换热器 A）[°C] |
| T10 | 主回路出口温度（换热器 B）[°C] |
| T11-T12 | 副回路进出口温度（换热器 B）[°C] |
| T13-T14 | 泵房泵 B101-A 和 B102-A 温度 [°C] |
| T15-T16 | 冷却塔 A 和 B 温度 [°C] |
| T17 | 泵房涡轮压缩机温度 [°C] |
| T18-T19 | 不间断电源温度 –220 V 和 440 V [°C] |
| T20-T24 | 室温 [°C] |

IEA-R1 理论模型执行以下任务：

- 在不同反应堆运行条件下生成数据；
- 使用图形界面以简便快捷的方式设置输入变量值；
- 设置输入变量的噪声电平；
- 从列表中选择故障变量；
- 以动态方式可视化结果。

界面布局设计得类似于反应堆工艺流程图。图 5.1 显示了程序界面。反应堆芯被表示为浸没在水池中。温度 T1、T2 和 T3 分别是芯上方靠近水池表面、中部高度和靠近芯处的温度。核功率

![](img/daa8dcd2f00ff4b3696b74df18c75074_160_0.png)

图 5.1. 用于计算 IEA-R1 核反应堆模型变量的程序界面。

是输入数据，核功率 100% 对应最大运行功率 5 MW。

界面中表示了反应堆冷却剂系统。主回路水流经反应堆燃料元件，并通过芯下方的喷嘴离开水池。然后，水流经衰减罐：T4 是衰减罐进口温度，T6 是出口温度。B101-A 是主回路泵。界面中也表示了换热器。T7 是换热器出口温度（主回路侧）。主回路流量由 mp 流量计测量。主回路水从换热器流出，然后返回水池。副回路由换热器的副侧部分表示。副侧泵和冷却塔未表示。T8 是换热器副侧进口温度，T9 是其出口温度。副回路流量由 ms 流量计测量。温度和流量的单位与反应堆数据采集系统中使用的相同，即摄氏度和加仑每分钟。

界面显示根据核功率和换热器主侧热平衡计算得出的反应堆热功率（MW）。

开发的模型允许用户通过从所有模型变量列表中选择故障变量，向某个变量添加故障。列表的第一个选项是“无故障”，表示正常运行条件。此选项用于模拟故障仪表，例如漂移的温度传感器或故障的阀门执行器。

还可以设置输入变量的噪声电平。选择此选项后，将打开一个新窗口，用户可以在其中指定变量 T3（芯进口温度）、T8（换热器进口温度——副回路）、主回路和副回路流量的噪声电平（%）。由于其他温度值是根据输入变量计算得出的，其他变量产生的噪声是输入变量噪声的结果。此选项可用于模拟仪表通道电子设备中的故障和毛病以及嘈杂环境。

用户可以通过定义总点数和时间步长来定义时间间隔，模型将在给定运行条件下计算变量。在这种情况下，程序计算一个点，刷新数值，然后重新开始计算下一个点。

用户直接在界面可编辑对话框中定义温度、流量或核功率的所需变量值。输入变量值、噪声电平、故障条件和数据点数量后，按下“计算”按钮启动程序，程序根据质量和能量存货平衡方程计算热功率。

函数 calculate 执行以下任务：

- 读取并加载屏幕上的变量值；
- 验证哪个变量包含故障；
- 根据定义的值向变量 T3、T8 以及主回路和副回路流量添加噪声；
- 使用 T3、T4 和主回路流量值计算反应堆芯给出的热功率；
- 计算换热器主侧和副侧的热功率；
- 刷新屏幕上的计算值；
- 将所有值放入数据矩阵中，其中列为变量值 T1、T2、T3、T4、T6、T7、T8、T9、ms、mp、核功率，行对应数据点数量；
- 创建显示生成数据的图表。

### 6. 监测与故障检测模型

使用 GMDH 和神经网络开发了温度传感器监测系统。使用了 GMDH 算法的第一步，即 Z 矩阵，以从数据样本观测中获得过程估计。该 Z 矩阵可在第 1 层（图 2.3）中获得；此外，Z 矩阵包含对数据样本的更好估计，将用于训练 ANN。因此，由于 Z 矩阵，无需使用知识专家。图 6.1 显示了方法论的实现。

数据库从 IEA-R1 研究反应堆的理论模型中获得。通过将核功率变量（Pot）从 5% 变化到 100%，步长为 5%，在所考虑的功率范围内每个条件取 20 个模式，总计 400 个模式，获得了数据样本。向变量 T3（反应堆芯上方冷却剂温度）添加了 0.4% 的噪声，向变量 mp（主回路流量）添加了 1% 的噪声。为防止过拟合，使用了早停法，该方法建议将数据库分为三个子集：训练集（60%）、验证集

![](img/daa8dcd2f00ff4b3696b74df18c75074_163_0.png)

图 6.1. 方法论实现。

（20%）和测试集（20%）。训练集用于比较不同模型。

使用了具有三层的多层感知网络：一个输入层、一个隐藏层和一个输出层。输入层由 10 个神经元组成，其激活函数为线性；隐藏层由 10 个神经元组成，其激活函数为双曲正切。输出层由一个表示网络输出的神经元组成。图 6.2 显示了多层感知网络的 3 层连接以及使用 Matlab 进行的神经网络训练结果。

为开发温度传感器监测，有必要创建两个主要文件夹：GMDH + ANNs 和 ANNs。复制上一节中描述的文件以执行第 7 节描述的测试。

这项工作的第一步是使用 GMDH 算法获得更好的数据库估计（Z 矩阵）。代码（参见第 7 节）展示了其执行方式。

然后将 Z 矩阵用作 ANN 的输入。隐藏层中的神经元数量从 1 变化到 10，并根据残差值选择最佳模型，残差值按 Eq. (6.1) 所示计算：

```
residual = (|ydj(n) - yj(n)|/ydj(n)). (6.1)
```

图 6.3 显示了 T3 变量（反应堆芯上方冷却剂温度）的监测结果，图 6.4 显示了在



![](img/daa8dcd2f00ff4b3696b74df18c75074_164_0.png)

图 6.2 多层感知器网络连接及神经网络训练结果。

T8 变量（二级回路入口温度）。在两个图中，结果显示仅使用 ANN 获得的结果，其目的是研究当使用 GMDH 算法来获得输入变量的更好估计（换句话说，对 ANNs 进行输入变量选择）时所获得的改进。

可以看出，在 T3 和 T8 监测的两种情况下，使用 GMDH 算法作为输入选择变量获得的结果，明显优于利用专家知识训练 ANNs 获得的其他结果。

### T3 监测

![](img/daa8dcd2f00ff4b3696b74df18c75074_165_0.png)

图 6.3. 使用输入选择方法进行 T3 监测。

### T8 监测

![](img/daa8dcd2f00ff4b3696b74df18c75074_165_1.png)

图 6.4. 使用输入选择方法进行 T8 监测。

表 6.1 汇总了使用 GMDH + ANNs 和仅使用 ANNs 在温度传感器监测中获得的结果。可以看出，使用混合方法获得的残差优于仅使用 ANNs 方法获得的结果。

## 表 6.1. 使用不同方法的平均残差（%）。

平均残差（%）

| 温度传感器监测 | GMDH + ANNs | ANNs | GMDH |
|---|---|---|---|
| T1 | 0.2257 | 0.4821 | 0.0137 |
| T2 | 0.1920 | 0.5142 | 0.0144 |
| T3 | 0.2706 | 0.9822 | 0.0091 |
| T4 | 0.2380 | 0.8297 | 0.0053 |
| T6 | 0.2344 | 0.5924 | 0.0053 |
| T7 | 0.1896 | 1.0946 | 0.0131 |
| T8 | 0.1455 | 1.5001 | 0.0017 |
| T9 | 0.2042 | 0.7424 | 0.0141 |

### 7. 结果

#### 7.1. 使用 GMDH 和神经网络进行温度传感器监测的 MATLAB 代码

这些代码是使用 Matlab (R2010a) 软件的神经网络工具箱开发的。需要使用以下文件：gmdh_lear1_2014.m（主程序）、GMDH2lear1.m（MATLAB 函数）、datos.mat（数据库）和 rede1.m（用于训练神经网络）。

文件 gmdh_lear1_2014.m 是本工作的主程序，将用于获取 Z 矩阵，即更好的数据库估计。下面的代码展示了其执行方式。

```
>>> clear all % Clear all the commands used in matlab software
>>> clear all % Clear all the windows used in matlab software
>>> load dados % Load the database
>> x = dados;
>>>
>> clear dados
```

数据库 x 是一个由 400 行和 11 列组成的矩阵。这些数据是根据 IEA-R1 理论模型生成的（参见第 5 章）。数据样本是通过将核功率变量（potnuc）从 5% 变化到 100%，步长为 5% 获得的，在所考虑的功率范围内每个条件取 20 个模式，总计 400 个模式。温度变量添加了 0.4% 的噪声，流量变量添加了 1% 的噪声。这些变量是典型的反应器运行噪声值。下一步是绘制数据库图（图 7.1）。

## 图 7.1. 本工作中使用的数据库。

```
>> plot(x);
>> legend('T1','T2', 'T3', 'T4', 'T6', 'T7', 'T8', 'T9', 'ms', 'sp',
nuclear power')
```

现在，有必要对数据库进行归一化。本工作中使用最大值和最小值进行归一化，归一化结果如图 7.2 所示。

```
>> MinVal = [20.0 20.0 20.0 20.0 20.0 20.0 20.0 10.0 20.0 0 0 0];
>> MaxVal = [45.0 45.0 45.0 45.0 45.0 45.0 45.0 40.0 45.0 2500.0 4000.0 100.0];
>> for counter = 1:size(x,1)
>>     xn(counter,:) = (x(counter,:)-MinVal)./(MaxVal-MinVal);
>> end
```

下一步是使用字符串保存结果，以便在必要时避免更改：

## 图 7.2. 归一化数据库。

```
>> a='save result2_GMDH';
>> c='coef incd camada_min';
>> todos='T1' : ...
    'T2' : ...
    'T3' : ...
    'T4' : ...
    'T6' : ...
    'T7' : ...
    'T8' : ...
    'T9' : ...
    'ms' : ...
    'mp' : ...
    'potnuc'];
```

下面的命令展示了如何获取 Z 矩阵：

```
>> for m = 1
>> b=todos{m};
>> d=[a b c];
>> y=xn(:,m); % Output: depends on the m value (see the string called
    'Z'todos' to know the m value
>> x=[xn(:,1:m) xn(:,m+1:11)]; %input
```

当 m = 1 时，输出（y）对应 T1 变量，m = 2 对应 T2，以此类推。此例程将对字符串“todas”中的所有变量执行（参见前面的代码）。

现在将其用作函数来评估 GMDH 算法。该函数将返回第 n 层的最小残差（rmin），其中 n = 1, 2, ..., 10；更好的数据库估计（novamatriz.z），将用作神经网络的输入，以及 GMDH 系数（coefs）和索引（参见文件 GMDH2lear1.m）

```
>> for camada=1:10 % refers to layer
>> [rmin,novamatriz.z,coefs,indice]=GMDH2lear1(x,y,camada);
```

第一步专门用于将数据库划分为训练集和测试集。下面的代码展示了其执行方式：

```
% First step: Divide the database in training and testing
>> [np,col]=size(x);
>> ka=1;
>> for j=1:2:np
>> for j=1:col
>> xtrain(ka,j)=x(i,j);
>> xtest(ka,j)=x(i+1,j);
>> end
>> ytrain(ka,1)=y(i);
>> ytest(ka,1)=y(i+1);
>> ka=ka+1;
>> end
>> end
```

之后，将根据公式 (2.4) 计算系数。应对所有 u 和 v 组合进行此操作。下面的代码展示了如何执行：

```
% Coefficients calculation according to equation
% A+Bu+Cv+Du^2+...
% It should be done by all the u and v combinations
% These combinations are counted by "cont"
cont=1;
for j=1:col
for k=j+1:col
for i=1:200 % Corresponding to the half of the database numbers of
points
u(i,1)=xtrain(i,j);
v(i,1)=xtrain(i,k);
utest(i,1)=xtest(i,j);
vtest(i,1)=xtest(i,k);
end
```

```
matrixx=[ones(size(u)) u v .*v .* u.*v]; % GMDH equation (see Farlow)
matrixtest=[ones(size(utest)) utest vtest utest .*vtest .*2 utest .*vtest];
```

```
Alpha=0.001;
coeficientes=inv(matrixx'*matrixx+eye(size(matrixx,2),size(matrixx,2))*Alpha)*matrixx'*ytrain;
```

```
coefs=[1:6,cont]=coeficientes;
ztrain = [matrixx'coeficientes]; %calculating to training
ztest = [matrixtest'coeficientes]; %Calculating to testing
```

这是由 u 和 v 组合获得的 z。由于矩阵列数等于 10，矩阵按此间隔编写。

请记住，矩阵大小应与 y 矩阵相同。

```
i=1;
z1(:,1)=[ztrain(i:i+9);ztest(i:i+9)];
z1(:,2)=z1;
z1(:,20:1)=z1;
```

```
for i=11:10:191
z1(:,1)=[ztrain(i:i+9);ztest(i:i+9)];
z2(1:20,1)=z1;
z3=[z3;z2];
end
```

```
z(:,:,cont)=z3;
clear z3;
```

```
res=abs(ztrain-ytrain);
restest=abs(ztest-ytest);
```

```
% Save the results obtained by the variables combination (only the
% residuals)
```

```
residuo_combinacao(cont)=sqrt((sum((y-z(:,:,cont)).^2))/sum(y.^2));
% This is the root mean square which is called as regularity criterion
cont=cont+1;
```

```
end
end
```

```
[rmin,contmin]=min(residuo_combinacao);%minimum residual for this layer
novamatriz=z(:,:,contmin);
[residuo_ordenado,indice]=sort(residuo_combinacao);
novamatrix=z(:,:,indice(1:10));
```

这是由文件 GMDH2lear1.m 评估的函数的结束。主程序 gmdh_lear1_2014.m 将从此点继续。

```
>> x=novamatriz.z;
>> rminimo(camada)=rmin;
>> coef(:,:,camada)=coefs;
>> indc(:,camada)=(indice)';
>> camada=camada+1;
>> end
```

此例程将持续运行，直到层（for camada 1:10）的值等于 10。下一步将保存输入（matrix_zT1）和输出（T1），它们是原始数据库的更好估计，并由 GMDH 多项式方程获得。

主程序将继续运行，直到 m 变量的值为 11，之前描述的所有步骤将重复。

```
>> [residuo_minimo,camada_min]= min(residuo);
>> save result_GMDH10caso1 coef indc camada_min
>> T1 = y;
>> save T1 T1
>> matrizT1 = novamatriz.z;
>> save matrizT1 matrizT1
>> end
```

#### 7.2. 神经网络训练

要执行网络训练，有必要加载文件 rede1.m。需要将文件：rede1.m、T1.mat 和 matriz_zT1.mat 放在同一目录中。下面的代码展示了其执行方式。

% 反向传播算法

第一步是加载输入和输出矩阵。文件 matriz_zT1 包含输入矩阵，T1 是输出向量。

```
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% Load database
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
clc
clear all
load matriz_zT1
```



p = matrizZT1';
clear matrizZT1
load T1
t = T1';
clear T1

在此之后，有必要创建神经网络。采用了MLP（多层感知机）架构，训练使用反向传播算法。输入层由10个神经元组成，其激活函数为线性；隐藏层由10个神经元组成，其激活函数为双曲正切；输出层由一个神经元组成。

```matlab
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% Number of neurons in the hidden layer
S1 = 10;
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% Neural network
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
net=newff(p,t,[S1]);
```

在训练神经网络之前，有必要初始化权重和偏置。以下命令执行此操作：

```matlab
net = init(net);
```

为防止过拟合，采用了早停法（Early Stopping）：训练（60%）、验证（20%）和测试（20%）。

```matlab
net.divideParam.trainRatio = 60/100; % Adjust as desired
net.divideParam.valRatio = 20/100; % Adjust as desired
net.divideParam.testRatio = 20/100; % Adjust as desired
```

```matlab
net.trainParam.goal = 0.00001; % Performance goal
net.trainParam.show = 4; % Epochs between displays
net.trainParam.epochs = 1000; % Maximum number of epochs to train
```

```matlab
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% Training
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
tic
[net,tr] = train(net,p,t);
```

```matlab
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%Testing
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
an = sim(net,p);
```

```matlab
toc
```

训练和测试神经模型后，有必要计算残差值，可通过以下方程获得：

```matlab
res = (abs(t-an)./abs(t))*100;
```

该方程将生成一个残差向量，因此使用了该向量的平均残差。

```matlab
y=mean(res);
plot(res)
legend('residual')
```

图7.3和图7.4显示了由公式(6.1)得到的残差，这意味着实际值与计算值之间的比较。

在此情况下，平均残差为0.1948%。

```matlab
save an;
```

```matlab
save net net;
```

![](img/daa8dcd2f00ff4b3696b74df18c75074_173_0.png)

图7.3. 神经网络训练期间获得的残差。

![](img/daa8dcd2f00ff4b3696b74df18c75074_174_0.png)

图7.4. 神经网络训练期间获得的残差。

最后，有必要保存测试仿真和神经网络结构。

#### 7.3. 仅使用神经网络进行传感器监控

需要以下文件：rede1.m（主程序）、def_input_output（MATLAB函数）和 dados.mat（数据库）。这些文件应位于同一目录中。

主程序是rede1.m。以下代码展示了如何执行温度传感器的监控：

```matlab
% Call the function which contains the database information
[input_output] = def_input_output;
```

此主程序将调用函数def_input_output.m，并执行以下代码：

```matlab
clear all
clc
load dados
dados = dados;
x = dados';
```

```matlab
clear dados
[m,n] = size(x)
```

第一步是加载数据库。之后，有必要使用最大值和最小值将数据库归一化到区间[0,1]：

```matlab
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% X T1
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
n = 1;
for n = 1:n
MinVal = [20.0];
MaxVal = [45.0];
for counter = 1:size(x,1)
xn(counter,:) = (x(counter,:) - MinVal)./(MaxVal-MinVal);
end
T1(m,n) = xn(m,n);
end
```

```matlab
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% X T2
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
n = 2;
for n = 1:n
MinVal = [20.0];
MaxVal = [45.0];
for counter = 1:size(x,1)
xn(counter,:) = (x(counter,:) - MinVal)./(MaxVal-MinVal);
end
T2(m,n) = xn(m,n);
end
T2(1,:) = [];
```

```matlab
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% X T3
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
n = 3;
for n = 1:n
MinVal = [20.0];
MaxVal = [45.0];
for counter = 1:size(x,1)
xn(counter,:) = (x(counter,:) - MinVal)./(MaxVal-MinVal);
end
T3(m,n) = xn(m,n);
end
T3(1:2,:) = [];
```

```matlab
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% T4
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
n = 4;
for n = 1:n
MinVal = [20.0];
MaxVal = [45.0];
for counter = 1:size(x,1)
xn(counter,:) = (x(counter,:) - MinVal)./(MaxVal-MinVal);
end
T4(m,n) = xn(m,n);
end
T4(:,4,:) = [];
```

```matlab
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% T5
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
n = 5;
for n = 1:n
MinVal = [20.0];
MaxVal = [45.0];
for counter = 1:size(x,1)
xn(counter,:) = (x(counter,:) - MinVal)./(MaxVal-MinVal);
end
T5(m,n) = xn(m,n);
end
T5(:,4,:) = [];
```

```matlab
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% T6
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
n = 6;
for n = 1:n
MinVal = [20.0];
MaxVal = [45.0];
for counter = 1:size(x,1)
xn(counter,:) = (x(counter,:) - MinVal)./(MaxVal-MinVal);
end
T6(m,n) = xn(m,n);
end
T6(:,5,:) = [];
```

```matlab
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% T7
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
n = 7;
for n = 1:n
MinVal = [20.0];
MaxVal = [45.0];
for counter = 1:size(x,1)
xn(counter,:) = (x(counter,:) - MinVal)./(MaxVal-MinVal);
end
T7(m,n) = xn(m,n);
end
T8(m,n) = xn(m,n);
end
```

```matlab
T9(:, :, :) = [];
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% T9
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
n = 8;
for n = 1:n
MinVal = [20.0];
MaxVal = [45.0];
for counter = 1:size(x,1)
xn(counter,:) = (x(counter,:) - MinVal)./(MaxVal-MinVal);
end
T9(m,n) = xn(m,n);
end
```

```matlab
T9(:, :, :) = [];
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% T10
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
n = 9;
MinVal = [0];
MaxVal = [2500.0];
for counter = 1:size(x,1)
xn(counter,:) = (x(counter,:) - MinVal)./(MaxVal-MinVal);
end
P(m,n) = xn(m,n);
end
```

```matlab
P(:,8,:) = [];
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% Power
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
n = 10;
for n = 1:n
MinVal = [0];
MaxVal = [4000.0];
for counter = 1:size(x,1)
xn(counter,:) = (x(counter,:) - MinVal)./(MaxVal-MinVal);
end
P(m,n) = xn(m,n);
end
```

```matlab
P(:,9,:) = [];
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% Power
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
n = 11;
for n = 1:n
MinVal = [0];
MaxVal = [100.0];
end
for counter = 1:size(x,1)
xn(counter,:) = (x(counter,:) -MinVal)./(MaxVal-MinVal);
end
Pot(m,n) = xn(m,n);
end
Pot(1:10,:) = [];
clear x m n
###############################################################################
```

现在，有必要将数据库分为输入矩阵和输出向量。

```matlab
%%%% Input
% Input
Input = [T2;T3;T4;T6;T7;T8;T9;ma;mp;Pot];
clear T2 T3 T4 T6 T7 T8 T9 ma mp Pot
save input input
%%%% Output
% Output
output = [T1];
clear T1
save output output
```

主程序rede1.m将从以下代码继续：

```matlab
% Call the function which contains the database information
% [input,output] = def_input(output);
%%%% Input and output definition
% Input and output definition
p = input;
t = output;
clear input
clear output
%%%% Number of neurons in the hidden layer
S1 = 10;
%%%% Neural network architecture
net=newff(p,t,S1);
net = init(net);
```





net.divideParam.trainRatio = 60/100; % 按需调整
net.divideParam.valRatio = 20/100; % 按需调整
net.divideParam.testRatio = 20/100; % 按需调整

net.trainParam.goal = 0.00001; % 性能目标
net.trainParam.show = 4; % 显示间隔的迭代次数
net.trainParam.epochs = 1000; % 训练的最大迭代次数

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% 训练
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
tic
[net,tr] = train(net,p,t);

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
% 测试
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
an = sim(net,p);
toc

res = (abs(t-an)./abs(t))*100;
y = mean(res)
plot(res)
legend('Residual')

平均残差为 0.3045%。

save an an
save net net

### 8. 结论与未来工作

提出了一种使用 GMDH 算法和人工神经网络（ANN）的方法。该方法应用于 IEA-R1 研究反应堆的传感器监测。GMDH 算法以两种不同的方式用于信息预处理。GMDH 算法用于计算原始数据库的更好估计值。该估计值（Z 矩阵）随后用作 ANN 的输入变量，以计算监测变量。使用 GMDH 作为 ANN 的输入选择方法所获得的结果，优于仅使用 ANN 和专家知识所获得的结果。

## 参考文献

- [1] Bueno, E. I. (2006) 人工神经网络在 IEA-R1 反应堆传感器监测与故障检测中的应用. 硕士论文, 圣保罗大学 — IPEN, 圣保罗, 第 98 页.
- [2] Clark, R. N. (1978) 仪器故障检测, IEEE Trans. Aerospace Electron. Syst., 14, 456–465.
- [3] Echendu, J. E. A. & Zhu, H. (1994) 检测过程仪表状态的变化, IEEE Trans. Instrum. Meas., 43, No. 2, 355–358.
- [4] Farlow, S. J. (1984) 建模中的自组织方法：GMDH 类型算法, Marcel Dekker, New York.
- [5] Gonçalves, I. M. P. (2006) 利用 GMDH 方法进行传感器故障检测的监测与诊断, 博士论文, 圣保罗大学 — IPEN, 圣保罗.
- [6] Gonçalves, I. M. P. & Ting, D. K. S. (2005) IPEN 研究反应堆 IEA-R1 的理论模型, 载于: INAC 2005 — 国际核能大西洋会议论文集 (CD-ROM).
- [7] Goode, P. V. (1995) 使用神经/模糊系统提取感应电机初始故障的启发式知识：第一部分 — 方法论, IEEE Trans. Indust. Electron., 42, No. 2, 131–138.
- [8] Haykin, S. (1999) 神经网络 — 全面基础, Prentice-Hall, USA.
- [9] Ivakhnenko, A. G. (1969) 自学识别与自动控制系统, Technika, Moscow.
- [10] Ivakhnenko, A. G. (1971) 复杂系统多项式理论, IEEE Trans. Systems Man and Cybernetics, SMC-1, No. 4, 364–378.
- [11] Maki, Y. & Lupian, K. A. (1997) 工业过程故障检测与诊断的神经网络方法, IEEE Trans. Control Syst. Technol., 5, No. 6, 529–541.
- [12] Puig, V. et al. (2007) 基于约束满足逆向测试的被动鲁棒故障检测 GMDH 神经网络方法, Eng. Appl. Artif. Intell., 20, 886–897.
- [13] Raymer, M. L. et al. (2000) 使用遗传算法进行降维, IEEE Trans. Evolutionary Computation, 4, No. 2, 164–171.
- [14] Rovitakis, G. A., Maniadakis, M. & Zervakis, M. (2004) 用于信号验证特征提取优化的混合神经网络/遗传算法方法, IEEE Trans. Syst. Man, Cybernet., 34, No. 1, 695–703.
- [15] Samanta, B. (2004) 使用人工神经网络和带遗传算法的支持向量机进行齿轮故障检测, Mech. Syst. Signal Process., 18, No. 3, 625–644.
- [16] Sydenham, P. H. & Thorn, R. (1993) 传感器性能评估策略, 载于: IEEE 仪器与测量技术会议记录, 第 353–358 页.
- [17] Uhrig, R. E. & Guo, Z. (1992) 使用遗传算法为神经网络选择输入, 国际遗传算法与神经网络组合研讨会, 第 223-234 页.
- [18] Zupan, J., Novic, M. & Ruisanchez, L. (1997) 分析化学中的 Kohonen 和反向传播人工神经网络, Chemometrics Intell. Laboratory Syst., 38, No. 1, 1-23.

本页故意留白

## 在 MATLAB 中使用修正的 Levenberg-Marquardt 技术设计 GMDH 模型

Maryam Pournasir Roudbaneh

### 摘要

系统识别技术被应用于基于给定输入-输出数据对未知及非常复杂系统的行为进行建模和预测。建模复杂系统的一个主要困难是研究人员将自身偏见引入模型的问题。Ivakhnenko [15] 提出了一种方法，该方法部分基于 Rosenblatt 感知机 [40]，允许研究人员在不假设系统内部工作原理的情况下构建复杂系统的模型。

数据处理组方法（GMDH）算法是一种自组织方法，可以克服人工神经网络（ANN）的一些实际局限性。Ivakhnenko 的 GMDH 算法构建了一种自组织模型（输入变量中的极高阶多项式），可用于求解预测、识别、控制综合及其他系统问题。

GMDH 被用来规避对所考虑过程数学模型的先验知识的了解困难。换句话说，GMDH 可以在没有特定系统知识的情况下对复杂系统进行建模。近年来，使用此类自组织网络使得 GMDH 类型算法在工程、科学和管理等广泛领域得到成功应用。

多输入单输出自组织网络输入与输出之间的因果关系可由无限 Volterra–Kolmogorov–Gabor（VKG）多项式表示。多层 GMDH 网络算法在节点中构建双变量激活多项式的层级级联，在叶子中构建变量。每一层由生成的节点组成，以特定的输入组合对作为其源。每个节点生成一组系数，该系数使用训练数据集进行估计。在 GMDH 中计算系数可能是该算法最困难且耗时的部分之一。然而，合适的拓扑结构和系数对模型性能有重大影响。GMDH 使用一种称为“线性最小二乘回归”的统计方法来计算系数的值。标准 Levenberg–Marquardt（LM）方法或阻尼最小二乘法是一种基于梯度下降法（GD）和高斯–牛顿（GN）方法的混合自适应方法，用于求解非线性最小二乘曲线拟合优化问题。

最近，LM 算法已被证明是确保非线性系统解快速收敛的宝贵手段。此处提出的算法共享现有 LM 方法的基本优势，如快速收敛和良好的实际鲁棒性。LM 迭代算法需要初始值来启动拟合过程。良好的参数初始化可实现快速可靠的模型/数据收敛。本研究是在一项主要工作的背景下开展的，该工作提出使用奇异值分解（SVD）来初始化 LM 方法中的参数。通过使用所提出的修正 LM 方法，计算时间大约减少了 40%。

进化方法（如遗传算法 GA）已被广泛用于神经网络设计的不同方面，因为它们能够在高度多峰和/或不可微的搜索空间中找到全局最优解。这种组合应用是通过使用 GA 进行最优选择来实现的



在确定进化种群中每个候选解的相关系数时，同时采用修正的LM方法以最优意义确定其架构。然而，在本工作中，架构和系数的同步设计分别采用GA和修正的LM技术进行。

为了说明GMDH-LM算法的优势，该算法已应用于一家马来西亚制造公司的库存控制问题。该模型使用系统时间、在制品、吞吐量、利用率、缺货、看板等待时间，并预测生产订单的平均等待时间。对基本GMDH算法和GMDH-LM算法进行了比较，结果表明该GMDH-LM建模结果的准确性极高，且处理时间合理缩短。

### 1. INTRODUCTION

人工神经网络（ANN）领域及其在现实世界问题中的应用在过去几十年中日益受到关注。其有益的领域包括经济学、医学、气象学、制造业、化学、金融市场等[44]。ANN旨在检查训练过程中提供的输入和输出，并研究因素之间的关系。然后，利用这些信息，神经网络用于预测一组近似相似输入的输出。由于它们不局限于发现线性关系，它们已逐渐被传统方法和面向统计的方法所取代[43]。

使用ANN进行数据分析具有多项优势。首先，当神经网络经过训练时，当提供未包含在初始学习阶段中的新数据时，其性能不会显著下降。其次，它们可以很好地管理低质量数据。此类数据问题可能由于测量错误或其他原因而发生。第三，与传统统计技术不同，呈现给神经网络的数据不需要强假设。最后，由于神经网络自行做出决策，它不要求用户确定变量的显著性。目前用于开发人工神经网络的大多数程序不需要为此目的确定权重。相反，它们训练网络针对特定输入响应理想输出，然后记录权重[2]。

“数据处理组方法”（GMDH）通过逐步对复杂模型进行排序，并在数据集的单独部分使用外部标准评估这些模型，采用自组织态度。GMDH旨在复杂系统建模中对多变量系统过程进行预测、近似和识别。它还涵盖“如果”场景后的决策支持、诊断和数据样本的模式识别[15]。更具体地说，GMDH方法有助于解决将多输入数据建模为单输出的问题。输入和输出变量之间的一般连接可以用Volterra函数级的复杂离散形式来表示。

尽管GMDH为系统建模和预测提供了系统程序，但它也存在许多局限性。一个障碍是神经元权重由二次多项式计算。这有助于找到前一层神经元之间的确切关系，甚至使最复杂的网络也易于理解。此外，该算法应在复杂性和准确性之间取得平衡。自GMDH问世以来，已开发出许多不同的方面来评估系数，以减轻标准GMDH算法造成的问题[9,10,31,37,39]。

使用Levenberg-Marquardt（LM）方法时，研究人员在计算GMDH-LM技术的系数时需要求解逆问题，在计算参数变化率时存在一些限制。此外，参数选择不当可能导致不合适的收敛或发散情况。收敛中的有效参数是一些优化研究人员可能忽略的变量，而它们通常对模型的收敛至关重要。

在本研究中，设计了一种改进的LM方法，以快速生成网络，具有最小的传播延迟，并涉及大量电路空间、内存或其他硬件资源。此外，引入了基于LM的混合建模，并与GMDH和其他传统方法进行了比较。该算法不需要任何关于最终网络结构的背景知识。

### 2. REVIEWED LITERATURE

GMDH的最初想法属于1972年的Shankar。后来，许多日本和波兰科学家发表了不同的GMDH变体；他们得出结论，该算法是解决AI问题的最佳方法，用于“识别”、“随机过程的短期和长期预测”以及“复杂系统中的模式识别”。

#### 2.1. Rationale for Hybrid Systems

为了进一步阐述“智能系统混合化”的理由，如果要解决人工智能中剩余的关键问题（不精确性、不确定性和模糊性、高维性），综合和集成方法是必不可少的。

如前所述，标准GMDH方法存在一些需要解决的问题。然而，在此过程中，许多研究尝试将GMDH与一些发展中的优化策略相结合。例如，在Iba等人[10]的一项研究中，尝试提出了GP-GMDH（遗传编程-GMDH）算法，证明该算法的功能相较于传统GMDH算法有所改进。最近，在遗传算法（GA）领域，GMDH的某些方面出现了许多进展。Robinson [39]明确指出，GMDH的缺点在于其不变的排列和特性，完全是确定性的，并且在寻找理想模型。然而，上述问题和局限性已通过采用多目标遗传算法（MOGA）来寻找潜在多项式的优化空间以优化GMDH性能而得到解决。使用完整的四阶多项式和GA来替代Ivakhnenko多项式，以发现最优的分式项。此外，由于此改进仅在分式项中定位最有利的项而不修改其排列，因此被归类为GMDH的术语优化（TOGMDH）。

Robinson还推荐了GMDH的结构优化（SOGMDH）。所提结构共同优化模型的条件和最终模型的组织。在该算法中，通过MOGA优化算法对大量可能模型进行广泛的随机搜索。SOGMDH利用TOGMDH中的部分描述形式，但允许模型在多个层中发展，通过让下一阶段中的几个不同的分式项相结合。两种算法都在回归和分类任务中经过检验，其中SOGMDH表现出准确性的显著提高。Nikolaev和Iba [30]通过生长阶段的最小二乘拟合改进了GMDH算法；他们还使用神经模糊技术优化了GMDH的结构。结果表明，他们版本的GMDH（phGMDH）在时间序列建模任务中优于“原始GMDH”、“神经模糊GMDH”和“传统MLP神经网络”。Nikolaev和Iba的phGMDH通过“反向传播算法”对权重进行进一步的梯度下降学习，提高了“高阶网络”的空间性能。Nariman-Zadeh等人[28]推荐了一种遗传算法（GA）和GMDH的混合体，其性能优于传统GMDH方法。它用于广义GMDH类型神经网络模型的最优设计，“GMDH神经网络对数值输入输出数据的建模与随后获得模型的非支配Pareto优化过程的综合应用，在发现有用且有趣的设计关系方面非常有前景"。

Kim和Park [17]为了构建预测模型，应用了多项式神经网络（PNN），并根据输入变量的数量和每个节点的多项式类型优化了PNN的预测性能。预测的性能



模型与统计回归模型和“自适应网络模糊推理系统”（ANFIS）进行了比较。结果表明，PNN 在预测和近似能力方面效率高且准确得多。Onwubolu 等人 [34] 提出了一种增强型 GMDH（e-GMDH），用于预测建模以确定“端铣刀具磨损”操作。他们基于输入数据和系数开发了二阶方程形式的预测模型。此外，“粒子群优化（PSO）技术”被应用于建立最优参数。结果表明，e-GMDH 优于多项式神经网络（PNN），并且比基本 GMDH 更灵活，后者即使对于简单问题也倾向于产生非线性预测器。

Onwubolu [32] 提出了一种微分进化（DE）与 GMDH 的另一种混合方法，明确表明该结构优于通用 GMDH 方法。在一项更近期的研究中，Onwubolu 等人 [34] 提出了一种粒子群优化（PSO）与 GMDH 的混合方法，他们证明该结构与传统 GMDH 相比效果显著更好。存在许多参数优化方法，但它们无法处理出现奇异性的复杂情况。训练结果表明，“梯度下降算法”通常非常缓慢，因为它需要较小的学习率才能实现稳定学习。共轭梯度算法具有快速收敛性能，但函数性能不尽理想。

#### 2.2. Levenberg–Marquardt 文献

Levenberg–Marquardt（LM）算法最适用于函数逼近问题，其中网络拥有多达几百个权重且逼近必须精确。与本研究不同，以往的研究从未建议通过 LM 技术改进 GMDH 算法来修改 GMDH 算法。本项目的研究领域涉及这类任务。

已有大量关于通过初始猜测因子改进 LM 技术的文献 [36,41,45,46]。Xiang 等人 [46] 开发了一种用于“最优估计”的直接反演算法；新算法与现有算法不同，因为不需要初始猜测进行初始化，且估计参数是一组方程的直接解。后来，该小组将所提新算法与“标准 LM 岭回归算法”在模型适用性方面进行了比较。最后，他们设法找到了一种避免收敛问题的方法，并利用梯度算法进一步改进了该直接反演算法 [46]。

2004 年，Walker、Varadan 和 Fushman 提出了一款名为 ROTDIF 的“新型计算机程序”，旨在实现“计算效率和准确性”；他们使用高效的 LM 算法结合初始猜测的“蒙特卡洛生成”，实现了“六维优化搜索”。该方法的改进带来了高灵敏度和鲁棒性，以及与该研究领域所有先前方法相比的显著时间节省优势 [45]。

此外，Sedighi 等人 [41] 基于 LM 开展了一种“优化逆问题”方法，用于识别两种不同材料本构模型的参数。他观察到，在数值算法中，参数对初始猜测的依赖性相对较低。结果表明，在使用高斯噪声获取的数据时，该算法具有稳定性。与原始算法（使用最小二乘法）相比，所提算法能够将识别质量提高并使计算成本降低至少 40%，结果误差小于 4%（输入数据误差为 5%）。

最后，Parente 等人 [36] 开发了一种基于“自动初始参数估计”的新高斯建模方法，并用现有技术在吸收带建模中考察了其性能。在他们的研究中，LM 算法和全反演（TI）算法从“准确性”以及“初始参数估计微小变化下拟合结果的灵敏度分析”角度对“非线性曲线拟合技术”进行了研究。他们的最终结果表明，在“低噪声谱”上进行高斯带曲线拟合时，“正确建模的连续体”对于“曲线拟合的准确性和稳定性”至关重要。他们强调，LM 在其参数变化下更稳定，而 TI 考虑了参数的不确定性，因此在已知或可估计此类不确定性的情况下更可取 [36]。

### 3. 基于修正 Levenberg-Marquardt 技术的库存系统组方法数据处理模型

所提算法是对 GMDH 方法各种变体中最佳程序的组合，旨在生成尽可能精确的网络。除了拥有网络组织和训练技术的独特组合外，新算法还提供了一种在每层计算系数的独特方法。训练结果表明，相同的优化算法通常并不快，因为小的学习率和其他一些算法具有快速收敛性能，但函数性能不尽理想。Levenberg-Marquardt（LM）算法的应用似乎是训练网络最快速的技术。LM 算法最适用于函数逼近问题，其中网络拥有多达几百个权重且逼近必须非常精确。

最近，LM 算法被证明是一种确保非线性系统解快速收敛的有价值手段，前提是将经典非奇异性假设替换为较弱的误差界条件，从而可以成功处理具有非孤立解的问题。该算法是求解来自工程、物理和经济学各种应用的非线性和最小二乘问题的常规方法。新开发的算法基于 LM 算法，该领域的算法开发远不如梯度方法等成熟。该算法可以视为一种正则化 LM 技术。

本研究旨在设计和分析一种新的修正型 Levenberg-Marquardt 算法，用于求解 GMDH 算法系数估计中的非线性方程。这些方程共享现有 LM 方法的基本优势，例如在弱条件下快速收敛以及具有前景的实际鲁棒性。

本研究的工作基于 Kumar 完成的题为“非线性方程、多目标优化和互补问题的 Levenberg-Marquardt 算法” [18] 的研究，以及 Naveen 的题为“逆问题的修正 Levenberg-Marquardt 算法” [29] 的论文。该修正算法可用于广泛的应用。本研究已修改 Levenberg-Marquardt 算法，以用于“组方法数据处理”算法中的特定应用。本章其余部分将简要讨论用于基本 GMDH 算法的修正方法。

#### 3.1. 基本 GMDH 算法

多年来，在 GMDH 理论及其应用领域，已发表了大量论文和书籍。如前所述，GMDH 被称为“归纳自组织方法”的一种传递，适用于更复杂、更实际的问题。该算法的主要目标是为对象找到一个“数学模型”；具体来说是问题识别和模式识别；同时也是“描述过程预测问题”。GMDH 解决任何“多维模型优化”问题（例如，根据给定准则从一组候选模型中选择模型进行后续测试）。该算法主要使用“多项式参考函数”。

Madala 和 Ivakhnenko [23] 将 GMDH 算法描述为每层的一组神经元，通过二次多项式连接，在下一层生成新的神经元。如 Eq. (3.1) 所示，Ivakhnenko 采用了“Kolmogorov-Gaborov 句子”来表达输入-输出关系。在他的理论中，Ivakhnenko 声称，每个函数都可以用形式为“无限 Volterra–Kolmogorov–Gabor（VKG）多项式”来描绘。此外，Volterra 函数级数表达了输入和输出变量之间的一般连接，以及所谓的“Kolmogorov-Gabor 多项式”的离散类比 [6,27]：

```
$y_n = a_0 + \sum_{i=1}^M a_i x_i + \sum_{i=1}^M \sum_{j=1}^M a_{ij} x_i x_j + \sum_{i=1}^M \sum_{j=1}^M \sum_{k=1}^M a_{ijk} x_i x_j x_k \dots, \quad (3.1)$
```



其中，\( X(x_1, x_2, ..., x_M) \) 是输入变量向量，\( A(a_1, a_2, ..., a_M) \) 是系数或权重向量，\( M \) 是输入变量的数量 [14]。输入向量 \( X \) 的分量可以是任何函数形式、自变量或有限差分项。此外，还可以使用其他非线性参考函数（即谐波、概率、差分、逻辑）。该方法允许同时确定模型的结构以及输出与被建模系统中最重要输入值之间的关系。当 \( M \) 增加时，由于生成的多项式具有高阶，该方程可能导致复杂的计算。因此，Ivakhnenko 提出了通过分解多项式的方法来求解，这样，这种复杂函数被转换为“VKG 级数”，并由若干“部分多项式”组成，其中较小的函数通常以 2 个或最多 3 个输入的非线性二阶多项式函数形式出现 [14]。在学习每一层之前生成的组合数量由 Eq. (3.2) 给出。

```
\( mC_r = \frac{m!}{r!(m-r)!}, \quad (3.2) \)
```

其中，\( m \) 是输入变量的数量，\( r \) 是每个节点的点数。方程 (3.3) 表述了新算法中采用的两个自变量的所有组合。这只是可用于实现 GMDH 算法的众多可能方程中的一个。对于更复杂的关系，方程可以扩展以在函数中包含两个以上的输入。

```
\( G(x_i, x_j) = a_5 + a_0x_i + a_1x_j + a_2x_ix_j + a_3x_i^2 + a_4x_j^2. \quad (3.3) \)
```

在方程 (3.3) 中，\( G(x_i, x_j) \)、\( x_i \) 和 \( x_j \) 分别表示多层组合的输出和输入变量。通过选择多项式的适当层数，可通过 GMDH 使用训练数据确定变量系数 [11, 13]。图 3.1 简要说明了两个变量组合的示意图，其中“sq”表示平方，\( A_5 \) 是作为变量噪声过滤的偏差准则。

![](img/daa8dcd2f00ff4b3696b74df18c75074_194_0.png)

图 3.1. 两个自变量的组合。

在基础 GMDH 中，系数 (a1, a2, a3, ..., an) 使用回归分析技术计算，以便使所有输入变量 (xi, xj) 的估计误差最小化。对于此类参数优化，(a1, a2, a3, ..., an) 系数通过一种优化方式使用训练数据集进行评估 [1]。“伪逆”（PI）、“奇异值分解”（SVD）、“最小平方误差”（LSE）、“梯度下降”（GD）和“拟牛顿”（QN）方法是所有优化技术中最流行和最常用的五种技术；另一方面，“阻尼最小平方”方法是 GMDH 类型算法优化中很少使用的工具。优化的目的是使用训练数据集和上述方法之一来估计系数 (a1, a2, a3, ..., an)，以便更准确地得出结果并及时防止方程的奇异性 [33]。采用前面提到的一些技术来求解系数估计，不仅可以减少错误数量，而且更容易受到这些方程奇异性的影响。一旦线性方程组“病态”，就会发生“奇异性”情况 [33]；因此，在奇异性的情况下，需要使用替代方法来产生稳定的解。

#### 3.2. 阻尼最小平方（Levenberg–Marquardt）方法

阻尼最小平方方法是一种“迭代技术”，用于确定“多变量函数的最小值”，并表示为“实数量非线性函数的平方和”。迄今，该方法一直被视为“非线性最小二乘问题的标准技术”，很可能是“梯度下降”和“高斯-牛顿”方法的组合，同时避免了伪逆奇异性的大多数问题；当运行值“远离正确值”时，算法变为“梯度下降方法”；它速度慢，但保证收敛，并且当运行值“接近正确解”时，它表现得像“高斯-牛顿方法” [22]。

阻尼最小平方方法（又称 Levenberg–Marquardt 方法）最初由 Levenberg 在 [20] 中提出，并由 Marquardt 在 [25] 中扩展。Levenberg 首先将 LM 建议为“阻尼 GN 方法”，以弥补 GN 的弱点；当然，当 J 变为“秩不足”时，它适用。后来，Marquardt 通过向该方法添加选择来扩展 Levenberg 的概念，以调整阻尼 LM 算法 [29]。

目标是“最小化真实值 y(ti) 与曲线拟合函数 ŷ(ti;p) 之间的加权残差之和”。值 wi 是 y(ti) 被测量时的误差度量。加权矩阵 W 是对角矩阵，其中 Wii = 1/wi^2。

此外，∂ŷ/∂p 是“m × n 雅可比矩阵”（为简洁起见，记为 J），它展示了 ŷ 函数对 p 变化的“局部敏感性”。扰动 h 朝着“最陡下降方向”进行。

Levenberg 提出的算法通过阻尼参数更新了雅可比矩阵的对角线，如 [20] 所示：

```
[J^T W J + λI] h = J^T W (y - ŷ). (3.4)
```

Marquardt [25] 通过以下方程更新了 Levenberg 的关系：

```
[J^T W J + λ diag(J^T W J)] h = J^T W (y - ŷ). (3.5)
```

其中，阻尼参数 \(\lambda\) 的小值会更新高斯-牛顿方法，反之，大值会导致梯度下降模式。“GD 方法”用于稳定且收敛的进展，只要值远离函数最小值。当解接近最小值时，“LM 方法”更可能表现为“GN 方法”；该值通常会快速收敛到局部最小值 [24]。\(\lambda\)（阻尼参数）抑制了奇异矩阵的出现，LM 比 GN 更稳定，因为即使初始猜测值与全局已知值相距较远，它也能很好地工作 [29]。

与前面几节相关，LM 精度由以下因素控制：初始猜测、阻尼参数以及常数的减小或放大。对参数的适当选择会影响方法的快速性和稳定性，并且对 LM 算法的有效性至关重要。此外，在开始实验之前估计这些参数可以防止建模过程中花费大量额外时间。所提出的算法用于解决这些问题并改进基本 LM 程序中的耗时问题。

##### 3.2.1. 初始猜测

像 LM 这样的基于梯度的技术高度依赖于初始猜测，而初始猜测对用户来说通常是未知的。因此，用户需要使用各种初始猜测进行多次尝试，以达到全局最优。然而，初始模型猜测对于寻找最优模型的启发式搜索的成功是必要的。如果初始猜测与实际值不够接近，LM 可能会失去其有效性。在这种情况下，它要么表现出收敛缓慢，要么表现出局部收敛，导致不理想的匹配 [4, 7]。当初始猜测与全局最小值不太远时，LM 算法在实践中效果良好。对这一方面的彻底研究提出了新的想法，以保证 LM 方法的全局收敛。在此，算法采用了结合 SVD 技术的有效 LM 算法来创建初始猜测。在本工作中，使用了 GMDH 算法中 SVD 方法的结果作为 LM 方法初始猜测输入的初始猜测。

SVD 技术是处理矩阵求逆、超定和欠定线性模型系统等困难的有效方法 [38]。为了避免陷入局部最小值，通过 SVD 方法生成的初始猜测来降低卡方函数的目标值，然后仅选择使目标函数取得最低值的拟合参数值。修改后的 LM 算法经过调整，以减少经典 LM 算法中的计算时间。此外，由于 LM 需要进行许多函数评估才能收敛以优化全局值，当目标函数只有边际改进时，可能合理地将其终止。

修改后的 LM 算法在 GMDH 网络中的实现具有良好的收敛速度，并且与经典 LM 算法相比，收敛所需的迭代次数更少。此外，当 Levenberg-Marquardt 方法用作 Group Method of Data Handling 的优化技术时，该技术还能提高计算效率。

##### 3.2.2. 阻尼参数

LM 方法的一个困难涉及阻尼参数的估计，该参数用于克服雅可比矩阵的奇异性困难。算法的稳定性和收敛速度取决于阻尼参数的合适选择。因此，选择合适的阻尼参数是算法中的主要关键。常规 LM 方法中的阻尼参数在迭代过程中通过系统程序选择。经典 LM 算法中的阻尼参数按以下方式计算：

```
New damping parameter = Previous damping parameter ± Reduction constant. (3.6)
```

如果 OF（目标函数）大于上一次迭代的值，

```
New damping parameter = Previous damping parameter * Reduction constant. (3.7)
```



此外，Lampton [19] 和 Evelyn [5] 等多位作者已开展研究，以确定“基于先验值和当前雅可比值的阻尼参数量”。阻尼参数选择不当可能导致早期收敛。本研究对 LM 方法进行了如下修改，使用 $\lambda$：

\(\lambda = \|F\|,\)

其中 \([JTJ + \lambda I]\) 是可逆的。

因此，若测量输出与期望输出函数不接近且误差较大，该函数会以大步长收敛到理想输出。此外，若误差较小，则实际输出会以“软步长”收敛到期望输出，且误差振荡在很大程度上会减弱。

#### 3.3. 改进的 Levenberg-Marquardt–Fletcher 算法

MATLAB 优化工具箱是求解广泛优化问题的非常强大的工具。基础 MATLAB 也为优化目的提供了手段，例如用于求解非线性问题线性方程组的反斜杠运算符。让我们考虑一个一般的超定非线性代数方程组：

\(f(x, c) = y \Rightarrow f(x, c) - y = r.\)

其最小意义下的最优解是通过最小化 \(\|r\|_2^2 = r^T r\) 来寻找的。最优解的必要条件是关于未知系数 c 的 \(\|r\|_2^2\) 偏导数为零，即：

\(\frac{\partial \|r\|_2^2}{\partial c} = 2 \frac{\partial r^T}{\partial c} r = 2 J^T r = 2 v.\)

其中 \(J\)（称为雅可比矩阵）的元素为 \(j_{ij} = \frac{\partial r_i}{\partial c_j}\)。向量 \(v\) 在最优解 \(c^*\) 处应等于零向量。在第 k 次迭代后，其形式为

$$c^{(k+1)} = c^{(k)} + \Delta c^{(k)}.$$ (3.11)

设残差 r(c) 为光滑函数，则有：

$$r^{(k+1)} = r^{(k)} + \frac{\partial r^{(k)}}{\partial c^{(k)}} \Delta c^{(k)} + \cdots.$$ (3.12)

经过一些变形后，解增量方程采用如下形式

$$A^{(k)} \Delta c^{(k)} - J^{(k)T} r^{(k+1)} = -v^{(k)}.$$ (3.13)

\(\lambda^{k+1}\) 的值取决于迭代过程的行为而变化。为实现迭代的缓慢稳定收敛，设置新值 \(\lambda^{(k+1)} = \lambda^{(k)}/v\)，从而加速该过程。若观察到发散迹象，则将值更改为 \(\lambda^{(k+1)} = \lambda^{(k)}v\)。v 的常用值在 2 到 10 之间。Fletcher 显著改进了 Marquardt 的 \(\lambda\) 自适应策略。此外，他引入了新的商 R，用于表达当前迭代步中预测平方和与实际平方和的一致程度。若 R 落在预设界限 (\(R_{lo}, R_{hi})$ 之间，则迭代参数不变；否则，\(\lambda\) 和 v 将随之变化。若 R > \(R_{hi}\)，\(\lambda\) 的值减半。若 \(\lambda\) 低于临界值 \(\lambda_c\)，则将其清零，这会导致下一次迭代如同牛顿法一样进行。若 R < \(R_{lo}\)，则设置参数 v 使其满足 \(2 \le v \le 10\)，且若 \(\lambda\) 为零，则对 \(\lambda_c\) 和 \(\lambda\) 进行修改。名为 LMF solve 的函数的完整重构见附录。

“LM 训练过程”可通过伪代码演示：

- (1) 初始化权重和参数，使用 SVD 方法的结果作为初始猜测（w）和 \(\mu\)（\(\mu = \|F\|\) 为合适）。
- (2) 计算所有输入上的平方误差之和 F(w)。
- (3) 求解 (2) 以生成权重增量 \(\Delta w\)。
- (4) 重新计算平方误差之和 F(w)。

将 \(w + \Delta w\) 作为试用 w，并判断
IF 步骤 2 中 trial F(w) < F(w) THEN

```
w = w + \Delta w
\lambda = \lambda \beta (\beta = 1)
Go back to step 2
ELSE
\lambda = \lambda / \beta
Go back to step 4
END IF.
```

### 4. 实验结果与讨论

仿真与建模可以为非常复杂的系统提供初步的洞察和近似。此外，模型的构建与可靠性是一项艰巨的任务。为了说明我们新算法及其可开发的网络结构的优势，该算法已应用于两个不同的应用。本研究中的第一个实验是马来西亚工业中的一个库存问题。仿真与建模在构建复杂库存系统中非常常见，因为，一般来说，看板系统是库存控制中的一种分散系统，它和谐地控制在所需时间内生产必要产品的必要数量。

看板系统中必须满足的最重要条件之一是借助对最终装配线产品在系统中平均时间的准确预测。库存控制中的时间不平衡会影响工序之间以及来自分包商的订单数量。本研究提出了一种用于预测看板系统平均时间的改进 GMDH 架构；基于 GMDH 的看板建模在此研究中首次开发。

文献中有一些用于计算 GMDH 算法系数的方法。首先，我们分析了不同 GMDH 算法的性能，但在后续实验中，我们仅关注我们提出的 GMDH 算法的性能，因为这是本工作的主要焦点。多位研究人员已成功展示了基于 GMDH 的神经网络模型在不同领域进行预测的应用。随着 GMDH 的出现，已从不同角度开发出一些变体，用于评估系数以减轻标准 GMDH 算法 [9,10,31,37,39] 所导致的问题。利用 Levenberg–Marquardt (LM) 方法，我们成功求解了 GMDH 结构中系数计算的逆问题。LM 技术在参数变化率计算方面存在一些困难和限制。此外，对这些参数的不当选择会导致不适当的收敛或发散。收敛中的影响参数是有时被优化研究人员忽略的变量，但它们通常对模型的收敛至关重要。

近来，在资源有限的情况下，即使是意识到此类方法所带来节约的大型企业，也可以消除所有浪费来源并节省大量财务资源。必须满足一些条件和子组件，例如全面质量控制、多功能工人以及借助看板进行的库存控制。

看板实施中似乎重要的子组件包括：装配线上生产的产品种类数量（即产品需求变异性水平）；生产线上的工序数量；以及不同阶段保留的看板数量。看板过多会导致过多的在制品库存，而看板过少则会导致生产中断。

本章的实验目标是确定前一节所述的看板控制 JIT 生产系统的行为。本部分将定义以下各参数之间的关系：

- (1) 生产线上的工序数量，
- (2) 加工时间变异性水平，
- (3) 平均吞吐量，
- (4) 平均缺货量，
- (5) 看板等待时间，
- (6) 生产线利用率，
- (7) 生产线上组装的产品类型数量。

看板系统中必须满足的最重要条件之一是借助对最终装配线产品在系统中平均时间的准确预测进行库存控制。库存控制中的时间不平衡会影响工序之间以及来自分包商的订单数量。本研究提出了一种用于预测看板系统平均时间的改进 GMDH 架构。

#### 4.1. 基于看板系统数据的实验

本节使用一组真实数据样本来评估我们改进算法的验证。文献中有一些用于查找 GMDH 网络所有系数的技术，例如 LSE、SVD 和 PI 方法 [21, 42]。

所有 68 次试验均从工业界收集，以对所提方法进行初步验证。表 4.1 显示了 68 次试验输入的输出和测量值。输入参数包括：供料线上的工序数量，记为 NSF(a)；加工时间变异性水平，记为 PTV(b)；供料线上的平均在制品量，记为 WIP(c)；供料线上生产订单和领料看板的平均等待时间，记为 FKTIME(d)；最终装配线工作站在一个班次内的吞吐量，记为 TPUT(e)；以及供料线上所有工序（考虑所有工序 98%）的平均利用率，以及最终装配线工作站正在组装的产品在系统中的平均时间，记为 TYS。该数据集包含五个输入和一个输出。看板系统平均时间的目标值列于表 4.1 的最后几列。数据已分为两组：训练集和测试集。训练集包含 68 组输入-输出数据对中的 43 组，测试集包含 43 组输入-输出数据样本。本章报告的 GMDH-LM 学习网络的输出用于在 4.2 节中开发看板系统的数学模型。

#### 4.2. 基于看板系统数据的实验结果

在看板系统模型中开展了一些用于评估 GMDH-LM 参数的实验。为进行有效的



表 4.1. 与看板相关的运行因子取值。

| 试验编号 | NSF | PTV | WIP | FKTIME | TPUT | TYS (min) |
|-----------|-----|-----|-----|--------|------|-----------|
| 1 | 9 | 20 | 22 | 7 | 1000 | 7 |
| 2 | 8 | 15 | 20 | 7 | 950 | 7.5 |
| 3 | 7 | 45 | 23 | 7 | 960 | 7.1 |
| 4 | 8 | 20 | 24 | 5 | 970 | 6 |
| 5 | 8 | 10 | 21 | 3 | 980 | 9 |
| 6 | 9 | 40 | 23 | 2 | 970 | 8 |
| 7 | 10 | 42 | 22 | 3 | 960 | 8 |
| 8 | 11 | 15 | 24 | 3 | 980 | 7.5 |
| 9 | 12 | 21 | 20 | 2.5 | 980 | 7.2 |
| 10 | 13 | 17 | 21 | 2.6 | 981 | 7.9 |
| 11 | 9 | 14 | 23 | 2 | 897 | 7.8 |
| 12 | 10 | 41 | 23 | 2 | 898 | 7.7 |
| 13 | 8 | 22 | 24 | 2 | 920 | 7.7 |
| 14 | 8 | 16 | 23 | 1.7 | 930 | 9 |
| 15 | 7 | 22 | 22 | 1.9 | 940 | 9 |
| 16 | 8 | 14 | 21 | 1.9 | 950 | 10 |
| 17 | 9 | 40 | 22 | 2 | 980 | 13 |
| 18 | 11 | 13 | 22 | 2 | 990 | 7 |
| 19 | 10 | 42 | 21 | 1.7 | 960 | 6 |
| 20 | 11 | 21 | 21 | 1.8 | 890 | 6 |
| 21 | 11 | 17 | 22 | 1.9 | 870 | 12 |
| 22 | 8 | 18 | 24 | 3 | 980 | 14 |
| 23 | 12 | 14 | 28 | 4 | 1200 | 7 |
| 24 | 14 | 37 | 26 | 4 | 1300 | 7 |
| 25 | 13 | 16 | 24 | 4 | 990 | 8.1 |
| 26 | 12 | 31 | 23 | 4.2 | 996 | 8 |
| 27 | 8 | 20 | 18 | 7 | 680 | 9 |
| 28 | 8 | 32 | 20 | 6 | 1000 | 11 |
| 29 | 7 | 21 | 18 | 8 | 980 | 10 |
| 30 | 6 | 35 | 19 | 8 | 990 | 8 |
| 31 | 7 | 14 | 21 | 8 | 992 | 9 |
| 32 | 8 | 71 | 20 | 8 | 982 | 7 |
| 33 | 10 | 24 | 21 | 9 | 996 | 11 |
| 34 | 8 | 40 | 22 | 9 | 998 | 12 |
| 35 | 7 | 45 | 21 | 10 | 1100 | 10 |
| 36 | 8 | 42 | 26 | 11 | 1000 | 14 |
| 37 | 9 | 45 | 22 | 8 | 1200 | 8 |
| 38 | 6 | 13 | 21 | 9 | 1100 | 9 |
| 39 | 4 | 21 | 20 | 11 | 990 | 9 |
| 40 | 7 | 16 | 21 | 14 | 980 | 8 |

表 4.1. (续)

| 试验编号 | NSF | PTV | WIP | FKTIME | TPUT | TYS (min) |
|---|---|---|---|---|---|---|
| 41 | 8 | 17 | 22 | 8 | 970 | 11 |
| 42 | 9 | 32 | 23 | 9 | 960 | 12 |
| 43 | 7 | 41 | 19 | 11 | 991 | 14 |
| 44 | 6 | 16 | 20 | 11 | 921 | 14 |
| 45 | 8 | 18 | 21 | 9 | 978 | 14 |
| 46 | 9 | 27 | 22 | 8 | 980 | 12 |
| 47 | 8 | 32 | 20 | 9 | 983 | 13 |
| 48 | 9 | 51 | 26 | 10 | 989 | 11 |
| 49 | 10 | 13 | 21 | 2 | 981 | 11 |
| 50 | 9 | 14 | 22 | 8 | 992 | 11 |
| 51 | 8 | 16 | 19 | 14 | 994 | 12 |
| 52 | 9 | 21 | 8 | 10 | 980 | 14 |
| 53 | 7 | 16 | 9 | 11 | 970 | 12 |
| 54 | 9 | 37 | 11 | 11 | 920 | 9 |
| 55 | 12 | 42 | 12 | 11 | 910 | 11 |
| 56 | 14 | 29 | 15 | 13 | 910 | 9 |
| 57 | 8 | 31 | 11 | 14 | 920 | 11 |
| 58 | 9 | 25 | 8 | 11 | 930 | 8 |
| 59 | 10 | 16 | 11 | 11 | 930 | 9 |
| 60 | 12 | 37 | 9 | 12 | 960 | 7.6 |
| 61 | 11 | 14 | 12 | 14 | 1200 | 7.6 |
| 62 | 9 | 31 | 10 | 2 | 910 | 7.2 |
| 63 | 9 | 42 | 10 | 3 | 900 | 7.4 |
| 64 | 9 | 51 | 10 | 2 | 900 | 6 |
| 65 | 8 | 36 | 12 | 5 | 890 | 6 |
| 66 | 9 | 26 | 22 | 8 | 920 | 11 |
| 67 | 9 | 18 | 23 | 8 | 920 | 12 |
| 68 | 10 | 23 | 22 | 9 | 990 | 14 |

模型中有一些主要参数可供选择。所提算法中用于与交叉概率（交叉率 cross rate = 0.7）和突变概率（突变率 mutate rate = 0.07）配合使用的一些主要因素，在代数为 150 代之后，对于该种群规模未再获得更好的进展。

表 4.2 显示了 GA 的因素以及 GMDH-LM 网络的初始信息，这些信息将被优化，以找到网络中当前查询点的最佳结构。

为了对所有实验数据进行建模，我们使用平均绝对百分误差（MAPE）来模拟预测效率，其定义如下：

| 参数 | | |
|---|---|---|
| GA | 最大代数 | 150 |
| | 种群规模 | 20 |
| | 交叉率 | 0.7 |
| | 突变率 | 0.07 |
| LM GMDH 网络 | 层数 | 2 |
| | 待选择输入数 | 5 |
| | 多项式类型 | 2 |

训练和测试误差，例如可取自：

MAPE = \(\frac{1}{N} \sum_{i=1}^{N} \frac{|A_i - F_i|}{A_i} \times 100.\) (4.1)

该领域的许多专家 [3] 认为，均方误差（MSE）和平均绝对偏差（MAD）并不十分适合精确预测和评估，因为实验中大量观测值可能会被过度权重。由于 MAPE 给出了基于真实观测的各种测量的预测误差，因此 MAPE 是广泛使用的精度预测指标。MAPE 的一个普遍困难是当 \(A_i\)（真实观测值）趋近于零时。此外，Makridakis 讨论了 MAPE 准则的非对称性，即“高于实际值的等量误差会导致大于低于实际值的误差的绝对百分误差”。同样，Armstrong 和 Collopy 阐明，“MAPE 对超过实际值的预测施加了比低于实际值的预测更重的惩罚。”

##### 4.2.1. 基础网络与 GMDH-LM 网络的比较结果

本章的主要重点是开发一种灵活的算法，以比较均方误差与基础 GMDH 算法。

研究人员使用测量数据，将基础 GMDH 算法和所提 GMDH 算法的预测精度与测量值进行了比较。表 4.3 显示了基础 GMDH 算法与 GMDH-LM 算法之间的比较。结果表明，该 GMDH-LM 建模结果的精度相当高，且处理时间合理地缩短。

#### 4.3. 看板系统中 (SVD、PI 和 LM) 方法的实验结果

在本节中，通过奇异值分解、伪逆法和修正的 Levenberg-Marquardt 方法等不同方法讨论了系数的组合，并评估了进化遗传算法方法，以增强用于实验输入输出数据集的 GMDH 型网络系统。以下各部分展示了不同层数下最终装配线平均时间的部分数据值的实际值和预测值。

##### 4.3.1. 看板系统中两层的实验结果

表 4.4 显示实际值和预测值，表 4.5 显示不同 GMDH 网络中两层的误差比较值。

##### 4.3.2. 看板系统中三层的实验结果

在本节中，使用训练数据集通过三种不同的方法（SVD、PI 和修正 LM）评估系数的组合，并应用进化 GA 方法为实验数据集的检查集设计 GMDH 型网络。表 4.6 显示了三层下最终装配线平均时间的部分数据值的实际值和预测值，表 4.7 显示了不同 GMDH 网络中两层的误差比较值。

表 4.3. 两层的误差比较。

| 试验编号 | 基础 GMDH | GMDH LM |
| :--- | :--- | :--- |
| 1 | 2.322729 | 0.922617 |
| 2 | 1.685476 | 0.227774 |
| 3 | 1.404074 | 0.558004 |
| 4 | 1.42407 | 0.32585 |
| 5 | 2.50834 | 0.095952 |
| 6 | 1.417673 | 0.308776 |
| 7 | 1.429923 | 0.252215 |
| 8 | 3.298896 | 0.346476 |
| 9 | 2.425378 | 0.069549 |
| 10 | 1.649597 | 0.058035 |
| 11 | 1.560222 | 0.163698 |
| 12 | 3.672892 | 0.230914 |
| 13 | 2.209663 | 0.42018 |
| 14 | 2.230034 | 0.075986 |
| 15 | 8.374688 | 0.09283 |
| 16 | 2.637626 | 0.00177 |
| 17 | 2.229705 | 0.369168 |
| 18 | 2.799359 | 0.326032 |
| 19 | 2.167026 | 0.171276 |
| 20 | 6.107126 | 0.234681 |
| 21 | 3.522264 | 0.016007 |
| 22 | 2.991762 | 0.291886 |
| 23 | 2.202371 | 0.066236 |
| 24 | 2.402437 | 0.046577 |
| 25 | 2.445623 | 0.23801 |
| 26 | 3.721302 | 0.121525 |
| 27 | 3.15021 | 0.27996 |
| 28 | 2.18439 | 0.377955 |
| 29 | 164.1113 | 0.294162 |
| 30 | 2.880488 | 0.048123 |
| 31 | 3.372607 | 0.285012 |
| 32 | 3.542615 | 1.560397 |
| 33 | 2.316934 | 0.004835 |
| 34 | 2.51531 | 0.13726 |
| 35 | 2.416566 | 0.297963 |
| 36 | 3.872187 | 0.349053 |
| 37 | 3.083608 | 1.289199 |
| 38 | 3.552036 | 0.056 |
| 39 | 24.43898 | 0.219294 |
| 40 | 7.94728 | 0.366117 |

表 4.3. (续)

| 试验编号 | 基础 GMDH | GMDH LM |
| :--- | :--- | :--- |
| 41 | 3.115869 | 0.424001 |
| 42 | 2.509889 | 0.825701 |
| 43 | 4.113579 | 0.111456 |
| 44 | 3.661861 | 0.335162 |
| 45 | 2.997564 | 0.455912 |
| 46 | 2.819119 | 0.347059 |
| 47 | 2.918142 | 0.18832 |
| 48 | 3.769493 | 0.553073 |
| 49 | 3.063366 | 2.207989 |
| 50 | 2.886467 | 2.202664 |
| 51 | 3.192149 | 0.452519 |
| 52 | 2.220497 | 0.349696 |
| 53 | 2.111972 | 0.087553 |
| 54 | 2.83089 | 2.069151 |
| 55 | 2.157615 | 0.214522 |
| 56 | 7.13792 | 0.023027 |
| 57 | 2.676013 | 3.928167 |
| 58 | 3.764977 | 0.066809 |
| 59 | 2.810014 | 12.71683 |
| 60 | 3.580773 | 0.247436 |
| 61 | 2.228115 | 0.146084 |
| 62 | 2.080842 | 0.328041 |
| 63 | 2.644759 | 0.168392 |
| 64 | 6.107126 | 0.254681 |
| 65 | 2.692093 | 0.167347 |
| 66 | 3.115899 | 0.424001 |
| 67 | 2.766532 | 0.400055 |
| 68 | 2.905396 | 0.111456 |
| MAPE | 5.7171117 | 0.61667 |

##### 4.3.3. 看板系统中四层的实验结果

在上一节中，使用训练数据集通过 SVD、PI 和修正 LM 方法评估系数的组合，并应用进化 GA 方法为四层实验数据集的检查集设计 GMDH 型网络。表


表 4.4. 两层部分数据值的实际值和预测值。

| 试验编号 | 实际值 TYS (min) | SVD | PI | LM |
|---|---|---|---|---|
| 1 | 7 | 14.17081 | 15.91137 | 13.45832 |
| 2 | 7.5 | 9.498057 | 8.709776 | 9.208305 |
| 3 | 7.1 | 12.11744 | 8.726021 | 11.06183 |
| 4 | 6 | 12.25436 | 8.151938 | 7.955097 |
| 5 | 9 | 10.09144 | 7.441053 | 9.863567 |
| 6 | 8 | 14.73388 | 10.27385 | 10.47021 |
| 7 | 8 | 11.78487 | 9.324415 | 10.01772 |
| 8 | 7.5 | 9.400783 | 11.71764 | 10.09857 |
| 9 | 7.2 | 6.010865 | 5.600164 | 7.700754 |
| 10 | 7.9 | 5.347801 | 9.353726 | 8.358417 |
| 11 | 7.8 | 5.156124 | 9.069648 | 6.523158 |
| 12 | 7.7 | 6.4779 | 4.857838 | 5.921963 |
| 13 | 7.7 | 4.731559 | 8.273004 | 4.655811 |
| 14 | 9 | 5.654272 | 9.702716 | 9.683875 |
| 15 | 9 | 8.313695 | 4.638746 | 8.164532 |
| 16 | 10 | 8.463958 | 10.9487 | 10.0177 |
| 17 | 13 | 8.94692 | 12.15005 | 8.200815 |
| 18 | 7 | 11.24186 | 10.30593 | 9.282235 |
| 19 | 6 | 7.13836 | 6.167368 | 4.972347 |
| 20 | 6 | 5.717444 | 7.154842 | 7.408087 |
| 21 | 12 | 13.46032 | 9.806214 | 12.19208 |
| 22 | 14 | 9.619872 | 9.74356 | 9.913602 |
| 23 | 7 | 10.71582 | 7.676915 | 11.24361 |
| 24 | 7 | 5.424249 | 7.067658 | 7.326742 |
| 25 | 8.1 | 11.69481 | 9.630034 | 10.02788 |
| 26 | 8 | 7.288096 | 9.211164 | 7.027798 |
| 27 | 9 | 7.116901 | 6.871703 | 6.480362 |
| 28 | 11 | 13.37593 | 10.60942 | 15.15751 |
| 29 | 10 | 10.02759 | 14.4721 | 12.94162 |
| 30 | 8 | 6.868317 | 8.9738 | 8.384983 |
| 31 | 9 | 6.874471 | 6.124995 | 6.434589 |
| 32 | 7 | 15.44258 | 19.8545 | 17.92278 |
| 33 | 11 | 7.927429 | 11.91235 | 10.3622 |
| 34 | 12 | 13.58325 | 11.20566 | 10.35288 |
| 35 | 10 | 22.60415 | 10.83221 | 12.97963 |
| 36 | 14 | 10.88809 | 6.754412 | 9.113252 |
| 37 | 8 | 15.13634 | 15.59027 | 18.31359 |
| 38 | 9 | 6.634071 | 5.375312 | 8.495996 |

表 4.4.（续）

| 试验编号 | 实际值 TYS (min) | SVD | PI | LM |
|---|---|---|---|---|
| 39 | 9 | 9.149807 | 12.35852 | 10.97365 |
| 40 | 8 | 8.554648 | 4.712446 | 5.071067 |
| 41 | 11 | 6.604393 | 15.81701 | 15.66401 |
| 42 | 12 | 3.273505 | 7.724989 | 2.091583 |
| 43 | 14 | 9.861553 | 5.335834 | 15.56038 |
| 44 | 14 | 11.81018 | 10.40462 | 9.30773 |
| 45 | 14 | 7.206193 | 7.358619 | 7.617238 |
| 46 | 12 | 18.8679 | 6.511733 | 7.835295 |
| 47 | 13 | 15.39028 | 15.14681 | 15.44816 |
| 48 | 11 | 13.63549 | 15.61077 | 17.0838 |
| 49 | 11 | 43.15256 | 44.54688 | 35.28788 |
| 50 | 11 | 37.39757 | 33.87292 | 35.2293 |
| 51 | 12 | 5.884973 | 4.831909 | 6.5609767 |
| 52 | 14 | 8.459055 | 11.83187 | 10.607262 |
| 53 | 12 | 7.950624 | 11.62757 | 10.94937 |
| 54 | 9 | 33.83094 | 29.13517 | 27.62236 |
| 55 | 11 | 15.90891 | 10.32446 | 8.640255 |
| 56 | 9 | 8.356004 | 12.29592 | 8.792757 |
| 57 | 11 | 59.69966 | 42.94761 | 54.20984 |
| 58 | 8 | 6.340157 | 5.103612 | 8.53447 |
| 59 | 9 | 180.0462 | 144.1289 | 123.4515 |
| 60 | 7.6 | 8.176542 | 6.700149 | 5.71949 |
| 61 | 7.6 | 12.89452 | 8.701867 | 8.710242 |
| 62 | 7.2 | 12.01254 | 6.907194 | 9.561894 |
| 63 | 7.4 | 11.39518 | 9.896023 | 8.6461 |
| 64 | 6 | 5.717444 | 7.154842 | 7.408087 |
| 65 | 6 | 11.1992 | 9.494348 | 7.004083 |
| 66 | 11 | 6.604393 | 15.81701 | 15.66401 |
| 67 | 12 | 6.273505 | 7.724989 | 7.091583 |
| 68 | 14 | 9.861553 | 10.33583 | 15.56038 |

表 4.8 显示了四层部分数据值在最终装配线上的平均时间的实际值和预测值，表 4.9 显示了不同 GMDH 网络中两层的误差比较值。

##### 4.3.4. 看板系统中的分析与描述

表 4.4–4.10 最后一列所示的拟议 GMDH-LM 模型展示了不同方法下 MAPE 与估计时间的比较。结果表明，误差随层数逐层递减。在本章中，TE 和 EP 分别指训练误差和测试误差。

表 4.5. 两层误差比较。

| 试验编号 | SVD | PI | LM |
|---|---|---|---|
| 1 | 1.024401 | 1.242729 | 0.922617 |
| 2 | 0.266408 | 0.605476 | 0.227774 |
| 3 | 0.706682 | 0.324074 | 0.558004 |
| 4 | 1.042393 | 0.34407 | 0.32585 |
| 5 | 0.121271 | 1.42834 | 0.905952 |
| 6 | 0.841735 | 0.337673 | 0.308776 |
| 7 | 0.473109 | 0.349923 | 0.252215 |
| 8 | 0.253438 | 2.218896 | 0.346476 |
| 9 | 0.165158 | 1.345378 | 0.069549 |
| 10 | 0.323063 | 0.569597 | 0.508035 |
| 11 | 0.338958 | 0.480222 | 0.163698 |
| 12 | 0.222105 | 1.652892 | 0.230914 |
| 13 | 0.385512 | 0.189663 | 0.42018 |
| 14 | 0.371748 | 0.210034 | 0.075986 |
| 15 | 0.076256 | 6.354688 | 0.09283 |
| 16 | 0.153604 | 0.617626 | 0.00177 |
| 17 | 0.311775 | 0.209705 | 0.369168 |
| 18 | 0.60598 | 0.779359 | 0.326032 |
| 19 | 0.189727 | 0.147026 | 0.171276 |
| 20 | 0.047093 | 4.087126 | 0.234681 |
| 21 | 0.121036 | 1.502284 | 0.016067 |
| 22 | 0.341656 | 0.974522 | 0.290686 |
| 23 | 0.330832 | 0.82171 | 0.26623 |
| 24 | 0.225107 | 0.042937 | 0.046677 |
| 25 | 0.443803 | 0.425623 | 0.23801 |
| 26 | 0.088988 | 1.701302 | 0.121525 |
| 27 | 0.209233 | 1.13021 | 0.27996 |
| 28 | 0.215994 | 0.16439 | 0.377955 |
| 29 | 0.002759 | 162.0913 | 0.294162 |
| 30 | 0.14146 | 0.860488 | 0.048123 |
| 31 | 0.23617 | 1.352607 | 0.285012 |
| 32 | 1.206083 | 1.522615 | 1.560397 |
| 33 | 0.279325 | 0.296934 | 0.004835 |
| 34 | 0.129438 | 0.49531 | 0.13726 |
| 35 | 1.268945 | 0.396566 | 0.297963 |
| 36 | 0.279422 | 1.852187 | 0.349053 |
| 37 | 0.892043 | 1.063608 | 1.289199 |
| 38 | 0.262881 | 1.532036 | 0.056 |

表 4.5.（续）

| 试验编号 | SVD | PI | LM |
|---|---|---|---|
| 41 | 0.399601 | 1.095869 | 0.424001 |
| 42 | 0.727208 | 0.489889 | 0.825701 |
| 43 | 0.295603 | 2.093579 | 0.111456 |
| 44 | 0.156416 | 1.641861 | 0.335162 |
| 45 | 0.485272 | 0.977564 | 0.455912 |
| 46 | 0.572325 | 0.799119 | 0.347059 |
| 47 | 0.183868 | 0.898142 | 0.18832 |
| 48 | 0.23959 | 1.749493 | 0.553073 |
| 49 | 2.92296 | 1.043366 | 2.207989 |
| 50 | 2.398909 | 0.866467 | 2.202664 |
| 51 | 0.509619 | 1.172149 | 0.452519 |
| 52 | 0.366721 | 0.200497 | 0.349696 |
| 53 | 0.337448 | 0.091972 | 0.087553 |
| 54 | 2.758993 | 0.81089 | 2.069151 |
| 55 | 0.46265 | 0.137615 | 0.214522 |
| 56 | 0.071555 | 5.11792 | 0.023027 |
| 57 | 4.427242 | 0.656013 | 3.928167 |
| 58 | 0.20748 | 1.744977 | 0.066809 |
| 59 | 19.00513 | 0.790014 | 12.71683 |
| 60 | 0.075861 | 1.560773 | 0.247436 |
| 61 | 0.696647 | 0.208115 | 0.146084 |
| 62 | 0.668408 | 0.060842 | 0.328041 |
| 63 | 0.539889 | 0.624759 | 0.168392 |
| 64 | 0.047093 | 4.087126 | 0.254681 |
| 65 | 0.806533 | 0.672093 | 0.167347 |
| 66 | 0.398601 | 1.095869 | 0.424001 |
| 67 | 0.477208 | 0.746532 | 0.400655 |
| 68 | 0.295603 | 0.885396 | 0.111456 |
| MAPE | 0.815197 | 3.849177 | 0.61667 |

表 4.6. 三层部分数据值的实际值和预测值。

| 试验编号 | 实际值 TYS (min) | SVD | PI | LM |
|---|---|---|---|---|
| 1 | 7 | 9.39201 | 8.48307 | 8.483086 |
| 2 | 7.5 | 8.390795 | 8.392236 | 8.392239 |
| 3 | 7.1 | 8.411106 | 8.390515 | 8.390524 |
| 4 | 6 | 7.787653 | 9.030519 | 8.030513 |
| 5 | 9 | 8.201901 | 9.128105 | 9.128093 |
| 6 | 8 | 7.841552 | 9.613829 | 9.613833 |
| 7 | 8 | 9.958405 | 9.544627 | 9.5446 |
| 8 | 7.5 | 8.594111 | 8.404941 | 8.404946 |
| 9 | 7.2 | 7.967043 | 9.576103 | 9.0761 |
| 10 | 7.9 | 8.123522 | 9.816009 | 9.81601 |
| 11 | 7.8 | 9.184143 | 8.529417 | 8.52942 |
| 12 | 7.7 | 8.641958 | 8.592412 | 8.5924012 |
| 13 | 7.7 | 9.275488 | 8.706929 | 8.706927 |
| 14 | 9 | 9.028739 | 9.059357 | 9.059352 |
| 15 | 9 | 8.719365 | 9.663608 | 9.063606 |
| 16 | 10 | 8.547687 | 8.774104 | 8.974096 |
| 17 | 13 | 11.39311 | 8.879058 | 10.87906 |
| 18 | 7 | 8.263737 | 8.703692 | 8.703686 |
| 19 | 6 | 8.36309 | 8.674446 | 7.67445 |
| 20 | 6 | 5.805579 | 8.640504 | 7.640506 |
| 21 | 12 | 10.49567 | 11.20084 | 11.20082 |
| 22 | 14 | 12.17174 | 10.39684 | 11.39682 |
| 23 | 7 | 8.790371 | 8.705465 | 8.705473 |
| 24 | 7 | 9.083481 | 8.802269 | 8.102271 |
| 25 | 8.1 | 8.554815 | 8.460486 | 8.460496 |
| 26 | 8 | 8.850795 | 8.724108 | 7.724104 |
| 27 | 9 | 8.873058 | 8.761144 | 8.761133 |
| 28 | 11 | 9.921883 | 8.853306 | 9.853369 |
| 29 | 10 | 8.464247 | 9.59246 | 9.592481 |
| 30 | 8 | 9.263189 | 8.459588 | 8.459585 |
| 31 | 9 | 8.684701 | 9.031328 | 9.031339 |
| 32 | 7 | 9.039159 | 10.4476 | 9.44769 |
| 33 | 11 | 9.219602 | 10.15776 | 10.5769 |
| 34 | 12 | 8.970711 | 8.526414 | 9.526428 |
| 35 | 10 | 9.474339 | 10.2663 | 11.21058 |
| 36 | 14 | 8.880067 | 9.449591 | 9.449559 |
| 37 | 8 | 11.57982 | 10.10912 | 10.10916 |
| 38 | 9 | 9.101474 | 9.288627 | 9.288603 |




## 表 4.6. （续）

| 试验编号 | 实际值 TYS (min) | SVD | PI | LM |
| :--- | :--- | :--- | :--- | :--- |
| 39 | 9 | 8.70436 | 10.42019 | 9.42013 |
| 40 | 8 | 11.81082 | 10.17152 | 10.17166 |
| 41 | 11 | 9.159259 | 10.33528 | 10.33528 |
| 42 | 12 | 8.568168 | 9.630407 | 9.630379 |
| 43 | 14 | 12.37334 | 13.95509 | 13.95515 |
| 44 | 14 | 12.76645 | 9.990143 | 10.99013 |
| 45 | 14 | 11.98406 | 9.739497 | 9.739486 |
| 46 | 12 | 13.24542 | 8.380479 | 8.380485 |
| 47 | 13 | 14.61842 | 10.29298 | 12.29304 |
| 48 | 11 | 11.70532 | 10.68351 | 10.68355 |
| 49 | 11 | 24.84925 | 29.31447 | 26.3145 |
| 50 | 11 | 25.1154 | 30.2589 | 19.25893 |
| 51 | 12 | 8.984381 | 8.84556 | 9.845566 |
| 52 | 14 | 33.36765 | 9.414743 | 9.414745 |
| 53 | 12 | 10.16026 | 8.909459 | 8.909476 |
| 54 | 9 | 23.00213 | 27.21905 | 17.21913 |
| 55 | 11 | 8.919277 | 10.03728 | 10.03723 |
| 56 | 9 | 10.71648 | 8.455046 | 8.455066 |
| 57 | 11 | 116.9254 | 189.5714 | 109.5768 |
| 58 | 8 | 11.56341 | 9.91762 | 9.917575 |
| 59 | 9 | 655.1883 | 534.4172 | 434.4251 |
| 60 | 7.6 | 8.214799 | 8.382241 | 8.382248 |
| 61 | 7.6 | 7.768006 | 8.731639 | 8.731638 |
| 62 | 7.2 | 8.392024 | 9.435654 | 9.435623 |
| 63 | 7.4 | 8.680581 | 9.053177 | 9.053154 |
| 64 | 6 | 5.805579 | 8.640504 | 7.640505 |
| 65 | 6 | 8.775645 | 8.392999 | 8.393004 |
| 66 | 11 | 9.159259 | 10.33528 | 10.33528 |
| 67 | 12 | 8.568168 | 9.630407 | 9.630379 |
| 68 | 14 | 12.37334 | 13.95509 | 13.95515 |

图 4.1 展示了基本 GMDH 算法与 GMDH-LM 算法的比较。在图 4.2 中可以看到不同层的平均误差。图 4.3-4.5 表示各层在训练和测试数据集上的性能指标。如图 4.3-4.5 所示，误差值在不同层中下降和上升。

## 表 4.7. 三层误差比较

| 试验编号 | SVD | PI | LM |
|---|---|---|---|
| 1 | 0.341716 | 0.20682 | 0.211869 |
| 2 | 0.118773 | 0.446552 | 0.118965 |
| 3 | 0.184663 | 0.257206 | 0.181764 |
| 4 | 0.297942 | 0.484545 | 0.338419 |
| 5 | 0.088678 | 0.117372 | 0.014233 |
| 6 | 0.019806 | 0.239658 | 0.201729 |
| 7 | 0.244801 | 0.408106 | 0.193075 |
| 8 | 0.145881 | 0.476089 | 0.120659 |
| 9 | 0.106534 | 1.998178 | 0.260569 |
| 10 | 0.028269 | 0.750729 | 0.242533 |
| 11 | 0.177454 | 0.275889 | 0.093515 |
| 12 | 0.123414 | 0.724947 | 0.04413 |
| 13 | 0.204609 | 0.339211 | 0.13077 |
| 14 | 0.003193 | 0.017741 | 0.006595 |
| 15 | 0.031182 | 0.966929 | 0.007067 |
| 16 | 0.145231 | 0.798088 | 0.10259 |
| 17 | 0.123607 | 1.016743 | 0.163149 |
| 18 | 0.180534 | 0.401638 | 0.243384 |
| 19 | 0.393848 | 2.349385 | 0.279075 |
| 20 | 0.032404 | 9.345064 | 0.273418 |
| 21 | 0.125361 | 0.54725 | 0.066598 |
| 22 | 0.136959 | 0.822615 | 0.185941 |
| 23 | 0.290767 | 0.456724 | 0.071499 |
| 24 | 0.057144 | 1.143752 | 0.157467 |
| 25 | 0.05615 | 1.10028 | 0.044506 |
| 26 | 0.106349 | 1.017143 | 0.034487 |
| 27 | 0.014105 | 0.126842 | 0.026541 |
| 28 | 0.098011 | 0.903517 | 0.104239 |
| 29 | 0.153575 | 14.77129 | 0.040752 |
| 30 | 0.157899 | 0.40611 | 0.057448 |
| 31 | 0.035033 | 0.014739 | 0.003482 |
| 32 | 0.291308 | 0.408359 | 0.349656 |
| 33 | 0.161863 | 0.274116 | 0.076574 |
| 34 | 0.264494 | 2.236334 | 0.206131 |
| 35 | 0.052566 | 0.17421 | 0.121058 |
| 36 | 0.36571 | 1.163219 | 0.325032 |
| 37 | 0.447478 | 0.295546 | 0.263645 |
| 38 | 0.011639 | 0.121993 | 0.032067 |
| 39 | 0.032849 | 9.480131 | 0.046681 |
| 40 | 0.476353 | 3.915132 | 0.271458 |

## 表 4.7. （续）

| 试验编号 | SVD | PI | LM |
|---|---|---|---|
| 41 | 0.16734 | 0.151224 | 0.060429 |
| 42 | 0.285986 | 0.27154 | 0.197468 |
| 43 | 0.11619 | 0.010852 | 0.003204 |
| 44 | 0.088111 | 1.831135 | 0.214991 |
| 45 | 0.143996 | 0.627116 | 0.304322 |
| 46 | 0.103785 | 0.52702 | 0.301626 |
| 47 | 0.124494 | 1.132512 | 0.054382 |
| 48 | 0.06412 | 0.120088 | 0.028768 |
| 49 | 1.259023 | 0.569612 | 1.392227 |
| 50 | 1.282867 | 0.729562 | 0.750812 |
| 51 | 0.250327 | 0.521524 | 0.182445 |
| 52 | 0.404517 | 0.965751 | 0.354161 |
| 53 | 0.153312 | 0.763214 | 0.257544 |
| 54 | 1.555792 | 0.733724 | 0.913237 |
| 55 | 0.189157 | 0.196117 | 0.087525 |
| 56 | 0.19072 | 0.846207 | 0.060548 |
| 57 | 9.629582 | 3.666789 | 8.960709 |
| 58 | 0.445426 | 1.155302 | 0.239697 |
| 59 | 71.7987 | 3.071785 | 47.26946 |
| 60 | 0.080895 | 1.356781 | 0.102927 |
| 61 | 0.022106 | 0.213738 | 0.1489 |
| 62 | 0.165559 | 0.464548 | 0.310503 |
| 63 | 0.173051 | 0.413793 | 0.223399 |
| 64 | 0.032404 | 9.345064 | 0.273418 |
| 65 | 0.462608 | 0.460263 | 0.398834 |
| 66 | 0.16724 | 0.151224 | 0.060429 |
| 67 | 0.285986 | 0.413793 | 0.197468 |
| 68 | 0.11619 | 0.010652 | 0.003204 |
| MAPE | 1.415983 | 1.33417 | 1.018199 |

| 试验编号 | 实际值 TYS (min) | SVD | PI | LM |
|---|---|---|---|---|
| 1 | 7 | 8.385757 | 8.388655 | 8.077695 |
| 2 | 7.5 | 7.526325 | 10.01482 | 9.52322 |
| 3 | 7.1 | 8.475687 | 9.648308 | 9.43187 |
| 4 | 6 | 8.743686 | 7.838034 | 7.432652 |
| 5 | 9 | 8.197017 | 9.646751 | 9.603265 |
| 6 | 8 | 7.896203 | 8.163063 | 8.472057 |
| 7 | 8 | 9.681372 | 8.895052 | 7.779383 |
| 8 | 7.5 | 9.013031 | 8.028763 | 8.06548 |
| 9 | 7.2 | 7.653741 | 8.348594 | 8.064278 |
| 10 | 7.9 | 7.532312 | 7.50818 | 7.520411 |
| 11 | 7.8 | 8.599767 | 9.342426 | 8.408536 |
| 12 | 7.7 | 8.464175 | 8.894198 | 9.086609 |
| 13 | 7.7 | 7.607322 | 7.61623 | 7.862252 |
| 14 | 9 | 9.809427 | 9.83611 | 8.953069 |
| 15 | 9 | 8.630666 | 9.332181 | 8.726034 |
| 16 | 10 | 8.817521 | 9.285227 | 10.25593 |
| 17 | 13 | 10.41251 | 10.13119 | 11.51585 |
| 18 | 7 | 7.501037 | 4.821087 | 6.461964 |
| 19 | 6 | 9.099142 | 9.035005 | 7.538478 |
| 20 | 6 | 7.641761 | 8.757911 | 6.066263 |
| 21 | 12 | 8.556792 | 9.903318 | 10.58226 |
| 22 | 14 | 13.01694 | 12.17302 | 13.7145 |
| 23 | 7 | 8.053197 | 9.322341 | 6.465711 |
| 24 | 7 | 8.224586 | 8.471864 | 8.257174 |
| 25 | 8.1 | 8.864442 | 8.839417 | 8.486019 |
| 26 | 8 | 7.792177 | 8.883885 | 9.003305 |
| 27 | 9 | 10.29003 | 9.709893 | 9.590607 |
| 28 | 11 | 12.06608 | 10.38453 | 10.23982 |
| 29 | 10 | 9.730735 | 7.810225 | 9.787593 |
| 30 | 8 | 8.120702 | 8.583499 | 8.832831 |
| 31 | 9 | 9.015091 | 8.938809 | 9.285659 |
| 32 | 7 | 9.766199 | 8.736554 | 8.34043 |
| 33 | 11 | 7.748487 | 9.85317 | 10.360000 |
| 34 | 12 | 9.748431 | 10.4901 | 10.4245 |
| 35 | 10 | 12.8311 | 12.37994 | 10.122745 |
| 36 | 14 | 10.3831 | 10.18766 | 13.37619 |
| 37 | 8 | 10.710685 | 10.02188 | 10.35023 |
| 38 | 9 | 9.032006 | 6.967025 | 8.171915 |

## 表 4.8. （续）

| 试验编号 | 实际值 TYS (min) | SVD | PI | LM |
| :--- | :--- | :--- | :--- | :--- |
| 39 | 9 | 9.781775 | 10.19315 | 8.924657 |
| 40 | 8 | 12.1713 | 7.861811 | 8.421654 |
| 41 | 11 | 11.32639 | 11.16147 | 11.73802 |
| 42 | 12 | 9.832461 | 9.281555 | 9.520726 |
| 43 | 14 | 13.52455 | 13.59668 | 12.53656 |
| 44 | 14 | 8.924295 | 14.20394 | 15.08576 |
| 45 | 14 | 13.09348 | 11.17573 | 11.44973 |
| 46 | 12 | 10.9797 | 9.007423 | 10.85294 |
| 47 | 13 | 13.00218 | 11.85906 | 11.66916 |
| 48 | 11 | 9.039088 | 9.96824 | 10.26221 |
| 49 | 11 | 68.09621 | 34.92336 | 14.00285 |
| 50 | 11 | 14.56231 | 23.56214 | 17.17462 |
| 51 | 12 | 8.509419 | 9.01755 | 9.40285 |
| 52 | 14 | 76.40381 | 18.24434 | 9.4028389 |
| 53 | 12 | 9.48839 | 10.80858 | 10.74223 |
| 54 | 9 | 8.946056 | 13.41358 | 12.91555 |
| 55 | 11 | 12.59188 | 10.37333 | 8.874502 |
| 56 | 9 | 10.9734 | 8.649952 | 8.905463 |
| 57 | 11 | 144.5263 | -23.324 | 30.73042 |
| 58 | 8 | 9.029521 | 8.385873 | 6.691186 |
| 59 | 9 | 93.00362 | 22.15699 | 250.6473 |
| 60 | 7.6 | 11.46156 | 10.09521 | 9.347317 |
| 61 | 7.6 | 10.2671 | 9.367011 | 8.236104 |
| 62 | 7.2 | 9.370786 | 9.989403 | 9.276845 |
| 63 | 7.4 | 15.97045 | 10.07663 | 8.208839 |
| 64 | 6 | 7.641761 | 8.757911 | 8.066263 |
| 65 | 6 | 11.3324 | 10.0268 | 10.71909 |
| 66 | 11 | 11.32639 | 11.16147 | 11.73802 |
| 67 | 12 | 9.832461 | 9.281555 | 9.520726 |
| 68 | 14 | 13.52455 | 13.59668 | 13.53656 |

图 4.8 展示了我们提出的 GMDH-LM 网络的网络连接图示；这种图示表示对于理解成功节点如何从一层连接到下一层，直到网络在输出层找到最佳解非常有帮助。这种 GMDH 类型网络在与改进的 Levenberg–Marquardt 技术结合建模时的准确行为，也用于寻找多项式最准确的权重，如图 4.6 所示。可以看出，预测值紧密跟随实际值，除了实验编号 49、57 和 59 存在一些明显偏差外。图 4.7 展示了 GMDH-LM 网络的预测值和绝对差值误差。

GMDH 算法中的系数使用奇异值分解（SVD）方法、伪逆（PI）方法和 Levenberg-Marquardt 估计方法进行估计。我们选择


表 4.9. 四层误差比较。

| 试验编号 | SVD | PI | LM |
|---|---|---|---|
| 1 | 0.19325 | 0.193654 | 0.150289 |
| 2 | 0.013175 | 1.258633 | 1.012584 |
| 3 | 0.274181 | 0.50789 | 0.464753 |
| 4 | 0.438684 | 0.29388 | 0.229065 |
| 5 | 0.73571 | 0.592567 | 0.552724 |
| 6 | 0.015414 | 0.024215 | 0.070102 |
| 7 | 0.444235 | 0.236482 | 0.058289 |
| 8 | 0.796004 | 0.278182 | 0.297498 |
| 9 | 0.381572 | 0.965739 | 0.726812 |
| 10 | 0.144067 | 0.153523 | 0.14873 |
| 11 | 0.302498 | 0.583396 | 0.608325 |
| 12 | 0.426366 | 0.665638 | 0.439769 |
| 13 | 0.012049 | 0.679222 | 0.054659 |
| 14 | 0.241929 | 0.249904 | 0.014027 |
| 15 | 0.538148 | 0.484014 | 0.39919 |
| 16 | 0.769822 | 0.465334 | 0.166617 |
| 17 | 0.638401 | 0.70781 | 0.366179 |
| 18 | 0.118117 | 0.513669 | 0.12684 |
| 19 | 2.722462 | 2.666121 | 1.351486 |
| 20 | 5.810392 | 9.760582 | 0.234513 |
| 21 | 2.357845 | 1.435769 | 0.970842 |
| 22 | 0.224436 | 0.417107 | 0.06441 |
| 23 | 0.287168 | 0.024987 | 0.13788 |
| 24 | 0.177144 | 0.011761 | 0.797825 |
| 25 | 0.212652 | 0.20569 | 0.107382 |
| 26 | 0.291926 | 1.241579 | 1.409326 |
| 27 | 0.685057 | 0.376981 | 0.313636 |
| 28 | 0.4487 | 0.259044 | 0.319951 |
| 29 | 9.759514 | 79.36843 | 43.94371 |
| 30 | 0.106657 | 0.515603 | 0.735923 |
| 31 | 0.0071 | 0.028789 | 0.134394 |
| 32 | 0.327649 | 0.20569 | 0.15877 |
| 33 | 1.058239 | 0.373248 | 0.524444 |
| 34 | 1.449586 | 1.271521 | 1.002768 |
| 35 | 0.092883 | 0.187553 | 0.009673 |
| 36 | 0.925098 | 0.974547 | 0.159465 |
| 37 | 0.099587 | 0.283322 | 0.329333 |
| 38 | 0.013528 | 0.859271 | 0.350004 |
| 39 | 5.218548 | 7.964581 | 0.502934 |
| 40 | 7.520626 | 0.249147 | 0.760219 |
| 41 | 0.074254 | 0.036734 | 0.167899 |
| 42 | 0.248386 | 0.311516 | 0.284109 |
| 43 | 0.114886 | 0.097457 | 0.353621 |
| 44 | 2.317864 | 0.093131 | 0.495822 |
| 45 | 0.133433 | 0.415712 | 0.375382 |
| 46 | 0.148561 | 0.435734 | 0.167018 |
| 47 | 0.000912 | 0.477325 | 0.556772 |
| 48 | 0.744041 | 0.391487 | 0.270944 |
| 49 | 1.77579 | 0.744058 | 0.093394 |
| 50 | 0.134947 | 0.475876 | 0.233906 |
| 51 | 0.603487 | 0.487276 | 0.425106 |
| 52 | 1.234806 | 1.128677 | 0.968352 |
| 53 | 0.620246 | 0.491718 | 0.310608 |
| 54 | 0.002172 | 0.177745 | 0.157688 |
| 55 | 0.324284 | 0.12766 | 0.432988 |
| 56 | 3.064305 | 0.543556 | 0.146797 |
| 57 | 2.741832 | 0.70481 | 0.405145 |
| 58 | 0.620252 | 0.232476 | 0.788517 |
| 59 | 0.491117 | 0.076921 | 1.41276 |
| 60 | 6.697795 | 4.327889 | 0.3030685 |
| 61 | 0.503747 | 0.533743 | 1.020144 |
| 62 | 0.451069 | 0.579611 | 0.431549 |
| 63 | 2.145197 | 0.669965 | 0.202479 |
| 64 | 5.810392 | 9.760582 | 7.312756 |
| 65 | 1.025619 | 0.774504 | 0.307657 |
| 66 | 0.074254 | 0.036734 | 0.167899 |
| 67 | 0.378511 | 0.474714 | 0.432948 |
| 68 | 0.114886 | 0.097457 | 0.111984 |
| MAPE | 1.168731 | 2.111219 | 0.668047 |

这些方法是因为它们是参数优化中已知且流行的方法。结果表明，SVD 方法非常快；PI 方法在预测误差方面有大量的算术计算，并且比任何其他方法都更耗时。它没有能力处理层数和/或神经元数量增加的多方面情况。另一方面，LM 方法有能力处理出现奇异性的病态情况。

表 4.10. 不同方法的误差、MAPE 和预计时间比较。

| | SVD | PI | LM |
|---|---|---|---|
| 训练误差 | 0.378508 | 5.421033 | 0.313921 |
| 测试误差 | 1.517429 | 1.182044 | 1.097938 |
| MAPE (总计) | 0.815197 | 3.849177 | 0.61667 |
| 预计时间 (秒) | 130.955249 | 1005.374115 | 455.453042 |

![](img/daa8dcd2f00ff4b3696b74df18c75074_221_0.png)

图 4.1. 两层训练和测试数据上的性能指标。

LM 技术用于计算系数，在层数和神经元数量增加的情况下，优于“直接求解正规方程”，但计算成本高。LM 方法比 SVD 方法更准确，但在计算上比 SVD 方法更耗时。PI 方法无法处理包含大量神经元和层的复杂场景。此外，它比其他方法更耗时。改进的 LM 方法是应用于 GMDH 算法的最佳方法，该架构专注于改进经典 LM 方法中的时间计算。GMDH-LM 方法是一个相当

![](img/daa8dcd2f00ff4b3696b74df18c75074_222_0.png)

图 4.2. 不同层数上的平均误差。

![](img/daa8dcd2f00ff4b3696b74df18c75074_222_1.png)

图 4.3. 两层训练和测试数据上的性能指标。

![](img/daa8dcd2f00ff4b3696b74df18c75074_223_0.png)

图 4.4. 三层训练和测试数据上的性能指标。

![](img/daa8dcd2f00ff4b3696b74df18c75074_223_1.png)

图 4.5. 四层训练和测试数据上的性能指标。

![](img/daa8dcd2f00ff4b3696b74df18c75074_224_0.png)

图 4.6. GMDH-LM 实际和预测图。

![](img/daa8dcd2f00ff4b3696b74df18c75074_224_1.png)

图 4.7. GMDH-LM 预测和绝对差异误差。

![](img/daa8dcd2f00ff4b3696b74df18c75074_225_0.png)

图 4.8. 看板系统中 GMDH-LM 网络连接结构的图形表示。

好的一致性，在这两个巨大的案例之间发现了相当适合实际应用的良好结果。这种演化的 2 隐藏层 GMDH 类型网络的配置也在图 4.8 中说明：

```
z1 = -32.9652 + 0.153768x1 + 0.076551x5 - 0.12999x1^2
- 4.6E-05x2^2 + 0.002662x1x5,
z2 = 12.43097 + 0.120575x2 - 0.123869x3 - 0.0191x2^2
- 0.06303x3^2 + 0.0454208x2x3,
z3 = - 0.36839 + 0.511909x3 - 0.835033x4 - 0.00839x3^2
- 0.0292x4^2 + 0.000613x3x4,
f1 = 409.0847 - 43.2289z1 - 36.9531z3 + 1.268331z1^2
+ 0.098063z3^2 + 1.789357z1z3,
f2 = 58.70075 + 1.254165z1 - 11.8796z2 - 0.13131z1^2
+ 0.518262z2^2 + 0.166494z1z2,
TYS = 67.4449 - 3.23016f_1 - 8.29554f_2 + 0.063436f_1^2 + 0.248207f_2^2 + 0.220129f_1f_2.
```

### 5. 结论

我们提出了一种用于架构开发的新算法，该算法采用了许多其他现有方法的最佳特性。新算法遵循与最小二乘法中使用的方法类似，以计算神经元函数的权重。虽然它最初并非用于计算网络中权重的目的，但可以轻松地适应这一现代目的。最小二乘问题可以通过通用优化方法求解，但研究人员提供了更高效的特殊方法。数据通常会对此方法收敛。但是，当它们不收敛时，该方法可以轻松识别这种不收敛情况。

在本研究中，创建了一种用于最终装配线产品系统中平均时间准确预测的增强算法。还比较和评估了一些可以创建预测模型的增强 GMDH 算法，并证明了 GMDH 类型算法的有效性。由 Gilbar 作为其博士论文的一部分开发的经典算法，构成了本章中使用的 GMDH 算法的基础 [8]。最后，它已被修改以调整实验期间的计算时间。

目前，存在许多形成神经网络的方法，但大多数这些方法都需要一些关于最终网络结构的先验知识。这些算法可能非常耗时，并需要大量的计算资源。

在大多数情况下，传统算法在花费大量时间和资源之前，无法预测网络是否会收敛。因此，通过选择传统方法论中最好和最有用的原则，这种新算法结合了这些特性，以形成一种创建神经网络的高效且强大的方法。

该算法大多类似于 GMDH，这是由 Ivakhnenko [12] 开发的方法——该领域的著名研究人员


1968年的控制论。虽然GMDH最初并非为神经网络的开发而创建，但它已显著发展，可应用于广泛的领域。

我们的新算法经过调整，以减少LM方法（也用于计算GMDH算法中的系数）的计算时间，其预测精度显著提高。测试表明，滞后调整的GMDH算法非常准确，在某些情况下几乎与看板系统中的测量时间值一样精确。对于复杂库存系统的即时制造，需要一个可执行的建模工具，以便在触发和重组生产线之前做出有效决策。JIT理念被应用于生产处理过程，该研究提出了一种通过新型GMDH网络建模来建模看板系统的新方法。

本研究的主要目标是开发一种新型GMDH网络。此次修改的最终目标是为柔性生产线开发一种原型人工智能系统，以优化物料运输流程，平衡整个生产线，并进行更准确的预测，从而优化各阶段缓冲区的布置。通过平衡物料需求可以实现真正平衡的物料流动系统，这种优化可以通过分析和统计建模以及基于进化模拟的方法来完成。

在本研究考虑的案例中，所提出的基于GMDH-LM的方法创建了一个准确的预测模型，与本研究中的其他方法相比具有更好的预测性能。对于看板数据集，GMDH-LM网络的预测精度明显优于其他GMDH组合（SVD-GMDH、PI-GMDH）算法。而对于该数据集，SVD-GMDH方法的计算时间明显优于PI-GMDH和LM-GMDH算法。

所提方法的优点之一是采用SVD方法用于LM方法中的初始猜测估计，通过减少LM方法中的计算时间可以克服LM方法的困难。本研究在LM方法中采用SVD方法进行初始猜测估计。对于给定的输入参数，它将计算时间减少了40%。此外，所提方法的另一个优点是将GMDH与GA方法相结合以优化GMDH算法的结构。预测器的下一个好处是，每个点的训练集比涉及所有现有训练集的全局预测器小得多，从而可以节省内存空间。

最后，所提GMDH-LM方法的主要优势在于其克服原始GMDH算法缺陷的能力，即所提算法在设计过程中的结构不是预先指定的，可以自动自组织。它具有高度的灵活性，因为每个节点和连接配置与传统的GMDH算法不同。新的GMDH网络不局限于相邻层，并在结构和参数上实现了完全优化。

### REFERENCES

- [1] Amanifard, N., Nariman-Zadeh, N., Borji, M., Khalkhali, A. & Habibdoust, A. (2008) 使用GMDH类型神经网络和遗传算法对微通道中传热和流量系数进行建模和Pareto优化, *能源转换与管理*, **49**, No. 2, 311–325.
- [2] Bishop, C. (1995) *模式识别神经网络*, Oxford University Press, Oxford.
- [3] Chatfield, C. (1988) 苹果、橙子与均方误差, *国际预测杂志*, **4**, 515–518.
- [4] Dan, H., Yamashita, N. & Fukushima, M. (2002) 局部误差界条件下不精确Levenberg–Marquardt方法的收敛性质, *优化方法与软件*, **17**, No. 4, 605–626.
- [5] Evelyn, A. (2004) Levenberg-Marquardt方法的一种变体：提高效率的尝试, 硕士论文, 麻省理工学院.
- [6] Farlow, S. J. (1984) *建模中的自组织方法：GMDH类型算法*, Marcel Dekker Inc, Basel, NY.
- [7] Fliege, J., Drummond, L. M. & Svaiter, B. F. (2009) 多目标优化的牛顿方法, *SIAM优化杂志*, **20**, 602–626.
- [8] Gilbert, T. & Pandya, A. (2002) 使用GMDH类型算法进行神经网络的软件开发与仿真, 在: *SCI 2002会议论文集*, Orlando, FL, 7月14–17日.
- [9] Hiassat, M., Abdoh, M. & Mort, N. (2003) 使用遗传编程改进时间序列预测中的GMDH, 在: *统计数据挖掘与知识发现*, 编: Bozdogan, H., Chapman & Hall/CRC, 第257–268页.
- [10] Iba, H., De Garis, H. & Sato, T. (1994) 基于最小描述长度原理的遗传编程. 在: 遗传编程进展, 编: Kinnear, K. E. Jr., MIT, Cambridge, 第265-284页.
- [11] Iba, H., De Garis, H. & Sato, T. (1995) 系统识别的遗传编程数值方法. 进化计算, 3, No. 4, 417-452.
- [12] Ivakhnenko, A. G. (1968) 数据处理组方法——随机逼近方法的竞争者. 苏联自动控制, 13, No. 3, 43-55.
- [13] Ivakhnenko, A. G. (1970) 工程控制论问题中的启发式自组织. 自动化, 6, 207-219.
- [14] Ivakhnenko, A. G. (1971) 复杂系统的多项式理论, IEEE系统、人与控制论汇刊, SMC-1, 364-378.
- [15] Ivakhnenko, A. G. (1966). 数据处理组方法——随机逼近方法的竞争者. 苏联自动控制, 13, 43-71.
- [16] Ivakhnenko, A. G. & Ivakhnenko, G. A. (1996) 离散和连续识别系统的比较, 模式识别与图像分析, 6, No. 3, 445-447.
- [17] Kim, D. & Park, G.-T. (2005) 进化优化中的GMDH类型神经网络建模. 在: 应用人工智能创新, 计算机科学讲义, 第3533卷, Springer, Berlin, 第563-570页.
- [18] Kumar Shukla, P., "非线性方程、多目标优化和互补性问题的Levenberg-Marquardt算法," 论文, Fakultät Mathematik und Naturwissenschaften, Technische Universität Dresden, http://www.qucosa.de/reserche/frontdoor/?tx_shubopusfrontend%5Bid%5D=urn:nbn:de:bsz:14-qucosa-27372.
- [19] Lampton, M. (1997) Levenberg-Marquardt非线性最小二乘方法的阻尼与去阻尼策略, 计算物理, 11, No. 1, 110-115.
- [20] Levenberg, K. (1944) 解决最小二乘中某些非线性问题的方法, 应用数学季刊, 2, No. 2, 164-168.
- [21] Lora, A. T., Riquelme, J. C. & Ramos, J. L. M. (2003) 基于kNN的负荷预测误差对最优能源生产的影响, 计算机科学讲义, 第2902卷, Heidelberg, Springer, 第189-203页.
- [22] Lourad, M. I. (2005) Levenard实现的Levenberg-Marquardt算法简要描述, 手稿, 希腊公开大学计算机科学与技术研究所, Crete, Greece, Hellas研究与技术基金会 (Forth).
- [23] Madala, H. R. & Ivakhnenko, A. G. (1994) 复杂系统建模的归纳学习算法, CRC Press, Boca Raton.
- [24] Madsen, K., Nielsen, N. B. & Tingleff, O. (2004) 非线性最小二乘问题的方法, 技术报告, 丹麦技术大学信息学与数学建模.
- [25] Marquardt, D. W. (1963) 非线性参数最小二乘估计的一种算法, SIAM应用数学杂志, 11, No. 2, 431-441.
- [26] Monden, Y. (1993) 丰田生产方式, 第2版, 工业工程与管理出版社, 第235-260页.
- [27] Müller, J. A. & Lenke, F. (1999) 自组织数据挖掘：从数据中提取知识的智能方法, Dresden, Berlin.
- [28] Nariman-Zadeh, N., Darvize, A. & Ahmad-Zadeh, G. R. (2003) 使用奇异值分解对爆炸切割过程进行建模和预测的GMDH类型神经网络混合遗传设计, 机械工程师学会论文集, 217, Part B, 779-790.
- [29] Naween, M., Jayaraman, S., Ramamath, V. & Chandhuri, S. (2010) 逆问题的修正Levenberg-Marquardt算法. 在: 模拟进化与学习, 计算机科学讲义, 第6457卷, Springer, 第623-632页.
- [30] Nikolava, N. Y. & Iba, H. (2003) 时间序列建模的多项式谐波GMDH学习网络, 神经网络, 16, 1527-1540.
- [31] Oh, S.-K., Park, B.-J. & Kim, H.-K. (2005) 基于线性模糊推理规则的遗传优化混合模糊神经网络, 国际控制、自动化与系统杂志, 3, No. 2, 183-194.
- [32] Onwubolu, G. C. (2008) 用于建模和预测的混合差分进化与数据处理组方法网络设计, 信息科学, 178, 3618-3634.
- [33] Onwubolu, G. C. (2009) 混合差分进化与GMDH系统, Springer, Berlin.
- [34] Onwubolu, G. C., Burgyan, P. & Lenke, F. (2008) 使用增强GMDH学习网络对铣削刀具磨损进行建模, 国际先进制造技术杂志, 39, 1080-1092.
- [35] Onwubolu, G. C., Sharma, S., Dayal, A., Bhartu, D., Shankar, A. & Katafono, K. (2008) 用于归纳建模的混合粒子群优化与数据处理组方法. 在: 国际归纳建模会议论文集, Kyiv, Ukraine, 9月15-19日.
- [36] Parente, M., Makarewicz, H. D. & Bishop, J. L. (2011) 使用非线性最小二乘曲线拟合对矿物吸收带进行分解：应用于火星陨石和CRISM数据, 行星与空间科学, 59, No. 5-6, 412-423.
- [37] Park, H.-S., Park, B.-J., Kim, H.-K. & Oh, S.-K. (2004) 基于遗传优化多层感知器架构的自组织多项式神经网络, 国际控制、自动化与系统杂志, 2, No. 4, 423-434.
- [38] Press, W. H., Flannery, B. P., Teukolsky, S. A. & Vetterling, W. T. (1986) 数值食谱：科学计算的艺术, 第1版, Cambridge University Press, New York.
- [39] Robinson, C. (1998) 使用遗传算法和神经网络对时间序列预测的多项式模型进行多目标优化, 博士论文, 英国谢菲尔德大学自动控制与系统工程系.
- [40] Rosenblatt, F. (1958) 感知器：大脑中信息存储和组织的概率模型. 心理学评论 6, 386-408.
- [41] Sedighi, M., Khandani, M. & Shokrollahi, H. (2010) 使用Hopkinson压力棒试验结果对高应变率本构模型进行参数识别的方法, 材料科学与工程 A, 527, No. 15, 3521-3528.




- [42] Sorjamaa, A., Reyhani, N. & Lendasse, A. (2005) k-NN近似器的输入与结构选择. 载于: *计算智能与生物启发系统，计算机科学讲义*, Vol. 3512, Springer, Heidelberg, pp. 985–992.
- [43] Spillman, G. (1999) 应用人工神经网络预测英国地表臭氧浓度, *应用地理学*, **19**, No. 2, 123–136.
- [44] Thakkar, J. (2011) 输血期间血细胞比容预测的新型神经网络范式, 硕士论文, Florida Atlantic University.
- [45] Walker, O., Varadan, R. & Pushman, D. (2004) 利用计算机程序ROTDIF从15N弛豫数据中高效准确确定分子的整体旋转扩散张量, *磁共振杂志*, **168**, No. 2, 336–345.
- [46] Xiang, J., Cheng, D., Schindlwein, F. S. & Jones, N. B. (2003) 关于已识别Cole–Cole模型的适用性, *计算地球科学*, **29**, No. 5, 647–654.

### 附录

将需要使用以下文件：FITTING M-file 用于 Fitting.fig（*主程序*），H = FITTING 返回新 FITTING 的句柄或现有单例的句柄。

FITTING ('CALLBACK', hObject, eventData, handles, ...) 使用给定的输入参数调用 FITTING.M 中名为 CALLBACK 的局部函数。

FITTING ('Property', 'Value' ...) 创建新的 FITTING 或激活现有单例。从左到右，属性值对在调用 Fitting Opening Fcn 之前应用于 GUI。无法识别的属性名或无效值会导致属性应用停止。所有输入均通过 varargin 传递给 Fitting_OpeningFcn。请参阅 GUIDE 工具菜单中的 GUI 选项。选择“GUI 仅允许运行一个实例（单例）”。

有多种方法可以编程让 GUI 等待用户输入。我们使用 MATLAB 的自定义对话框函数之一。主程序中有一个与对话框相关的代码列表。

下一步是使用全局变量在 MATLAB 中正常存储。要理解函数，必须首先了解全局变量是使用 global 命令创建的。在该函数中定义的变量在函数返回时会自动从内存中清除。MATLAB 脚本文件将所有变量存储在调用工作区中。如果从命令行调用 MATLAB 脚本，则变量存储在基础工作区中。可以使用 global 命令查看此工作区的内容。我们无法直接在全局工作区中工作，但可以使用 GLOBAL 命令将另一个工作区中的变量声明为全局变量。

str2double 将字符串转换为 MATLAB® 双精度表示。字符串可以包含数字、逗号（千位分隔符）、小数点、前导 + 或 - 号、前面带有 10 的幂次比例因子的 "e" 以及复数单位。以下命令展示了如何使用函数。

```
% --- Executes just before Fitting is made visible.
function OpeningFcn(hObject, eventdata, handles, varargin)
% This function has no output args, see OutputFcn.
% hObject handle to figure
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
% varargin command line arguments to Fitting (see VARARGIN)
% Choose default command line output for Fitting
handles.output = hObject;
```

```
% Update handles structure
guidata(hObject, handles);
% UIWAIT makes Fitting wait for user response (see UIRESUME)
% uiwait(handles.figure1);
```

```
% --- Outputs from this function are returned to the command line.
function varargout = Fitting_OutputFcn(hObject, eventdata, handles)
% varargout cell array for returning output args (see VARARGOUT);
% hObject handle to figure
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
% Get default command line output from handles structure
varargout{1} = handles.output;
```

```
function nopop_Callback(hObject, eventdata, handles)
% hObject handle to nopop (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
% Hints: get(hObject,'String') returns contents of nopop as text
% str2double(get(hObject,'String')) returns contents of nopop as a double
global Npop
Npop=str2double(get(hObject,'String'));
% --- Executes during object creation, after setting all properties.
function nopop_CreateFcn(hObject, eventdata, handles)
% hObject    handle to nopop (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    empty - handles not created until after all CreateFcns called
% Hint: edit controls usually have a white background on Windows.
%
%     if ispc && isequal(get(hObject,'BackgroundColor'),
%         get(0,'defaultUicontrolBackgroundColor'))
%         set(hObject,'BackgroundColor','white');
%     end
end
```

```
function nhl_Callback(hObject, eventdata, handles)
% hObject    handle to nhl (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    structure with handles and user data (see GUIDATA)
%
%     get(hObject,'String') returns contents of nhl as text
%     str2double(get(hObject,'String')) returns contents of nhl as a double
global N_hl
N_hl=str2double(get(hObject,'String'));
% --- Executes during object creation, after setting all properties.
function nhl_CreateFcn(hObject, eventdata, handles)
% hObject    handle to nhl (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    empty - handles not created until after all CreateFcns called
% Hint: edit controls usually have a white background on Windows.
%
%     if ispc && isequal(get(hObject,'BackgroundColor'),
%         get(0,'defaultUicontrolBackgroundColor'))
%         set(hObject,'BackgroundColor','white');
%     end
end
```

```
function crosprob_Callback(hObject, eventdata, handles)
% hObject    handle to crosprob (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles    structure with handles and user data (see GUIDATA)
%
%     get(hObject,'String') returns contents of crosprob as text
%     str2double(get(hObject,'String')) returns contents of crosprob as a double
global pc
pc=str2double(get(hObject,'String'));
% --- Executes during object creation, after setting all properties.
function crosprob_CreateFcn(hObject, eventdata, handles)
% hObject handle to crosprob (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)

% Hint: edit controls usually have a white background on Windows.
% See ISPC and COMPUTER.
if ispc & isequal(get(hObject,'BackgroundColor'), ...
    get(0,'defaultUicontrolBackgroundColor'))
    set(hObject,'BackgroundColor','white');
end
```

```
function mutaprob_Callback(hObject, eventdata, handles)
% hObject handle to mutaprob (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)

% Hints: get(hObject,'String') returns contents of mutaprob as text
% str2double(get(hObject,'String')) returns contents of mutaprob as a double
global ppm
ppm=str2double(get(hObject,'String'));
```

```
% --- Executes during object creation, after setting all properties.
function mutaprob_CreateFcn(hObject, eventdata, handles)
% hObject handle to mutaprob (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)

% Hint: edit controls usually have a white background on Windows.
% See ISPC and COMPUTER.
if ispc & isequal(get(hObject,'BackgroundColor'), ...
    get(0,'defaultUicontrolBackgroundColor'))
    set(hObject,'BackgroundColor','white');
end
```

```
function nene_Callback(hObject, eventdata, handles)
% hObject handle to nene (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)

% Hints: get(hObject,'String') returns contents of nene as text
% str2double(get(hObject,'String')) returns contents of nene as a double
global N_Generation
```


```
N.Generation=str2double(get(hObject,'String'));

% --- Executes during object creation, after setting all properties.
function none_CreateFcn(hObject, eventdata, handles)
% hObject    handle to none (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    empty - handles not created until after all CreateFcns called

% Hint: edit controls usually have a white background on Windows.
%       See ISPC and COMPUTER.
if ispc & isequal(get(hObject,'BackgroundColor'),
get(0,'defaultUicontrolBackgroundColor'))
    set(hObject,'BackgroundColor','white');
end
```

```
function nted_Callback(hObject, eventdata, handles)
% hObject    handle to nted (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    structure with handles and user data (see GUIDATA)

% Hint: get(hObject,'String') returns contents of nted as text
%       str2double(get(hObject,'String')) returns contents of nted as a
double
global N.Prediction
N.Prediction=str2double(get(hObject,'String'));
% --- Executes during object creation, after setting all properties.
function nted_CreateFcn(hObject, eventdata, handles)
% hObject    handle to nted (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    empty - handles not created until after all CreateFcns called

% Hint: edit controls usually have a white background on Windows.
if ispc & isequal(get(hObject,'BackgroundColor'),
get(0,'defaultUicontrolBackgroundColor'))
    set(hObject,'BackgroundColor','white');
end
```

```
function firstseed_Callback(hObject, eventdata, handles)
% hObject    handle to firstseed (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    structure with handles and user data (see GUIDATA)

% Hint: get(hObject,'String') returns contents of firstseed as text
%       str2double(get(hObject,'String')) returns contents of firstseed as
a double
global first_seed
first_seed=str2double(get(hObject,'String'));
```

```
% --- Executes during object creation, after setting all properties.
function firstseed_CreateFcn(hobject, eventdata, handles)
% hobject    handle to firstseed (see GCBO)
% eventdata  reserved - to be defined in a future version of MATLAB
% handles    empty - handles not created until after all CreateFcns called

% Hint: edit controls usually have a white background on Windows.
%       See ISPC and COMPUTER.
if ispc & isequal(get(hobject,'BackgroundColor'), ...
   get(0,'defaultUicontrolBackgroundColor'))
    set(hobject,'BackgroundColor','white');
end
```

![](img/daa8dcd2f00ff4b3696b74df18c75074_236_0.png)

下面的命令展示了如何创建菜单。

```
function File_Callback(hobject, eventdata, handles)
% hobject handle to File (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
%
------------------------------------------------------------
function Open_Callback(hobject, eventdata, handles)
% hobject handle to Open (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
%
information = uigetfile('*.m');
if ~isequal(information, 0)
Open(information);
run information
end
%
------------------------------------------------------------
function Exit_Callback(hobject, eventdata, handles)
% hobject handle to Exit (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
%
exit
%
------------------------------------------------------------
function Print_Callback(hobject, eventdata, handles)
% hobject handle to Print (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
```

在此步骤中，我们需要根据以下三种方法选择系数计算方法。

![](img/daa8dcd2f00ff4b3696b74df18c75074_237_0.png)

```matlab
function SNE_Callback(hObject, eventdata, handles)
% hObject handle to SNE (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
% Hint: get(hObject,'Value') returns toggle state of SNE
global metfocal
if get(hObject,'Value')
metfocal=2;
title('SNE Method','Color','R')
else title('')
end
% --- Executes on button press in SVD.
function SVD_Callback(hObject, eventdata, handles)
% hObject handle to SVD (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
% Hint: get(hObject,'Value') returns toggle state of SVD
global metfocal
if get(hObject,'Value')
metfocal=1;
title('SVD Method','Color','R')
else title('')
end
% --- Executes on button press in LM.
function LM_Callback(hObject, eventdata, handles)
% hObject handle to LM (see GCBO)
% eventdata reserved - to be defined in a future version of MATLAB
% handles structure with handles and user data (see GUIDATA)
% Hint: get(hObject,'Value') returns toggle state of LM
global metfocal
if get(hObject,'Value')
metfocal=3;
title('LM Method','Color','R')
else title('')
end
```

LM算法需要为待估计参数提供初始猜测值（IG）。我们为初始猜测选择a=10、b=1、c=35、d=4、e=5和f=75的值。用于优化参数的LM算法主代码如下所示：

```
global IG
global N_Prediction
global informations
IG=[10 1 35 4 5 75];
run c:\Users\MATLAB\information;
[Rinputs,Cinputs]=size(informations);
for i=1:Cinputs-2
xin(:,i)=informations(:,i+1);
end
informations(:,Cinputs)
y='y';
Y=[qe1_mb]=size(xin);
Xin_col=amb;
global N_trn
N_trn=qe1-N_Prediction
tic
cc
global metofcal
cc
global N_pop
XL_pop=50*input('no pop:');
global N_HL
XL_HL=2*input('Hidden Layer:');
global pc
pc=0.5*input('crossover prob.');
global pm
pm=1*input('Mutation prob.');
global N_Generation
XL_Generation=150*input('Generation:');
XL_Prediction=5*input('Prediction:');
%metofcal=1
input('first seed 1 or 2 or 3:')
first_seed
gfirst_seed=400*input('seed:');
[y,bestfitness,final]=main2
(informations,N_pop,N_HL,pc,pm,N_Generation,N_Prediction,metofcal,first_seed);
```

下一步是评估种群中的个体。所选个体将不做更改地复制到下一代（即新种群）。为了改进结果，应使用交叉和变异来修改所选个体。该函数在染色体的两个基因之间随机定义一个交叉点，并使用单点交叉生成两个新的临时染色体。

```matlab
function crosspop=crossno(nopc,pc,prob,sortpop,maxlen,xreg,qwe,y,seed)
seed=rand(2*1e6+seed);
crosspop=sortpop;
bcrosspop=sortpop;
mncross=fix(pc*nopc/5);
jk1=1;
beforesele(1)=0.5;
ret=2;
while jk1<=mncross
pl(j1)=0;pl(2)=0;
jk=1;
while (pl(1)==pl(2))|(jk==1)
seed=rand(2*1e6+seed);
for hax=1:2
sel(hax)=sel2(1e6*seed);
rc(ha)=seed;
end
rc=sort(rc);
fi=1;
i=1;
while fi<2
if rc(fi)<prob(i)
bcrosspop(fi,1:maxlen)=sortpop(i,1:maxlen);
pl(fi)=i;
fi=fi+1;
beforesele(jk)=ii;
ii=0;
end
ii=ii+1;
end
[nn,mm]=size(find(beforesele==pl(1)));
[nn,mn]=size(find(beforesele==pl(2)));
if (mn>1)&(mn>1)
else
jk=2;
end
beforesele(ret)=pl(1);
beforesele(ret+1)=pl(2);
ret=ret+2;
end
end
[n,v]=find(bcrosspop(1,:));
[mn,mn,vvl]=find(bcrosspop(2,:));
[n,al]=size(v);
[n,mn]=size(vv);
ret=mn
n=mn;
end

k=n;

if k==maxlen
    k=1;
end
seed=rand(1e6*seed);
cu=ceil(1*seed);
cu=cu+1;
sav=bcrosspop(1,:);
bcrosspop(1,cu:maxlen)=bcrosspop(2,cu:maxlen);
bcrosspop(2,cu:maxlen)=sav(1,cu:maxlen);
jp=1;
[b1,i1]=find(bcrosspop(iy,j)==bcrosspop(1,1));
[io,jo,cv]=find(bcrosspop(iy,:));
[m,n]=size(cv);
[mn,nn]=size(BB1);
B2=find(bcrosspop(iy+1,:)==bcrosspop(2,1));
[1,cv2]=find(bcrosspop(iu+1,:));
[m,n2]=size(cv2);
[mn2,nn2]=size(B22);
if (m==n2)&(mn2==mn2)
    jk1=jk1+1;
    bcrosspop(pl(1),:)=bcrosspop(1,:);
    bcrosspop(pl(2),:)=bcrosspop(2,:);
end
end
clear beforesele
```

该函数遍历染色体中的所有基因，并根据变异概率变量以概率pmut翻转相应的位。要实现变异，请输入以下代码：

```
function mutpop=muta(pop,len,npop,ninp,pam,maxlen,sortpop,prob,seed)
seed=rand(1e6*seed);
mutpop=sortpop;
mut=ceil(pam*pop);
for j=1:mut
seed=rand(1e6*seed);
nmp=ceil(popnpran(1e6*seed));
end
for zx=1:mut
for ia=1:len(zx)
seed=rand(1e6*seed);
poi=ceil(ninpran2(1e6*seed));
mutpop(zx,ia)=poi;
end
end
end
function [sortpop,prob]=propop(npop,fit,sortfit,pop,maxlen)
```





```matlab
i=1;
while i<=npop
    [oo,pp]=find(fit==sortfit(i));
    [ii,jj]=size(pp);
    for b=1:jj
        i=i+1;
        maxlen=pop(pp(b,1):maxlen)=pop(pp(b,1):maxlen);
    end
    i=i+1;
end
```

该程序仅评估单一代，然后生成新种群而不进行评估。几乎总是需要多次迭代评估、选择和繁殖的过程。因此，在主程序中定义变量范围后，紧接着定义代数变量。接下来，添加一个for循环来迭代刚刚定义的代数。最后，添加一行代码，在每一代结束时打印最佳适应度值及其对应的坐标(x)；

```matlab
tofit=sum(fit);
prob=sortfit/tofit;
prob=cumsum(prob);
function repro=repro(npop,sortpop,prob,seed)
    seed=rand2(1e6*seed);
    for i=1:npop
        seed=rand2(1e6*seed);
        rnums(i)=seed;
    end
    rnums=sort(rnums);
    if rnums(1)<1
        while newin<=npop
            if rnums(newin)<prob(fitin)
                repro(newin,:) = sortpop(fitin,:);
                newin = newin+1;
            else
                fitin = fitin + 1;
            end
        end
    end
end
```

函数LMfmlsqman用于在最小二乘意义下求解超定非线性方程组的最优解。标准Levenberg-Marquardt算法多年前由Fletcher修改并用FORTRAN编码。此版本的LMfmlsq是其完整的MATLAB实现，并通过将迭代参数设置为选项来补充。

```matlab
function [xf, SS, cnt, res, XY] = LMFminsqnan(varargin)
    echo off
    if nargin==0 & nargout==0
        help LMFminsqnan
        return
    end
    % Display help
    if nargin==0 || (nargin==1 & strcmpi('default',varargin{1}))
        xf.Display = 0; % no print of iterations
        xf.Jacobian = 'fjacx'; % finite difference Jacobian approximation
        xf.MaxIter = 100; % maximum number of iterations allowed
        xf.ScaleD = []; % automatic scaling by D = diag(diag(X'*J))
        xf.TolX = 1e-7; % tolerance for final function value
        xf.TolFun = 1e-7; % tolerance for difference of x-solutions
        xf.Printf = 'printf'; % display results
        xf.Trace = 0; % don't save intermediate results
        xf.Lambda = 0; % start with Newton iteration
        return
    elseif isstruct(varargin{1}) % Options=LMFminsqnan(Options,'Name','Value',...)
        if ~isfield(varargin{1},'Jacobian')
            error('Options Structure not Correct for LMFminsqnan.')
        end
    end
    xf = varargin{1}; % Options
    for i=2:2:nargin-1
        name = varargin{i}; % option to be updated
        if ~ischar(name)
            error('Parameter Names Must Be Strings.')
        end
        name = lower(name);
        value = varargin{i+1}; % value of the option
        if strcmp(name,'display')
            xf.Display = value;
        elseif strncmp(name,'d',1)
            xf.TolFun = value(1);
        elseif strncmp(name,'x',1)
            xf.TolX = value(1);
        elseif strncmp(name,'j',1)
            xf.Jacobian = value;
        elseif strncmp(name,'m',1)
            xf.MaxIter = value(1);
        elseif strncmp(name,'s',1)
            xf.ScaleD = value;
        elseif strncmp(name,'p',1)
            xf.Printf = value;
        elseif strncmp(name,'t',1)
            xf.Trace = value;
        elseif strncmp(name,'l',1)
            xf.Lambda = value;
        else
            disp(['Unknown Parameter ' name '--> ' name])
        end
        return
    elseif ischar(varargin{1}) % check for Options=LMFminsqnan('Name',Value,...)
        Pnames = char('display','funtol','xtol','jacobian','maxiter','scaled',...
            'printf','trace','lambda');
        if strncmpi(varargin{1},Pnames,length(varargin{1}))
            xf = LMFminsqnan('default'); % get default values
            xf = LMFminsqnan(xf,varargin{:});
            return
        end
    end
end
end
%%%%% OPTIONS %%%%%%
X = varargin{1}; % function handle
FUN = varargin{1}; % function handle
if ~(isvarname(FUN) | isa(FUN,'function_handle'))
    error('FUN Must be a Function Handle or M-file Name.')
end
xc = varargin{2}; % Xo
if ~exist('options','var')
    options = LMFminsqnan('default');
end
end
if nargin>=2 % OPTIONS
    if isstruct(varargin{3})
        options = varargin{3};
    else
        for i=3:2:size(varargin,2)-1
            options = LMFminsqnan(options, varargin{i}, varargin{i+1});
        end
    end
else
    if ~exist('options','var')
        options = LMFminsqnan('default');
    end
end
end
%%%%% INITIATION OF SOLUTION %%%%%%
x = xc(:);
n = length(x);
epx = options.XTol(:);
le = length(epx);
if le==1
    epx = epx*ones(n,1);
end
fprintf('[Dimensions of vector epx %d ~ = %d]', le, n);
epst = options.FunTol(:);
ipr = options.Display;
JAC = options.Jacobian;
maxit = options.MaxIter; % maximum permitted number of iterations
prmlev = options.Print;
f = feval(FUN,x);
[A,v] = gradv(FUN,JAC,x,r,epx);
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
SS = x'*r;
res = 1;
cnt = 0;
trcKY = options.Trace; % iteration tracing
if trcKY
    XY = zeros(n,maxit);
    XY(:,1) = x;
else
    X = [];
end
D = options.ScaleD(:); % CONSTANT SCALE CONTROL D
if isempty(D)
    D = diag(A); % automatic scaling
else
    ld = length(D);
    if ld==1
        D = abs(D)*ones(n,1); % scalar of unique scaling
    elseif ld~=n
        error(['wrong number of scales D, ld = ', num2str(ld)])
    end
end
D(D<=0) = 1;
T = sqrt(D);
Rlo = 0.25; Rhi = 0.75;
l = options.Lambda; lc = 1;
cnt = zeros(n,1);
cnt = 0;
% SOLUTION
% *********** MAIN ITERATION CYCLE
while 1 % ***************************
    feval(printit,ipr,cnt,res,SS,x,dx,1,lc)
    cnt = cnt+1;
    if trcKY==1, XY(:,cnt+1)=x; end
    d = diag(A);
    s = zeros(n,1);
    % INTERNAL CYCLE
    while 1 % ~~~~~~~~~~~~~~~~~~~~~~~~~~~
        while 1
            UA = triu(A);
            L = tril(UA+diag(d+1:4*D));
            [U,p] = chol(A); % Choleski decomposition
            Y(:,p) = U;
            if p==0, break, end
            if l==0, l=1; end
            dx = U\(U'*v);
            v = dx*v;
            fin = -1;
            for i=1:n
                z = d(i)*dx(i);
                if i>1, z = z + A(1:i-1,i)*dx(1:i-1); end
                if i<n, z = z + A(i+1:n,i)*dx(i+1:n); end
                s(i) = 2*v(i)-z;
            end
            dq = s'*dx;
            s = x-dx;
            rd = feval(FUN,s);
            y = rd + rdy;
            res = res + 1;
            SSP = rd'*rd;
            dS = SS-SSP;
            fin = 1;
            if all((abs(dx)-epx)<=0) || res>=maxit || abs(dS)<=epst
                break; % The END
            end
            fin = 0;
            if dS >= Rlo*dq, break, end
            A = U;
            y = .5;
            z = 2*dq - dS;
            if z>0, y = y/z; end
            if y>5, y = .5; end
            if y<1, y = .1; end
            if y<0, y = 0; end
            y = 2*y;
            for i = 1:n
                A(i,i) = 1/A(i,i);
            end
            for i = 2:n
                for j = 1:i-1
                    A(j,j) = A(j,j) - A(j,i)*A(i,j);
                end
            end
            for i = 1:n
                for j = i:n
                    A(i,j) = abs(A(i,j:n)*A(j,j:n)');
                end
            end
            l = 0;
            tr = diag(A)*d;
            for i = 1:n
                z = A(i,i:)'*(T(i:i) + z);
                if i<n
                    i1 = i+1;
                    z = A(i,i+1:n)*T(i+1:n) + z;
                end
            end
            z = z*T(i);
            if z>=1, l = z; end
            end
            if tr<1, l = tr; end
            l = 1/l;
            lc = 1;
        end
    end
    l = 1/y;
    if dS>0, dS = -1e300; break, end
end % while INTERNAL CYCLE LOOP
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

if fin, break, end
if dS > Rhi + dq
    l = 1/2;
    if l < 1, l = 0; end
end

SS = SSP; x = s; r = rd;
[A,v] = gradv(FUN,JAC,x,r,epx);
X = X + A*v;

end % while END OF MAIN ITERATION CYCLE
% *****************************
if fin > 0
    if dS > 0
        SS = SSP;
        x = s;
    end
end
end

if ipr ~= 0
    disp('~');
    feval(xf.Printf, ipr, cnt, res, SS, x, dx, 1, lc)
end

xf = x;
if trcKY, XY(:,cnt+1) = x; end
if res >= maxit, cnt = maxit; end
return

if nargin==0 & nargout==0
    help LMFminsqnan
    return
end
```

雅各比矩阵的主代码如下所示：

```matlab
function J = finjac(FUN,r,x,epsx)
% FINJAC Numerical approximation to Jacobi matrix
%
rc = r(:);
lx = length(x);
J = zeros(length(r),lx);
for k = 1:lx
    dx = 25*epsx(k);
    xd = x; xd(k) = xd(k) + dx;
    rd = feval(FUN,xd);
    J(:,k) = (rd(:)-rc(:))/dx;
end
```

结束

此函数用于向屏幕打印信息。

```matlab
function printit(ipr,cnt,varargin)
    echo off
    if ipr==0 || rem(cnt,ipr)==0
        lv = length(varargin); % number of arguments
        if lv>4 && ipr<0
            lc = lv-2; % no print of 1, lc
        end
        a = min(75-26*(ipr<0), 1e3*lv-3);
        hlin = @(n) fprintf(['\n', repmat('*',1,n), '\n']);
        if cnt==0 % table header
            fulh = { 'itr', 'mfj', 'sum(r^2)', ' x', ...
                'dx', 'lambda', 'lambda_c' ...
            };
            hlin(a);
            fprintf('%s ', fulh{1:lv-1}); % print header
            hlin(a);
        end
        lx = min(4, lv); % number of printed items - 2
        xdx = [varargin{3:lx}];
        var = [varargin{1:2}; xdx(1,:)]; % 1st row of output
        if lv>4 && ipr>0
            var = [var varargin{5:6}]; % compl. 1st row by 1, lc
        end
        fprintf(['%4.0f %4.0f ' repmat('%12.4e ',1,lv-1), '\n'], cnt, var); % 1st row
        fprintf([repmat(' ',1,23), repmat('%12.4e ',1,lx-2), '\n'], xdx(2:end,:)); % others
    end
end
```





本页故意留空

## 第 6 章

## 基于 MATLAB 的离散微分进化数据处理组方法

Donald Davendra, Godfrey Onwubolu and Ivan Zelinka

### 摘要

本章描述了使用离散微分进化（DDE）的数据处理组方法（GMDH）的应用。DDE 是微分进化算法的离散变体，专为整数问题空间设计。这使其成为通用 GMDH 框架的理想优化器。代码是用 Matlab 软件编写的，本章为所有主要函数提供了详细的代码描述和伪代码表示。

### 1. 数据处理组方法

本应用研究所选用的建模框架基于 Ivakhnenko 提出的数据处理组方法（GMDH）（详情见 [2-4]），用于识别输入和输出变量之间的非线性关系。多层迭代（MIA）网络是 GMDH 的变体之一。

多输入单输出自组织网络输入与输出之间的 MIA 关系可以用 [2-4] 形式的无限 Volterra-Kolmogorov-Gabor（VKG）多项式表示：

\( y_n = a_0 + \sum_{i=1}^M a_i x_i + \sum_{i=1}^M \sum_{j=1}^M a_{ij} x_i x_j + \sum_{i=1}^M \sum_{j=1}^M \sum_{k=1}^M a_{ijk} x_i x_j x_k \cdots, \quad (1.1) \)

其中 \( X = (x_1, x_2, \dots, x_M) \) 是输入变量向量，\( A = (a_0, a_i, a_{ij}, a_{ijk} \dots) \) 是系数或权重向量。

当 GMDH 网络完成后，会有一组原始输入通过各层筛选到达最优输出节点。这就是用于计算预测（在我们的应用中，隐含分类）的计算网络。输入层中的最佳节点（图 1.1 中的星号节点）被保留并作为下一层的输入。第 1 层的输入由输入层节点的存活输出近似的所有组合形成。可以看出，在每一层，多项式近似的阶数增加两个。用于近似系统输出的第 2 层最佳节点被保留并形成第

![](img/daa8dcd2f00ff4b3696b74df18c75074_250_0.png)

图 1.1. GMDH 网络。

3 层的输入。此过程重复，直到当前层的最佳近似不如前一层的最佳近似。

#### 1.1. 基本 GMDH 技术的优势

使用输入对的优势在于每个神经元只需计算六个权重（系数）。每层神经元的数量大约随输入数量的平方增加。在每个训练周期中，会计算每个神经元中使预测值与测量值之间的误差范数最小化的突触权重，并丢弃对神经元输出贡献最少的分支，其余分支被保留，其突触权重此后保持不变。随后添加新层，重复该过程，直到满足指定的终止条件。

可以总结，GMDH 类型多项式网络对当代人工神经网络算法还有以下几方面的优势 [4]：

- (1) 它们提供可针对给定任务定制的自适应网络表示；
- (2) 它们通过标准普通最小二乘（OLS）拟合在单步中快速学习权重，这消除了搜索其值的需求，并且由于拟合技术的可靠性，保证了找到局部良好权重；
- (3) 这些多项式网络具有稀疏连接性，这意味着最佳发现的网络可以快速训练。

#### 1.2. GMDH 技术的局限性

尽管标准 GMDH 为系统建模和预测提供了系统化的程序，但它也存在许多缺陷。Anastasakis 和 Mort [1] 对 GMDH 的缺陷进行了全面研究：

### 输入参数的选择：

GMDH 的主要特征之一是其能够从一组候选项中客观选择最合适的输入参数。然而，这些候选输入参数的识别并不简单，可能会影响其性能。

### 参数估计中的不准确性

最小二乘估计法是计算部分描述系数最流行的方法。如果数据矩阵定义良好，其估计将是准确的；然而，在大多数现实世界系统中，数据矩阵定义不良，且最小二乘法存在偏差。

### 多重共线性

另一种仅在多层算法中发现的、影响系数稳定性的问题是多重共线性。

### 复杂性降低

GMDH 方法的另一个缺陷是倾向于为相对简单的系统（数据输入）生成相当复杂的多项式（因为网络复杂度随着每次训练和选择周期通过添加新层而增加）；此外，在处理高度非线性系统时，由于其有限的通用结构（二元二次多项式），倾向于产生过于复杂的网络（模型）。

### 部分描述公式

尽管存在广泛的部分描述，但大多数研究者认同 Volterra 级数能够识别任何非线性系统，因此采用了类似于 Ivakhnenko 多项式的多项式部分描述。然而，由于模型的复杂性以及包含对象背后理论的要求，已设计了许多修改以适应系统的特性。

### 过拟合

复杂性的后果是过拟合问题和泛化能力差。数据划分：GMDH 算法的客观性基于使用外部标准来选择最优模型，这需要对数据进行划分。

### GMDH 方法中的低精度

在许多情况下，特别是在长程预测应用中，已观察到 GMDH 不准确。

### 2. 微分进化方案

Storn 和 Price [10] 引入的微分进化（DE）算法是一种新型的并行直接搜索方法，它为每一代 G 使用 Np 个参数向量作为种群。DE 是用于解决复杂现实问题的现有进化方法之一。它最初是为连续域空间公式设计的，但已由 [5] 重新制定以解决排列问题。DE 有一种专门的命名法来描述所采用的配置。其形式为 DE/x/y/z，其中 x 表示要扰动的解（如随机或最佳）。y 表示用于扰动 x 的差分向量的数量，差分向量是两个随机选定但不同的种群成员之间的差值。最后，z 表示执行的重组算子，例如 bin 表示二进制，exp 表示指数。Algorithm 2.1 提供了算法的伪代码列表：

### 算法 2.1 经典微分进化伪代码

前置条件：
Population_size, Problem_size, Weighting_factor(F), Crossover_rate(CR).

```
function DE()
Population ← InitializePopulation(Population_size, Problem_size)
EvaluatePopulation(Population)
S_best ← GetBestSolution(Population)
while ¬ StopCondition() do
   NewPopulation ← ∅
   for P_i ∈ Population do
      S_i ← NewSample(P_i, population, Problem_size, F, CR)
      if Cost(S_i) < Cost(P_i) then
         NewPopulation ← S_i
      else
         NewPopulation ← P_i
   Population ← NewPopulation
   EvaluatePopulation(Population)
   S_best ← GetBestSolution(Population)
return S_best
```

DE 算法 [(6, 7, 9, 10)] 用于优化成本函数，具体为 DE/rand/1/bin 配置。

经典 DE 涉及的总体步骤总结如下：

- 步骤 1：初始化，
- 步骤 2：变异，
- 步骤 3：交叉，
- 步骤 4：选择，
- 步骤 5：停止准则。

### 3. 离散微分进化

微分进化的离散版本（DDE）是一种基于整数的方法，围绕 [6] 的前向/后向转换方法制定。基本概述如下：

- 初始阶段

- 种群生成：在预定义范围内生成一系列离散值，允许复制。

- 转换

- 前向转换：此转换模式将离散个体转换为所需的连续个体

\( x' = -1 + \frac{x \cdot f \cdot 5}{10^3 - 1} \)。

- DE 策略：将指定的 DE 策略应用于连续个体以创建试验个体。

- 后向转换：此转换模式将连续试验个体转换回离散个体

\( x = \frac{(1 + x') \cdot (10^3 - 1)}{5 \cdot f} \)。

- 修复：任何超出给定边界的值都将在边界内重新生成。

初始阶段仅生成一个离散种群，其中个体的每个元素在指定边界内生成。





与[6]的排列方法的区别在于，该个体并非基于给定的排列，因此可能存在重复值。

一旦种群生成，即对其适应度进行评估，随后应用前向转换模式将每个离散值转换为连续值。DE模式接着对种群进行操作以生成试验种群。该种群暂时无法评估其适应度，因为它仍处于连续格式。随后将后向转换应用于种群以恢复离散种群，然后对其进行检查，如有需要进行修复，以最终获得离散种群。接着对种群进行适应度评估，如果试验个体优于其直接父代，则在新种群中用其替换父代。此过程迭代，直至满足指定的终止标准。DDE的大纲如图3.1所示。

### 4. HYBRID-GMDH NETWORK

基于基础GMDH的不足，提出了GMDH的混合方法以显著提升GMDH的性能[1]。为便于读者参考和理解，本文将本文所报道工作中使用的、适用于类似混合类型的混合数据处理-遗传算法（GMDH-GA）方法的主要设计步骤总结如下（有兴趣的读者可参阅[8]了解混合GMDH的详细信息）：

- Step 1: Configuration of input variable.

- 步骤1：输入变量配置。

- Step 2: Form training and testing data.

- 步骤2：形成训练和测试数据。

- Step 3: Decision of initial information for constructing the hybrid GMDH-GA structure: The number of generations, population size, crossover rate, and mutation rate were chosen as 25, 50, 0.9, and 0.1 respectively.

- 步骤3：确定构建混合GMDH-GA结构的初始信息：代数、种群大小、交叉率和突变率分别选为25、50、0.9和0.1。

- Step 4: Determine polynomial neuron(s) (PN) structure: The vector number of input variables of two, the polynomial order of Type 2 (quadratic), and the input variables were assigned to each node of the corresponding layer.

- 步骤4：确定多项式神经元（PN）结构：将两个输入变量的向量数、二型（二次）多项式阶数以及输入变量分配给相应层的每个节点。

![](img/daa8dcd2f00ff4b3696b74df18c75074_256_0.png)

Fig. 3.1. DDE outline.

图3.1. DDE大纲。

- Step 5: Parametric optimization: Coefficient estimation of the polynomial corresponding to the selected node (PN): The vector of the coefficients of the partial descriptors (PDs) is determined using a standard mean square error for the training data set subsets.

- 步骤5：参数优化：所选节点（PN）对应多项式的系数估计：使用训练数据集子集的标准均方误差确定部分描述符（PDs）系数的向量。

- Step 6: Structural optimization: select nodes (PNs) with the best predictive capability, and construct their corresponding layer: All nodes of the corresponding layer of the hybrid GMDH-DE architecture are constructed by optimization (see Fig. 4.1).

- 步骤6：结构优化：选择预测能力最强的节点（PN），并构建其对应的层：混合GMDH-DE架构相应层的所有节点均通过优化构建（参见图4.1）。

![](img/daa8dcd2f00ff4b3696b74df18c75074_257_0.png)

Fig. 4.1. GMDH-DE network solution.

图4.1. GMDH-DE网络解。

- Step 7: Termination criterion: After the iteration process, the final generation of population consists of highly fit solution population that provide optimum solutions.

- 步骤7：终止标准：迭代过程结束后，最终代的种群由高度适应的解种群组成，可提供最优解。

### 5. GMDH-DDE IN MATLAB

本节详细描述了MATLAB软件中的GMDH-DDE。MATLAB软件采用R2013a版本编写，并向后兼容R2011a。代码的通用模板参考自Roudbanih [8]。需要若干先决条件才能充分理解以下各节。读者必须具备MATLAB的工作知识，尤其是数学工具箱和函数。本章应与提供的代码一起阅读，因为存在频繁的引用，且所有命名均遵循提供的代码，以便更好地对应。尽管已尽力使其尽可能通用，但许多描述需要理解MATLAB命令（pinv、svds等）。

此外，排序、成对比较等一些基本函数在本章中仅作通用引用，而打印、绘图、文件读取和随机数生成则未作描述，因为假设读者具备足够的知识来理解它们。

尽管如此，所有主要函数均按顺序描述，且所有函数均有适当的引用，因此读者应该能够获得关于代码的足够工作知识。

#### 5.1. Main Initialization Function

#### 5.1. 主初始化函数

The function main() initializes the global parameters, calls the function ReadData() to read in the data files and then starts the algorithm with the function main12( ... ).

函数main()初始化全局参数，调用函数ReadData()读取数据文件，然后通过函数main12(...)启动算法。

There are two components to the global variables. The first is the problem variables, and the second is the algorithm control variables. The problem variables are the problem data files which are stored in the global informations and the global IG is initialized to IG = [1 2 3 4 5 6]’.

全局变量分为两部分。第一部分是问题变量，第二部分是算法控制变量。问题变量是存储在全局变量informations中的问题数据文件，全局变量IG初始化为IG = [1 2 3 4 5 6]’。

The control variables are the global metofcal which is set to 1, global N_pop is the number of individuals in the populations, global N_HL is the number of hidden layers, global pmm is the mutation probability, global N_Generation is the number of generations, global N_Prediction is the prediction ratio, global first_seed is the initial seed, global CR is the crossover constant and global F is the scaling factor in DE. The outline is given in Algorithm 5.2.

控制变量包括：全局变量metofcal设置为1，全局变量N_pop为种群中的个体数量，全局变量N_HL为隐藏层数量，全局变量pmm为突变概率，全局变量N_Generation为代数，全局变量N_Prediction为预测比率，全局变量first_seed为初始种子，全局变量CR为交叉常数，全局变量F为DE中的缩放因子。大纲如算法5.2所示。

#### 5.2. Data Read Function

#### 5.2. 数据读取函数

The function ReadData() reads in the data from the problem file and assigns them to the appropriate variables. The first procedure is to read in the problem data file. The sample data file named inform.m is given as in Fig. 5.1 where the informations are read into the global informations variable. The first column is the trial number, the next three columns are the tool speed, feed rate and depth-of-cut, whereas the last column is the surface roughness.

函数ReadData()从问题文件中读取数据并将其分配给相应的变量。第一步是读取问题数据文件。名为inform.m的示例数据文件如图5.1所示，其中信息被读入全局变量informations。第一列是试验号，接下来三列分别是刀具速度、进给率和切削深度，而最后一列是表面粗糙度。

The second part is the reading of operating parameters from the data file named mydata.dat, where the variables are the metofcal,

第二部分是从名为mydata.dat的数据文件中读取操作参数，其中变量为metofcal，

### Algorithm 5.2 Main

### 算法5.2 主函数

```
Precondition: None
1 function Main()
2   global informations  > problem variables from data file
3   global IG  > IG = [1 2 3 4 5 6]'
4   global metofcal  > problem variables
5   global N_pop  > Population size
6   global N_HL  > Hidden Layer
7   global pmm  > Mutation probability
8   global N_Generation  > Generation number
9  global N_Prediction  > Prediction variable
10  global first_seed  > Random seed
11  global CR  > DDE variable
12  global F  > DDE variable
13  function READData()
14  function main12()
```

N_pop, N_HL, pmm, N_Generation, N_Prediction, first_seed, CR and F.

N_pop、N_HL、pmm、N_Generation、N_Prediction、first_seed、CR和F。

The function description is given in Algorithm 5.3.

函数描述见算法5.3。

#### 5.3. Main Iteration Function

#### 5.3. 主迭代函数

Once the input data has been read into the program, the main iteration function is called as main12(...). This function has the input as all input parameters, and the output of this function is the dimension of the inputs (the number of distinct parameters, 27 in this case as given in Fig. 5.2), the best fitness value, bestfit and the final population, final as given in Algorithm 5.4.

一旦输入数据读入程序，主迭代函数main12(...)即被调用。该函数的输入为所有输入参数，输出为输入的维度（不同参数的数量，本例中为27，如图5.2所示）、最佳适应度值bestfit以及最终种群final，如算法5.4所示。

The function is divided into a number of sub-functions which are called iteratively during the generations. The six main sub-functions are the fitn2() (Sec. 5.12), propop() (Sec. 5.4), repop() (Sec. 5.5), DEIteration() (Sec. 5.7), lengtha() (Sec. 5.6) and muta() (Sec. 5.11).

该函数分为若干子函数，在代数过程中迭代调用。六个主要子函数为fitn2()(第5.12节)、propop()(第5.4节)、repop()(第5.5节)、DEIteration()(第5.7节)、lengtha()(第5.6节)和muta()(第5.11节)。

```
informations = [
 1 27 0.0188 0.5 8
 2 27 0.0188 1 2.3
 3 27 0.0188 1.5 2.6
 4 27 0.059 0.5 1.7
 5 27 0.059 1 2.45
 6 27 0.059 1.5 2.7
 7 27 0.1684 0.5 1.95
 8 27 0.1684 1 2.55
 9 27 0.1684 1.5 2.85
 10 36 0.0188 0.5 2.9
 11 36 0.0188 1 3.35
 12 36 0.0188 1.5 4.35
 13 36 0.059 0.5 3.105
 14 36 0.059 1 3.55
 15 36 0.059 1.5 4.5
 16 36 0.1684 0.5 3.196
 17 36 0.1684 1 3.95
 18 36 0.1684 1.5 4.65
 19 49 0.0188 0.5 4.95
 20 49 0.0188 1 5.85
 21 49 0.0188 1.5 7.7
 22 49 0.059 0.5 5.2
 23 49 0.059 1 6.25
 24 49 0.059 1.5 10.2
 25 49 0.1684 0.5 5.45
 26 49 0.1684 1 6.75
 27 49 0.1684 1.5 19.52
 ];
```

Fig. 5.1. inform.m file parameters.

图5.1. inform.m文件参数。

```
2 5 2 0 07 3 2 5 0.7 0.7
```

Fig. 5.2. mydata.dat file parameters.

图5.2. mydata.dat文件参数。

When the DE generation has been completed, the best individual is evaluated for error computations for the training and prediction sets. Three unique identifiers are computed as the size of the input (xin_col), N_trn and best_pop which are obtained from the final population.

当DE代数完成后，最佳个体将用于训练集和预测集的误差计算。三个唯一标识符——输入大小(xin_col)、N_trn和best_pop——是从最终种群中得出的。





## 算法 5.3 全局数据

前置条件：来自 main() 函数（算法 5.2）的全局声明

```
1 function Readdata()
2   global informations -> run inform > read in the problem data
3       file
4   global metodical -> mydata.txt      > read in the data file
5   global N_pop -> mydata.txt
6   global M_NIL -> mydata.txt
7   global pmm -> mydata.txt
8   global M_Generation -> mydata.txt
9   global N_Prediction -> mydata.txt
10 global first_seed -> mydata.txt
11 global CR -> mydata.txt
12 global F -> mydata.txt
13 return globals to main() function (Algorithm 5.2)
```

这些变量被传递到 multip() 函数（第 5.13 节），以获取给定输入 y 的最终目标值 yout。使用 yout，MRe_Train 可计算为 MRe_Train = \(\sum\frac{10^{10} \text{Re}}{10}\)，MRe_Predict 可计算为 MRe_Predict = \(\sum\frac{5^{10} \text{Re}}{8}\)，其中 Re 按算法 5.5 计算为 Re = \(\frac{\text{ABS}(y-yout)}{y}\)。

软件的最终输出是 y 与 yout^T 的图，如图 5.3 所示，作为所获得值上的近似拟合。

#### 5.4. Propop 函数

propop() 函数的输入为种群中的个体数量（npop）、种群的适应度（fit）、排序后的种群（sortfit）、种群（pop）和最大长度（maxlen）。通过遍历排序后的适应度，获得种群中的相对索引。根据索引的大小，获得种群中适应度个体的相对位置。然后将该索引个体复制到排序后的种群（sortpop）中。

适应度占其总和的比例在数组 prob 中计算。其累积平均值随后返回到 MAIN12()。

## 算法 5.4 主迭代函数（第 1 部分）

前置条件：来自 main() 函数（算法 5.2）的全局声明

```
1 function MAIN12()
2   maxlen = 2^(N_HL+1)       ▷ length of the hidden layer
3   qwe = size(y) * M_Prediction   ▷ dimension
4   nlay = log(maxlen)      ▷ number of layer
5   unip = dimension(y)    ▷ number of dimension in input
6   for i = 1 to N_Pop do
7     len (i) ← maxlen × rand()   ▷ randomly set the length of each individual
8     for j ← 1 to N_Pop do
9       pop(i) = ceil(maxlen × rand())   ▷ population gen
10    for i ← 1 to N_Generation do
11      f(pop(i)) ← evaluate fitness   ▷ Sec. 5.12
12      averfit ← average fitness
13      bestfit ← best fitness value
14      final ← best fitness array
15      sortpop, prob ← propop()   ▷ Sec. 5.4
16      repop ← repop()   ▷ Sec. 5.5
17      sortpop, prob ← propop()   ▷ Sec. 5.4
18      pop ← DEIteration()   ▷ Sec. 5.7
19      len ← lengha()   ▷ Sec. 5.6
20      f(pop(i)) ← evaluate fitness   ▷ Sec. 5.12
21      sortpop, prob ← propop()   ▷ Sec. 5.4
22      mutpop ← muta()   ▷ Sec. 5.11
23    return averfit, bestfit, finalpop
```

该函数与排序后的种群（sortpop）一起使用。该函数的大纲如算法 5.7 所示。

#### 5.5. Repop 函数

repop() 函数基于外部随机生成的序列，计算排序后种群中个体的概率。该函数所需的参数为种群中的个体数量（npop）、排序后的种群（sortpop）和概率数组（prob）。

## 算法 5.5 主迭代函数（第 2 部分）

前置条件：来自算法 5.4

```
1 function Main12() (from Algorithm 5.4)
2 xin_col = size(xin) ▷ size of the input
3 N_trn = qwe * N_Prediction ▷ dimension
4 best_pop = final_pop ▷ assign best_pop
5 yout ← multip() ▷ Sec. 5.13
6 yout ← yout^T ▷ transpose yout
7 Re = ABS(y-yout) ▷ compute the data set
8 MRe_Train = Σ10 Re / 10 ▷ compute training set from 1–10
9 MRe_Predict = Σ15 Re / 5 ▷ compute prediction set from 11–15
10 return End
```

![](img/daa8dcd2f00ff4b3696b74df18c75074_263_0.png)

图 5.3. y 与 yout^T 的输出图。

## 算法 5.6 propop 函数

前置条件：种群中的个体数量（npop）、种群的适应度（fit）、排序后的种群（sortfit）、种群（pop）和最大长度（maxlen）

```
1 function PROPOP()(npop, fit, sortfit, pop, maxlen)
2   for i <- 1 to npop do
3     k = index(sortfit) <- pop     ▷ index of the sorted
     population is in the population
4   s = size(k)     ▷ size of the index
5   for j <- 1 to s do
6     sortpop(j) = pop(j)     ▷ create the sorted population
7   tofit <- sum(fit)     ▷ calculate the total fitness
8   prob <- sortfit/tofit     ▷ divide the sorted fitness by total
     sum
9   prob <- cumsum(prob)     ▷ compute cumulative sum of the
     prob
10  return sortpop, prob
```

函数的第一部分在 rnums 数组中生成一组随机数。将此数组与概率数组 prob 进行比较，如果生成的随机数小于概率值，则将排序后的种群复制到 repop 种群中。通过迭代，所有排序后的个体都被随机定位到 repop 种群中。然后将该种群返回到调用函数。该函数的大纲如算法 5.7 所示。

#### 5.6. Lengha 函数

lengha() 函数计算个体中每个变量的维度。从种群开头的索引开始，它计算种群中相应索引的大小。个体的大小（列大小）随后存储在 len 数组中，并如算法 5.8 所示返回到调用函数。

## 算法 5.7 repop 函数

**前置条件：** 种群中的个体数量（npop）、排序后的种群（sortpop）和概率（prob）。

```
function REPOP()(npop, sortpop, prob)
for i <- 1 to npop do
RNums(i) = rand()  ▷ randomly generate a sequence of numbers
rNums <- sort(rNums)  ▷ sort in ascending order
g = 1  ▷ index for sortpop
for i <- 1 to npop do
if rNums(i) < prob(g) then
repop(i) <- sortpop(g)  ▷ copy the sortpop into repop
else
g = g + 1  ▷ increment counter g
return repop
```

## 算法 5.8 lengha 函数

**前置条件：** 种群中的个体数量（npop）和种群（pop）。

```
function LENGHA()(pop, npop)
for i <- 1 to npop do
len(i) = size(find(pop(i)))  ▷ obtain the size of the position of the corresponding index in the population
return len
```

#### 5.7. DEIteration 函数

本研究的主要输入是将离散差分进化（DDE）算法作为 GMDH 的优化器。一旦种群被创建并评估其适应度，种群（pop）、输入文件数据（xin）、种群的适应度（fit）、交叉常数（CR）和缩放因子（F）将被传递到 DEIteration() 函数。

该函数计算种群的大小（npop）和种群中最佳值的位置（best）。通过遍历种群，所有个体在第 5.8 节描述的 DEForwardTransformation() 函数中转换为实数。这是必需的，因为 DE 算法无法在离散或整数域上运行。一旦所有个体都被转换，如第 5.9 节所述，DDE 应用程序的主例程在 DERoutine() 函数中被调用。

DERoutine() 函数的输出是试种群。然而，该种群是实数形式，需要使用第 5.10 节给出的 DEBackwardTransformation() 函数将其转换回整数形式。在此转换过程中，个体中可能存在某些不可行元素，这些元素可能超出由 xin 给出的边界。这些不可行值将被随机重置到边界内。最终种群 DEPopulation 将返回到调用函数。该函数的大纲如算法 5.9 所示。

#### 5.8. DEForwardTransformation 函数

DEForwardTransformation() 函数将种群中的整数值转换为实数。个体中的每个值乘以 500，结果除以 999。然后将结果加上 -1，如算法 5.10 所示。

#### 5.9. DERoutine 函数

一旦所有值都已转换到实数域，DErealPopulation 将被传递到 DERoutine() 函数。该函数所需的参数为 DE 种群（DEPop）、种群大小（PopSize）、个体大小（PopDimension）、最佳位置（BestPosition）、当前迭代（Iter）、交叉常数（CR）和缩放因子（F）。

需要两个计数器；第一个是起始位置（start），在个体中随机选择。第二个是用于遍历个体的计数器。对于每个索引，生成一个随机数，如果它小于该值



### 算法 5.9 DEIteration 函数

前置条件：种群中的个体数量 (npop)、输入文件数据 (xin)、种群适应度 (fit)、交叉常数 (CR) 和缩放因子 (F)。

```
1 function DEIteration(xin, pop, fit, CR, F)
2   DERealPopulation <- DEForwardTransformation() > Section 5.8
3   npop <- size(pop) > size of pop
4   best <- max(fit) > position of best fitness
5   for i <- 1 to npop do
6     if i = best then
7       TrialPopulation(i) = DEPop(best) > copy the best into
8       the trial pop
9     else
10    TrialPopulation(i) = DERoutine() > Sec. 5.9
11  DEPopulation <- DEBackwardTransformation() > Sec. 5.10
12  DEPopulation <- repair > check for feasibility
13  return DEPopulation
```

### 算法 5.10 DEForwardTransformation 函数

前置条件：DE 种群 (DEPop)、种群大小 (PopSize) 和个体大小 (PopDimension)。

```
1 function DEFORWARDTRANSFORMATION(DEPop, PopSize, PopDimension)
2   for i <- 1 to PopSize do
3     for j <- 1 to PopDimension do
4       DERealPopulation(i,j) = -1 + ((DEPop(i,j) x 500)
5       / 999)
6 return DERealPopulation
```

### 算法 5.11 DERoutine 函数

前置条件：DE 种群 (DEPop)、种群大小 (PopSize)、个体大小 (PopDimension)、最佳位置 (BestPosition)、当前迭代 (Iter)、交叉常数 (CR) 和缩放因子 (F)。

```
function DEROUTINE(DEPop, PopSize, PopDimension, BestPosition, Iter, CR, F)
VectorIndex[2] <- 2 pairwise unique indices
start = ceil(PopDimension x rand())
counter = 0
while rand() < CR and counter < PopDimension do
    DEIndividual(start) = DEPop(BestPosition, start) + (F x DEPop(VectorIndex(1), start) - DEPop(VectorIndex(2), start))
    start = start + 1 > increment start
    counter = counter + 1 > increment counter
return DEIndividual
```

关于 CR，DE 交叉方案将应用于个体中的索引计数器。

本研究中使用的 DE 方案为 DE/best/2/bin，其含义是：种群中的最佳个体被用作基础个体，加上两个随机索引个体（VectorIndex）之差乘以 F。得到的试探个体（DEIndividual）将返回给调用函数，如算法 5.11 所示。

#### 5.10. DEBackwardTransformation 函数

DEBackwardTransformation() 函数将 DEIndividual 中的实数值转换为整数值。这是正向变换的逆过程，其中个体中的每个值乘以 999，结果除以 500。然后将结果加 1 并四舍五入到最接近的整数，如算法 5.12 所示。

### 算法 5.12 DEBackwardTransformation 函数

前置条件：DE 种群 (DEPop)、种群大小 (PopSize) 和个体大小 (PopDimension)。

```
function DEBACKWARDTRANSFORMATION(DEPop, PopSize,
PopDimension)
for i <- 1 to PopSize do
    for j <- 1 to PopDimension do
        DEDiscretePopulation(i,j) = round( 1 +
        ((DEPop(i,j) x 999) / 500))
return DEDiscretePopulation
```

#### 5.11. Muta 函数

muta() 函数基于全局 pmm 变量计算突变种群。该函数所需参数为：种群中的个体数量 (npop)、排序后的种群 (sortpop)、主种群 (pop)、变量数组 (len)、数据维度 (ninp)、全局 pmm 变量、最大长度 (maxlen) 和概率数组 (prob)。

mutapop 种群源自排序后的种群 (sortpop)。突变索引 (nmut) 计算为种群大小上限 (npop) 与 rand() 的乘积。以 nmut 为最大迭代器，通过变量数组 (len) 索引的种群中每个变量均由问题维度 (ninp) 之间的随机数进行修改。这是在迭代之间为种群引入多样性的突变函数。该突变种群 (mutapop) 将返回给调用函数。该函数的概述见算法 5.13。

#### 5.12. Fitn2 函数

fitn2() 函数是目标评估函数。该函数所需参数为：输入文件数据 (xin)、变量数组 (len)、种群中的个体数量 (npop)、主种群 (pop)、层 (qwe)、问题数据 (y)、数据样本大小 (qwe1)、方法 (metofcal 的 1、2 或 3) 和问题维度 (ninp)。

### 算法 5.13 muta 函数

前置条件：种群中的个体数量 (npop)、排序后的种群 (sortpop)、主种群 (pop)、变量数组 (len)、数据维度 (ninp)、全局 pmm 变量、最大长度 (maxlen) 和概率数组 (prob)。

```
function MUTA(pop, len, npop, ninp, maxlen, sortpop, prob)
mutapop = sortpop      > copy sortpop to mutapop
nmut = ceil(npop * rand()) > compute the nmut index
relative to size of population.
for i <- 1 to nmut do
    for j <- 1 to len(i) do
        mutpop(i,j) = ceil(ninp * rand()) > generate a
random mutation relative to the ninp
return mutapop
```

第一步是对每个个体中每对元素按升序排序种群。因此，元素 1 和 2 按升序排序，然后元素 3 和 4 以同样方式排序。此过程对整个种群中所有个体的所有元素进行迭代。

遍历种群时，第一步是生成层。以每个个体的 len 为基础，计算神经元数 (n)。如果 n 的值为 2，则神经元层直接从索引种群中获得，否则层计算为 layer = log(n)/log(2)。这计算了每个神经元层的网络层数。

遍历神经元层时，每个后续层计算为 neuron(s)(i + 1, h) = neuron(s)(i, j) · ((ninp + 1)^(2(i - 1))) + neuron(s)(i, j + 1)，其中 i 是种群迭代器，j 是 len 迭代器，h 是神经元层的迭代器。然后按算法 5.14 给出的方式对神经元层进行成对排序。

### 算法 5.14 fitn2 函数（第 1 部分）

前置条件：输入文件数据 (xin)、变量数组 (len)、种群中的个体数量 (npop)、主种群 (pop)、层 (qwe)、问题数据 (y)、数据样本大小 (qwe1)、方法 (1、2 或 3) (metofcal) 和问题维度 (ninp)。

```
function FITN2(xin, len, npop, pop, qwe, y, qwe1, metofcal,
ninp)
pop <- pairwise sort ▹ sort each dual individual pairwise
in descending order
for i <- 1 to npop do
    n = len(i)
    if n = 2 then
    neuron(s)(1) = pop(i) ▹ copy pop into neuron(s)
    else
    layer = log(n)/log(2) ▹ compute layer
    if n = 32 then
    layer = layer - 1; qwe
    h = 1 ▹ set counter
    for j <- 1 to size(len) do
    neuron(s)(i + 1, h) = neuron(s)(i,j).((ninp + 1)^(2^i (i - 1)) + neuron(s)(i,j + 1) ▹ compute neuron(s) layer
neuron(s) <- pairwise sort ▹ sort each dual
neuron(s) pairwise in descending order
continued...
```

神经元层排序后，我们遍历神经元层的数量。对于初始迭代，我们从第一层获得后续神经元 u 和 v。每个后续层成对获得 u 和 v。如果相邻神经元相等，则 xnew 根据输入数据 xin 的 u 索引进行更新。然而，如果它们不相同，则生成大小为 qwe 的系数向量矩阵 A，即 A(w) = {1,xin(w,u),xin(w,v),xin(w,u)^2,xin(w,v)^2,xin(w,u) · xin(w,v)}。第一列为值 1，第二列和第三列分别为 u 和 v 的索引 xin，第四列和第五列为第二列和第三列的平方值，最后一列为第二列和第三列的乘积。

如果输入文件中 metofcal 选为 1，则结果矩阵 a 计算为 a = PINV(A^T.A).A^T.(y^T) 的转置，其中矩阵 A 及其转置 A^T 的乘积的伪逆乘以转置 A^T 与输入 y^T 的乘积。

如果输入文件中 metofcal 选为 2，则系数向量 A 的奇异值计算为 [U,S,V] = SVDS(A)，其中 U 和 V 为正交归一矩阵，S 为对角矩阵。遍历对角矩阵 S 时，每个后续条目均与最小值进行比较并调整。此后，结果矩阵 a 可计算为 a = V . S . U^T . (y^T) 的转置，即 V、S、U^T 和 y^T 的乘积，如算法 5.15 所示。

同样，如果 metofcal 为 3，则使用与 metofcal = 1 相同的过程来生成 a。将调用外部函数 run_lm() 和 LMFnlsqman() 来生成 a。当 metofcal 为 4 时，也采用类似方法，不同之处在于对 a 的初始分配，改用全局 IG 的转置。由于我们在实验中仅使用了 metofcal 的 1 和 2，因此函数 run_lm() 和 LMFnlsqman() 的详细描述被省略。

一旦层生成后，系数向量计算如下：

```
xnew(w, p) = ( a(1,1) + a(1,2) . xin(w,u) + a(1,3) . xin(w,v)
+ ... + a(1,4) . xin(w,u)^2 + a(1,5)
. xin(w,v)^2 + a(1,6) . xin(w,u) . xin(w,v)
)
```

其中 w 是 qwe1 的迭代器，u 和 v 是索引。随后，数组 len 中的值减半，xin 从 xnew 更新。此过程的轮廓可见算法 5.16。

如果 len 在任何位置的值为 32，则应用与算法 5.15 和 5.16 类似的过程，例外情况是 u = 1 且 v = 2。

误差计算为 err(i) = err(i) + (xin(l) - y(l))^2，其中 i 是种群计数器，l 是 qwe 的迭代器。平均误差给定为 err = err/qwe 的因子，而适应度是 the



## 算法 5.15 fitn2 函数（第 2 部分）

前置条件：来自算法 5.14。

```
1 function fitn2()(continued from Algorithm 5.14)
2     for f <- 1 to size(neuron(s)) do
3         counter p = 1     ▷ set counter to 1
4         for g <- 1 to len(i) do
5             if f = 1 then
6                 u = neuron(s)(f,g)
7                 v = neuron(s)(f,g+1)
8             else
9                 u = g
10                v = g+1
11            if neuron(s)(f,g) = neuron(s)(f,g+1) then
12                xnew(p) = xin(u)
13            else
14                for w <- 1 to qwe do
15                    A(w) = {1, xin(w, u), xin(w, v), xin(w, u)^2, xin(w, v)^2, xin(w, u) · xin(w, v)}     ▷ compute A as a sequence of weighted values of input
16                    if metofcal = 1 then
17                        a = PINV(A^T · A) · A^T · (y^T)     ▷ compute the pseudo inverse of A^T · A multiplied by A^T · y^T
18                        a = a^T     ▷ obtain the transpose of a
19                    else metofcal = 2
20                        [U, S, V] = SVD(A)     ▷ compute the singular values of A where U and V are orthonormal and S is diagonal.
21                        for r <- 1 to size(S) do
22                            if S(r,r) > 1e-3 then
23                                S(r,r) = 1 / S(r,r)
24                            else
25                                S(r,r) = 0
26                        a = V · S · U^T · (y^T)     ▷ obtain the matrix products
27                        a = a^T     ▷ obtain the transpose of a
28                    continued...
```

## 算法 5.16 fitn2 函数（第 3 部分）

前置条件：来自算法 5.15。

```
function fitn2()(continued from Algorithm 5.15)
if metofcal = 3 then
   a = PINV(A^T · A) · A^T · (y^T)   ▷ compute the pseudo
   inverse of A^T · A multiplied by A^T · y^T
   a = a^T   ▷ obtain the transpose of a
   [x] = f(xin,qwe,A,u,v,a)   ▷ call function run_lm() to
   generate x
   a = x   ▷ assign x to a
else metofcal = 4
   a = [IG]^T   ▷ obtain the transpose of IG
   [x] = f(xin,qwe,A,u,v,a)   ▷ call function run_lm() to
   generate x
   a = x   ▷ assign x to a
for w <- 1 to qwe1 do
   xnew(w,p) = (
       a(1,1) + a(1,2) · xin(w,u) + a(1,3) · xin(w,v) + ⋯ + a(1,4) · xin(w,u)^2
       + a(1,5) · xin(w,v)^2 + a(1,6) · xin(w,u) · xin(w,v)
   )
p = p + 1
len(i) = len(i)/2
xin = xnew
continued...
```

误差的倒数，定义为 fit = 1/err。该函数将多项式矩阵 (yout)、种群 (xpop)、适应度 (fit)、排序后的适应度 (sortfit) 和平均适应度 (averfit) 返回给调用函数，如算法 5.17 所示。

## 算法 5.17 fitn2 函数（第 4 部分）

前置条件：来自算法 5.16。

```
1 function fitn2()(continued from Algorithm 5.16)
2 for l <- 1 to qwe do
3    err(i) = err(i) + (xin(l) - y(l))^2   ▷ compute error
4    yout = xin   ▷ assign yout from xin
5    err = err/qwe   ▷ cumulative error
6    fit = 1/err   ▷ fitness error
7    averfit <- mean fit   ▷ average fitness
8    sortfit <- sort fit   ▷ sorted fitness
9    return yout, xpop, fit, sortfit, averfit
```

#### 5.13. Multip 函数

multip() 函数是最终的目标评估函数。该函数所需的参数为输入文件数据 (xin)、问题数据 (y)、xin 的列大小 (xin_col)、最佳种群 best_pop、数据大小减去 N_Prediction 值 (N_trn) 以及方法 (metofcal 的 1、2 或 3)。

该函数与 fitn2() 类似，主要区别在于计算中使用了最佳种群。在用参数调用该函数后，神经元计数器 nn 被初始化。下一步是将最佳种群按升序进行两两排序。如果 len 数组 n 的值为 2，则神经元层直接从最佳种群中获取，否则层计算为 layer = log(n)/log(2)。如果 n 为 32，则层减 1。神经元层计数器 h 初始化为 1。

神经元按 neuron(s) (i + 1, h) = neuron(s)(i, j) · ((xin_col + 1) ^ (2 ^ (i - 1))) + neuron(s)(i, j + 1) 更新，计数器 h 在每次迭代后递增。此计算的主要区别在于使用了 xin_col 而非问题维度 ninp。

每次层迭代后，种群按算法 5.18 所示进行两两排序。

## 算法 5.18 multip 函数（第 1 部分）

前置条件：输入文件数据 (xin)、问题数据 (y)、xin 的列大小 (xin_col)、最佳种群 best_pop、数据大小减去 N_Prediction (N_trn) 以及方法 (1、2 或 3) (metofcal)。

```
1 function MULTIP()(xin, y, xin_col, best_pop, N_Prediction,
N_trn, metofcal)
2 nn = 1 ▷ neuron(s) counter
3 best_pop <- pairwise sort ▷ sort each dual individual
pairwise in descending order
4 for i <- 1 to size(best_pop) do
5 n = len(i)
6 if n = 2 then
7 neuron(s)(1) = best_pop(i) ▷ copy pop into
neuron(s)
8 else
9 layer = log(n)/log(2) ▷ compute layer
10 if n = 32 then
11 layer = layer - 1; qwe ▷ set counter
12 h = 1
13 for j <- 1 to size(len) do
14 neuron(s)(i + j) = neuron(s)(i, j) · ((xin_col + 1)^(2*(i - 1))) + neuron(s)(i, j + 1) ▷ compute neuron(s) layer
h = h + 1
15 neuron(s) <- pairwise sort ▷ sort each dual
individual pairwise in descending order
16 continued...
```

算法 5.19 和 5.20 同样类似地应用于 fitn2() 函数。主要区别在于 multip 矩阵的应用，该矩阵由系数向量 a 在应用 metofcal 例程后更新。第二个区别是 yout 由 xnew 的转置更新。

两项误差计算，即误差预测 (err_predict) 和训练误差 (err_train)，在算法 5.21 中计算。该

## 算法 5.19 multip 函数（第 2 部分）

前置条件：来自算法 5.18。

```
1 function MULTIP()(continued from Algorithm 5.18)
2 for f <- 1 to size(neuron(s)) do
3 counter p = 1 ▷ set counter to 1
4 for g <- 1 to len(i) do
5 if f = 1 then
6 u = neuron(s)(f,g)
7 v = neuron(s)(f,g+1)
8 else
9 u = g
10 v = g+1
11 if neuron(s)(f,g) = neuron(s)(f,g+1) then
12 xnew(p) = xin(u)
13 else
14 for w <- 1 to qwe do
15 A(w) = {1, xin(w,u), xin(w,v), xin(w,u)^2, xin(w,v)^2, xin(w,u) · xin(w,v)} ▷ compute A as a sequence of weighted values of input
16 if metofcal = 1 then
17 a = PINV(A^T · A) · A^T · (y^T) ▷ compute the pseudo inverse of A^T · A multiplied by A^T · y^T
18 a = a^T ▷ obtain the transpose of a
19 else metofcal = 2
20 [U,S,V] = SVD(A) ▷ compute the singular values of A where U and V are orthonormal and S is diagonal.
21 for r <- 1 to size(S) do
22 if S(r,r) > 1e-3 then
23 S(r,r) = 1 / S(r,r)
24 else
25 S(r,r) = 0
26 a = V · S · U^T · (y^T) ▷ obtain the matrix products
27 a = a^T ▷ obtain the transpose of a
28 continued...
```

## 算法 5.20 multip 函数（第 3 部分）

前置条件：来自算法 5.19。

```
function MULTIP()(continued from Algorithm 5.19)
if metofcal = 3 then
    a = PINV(A^T · A) · A^T · (y^T) ▷ compute the pseudo
    inverse of A^T · A multiplied by A^T · y^T
    a = a^T ▷ obtain the transpose of a
    [x] = f(xin, qwe, A, u, v, a) ▷ call function run_lm() to
    generate x
    a = x ▷ assign x to a
else metofcal = 4
    a = [IG]^T ▷ obtain the transpose of IG
    [x] = f(xin, qwe, A, u, v, a) ▷ call function run_lm() to
    generate x
    a = x ▷ assign x to a
multip(nn) = a ▷ assign a to multip
nn = nn + 1 ▷ increment neuron(s) counter
for w <- 1 to qwe1 do
    xnew(w,p) = (
        a(1,1) + a(1,2) · xin(w,u) + a(1,3)
        · xin(w,v) + · · · + a(1,4) · xin(w,u)^2
        + a(1,5) · xin(w,v)^2 + a(1,6)
        · xin(w,u) · xin(w,v)
    )
p = p + 1
len(i) = len(i)/2 ▷ decrease len values by half
xin = xnew ▷ update xin by xnew
yout = xnew^T ▷ update yout by transpose of xnew
continued...
```

误差预测计算为 err_predict = err_predict / (qwe1 - qwe)，训练误差为 err_train = err / qwe，其中 qwe1 为总样本量，qwe 为减去 N_Prediction 后的样本量。该函数将 yout 返回给调用函数。





## 算法 5.21 multip 函数（第 4 部分）

```
function MULTIP()(continued from Algorithm 5.20) err(i) = 0 > initialize error
err_predict(i) = 0 > initialize prediction error
for l <- 1 to que do
err(i) = err(i) + (xin(l) - y(l))^2 > compute errors
for l <- que + 1 to que1 do
err_predict(i) = err_predict(i) + (xin(l) - y(l))^2 > compute error prediction
err_predict = err_predict / que1 - que > calculate total prediction error
err_train = err / que > calculate training error
return yout
```

### 6. 结论

本章详细描述了 Matlab 代码中的 GMDH-DDE 算法。其目的是对 GMDH-DDE 模块中的主要函数给出详细的伪代码表示，当与提供的 Matlab 代码结合使用时，可传递足够信息，使读者能够识别有用信息并根据自身需求修改代码。

这些代码遵循模块化格式，所有函数均拆分为单独的文件。本章描述了所有主要函数，每个函数均遵循与 Matlab 代码相同的命名规则，以便于关联。所有函数均从应用方面进行描述，并且每个函数都附有详细的算法描述，以说明其层次结构、功能循环以及特定变量的输入和输出。当函数过于复杂或庞大时，会将其拆分为更小的模块以便于理解。

## 致谢

该工作获得捷克共和国 SGS 资助机构——GACR 的全额支持，并部分获得捷克共和国 Ostrava VŠB—技术大学 SGS 编号 SP2014/42 资助，以及由“竞争力教育”运营计划资助的“最新软计算方法及其在实践中的应用的人力资源开发”项目（注册号 CZ.1.07/2.3.00/20.0072）支持。

## 参考文献

- [1] Anastasakis, L. & Mort, N. (2001) 建模中自组织技术的发展：群组数据处理方法（GMDH）综述，技术报告，英国谢菲尔德大学。
- [2] Ivakhnenko, A. G. (1971) 复杂系统多项式理论，IEEE Trans. Systems, Man Cybernet., 1, 364-378.
- [3] Madala, H. R. & Ivakhnenko, A. G. (1994) 复杂系统建模归纳学习算法，CRC Press, Boca Raton.
- [4] Nikolaev, N. Y. & Iba, H. (2005) 用于时间序列建模的多项式谐波 GMDH 学习网络，Neural Netw., 16, 1527-1540.
- [5] Onwubolu, G. (2009) 混合自组织建模系统，Springer, Germany.
- [6] Onwubolu, G. & Davendra, D. (2009) 差分进化：基于全局排列组合优化的手册，Springer, Germany.
- [7] Price, K. V. (1999) 差分进化导论，收录于《优化新思路》，McGraw-Hill, UK.
- [8] Roudbanieh, M. P. (2013) 使用修正 Levenberg-Marquardt 技术的群组数据处理模型，博士论文，马来西亚多媒体大学。
- [9] Storn, R. & Price, K. V. (1995) 差分进化：用于连续空间全局优化的一种简单高效的自适应方案，技术报告，国际计算机科学研究所，Berkeley, CA。
- [10] Storn, R. & Price, K. V. (1997) 差分进化：用于连续空间全局优化的一种简单高效的启发式方法，J. Global Optim., 11, 341-359.

## 索引

### A

- 归纳网络，80-81, 84
- 归纳诱导机制 (AIM)，77
- 模拟复杂度 (AC)，16
- 人工神经网络 (ANN)，128, 163, 165
- 自动数据预处理，vi

### D

- 数据交叉，22
- 数据挖掘，3, 5, 15, 22, 23
- DE 交叉，248
- DE 模式，235, 248
- 离散差分进化 (DDE)，229, 245

### E

- 外部准则，3, 9, 11, 15, 18, 21, 33, 35, 40, 55, 64, 83, 85, 232

### G

- 气相，75
- 高斯-牛顿法 (GN)，164, 175-176
- 遗传算法 (GA)，128, 167
- GMDH 连接，30
- GMDH 层，28
- GMDH 模型，55
- GMDH 网络，4-11, 13, 28, 31, 55-57, 64-65, 164, 177, 182, 208, 230
- GMDH 节点，28
- 基于 GMDH 的 PNN 算法，vii, 127
- GMDH-DDE，237, 259
- GMDH-LM 网络，184, 196, 198, 207
- GMDH-MIA 网络，27, 73
- 梯度下降法 (GD)，137, 164
- 组误差分析，91, 96, 106
- 群组数据处理方法 (GMDH)，3, 27, 77, 93, 128, 163

### I

- 归纳算法，82
- 伊瓦赫尼科多项式，8, 20, 34, 35, 41, 50-51, 53-54, 56-57, 65, 73, 133, 168, 232

### K

- 看板系统，182, 186
- 知识发现，vi, 3, 23
- 知识挖掘，vi

### L

- 层单元，85
- Levenberg-Marquardt (LM) 方法，164
- 液态烃相，75

### M

- MATLAB，vi–vii, 21, 24, 27, 52, 92, 109–110, 146, 178, 211–218, 221
- 平均绝对百分误差 (MAPE)，184
- 平均绝对偏差 (MAD)，185
- 均方误差 (MSE)，84, 137
- 数据处理方法 (GMDH)，v
- 修正 Levenberg–Marquardt 技术，vii
- 监测与故障诊断，127–128
- 多层算法，20, 232
- 多层网络，87
- 多层网络结构，87
- 多层迭代 (MIA)，27, 28, 73
- 多相流 (MPF)，76–77, 79

### N

- 神经网络，4, 6–7, 16–17, 85, 136, 143, 146, 152, 154, 165, 168–169, 180, 231
- 神经模糊 GMDH，168

### P

- 偏多项式，4, 82
- 多项式神经网络 (PNN)，vii, 168–169
- 预测平方和 (PSS)，7
- 压力降，76–79, 88, 90, 93, 95–98, 100, 102, 105–107, 138

### Q

- 二次多项式，13, 166, 172

### R

- 回归分析，5, 7, 9, 34–35, 80–81, 122, 174
- 回归系数，83
- 正则化平均误差 (RAE)，15, 32, 34
- 正则化最小二乘法 (RLS)，32, 51
- 正则化模型选择，31

### S

- 自组织 GMDH，84
- 自组织网络，4, 28, 164, 230
- 奇异值分解 (SVD)，164, 174, 198
- 固相，75
- 股票市场，vi
- GMDH 结构优化 (SOGMDH)，168

### T

- GMDH 项优化 (TOGMDH)，168
- 时间序列分析，vi
- 时间序列预测，vi
- 训练数据集，13, 51, 82, 174, 186, 188, 236

### V

- 伏特拉–柯尔莫戈罗夫–加博尔 (VKG)，4, 28, 164, 172, 230

### W

- 工作流自动化，vi

