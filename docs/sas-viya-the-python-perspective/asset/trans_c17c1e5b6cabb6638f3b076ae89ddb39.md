
用于构建预测模型的决策树。

下图展示了一个简单的决策树模型，该模型基于在城市公园收集的关于人们是否购买冰淇淋的数据。响应变量是二进制的：1 表示购买了冰淇淋的人，0 表示未购买冰淇淋的人。本示例中有三个预测变量：Sunny and Hot?、Have Extra Money? 和 Crave Ice Cream?。在本示例中，所有这些预测变量均为二进制，取值为 YES 和 NO。在本示例中，在晴热天气且有额外资金的人购买冰淇淋的概率为 80%。

![](img/69849ce92238e837aae657650debea64_327_0.png)

针对分类变量的典型决策树模型包含三个步骤：

- 1. 基于拆分准则和训练数据，尽可能深入地构建决策树。
- 2. 基于验证数据上的误差函数，修剪决策树上的某些节点。
- 3. 对每个叶子节点，使用样本频数表估计响应结果的概率。

CAS 决策树支持多种决策树拆分和修剪准则。决策树动作集包含树家族中的机器学习模型：决策树、随机森林和梯度提升。让我们先加载 decisiontree 动作集。

```
In [1]: conn.loadactionset('decisiontree')
...: conn.help(actionset='decisiontree')
NOTE: Added action set 'decisiontree'.
Out[1]:
decisionTree
```

| 名称 | 描述 |
|---|---|
| 0 dtreeTrain | 训练决策树 |
| 1 dtreeScore | 使用决策树对表进行评分 |
| 2 dtreeSplit | 拆分树节点 |
| 3 dtreePrune | 修剪决策树 |
| 4 dtreeMerge | 合并树节点 |
| 5 dtreeCode | 为决策树生成评分代码 |
| 6 forestTrain | 训练森林 |
| 7 forestScore | 使用森林对表进行评分 |
| 8 forestCode | 为森林生成评分代码 |
| 9 gbtreeTrain | 训练梯度提升树 |
| 10 gbtreeScore | 使用梯度提升树对表进行评分 |

前缀为 dtree 的动作集用于构建决策树模型。dtreeTrain 动作用于训练决策树。dtreeScore 和 dtreeCode 动作旨在使用决策树进行评分，并生成决策树模型作为输出，即 SAS DATA 步骤代码。其他前缀为 dtree 的动作用于交互式决策树修改，用户可以在其中手动拆分、修剪或合并树节点。

让我们从一个仅包含一个响应变量和一个预测变量的简单决策树模型开始。

```
In [2]: output1 = conn.CASTable('treeModel1',
replace=True)
...: tree1 = organics.DtreeTrain()
...: tree1.target = 'TargetBuy'
...: tree1.inputs = ['DemGender']
...: tree1.casout = output1
...: tree1()
...:
```

```
Out[2]:
```

```
[ModelInfo]
```

## ORGANICS 的决策树

| | 描述 | 值 |
|---|---|---|
| 0 | 树节点数 | 5.000000e+00 |
| 1 | 最大分支数 | 2.000000e+00 |
| 2 | 层级数 | 3.000000e+00 |
| 3 | 叶子数 | 3.000000e+00 |
| 4 | 分箱数 | 2.000000e+01 |
| 5 | 叶子最小大小 | 3.236840e+05 |
| 6 | 叶子最大大小 | 9.233240e+05 |
| 7 | 变量数 | 1.000000e+00 |
| 8 | 修剪置信水平 | 2.500000e-01 |
| 9 | 使用的观测数 | 1.688948e+06 |
| 10 | 错误分类率 (%) | 2.477163e+01 |

```
[OutputCasTables]
```

| | CAS 库 | 名称 | 行数 | 列数 |
|---|---|---|---|---|
| 0 | CASUSERHDFS(username) | treeModel1 | 5 | 24 |

```
0 CASTable('treeModel1', caslib='CASUS...
```

dtree train 动作训练决策树模型并将其保存到 casout 表 treemodel1。该动作还生成一个模型信息表 (ModelInfo)，其中包含训练好的决策树模型的基本描述。请注意，ModelInfo 存储在本地 Python 客户端，仅包含关于树模型的基本信息，而 treemodel1 表是存储在 CAS 服务器上的 CAS 表。让我们查看树模型输出中包含的内容：

