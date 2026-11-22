# 干旱夏季气候选定地区的基于数学基因表达式编程的建筑能源性能预测




# 1. 引言

建筑造成了相当大的全球能源消耗和二氧化碳（CO2）排放（Robinson et al., 2014）。此外，建筑行业负责了所用能源的39%至40%以及38%–36%的CO2排放。化石燃料能源生产是CO2排放的重要贡献者。因此，空气污染和全球变暖加剧（Robinson et al., 2014）。日益增长的对能源消耗（EC）及其对环境持续负面影响的担忧，促使了建筑能效（EPB）研究的开展（Ahmad et al., 2014; Yu et al., 2010; Olsina-Alonso et al., 2023）。建筑中大部分能源消耗用于供暖、通风和空调，这些对于控制内部条件至关重要（Zhou et al., 2020）。此外，由于人口增加，全球建筑能源消耗在过去几十年中持续增加（Zhou et al., 2020; Roy et al., 2020; Gonzalez-Torres et al., 2022）。因此，由于由能源需求上升率驱动的

| 缩写 | 定义 |
| :--- | :--- |
| H1 | 建筑模拟供暖负荷 |
| C1 | 建筑模拟制冷负荷 |
| EC | 建筑能耗 |
| EPB | 建筑能效 |
| H'1 | 建筑预测供暖负荷 |
| GA | 遗传算法 |
| GP | 遗传编程 |
| GEP | 基因表达规划 |
| ML | 机器学习 |
| C'1 | 建筑预测制冷负荷 |

![](img/cbe16d47944e150c1a3a49032cf88148_1_0.png)

人口增长 (González-Torres et al., 2022). 因此，计算建筑的准确能耗（供暖和制冷负荷）对于在开发节能建筑的过程中维持舒适的室内条件至关重要。

以前，建筑能源使用主要通过两种方法计算：基于策略的物理建模和数据驱动方法。EnergyPlus、Equest和Ecotect是使用物理模型进行建筑能源模拟的几个软件包示例。建筑能源模拟常被用于研究建筑的设计和运行过程（Pan et al., 2023）。使用基于物理建模的模拟，可以在不同边界条件下评估建筑的能源（Kavaklioglu, 2018）。上述软件利用建筑规范、运行时间表、HVAC设计数据、气候、天空以及太阳能/遮阳数据来评估建筑能耗（Pan et al., 2023）。此外，研究人员（Bai et al., 2019; Xu et al., 2022; Sajedi et al., 2020; Chou and Bui, 2014）通过定义不同建筑设计参数的范围，观察了能耗的变化。Jian和Xing（2019）开发了一种用于住宅建筑估算能耗的方法（Jian and Xing, 2019），与一项研究相比，该研究利用遗传算法在德克萨斯州奥斯汀（炎热湿润气候）的极端热浪事件期间观察了城市规模住宅建筑存量的节能情况。作者指出，提高制冷系统效率对高峰时段的需求削减有更显著的影响，因为这些时段约占每日节电量的65%。Fumo等人（2021）通过在EnergyPlus软件中引入数值模拟的基准模型，评估了两种气候下的能耗。作者揭示，亚特兰大（GA）和Meridian气候下住宅建筑的月度电力和燃料能耗之差不超过10%。Olofsson等人（Olofsson and Mahilia, 2012）还使用TEKLA能源模拟程序模拟了瑞典独户住宅在相对寒冷和温和气候下的空间供暖需求能耗。因此，作者表明，在建筑设计早期阶段考虑关键决策以降低能耗至关重要。与审查建筑能源模拟以评估建筑能耗一起。因此，可以使用先进的专用能源模拟软件准确评估不同建筑设计方案的影响（Fumo, 2014）。然而，这可能需要很长时间并需要专业知识。因此，利用机器学习（ML）方法开发数学预测模型已引起兴趣，因为它在制作预测模型方面表现出显著性能（Liu et al., 2020; Khan et al., 2021; Zheng et al., 2023a; Farooq et al., 2021a）。基于人工智能（AI）的ML预测模型已被用于估算不同气候下建筑的能耗（Khan et al., 2022; Alrashed et al., 2022; Kursuncu et al., 2022; Amiri and Hatami, 2022; Tam et al., 2022; Ehsani et al., 2022）、支持向量机（Li et al., 2022a; Wang et al., 2022; Goel et al., 2022）、决策树（Rajakarunakaran et al., 2022; Li et al., 2022b; Khan et al., 2022; Shah et al., 2022a）、随机森林（Gunimati et al., 2023; Verma et al., 2023; Li et al., 2022a; Rizvon and Jayakumar, 2022）以及带有袋装和提升的集成算法（Nafees et al., 2022; Mohammadi et al., 2023; Ullah et al., 2022a; Yang et al., 2023）。Fumo等人（Fumo and Rafe Biswas, 2015）进行能源回归分析以预测住宅建筑的能耗。作者观察到，不同的建筑和环境参数影响多元线性回归模型的准确性。Xu等人（2019）提出了利用ANN技术对17个建筑存量分析（SNA）的能耗。Fan等人（2017）在中国南京建立了。根据该研究的发现，所提SNA-ANN技术可以以90.28%的准确度估算所有建筑类型的能耗。Wang等人（2019）提出了不同的预测ML算法，以预测中国城市住宅建筑的每小时供暖能耗。他们提出了极端梯度提升（XGBoost）、随机森林（RF）、人工神经网络（ANN）、梯度提升决策树（GBDT）和支持向量回归（SVR）来开发能耗预测模型。作者揭示，XGBoost是预测中国住宅建筑能耗最有效的方法。Chae等人（2016）使用三个ANN算法构建了一个集成模型，以次小时基础预测商业建筑用电量。结果表明，该集成模型通过使用商业建筑群15分钟间隔的电力消耗，以合理的准确性优于每日峰值负荷。此外，ML方法还被用于估算建筑的供暖负荷（H1）和制冷负荷（C1）。Kumar等人（2018）通过结构设计属性使用极端学习机（ELM）开发了一种预测建筑制冷和供暖负荷的新方法。作者观察到，所提ELM方法在精度方面优于其他ANN、SVM、径向基函数网络（RBFN）和RF方法。然而，基于遗传编程（GP）的方法在预测建筑能耗方面表现出优于先前ML方法的性能。Catalci等人（2015）通过估算住宅建筑的COP观察了建筑的热性能行为。作者得出结论，GP模型提供的结果比其他最先进的技术产生更准确的预测结果。此外，图1说明了通过计量学评述在土木工程领域应用机器学习方法对建筑能源的重要性。

同样，基因表达规划（GEP）方法作为一种GP方法，已被用于预测建筑能效行为。在土耳其阿达纳，将GEP方法应用于预测长期和短期能源能耗（Suh et al., 2022a; Gunimati et al., 2023）对于常规商业建筑是可接受的。R²值为


![](img/cbe16d47944e150c1a3a49032cf88148_2_0.png)

### 图 2. GEP预测模型开发流程图。

### 表 1 选定建筑模型能源模拟评估的建筑设计参数。

| 能源性能 | 参数名称 | 表示 | 可能取值 | 单位 | 范围 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 性能变量 | 相对紧凑度 | R<sub>c</sub> | (0.62-0.99) | - | 0.36 |
| | 墙面面积 | A<sub>w</sub> | (245-416) | m<sup>2</sup> | 171.50 |
| | 总高度 | H | (3.50-7.00) | m | 3.50 |
| | 屋顶面积 | A<sub>r</sub> | (110-220.50) | m<sup>2</sup> | 110.25 |
| | 表面积 | A<sub>s</sub> | (514-808) | m<sup>2</sup> | 294.00 |
| | 窗面积分布 | D<sub>g</sub> | (0-5) | % of A<sub>g</sub> | 5.00 |
| | 窗面积 | A<sub>g</sub> | (0-0.40) | m<sup>2</sup> | 0.40 |
| | 窗向 | G<sub>o</sub> | (2.00-5.00) | (°) | 3.00 |
| 性能目标 | 采暖负荷 | H1 | (6.01-43.1) | kWh/m<sup>2</sup> | 37.09 |
| | 制冷负荷 | C1 | (10.9-48.03) | kWh/m<sup>2</sup> | 37.13 |

0.993，RRMSE 值为 0.362。R<sup>2</sup> 值为 0.993，RRMSE 值为 0.362。因此，许多研究人员已基于模拟结果，通过采用不同的机器学习方法（Camara et al., 2016; Nozari et al., 2023; Zhou et al., 2022; Jiang et al., 2022），在考虑建筑设计参数的情况下预测了建筑中的能耗（EC）。然而，以往文献中没有关于使用 GEP 方法预测 H1 和 C1 的相关研究。因此，与本例相比，GEP 对建筑能源超参数产生了更准确的预测。最先进的 GEP 预测将能够在编程的表达式树上提供一种新颖的数学表达式，将相对紧凑度、表面积、墙面面积、屋顶面积、总高度、朝向、窗面积和窗面积分布作为建筑围护结构参数，该方法已预测了建筑的 C<sub>h</sub> 和 C<sub>h</sub>。本文对研究领域的贡献在于，以更少资源消耗提供易于理解的建筑采暖和制冷负荷数学表达式。本研究解决了以下问题：

- 1. 基于 H1 和 C1 的 EC 预测，GEP 模型在什么最佳工作超参数值下能实现最佳预测模型？

### 表 2
参数数据分析。

