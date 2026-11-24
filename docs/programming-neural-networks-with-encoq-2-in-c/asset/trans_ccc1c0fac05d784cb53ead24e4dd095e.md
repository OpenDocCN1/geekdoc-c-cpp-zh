

我们从矩阵中获取三个权重值，并使用 ConvertColor 方法将它们转换为 RGB 分量。

```csharp
int red = ConvertColor(
    this.synapse.WeightMatrix[0, index]);
int green = ConvertColor(
    this.synapse.WeightMatrix[1, index]);
int blue = ConvertColor(
    this.synapse.WeightMatrix[2, index]);
```

这三个分量用于创建一个新的 Brush 对象。

```csharp
Color c = Color.FromArgb(red, green, blue);
Brush brush = new SolidBrush(c);
```

显示一个填充的矩形来显示神经元。

```csharp
g.FillRectangle(brush, x * CELL_SIZE,
    y * CELL_SIZE, CELL_SIZE, CELL_SIZE);
}
}
```

循环完成后，整个权重矩阵已显示在屏幕上。

## 训练颜色匹配 SOM

必须设置 CompetitiveTraining 类，以便神经网络进行训练。但是，我们首先需要一个邻域函数。在本示例中，我们将使用 NeighborhoodGaussianMulti 邻域函数。该邻域函数能够支持多维高斯邻域函数。以下代码行创建此邻域函数。

```csharp
this.gaussian = new NeighborhoodGaussianMulti(
    SOMColors.WIDTH, SOMColors.HEIGHT);
```

此处使用的构造函数创建一个二维高斯邻域函数。前两个参数指定网格的高度和宽度。

还有其他可创建更高维高斯函数的构造函数。此外，Encog 还提供了其他邻域函数。最常见的两个是 **NeighborhoodGaussian** 和 **NeighborhoodGaussianMulti**，它们分别实现一维和多维高斯邻域函数。邻域函数的完整列表如下。

- NeighborhoodBubble
- NeighborhoodGaussian
- NeighborhoodGaussianMulti
- NeighborhoodSingle

**NeighborhoodBubble** 仅提供一维邻域函数。指定一个半径，落在该半径内的任何内容都将获得完整的训练效果。**NeighborhoodSingle** 作为单维邻域函数，仅允许 BMU 接受训练效果。

我们还必须创建一个 **CompetitiveTraining** 对象来使用邻域函数。

```csharp
this.train = new CompetitiveTraining(
 this.network, 0.01, null, gaussian);
```

第一个参数指定要训练的网络。第二个参数是学习率。我们将自动降低学习率，因此此处指定的学习率不重要。第三个参数是训练集。我们将随机向神经网络输入颜色，因此不需要训练集。最后，第四个参数是刚刚创建的邻域函数。

计时器为本示例提供 SOM 训练。这允许训练在用户观看时进行。后台线程在此处实现。

```csharp
private void updateTimer_Tick(object sender, EventArgs e)
{
```

此方法首先创建神经网络将要训练的 15 种随机颜色。此训练将持续 100 次迭代。

```csharp
this.iteration++;
if (this.iteration > 100)
this.updateTimer.Enabled = false;
```

接下来，我们选择一种随机颜色进行训练。

```csharp
int idx = (int)(ThreadSafeRandom.NextDouble() * samples.Count);
INeuralData c = samples[idx];
```

对此模式进行训练。

```csharp
this.train.TrainPattern(c);
```

现在根据构造函数中指定的参数衰减学习率和半径。

```csharp
this.train.AutoDecay();
DrawMap();
```

此过程持续 100 次迭代。到最后一次迭代时，颜色将被分组。

## 摘要

到目前为止，本书中所有神经网络都使用受监督训练算法进行了训练。本章介绍了无监督训练。无监督训练不会向神经网络提供反馈，就像我们之前看到的错误率一样。

可与无监督训练一起使用的一种非常常见的神经网络类型是自组织映射（SOM），即 Kohonen 神经网络。这种神经网络类型只有输入层和输出层。这是一种竞争性神经网络：输出最高的神经元被视为获胜神经元。

SOM 通过获取输入模式并查看哪个输出神经元的权重值与该输入模式最接近来进行训练。最接近的匹配神经元（称为最佳匹配单元 BMU）随后被训练。所有邻域神经元也会被训练。邻域被训练的程度以及哪些神经元是邻域，由邻域函数决定。最常用的邻域函数是高斯函数的变体。

神经网络非常擅长识别模式。迄今为止本书中展示的大多数示例都集中在模式识别上。神经网络还可以识别时间中的模式。这使神经网络能够进行预测。下一章将重点介绍预测性神经网络。

## 复习问题

1. 自组织映射（SOM）的另一个常见名称是什么？
2. 邻域函数对自组织映射（SOM）训练的目的是什么？
3. 计算 [1, 2, 3] 和 [-3, -2, -1] 之间的欧几里得距离。
4. 如何计算自组织映射（SOM）的“错误率”？
5. 大多数邻域函数对最佳匹配单元（BMU）会返回什么？
6. 如果学习率为 0.5 且邻域函数返回 0.25，则将有多少百分比的训练应用于此神经元？
7. SOM 神经网络有阈值吗？
8. SOM 使用哪种激活函数？
9. 高斯函数允许您指定宽度、中心和峰值。SOM 邻域函数通常使用哪些中心和峰值？
10. 哪种邻域函数没有半径且仅允许 BMU 学习？

## 术语

- 最佳匹配单元 (BMU)
- 竞争性训练
- 高斯邻域函数
- Kohonen 神经网络
- 邻域函数
- 自组织映射 (SOM)

## 第 10 章：使用时间数据

- 预测性神经网络的工作原理
- 使用 Encog 时间数据集
- 尝试预测太阳黑子
- 使用 Encog 市场数据集
- 尝试预测股市

预测是神经网络的另一种常见用途。预测性神经网络将尝试根据当前值和过去值预测未来值。此类神经网络称为时间神经网络，因为它们随时间运行。本章将介绍时间神经网络以及 Encog 为其提供的支持类。

在本章中，您将看到 Encog 时间神经网络的两个应用。首先，我们将了解如何使用 Encog 预测太阳黑子。太阳黑子相当可预测，神经网络应该能够通过分析过去的数据来学习未来模式。接下来，我们将研究将神经网络应用于股市预测的一个简单案例。

在查看任一示例之前，我们必须了解时间神经网络的实际工作原理。简单的循环神经网络将在本书后面讨论。时间神经网络通常是前馈网络或简单循环网络。结构合理的话，我们迄今所见的前馈神经网络可以构建为时间神经网络。正是我们赋予输入和输出神经元的含义，使网络成为时间神经网络。

## 预测性神经网络的工作原理

预测性神经网络使用其输入来接受有关当前数据的信息，并使用其输出来预测未来数据。它使用两个“窗口”，一个未来窗口和一个过去窗口。两个窗口都必须有窗口大小，即要么被预测、要么用于预测的数据量。要查看两个窗口的实际运作情况，请考虑以下数据。

```
Day 1: 100
Day 2: 102
Day 3: 104
Day 4: 110
Day 5: 99
```