```
In [3]: output1.columns
Out[3]:
Index(( '_Target_', '_NumTargetLevel_', '_TargetVal1_',
'_TargetVal0_', '_TargetVal1_', '_CI0_', '_CI1_',
'_NodeID',
        '_TreeLevel_', '_NodeName_', '_Parent_',
        '_ParentName_',
        '_NodeType_', '_Gain_', '_NumObs_',
        '_TargetValue_',
        '_NumChild_', '_ChildID0_', '_ChildID1_',
        '_PBranches',
        '_PBName0_', '_PBName1_', '_PBName0_',
        '_PBName1_'],
    dtype='object')
```

决策树输出为每个节点包含一行，以总结树结构和模型拟合情况。让我们先获取一些与树结构和拆分值相关的列。

```
In [4]: output1[['_TreeLevel_', '_NodeID_', '_Parent_',
'_ParentName_',
'_NodeType_', '_PBName0_',
'_PBName1_']].sort_values(('_NodeID_')).head(2
```

Out[4]:
Selected Rows from Table TREEMODEL1

_TreeLevel_ _NodeID_ _Parent_ _ParentName_ _NodeType_ \
0 0.0 0.0 -1.0 1.0
1 1.0 1.0 0.0 DemGender 1.0
2 1.0 2.0 0.0 DemGender 3.0
3 2.0 3.0 1.0 DemGender 3.0
4 2.0 4.0 1.0 DemGender 3.0

_PBName0_ _PBName1_
0
1 M U
2 F
3 U
4 M

第一列 _TreeLevel_ 标识树节点的深度，其中深度 0 表示根节点。每个节点都有一个唯一的节点 ID (_NodeID_)，该 ID 基于节点在决策树中插入的顺序。默认情况下，CAS 决策树模型将一个节点拆分为两个分支，这解释了为什么这两个节点共享相同的父节点 (_Parent_)。

_ParentName_ 列指示选择哪个预测变量来拆分其父节点，前缀为 _PBName_ 的列指定拆分规则，说明如何从父节点拆分该节点。例如，第二行和第三行说明决策树的第一次拆分将 DemGender = M/U 的观测值和 DemGender = F 的观测值拆分为 _NodeID_ 为 1 和 2 的两个节点。此表中的 _NodeType_ 列指示节点是内部节点还是终端节点（叶子）。

下图根据先前获取的输出重建了决策树结构：

![](img/69849ce92238e837aae657650debea64_331_0.png)

接下来让我们查看目标变量的分布和拆分的度量。

```
In [5]: output1[['_TreeLevel_', '_NodeID_', '_Parent_',
' _CI1_', ' _TargetVal0_', '_TargetVal1_', '_CI0_',
' _CI1_',
' _Gain',
' _NumObs_']].sort_values('_NodeID_').head(20)
Out[5]:
Selected Rows from Table TREEMODEL1
_TreeLevel_ _NodeID_ _Parent_ _TargetVal0_
_TargetVal_ \
0       0.0     0.0     -1.0    No      Bought
1       1.0     1.0     0.0     No      Bought
2       1.0     2.0     0.0     No      Bought
3       2.0     3.0     1.0     No      Bought
4       2.0     4.0     1.0     No      Bought
```

```
_CI0_   _CI1_   _Gain_  _NumObs_
0 0.752284 0.247716 0.047713 1688948.0
1 0.870955 0.129045 0.012886 765624.0
2 0.653881 0.346119 0.000000 923324.0
3 0.921578 0.078422 0.000000 323684.0
4 0.833878 0.166122 0.000000 441940.0
```

第一行返回响应变量的总体频数分布。在此示例中，购买有机食品的总体样本百分比为 24.77%。然后，决策树算法评估将整个数据切分为两个部分的所有可能方式。由于我们只有一个具有三个级别的预测变量，因此只有三种方法可以将数据切分为两个部分：

- Gender = F 与 Gender = M, U 相比
- Gender = M 与 Gender = F, U 相比
- Gender = U 与 Gender = F, M 相比

dtree train 动作评估所有这三种可能的拆分，并根据某个准则选择最佳拆分。dtree train 使用的默认准则是信息增益，即父节点的熵与子节点熵的加权平均值之间的差异。换句话说，信息增益试图找到一种拆分，以最大化父节点和子节点之间目标分布的差异。dtree train 选择的最佳拆分是 Gender = F 与 Gender = M, U 相比，信息增益为 0.0477。节点 0 的两个子节点中购买有机食品的样本百分比分别为 12.90% 和 34.61%。

树模型继续评估两个部分上的拆分，并确定它们是否可以进一步拆分。对更多拆分的持续评估正是决策树也被称为递归分区的原因。树结构使用递归分区构建，直到满足以下某个标准为止：