| 描述性统计 | 相对紧凑度 | 表面积 | 墙面面积 | 屋顶面积 | 总高度 | 窗向 | 窗面积 | 窗面积分布 | 采暖负荷 | 制冷负荷 |
|---|---|---|---|---|---|---|---|---|---|---|
| 缩写 | Rc | A | Aw | Ar | H | Go | Ag | Gd | H1 | C1 |
| 最小值 | 0.764 | 671.708 | 318.5 | 176.604 | 5.25 | 3.5 | 0.294 | 2.812 | 22.307 | 24.587 |
| 标准误 | 0.003 | 3.178 | 1.574 | 1.629 | 0.063 | 0.040 | 0.004 | 0.055 | 0.364 | 0.343 |
| 中位数 | 0.75 | 673.75 | 318.5 | 183.75 | 5.25 | 3.5 | 0.25 | 3 | 18.95 | 22.08 |
| 众数 | 0.98 | 514.5 | 294 | 220.5 | 7 | 2 | 0.1 | 1 | 15.16 | 21.33 |
| 标准差 | 0.105 | 88.986 | 43.626 | 45.165 | 1.751 | 1.118 | 0.133 | 1.550 | 10.090 | 9.513 |
| 方差 | 0.011 | 7759.164 | 1903.27 | 2039.963 | 3.066 | 1.251 | 0.017 | 2.405 | 101.812 | 90.502 |
| 峰度 | -0.706 | -1.059 | 0.116 | -1.776 | -2.005 | -1.361 | -1.327 | -1.148 | -1.245 | -1.147 |
| 偏度 | 0.05 | -0.205 | 0.034 | -0.428 | -0.319 | 0.361 | -0.060 | 0.088 | 0.645 | 0.747 |
| 极差 | 0.36 | 294 | 171.5 | 110.25 | 3.5 | 3 | 0.4 | 5 | 37.09 | 37.13 |
| 最小值 | 0.62 | 514.5 | 245 | 110.25 | 3.5 | 2 | 0 | 0 | 6.01 | 10.9 |
| 最大值 | 0.98 | 808.5 | 416.5 | 220.5 | 7 | 5 | 0.4 | 5 | 43.1 | 48.03 |

### 表 3
输入和输出（H1）参数的皮尔逊相关矩阵。

| | Rc | A | Aw | Ar | H | Go | Ag | Gd | H1 |
|---|---|---|---|---|---|---|---|---|---|
| Rc | 1 | | | | | | | | |
| A | -0.991 | 1 | | | | | | | |
| Aw | -0.203 | 0.195 | 1 | | | | | | |
| Ar | -0.868 | 0.880 | -0.292 | 1 | | | | | |
| H | 0.827 | -0.858 | 0.280 | -0.972 | 1 | | | | |
| Go | 0 | 0 | 0 | 0 | 0 | 1 | | | |
| Ag | 1.23E-17 | 1.32E-16 | -8E-19 | -1.4E-16 | 1.86E-18 | 0 | 1 | | |
| Gd | 1.76E-17 | -3.6E-16 | 0 | -1.1E-16 | 0 | 0 | 0.212 | 1 | |
| H1 | 0.622 | -0.658 | 0.455 | -0.861 | 0.859 | -0.002 | 0.269 | 0.087 | 1 |

### 表 4
输入和输出（C2）参数的皮尔逊相关矩阵。

| | Rc | A | Aw | Ar | H | Go | Ag | Gd | C2 |
|---|---|---|---|---|---|---|---|---|---|
| Rc | 1 | | | | | | | | |
| A | -0.991 | 1 | | | | | | | |
| Aw | -0.203 | 0.195 | 1 | | | | | | |
| Ar | -0.868 | 0.840 | -0.292 | 1 | | | | | |
| H | 0.827 | -0.858 | 0.280 | -0.972 | 1 | | | | |
| Go | 0 | 0 | 0 | 0 | 0 | 1 | | | |
| Ag | 1.23E-17 | 1.32E-16 | -8E-19 | -1.4E-16 | 1.86E-18 | 0 | 1 | | |
| Gd | 1.76E-17 | -3.6E-16 | 0 | -1.1E-16 | 0 | 0 | 0.212 | 1 | |
| C2 | 0.634 | -0.675 | 0.427 | -0.862 | 0.895 | 0.014 | 0.207 | 0.050 | 1 |

- 2. 统计评估后，基于选定气候区住宅建筑的能源模拟，H1 和 C1 的最佳表现 GEP 预测模型是什么？

- 3. 通过灵敏度分析，H1 和 C2 预测模型中最具影响力的参数来自哪些选定的建筑设计参数？

本研究遵循一种新颖的研究框架，根据定义的目标获得结果，表明 GEP 建模在预测住宅建筑 H1 和 C1 方面表现出可接受的性能。

# 2. 研究方法

## 2.1. 研究框架

研究人员使用机器学习算法作为一种手段来预测属性。（Imran et al., 2022）。为了获得预期结论，机器学习算法利用数据进行分类和回归（Mangalathu and Jeon, 2018; Chou and Tasi, 2012; Feng et al., 2020）。由于工业中采用了先进的计算能力，机器学习算法正在变得越来越流行。本研究采用 GEP 来评估该方法的性能。该方法是根据其处理能源效应的性能而选定的。该方法在机器学习领域广为人知，其广泛描述可在文献中找到（Mohtasham Moein et al., 2023; Liang et al., 2022; Song et al., 2021; Li et al., 2022a）。整体工作流程图如图 2 所示。本研究包括五个重要步骤来进行预测分析，即：

- (1) 住宅建筑采暖负荷和制冷负荷的模拟评估

- (2) 数据分析与可视化

![](img/cbe16d47944e150c1a3a49032cf88148_4_0.png)

### 图 3. (a–h). 住宅建筑中能源评估参数与 $H_i$ 关系的热图。

- (3) 通过将数据集划分为训练集、测试集和验证集来构建 GEP 模型
- (4) $H_i$ 和 $C_i$ 预测模型开发的模型评估与外部验证
- (5) 开发模型的参数与灵敏度响应。

## 2.2. 能源消耗数据库的建筑模型描述

### 2.2.1. 建筑模型

能源模拟是观察建筑性能的关键且流行的技术，可用于获取建筑设计中边界条件多种变化下的响应。建筑模型使用 Ecotect 建筑模拟软件创建。因此，根据建筑条件，创建了 12 种不同的立方体形住宅建筑模型，其总尺寸均为 (3 x 53 x 5)。这些选定的建筑模型均由相同材料制成且体积相同，但每个模型（立方体）的表面积不同。该研究使用了三种窗面积类型，表现为楼面面积 ($A_g$) 的百分比。窗面积的分布情景在研究中有描述，并针对性能目标进行了模拟（Samia and Khamis, 2012a）。

#### a) 建筑性能参数

这些住宅建筑模型的 $H_i$ 和 $C_i$ 能源消耗模拟是根据主要建筑设计参数进行的，这些参数可能影响用于评估 EC 的建筑性能结果。这些参数还被用作输入变量，用于创建不同的 GEP 预测模型以进行预测




![](img/cbe16d47944e150c1a3a49032cf88148_5_0.png)

![](img/cbe16d47944e150c1a3a49032cf88148_5_1.png)

![](img/cbe16d47944e150c1a3a49032cf88148_5_2.png)

![](img/cbe16d47944e150c1a3a49032cf88148_5_3.png)

图 3.（续）。

H1 和 C1 的相对紧凑度（Rc）、表面积（As）、墙面积（Aw）、屋顶面积（Ar）、整体建筑高度（Hl）、窗朝向（Go）、窗面积（Ag）及窗面积分布（Dg）是评估 H1 和 C1 的 EG 的建筑设计参数，所选 12 个建筑模型如表 1 所示。

### 2.2.2. 供暖负荷和制冷负荷能耗数据库

对建筑中众多与能源相关的组件进行模拟的趋势日益增长，尽管很难保证模拟结果完全符合现实世界的事实（此处为 H1 和 C1）。尽管如此，模拟结果仍能对实际数据的预期百分比变化及任何潜在趋势提供可靠的概念。这使得可以比较不同建筑结构的能源使用量（Wan et al., 2011）。基于对 H1 和 C1 的能源模拟，生成了包含 768 个 BC 结果的两种负荷数据库。因此，开发了面向特定气候区域住宅建筑 EC 预测模型的 GEP 建模工作。在使用机器学习的 GEP 方法开发预测模型之前，理解数据的行为非常重要。在将数据划分为不同数据集以供 GEP 使用之前，已对数据进行了分析和可视化。

### 2.2.3. 数据分析与可视化

在大多数数据分析应用中，初始阶段是对变量的统计特性进行调查。因此，建筑设计参数使用描述性统计分析进行描述，并与表 2 中 H1 和 C1 的目标值一并列出。统计摘要清楚地表明，每个参数的最小可能值和

![](img/cbe16d47944e150c1a3a49032cf88148_6_0.png)

最大可能值均已呈现。此外，表 2 中还列出了标准差（SD）、峰度和偏度的值。如果 SD 值较小，则大多数值集中在均值附近。反之，如果 SD 值较大，则值分布更分散（Edjabou et al., 2017）。实值随机变量概率分布的偏度衡量其偏离均值的程度。如 Sharma et al.（Sharma and Jhajj, 2020）所述，偏度可能为正、负甚至未定义。此外，Brown et al.（Brown and Greco, 2006）提出，在对数据集进行统计评估时，峰度值在 -10 到 +10 之间是可接受的。

