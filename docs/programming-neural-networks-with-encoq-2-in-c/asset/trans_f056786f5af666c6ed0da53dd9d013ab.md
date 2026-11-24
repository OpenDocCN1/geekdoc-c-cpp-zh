

```
pattern.ActivationFunction = new ActivationTANH();
pattern.InputNeurons = 1;
pattern.AddHiddenLayer(2);
pattern.OutputNeurons = 1;
return pattern.Generate();
}
```

从上面的代码可以看出，**ElmanPattern** 用于实际创建 Elman 神经网络。要查看不使用模式而生成 Elman 神经网络所使用的实际代码，请参阅附录 C。

## 训练 Elman 神经网络

Elman 神经网络往往特别容易陷入局部最小值。局部最小值是训练停滞的一点。将权重矩阵和阈值可视化为有山峦和山谷的地貌。为了达到最低误差，你想要找到最低的山谷。有时训练会找到一个低山谷，并在此山谷附近搜索更低的点。它可能无法找到几英里外更低的山谷。

本示例的训练使用了多种训练策略，以帮助避免这种情况。本示例的训练代码如下所示。相同的训练例程同时用于前馈网络和 Elman 网络。使用了与前馈网络相同的 RPROP 训练技术。RPROP 对于前馈网络的效率不如对 Elman 网络高。然而，添加一些训练策略大有帮助。**TrainNetwork** 方法用于训练神经网络。此方法如下所示。

```
private double TrainNetwork(String what, BasicNetwork network,
INeuralDataSet trainingSet)
{
```

该程序采用的策略之一是 **HybridStrategy**。如果主训练技术停滞，这允许使用替代训练技术。我们将使用模拟退火作为替代训练策略。

```
ICalculateScore = new TrainingSetScore(trainingSet);
ITrain trainAlt = new NeuralSimulatedAnnealing(
                    network, score, 10, 2, 100);
```

如你所见，我们使用基于训练集的评分对象。有关模拟退火的更多信息，请参阅第 8 章“其他受监督训练方法”。主要训练技术是反向传播。

```
ITrain trainMain =
 new Backpropagation(network, trainingSet, 0.00001, 0.0);
```

我们将使用 **StopTrainingStrategy** 来告诉我们何时停止训练。**StopTrainingStrategy** 将在误差率停滞时停止训练。默认情况下，停滞定义为在 100 次迭代中改进率小于 0.00001%。

这些策略被添加到主训练技术中。

```
trainMain.AddStrategy(new Greedy());
trainMain.AddStrategy(new HybridStrategy(trainAlt));
trainMain.AddStrategy(stop);
```

我们还使用贪婪策略。该策略只允许迭代改进神经网络的误差率。

```
int epoch = 0;

while (!stop.ShouldStop())
{
 trainMain.Iteration();
 app.WriteLine("Training " + what + ", Epoch #"
 + epoch + " Error:" + trainMain.Error);
 epoch++;
}
return trainMain.Error;
```

循环将继续，直到停止策略通知我们应该停止。

## Jordan 神经网络

Encog 还包含一个 Jordan 神经网络的模式。Jordan 神经网络与 Elman 神经网络非常相似。图 12.4 显示了一个 Jordan 神经网络。

## 图 12.4：Jordan 神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_389_0.png)

如你所见，使用了上下文层。然而，输出层的输出被反馈到上下文层，而不是隐藏层。架构中的这一小变化可以使 Jordan 神经网络更适合某些时序预测任务。

除非通过试错，否则很难确定 Elman 或 Jordan 神经网络哪个表现更好。例如，这里介绍的 Jordan 神经网络与本章前面提到的 XOR 示例中的 Elman 神经网络相比，效果远不如后者。然而，对于我曾经使用过的某些市场模拟，Jordan 网络有时比 Elman 网络取得了更好的结果。这实际上取决于试错。

要构建 Jordan 神经网络，应使用 **JordanPattern**。以下代码演示了这一点。

```
JordanPattern pattern = new JordanPattern();
pattern.ActivationFunction = new ActivationTANH();
pattern.InputNeurons = 1;
pattern.AddHiddenLayer(2);
pattern.OutputNeurons = 1;
return pattern.Generate();
```

