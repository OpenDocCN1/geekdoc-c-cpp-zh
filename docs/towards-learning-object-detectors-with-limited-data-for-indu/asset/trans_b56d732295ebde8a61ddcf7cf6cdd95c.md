

- CPU 中央处理器
- CV 计算机视觉
- DA 域自适应
- DeFRCN 解耦 Faster R-CNN
- DFKD 无数据知识蒸馏
- DG 域泛化
- DL 深度学习
- DR 域随机化
- EWC 弹性权重巩固
- FCNN 全连接神经网络
- FIM 费舍信息矩阵
- FLOPS 每秒浮点运算次数
- FN 假阴性
- FP 假阳性
- FPN 特征金字塔网络
- FSL 少样本学习
- FSOD 少样本目标检测
- FSRN 少样本 RetinaNet

- GAP 全局平均池化

- GDL 梯度解耦层

- G-FSOD 广义少样本目标检测

- GN 组归一化

- GP 高斯原型

- GPU 图形处理器

- IN 实例归一化

- IoU 交并比

- KD 知识蒸馏

- KL 库尔贝克-莱布勒

- LLM 大语言模型

- LN 层归一化

- MAE 平均绝对误差

- mAP 平均精度均值

- mAR 平均召回率均值

- MAS 感知内存的突触

- MDTS 混合域训练策略

- mEWC 平均弹性权重巩固

- MHSA 多头自注意力
- MI 模型反演
- ML 机器学习
- MLP 多层感知机
- MPSR 多尺度正样本优化
- MS-COCO 微软通用对象上下文
- MSDA 多尺度数据增强
- MSE 均方误差
- MSF 多尺度融合
- MWST 多方式支持训练
- nAP 新类平均精度
- nAR 新类平均召回率
- NIFF 神经实例特征伪造
- NLP 自然语言处理
- NMS 非极大值抑制
- NN 神经网络
- OD 目标检测
- OHEM 在线困难样本挖掘

| 缩略语 | 定义 |
|---|---|
| PASCAL-VOC | PASCAL 视觉对象类 |
| PReLU | 参数化整流线性单元 |
| PT | 精度可迁移性 |
| QP | 二次规划 |
| R-CNN | 区域卷积神经网络 |
| ReLU | 整流线性单元 |
| ResNet | 残差神经网络 |
| RF | 感受野 |
| RGB | 红-绿-蓝 |
| RoI | 感兴趣区域 |
| RPN | 区域建议网络 |
| RT | 召回率可迁移性 |
| SE | 压缩与激励 |
| SGD | 随机梯度下降 |
| SS | 选择性搜索 |
| SVM | 支持向量机 |
| TN | 真阴性 |

- TP 真阳性
- TPU 张量处理器
- TSNE t分布随机邻域嵌入
- UDA 无监督域自适应
- UPPR 基于不确定性的渐进式建议优化
- ViT 视觉变换器
- ViTD 视觉变换器检测器
- YOLO 只看一次
- ZDA 零样本域自适应
- ZDA-FSOD 零样本域自适应 FSOD

## A 推导

### A.1 CFA 的解析证明

在本节中，我们对所提 CFA 方法的更新规则进行数学推导。我们将目标函数制定如下：

```
minimize\(_{\tilde{g}_n, \tilde{g}_b} \frac{1}{2} ||g_n - \tilde{g}_n||_2^2 + \frac{1}{2} ||g_b - \tilde{g}_b||_2^2\)
subject to \(\tilde{g}_n^T g_n \ge 0,\)
\(\tilde{g}_b^T g_n \ge 0,\)
(A.1)
```

其中，\(g_n\) 和 \(g_b\) 分别表示新任务和基础任务的所提梯度更新；\(\tilde{g}_n\) 和 \(\tilde{g}_b\) 分别表示新任务和基础任务的投影梯度更新。若两个约束均满足，则更新规则为 \(g_n\) 和 \(g_b\) 的平均值。否则，我们使用拉格朗日乘数法求解约束优化问题。