此外，数据点的数量在新构建模型的成功中起着关键作用（Gandomi and Roke, 2015）。而且，AI 模型预测的准确性主要受数据特征、数据量以及输入与输出之间内在关联的影响（Maeda, 2018）。必须评估相互依赖性和多重共线性，因为它们会使 AI 模型的解释变得复杂（Azim et al., 2020）。为此，使用了 Spearman 等级相关系数来根据输入变量的分布计算两个输出变量（建筑物的 H_i 和 G_i）之间的相关性。x_i 和 y_i 变量之间的决定系数（R_ss）可被视为 1 x J 对称相关

![](img/cbe16d47944e150c1a3a49032cf88148_7_0.png)

图 4.（续）。

矩阵中的 (xy)_i 元素。在 Pearson 相关系数矩阵中，对角线元素（变量之间的相关性）之和始终为 1（Shretha, 2020）。因此，显然所有参数都有显著影响。特别是 R_c、A_w、A_n 和 H_o 对建筑物的 H_t 和 G_t 有重大影响，如表 3 和表 4 所示。包含大量与所需输出相关性较小的输入也会对模型性能产生负面影响并增加复杂性。因此，所选设计参数的数量为八个。这将适用于在基于 AI 的预测模型开发中使用正常运行的 GEP。

## 2.3. 基因表达编程

“遗传算法”（GA）一词是指一组利用进化原理来搜索并优化问题解决方案的算法。遗传编程（GP）最初由 Cramer 于 1985 年开发，随后由 Koza 采用更广泛的几何形式和尺寸进行了改进。Candida-Ferreira（2002）最初提出了 GEP。GEP 是一种用于计算机编程领域的基因型/表现型进化算法。它负责生成复杂的树状计算机程序或模型，这些程序或模型倾向于通过改变其形状、大小和结构来学习和适应，其方式类似于生物体。GEP 模型采用相对基础的数学表达式进行预测，其鲁棒性更强，预测比替代模型更准确（Salih et al., 2022; Alhmary et al., 2022; Ayoubi et al., 2020）。过去十年中，该数学公式在岩土工程领域得到了快速发展，并且也易于

![](img/cbe16d47944e150c1a3a49032cf88148_8_0.png)

在 GEP 中，交叉阶段包括用另一个分支替换亲本树中随机选择的分支，以提高适应度（Emamgholizadeh et al., 2015）。图 7 描绘了交叉步骤的总体流程。此过程会产生两个后代，它们携带双亲的遗传物质（Shahmansouri et al., 2020）。如图 8 所示，特定节点的突变技术涉及用新形成的分支替换亲本树中随机选择的分支，以产生后代。

此外，研究表明，GEP 方法在多个方面优于经典回归技术。与其他方法不同，GEP 不依赖于预设函数。这表明它在多变量研究中的建模和获取清晰数学公式方面可能更具优势（Shahmansouri et al., 2020）。它经常被认为优于其他回归算法和神经网络。

### 2.3.1. GEP 模型开发

使用 GeneXproTools 5.0 版本实现了 GEP 算法（Emamgholizadeh et al., 2015）。从数据加载到代码生成，使用 GeneXproTools（一个能够容纳连续变量和分类变量以及缺失值的强大数据处理器）将大大提高模型的有效性和精度。它可以从截然不同的数据集生成多个模型，并定位用各种编程语言（如 MATLAB、C++ 或 Visual Basic）编写的源代码。基于现有文献的建议和多次试运行，确定了 GEP 算法参数的最优值，如表 5 和表 6 所示（Kolar et al., 2021; Subramanian et al., 2022; Pareek and Chaudhry, 2021）。HL 和 CL 预测模型的初始最佳 GEP 参数组合是通过试错法确定的，如表 5 和表 6 所述。最终优化模型是根据模型评估和验证选定的，这部分内容将在本研究的后半部分介绍。

![](img/cbe16d47944e150c1a3a49032cf88148_8_1.png)

适用于现实世界场景（Aithoey et al., 2022）。图 5 是描绘 GEP 基本运行机制的流程图。

GEP 建模的第一步是使用 Karva 语言（代表符号）为特定数量生成随机染色体。使用 GEP 求解问题时，通常需要指定五个组件，即终端集（输入变量和常数）、函数集、GEP 控制参数（种群大小、交叉等）、适应度函数和终止标准。存在与新种群数量相关的阈值标准，新种群是通过交叉、变异、移位等遗传算子生成的。如果该种群满足要求或近似值，或达到最大代数，程序将结束。

GEP 使用由函数、常数、运算符和变量组成的表达式树（ET）来表示所有问题。图 6 描绘了带有数学公式（Log (D)+(1 x a)）的染色体 ET 图。

## 2.4. 模型评估与验证

先前的研究表明，所选建筑设计因素在确定住宅建筑的 HL 和 CL 中至关重要（Song et al., 2021; Ullah et al., 2022b, 2022c; Javed et al., 2020a, 2020b; Nafees et al., 2021; Ahmad et al., 2021; Farooq et al., 2021b）。补充数据库中的全部 768 条记录通过 GenX 工具（GEP）运行，其中 70% 用于训练，30% 用于测试。归一化平均偏差误差（NMBE）、均方根误差（RMSE）、Nash-Sutcliffe 效率（NSE）、模型性能指数（c）、相关系数（R）、平均绝对百分比误差（MAPE）和回归系数（R²）（分别见公式 (1)-(8)）已被用于评估所有拟议 GEP 模型对住宅建筑 HL 和 CL 预测的性能适应性。

$$ \text{NMBE} = \frac{1}{N} \sum_{i=1}^{n} \frac{(x_i - y_i)}{x} $$ (1)

$$ R^2 = 1 - \frac{\sum |x_i - y_i|}{\sum (x_i - \bar{x})^2} $$ (2)

$$ \text{MAE} = \frac{1}{N} \sum |x_i - y_i| $$ (3)

$$ \text{MAPE} = \frac{1}{N} \sum \left| \frac{x_i - y_i}{x_i} \right| $$ (4)

$$ \text{RMSE} = \sqrt{\frac{1}{N} \sum (x_i - y_i)^2} $$ (5)




![](img/cbe16d47944e150c1a3a49032cf88148_9_0.png)

![](img/cbe16d47944e150c1a3a49032cf88148_9_1.png)

RRMSE = \sqrt{\frac{1}{N} \sum_{i=1}^{N} (xi - yi)^2}
(6)

\rho = \frac{RRMSE}{1 + R}
(7)

NSE = 1 - \frac{\sum_{i=1}^{N} (xi - yi)^2}{\sum_{i=1}^{N} (xi - \bar{x})^2}
(8)

其中，yi 和 xi 分别是第 i 个预测值和目标输出值，x̄ 和 ȳ 分别是预测和目标输出的平均值，N 是样本中的观测次数。随着根均方误差（RMSE）、平均绝对误差（MAE）和显著性水平均降低到更低值，预测模型的性能和精度会得到提升。RMSE、MAE 和 ρ 值越低，而 R、R² 和 NSE 值越高，表明预测模型的性能和精度越好（Zheng et al., 2023b）。此外，R 值大于 0.8、R² 值接近 1、RMSE 值接近或等于 0，以及 ρ 值接近 0，均有助于更好的模型校准（Jiao et al., 2023）。

## 2.5. 验证模型的灵敏度和参数分析

为验证基于AI建模的拟议模型具有韧性且在不同类型数据上表现良好，有必要进行多项不同的研究（Azim et al., 2020）。侧重于灵敏度和参数的研究倾向于验证所提GEP模型的鲁棒性，无论这些模型是否基于

表5 用于开发不同预测模型以预测建筑物HL的GeneXPro工具设置

| | 输入数/使用的变量 | 染色体数 | 头大小，基因数 | 文字数 | 持续时间 (min) | 链接函数 | R² | RMSE |
|---|---|---|---|---|---|---|---|---|
| GEP1 | 6.4 | 30 | 8.3 | 43.16 | 120 | 加法 | 0.87 | 8.87 |
| GEP2 | | | 8.3 | 39.10 | 100 | – | 0.88 | 8.71 |
| GEP3 | 6.5 | 30 | 8.3 | 44.17 | 80 | – | 0.93 | 6.48 |
| GEP4 | | 50 | 8.3 | 37.12 | 70 | – | 0.84 | 9.91 |
| GEP5 | | | | 42.21 | 60 | – | 0.90 | 7.77 |
| GEP6 | 6.6 | 50 | 10.5 | 83.24 | 60 | – | 0.91 | 7.49 |
| GEP7 | | | | 81.26 | 50 | – | 0.89 | 7.88 |
| GEP8 | | | | 77.26 | 40 | 乘法 | 0.90 | 7.74 |
| GEP9 | | 100 | 10.3 | 49.31 | 120 | 加法 | 0.10 | 8.48 |
| GEP10 | | | | 49.18 | 100 | – | 0.82 | 10.49 |
| GEP11 | | | | 49.15 | 80 | – | 0.91 | 7.22 |
| GEP12 | | 150 | 8.5 | 65.23 | 70 | – | 0.85 | 9.58 |
| GEP13 | | | | 68.18 | 60 | 减法 | 0.88 | 8.45 |
| GEP14 | | | | 54.34 | 50 | 加法 | 0.88 | 8.53 |
| GEP15 | | | | 72.19 | 40 | – | 0.88 | 8.46 |
| GEP16 | 5.4 | 200 | 3.5 | 28.8 | 120 | – | 0.84 | 9.82 |
| GEP17 | | | | 33.10 | 100 | – | 0.85 | 9.44 |
| GEP18 | | | | 42.43 | 40 | – | 0.84 | 9.36 |
| GEP19 | | 5.5 | | 40.10 | 70 | – | 0.89 | 8.08 |
| GEP20 | | | | 37.9 | 60 | – | 0.91 | 9.58 |