上述代码将创建一个与图 12.4 类似的 Jordan 神经网络。

## 摘要

在本章中，你了解了循环神经网络。循环神经网络是包含指向前一层的反向连接的神经网络。循环神经网络还可以包含自连接的层。在本章中，我们研究了 Hopfield 神经网络、Boltzmann 机器以及 Elman/Jordan 神经网络。

Hopfield 神经网络是一种自连接神经网络。与前馈神经网络不同，输出被反馈到输入中以进行下一个周期。这使得 Hopfield 神经网络具有一个每个周期都会变化的“状态”。Hopfield 神经网络将稳定在其训练所用的模式之一上。

Boltzmann 机器是一种简单的循环神经网络，类似于 Hopfield 神经网络。Boltzmann 机器的权重结构使得 Boltzmann 机器能够稳定在一个可接受的解上。除了 Encog 提供的简单 Boltzmann 机器之外，受限和堆叠的 Boltzmann 机器提供了额外的功能。

Elman 和 Jordan 神经网络使用上下文层。这个上下文层使它们能够学习跨越多个训练数据项的模式。这使得它们对于时序神经网络非常有用。

我们迄今所见的许多神经网络类型都有隐藏层。确定隐藏层结构通常是一个试错过程。剪枝可以为隐藏层结构提供一些指导。在下一章中，我们将探讨如何剪枝神经网络。

## 复习问题

- 1. 本章涵盖了哪些神经网络类型是自连接的？
- 2. 温度在 Hopfield 神经网络中如何使用？
- 3. 温度在 Boltzmann 机器中如何使用？
- 4. 上下文层将什么值传递给它连接的下一层？
- 5. 你想使用 Elman 神经网络来预测股票价格走势。为什么不需要选择过去窗口大小，就像使用前馈神经网络时所做的那样？
- 6. 具有一对一突触的两个层必须满足什么条件？
- 7. Elman 和 Jordan 神经网络之间有什么区别？
- 8. 描述 Encog 混合训练策略的工作原理。该策略采用的两种训练技术分别起什么作用？
- 9. 本章中哪些网络具有自连接层？在这些网络类型中，层内的单个神经元是否连接到自身？
- 10. Boltzmann 机器是否使用阈值？Hopfield 神经网络是否使用阈值？

## 术语

- 自关联
- Boltzmann 机器
- 上下文层
- Elman 神经网络
- 平衡
- 贪婪训练
- Hopfield 神经网络
- 混合训练
- Jordan 神经网络
- 一对一突触
- 自连接层
- 简单循环神经网络 (SRN)
- 热神经网络
- 旅行商问题 (TSP)

## 第 13 章：结构化隐藏层

- 确定隐藏层结构
- 选择性剪枝
- 增量剪枝

在本书中，我们已经看到了许多带有隐藏层的神经网络。然而，关于如何结构化这些隐藏层，涉及不多。本章将提供一些关于处理这些神经网络隐藏层的见解。并非所有类型的神经网络都有隐藏层。在我们迄今所检查的神经网络中，以下神经网络类型具有隐藏层：

- 前馈神经网络
- Elman 神经网络
- Jordan 神经网络

选择正确的隐藏层结构会对神经网络的性能产生重大影响。Encog 提供了一些自动功能来确定需要多少个隐藏层。更高级的功能将在以后的版本中添加到 Encog，以进一步扩展此功能。

### 理解隐藏层结构

大多数神经网络会有一个或两个隐藏层。在某些情况下，超过两个隐藏层可能很有用。确定哪种结构是最优的，实际上没有太多规则。一般来说，我发现第一个隐藏层中的神经元数量应该多于输入层中的神经元数量。我通常从输入神经元数量的两倍开始，然后逐渐减少。

决定是否需要第二个隐藏层要抽象得多。我发现第二个隐藏层有时可能很有帮助。在本章后面，你将看到 Encog 如何使用试错方法来帮助找到可能有效的神经网络架构。你可以指示 Encog 尝试不同的隐藏层组合，以试图找到一个好的结构。