首先，我们将问题重新制定为标准形式如下：

```
minimize\(_{z_n, z_b} \frac{1}{2} z_n^T z_n - g_n^T z_n + \frac{1}{2} z_b^T z_b - \tilde{g}_b^T z_b\)
subject to \(-z_n^T g_n \le 0,\)
\(-z_b^T g_n \le 0,\)
(A.2)
```

其中，\(\tilde{g}_n\) 和 \(\tilde{g}_b\) 分别记为 \(z_b\) 和 \(z_n\)。我们忽略常数项 \(g_n^T g_n\) 和 \(\tilde{g}_b^T g_b\)。此外，不等式约束的符号发生了变化。然后，拉格朗日函数可制定为：

```
$$
\mathcal{L}(\mathbf{z}_n, \mathbf{z}_b, \alpha_1, \alpha_2) = \frac{1}{2}\mathbf{z}_n^\top \mathbf{z}_n - \mathbf{g}_n^\top \mathbf{z}_n - \alpha_1 \mathbf{z}_n^\top \mathbf{g}_b \\
+ \frac{1}{2}\mathbf{z}_b^\top \mathbf{z}_b - \mathbf{g}_b^\top \mathbf{z}_b - \alpha_2 \mathbf{z}_b^\top \mathbf{g}_n,
$$
(A.3)
```

其中，\(\alpha_1\) 和 \(\alpha_2\) 为对偶变量。为求原始变量 \(\mathbf{z}_n^*\) 和 \(\mathbf{z}_b^*\) 的解，我们需要通过求解对偶问题的解来找到原始问题的下界解：

```
$$
\theta_D(\alpha_1, \alpha_2) = \min_{\mathbf{z}_n, \mathbf{z}_b} \mathcal{L}(\mathbf{z}_n, \mathbf{z}_b, \alpha_1, \alpha_2).
$$
(A.4)
```

我们通过最小化拉格朗日函数 \(\mathcal{L}(\mathbf{z}_n, \mathbf{z}_b, \alpha_1, \alpha_2)\)，分别将 \(\mathbf{z}_n^*\) 和 \(\mathbf{z}_b^*\) 求为对偶变量 \(\alpha_1\) 和 \(\alpha_2\) 的函数。这通过令其对 \(\mathbf{z}_n\) 和 \(\mathbf{z}_b\) 的导数为零来实现，

```
$$
\nabla_{\mathbf{z}_n} \mathcal{L}(\mathbf{z}_n, \mathbf{z}_b, \alpha_1, \alpha_2) = 0, \\
\mathbf{z}_n^* = \mathbf{g}_n + \alpha_1 \mathbf{g}_b,
$$
(A.5)
```

```
$$
\nabla_{\mathbf{z}_b} \mathcal{L}(\mathbf{z}_n, \mathbf{z}_b, \alpha_1, \alpha_2) = 0, \\
\mathbf{z}_b^* = \mathbf{g}_b + \alpha_2 \mathbf{g}_n.
$$
(A.6)
```

接下来，我们可以通过求解对偶问题来找到原始变量的解。我们将公式 (A.5) 和公式 (A.6) 代入公式 (A.4)。现在，对偶问题可改写为：