表6 用于开发不同预测模型以预测建筑物HL的GeneXPro工具设置

| | 输入数/使用的变量 | 染色体数 | 头大小，基因数 | 文字数 | 持续时间 (min) | 链接函数 | R² | RMSE |
|---|---|---|---|---|---|---|---|---|
| GEP1 | 6.4 | 30 | 8.3 | 36.9 | 120 | 加法 | 0.81 | 0.64 |
| GEP2 | | 30 | 8.3 | 39.9 | 80 | – | 0.78 | 0.68 |
| GEP3 | 6.5 | | | 34.10 | 80 | – | 0.75 | 0.77 |
| GEP4 | | 50 | 8.3 | 36.7 | 70 | – | 0.75 | 0.73 |
| GEP5 | | | | 36.9 | 60 | – | 0.77 | 0.70 |
| GEP6 | 6.6 | 50 | 10.5 | 79.23 | 50 | – | 0.81 | 0.64 |
| GEP7 | | | | 77.22 | 50 | – | 0.83 | 0.59 |
| GEP8 | | | | 79.22 | 40 | 乘法 | 0.85 | 0.56 |
| GEP9 | | 100 | 10.3 | 33.11 | 120 | 加法 | 0.87 | 0.73 |
| GEP10 | | | | 49.18 | 100 | – | 0.89 | 0.72 |
| GEP11 | | | | 49.15 | 80 | – | 0.81 | 0.72 |
| GEP12 | | 150 | 8.5 | 64.16 | 70 | – | 0.83 | 0.60 |
| GEP13 | | | | 76.18 | 60 | 减法 | 0.85 | 0.72 |
| GEP14 | | | | 78.14 | 50 | 加法 | 0.85 | 0.71 |
| GEP15 | | | | 78.19 | 40 | – | 0.87 | 0.71 |
| GEP16 | 5.4 | 200 | 3.5 | 32.6 | 120 | – | 0.88 | 0.68 |
| GEP17 | | | | 38.11 | 100 | – | 0.86 | 0.59 |
| GEP18 | | | 5.5 | 42.10 | 80 | – | 0.85 | 0.66 |
| GEP19 | | | | 40.8 | 70 | – | 0.84 | 0.68 |
| GEP20 | | | | 35.6 | 60 | – | 0.84 | 0.65 |

物理过程。通过对整个数据库进行灵敏度分析（SA），可以了解所生成模型对所研究参数变化的敏感程度。SA用于检查此处考虑的输入因素对住宅建筑估计HL和CL的相对影响。SA使用Eq. (9)和Eq. (10)针对给定输入变量Xi的补充数据库（本研究中N = 768）进行计算。

其中，其他输入参数的平均值作为附加常数，f_min(Xi)和f_max(Xi)分别表示基于第i个输入域的估计输出的下限和上限。根据SA的0到1范围（SA = 0表示影响最小，SA = 1表示影响更大），可以看出每个输入参数对预测输出变量的影响程度。

# 3. 结果与讨论

## 3.1. GEP预测模型

在优化数据库（训练和测试数据集，共包含768条记录）后，开发了建筑物HL和CL的GEP模型。HL的R值在训练和测试数据集中分别为0.967和0.954（表7），而CL的这些值分别为0.961和0.943。R值表明所提模型具有出色的预测能力。此外，与所有其他拟议的GEP模型相比，GEP14和GEP11预测模型的MAE幅度较低，即

| 数据集 | 模型评估参数 | GEP14（HL） | GEP11（CL） |
| :--- | :--- | :--- | :--- |
| 训练数据集 | R | 0.967 | 0.961 |
| | R² | 0.934 | 0.918 |
| | NMBE (%) | 2.1 | 1.19 |
| | MAE (kWh/m²) | 1.904 | 2.144 |
| | MAPE (%) | 0.086 | 0.087 |
| | RMSE (kWh/m²) | 2.811 | 3.09 |
| | R-RMSE (%) | 1.21 | 1.12 |
| | σ | 0.065 | 0.065 |
| | NSE | 0.912 | 0.879 |
| 测试数据集 | R | 0.954 | 0.943 |
| | R² | 0.925 | 0.894 |
| | NMBE (%) | 0.1 | 1.19 |
| | MAE (kWh/m²) | 1.903 | 2.132 |
| | MAPE (%) | 8.60 | 0.867 |
| | RMSE (kWh/m²) | 2.811 | 3.09 |
| | R-RMSE (%) | 0.956 | 0.125 |
| | σ | 0.065 | 0.066 |
| | NSE | 0.912 | 0.912 |

HL的训练和测试数据集分别为1.904和1.903，CL分别为2.144和2.132。此外，训练和测试数据集的NMBE值优于其他用于预测住宅建筑HL和CL的拟议GEP预测模型，如表7所示。

此外，所评估预测模型的训练和测试数据集（表6）的性能指标（p和NSE）高于其余模型。总体而言，建筑物的GEP14（用于HL）和GEP11（用于CL）已成功评估和开发，用于在选定气候区预测住宅建筑的HL和CL。

### 3.1.1. GEP供暖和冷却负荷的数学表达式与表达式树

数学表达式及其表达式树（ETs）是根据ML方法应用的主要目的生成的，即基于GEP开发简单的数学表达式，用于估计建筑物的HL和CL。

#### a. 居民建筑供暖负荷的公式与ETs

预测供暖负荷（HL）= A x B + C - D (11)

A = ((log Rc - Aw) + √(Ag - 9.46))² (12)

B = ((Ar x As) / Rc) x ((10.68 - Ar) / (Dg - Aw)) (13)

C = A_c + (e^(5.41 - Ar)) + R_c (14)

D = H_o + ((-9.06 x Ag) / Rc)² - A_v (15)

![](img/cbe16d47944e150c1a3a49032cf88148_11_0.png)

图9. 建筑物供暖负荷GEP预测模型的表达式树。

#### b. 居民建筑冷却负荷的公式与ETs

预测冷却负荷（CL）= √A x (B x ln(C)) / D (16)

A = √(Aw / (1.76 - (Ho x Ar))) + √(Ho + 0.68) (17)

B = ((1 / 1.53Rc) x (A_v + R_c)) (18)

C = log(√(30.35Ar + (HL x A_v))) + log(Ho / 2.92) (19)

D = (Rc / √((Aw - Ho) + 10.4Rc)) + 2.49 (20)





| S. No. | Equation | Condition | GEP model for H_l (GEP14) | GEP model for C_l (GEP11) |
|---|---|---|---|---|
| 1 | \( R_s = R_i \sqrt{R_i} \)<br>\( \sqrt{(R^2 - Rm^2)} \) | \( 0.8 < R \)<br>\( 0.5 < Rm \) | 0.967 | 0.961 |
| | | | 0.383 | 0.507 |
| 3 | \( R_s^2 = 1 \) | \( R_0^2 = 1 \) | 0.759 | 0.953 |
| 4 | \( \sum_{i=1}^n (d_i - x^p)^2 ... \) | \( R_0^2 \cong 1 \) | 0.998 | 0.986 |
| 5 | \( k = \sum_{i=1}^n \frac{(x_i - y_i)}{y_i} \) | \( 0.85 < k < 1.15 \) | 1.143 | 1.118 |
| 6 | \( k^* = \sum_{i=1}^n \frac{(x_i - y_i)}{y_i} \) | \( 0.85 < k^* < 1.15 \) | 0.987 | 1.036 |
| 7 | \( n = (R^2 - R_0^2) \) | \( n < 1 \) | 0.392 | 0.099 |
| 8 | \( m = \frac{(R^2 - R_0^2)}{(R^2 - R^2)} \) | \( m < 1 \) | 0.805 | 0.315 |

Moreover, Figs. 9 and 10 represent the ETs of the above-mentioned equation of H_l and C_l with four ETs. Each ETs demonstrates input parameters roles in making predictive equation with some variables. Moreover, sub head (1–4) of ETs corresponds to Eqs (11)–(20). These expression trees are interconnected with different linkage functions namely as addition, subtraction, division, and multiplication. In addition, ETs also includes input parameters ranging from d0 to d2 with added constants to give accurate empirical relationship.

## 3.2. 模型的外部验证

A model's precision is determined by the external validation process. The entire method can be more accurate when the scores are high for external validation. The ratio between input and output variables must be at least 3 for the model to function well (Jiao et al., 2023). Seven hundred sixty-eight data points were used, each representing one of the eight variables discussed above (the sample-to-variable ratio was 96, which is exceptionally high and best describes the accuracy of buildings' HL and CL predictive models. The research community proposes several methods for validating a model with external statistical parameters (Azim et al., 2020). The slope of the regression line (K or K) is used by Golbrakh et al. (Golbrakh and Tropsch, 2002) to verify the validity of their model. Using both observed and anticipated data, this line quantifies the precision of the model. The model will remain at values over 0.8 or near 1 (Azim et al., 2020). Table 8 contains all these independent tests for validating H_l and C_l external predicting models.

Based on the estimation of the GEP model for H_l and C_l predicting models and GEP11 for estimating C_l of buildings were validated after the model evaluation. Out of all the GEP-proposed predictive models, these are the most accurate and efficient in predicting H_l and C_l for selected buildings.

