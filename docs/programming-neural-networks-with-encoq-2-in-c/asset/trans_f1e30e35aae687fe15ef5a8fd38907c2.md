

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_466_0.png)

### 从模式创建

```
ElmanPattern pattern = new ElmanPattern();
Pattern.ActivationFunction = new ActivationTANH();
pattern.InputNeurons = 1;
pattern.AddHiddenLayer( 2 );
pattern.OutputNeurons = 1;
return pattern.Generate();
```

### 从零开始创建

```
ILayer input = new BasicLayer(activation, true,
inputNeurons);
ILayer hidden = new BasicLayer(activation, true,
hiddenNeurons);
ILayer output = new BasicLayer(activation, true,
outputNeurons);
ILayer context = new ContextLayer(outputNeurons);
BasicNetwork network = new BasicNetwork();
network.AddLayer( input );
network.AddLayer( hidden );
network.AddLayer( output );
output.AddNext( context, SynapseType.OneToOne );
context.AddNext(hidden);

network.Structure.FinalizeStructure();
network.Reset();
```

## 径向基函数神经网络

径向基函数神经网络包含一个基于径向基函数（RBF）的隐藏层。径向基函数是一种在中心处达到峰值，并沿每个轴向各个方向迅速衰减的函数。RBF 最常见的示例之一是高斯函数。隐藏层由一个或多个 RBF 组成。这使得可以在隐藏层内建模复杂函数。RBF 神经网络用于多种目的，例如函数逼近和预测。径向基函数网络在第 14 章中有所介绍。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_467_0.png)

### 从模式创建

```
RadialBasisPattern pattern = new RadialBasisPattern();
pattern.InputNeurons = 2;
pattern.AddHiddenLayer(4);
pattern.OutputNeurons = 1;
BasicNetwork network = pattern.Generate();
```

### 从零开始创建

```
ILayer input = new BasicLayer(new ActivationLinear(), false,
inputNeurons);
ILayer output = new BasicLayer(new ActivationLinear(), true,
outputNeurons);
BasicNetwork network = new BasicNetwork();
RadialBasisFunctionLayer rbfLayer = new RadialBasisFunctionLayer(
hiddenNeurons);
network.AddLayer(input);
network.AddLayer(rbfLayer, SynapseType.Direct);
network.AddLayer(output);
network.Structure.FinalizeStructure();
network.Reset();
network.TagLayer(RBF_LAYER, rbfLayer);
rbfLayer.RandomizeGaussianCentersAndWidths(0, 1);
```

## 递归自组织映射

递归自组织映射（RSOM）是一种具有递归层的自组织映射。它结合了乔丹神经网络与科霍嫩自组织映射的元素。RSOM 擅长对时间序列进行分类。例如，它擅长分析历史指数信息并确定我们是否处于经济增长或衰退时期。递归自组织映射在本书中未介绍。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_468_0.png)

### 从模式创建

```
RSOMPattern pattern = new RSOMPattern();
pattern.InputNeurons = inputNeurons;
pattern.OutputNeurons = outputNeurons;
BasicNetwork result = pattern.Generate();
```

### 从零开始创建

```
ILayer output = new BasicLayer(new ActivationLinear(), false,
outputNeurons);
ILayer input = new BasicLayer(new ActivationLinear(), false,
inputNeurons);
BasicNetwork network = new BasicNetwork();
ILayer context = new ContextLayer(outputNeurons);
network.AddLayer(input);
network.AddLayer(output);

output.AddNext(context, SynapseType.OneToOne);
context.AddNext(input);

network.Structure.FinalizeStructure();
```

## 自组织映射

自组织映射（SOM）是由 Teuvo Kohonen 引入的一种神经网络类型。SOM 用于将数据分类到不同的组中。自组织映射在第 9 章中有所介绍。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_469_0.png)

### 从模式创建

```
SOMPattern pattern = new SOMPattern();
pattern.InputNeurons = 3;
pattern.OutputNeurons = WIDTH * HEIGHT;
result = pattern.Generate();
```

### 从零开始创建

```
ILayer input = new BasicLayer(new ActivationLinear(), false,
inputNeurons);
ILayer output = new BasicLayer(new ActivationLinear(), false,
outputNeurons);

BasicNetwork network = new BasicNetwork();
network.AddLayer(input);
network.AddLayer(output);
network.Structure.FinalizeStructure();
```

## 术语表

- **激活函数**：一种用于缩放神经网络层输出的函数。如果该激活函数具有导数，则可以对神经网络使用反向传播训练。

- **自适应共振理论 (ART1)**：一种在模式呈现时学习对其进行分类的神经网络架构。（2, 14）

- **退火周期**：模拟退火训练方法每次迭代将使用的周期数。（8）

- **人工智能 (AI)**：计算机科学的一个分支，旨在赋予机器类人智能。神经网络是 AI 中使用的一种工具。（1）

- **人工神经网络 (ANN)**：参见神经网络。

- **自联想**：一种模式识别方式，其中神经网络的输出是其识别的整个模式。网络返回与其训练时相同的数据。（2, 12）

- **反向传播**：一种传播算法，其中误差梯度直接应用于权重矩阵，仅由学习率进行缩放。（5）

- **后向传递**：传播训练中的两个传递之一，其中计算误差梯度并用于确定应对神经网络权重矩阵进行的更改。（5）

- **基本层**：一种非常通用的 Encog 神经网络层类型，用于多种不同的神经网络。它具有一定数量的神经元、一个激活函数和可选的阈值。（2）

- **批量训练**：在将这些增量实际应用于权重矩阵之前，先累积来自多个训练集元素的权重矩阵增量。（5）

- **最佳匹配单元 (BMU)**：在自组织映射（SOM）中，与训练数据元素具有最短欧几里得距离的神经元。（9）（BMU）

- **双向联想记忆**：一种在两个层之间形成双向联想的神经网络类型。（2）

- **生物神经网络**：人类和其他动物中实际包含的神经网络。人工神经网络试图在某种程度上模拟这一点。（1）

- **双极：激活函数**：一种支持双极数的激活函数。它将真值映射为 1，将假值映射为 -1。（3）

- **黑盒**：一种输入和输出都已被充分理解，但产生输出的手段未知的计算机系统。（1）

- **玻尔兹曼机**：一种简单的递归神经网络，添加了一个温度元素来随机化神经网络的输出。（2, 12）

- **边界框**：绘制在图像相关部分周围的框。（11）

- **竞争性激活函数**：一种仅允许一定数量的神经元发放的激活函数。这些获胜神经元是激活值最高的那些。（3）

- **竞争性训练**：一种通常由自组织映射使用的训练方法，它会选择一个最佳匹配单元 (BMU)，并进一步增强该神经元对当前训练元素的激活。（9）

- **上下文层**：一种 Encog 层类型，它会记住上一次迭代的输入值，并将这些值用作当前迭代的输出。此层类型用于简单的递归神经网络类型，例如 Elman 和 Jordan 神经网络。（1, 12）

- **反传播神经网络**：一种混合神经网络，结合了常规前馈神经网络和自组织映射的元素。反传播神经网络同时使用有监督和无监督训练，分别称为外星训练和内星训练。（14）（CPN）

- **裁剪**：移除图像中不相关部分的过程。（11）

- **交叉**：遗传算法中生物交配过程的模拟，其中两个“父母”解的元素被组合到