```
\theta_D(\alpha_1, \alpha_2) = \frac{1}{2}(\mathbf{g}_n^\top \mathbf{g}_n + 2\alpha_1 \mathbf{g}_n^\top \mathbf{g}_b + \alpha_1^2 \mathbf{g}_b^\top \mathbf{g}_b)
- \mathbf{g}_n^\top \mathbf{g}_n - 2\alpha_1 \mathbf{g}_n^\top \mathbf{g}_b - \alpha_1^2 \mathbf{g}_b^\top \mathbf{g}_b
+ \frac{1}{2}(\mathbf{g}_b^\top \mathbf{g}_b + 2\alpha_2 \mathbf{g}_b^\top \mathbf{g}_n + \alpha_2^2 \mathbf{g}_n^\top \mathbf{g}_n)
- \mathbf{g}_b^\top \mathbf{g}_b - 2\alpha_2 \mathbf{g}_b^\top \mathbf{g}_n - \alpha_2^2 \mathbf{g}_n^\top \mathbf{g}_n
= -\frac{1}{2}\mathbf{g}_n^\top \mathbf{g}_n - \alpha_1 \mathbf{g}_n^\top \mathbf{g}_b - \frac{1}{2}\alpha_1^2 \mathbf{g}_b^\top \mathbf{g}_b
- \frac{1}{2}\mathbf{g}_b^\top \mathbf{g}_b - \alpha_2 \mathbf{g}_b^\top \mathbf{g}_n - \frac{1}{2}\alpha_2^2 \mathbf{g}_n^\top \mathbf{g}_n.
```

接下来，我们求得对偶问题的解 \(\alpha_1^*\) 和 \(\alpha_2^*\) 如下：

```
\nabla_{\alpha_1} \theta_D(\alpha_1, \alpha_2) = 0,
\alpha_1^* = - \frac{\mathbf{g}_b^\top \mathbf{g}_b}{\mathbf{g}_b^\top \mathbf{g}_b}, \quad (A.7)
```

```
\nabla_{\alpha_2} \theta_D(\alpha_1, \alpha_2) = 0,
\alpha_2^* = - \frac{\mathbf{g}_b^\top \mathbf{g}_n}{\mathbf{g}_n^\top \mathbf{g}_n}, \quad (A.8)
```

给定对偶问题的解，我们可以通过分别将对偶解 \(\alpha_1^*\) 公式 (A.7) 和 \(\alpha_2^*\) 公式 (A.8) 代入公式 (A.5) 和公式 (A.6)，求得 \(\bar{g}_n\) 和 \(\tilde{g}_b\) 的闭式解。

```
z_n^* = \mathbf{g}_n - \frac{\mathbf{g}_b^\top \mathbf{g}_b}{\mathbf{g}_b^\top \mathbf{g}_b} \mathbf{g}_b = \bar{g}_n, \quad (A.9)
```

```
z_b^* = \mathbf{g}_b - \frac{\mathbf{g}_b^\top \mathbf{g}_n}{\mathbf{g}_n^\top \mathbf{g}_n} \mathbf{g}_n = \tilde{g}_b, \quad (A.10)
```

求得闭式解后，可实现单一更新规则为：

\(\tilde{\boldsymbol{g}} = \frac{\tilde{\boldsymbol{g}}_n + \tilde{\boldsymbol{g}}_b}{2}.\) (A.11)

## B 针对 FSOD 的域泛化

在前面章节中，所讨论的 FSOD 和 G-FSOD 方法均基于数据来自同一源域（即数据属于同一分布）这一假设。然而，在实际场景中，模型常被部署在多样化的运行条件下，此时测试时域与训练域不同，表现为分布偏移。例如，假设某检测模型在生产线上特定传感器采集的图像上训练，随后部署到另一具有不同传感器、光照条件、背景或姿态的生产线上，那么该检测模型很可能因产生的域偏移而失效。尽管如此，为每个新任务和域收集和标注数据集成本高昂且耗时，且获取足够训练数据并不总是可行。

域泛化（Domain Generalization, DG）[Zho22] 是迁移学习的一个子学科，它使模型能够获得泛化表示，从而处理多个域之间的变化。与 DA [Wan18] 不同，DA 侧重于将模型从特定源域适应到目标域，DG 旨在开发无需域特定训练即可在众多未见域上表现良好的模型。

DG 的重要性源于多个因素 [Zho22]：

- 与依赖每个潜在目标域的标注数据不同，DG 使模型能够利用从多样化源域获得的知识。因此，这降低了数据获取的成本和时间，并使各种模型能够应用于获取标注数据具有挑战性的领域，例如工业机器人。