![](img/cbe16d47944e150c1a3a49032cf88148_12_0.png)

![](img/cbe16d47944e150c1a3a49032cf88148_12_1.png)

![](img/cbe16d47944e150c1a3a49032cf88148_12_2.png)

![](img/cbe16d47944e150c1a3a49032cf88148_12_3.png)

Fig. 10. Expression tree of GEP predictive model for heating load of buildings.

```
\( C_L = \frac{(\sqrt{\frac{A_v}{1.76 - (0.1 A_v)}} + \sqrt{H_0 + 0.68}) \times ((\frac{1}{1.5 R_x}) \times (A_w + R_x) \times \log(\sqrt{30.35 A_r (H_0 + A_g)}) + \log(\frac{h_b}{1.5 R_x}))}{\sqrt{(A_s + h_b)} \cdot 10 R_c} + 2.49 \)
```

![](img/cbe16d47944e150c1a3a49032cf88148_13_0.png)

![](img/cbe16d47944e150c1a3a49032cf88148_13_1.png)

![](img/cbe16d47944e150c1a3a49032cf88148_13_2.png)

![](img/cbe16d47944e150c1a3a49032cf88148_13_3.png)

Fig. 11. (a & b). Comparison of actual and predicted heating load of buildings.

### 3.2.1. Comparison for heating and cooling load GEP models

Fig. 11(a) and (b) is a graphical representation of the H_l' and C_l' cross plots for actual and expected values by the developed models utilizing GEP. The plots have shown a linear fit close to the unity, which is ideal for the ML-based predictive model (Golafshani et al., 2020). Moreover, Fig. 12 (a & b), error histograms show that 78% of the H_l' and C_l' data points predicted by GEP predictive models have an error range between -5 and 5 kPa. It shows that the error scatter is concentrated towards zero, as is necessary for verifying. Overall, both GEP predictive models for H_l' and C_l' (GEP14 and GEP11 respectively) have the same trend for error distribution, as depicted in Fig. 11 (a & b). The predictive model drastically reduced statistical errors, demonstrating that they correctly represented the contribution of all indicated input factors to H_l' and C_l' (Fig. 12 (a & b)).

Fig. 12. (a) Error distribution plot for predictive model of H_l' of buildings (b) Error distribution plot for predictive model C_l of buildings.

### 3.2.2. Comparing GEP's predictive model to past research

The results of this study were verified by comparing them to existing prediction models (Tsanas and Xifara, 2012b). Their validity was further established, as depicted in Fig. 14. It can be observed from Fig. 13 that the values of MSE and RMSE of the GEP predictive model (GEP14) for H_l' of buildings are lower compared to the iteratively reweighted least squares (IRLS) and random forest (RF) methods (Tsanas and Xifara, 2012b), which were used in a previous study to predict H_l' for buildings. Similarly, the trend was the same for the prediction model of C_l' of buildings concerning IRLS and RF. Moreover, a comparison has been made between the findings of this study and the application of several machine learning methods to predict the energy consumption of buildings. For example, Olu-Ajayi et al. (2022) proposed a machine learning-based prediction model to predict the energy consumption of 5000 non-domestic buildings in the U.K. They concluded that the Deep Neural Network (DNN) executed better than other proposed machine learning and deep learning methods in this study, showing more than 90% value of R^2 for both training and testing datasets. In another study, Jiang et al. (2022) predicted the energy use intensity (EUI) of urban buildings in the Manhattan borough of New York City using the semi-supervised deep learning prediction model. Autoregressive integrated and moving averages (ARIMA) and Artificial Neural Networks approach (ANN) to predict the seasonal energy consumption of residential buildings in the U.S. The results of this study have shown that the neural network model has a slight superiority over the statistical ARIMA model, and those models were not directional. In this study, ANN has shown slightly lower MAE values for the prediction model in the training and testing datasets. Based on above mentioned comparisons, it is concluded that the accuracy of the prediction models for H.L. and CL of buildings provided by the predictive models GEP14 and GEP11, respectively, is acceptable and accurate to give robust results for E.C. in buildings.

![](img/cbe16d47944e150c1a3a49032cf88148_14_0.png)

![](img/cbe16d47944e150c1a3a49032cf88148_14_1.png)

Fig. 14. Comparison of findings of study with previous study.

![](img/cbe16d47944e150c1a3a49032cf88148_14_2.png)

Fig. 13. (a) Comparison of Actual and Predictive H_L' of buildings (b) Comparison of Actual and Predictive C_L' of buildings.

## 3.3. Results of sensitivity and parametric analysis

This study showed that the multi-fold semi-supervised learning method based on deep neural networks (DUMSL-DNN) performed better than the optimal DNN model, with a more than 90% value for R^2 and a 0.332 value for MAE. Further, Zhou et al. (2022) conducted a study to observe the accuracy of prediction for electricity utilization of buildings at the University of Wollongong, Australia, using data-driven strategies (long-short-term memory (LSTM) and reinforcement learning (RL)) models. The results of this study showed that an RL-based LSTM (RL-LSTM) model performed better than a simple LSTM developed model with a lower MAPE. Furthermore, Nazir et al. (2023) developed a prediction model based on GEP to evaluate the energy consumption of phase-change material incorporated buildings in the tropical savanna climate zone. They established that the GEP prediction model showed a more than 95% value of R^2 for predicting the energy consumption of a particular building. Additionally, Camara et al. (2016) proposed statistical

As seen in Fig. 15, the sensitivity-analysis results of the input variables used to calculate the H_l and C_l of structures are generically represented. It is evident that Ho, Ai, As, and Ag are the most sensitive parameters for predicting H_l in buildings, with 35%, 28.4%, 22.3%, and 15.6% relative contributions, respectively. Additionally, the predictive models for predicting C_l in buildings are influenced by the parameters Ag, Rc, and Rt, with relative contributions of 45.3%, 24.3%, 12.7%, 13%, and 9.8%, respectively. Furthermore, the sensitivity analysis revealed that the Go does not affect the model, indicating that changes in the Go do not affect EC in buildings for both H_l and C_l. Overall, the findings of the sensitivity analysis for both H_l and C_l are according to the actual physical behavior of selected building design parameters, which are considered to develop the prediction model for GEP.

Further in the study, the parametric analysis for the available input variables was done to explore the influence of each input variable on the targeted variables (H_l and C_l), as shown in Fig. 16 (a-b). A precise increment modified each input while other parameters were held constant to increase accuracy and evaluate the competency of GEP predictive models. The results of H_l and C_l buildings of parametric analysis (Fig. 16 (a-b)) have revealed that the accuracy of prediction models for the developed proposed models of H_l and C_l (GEP14 and GEP11, respectively). The parametric analysis for both GEP prediction models of H_l and C_l has confirmed the similar behavior of all input variables according to their sensitivity during the predictions. Overall, the GEP predictive models for the prediction of H_l and C_l of buildings were established after the prediction behavior of models was compared to the actual physical behavior of buildings by taking these building design parameters for construction into account.

Finally, the GEP predictive models were used to find the different



![](img/cbe16d47944e150c1a3a49032cf88148_15_0.png)

图15. 建筑物供暖和制冷负荷两种预测模型的敏感性分析。

表9和表10中所示建筑物的H1和C1水平。

# 4. 结论

本研究通过开发建筑设计参数的预测模型来估算12种不同立方体形住宅模型建筑的供暖和制冷负荷，对基因表达编程（GEP）进行了创新应用。相对紧凑度（Rc）、表面积（As）、墙面积（Aw）、屋顶面积（Ar）、整体建筑高度（Ho）、建筑朝向（BO）、窗面积（Ag）和窗面积分布（Dg）作为输入变量。建筑物的供暖和制冷负荷是使用GEP开发预测模型的目标变量。GEP模型通过开发包含768次测试结果的预测模型来开发，这些测试测量了供暖和制冷能源使用的各个方面。总共使用537个数据点进行训练，其余231个用于验证。所提议建筑物的供暖和制冷负荷可以使用开发的GEP预测数学模型，基于所选建筑设计参数轻松预测。根据所呈现的结果，可以得出以下结论。

- 1. 数据分析显示输入变量和输出变量之间存在强相关性，使我们能够基于建筑物供暖和制冷负荷的可用数据库，提出基因表达编程的预测模型。
- 2. GEP模型的准确性随头大小、基因数量以及子种群的数量和大小而增加，但最初随染色体数量和文字数量的增加而减少，并随代数增加而提高。
- 3. 所提议GEP模型的性能通过统计参数进行了评估和验证，以开发更强健、更准确的建筑物供暖和制冷负荷预测模型。GEP114和GEP111被开发用于预测建筑物供暖和制冷负荷（H1和C1）。
- 4. 本研究与先前研究的比较表明，HL和CL的GEP预测模型更准确，因为它们给出了更少的MSE和RMSE值。
- 5. 建筑物H1和C1两种预测模型的敏感性分析表明，建筑高度是预测H1和C1最具影响力的建筑参数，在预测模型中的相对重要性约为50%。
- 6. 参数研究表明，作为开发预测模型的输入变量的建筑参数的性能，总体趋势与所选区域气候条件下的实际物理行为相似。

![](img/cbe16d47944e150c1a3a49032cf88148_16_0.png)

(a)

![](img/cbe16d47944e150c1a3a49032cf88148_16_1.png)

(c)

![](img/cbe16d47944e150c1a3a49032cf88148_16_2.png)

(b)

![](img/cbe16d47944e150c1a3a49032cf88148_16_3.png)

(d)

图16. 建筑物供暖和制冷负荷预测模型的参数分析。

![](img/cbe16d47944e150c1a3a49032cf88148_17_0.png)

![](img/cbe16d47944e150c1a3a49032cf88148_17_1.png)

![](img/cbe16d47944e150c1a3a49032cf88148_17_2.png)

![](img/cbe16d47944e150c1a3a49032cf88148_17_3.png)

图16.（续）。

### 表9
开发的GEP预测模型的供暖负荷评估。

| 预测能耗 | 相对紧凑度 | 表面积 | 墙面积 | 屋顶面积 | 整体高度 | 窗朝向 | 窗面积 | 窗面积分布 | 供暖负荷 |
|---|---|---|---|---|---|---|---|---|---|
| 缩写 | - | Rc | As | Aw | Ar | Ho | Go | Ag | Dg | HL (kWh/m³) |
| 最小值 | 0.74 | 686 | 245 | 220.5 | 3.5 | 2 | 0 | 0 | 9.52 |
| 最大值 | 0.76 | 661.5 | 416.5 | 122.5 | 7 | 3 | 0.4 | 5 | 43.01 |

### 表10
开发的GEP预测模型的制冷负荷评估。

| 预测能耗 | 相对紧凑度 | 表面积 | 墙面积 | 屋顶面积 | 整体高度 | 窗朝向 | 窗面积 | 窗面积分布 | 制冷负荷 |
|---|---|---|---|---|---|---|---|---|---|
| 缩写 | - | Rc | As | Aw | Ar | Ho | Go | Ag | Dg | CL (kWh/m³) |
| 最小值 | 0.74 | 686 | 245 | 220.5 | 3.5 | 4 | 0 | 0 | 13.47 |
| 最大值 | 0.76 | 661.5 | 416.5 | 122.5 | 7 | 2 | 0.4 | 1 | 40.05 |

# 资助

作者向沙特阿拉伯教育部研究与创新副部门表示感谢，感谢其通过项目编号222302资助这项研究工作。

# CRediT作者贡献声明

Majed Alazra：方法学、概念化、可视化、验证、写作－审阅与编辑。Muhammad Faisal Rehman：方法学、概念化、可视化、验证、写作－审阅与编辑。Furqan Farooq：写作、数据整理、建模。Mujahid Ali：方法学、概念化、可视化、验证、写作－审阅与编辑。Ashraf A.A. Beshr：方法学、概念化、可视化、验证、写作－审阅与编辑。Ahmed. M. Yosri：方法学、概念化、可视化、验证、写作－审阅与编辑。S.B. A. El-Sayed：写作、数据整理、建模。

# 利益冲突声明

所有作者均不存在利益冲突。

# 数据可用性

文章所述研究未使用任何数据。

# 附录A. 补充数据

本文的补充数据可在线查阅，网址为 https://doi.org/10.1016/j.engappai.2023.106958。

# 参考文献

- Ahmad, A.S., Hassan, M.Y., Abdullah, M.P., Rahman, H.A., Hussin, F., Abdullah, S., Saidur, R., 2014. 建筑电气能耗预测中ANN和SVM应用综述. Renew. Sustain. Energy Rev. 33, 102–109. https://doi.org/10.1016/j.rser.2014.01.069.
- Ahmad, A., Ostrowski, K.A., Malska, M., Farooq, F., Mehmood, I., Nafees, A., 2021. 用于预测高温下自密实混凝土抗压强度的监督机器学习算法比较研究. Materials (Basel) 14, 4222. https://doi.org/10.3390/ma14154222.
- Alhoiseh, F., Amin, M.N., Khan, K., Usman, M.M., Khan, M.A., Javed, M.F., Sabri, S.M.B., Murtaza, M., Oluwafemi, O., Alrasheedi, M., 2021. 自愈合混凝土裂缝宽度检测的混凝土耐久性特性预测. Case Stud. Constr. Mater. 17, e01610 https://doi.org/10.1016/j.cscm.2022.e01610.
- Antunes, A.C., Cunha, V., Gomes, M.G., Correia, K.F., 包含矿渣和再生骨料混凝土的人工神经网络（ANN）耐久性性能. Constr. Build. Mater. 325 https://doi.org/10.1016/j.conbuildmat.2022.126828.
- Awoyera, P.O., Adesina, I., Vitória, O., Avolos-Gabazon, Z., 2020. 使用机器学习技术估算地聚合物自密实混凝土的强度特性. J. Mater. Res. Technol. 9, 9016–9026. https://doi.org/10.1016/j.jmrt.2020.05.072.
- Azim, Y., Wang, J., Javed, M.F., Iqbal, M.F., Mahmood, Z., Wang, F., Feng, L., Qiu, 2020. 链条作用下RC框架结构压拱作用承载力预测模型. Eng. Struct. 228 https://doi.org/10.1016/j.engstruct.2020.111640.
- Brown, S.C., Greene, J.A., 2006. 智慧发展量表：将概念转化为具体. J. Coll. Student Dev. 47, 1–19. https://doi.org/10.1353/csd.2006.0002.
- Bu, D.T., Moayedi, H., Anastasiou, D., Foong, L.K., 2019. 使用两种混合智能模型预测节能建筑的供暖和制冷负荷. Appl. Sci. 9, 2478 https://doi.org/10.3390/app9122478.
- Camara, A., Feixiang, W., Xiuqi, L., 2016. 使用带有人工神经网络模型的季节性ARIMA进行能耗预测. Int. J. Bus. Manag. 11, 231. https://doi.org/10.5539/ijbm.v11n1p231.
- Carlucci, S., Causone, F., de Rosa, P., Piroli, G., 2015. 住宅建筑能效预测：一种遗传编程方法. Energy Build. 102, 67–74. https://doi.org/10.1016/j.enbuild.2015.05.013.
- Chae, Y.T., Horesh, B., Hwang, Y., Lee, Y.M., 2016. 商业建筑次小时用电量预测的人工神经网络模型. Energy Build. 111, 184–194. https://doi.org/10.1016/j.enbuild.2015.11.045.
- Chou, J.S., Bui, D.K., 2014. 使用人工智能对节能建筑的供暖和制冷负荷进行建模. Energy Build. 82, 437–446. https://doi.org/10.1016/j.enbuild.2014.07.036.
- Chou, J.S., Tsai, C.F., 2012. 使用遗传算法和最小平方支持向量回归相结合的优化方法分析混凝土抗压强度. Constr. Build. Mater. 24, 52–60. https://doi.org/10.1016/j.conbuildmat.2012.02.021.
- Edjabou, M.E., Martin-Fernandez, J.A., Scheutz, C., Astrup, T.F., 2017. 固体废物组成数据的统计分析：算术平均值、标准差和方差分析. Waste Manag. 69, 13–23. https://doi.org/10.1016/j.wasman.2017.08.036.
- Ehsani, M., Moghadam Nejad, F., Hajipour, P., 2022. 使用机器学习方法和随机森林方法开发VRF空调系统的优化故障检测和诊断模型. Int. J. Refrig. Eng. https://doi.org/10.1016/j.ijrefrig.2022.10.002.
- El-Attar, S., 1998. 能量交换分析. D.
- Ashrafi, T., Ghorbani, H., 2015. 使用基因表达编程（GEP）和多元自适应回归样条（MARS）估算太阳能电池转换效率. J. Hydrol. 529, 1590–1600. https://doi.org/10.1016/j.jhydrol.2015.08.025.
- Farooq, F., 2022. 来自工业废弃物的可持续高性能混凝土预测建模：使用集成学习者对模型进行比较和优化. J. Clean. Prod. 292, 126032.
- Farooq, F., Czarnecki, S., Niewiadomski, P., Al-Aam, A., Alabduljabbar, H., Ostrowski, K. A., Silva-Woznicki, K., Nowotarski, T., Malaszewski, S., 2021b. 掺合高岭土的自密实混凝土抗压强度预测比较研究. J. Build. Eng. 43, 103149. https://doi.org/10.1016/j.jobe.2021.103149.
- Feng, D.C., Liu, Z.T., Wang, X.D., Zhang, Z.M., Sze, X.X., 2020. 基于机器学习方法的爆炸荷载下高层建筑失效柱. J. Build. Eng. 29 https://doi.org/10.1016/j.jobe.2019.101216.
- Ferreira, C., 2001. 基因表达编程：一种用于解决问题的新自适应算法. Complex Syst. 13, 87–129. https://doi.org/10.2500/1076-2787-2001-13-1-87.
- Fumo, N., 2014. 建筑能耗估算基础综述. Renew. Sustain. Energy Rev. 31, 53–60. https://doi.org/10.1016/j.rser.2013.11.040.
- Fumo, N., Rafe Biswas, M.A., 2015. 住宅能耗预测的回归分析. Renew. Sustain. Energy Rev. 47, 332–343. https://doi.org/10.1016/j.rser.2015.03.017.
- Fumo, N., Torres, M.J., Broomfield, K., 2021. 住宅建筑能耗模型计算的多元回归方法. J. Build. Eng. 43, 102874 https://doi.org/10.1016/j.jobe.2021.102874.
- Gandhmi, A.H., Roke, D.A., 2015. 人工神经网络和遗传编程作为预测工具的评估. Adv. Eng. Software 88, 63–72. https://doi.org/10.1016/j.advengsoft.2015.06.009.
- Ghamasi, A., Alavi, A.E., Gandomi, A.H., Hasanebad, S., 2023. 使用多层感知算法、抗压强度和k近邻回归预测使用粒化高炉矿渣和粉煤灰的混凝土抗压强度. Asian J. Civ. Eng. 24, 697–707.
- Geer, S., Gheshlaghi, S.N., Pal, M., 2022. 使用支持向量机和M5模型树对沥青混凝土混合料抗拉强度比进行建模. Int. J. Pavement Eng. 23, 1254–1264. https://doi.org/10.1080/10298436.2020.1812415.
- Golafshani, E.M., Behnood, A., Arabzadeh, M., 2020. 使用与灰狼优化器混合的人工神经网络和ANFIS预测普通和高性能混凝土的抗压强度. Constr. Build. Mater. 232 https://doi.org/10.1016/j.conbuildmat.2019.117666.
- Golbraikh, A., Tropsha, A., 2002. 警惕q2！ In: J. Mol. Graph. Model. Elsevier, pp. 269–276. https://doi.org/10.1016/S1093-3263(02)00123-1.
- Govil, P., Singh, R.P., 2020. 混凝土抗压强度预测.
- Yan, D., 2022. 建筑能源信息综述：趋势、终端用途、燃料和驱动因素. Energy Rep. 8, 626–637. https://doi.org/10.1016/j.egyr.2021.11.280.
- Iram, H., Ibrahim, M.A., Alshboul, S., Razaq, A., Ajmal, I., 2022. 使用机器学习技术的最新混凝土抗压强度预测模型：包含数据和粒化高炉矿渣材料的综述. Constr. Build. Mater. 325, 126525 https://doi.org/10.1016/j.conbuildmat.2022.126525.
- Jafari, M., Marzban, A., 2021. 极端热浪事件期间城市规模住宅建筑存量的地震风险评估：使用遗传算法-神经模糊网络匹配. Clean Technol. Environ. Policy 24, 2081–2098.
- Javed, M.F., Amin, M.N., Shah, M.I., Khan, K., Iftikhar, B., Farooq, F., Adam, F., Alouesy, R., Alabduljabbar, H., 2020a. 基因表达编程和回归技术在预测甘蔗灰基混凝土抗压强度中的应用. J. Build. Eng. 26, 787. https://doi.org/10.1016/j.jobe.2019.101390.
- Javed, M.F., Farooq, F., Rehman, S.A., Akbar, A., Khan, M.A., Adam, F., Alouesy, R., Javed, M.Y., Farooq, U., Rehman, S.K.U., Khalil, S., Rehman, M.U., Rehman, S.K.U., Rehman, S.K.U., Rehman, S.K.U., Ur Rehman, S.K.U., 2020b. 使用与进化方法混合的人工神经网络和ANFIS混凝土抗压强度新预测模型. Crystals 10, 1–33. https://doi.org/10.3390/cryst10070541.
- Jiang, F., Ma, J., Li, Z., Ding, Y., 2022. 使用半监督深度学习模型预测城市建筑能源使用强度. Energy 249. https://doi.org/10.1016/j.energy.2021.123631.





- Jiao, H, Wong, Y, Li, L, Arif, M, Farooq, F, Alaskar, A. 2023. 一种利用碳纳米管作为纳米材料预测混凝土抗压强度的新方法. Mater. Today Commun. 106335 https://doi.org/10.1016/j.mtcomm.2023.106335.

- Kamaruzzaman, S.N., Pitt, M., Fauzi, M.F.A. 面向高效住宅建筑设计的基于偏最小二乘法的供暖和制冷负荷. J. Build. Eng. 48, 467-475. https://doi.org/10.1016/j.jobe.2018.104.016.

- Khan, M.A., Alqahtani, A.S., Alam, M.M., Adam, F., Alyousef, R. 2021. 基于基因表达编程和随机森林的粉煤灰基地聚合物混凝土抗压强度. Adv. Civ. Eng. 2021 https://doi.org/10.1155/2021/6618407.

- Khan, M.A., Wani, M., Amin, M.N., Adam, F., Ahmad, A., Al-Rashed, A.A. 2022. 再生骨料混凝土抗压强度预测的基于机器学习的预测模型比较. Materials (Basel) 15. https://doi.org/10.3390/ma15051487.

- Kolar, D., Lipušić, D., Pajak, M., Gudlin, M. 2021. 基于带有贝叶斯优化自动超参数调优的卷积神经网络的旋转机器智能故障诊断. Sensors 21, 2411. https://doi.org/10.3390/s21072411.

- Kumar, S., Pal, S.K., Singh, R.P. 2018. 一种基于极端学习机的新方法，用于通过设计和结构参数预测供暖和制冷负荷. Energy Build. 176, 226-236. https://doi.org/10.1016/j.enbuild.2018.06.056.

- Kursuncu, B., Gençel, O., Bayraktar, O.Y., Shi, J., Nematzadeh, M., Kaplan, G. 2022. 使用混合遗传算法和人工神经网络优化混凝土抗压强度预测. Construct. Build. Mater. 337 https://doi.org/10.1016/j.conbuildmat.2022.127575.

- Li, X., Chen, X., Jiwong, A.P., Hu, J. 2022a. 基于超声脉冲速度和机器模型以及声发射层次聚类分析的水工混凝土损伤评估. Struct. Control Health Monit. 29 https://doi.org/10.1002/stc.2904.

- Li, Y., Zhang, W., Wei, T. 2022b. 通过随机森林算法预测玄武岩纤维增强混凝土抗压强度. Mater. Today Commun. 30 https://doi.org/10.1016/j.mtcomm.2022.103117.

- Li, L., Li, Y., Li, Y., Li, Y., Li, Y. 2022c. ... 基于贝叶斯优化的混凝土蠕变分数阶导数模型. Mater. Struct. Constr. 55 https://doi.org/10.1617/s11527-022-02054-z.

- Li, P., Ali Khan, M., Ahmed, M.G., Hasan Awan, H., Zafar, A., Painuly, J., Jiaz, M., Farooq, U. 2022. 使用掺入改性轮胎橡胶混凝土的混凝土导热系数预测：基于机器学习的新颖预测模型. Chem. Phys. Lett. 793, 139478 https://doi.org/10.1016/j.cplett.2022.139478.

- Lisanisa, L., Wulandari, A., Purnama, H. 2022. 使用集成机器学习模型预测混凝土蠕变行为的住宅建筑供暖和制冷负荷. Cem. Concr. Compos. 125, 104295 https://doi.org/10.1016/j.cemconcomp.2021.104295.

- Liu, Y., Zhang, X., Zhang, Y., Zhang, Y., Zhang, Y. 2022. ... 中国的研究. J. Clean. Prod. 272 https://doi.org/10.1016/j.jclepro.2020.122542.

- Mada, T., 2018. 技术说明：如何可靠比较机器学习算法的性能？ Artif. Intell. Rev. 52, 2871-4 https://doi.org/10.1007/s10462-017-9614-6. 2023年6月6日.

- Mangalathu, S., Jeon, J.S., 2018. 使用有限机器学习技术的钢筋混凝土构件失效模式分类和剪切强度预测. Struct. Eng. 160, 98-94 https://doi.org/10.1061/(ASCE)ST.1943-541X.0001908.

- Mangalathu, S., Burges, A., Jeon, J.S., 2023. 使用集成学习者对可持续建筑施工中再生骨料混凝土氯离子迁移进行建模. J. Clean. Prod. 407, 136696 https://doi.org/10.1016/j.jclepro.2023.136696.

- Mosallavi, A., Mosallavi, A., Rahnamay, R.K., Ghazvinsadeh Moussavinajad, S.H., Bristow, J., Aramvar, V., Karakuzoan, M. 2023. 使用机器学习和深度学习方法的混凝土性能预测模型：综述. J. Build. Eng. 70 https://doi.org/10.1016/j.jobe.2022.106470.

- Nafise, A., Javed, M.F., Khan, S., Nair, K., Farooq, F., Alam, M., Mustafa, M., Yatim, N. 2021. 使用机器学习算法对硅灰基绿色混凝土力学性能进行预测建模. AIP Conf. Proc. 2353 https://doi.org/10.1063/5.0075131.

- Nafise, A., Khan, S., Javed, M.F., Alrowais, R., Mohan, A.M., Mohamed, A., Yatim, N. 2022. 使用机器学习算法预测含聚丙烯纤维塑料混凝土的力学性能. Polymers (Basel) 14, 1583. https://doi.org/10.3390/polym14081583.

- Nazir, K., Memon, S.A., Suryabanshi, A., Ahmad, A. 2023. 热带稀树草原气候区住宅建筑能耗预测：使用机器学习算法. J. Build. Eng. 68 https://doi.org/10.1016/j.jobe.2023.106115.

- Olio-Ayala, P., Llopis-Roca, F., Llorens-Cases, J., López-González, L.M. 2023. 南欧国家建筑能效指令实施：综述. Energy Build. 281 https://doi.org/10.1016/j.enbuild.2022.112751.

- Oluwagbemi, O., Oluwagbemi, O. 2012. 寒冷气候中有人居住住宅建筑能源使用的建模与仿真. Appl. Energy 91, 432-438 https://doi.org/10.1016/j.apenergy.2011.10.002.

- Oluwagbemi, O., Akinlabi, S., Shukla, P., Mufudzi, F., Ajayi, S. 2022. 使用深度学习和其他机器学习技术对住宅建筑建筑能耗进行预测. J. Build. Eng. 45 https://doi.org/10.1016/j.jobe.2021.103406.

- Pan, Y., Zhu, M., Li, Y., Yang, L., Ying, Y., Yin, R., Ying, Y., Jin, X., Wang, Z., Feng, F., Huang, S., Hou, D., Xu, L., Yin, R., Yuan, X. 2023. 建筑能源模拟及其在建筑性能优化中的应用：方法、工具和潜在进展综述. Adv. Appl. Energy 10 https://doi.org/10.1016/j.adapen.2023.100135.

- Pardoe, Y., Stone, A., Bunn, R., 2022. 带有超参数自动调优的热舒适度预测和评定的机器学习. Soft Comput. 25, 14155-14170. https://doi.org/10.1007/s00500-021-06222-2.

- Pardalos, P.M., Romeijn, H.E., 2002. 全球优化手册，第2卷. Michel, V., Therton, B., Gridel, O., Blondel, M., Prettenhofer, P., Weiss, R., Dubourg, V., Vanderplas, J., Passos, A., Cournapeau, D., Brucher, M., Perrot, M., Duchesnay, E. 2011. Scikit-learn：Python中的机器学习. J. Mach. Learn. Res. 12, 2825-2830. https://scikit-learn.org/...

- Prajapatsukarn, S.A., Louadi, A.R., Muthanna, S., Pandit, H., Ali, S., Alrasooli, A., Elamvazuthi, I., Perumal, T., Nallagownden, P., Abdul Aziz, N.A. 2022. 使用基于机器学习的回归技术对自密实混凝土强度进行预测和分析. Adv. Eng. Software 173. https://doi.org/10.1016/j.advengsoft.2022.103230.

- Rizvan, S.S., Jayakumar, K. 2022. 使用随机森林、ANN和LSSO的再生骨料混凝土强度预测模型. J. Build. Pathol. Rehabil. 7 https://doi.org/10.1007/s41062-021-00145-0.

- Robinson, S., Malik, A.K., Singh, G., Singh, D., Yadav, M.K., Birlak, I., Acee, M., El-Awady, O., El-Gohary, N., Mahfouz, T., Gauri, M., Jos, S.K., Kandil, A.A. 2014. 土木工程重大挑战：数据感知、信息共享和知识发现的机会. https://doi.org/10.1061/9780784413945.143.

- Roy, S.S., Samui, P., Nagode, J., Jain, H., ShivakumaranKishore, V., Mohammadzadeh, R. 2020. 使用机器学习的城市热岛知识发现. https://doi.org/10.1007/978-3-030-21317-7.

- Sajjad, M., Khan, S.U., Khan, N., Haq, I.U., Ullah, A., Lee, M.Y., Baik, S.W. 2020. 通过多输出模型预测住宅建筑供暖和制冷负荷. Sensors (Switzerland) 20, 1-19. https://doi.org/10.3390/s20226419.

- Shah, S.A.R., Azam, M., Eldin, H.M.S., Barakat, O., Anwar, M.K., Bashir, Y. 2022a. 使用机器学习方法预测混凝土抗压强度：综述。使用机器学习技术的建筑材料案例研究：高级决策方法的应用. Buildings 12, https://doi.org/10.3390/buildings12070914.

- Shah, M.I., Javed, M.F., Alam, F., Aldababsh, H. 2022b. 含铜渣混凝土抗压强度预测的机器学习建模. Constr. Build. Mater. 314, 125534. https://doi.org/10.1016/j.conbuildmat.2021.125534.

- Sharma, S., Choudhary, M., Bergar, M., Ghamat, S. 2020. 使用GEP方法预测环保型GGBS基地聚合物混凝土抗压强度. J. Build. Eng. 31, 101326 https://doi.org/10.1016/j.jobe.2020.101326.

- Sharma, S., Choudhary, M., Bergar, M., Ghamat, S. 2020. ... 标准差、SNR、偏度和峰度。在：土木工程讲义。Springer，第59-70页. https://doi.org/10.1007/978-981-15-8181-2_5.

- Shrestha, N., 2020. 回归分析中多重共线性的检测. Am. J. Appl. Math. 8, 39-42 https://doi.org/10.11648/j.ajam.20200802.12.

- Song, H., Ahmad, A., Farooq, F., Ostrowski, K.A., Madzik, T., Garczynski, S., Aslam, F. 2021. 使用机器学习算法预测掺粉煤灰混凝土的抗压强度. Build. Mater. 308, 125021 https://doi.org/10.1016/j.conbuildmat.2021.125021.

- Subramanian, M., Shanmugavelu, N., Nandhini, P.S. 2022. 关于使用玉米叶声音病害识别对帕金森病早期检测进行深度学习模型微调的研究. Neural Comput. Appl. 34, 13951-13968.

- Tan, W.V.W., Butera, F., Le, K.N.S., Li, C.F.P., Evangelisti, A.C.J. 2022. 建筑能耗预测模型. Mater. 244 https://doi.org/10.1016/j.matdes.2022.112668.

- Tesfamariam, S., Cattaneo, S. 2022. 使用统计机器学习工具对住宅建筑能源性能进行定量估计. Energy Build. 49, 560-567. https://doi.org/10.1016/j.enbuild.2012.03.003.

- Tesfamariam, S., Cattaneo, S. 2022. ... 使用统计机器学习工具对住宅建筑能源性能进行预测. Energy Build. 49, 560-567. https://doi.org/10.1016/j.enbuild.2012.03.003.

- Ullah, H.S., Khushnood, R.A., Farooq, F., Ahmad, J., Vatin, N.I., Etaati, D.Y.Z. 2022a. 使用机器学习技术对建筑能耗进行预测：单个和集成机器学习方法. Materials (Basel) 15, 3166. https://doi.org/10.3390/ma15093166.

- Ullah, H.S., Khushnood, R.A., Farooq, F., Ahmad, J., Vatin, N.I., Etaati, D.Y.Z., Etaati, Z., Ali, M., Ullah, H.S., Khushnood, R.A., Farooq, F., Ahmad, J., Vatin, N.I., Etaati, D.Y.Z., Etaati, Z., Ali, M. 2022b. 使用机器学习技术预测可持续泡沫混凝土抗压强度. Materials (Basel) 15, 3166. https://doi.org/10.3390/ma15093166.

- Ullah, H.S., Khushnood, R.A., Ahmad, J., Farooq, F. 2022c. 使用机器学习算法对建筑能耗进行预测建模：综述. J. Build. Eng. 56, 104746. https://doi.org/10.1016/j.jobe.2022.104746.

- Verma, M., Upreti, K., Khan, M.R., Alam, M.S., Ghosh, S., Singh, P. 2023. 使用机器学习算法预测混凝土抗压强度。算法。Springer，第170-179页. https://doi.org/10.1007/978-3-031-25088-9_14.

- Wan, K.K.W., Li, D.H.W., Lam, J.C. 2011. 不同气候下建筑供暖和制冷负荷及能耗的未来趋势. Build. Environ. 46, 223-234. https://doi.org/10.1016/j.buildenv.2010.07.016.





- Wang, P., Lu, L., Li, Q., 2019. 基于多准则的住宅建筑小时供暖能耗预测算法综合研究. Sustain. Cities Soc. 49 https://doi.org/10.1016/j.scs.2019.101623.

- Wang, S., Xu, B., Zhu, Z., Li, J., Lu, J., 2022. 基于改进粒子群优化算法的混凝土重力坝可靠性分析. Appl. Sci. 12 https://doi.org/10.3390/app12213215.

- Xu, X., Wang, W., Hong, T., Chen, J., 2019. 将机器学习与建筑能源模拟相结合：方法与应用综述. Energy Build. 186, 90–97. https://doi.org/10.1016/j.enbuild.2019.01.002.

- Xu, Y., Li, F., Asgar, A., 2022. 基于多层感知神经网络和萤火虫优化算法的住宅建筑供暖和制冷负荷预测与优化. Energy 240. https://doi.org/10.1016/j.energy.2021.122692.

- Yang, J., Jang, P., Nassir, R.U.D., Sahabi, S.A., Sulaiman, M., Daifulla, A.F., 2023. 陶瓷废粉混凝土力学性能实验研究——一种迈向可持续建筑的方法. J. Mater. Res. Technol. 23, 3676–3696. https://doi.org/10.1016/j.jmrt.2023.02.024.

- Yu, Z., Haghighat, F., Fung, B.C.M., Yoshino, H., 2010. 建筑能源需求建模的决策树方法. Energy Build. 42, 1637–1646. https://doi.org/10.1016/j.enbuild.2010.04.006.

- Zheng, W., Zaman, A., Farooq, F., Althoey, F., Alakhras, A., Alkharas, A., 2022a. 基于废弃材料的混凝土抗压强度可持续预测：单个算法优化集成方法. Mater. Today Commun. 35 https://doi.org/10.1016/j.mtcomm.2023.105901.

- Zheng, W., Zaman, A., Farooq, F., Althoey, F., Alakhras, A., Alkharas, A., 2022b. 利用废弃成分的混凝土可持续预测模型：带优化集成方法的单个算法. Mater. Today Commun. 35, 105901 https://doi.org/10.1016/j.mtcomm.2023.105901.

- Zhou, J., 2020. 采用人工蜂群和粒子群技术优化神经网络以预测住宅建筑供暖和制冷负荷. J. Clean. Prod. 254 https://doi.org/10.1016/j.jclepro.2020.120080.

- Zhou, X., Lin, W., Kumar, R., Cui, P., Ma, Z., 2022. 基于长短期记忆模型和强化学习的数据驱动建筑电耗预测策略. Appl. Energy. 306. https://doi.org/10.1016/j.apenergy.2021.118078.

