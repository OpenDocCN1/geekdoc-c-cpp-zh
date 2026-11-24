# C# Encog 2 神经网络编程






![](img/ca527e33755705ea7936d7eb25387bb5_0_0.png)

![](img/ca527e33755705ea7936d7eb25387bb5_4_0.png)


![](img/ca527e33755705ea7936d7eb25387bb5_6_0.png)

本书献给我可爱的妻子 Tracy。结婚的第一年很美好：我期待更多年。

## 简介

Encog 是一个面向 Java 和 .Net 的人工智能（AI）框架。虽然 Encog 支持神经网络之外的多个 AI 领域，但 Encog 2.x 版本的主要重点是神经网络编程。本书在 Encog 2.3 发布期间出版。它应该与 Encog 2 的后续版本保持高度兼容。2.x 系列的未来版本将尝试在对现有代码造成最小干扰的前提下添加功能。

## Encog 的历史

Encog 的第一个版本（版本 0.5）于 2008 年 7 月 10 日发布。然而，Encog 的代码源自我于 2005 年出版的《使用 Java 的神经网络导论》第一版。这本书在很大程度上基于 Java 面向对象神经引擎（JOONE）。将我的书基于 JOONE 证明是有问题的。JOONE 的早期版本颇具前景，但 JOONE 很快变得充满错误，后续版本引入了反复无常的更改，经常破坏我书中的示例。截至 2010 年，在撰写本书时，JOONE 项目似乎大多已停止。JOONE 的最后一个版本是一个“候选版本”，发生在 2006 年。截至撰写本书时，即 2010 年，已没有进一步的 JOONE 发布。

我书的第二版使用了 100% 原创代码，并未基于任何神经网络 API。这为我的《Java/C# 神经网络导论》系列书籍提供了更好的环境，因为我可以给出如何实现神经网络的精确示例，而不是如何使用 API。本书于 2008 年发布。

我发现许多人正在将书中展示的代码用作神经网络 API。因此，我决定将其打包为 API。Encog 版本 0.5 基本上就是将书中所有代码合并到一个包结构中。版本 1.0 到 2.0 大大增强了神经网络代码，远超我会在入门书中涵盖的内容。

我的《使用 Java/C# 的神经网络导论》的目标是教会某人如何实现他们自己的基本神经网络。本书的目标是教会某人如何使用 Encog 创建更复杂的神经网络结构，而无需了解底层神经网络代码的实际工作原理。

这两本书非常适合按顺序阅读，因为我尽量不在本书中重复太多信息。但是，如果你对神经网络的用途有基本了解，就应该能够开始使用 Encog。你还必须理解 C# 编程语言。特别是，你应该熟悉以下内容：

- C# 泛型
- 集合
- 面向对象编程

在开始探讨如何使用 Encog 之前，让我们先看看 Encog 可能擅长解决哪些类型的问题。神经网络是一种编程技术。它们并非你将遇到的每个编程问题的万能解决方案。有些编程问题神经网络极其擅长解决。还有其他问题，神经网络会惨遭失败。

## 使用神经网络进行问题求解

本书的一个重要目标是向你展示如何构建 Encog 神经网络，并教你何时使用它们。作为神经网络程序员，你必须了解哪些问题适合采用神经网络解决方案，哪些不适合。一位高效的神经网络程序员还知道哪种神经网络结构（如果有的话）最适合特定问题。本节首先关注那些不适合采用神经网络解决方案的问题。

## 不适合采用神经网络解决方案的问题

容易编写为流程图的程序是神经网络不适用的问题示例。如果你的程序由明确定义的步骤组成，常规编程技术就足够了。

另一个需要考虑的标准是你的程序逻辑是否可能会改变。神经网络的主要特征之一是其学习能力。如果用于解决问题的算法是不变的业务规则，那么没有理由使用神经网络。事实上，如果神经网络试图找到更好的解决方案，并开始偏离所需流程并产生意外结果，这可能对你的应用程序有害。

最后，神经网络通常不适合那些你必须确切知道解决方案如何推导出来的问题。神经网络对于解决其训练过的问题非常有用，但神经网络无法解释其推理过程。神经网络知道某事是因为它被训练去知道它。神经网络无法解释它如何遵循一系列步骤来推导答案。

## 适合采用神经网络的问题

虽然有许多问题不太适合神经网络，但也有许多问题神经网络解决方案非常有用。此外，神经网络通常可以用比传统编程算法更少的代码行数来解决问题。了解哪些问题需要采用神经网络方法非常重要。

神经网络特别适用于解决无法表示为一系列步骤的问题，例如模式识别、分类、序列预测和数据挖掘。

模式识别可能是神经网络最常见的用途。对于此类问题，神经网络会被呈现一个模式。这可能是一张图像、一个声音或任何其他数据。然后，神经网络会尝试确定输入数据是否与其经过训练能够识别的模式相匹配。本书中将有许多使用神经网络识别模式的示例。

分类是与模式识别密切相关的过程。用于分类训练的神经网络旨在获取输入样本并将其分类为组。这些组可能是模糊的，缺乏明确定义的边界。或者，这些组可能具有非常严格的边界。





## 书籍结构

本书从第1章“Encog入门”开始。本章将向您介绍Encog API及其包含的内容。您将看到一个简单示例，该示例教导Encog识别XOR运算符。

本书接着是第2章“Encog神经网络的组成部分”。在本章中，您将了解如何使用Encog构建神经网络。您将看到后续章节将详细阐述的神经网络的所有组成部分。

第3章“使用激活函数”展示了什么是激活函数以及它们在Encog中如何使用。您将了解Encog提供的不同类型的激活函数，以及如何为神经网络选择要使用的激活函数。

Encog包含一个名为Encog Workbench的GUI神经网络编辑器。第4章“使用Encog Workbench”展示了如何使用此应用程序。Encog Workbench提供了一个GUI工具，可用于编辑Encog框架使用的.EG数据文件。

要真正发挥作用，神经网络必须经过训练。训练神经网络有多种方法。第5章“传播训练”展示了如何使用Encog内置的传播方法。Encog支持反向传播、弹性传播、曼哈顿更新规则和SCG。

神经网络的主要任务之一是识别数据并提供数据洞察。第6章“为Encog获取数据”展示了如何在与神经网络一起使用之前处理这些数据。在本章中，我们将检查一些可能与神经网络一起使用的数据。您将了解如何对这些数据进行归一化并将其与神经网络一起使用。

Encog可以将数据存储在.EG文件中。这些文件既包含数据，也包含神经网络本身。第7章“Encog持久化”介绍了.EG格式，并展示了如何使用Encog框架操作这些文件。.EG文件表示为标准XML，因此可以轻松在Encog以外的程序中使用。

第8章“其他受监督训练方法”展示了Encog支持的一些其他受监督训练算法。传播训练不是训练神经网络的唯一方法。本章介绍了模拟退火和遗传算法作为Encog网络的训练技术。您还将了解如何创建混合训练算法。

受监督训练不是唯一的训练选项。第9章“无监督训练方法”展示了如何在Encog中使用无监督训练。当神经网络获得示例输入但没有预期输出时，就会发生无监督训练。

神经网络的常见用途是预测数据的未来变化。这种用途的一个常见例子是尝试预测股市趋势。第10章“使用时间序列数据”将展示如何使用Encog预测趋势。

图像经常用作神经网络的输入。Encog包含一些类，使使用图像数据来输入和训练神经网络变得容易。第11章“使用图像数据”展示了如何在Encog中使用图像数据。

循环神经网络是一种特殊的神经网络类别，其层并不像常见的前馈神经网络那样简单地向前流动。第12章“循环神经网络”展示了如何使用Encog构建循环神经网络。将讨论Elman和Jordan类型的神经网络。

确定神经网络的隐藏层应如何构建可能很困难。第13章“网络剪枝与结构化”展示了Encog如何自动提供关于神经网络结构的一些洞察。选择性剪枝可用于移除冗余的神经元。增量剪枝允许Encog成功尝试更复杂的隐藏层结构，并尝试确定哪种结构是最优的。

第14章“常见神经网络模式”展示了如何使用Encog模式。通常，神经网络应用程序需要使用常见的神经网络模式。Encog为许多这些常见神经网络类型提供了模式。这使您免去了手动创建每种常见神经网络类型所需的所有层、突触和标签的麻烦。使用模式类，您将能够简单描述每种模式的某些参数，然后Encog将自动为您创建这样的神经网络。

在阅读本书的过程中，您无疑会对Encog框架产生疑问。寻找答案的最佳场所之一是Heaton Research的Encog论坛。您可以在以下网址找到Heaton Research论坛：

http://www.heatonresearch.com/forum

# 第1章：Encog简介

- Encog框架
- 什么是神经网络？
- 使用神经网络
- 训练神经网络

人工神经网络是试图模拟人脑生物神经网络的编程技术。人工神经网络（ANN）只是人工智能（AI）的一个分支。本书主要关注人工神经网络（通常简称为神经网络）以及Encog人工智能框架（通常简称为Encog）的使用。Encog是一个开源项目，提供神经网络和HTTP机器人功能。

本书解释了如何将神经网络与Encog和C#编程语言一起使用。虽然本书侧重于C#，但也可以作为其他.Net语言（如VB.Net）的指南。显然，本书中包含的代码需要从C#翻译为您选择的.Net语言。

本书的重点在于如何使用神经网络，而不是如何实际创建实现神经网络所需的软件。Encog提供了构建多种不同类型神经网络所需的所有底层代码。如果您有兴趣使用C#学习如何实际编程神经网络的内部，您可能会对书籍《基于C#的神经网络简介》（ISBN：978-1604390094）感兴趣。

Encog提供了创建多种不同类型神经网络的工具。Encog支持前馈、循环、自组织映射、径向基函数和Hopfield神经网络。Encog提供的低级类型可以重新组合和扩展，以支持其他神经网络架构。Encog框架可从以下网址获取：

http://www.encog.org/

Encog根据较小GNU公共许可证（LGPL）发布。Encog的所有源代码均由Google Code项目提供的Subversion（SVN）源代码仓库提供。Encog也可用于Java和Silverlight平台。

Encog神经网络及相关数据可以存储在.EG文件中。这些文件可以使用Encog提供的GUI编辑器进行编辑。Encog Workbench允许您编辑、训练和可视化神经网络。Encog Workbench可以生成Java、Visual Basic或C#代码。Encog Workbench可以从上述网址下载。

## 什么是神经网络？

我们将首先研究神经网络究竟是什么。图1.1显示了一个简单的前馈神经网络。该图是使用Encog Workbench创建的。这不仅仅是一张图：这是您实际编辑时的Encog实际运行的神经网络。

### 图1.1：简单前馈神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_37_0.png)

网络也可以比上面的简单网络更复杂。图1.2显示了一个循环神经网络。

### 图1.2：简单循环神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_38_0.png)

观察上面的两个神经网络，您会注意到它们由层组成，由方框表示。这些层由线条连接，代表突触。突触和层是Encog创建的神经网络的主要构建块。下一章将专门介绍层和突触。

在学习如何使用层和突触构建神经网络之前，让我们先看看神经网络究竟是什么。看看图1.1和1.2。它们差异很大，但共享一个非常重要的特征。它们都包含一个输入层和一个输出层。在这两个网络之间，这两个层之间发生的事情非常不同。在本章中，我们将关注进入输入层和从输出层输出的内容。本书的其余部分将关注这两个层之间发生的事情。

本书中看到的几乎每个神经网络至少都会有一个输入层和一个输出层。在某些情况下，同一层将同时充当输入层和输出层。您可以将本书中任何神经网络的一般格式视为图1.3所示。





## 图 1.3：神经网络的通用形式

### 网络输入

![](img/ca527e33755705ea7936d7eb25387bb5_39_0.png)

### 网络输出

要将问题适配到神经网络，你必须确定如何将问题输入到神经网络的输入层，并通过神经网络的输出层接收解决方案。本章将介绍输入层和输出层。随后我们将确定如何构建输入并解释输出。输入层是我们的起点。

## 理解输入层

输入层是神经网络中的第一层。这一层，如同所有层一样，包含特定数量的神经元。一个层中的所有神经元都具有相似的属性。神经元的数量决定了该层输入的结构。对于每个输入神经元，会存储一个 double 类型的值。例如，以下数组可用作包含五个神经元的层的输入。

```
double[] input = new double[5];
```

神经网络的输入始终是一个 double 数组。该数组的大小直接对应于该层上的神经元数量。Encog 使用 INeuralData 类来保存这些数组。你可以使用以下代码行轻松将上述数组转换为 **INeuralData** 对象。

```
INeuralData data = new BasicNeuralData(input);
```

接口 **INeuralData** 定义了可提交给 Encog 的任何“类数组”数据。你必须始终将神经网络的输入放在 **INeuralData** 对象中。类 **BasicNeuralData** 实现了 **INeuralData** 接口。类 **BasicNeuralData** 并不是向 Encog 提供数据的唯一方式。还有其他 **INeuralData** 的实现。我们将在本书后面看到其他实现。

**BasicNeuralData** 类仅为神经网络提供基于内存的数据容器。一旦神经网络处理了输入，将从神经网络的输出层返回一个基于 **INeuralData** 的类。输出层将在下一节中讨论。

## 理解输出层

输出层是神经网络中的最后一层。在所有前面的层都有机会处理输入后，输出层提供输出。输出层的输出格式与提供给输入层的数据非常相似。神经网络输出一个 double 数组。

神经网络将输出封装在基于 **INeuralData** 接口的类中。大多数内置的神经网络类型会将 **BasicNeuralData** 类作为输出返回。然而，未来的和第三方的神经网络类可能会返回基于 **INeuralData** 接口的其他实现的其他类。

神经网络设计用于接受输入（即 double 数组），然后生成输出（也是 double 数组）。确定如何构建输入数据，并为输出赋予含义，是将问题适配到神经网络的两大主要挑战。神经网络的真正威力来自于其模式识别能力。即使输入发生了轻微畸变，神经网络也应能够产生所需的输出。

## 隐藏层

如前所述，神经网络包含输入层和输出层。有时输入层和输出层是同一层。通常输入层和输出层是两个独立的层。此外，输入层和输出层之间可能存在其他层。这些层称为隐藏层。这些隐藏层可以简单地插入到输入层和输出层之间。隐藏层也可以采用更复杂的结构。

隐藏层的唯一目的是让神经网络能够针对给定输入更好地生成预期输出。神经网络编程首先涉及定义输入层和输出层的神经元数量。一旦你定义了如何将编程问题转换为输入和输出神经元数量，就可以定义隐藏层了。

隐藏层很大程度上是一个“黑箱”。你以隐藏层和输出层的神经元数量来定义问题。神经网络如何产生正确输出，部分由隐藏层执行。一旦你定义了输入层和输出层的结构，就必须定义一个能够最优地学习该问题的隐藏层结构。如果隐藏层结构过于简单，可能无法学习该问题。如果结构过于复杂，它将学习该问题，但训练和执行速度会非常慢。

本书后续章节将讨论许多不同的隐藏层结构。你将学习如何根据要解决的问题选择合适的结构。Encog 还包含一些功能，可自动确定潜在的最优隐藏层结构。此外，Encog 还包含用于精简过于复杂结构的功能。第 13 章“网络剪枝与结构化”展示了 Encog 如何帮助创建潜在的最优结构。

一些神经网络没有隐藏层。输入层可能直接连接到输出层。此外，一些神经网络只有一个单层。单层神经网络的单层是自连接的。这些连接允许网络学习。包含在这些连接（称为突触）中的单个权重矩阵会随着神经网络的学习而改变。我们将在下一章中了解更多关于权重矩阵的内容。

## 使用神经网络

我们现在将探讨如何为一个非常简单的问题构建神经网络。我们将考虑创建一个可以充当异或（XOR）运算符的神经网络。学习异或运算符是在演示新神经网络架构时常见的“第一个示例”。就像大多数新编程语言首先通过一个仅显示“Hello World”的程序来演示一样，神经网络通常通过异或运算符来演示。学习异或运算符有点像神经网络的“Hello World”应用程序。

## 异或运算符与神经网络

异或运算符是三种常用布尔逻辑运算符之一。另外两个是与（AND）运算符和或（OR）运算符。对于每个逻辑运算符，都有四种不同的组合。例如，与（AND）运算符的所有可能组合如下所示。

```
0 AND 0 = 0
1 AND 0 = 0
0 AND 1 = 0
1 AND 1 = 1
```

这应该与你学习计算机编程中的与（AND）运算符一致。正如其名称所示，与（AND）运算符仅在两个输入都为真时才返回真，即 1。

或（OR）运算符的行为如下。

```
0 OR 0 = 0
1 OR 0 = 1
0 OR 1 = 1
1 OR 1 = 1
```

这也应该与你学习计算机编程中的或（OR）运算符一致。对于或（OR）运算符，只要任一输入为真，结果即为真。

“异或”（XOR）运算符在计算机编程中使用频率较低，因此你可能不熟悉它。XOR 的输出与或（OR）运算符相同，除了两个输入都为真的情况。异或（XOR）运算符的可能组合如下所示。

```
0 XOR 0 = 0
1 XOR 0 = 1
0 XOR 1 = 1
1 XOR 1 = 0
```

如你所见，异或（XOR）运算符仅在两个输入不同时才返回真。在下一节中，我们将了解如何为异或（XOR）运算符构建输入层、输出层和隐藏层。

## 为异或构建神经网络

异或运算符有两个输入和一个输出。输入层和输出层将相应地构建。我们将向输入神经元提供以下 double 值：

```
0.0,0.0
1.0,0.0
0.0,1.0
1.0,1.0
```

这些值对应于上面所示的异或运算符的输入。我们期望唯一的输出神经元产生以下 double 值：

```
0.0
1.0
1.0
0.0
```

这是神经网络的一种结构方式。这种方法允许简单的前馈神经网络学习异或运算符。前馈神经网络，也称为感知机，是我们将学习的第一个神经网络架构之一。

还有其他方式可以将异或数据呈现给神经网络。本书后面将看到两个循环神经网络的示例。我们将考察 Elman 和 Jordan 风格的神经网络。这些方法将把异或数据视为一个长序列。基本


将 XOR 的真值表连接在一起，你会得到一个长 XOR 序列，例如：

```
0,0,0,0,0,0,
0,0,1,0,1,0,
1,0,0,0,1,0,
1,0,1,0,0,0
```

换行仅为了可读性。这只是将 XOR 视为一个长序列。使用上述数据，网络将有一个输入神经元和一个输出神经元。输入神经元将接收上述列表中的一个值，而输出神经元预计将返回下一个值。

这表明，为神经网络建模通常不止一种方法。你对数据的建模方式将极大地影响神经网络的成功。如果某个特定模型不起作用，你可能需要考虑另一个。在本书的示例中，我们将考虑我们最初针对 XOR 数据所研究的模型。

由于 XOR 运算符有两个输入和一个输出，神经网络也将遵循此设计。此外，神经网络将有一个单隐藏层，包含两个神经元来帮助处理数据。隐藏层中 2 个神经元的选择是任意的，通常取决于试错。XOR 问题很简单，两个隐藏神经元足以解决它。该网络的图示可见图 1.4。

### 图 1.4: XOR 网络的神经元图

![](img/ca527e33755705ea7936d7eb25387bb5_44_0.png)

通常，单个神经元不会在神经网络图中绘制出来。往往数量太多。相似的神经元被分组到各层中。Encog 工作台按层显示神经网络。图 1.5 显示了上述网络在 Encog 中的表示方式。

### 图 1.5: XOR 网络的 Encog 层图

![](img/ca527e33755705ea7936d7eb25387bb5_45_0.png)

创建此网络所需的代码相对简单。

```
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(2));
network.AddLayer(new BasicLayer(2));
network.AddLayer(new BasicLayer(1));
network.Structure.FinalizeStructure();
network.Reset();
```

在上述代码中，你可以看到一个 BasicNetwork 正在被创建。向该网络添加了三层。第一层（即输入层）有两个神经元。第二层添加的是隐藏层，它也有两个神经元。最后添加输出层，它有一个神经元。最后，必须调用 FinalizeStructure 方法来通知网络不再添加更多层。对 Reset 的调用会随机化这些层之间连接的权重。

神经网络通常以随机权重矩阵开始。这为训练方法提供了一个起点。这些随机值将被测试并改进为一个可接受的解决方案。但是，有时初始随机值偏差太大。有时，如果训练无效，可能需要再次重置权重。

这些权重构成了神经网络的长期记忆。此外，一些层具有阈值，也对神经网络的长期记忆有所贡献。一些神经网络还包含上下文层，这使神经网络也具有短期记忆。神经网络通过修改这些权重和阈值来学习。我们将在第 2 章，“Encog 神经网络的组成部分”中了解更多关于权重和阈值的内容。

既然神经网络已创建，就必须对其进行训练。训练将在下一节中讨论。

## 训练神经网络

要训练神经网络，我们必须构建一个 **INeuralDataSet** 对象。该对象包含输入和预期输出。要构建此对象，我们必须创建两个数组。第一个数组将保存 XOR 运算符的输入值。第二个数组将保存每个对应输入值的理想输出。这些将对应于 XOR 的可能值。回顾一下，四个可能值如下：

- 0 XOR 0 = 0
- 1 XOR 0 = 1
- 0 XOR 1 = 1
- 1 XOR 1 = 0

首先，我们将构建一个数组来保存 XOR 运算符的四个输入值。这是使用二维 double 数组完成的。该数组如下：

```
public static double[][] XOR_INPUT = {
    new double[2] { 0.0, 0.0 },
    new double[2] { 1.0, 0.0 },
    new double[2] { 0.0, 1.0 },
    new double[2] { 1.0, 1.0 } };
```

同样，必须为每个输入值的预期输出创建一个数组。该数组如下：

```
public static double[][] XOR_IDEAL = {
    new double[] { 0.0 },
    new double[] { 1.0 },
    new double[] { 1.0 },
    new double[] { 0.0 } };
```

尽管只有一个输出值，我们仍必须使用二维数组来表示输出。如果有多个输出神经元，上述数组中将有更多列。

既然两个输入数组已构建，必须创建一个 **INeuralDataSet** 对象来保存训练集。该对象的创建方式如下。

```
INeuralDataSet trainingSet = new BasicNeuralDataSet(XOR_INPUT,
XOR_IDEAL);
```

既然训练集已创建，就可以训练神经网络了。训练是调整神经网络权重以更好地产生预期输出的过程。训练将进行许多次迭代，直到网络的误差率低于可接受水平。首先，必须创建一个训练对象。Encog 支持多种不同类型的训练。

在本示例中，我们将使用具有弹性反向传播（RPROP）。RPROP 可能是 Encog 支持的最佳通用训练算法。还提供了其他训练技术，因为某些问题使用特定的训练技术解决得更好。以下代码构建了一个 RPROP 训练器。

```
ITrain train = new ResilientPropagation(network, trainingSet);
```

所有训练类都实现 **ITrain** 接口。RPROP 算法由 **ResilientPropagation** 类实现，如上所述构建。

一旦训练器构建完成，就应该训练神经网络。训练神经网络涉及在 **ITrain** 类上调用 **Iteration** 方法，直到误差低于特定值。

```
int epoch = 1;
do
{
 train.Iteration();
 Console.WriteLine("Epoch #" + epoch + " Error:" + train.Error);
 epoch++;
} while ((epoch < 5000) && (train.Error > 0.01));
```

上述代码会循环进行尽可能多的迭代（或 Epoch），直到神经网络的误差率低于 1%。一旦神经网络训练完成，即可使用。下一节将解释如何使用神经网络。

## 执行神经网络

使用神经网络涉及在 BasicNetwork 类上调用 Compute 方法。这里我们遍历每个训练集值并显示神经网络的输出。

```
Console.WriteLine("Neural Network Results:");

foreach (INeuralDataPair pair in trainingSet)
{
 INeuralData output = network.Compute(pair.Input);
 Console.WriteLine(pair.Input[0] + "," + pair.Input[1]
 + ", actual=" + output[0] + ", ideal=" + pair.Ideal[0]);
}
```

Compute 方法接受一个 INeuralData 类，并返回一个 INeuralData 对象。这包含来自神经网络的输出。此输出将显示给用户。运行程序时，首先显示训练结果。对于每个 Epoch，将显示当前误差率。

```
Epoch #1 Error:0.5604437512295236
Epoch #2 Error:0.5056375155784316
Epoch #3 Error:0.5026960720526166
Epoch #4 Error:0.4907299498390594
...
Epoch #104 Error:0.01017278345766472
```

```
Epoch #105 Error:0.010557202078697751
Epoch #106 Error:0.011034965164672806
Epoch #107 Error:0.009682102808616387
```

误差在第 1 个 Epoch 时为 56%。到第 107 个 Epoch 时，训练已降至 1% 以下并停止。由于神经网络是用随机权重初始化的，每次运行程序时训练所需的迭代次数可能不同。此外，尽管最终误差率可能不同，但最终应始终低于 1%。

最后，程序按如下方式显示每个训练项的结果：

```
Neural Network Results:
0.0,0.0, actual=0.002782538818034049,ideal=0.0
1.0,0.0, actual=0.9903741937121177,ideal=1.0
0.0,1.0, actual=0.9836807956566187,ideal=1.0
1.0,1.0, actual=0.0011646072586172778,ideal=0.0
```

如你所见，网络未被训练为给出精确结果。这是正常的。由于网络被训练为 1% 误差，每个结果也将在预期值的 1% 范围内。

由于神经网络初始化为随机值，程序第二次运行时的最终输出将不同。

```
Neural Network Results:
0.0,0.0, actual=0.005489822214926685,ideal=0.0
1.0,0.0, actual=0.9854250908060287,ideal=1.0
0.0,1.0, actual=0.988064742994463,ideal=1.0
1.0,1.0, actual=0.005923146369557053,ideal=0.0
```

以上，你看到的是程序的第二次运行。输出略有不同。这是正常的。

这是第一个 Encog 示例。你可以在清单 1.1 中看到完整程序。本书包含的所有示例也随 Encog 下载的示例一起提供。有关如何下载这些示例以及此特定示例的位置的更多信息，请参阅附录 A，“安装 Encog”。





### Listing 1.1: Solve XOR with RPROP

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Layers;
using Encog.Neural.Activation;
using Encog.Neural.Data.Basic;
using Encog.Neural.Networks.Training;
using Encog.Neural.Data;
using Encog.Neural.Networks.Training.Propagation.Resilient;
using ConsoleExamples.Examples;

namespace Encog.Examples.XOR.Resilient
{
	public class XORResilient : IExample
	{
		public static ExampleInfo Info
		{
			get
			{
				ExampleInfo info = new ExampleInfo(
					typeof(XORResilient),
					"xor-rprop",
					"XOR Operator with Resilient Propagation",
					"Use RPROP to learn the XOR operator.");
				return info;
			}
		}
	}

	/// <summary>
	/// Input for the XOR function.
	/// </summary>
	public static double[][] XOR_INPUT = {
		new double[2] { 0.0, 0.0 },
		new double[2] { 1.0, 0.0 },
		new double[2] { 0.0, 1.0 },
		new double[2] { 1.0, 1.0 } };

	/// <summary>
	/// Ideal output for the XOR function.
	/// </summary>
	public static double[][] XOR_IDEAL = {
	new double[1] { 0.0 },
	new double[1] { 1.0 },
	new double[1] { 1.0 },
	new double[1] { 0.0 } ];

/// <summary>
// Program entry point.
// </summary>
// <param name="args">Not used.</param>
public void Execute(IExampleInterface app)
{
    BasicNetwork network = new BasicNetwork();
    network.AddLayer(new BasicLayer(
        new ActivationSigmoid(), true, 2));
    network.AddLayer(new BasicLayer(
        new ActivationSigmoid(), true, 6));
    network.AddLayer(new BasicLayer(
        new ActivationSigmoid(), true, 1));
    network.Structure.FinalizeStructure();
    network.Reset();

    INeuralDataSet trainingSet =
        new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);

    // train the neural network
    // train the neural network
    ITrain train =
        new ResilientPropagation(network, trainingSet);

    int epoch = 1;

    do
    {
        train.Iteration();
        Console.WriteLine("Epoch #" + epoch
            + " Error:" + train.Error);
        epoch++;
    } while ((epoch < 5000) && (train.Error > 0.001));

    // test the neural network
    Console.WriteLine("Neural Network Results:");
    foreach (INeuralDataPair pair in trainingSet)
    {
        INeuralData output = network.Compute(pair.Input);
        Console.WriteLine(pair.Input[0] + "," + pair.Input[1]
            + ", actual=" + output[0] + ",ideal=" + pair.Ideal[0]);
    }
```

## 章节总结

Encog 是一个允许您创建神经网络或机器人应用程序的框架。本书专注于使用 Encog 创建神经网络应用程序。本章重点介绍了神经网络的整体布局。在本章中，您学习了如何创建一个可以学习 XOR 运算符的 Encog 应用程序。

神经网络由层组成。这些层通过突触连接。突触包含构成神经网络记忆的权重。某些层还包含阈值，这些阈值也对神经网络的记忆有所贡献。阈值和权重共同构成了神经网络的长期记忆。网络还可以包含上下文层。上下文层用于形成短期记忆。

Encog 支持多种不同的层类型。然而，这些层根据其在神经网络中的位置分为三组。输入层接受来自外部的输入。隐藏层接受来自输入层的数据以进行进一步处理。输出层获取来自输入层或最终隐藏层的数据，并将其呈现给外部世界。

本章以 XOR 运算符作为示例。XOR 运算符常被用作神经网络的简单“Hello World”应用程序。XOR 运算符提供了一个非常简单的模式，大多数神经网络都可以轻松学习。了解如何为神经网络构建数据非常重要。神经网络既接受也返回浮点数数组。

本章介绍了层和突触。您了解了如何使用它们来构建一个简单的神经网络。下一章将大大扩展层和突触的内容。您将看到如何使用 Encog 提供的各种层和突触类型来构建神经网络。

## 复习问题

1. 解释输入层、输出层和隐藏层的作用。

2. 神经网络的输入采用什么形式？神经网络的输出采用什么形式？

3. 神经网络如何实现长期记忆？神经网络如何实现短期记忆？

4. Encog 在何处存储权重矩阵值？Encog 在何处存储阈值？

5. Encog 神经网络的最佳“通用”训练方法是什么？

## 术语

- 人工智能
- 人工神经网络
- 生物神经网络
- 黑盒
- 上下文层
- Encog
- Encog 文件
- Encog 工作台
- 错误率
- 前馈神经网络
- 隐藏层
- 输入层
- 迭代
- 层
- LGPL
- 长期记忆
- 神经网络
- 输出层
- 循环神经网络
- 弹性反向传播
- 短期记忆
- 突触
- 训练
- 训练集
- XOR 运算符

# 第 2 章：构建 Encog 神经网络

- 什么是层和突触？
- Encog 层类型
- Encog 突触类型
- 神经网络属性
- 神经网络逻辑
- 使用层和突触构建

Encog 神经网络由层、突触、属性和逻辑定义组成。在本章中，我们将考察 Encog 支持的各种层和突触类型。您将看到如何组合层和突触类型来创建各种神经网络类型。

## 什么是层和突触？

层是一组相似神经元的集合。层中的所有神经元必须与该层中的其他神经元共享完全相同的特征。层接受一个参数，指定该层应包含多少个神经元。层持有一个阈值数组。层中的每个神经元都有一个阈值。阈值连同权重矩阵共同构成了神经网络的长期记忆。某些层还持有构成神经网络短期记忆的上下文值。

突触用于连接一个层到另一个层。突触包含神经网络使用的权重矩阵。权重矩阵保存了由该突触连接的两个层中每个神经元之间的连接值。

每个 Encog 神经网络都包含一个神经逻辑类。该类定义了神经网络如何处理其层和突触。神经逻辑类必须实现 INeuralLogic 接口。每个 Encog 神经网络都必须有一个基于 INeuralLogic 的逻辑类。如果没有这样的类，网络将无法处理传入的数据。INeuralLogic 类使 Encog 能够与多种神经网络类型兼容。

某些 INeuralLogic 类需要特定的层类型。为了让 INeuralLogic 类找到这些层，必须对层进行标记。标记允许为神经网络中的任何层分配类型。并非所有层都需要标记。

神经网络属性存储在名称-值对的集合中。它们存储在简单的 IDictionary 结构中。某些 INeuralLogic 类需要设置特定参数才能运行。这些参数存储在神经网络属性中。

神经网络由层和突触构成。Encog 提供了多种不同的层和突触类型。本章将介绍所有 Encog 层类型和突触类型。我们将从考察 Encog 层类型开始。

## 了解 Encog 层

Encog 总共使用三种不同的层类型。在本节中，我们将考察每种层类型。这三种层类型都实现了 ILayer 接口。随着 Encog 添加更多层类型，它们也将支持 ILayer 接口。我们将从考察 ILayer 接口开始。

## 使用层接口

ILayer 接口定义了所有层都必须支持的许多重要方法。此外，大多数 Encog 层实现一个用于初始化该独特层类型的构造函数。清单 2.1 显示了 ILayer 接口。

### 清单 2.1：层接口

```
public interface ILayer : ICloneable, IEncogPersistedObject
{
    void AddNext(ILayer next);
    void AddNext(ILayer next, SynapseType type);
    void AddSynapse(ISynapse synapse);
    INeuralData Compute(INeuralData pattern);

    IActivationFunction ActivationFunction
    {
        get;
    }
```





```csharp
set;
}

int NeuronCount
{
    get;
    set;
}

IList<ISynapse> Next
{
    get;
}

ICollection<ILayer> NextLayers
{
    get;
}

double[] Threshold
{
    get;
    set;
}

int X
{
    get;
    set;
}

int Y
{
    get;
    set;
}

int ID
{
    get;
    set;
}

bool HasThreshold
{
    get;
}

bool IsConnectedTo(ILayer layer);
void Process(INeuralData pattern);
INeuralData Recur();
}
```

可以看到，创建一个层需要实现许多方法。我们将回顾其中一些更重要的方法。

**AddNext** 方法用于将另一层连接到此层。下一层通过 **ISynapse** 进行连接。**AddNext** 方法有两个重载。第一个重载允许您仅指定下一层，并会自动创建一个 **WeightedSynapse** 来连接新层。第二个重载允许您指定下一层，并使用 **SynapseType** 枚举来指定希望用于连接两层的突触类型。此外，**AddSynapse** 方法允许您直接传入一个已创建的 **ISynapse**。

可以调用 **Next** 属性来获取用于连接到下一层的 **ISynapse** 对象的 **IList**。此外，可以使用 **NextLayers** 属性来确定此 **ILayer** 连接到了哪些层。要查看此 **Layer** 是否连接到另一个特定的 **ILayer**，请调用 **IsConnectedTo** 方法。

**Threshold** 属性允许访问此层的阈值。阈值是随神经网络训练而变化的数值，与权重矩阵值一起，它们构成了神经网络的长期记忆。并非所有层都有阈值：**HasThreshold** 属性可用于确定某层是否具有阈值。

**Activation** 属性允许访问激活函数。激活函数是用于缩放神经元层输出的数学函数。Encog 支持多种不同的激活函数。激活函数将在下一章中进行更详细的介绍。

最后，提供了 **Compute** 方法，它应用激活函数并执行计算此层输出所需的任何其他内部处理。通常您不会直接调用 **Compute**，而是会调用此层所附加的 **INetwork** 上的 **Compute** 方法，它将为其各个层调用相应的 **Compute** 函数。

## 使用基本层

**BasicLayer** 实现了 **ILayer** 接口。**BasicLayer** 类有两个主要用途。首先，许多类型的神经网络可以完全由 **BasicLayer** 对象构建，因为它本身是一个非常有用的层。其次，**BasicLayer** 提供了一些其他层所需的基本功能。因此，Encog 中的一些其他层子类都基于 **BasicLayer** 类。

**BasicLayer** 构造函数的最基本形式接受一个整数参数，用于指定此层将拥有多少个神经元。此构造函数创建一个使用阈值和双曲正切函数作为激活函数的层。例如，以下代码创建三个层，神经元数量各不相同。

```
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(2));
network.AddLayer(new BasicLayer(6));
network.AddLayer(new BasicLayer(1));
network.Structure.FinalizeStructure();
network.Reset();
```

如果您希望对层有更多控制，可以使用更高级的构造函数。以下构造函数允许您指定激活函数，以及应使用的阈值。

```
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(new ActivationSigmoid(),true,2));
network.AddLayer(new BasicLayer(new ActivationSigmoid(),true,6));
network.AddLayer(new BasicLayer(new ActivationSigmoid(),true,1));
network.Structure.FinalizeStructure();
network.Reset();
```

上述代码创建的网络与前一段代码相同；不过，这里使用了 Sigmoid 激活函数。**true** 参数表示应使用阈值。某些神经网络架构不使用阈值，而另一些则使用。随着您阅读本书的进展，将会看到既使用阈值又不使用阈值的网络。

**BasicLayer** 类在本书中用于多种神经网络类型。

## 使用上下文层

**ContextLayer** 类实现了一个上下文层。此层允许神经网络具有短期记忆。上下文层始终会记住馈送到它的最后一组输入值。这导致上下文层始终输出神经网络上一次运行时最初接收到的内容。这使得神经网络能够记住上一次运行时馈送到它的最后一组数据。上下文层始终滞后一次迭代。

上下文层通常与循环神经网络一起使用。循环神经网络不仅仅是向前馈送层。层会被连接回神经网络的流中。第 12 章“循环神经网络”将更详细地讨论循环神经网络。两种使用 **ContextLayer** 的神经网络类型是 Elman 神经网络和 Jordan 神经网络。Elman 和 Jordan 神经网络也将在第 12 章中介绍。以下代码段展示了如何创建 **ContextLayer**。

```
ILayer context = new ContextLayer(2);
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(1));
network.AddLayer(hidden = new BasicLayer(2));
hidden.AddNext(context, SynapseType.OneToOne);
context.AddNext(hidden);
network.AddLayer(new BasicLayer(1));
network.Structure.FinalizeStructure();
```

上述代码展示了与常规 **BasicLayer** 对象一起使用的 **ContextLayer**。上述神经网络中隐藏层的输出不仅会传递到输出层。隐藏层的输出也会馈送到 ContextLayer。使用 OneToOneSynapse 来馈送 ContextLayer。我们只希望上下文层记住隐藏层的输出；不需要任何处理。WeightedSynapse 从 ContextLayer 输出，因为我们确实需要额外的处理。我们希望神经网络能够从 ContextLayer 的输出中学习。

这些功能使 ContextLayer 对于识别输入数据序列非常有用。使用 ContextLayer 时，模式不再是互斥的。如果先向神经网络展示“模式 A”，然后展示“模式 B”，这与先展示“模式 B”大不相同。没有上下文层时，顺序就无关紧要了。

## 使用径向基函数层

RadialBasisFunctionLayer 对象实现了一个径向基函数（RBF）层。此层类型基于一个或多个 RBF 函数。径向基函数在图表中达到峰值，并在两侧迅速下降。最常见的径向基函数之一是高斯函数。高斯函数是 RadialBasisFunctionLayer 类的默认选项。您可以在图 2.1 中看到高斯函数。

### 图 2.1：高斯函数

![](img/ca527e33755705ea7936d7eb25387bb5_62_0.png)

上图显示了高斯函数的图表。通常会将多个高斯函数组合起来创建 **RadialBasisFunctionLayer**。图 2.2 显示了在 Encog Workbench 中编辑的 **RadialBasisFunctionLayer**。在这里，您可以看到该层由多个高斯函数组成。

### 图 2.2：Encog Workbench 中的 RBF 层

![](img/ca527e33755705ea7936d7eb25387bb5_63_0.png)

以下代码段展示了作为 RBF 神经网络一部分的 **RadialBasisFunctionLayer**。

```
RadialBasisFunctionLayer rbfLayer;
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(new ActivationLinear(),false,2));
network.AddLayer(rbfLayer = new RadialBasisFunctionLayer(4),
SynapseType.Direct);
network.AddLayer(new BasicLayer(1));
network.Structure.FinalizeStructure();
network.Reset();
rbfLayer.RandomizeGaussianCentersAndWidths(0, 1);
```

从上述代码可以看出，RBF 层被用作两个 **BasicLayer** 对象之间的隐藏层。RBF 层将在第 14 章“常见神经网络模式”中进行更详细的讨论。





## 理解 Encog 突触

在上一节中，您了解到神经网络是由层组成的。突触用于连接这些层。Encog 支持多种不同的突触类型。突触用于在神经网络的各层之间传递信息。突触主要在神经元的连接方式以及信息在层间流动时应进行何种处理方面有所不同。

Encog 支持的某些突触类型使用权重矩阵。权重矩阵允许源层中每个神经元与目标神经元层之间的连接具有加权连接。通过调整这些权重中的每一个，神经网络可以学习。

在下一节中，您将了解 Encog 支持的突触类型。Encog 使用的任何突触都必须支持 ISynapse 接口。该接口将在下一节中讨论。

## 突触接口

ISynapse 接口定义了类作为突触发挥作用所必须支持的所有基本方法。ISynapse 接口如清单 2.2 所示。

### 清单 2.2：突触接口

```
public interface ISynapse : IEncogPersistedObject
{
 INeuralData Compute(INeuralData input);

 ILayer FromLayer
 {
 get;
 set;
 }

 int FromNeuronCount
 {
 get;
 }

 Matrix.Matrix WeightMatrix
 {
 get;
 set;
 }

 int MatrixSize
 {
 get;
 }

 ILayer ToLayer
 {
 get;
 set;
 }

 int ToNeuronCount
 {
 get;
 }

 SynapseType SynapseType
 {
 get;
 }

 bool IsSelfConnected
 {
 get;
 }

 bool IsTeachable
 {
 get;
 }
}
```

如您所见，创建突触必须实现许多方法。我们将回顾其中一些更重要的方法。

**FromLayer** 和 **ToLayer** 属性可用于查找神经突触的源层和目标层。**IsSelfConnected** 也可用于确定突触是否创建自连接层。Encog 也支持自连接层。如果层具有自连接突触，则该层是自连接的。自连接突触是指“源层”和“目标层”为同一层的突触。

WeightMatrix 属性允许访问神经网络的权重矩阵。具有权重矩阵的神经网络是“可教的”，IsTeachable 方法将返回 true。还可以调用 MatrixSize 属性来确定权重矩阵的大小。

最后，提供了 Compute 方法，用于应用任何特定于突触的转换，例如权重矩阵。您通常不会直接调用 Compute，而是会调用该层所附加的 INetwork 上的 Compute 方法，它将为其各个突触调用相应的 Compute 函数。

## 构建突触

通常，突触会在后台简单地创建，程序员甚至不清楚正在创建哪种类型的突触。BasicNetwork 类的 AddLayer 方法在每次向神经网络添加新层时会自动创建一个新的 WeightedSynapse。

BasicNetwork 类的 AddLayer 方法隐藏了相当多的复杂性。但是，了解实际发生了什么以及如何创建突触是有用的。以下代码行将展示如何“从头开始”创建神经网络，其中创建神经网络所需的每个对象都是手动创建的。第一步是创建一个 BasicNetwork 对象来保存层。

```
network = new BasicNetwork();
```

接下来，我们创建三个层。隐藏层、输入层和输出层都已创建。

```
ILayer inputLayer = new BasicLayer(new ActivationSigmoid(),
true,2);
ILayer hiddenLayer = new BasicLayer(
new ActivationSigmoid(),true,2);
ILayer outputLayer = new BasicLayer(
new ActivationSigmoid(),true,1);
```

需要两个突触来连接这三个层。一个突触保存输入到隐藏层。第二个突触保存隐藏层到输出层。以下代码行创建这些突触。

```
ISynapse synapseInputToHidden = new
WeightedSynapse(inputLayer,hiddenLayer);
ISynapse synapseHiddenToOutput = new
WeightedSynapse(hiddenLayer,outputLayer);
```

然后可以将这些突触添加到它们源自的两个层中。

```
inputLayer.Next.Add(synapseInputToHidden);
hiddenLayer.Next.Add(synapseHiddenToOutput);
```

应该告知 BasicNetwork 对象哪个是输入层和输出层。最后，应最终确定网络结构并重置权重矩阵和阈值。

```
network.TagLayer(BasicNetwork.TAG_INPUT, " inputLayer");
network.TagLayer(BasicNetwork.TAG_OUTPUT, outputLayer);
network.Structure.FinalizeStructure();
network.Reset();
```

本节将讨论 Encog 支持的不同类型的突触。我们将从加权突触开始。

## 使用 WeightedSynapse 类

加权突触可能是 Encog 中最常用的突触类型。WeightedSynapse 类被许多不同的神经网络架构使用。任何需要学习突触的地方，WeightedSynapse 类都是一个不错的选择。WeightedSynapse 将源层中的每个神经元与目标层中的每个神经元连接起来。图 2.3 显示了加权突触的图示。

### 图 2.3：加权突触

![](img/ca527e33755705ea7936d7eb25387bb5_68_0.png)

这是 Encog 的默认突触类型。要创建加权突触对象，通常只需向网络添加一个层。默认突触类型是加权突触。您也可以使用以下代码行构建加权突触对象。

```
ISynapse synapse = new WeightedSynapse(from,to);
```

加权突触创建后，可以将其添加到源层目标的下一个集合中。

## 使用无权突触

无权突触的工作方式与加权突触非常相似。主要区别在于无权突触中没有权重。它在源层中的每个神经元与目标层中的每个其他神经元之间提供连接。图 2.4 显示了无权突触。

### 图 2.4：无权突触

![](img/ca527e33755705ea7936d7eb25387bb5_68_1.png)

无权突触在 WeightlessSynapse 类中实现。以下代码行将构建一个无权突触。

```
ISynapse synapse = new WeightlessSynapse(from,to);
```

当您希望完全连接两个层，但希望信息不经修改地传递到目标层时，使用无权突触。无权突触是不可教的。

## 使用一对一突触

一对一突触的工作方式与无权突触非常相似。像无权突触一样，一对一突触不包含任何权重值。主要区别在于源层中的每个神经元都连接到目标层中的相应神经元。每个神经元仅连接到另一个神经元。因此，一对一突触要求源层和目标层具有相同数量的神经元。图 2.5 显示了一对一突触。

### 图 2.5：一对一突触

![](img/ca527e33755705ea7936d7eb25387bb5_69_0.png)

以下代码段展示了如何构建使用一对一层的神经网络。一对一层与上下文层配合使用。

```
ILayer context = new ContextLayer(2);
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(1));
network.AddLayer(hidden = new BasicLayer(2));
hidden.AddNext(context, SynapseType.OneToOne);
context.AddNext(hidden);
network.AddLayer(new BasicLayer(1));
network.Structure.FinalizeStructure();
```

一般来说，一对一突触用于将层的输出值直接馈送到上下文层。但是，它可以用于任何您希望将一个层的输出副本发送到另一个大小相同的层的场景。

## 使用直接突触

当您希望将源的完整输出副本发送到目标中的每个神经元时，直接突触很有用。大多数层不是设计为接受来自每个源神经元的数组，因此直接突触可用的层数量有限。目前，唯一支持 DirectSynapse 的 Encog 层类型是 RadialBasisFunctionLayer 类。图 2.6 显示了直接突触的工作原理。

### 图 2.6：直接突触

![](img/ca527e33755705ea7936d7eb25387bb5_70_0.png)

以下代码段展示了如何使用 DirectSynapse。

```
RadialBasisFunctionLayer rbfLayer;
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(
new ActivationLinear(), false, 2));
network.AddLayer(rbfLayer = new RadialBasisFunctionLayer(4),
SynapseType.Direct);
network.AddLayer(new BasicLayer(1));
network.Structure.FinalizeStructure();
```



```
network.Reset();
rbfLayer.RandomizeGaussianCentersAndWidths(0, 1);
```

由此可见，DirectSynapse 正在被用来向 RadialBasisFunctionLayer 提供输入。

## 理解神经逻辑

每个 Encog 神经网络都必须包含一个神经逻辑类。INeuralLogic 类定义了神经网络将如何处理其层和突触。所有神经逻辑类都必须实现 INeuralLogic 接口。默认情况下，BasicNetwork 类将使用 SimpleRecurrentLogic 逻辑类。该类可用于前馈网络和简单循环网络。由于这些是使用最广泛的神经网络类型之一，因此选择 SimpleRecurrentLogic 类作为默认类。

接下来的几个部分将总结 Encog 提供的网络逻辑类。

## ART1Logic 类

ART1Logic 类用于实现自适应共振理论神经网络。自适应共振理论（ART）是由斯蒂芬·格罗斯伯格和盖尔·卡彭特开发的一种神经网络。ART 神经网络有多个版本，分别编号为 ART-1、ART-2 和 ART-3。ART 神经网络的训练使用受监督或无监督学习算法，具体取决于所使用的 ART 版本。ART 神经网络用于模式识别和预测。Encog 目前支持 ART1。

要使用 Encog 创建 ART1 神经网络，应使用 ART1Logic 类。ART1 神经网络的示例将在第 14 章“常见神经网络模式”中提供。

## BAMLogic 类

BAMLogic 类用于实现双向联想记忆（BAM）网络。BAM 网络是巴特·科斯科于 1988 年开发的一种神经网络。BAM 是一种循环神经网络，其工作原理类似，并允许将不同长度的模式双向映射到其他模式。这使其几乎可以充当双向哈希映射。在训练期间，BAM 网络会输入模式对。每个模式的两半不必长度相同。但是，所有模式必须具有相同的总体结构。BAM 网络可以在任一侧输入失真的模式，并将尝试映射到正确的值。

## BoltzmannLogic 类

**BoltzmannLogic** 类用于实现玻尔兹曼机神经网络。玻尔兹曼机是杰弗里·辛顿和特里·塞杰诺夫斯基开发的一种神经网络。它与霍普菲尔德神经网络看起来相同，只是其输出包含随机性。存在一个温度值，它会影响神经网络的输出。随着温度的降低，随机性也会降低。这称为模拟退火。玻尔兹曼网络通常以无监督模式进行训练。但是，可以使用受监督训练来改进玻尔兹曼机识别的内容。

要使用 Encog 创建玻尔兹曼机神经网络，应使用 **BoltzmannLogic** 类。玻尔兹曼神经网络的示例将在第 12 章“循环神经网络”中提供。

## FeedforwardLogic 类

要使用 Encog 创建前馈网络，应使用 **FeedforwardLogic** 类。也可以使用 **SimpleRecurrentLogic** 类来代替 **FeedforwardLogic** 类；但是，网络运行速度会更慢。如果没有循环回路，应使用更简单的 **FeedforwardLogic** 类。

前馈神经网络，或称感知机，是一种由沃伦·麦卡洛克和瓦尔特·皮茨在 20 世纪 40 年代首次描述的神经网络。前馈神经网络及其变体是最广泛使用的神经网络形式。前馈神经网络通常使用反向传播训练技术进行训练，尽管还有其他更先进的训练技术，例如弹性反向传播。前馈神经网络使用从输入层到零个或多个隐藏层，最后到输出层的加权连接。它适用于多种类型的问题。前馈神经网络在本书中经常使用。

## HopfieldLogic 类

要使用 Encog 创建霍普菲尔德神经网络，应使用 HopfieldLogic 类。约翰·霍普菲尔德博士于 1979 年开发了霍普菲尔德神经网络。Hopfield 网络是一种单层循环神经网络。Hopfield 网络始终维护一个“当前状态”，即神经网络的当前输出。Hopfield 神经网络还具有一个能量属性，其计算方式与玻尔兹曼机的温度属性完全相同。Hopfield 网络针对多个模式进行训练。Hopfield 网络的状态将朝向最接近的模式移动，从而“识别”该模式。随着 Hopfield 网络朝向其中一个模式移动，能量会降低。

要使用 Encog 创建霍普菲尔德神经网络，应使用 HopfieldLogic 类。霍普菲尔德神经网络的示例将在第 12 章“循环神经网络”中提供。

## SimpleRecurrentLogic 类

要创建某些层连接到上下文层（这些上下文层又连接回前面层）的神经网络，应使用 SimpleRecurrentLogic 类。Elman 和 Jordan 神经网络是可使用 SimpleRecurrentLogic 类的网络示例。SimpleRecurrentLogic 类也可用于实现简单的前馈神经网络，但是，FeedforwardLogic 类执行速度更快。

要使用 Encog 创建 Elman 或 Jordan 类型的神经网络，应使用 SimpleRecurrentLogic 类。第 12 章“循环神经网络”中将提供多个循环神经网络示例。

## SOMLOGIC 类

要使用 Encog 创建自组织映射，应使用 **SOMLOGIC** 类。自组织映射（SOM）是特韦沃·科霍宁引入的一种神经网络类型。SOM 用于将数据分类到各个组中。

要使用 Encog 创建 SOM 神经网络，应使用 **SOMLOGIC** 类。SOM 神经网络的示例将在第 9 章“无监督训练方法”中提供。

## 理解属性和标签

**BasicNetwork** 类还提供属性和标签，以满足不同神经网络逻辑类型的独特需求。属性提供一组神经逻辑可以访问的名称-值对。这就是你设置关于神经网络应如何运行的属性的方式。标签允许识别单个层。某些神经网络逻辑类型会以不同方式影响层。层标签允许神经网络逻辑知道哪个层是哪个。

以下代码显示为 ART1 网络设置了多个属性。

```
BasicNetwork network = new BasicNetwork();
network.SetProperty(ARTLogic.PROPERTY_A1, 1);
network.SetProperty(ARTLogic.PROPERTY_B1, 2);
network.SetProperty(ARTLogic.PROPERTY_C1, 3);
network.SetProperty(ARTLogic.PROPERTY_D1, 4);
```

第一个参数指定属性的名称。神经网络逻辑类将为其所需的属性定义常量。属性的名称是一个字符串。

以下代码显示对两个网络层进行了标记。

```
network.TagLayer(BasicNetwork.TAG_INPUT, layerF1);
network.TagLayer(BasicNetwork.TAG_OUTPUT, layerF2);
network.TagLayer(ART1Pattern.TAG_F1, layerF1);
network.TagLayer(ART1Pattern.TAG_F2, layerF2);
```

这里正在将多个标签应用于 layerF1 和 layerF2 层。一个层可以有多个标签；但是，单个标签只能应用于一个层。

**BasicNetwork** 类不维护层列表。层实际“加入”神经网络的唯一方式是通过打标签，或通过突触连接到已经打标签的层。

## 使用层和突触构建

你现在已熟悉 Encog 支持的所有层和突触类型。现在将简要介绍使用这些神经网络类型构建人工神经网络（ANN）。你将看到如何构建多种神经网络类型。它们将用于解决与 XOR 运算符相关的问题。目前，XOR 运算符足以作为几种神经网络架构的入门。随着书籍的推进，我们将看到更有趣的示例。我们将从前馈神经网络开始。

## 创建前馈神经网络

前馈神经网络是目前仍在常用的最古老的神经网络类型之一。前馈神经网络也称为感知机。前馈神经网络的工作原理是在输入层和输出层之间夹持一个或多个隐藏层。图 2.7 显示了 Encog Workbench 中的前馈神经网络图。





### 图 2.7：前馈神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_76_0.png)

清单 2.3 展示了一个简单的示例，演示前馈神经网络学习识别 XOR 算子。

### 清单 2.3：简单的 XOR 前馈神经网络

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Layers;
using Encog.Neural.Activation;
using Encog.Neural.Data.Basic;
using Encog.Neural.NeuralData;
using Encog.Neural.Networks.Training;
using Encog.Neural.Data;
using Encog.Neural.Networks.Training.Propagation.Resilient;
using ConsoleExamples.Examples;

namespace Encog.Examples.XOR.Resilient
{
    public class XORResilient : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(XORResilient),
                    "xor-rprop",
                    "XOR Operator with Resilient Propagation",
                    "Use RPROP to learn the XOR operator.");
                return info;
            }
        }

        public static double[][] XOR_INPUT = {
            new double[2] { 0.0, 0.0 },
            new double[2] { 1.0, 0.0 },
            new double[2] { 0.0, 1.0 },
            new double[2] { 1.0, 1.0 } };

        public static double[][] XOR_IDEAL = {
            new double[1] { 0.0 },
            new double[1] { 1.0 },
            new double[1] { 1.0 },
            new double[1] { 0.0 } };

        public void Execute(IExampleInterface app)
        {
            BasicNetwork network = new BasicNetwork();
            network.AddLayer(new BasicLayer(
                new ActivationSigmoid(), true, 2));
            network.AddLayer(new BasicLayer(
                new ActivationSigmoid(), true, 6));
            network.AddLayer(new BasicLayer(
                new ActivationSigmoid(), true, 1));
            network.Structure.FinalizeStructure();
            network.Reset();

            INeuralDataSet trainingSet =
                new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);

            // train the neural network
            ITrain train = new ResilientPropagation(
                network, trainingSet);

            int epoch = 1;

            do
            {
                train.Iteration();
                Console.WriteLine("Epoch #" + epoch
                    + " Error:" + train.Error);
                epoch++;
            } while ((epoch < 5000) && (train.Error > 0.001));

            // test the neural network
            Console.WriteLine("Neural Network Results:");
            foreach (INeuralDataPair pair in trainingSet)
            {
                INeuralData output = network.Compute(pair.Input);
                Console.WriteLine(pair.Input[0] + "," + pair.Input[1]
                    + ", actual=" + output[0] + ",ideal=" + pair.Ideal[0]);
            }
        }
    }
}
```

从上面的清单可以看出，构建一个三层前馈神经网络非常简单。基本上，会创建三个新的 **基本层** 对象，并通过调用 **添加层** 方法将其添加到神经网络中。由于未指定突触类型，三层网络使用 **加权突触** 相互连接。

您会注意到，神经网络构建完成后，就会进行训练。在 Encog 中有多种训练神经网络的方法。训练是调整权重和阈值，使其产生所需输出的过程。本示例使用弹性反向传播（RPROP）训练。RPROP 是使用 Encog 训练大多数神经网络的最佳选择。对于某些特殊情况，其他一些训练类型可能更高效。

```
// train the neural network
ITrain train = new ResilientPropagation(
    network, trainingSet);
```

在设置好训练器后，我们需要循环进行多次迭代（或称为 epoch）。每次训练迭代都应降低神经网络的“误差”。误差是神经网络当前实际输出与所需输出之间的差异。

```
int epoch = 1;
do
{
    train.Iteration();
    Console.WriteLine("Epoch #" + epoch
    + " Error:" + train.Error);
    epoch++;
}
```

只要误差率大于 1%，就继续训练神经网络。

```
} while ((epoch < 5000) && (train.Error >= 0.001));
```

神经网络训练完成后，我们应该对其进行测试。为此，将用于训练神经网络的相同数据呈现给神经网络。以下代码实现此功能。

```
Console.WriteLine("Neural Network Results:");
foreach (INeuralDataPair pair in trainingSet)
{
    INeuralData output = network.Compute(pair.Input);
    Console.WriteLine(pair.Input[0] + "," + pair.Input[1]
    + ", actual=" + output[0] + ",ideal=" + pair.Ideal[0]);
}
```

这将产生以下输出：

```
Epoch #1 Error:0.9902997764512583
Epoch #2 Error:0.6762359214192293
Epoch #3 Error:0.49572129129302844
Epoch #4 Error:0.49279160045197135
Epoch #5 Error:0.5063357328001542
Epoch #6 Error:0.5024845674122553
Epoch #7 Error:0.4919515177527043
Epoch #8 Error:0.49157058621332506
Epoch #9 Error:0.48893664423510526
Epoch #10 Error:0.489770674206998456
Epoch #11 Error:0.4895238942630234
Epoch #12 Error:0.4870271073515729
Epoch #13 Error:0.48534672846811844
Epoch #14 Error:0.48377764859777757
Epoch #15 Error:0.48184530627656685
Epoch #16 Error:0.47980242878514856
Epoch #17 Error:0.47746641141708474
Epoch #18 Error:0.4748474362926616
Epoch #19 Error:0.47162728117571795
Epoch #20 Error:0.46807640808835427
...
Epoch #495 Error:0.010583637636670955
Epoch #496 Error:0.010748859630158925
Epoch #497 Error:0.010342203029249158
Epoch #498 Error:0.0099745501479827
Neural Network Results:
0.0,0.0, actual=0.00541822364461675,ideal=0.0
1.0,0.0, actual=0.9873413174817033,ideal=1.0
0.0,1.0, actual=0.9863636878918781,ideal=1.0
1.0,1.0, actual=0.007650291171204077,ideal=0.0
```

可以看出，误差率起初很高，并稳步下降。最后，将模式呈现给神经网络。可以看出，神经网络可以处理 XOR 算子。它产生的输出并非与训练时完全一致，但非常接近。值 0.0054 和 0.0076 非常接近零，正如 0.987 和 0.986 非常接近 1 一样。

对于此网络，我们使用与训练神经网络完全相同的数据进行测试。通常，这是一种非常糟糕的做法。您希望在神经网络未训练过的数据上对其进行测试。这样可以查看神经网络在从未处理过的新数据上的表现。然而，XOR 函数只有四种可能的组合，它们都代表网络必须训练的独特模式。本书后面介绍的神经网络不会将所有数据都用于训练。相反，它们将在从未呈现过的数据上进行测试。

## 创建自连接神经网络

我们现在将研究自连接神经网络。Hopfield 神经网络是自连接神经网络的一个很好示例。Hopfield 神经网络包含单层神经元。该层与自身相连。该层上的每个神经元都与同一层上的其他每个神经元相连。但是，没有两个神经元与自身相连。图 2.8 显示了在 Encog Workbench 中绘制的 Hopfield 神经网络图。

### 图 2.8：Hopfield 神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_81_0.png)

清单 2.4 展示了一个简单示例，演示 Hopfield 神经网络学习识别各种模式。

### 清单 2.4：Hopfield 神经网络

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using ConsoleExamples.Examples;
using Encog.Neural.NeuralData.Bipolar;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Logic;
using Encog.Neural.Networks.Pattern;

namespace Encog.Examples.Hopfield.Associate
{
    public class HopfieldAssociate : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(HopfieldAssociate),
                    "hopfield-associate",
                    "Hopfield Associate Patterns",
                    "Simple Hopfield neural network that learns to associate patterns.");
                return info;
            }
        }

        public const int HEIGHT = 10;
```



public const int WIDTH = 10;

private IExampleInterface app;

public String[][] PATTERN = {
new String[WIDTH] {
" O O O O O ",
" O O O O O",
" O O O O O",
" O O O O O",
" O O O O O",
" O O O O O",
" O O O O O",
" O O O O O",
" O O O O O",
" O O O O " },

new String[WIDTH] {
" O O O O O ",
" O O O O O",
" O O O O ",
" O O O O ",
" O O O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
" O O O O " },

new String[WIDTH] {
"#####",
"#####",
"#####",
"#####",
"#####",
"#####",
" OOOO",
" OOOO",
" OOOO",
" OOOO",
" OOOO " },

new String[WIDTH] {
" O O O O ",
" O O O O ",
" O O O O ",
" O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
},
};

public String[][] PATTERN2 = {
new String[WIDTH] {
"",
"",
"",
"",
"",
"",
"",
"",
" O O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
" O O O O ",
},
new String[WIDTH] {
"OOO O O",
" O O O O",
" O O O O",
" OOO O ",
"OO O OOO",
"O O OOO O",
"O O O O O",
"O O O O O",
"O O O O O",
" O O O O ",
" O O OOO ",
},
new String[WIDTH] {
"OOOOO ",
"O   O OOO   ",
"O   O O O   ",
"O   O O O   ",
"OOOOO   O   ",
"   O   OOOOO",
"   OOO   O   ",
"   O   O   O",
"   O   O   O",
"   OOO   OOO"
},
new String[WIDTH] {
"O   OOO   O",
"OO   OOO   ",
"OOO   OOOO ",
"OOOO   OOOO",
"   OOOO   O",
"   OOO   OO",
"   O   OOO ",
"   O   OOO ",
"   OOO   O ",
"   OOO   OOO"
},
new String[WIDTH] {
"OOOOOOOOOOO",
"O   O   O   ",
"O   O   O   ",
"O   O   O   ",
"O   O   O   ",
"O   OO   O   ",
"O   O   O   ",
"O   O   O   ",
"O   O   O   ",
"OOOOOOOOOOO"
} };

public BiPolarNeuralData ConvertPattern(
String[][] data, int index)
{
int resultIndex = 0;
BiPolarNeuralData result =
new BiPolarNeuralData(WIDTH * HEIGHT);
for (int row = 0; row < HEIGHT; row++)
{
for (int col = 0; col < WIDTH; col++)
{
char ch = data[index][row][col];
result.SetBoolean(resultIndex++, ch == 'O');
}
}
return result;
}

public void Display(
    BiPolarNeuralData pattern1, BiPolarNeuralData pattern2)
{
    int index1 = 0;
    int index2 = 0;

    for (int row = 0; row < HEIGHT; row++)
    {
        StringBuilder line = new StringBuilder();

        for (int col = 0; col < WIDTH; col++)
        {
            if (pattern1.GetBoolean(index1++))
                line.Append('O');
            else
                line.Append(' ');
        }

        line.Append(" -> ");

        for (int col = 0; col < WIDTH; col++)
        {
            if (pattern2.GetBoolean(index2++))
                line.Append('O');
            else
                line.Append(' ');
        }

        Console.WriteLine(line.ToString());
    }
}

public void Evaluate(BasicNetwork hopfield,
    String[][] pattern)
{
    HopfieldLogic hopfieldLogic =
        (HopfieldLogic)hopfield.Logic;

    for (int i = 0; i < pattern.Length; i++)
    {
        BiPolarNeuralData pattern1 = ConvertPattern(pattern, i);
        hopfieldLogic.CurrentState = pattern1;
        int cycles = hopfieldLogic.RunUntilStable(100);
        BiPolarNeuralData pattern2 =
        (BiPolarNeuralData)hopfieldLogic.CurrentState;
        Console.WriteLine("Cycles until stable(max 100): "
        + cycles + ", result=");
        Display(pattern1, pattern2);
        Console.WriteLine("-----------------------------------");
    }
}

public void Execute(IExampleInterface app)
{
this.app = app;
HopfieldPattern pattern = new HopfieldPattern();
pattern.InputNeurons = WIDTH * HEIGHT;
BasicNetwork hopfield = pattern.Generate();
HopfieldLogic hopfieldLogic =
(HopfieldLogic)hopfield.Logic;
for (int i = 0; i < PATTERN.Length; i++)
{
hopfieldLogic.AddPattern(ConvertPattern(PATTERN, i));
}
Evaluate(hopfield, PATTERN);
Evaluate(hopfield, PATTERN2);
}

Hopfield示例首先通过创建一个**霍普菲尔德模式**类。模式类允许自动构建常见类型的神经网络。您只需提供希望创建的神经网络类型的参数，模式将负责设置层、突触、参数和标签。

```
HopfieldPattern pattern = new HopfieldPattern();
```

这个Hopfield神经网络将用于识别图形模式。这些图形模式映射到网格上。输入神经元的数量将是网格中的单元格总数。即宽度乘以高度。

```
pattern.InputNeurons = WIDTH * HEIGHT;
```

Hopfield模式所需的输入非常少，仅需输入神经元的数量。其他模式将需要更多参数。既然**霍普菲尔德模式**已获得所需的一切，即可调用**生成**方法来创建神经网络。

```
BasicNetwork hopfield = pattern.Generate();
```

获取Hopfield网络的逻辑对象。

```
HopfieldLogic hopfieldLogic = (HopfieldLogic)hopfield.Logic;
```

逻辑类用于添加神经网络将要训练的模式。这与上一节中看到的训练类似，只不过对于简单的Hopfield神经网络来说，速度快得多。

```
for (int i = 0; i < PATTERN.Length; i++) {
    hopfieldLogic.AddPattern(ConvertPattern(PATTERN, i));
}
```

既然网络已被"训练"，我们将对其进行测试。就像上一节一样，我们将使用与训练时相同的数据来评估神经网络。

```
Evaluate(hopfield, PATTERN);
```

然而，除了网络已接触过的数据外，我们还将展示新数据。这些新数据是网络训练数据的失真图像。即使模式发生了失真，网络也应能够识别它们。

```
Evaluate(hopfield, PATTERN2);
```

以下显示了Hopfield神经网络的输出。如您所见，Hopfield神经网络首先接收其训练过的模式。Hopfield网络只是回显这些模式。接下来，Hopfield神经网络接收其训练过的模式的失真版本。如下面的代码片段所示，Hopfield神经网络仍能识别这些值。

```
Cycles until stable(max 100): 1, result=
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
```

```
Cycles until stable(max 100): 1, result=
OO OO OO -> OO OO OO
OO OO OO -> OO OO OO
  OO OO   ->   OO OO
OO OO OO -> OO OO OO
OO OO OO -> OO OO OO
  OO OO   ->   OO OO
OO OO OO -> OO OO OO
OO OO OO -> OO OO OO
```

```
Cycles until stable(max 100): 1, result=
OOOOOO -> OOOOOO
OOOOOO -> OOOOOO
OOOOOO -> OOOOOO
OOOOOO -> OOOOOO
OOOOOO -> OOOOOO
  OOOOOO   ->   OOOOOO
  OOOOOO   ->   OOOOOO
  OOOOOO   ->   OOOOOO
  OOOOOO   ->   OOOOOO
  OOOOOO   ->   OOOOOO
```

```
Cycles until stable(max 100): 1, result=
O O O O O -> O O O O O
O   O   O -> O   O   O
O O O O O -> O O O O O
O   O   O -> O   O   O
O   O   O -> O   O   O
O O O O O -> O O O O O
O   O   O -> O   O   O
O O O O O -> O O O O O
O   O   O ->   O   O
```

```
Cycles until stable(max 100): 1, result=
OOOOOOOOOO -> OOOOOOOOOO
```

```
Cycles until stable(max 100): 1, result=
O O O O O O -> O O O O O
O O O O O O O -> O O O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O -> O O O O O
O O O O O O O -> O O O O O O O
O O O O O O O -> O O O O O O O
O O O O O O -> O O O O O O
OOOOOOOOOO -> OOOOOOOOOO
-> OOOOOOOOOO
```

```
Cycles until stable(max 100): 2, result=
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
-> O O O O O
```

-----------------------------------

```
Cycles until stable(max 100): 2, result=
OOO O O O O -> OO OO OO
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
O O O O O O -> O O O O O O
OOOOOO -> OOOOOO
-> OOOOOO
-> OOOOOO
-> OOOOOO
-> OOOOOO
-> OOOOOO
```

-----------------------------------

```
Cycles until stable(max 100): 2, result=
OOOOO O O O -> OOOOO O O O
O O O O O O -> OOOOOO
O O O O O O -> OOOOOO
O O O O O O -> OOOOOO
O O O O O O -> OOOOOO
OOOOOO -> OOOOOO
-> OOOOOO
OOO O O O -> OOOOOO
OOO O O O -> OOOOOO
OOO O O O -> OOOOOO
OOO O O O -> OOOOOO
OOOOOO -> OOOOOO
```





```
Cycles until stable (max 100): 2, result=
o o o o o   ->   o   o   o   o
o o o o o   ->   o   o   o   o
o o o o o   ->   o   o   o   o
o o o   o o o   ->   o   o   o   o
o o o o   o o o   ->   o   o   o   o
o o o   o   o   ->   o   o   o   o
o   o o o o   ->   o   o   o   o
o o   o o o   ->   o   o   o   o
o o o   o o o   ->   o   o   o   o
o o o   o o o   ->   o   o   o   o
```

```
Cycles until stable (max 100): 2, result=
o o o o o o o o o o   ->   o o o o o o o o o o
o   o   o   ->   o   o o o o o   o
o   o   o   ->   o   o o o o o   o
o   o   o   ->   o   o   o   o   o
o o o   o   ->   o   o   o   o   o
o   o o   o   ->   o   o   o   o   o
o   o   o   ->   o   o   o o o o   o
o   o   o   ->   o   o o o o o o   o
o   o   o   ->   o   o o o o o o   o
o o o o o o o o o o   ->   o o o o o o o o o o
```

As you can see, the neural network can recognize the distorted values as well as those values with which it was trained. This is a much more comprehensive test than was performed in the previous section. This is because the network is evaluated with data that it has never seen before.

When the Hopfield neural network recognizes a pattern, it returns the pattern that it was trained with. This is called autoassociation.

The program code for the **求值** method will now be examined. This shows how to present a pattern to the neural network.

```
public void Evaluate(BasicNetwork hopfield,
 String[][] pattern)
 {
```

First the logic object is obtained.

```
HopfieldLogic hopfieldLogic =
(HopfieldLogic)hopfield.Logic;
```

Loop over all of the patterns and present each to the neural network.

```
for (int i = 0; i < pattern.Length; i++)
{
    BiPolarNeuralData pattern1 = ConvertPattern(pattern, i);
}
```

The pattern is obtained from the array and converted to a form that can be presented to the neural network. The graphic patterns are binary, either the pixel is on or it is off. To convert the image all displayed pixels are converted to the numbers. We are using bipolar numbers, so a display pixel is 1, a hidden pixel is -1.

The Hopfield neural network has a current state. The neurons will be at either 1 or -1 level. The current state of the Hopfield network is set to the pattern that we want to recognize.

```
hopfieldLogic.CurrentState = pattern1;
```

The Hopfield network will be run until it stabilizes. A Hopfield network will adjust its pattern until it no longer changes. At this point it has stabilized. The Hopfield neural network will stabilize on one of the patterns that it was trained on. The following code will run the Hopfield network until it stabilizes, up to 100 iterations.

```
int cycles = hopfieldLogic.RunUntilStable(100);
BiPolarNeuralData pattern2 =
(BiPolarNeuralData)hopfieldLogic.CurrentState;
```

Once the network's state has stabilized it is displayed.

```
Console.WriteLine("Cycles until stable (max 100): "
    + cycles + ", result=");
Display(pattern1, pattern2);
Console.WriteLine("-----------------------------------");
```

These are just a few of the neural network types that can be constructed with Encog. As the book progresses, you will learn many more.

## 章节摘要

Encog neural networks are made up of layers, synapses, properties and a neural logic class. This chapter reviewed each of these. A layer is a collection of similar neurons. A synapse connects one layer to another. Properties define unique qualities that one neural network type might have. The neural logic class defines how the output of the neural network should be calculated.

Activation functions are very important to neural networks. Activation functions scale the output from one layer before it reaches the next layer. The next chapter will discuss how Encog makes use of activation functions.

## 复习问题

- 1. Encog 层的用途是什么。
- 2. 什么是自联想？哪种 Encog 神经网络类型使用它。
- 3. 用于训练神经网络的相同数据是否应该用于评估它？为什么或为什么不？
- 4. 神经逻辑类的作用是什么？
- 5. 属性在 Encog 神经网络中用于什么？

## 术语

- 激活函数
- 自适应共振理论
- 自联想
- 基础层
- 双向联想记忆
- 玻尔兹曼机
- 直接突触
- Elman 神经网络
- Hopfield 神经网络
- 双曲正切激活函数
- Jordan 神经网络
- 层标记
- 网络模式
- 神经逻辑
- 神经网络逻辑
- 神经网络属性
- 一对一突触
- 模式
- 径向基激活函数
- 径向基函数
- 径向基函数层
- 自连接层
- Sigmoid 激活函数
- 阈值
- 权重矩阵
- 加权突触
- 无权突触

# 第 3 章：使用激活函数

- 激活函数
- 导数与反向传播训练
- 选择激活函数

Activation functions are used by many neural network architectures to scale the output from layers. Encog provides many different activation functions that can be used to construct neural networks. In this chapter you will be introduced to these activation functions.

## 激活函数的作用

Activation functions are attached to layers. They are used to scale data output from a layer. Encog applies a layer's activation function to the data that the layer is about to output. If you do not specify an activation function for BasicLayer, the hyperbolic tangent activation will be the defaulted. The following code creates several BasicLayer objects with a default hyperbolic tangent activation function.

```
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(2));
network.AddLayer(new BasicLayer(3));
network.AddLayer(new BasicLayer(1));
network.Structure.FinalizeStructure();
network.Reset();
```

If you would like to use an activation function other than the hyperbolic tangent function, use code similar to the following:

```
ActivationSigmoid a = new ActivationSigmoid();
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(a,true,2));
network.AddLayer(new BasicLayer(a,true,3));
network.AddLayer(new BasicLayer(a,true,1));
network.Structure.FinalizeStructure();
network.Reset();
```

The sigmoid tangent activation function is assigned to the variable a and passed to each of the AddLayer calls. The true value, that was also introduced, specifies that the BasicLayer should also have threshold values.

## 激活函数接口

All classes that are to serve as activation functions must implement the IActivationFunction interface. This interface is shown in Listing 3.1.

### 清单 3.1: IActivationFunction 接口

```csharp
public interface IActivationFunction : IEncogPersistedObject
{
    void ActivationFunction(double[] d);
    void DerivativeFunction(double[] d);
    bool HasDerivative
    {
        get;
    }
}
```

The actual activation function is implemented inside of the ActivationFunction method. The ActivationSIN class is a very simple activation function that implements the sine wave. You can see the ActivationFunction implementation below.

```csharp
public override void ActivationFunction(double[] d)
{
    for (int i = 0; i < d.Length; i++)
    {
        d[i] = BoundMath.Sin(d[i]);
    }
}
```

As you can see, the activation simply applies the sine function to the array of provided values. This array represents the output neuron values that the activation function is to scale. It is important that the function be given the entire array at once. Some of the activation functions perform operations such as averaging, that require seeing the entire output array.

You will also notice from the above code that a special class, named BoundMath, is used to calculate the sine. This causes "not a number" and "infinity" values to be removed. Sometimes during training, unusually large or small numbers may be generated. The BoundMath class is used to eliminate these values by binding them to either a very large or a very small number. The sine function will not create an out-of-bounds number, and BoundMath is used primarily for completeness.





然而，我们很快就会看到其他可能产生越界数字的函数。指数函数和根式函数尤其容易出现这种情况。一旦“非数字”（NaN）被引入神经网络，神经网络将不再产生有用的结果。因此，必须执行边界检查。

## 激活函数的导数

如果您希望将激活函数与反向传播训练一起使用，则激活函数必须具有导数。反向传播训练将在第5章“反向传播训练”中详细介绍。导数由名为DerivativeFunction的函数计算。

```
public override void DerivativeFunction(double[] d)
{
    for (int i = 0; i < d.Length; i++)
    {
        d[i] = BoundMath.Cos(d[i]);
    }
}
```

DerivativeFunction的工作方式与ActivationFunction非常相似，传入一个值数组以进行计算。

## Encog激活函数

接下来的各节将介绍Encog支持的每种激活函数。在选择激活函数时，需要考虑几个因素。首先，您使用的神经网络类型可能会决定必须使用的激活函数。其次，您应考虑是否希望使用反向传播来训练神经网络。反向传播训练需要提供导数的激活函数。您还必须考虑将要处理的数字范围。这是因为某些激活函数仅处理正数或特定范围内的数字。

### ActivationBiPolar

**ActivationBiPolar**激活函数用于需要双极数的神经网络。双极数要么是**true**，要么是**false**。**true**值由双极值1表示；**false**值由双极值-1表示。双极激活函数确保传入的任何数字都为-1或1。**ActivationBiPolar**函数通过以下代码实现此功能：

```
if (d[i] > 0)
{
    d[i] = 1;
}
else
{
    d[i] = -1;
}
```

如您所见，此激活函数的输出仅限于-1或1。这种激活函数用于需要从一层到下一层输出双极值的神经网络。双极没有导数函数，因此此激活函数不能用于反向传播训练。

### ActivationCompetitive

**ActivationCompetitive**函数用于强制仅让一组选定的神经元获胜。获胜者是输出最高的一组神经元。这些神经元的输出存储在传递给此函数的数组中。获胜神经元组的大小已定义。该函数首先确定获胜者。所有非获胜神经元将被设置为零。获胜者都将具有相同的值，即获胜输出之和的均等划分。

该函数首先创建一个数组，用于跟踪每个神经元是否已被选为获胜者之一。我们还统计迄今的获胜者数量。

```
bool[] winners = new bool[d.Length];
double sumWinners = 0;
```

首先，我们循环**maxWinners**次以找到该数量的获胜者。

```
for (int i = 0; i < this.maxWinners; i++)
{
    double maxFound = Double.MinValue;
    int winner = -1;
}
```

现在，我们必须找到一个获胜者。我们将遍历所有神经元输出，找到输出最高的一个。

```
for (int j = 0; j < d.Length; j++)
{
```

如果该神经元尚未获胜，并且具有最大输出，那么如果没有其他神经元具有更高的激活值，它可能是潜在的获胜者。

```
if (!(winners[j] && d[j] > maxFound))
{
    winner = j;
    maxFound = d[j];
}
}
```

保存已找到的获胜者之和，并将此神经元标记为获胜者。将其标记为获胜者将防止其再次被选中。获胜输出之和最终将在获胜者之间分配。

```
sumWinners += maxFound;
winners[winner] = true;
```

现在我们有了正确数量的获胜者，必须调整获胜者和非获胜者的值。所有非获胜者都将被设置为零。获胜者将共享所有获胜者所持有的值之和。

```
for (int i = 0; i < d.Length; i++)
{
    if (winners[i])
    {
        d[i] = d[i] / sumWinners;
    }
    else
    {
        d[i] = 0.0;
    }
}
```

这种激活函数可用于竞争性学习神经网络，例如自组织映射（Self Organizing Map）。此激活函数没有导数，因此不能用于反向传播训练。

### ActivationGaussian

ActivationGaussian函数基于高斯函数。高斯函数生成熟悉的钟形曲线。高斯函数的方程如方程3.1所示。

### 方程3.1：高斯函数

f(x) = a * e^(-(x-b)^2 / (2c^2))

有三个不同的常数被输入到高斯函数中。常数a表示曲线的峰值。常数b表示曲线的位置。常数c表示曲线的宽度。

### 图3.1：高斯函数的图像

![](img/ca527e33755705ea7936d7eb25387bb5_101_0.png)

高斯函数在C#中的实现如下。

```
return this.peak
     * BoundMath.Exp(-Math.Pow(x - this.center, 2)
     / (2.0 * this.width * this.width));
```

高斯激活函数不是常用的激活函数。但是，当需要对激活范围进行更精细的控制时，可以使用它。该曲线可以对齐以近似某些函数。

径向基函数层提供了更精细的控制程度，因为它可以与多个高斯函数一起使用。高斯函数有有效的导数；因此，高斯函数可以用于反向传播训练。径向基函数层在第14章“常见神经网络模式”中介绍。

### ActivationLinear

**ActivationLinear**函数实际上根本不是激活函数。它只是实现了线性函数。线性函数如方程3.2所示。

### 方程3.2：线性激活函数

```
f(x) = x
```

线性函数的图像是一条简单的直线，如图3.2所示。

### 图3.2：线性激活函数的图像

![](img/ca527e33755705ea7936d7eb25387bb5_103_0.png)

线性激活函数的C#实现非常简单。它什么都不做。输入按原样返回。

```
public void ActivationFunction(double[] d)
{
}
```

线性函数主要用于特定类型的没有激活函数的神经网络，例如自组织映射。线性激活函数的导数恒为1，因此可以用于反向传播训练。使用反向传播训练的前馈神经网络的输出层有时会使用线性层。

### ActivationLog

**ActivationLog**激活函数使用基于对数函数的算法。以下C#代码显示其计算方式。

```
if (d[i] >= 0)
{
    d[i] = BoundMath.Log(1 + d[i]);
}
else
{
    d[i] = -BoundMath.Log(1 - d[i]);
}
```

这会产生一条类似于双曲正切激活函数的曲线，该函数将在本章后面讨论。您可以在图3.3中看到对数激活函数的图像。

### 图3.3：对数激活函数的图像

![](img/ca527e33755705ea7936d7eb25387bb5_104_0.png)

对数激活函数可用于防止饱和。当给定一组输入时，如果神经网络的隐藏节点在大多数情况下输出约为1或-1，则认为该节点已饱和。这会显著减慢训练速度。因此，当使用双曲正切激活函数训练不成功时，对数激活函数是一种可能的选择。





如图 3.3 所示，对数激活函数涵盖正数和负数。这意味着它可以用于需要负数输出的神经网络。某些激活函数，例如 sigmoid 激活函数，只会产生正数输出。对数激活函数确实有导数，因此可以用于反向传播训练。

### ActivationSigmoid

**ActivationSigmoid** 激活函数仅应在预期正数输出时使用，因为 **ActivationSigmoid** 函数只会产生正数输出。**ActivationSigmoid** 函数的方程可见方程 3.3。

### 方程 3.3：ActivationSigmoid 函数

```
f(x) = \frac{1}{(1 + e^{-x})}
```

**ActivationSigmoid** 函数会将负数移入正数范围。如图 3.4 所示，这是 sigmoid 函数的图像。

### 图 3.4：ActivationSigmoid 函数图像

![](img/ca527e33755705ea7936d7eb25387bb5_106_0.png)

**ActivationSigmoid** 函数是前馈神经网络和简单循环神经网络的非常常见的选择。但是，必须确保训练数据不需要负数输出。如果需要负数，请考虑使用双曲正切激活函数。

### ActivationSIN

**ActivationSIN** 激活函数基于正弦函数。它不是一种常用的激活函数。但是，对于随时间周期性变化的某些数据，它有时很有用。**ActivationSIN** 函数的图像如图 3.5 所示。

### 图 3.5：SIN 激活函数图像

![](img/ca527e33755705ea7936d7eb25387bb5_107_0.png)

**ActivationSIN** 函数适用于负值和正值。此外，**ActivationSIN** 函数有导数，可以用于反向传播训练。

### ActivationSoftMax

**ActivationSoftMax** 激活函数会缩放所有输入值，使其总和等于 1。**ActivationSoftMax** 激活函数有时用作隐藏层激活函数。

激活函数首先对所有神经元输出的自然指数求和。

```
double sum = 0;
for (int i = 0; i < d.Length; i++)
{
    d[i] = BoundMath.Exp(d[i]);
    sum += d[i];
}
```

然后根据此总和对每个神经元的输出进行缩放。这会产生总和为 1 的输出。

```
for (int i = 0; i < d.Length; i++)
{
    d[i] = d[i] / sum;
}
```

**ActivationSoftMax** 通常用于神经网络的隐藏层或分类神经网络中。

### ActivationTANH

**ActivationTANH** 激活函数是一种使用双曲正切函数的激活函数。双曲正切激活函数可能是最常用的激活函数，因为它适用于负数和正数。双曲正切函数是 Encog 的默认激活函数。双曲正切激活函数的方程可见方程 3.4。

### 方程 3.4：双曲正切激活函数

```
f(x) = \frac{e^{2x} - 1}{e^{2x} + 1}
```

双曲正切激活函数接受正数和负数的事实可见于图 3.6，该图显示了双曲正切函数的图像。

### 图 3.6：双曲正切激活函数图像

![](img/ca527e33755705ea7936d7eb25387bb5_109_0.png)

上面看到的双曲正切函数会调用两次自然指数函数。这是一个开销较大的函数调用。我们实际上不需要精确的双曲正切值。近似值即可。以下代码对双曲正切函数进行了快速近似。

```
private double ActivationFunction(double d)
{
    return -1 + (2/ (1+BoundMath.Exp(-2* d ) ) );
}
```

双曲正切函数是前馈神经网络和简单循环神经网络的非常常见的选择。双曲正切函数有导数，因此可以用于反向传播训练。

### 摘要

Encog 使用激活函数来缩放神经网络层的输出。默认情况下，Encog 会使用双曲正切函数，这是一种很好的通用激活函数。任何充当激活函数的类都必须实现 **IActivationFunction** 接口。该接口要求实现多个方法。首先，必须创建一个 **ActivationFunction** 方法来实际执行激活函数。其次，应实现一个 **DerivativeFunction** 方法来返回激活函数的导数。如果无法对激活函数求导，则应抛出错误。只有具有导数的激活函数才能用于反向传播训练。

**ActivationBiPolar** 激活函数类用于网络仅接受双极数的情况。**ActivationCompetitive** 激活函数类用于竞争神经网络，例如自组织映射。**ActivationGaussian** 激活函数类用于希望用高斯曲线表示激活函数的情况。**ActivationLinear** 激活函数类用于不需要任何激活函数的情况。**ActivationLOG** 激活函数类的工作方式与 **ActivationTANH** 激活函数类类似，但作为隐藏层时有时不会饱和。**ActivationSigmoid** 激活函数类与 **ActivationTANH** 激活函数类类似，但仅返回正数。**ActivationSIN** 激活类可用于周期性数据。**ActivationSoftMax** 激活函数类会缩放输出，使其总和为 1。

至此，我们已介绍了神经网络的所有主要组件。层包含神经元和阈值。突触将各层连接在一起。激活函数位于层内部并缩放输出。标签允许识别特殊层。属性允许将配置值与神经网络关联。下一章将介绍 Encog Workbench。Encog Workbench 是一个 GUI 应用程序，可让你构建由所有这些元素组成的神经网络。

### 复习问题

- 1. 在什么情况下可能会选择 sigmoid 层而不是双曲正切层？
- 2. 选择无法计算导数的激活函数会有什么后果？
- 3. 如果不希望为层使用任何激活函数，应该使用哪种激活函数？
- 4. 哪种激活函数产生的输出总和为 1？
- 5. 在什么情况下可能会选择对数激活函数而不是双曲正切激活函数？

### 术语

- BiPolar 激活函数
- Competitive 激活函数
- 导数
- Gaussian 激活函数
- Linear 激活函数
- LOG 激活函数
- Sigmoid 激活函数
- SIN 激活函数
- SoftMax 激活函数
- TANH 激活函数

# 第 4 章：使用 Encog Workbench

- 创建神经网络
- 创建训练集
- 训练神经网络
- 查询神经网络
- 生成代码

Encog Workbench 是 Encog 框架的重要组成部分。Encog Workbench 是一个 GUI 应用程序，可用于创建和编辑神经网络。Encog 可以将神经网络持久化到 .EG 文件中。这些文件是神经网络及其他 Encog 用于存储数据的信息的 XML 表示形式。你将在第 7 章“Encog 持久化”中了解如何使用 C# 从 .EG 文件加载和保存的更多内容。

可从以下 URL 下载 Encog Workbench：

http://www.encog.org

Encog Workbench 有多种不同的打包方式。根据你的计算机系统，应从以下选项中选择一种：

- **Universal** – 附带 shell 脚本和批处理文件，可在 UNIX、Macintosh 或 Windows 下启动 Workbench。
- **Windows Application** – 附带 Windows 启动器。只需双击应用程序可执行文件，应用程序即会启动。
- **Macintosh Application** – 附带 Macintosh 启动器。只需双击应用程序图标，应用程序即会启动。

本章将假设你使用的是 Encog Workbench 的 Windows Application 包。其他包的操作方式非常相似。下载 Encog Workbench 并将其解压到某个目录后，该目录的结构将类似于图 4.1。

Encog Workbench 是作为 Java 应用程序实现的。但是，它也与 .Net 和 Silverlight 版本的 Encog 兼容。选择 Java 作为编写 Workbench 的语言，是因为它可以在许多不同的硬件平台上运行。




图 4.1：Encog Workbench 文件夹

![](img/ca527e33755705ea7936d7eb25387bb5_115_0.png)

要启动 Encog 工作台，请双击“Encog Workbench”图标。这将启动 Encog Workbench 应用程序。工作台启动后，您将看到类似于图 4.2 所示的内容。

图 4.2：Encog Workbench 应用程序

![](img/ca527e33755705ea7936d7eb25387bb5_115_1.png)

Encog 工作台可以运行基准测试，以确定 Encog 在此计算机上的运行速度。这可能需要几分钟时间，因为它会让 Encog 执行多种不同的神经网络操作。基准测试也是确保 Encog 在计算机上正常运行的好方法。要运行基准测试，请单击“工具”菜单并选择“基准测试 Encog”。基准测试将运行并显示进度条。基准测试完成后，您将看到最终的基准测试数字。这可以在图 4.3 中看到。

图 4.3：对 Encog 进行基准测试

![](img/ca527e33755705ea7936d7eb25387bb5_116_0.png)

较低的数字表示更好的得分。该数字是 Encog 完成基准测试任务所花费的秒数。基准测试的每个部分都会运行多次，以尝试生成一致的基准测试数字。Encog 对多核处理器的使用将体现在此数字中。如果计算机已经在运行其他进程，这会减慢基准测试。因此，在使用 Encog 工作台进行基准测试时，不应运行其他应用程序。

## 创建神经网络

我们将从创建神经网络开始。Encog 工作台以空文件启动。一旦将对象添加到此空文件中，就可以将其保存为 .EG 文件。然后，此 .EG 文件可以再次由工作台加载，或由 Java 或 .Net Encog 应用程序加载。.Net 和 Java 版本的 Encog 读取完全相同类型的 EG 文件。

要创建神经网络，请从“对象”菜单中选择“创建对象”。将出现一个小弹出窗口，询问要创建的对象类型。

选择“神经网络”以创建新的神经网络。这将打开一个窗口，让您浏览可创建的可用神经网络类型。这些是 Encog 支持的许多常见神经网络类型的预定义模板。此窗口如图 4.4 所示。

图 4.4：创建神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_117_0.png)

您会注意到，第一个选项是创建“空神经网络”。此处显示的任何神经网络都可以以这种方式创建。您只需创建一个空网络，并添加适当的层、突触、标签和属性，即可创建您希望创建的神经网络类型。但是，如果您想创建常见的神经网络类型之一，直接使用这些预定义模板之一会快得多。选择“前馈神经网络”。您需要填写一些关于您希望创建的前馈神经网络类型的信息。此对话框如图 4.5 所示。

图 4.5：创建前馈神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_118_0.png)

我们将创建一个学习 XOR 算子的简单神经网络。此类神经网络应按以下方式创建：

- 输入神经元计数：2
- 隐藏层 1 神经元计数：2
- 输出神经元计数：1

需要两个输入神经元，因为 XOR 算子采用两个输入参数。需要一个输出神经元，因为 XOR 算子采用一个输出参数。这可以从以下 XOR 算子的真值表中看出。

```
0 XOR 0 = 0
1 XOR 0 = 1
0 XOR 1 = 1
1 XOR 1 = 0
```

如您从上面的代码中所见，XOR 算子采用两个参数并产生一个值。XOR 算子仅在两个输入算子不同时才返回 true 或 1。这定义了输入和输出神经元计数。

隐藏层计数为 2。隐藏神经元对于帮助神经网络学习 XOR 算子是必需的。2 是可为 XOR 算子提供的最少隐藏神经元数量。您可能想知道我们如何知道使用 2。通常这是一个试错过程。您希望选择仍能充分解决问题的最少隐藏神经元数量。

Encog 可以帮助完成此试错过程。此过程称为剪枝。您将在第 13 章“剪枝和结构化网络”中了解剪枝以及确定良好隐藏层计数的其他自动化技术。

创建前馈神经网络后，您将在工作台中看到它。图 4.6 显示了添加了神经网络的工作台。

图 4.6：已添加神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_119_0.png)

如果双击图 4.6 中显示的前馈神经网络，它将打开。这样您可以查看层和突触。图 4.7 显示了刚刚创建的前馈神经网络。

图 4.7：新创建的神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_120_0.png)

上图显示了如何使用 Encog 编辑神经网络。您可以添加更多层和突触。您还可以编辑神经网络的其他方面，例如属性及其使用的逻辑类型。

创建神经网络后，应创建训练集。训练集将用于训练神经网络。

## 创建训练集

训练集是用于训练神经网络的数据集合。Encog 常用的训练集有两种类型。

- 监督训练
- 无监督训练

监督训练数据为神经网络指定了输入和预期输出。例如，上面的真值表可以表示为训练集。将有四行，每行对应输入到 XOR 算子的一种组合。您将有两个输入列和一个输出列。这些分别对应输入神经元和输出神经元。训练集不关心隐藏层。隐藏层仅用于辅助学习。

无监督训练数据仅具有输入值。没有预期输出。神经网络将以无监督的方式进行训练，并自行确定输出应是什么。无监督训练通常用于分类问题，您希望神经网络对输入数据进行分组。

首先，我们必须创建训练集。从“对象”菜单中选择“创建对象”。选择训练集。创建训练集后，它将与之前创建的网络一起添加。

图 4.8：新创建的训练集

![](img/ca527e33755705ea7936d7eb25387bb5_121_0.png)

双击训练集将打开它。训练集将以电子表格样式窗口打开，如图 4.9 所示。

图 4.9：编辑训练集

![](img/ca527e33755705ea7936d7eb25387bb5_122_0.png)

在此处，您可以看到训练集。默认情况下，Encog 为 XOR 创建训练集。这只是默认设置。通常，您现在会创建所需数量的输入和输出列。但是，由于我们正在训练 XOR 算子，数据保持原样即可。

## 训练神经网络

训练神经网络是一个过程，其中神经网络的权重和阈值被修改，以便神经网络根据训练数据生成输出。有多种不同的方法来训练神经网络。培训方法的选择将部分由您正在创建的神经网络类型决定。并非所有神经网络类型都适用于所有训练方法。

要训练神经网络，请像打开图 4.7 那样打开它。单击窗口顶部的“训练”按钮。这将显示一个对话框，允许您选择训练方法，如图 4.10 所示。



### Figure 4.10: 选择训练方法

![](img/ca527e33755705ea7936d7eb25387bb5_123_0.png)

选择传播下的弹性训练方法。这通常是可用于有监督前馈神经网络的最佳训练方法。你可以为弹性训练方法设置多个参数。对于弹性训练，你极少需要更改这些选项中的任何一项，也许除了所需最大误差（默认值为 1%）。你可以在图 4.11 中看到此对话框。

### Figure 4.11: 弹性传播训练

![](img/ca527e33755705ea7936d7eb25387bb5_123_1.png)

选择“OK”将打开一个窗口，允许你监控训练进度，如图 4.12 所示。

### Figure 4.12: 即将开始训练

![](img/ca527e33755705ea7936d7eb25387bb5_124_0.png)

要开始训练，请单击训练对话框上的“Start”按钮。网络将开始训练。对于复杂网络，此过程可能持续数天。这是一个非常简单的网络，将在几百次迭代后完成。你可能甚至看不到图表开始，因为训练将在几秒钟内完成。一旦训练完成，你将看到以下屏幕。

### Figure 4.13: 训练完成

![](img/ca527e33755705ea7936d7eb25387bb5_124_1.png)

训练已完成，因为当前误差已低于在图 4.11 中输入的允许最大误差（即 1%）。现在网络已训练完毕，查询时可以产生有意义的输出。训练完成得非常快。因此，没有足够的迭代次数来绘制图表以显示训练进度。

## 查询神经网络

查询神经网络允许你为神经网络的输入指定值并观察输出。要查询神经网络，请单击图 4.7 中网络编辑器顶部的“Query”。这将打开如图 4.14 所示的查询窗口。

### Figure 4.14: 查询神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_125_0.png)

如上图所示，你可以为输入神经元输入两个值。当你单击“Calculate”时，将显示输出值。在上面的示例中，输入了两个零，结果为 0.008。这与 XOR 运算符一致，因为 0.008 接近于零。要获得更接近零的值，请将神经网络训练到更低的误差率。

你还可以查看训练生成的权重和阈值。从图 4.7 所示的网络编辑器中，右键单击突触并从弹出菜单中选择“Edit Weight Matrix”。同样，你可以通过右键单击并从弹出菜单中选择“Edit Layer”来查看阈值。图 4.15 显示了用于编辑层属性的对话框。

### Figure 4.15: 查看层属性

![](img/ca527e33755705ea7936d7eb25387bb5_126_0.png)

你还可以浏览可用的激活函数。如果你选择更改激活函数，将看到类似于图 4.16 所示的内容。

### Figure 4.16: 编辑激活函数

![](img/ca527e33755705ea7936d7eb25387bb5_127_0.png)

在图 4.16 中，你可以看到当前激活函数是双曲正切。双曲正切函数的图表也作为参考显示。

## 生成代码

Encog 工作台提供了两种方法，可让你在 C# 代码中使用神经网络。首先，你可以将神经网络和训练数据保存到 .EG 文件中。C# 应用程序随后可以从此 .EG 文件加载数据。关于 .EG 文件的使用将在第 7 章“Encog 持久化”中详细介绍。

生成代码的另一种方法是使用 Encog 工作台。Encog 工作台可以生成以下语言的代码。

- Java
- C#
- VB.Net

代码生成仅生成创建神经网络所需的代码。不会生成用于训练或使用神经网络的代码。为了使生成的程序有用，你需要添加自己的训练代码。清单 4.1 显示了 XOR 前馈神经网络生成的 C# 代码。

### Listing 4.1: 生成的 C# 代码

```
using Encog.Neural.Activation;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Layers;
using Encog.Neural.Networks.Synapse;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using org.encog.neural.networks.synapse.WeightedSynapse;

// Neural Network file generated by Encog. This file shows just
// a simple neural network generated for the structure
// designed in the workbench.
// Additional code will be needed for training and processing.
// http://www.encog.org
//

namespace EncogSandbox
{

    public class Program
    {

        public static void Main()
        {

            BasicNetwork network = new BasicNetwork();

            ILayer outputLayer = new BasicLayer(
                new ActivationSigmoid(),true,1);
            ILayer hiddenLayer1 = new BasicLayer(
                new ActivationSigmoid(),true,2);
            ILayer inputLayer = new BasicLayer(
                new ActivationSigmoid(),true,2);

            ISynapse synapse1 =
                new WeightedSynapse(hiddenLayer1,outputLayer);
            ISynapse synapse2 =
                new WeightedSynapse(inputLayer,hiddenLayer1);

            hiddenLayer1.AddSynapse(synapse1);
            inputLayer.AddSynapse(synapse2);

            network.TagLayer("INPUT",inputLayer);
            network.TagLayer("OUTPUT",outputLayer);
            network.Structure.FinalizeStructure();
            network.Reset();
        }
    }
}
```

相同的网络也可以生成为 Java 或 VB.Net。

## 摘要

在本章中，你学习了如何使用 Encog 工作台。Encog 工作台提供了一种编辑 Encog 框架生成的 .EG 文件的方法。还有可用的模板，可帮助你快速创建常见的神经网络模式。还有一个 GUI 网络编辑器，允许使用拖放功能设计网络。

工作台还允许创建训练数据。训练数据可以手动输入或从 CSV 文件导入。训练数据包括神经网络的输入以及预期输出。仅包含输入数据的训练数据将用于无监督训练。同时包含输入和预期输出的训练数据将用于有监督训练。

神经网络可以使用多种不同的训练算法进行训练。对于前馈神经网络，最佳选择之一是弹性传播算法。Encog 工作台允许你输入训练参数，然后观察训练进度。

Encog 工作台将生成使用它设计的神经网络所需的代码。工作台可以生成 Java、C# 或 VB.Net 代码。此代码展示了如何使用必要的层、突触、属性和层标签构建神经网络。

本章生成的代码能够创建在工作台中设计的神经网络。但是，你需要添加自己的训练代码才能使程序正常工作。下一章将介绍训练神经网络的一些方法。

## 复习问题

- 1. Encog 为前馈神经网络提供的最佳通用训练算法是什么？
- 2. 有监督训练和无监督训练使用的训练数据有什么区别？
- 3. 神经网络和训练数据都可以存储在 .EG 文件中吗？
- 4. 为什么应该在查询神经网络之前对其进行训练？
- 5. 除了手动输入外，还可以如何将训练数据加载到工作台中？

## 术语

- CSV 文件
- Encog 基准测试
- 有监督训练
- 无监督训练
- XML 文件

# 第 5 章：传播训练

- 传播训练的工作原理
- 反向传播训练
- 曼哈顿更新规则
- 弹性传播训练

训练是调整神经网络的权重和阈值以产生理想输出的手段。本书将介绍有监督和无监督训练。传播训练是一种有监督训练，其中预期输出提供给训练算法。

Encog 还支持无监督训练。在无监督训练中，你不会向神经网络提供预期输出。相反，神经网络在有限指导下自行学习并对数据得出见解。第 8 章将讨论无监督训练。

传播训练可以是前馈、简单循环及其他类型神经网络的一种非常有效的训练形式。存在多种不同形式的传播训练。本章将重点介绍 Encog 当前支持的传播训练形式。这三种形式列于以下：

- 反向传播训练
- 曼哈顿更新规则
- 弹性传播训练

所有三种方法的工作方式非常相似。但是，存在一些重要差异。在下一节中，我们将总体探讨传播训练。

## 理解传播训练

传播训练算法使用有监督训练。这意味着训练算法会得到一组输入及其每个输入的理想输出作为训练集。传播训练算法将经历一系列迭代。每次迭代很可能会在一定程度上改善神经网络的误差率。误差率是百分比差异


神经网络的实际输出与训练数据提供的理想输出之间。

每次迭代都会完整遍历训练数据。对于每一项训练数据，都会计算对权重矩阵和阈值的一些更改。这些更改将以批量方式应用。Encog 使用批量训练。因此，Encog 在每次迭代结束时更新权重矩阵和阈值。

我们现在将检查每次训练迭代期间发生的情况。每次训练迭代都从遍历训练集中的所有训练元素开始。对于这些训练元素中的每一个，都会执行一个两遍过程：前向传递和后向传递。

前向传递只是像未进行训练时一样，将数据呈现给神经网络。输入数据被呈现，算法计算误差，即实际输出与理想输出之间的差异。每一层的输出也会在此遍中保留。这使得训练算法可以查看神经网络每一层的输出。

后向传递从输出层开始，逐层回溯到输入层。后向传递首先检查每个理想输出与每个神经元实际输出之间的差异。然后计算此误差的梯度。要计算此梯度，将神经网络的实际输出应用于此层使用的激活函数的导数。然后将此值乘以误差。

由于算法使用激活函数的导数函数，传播训练只能用于实际具有导数函数的激活函数。此导数用于计算神经网络中每个连接的误差梯度。此值的具体使用方式取决于所使用的训练算法。

## 理解反向传播

反向传播是前馈神经网络最古老的训练方法之一。反向传播使用两个参数，与前一节计算的梯度下降配合使用。第一个参数是学习率。学习率本质上是一个百分比，决定梯度下降应多直接地应用于权重矩阵和阈值。梯度乘以学习率，然后加到权重矩阵或阈值上。这将缓慢优化权重，使其达到产生较低误差的值。

反向传播算法的一个问题是，梯度下降算法会寻找局部最小值。这些局部最小值是低误差点，但它们可能不是全局最小值。提供给反向传播算法的第二个参数旨在帮助反向传播跳出局部最小值。第二个参数称为动量。动量指定以前一次迭代的权重更改应以何种程度应用于当前迭代。

动量参数本质上是一个百分比，与学习率类似。要使用动量，反向传播算法必须跟踪以前一次迭代中应用于权重矩阵的更改。这些更改将重新应用于当前迭代，但会按动量参数进行缩放。通常，动量参数会小于一，因此以前一次训练迭代的权重变化不如当前迭代计算的变化重要。例如，将动量设置为 0.5 会导致以前一次训练迭代的五十百分比更改应用于当前权重矩阵的权重。

## 理解曼哈顿更新规则

反向传播训练算法的一个问题是权重更改的程度。梯度下降通常会对权重矩阵应用过大的变化。曼哈顿更新规则和弹性传播训练算法仅使用梯度的符号。幅度被丢弃。这意味着只有梯度是正、负或接近零时才重要。

对于曼哈顿更新规则，此幅度用于确定如何更新权重矩阵或阈值。如果幅度接近零，则不对权重或阈值进行任何更改。如果幅度为正，则权重或阈值会增加特定数量。如果幅度为负，则权重或阈值会减少特定数量。权重或阈值更改的数量定义为一个常数。您必须将此常数提供给曼哈顿更新规则算法。

## 理解弹性传播训练

弹性传播训练（RPROP）算法通常是 Encog 为受监督前馈神经网络提供的最高效训练算法。RPROP 算法的一个特别优势是，使用前无需设置任何参数。不需要确定学习率、动量值或更新常数。这很好，因为确定可能最优的精确学习率可能很困难。

RPROP 算法的工作方式与曼哈顿更新规则类似，即仅使用下降的幅度。然而，它不是使用固定常数来更新权重和阈值，而是采用更精细的方法。这些增量不会保持固定，就像在曼哈顿更新规则或反向传播算法中那样。相反，这些增量值会随着训练进展而变化。

RPROP 算法不会保留一个全局更新值或增量。相反，它会为每个阈值和权重矩阵值保留单独的增量。这些增量首先初始化为一个非常小的数字。RPROP 算法的每次迭代都会根据这些增量值更新权重和阈值。然而，如前所述，这些增量值不会保持固定。梯度用于确定它们应如何变化，使用幅度来确定增量应如何进一步修改。这允许每个单独的阈值和权重矩阵值单独进行训练。这是反向传播算法或曼哈顿更新规则都不提供的优势。

## 使用 Encog 进行传播训练

现在您了解了 Encog 使用的三种不同传播训练类型之间的主要区别，我们将看到如何实际实现每种类型。以下部分将展示使用所有三种类型的 C# 示例。上一章介绍的 XOR 运算符将用作示例。XOR 运算符实现起来很简单，因此它是新训练算法的一个很好示例。

### 使用反向传播

在上一章中，我们了解了如何使用 Encog Workbench 通过神经网络实现 XOR 运算符的解决方案。在本章中，我们将看到如何使用 C# 程序来实现这一点。清单 5.1 显示了一个简单的 C# 程序，它将训练神经网络以识别 XOR 运算符。

### 清单 5.1：使用反向传播

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Layers;
using Encog.Neural.Activation;
using Encog.Neural.NeuralData;
using Encog.Neural.Data.Basic;
using Encog.Neural.Networks.Training;
using Encog.Neural.Networks.Training.Propagation.Back;
using Encog.Neural.Data;
using ConsoleExamples.Examples;

namespace Encog.Examples.XOR.Anneal.Backprop
{
    /// <summary>
    /// Learn to recognize the XOR pattern using
    /// a backpropagation training algorithm.
    /// </summary>
    public class XorBackprop : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(XorBackprop),
                    "xor-backprop",
                    "XOR Operator with Backpropagation",
                    "Use backpropagation to learn the XOR operator.");
                return info;
            }
        }

        /// <summary>
```





```csharp
/// Input for the XOR function.
/// </summary>
public static double[][] XOR_INPUT = {
    new double[2] { 0.0, 0.0 },
    new double[2] { 1.0, 0.0 },
    new double[2] { 0.0, 1.0 },
    new double[2] { 1.0, 1.0 } };

/// <summary>
/// Ideal output for the XOR function.
/// </summary>
public static double[][] XOR_IDEAL = {
    new double[1] { 0.0 },
    new double[1] { 1.0 },
    new double[1] { 1.0 },
    new double[1] { 0.0 } };

/// <summary>
/// Program entry point.
/// </summary>
/// <param name="args">Not used.</param>
public void Execute(IExampleInterface app)
{
    BasicNetwork network = new BasicNetwork();
    network.AddLayer(new BasicLayer(new ActivationSigmoid(), true, 2));
    network.AddLayer(new BasicLayer(new ActivationSigmoid(), true, 3));
    network.AddLayer(new BasicLayer(new ActivationSigmoid(), true, 1));
    network.Structure.FinalizeStructure();
    network.Reset();

    IDataSet trainingSet =
        new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);

    // train the neural network
    ITrain train =
        new Backpropagation(network, trainingSet,
            0.7, 0.8);

    int epoch = 1;

    do
    {
        train.Iteration();
        Console.WriteLine("Epoch #" + epoch + " Error:"
            + train.Error);
        epoch++;
    } while ((epoch < 5000) && (train.Error > 0.001));
    // test the neural network
    Console.WriteLine("Neural Network Results:");
    foreach (INeuralDataPair pair in trainingSet)
    {
        INeuralData output = network.Compute(pair.Input);
        Console.WriteLine(pair.Input[0] + ","
            + pair.Input[1] + ","
            + pair.Actual[0] + ",ideal="
            + pair.Ideal[0]);
    }
}
```

我们现在将检查实现 XOR 反向传播示例所需的程序部分。

## 真值表数组

真值表定义了数学运算符的可能输入和理想输出。XOR 的真值表如下所示。

- 0 XOR 0 = 0
- 1 XOR 0 = 1
- 0 XOR 1 = 1
- 1 XOR 1 = 0

反向传播 XOR 示例必须将 XOR 真值表存储为二维数组。这样才能构建训练集。我们首先创建 XOR_INPUT，它将保存 XOR 真值表中每一行的输入值。

```csharp
public static double[][] XOR_INPUT = {
    new double[2] { 0.0, 0.0 },
    new double[2] { 1.0, 0.0 },
    new double[2] { 0.0, 1.0 },
    new double[2] { 1.0, 1.0 } };
```

接下来我们创建数组 XOR_IDEAL，它将保存先前定义的每个输入的预期输出。

```csharp
public static double[][] XOR_IDEAL = {
    new double[1] { 0.0 },
    new double[1] { 1.0 },
    new double[1] { 1.0 },
    new double[1] { 0.0 } };
```

你可能会疑惑，为什么有必要为 XOR_IDEAL 使用二维数组。在这种情况下，这看起来是不必要的，因为 XOR 神经网络只有一个输出值。然而，神经网络可以有许多输出神经元。正因为如此，使用二维数组可以允许每一行潜在地拥有多个输出。

## 构建神经网络

首先，必须构建神经网络。我们首先创建 BasicNetwork 类。BasicNetwork 类非常可扩展。它目前是 Encog 所需的更通用 INetwork 接口的唯一实现。

```csharp
BasicNetwork network = new BasicNetwork();
```

这个神经网络将有三层。输入层将有两个输入神经元，输出层将有一个输出神经元。还将有一个三神经元的隐藏层来辅助处理。这三层都可以使用 BasicLayer 类。这实现了前馈神经网络，或多层感知机。这些层中的每一层都使用 ActivationSigmoid 激活函数。Sigmoid 是 XOR 的良好激活函数，因为 Sigmoid 函数只处理正数。最后，true 值指定该网络应具有阈值。

```csharp
network.AddLayer(new BasicLayer(new ActivationSigmoid(), true, 2));
network.AddLayer(new BasicLayer(new ActivationSigmoid(), true, 3));
network.AddLayer(new BasicLayer(new ActivationSigmoid(), true, 1));
```

最后，神经网络结构被最终化。这会构建临时结构以允许快速访问网络。在网络构建完成后，务必始终调用 FinalizeStructure，这一点非常重要。

```csharp
network.Structure.FinalizeStructure();
network.Reset();
```

最后，调用 **Reset** 方法将权重和阈值初始化为随机值。训练算法将把这些随机值组织成能产生所需结果的有意义的权重和阈值。

## 构建训练集

现在网络已创建，必须构建训练数据。我们之前已经看到了创建的输入和理想数组。现在，我们必须获取这些数组并将其表示为 **INeuralDataSet**。以下代码完成此操作。

```csharp
INeuralDataSet trainingSet = new BasicNeuralDataSet(
    XOR_INPUT, XOR_IDEAL);
```

使用了 **BasicNeuralDataSet**，它是实现 **INeuralDataSet** 接口的几种训练集类型之一。**INeuralDataSet** 的其他实现可以从各种抽象源中提取数据，例如 SQL、HTTP 或图像文件。

## 训练神经网络

我们现在有一个 **BasicNetwork** 对象和一个 **INeuralDataSet** 对象。这就是训练神经网络所需的全部内容。要实现反向传播训练，我们实例化一个 **Backpropagation** 对象，如下所示。

```csharp
ITrain train = new Backpropagation(network, trainingSet,
    0.7, 0.8);
```

如前所述，反向传播训练使用学习率和动量。值 0.7 用于学习率，值 0.8 用于动量。为学习率和动量选择合适的值在某种程度上是一个试错过程。学习率过高，网络将不再降低其误差率。学习率过低，训练将花费太长时间。如果即使降低了学习率，误差率仍拒绝下降，则应增加动量，以帮助神经网络跳出局部最小值。

传播训练是一个非常迭代的过程。Iteration 方法会被反复调用；每次都会对网络进行微调以获得更好的误差率。以下循环将循环并训练神经网络，直到误差率低于 1%。

```csharp
do
{
    train.Iteration();
    Console.WriteLine("Epoch #" + epoch + " Error:"
        + train.Error);
    epoch++;
} while ((epoch < 5000) && (train.Error > 0.001));
```

循环的每一次遍历称为一个 epoch 或一次迭代。误差率是神经网络的实际输出与提供给训练集的理想输出之间的差异量。

## 评估神经网络

现在神经网络已经训练完毕，应该执行它以查看其运行情况如何。我们首先按如下方式显示标题：

```csharp
Console.WriteLine("Neural Network Results:");
```

我们现在将遍历训练集中的每个元素。INeuralDataSet 由 INeuralDataPair 类的集合组成。每个 INeuralDataPair 类包含一个 input 属性和一个 ideal 属性。这两个属性中的每一个都是 INeuralData 对象，本质上包含一个数组。这就是 Encog 存储训练数据的方式。我们首先遍历 INeuralDataSet 对象中包含的所有 INeuralDataPair 对象。

```csharp
foreach (INeuralDataPair pair in trainingSet)
{
```

对于每个 INeuralDataPair 对象，我们使用 INeuralDataPair 对象的 input 属性来计算神经网络的输出。

```csharp
INeuralData output = network.Compute(pair.Input);
```

我们现在显示理想输出以及神经网络的实际输出。

```csharp
Console.WriteLine(pair.Input[0] + ","
    + pair.Input[1]
    + ", actual=" + output[0] + ",ideal="
    + pair.Ideal[0]);
}
```

此神经网络的输出如下所示。

```
Epoch #1 Error:0.504998283847474
Epoch #2 Error:0.504948046227928
Epoch #3 Error:0.5028968616826613
Epoch #4 Error:0.5034596686580215
Epoch #5 Error:0.5042340438643891
Epoch #6 Error:0.5034282078077391
Epoch #7 Error:0.501959999394481
Epoch #8 Error:0.5014532303103851
Epoch #9 Error:0.5016773751196401
Epoch #10 Error:0.5016348354128658
...
Epoch #3340 Error:0.01000800225100623
Epoch #3341 Error:0.010006374293649473
Epoch #3342 Error:0.01000474710532496
Epoch #3343 Error:0.010003120685432222
Epoch #3344 Error:0.010001495033371149
Epoch #3345 Error:0.009999870148542572
Neural Network Results:
0.0,0.0, actual=0.010977229866756638,ideal=0.0
1.0,0.0, actual=0.99056719667356761,ideal=1.0
0.0,1.0, actual=0.989931152973507,ideal=1.0
1.0,1.0, actual=0.009434016119752921,ideal=0.0
```

首先，你会看到训练 epoch 递增且误差递减。误差从 0.50 开始，略高于 50%。在 epoch 3,345 时，误差已降至 1% 以下，训练可以停止。

然后，程序通过循环访问训练数据并将每个训练元素呈现给神经网络来评估神经网络。你会从上述数据中注意到，结果并不完全匹配理想结果。例如，值 0.0109 并不完全匹配 0.0。






## 使用曼哈顿更新规则

然而，它很接近。请记住，网络仅训练到1%的误差。因此，数据不会精确匹配。

在本示例中，我们使用与训练神经网络相同的数据来评估它。对于只有四个训练元素的简单示例，这样做是可以的。但是，通常你会希望保留一些数据来验证神经网络。使用与训练网络相同的数据来验证网络并不能证明太多。但是，使用神经网络未训练过的数据来验证良好结果，证明神经网络对其正在处理的数据获得了某种洞察。

值得指出的是，达到可接受误差所需的迭代次数。反向传播用了3,345次迭代才达到可接受误差。本示例的不同运行会产生不同的结果，因为我们从随机生成的权重和阈值开始。但是，3,345这个数字是反向传播算法效率的一个相当良好的指示。这个数字将与其他传播训练算法进行比较。

### 列表 5.2：使用曼哈顿更新规则

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Layers;
using Encog.Neural.Activation;
using Encog.Neural.Data;
using Encog.Neural.Data.Basic;
using Encog.Neural.Networks.Training;
using Encog.Neural.Data;
using Encog.Neural.Networks.Training.Propagation.Manhattan;
using ConsoleExamples.Examples;

namespace Encog.Examples.XOR.Manhattan
{
    /// <summary>
    /// Learn to recognize the XOR pattern using a
    /// Manhattan update rule training algorithm.
    /// </summary>
    public class XORManhattan : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(XORManhattan),
                    "xor-manhattan",
                    "XOR Operator with Manhattan Update Rule",
                    "Use the Manhattan Update Rule to learn the XOR operator.");
                return info;
            }
        }

        /// <summary>
        /// Input for the XOR function.
        /// </summary>
        public static double[][] XOR_INPUT = {
            new double[2] { 0.0, 0.0 },
            new double[2] { 1.0, 0.0 },
            new double[2] { 0.0, 1.0 },
            new double[2] { 1.0, 1.0 } };

        /// <summary>
        /// Ideal output for the XOR function.
        /// </summary>
        public static double[][] XOR_IDEAL = {
            new double[1] { 0.0 },
            new double[1] { 1.0 },
            new double[1] { 1.0 },
            new double[1] { 0.0 } };

        /// <summary>
        /// Program entry point.
        /// </summary>
        /// <param name="args">Not used.</param>
        public void Execute(IExampleInterface app)
        {
            BasicNetwork network = new BasicNetwork();
            network.AddLayer(
            new BasicLayer(new ActivationSigmoid(), true, 2));
            network.AddLayer(
            new BasicLayer(new ActivationSigmoid(), true, 3));
            network.AddLayer(
            new BasicLayer(new ActivationSigmoid(), true, 1));
            network.Structure.FinalizeStructure();
            network.Reset();

            INeuralDataSet trainingSet =
            new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);

            // train the neural network
            ITrain train =
            new ManhattanPropagation(network,
            trainingSet, 0.0001);
            int epoch = 1;

            do
            {
            train.Iteration();
            Console.WriteLine(
            "Epoch #" + epoch + " Error:" + train.Error);
            epoch++;
            } while(train.Error > 0.001);

            // test the neural network
            Console.WriteLine("Neural Network Results:");
            foreach (INeuralDataPair pair in trainingSet)
            {
            INeuralData output =
            network.Compute(pair.Input);
            Console.WriteLine(pair.Input[0] + ","
            + pair.Input[1]
            + ", actual=" + output[0]
            + ",ideal=" + pair.Ideal[0]);
            }
        }
    }
}
```

与反向传播示例相比，实际上只有一行发生了变化。因为**曼哈顿传播**对象使用相同的**ITrain**接口，所以需要的更改非常少。我们只是用**曼哈顿传播**对象替换了前一节中使用的**反向传播**类。

```
ITrain train =
    new ManhattanPropagation(network,
        trainingSet, 0.0001);
```

如前所述，曼哈顿更新规则通过使用单个常数值来调整权重和阈值。这通常是一个非常小的数字，以避免向网络引入快速变化。在本示例中，选择了0.0001这个数字。选择这个数字通常取决于试错，与反向传播的情况一样。值过高会导致网络随机变化且永远不会收敛到一个数字。

曼哈顿更新规则最初往往会表现得有些随机。误差率似乎会先改善然后恶化。但它会逐渐趋低。经过710,954次迭代后，误差率是可接受的。

```
Epoch #710941 Error:0.011714647667850289
Epoch #710942 Error:0.011573263349587842
Epoch #710943 Error:0.011431878106128258
Epoch #710944 Error:0.011290491948778713
Epoch #710945 Error:0.011149104888883382
Epoch #710946 Error:0.011007716937768005
Epoch #710947 Error:0.010866328106765183
Epoch #710948 Error:0.010724938407208937
Epoch #710949 Error:0.010583547850435736
Epoch #710950 Error:0.010442156447783919
Epoch #710951 Error:0.010300764210593727
Epoch #710952 Error:0.01015937115020837
Epoch #710953 Error:0.010017977277972472
Epoch #710954 Error:0.009876582605234318
Neural Network Results:
0.0,0.0, actual=-0.013777528025884167,ideal=0.0
1.0,0.0, actual=0.999999999999925,ideal=1.0
0.0,1.0, actual=0.9999961061239577,ideal=1.0
1.0,1.0, actual=-0.013757731687977337,ideal=0.0
```

如你所见，与反向传播相比，曼哈顿更新规则找到解决方案所需的迭代次数多得多。在某些情况下，曼哈顿规则优于反向传播训练。但是，对于像XOR问题这样的简单情况，反向传播比曼哈顿规则是更好的解决方案。找到更好的delta值可能会提高曼哈顿更新规则的效率。

## 使用弹性反向传播

反向传播和曼哈顿更新规则学习中最困难的方面之一是选择正确的训练参数。如果学习率、训练动量或delta值选择不当，训练不会像可能的那样成功。弹性反向传播确实有训练参数，但极少需要将其从默认值更改。这使得弹性反向传播成为使用训练算法的一种非常简单的方法。列表5.3展示了一个使用弹性反向传播算法的XOR示例。

### 列表 5.3：使用弹性反向传播

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Layers;
using Encog.Neural.Activation;
using Encog.Neural.Data.Basic;
using Encog.Neural.NeuralData;
using Encog.Neural.Networks.Training;
using Encog.Neural.Data;
using Encog.Neural.Networks.Training.Propagation.Resilient;
using ConsoleExamples.Examples;

namespace Encog.Examples.XOR.Resilient
{
    /// <summary>
    /// XOR: This example is essentially the "Hello World" of
    /// neural network
    /// programming. This example shows how to construct an
    /// Encog neural
    /// network to predict the output from the XOR operator.
    /// This example
    /// uses RPROP to train the neural network.
```




```csharp
/// <summary>
public class XORResilient : IExample
{
    public static ExampleInfo Info
    {
        get
        {
            ExampleInfo info = new ExampleInfo(
                typeof(XORResilient),
                "xor-rprop",
                "XOR operator with Resilient Propagation",
                "Use RPROP to learn the XOR operator.");
            return info;
        }
    }
}
```

```csharp
/// <summary>
/// Input for the XOR function.
/// </summary>
public static double[][] XOR_INPUT = {
    new double[2] { 0.0, 0.0 },
    new double[2] { 1.0, 0.0 },
    new double[2] { 0.0, 1.0 },
    new double[2] { 1.0, 1.0 } };
```

```csharp
/// <summary>
/// Ideal output for the XOR function.
/// </summary>
public static double[][] XOR_IDEAL = {
    new double[1] { 0.0 },
    new double[1] { 1.0 },
    new double[1] { 1.0 },
    new double[1] { 0.0 } };
```

```csharp
/// <summary>
/// Program entry point.
/// </summary>
/// <param name="args">Not used.</param>
public void Execute(IExampleInterface app)
{
    BasicNetwork network = new BasicNetwork();
    network.AddLayer(
    new BasicLayer(new ActivationSigmoid(), true, 2));
    network.AddLayer(
    new BasicLayer(new ActivationSigmoid(), true, 6));
    network.AddLayer(
    new BasicLayer(new ActivationSigmoid(), true, 1));
    network.Structure.FinalizeStructure();
    network.Reset();

    INeuralDataSet trainingSet =
    new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);

    // train the neural network
    // train the neural network
    ITrain train =
    new ResilientPropagation(network, trainingSet);

    int epoch = 1;

    do
    {
        train.Iteration();
        Console.WriteLine("Epoch #" + epoch
        + ", Error:" + train.Error);
        epoch++;
    } while ((epoch < 5000) && (train.Error > 0.001));

    // test the neural network
    Console.WriteLine("Neural Network Results:");
    foreach (INeuralDataPair pair in trainingSet)
    {
        INeuralData output =
        network.Compute(pair.Input);
        Console.WriteLine(pair.Input[0] + ","
        + pair.Input[1]
        + ", actual=" + output[0] + ",ideal="
        + pair.Ideal[0]);
    }
}
```

以下代码行创建一个 ResilientPropagation 对象，用于训练神经网络。

```csharp
ITrain train =
new ResilientPropagation(network, trainingSet);
```

可以看到，**ResilientPropagation**对象未提供任何训练参数。运行此示例程序将产生以下结果。

```
Epoch #1 Error:0.51085505683309112
Epoch #2 Error:0.5207537811846186
Epoch #3 Error:0.5087933421445957
Epoch #4 Error:0.5013907858935785
Epoch #5 Error:0.5013907858935785
Epoch #6 Error:0.5000489677062201
Epoch #7 Error:0.49941437656150733
Epoch #8 Error:0.497981853395576444
Epoch #9 Error:0.4980795840636415
Epoch #10 Error:0.4973134271412919
...
Epoch #270 Error:0.010865894525995278
Epoch #271 Error:0.010018272841993655
Epoch #272 Error:0.0100684622281315439
Epoch #273 Error:0.009971267210982099
Neural Network Results:
0.0,0.0, actual=0.00426845952539745,ideal=0.0
1.0,0.0, actual=0.9849930511468161,ideal=1.0
0.0,1.0, actual=0.9874048605752819,ideal=1.0
1.0,1.0, actual=0.0029321659866812233,ideal=0.0
```

弹性反向传播算法不仅更易于使用，而且比反向传播或曼哈顿更新规则高效得多。

## 传播与多线程

在编写本书时，单核计算机已比多核计算机少得多。双核计算机实际上在单个芯片中拥有两个完整的处理器。四核计算机在单个芯片上拥有四个处理器。最新一代四核处理器（如Intel i7）也支持超线程。超线程允许一个核心处理器通过同时执行多条指令，表现为两个处理器。使用超线程技术的计算机实际上会报告比实际安装的核心数多一倍的核心数。

处理器的速度似乎已在3吉赫兹左右达到上限。计算能力的增长不会体现在单个处理器的处理速度上。相反，未来的增长将体现在计算机拥有的核心数量上。然而，利用这些额外的核心对计算机程序员来说可能是一个挑战。要利用这些核心，必须编写多线程软件。

关于多线程编程已有整本书专门论述，因此此处不再深入探讨。不过，其基本思路是将一个大问题分解为多个可由多个线程独立执行的可管理部分。然后必须从各个线程中将最终解决方案重新组合起来。此过程称为聚合。

Encog在许多关键领域都使用多线程。其中一个领域是训练。默认情况下，如果多线程似乎有助于提高性能，传播训练技术将使用多线程。具体来说，应有多个核心和足够的训练数据，多线程才值得使用。如果同时具备这两个要素，任何传播技术都将使用多线程。

可以指示Encog使用特定数量的线程，或完全禁用线程。所有传播训练算法提供的**NumThreads**属性可实现此功能。要以单线程模式运行，请指定一个线程。要指定特定数量的线程，请指定所需的线程数。最后，要允许Encog确定最佳线程数，请指定零个线程。零是线程数的默认值。

当Encog被要求确定要使用的最佳线程数时，会考虑多个因素。Encog会考虑可用核心的数量。Encog还会考虑训练数据的大小。多线程训练在较大的训练集上效果最好。

我们已经介绍了三种传播训练技术。所有传播训练技术的工作方式都类似。无论是反向传播、弹性反向传播还是曼哈顿更新规则，技术都类似。有三个不同的步骤：

- 1. 执行常规前向传递。
- 2. 反向处理各层，并确定每一层的误差。
- 3. 将更改应用于权重和阈值。

首先，执行常规前向传递。保留每一层的输出，以便可以独立评估每一层的误差。其次，在每一层计算误差，并使用每个激活函数的导数来计算梯度下降。这些梯度显示了必须修改权重的方向以改善网络的误差。这些梯度将在第三步中使用。

第三步是不同训练算法之间的差异所在。反向传播只需获取梯度下降并按学习率进行缩放。然后将缩放后的梯度下降直接应用于权重和阈值。曼哈顿更新规则仅使用梯度的符号来决定影响权重的方向。然后按固定常数将权重向正方向或负方向更改。

RPROP为每个权重和阈值保留一个单独的增量值，并且仅使用梯度下降的符号来增加或减少增量值。然后将增量值应用于权重和阈值。

多线程算法使用线程执行步骤1和2。训练数据被分解为分布在各线程中的数据包。在每次迭代开始时，启动线程来处理每个数据包。所有线程完成后，单个线程汇总所有线程的结果并将其应用于神经网络。在迭代结束时，有一段非常短的时间只有一个线程在执行。这可以从图5.1中看到。





### 图 5.1: 超线程四核上的 Encog 训练

![](img/ca527e33755705ea7936d7eb25387bb5_153_0.png)

从上图可以看出，i7 目前正以 100% 运行。你可以清楚地看到每次迭代结束时，每个处理器都会短暂下降。幸运的是，这段时间非常短，对整体训练效率影响不大。我确实尝试过不强制线程在每次迭代结束时等待重新同步的实现。然而，这些实现无法提供高效的训练，因为传播训练算法需要在下一次迭代开始前应用所有更改。

## 使用多线程训练

要真正看到多线程训练的优势，需要更大的训练集。在下一章中，我们将了解如何为 Encog 收集信息，并将使用更大的训练集。不过，目前我们将查看一个简单的基准示例，它生成一个随机训练集并比较多线程和单线程训练时间。

下面展示了一个简单的基准，它使用包含 40 个神经元的输入层、60 个神经元的隐藏层和 20 个神经元的输出层。使用了包含 50,000 个元素的训练集。此示例如清单 5.4 所示。

```
Listing 5.4: Using Multithreaded Training
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Console.Examples.Examples;
using Encog.Neural.Networks;
using Encog.Neural.NeuralData;
using Encog.Neural.Networks.Layers;
using Encog.Util.Benchmark;
using Encog.Neural.Networks.Training.Propagation.Resilient;
using Encog.Util.Logging;

namespace Encog.Examples.MultiBench
{
    public class MultiThreadBenchmark : IExample
    {
        public const int INPUT_COUNT = 40;
        public const int HIDDEN_COUNT = 60;
        public const int OUTPUT_COUNT = 20;

        private IExampleInterface app;

        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(MultiThreadBenchmark),
                    "multibench",
                    "Multithreading Benchmark",
                    "See the effects that multithreading has on performance.");
                return info;
            }
        }

        public BasicNetwork generateNetwork()
        {
            BasicNetwork network = new BasicNetwork();
            network.AddLayer(
                new BasicLayer(MultiThreadBenchmark.INPUT_COUNT));
            network.AddLayer(
                new BasicLayer(MultiThreadBenchmark.HIDDEN_COUNT));
            network.AddLayer(
                new BasicLayer(MultiThreadBenchmark.OUTPUT_COUNT));
            network.Structure.FinalizeStructure();
            network.Reset();
            return network;
        }

        public INeuralDataSet generateTraining()
        {
            INeuralDataSet training =
                RandomTrainingFactory.Generate(50000,
                INPUT_COUNT, OUTPUT_COUNT, -1, 1);
            return training;
        }

        public double evaluateRPROP(
            BasicNetwork network, INeuralDataSet data)
        {
            ResilientPropagation train =
                new ResilientPropagation(network, data);
            long start = DateTime.Now.Ticks;
            Console.WriteLine(
                "Training 20 Iterations with RPROP");
            for (int i = 1; i <= 1; i++)
            {
                train.Iteration();
                Console.WriteLine("Iteration #" + i + " Error:"
                    + train.Error());
            }

            //train.FinishTraining();
            long stop = DateTime.Now.Ticks;
            double diff = new TimeSpan(stop - start).Seconds;
            Console.WriteLine("RPROP Result:" + diff
                + " seconds.");
            Console.WriteLine("Final RPROP error: "
                + network.CalculateError(data));
            return diff;
        }

        public double evaluateMPROP(
            BasicNetwork network, INeuralDataSet data)
        {

            ResilientPropagation train =
                new ResilientPropagation(network, data);
            long start = DateTime.Now.Ticks;
            Console.WriteLine(
                "Training 20 Iterations with MPROP");
            for (int i = 1; i <= 20; i++)
            {
                train.Iteration();
                Console.WriteLine("Iteration #" + i + " Error:"
                + train.Error());
            }

            //train.FinishTraining();
            long stop = DateTime.Now.Ticks;
            double diff = new TimeSpan(stop - start).Seconds;
            Console.WriteLine("MPROP Result:"
                + diff + " seconds.");
            Console.WriteLine("Final MPROP error: "
                + network.CalculateError(data));
            return diff;
        }
        public void Execute(IExampleInterface app)
        {
            this.app = app;
            Logging.StopConsoleLogging();
            BasicNetwork network = generateNetwork();
            INeuralDataSet data = generateTraining();

            double rprop = evaluateRPROP(network, data);
            double mprop = evaluateMPROP(network, data);
            double factor = rprop / mprop;
            Console.WriteLine("Factor improvement:" + factor);
        }
    }
}
```

我在一台带有超线程的四核 i7 上运行了此程序。结果如下。

```
Training 20 Iterations with Single-threaded
Iteration #1 Error:1.0594453784075148
Iteration #2 Error:1.0594453784075148
Iteration #3 Error:1.0059791059086385
Iteration #4 Error:0.955845375587124
Iteration #5 Error:0.934169803870454
Iteration #6 Error:0.91404187933336804
Iteration #7 Error:0.8950880473422747
Iteration #8 Error:0.8759150228219456
Iteration #9 Error:0.8596693523930371
Iteration #10 Error:0.843578483629412
Iteration #11 Error:0.8239688415389107
Iteration #12 Error:0.8076160458145523
Iteration #13 Error:0.7928442431442133
Iteration #14 Error:0.77725856599972144
Iteration #15 Error:0.76345332833610793
Iteration #16 Error:0.75004016665059937
Iteration #17 Error:0.73761581160454242
Iteration #18 Error:0.7268954113068246
Iteration #19 Error:0.71557846676288093
Iteration #20 Error:0.705537166118038
RPROP Result:35.134 seconds.
Final RPROP error: 0.6952141684716632
Training 20 Iterations with Multithreading
Iteration #1 Error:0.6952126315707992
Iteration #2 Error:0.6952126315707992
Iteration #3 Error:0.9015249248788
Iteration #4 Error:0.8797061675258835
Iteration #5 Error:0.8561169673033431
Iteration #6 Error:0.7909509694056177
Iteration #7 Error:0.7709539415065737
Iteration #8 Error:0.7541971172618358
Iteration #9 Error:0.7287094412886507
Iteration #10 Error:0.715814914438935
Iteration #11 Error:0.7037730808705016
Iteration #12 Error:0.6925902585055886
Iteration #13 Error:0.6784038181007823
Iteration #14 Error:0.6673310323078667
Iteration #15 Error:0.6585209150749294
Iteration #16 Error:0.6503710867148966
Iteration #17 Error:0.6429473784897797
Iteration #18 Error:0.6370962075614478
Iteration #19 Error:0.6314478792705961
Iteration #20 Error:0.6265724296587237
Multi-Threaded Result:8.793 seconds.
Final Multi-thread error: 0.6219704300851074
Factor improvement:4.0106783805299674
```

从上述结果可以看出，单线程 RPROP 算法用了 128 秒完成，多线程 RPROP 算法仅用了 31 秒。多线程使性能提升了四倍。你运行上述示例的结果将取决于你的计算机有多少个核心。如果你的计算机是单核且没有超线程，那么提升倍数将接近于一。这是因为第二次多线程训练将回退到单线程。

## 总结

在本章中，你学习了如何在 Encog 中使用三种不同的传播算法。传播训练是一类非常常见的监督训练算法。在本章中，你学习了如何使用三种不同的传播训练算法。弹性反向传播训练通常是最佳选择；然而，曼哈顿更新规则和反向传播在某些情况下可能很有用。

反向传播是前馈神经网络的原始训练算法之一。尽管 Encog 主要出于历史目的支持它，但在使用弹性反向传播后，有时可以用它来进一步优化神经网络。反向传播使用学习率和动量。学习率定义神经网络学习的速度；动量帮助网络跳出局部最小值。

曼哈顿更新规则使用一个增量值来更改权重和阈值。正确选择这个增量值可能比较困难。如果值过高，会导致网络完全无法学习。

弹性反向传播（RPROP）是 Encog 提供的最佳训练算法之一。它不像其他两种传播训练算法那样要求你提供训练参数。这使得它使用起来更加容易。此外，弹性反向传播比曼哈顿更新规则或反向传播高效得多。

多线程训练是一种训练技术，它调整传播训练以便在多核计算机上运行得更快。在拥有多核计算机和足够大的训练集的情况下，多线程训练比单线程训练快得多。Encog 可以自动设置最佳线程数。如果不满足这些条件，Encog 将回退到单线程训练。

传播训练不是可以与 Encog 一起使用的唯一监督训练类型。在下一章中，我们将看到一些可用于监督训练的其他类型的训练算法。你将看到模拟退火和遗传算法等训练技术如何使用。





## 复习问题

- 1. 反向传播与曼哈顿更新规则在工作方式上的主要区别是什么？
- 2. 反向传播算法必须提供哪些训练参数？
- 3. 曼哈顿更新规则必须提供哪些训练参数？
- 4. 学习率与动量有什么区别？
- 5. 使用监督训练的神经网络的“错误率”是什么？

## 术语

- Backpropagation
- 反向传播
- Backward Pass
- 后向传递
- Batch Training
- 批训练
- Epoch
- 时代
- Error Rate
- 错误率
- Forward Pass
- 前向传递
- Gradient
- 梯度
- Ideal Output
- 理想输出
- Iteration
- 迭代
- Learning rate
- 学习率
- Manhattan Update Rule
- 曼哈顿更新规则
- Momentum
- 动量
- Multicore
- 多核
- Multithreaded
- 多线程
- Propagation Training
- 传播训练
- Resilient Propagation
- 弹性反向传播
- Single Threaded
- 单线程
- Update Delta
- 更新增量

# 第6章：为Encog获取数据

- Finding Data for Neural Networks
- 为神经网络查找数据
- Why Normalize?
- 为什么要归一化？
- Specifying Normalization Sources
- 指定归一化源
- Specifying Normalization Targets
- 指定归一化目标
- Managing Long Training Times
- 管理长时间训练

神经网络可以为所提供的数据提供深刻的洞察。然而，你不能只是将任何类型的数据直接输入神经网络。这种“原始”数据通常必须归一化为神经网络可以处理的形式。本章将展示如何为Encog归一化“原始”数据。

在归一化数据之前，我们必须先拥有数据。一旦你决定希望神经网络做什么，就必须找到数据，以便教会神经网络如何执行任务。幸运的是，互联网提供了大量可用于神经网络的信息。

## 从哪里获取神经网络数据

互联网可以成为神经网络数据的绝佳来源。互联网上有许多可用的数据来源。在互联网上找到的数据可以有多种不同的格式。数据最方便的格式之一是逗号分隔值（CSV）格式。有时可能需要创建爬虫或机器人来获取这些数据。

Data.gov是一个非常有用的神经网络数据来源。这是一个由美国政府维护的网站。该网站充当大量统计数据的存储库。可以从以下网址访问它。

http://www.data.gov/

另一个有用的网站是加州大学欧文分校运营的知识发现网站。

http://kdd.ics.uci.edu/

知识发现网站是各种捐赠给加州大学的数据集的存储库。本章示例将使用其中一个数据集。

## 什么是归一化？

从上述网站等来源获得的数据通常不能直接输入神经网络。神经网络可以非常“智能”，但你不能只是将任何类型的数据输入神经网络并期望得到有意义的结果。通常数据必须首先进行归一化。我们将首先了解什么是归一化。

神经网络设计为接受浮点数作为输入。通常这些输入数字应在-1到+1或0到+1的范围内，以达到最高效率。你选择哪个范围通常由你选择的激活函数决定，因为某些激活函数只有正范围，而其他激活函数既有负范围也有正范围。例如，Sigmoid激活函数的范围仅为正数，而双曲正切激活函数的范围既有正数也有负数。

## 归一化数值

数值数据是用作输入和输出数据的非常常见的数据类型。这里所说的数值数据是指整数或浮点数。这些数字的值作为数字具有意义。例如，输入“a”大于输入“b”是有意义的。看似数值但没有意义的值示例是美国邮政编码。邮政编码63123大于63121这一事实是没有意义的。邮政编码不是数值，而是标称值。标称值的归一化方式与数值不同。标称值的归一化过程将在下一节介绍。

在本章中，我们将看到如何为Encog归一化现实世界数据。我们将研究美国林业局收集的数据。这些数据为大量小面积森林提供统计信息。我们将尝试创建一个神经网络来分析森林区域的统计数据，并预测该区域的树木覆盖类型。

每个采样的森林区域都提供了几个数值。其中一个数值是海拔。海拔肯定是数值。考虑一下“点a”在1000米，“点b”在2000米的情况。“点b”比“点a”高这一事实非常重要。这两个值之间的差异也非常重要。海拔是数值的一个示例。

Encog通过对输入值进行编码或映射来归一化数值。Encog使用的最简单的数值归一化形式是编码。编码允许你指定应映射到特定值的数值范围。例如，你可以指定1到1000之间的每个数字都应映射到0.1。此外，1001到2000之间的每个数字都应映射到0.2。你可以根据需要提供尽可能多的这些映射。**OutputFieldEncode**类处理这种归一化。

映射是归一化数值的一种稍微复杂的方式。映射允许你将一个数值范围映射到另一个范围。方程6.1展示了这一点。

### 方程6.1：归一化数值

```
f(x) = ((x - min) / (max - min)) · (high - low) + low
```

其中：

- x = 要归一化的值
- min = x将达到的最小值
- max = x将达到的最大值
- low = 要归一化到的范围的低值（通常为-1或0）
- high = 要归一化到的范围的高值（通常为0或1）

从上述变量可以看出，我们必须知道数据将达到的最小值和最大值。如果使用映射归一化，Encog必须对输入数据进行两次遍历。第一次遍历将收集最大值和最小值。第二次遍历将实际归一化输入值。

## 归一化标称值

标称值用于命名事物。简单标称值的一个非常常见的示例是性别。某物要么是男性，要么是女性。另一个示例是任何类型的布尔问题。标称值还包括要么是“是/真”，要么是“否/假”的值。然而，并非所有标称值都只有两个值。

标称值也可以用来描述某物的属性，例如颜色。神经网络处理固定集合的标称值效果最好。本章后面将使用的一个标称变量是“土壤类型”；我们将有40种不同的土壤类型，神经网络将使用这些类型来确定那里可能生长的树木类型。“树木类型”也是一个标称变量。然而，两者的大小都是固定的。我们只处理40种不同的土壤类型和七种不同的树木类型。

标称值既用于神经网络输入，也用于输出。当与神经网络输入一起使用时，标称值描述你试图识别的事物的属性。这的一个示例是土壤类型。当与神经网络输出一起使用时，标称值允许神经网络传达某物是什么。这的一个示例是神经网络输入所指定的土壤类型上可能生长的树木类型。

Encog支持两种不同的标称值编码方式。表示标称值的最简单方法称为“一对n”编码。一对n编码通常很难训练，尤其是当你试图编码的标称类型超过几种时。等边编码通常比简单的“一对n”编码是更好的选择。这两种编码类型将在接下来的两节中探讨。





## 理解 one-of-n 归一化

One-of-n is a very simple form of normalization. For an example, consider the forest cover example that we will examine in this chapter. The input to the neural network is statistics about a sample of forest region. The output signifies which of seven different tree types may be covering this land. The seven tree types are listed as follows:

- 云杉/冷杉
- 松果松
- 黄松
- 白杨/柳树
- 颤杨
- 道格拉斯冷杉
- 矮曲林

If we were using one-of-n normalization, the neural network would have seven output neurons. Each of these seven neurons would represent one tree type. The tree type predicted by the neural network would correspond to the output neuron with the highest activation.

Generating training data for one-of-n is relatively easy. Simply assign a +1 to the neuron that corresponds to the tree that should have been chosen, and a '-1' to the remaining neurons. For example, the Spruce/Fir tree type “ideal output” would be encoded as follows.

```
1,-1,-1,-1,-1,-1,-1
```

Likewise, the Ponderosa Pine would be encoded as follows.

```
-1,1,-1,-1,-1,-1,-1
```

The OutputOneOf class performs this sort of normalization. The one-of-n encoding is usually a good choice for input neurons. The example shown later in this chapter uses one-of-n to normalize the soil types used to predict the tree cover.

## 理解等边归一化

The output neurons are constantly checked against the ideal output values provided in the training set. The error between the actual output and the ideal output is represented by a percent. This can cause a problem for the one-of-n normalization method. Consider whether the neural network predicted a Spruce/Fir tree, when it should have predicted a Ponderosa Pine. We would have output and ideal as follows:

```
Ideal Output: 1,-1,-1,-1,-1,-1,-1
Actual Output: -1,1,-1,-1,-1,-1,-1
```

The problem is that only two output neurons are incorrect. We would like to spread the “guilt” for this error over more of the neurons. To do this, we must come up with a unique set of values for each. Each set of values should have an equal Euclidean distance from the others. The equal distance makes sure that incorrectly choosing tree 3 for tree 4 has the same error weight as choosing tree 5 for tree 1.

The following code segment shows how to use the Equilateral class to generate these values.

```
Equilateral eq = new Equilateral(7,-1,1);
for(int i=0;i<7;i++)
{
 StringBuilder line = new StringBuilder();
 line.Append(i);
 line.Append(':');

 double[] d = eq.Encode(i);

 for(int j=0;j<d.Length;j++)
 {
 if (j>0 )
 {
 line.Append(',');
 line.Append(d[j]);
 }
 Console.WriteLine(line.ToString());
}
```

This would produce the following output.

```
0:0.7637,0.4409,0.3118,0.2415,0.1972,0.1666
1:-0.7637,0.4409, 0.3118, 0.2415, 0.1972, 0.1666
2:0.0,-0.8819, 0.3118, 0.2415, 0.1972, 0.1666
3:0.0,0.0,-0.9354, 0.2415, 0.1972, 0.1666 ,
4:0.0,0.0,0.0,-0.9660, 0.1972, 0.1666
5:0.0,0.0,0.0,0.0,0,-0.9860,0.1666
6:0.0,0.0,0.0,0.0,0.0,0.0,-1.0
```

These are the values that would be used for tree types 0 through 6. As you can see the difference between each of these usually involves more than one neuron. This will spread the training more effectively. Equilateral normalization requires that there be at least three sets. If there are only two sets, simply use one-of-n encoding, as the error will have to be equally spread over the two output neurons, as there are only two.

The Euclidean normalization technique produces one fewer output neurons than one-of-n. Notice that each of the above sets contains only six numbers. This is a side effect of finding values that are equal in distance.

What is meant by each of the sets being equal in distance from each other? It means that their Euclidean distance is equal. The Euclidean distance can be calculated using Equation 6.2.

### 方程 6.2：欧氏距离

![](img/ca527e33755705ea7936d7eb25387bb5_168_0.png)

In the above equation the variable “l” represents the ideal output value, the variable “a” represents the actual output value. There are “n” sets of ideal and actual. Every set of values in the above listing will produce a Euclidean distance of 0.623. Euclidean normalization is implemented using the Equilateral class in Encog.

## 使用 DataNormalization 类

Encog supports normalization using the DataNormalization class. The normalization class works by accepting data through input fields and processing them into output fields. There are really two ways to use the DataNormalization class. They are summarized as follows:

- 批处理
- 单记录处理

In single record processing, you provide a set of numbers to be normalized. These numbers are normalized and returned to you. Batch processing accepts a data source and data target. All records are read from the data source, then normalized, and written to the data target. Often you will batch process data from one CSV file to another. Batch processing is particularly useful when training a neural network. Single record processing is very useful for when you are actually using the neural network.

## 批处理模式下使用归一化

The general format for using the **DataNormalization** class in batch mode is as follows.

```
DataNormalization norm = new DataNormalization();

norm.Report = this;
norm.Target = ...data target...;
norm.AddInputField(... Input Field 1 ...);
norm.AddInputField(... Input Field 2 ...);
norm.AddInputField(... Input Field 3 ...);

norm.AddOutputField(... Output Field 1 ...);
norm.AddOutputField(... Output Field 2 ...);
norm.AddOutputField(... Output Field 3 ...);

norm.AddSegregator(... Segregator 1...);

norm.Process();
```

First, a new **DataNormalization** object is created. Then a reporting object is specified. The reporting object will receive status updates as normalization progresses. A normalization job can take some time to process when dealing with large data sets.

Next, the input and output fields are added. The input fields specify the data sources to use. The data may come from one single source, or it may come from several to be aggregated together. The output fields specify how the data should be normalized. Segregators can also be added to trim some of the data. Segregators can be very useful for separating the data into groups. One group might be used to train the network, a second might be used to evaluate the network after it has been trained. The forest cover example, shown later in this chapter, will expand upon batch normalization processing.

## 单记录模式下使用归一化

Using a **DataNormalization** object in single record mode is a simplified form of batch mode. There is no need to specify a reporting object, segregators or data target. The results for a single record will be calculated very quickly and returned in an **INeuralData** object.

```
DataNormalization norm = new DataNormalization();

norm.AddInputField( ... Input Field 1 ... );
norm.AddInputField( ... Input Field 2 ... );
norm.AddInputField( ... Input Field 3 ... );

norm.AddOutputField(... Output Field 1 ... );
norm.AddOutputField(... Output Field 2 ... );
norm.AddOutputField(... Output Field 3 ... );

NeuralData input = norm.BuildForNetworkInput(data);
NeuralData output = this.network.Compute(input);
```

As you can see, the input and output fields are created, and added, just as before. However, rather than calling **Process**, we call **BuildForNetworkInput**. This method will create input suitable for the **Compute** method of the **BasicNetwork** class.

### 指定输入字段

Input fields map to the individual elements from the raw data. Output fields specify the normalized fields that are produced by the normalization class. However, these "output fields" will then become the input to the neural network. There is not necessarily a one-to-one correspondence between the normalization input fields and output fields. Some of the raw data may be ignored, or used to filter the rest of the data.

There are several different types of input fields that the Encog normalization class can work with. All input fields must implement the interface **InputField**. Input fields simply specify where to get a value from; they do not specify how to normalize it. The output fields will specify how fields are to be normalized. Input can be taken from a number of different sources. The different input field types are covered in the next sections.





## 使用 BasicInputField

**BasicInputField** 类是输入字段中最简单的。它是大多数其他输入字段类型的基类。它只是将当前值传递给输出字段。它无法从输入源读取。**BasicInputField** 本身很有用。在构建单记录模式的归一化对象时，它经常被使用。**BasicInputField** 对象可用于提供存储预归一化数据的位置。第 8 章“其他受监督训练方法”中的示例程序演示了此概念。

以下代码展示了如何为单记录模式设置 **BasicInputField**。

```
IInputField fuelIN;
norm.AddInputField(fuelIN = new BasicInputField());
fuelIN.Max = 200;
fuelIN.Min = 0;
```

这里可以看到一个用于存储航天器剩余燃料量的输入字段。这些行来自您将在第 8 章中看到的示例。这里可以看到已设置最小值和最大值。在批处理模式下，这些值将在处理数据时计算。但是，在单记录模式下，必须将 **min** 和 **max** 值提供给 Encog。

## 使用 InputFieldArray1D

要归一化的数据可以从一维数组中读取。数组中的每一行映射到将输入神经网络的一条记录。由于数组是一维的，每条记录只允许一个字段。当然，您可以通过使用多个 **InputFieldArray1D** 对象来聚合多个一维数组。以下代码展示了如何使用 **InputFieldArray1D** 对象。

```
double[] ARRAY_1D = { 1.0, 0.2, 0.3, 0.4, 0.5, 0 };
IInputField a;
double[] arrayOutput = new double[5];
NormalizationStorageArray1D target = new NormalizationStorageArray1D(arrayOutput);
Data.Normalization norm = new Data.Normalization();
norm.Report = new NullStatusReportable();
norm.Storage = target;
norm.AddInputField(a = new InputFieldArray1D(false, ARRAY_1D));
norm.AddOutputField(new OutputFieldRangeMapped(a, 0.1, 0.9));
norm.Process();
```

上述代码归一化 **ARRAY_1D** 中包含的值，并将其存储在 **arrayOutput** 中。您会注意到向 **InputFieldArray1D** 对象传递了两个参数，如下所示。

```
new InputFieldArray1D(false, ARRAY_1D)
```

第一个参数指定该字段是否实际由神经网络使用。如果值为 **false**，该字段可能仅用于比较目的。第二个参数指定实际数组。

一维数组每个数组只允许一个字段，这有些局限。Encog 还允许使用二维数组，这更灵活。

## 使用 InputFieldArray2D

Encog 可以使用二维数组归一化数据。数组的每一行变成一条记录。每列可用作单个输入字段。不需要使用数组中的每一列。以下代码段展示了如何使用 **InputFieldArray2D**。

```
double[][] ARRAY_2D = {
    new double[5] { 1.0, 2.0, 3.0, 4.0, 5.0 },
    new double[5] { 6.0, 7.0, 8.0, 9.0, 10.0 } };
IInputField a, b;
double[][] arrayOutput = new double[2][];
arrayOutput[0] = new double[2];
arrayOutput[1] = new double[2];
NormalizationStorageArray2D target = new NormalizationStorageArray2D(arrayOutput);
DataNormalization norm = new DataNormalization();
norm.Report = new NullStatusReportable();
norm.Storage = target;
norm.AddInputField(a = new InputFieldArray2D(true, ARRAY_2D, 0));
norm.AddInputField(b = new InputFieldArray2D(true, ARRAY_2D, 1));
norm.AddOutputField(new OutputFieldRangeMapped(a, 0.1, 0.9));
norm.AddOutputField(new OutputFieldRangeMapped(b, 0.1, 0.9));
norm.Process();
```

您会注意到向 InputFieldArray2D 对象传递了三个参数，如下所示。

```
InputFieldArray2D(true, ARRAY_2D, 0);
```

第一个参数指定该字段是否实际由神经网络使用。如果值为 false，该字段可能仅用于比较目的。第二个参数指定实际数组。零参数指定该字段应映射到的列。值零指定第一列。

## 使用 InputFieldCSV

最常用的输入字段类型之一是 InputFieldCSV 类。该类允许从 CSV 文件读取字段。输出字段通常也会写入 CSV 文件。以下代码展示了如何定义要从 CSV 文件读取的三个字段。

```
double[][] outputArray = new double[2][];
outputArray[0] = new double[3];
outputArray[1] = new double[3];
IInputField a;
IInputField b;
IInputField c;
DataNormalization norm = new DataNormalization();
norm.Report = new NullStatusReportable();
norm.Storage = new NormalizationStorageCSV(FILENAME);
norm.AddInputField(a = new InputFieldCSV(false, FILENAME, 0));
norm.AddInputField(b = new InputFieldCSV(false, FILENAME, 1));
norm.AddInputField(c = new InputFieldCSV(false, FILENAME, 2));

norm.AddOutputField(new OutputFieldRangeMapped(a, 0.1, 0.9));
norm.AddOutputField(new OutputFieldRangeMapped(b, 0.1, 0.9));
norm.AddOutputField(new OutputFieldRangeMapped(c, 0.1, 0.9));
norm.Storage = new NormalizationStorageArray2D(outputArray);

norm.Process();
```

您会注意到向 InputFieldCSV 对象传递了三个参数，如下所示。

```
new InputFieldCSV(false, FILENAME, 0)
```

第一个参数指定该字段是否实际由神经网络使用。如果值为 false，该字段可能仅用于比较目的。第二个参数指定 CSV 文件的文件名。零参数指定该字段应映射到的列。值零指定第一列。

## 使用 InputFieldNeuralDataSet

也可以从 INeuralDataSet 对象获取输入字段。这是通过使用 InputFieldNeuralDataSet 对象完成的。INeuralDataSet 对象更常作为归一化的目标，而不是源。但是，有时从 INeuralDataSet 进行归一化可能很有用。以下代码从 INeuralDataSet 读取并将结果归一化到二维数组中。

```
IInputField[] a, b;
double[][] arrayOutput = new double[2][];
arrayOutput[0] = new double[2];
arrayOutput[1] = new double[2];
BasicNeuralDataSet dataset = new BasicNeuralDataSet(ARRAY_2D, null);
NormalizationStorageArray2D target = new NormalizationStorageArray2D(arrayOutput);
DataNormalization norm = new DataNormalization();
norm.Report = new NullStatusReportable();
norm.Storage = target;
norm.AddInputField(a = new InputFieldNeuralDataSet(false, dataset, 0));
norm.AddInputField(b = new InputFieldNeuralDataSet(false, dataset, 1));
norm.AddOutputField(new OutputFieldRangeMapped(a, 0.1, 0.9));
norm.AddOutputField(new OutputFieldRangeMapped(b, 0.1, 0.9));
norm.Process();
```

您会注意到向 InputFieldNeuralDataSet 对象传递了三个参数，如下所示。

```
new InputFieldNeuralDataSet(false, dataset, 0)
```

第一个参数指定该字段是否实际由神经网络使用。如果值为 false，该字段可能仅用于比较目的。第二个参数指定要使用的数据集。零参数指定该字段应映射到的列。值零指定第一列。

## 指定输出字段

Encog 使用输出字段处理输入字段。输出字段是将输入神经网络的内容。归一化的输出字段将成为神经网络的输入字段。如果在归一化对象上指定八个输出字段，则需要一个具有八个输入神经元的神经网络来接收这些数据。

有多种不同类型的输出字段。输出神经元的类型指定您正在使用的归一化类型。为不同的输入神经元使用不同的归一化类型非常常见。每个输出神经元通常映射到单个输入字段。此输出字段将处理该输入字段的值。有时输出字段不会映射



针对特定输入字段。这样的输出字段被视为合成字段。合成字段将在本节后面讨论。

Encog目前支持两种类型的输出字段。分组字段与其他输出字段分组在一起。组内成员的值相互影响。非分组字段独立运作。在本节中，您将了解分组和非分组字段。我们将从字段组开始。

## 了解字段组

Encog支持的多个输出字段可以属于字段组。字段组是与组对象关联的对象集合。任何组对象都必须是实现 IFieldGroup 接口的类。分组字段不独立运作。组内的其他分组字段会影响组中单个字段的值。

## 使用 OutputFieldMultiplicative

OutputFieldMultiplicative 对象实现了使用乘法归一化的分组字段。由于乘法归一化是分组的，单个分组字段的值将相互影响。以下代码展示了如何使用乘法归一化设置三个不同的输出字段。

```
MultiplicativeGroup group = new MultiplicativeGroup();
norm.AddOutputField(new OutputFieldMultiplicative(group,a));
norm.AddOutputField(new OutputFieldMultiplicative(group,b));
norm.AddOutputField(new OutputFieldMultiplicative(group,c));
```

乘法归一化算法确保所有分组字段都在 -1 到 +1 的范围内。此外，它确保它们的向量长度定义为 1。向量长度是平方和的平方根，如公式 6.3 所示。

### 公式 6.3：乘法归一化的向量长度计算

![](img/ca527e33755705ea7936d7eb25387bb5_176_0.png)

上述公式本质上对每个分组字段的值进行平方。得到的长度是这些单独平方值之和的平方根。然后我们将每个字段值除以该长度，如公式 6.4 所示。

### 公式 6.4：每个值的乘法归一化

\(\hat{x}_i = \frac{x_i}{l}, i = 0, ..., n - 1\)

乘法归一化类型对于向量量化非常有用。乘法归一化的一个问题是，它完全忽略了输入字段的符号。这是因为每个输入都被平方了。因此，Z轴归一化常被用来替代乘法归一化。

## 使用 OutputFieldZAxis

Z轴归一化也常与自组织映射一起使用。Encog 使用 **OutputFieldZAxis** 类实现 Z轴归一化。Z轴归一化与乘法归一化实现相同的目标，即使分组字段的向量长度为 1。以下代码展示了如何设置三个输入字段以使用 Z轴归一化进行归一化。

```
ZAxisGroup group = new ZAxisGroup();
norm.AddOutputField(new OutputFieldZAxis(group,a));
norm.AddOutputField(new OutputFieldZAxis(group,b));
norm.AddOutputField(new OutputFieldZAxis(group,c));
norm.AddOutputField(new OutputFieldZAxisSynthetic(group));
```

从上述代码中您应该注意到，输入和输出字段的数量不相同。Z轴归一化始终会比提供给它的输入字段多一个输出字段。这个额外的输出字段使用 **OutputFieldZAxisSynthetic** 类，称为合成字段。

要执行 Z轴归一化，需要计算一个归一化因子。该因子使用公式 6.5 计算。

### 公式 6.5：Z轴归一化因子

```
$f = \frac{1}{\sqrt{n}}$
```

归一化因子与实际数据独立计算。这使得数据的符号得以保留。然后将该因子应用于每个分组字段。此步骤在公式 6.6 中执行。

### 公式 6.6：使用 Z轴归一化因子进行归一化

```
$\mathcal{X}_i = f x_i, i = 0, ..., n - 1$
```

现在必须计算合成字段。Z轴归一化由此得名。这个额外字段被视为一个额外轴，就像计算机图形学中用于在二维显示器上呈现三维效果的虚拟 Z轴一样。合成字段使用公式 6.7 计算。

### 公式 6.7：Z轴合成字段

```
$s = f \sqrt{n - 1^2}$
```

当需要一致的向量长度时，应使用 Z轴归一化或乘法归一化。Z轴归一化通常比乘法归一化是更好的选择。乘法归一化可能优于 Z轴归一化的少数情况之一是，当所有输入字段都接近零时。在这种情况下，合成字段可能会主导它们。

## 使用 OutputFieldDirect

**OutputFieldDirect** 是一个非常简单的字段类，它只是将输入字段直接传递到输出。不执行归一化。以下代码展示了如何设置直接输出字段。

```
norm.AddOutputField(new OutputFieldDirect(inputField));
```

当输入字段已经过归一化或已在可接受范围内时，直接输出字段非常有用。

## 使用 OutputFieldRangedMapped

**OutputFieldRangedMapped** 字段对象允许将输入字段映射到特定范围。通常选择的范围是接近 -1 到 +1 或 0 到 +1 的范围。以下代码行展示了如何使用 **OutputFieldRangedMapped**。

```
norm.AddOutputField(
    new OutputFieldRangeMapped(inputField,0.0,1.0));
```

在上述代码中，字段 **InputField** 被映射到 0.0 到 1.0 之间的范围。这是最常用的神经网络归一化技术之一。

## 使用 OutputFieldEncode

**OutputFieldEncode** 字段对象允许将输入字段的不同范围映射到输出字段值。以下代码展示了此字段类型的典型设置。

```
OutputFieldEncode encode = new OutputFieldEncode(inputField);
encode.AddRange(0, 999, 0.1);
encode.AddRange(1000, 1999, 0.2);
encode.AddRange(2000, 2999, 0.3);
encode.CatchAll = 0.5;
```

这里您看到一个编码字段，它将对三个不同的范围进行编码。此代码还包含一个“兜底”值。如果输入字段在 0 到 999 之间，输出值将为 0.1。同样，如果输入字段在其他两个范围之间，输出将为 0.2 或 0.3。如果输入字段不匹配提供的任何范围，输出将为“兜底”值 0.5。如果未提供“兜底”值，则“兜底”默认为零。**OutputFieldEncode** 字段比 **OutputFieldRangeMapped** 字段提供更精确的控制；但是，范围需要手动定义。

## 使用 OutputOneOf

将要考察的最后两种输出字段类型用于编码标称值。标称值表示集合成员身份。本章后面我们将查看一个示例程序，该程序试图预测样本土地上将生长的树木类型。这种树木类型是标称值，因为从被调查土地中采样了七种不同的树木类型。

如前所述，该组在神经网络中有两种不同的表示方式。这两种方法称为 one-of-n 和等边归一化。有关 one-of-n 和等边归一化之间差异的更多信息，请参阅本章前面的材料。

在 Encog 中实现 one-of-n 编码请使用 **OutputOneOf** 类。以下代码行演示了如何设置 one-of-n 编码。

```
OutputOneOf outType = new OutputOneOf(1.0, 0.0);
outType.AddItem(coverType, 1);
outType.AddItem(coverType, 2);
outType.AddItem(coverType, 3);
outType.AddItem(coverType, 4);
outType.AddItem(coverType, 5);
outType.AddItem(coverType, 6);
outType.AddItem(coverType, 7);
norm.AddOutputField(outType, true);
```

并非所有输出字段对象都创建单个输出字段。上述代码实际上会创建七个输出字段。如果该项是某个集合的成员，则相应的输出字段值为 1.0，否则为 0.0。这两个值由创建名为 outType 的 **OutputOneOf** 对象的构造函数指定。

## 使用 OutputEquilateral

要使用等边归一化，应使用 **OutputEquilateral** 类。以下代码行展示了如何设置 **OutputEquilateral** 输出字段集。





```
OutputEquilateral outType = new OutputEquilateral(1.0, 0.0);
outType.AddItem(coverType, 1);
outType.AddItem(coverType, 2);
outType.AddItem(coverType, 3);
outType.AddItem(coverType, 4);
outType.AddItem(coverType, 5);
outType.AddItem(coverType, 6);
outType.AddItem(coverType, 7);
norm.AddOutputField(outType, true);
```

上面创建的 **OutputEquilateral** 对象实际上会创建六个输出字段。如前所述，在本章中，等边归一化实际上会创建比提供的项目数少一个的字段。因此，您必须至少有三个项目类，等边归一化才能生效。

## 使用隔离器

隔离器用于从归一化中排除某些记录。您可以根据输入字段值进行隔离，也可以简单地隔离一定比例的记录。这可以让您完全排除某些记录，或者将记录隔离到不同的集合中。这可以是构建训练集和评估集的一种非常有效的方法。

所有 Encog 隔离器都实现 **ISegregator** 接口。以下部分将探讨不同的 Encog 隔离类型。

### 使用 IndexRangeSegregator

当您确切知道数据集中有多少条记录，并且希望指定某个范围时，**IndexRangeSegregator** 非常有用。例如，如果您有 10,000 条记录，并且知道您想要第 1 到 7,500 条记录，您可以选择使用 **IndexRangeSegregator**。以下代码行说明了这一概念。

```
IndexRangeSegregator segregator =
new IndexRangeSegregator(0, 7499);
norm.AddSegregator(segregator);
```

这种简单方法有几个缺点。首先，您必须确切知道要归一化的值有多少个。其次，您收集的记录将全部相邻。如果您只是抓取前 7,500 条记录，您只能访问数据集第一部分的记录。最好能有更均匀的分布。

### 使用 IndexSampleSegregator

IndexSampleSegregator 不要求您知道数据集的大小，并且它提供了更均匀的分布。以下代码行展示了如何设置 IndexSampleSegregator。

```
IndexSampleSegregator segregator =
new IndexSampleSegregator(start, stop, size);
norm.AddSegregator(segregator);
```

变量 start、stop 和 size 指定如何选择元素。首先，您必须选择一个样本大小。在处理元素时，这个样本大小会反复重复。只有 start 和 stop 索引之间的元素才会被包含。例如，请考虑以下十条记录的列表。

- 记录 0
- 记录 1
- 记录 2
- 记录 3
- 记录 4
- 记录 5
- 记录 6
- 记录 7
- 记录 8
- 记录 9

我们将指定样本大小为五，起始索引为零，结束索引为三。以下记录将被包含。

- 记录 0：样本 0，样本索引 0，已包含
- 记录 1：样本 0，样本索引 1，已包含
- 记录 2：样本 0，样本索引 2，已包含
- 记录 3：样本 0，样本索引 3，已包含
- 记录 4：样本 0，样本索引 4，未包含
- 记录 5：样本 1，样本索引 0，已包含
- 记录 6：样本 1，样本索引 1，已包含
- 记录 7：样本 1，样本索引 2，已包含
- 记录 8：样本 1，样本索引 3，已包含
- 记录 9：样本 1，样本索引 4，未包含

因为样本在数据集中重复，因此实现了更均匀的分布。

### 使用 IntegerBalanceSegregator

有时训练集会包含某个特定项目过多的样本。请考虑本章将要介绍的森林覆盖示例。对于所有采样的土地区域，某些树木比其他树木常见得多。这可能导致更普遍的树木类型使训练数据饱和。为防止这种情况发生，数据应当平衡。IntegerBalanceSegregator 类可以执行此类平衡。以下代码行展示了如何设置 IntegerBalanceSegregator。

```
IntegerBalanceSegregator segregator = new IntegerBalanceSegregator(balanceField, count);
norm.AddSegregator(segregator);
```

您必须指定一个用于平衡的字段，称为 balanceField。此外，必须提供一个计数，以告诉 Encog balanceField 中每个唯一值的最大记录数。为了确定有多少个唯一集，Encog 会将 balanceField 中每个唯一值截断为整数。每个唯一整数最多允许 count 条记录。

归一化处理完成后，您可以显示平衡字段上每个唯一整数值存在的样本数量。以下代码展示了如何做到这一点。

```
norm.Process();
Console.WriteLine("Samples per tree type:");
Console.WriteLine(segregator.dumpCounts());
```

这将显示每棵树的计数简单列表。

### 使用 RangeSegregator

范围隔离器对象允许您因为某个输入字段的值落在特定范围内而排除记录。例如，森林覆盖数据包含一个字段，用于指定数据采集的荒野区域。如果您只想处理来自某个荒野区域的数据，您将使用范围隔离器。以下代码行展示了如何使用 RangeSegregator。

```
RangeSegregator seg = new RangeSegregator(inputField, false);
seg.AddRange(1, 10, true);
norm.AddSegregator(seg);
```

上述代码只允许 1 到 10 范围内的记录。AddRange 方法调用中的 true 值表示此范围内的值被包含。构造函数中的 false 值表示不属于任何定义范围的记录应被排除。

## 归一化目标

归一化目标指定 Encog 应该如何处理其生成的归一化数据。每个归一化目标都必须实现 INormalizationStorage 接口。为数组、CSV 字段和 INeuralDataSet 对象提供了归一化目标。以下部分描述了 Encog 归一化目标。

### 使用 NormalizationStorageArray1D 类

一维数组可用作归一化数据的目标。NormalizationStorageArray1D 类用于此目的。一维数组有限制，因为它只能容纳一个字段。以下代码展示了如何归一化到一维数组。

```
double[] arrayOutput = new double[5];
NormalizationStorageArray1D target =
new NormalizationStorageArray1D(arrayOutput);

DataNormalization norm = new DataNormalization();
norm.Storage = target;
```

从上述代码可以看出，一维数组被创建并传递给 **NormalizationStorageArray1D** 对象的构造函数。如果归一化类生成多个输出字段，将发生错误。为了支持每条记录多个字段，应使用 **NormalizationStorageArray2D** 类。

### 使用 NormalizationStorageArray2D

二维数组可用作归一化数据的目标。**NormalizationStorageArray2D** 类用于此目的。二维数组比一维数组限制少，因为它可以容纳多个字段。以下代码展示了如何设置以归一化到二维数组。

```
double[][] arrayOutput = new double[2][];
arrayOutput[0] = new double[2];
arrayOutput[1] = new double[2];

NormalizationStorageArray2D target = new NormalizationStorageArray2D(arrayOutput);

DataNormalization norm = new DataNormalization();
norm.setTarget(target);
```

从上述代码可以看出，二维数组被创建并传递给 **NormalizationStorageArray2D** 对象的构造函数。

### 使用 NormalizationStorageCSV

一种非常常见的技术是使用 CSV 文件来保存归一化数据。以下代码定义了一个将保存到 CSV 文件的归一化目标。

```
String file = "output.csv";
DataNormalization norm = new DataNormalization();
norm.Storage = new NormalizationStorageCSV(file);
```





一旦归一化过程完成，CSV 文件将保存归一化结果。然后可以使用此 CSV 文件进行神经网络训练。

## 使用 NormalizationStorageNeuralDataSet

你也可以直接将数据归一化到 INeuralDataSet 中。以下代码展示了如何创建新数据集并直接将其归一化。

```
DataNormalization norm = new DataNormalization();
norm.Storage = new NormalizationStorageNeuralDataSet(2, 1);
norm.Process();
INeuralDataSet training = norm.Storage.DataSet;
```

一旦归一化过程完成，数据集将包含归一化结果。

你也可以将已创建的 INeuralDataSet 传递给 BufferedNeuralDataSet 的构造函数。这是一种将归一化数据保存到二进制文件以供以后训练使用的强大技术。二进制文件的训练速度远快于 CSV 文件。以下代码行展示了如何操作。

```
BufferedNeuralDataSet buffer =
    new BufferedNeuralDataSet(filename);

DataNormalization norm = new DataNormalization();

norm.Storage = new NormalizationStorageNeuralDataSet(buffer);

buffer.BeginLoad(inputLayerSize, outputLayerSize);

norm.Process();

buffer.EndLoad();
```

上述代码将创建一个包含归一化结果的二进制文件。此二进制文件可用于以后训练神经网络。下一节中展示的森林覆盖示例使用了此技术。

## 运行森林覆盖示例

为了演示如何使用归一化，本章展示了一个示例，该示例试图预测一片荒野地区可能生长什么类型的树木。它将发布公开可用的数据。此示例旨在非常“贴近现实”。它演示了你在自己的神经网络项目中可能经历的步骤。设置和处理神经网络需要以下四个步骤。

- 获取数据
- 生成训练和评估文件
- 训练神经网络
- 评估神经网络

我们将在下一节从获取原始数据开始。

### 获取原始数据

我们将使用的数据来自美国森林服务局（USFS）。可以从加州大学欧文分校的以下网址下载。

http://kdd.ics.uci.edu/databases/covertype/covertype.html

待用数据描述如下（来自网站）。

> 给定观测值（30 x 30 米单元）的实际森林覆盖类型是根据美国森林服务局（USFS）第 2 区资源信息系统（RIS）数据确定的。自变量最初源自美国地质调查局（USGS）和 USFS 数据。数据为原始形式（未缩放），并包含用于定性自变量（荒野地区和土壤类型）的二进制（0 或 1）数据列。摘要统计 实例数（观测值）581010 属性数 54 属性分解 12 个度量，但 54 列数据（10 个定量变量，4 个二进制荒野区域和 40 个二进制土壤类型变量）。缺失属性值 无

你将下载的文件名为 **covtype.data**。此文件将在下一步中用于生成训练和评估数据。

## 生成数据文件

你应该将上一节中的 covtype.data 文件放在一个目录中。对于此示例，我将假设它位于 c:\data。你必须修改 Constant.cs 文件以反映此位置。你可以在这里看到要修改的行。

```
/// <summary>
// The base directory that all of the data for this example
// is stored in.
/// </summary>
public const String BASE_DIRECTORY = "c:\\data\\";
```

其他所有数据文件均基于此目录。要生成文件，请使用 generate 参数运行森林示例。你还必须指定 e 或 o 参数，以确定树类型应使用等边还是一热编码归一化。通常，使用等边归一化会获得更好的结果。有关等边归一化差异的更多信息，请参阅本章前面的材料。例如，要使用等边训练运行，你将使用 generate 参数。

```
ConsoleExamples ForestCover generate e
```

一旦程序执行，你将看到以下输出：

```
Step 1: Generate training and evaluation files
Generate training file
10000/0 Processing data (single pass)
20000/0 Processing data (single pass)
30000/0 Processing data (single pass)
40000/0 Processing data (single pass)
50000/0 Processing data (single pass)
60000/0 Processing data (single pass)
70000/0 Processing data (single pass)
80000/0 Processing data (single pass)
90000/0 Processing data (single pass)
100000/0 Processing data (single pass)
110000/0 Processing data (single pass)
120000/0 Processing data (single pass)
130000/0 Processing data (single pass)
140000/0 Processing data (single pass)
...
390000/0 Processing data (single pass)
400000/0 Processing data (single pass)
410000/0 Processing data (single pass)
420000/0 Processing data (single pass)
430000/0 Processing data (single pass)
```

### 生成评估文件

10000/0 Processing data (single pass)
20000/0 Processing data (single pass)
30000/0 Processing data (single pass)
40000/0 Processing data (single pass)
50000/0 Processing data (single pass)
60000/0 Processing data (single pass)
70000/0 Processing data (single pass)
80000/0 Processing data (single pass)
90000/0 Processing data (single pass)
100000/0 Processing data (single pass)
110000/0 Processing data (single pass)
120000/0 Processing data (single pass)
130000/0 Processing data (single pass)
140000/0 Processing data (single pass)

### 步骤 2：平衡训练以使每种树的数量相同

10000/0 Processing data (single pass)
20000/0 Processing data (single pass)

### 每种树类型的样本：

- 1 -> 3000 个
- 2 -> 3000 个
- 3 -> 3000 个
- 4 -> 2066 个
- 5 -> 3000 个
- 6 -> 3000 个
- 7 -> 3000 个

### 步骤 3：归一化训练数据

0/0 Analyzing file
10000/0 First pass, analyzing file
20000/0 First pass, analyzing file
10000/20066 Second pass, normalizing data
20000/20066 Second pass, normalizing data

首先，生成数据文件时，**covtype.data** 会被分割为训练数据和评估数据。训练数据占文件的 75%，名为 **training.csv**。评估数据占文件的 25%，名为 **evaluate.csv**。

接下来，训练数据会被平衡，使每种树类型最多有 3,000 个样本。数据中某一种树类型的数量远多于其他类型。这减少了训练时间，并防止某一种树类型用其模式饱和权重矩阵。平衡后的树数据写入文件 **balance.csv**。无需平衡评估数据。评估数据旨在反映神经网络训练后所面临的情况。我们不想对评估数据进行任何“预处理”。

数据平衡后必须进行归一化。**balance.csv** 文件中的数据仍为原始形式。此时数据已被精简，但仍与原始 **covtype.data** 文件中的形式相同。归一化数据写入 **normalized.csv**。这是将用于训练神经网络的文件。**DataNormalization** 对象也保存到 **forest.eg** 文件中。**forest.eg** 文件是一个 Encog XML 持久化文件。Encog 持久化将在第 7 章中介绍。用于归一化每个字段的确切过程将在本章后面审查森林示例源代码时介绍。

现在文件已生成，神经网络已准备好进行训练。训练将在下一节中介绍。

## 训练网络

提供了两种训练方法。第一种是简单的控制台模式训练。对于控制台训练，你必须在 **Constant.cs** 文件中指定希望神经网络训练多长时间。有一个名为 **TRAINING_MINUTES** 的常量指定训练网络的时间。默认值为 10 分钟，但你可以将其更改为任何喜欢的数字。更长的训练时间将产生更好的结果。你可以在这里看到设置。

```
/// <summary>
/// How many minutes to train for (console mode only)
/// </summary>
public const int TRAINING_MINUTES = 10;
```

要开始控制台模式训练，应使用以下命令。

```
ConsoleExamples ForestCover train
```


当然，您需要添加适当的路径和类路径信息。程序执行后，您将看到以下输出。

```
Converting training file to binary
Beginning training...
Iteration #1 Error:45.093191% elapsed time = 00:00:23 time left =
00:10:00
Iteration #2 Error:45.660918% elapsed time = 00:00:46 time left =
00:10:00
Iteration #3 Error:44.983507% elapsed time = 00:01:09 time left =
00:09:00
Iteration #4 Error:49.432105% elapsed time = 00:01:32 time left =
00:09:00
Iteration #5 Error:39.701852% elapsed time = 00:01:55 time left =
00:09:00
Iteration #6 Error:30.401943% elapsed time = 00:02:18 time left =
00:08:00
Iteration #25 Error:13.369462% elapsed time = 00:09:48 time left
= 00:01:00
Iteration #26 Error:13.275960% elapsed time = 00:10:14 time left
= 00:00:00
Training complete, saving network...
```

默认的十分钟不足以彻底训练神经网络。不过，它足以快速示例程序的功能。在此示例中，神经网络被训练到大约 13% 的误差。

也可以使用 GUI 进行训练。GUI 训练会显示训练统计信息，且无需指定训练时间。要以 GUI 训练模式启动，请使用 **traingui** 参数运行示例。

```
ConsoleExamples ForestCover traingui
```

当然，您需要添加适当的路径和类路径信息。程序执行后，您将看到训练对话框。图 6.1 显示了正在使用的 GUI 训练。

### 图 6.1: GUI 训练

![](img/ca527e33755705ea7936d7eb25387bb5_192_0.png)

当您准备停止训练时，只需单击“停止”，训练将停止。训练停止后，神经网络将保存到 **forest.eg** 文件。从上面的对话框可以看出，我运行了超过两天的训练。我允许它继续运行更久。不过，在此之后训练进展非常缓慢。在达到 63,328 次迭代时停止了训练。这花费了五天十一个小时。额外的三天训练仅将误差率从 7.4% 降低到了 7.19%。

既然神经网络已经训练完毕，是时候评估其性能了。

## 评估网络

在评估神经网络性能时，将使用 **evaluate.csv** 文件。该文件包含为评估保存的 25% 原始数据。要评估神经网络，应使用 evaluate 参数运行示例。

```
ConsoleExamples ForestCover evaluate
```

当然，您需要添加适当的路径和类路径信息。程序执行后，您将看到以下输出。

| 指标 | 值 |
|--------|-------|
| 总病例数 | 145253 |
| 正确病例数 | 92725 |
| 正确百分比 | 64% |

| 树类型 | 正确/总数 | 百分比 |
|-----------|---------------|------------|
| #0 | 35560/52986 | 67% |
| #1 | 39151/70779 | 55% |
| #2 | 6724/8947 | 75% |
| #3 | 650/681 | 95% |
| #4 | 2227/2384 | 93% |
| #5 | 3451/4348 | 79% |
| #6 | 4962/5128 | 97% |

上述输出来自误差率为 7.19% 的神经网络。总体而言，成功率为 62%。不过，您会注意到树类型 #1 是导致这一稍低分数的主要原因。其他大多数树类型的得分至少为 70% 或更高。有些甚至达到 90% 或更高。

进一步训练可能能够改进它。更高级的数据处理也可能改进它。此示例未使用“荒野区域”列。该列指示数据收集所在的荒野区域。您可能希望将示例限制为仅一个荒野区域，或以某种方式将此字段纳入神经网络的输入数据中。四个区域相距较近，因此不太可能产生显著影响；然而，这是一个值得进一步研究的领域。

进一步细化结果的另一种方法可能是检查网络对树类型 0 持续错误猜测的树类型。可能是这两种树种非常相似，需要一些额外标准才能将它们区分开来。

在过去几个部分中，您了解了如何执行森林覆盖示例。在下一部分中，我们将研究森林示例是如何构建的。

## 理解森林覆盖示例

过去几个部分描述了如何执行森林覆盖示例。我们现在将查看森林覆盖神经网络示例背后的源代码。有几个文件构成了此示例。这些文件列于此。

- Constant.cs – 程序的配置信息。
- Evaluate.cs – 评估训练好的神经网络。
- ForestCover.cs – 程序的主入口点。
- GenerateData.cs – 生成数据文件。
- TrainNetwork.cs – 训练神经网络。

**Constant** 类包含您可以更改的配置项。例如，您可以设置要使用的隐藏神经元数量。默认情况下，程序使用 100 个隐藏神经元。程序的主入口点是 **ForestCover** 类。此类在清单 6.1 中显示。

### 清单 6.1: 森林覆盖程序入口点

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Util.Logging;
using Encog.Normalize;
using Encog.Persist;
using System.IO;
using ConsoleExamples.Examples;
using Encog.Examples.Adaline;

namespace Encog.Examples.Forest
{
    public class ForestCover : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(ForestCover),
                    "forest",
                    "Forest Cover Prediction",
                    "Predicts forest cover using normalization.");
                return info;
            }
        }

        private IExampleInterface app;

        public void Generate(bool useOneOf)
        {
            GenerateData generate = new GenerateData(this.app);
            generate.Step1();
            generate.Step2();
            DataNormalization norm = generate.Step3(useOneOf);
            EncogPersistedCollection encog =
            new EncogPersistedCollection(
            Constant.TRAINED_NETWORK_FILE, FileMode.CreateNew);
            encog.Add(Constant.NORMALIZATION_NAME, norm);
        }

        public void Train(bool useGUI)
        {
            TrainNetwork program = new TrainNetwork(this.app);
            program.Train(useGUI);
        }

        public void PerformEvaluate()
        {
            Evaluate evaluate = new Evaluate(this.app);
            evaluate.PerformEvaluate();
        }

        public void Execute(IExampleInterface app)
        {
            this.app = app;
            if (app.Args.Length < 1)
            {
                app.WriteLine(
                "Usage: ForestCover [generate [e/o]/train/traingui/evaluate] ");
            }
            else
            {
                Logging.StopConsoleLogging();
                if (String.Compare(
                app.Args[0], "generate", true) == 0)
                {
                    if (app.Args.Length < 2)
                    {
                        app.WriteLine("When using generate, you must specify an 'e' or an 'o' as the second parameter.");
                    }
                    else
                    {
                        bool useOneOf;
                        if (String.Compare(app.Args[1],
                        "e", true) == 0)
                        useOneOf = false;
                        else
                        useOneOf = true;
                        Generate(useOneOf);
                    }
                }
                else if (String.Compare(app.Args[0],
                "train", true) == 0)
                Train(false);
                else if (String.Compare(app.Args[0],
                "traingui", true) == 0)
                Train(true);
                else if (String.Compare(app.Args[0],
                "evaluate", true) == 0)
                PerformEvaluate();
            }
        }
    }
}
```

可以看出，此类主要负责将控制权传递给上面列出的其他类之一。我们将在以下各节中逐一检查这些类。

## 生成训练和评估数据

**Generate** 方法用于生成训练和评估数据。该方法首先接受一个参数，以确定是否应使用一对 n 归一化。

```
public void Generate(bool useOneOf)
{
```

接下来，将创建 **GenerateData** 类的一个实例。此类将在本节后面进行检查。

```
GenerateData generate = new GenerateData(this.app);
```

将执行生成过程的步骤一和步骤二。步骤一将数据分离到训练和评估文件中。步骤二平衡我们拥有的覆盖类型数量，以便某一覆盖类型不会使训练饱和。

```
generate.Step1();
generate.Step2();
```




文件生成的第 3 步已执行。获取步骤三所使用的 DataNormalization 对象。

```
DataNormalization norm = generate.Step3(useOneOf);
```

然后将归一化对象保存到 Encog 持久化文件中。Encog 持久化将在第 7 章中详细介绍。

```
EncogPersistedCollection encog =
new EncogPersistedCollection(
Constant.TRAINED_NETWORK_FILE, FileMode.CreateNew);
encog.Add(Constant.NORMALIZATION_NAME, norm);
```

Generate 方法使用了 GenerateData 类中的方法。GenerateData 类如清单 6.2 所示。

### 清单 6.2: 森林覆盖数据文件生成

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Normalize.Input;
using Encog.Normalize;
using Encog.Normalize.Output.Nominal;
using Encog.Normalize.Target;
using Encog.Normalize.Output;
using Encog.Normalize.Segregate.Index;
using Encog.Normalize.Segregate;

namespace Encog.Examples.Forest
{
    public class GenerateData : IStatusReportable
    {
        private IExampleInterface app;

        public GenerateData(IExampleInterface app)
        {
            this.app = app;
        }

        public void BuildOutputOneOf(DataNormalization norm,
            IInputField coverType)
        {
            OutputOneOf outType = new OutputOneOf(0.9, 0.1);
            outType.AddItem(coverType, 1);
            outType.AddItem(coverType, 2);
            outType.AddItem(coverType, 3);
            outType.AddItem(coverType, 4);
            outType.AddItem(coverType, 5);
            outType.AddItem(coverType, 6);
            outType.AddItem(coverType, 7);
            norm.AddOutputField(outType, true);
        }

        public void BuildOutputEquilateral(
            DataNormalization norm, IInputField coverType)
        {
            OutputEquilateral outType =
                new OutputEquilateral(0.9, 0.1);
            outType.AddItem(coverType, 1);
            outType.AddItem(coverType, 2);
            outType.AddItem(coverType, 3);
            outType.AddItem(coverType, 4);
            outType.AddItem(coverType, 5);
            outType.AddItem(coverType, 6);
            outType.AddItem(coverType, 7);
            outType.AddItem(coverType, 8);
            norm.AddOutputField(outType, true);
        }

        public void Copy(
            String source,
            String target,
            int start,
            int stop,
            int size)
        {
            IInputField[] inputField = new IInputField[55];

            DataNormalization norm = new DataNormalization();
            norm.Report = this;
            norm.Storage = new NormalizationStorageCSV(target);
            for (int i = 0; i < 55; i++)
            {
                inputField[i] = new InputFieldCSV(
                    true, source, i);
                norm.AddInputField(inputField[i]);
                IOutputField outputField =
                    new OutputFieldDirect(inputField[i]);
                norm.AddOutputField(outputField);
            }

            // load only the part we actually want,
            // i.e. training or eval
            IndexSampleSegregator segregator2 =
                new IndexSampleSegregator(start, stop, size);
            norm.AddSegregator(segregator2);
            norm.Process();
        }

        public void Narrow(
            String source, String target, int field, int count)
        {
            IInputField[] inputField = new IInputField[55];
            DataNormalization norm = new DataNormalization();
            norm.Report = this;
            norm.Storage = new NormalizationStorageCSV(target);
            for (int i = 0; i < 55; i++)
            {
                inputField[i] = new InputFieldCSV(true,
                    source, i);
                norm.AddInputField(inputField[i]);
                IOutputField outputField =
                    new OutputFieldDirect(inputField[i]);
                norm.AddOutputField(outputField);
            }
            IntegerBalanceSegregator segregator =
                new IntegerBalanceSegregator(
                    inputField[field], count);
            norm.AddSegregator(segregator);
            norm.Process();
            app.WriteLine("Samples per tree type:");
            app.WriteLine(segregator.DumpCounts());
        }

        public void Step1()
        {
            app.WriteLine(
                "Step 1: Generate training and evaluation files");
            app.WriteLine(
                "Generate training file");
            Copy(Constant.COVER_TYPE_FILE,
                Constant.TRAINING_FILE, 0, 2, 4); // take 3/4
            app.WriteLine("Generate evaluation file");
            Copy(Constant.COVER_TYPE_FILE,
                Constant.EVALUATE_FILE, 3, 3, 4); // take 1/4
        }

        public void Step2()
        {
            app.WriteLine(
                "Step 2: Balance training to have the same number of each tree");
            Narrow(Constant.TRAINING_FILE,
                Constant.BALANCE_FILE, 54, 3000);
        }

        public DataNormalization Step3(bool useOneOf)
        {
            app.WriteLine("Step 3: Normalize training data");
            IInputField inputElevation;
            IInputField inputAspect;
            IInputField inputSlope;
            IInputField hWater;
            IInputField vWater;
            IInputField roadway;
            IInputField shade9;
            IInputField shade12;
            IInputField shade3;
            IInputField firepoint;
            IInputField[] wilderness = new IInputField[4];
            IInputField[] soilType = new IInputField[40];
            IInputField coverType;
            DataNormalization norm =
                new DataNormalization();
            norm.Report = this;
            norm.Storage =
                new NormalizationStorageCSV(Constant.NORMALIZED_FILE);
            norm.AddInputField(inputElevation =
                new InputFieldCSV(true, Constant.BALANCE_FILE, 0));
            norm.AddInputField(inputAspect =
                new InputFieldCSV(true, Constant.BALANCE_FILE, 1));
            norm.AddInputField(inputSlope =
                new InputFieldCSV(true, Constant.BALANCE_FILE, 2));
            norm.AddInputField(hWater =
                new InputFieldCSV(true, Constant.BALANCE_FILE, 3));
            norm.AddInputField(vWater =
                new InputFieldCSV(true, Constant.BALANCE_FILE, 4));
            norm.AddInputField(roadway =
                new InputFieldCSV(true, Constant.BALANCE_FILE, 5));
            norm.AddInputField(
                shade9 = new InputFieldCSV(true, Constant.BALANCE_FILE, 6));
            norm.AddInputField(
                shade12 = new InputFieldCSV(true, Constant.BALANCE_FILE, 7));
            norm.AddInputField(
                shade3 = new InputFieldCSV(true, Constant.BALANCE_FILE, 8));
            norm.AddInputField(firepoint =
                new InputFieldCSV(true, Constant.BALANCE_FILE, 9));
            for (int i = 0; i < 4; i++)
            {
                norm.AddInputField(wilderness[i] =
                    new InputFieldCSV(true, Constant.BALANCE_FILE, 10 + i));
            }
            for (int i = 0; i < 40; i++)
            {
                norm.AddInputField(soilType[i] =
                    new InputFieldCSV(true, Constant.BALANCE_FILE, 14 + i));
            }
            norm.AddInputField(coverType =
                new InputFieldCSV(false, Constant.BALANCE_FILE, 54));
            norm.AddOutputField(
                new OutputFieldRangeMapped(inputElevation, 0.1, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(inputAspect, 0.1, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(inputSlope, 0.1, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(hWater, 0.1, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(vWater, 0.1, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(roadway, 0.1, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(shade9, 0.1, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(shade12, 0.1, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(shade3, 0.1, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(firepoint, 0.1, 0.9));

            for (int i = 0; i < 40; i++)
            {
                norm.AddOutputField(
                new OutputFieldDirect(soilType[i]));
            }

            if (useOneOf)
                BuildOutputOneOf(norm, coverType);
            else
                BuildOutputEquilateral(norm, coverType);

            norm.Process();
            return norm;
        }
        public void Report(int total, int current,
            String message)
        {
            app.WriteLine(current + "/" + total + " " + message);
        }
    }
}
```

**Copy** 方法由第一步使用两次。它基本上将一个 CSV 文件复制到另一个文件，同时分离掉一些数据。训练和评估 CSV 文件就是通过这种方式创建的。**Copy** 方法首先接受源文件和目标文件。**start**、**stop** 和 **size** 参数与 **IndexSampleSegregator** 一起使用。有关这三个参数含义的更多信息，请参阅本章前面关于 **IndexSampleSegregator** 的描述。

```
public void Copy(
String source,
String target,
int start,
int stop,
int size)
{
```

首先，我们创建一个输入字段数组，用于存储构成本章前面下载的覆盖类型 CSV 文件的 55 个字段。

```
IInputField[] inputField = new IInputField[55];
```

创建一个 DataNormalization 对象，它将进度报告给当前对象，并将归一化目标设置为 CSV 文件。这会将输出发送到 target 参数指定的 CSV 文件。

```
DataNormalization norm = new DataNormalization();
norm.Report = this;
norm.Storage = new NormalizationStorageCSV(target);
```

现在必须创建所有 55 个输入和输出字段。输入字段来自 CSV 文件中的字段，使用 InputFieldCSV。输出字段都是输入字段的直接副本，使用 OutputFieldDirect。

```
for (int i = 0; i < 55; i++)
{
    inputField[i] = new InputFieldCSV(true, source, i);
    norm.AddInputField(inputField[i]);
    IOutputField outputField =
        new OutputFieldDirect(inputField[i]);
    norm.AddOutputField(outputField);
}
```

接下来创建一个分离器。它将基于大小为 size 的样本进行工作。只有该样本中介于 start 和 stop 之间的索引才会被写入目标文件。

```
IndexSampleSegregator segregator2 =
    new IndexSampleSegregator(start, stop, size);
norm.AddSegregator(segregator2);
norm.Process();
}
```

除了分离之外，Copy 方法不执行实际的归一化。copy 方法由 Step1 方法使用。

```
public void Step1()
{
```

步骤一生成训练和评估文件。

```
app.WriteLine(
    "Step 1: Generate training and evaluation files");
app.WriteLine(
    "Generate training file");
```





首先，我们创建训练文件。我们指定样本大小为四。这将文件分成每四行一个部分。文件中的前四行构成第一个样本。第二四行构成下一个样本，依此类推。指定起始和停止索引为零和二意味着，对于四个大小的样本，我们将使用索引零、一和二。第三个将留给评估数据。结果，我们使用75%的数据进行训练。

```
Copy(Constant.COVER_TYPE_FILE,
Constant.TRAINING_FILE, 0, 2, 4); // take 3/4
```

接下来，我们创建评估文件。我们再次使用样本大小为四；但是起始和停止索引都是三。这意味着我们将只使用每个样本中的第四个样本（索引3）。

```
app.WriteLine("Generate evaluation file");
Copy(Constant.COVER_TYPE_FILE,
Constant.EVALUATE_FILE, 3, 3, 4); // take 1/4
```

结果是，我们使用25%的数据进行评估。窄化方法由步骤二使用，用于缩小文件范围，并允许每种树类型最多3,000个。

```
public void Narrow(
String source,
String target,
int field,
int count)
{
```

**Narrow** 方法接受要使用的源文件和目标文件。我们还指定要窄化的字段，以及允许的该字段的最大计数。此方法与 **Copy** 方法非常相似。我们创建55个字段，将其直接从输入字段复制到输出字段。

```
IInputField[] inputField = new IInputField[55];
DataNormalization norm = new DataNormalization();
norm.Report = this;
norm.Storage = new NormalizationStorageCSV(target);
for (int i = 0; i < 55; i++)
{
inputField[i] = new InputFieldCSV(true, source, i);
norm.AddInputField(inputField[i]);
IOutputField outputField =
new OutputFieldDirect(inputField[i]);
norm.AddOutputField(outputField);
}
```

**Narrow** 方法与 **Copy** 方法的区别在于，它使用了一个 **IntegerBalanceSegregator**。此隔离器将从指定的平衡字段中最多允许 **count** 个项目。

```
IntegerBalanceSegregator segregator =
    new IntegerBalanceSegregator(
        inputField[field], count);
    norm.AddSegregator(segregator);
```

现在执行归一化。

```
norm.Process();
app.WriteLine("Samples per tree type:");
app.WriteLine(segregator.DumpCounts());
}
```

**Narrow** 方法执行的最后一项活动是显示在平衡字段上找到的每个唯一值的计数。步骤三将实际归一化数据。这将在下一节中介绍。

## 归一化数据

**Step3** 方法归一化数据。它接受一个参数，用于指示是否使用一对n归一化。

```
public DataNormalization Step3(bool useOneOf)
{
    app.WriteLine("Step 3: Normalize training data");
}
```

首先，我们必须创建一些局部变量，用于设置归一化对象。

```
IInputField inputElevation;
IInputField inputAspect;
IInputField inputSlope;
IInputField hWater;
IInputField vWater;
IInputField roadway;
IInputField shade9;
IInputField shade12;
IInputField shade3;
IInputField firepoint;
IInputField[] wilderness = new IInputField[4];
IInputField[] soilType = new IInputField[40];
IInputField coverType;
```

创建归一化对象。它将向当前对象报告，并将输出到CSV文件。

```
DataNormalization norm = new DataNormalization();
norm.Report = this;
norm.Storage =
new NormalizationStorageCSV(Constant.NORMALIZED_FILE);
```

接下来，我们必须从数据文件中添加所有输入字段。共有55个。我们从高程字段开始，添加其他简单字段。

```
norm.AddInputField(elevation =
new InputFieldCSV(true, Constant.BALANCE_FILE, 0));
norm.AddInputField(inputAspect =
new InputFieldCSV(true, Constant.BALANCE_FILE, 1));
norm.AddInputField(inputSlope =
new InputFieldCSV(true, Constant.BALANCE_FILE, 2));
norm.AddInputField(hWater =
new InputFieldCSV(true, Constant.BALANCE_FILE, 3));
norm.AddInputField(vWater =
new InputFieldCSV(true, Constant.BALANCE_FILE, 4));
norm.AddInputField(roadway =
new InputFieldCSV(true, Constant.BALANCE_FILE, 5));
norm.AddInputField(shade9 =
new InputFieldCSV(true, Constant.BALANCE_FILE, 6));
norm.AddInputField(shade12 =
new InputFieldCSV(true, Constant.BALANCE_FILE, 7));
norm.AddInputField(shade3 =
new InputFieldCSV(true, Constant.BALANCE_FILE, 8));
norm.AddInputField(firepoint =
new InputFieldCSV(true, Constant.BALANCE_FILE, 9));
```

添加初始字段后，我们必须添加荒野区域和土壤类型。两者都是字段数组。有四个荒野区域和40种土壤类型。

```
for (int i = 0; i < 4; i++)
{
norm.AddInputField(wilderness[i] =
new InputFieldCSV(true, Constant.BALANCE_FILE, 10 + i));
}
```

```
for (int i = 0; i < 40; i++)
{
    norm.AddInputField(soilType[i] =
        new InputFieldCSV(true, Constant.BALANCE_FILE, 14 + i));
}
```

此字段是覆盖类型；它是CSV文件中的索引54。覆盖类型是我们试图预测的内容。

```
norm.AddInputField(coverType =
    new InputFieldCSV(false, Constant.BALANCE_FILE, 54));
```

对于初始字段，我们将它们范围映射到0.1到0.9之间的值。选择0.1和0.9而不是0.0和1.0，是为了防止数据过于接近神经网络允许的两端极端值。这是因为该神经网络将使用Sigmoid激活函数。

```
norm.AddOutputField(
    new OutputFieldRangeMapped(inputElevation, 0.1, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(inputAspect, 0.1, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(inputSlope, 0.1, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(hWater, 0.1, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(vWater, 0.1, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(roadway, 0.1, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(shade9, 0.1, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(shade12, 0.1, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(shade3, 0.1, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(firepoint, 0.1, 0.9));
```

土壤类型已经具有0或1的值，因此可以直接放入网络中。尝试0.1和0.9的值可能很有趣，以查看它们如何影响神经网络的效率。但是，因为这些是绝对布尔值，我们将它们放在0.0和1.0的两端极端值。

```
for (int i = 0; i < 40; i++)
{
 norm.AddOutputField(new OutputFieldDirect(soilType[i]));
}
```

覆盖类型使用等边或一对n进行归一化。方法 BuildOutputOneOf 和 BuildOutputEquilateral 可以在清单6.2中看到。

```
if (useOneOf)
 BuildOutputOneOf(norm, coverType);
else
 BuildOutputEquilateral(norm, coverType);
```

最后，执行归一化并返回归一化对象。

```
norm.Process();
 return norm;
}
```

训练数据现在已经归一化。神经网络可以进行训练。

## 训练网络

既然数据已准备就绪，就必须训练网络。训练代码如清单6.3所示。

### 清单6.3：森林覆盖网络训练

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks;
using Encog.Neural.NeuralData;
using Encog.Neural.Activation;
using Encog.Neural.Networks.Layers;
using Encog.Neural.Networks.Logic;
using Encog.Persist;
using Encog.Normalize;
using Encog.Neural.Data.Buffer;
using Encog.Util.Simple;
using System.IO;

namespace Encog.Examples.Forest
{
    public class TrainNetwork
    {
        private IExampleInterface app;

        public TrainNetwork(IExampleInterface app)
        {
            this.app = app;
        }

        public BasicNetwork GenerateNetwork(
            INeuralDataSet trainingSet)
        {
            BasicNetwork network = new BasicNetwork();
            network.AddLayer(
                new BasicLayer(new ActivationSigmoid(), true,
                    trainingSet.InputSize));
            network.AddLayer(new BasicLayer(
                new ActivationSigmoid(), true,
                Constant.HIDDEN_COUNT));
            network.AddLayer(
                new BasicLayer(new ActivationSigmoid(),
                    true, trainingSet.IdealSize));
            network.Logic = new FeedforwardLogic();
            network.Structure.FinalizeStructure();
            network.Reset();
            return network;
        }

        public void Train(bool useGUI)
        {
            app.WriteLine("Converting training file to binary");
            EncogPersistedCollection encog =
                new EncogPersistedCollection(
                    Constant.TRAINED_NETWORK_FILE, FileMode.Open);
            DataNormalization norm =
                encog.Find(
                    Constant.NORMALIZATION_NAME);

            EncogUtility.ConvertCSV2Binary(
                Constant.NORMALIZED_FILE, Constant.BINARY_FILE,
                norm.GetNetworkInputLayerSize(),
                norm.GetNetworkOutputLayerSize(), false);
            BufferedNeuralDataSet trainingSet =
```





new BufferedNeuralDataSet(Constant.BINARY_FILE);

BasicNetwork network = (BasicNetwork)encog.Find(
    Constant.TRAINED_NETWORK_NAME);
if (network == null)
{
    network = EncogUtility.SimpleFeedForward(
        norm.GetNetworkInputLayerSize(),
        Constant.HIDDEN_COUNT,
        0,
        norm.GetNetworkOutputLayerSize(),
        false);
}
if (useGUI)
{
    EncogUtility.TrainDialog(network, trainingSet);
}
else
{
    EncogUtility.TrainConsole(network,
        trainingSet, Constant.TRAINING_MINUTES);
}

app.WriteLine(
    "Training complete, saving network...");
encog.Add(Constant.TRAINED_NETWORK_NAME, network);
}
}

**Train** 方法将实际训练神经网络。传入一个参数，指示是否应使用 GUI 训练。

```
public void Train(bool useGUI)
{
```

网络和归一化对象从 **forest.eg** 文件中读取，这是一个 Encog 持久化文件。

```
app.WriteLine("Converting training file to binary");
EncogPersistedCollection encog =
    new EncogPersistedCollection(
        Constant.TRAINED_NETWORK_FILE, FileMode.Open);
DataNormalization norm =
    (DataNormalization)encog.Find(Constant.NORMALIZATION_NAME);
```

神经网络将从 normalized.csv 文件进行训练。通常，直接从 CSV 文件进行训练是个坏主意。CSV 文件包含 ASCII 编码的数字，并且必须为每一行传递这些数字。将所有神经元一次性解析并将其存储到二进制文件中要好得多。然后，神经网络将从这个二进制文件进行训练。要将 CSV 文件转换为二进制文件，请使用 ConvertCSV2Binary 方法。

```
EncogUtility.ConvertCSV2Binary(
Constant.NORMALIZED_FILE,
Constant.BINARY_FILE,
norm.GetNetworkInputLayerSize(),
norm.GetNetworkOutputLayerSize(),
false);
```

然后将创建一个 BufferedNeuralDataSet，它将从新创建的二进制文件中读取。这样可以训练可能太大而无法装入内存的文件。在需要行时，将从文件中读取它们。此外，由于它是二进制数据，不会浪费时间反复重新解析相同的行。

```
BufferedNeuralDataSet trainingSet =
new BufferedNeuralDataSet(Constant.BINARY_FILE);
```

使用实用函数创建一个新的神经网络。这个实用函数是创建简单前馈网络的快速方法。输入大小、隐藏层一大小、隐藏层二大小、输出层和激活函数类型都会传入。这些参数按此顺序传入。最后一个参数指定激活类型，false 表示 sigmoid，true 表示双曲正切。

```
BasicNetwork network = (BasicNetwork)encog.Find(
Constant.TRAINED_NETWORK_NAME);
if (network == null)
network = EncogUtility.SimpleFeedForward(
norm.GetNetworkInputLayerSize(),
Constant.HIDDEN_COUNT,
0,
norm.GetNetworkOutputLayerSize(),
false);
```

网络创建完成后，必须对其进行训练。还使用了一个实用方法来训练网络。在第 5 章中，我们通过循环并反复调用训练器的迭代方法进行了训练。你也可以使用 EncogUtility 的 TrainConsole 或 TrainDialog 方法来执行此训练。

```
if (useGUI)
{
    EncogUtility.TrainDialog(network, trainingSet);
}
else
{
    EncogUtility.TrainConsole(network,
        trainingSet, Constant.TRAINING_MINUTES);
}
```

你可以只通过调用 TrainConsole 方法使用控制台模式进行训练。你也可以使用 GUI 进行训练。使用 GUI 将显示图 6.1 中的对话框。

```
app.WriteLine("Training complete, saving network...");
encog.Add(Constant.TRAINED_NETWORK_NAME, network);
```

网络训练完成后，将其保存到 Encog 持久化文件中。

## 评估网络

网络训练完成后，可以对其进行评估。用于评估神经网络的代码如清单 6.4 所示。

### 清单 6.4：森林覆盖网络评估

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks;
using Encog.Normalize;
using Encog.Normalize.Output.Nominal;
using Encog.Neural.Data;
using System.IO;
using Encog.Persist;
using Encog.Util.CSV;
using Encog.Util;

namespace Encog.Examples.Forest
{
    public class Evaluate
    {
        private IExampleInterface app;

        private int[] treeCount = new int[10];
        private int[] treeCorrect = new int[10];

        public Evaluate(IExampleInterface app)
        {
            this.app = app;
        }

        public void KeepScore(int actual, int ideal)
        {
            treeCount[ideal]++;
            if (actual == ideal)
                treeCorrect[ideal]++;
        }

        public BasicNetwork LoadNetwork()
        {
            String file = Constant.TRAINED_NETWORK_FILE;

            if (!File.Exists(file))
            {
                app.WriteLine("Can't read file: " + file);
                return null;
            }

            EncogPersistedCollection encog =
                new EncogPersistedCollection(file, FileMode.Open);
            BasicNetwork network = (BasicNetwork)encog.Find(
                Constant.TRAINED_NETWORK_NAME);

            if (network == null)
            {
                app.WriteLine(
                "Can't find network resource: " + Constant.TRAINED_NETWORK_NAME);
                return null;
            }

            return network;
        }

        public DataNormalization LoadNormalization()
        {
            String file = Constant.TRAINED_NETWORK_FILE;

            EncogPersistedCollection encog =
                new EncogPersistedCollection(file, FileMode.Open);

            DataNormalization norm =
                (DataNormalization)encog.Find(
                Constant.NORMALIZATION_NAME);
            if (norm == null)
            {
                app.WriteLine(
                    "Can't find normalization resource: "
                    + Constant.NORMALIZATION_NAME);
                return null;
            }

            return norm;
        }

        public int DetermineTreeType(
            OutputEquilateral eqField, INeuralData output)
        {
            int result = 0;

            if (eqField != null)
            {
                result = eqField.Equilateral.Decode(output.Data);
            }
            else
            {
                double maxOutput = double.NegativeInfinity;
                result = -1;

                for (int i = 0; i < output.Count; i++)
                {
                    if (output.Data[i] > maxOutput)
                    {
                        maxOutput = output.Data[i];
                        result = i;
                    }
                }
            }

            return result;
        }

        public void PerformEvaluate()
        {
            BasicNetwork network = LoadNetwork();
            DataNormalization norm = LoadNormalization();

            ReadCSV csv = new ReadCSV(
                Constant.EVALUATE_FILE.ToString(), false, ',');
            double[] input = new double[norm.InputFields.Count];
            OutputEquilateral eqField = (OutputEquilateral)
                norm.FindOutputField(typeof(OutputEquilateral), 0);

            int correct = 0;
            int total = 0;
            while (csv.Next())
            {
                total++;
                for (int i = 0; i < input.Length; i++)
                    input[i] = csv.GetDouble(i);
                {
                    INeuralData inputData =
                        norm.BuildForNetwork(input);
                    INeuralData output = network.Compute(inputData);
                    int coverTypeActual = DetermineTreeType(
                        eqField, output);
                    int coverTypeIdeal = (int)csv.GetDouble(54) - 1;
                    KeepScore(coverTypeActual, coverTypeIdeal);

                    if (coverTypeActual == coverTypeIdeal)
                    {
                        correct++;
                    }
                }
            }
            app.WriteLine("Total cases:" + total);
            app.WriteLine("Correct cases:" + correct);
            double percent = (double)correct / (double)total;
            app.WriteLine("Correct percent:"
                + Format.PercentWhole(percent));
            for (int i = 0; i < 7; i++)
            {
                double p = ((double)this.treeCorrect[i]
                    / (double)this.treeCount[i]);

                app.WriteLine("Tree Type #"
                + i
                + " - Correct/total: "
                + this.treeCorrect[i]
                + "/" + treeCount[i] + "("
                + Format.FormatPercentWhole(p) + "%"));
            }
        }
    }
}
```

调用 **PerformEvaluate** 方法来评估神经网络。它首先加载网络和归一化对象。这两个对象都从 Encog 持久化文件中读取。

```
public void PerformEvaluate()
{
 BasicNetwork network = LoadNetwork();
 DataNormalization norm = LoadNormalization();
```

我们现在将打开评估文件以供 **ReadCSV** 对象使用。将读取评估文件的内容并评估网络。对于评估，我们只会遍历文件内容一次，因此像之前一样，不将 CSV 文件转换为二进制直接读取也是可以的。

```
ReadCSV csv = new ReadCSV(
 Constant.EVALUATE_FILE.ToString(), false, ',');
```

接下来，我们将所有输入字段读入一个 **double** 数组，该数组将呈现给神经网络。

```
double[] input = new double[norm.InputFields.Count];
```

我们还从归一化对象中获取 **OutputEquilateral** 对象。我们将使用 **OutputEquilateral** 来解释神经网络的结果，并查看神经网络正在预测哪种实际树类型。

```
OutputEquilateral eqField = (OutputEquilateral)
 norm.FindOutputField(typeof(OutputEquilateral), 0);
```

我们现在遍历 CSV 文件中的每一行。我们将统计 **correct** 记录的数量以及 **total** 记录的总数。





```
csharp
int correct = 0;
int total = 0;
while (csv.Next())
{
    total++;
}
```

神经网络的输入直接从 CSV 文件中读取，并加载到数组中以进行归一化。

```
csharp
for (int i = 0; i < input.Length; i++)
{
    input[i] = csv.GetDouble(i);
}
```

接下来，使用归一化对象对输入数据进行归一化。

```
csharp
INeuralData inputData =
    norm.BuildForNetworkInput(input);
```

将数据呈现给神经网络。输出将告诉我们网络为输入数据预测了什么树种。

```
csharp
INeuralData output = network.Compute(inputData);
```

神经网络使用转换为等边归一化数组的树种进行了训练。因此，神经网络的输出是归一化的，必须转换为实际的树种编号。**DetermineTreeType** 获取神经网络的等边归一化输出并将其转换为树种编号。我们还从 CSV 文件中获取理想的树种（本应被预测的树种）。

```
csharp
int coverTypeActual = DetermineTreeType(eqField, output);
int coverTypeIdeal = (int)csv.GetDouble(54) - 1;
```

**KeepScore** 方法是一个非常简单的方法，用于按树种基础跟踪神经网络的正确猜测次数。这使我们可以看到神经网络对某些树种的预测比其他树种更准确。

```
csharp
KeepScore(coverTypeActual, coverTypeIdeal);
```

我们还跟踪总的正确计数。

```
if (coverTypeActual == coverTypeIdeal)
{
    correct++;
}
```

最后，我们显示评估结果的统计信息。

```
app.WriteLine("Total cases:" + total);
app.WriteLine("Correct cases:" + correct);
double percent = (double)correct / (double)total;
app.WriteLine("Correct percent:"
    + Format.FormatPercentWhole(percent));
for (int i = 0; i < 7; i++)
{
    double p = (double)this.treeCorrect[i]
        / (double)this.treeCount[i];
    app.WriteLine("Tree Type #"
        + i
        + " - Correct/total: "
        + this.treeCorrect[i]
        + "/" + treeCount[i] + "(" + p + "%)"
        + Format.FormatPercentWhole(p) + ")");
}
```

我们现在将检查 **DetermineTreeType** 方法如何将神经网络的等边输出转换为实际的树种编号。**DetermineTreeType** 方法接收来自归一化对象的等边对象以及神经网络输出。

```
public int DetermineTreeType(
    OutputEquilateral eqField, INeuralData output)
{
```

我们将遍历等边对象中每个七种树种的所有等边编码。与神经网络输出欧几里得距离最低的那个被视为神经网络预测的树种。

```
int result = 0;
```

首先，我们检查是否使用了等边归一化。如果是，只需使用 Decode 方法。该方法将确定哪个树种具有最低的等边距离。

```
if (eqField != null)
{
    result = eqField.Equalateral.Decode(output.Data);
}
else
{
```

对于 one-of-n 编码，我们遍历所有输出神经元并查看哪个具有最高激活值。激活值最高的神经元对应于被预测的树种。

```
double maxOutput = double.NegativeInfinity;
result = -1;

for (int i = 0; i < output.Count; i++)
{
    if (output.Data[i] > maxOutput)
    {
        maxOutput = output.Data[i];
        result = i;
    }
}
```

最后，返回结果。

```
return result;
```

森林示例是创建基于 Encog 的应用程序以将输入数据分类到特定组的一个非常好的起点。在此示例中，树就是这些组。任何此类应用程序都必须经历生成数据、训练和评估的过程。

## 摘要

在本章中，您了解了如何为神经网络归一化数据。神经网络很少能直接处理原始数据。要归一化数据，您需要将数据限制并映射到特定范围。您还可以使用等边或 one-of-n 编码将标称数据转换为值数组。

Encog 提供了 **NormalizeData** 类来简化归一化。该类支持多种归一化类型。该类使用 **InputField**、**IOutputField**、**ISegregator** 和 **INormalizationStorage** 类。通过使用这四个基本类的子类，可以实现许多不同的归一化技术。

将 **InputField** 派生对象添加到 **NormalizeData** 类中，以定义原始输入数据的来源。CSV 文件是一种非常常见的选择，因为它们是存储多行数值数据的便捷方式。还为数组和 **INeuralDataSet** 对象定义了输入字段。

将 **IOutputField** 派生对象添加到 **NormalizeData** 类中，以定义如何归一化输入字段。Encog 支持多种不同的归一化类型。有针对乘法、z 轴、one-of-n、等边和范围映射归一化技术的归一化类型。

将 **ISegregator** 派生对象添加到 **NormalizeData** 类中，以定义哪些行不应被处理。有多种不同的分离器可用。您可以选择为训练或评估取样。您还可以根据字段值排除行。可以删除行以保持平衡，并防止某一行类型使网络饱和。

单个 **INormalizationStorage** 派生对象告诉 **NormalizeData** 对象如何处理归一化数据。数据可以写入多种目标，例如数组、CSV 文件和 **INeuralDataSet** 对象。

本章演示了一个尝试预测可能覆盖荒野区域的树种的示例。该示例使用了美国林务局提供的真实世界数据。该示例演示了如何归一化这些原始数据并预测森林覆盖率。该示例演示了神经网络编程中的许多常见技术，例如归一化、训练和评估。

本章还介绍了 Encog 持久化文件。这些文件可以包含不同类型的 Encog 对象。这些文件非常有用，因为正确训练神经网络可能需要几天时间。下一章将详细介绍 Encog 持久化文件并展示如何使用它们。

## 复习问题

- 1. 为什么有必要为神经网络归一化数据？
- 2. 描述以下每种 Encog 归一化对象类型的用途：输入字段、输出字段、分离器和输出目标。
- 3. Encog 在什么情况下需要执行“两遍”归一化过程？
- 4. z 轴归一化与乘法归一化有什么区别？您在什么情况下会使用每种？
- 5. one-of-n 归一化与等边归一化有什么区别？
- 6. 给定一个性别类型，其值为 male/female？您会使用 one-of-n 还是等边归一化？为什么？
- 7. 平衡分离器用于什么？
- 8. 直接从 CSV 文件读取训练数据可能很慢，因为每次迭代都必须重新解析数据。Encog 应用程序如何克服这一问题？
- 9. 描述典型神经网络程序中每个阶段（生成、训练和评估）发生了什么。
- 10. 二维数组相对于一维数组在输出存储方面有什么优势？

## 术语

- CSV
- EG 文件
- 等边归一化
- 欧几里得距离
- 评估
- 字段组
- 输入字段
- 乘法归一化
- 标称值
- 归一化
- 归一化目标
- 数值
- one-of-n 归一化
- 输出字段
- 分离器
- 训练
- 向量长度
- z 轴归一化





# 第 7 章：Encog 持久化

- Encog XML 持久化
- Encog 序列化
- Encog XML 格式

训练神经网络可能需要相当长的时间。你不希望在网络训练完成后失去所有这些工作。Encog 提供了多种保存这些数据的方法。你可以用两种主要方式存储 Encog 数据对象。你可以使用 Encog XML 持久化，也可以使用 .Net 自身的持久化。

.Net 提供了其自身的对象序列化方式，称为 .Net 序列化。.Net 序列化允许将多种不同的对象类型写入流，例如磁盘文件。Encog 的 .Net 序列化工作方式与使用 .Net 序列化保存任何 .Net 对象的方式相同。每个应支持序列化的重要 Encog 对象都使用 **可序列化** 注释。

.Net 序列化是存储 Encog 对象的快速方法。然而，它有一些重要的局限性。使用 .Net 序列化创建的文件只能由 Encog for .Net 使用。它们与 Encog for Java 不兼容。此外，.Net 序列化直接与底层对象绑定。因此，Encog 的未来版本可能与你的序列化文件不兼容。

要创建可与所有 Encog 平台一起使用的通用文件，你应该考虑 Encog XML 格式。可扩展标记语言（XML）是以人类可读文本文件表示数据的标准方式。有许多用于处理 XML 的工具。Encog XML 文件（扩展名为 .EG）以非常人类可读的 XML 格式存储。其意图是 .EG 文件可供 Encog 以外的程序使用，因为它们是相对简单的 XML 文件。此外，Encog .EG 文件在 Encog for Java 和 Encog for .Net 之间是可互换的。

本章将介绍 Encog 持久化的两种方法。我们将从 Encog XML 持久化开始。本章将以探讨神经网络如何在 Encog 持久化文件中保存而结束。

## 使用 Encog XML 持久化

Encog XML 持久化文件是 Encog 的原生文件格式。它们以 .EG 扩展名存储，通常称为 Encog EG 文件。Encog EG 格式是 Encog Workbench 处理文件的格式。此格式可在不同操作系统和 Encog 平台之间交换。Encog EG 格式应作为 Encog 应用程序的首选格式。

我们将在本节中先查看一个使用 Encog EG 文件的 XOR 示例。在后续章节中，我们将再次研究此示例，看看它如何使用 .Net 序列化。我们将从 Encog EG 持久化示例开始。

## 使用 Encog EG 持久化

使用 Encog EG XML 持久化非常简单。EncogPersistedCollection 类用于从 Encog EG 文件加载和保存对象。清单 7.1 展示了一个训练 XOR 网络，然后将训练好的神经网络持久化到 Encog EG 文件的示例。

### 清单 7.1：Encog XML 持久化

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using ConsoleExamples.Examples;
using Encog.Neural.NeuralData;
using Encog.Neural.Data.Basic;
using Encog.Util.Simple;
using Encog.Neural.Networks;
using Encog.Persist;
using System.IO;
using Encog.Util;

namespace Encog.Examples.Persist
{
    public class PersistEncog : IExample
    {
        private IExampleInterface app;
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(PersistEncog),
                    "persist-encog",
                    "Persist using .Net Serialization",
                    "Create and persist a neural network using .Net serialization.");
                return info;
            }
        }

        /// <summary>
        /// Input for the XOR function.
        /// </summary>
        public static double[][] XOR_INPUT = {
            new double[2] { 0.0, 0.0 },
            new double[2] { 1.0, 0.0 },
            new double[2] { 0.0, 1.0 },
            new double[2] { 1.0, 1.0 } };

        /// <summary>
        /// Ideal output for the XOR function.
        /// </summary>
        public static double[][] XOR_IDEAL = {
            new double[1] { 0.0 },
            new double[1] { 1.0 },
            new double[1] { 1.0 },
            new double[1] { 0.0 } };

        public void Execute(IExampleInterface app)
        {
            this.app = app;
            INeuralDataSet trainingSet =
                new BasicNeuralDataSet(XOR_INPUT,XOR_IDEAL);
            BasicNetwork network =
                EncogUtility.SimpleFeedForward(2, 6, 0, 1, false);
            EncogUtility.TrainToError(network,
                trainingSet, 0.01);
            double error = network.CalculateError(trainingSet);
            EncogPersistedCollection encog =
                new EncogPersistedCollection("saved.eg",
                FileMode.Create);
            encog.Add("test", network);
            network = (BasicNetwork)encog.Find("test");
            double error2 = network.CalculateError(trainingSet);
            app.WriteLine("Error before save to EG: "
                + Format.FormatPercent(error));
            app.WriteLine("Error after save to EG: "
                + Format.FormatPercent(error2));
        }
    }
}
```

此示例首先使用 XOR 数据创建训练集。

```csharp
INeuralDataSet trainingSet =
new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);
```

创建了一个具有 2 个输入神经元、6 个隐藏神经元和一个输出神经元的神经网络。它将使用 Sigmoid 激活函数。

```csharp
BasicNetwork network =
EncogUtility.SimpleFeedForward(2, 6, 0, 1, false);
```

神经网络将被训练，直到其误差率约为 1%。

```csharp
EncogUtility.TrainToError(network,
trainingSet, 0.01);
```

我们获取误差。在网络保存并重新加载后，我们将再次获取误差。

```csharp
double error = network.CalculateError(trainingSet);
```

创建一个 Encog 文件来存储网络。

```csharp
EncogPersistedCollection encog =
new EncogPersistedCollection("saved.eg",
FileMode.Create);
```

将网络保存到文件。

```csharp
encog.Add("test", network);
```

从文件重新加载网络。

```csharp
network = (BasicNetwork)encog.Find("test");
```

再次检查误差。这应该与之前的误差相同。

```csharp
double error2 = network.CalculateError(trainingSet);
```

```csharp
app.WriteLine("Error before save to EG: "
+ Format.FormatPercent(error));
app.WriteLine("Error after save to EG: "
+ Format.FormatPercent(error2));
```

将显示此误差。它应与网络保存之前的误差相同。

## Encog EG 兼容对象

任何实现 **IEncogPersistedObject** 接口的类都可以保存到 Encog EG 文件中。有一些有用的对象可以持久化，并且已经内置于 Encog 中。这些对象将在下一节中讨论。保存任何 Encog 对象的一般形式如下。

```csharp
encogCollection.Add("resource_name", encogObject);
```

加载 Encog 对象的一般形式如下：

```csharp
BasicNetwork network =
(BasicNetwork)encog.Find("resource_name");
```

此代码假设你正在使用 **基本网络**。只需将 **基本网络** 替换为你希望加载的类类型。

## 使用基本网络对象

**基本网络** 对象可以保存到 Encog EG 文件中。这些是 Encog 使用的神经网络。加载和保存 **基本网络** 对象的示例在本章前面已经给出。每个 Encog 可持久化对象都将遵循相同的格式。

## 使用神经数据集对象

**基本神经数据集** 对象在内存中保存训练集。这是唯一可以持久化到 Encog 的数据集类型。如果你尝试持久化任何其他 **INeuralDataSet** 派生类，该类将首先加载到内存中，然后转换为 **基本神经数据集** 对象。例如，如果你持久化了一个 SQL 数据集，连接信息将不会被持久化。相反，数据将从 SQL 数据库导出并保存。

## 使用属性数据对象

将配置信息保存到 Encog EG 文件中可能很有用。**属性数据** 对象的工作方式有点像哈希映射，因为它可以存储一系列名称-值对。你可以在 **属性数据** 对象中创建这些名称-值对，并将其存储在 EG 文件中。Encog 不直接使用 **属性数据** 对象；它们只是你用来存储程序可能需要的配置信息的方式。

## 使用文本数据对象

文本文件也可以存储在 Encog 中。**文本数据** 允许将字符串存储在 Encog EG 文件中。此字符串可以很长。它通常用于将“readme.txt”类型的信息附加到 Encog .EG 文件。

## 其他有用的 EG 文件操作

还有其他有用的类和方法可以与 Encog 持久化集合类一起使用。这些将在以下部分中介绍。

## 基于内存的 Encog 集合

**Encog 内存集合** 的工作方式类似于 C# Collection 对象。它允许将 Encog EG 文件的全部内容加载到内存中。使用刚才讨论的常规 **Encog 持久化集合** 对象，将允许你的应用程序支持非常大的 Encog EG 文件。然而，对于短文件，一次性加载和保存整个文件可能更简单。

**Encog 内存集合** 提供 **加载** 和 **保存** 方法。**加载** 方法将读取 Encog EG 文件的全部内容到内存中。**保存** 方法将集合的内容保存到磁盘上的 Encog EG 文件中。





## 列出 Encog EG 文件的内容

在 **EncogPersistedCollection** 上调用 **BuildDirectory** 函数将获取 Encog EG 文件中包含的资源列表。使用这些 **DirectoryEntry** 对象，您可以查看指定文件中所有 Encog 资源的名称和类型。

## 使用 .Net 序列化

也可以将标准 .Net 序列化与 Encog 神经网络和训练集一起使用。清单 7.2 显示了上一节中的同一示例，只不过它使用了 .Net 序列化。

### 清单 7.2: Encog .Net 序列化

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using ConsoleExamples.Examples;
using Encog.Neural.NeuralData;
using Encog.Neural.Data.Basic;
using Encog.Util.Simple;
using Encog.Persist;
using Encog.Neural.Networks;
using Encog.Util;

namespace Encog.Examples.Persist
{
    public class PersistSerial : IExample
    {
        private IExampleInterface app;

        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(PersistSerial),
                    "persist-serial",
                    "Persist using .Net Serialization",
                    "Create and persist a neural network using .Net serialization.");
                return info;
            }
        }
    }
}
```

```
// <summary>
// Input for the XOR function.
// </summary>
public static double[][] XOR_INPUT = {
    new double[2] { 0.0, 0.0 },
    new double[2] { 1.0, 0.0 },
    new double[2] { 0.0, 1.0 },
    new double[2] { 1.0, 0.0 } };
// <summary>
// Ideal output for the XOR function.
// </summary>
public static double[][] XOR_IDEAL = {
    new double[1] { 0.0 },
    new double[1] { 1.0 },
    new double[1] { 1.0 },
    new double[1] { 0.0 } };

public void Execute(IExampleInterface app)
{
    this.app = app;
    this.app = app;
    INeuralDataSet trainingSet =
        new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);
    BasicNetwork network =
        EncogUtility.SimpleFeedForward(2, 6, 0, 1, false);
    EncogUtility.TrainToError(network,
        trainingSet, 0.01);
    double error = network.CalculateError(trainingSet);
    SerializeObject.Save("encog.ser", network);
    network = (BasicNetwork)SerializeObject.Load(
        "encog.ser");
    double error2 = network.CalculateError(trainingSet);
    app.WriteLine("Error before save to ser: "
        + Format.FormatPercent(error));
    app.WriteLine("Error before after to ser: "
        + Format.FormatPercent(error2));
}
}
```

此示例首先使用 XOR 数据创建一个训练集。

```
INeuralDataSet trainingSet =
new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);
```

创建了一个具有 2 个输入神经元、6 个隐藏神经元和 1 个输出神经元的神经网络。它将使用 sigmoid 激活函数。

```
BasicNetwork network =
EncogUtility.SimpleFeedForward(2, 6, 0, 1, false);
```

神经网络将被训练，直到其误差率约为 1%。

```
EncogUtility.TrainToError(network,
trainingSet, 0.01);
```

我们获取误差。在网络保存并重新加载后，我们将再次获取误差。

```
double error = network.CalculateError(trainingSet);
```

网络保存到文件。

```
SerializeObject.Save("encog.ser", network);
```

网络被重新加载。

```
network = (BasicNetwork)SerializeObject.Load(
"encog.ser");
```

再次检查误差。这应该与之前的误差相同。

```
double error2 = network.CalculateError(trainingSet);
app.WriteLine("Error before save to ser: "
+ Format.FormatPercent(error));
app.WriteLine("Error before after to ser: "
+ Format.FormatPercent(error2));
```

将显示误差。它应该与网络保存之前相同。

## Encog XML 持久化文件的格式

Encog EG 文件具有非常特定的 XML 文件格式。任何程序都可以修改 Encog EG 文件或从中读取数据。只需了解其格式即可。本节将展示 Encog EG 文件的一般格式，并展示神经网络和训练数据如何存储到 Encog EG 文件中。清单 7.3 显示了一个空的 Encog EG 文件。

### 清单 7.3: 空的 Encog EG 文件

```
<Document>
<Header>
<platform>Java</platform>
<fileVersion>1</fileVersion>
<encogVersion>2.3.0</encogVersion>
<modified>Wed Nov 25 12:38:16 CST 2009</modified>
</Header>
<Objects></Objects>
</Document>
```

上述文件显示了 Encog EG 文件所需的最小元素。Encog EG 文件由两部分组成。第一部分是头部。头部存储有关文件的信息。platform 指定创建此文件的平台。Encog EG 文件旨在可互换。因此，platform 仅为跟踪目的而存储。文件版本指定文件格式。如果 Encog 文件格式更新到不再向后兼容的程度，此数字将递增。从 Encog 版本 2.3 开始，**fileVersion** 元素设置为 1。创建此文件的 Encog 版本也会保留，仅供参考。最后，头部元素还存储最后修改日期。此日期以平台相关的方式存储，Encog 不会使用它。

在 Header 之后是对象集合。Encog 对象将存储在对象集合中。在本节中，我们将看到两种不同的 Encog 对象是如何存储的，以及神经网络和训练数据是如何存储的。我们将从神经网络是如何存储的开始。

## 神经网络是如何存储的

Encog **BasicNetwork** 类设计得非常灵活。它可以包含多种不同形式的属性、层、层标签和其他对象。**BasicNetwork** 保存到 XML 的格式与内存中的对象不完全匹配。这允许对 Encog 进行升级的灵活性，而不会破坏文件格式。

本节并非旨在对 Encog EG 文件格式进行详尽定义。相反，它将突出一些更常用的 Encog 对象，这应该能让您了解 Encog EG 文件的结构。

我们将检查一个针对 XOR 运算符训练的神经网络，以及 XOR 运算符的训练数据。**BasicNetwork** XML 标记表示保存的 **BasicNetwork** 对象的开始。您可以在此处看到此标记的开头。

```
<BasicNetwork
 id="1"
 native="org.encog.neural.networks.BasicNetwork" description=""
 name="network-1">
```

所有 Encog 对象的开头都非常相似。您可以看到上面列出的 **id**。这是该对象的本地 ID。所有 Encog 对象都从 ID 1 开始。如果存储了第二个 **BasicNetwork**，它也将从 1 开始。**id** 标记仅用于在 Encog 对象内部引用。**BasicNetwork** 内部可能需要引用的任何子对象都将被分配依次更高的 **id** 值。**BasicNetwork** 不需要内部引用子对象，因此 id 值实际上并未使用。但是，所有 Encog 对象都将从 **id** 1 开始，**BasicNetwork** 也不例外。

**native** 标记指定对该对象进行编码的平台上的实际类名。native 属性是平台相关的；但是，它很少被使用。它仅在对象名称未知时提供一种“回退”机制。

**name** 属性非常重要。**name** 属性是 Encog 查找您尝试访问的资源类型的方式。不应有两个资源具有相同的名称。

接下来，有一个 **layers** 列表。此列表存储神经网络的层。每个层都包含在 **layer** 标记中；它们有一个 ID，将用于将层链接在一起。

```
<layers>
 <layer id="1">
```

此层包含一个 **BasicLayer**。这是最常见的 Encog 层类型；但是，您也可能会看到 **ContextLayer** 和 **RadialBasisFunctionLayer** 层，以及其他层，因为 Encog 是



进一步增强。第2章“Encog神经网络的组成部分”讨论了Encog可以使用的各种层类型。

```
<BasicLayer
id="1"
native="org.encog.neural.networks.layers.BasicLayer">
```

接下来，提供了一些关于该层的信息。对于此层，有两个神经元。x和y坐标均为50。Encog不会对任何类型的神经网络处理使用这些坐标。但是，Encog Workbench确实会使用它们来确定在哪里显示该层。

```
<neurons>2</neurons>
<x>50</x>
<y>50</y>
```

阈值连同权重一起，使神经网络能够学习。阈值存储在以下列表中：

```
<threshold>
-0.580476979917228,
0.9035488954678172
</threshold>
```

某些层使用激活函数。此层使用sigmoid激活函数。

```
<activation>
<ActivationSigmoid></ActivationSigmoid>
</activation>
</BasicLayer>
```

至此，该层介绍完毕。

```
</layers>
```

但是，神经网络中还有两个层。刚才看到的层是输入层。还有一个隐藏层和一个输出层。这些层在XML格式上与输入层非常相似，因此不会显示。

```
</layers>
```

层现已描述完毕。现在XML文档必须描述突触。

```
<synapses>
<synapse to="2" from="1">
```

此突触是一个**加权突触**。还有**无权重突触**对象和**直接突触**对象。它们都具有非常相似的格式。第2章讨论了可以构成Encog神经网络的各种层类型和突触。

```
<WeightedSynapse
 id="1"
 native=
 "org.encog.neuralnetworks.synapse.WeightedSynapse">
```

权重矩阵存储在weights标签内。权重矩阵保存连接两侧每个神经元之间的权重。每一行保存源层中两个神经元之一到目标层中三个神经元之一的连接。

```
<weights>
 <Matrix cols="3" rows="2">
 <row>-27.56342234018966,
 -47.032368713399975,
 -46.32991712253923
 </row>
 <row>64.8824309191636,
 3.00755949829821,
 -41.12878494573593</row>
 </Matrix>
 </weights>
 </WeightedSynapse>
 </synapse>
 </synapses>
```

某些神经网络包含属性。简单的前馈神经网络不包含。属性只是名称-值对。这允许为某些类型的神经网络保存重要的配置信息。第2章介绍了属性。

```
</properties>
</properties>
```

标签用于命名不同的层。某些神经网络要求层具有非常特定的标签名称。大多数神经网络都会有INPUT和OUTPUT层。以下标签演示了这一概念：

```
<tags>
<tag name="INPUT" layer="1"/>
<tag name="OUTPUT" layer="3"/>
</tags>
```

层、权重和阈值的计算方式由与神经网络一起使用的神经逻辑类决定。此神经网络使用简单的循环逻辑，这是Encog的默认设置。第2章介绍了其他神经逻辑类型。

```
<logic>SimpleRecurrentLogic</logic>
</BasicNetwork>
```

本节演示了如何存储为XOR运算符训练的前馈神经网络。这绝非对Encog中每种神经网络类型如何保存的详尽描述。大多数其他层和突触类型的持久化方式与您在本节中看到的非常相似。也许查看其他层和突触类型如何存储的最佳方法，就是使用Encog Workbench建模其他神经网络，然后检查源代码。

## 如何存储训练数据

训练数据也可以存储在Encog EG文件中。训练数据的格式非常简单。训练数据以标准Encog XML开始标签开头，如下所示。

```
<TrainingData id="1"
native=
"org.encog.neural.data.basic.BasicNeuralDataSet"
description="Training data"
name="data-1">
```

训练数据由训练项组成。每个训练项都有input和ideal标签。如果训练数据是受监督的，input和ideal都将包含有效值。无监督训练数据不包含ideal标签的任何值。

```
<Item>
    <Input>0,0</Input>
    <Ideal></Ideal>
</Item>
```

其余XOR训练项的处理方式类似。

```
<Item>
    <Input>1,0</Input>
    <Ideal>1</Ideal>
</Item>
<Item>
    <Input>0,1</Input>
    <Ideal>1</Ideal>
</Item>
<Item>
    <Input>1,1</Input>
    <Ideal>0</Ideal>
</Item>
</TrainingData>
```

您现在已经了解了如何存储神经网络和训练数据。这演示了在Encog EG文件中存储数据的基础。Encog中大多数其他数据类型都遵循类似的模式。查看Encog对象如何存储的最佳方法是在Encog Workbench中对其进行建模，然后检查XML文件。

## 摘要

在本章中，您了解了如何持久化Encog对象。Encog提供了两种持久化对象的方法。对象可以使用Encog EG XML格式或.Net Serialization进行持久化。

Encog EG XML格式是保存Encog神经网络的首选方式。EG文件可以包含多个Encog对象。这些对象使用其资源名称进行访问。EG文件可以在Encog支持的任何平台之间交换。

Encog还允许您使用.Net Serialization将对象存储到磁盘或流中。.Net Serialization比Encog EG文件更具限制性。

由于二进制文件是直接从对象自动存储的，即使对Encog对象进行最小的更改也可能导致文件不兼容。此外，您不能允许其他平台使用您的文件。

迄今为止创建的神经网络一直使用反向传播训练进行训练。反向传播训练不是神经网络训练的唯一形式。在下一章中，我们将看到如何使用模拟退火和遗传算法来训练神经网络。

## 复习问题

- 1. 保存Encog对象的首选方式是什么？
- 2. EG文件头中存储什么信息？
- 3. 如果要将EG文件的全部内容读入内存，应使用哪个类？
- 4. 从EncogPersistedCollection读取对象时使用哪个方法？
- 5. 如果尝试将对象添加到Encog EG文件，而文件中已包含同名对象，会发生什么情况？
- 6. 使用EncogPersistedCollection可以存储的任何对象的基类是什么？
- 7. 哪个Encog对象允许您将属性或配置信息存储到EG文件中？
- 8. 哪个Encog对象允许您将文本文件作为EG文件的一部分保存？
- 9. 当调用EncogPersistedCollection的add方法时，Encog对象是否会立即保存到磁盘？如果不是，实际何时保存？
- 10. 如果希望Encog Java和Encog .Net都能从同一文件读取您的网络，应如何持久化此网络？

## 术语

- 内存集合
- 持久化
- 可序列化

# 第8章：更多受监督训练

- 介绍月球着陆器示例
- 不使用训练集的受监督训练
- 使用遗传算法
- 使用模拟退火
- 带训练集的遗传算法和模拟退火

迄今为止，我们训练神经网络的唯一方式是使用受监督的反向传播训练方法。在本章中，我们将探讨一些非反向传播训练技术。本章中的神经网络将在没有训练集的情况下进行训练。它仍然是受监督的，因为神经网络输出的反馈会不断用于帮助训练神经网络。我们只是不会事先提供训练数据。

这种训练的两种常见技术是模拟退火和遗传算法。Encog为两者提供了内置支持。本章中的示例可以使用任一算法进行训练，这两种算法将在本章后面讨论。

本章中的示例展示了经典的“月球着陆器”游戏。该游戏已被实现多次，几乎与计算机本身一样古老。您可以在维基百科上阅读更多关于[月球着陆器游戏](http://en.wikipedia.org/wiki/Lunar_Lander_%28computer_game%29)的信息。

大多数月球着陆器游戏变体背后的想法非常相似。此处展示的示例程序的工作原理如下。月球着陆器航天器将开始下落。在下落过程中，它会加速。着陆器可以达到的最大速度称为“终端速度”。可以对着陆器应用推进器以减慢其下降速度。但是，燃料量有限。一旦燃料耗尽，着陆器将简单地下落，无法采取任何措施。

在本章中，我们将教导神经网络驾驶着陆器。这是一个非常简单的纯文本模拟。神经网络只有一个可用选项。它可以决定点火推进器或不点火推进器。不会事先创建任何训练数据。不会对神经网络应如何驾驶飞行器做出任何假设。如果我们使用训练集，我们会事先输入，



我们认为神经网络在某些情况下应该做的事情。在这个示例中，我们希望神经网络完全自主地学习一切。

然而，这仍然是受监督的训练。我们不会完全放任神经网络自行其是。我们会提供一种为神经网络打分的方法。要为神经网络打分，我们必须给它一些目标，然后计算一个数值，以确定神经网络实现其目标的程度。

这些目标是任意的，仅仅反映了为网络打分所选取的内容。目标总结如下。

- 尽可能轻柔地着陆
- 尽可能覆盖更多距离
- 节省燃料

第一个目标不是坠毁，而是尽可能轻柔地撞击月球表面。因此，撞击时的任何速度都是一个非常大的负分。神经网络的第二个目标是在下落过程中尽可能覆盖更多距离。为此，它需要尽可能长时间地保持在空中。保持在空中时间更长会获得额外加分。最后，如果飞船着陆时仍有燃料，将获得奖励分。评分计算可见公式 8.1。

## 公式 8.1：为神经驾驶员打分

```
score = (fuel · 10) + (velocity · 1000) + fuel
```

在下一节中，我们将运行月球着陆器示例，并观察它如何学习着陆航天器。

## 运行月球着陆器示例

要运行月球着陆器游戏，应执行 LunarLander 类。该类不需要参数。程序开始后，神经网络立即开始训练。它将循环 50 个 epoch（训练迭代），然后才会完成。如您所见，刚开始时，分数是一个负数。未经训练的神经网络的这些早期尝试是以高速撞击月球，并且没有覆盖多少距离。

```
Epoch #1 Score:-299.0
Epoch #2 Score:-299.0
Epoch #3 Score:-299.0
Epoch #4 Score:-299.0
Epoch #5 Score:-299.0
Epoch #6 Score:-299.0
Epoch #7 Score:-299.0
```

第七个 epoch 之后，分数开始增加。

```
Epoch #8 Score:-96.0
Epoch #9 Score:5760.0
Epoch #10 Score:5760.0
Epoch #11 Score:5760.0
Epoch #12 Score:5760.0
Epoch #13 Score:5760.0
Epoch #14 Score:5760.0
Epoch #15 Score:5760.0
Epoch #16 Score:5760.0
Epoch #17 Score:6196.0
Epoch #18 Score:6196.0
Epoch #19 Score:6196.0
```

分数将在 6,196 处徘徊一段时间，但在后续的 epoch 中会有所提高。

```
Epoch #45 Score:6275.0
Epoch #46 Score:6275.0
Epoch #47 Score:7347.0
Epoch #48 Score:7347.0
Epoch #49 Score:7460.0
Epoch #50 Score:7460.0
```

到第 50 个 epoch 时，已达到 7,460 分。本章使用的训练技术大量使用随机数。因此，当您运行此示例时，可能会得到完全不同的分数。

更多的 epoch 可能会产生训练更好的神经网络；但是，程序将其限制为 50。这个数字通常会产生相当熟练的神经驾驶员。一旦网络训练完成，我们将使用获胜的驾驶员运行模拟。我们每秒显示一次遥测数据。

神经驾驶员让飞船在空中保持了 911 秒。因此，我们不会显示每个遥测报告。但是，我们将突出显示这个神经驾驶员学到的一些有趣动作。神经网络学到最好的做法是让飞船自由下落一段时间。

## 获胜网络是如何着陆的：

```
Elapsed: 1 s, Fuel: 200 l, Velocity: -1.6200 m/s, 9998 m
Elapsed: 2 s, Fuel: 200 l, Velocity: -3.2400 m/s, 9995 m
Elapsed: 3 s, Fuel: 200 l, Velocity: -4.8600 m/s, 9990 m
Elapsed: 4 s, Fuel: 200 l, Velocity: -6.4800 m/s, 9983 m
Elapsed: 5 s, Fuel: 200 l, Velocity: -8.1000 m/s, 9975 m
Elapsed: 6 s, Fuel: 200 l, Velocity: -9.7200 m/s, 9965 m
Elapsed: 7 s, Fuel: 200 l, Velocity: -11.3400 m/s, 9954 m
Elapsed: 8 s, Fuel: 200 l, Velocity: -12.9600 m/s, 9941 m
Elapsed: 9 s, Fuel: 200 l, Velocity: -14.5800 m/s, 9927 m
Elapsed: 10 s, Fuel: 200 l, Velocity: -16.2000 m/s, 9910 m
Elapsed: 11 s, Fuel: 200 l, Velocity: -17.8200 m/s, 9893 m
Elapsed: 12 s, Fuel: 200 l, Velocity: -19.4400 m/s, 9873 m
Elapsed: 13 s, Fuel: 200 l, Velocity: -21.0600 m/s, 9852 m
Elapsed: 14 s, Fuel: 200 l, Velocity: -22.6800 m/s, 9829 m
Elapsed: 15 s, Fuel: 200 l, Velocity: -24.3000 m/s, 9805 m
Elapsed: 16 s, Fuel: 200 l, Velocity: -25.9200 m/s, 9779 m
Elapsed: 17 s, Fuel: 200 l, Velocity: -27.5400 m/s, 9752 m
Elapsed: 18 s, Fuel: 200 l, Velocity: -29.1600 m/s, 9722 m
Elapsed: 19 s, Fuel: 200 l, Velocity: -30.7800 m/s, 9692 m
Elapsed: 20 s, Fuel: 200 l, Velocity: -32.4000 m/s, 9659 m
Elapsed: 21 s, Fuel: 200 l, Velocity: -34.0200 m/s, 9625 m
Elapsed: 22 s, Fuel: 200 l, Velocity: -35.6400 m/s, 9590 m
Elapsed: 23 s, Fuel: 200 l, Velocity: -37.2600 m/s, 9552 m
Elapsed: 24 s, Fuel: 200 l, Velocity: -38.8800 m/s, 9514 m
Elapsed: 25 s, Fuel: 200 l, Velocity: -40.0000 m/s, 9473 m
Elapsed: 26 s, Fuel: 200 l, Velocity: -40.0000 m/s, 9431 m
Elapsed: 27 s, Fuel: 200 l, Velocity: -40.0000 m/s, 9390 m
```

您可以看到，在 27 秒时，距离地面 9,390 米，终端速度 '-40 m/s 已达到。-40 m/s 作为终端速度背后没有真正的科学依据；它只是被选为一个任意数字。拥有终端速度很有趣，因为神经网络学到一旦达到这个速度，飞船就不会加速。它们利用终端速度来节省燃料，并且只在接近地表时才"减缓下落"。在终端速度下的自由下落将持续一段时间。

最后，在距离地面 6,102 米时，推进器第一次点火。

```
Elapsed: 105 s, Fuel: 200 l, Velocity: -40.0000 m/s, 6143 m
Elapsed: 106 s, Fuel: 200 l, Velocity: -40.0000 m/s, 6102 m
THRUST
Elapsed: 107 s, Fuel: 199 l, Velocity: -31.6200 m/s, 6060 m
Elapsed: 108 s, Fuel: 199 l, Velocity: -33.2400 m/s, 6027 m
Elapsed: 109 s, Fuel: 199 l, Velocity: -34.8600 m/s, 5992 m
Elapsed: 110 s, Fuel: 199 l, Velocity: -36.4800 m/s, 5956 m
Elapsed: 111 s, Fuel: 199 l, Velocity: -38.1000 m/s, 5917 m
Elapsed: 112 s, Fuel: 199 l, Velocity: -39.7200 m/s, 5878 m
THRUST
Elapsed: 113 s, Fuel: 198 l, Velocity: -31.3400 m/s, 5836 m
Elapsed: 114 s, Fuel: 198 l, Velocity: -32.9600 m/s, 5803 m
Elapsed: 115 s, Fuel: 198 l, Velocity: -34.5800 m/s, 5769 m
Elapsed: 116 s, Fuel: 198 l, Velocity: -36.2000 m/s, 5733 m
Elapsed: 117 s, Fuel: 198 l, Velocity: -37.8200 m/s, 5695 m
```

速度逐渐减慢，因为神经网络决定每六秒点火一次推进器。这使得速度保持在 -35 m/s 左右。

```
THRUST
Elapsed: 118 s, Fuel: 197 l, Velocity: -29.4400 m/s, 5655 m
Elapsed: 119 s, Fuel: 197 l, Velocity: -31.0600 m/s, 5624 m
Elapsed: 120 s, Fuel: 197 l, Velocity: -32.6800 m/s, 5592 m
Elapsed: 121 s, Fuel: 197 l, Velocity: -34.3000 m/s, 5557 m
Elapsed: 122 s, Fuel: 197 l, Velocity: -35.9200 m/s, 5521 m
THRUST
Elapsed: 123 s, Fuel: 196 l, Velocity: -27.5400 m/s, 5484 m
Elapsed: 124 s, Fuel: 196 l, Velocity: -29.1600 m/s, 5455 m
Elapsed: 125 s, Fuel: 196 l, Velocity: -30.7800 m/s, 5424 m
Elapsed: 126 s, Fuel: 196 l, Velocity: -32.4000 m/s, 5392 m
Elapsed: 127 s, Fuel: 196 l, Velocity: -34.0200 m/s, 5358 m
Elapsed: 128 s, Fuel: 196 l, Velocity: -35.6400 m/s, 5322 m
THRUST
```

随着飞船越来越接近月球表面，这个最大允许速度开始降低。驾驶员正在减速飞船，当它越来越接近月球表面时。在距离表面大约 4,274 米时，神经网络决定现在应该每五秒推进一次。这使得下降速度减慢到大约 -28 m/s。

```
THRUST
Elapsed: 163 s, Fuel: 189 l, Velocity: -22.3400 m/s, 4274 m
Elapsed: 164 s, Fuel: 189 l, Velocity: -23.9600 m/s, 4250 m
Elapsed: 165 s, Fuel: 189 l, Velocity: -25.5800 m/s, 4224 m
Elapsed: 166 s, Fuel: 189 l, Velocity: -27.2000 m/s, 4197 m
Elapsed: 167 s, Fuel: 189 l, Velocity: -28.8200 m/s, 4168 m
THRUST
Elapsed: 168 s, Fuel: 188 l, Velocity: -20.4400 m/s, 4138 m
Elapsed: 169 s, Fuel: 188 l, Velocity: -22.0600 m/s, 4116 m
```





```
Elapsed: 170 s, Fuel: 188 l, Velocity: -23.6800 m/s, 4092 m
Elapsed: 171 s, Fuel: 188 l, Velocity: -25.3000 m/s, 4067 m
Elapsed: 172 s, Fuel: 188 l, Velocity: -26.9200 m/s, 4040 m
Elapsed: 173 s, Fuel: 188 l, Velocity: -28.5400 m/s, 4011 m
THRUST
```

通过偶尔使用更短的周期，神经驾驶员在距离表面仅906米时将其进一步减速。飞行器已减速至每秒-14米。

```
THRUST
Elapsed: 320 s, Fuel: 162 l, Velocity: -6.6800 m/s, 964 m
Elapsed: 321 s, Fuel: 162 l, Velocity: -8.3000 m/s, 955 m
Elapsed: 322 s, Fuel: 162 l, Velocity: -9.9200 m/s, 945 m
Elapsed: 323 s, Fuel: 162 l, Velocity: -11.5400 m/s, 934 m
Elapsed: 324 s, Fuel: 162 l, Velocity: -13.1600 m/s, 921 m
Elapsed: 325 s, Fuel: 162 l, Velocity: -14.7800 m/s, 906 m
THRUST
Elapsed: 326 s, Fuel: 161 l, Velocity: -6.4000 m/s, 890 m
Elapsed: 327 s, Fuel: 161 l, Velocity: -8.0200 m/s, 882 m
Elapsed: 328 s, Fuel: 161 l, Velocity: -9.6400 m/s, 872 m
Elapsed: 329 s, Fuel: 161 l, Velocity: -11.2600 m/s, 861 m
Elapsed: 330 s, Fuel: 161 l, Velocity: -12.8800 m/s, 848 m
Elapsed: 331 s, Fuel: 161 l, Velocity: -14.5000 m/s, 833 m
THRUST
```

这种短周期循环持续进行，直到飞行器显著降低其速度。它甚至会推进到在飞行最后几秒增加其高度的程度。

```
Elapsed: 899 s, Fuel: 67 l, Velocity: 5.3400 m/s, 2 m
Elapsed: 900 s, Fuel: 67 l, Velocity: 3.7200 m/s, 5 m
Elapsed: 901 s, Fuel: 67 l, Velocity: 2.1000 m/s, 8 m
Elapsed: 902 s, Fuel: 67 l, Velocity: 0.4800 m/s, 8 m
Elapsed: 903 s, Fuel: 67 l, Velocity: -1.1400 m/s, 7 m
Elapsed: 904 s, Fuel: 67 l, Velocity: -2.7600 m/s, 4 m
THRUST
Elapsed: 905 s, Fuel: 66 l, Velocity: 5.6200 m/s, 0 m
Elapsed: 906 s, Fuel: 66 l, Velocity: 4.0000 m/s, 4 m
Elapsed: 907 s, Fuel: 66 l, Velocity: 2.3800 m/s, 6 m
Elapsed: 908 s, Fuel: 66 l, Velocity: 0.7600 m/s, 7 m
Elapsed: 909 s, Fuel: 66 l, Velocity: -0.8600 m/s, 6 m
Elapsed: 910 s, Fuel: 66 l, Velocity: -2.4800 m/s, 4 m
THRUST
Elapsed: 911 s, Fuel: 65 l, Velocity: 5.9000 m/s, 0 m
```

最后，飞行器着陆，着陆速度非常柔和，为正5.9。

你可能会好奇为什么着陆器以5.9的速度着陆。这是由于程序中的一个小故障。这个“故障”被保留下来，因为它说明了一个重要点。当允许神经网络学习时，它们完全是独立的，并且会利用它们能找到的一切。

最终的正速度是因为程序决定在模拟周期的最后部分是否要推进。程序已经确定飞行器的高度低于零，并且已着陆。但神经网络“偷偷加入”了那最后一次推进。尽管飞行器已经着陆，且这次推进没有实际好处。然而，最后一次推进确实增加了神经网络的得分。

回顾公式8.1。在着陆时，每负一米每秒的速度，程序得分就会减少1,000。程序发现相反的情况也成立。每正一米每秒的速度，它也会获得1,000分。通过了解程序中的这个小特性，神经驾驶员可以获得更高的得分。

神经驾驶员学到了一些非常有趣的事情。我们没有制定策略并强加给网络。网络学习了它想做的事情。具体来说，这个驾驶员决定了以下事项：

- 自由下落一段时间以利用终端速度。
- 在某个时刻，中断自由下落并减速飞行器。
- 在接近表面时，慢慢降低速度。
- 着陆后进行最后一次推进，以最大化得分。

本示例中的神经驾驶员是使用遗传算法训练的。遗传算法和模拟退火将在本章后面讨论。首先，我们将了解着陆器是如何模拟的，以及其得分是如何实际计算的。

## 检查月球着陆器模拟器

我们现在将检查月球着陆器示例是如何创建的。我们将同时查看物理模拟是如何实现的，以及神经网络如何实际驾驶航天器。最后，我们将看到神经网络如何学习成为更好的驾驶员。

## 模拟着陆器

首先，我们需要一个类来模拟月球着陆的“物理”。我非常宽松地使用物理这个术语。本示例的目的更多在于神经网络如何适应人工环境，而不是任何现实的物理模拟。

所有物理模拟代码都包含在LanderSimulator类中。该类在清单8.1中显示。

### 清单8.1：模拟着陆器

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Util;

namespace Encog.Examples.Lunar
{
    public class LanderSimulator
    {
        public const double GRAVITY = 1.62;
        public const double THRUST = 10;
        public const double TERMINAL_VELOCITY = 40;

        public int Fuel { get; set; }
        public int Seconds { get; set; }
        public double Altitude { get; set; }
        public double Velocity { get; set; }

        public LanderSimulator()
        {
            this.Fuel = 200;
            this.Seconds = 0;
            this.Altitude = 10000;
            this.Velocity = 0;
        }

        public void Turn(bool thrust)
        {
            this.Seconds++;
            this.Velocity -= GRAVITY;
            this.Altitude += this.Velocity;
        }
```

```
if (thrust && this.Fuel > 0)
{
    this.Fuel--;
    this.Velocity += THRUST;
}
```

```
this.Velocity = Math.Max(
    -TERMINAL_VELOCITY, this.Velocity);
this.Velocity = Math.Min(
    TERMINAL_VELOCITY, this.Velocity);
```

```
if (this.Altitude < 0)
{
    this.Altitude = 0;
}
```

```
public String Telemetry()
{
    StringBuilder result = new StringBuilder();
    result.Append("Elapsed: ");
    result.Append(Seconds);
    result.Append(" s, Fuel: ");
    result.Append(this.Fuel);
    result.Append(" l, Velocity: ");
    result.Append(String.FormatDouble(Velocity, 4));
    result.Append(" m/s, ");
    result.Append((int)Altitude);
    result.Append(" m");
    return result.ToString();
}
```

```
public int Score()
{
    return (int)((this.Fuel * 10)
    + this.Seconds + (this.Velocity * 1000));
}
```

```
public bool Flying
{
    get
    {
        return (this.Altitude > 0);
    }
}
```

该类首先定义了一些对模拟很重要的常量。

```
public const double GRAVITY = 1.62;
public const double THRUST = 10;
public const double TERMINAL_VELOCITY = 40;
```

GRAVITY常数定义了月球上由重力引起的加速度。它设置为1.62，单位为米每秒。THRUST常数指定重力加速度将被抵消的米每秒数量。TERMINAL_VELOCITY是航天器向上或向下旅行的最快速度。

除了这些常量，模拟器程序还需要几个实例变量来维护状态。这些变量如下所示：

```
private int fuel;
private int seconds;
private double altitude;
private double velocity;
```

fuel变量保存剩余燃料量。seconds变量保存在空中的秒数。altitude变量保存当前高度（米）。velocity变量保存当前速度。正数表示飞行器正在向上移动。负数表示飞行器正在向下移动。

模拟器在以下构造函数中将值设置为合理的起始值：

```
public LanderSimulator() {
    this.fuel = 200;
    this.seconds = 0;
    this.altitude = 10000;
    this.velocity = 0;
}
```

飞行器初始拥有200升燃料。高度设置为地面以上10,000米。

Turn方法处理每个“回合”。一个回合是模拟器中的一秒钟。thrust参数指示航天器是否希望在此回合中推进。

```
public void Turn(bool thrust) {
```

首先，将经过的秒数增加一。减去GRAVITY常数的速度以模拟下落。

```
this.seconds++;
this.velocity-=GRAVITY;
```

当前速度增加高度。当然，如果速度为负，高度将降低。

```
this.altitude+=this.velocity;
```

如果在此回合中应用推进，则燃料减少一，速度增加THRUST常数。

```
if( thrust && this.fuel>0 ) {
  this.fuel--;
  this.velocity+=THRUST;
}
```

我们必须施加终端速度。我们不希望下落或上升速度快于终端速度。以下行确保我们上升速度不快于终端速度。

```
this.velocity= Math.Max(
  -TERMINAL_VELOCITY,
  this.velocity);
```

以下行确保我们下降速度不快于终端速度。

```
this.velocity = Math.Min(
  TERMINAL_VELOCITY,
  this.velocity);
```

以下行确保高度不会低于零。我们不希望模拟飞行器撞击得如此之重以至于进入地下。





if (this.altitude<0)
this.altitude = 0;
}

除了模拟代码之外，**LanderSimulator** 还提供两个实用函数。第一个用于计算得分。它应该只在航天器着陆后调用。此方法如下所示。

```
public int Score()
{
 return (int)((this.Fuel * 10)
 + this.Seconds + (this.Velocity * 1000));
}
```

**Score** 方法实现了公式 8.1。如您所见，它使用 **fuel**、**seconds** 和 **velocity** 根据前面的公式来计算得分。

此外，还提供了一种方法来确定航天器是否仍在飞行。如果高度大于零，则它仍在飞行。

```
public bool Flying
{
 get
 {
 return (this.Altitude > 0);
 }
}
```

在下一节中，我们将看到神经网络如何实际驾驶航天器并获得得分。

## 计算得分

**PilotScore** 类实现了神经网络驾驶航天器所需的代码。该类还在飞行器着陆后计算最终得分。此类在清单 8.2 中所示。

### 清单 8.2: 计算着陆器得分

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks.Training;
using Encog.Neural.Networks;

namespace Encog.Examples.Lunar
{
    public class PilotScore : ICalculateScore
    {
        private IExampleInterface app;

        public PilotScore(IExampleInterface app)
        {
            this.app = app;
        }

        public double CalculateScore(BasicNetwork network)
        {
            NeuralPilot pilot = new NeuralPilot(
                this.app, network, false);
            return pilot.ScorePilot();
        }

        public bool ShouldMinimize
        {
            get
            {
                return false;
            }
        }
    }
}
```

从以下行可以看出，**PilotScore** 类实现了 **ICalculateScore** 接口。

```
public class PilotScore : ICalculateScore
{
```

**ICalculateScore** 接口同时被 Encog 模拟退火和遗传算法使用。它用于确定神经网络解决给定问题的效果如何。低分可能是好是坏，取决于具体问题。

ICalculateScore 接口需要一个方法和一个属性。此方法名为 CalculateScore。该方法接受一个神经网络，并返回一个表示网络得分的 double 类型值。

```
public double CalculateScore(BasicNetwork network)
{
    NeuralPilot pilot = new NeuralPilot(
        this.app, network, false);
    return pilot.ScorePilot();
}
```

该属性返回一个值，以指示是否应最小化得分。

```
public bool ShouldMinimize
{
    get
    {
        return false;
    }
}
```

在此示例中，我们希望最大化得分。因此，ShouldMinimize 属性返回 false。

## 驾驶航天器

在本节中，我们将看到神经网络如何实际驾驶航天器。神经网络将接收环境信息，例如剩余燃料、高度和当前速度。然后神经网络将输出一个单一值，以指示神经网络是否希望推进。NeuralPilot 类执行此飞行。您可以在清单 8.3 中看到 NeuralPilot 类。

### 清单 8.3: 驾驶航天器

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks;
using Encog.Normalize;
using Encog.Normalize.Input;
using Encog.Normalize.Output;
using Encog.Neural.Data;

namespace Encog.Examples.Lunar
{
    public class NeuralPilot
    {
        private BasicNetwork network;
        private DataNormalization norm;
        private bool track;
        private IExampleInterface app;

        public NeuralPilot(IExampleInterface app,
            BasicNetwork network, bool track)
        {
            IInputField fuelIN;
            IInputField altitudeIN;
            IInputField velocityIN;

            this.track = track;
            this.network = network;
            this.app = app;

            norm = new DataNormalization();
            norm.AddInputField(fuelIN = new BasicInputField());
            norm.AddInputField(altitudeIN =
                new BasicInputField());
            norm.AddInputField(velocityIN =
                new BasicInputField());
            norm.AddOutputField(
                new OutputFieldRangeMapped(fuelIN, -0.9, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(altitudeIN, -0.9, 0.9));
            norm.AddOutputField(
                new OutputFieldRangeMapped(velocityIN, -0.9, 0.9));
            fuelIN.Max = 200;
            fuelIN.Min = 0;
            altitudeIN.Max = 10000;
            altitudeIN.Min = 0;
            velocityIN.Min = -LanderSimulator.TERMINAL_VELOCITY;
            velocityIN.Max = LanderSimulator.TERMINAL_VELOCITY;
        }

        public int ScorePilot()
        {
            LanderSimulator sim = new LanderSimulator();
            while (sim.Flying)
            {
                double[] data = new double[3];
                data[0] = sim.Fuel;
                data[1] = sim.Altitude;
                data[2] = sim.Velocity;

                INeuralData input =
                    this.norm.BuildForNetworkInput(data);
                INeuralData output = this.network.Compute(input);
                double value = output.Data[0];

                bool thrust;

                if (value > 0)
                {
                    thrust = true;
                    if (track)
                        app.WriteLine("THRUST");
                }
                else
                    thrust = false;

                sim.Turn(thrust);
                if (track)
                    app.WriteLine(sim.Telemetry());

                return (sim.Score());
            }
        }
    }
}
```

NeuralPilot 构造函数设置驾驶员以驾驶航天器。构造函数接收一个用于驾驶航天器的网络，以及一个布尔值，用于指示是否应将遥测数据跟踪到屏幕上。

```
public NeuralPilot(
    BasicNetwork network, bool track) {
```

构造函数首先设置一个 DataNormalization 对象。以下字段类型定义为局部变量：

```
public NeuralPilot(IExampleInterface app,
    BasicNetwork network, bool track)
{
    IInputField fuelIN;
    IInputField altitudeIN;
    IInputField velocityIN;
```

我们保存操作参数。track 变量保存到实例级别，以便程序稍后知道是否应显示遥测数据。

```
this.track = track;
this.network = network;
```

在上一章中，我们使用归一化将原始 CSV 文件转换为归一化 CSV 文件。在本章中，我们将以“实时”方式使用归一化。为此，我们首先创建一个归一化对象。

```
this.app = app;
norm = new DataNormalization();
```

神经驾驶员将有三个输入神经元和一个输出神经元。这三个输入神经元将向神经网络传达以下三个字段。

- 当前燃料电平
- 当前高度
- 当前速度

这三个输入字段将生成一个输出字段，以指示神经驾驶员是否希望点火推进。

要归一化这三个字段，您将它们定义为三个 **BasicInputField** 对象。然后将这些字段添加到归一化类中。

```
norm.AddInputField(fuelIN = new BasicInputField());
norm.AddInputField(altitudeIN = new BasicInputField());
norm.AddInputField(velocityIN = new BasicInputField());
```

我们使用 **BasicInputField**，因为这些字段非常简单；我们将提供数据。数据并非来自 CSV 文件、数组或其他更复杂的结构。我们将直接将原始值放入输入字段中。

我们还添加三个输出字段。回顾前一章，输入和输出字段是视角问题。这三个“输出字段”只是归一化的输出。它们将是神经网络的“输入”。

所有三个字段都使用 **OutputFieldRangeMapped** 对象进行归一化。这将把原始数据映射到此处指定的范围。在此示例中，范围将在 -0.9 到 +0.9 之间。

```
norm.AddOutputField(
    new OutputFieldRangeMapped(fuelIN, -0.9, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(altitudeIN, -0.9, 0.9));
norm.AddOutputField(
    new OutputFieldRangeMapped(velocityIN, -0.9, 0.9));
```

我们还必须为每个字段设置最小和最大原始数据值。这使归一化对象能够了解它们的真实范围，以便进行映射。在上一章中，这是自动完成的。但是，因为我们没有所有预先的训练数据，并且我们正在进行“实时”训练，因此我们必须对最小和最大原始数据值进行一些估计。

```
fuelIN.Max = 200;
fuelIN.Min = 0;
altitudeIN.Max = 10000;
altitudeIN.Min = 0;
velocityIN.Min = -LanderSimulator.TERMINAL_VELOCITY;
velocityIN.Max = LanderSimulator.TERMINAL_VELOCITY;
```

在此示例中，驾驶航天器的主要目的是获得得分。**ScorePilot** 方法计算此得分。它将模拟从航天器从轨道飞船投放到着陆的整个飞行过程。**ScorePilot** 方法计算此得分。

```
public int ScorePilot()
 {
```

此方法首先创建一个 **LanderSimulator** 对象。该对象将模拟本程序使用的非常简单的物理。

```
LanderSimulator sim = new LanderSimulator();
```




我们现在进入 **ScorePilot** 方法的主循环。只要飞船仍在飞行，它就会继续循环。只要飞船的高度大于零，它就仍在飞行。

```
while (sim.Flying)
{
```

我们首先创建一个数组来保存原始数据。原始数据直接从模拟器中获取。

```
double[] data = new double[3];
data[0] = sim.Fuel;
data[1] = sim.Altitude;
data[2] = sim.Velocity;
```

神经网络的输入是从归一化对象构建的。

```
INeuralData input = this.norm.BuildForNetworkInput(data);
```

将此数据馈送到神经网络，并收集输出。

```
INeuralData output = this.network.Compute(input);
```

这个单个输出神经元将确定是否应该点火推进器。

```
double value = output.Data[0];
bool thrust;
```

如果该值大于零，则将点火推进器。如果我们正在跟踪，还将显示推进器已点火。

```
if (value > 0)
{
    thrust = true;
    if (track)
        app.WriteLine("THRUST");
}
else
    thrust = false;
```

处理模拟器中的下一个“回合”，并在必要时推进。如果我们正在跟踪，还将显示遥测数据。

```
sim.Turn(thrust);
if (track)
    app.WriteLine(sim.Telemetry());
```

飞船现在已经着陆。根据先前讨论的标准返回得分。

```
return (sim.Score());
```

我们现在将了解如何训练神经驾驶员。

## 训练神经驾驶员

本示例可以使用遗传算法或模拟退火来训练神经驾驶员。Encog 对遗传算法和模拟退火的处理非常相似。一方面，你可以简单地提供一个训练集并使用模拟退火，或者像对待前馈网络一样使用遗传算法。我们将在本章后面看到一个示例，将这两种技术应用于 XOR 问题，你会发现它们与前馈训练有多么相似。

另一方面，遗传算法和模拟退火可以做前馈训练无法做到的事情。它们可以让你在没有训练集的情况下进行训练。这仍然是受监督的训练，因为你将使用本章前面开发的评分类。然而，你不需要想出训练数据。你只需要告诉神经网络它做得有多好。如果你能提供这个评分函数，模拟退火或遗传算法就可以训练神经网络。两种方法都将讨论。我们将从遗传算法开始。

## 什么是遗传算法

遗传算法试图模拟达尔文进化论以创建更好的神经网络。神经网络被简化为双精度变量数组。这个数组成为遗传序列。

遗传算法首先创建一群随机神经网络。该群体中所有神经网络都具有相同的结构，意味着它们具有相同数量的神经元和层。然而，它们都有不同的随机权重。

这些神经网络根据其“得分”进行排序。它们的得分由上一节讨论的评分方法提供。对于神经驾驶员，这个得分表示飞船着陆有多平稳。

顶部神经网络被选中“繁殖”。底部神经网络“死亡”。当两个网络繁殖时，我们通过拼接它们的 DNA 来模拟自然。在此情况下，从每个网络的双精度数组中取出拼接片段并将它们拼接在一起，以创建新的后代神经网络。后代神经网络占据了濒死神经网络留下的位置。

一些后代将被“突变”。也就是说，一些遗传物质将是随机的，而不是来自任何一方父母。这为基因库引入了所需的多样性，并模拟了自然的突变过程。

种群被排序，然后过程重新开始。每次迭代提供一个周期。如你所见，不需要训练集。所需的只是一个用于为每个神经网络评分的对象。当然，你可以使用训练集。为此，你只需使用一个提供的评分对象，它使用训练集为每个网络评分。

### 使用遗传算法

使用遗传算法非常简单。**NeuralGeneticAlgorithm** 类用于此目的。**NeuralGeneticAlgorithm** 类实现了 **ITrain** 接口。因此，构建后，它的使用方式与任何其他 Encog 训练类相同。

以下代码创建一个新的 **NeuralGeneticAlgorithm** 来训练神经驾驶员。

```
train = new NeuralGeneticAlgorithm(
    network, new FanInRandomizer(),
    new PilotScore(app), 500, 0.1, 0.25);
```

基础网络被提供以将神经网络的结构传达给遗传算法。遗传算法将忽略神经网络当前设置的权重。

提供随机化器，以便神经网络可以创建新的随机种群。**FanInRandomizer** 试图产生比通常使用的常规 **RangeRandomizer** 更不极端、更易于训练的初始权重。然而，任何随机化器都可以使用。

值 500 指定种群大小。较大的种群训练效果更好，但会占用更多内存和处理时间。0.1 用于突变 10% 的后代。0.25 值用于从种群的前 25% 中选择交配种群。

```
int epoch = 1;
```

现在训练器已设置好，我们可以像任何 Encog 训练对象一样训练神经网络。这里我们只迭代 50 次。这通常足以产生一个熟练的神经驾驶员。

```
for (int i = 0; i < 50; i++)
{
    train.Iteration();
    app.WriteLine("Epoch #" + epoch + " Score:" + train.Error);
    epoch++;
}
```

我们也可以使用 **EncogUtility** 类进行训练，就像上一章所做的那样。对于简单的训练，**EncogUtility** 通常是首选方法。然而，如果你的程序需要在每次迭代后执行某些操作，上述更手动的方法可能更可取。

## 什么是模拟退火

模拟退火也可以用于训练神经驾驶员。模拟退火与遗传算法相似，因为你应该提供一个评分对象。然而，在内部，它的工作方式截然不同。模拟退火模拟了冶金中的退火过程。

退火是将非常热的熔融金属缓慢冷却的过程。这种缓慢冷却过程使金属产生强而一致的分子结构。退火是一种允许生产不太可能断裂或粉碎的金属的过程。

类似的过程可以在神经网络上执行。要实现模拟退火，神经网络被转换为双精度值数组。这与遗传算法所做的过程完全相同。

随机性用于模拟加热和冷却效应。当神经网络仍然非常“热”时，神经网络现有权重的变化速度会加快。随着网络冷却，这种随机性会减慢。只有对网络得分产生积极影响的变化才会被保留。

## 使用模拟退火

要使用模拟退火来训练神经驾驶员，请在运行此示例时在命令行中传递参数 anneal。示例使用退火而不是遗传算法非常简单。它们都使用相同的评分函数并且可以互换。以下代码行在此示例中使用模拟退火算法。

```
if (app.Args.Length > 0 && String.Compare(app.Args[0],
"anneal", true) == 0)
{
    train = new NeuralSimulatedAnnealing(
        network, new PilotScore(app), 10, 2, 100);
}
```

模拟退火对象 **NeuralSimulatedAnnealing** 用于训练神经驾驶员。神经网络被传递，以及与使用遗传算法训练时所用的相同评分对象。

值十和二分别是起始温度和停止温度。它们不是真正的温度，以华氏度或摄氏度计。较高的数字会产生更多随机性；较低的数字产生较少随机性。以下代码显示如何应用此温度或因子。

```
public void Randomize()
{
    double[] array = NetworkCODEC.NetworkToArray(network);
    for (int i = 0; i < array.Length; i++)
        double add = NeuralSimulatedAnnealing.CUT
```




ThreadSafeRandom.NextDouble();
add /= this.anneal.StartTemperature;
add *= this.anneal.Temperature;
array[i] = array[i] + add;
}

```
NetworkCODEC.ArrayToNetwork(array, network);
```

```
}
```

数字 100 指定每次迭代从高温降到低温所需的循环次数。通常，循环次数越多，结果越准确。但是，数字越高，训练所需时间越长。

设置这些值没有简单的规则。通常，您需要尝试不同的值，看看哪个值能最好地训练您特定的神经网络。

## 使用训练集评分类

您也可以将训练集与遗传算法和模拟退火一起使用。以这种方式使用时，模拟退火和遗传算法与基于用途的反向传播训练略有不同。以这种方式使用时，没有评分函数。您只需使用 TrainingSetScore 对象，它接受训练集并用其对神经网络进行评分。

以这种方式使用时，弹性反向传播通常会优于遗传算法或模拟退火。当使用评分方法而不是训练集时，遗传算法或模拟退火表现尤为出色。此外，您有时可以使用模拟退火将反向传播从局部最小值中推出。我们将在循环神经网络一章中看到此示例。

### 清单 8.4：异或与遗传算法

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Layers;
using Encog.Neural.NeuralData;
using Encog.Neural.Data.Basic;
using Encog.Neural.Networks.Training.Genetic;
using Encog.Util.Randomize;
using Encog.Neural.Data;
using Encog.Neural.Networks.Training;
using ConsoleExamples.Examples;

namespace Encog.Examples.XOR.Genetic
{
    /// <summary>
    /// Learn to recognize the XOR pattern using a genetic
    /// training algorithm.
    /// </summary>
    public class XorGenetic : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(XorGenetic),
                    "xor-genetic",
                    "XOR Operator with a Genetic Algorithm",
                    "Use a Genetic Algorithm to learn the XOR operator.");
                return info;
            }
        }

        /// <summary>
        /// Input for the XOR function.
        /// </summary>
        public static double[][] XOR_INPUT = {
            new double[2] { 0.0, 0.0 },
            new double[2] { 1.0, 0.0 },
            new double[2] { 0.0, 1.0 },
            new double[2] { 1.0, 1.0 } };

        /// <summary>
        /// Ideal output for the XOR function.
        /// </summary>
        public static double[][] XOR_IDEAL = {
            new double[1] { 0.0 },
            new double[1] { 1.0 },
            new double[1] { 1.0 },
            new double[1] { 1.0 },
            new double[1] { 0.0 } };

        // <summary>
        // Program entry point.
        // </summary>
        // <param name="args">Not used.</param>
        public void Execute(IExampleInterface app)
        {
            BasicNetwork network = new BasicNetwork();
            network.AddLayer(new BasicLayer(2));
            network.AddLayer(new BasicLayer(3));
            network.AddLayer(new BasicLayer(1));
            network.Structure.FinalizeStructure();
            network.Reset();

            INeuralDataSet trainingSet =
                new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);

            ICalculateScore score =
                new TrainingSetScore(trainingSet);
            // train the neural network
            ITrain train = new NeuralGeneticAlgorithm(
                network, new FanInRandomizer(),
                score, 5000, 0.1, 0.25);

            int epoch = 1;

            do
            {
                train.Iteration();
                Console.WriteLine("Epoch #" + epoch
                    + ",Error=" + train.Error);
                epoch++;
            } while ((epoch < 5000) && (train.Error > 0.001));

            network = train.Network;

            // test the neural network
            Console.WriteLine("Neural Network Results:");
            foreach (INeuralDataPair pair in trainingSet)
            {
                INeuralData output = network.Compute(pair.Input);
                Console.WriteLine(pair.Input[0]
                    + "," + pair.Input[1]
                    + ", actual=" + output[0]
                    + ",ideal=" + pair.Ideal[0]);
            }
        }
    }
}
```

以下行创建基于训练集的遗传算法。首先，创建一个 **训练集评分对象**。

```csharp
ICalculateScore score = new TrainingSetScore(trainingSet);
```

然后，此对象可以与遗传算法或模拟退火一起使用。以下代码展示了它与遗传算法一起使用的情况。

```csharp
ITrain train = new NeuralGeneticAlgorithm( network, new FanInRandomizer(), score, 5000, 0.1, 0.25);
```

要将 **训练集评分对象** 与模拟退火一起使用，只需将其传递给模拟退火构造函数，如上所示。

## 总结

在本章中，您了解了如何使用遗传算法和模拟退火来训练神经网络。这两种技术都可以使用评分对象，而不是训练集。如果需要，这两种算法也可以使用训练集。

遗传算法试图模拟达尔文进化论。神经网络根据适应度进行排序。更好的神经网络被允许繁殖：较差的网络会被淘汰。下一代从最适应的神经网络中获取遗传物质。

模拟退火模拟冶金退火过程。网络的权重从高温降至低温。随着温度降低，选择最佳网络。这会产生一个适合获得更好分数的神经网络。

到目前为止，我们只了解了如何使用有监督训练。在有监督训练中，神经网络会收到关于其解决方案成功与否的反馈。这可以以训练集或评分函数的形式出现。无监督训练不会给神经网络提供此类指导。下一章将讨论无监督训练。

## 问题

- 1. 模拟退火和遗传算法被视为有监督训练还是无监督训练？为什么？
- 2. 从评分函数来看，高分还是低分更可取？
- 3. 如何将训练集与模拟退火或遗传算法一起使用？
- 4. 模拟退火如何使用 *"随机性"*？
- 5. 突变在遗传算法中的作用是什么？
- 6. 模拟退火和遗传算法相对于反向传播训练有哪些优势？
- 7. 当与训练集一起使用时，遗传算法和弹性反向传播哪个表现更好？
- 8. 遗传算法如何使用 *"随机性"*？
- 9. Encog 遗传算法会改变神经网络的结构吗？
- 10. 种群规模过大有哪些负面影响？

## 术语

- Annealing Cycles
- 退火循环

- Crossover
- 交叉

- Ending Temperature
- 结束温度

- Genetic Algorithms
- 遗传算法

- Lunar Lander Game
- 月球着陆器游戏

- Mutation
- 突变

- Score
- 分数

- Simulated Annealing
- 模拟退火

- Starting Temperature
- 起始温度

- Terminal Velocity
- 终端速度

# 第 9 章：无监督训练方法

- What is a Self Organizing Map?
- 什么是自组织映射？

- Mapping colors with a SOM
- 使用 SOM 映射颜色

- Training a SOM
- 训练 SOM

- Applying the SOM to the forest cover data
- 将 SOM 应用于森林覆盖率数据

本章重点介绍如何使用 Encog 实现自组织映射（SOM）。SOM 是一种特殊的神经网络，用于对数据进行分类。通常，SOM 会获取高分辨率数据并将其映射到单维或多维输出。这对于创建神经网络以查看其输入数据之间的相似性非常有用。芬兰学院的 Teuvo Kohonen 博士创建了 SOM。因此，SOM 有时也被称为 Kohonen 神经网络。

SOM 使用竞争性无监督训练算法进行训练。Encog 使用 **竞争性训练** 类实现此训练算法。这是本书中之前使用过的完全不同类型的训练。SOM 不使用训练集或评分对象。根本没有向神经网络提供明确定义的目标。SOM 唯一的 *"目标"* 类型是将相似的输入分组在一起。

本章将要考察的示例将以颜色作为输入并将相似颜色映射在一起。此 GUI 示例程序将直观地展示自组织映射如何将相似颜色分组在一起。

自组织映射的输出是拓扑的。此输出通常以 n 维方式查看。通常，输出是单维的，但也可以是二维、三维，甚至四维或更高。这意味着输出神经元的 *"位置"* 很重要。如果两个输出神经元彼此更接近，它们将比不那么接近的两个神经元更一起训练。

本书迄今考察的所有神经网络都不是拓扑的。在本书的先前示例中，神经元之间的距离并不重要。输出神经元 2 对输出神经元 1 的重要性，与输出神经元 100 相同。





## SOM 的结构与训练

Encog SOM 实现为一个两层神经网络。SOM 仅包含一个输入层和一个输出层。输入层将数据映射到输出层。当模式呈现到输入层时，激活值最高的输出神经元被视为获胜者。

SOM 网络中没有阈值，只有从输入层到输出层的权重。此外，仅使用线性激活函数。图 9.1 显示了在 Encog Workbench 中创建的 SOM。

### 图 9.1：自组织映射

![](img/ca527e33755705ea7936d7eb25387bb5_273_0.png)

上述插图中表示的 SOM 将在本章后面作为示例使用。它有三个输入神经元，将代表红、绿、蓝颜色分量。它有 2,500 个输出神经元，代表一个 50x50 的输出网格。

## 构建 SOM

我们现在将看看上述 SOM 将如何构建。此 SOM 将获得几种颜色进行训练。这些颜色将表示为 RGB 向量。单独的红、绿、蓝值范围在 -1 到 +1 之间。其中 -1 表示无颜色或黑色，+1 表示红、绿或蓝的全强度。这三个颜色分量构成了神经网络的输入。

输出是一个由 2,500 个神经元组成的网格，排列为 50 行 50 列。此 SOM 将在输出网格中将相似颜色组织在彼此附近。图 9.2 显示此输出。

### 图 9.2：输出网格

![](img/ca527e33755705ea7936d7eb25387bb5_274_0.png)

上述图像在本书的黑白版本中可能不如彩色版本清晰。然而，您可以看到相似颜色被分组在彼此附近。基于颜色的单一 SOM 是一个非常简单的示例，但它让您能够直观地看到 SOM 的分组能力。

## 训练 SOM

我们现在将看看 SOM 实际如何训练。训练过程将更新权重矩阵。权重矩阵是一个 3 x 2,500 矩阵。我们首先将权重矩阵初始化为随机值。然后选择 15 种训练颜色。这些只是随机颜色。

与之前的示例一样，训练将通过一系列迭代进行。然而，与前馈神经网络不同，SOM 网络通常使用固定数量的迭代进行训练。对于本章中的颜色示例，我们将使用 1,000 次迭代。

我们将从希望训练的颜色样本开始。我们将每次迭代选择一个随机颜色样本。我们将选择一个输出神经元，其权重与我们正在训练的颜色最接近匹配。训练模式是一个三个数字的向量。2,500 个输出神经元与三个输入神经元之间的权重也是一个三个数字的向量。我们计算权重与训练模式之间的欧几里得距离。两者都是三个数字的向量。这是通过方程 9.1 完成的。

### 方程 9.1：权重与输出神经元之间的欧几里得距离

distance = \sqrt{(p_1 - w_1)^2 + (p_2 - w_2)^2 + (p_3 - w_3)^2}

在上述方程中，变量 p 表示输入模式。变量 w 表示权重向量。通过对每个向量分量之间的差值进行平方，然后对结果求和取平方根，我们得到欧几里得距离。这衡量了每个权重向量与输入训练模式有多大差异。

此距离针对每个输出神经元计算。距离最短的输出神经元称为最佳匹配单元（BMU）。BMU 是将从训练模式中学习最多的神经元。BMU 的邻居将学习较少。现在我们有了 BMU，我们遍历矩阵中的所有权重。我们将根据方程 9.2 更新每个权重。

### 方程 9.2：SOM 学习函数

Wv(t + 1) = Wv(t) + \theta(v, t)\alpha(t)(D(t) - Wv(t))

在上述方程中，变量 t 表示时间或迭代编号。该方程的目的是计算结果权重向量 Wv(t+1)。下一个权重将通过在当前权重（即 Wv(t)）上添加来计算。我们本质上将计算当前权重与输入向量有多大差异。子句 D(t)-Wv(t) 给出了这个量。如果我们简单地将此值添加到权重，权重将完全匹配输入向量。我们不想这样做。因此，我们通过乘以两个比率来对其进行缩放。第一个比率由 theta 表示，是邻域函数。第二个比率是单调递减的学习率。

邻域函数考虑我们正在训练的输出神经元距离最佳匹配单元（BMU）有多近。对于较近的神经元，邻域函数将接近于一。对于较远的邻居，邻域函数将返回零。这控制了近邻和远邻如何被训练。我们将在下一节中看看邻域函数如何确定这一点。

学习率也缩放输出神经元将学习多少。此学习率与反向传播训练中使用的学习率相似。然而，随着训练的进行，学习率应当降低。此学习率必须单调递减。单调递减简单意味着函数输出仅随时间推移而降低或保持不变。随着时间增加，函数输出在任何间隔内都不会增加。

## 理解邻域函数

邻域函数确定每个输出神经元应当从当前训练模式中接受训练的程度。邻域函数将为最佳匹配单元（BMU）返回值一。这表明它应当比任何其他神经元接受最多的训练。距离 BMU 更远的神经元将接受较少的训练。邻域函数的工作就是确定这个百分比。

如果输出仅排列在一个维度中，则应使用简单的一维邻域函数。单维自组织映射将输出视为一个长数字数组。例如，单维网络可能有 100 个输出神经元，它们被简单视为一个长的一维 100 值数组。

二维 SOM 可能将这些相同的 100 个值视为一个网格，也许是一个 10 行 10 列的网格。实际结构保持不变；神经网络有 100 个输出神经元。唯一的区别是邻域函数。第一个将使用一维邻域函数；第二个将使用二维邻域函数。该函数需要能够考虑这个额外维度，并将其计入返回的距离中。

邻域函数也可以有三维、四维甚至更多维度的函数。二维是最流行的选择。

一维邻域函数也相当常见。三维或更多维度更不寻常。这实际上取决于计算一个输出神经元可以与另一个神经元有多少种接近方式。Encog 支持任意数量的维度，尽管每个额外维度都会大大增加所需的内存和处理能力。

高斯函数是邻域函数的流行选择。高斯函数有单维和多维形式。单维高斯函数如方程 9.3 所示。

### 方程 9.3：一维高斯函数

```
f(x) = ae^{-\frac{(x-b)^2}{2c^2}}
```

高斯函数的图表如图 9.3 所示。

### 图 9.3：一维高斯函数

![](img/ca527e33755705ea7936d7eb25387bb5_277_0.png)

从上述图表中您可以看出为什么高斯函数是邻域函数的流行选择。如果当前输出神经元是 BMU，则其距离（x 轴）将为零。因此，训练百分比（y-


轴) 是 100%。随着距离向正或负方向增加，训练百分比会降低。一旦距离足够大，训练百分比将接近零。

方程 9.3 中有几个常数控制着高斯函数的形状。常数 a 决定高斯函数的峰值，即高度。常数 b 决定高斯函数的中心。常数 c 决定曲线的宽度。变量 x 表示当前神经元距离 BMU 的距离。

上述高斯函数仅适用于一维输出数组。如果要使用二维输出网格，应使用高斯函数的二维形式。方程 9.4 展示了高斯函数的二维形式。

### 方程 9.4：二维高斯函数

```
f(x, y) = ae^{-\left(\frac{(x-b_1)^2}{2c_1^2} + \frac{(y-b_2)^2}{2c_2^2}\right)}
```

二维高斯函数的图形形式如图 9.3 所示。

### 图 9.4：二维高斯函数

![](img/ca527e33755705ea7936d7eb25387bb5_279_0.png)

高斯函数的二维形式采用单个峰值变量，但您可以为曲线的位置和宽度指定不同的值。该方程不需要对称。

您可能在想如何为神经网络设置高斯常数。峰值几乎总是 1。如果出于某种原因，您希望单方面降低训练效果，可以将峰值设置为低于 1 的值。然而，这更多是学习率的作用。中心几乎总是 0，因为您希望将曲线居中于原点。如果您更改了中心，那么除了 BMU 之外的神经元将获得完整的学习。您不太可能想这样做。对于多维高斯函数，您可能会将所有中心设置为 0，以真正将曲线居中于原点。

这就留下了高斯函数的宽度。宽度应设置为略小于网格或数组整个宽度的值。然后应逐渐减小宽度。宽度应单调递减，就像学习率一样。

## 强制获胜者

Encog SOM 竞争训练的一个可选功能是强制获胜者的能力。默认情况下，Encog 不会强制获胜者。但是，可以为 SOM 训练启用此功能。强制获胜者会尝试确保每个输出神经元至少在一个训练样本中获胜。这可以导致获胜者分布更均匀。然而，它也可能使数据偏斜，因为它在某种程度上“工程化”了神经网络。因此，默认情况下它是禁用的。

## 计算错误

在反向传播训练中，我们可以通过检查神经网络的当前误差来衡量训练的成功。在 SOM 中没有直接误差，因为没有预期输出。然而，Encog 接口 ITrain 公开了一个误差属性。该属性确实返回 SOM 误差的估计值。

误差被定义为任何 BMU 的“最差”，即最长的欧几里得距离。随着学习的进展，应尽量减小此值。这大致近似了 SOM 训练的效果。

## 在 Encog 中实现颜色 SOM

我们现在将看到颜色匹配 SOM 是如何实现的。该示例在 **SOMColors 窗体** 中实现。该类执行两个主要功能。首先，权重矩阵以颜色显示。其次，创建一个后台线程来训练 SOM。此示例如清单 9.1 所示。

### 清单 9.1：SOM 颜色

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.Threading;
using Encog.Neural.Networks.Synapse;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Training.Competitive;
using Encog.Neural.Networks.Training.Competitive.Neighborhood;
using Encog.Neural.Networks.Pattern;
using Encog.Neural.Data;
using Encog.Neural.Data.Basic;
using Encog.Util.Randomize;
using Encog.Util.MathUtil;

namespace SOMColors
{
    public partial class SOMColors : Form
    {
        public const int CELL_SIZE = 8;
        public const int WIDTH = 50;
        public const int HEIGHT = 50;

        private ISynapse synapse;

        private BasicNetwork network;
        private CompetitiveTraining train;
        private NeighborhoodGaussianMulti gaussian;
        private IList<INeuralData> samples;
        private int iteration;

        public SOMColors()
        {
            InitializeComponent();

            this.network = CreateNetwork();
            this.synapse =
            network.GetLayer(BasicNetwork.TAG_INPUT).Next[0];
            this.gaussian = new NeighborhoodGaussianMulti(
            SOMColors.WIDTH, SOMColors.HEIGHT);
            this.train = new CompetitiveTraining(
            this.network, 0.01, null, gaussian);
            train.ForceWinner = false;

            samples = new List<INeuralData>();
            for (int i = 0; i < 5; i++)
            {
                INeuralData data = new BasicNeuralData(3);
                data.Data[0] = RangeRandomizer.Randomize(-1, 1);
                data.Data[1] = RangeRandomizer.Randomize(-1, 1);
                data.Data[2] = RangeRandomizer.Randomize(-1, 1);
                samples.Add(data);
            }
        }
    }
}
}
this.train.SetAutoDecay(100, 0.8, 0.003, 30, 5);
}

private BasicNetwork CreateNetwork()
{
    BasicNetwork result = new BasicNetwork();
    SOMPattern pattern = new SOMPattern();
    pattern.InputNeurons = 3;
    pattern.OutputNeurons = SOMColors.WIDTH
        * SOMColors.HEIGHT;
    result = pattern.Generate();
    result.Reset();
    return result;
}

private void updateTimer_Tick(object sender, EventArgs e)
{
    this.iteration++;
    if (this.iteration > 100)
        this.updateTimer.Enabled = false;

    int idx = (int)(ThreadSafeRandom.NextDouble()
        *samples.Count);
    INeuralData c = samples[idx];

    this.train.TrainPattern(c);
    this.train.AutoDecay();

    DrawMap();
}

private int ConvertColor(double d)
{
    double result = 128 * d;
    result += 128;
    result = Math.Min(result, 255);
    result = Math.Max(result, 0);
    return (int)result;
}

private void DrawMap()
{
    Graphics g = this.CreateGraphics();
    for(int y = 0; y < HEIGHT; y++)
    {
        for(int x = 0; x < WIDTH; x++)
        {
            int index = (y*WIDTH)+x;
            int red = ConvertColor(this.synapse.WeightMatrix
                [0, index]);
            int green = ConvertColor(this.synapse.WeightMatrix
                [1, index]);
            int blue = ConvertColor(this.synapse.WeightMatrix
                [2, index]);
            Color c = Color.FromArgb(red, green, blue);
            Brush brush = new SolidBrush(c);
            g.FillRectangle(brush, x * CELL_SIZE,
                y * CELL_SIZE, CELL_SIZE, CELL_SIZE);
        }
    }
    g.Dispose();
}
}
```

我们现在将检查此示例的工作原理。

## 显示权重矩阵

要显示权重矩阵，必须将权重转换为颜色。ConvertColor 函数非常重要。它将包含 -1 到 +1 范围的 double 值转换为 RGB 组件所需的 0 到 255 范围。神经网络处理 -1 到 +1 远比 0 到 255 好。因此，需要此归一化。

```
private int ConvertColor(double d)
{
    double result = 128 * d;
    result += 128;
    result = Math.Min(result, 255);
    result = Math.Max(result, 0);
    return (int)result;
}
```

数字 128 是 0 和 255 之间的中点。我们将结果乘以 128 使其进入适当范围，然后加上 128 以偏离中点。我们确保结果在适当范围内。

使用 **ConvertColor** 方法，窗体可以正确绘制 SOM 的状态。此函数的输出将是神经网络中所有权重的颜色图。所有 2,500 个输出神经元都显示在网格上。它们的颜色由该输出神经元与三个输入神经元之间的权重决定。这三个权重被视为 RGB 颜色分量。此处显示 **DrawMap** 方法。

```
private void DrawMap()
{
    Graphics g = this.CreateGraphics();
    for(int y = 0; y < HEIGHT; y++)
    {
        for(int x = 0; x < WIDTH; x++)
        {
            int index = (y*WIDTH)+x;
            int red = ConvertColor(this.synapse.WeightMatrix
                [0, index]);
            int green = ConvertColor(this.synapse.WeightMatrix
                [1, index]);
            int blue = ConvertColor(this.synapse.WeightMatrix
                [2, index]);
            Color c = Color.FromArgb(red, green, blue);
            Brush brush = new SolidBrush(c);
            g.FillRectangle(brush, x * CELL_SIZE,
                y * CELL_SIZE, CELL_SIZE, CELL_SIZE);
        }
    }
    g.Dispose();
}
```

我们首先遍历所有 50 行和列。

```
Graphics g = this.CreateGraphics();
for(int y = 0; y < HEIGHT; y++)
{
    for(int x = 0; x < WIDTH; x++)
    {
```

我们希望将输出神经元视为二维网格中的位置。然而，它们都存储为一维数组。我们必须从二维 **x** 和 **y** 值计算当前的一维索引。

```
int index = (y*WIDTH)+x;
```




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

# 第 10 章：使用时间数据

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



- 第 6 天: 100
- 第 7 天: 105
- 第 8 天: 106
- 第 9 天: 110
- 第 10 天: 120

考虑一个过去窗口大小为五、未来窗口大小为二的时序神经网络。该神经网络将拥有五个输入神经元和两个输出神经元。我们将按照这些窗口拆分上述数据以生成训练数据。以下数据展示了其中一个训练数据元素。

```
Input 1: Day 1: 100 (input neuron)
Input 2: Day 2: 102 (input neuron)
Input 3: Day 3: 104 (input neuron)
Input 4: Day 4: 110 (input neuron)
Input 5: Day 5: 99 (input neuron)
Ideal 1: Day 6: 100 (output neuron)
Ideal 2: Day 7: 105 (output neuron)
```

当然，在将上述数据馈送给神经网络之前，需要以某种方式进行归一化。上述示例仅展示了输入和输出神经元如何映射到实际数据。要获取更多数据，只需将两个窗口向前滑动。下一个训练数据元素如下。

```
Input 1: Day 2: 102 (input neuron)
Input 2: Day 3: 104 (input neuron)
Input 3: Day 4: 110 (input neuron)
Input 4: Day 5: 99 (input neuron)
Input 5: Day 6: 100 (input neuron)
Ideal 1: Day 7: 105 (output neuron)
Ideal 2: Day 8: 106 (output neuron)
```

在生成更多训练数据的过程中，你将继续向前滑动过去和未来窗口。Encog 包含用于以此格式准备数据的专用类。你只需指定过去（即输入）窗口和未来（即输出）窗口的大小。这些专用类将在下一节中讨论。

## 使用 Encog 时序数据集

Encog 时序数据集包含在以下命名空间中：

```
Encog.Neural.Data.Temporal
```

Encog 时序数据集由总共四个类组成。这些类如下：

- TemporalDataDescription
- TemporalError
- TemporalNeuralDataSet
- TemporalPoint

TemporalDataDescription 类描述一个用于预测或输出的数据单元。TemporalError 类是一个异常，在处理时序数据时出错时会抛出该异常。TemporalNeuralDataSet 类的操作方式与任何 Encog 数据集相同，允许将时序数据用于训练。TemporalPoint 类表示一个时序数据点。

要开始使用 TemporalNeuralDataSet，必须对其实例化。操作方法如下：

```
TemporalNeuralDataSet result =
    new TemporalNeuralDataSet(
    [past window size] , [future window size] );
```

上述实例化指定了过去和未来窗口的大小。你还必须定义一个或多个 TemporalDataDescription 对象。这些对象定义了过去和未来窗口内的各个单项。如下面的代码所示，单个 TemporalDataDescription 对象可以同时充当过去和未来窗口元素。

```
TemporalDataDescription desc =
    new TemporalDataDescription(
    [calculation type] , [use for past] , [use for future] );

result.AddDescription(desc);
```

要指定 TemporalDataDescription 对象同时充当过去和未来元素，请为最后两个参数使用值 true。你可以为每个数据描述指定多种计算类型。这些类型总结如下。

- TemporalDataDescription.RAW,
- TemporalDataDescription.PERCENT_CHANGE,
- TemporalDataDescription.DELTA_CHANGE,

RAW 类型指定数据点应原样传递给神经网络，不做修改。PERCENT_CHANGE 指定每个点应作为百分比变化传递。DELTA_CHANGE 指定每个点应作为两个值之间的实际变化传递。如果你正在自行归一化数据，则应使用 RAW 类型。否则，你很可能会使用 PERCENT_CHANGE 类型。

接下来，你必须提供原始数据来训练时序网络。为此，请创建 TemporalPoint 对象并将其添加到时序数据集中。每个 TemporalPoint 对象可以包含多个值。你的每个时序数据点中的值的数量应与 TemporalDataDescription 对象的数量相同。以下代码展示了如何定义一个时序数据点。

```
TemporalPoint point = new TemporalPoint( [number of values] );
point.setSequence( [a sequence number] );
point[0] = ( value 1 );
point[1] = ( value 2 );
result.Points.Add(point);
```

每个数据点都应具有一个序列号。这允许对数据点进行排序。如上所示，可以使用索引号访问点的各个值。一旦点包含所需数据，它就会被添加到 TemporalDataSet 中。

最后，你应该调用 **生成** 方法。该方法获取所有时序点并创建训练集。在调用 **生成** 后，**时序神经数据集** 对象即可用于训练。

```
result.Generate();
```

在下一节中，我们将看到如何使用 **时序神经数据集** 对象来预测太阳黑子。

## 应用于太阳黑子

在本节中，我们将看到如何使用 Encog 来预测太阳黑子。太阳黑子相当周期性且可预测。神经网络可以学习此模式，并以合理的准确性预测太阳黑子的数量。此处显示了太阳黑子预测程序的输出。你可以看到，神经网络首先开始训练。网络将训练，直到错误率低于六个百分点。

```
Epoch #1 Error:0.39165411390480664
Epoch #2 Error:1.2907898518116008
Epoch #3 Error:1.275679853982214
Epoch #4 Error:0.8026954615095163
Epoch #5 Error:0.4999305514145095
Epoch #6 Error:0.468223450164209
Epoch #7 Error:0.22034289938540677
Epoch #8 Error:0.2406776630699879
...
Epoch #55896 Error:0.0100011367568099
Epoch #55897 Error:0.0100009625623765
Epoch #55898 Error:0.0100007956926163
Epoch #55899 Error:0.0100006482819997
Epoch #55900 Error:0.0100005508324947
Epoch #55901 Error:0.0100004184949091
Epoch #55902 Error:0.0100003112320002
Epoch #55903 Error:0.0100002027569899
Epoch #55904 Error:0.0100000554557427
Epoch #55905 Error:0.00999990716602173
```

| 年份 | 实际值 | 预测值 | 闭环预测值 |
|---|---|---|---|
| 1960 | 0.5723 | 0.5189 | 0.5189 |
| 1961 | 0.3267 | 0.4970 | 0.4993 |
| 1962 | 0.2577 | 0.3073 | 0.2749 |
| 1963 | 0.2173 | 0.1805 | 0.1939 |
| 1964 | 0.1429 | 0.4143 | -0.0192 |
| 1965 | 0.1635 | 0.0900 | 0.7984 |
| 1966 | 0.2977 | 0.2672 | -0.2568 |
| 1967 | 0.4946 | 0.5061 | 0.6822 |
| 1968 | 0.5455 | 0.6877 | 0.7238 |
| 1969 | 0.5438 | 0.5394 | 0.5049 |
| 1970 | 0.5395 | 0.5897 | 0.5538 |
| 1971 | 0.3801 | 0.4237 | 0.4585 |
| 1972 | 0.3898 | 0.3281 | 0.2791 |
| 1973 | 0.2598 | 0.1647 | 0.1943 |
| 1974 | 0.2451 | 0.1938 | 0.0693 |
| 1975 | 0.1652 | 0.2938 | -0.0117 |
| 1976 | 0.1530 | -0.2284 | -0.1512 |
| 1977 | 0.2148 | -0.0615 | -0.4467 |
| 1978 | 0.4891 | 0.2134 | 0.0753 |

网络训练完成后，它会尝试预测1960年至1978年间的太阳黑子数量。它至少能以一定程度的准确性做到这一点。显示的数字是归一化的，仅提供太阳黑子相对数量的概念。较大的数字表示更多的太阳黑子活动；较小的数字表示较少的太阳黑子活动。

给出了两个预测数值：常规预测和闭环预测。这两种预测类型都使用过去窗口30和未来窗口1。常规预测仅使用真实数据中的最后30个值。闭环预测也是以这种方式开始。但随着窗口向前滑动，其自身的预测将成为输入。这通常会导致预测准确性较低，因为神经网络犯下的任何错误都会被累加。

我们现在将研究该程序的实现方式。清单10.1展示了太阳黑子预测程序的代码。

### 清单 10.1：预测太阳黑子

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using ConsoleExamples.Examples;
using Encog.Neural.Networks;
using Encog.Normalize;
using Encog.Neural.NeuralData;
using Encog.Neural.NeuralData.Temporal;
using Encog.Neural.Networks.Training;
using Encog.Normalize.Input;
```





using Encog.Normalize.Output;
using Encog.Normalize.Target;
using Encog.Normalize.Network.Layers;
using Encog.Neural.Networks.Training.Propagation.Resilient;
using Encog.Neural.Data;
using Encog.Neural.Data.Basic;
using Encog.Util;

namespace Encog.Examples.Sunspots
{
    public class Sunspots : IExample
    {
        private IExampleInterface app;

        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(Sunspots),
                    "sunspots",
                    "Predict Sunspot Activity",
                    "Predict sunspot activity using a Feedforward neural network.");
                return info;
            }
        }

        public double[] SUNSPOTS = {
            0.0262, 0.0575, 0.0837, 0.1203, 0.1883, 0.3033,
            0.1517, 0.1046, 0.0523, 0.0418, 0.0157, 0.0000,
            0.0000, 0.0105, 0.0575, 0.1412, 0.2458, 0.3295,
            0.3138, 0.2040, 0.1464, 0.1360, 0.1151, 0.0575,
            0.1098, 0.2092, 0.4079, 0.6381, 0.5387, 0.3818,
            0.2458, 0.1831, 0.0575, 0.0262, 0.0837, 0.1778,
            0.3661, 0.4236, 0.5805, 0.5282, 0.3818, 0.2092,
            0.1046, 0.0837, 0.0262, 0.0575, 0.1151, 0.2092,
            0.3138, 0.4231, 0.4362, 0.2495, 0.2500, 0.1606,
            0.0638, 0.0502, 0.0534, 0.1700, 0.2489, 0.2824,
            0.3290, 0.4493, 0.3201, 0.2359, 0.1904, 0.1093,
            0.0596, 0.1977, 0.3651, 0.5549, 0.5272, 0.4268,
            0.3478, 0.1820, 0.1600, 0.0366, 0.1036, 0.4838,
            0.8075, 0.6585, 0.4435, 0.3562, 0.2014, 0.1192,
            0.0534, 0.1260, 0.4336, 0.6904, 0.6846, 0.6177,
            0.4702, 0.3483, 0.3138, 0.2453, 0.2144, 0.1114,
            0.0837, 0.0335, 0.0214, 0.0356, 0.0758, 0.1778,
            0.2354, 0.2254, 0.2484, 0.2207, 0.1470, 0.0528,
        }

| 0.0424 | 0.0131 | 0.0000 | 0.0073 | 0.0262 | 0.0638 |
| 0.0727 | 0.1851 | 0.2395 | 0.2150 | 0.1574 | 0.1250 |
| 0.0816 | 0.0345 | 0.0209 | 0.0094 | 0.0445 | 0.0868 |
| 0.1898 | 0.2594 | 0.3358 | 0.3504 | 0.3708 | 0.2500 |
| 0.1438 | 0.0445 | 0.0690 | 0.2976 | 0.6354 | 0.7233 |
| 0.5397 | 0.4482 | 0.3379 | 0.1919 | 0.1266 | 0.0560 |
| 0.0785 | 0.2097 | 0.3216 | 0.5152 | 0.6522 | 0.5036 |
| 0.3483 | 0.3373 | 0.2829 | 0.2040 | 0.1077 | 0.0350 |
| 0.0225 | 0.1187 | 0.2866 | 0.4906 | 0.5010 | 0.4038 |
| 0.3091 | 0.2301 | 0.2458 | 0.1595 | 0.0853 | 0.0382 |
| 0.1966 | 0.3870 | 0.7270 | 0.5816 | 0.5314 | 0.3462 |
| 0.2338 | 0.0889 | 0.0591 | 0.0649 | 0.0178 | 0.0314 |
| 0.1689 | 0.2840 | 0.3122 | 0.3332 | 0.3321 | 0.2730 |
| 0.1328 | 0.0685 | 0.0356 | 0.0330 | 0.0371 | 0.1862 |
| 0.3818 | 0.4451 | 0.4079 | 0.3347 | 0.2186 | 0.1370 |
| 0.1396 | 0.0633 | 0.0497 | 0.0141 | 0.0262 | 0.1276 |
| 0.2197 | 0.3321 | 0.2814 | 0.3243 | 0.2537 | 0.2296 |
| 0.0973 | 0.0298 | 0.0188 | 0.0073 | 0.0502 | 0.2479 |
| 0.2986 | 0.5434 | 0.4215 | 0.3326 | 0.1966 | 0.1365 |
| 0.0743 | 0.0303 | 0.0873 | 0.2317 | 0.3342 | 0.3609 |
| 0.4069 | 0.3394 | 0.1867 | 0.1109 | 0.0581 | 0.0298 |
| 0.0455 | 0.1888 | 0.4168 | 0.5983 | 0.5732 | 0.4644 |
| 0.3546 | 0.2484 | 0.1600 | 0.0853 | 0.0502 | 0.1736 |
| 0.4843 | 0.7929 | 0.7128 | 0.7045 | 0.4388 | 0.3630 |
| 0.1647 | 0.0727 | 0.0230 | 0.1987 | 0.7411 | 0.9947 |
| 0.9665 | 0.8316 | 0.5873 | 0.2819 | 0.1961 | 0.1459 |
| 0.5534 | 0.0790 | 0.2458 | 0.4906 | 0.5539 | 0.5518 |
| 0.5465 | 0.3483 | 0.3603 | 0.1987 | 0.1804 | 0.0811 |
| 0.0659 | 0.1428 | 0.4838 | 0.8127 | | |

```csharp
};
public const int STARTING_YEAR = 1700;
public const int WINDOW_SIZE = 30;
public const int TRAIN_START = WINDOW_SIZE;
public const int TRAIN_END = 259;
public const int EVALUATE_START = 260;
public int EVALUATE_END;

public const double MAX_ERROR = 0.01;

private double[] normalizedSunspots;
private double[] closedLoopSunspots;

public Sunspots()
{
    this.EVALUATE_END = SUNSPOTS.Length - 1;
}
```

```csharp
public void NormalizeSunspots(double lo, double hi)
{
    IInputField inField;

    // create arrays to hold the normalized sunspots
    normalizedSunspots = new double[SUNSPOTS.Length];
    closedLoopSunspots = new double[SUNSPOTS.Length];

    // normalize the sunspots
    DataNormalization norm = new DataNormalization();
    norm.Report = new NullStatusReportable();
    norm.AddInputField(inField =
        new InputArrayID(true, SUNSPOTS));
    norm.AddOutputField(
        new OutputFieldRangeMapped(inField, lo, hi));
    norm.Storage =
        new NormalizationStorageArrayID(
            normalizedSunspots);
    norm.Process();

    for (int i = 0; i < SUNSPOTS.Length; i++)
        this.closedLoopSunspots[i] =
            this.normalizedSunspots[i];
}
```

```csharp
public INeuralDataSet GenerateTraining()
{
    TemporalNeuralDataSet result =
        new TemporalNeuralDataSet(WINDOW_SIZE, 1);

    TemporalDataDescription desc =
        new TemporalDataDescription();
    desc.Type = TemporalDataDescription.Type.RAW;
    desc.Predict = true;
    desc.Input = true;
    result.AddDescription(desc);

    for (int year = TRAIN_START;
        year < TRAIN_END; year++)
    {
        TemporalPoint point = new TemporalPoint(1);
        point.Sequence = year;
        point.Data[0] = this.normalizedSunspots[year];
        result.Points.Add(point);
    }

    result.Generate();
    return result;
}
```

```csharp
public BasicNetwork CreateNetwork()
{
    BasicNetwork network = new BasicNetwork();
    network.AddLayer(new BasicLayer(WINDOW_SIZE));
    network.AddLayer(new BasicLayer(10));
    network.AddLayer(new BasicLayer(1));
    network.Structure.FinalizeStructure();
    network.Reset();
    return network;
}
```

```csharp
public void Train(BasicNetwork network,
                  INeuralDataSet training)
{
    ITrain train = new ResilientPropagation(
                    network, training);

    int epoch = 1;

    do
    {
        train.Iteration();
        app.WriteLine("Epoch #" + epoch
                      + " Error:" + train.Error);
        epoch++;
    } while (train.Error > MAX_ERROR);
}
```

```csharp
public void Predict(BasicNetwork network)
{
    app.WriteLine(
    "Year\tActual\tPredict\tClosed Loop Predict");

    for (int year = EVALUATE_START;
         year < EVALUATE_END; year++)
    {
        // calculate based on actual data
        INeuralData input =
        new BasicNeuralData(WINDOW_SIZE);
        for (int i = 0; i < input.Count; i++)
        {
            input[i] = this.normalizedSunspots[
                (year - WINDOW_SIZE) + i];
        }

        INeuralData output = network.Compute(input);
        double prediction = output[0];
        this.closedLoopSunspots[year] = prediction;

        // calculate "closed loop", based on predicted data
        for (int i = 0; i < input.Count; i++)
        {
            input[i] = this.closedLoopSunspots[
                (year - WINDOW_SIZE) + i];
        }

        output = network.Compute(input);
        double closedLoopPrediction = output[0];

        // display
        app.WriteLine((STARTING_YEAR + year)
            + "\t"
            + Format.FormatDouble(
                this.normalizedSunspots[year], 4)
            + "\t" + Format.FormatDouble(
                prediction, 4)
            + "\t" +
            Format.FormatDouble(closedLoopPrediction, 4)
            );
    }
}
```

```csharp
public void Execute(IExampleInterface app)
{
    this.app = app;
    NormalizeSunspots(0.1, 0.9);
    BasicNetwork network = CreateNetwork();
    INeuralDataSet training = GenerateTraining();
    Train(network, training);
    Predict(network);
}
}
```

可以看到，程序在文件顶部附近硬编码了太阳斑数据。这些数据取自一个基于C的神经网络示例程序。您可以在以下网址找到原始应用程序：

旧的基于C的神经网络示例已被修改为使用Encog。您会发现Encog版本比基于C的版本短得多。这是因为示例中所做的大部分工作在Encog中已经实现。此外，Encog版本训练网络更快，因为它使用了弹性反向传播，而基于C的示例使用的是反向传播。

本示例使用数据经历一个两步过程。首先，对原始数据进行归一化。然后，将这些归一化数据加载到TemporalDataSet对象中以进行时序训练。调用NormalizeSunspots方法来归一化太阳斑数据。此方法如下所示。

```csharp
public void NormalizeSunspots(double lo, double hi)
{

}
```

hi和lo参数指定太阳斑应归一化到的高低范围。这是一种范围映射归一化，如第6章“为Encog获取数据”中所述。对于本示例，lo值为0.1，high值为0.9。

首先，创建数组来保存归一化的太阳斑数据。常规预测和训练将使用normalizedSunspots数组。闭环预测将使用closedLoopSunspots数组。

```csharp
IInputField inField;
normalizedSunspots = new double[SUNSPOTS.Length];
closedLoopSunspots = new double[SUNSPOTS.Length];
```

将使用DataNormalization对象来归一化太阳斑数据。DataNormalization对象在第6章中已讨论过。

```csharp
// normalize the sunspots
DataNormalization norm = new DataNormalization();
```

首先，我们设置使用NullStatusReportable报告对象。我们不关心归一化的状态更新。由于数据集相当小，归一化将非常快速完成。





我们将添加一个输入字段和一个输出字段。输入将来自一个数组，输出将在高低值之间进行范围映射。

```
norm.AddInputField(
    inField = new InputFieldArray1D(true, SUNSPOTS));
norm.AddOutputField(
    new OutputFieldRangeMapped(inField, lo, hi));
```

输出将是一个一维数组，名为 **归一化的太阳斑。**

```
norm.Storage = new NormalizationStorageArray1D(
    normalizedSunspots);
```

调用 **处理** 方法开始归一化。

```
norm.Process();
```

归一化完成后，数组应复制到闭环数组。

```
for (int i = 0; i < SUNSPOTS.Length; i++)
    this.closedLoopSunspots[i] =
        this.normalizedSunspots[i];
}
```

最初，闭环数组与常规预测相同。但是，其预测将用于填充此数组。

既然太阳斑数据已归一化，就应将其转换为时序数据。调用下面所示的 **生成训练** 方法即可完成此操作。

```
public INeuralDataSet GenerateTraining()
{
```

我们将有一个数据描述。由于数据已归一化，其类型将为 RAW。此数据描述将同时用于输入和预测，如最后两个参数所指定。最后，我们将此描述添加到数据集中。

```
TemporalDataDescription desc =
    new TemporalDataDescription(
        TemporalDataDescription.Type.RAW, true, true);
    result.AddDescription(desc);
```

现在需要创建所有数据点。我们将在起始年份和结束年份之间循环。这些年份用于训练神经网络。其他年份将用于测试神经网络的预测能力。

```
for (int year = TRAIN_START; year < TRAIN_END; year++)
{
```

每个数据点只有一个值。我们使用单个值来预测太阳斑。序列是年份，因为我们每年只有一个太阳斑样本。

```
TemporalPoint point = new TemporalPoint(1);
    point.Sequence = year;
```

我们使用的那个值是归一化后的太阳斑数量。这个数字既是我们用来从过去值进行预测的依据，也是我们希望在未来预测的目标。

```
point.Data[0] = this.normalizedSunspots[year];
    result.Points.Add(point);
}
```

最后，我们生成训练集并返回它。

```
result.Generate();
    return result;
```

数据现在已准备好进行训练。此数据集使用弹性反向传播进行训练。此过程与本书前面多次进行的相同。训练完成后，我们将尝试使用应用程序预测太阳斑。这是通过下面所示的 **预测** 方法完成的。

```
public void Predict(BasicNetwork network)
{
```

我们显示表格标题，并开始遍历评估年份。

```
app.WriteLine("Year\tActual\tPredict\tClosed Loop Predict");
for (int year = EVALUATE_START; year < EVALUATE_END; year++)
{
```

我们根据实际数据创建神经网络的输入。这将是实际预测。我们为过去窗口提取30年的数据。

```
INeuralData input = new BasicNeuralData(WINDOW_SIZE);
for (int i = 0; i < input.Count; i++)
{
 input[i] = this.normalizedSunspots[
 (year - WINDOW_SIZE) + i];
}
```

将数据呈现给神经网络，并检索预测结果。

```
INeuralData output = network.Compute(input);
double prediction = output[0];
```

预测结果将保存到闭环数组中，以供未来预测使用。

```
this.closedLoopSunspots[year] = prediction;
```

现在我们将计算闭环值。计算基本相同，区别在于使用的是不断修改的闭环数据。与之前一样，我们获取30年的数据。

```
for (int i = 0; i < input.Count; i++)
{
 input[i] = this.closedLoopSunspots[
 (year - WINDOW_SIZE) + i];
}
```

我们计算输出。

```
output = network.Compute(input);
double closedLoopPrediction = output[0];
```

最后，我们显示闭环预测、常规预测和实际值。

```
app.WriteLine((STARTING_YEAR + year)
    + "\t"
    + Format.FormatDouble(
        this.normalizedSunspots[year], 4)
    + "\t" + Format.FormatDouble(prediction, 4)
    + "\t" +
    Format.FormatDouble(closedLoopPrediction, 4));
}
```

这将显示Encog做出的所有太阳斑预测列表。在下一节中，我们将看到Encog如何自动获取当前市场信息并尝试预测股市走势。

## 使用Encog市场数据集

Encog还包含一个专门为股票市场数据设计的数据集。该数据集能够从外部来源下载数据。目前，Encog中包含的唯一外部来源是雅虎财经。Encog市场数据集建立在时序数据集之上。Encog市场数据集中的大多数类直接派生自时序数据集中的相应类。

以下类组成了Encog市场数据集包：

- MarketDataDescription
- MarketDataType
- MarketError
- MarketNeuralDataSet
- MarketPoint
- TickerSymbol

MarketDataDescription 类表示过去或未来窗口中的一段市场数据。它派生自 **时序数据描述** 类。它主要由一个 **股票代码符号** 对象和一个 **市场数据类型** 枚举组成。股票代码指定我们要包含的证券，**市场数据类型** 指定我们希望从该证券使用的数据类型。可用的数据类型如下所示。

- **开盘** - 当天的市场开盘价。
- **收盘** - 当天的市场收盘价。
- **成交量** - 当天的成交量。
- **调整后的收盘** - 经过调整的收盘价。已调整拆股和股息。
- **最高价** - 当天的最高价。
- **最低价** - 当天的最低价。

这些是Encog当前支持的市场数据类型标准。它们都在 **市场数据类型** 枚举中表示。

**市场神经数据集** 类派生自 **时序神经数据集**。这是创建基于市场的Encog训练数据时将要处理的主要类。此类是一个Encog数据集，可以进行训练。如果发生任何错误，将抛出 **市场错误** 异常。

**市场点** 类派生自 **时序点**。您通常不会直接处理此对象，因为通常会让Encog从雅虎财经为您下载市场数据。以下代码显示了使用 **市场神经数据集** 类的一般格式。首先，我们必须创建一个加载器。目前，**Yahoo财务加载器** 是Encog可用的唯一公共加载器。

```
IMarketLoader loader = new YahooFinanceLoader();
```

接下来，我们创建市场数据集。我们传递加载器，以及过去和未来窗口的大小。

```
MarketNeuralDataSet market = new MarketNeuralDataSet(
    loader,
    [past window size],
    [future window size] );
```

接下来，我们创建一个 **市场数据描述** 对象。为此，我们指定所需的股票代码和数据类型。末尾的最后两个true值指定该项目同时用于过去和预测目的。

```
MarketDataDescription desc = new MarketDataDescription(
[ticker], [data type needed], true, true);
```

我们将此数据描述添加到数据集中。

```
market.AddDescription(desc);
```

我们可以根据需要添加其他描述。接下来，我们加载市场数据并生成训练数据。

```
market.Load( [begin date], [end date] );
market.Generate();
```

如代码所示，必须指定开始日期和结束日期。这告诉Encog生成训练数据的范围。

## 应用于股票市场

我们现在将查看将Encog应用于股票市场预测的示例。该程序尝试根据过去表现预测单只股票的走势。这是一个非常简单的股票市场示例，不旨在提供任何投资建议。

我们将首先了解如何运行此示例。根据传递的命令行参数，可以以三种不同的模式运行此示例。这些参数如下总结。

- **生成** – 下载财务数据并生成训练文件。
- **训练** – 训练神经网络。
- **评估** – 评估神经网络。

要开始示例，应运行名为 **市场预测** 的主类。在以下部分中，我们将看到此示例如何生成数据、训练，然后评估生成的神经网络。





## 生成训练数据

第一步是生成训练数据。该示例将下载大约八年的财务信息用于训练。下载和处理这些信息需要一些时间。数据被下载并写入Encog EG文件。类MarketBuildTraining提供此功能。MarketBuildTraining类如清单10.2所示。

### 清单10.2：生成训练数据

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Util.Logging;
using Encog.Neural.NeuralData.Market;
using Encog.Neural.NeuralData.Market.Loader;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Layers;
using Encog.Persist;
using System.IO;

namespace Encog.Examples.Market
{
    public class MarketBuildTraining
    {
        public void Run()
        {
            Logging.StopConsoleLogging();
            IMarketLoader loader = new YahooFinanceLoader();
            MarketNeuralDataSet market = new MarketNeuralDataSet(
                loader,
                Config.INPUT_WINDOW,
                Config.PREDICT_WINDOW);
            TickerSymbol ticker =
                new TickerSymbol(Config.TICKER);
            MarketDataDescription desc =
                new MarketDataDescription(
                    ticker,
                    MarketDataType.ADJUSTED_CLOSE,
                    true);
            market.AddDescription(desc);
            DateTime begin = new DateTime(
                Config.TRAIN_BEGIN_YEAR,
                Config.TRAIN_BEGIN_MONTH,
                Config.TRAIN_BEGIN_DAY);

            DateTime end = new DateTime(
                Config.TRAIN_END_YEAR,
                Config.TRAIN_END_MONTH,
                Config.TRAIN_END_DAY);

            market.Load(begin, end);
            market.Generate();
            market.Description =
                "Market data for: " + Config.TICKER;

            // create a network
            BasicNetwork network = new BasicNetwork();
            network.AddLayer(new BasicLayer(market.InputSize));
            network.AddLayer(
                new BasicLayer(Config.HIDDEN1_COUNT));
            if (Config.HIDDEN2_COUNT != 0)
            {
                network.AddLayer(
                    new BasicLayer(Config.HIDDEN2_COUNT));
            }
            network.AddLayer(new BasicLayer(market.IdealSize));
            network.Structure.FinalizeStructure();
            network.Reset();

            // save the network and the training
            EncogPersistedCollection encog =
                new EncogPersistedCollection(
                Config.FILENAME, FileMode.Create);
            encog.Create();
            encog.Add(Config.MARKET_TRAIN, market);
            encog.Add(Config.MARKET_NETWORK, network);
        }
    }
}
```

此类执行的所有工作都在名为 **Run** 的方法中。此方法如下所示。

```
public void Run()
{
    Logging.StopConsoleLogging();
}
```

此方法首先创建一个 **YahooFinanceLoader** 来加载请求的财务数据。

```
IMarketLoader loader = new YahooFinanceLoader();
```

将创建一个新的 **MarketNeuralDataSet** 对象，它将使用 **loader** 以及指定的过去和未来窗口大小。默认情况下，程序使用未来窗口大小为一、过去窗口大小为十。这些常数均定义在 **Config** 类中。您可以通过更改 **Config** 类中的任何值来控制网络的结构和训练方式。

```
MarketNeuralDataSet market = new MarketNeuralDataSet(
    loader,
    Config.INPUT_WINDOW,
    Config.PREDICT_WINDOW);
```

程序使用单个市场值来进行预测。它将使用指定证券的调整后收盘价。程序试图预测的证券在 **Config** 类中指定。

```
TickerSymbol ticker =
    new TickerSymbol(Config.TICKER);
MarketDataDescription desc =
    new MarketDataDescription(
        ticker,
        MarketDataType.ADJUSTED_CLOSE,
        true);
market.AddDescription(desc);
```

市场数据现在在指定的开始和结束日期之间加载。稍后的日期将用于评估神经网络的性能。

```
DateTime begin = new DateTime(
    Config.TRAIN_BEGIN_YEAR,
    Config.TRAIN_BEGIN_MONTH,
    Config.TRAIN_BEGIN_DAY);
```

```
DateTime end = new DateTime(
    Config.TRAIN_END_YEAR,
    Config.TRAIN_END_MONTH,
    Config.TRAIN_END_DAY);
```

```
market.Load(begin, end);
market.Generate();
```

我们将设置训练数据的描述。如果使用Encog Workbench打开训练数据，将显示此描述。

```
market.Description =
    "Market data for: " + Config.TICKER;
```

我们还创建一个网络以保存到EG文件。此网络是一个简单的前馈神经网络，可能具有一个或两个隐藏层。隐藏层的大小在Config类中指定。

```
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(market.InputSize));
network.AddLayer(new BasicLayer(Config.HIDDEN1_COUNT));
if (Config.HIDDEN2_COUNT != 0)
{
    network.AddLayer(new BasicLayer(Config.HIDDEN2_COUNT));
}
network.AddLayer(new BasicLayer(market.IdealSize));
network.Structure.FinalizeStructure();
network.Reset();
```

我们现在创建EG文件，并将网络和训练数据都存储到此文件中。需要注意的是，TemporalDataSet或其任何派生类都将作为BasicNeuralDataSet持久化。只有生成的数据会被保存，而不会保存其他支持对象，例如MarketDataDescription对象。

```
EncogPersistedCollection encog =
    new EncogPersistedCollection(
    Config.FILENAME, FileMode.Create);
```

```
encog.Create();
encog.Add(Config.MARKET_TRAIN, market);
encog.Add(Config.MARKET_NETWORK, network);
```

程序的后续阶段（如训练和评估阶段）将使用此文件。

## 训练神经网络

训练神经网络非常简单。网络和训练数据已经创建并存储在EG文件中。训练类只需从EG文件加载这两个资源并开始训练。MarketTrain类执行此操作。此类如清单10.3所示。

### 清单10.3：训练神经网络

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.IO;
using Encog.Util.Logging;
using Encog.Persist;
using Encog.Neural.NeuralData;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Training;
using Encog.Neural.Networks.Training.Propagation.Resilient;

namespace Encog.Examples.Market
{
    public class MarketTrain
    {
        const int tickCount = 10000;

        public void Run()
        {
            Logging.StopConsoleLogging();

            if (!File.Exists(Config.FILENAME))
            {
                Market.app.WriteLine(
                    "Can't read file: " + Config.FILENAME);
                return;
            }

            EncogPersistedCollection encog =
                new EncogPersistedCollection(
                    Config.FILENAME, FileMode.Open);
            INeuralDataSet trainingSet =
                (INeuralDataSet)encog.Find(Config.MARKET_TRAIN);
            BasicNetwork network =
                (BasicNetwork)encog.Find(Config.MARKET_NETWORK);

// train the neural network
ITrain train =
    new ResilientPropagation(network, trainingSet);

int epoch = 1;
long startTime = DateTime.Now.Ticks;
int left = 0;

do
{
    int running =
        (int)((DateTime.Now.Ticks - startTime)
        / (60000*tickCount) );
    left = Config.TRAINING_MINUTES - running;
    train.Iteration();
    Market.app.WriteLine("Epoch #"
        + epoch + " Error: " + (train.Error * 100.0)
        + "%," + " Time Left: " + left + " Minutes");
    epoch++;
} while ((left >= 0) && (train.Error > 0.001));

network.Description = "Trained neural network";
encog.Add(Config.MARKET_NETWORK, network);
        }
    }
}
```

Run方法执行所有训练。此方法如下所示。

```
public void Run()
{
```

该方法首先验证Encog EG文件是否存在。训练数据和网络将从此处加载。

```
Logging.StopConsoleLogging();

if (!File.Exists(Config.FILENAME))
{
    Market.app.WriteLine(
        "Can't read file: " + Config.FILENAME);
    return;
}
```





接下来，我们创建一个 EncogPersistedCollection 对象来加载 EG 文件。我们将从该文件中提取网络和训练集。

```csharp
EncogPersistedCollection encog =
    new EncogPersistedCollection(Config.FILENAME, FileMode.Open);
INeuralDataSet trainingSet =
    (INeuralDataSet)encog.Find(Config.MARKET_TRAIN);
```

接下来，我们从 EG 文件加载网络。该网络将用于训练。

```csharp
BasicNetwork network =
    (BasicNetwork)encog.Find(Config.MARKET_NETWORK);
```

我们现在准备好训练神经网络了。我们将使用 **ResilientPropagation** 训练，并循环 **Config** 类中指定的分钟数。

```csharp
IResilientPropagation train =
    new ResilientPropagation(network, trainingSet);

int epoch = 1;
long startTime = DateTime.Now.Ticks;
int left = 0;

do
{
    int running =
        (int)((DateTime.Now.Ticks - startTime)
        / (60000*tickCount) );

    left = Config.TRAINING_MINUTES - running;
    train.Iteration();

    Market.app.WriteLine("Epoch #"
        + epoch + " Error:" + (train.Error * 100.0)
        + "%," + " Time Left: " + left + " Minutes");
    epoch++;
} while ((left > 0) && (train.Error > 0.001));
```

最后，神经网络被保存回 EG 文件。

```csharp
network.Description = "Trained neural network";
encog.Add(Config.MARKET_NETWORK, network);
```

此时，神经网络已训练完毕。您可以再次运行训练以进一步训练神经网络，或继续进行神经网络评估。如果您再次使用弹性反向传播训练同一个神经网络，误差率最初会激增。这是因为弹性反向传播算法必须重新建立适当的训练增量值。

## 评估神经网络

我们现在准备好评估神经网络了。我们将使用上一节中的训练神经网络，查看其在实际当前股票市场数据上的表现。**MarketPredict** 类包含所有评估代码。此类显示在清单 10.4 中。

### 清单 10.4：评估神经网络

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Util.Logging;
using System.IO;
using Encog.Persist;
using Encog.Neural.Networks;
using Encog.Neural.NeuralData.Market;
using Encog.Neural.Data;
using Encog.Neural.NeuralData;
using Encog.Neural.NeuralData.Market.Loader;

namespace Encog.Examples.Market
{
    public class MarketPredict
    {
        public enum Direction
        {
            up,
            down
        };

        public Direction DetermineDirection(double d)
        {
            if (d < 0)
                return Direction.down;
            else
                return Direction.up;
        }
    }
}
```

```csharp
public MarketNeuralDataSet GrabData()
{
    IMarketLoader loader = new YahooFinanceLoader();
    MarketNeuralDataSet result =
        new MarketNeuralDataSet(
            loader,
            Config.INPUT_WINDOW,
            Config.PREDICT_WINDOW);
    MarketDataDescription desc =
        new MarketDataDescription(
            new TickerSymbol(Config.TICKER),
            MarketDataType.ADJUSTED_CLOSE,
            true,
            true);
    result.AddDescription(desc);

    DateTime end = DateTime.Now;
    DateTime begin = end.AddDays(-60);

    result.Load(begin, end);
    result.Generate();

    return result;
}
```

```csharp
public void Run()
{
    Logging.StopConsoleLogging();

    if (!File.Exists(Config.FILENAME))
    {
        Market.app.WriteLine(
            "Can't read file: " + Config.FILENAME);
        return;
    }

    EncogPersistedCollection encog =
        new EncogPersistedCollection(
            Config.FILENAME, FileMode.Open);
    BasicNetwork network =
        (BasicNetwork)encog.Find(Config.MARKET_NETWORK);

    if (network == null)
    {
        Market.app.WriteLine(
        "Can't find network resource: "
        + Config.MARKET_NETWORK);
        return;
    }

    MarketNeuralDataSet data = GrabData();

    int count = 0;
    int correct = 0;
    foreach (INEuralDataPair pair in data)
    {
        INeuralData input = pair.Input;
        INeuralData actualData = pair.Ideal;
        INeuralData predictData = network.Compute(input);

        double actual = actualData.Data[0];
        double predict = predictData.Data[0];
        double diff = Math.Abs(predict - actual);

        Direction actualDirection =
        DetermineDirection(actual);
        Direction predictDirection =
        DetermineDirection(predict);

        if (actualDirection == predictDirection)
        correct++;
        count++;

        Market.app.WriteLine("Day " + count + ":actual="
        + (actual*100) + " (" + actualDirection + ")"
        + ",predict="
        + (predict*100) + " (" + actualDirection + ")"
        + ",diff=" + diff);
    }

    double percent = (double)correct / (double)count;
    Market.app.WriteLine("Direction correct:"
    + correct + "/" + count);
    Market.app.WriteLine("Directional Accuracy:"
    + percent + "%");

}
```

在评估过程中使用了两个重要方法。第一个是 **DetermineDirection** 类。我们并非试图确定证券的实际百分比变化，而是确定它第二天将朝哪个方向移动。

```csharp
public Direction DetermineDirection(double d)
{
    if (d < 0)
        return Direction.down;
    else
        return Direction.up;
}
```

此方法仅返回一个枚举，指定股票价格是上涨还是下跌。

我们需要一些当前市场数据来进行评估。**GrabData** 方法获取必要的市场数据。它使用 **MarketNeuralDataSet**，就像训练时一样，来获取一些市场数据。此方法如下所示。

```csharp
public MarketNeuralDataSet GrabData()
{
```

就像训练数据生成一样，市场数据是从 **YahooFinanceLoader** 对象加载的。

```csharp
IMarketLoader loader = new YahooFinanceLoader();
MarketNeuralDataSet result =
    new MarketNeuralDataSet(
        loader,
        Config.INPUT_WINDOW,
        Config.PREDICT_WINDOW);
```

我们创建与训练时使用的完全相同的数据描述。我们想要指定股票代码的调整后收盘价。我们还想要过去和未来的数据。我们将把过去的数据输入神经网络，看看输出与未来数据的匹配程度。

```csharp
MarketDataDescription desc =
```

```csharp
new MarketDataDescription(
new TickerSymbol(Config.TICKER),
MarketDataType.ADJUSTED_CLOSE,
true,
true);
result.AddDescription(desc);
```

我们需要选择要评估网络的日期范围。我们将获取过去 60 天的数据。

```csharp
DateTime end = DateTime.Now;
DateTime begin = end.AddDays(-60);
```

市场数据现在通过 Load 方法调用加载和生成。

```csharp
result.Load(begin, end);
result.Generate();
return result;
```

生成的数据将返回给调用方法。现在我们已经介绍了支持方法，将看到实际评估是如何进行的。Run 方法执行实际评估。此方法如下所示。

```csharp
public void Run()
{
Logging.StopConsoleLogging();
```

首先，我们确保 Encog EG 文件存在。

```csharp
if (!File.Exists(Config.FILENAME))
{
Market.app.WriteLine(
"Can't read file: " + Config.FILENAME);
return;
}
```

```csharp
EncogPersistedCollection encog =
new EncogPersistedCollection(
Config.FILENAME, FileMode.Open);
```

然后，我们从 EG 文件加载神经网络。这是上一节中训练的神经网络。

```csharp
BasicNetwork network =
    (BasicNetwork)encog.Find(Config.MARKET_NETWORK);

if (network == null)
{
    Market.app.WriteLine(
        "Can't find network resource: "
        + Config.MARKET_NETWORK);
    return;
}
```

我们加载将用于评估网络的市场数据。这是使用本节前面讨论的 **GrabData** 方法完成的。

```csharp
MarketNeuralDataSet data = GrabData();
```

在执行评估时，我们将统计检查了多少个案例，以及有多少个是正确的。

```csharp
int count = 0;
int correct = 0;
```

我们开始遍历加载的所有市场数据。

```csharp
foreach (INeuralDataPair pair in data)
{
```

我们检索一对训练数据并获取实际数据和预测数据。我们通过使用 **Compute** 方法运行网络来获取预测数据。

```csharp
INeuralData input = pair.Input;
INeuralData actualData = pair.Ideal;
INeuralData predictData = network.Compute(input);
```

我们现在检索实际数据和预测数据并计算差值。这就是神经网络在预测实际价格变化时的偏差程度。

```csharp
double actual = actualData.Data[0];
double predict = predictData.Data[0];
double diff = Math.Abs(predict - actual);
```



我们还计算网络预测的证券方向，以及证券实际采取的方向。

```
Direction actualDirection = DetermineDirection(actual);
Direction predictDirection = DetermineDirection(predict);
```

如果方向正确，则将正确计数加一。无论如何，都将总计数加一。

```
if (actualDirection == predictDirection)
    correct++;
    count++;
```

### 显示每个检查案例的结果。

```
Market.app.WriteLine("Day " + count + ":actual="
+ ",actual=" + "(" + " + actualDirection + ")"
+ ",predict=" + "(" + " + predictDirection + ")"
+ ",diff=" + diff);
```

### 最后，显示神经网络整体准确性的统计信息。

```
double percent = (double)correct / (double)count;
Market.app.WriteLine("Direction correct:"
+ correct + "/" + count);
Market.app.WriteLine("Directional Accuracy:"
+ percent + "%");
```

以下代码片段显示了该应用程序启动一次时的输出。由于它使用的是当前日期之前的数据，因此运行时结果会有所不同。这些结果之所以出现，是因为程序试图预测苹果公司股票价格的百分比变动。

```
Day 1:actual=0.05 (up),predict=-0.09 (up),diff=0.1331431391626865
Day 2:actual=-0.02 (down),predict=0.15 (down),diff=0.1752316137707985
Day 3:actual=-0.04 (down),predict=-0.08 (down),diff=0.0418588896364293
Day 4:actual=0.04 (up),predict=-0.13 (up),diff=0.167230163960771
Day 5:actual=0.04 (up),predict=0.08 (up),diff=0.041364210497886064
Day 6:actual=-0.05 (down),predict=-0.15 (down),diff=0.09856291235302134
Day 7:actual=0.03 (up),predict=0.02 (up),diff=0.0121349208067498
Day 8:actual=0.06 (up),predict=0.14 (up),diff=0.07873950162422072
Day 9:actual=0.00 (up),predict=-0.04 (up),diff=0.044884229765456175
Day 10:actual=-0.02 (down),predict=-0.11 (down),diff=0.088003577025357594
Day 11:actual=-0.03 (down),predict=0.10 (down),diff=0.1304932331559785
Day 12:actual=0.03 (up),predict=-0.00 (up),diff=0.03830226924277358
Day 13:actual=-0.04 (down),predict=-0.03 (down),diff=0.006017023124087514
Day 14:actual=0.01 (up),predict=-0.00 (up),diff=0.011094798099546017
Day 15:actual=-0.07 (down),predict=0.10 (down),diff=0.1634993352860712
Day 16:actual=0.00 (up),predict=0.09 (up),diff=0.08529079398874763
Day 17:actual=0.01 (up),predict=0.08 (up),diff=0.07476901867409716
Day 18:actual=-0.05 (down),predict=0.10 (down),diff=0.14462998342498684
Day 19:actual=0.01 (up),predict=0.01 (up),diff=0.0053944458622837204
Day 20:actual=-0.02 (down),predict=0.16 (down),diff=0.17692298105888082
Day 21:actual=0.01 (up),predict=0.01 (up),diff=0.003908063600862748
Day 22:actual=0.01 (up),predict=0.05 (up),diff=0.04043842368088156
Day 23:actual=-0.00 (down),predict=0.05 (down),diff=0.05856519756505361
Day 24:actual=-0.01 (down),predict=-0.01 (down),diff=0.0031913517175624975
Day 25:actual=0.06 (up),predict=0.03 (up),diff=0.02967685979492382
Day 26:actual=0.04 (up),predict=-0.01 (up),diff=0.05155871532643232
Day 27:actual=-0.02 (down),predict=-0.09 (down),diff=0.06931714317358993
Day 28:actual=-0.02 (down),predict=-0.04 (down),diff=0.019323500655091908
Day 29:actual=0.02 (up),predict=0.06 (up),diff=0.04364949212592098
Day 30:actual=-0.02 (down),predict=-0.06 (down),diff=0.036886336426948246
Direction correct:18/30
Directional Accuracy:60.00%
```

在这里，该程序的准确率为60%，对于这个简单的神经网络来说，这实际上非常好。当以不同间隔运行此程序时，我见过30%到40%范围的准确率。

这是一个非常简单的股票市场预测器。绝不应将其用于任何实际投资。它展示了如何构建神经网络来预测市场方向的基础。

## 摘要

在本章中，您了解了Encog如何处理时序神经网络。时序网络用于预测未来将发生的事情。本章中的第一个示例展示了如何使用Encog预测太阳黑子。第二个示例展示了如何使用Encog尝试预测股票价格走势。

太阳黑子示例使用了**时序数据集**：这是一个低级时序数据集，旨在模拟任何“基于窗口”的预测神经网络。过去窗口用于向神经网络提供多个值以进行预测。未来窗口指定神经网络应预测到未来的元素数量。

股票市场示例使用了**市场神经数据集**类。该类基于**时序数据集**。它扩展了**时序数据集**，以提供自动从Yahoo Finance下载金融信息的能力。这是一个非常简单的示例，用于展示将神经网络应用于股票市场的基础。不应基于此网络做出投资决策。

本章展示了如何使用专门为预测神经网络设计的数据集。Encog包含若干专门为此目的设计的数据集。在下一章中，您将看到如何使用专门为图像设计的数据集。

## 复习问题

- 1. 时序神经网络在结构上与本书前几章中使用的前馈神经网络有何不同？
- 2. 您想尝试预测序列[1,8,2,5,6,7,8]中的下一个数字。您将使用过去窗口大小为4和未来窗口大小为2。无需担心归一化。您的训练集中的前两个输入和理想元素是什么？
- 3. TemporalDataDescription对象的用途是什么？
- 4. Encog目前可以使用哪些财务数据项进行股票市场预测？
- 5. 为什么未来窗口大小为1通常是可以接受的，而过去窗口大小必须大得多？
- 6. 为什么使用弹性反向传播第二次训练神经网络时，误差率最初会激增？
- 7. 任何TemporalDataSet训练集以何种形式存储到EG文件中？
- 8. TemporalPoint对象的用途是什么？
- 9. 在处理TemporalDataDescription时，什么情况下会使用RAW类型？
- 10. 股票市场神经网络很难预测精确的价格变动。有什么更容易预测的东西，这个值是如何计算的？

## 术语

- 未来窗口
- 过去窗口
- 时序数据
- 窗口

# 第11章：使用图像数据

- 处理图像
- 查找边界
- 下采样
- 使用图像数据集

在神经网络中使用图像和图像识别非常普遍。在本章中，我们将看到如何将图像与Encog一起使用。通过使用前几章中见过的相同前馈和自组织映射，我们可以创建能够识别特定图像的神经网络。专用数据集只是使将图像数据导入神经网络变得更加容易。

Encog提供专用数据集，以便更轻松地处理不同类型的数据。相同类型的底层神经网络处理每种类型。实际上，将数据转换为神经网络可用的形式可能是一项挑战。在上一章中，您了解到**时序神经数据集**和**市场数据集**类如何使处理时序和市场数据变得更加容易。

本章将介绍**图像神经数据集**。该类可以接受一系列图像，这些图像将被加载并处理成对Encog有用的形式。**图像神经数据集**基于**基本神经数据集**，后者实际上只是用于输入和理想值的双精度数组。**图像神经数据集**仅添加了将图像加载到双精度数组中的特殊函数。

将图像数据加载到神经网络时，需要考虑几个重要问题。**图像神经数据集**处理了其中的两个重要方面。第一个方面是检测边界。找到您实际试图识别的内容的边界非常重要。第二个是下采样。图像通常格式为高分辨率，必须下采样到一致的较低分辨率才能输入神经网络。





## 寻找边界

图像是一个矩形区域。这是您的神经网络需要处理的数据。图像的只有部分可能对您有用。理想情况下，您试图识别的实际图像占据提供给神经网络的整个物理图像。图 11.1 就是这种情况。

### 图 11.1: 绘制在整个绘图区域上的 X

![](img/ca527e33755705ea7936d7eb25387bb5_331_0.png)

如上图所示，字母 "X" 绘制在几乎整个物理图像上。这种图像几乎不需要（或根本不需要）边界检测。

图像并不总是如此完美地创建。请考虑图 11.2 中所示的图像。

### 图 11.2: 一个偏离中心且比例失调的 X

![](img/ca527e33755705ea7936d7eb25387bb5_331_1.png)

在这里，字母 "X" 的缩放方式与前一张图像不同。图 11.2 也偏离了中心。我们需要找到第二个字母 "X" 的边界，以便正确识别它。图 11.3 显示了字母 "X" 周围的边界框。只有边界框内的数据将用于识别图像。

### 图 11.3: 边界已检测的 X

![](img/ca527e33755705ea7936d7eb25387bb5_332_0.png)

如您所见，字母 "X" 的边界已被检测。边界框表示只有该框内的数据将被识别。现在 "X" 的方向与图 11.1 大致相同。

## 下采样图像

即使有边界框，图像的大小也可能不一致。图 11.3 中的字母 "X" 比图 11.1 小得多。当我们识别图像时，本质上是在图像上绘制一个网格，并将每个网格单元与一个输入神经元对齐。为此，图像必须具有统一的大小。此外，大多数图像的分辨率过高，无法与神经网络一起使用。

下采样解决了这两个问题。通过使用下采样，我们既将图像降低到较低分辨率，又将所有图像缩放到统一大小。要了解此过程，请考虑图 11.4。此图显示了全分辨率的 Encog 徽标。

### 图 11.4: 全分辨率的 Encog 徽标

![](img/ca527e33755705ea7936d7eb25387bb5_333_0.png)

图 11.5 显示了下采样后的同一图像。

### 图 11.5: 下采样后的 Encog 徽标

![](img/ca527e33755705ea7936d7eb25387bb5_333_1.png)

您注意到网格状图案了吗？它已减少到 32x32 像素。这些像素将构成神经网络的输入。如果网络只查看每个方块的强度，则该神经网络将需要 1,024 个输入神经元。只查看强度会导致神经网络以“黑白”方式“看”。

如果您希望神经网络以彩色“看”，则有必要为每个像素提供红、绿、蓝 (RGB) 值。这意味着每个像素需要三个输入神经元，这将使我们的输入神经元数量达到 3,072。

Encog 图像数据集既提供边界检测，也提供 RGB 和强度下采样。在下一节中，将介绍 Encog 图像数据集。

## 输出神经元的处理方式

输出神经元应表示这些图像将归入的组。例如，如果您正在编写 OCR 应用程序，可以为每个要识别的字符设置一个输出神经元。您还可以使用等边编码，如第 6 章“为 Encog 获取数据”中所讨论的。

如果您使用受监督训练，还将为每个图像生成理想输出数据。这些理想输出训练神经网络了解图像实际是什么。无论您使用受监督还是无监督训练，输出神经元都会告诉您神经网络认为图像是什么。

## 使用 Encog 图像数据集

在实例化 ImageNeuralDataSet 对象之前，必须先创建一个下采样对象。所有 Encog 下采样对象都必须实现 IDownsample 接口。Encog 目前支持两个下采样类。这些类列于此。

- RGBDownsample
- SimpleIntensityDownsample

SimpleIntensityDownsample 不考虑颜色。它只是计算像素的亮度或暗度。输入神经元的数量将是高度乘以宽度，因为每个像素只需要一个输入神经元。

RGBDownsample 是两者中更高级的一个。此下采样对象将转换为您指定的分辨率，并将每个像素转换为三色 (RGB) 输入。此对象生成的输入神经元值总数将是高度乘以宽度乘以三。以下代码实例化一个 **SimpleIntensityDownsample** 对象。此对象将用于创建训练集。

```csharp
downsample = new SimpleIntensityDownsample();
```

现在您有了下采样对象，可以开始使用 **ImageNeuralDataSet** 类了。它必须使用多个参数进行实例化。以下代码执行此操作。

```csharp
this.training = new ImageNeuralDataSet(
 downsample, false, 1, -1);
```

值 1 和 -1 指定颜色将被归一化的范围。强度颜色或三种 RGB 颜色中的每一种都将被归一化到此范围。**false** 值表示我们不希望数据集尝试检测边缘。如果此值为 **true**，Encog 将尝试检测边缘。

当前 Encog 边缘检测并不十分先进。它查找图像边缘周围一种一致的颜色，并尝试尽可能多地移除该区域。更高级的边缘检测可能将在未来版本的 Encog 中内置。如果您需要高级边缘检测，应在将图像发送到 **ImageNeuralDataSet** 对象之前尝试修剪图像。

现在 **ImageNeuralDataSet** 对象已创建，我们应该向其中添加一些图像。要向此数据集添加图像，必须为每个图像创建一个 **ImageNeuralData** 对象。以下代码行将从文件添加一张图像。

```csharp
Bitmap bitmap = new Bitmap( [filename of image] );
ImageNeuralData data = new ImageNeuralData( bitmap );
this.training.add( data, [ideal output] );
```

图像使用 .Net **Bitmap** 类从文件加载。此类由 .Net 提供，用于从文件读取图像。任何有效的 .Net **Bitmap** 图像对象都可以由数据集使用。

如果您使用受监督训练，应指定理想输出。如果您使用无监督训练，可以省略此参数。ImageNeuralData 对象实例化后，将被添加到数据集中。这些步骤对要添加的每个图像重复一次。

一旦所有图像都已加载，它们就可以进行下采样了。要下采样图像，请调用 Downsample 方法。

```
this.training.Downsample( [downsample height] ,
[downsample width] );
```

您必须指定下采样高度和宽度。所有图像都将下采样到此大小。调用 Downsample 方法后，训练数据已生成，可用于训练神经网络。

## 图像识别示例

我们现在将看到如何将所有 Encog 图像类结合到一个示例中。这里我们将展示一个通用图像识别程序。此示例很容易成为更复杂图像识别程序的基础。此示例由脚本文件驱动。清单 11.1 显示了您可能用来驱动此程序的脚本文件类型。

### 清单 11.1: 图像识别脚本

```
CreateTraining: Width:16,height:16,type:RGB
Input: image:.\coins\dime.png, identity:dime
Input: image:.\coins\dollar.png, identity:dollar
Input: image:.\coins\half.png, identity:half dollar
Input: image:.\coins\nickel.png, identity:nickel
Input: image:.\coins\penny.png, identity:penny
Input: image:.\coins\quarter.png, identity:quarter
Network: hidden1:100, hidden2:0
Train: Mode:console, Minutes:1, StrategyError:0.25,
StrategyCycles:50
Whatis: image:.\coins\dime.png
Whatis: image:.\coins\half.png
Whatis: image:.\coins\testCoin.png
```

此脚本文件使用的语法非常简单。有一个命令，后跟一个冒号。此命令后跟一个逗号分隔的参数列表。每个参数是一个名称-值对，也由一个



冒号。总共有五个命令：CreateTraining、Input、Network、Train 和 WhatIs。

CreateTraining 命令创建一个新的训练集。在这里，你指定下采样的高度和宽度。下采样类型也会被指定。它可以是 RGB 或 Brightness。

Input 命令为训练输入一张新图像。每个 input 命令都指定图像，以及图像的身份标识。多个图像可以具有相同的身份标识。例如，上面的脚本可以通过让第二个 Input 命令也具有“dime”身份标识，来提供一张一角硬币的第二张图像。

Network 命令创建一个用于训练和识别的新神经网络。有两个参数用于指定第一层和第二层隐藏层的大小。如果你不希望有第二层隐藏层，请为 hidden2 参数指定零。

Train 命令训练神经网络。mode 参数指定你是希望使用控制台还是 GUI 进行训练。minutes 参数指定训练网络需要多少分钟。该参数仅用于控制台训练；对于 GUI 训练，此参数应设置为零。strategy 告诉训练算法，如果误差水平未低于指定值，需要等待多少个周期来重置神经网络。

WhatIs 命令接受一张图像并尝试识别它。该示例将打印其认为最相似的图像的身份标识。

我们现在来看看图像识别示例。该示例显示在清单 11.2 中。

### 清单 11.2: 图像识别示例

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.NeuralData.Image;
using Encog.Neural.Networks;
using Encog.Util.DownSample;
using Encog.Util.Logging;
using System.IO;
using Encog.Neural.Data;
using Encog.Neural.Data.Basic;
using Encog.Util.Simple;
using System.Drawing;
using Encog.Neural.Networks.Training.Propagation.Resilient;
using Encog.Neural.Networks.Training.Strategy;
using ConsoleExamples.Examples;

namespace Encog.Examples.Image
{
    public class ImageNeuralNetwork : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(ImageNeuralNetwork),
                    "image",
                    "Image Neural Networks",
                    "Recognize images from a script.");
                return info;
            }
        }

        private IExampleInterface app;

        public void Execute(IExampleInterface app)
        {
            this.app = app;
            Logging.StopConsoleLogging();
            if (this.app.Args.Length < 1)
            {
                this.app.WriteLine(
                    "Must specify command file.  See source for format.");
            }
            else
            {
                // Read the file and display it line by line.
                StreamReader file =
                    new System.IO.StreamReader(this.app.Args[0]);
                while ((line = file.ReadLine()) != null)
                {
                    ExecuteLine();
                }
                file.Close();
            }
        }

        private IList<ImagePair> imageList =
            new List<ImagePair>();
        private IDictionary<String, String>
            args = new Dictionary<String, String>();
        private IDictionary<String, int>
            identity2neuron = new Dictionary<String, int>();
        private IDictionary<int, String> neuron2Identity =
            new Dictionary<int, String>();
        private ImageNeuralDataSet training;
        private String line;
        private int outputCount;
        private int downsampleWidth;
        private int downsampleHeight;
        private BasicNetwork network;
        private IDownSample downsample;

        private int AssignIdentity(String identity)
        {
            if (this.identity2neuron.ContainsKey(
                identity.ToLower()))
            {
                return this.identity2neuron[identity.ToLower()];
            }

            int result = this.outputCount;
            this.identity2neuron[identity.ToLower()] = result;
            this.neuron2Identity[result] = identity.ToLower();
            this.outputCount++;
            return result;
        }

        private void ExecuteCommand(String command,
            IDictionary<String, String> args)
        {
            if (command.Equals("input"))
            {
                ProcessInput();
            }
            else if (command.Equals("createtraining"))
            {
                ProcessCreateTraining();
            }
            else if (command.Equals("train"))
            {
                ProcessTrain();
            }
            else if (command.Equals("network"))
            {
                ProcessNetwork();
            }
            else if (command.Equals("whatis"))
            {
                ProcessWhatIs();
            }
        }

        public void ExecuteLine()
        {
            int index = this.line.IndexOf(':');
            if (index == -1)
            {
                throw new EncogError(
                    "Invalid command: " + this.line);
            }

            String command = this.line.Substring(
                0, index).ToLower().Trim();
            String argsStr = this.line.Substring(
                index + 1).Trim();
            String[] tok = argsStr.Split(',');
            this.args.Clear();
            foreach (String arg in tok)
            {
                int index2 = arg.IndexOf(':');
                if (index2 == -1)
                {
                    throw new EncogError("Invalid command: "
                        + this.line);
                }
                String key = arg.Substring(
                    0, index2).ToLower().Trim();
                String value = arg.Substring(index2 + 1).Trim();
                this.args[key] = value;
            }
            ExecuteCommand(command, this.args);
        }

        private String GetArg(String name)
        {
            String result = this.args[name];
            if (result == null)
            {
                throw new EncogError("Missing argument "
                    + name + " on line: "
                    + this.line);
            }
            return result;
        }

        private void ProcessCreateTraining()
        {
            String strWidth = GetArg("width");
            String strHeight = GetArg("height");
            String strType = GetArg("type");

            this.downsampleHeight = int.Parse(strWidth);
            this.downsampleWidth = int.Parse(strHeight);

            if (strType.Equals("RGB"))
            {
                this.downsample = new RGBDownsample();
            }
            else
            {
                this.downsample =
                    new SimpleIntensityDownsample();
            }

            this.training =
                new ImageNeuralDataSet(
                    this.downsample, false, 1, -1);
            this.app.WriteLine("Training set created");
        }

        private void ProcessInput()
        {
            String image = GetArg("image");
            String identity = GetArg("identity");
            int idx = AssignIdentity(identity);

            this.imageList.Add(new ImagePair(image, idx));
            this.app.WriteLine("Added input image:" + image);
        }

        private void ProcessNetwork()
        {
            this.app.WriteLine("Downsampling images...");

            foreach (ImagePair pair in this.imageList)
            {
                INeuralData ideal =
                    new BasicNeuralData(this.outputCount);
                int id = pair.Identity;
                for (int i = 0; i < this.outputCount; i++)
                {
                    if (i == idx)
                        ideal.Data[i] = 1;
                    else
                        ideal.Data[i] = -1;
                }

                try
                {
                    Bitmap img = new Bitmap(pair.File);
                    ImageNeuralData data =
                        new ImageNeuralData(img);
                    this.training.Add(data, ideal);
                }
                catch (Exception e)
                {
                    this.app.WriteLine("Error loading: "
                        + pair.File
                        + ", " + e.Message);
                }
            }

            String strHidden1 = GetArg("hidden1");
            String strHidden2 = GetArg("hidden2");

            if (this.training.Count == 0)
            {
                app.WriteLine(
                    "No images to create network for.");
                return;
            }

            this.training.Downsample(
                this.downsampleHeight, this.downsampleWidth);

            int hidden1 = int.Parse(strHidden1);
            int hidden2 = int.Parse(strHidden2);

            this.network = EncogUtility.SimpleFeedForward(
                this.training.InputSize, hidden1, hidden2,
                this.training.IdealSize, true);
            app.WriteLine("Created network: "
                + this.network.ToString());
        }

        private void ProcessTrain()
        {
            if (this.network == null)
                return;

            String strMode = GetArg("mode");
            String strMinutes = GetArg("minutes");
            String strStrategyError = GetArg("strategyerror");
            String strStrategyCycles = GetArg("strategycycles");

            this.app.WriteLine(
                "Training Beginning... Output patterns="
                + this.outputCount);
        }
    }
}
```





```csharp
double strategyError = double.Parse(strStrategyError);
int strategyCycles = int.Parse(strStrategyCycles);
ResilientPropagation train = new ResilientPropagation(
    this.network, this.training);
train.AddStrategy(new ResetStrategy(
    strategyError, strategyCycles));
if (String.Compare(strMode, "gui", true) == 0)
{
    EncogUtility.TrainDialog(train,
        this.network, this.training);
}
else
{
    int minutes = int.Parse(strMinutes);
    EncogUtility.TrainConsole(train,
        this.network, this.training,
        minutes);
}
app.WriteLine("Training Stopped...");
}

public void ProcessWhatIs()
{
    String filename = GetArg("image");
    try
    {
        Bitmap img = new Bitmap(filename);
        ImageNeuralData input = new ImageNeuralData(img);
        input.Downsample(this.downsample, false, this.downsampleHeight,
            this.downsampleWidth, 1, -1);
        int winner = this.network.Winner(input);
        this.app.WriteLine(
            "What is: " + filename + ", it seems to be: " +
            this.neuronIdentity[winner]);
    }
    catch (Exception e)
    {
        this.app.WriteLine("Error loading: " + filename + ", " + e.Message);
    }
}
```

上述代码中的部分内容涉及解析脚本文件和参数。由于字符串解析并非本书的重点，我们将重点介绍每个命令是如何执行的，以及神经网络是如何构建的。在接下来的章节中，我们将看到每个命令是如何实现的。

## 创建训练集

**CreateTraining** 命令由 **ProcessCreateTraining** 方法实现。该方法如下所示。

```csharp
private void ProcessCreateTraining()
{
```

**CreateTraining** 命令接受三个参数。以下行读取这些参数。

```csharp
String strWidth = GetArg("width");
String strHeight = GetArg("height");
String strType = GetArg("type");
```

**width** 和 **height** 参数均为整数，需要进行解析。

```csharp
this.downsampleWidth = int.Parse(strWidth);
this.downsampleHeight = int.Parse(strHeight);
```

我们现在必须创建要使用的下采样对象。如果模式是 RGB，则使用 **RGBDownsample**，否则使用 **SimpleIntensityDownsample**。

```csharp
if (strType.Equals("RGB"))
{
    this.downsample = new RGBDownsample();
}
else
{
    this.downsample = new SimpleIntensityDownsample();
}
```

现在可以创建 ImageNeuralDataSet 了。

```csharp
this.training =
    new ImageNeuralDataSet(this.downsample, false, 1, -1);
    this.app.WriteLine("Training set created");
```

现在我们已经创建了训练集，可以开始输入图像了。下一节将介绍如何操作。

## 输入图像

Input 命令由 ProcessInput 方法实现。该方法如下所示。

```csharp
private void ProcessInput()
{
```

Input 命令接受两个参数。以下行读取这些参数。

```csharp
String image = GetArg("image");
String identity = GetArg("identity");
```

identity 是一个表示图像内容的文本字符串。我们会统计有多少个唯一的 identity，并为每个分配一个递增的编号。这些唯一的 identity 将构成神经网络的输出层。每个唯一的 identity 都会被分配一个输出神经元。当图像后来呈现给神经网络时，输出最高的输出神经元将代表网络对图像的识别结果。AssignIdentity 方法是一个简单的方法，用于分配这个递增计数，并保存 identity 字符串到神经元索引的映射。

```csharp
int idx = AssignIdentity(identity);
```

创建一个 String 对象来保存图像。这将在以后也用于读取图像。

```csharp
String file = image;
```

此时我们不希望实际加载单个图像。我们将通过保存一个 ImagePair 对象来简单地记录图像。ImagePair 对象将图像与其输出神经元索引号关联起来。ImagePair 类并非 Encog 内置的类。它是本示例用于映射图像的结构。

```csharp
this.imageList.Add(new ImagePair(image, idx));
```

最后，我们显示一条消息，告知图像已添加。

```csharp
this.app.WriteLine("Added input image:" + image);
}
```

一旦所有图像都已添加，我们就知道有多少个输出神经元了。现在可以创建实际的神经网络。神经网络的创建将在下一节中处理。

## 创建网络

Network 命令由 ProcessInput 方法实现。该方法如下所示。

```csharp
private void ProcessNetwork()
{
```

我们将首先对图像进行下采样。我们将遍历之前创建的每个 ImagePair。

```csharp
this.app.WriteLine("Downsampling images...");
```

```csharp
foreach (ImagePair pair in this.imageList)
{
```

我们创建一个新的 BasicNeuralData 来保存每个输出神经元的理想输出。

```csharp
INeuralData ideal = new BasicNeuralData(this.outputCount);
```

与当前正在训练的图像的 identity 对应的输出神经元将被设置为 1。所有其他输出神经元将被设置为 -1。

```csharp
int idx = pair.Identity;
for (int i = 0; i < this.outputCount; i++)
{
    if (i == idx)
    {
        ideal.Data[i] = 1;
    }
    else
    {
        ideal.Data[i] = -1;
    }
}
```

此训练集项的输入数据将是下采样后的图像。我们首先将图像加载到 .Net **Bitmap** 对象中。我们创建一个 **ImageNeuralData** 对象来保存此图像，并将其添加到训练集中。

```csharp
try
{
    Bitmap img = new Bitmap(pair.File);
    ImageNeuralData data = new ImageNeuralData(img);
    this.training.Add(data, ideal);
}
catch (Exception e)
{
    this.app.WriteLine("Error loading: " + pair.File
        + ": " + e.Message);
}
```

**Network** 命令提供了两个参数。它们指定两个隐藏层中各自的神经元数量。如果第二个隐藏层没有神经元，那么我们就只有一个隐藏层。

```csharp
String strHidden1 = GetArg("hidden1");
String strHidden2 = GetArg("hidden2");
```

```csharp
if (this.training.Count == 0)
{
    app.WriteLine("No images to create network for.");
    return;
}
```

```csharp
this.training.Downsample(
    this.downsampleHeight, this.downsampleWidth);
```

```csharp
int hidden1 = int.Parse(strHidden1);
```

```csharp
int hidden2 = int.Parse(strHidden2);
```

我们现在准备好对所有图像进行下采样了。最后，我们根据指定的参数创建新的神经网络。最后的 true 参数指定我们希望使用双曲正切激活函数。

```csharp
this.network = EncogUtility.SimpleFeedForward(
    this.training.InputSize,
    hidden1, hidden2,
    this.training.IdealSize, true);
```

网络创建完成后，我们通过打印消息来报告完成。

```csharp
app.WriteLine("Created network: " + this.network.ToString());
}
```

现在网络已经创建，可以进行训练了。训练将在下一节中处理。

## 训练网络

Train 命令由 ProcessTrain 方法实现。该方法如下所示。

```csharp
private void ProcessTrain()
{
```

Train 命令接受四个参数。以下行读取这些参数。

```csharp
if (this.network == null)
    return;

String strMode = GetArg("mode");
String strMinutes = GetArg("minutes");
String strStrategyError = GetArg("strategyerror");
String strStrategyCycles = GetArg("strategycycles");
```

读取参数后，我们显示一条消息，表明训练已开始。

```csharp
this.app.WriteLine("Training Beginning... Output patterns="
```

```csharp
+ this.outputCount);
```

我们解析两个策略参数。

```csharp
double strategyError = double.Parse(strStrategyError);
int strategyCycles = int.Parse(strStrategyCycles);
```

神经网络被初始化为随机权重和阈值。有时，随机的权重和阈值集会导致神经网络训练停滞。在这种情况下，最好重置为一组新的随机值并重新开始训练。

我们通过创建一个新的 **ResilientPropagation** 训练器来开始训练。RPROP 训练在第 5 章“传播训练”中已介绍。

```csharp
ResilientPropagation train =
new ResilientPropagation(this.network, this.training);
```

```csharp
train.AddStrategy(new ResetStrategy(
    strategyError, strategyCycles));
```

Encog 允许添加训练策略来处理此类情况。一个特别有用的训练策略是 **ResetStrategy**。该策略接受两个参数。第一个参数指定网络在自动重置为新的随机值之前必须达到的最小误差。第二个参数指定网络允许达到此误差率的周期数。如果达到指定的周期数，且网络未达到所需的误差率，则权重和阈值将被随机化。

Encog 支持多种不同的训练策略。训练策略会增强您正在使用的任何训练方法。它们允许在训练过程中进行微小调整。Encog 支持以下策略：

- Greedy
- HybridStrategy
- ResetStrategy
- SmartLearningRate
- SmartMomentum
- StopTrainingStrategy




**Greedy**策略仅在误差率改善时才允许训练迭代保存其权重和阈值变化。**HybridStrategy**允许在主要训练方法停滞时使用备用训练方法。混合策略将在第12章“循环神经网络”中解释。**ResetStrategy**在网络停滞时重置网络。**SmartLearningRate**和**SmartMomentum**策略用于反向传播训练，以尝试自动调整动量和学习率。**StopTrainingStrategy**在达到一定水平时停止训练。

以下代码行添加重置策略。

```csharp
train.AddStrategy(
new ResetStrategy(strategyError, strategyCycles));
```

如果我们尝试使用GUI，则必须使用**TrainDialog**，否则应使用**TrainConsole**。

```csharp
if (String.Compare(strMode, "gui", true) == 0)
{
EncogUtility.TrainDialog(train, this.network, this.training);
}
else
{
int minutes = int.Parse(strMinutes);
EncogUtility.TrainConsole(train, this.network, this.training,
minutes);
}
```

通过显示如下所示的消息来通知用户训练已停止。当训练被对话框取消，或者在GUI模式下已被取消时，训练过程将停止。

```csharp
app.WriteLine("Training Stopped...");
}
```

神经网络训练完成后，我们就可以识别图像了。这将在下一节中讨论。

## 识别图像

**WhatIs**命令由**ProcessWhatIs**方法实现。此方法如下所示。

```csharp
public void ProcessWhatIs()
{
```

**WhatIs**命令接受一个参数。以下代码行读取此参数。

```csharp
String filename = GetArg("image");
```

然后将图像加载到**ImageNeuralData**对象中。

```csharp
Bitmap img = new Bitmap(filename);
ImageNeuralData input = new ImageNeuralData(img);
```

图像被下采样到正确的尺寸。

```csharp
input.Downsample(this.downsample, false, this.downsampleHeight,
this.downsampleWidth, 1, -1);
```

将下采样后的图像呈现给神经网络，并找出哪个神经元是获胜者。获胜神经元是对所呈现模式输出最大的神经元。这是简单的“one-of”归一化，如第6章中讨论的那样。第6章还介绍了等边归一化，也可以使用。

```csharp
int winner = this.network.Winner(input);
this.app.WriteLine("What is: " + filename
+ ", it seems to be: "
+ this.neuron2Identity[winner]);
```

最后，我们显示神经网络将该模式识别为什么。

此示例演示了一个基于脚本的简单图像识别程序。此应用程序可以轻松用作其他更高级图像识别应用程序的起点。可以对此应用程序进行的一个非常有用的扩展是加载和保存训练好的神经网络的功能。

## 摘要

在本章中，您了解了如何将图像用作Encog的输入。本书讨论的几乎任何神经网络类型都可用于识别图像。Encog提供的类主要将图像数据处理为神经网络可用的形式，而不是定义神经网络的实际结构。

Encog用于图像处理的类提供了几个非常重要的功能。边界检测和下采样是Encog提供的两个非常重要的图像功能。

边界检测是修剪掉图像中不重要部分的过程。Encog支持简单的边界检查，可以移除一致颜色的背景。这可以防止输入图像中对象的位置影响神经网络识别图像的能力。如果使用边界检测，那么要识别的图像位于左上角还是右下角就不应该有影响。

下采样是降低图像分辨率的过程。图像可能具有非常高的分辨率。它们通常还包含大量颜色。Encog提供下采样来处理这两个问题。图像可以降低到更低的分辨率，因此我们不需要那么多输入神经元来处理所有信息。下采样还可以丢弃颜色信息，仅处理强度。

迄今为止，我们看到的所有神经网络要么是前馈网络，要么是自组织映射。前馈神经网络以向前的方式形成连接。这不是唯一的神经网络结构类型。连接也可以向后建立，到达前面的层。这样的神经网络称为循环神经网络。在下一章中，您将看到如何使用Encog构建循环神经网络。

## 复习问题

- 1. 描述图像处理中边界检测的目的。
- 2. 您正在创建一个神经网络，用于识别使用RGB编码下采样到32x32的图像。这样的神经网络会有多少个输入神经元？
- 3. 您正在创建一个神经网络，用于识别仅使用强度（无颜色）下采样到16x16的图像。它应能识别10个数字。这样的神经网络会有多少个输入和输出神经元？
- 4. 您希望创建一个能够识别美国50个州旗帜的神经网络。您希望使用等边归一化来表示每个50个单独的旗帜。您会有多少个输出神经元？
- 5. Encog中的重置训练策略的目的是什么？
- 6. 描述图像处理中下采样的目的。
- 7. 方法**Winner**和**Compute**都可从**BasicNetwork**类获得。这两种方法有什么区别？
- 8. Encog训练策略的目的是什么？
- 9. 您希望创建一个能够识别以下美国硬币的神经网络：便士、五分镍币、十分硬币、二十五分硬币和五十分硬币。您有每种硬币的多个样本。使用简单的“one-of”归一化，您会有多少个输出神经元？您将如何表示每种硬币的多个样本？
- 10. 您有一个分辨率为10,000 x 10,000像素的高分辨率图像。如果使用RGB将其下采样到16x16，它将需要多少个输出神经元？

## 术语

- 边界框
- 裁剪
- 下采样
- 强度下采样
- RGB
- RGB下采样
- 缩放

# 第12章：循环神经网络

- 在Encog中实现循环神经网络
- 理解热神经网络
- 理解Elman神经网络
- 理解Jordan神经网络

迄今为止，本书主要介绍了前馈神经网络。即使是自组织映射网络也只形成了前向连接。神经网络中的所有连接不必都是前向的。也可以创建循环连接。循环连接是从一层到其自身或某个其他前一层的连接。

Encog直接支持总共四种不同的常见循环神经网络架构。这些只是常见的循环架构：通过组合Encog的层和突触类型，还可以支持许多其他网络架构。Encog支持的四种常见循环神经网络类型列于此。

- 玻尔兹曼机
- Elman神经网络
- Hopfield神经网络
- Jordan神经网络

在这些神经网络类型中，最简单的两种是Hopfield和玻尔兹曼机神经网络。这些通常被称为热神经网络，因为神经网络的能量水平在其运行中起着重要作用。本章将介绍热神经网络。

另外两种更复杂的循环神经网络类型是Elman和Jordan神经网络。它们都是相似的循环神经网络，仅在循环连接的建立方式上略有不同。本章稍后您将学习如何创建Elman和Jordan神经网络。

本章将介绍所有四种循环神经网络类型。我们将从热神经网络类型开始。



## Encog 热神经网络

Encog 支持的热神经网络包括 Hopfield 和 Boltzmann 机器神经网络。这两种神经网络类型都是循环的，因为它们具有自连接。层中的每个神经元都连接到同一层中的其他神经元。在本节中，我们将介绍 Hopfield 和 Boltzmann 机器神经网络。

Encog 使用的热神经网络与迄今所见网络在输入呈现方式上有所不同。热神经网络接收一个初始输入，该模式呈现给输入神经元，并从输出神经元接收一个新模式。到目前为止，这与我们迄今所见网络使用的过程相同。然而，此输出随后被反馈到输入。因为输入层和输出层是相同的，这总是可能的，因为它们将具有相同数量的神经元。

此循环继续。因此，热网络保持着一种“状态”。输出模式在热网络中不断循环。热网络最终将收敛到一个恒定模式。热网络还具有能量或温度。随着网络进展到最终稳定模式，温度会降低。

达到此稳定模式的方式取决于所使用的网络。Hopfield 和 Boltzmann 机器神经网络对此的处理方式各不相同。

Encog 热网络基于双极数运行。双极数是表示真和假的一种数学方式。在双极形式中，真表示为 1，假表示为 -1。这使得二进制数可以以真和假互为对立的方式进行数值表示。Hopfield 和 Boltzmann 机器神经网络都使用双极数。在下一节中，我们将介绍 Hopfield 神经网络。

## 理解 Hopfield 神经网络

Hopfield 神经网络是一种非常简单的神经网络形式。Hopfield 神经网络由一层彼此完全连接的神经元组成。该层没有阈值。然而，神经元与其自身之间没有连接。图 12.1 显示了一个四神经元 Hopfield 神经网络。

图 12.1: Hopfield 神经网络的神经元

![](img/ca527e33755705ea7936d7eb25387bb5_360_0.png)

如您所见，上述神经网络有 12 个连接。每个神经元都连接到其他每个神经元。但没有自连接。如图 12.2 所示，Hopfield 神经网络在 Encog Workbench 中建模时看起来非常简单。

图 12.2: Hopfield 神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_360_1.png)

从上图可以看出，有一个单层同时充当神经网络的输入层和输出层。使用的激活函数是双极的。这意味着神经网络对每个输出神经元只会输出 -1 或 1。

Hopfield 神经网络可以针对多个模式进行训练。当呈现一个新模式时，Hopfield 网络将收敛到这些训练模式中的一个。我们现在将介绍一个收敛到训练模式的示例神经网络。此示例在第二章中作为清单 2.4 介绍过。我们现在将检查此示例的工作原理。

此程序针对多个模式训练神经网络。然后程序通过将这些模式呈现回来来测试 Hopfield 神经网络。Hopfield 网络始终会收敛回与输入最匹配的训练模式。因此，当呈现训练模式的精确输入时，将返回识别出的训练模式。这称为自联想。网络返回与输入关联的模式的全部内容。

除了将训练模式呈现回网络之外，还会返回一些训练模式的失真版本。程序获取失真图像并收敛到最接近的训练模式匹配。此程序的输出如下：

```
Cycles until stable(max 100): 1, result=
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
--------------------------------
Cycles until stable(max 100): 1, result=
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
```

```
Cycles until stable(max 100): 1, result=
OOOOO -> OOOOO
OOOOO -> OOOOO
OOOOO -> OOOOO
OOOOO -> OOOOO
OOOOO -> OOOOO
   OOOOO -> OOOOO
   OOOOO -> OOOOO
   OOOOO -> OOOOO
   OOOOO -> OOOOO
   OOOOO -> OOOOO
   OOOOO -> OOOOO
```

```
Cycles until stable(max 100): 1, result=
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
```

```
Cycles until stable(max 100): 1, result=
OOOOOOOOOO -> OOOOOOOOOO
O -> O
O OOOOO O -> O OOOOO O
O o o o O -> O o o o O
O o O o O -> O o O o O
O o o o O -> O o o o O
O OOOOO O -> O OOOOO O
O -> O
OOOOOOOOOO -> OOOOOOOOOO
```

```
Cycles until stable(max 100): 2, result=
-> o o o o o
-> o o o o o
-> o o o o o
-> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
o o o o o -> o o o o o
```

```
0 0 0 0 0 -> 0 0 0 0 0
----------------
```

```
Cycles until stable(max 100): 2, result=
000 0 0 -> 00 00 00
0 000 00 -> 00 000 00
0 000 0 -> 00 00
000 -> 00
000 0 -> 00 00 00
00 0 000 -> 00 00 00
0 000 0 -> 00 00
0 000 0 -> 00 00
0 0000 -> 00 00
00 000 0 -> 00 00 00
0 0 000 -> 00 00 00
```

```
Cycles until stable(max 100): 2, result=
000000 -> 000000
0 0 000 -> 000000
0 0 000 -> 000000
0 0 000 -> 000000
000000 -> 000000
000000 -> 000000
000 000 -> 000000
000 000 -> 000000
000 000 -> 000000
000 000 -> 000000
000 00000 -> 000000
000 00000 -> 000000
```

```
Cycles until stable(max 100): 2, result=
0 0000 0 -> 0 000 0
000 00000 -> 0 000 0
000 00000 -> 0 000 0
0000 00000 -> 0 000 0
000000 00000 -> 0 000 0
000000 00000 -> 0 000 0
000000 000 -> 0 000 0
0 00000 0 -> 0 000 0
000 00000 -> 0 000 0
000 00000 -> 0 000 0
0000 00000 -> 0 000 0
00000 00000 -> 0 000 0
```

```
Cycles until stable(max 100): 2, result=
0000000000 -> 0000000000
0 -> 0
0 0 -> 0 000000 0
0 0 -> 0 0
0 00 0 -> 0 0 00 0 0
0 00 0 -> 0 0 00 0 0
0 0 0 -> 0 0 0 0 0
```

```
O       O       ->      O OOOOO O
O       O       ->      O       O
OOOOOOOOOO      ->      OOOOOOOOOO
----------------------------------------
```

从上面的输出中，您会注意到，未失真模式只需要一个周期。这是因为它们与训练模式相同。失真图像需要两个周期才能收敛到训练模式。对于更严重失真的模式，可能需要更多周期。

此程序处理 10x10 模式。这种大小的模式使用 100 个神经元的 Hopfield 网络。这些模式表示为字符串数组以便于处理。例如，一个模式表示如下。

```
public String[]() PATTERN = {
    new String(WIDTH) {
        "O       O       ",
        "O       O       ",
        "OOOOOOOOOO      ",
        "O       O       ",
        "O       O       ",
        "O       O       ",
        "O       O       ",
        "O       O       ",
        "O       O       ",
        "O       O       ",
    },
}
```

此模式包含 100 个字符。要将其转换为神经网络可用的形式，每个空格变为 -1，每个 "0" 变为 1。

此示例中的大部分处理都在 **Execute** 方法中完成。

```
public void Execute(IExampleInterface app)
{
    this.app = app;
}
```

要创建 Hopfield 神经网络，我们将使用 Encog 模式。Encog 为 Encog 支持的大多数常见神经网络架构提供了模式。不需要使用模式。我们可以添加并正确连接所有层和突触来创建网络。但是，使用模式会更容易。以下代码使用模式创建 Hopfield 神经网络。




```csharp
HopfieldPattern pattern = new HopfieldPattern();
pattern.InputNeurons = WIDTH * HEIGHT;
BasicNetwork hopfield = pattern.Generate();
```

如果你想查看创建Hopfield神经网络所需的实际代码（不带模式），请参阅附录C。此附录展示了Encog支持的每种模式，以及创建这些神经网络类型所需的实际代码。

回顾第2章，“Encog神经网络的组成部分”，Encog神经网络使用逻辑类来告诉Encog如何处理神经网络。Hopfield神经网络使用类**霍普菲尔德逻辑**。

```csharp
HopfieldLogic hopfieldlogic = (HopfieldLogic)hopfield.Logic;
```

接下来，我们训练Hopfield神经网络。训练Hopfield神经网络与我们在本书中对其他网络类型所执行的训练非常不同。训练Hopfield神经网络不涉及其他网络所需的许多重复。由于Hopfield神经网络具有非常简单的单层特性，它们通过一个简单的数学过程进行训练。这是由**添加模式**方法执行的。以下代码行执行此操作。

```csharp
for (int i = 0; i < PATTERN.Length; i++) {
    hopfieldLogic.AddPattern(ConvertPattern(PATTERN, i));
}
```

**模式**数组包含网络将进行训练的模式。**转换模式**方法将模式字符串转换为双极-1和1值。

最后，我们两次调用**评估**方法，以评估训练模式和失真模式。

```csharp
Evaluate(hopfield, PATTERN);
Evaluate(hopfield, PATTERN2);
}
```

**评估**方法只是遍历一个数组，并将每个模式呈现给神经网络。**评估**方法如下所示。

```csharp
public void Evaluate(BasicNetwork hopfield, String[][] pattern)
{
```

目前为止我们看到的大多数神经网络都使用**基本网络**类的**计算**方法。该方法可用于运行Hopfield神经网络的一个周期。但是，**霍普菲尔德逻辑**类提供了一个名为**运行至稳定**的便捷方法。这是我们将在此处使用的方法。我们首先获取网络使用的**霍普菲尔德逻辑**对象。

```csharp
HopfieldLogic hopfieldLogic = (HopfieldLogic)hopfield.Logic;
```

我们遍历发送到此方法的每个模式。

```csharp
for (int i = 0; i < pattern.Length; i++)
{
```

我们将模式转换为双极数组。

```csharp
BiPolarNeuralData pattern1 = ConvertPattern(pattern, i);
```

Hopfield网络将通过输入和输出循环的模式视为当前状态。我们将此状态设置为要评估的模式。

```csharp
hopfieldLogic.CurrentState = pattern1;
```

我们将运行Hopfield网络，直到模式稳定。一旦有两个周期没有改变当前状态，模式即为稳定。参数100指定我们最多给予100个周期来稳定。

```csharp
int cycles = hopfieldLogic.RunUntilStable(100);
```

我们现在查看稳定的神经网络。

```csharp
BiPolarNeuralData pattern2 = (BiPolarNeuralData)hopfieldLogic.CurrentState;
```

最后，我们显示网络的输出，以及到达那里所用的周期数。

```csharp
Console.WriteLine("Cycles until stable(max 100): " + cycles + ", result=");
```

```csharp
Display(pattern1, pattern2);
Console.WriteLine("-------------------------");
}
```

Hopfield神经网络适用于识别简单的双极模式。对于更复杂的识别，需要本书前面看到的更高级的前馈网络和自组织映射。

## 理解玻尔兹曼机

玻尔兹曼机是一种随机循环神经网络。玻尔兹曼机是Hopfield神经网络的随机生成对照物。但是，与Hopfield神经网络不同，玻尔兹曼机确实具有阈值。

随机意味着玻尔兹曼机具有一定的随机性。玻尔兹曼机的随机程度取决于网络的当前温度。随着网络冷却，其随机性会降低。这是第8章“其他受监督训练方法”中看到的模拟退火的一种形式。

玻尔兹曼机使用双极数字，就像Hopfield神经网络一样。因此，玻尔兹曼机可以用于上一节中看到的同类模式识别。但是，对于此示例，我们将把它应用于优化问题。我们将把它应用于旅行商问题（TSP），如下一节所述。

## 旅行商问题

旅行商问题涉及一名“旅行商”，他必须访问一定数量的城市。任务是找出旅行商在城市之间旅行的最短路线。旅行商可以从任何城市开始和结束，但必须每个城市只访问一次。旅行商不能访问同一城市多次。

这对于普通迭代程序来说似乎是一项容易的任务；但是，请考虑随着城市数量增加，可能组合数量增长的速度。如果只有一两个城市，只需要一步。三个城市会将可能路线增加到六个。以下列表显示这些组合增长有多快。

- 1个城市导致1种组合。
- 2个城市导致1种组合。
- 3个城市导致6种组合。
- 4个城市导致24种组合。
- 5个城市导致120种组合。
- 6个城市导致720种组合。
- 7个城市导致5,040种组合。
- 8个城市导致40,320种组合。
- 9个城市导致362,880种组合。
- 10个城市导致3,628,800种组合。
- 11个城市导致39,916,800种组合。
- 12个城市导致479,001,600种组合。
- 13个城市导致6,227,020,800种组合。
- ...
- ...个城市导致3.041 * 10^64种组合。

上述表格背后的公式是阶乘。城市数量n使用阶乘运算符(!)来计算。任意数字n的阶乘由 n * (n - 1) * (n - 2) * ... * 3 * 2 * 1 给出。如上表所示，当程序必须进行“暴力”搜索时，这些值会变得非常大。我们将在下一节中检查的示例程序在几分钟内就能找到10个城市问题的解决方案。我们通过使用玻尔兹曼机，而不是常规的暴力方法来实现这一点。

## 使用玻尔兹曼机解决TSP

我们将把玻尔兹曼机应用于TSP。玻尔兹曼TSP示例显示在清单12.1中。

### 清单12.1：玻尔兹曼机与TSP

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.NeuralData.Bipolar;
using Encog.Neural.Networks;
using ConsoleExamples.Examples;
using Encog.Neural.Networks.Logic;
using Encog.Neural.Networks.Pattern;

namespace Encog.Examples.Boltzmann
{
    public class BoltzTSP : IExample
    {

        public const int NUM_CITIES = 10;
        public const int NEURON_COUNT = NUM_CITIES * NUM_CITIES;

        private double gamma = 7;
        private double[][] distance;

        private IExampleInterface app;

        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(BoltzTSP),
                    "tsp-boltzmann",
                    "Boltzmann Machine for the Traveling Salesman (TSP)",
                    "Use a Boltzmann machine to provide a solution for the Traveling Salesman Problem (TSP).");
                return info;
            }
        }

        public double Sqr(double x)
        {
            return x * x;
        }

        public void CreateCities()
        {
            double x1, x2, y1, y2;
            double alpha, alpha2;

            this.distance = new double[NUM_CITIES][];

            for (int n1 = 0; n1 < NUM_CITIES; n1++)
            {
                this.distance[n1] = new double[NUM_CITIES];
                for (int n2 = 0; n2 < NUM_CITIES; n2++)
                {
                    alpha = ((double)n1 / NUM_CITIES)
                        * 2 * Math.PI;
```





```
alpha2 = ((double)n2 / NUM_CITIES)
    * 2 * Math.PI;
x1 = Math.Cos(alpha1);
y1 = Math.Sin(alpha1);
x2 = Math.Cos(alpha2);
y2 = Math.Sin(alpha2);
distance[n1][n2] = Math.Sqrt(
    Sqr(x1 - x2) + Sqr(y1 - y2));
}
    }
}
```

```
public bool IsValidTour(BiPolarNeuralData data)
{
    int cities, stops;

    for (int n1 = 0; n1 < NUM_CITIES; n1++)
    {
        cities = 0;
        stops = 0;
        for (int n2 = 0; n2 < NUM_CITIES; n2++)
        {
            if (data.GetBoolean(n1 * NUM_CITIES + n2))
            {
                if (++cities > 1)
                    return false;
            }

            if (data.GetBoolean(n2 * NUM_CITIES + n1))
            {
                if (++stops > 1)
                    return false;
            }
        }

        if ((cities != 1) || (stops != 1))
            return false;
    }

    return true;
}
```

```
public double LengthOfTour(BiPolarNeuralData data)
{
    double result;
    int n1, n2, n3;

    result = 0;
    for (n1 = 0; n1 < NUM_CITIES; n1++)
    {
        for (n2 = 0; n2 < NUM_CITIES; n2++)
        {
            if (data.GetBoolean(((n1) % NUM_CITIES)
                * NUM_CITIES + n2))
                break;
        }

        for (n3 = 0; n3 < NUM_CITIES; n3++)
        {
            if (data.GetBoolean(((n1 + 1) % NUM_CITIES)
                * NUM_CITIES + n3))
                break;
        }

        result += distance[n2][n3];
    }

    return result;
}
```

```
String DisplayTour(BiPolarNeuralData data)
{
    StringBuilder result = new StringBuilder();

    int n1, n2;
    bool first;

    for (n1 = 0; n1 < NUM_CITIES; n1++)
    {
        first = true;
        result.Append("");

        for (n2 = 0; n2 < NUM_CITIES; n2++)
        {
            if (data.GetBoolean(n1 * NUM_CITIES + n2))
            {
                if (first)
                {
                    first = false;
                    result.Append(n2);
                }
                else
                    result.Append(", " + n2);
            }
        }
    }

    result.Append("");
    if (n1 != NUM_CITIES - 1)
    {
        result.Append(" -> ");
    }
    return result.ToString();
}
```

```
public void CalculateWeights(BasicNetwork network)
{
    int n1, n2, n3, n4;
    int i, j;
    int predN3, succN3;
    double weight;

    BoltzmannLogic logic = (BoltzmannLogic)network.Logic;
    for (n1 = 0; n1 < NUM_CITIES; n1++)
    {
        for (n2 = 0; n2 < NUM_CITIES; n2++)
        {
            i = n1 * NUM_CITIES + n2;
            for (n3 = 0; n3 < NUM_CITIES; n3++)
            {
                for (n4 = 0; n4 < NUM_CITIES; n4++)
                {
                    j = n3 * NUM_CITIES + n4;
                    weight = 0;
                    if (i != j)
                    {
                        predN3 = (n3 == 0
                            ? NUM_CITIES - 1 : n3 - 1);
                        succN3 = (n3 == NUM_CITIES - 1
                            ? 0 : n3 + 1);
                        if ((n1 == n3) || (n2 == n4))
                            weight = gamma;
                        else if ((n1 == predN3)
                            || (n1 == succN3))
                            weight = -distance[n2][n4];
                    }
                    logic.ThermalSynapse.WeightMatrix[i, j] = weight;
                }
            }
        }
    }
    logic.ThermalLayer.Threshold[i] =
        (-gamma / 2);
}
```

```
public void Execute(IExampleInterface app)
{
    this.app = app;
    BoltzmannPattern pattern = new BoltzmannPattern();
    pattern.InputNeurons = NEURON_COUNT;
    BasicNetwork network = pattern.Generate();
    BoltzmannLogic logic = (BoltzmannLogic)network.Logic;

    CreateCities();
    CalculateWeights(network);

    logic.Temperature = 100;
    do
    {
        logic.EstablishEquilibrium();
        app.WriteLine(logic.Temperature + " : "
            + DisplayTour(logic.CurrentState));
        logic.DecreaseTemperature(0.99);
    } while (!IsValidTour(logic.CurrentState));

    app.WriteLine("Final Length: "
        + this.LengthOfTour(logic.CurrentState));
}
```

The output from the program is as follows:

```
100.0 : [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1
99.0 : [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1
98.01 : [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1
97.0299 : [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1
96.059601 : [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1
95.09900499 : [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1 -> [ 1
...
0.675048304241 : [ 8 -> [ 9 -> [ 0 -> [ 1 -> [ 2 -> [ 3 -> [ 4 -> [ 5 -> [ 6 -> [ 7]
Final Length: 6.180339887498949
```

从上面的输出可以看出，温度会缓慢降低，直到找到穿越各城市的最优路径。网络考虑的许多路径甚至无效，上面显示为空白城市，即不包含数字的方括号。行程的最终优化长度已显示。

## 构建TSP神经网络

我们首先要考虑的事情之一是如何将旅行商问题编码为神经网络。我们使用的是玻尔兹曼机，因此只有一层神经元。这单层神经元必须以某种方式编码穿越10个城市的路线。

为此，我们将使用100个神经元。我们有10个停靠点，也有10个城市。我们将把输入神经元视为一个10x10的网格。行将代表巡回停靠点，列代表城市。对于每个巡回停靠点，只会访问一个城市。因此，在每一行中，只有一列应该为真（1）值，其余应为假（-1）值。

神经元1到10将构成第一个停靠点。因此，其中只有一个神经元应该为真。同样，神经元11到20将保存第二个停靠点。神经元11到20应该只有一个真神经元，其余为假。这对所有100个神经元都重复。

在这个网络配置中，一个非常重要的考虑是神经网络有许多无效状态。有几条规则定义了有效的神经网络。它们总结如下。

- 每行至少有一个神经元必须为真。
- 每行最多只能有一个神经元为真。
- 每行必须有一个唯一的神经元为真：不允许多次停靠同一城市。

检查当前神经网络的状态是本程序的重要部分。

## 实现玻尔兹曼机

城市将按圆形排列。这使我们能够确定玻尔兹曼机是否真正找到了最优路径。玻尔兹曼机没有圆的概念，也不知道如何沿圆行进，因此城市可以随机放置。但是，如果你看上面的输出，你会看到城市是按顺序访问的，考虑到它们的圆形特性。玻尔兹曼机可以从任何喜欢的城市开始。但是，如果它遵循最优路径，就必须按顺序访问它们。

CreateCities方法创建一个二维数组，用于存储城市之间的距离。此方法如下所示。

```
public void CreateCities()
{
    double x1, x2, y1, y2;
    double alpha1, alpha2;
}
```

我们首先创建二维数组。这个数组最终将是对称的。也就是说，城市1和城市3之间的距离应该与反过来相同（城市3和城市1之间的距离）。数组是一个简单的表。变量distance[3][1]表示城市2和城市0之间的距离。这是因为数组是从零开始的。

```
this.distance = new double[NUM_CITIES][];
```

我们必须遍历数组的每个元素。

```
for (int n1 = 0; n1 < NUM_CITIES; n1++)
{
    this.distance[n1] = new double[NUM_CITIES];
    for (int n2 = 0; n2 < NUM_CITIES; n2++)
    {
    }
}
```

变量alpha1和alpha2表示第一个和第二个城市的角度。为了可视化城市如何排列成圆形，想象秒针扫过一分钟。我们将取单位圆，即2PI弧度，并在城市之间划分。

```
alpha1 = ((double)n1 / NUM_CITIES) * 2 * Math.PI;
alpha2 = ((double)n2 / NUM_CITIES) * 2 * Math.PI;
```

现在，使用三角函数比率，我们计算两个城市的x和y坐标。

```
x1 = Math.Cos(alpha1);
y1 = Math.Sin(alpha1);
x2 = Math.Cos(alpha2);
y2 = Math.Sin(alpha2);
```



最后，我们使用距离公式计算两个城市之间的距离。

```
distance[n1][n2] = Math.Sqrt(Sqr(x1 - x2) + Sqr(y1 - y2));
}
}
```

无需了解计算圆背后的三角学。这只是一种方便的方式来计算10个城市位置，使我们能够可视化最短路径。有关如何计算圆的更多信息，您可以参考以下维基百科文章：

http://en.wikipedia.org/wiki/Unit_circle

距离是使用距离公式计算的。以下维基百科文章有更多关于距离公式的信息：

http://en.wikipedia.org/wiki/Distance

我不会在这里介绍单位圆和距离公式，因为它们更多与三角学和几何学有关，而与神经网络无关。

既然距离已经创建，我们必须为玻尔兹曼机分配权重。为玻尔兹曼机分配权重有很多种方法，特别是对于更复杂的堆叠玻尔兹曼机。目前，Encog仅支持简单的非堆叠/非受限玻尔兹曼机。Encog的未来版本可能会增强玻尔兹曼机处理。但目前，我们只能手动分配权重。

分配权重是为了使网络稳定到城市之间的最小距离。执行此操作的方法是 **CalculateWeights**。如下所示。

```
public void CalculateWeights(BasicNetwork network)
{
```

首先我们获取 **BoltzmannLogic** 对象。这是访问网络中唯一突触的循环玻尔兹曼突触的简便方法。

```
BoltzmannLogic logic = (BoltzmannLogic)network.Logic;
```

现在我们必须在所有100个神经元之间形成权重。这形成一个100x100矩阵，即总共10,000个数字。我们将在源神经元和目标神经元之间形成连接。我们首先遍历源神经元。我们将遍历巡回赛中的每个站点，以及每个站点中的所有十个城市。

```
for (int sourceTour = 0; sourceTour < NUM_CITIES; sourceTour++)
{
    for (int sourceCity = 0; sourceCity < NUM_CITIES;
    sourceCity++)
    {
    }
```

我们需要将源巡回赛步骤编号和城市编号转换为100个神经元中的一个索引。以下语句将巡回赛行和城市列展平为神经元编号。

```
int sourceIndex = sourceTour * NUM_CITIES + sourceCity;
```

同样，我们遍历目标巡回赛站点和目标城市。

```
for (int targetTour = 0; targetTour < NUM_CITIES;
targetTour++)
{
    for (int targetCity = 0; targetCity < NUM_CITIES;
targetCity++)
    {
    }
```

我们形成与源城市相同的索引。

```
int targetIndex = targetTour * NUM_CITIES + targetCity;
```

随着循环的进行，**sourceIndex** 和 **targetIndex** 将访问100个输入神经元的每个组合。此矩阵中有10,000个组合。

我们现在将计算此矩阵单元格的权重。我们将 **weight** 变量初始化为零。

```
double weight = 0;
```

如果源索引和目标索引相等，则我们将不计算权重。我们不希望有自连接神经元。

```
if (sourceIndex != targetIndex) {
```

我们现在计算代表巡回赛下一站的神经元，以及上一站的神经元。我们分别在本地处理这些内容，并使用所有步骤计算向“全局”解决方案。但是，对于本地解决方案，我们只是想要最小化此步骤与其下一步/上一步之间的距离。

```
int predTargetTour = (targetTour == 0 ?
    NUM_CITIES - 1 : targetTour - 1);
int succTargetTour = (targetTour == NUM_CITIES - 1
    ? 0 : targetTour + 1);
```

常数 gamma 表示神经元必须超过的阈值。如果巡回赛或城市匹配，我们将权重设置为低于 gamma。

```
if ((sourceTour == targetTour) ||
    (sourceCity == targetCity))
    weight = -gamma;
else if ((sourceTour == predTargetTour)
    || (sourceTour == succTargetTour))
```

如果目标的前驱和后继排成一行，我们将权重设置为距离的倒数。这将尝试最小化距离。

```
weight = -distance[sourceCity][targetCity];
}
```

最后，我们将权重设置为计算出的值。

```
Logic.ThermalSynapse.WeightMatrix
    [sourceIndex, targetIndex] = weight;
}
```

阈值设置为 gamma 倒数的一半。这确定了由巡回赛步骤和城市组成的输出神经元必须超过的输入量才能触发。

```
logic.ThermalLayer.Threshold[sourceIndex] = -gamma / 2;
}
```

此过程继续对网络中的每个连接进行。

## 处理玻尔兹曼机

玻尔兹曼机实际上由 Execute 方法处理。此方法如下所示。

```
public void Execute(IExampleInterface app)
{
```

首先，我们使用 BoltzmannPattern 创建一个玻尔兹曼机。

```
this.app = app;
BoltzmannPattern pattern = new BoltzmannPattern();
pattern.InputNeurons = NEURON_COUNT;
BasicNetwork network = pattern.Generate();
BoltzmannLogic logic = (BoltzmannLogic)network.Logic;
```

我们创建城市，并计算权重，如前面讨论的那样。

```
CreateCities();
CalculateWeights(network);
```

我们将起始温度设置为100。

```
logic.Temperature = 100;
```

我们将循环，直到网络找到一个有效的巡回赛。

```
do
{
```

调用 EstablishEquilibrium 方法来执行一个退火循环。权重根据递减温度进行随机化。

```
logic.EstablishEquilibrium();
```

显示温度和巡回赛组件的当前统计信息。温度降低百分之一。

```
app.WriteLine(logic.Temperature + " : " +
DisplayTour(logic.CurrentState));
logic.DecreaseTemperature(0.99);
}
while (!IsValidTour(logic.CurrentState));
```

此过程持续进行，直到找到有效的巡回赛。

```
app.WriteLine("Final Length: "
+ this.LengthOfTour(logic.CurrentState));
}
```

最后，我们显示最终巡回赛的长度。

## 更复杂的玻尔兹曼机

目前，Encog对玻尔兹曼机的支持相当基础。Encog的后续版本可能会包含两个更复杂的玻尔兹曼机概念。这些包括受限玻尔兹曼机以及堆叠玻尔兹曼机。

受限玻尔兹曼机（RBM）将神经元分为可见单元和不可见单元。它之所以受限，是因为隐藏神经元与其他隐藏神经元之间没有连接。这大大提高了玻尔兹曼机的效率。

另一种技术是堆叠。多个RBM相互堆叠，形成层。一个RBM的输出成为另一个RBM的输入。各层可以独立训练。这大大提高了RBM的处理能力。

## Elman神经网络

我们之前研究的最后两个神经网络使用双极数并且只有一层。Elman和Jordan神经网络是一种具有额外层的循环神经网络。它们的工作方式与我们在前面章节中看到的前馈网络非常相似。它们也使用与前馈神经网络相似的训练技术。

### 图12.3：Elman神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_381_0.png)

您会注意到Elman神经网络使用了ContextLayer。上下文层允许反馈。反馈是指将上一次迭代的输出用作后续迭代的输入。请注意，一个1:1层连接隐藏层和上下文层。1:1连接要求源层和目标层具有相同数量的神经元。它没有权重，因此不学习。它只是隐藏层输出传递到上下文层的通道。上下文层记住此输出，然后在下一次迭代中将其反馈到隐藏层。因此，上下文层始终将其上一次迭代的输出馈送到隐藏层。

从上下文层到隐藏层的连接是加权的。随着网络训练，这个突触将学习。您可能会好奇上下文层为神经网络增加了什么价值。上下文层允许神经网络识别上下文。

要了解上下文对神经网络有多重要，请考虑之前的网络是如何训练的。训练集元素的顺序并不重要。训练集可以以任何需要的方式打乱，网络仍然会以同样的方式训练。使用Elman或


Jordan 神经网络中，顺序变得非常重要。先前提供的训练集元素仍在影响神经网络。这对于预测性神经网络变得非常重要。

这使得 Elman 神经网络对于时序神经网络非常有用。考虑第 10 章，“使用时序数据”中时序神经网络的结构。我们指定了窗口大小，创建了与该大小匹配的输入神经元，并创建了预测窗口。Elman 神经网络不需要这个预测窗口。通常，每个用于预测的数据片段对应一个输入神经元，每个预测的数据片段对应一个输出神经元。

Jeffrey Elman 博士创建了 Elman 神经网络。Elman 博士使用 XOR 模式来测试他的神经网络。然而，他并未使用我们在前几章中见过的典型 XOR 模式。他使用了一个被压缩为仅一个输入神经元的 XOR 模式。考虑以下 XOR 真值表。

```
1.0 XOR 0.0 = 1.0
0.0 XOR 0.0 = 0.0
0.0 XOR 1.0 = 1.0
1.0 XOR 1.0 = 0.0
```

我们现在希望将其压缩为一串数字。为此，只需从左到右、逐行读取数字。这将产生以下结果：

```
1.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 1.0, 1.0, 1.0, 1.0, 0.0
```

我们将创建一个神经网络，它接受上述列表中的一个数字，并应预测下一个数字。本章后面将在 Jordan 神经网络中使用相同的数据。该神经网络的示例输入如下：

```
Input Neurons: 1.0 => Output Neurons: 0.0
Input Neurons: 0.0 => Output Neurons: 1.0
Input Neurons: 1.0 => Output Neurons: 0.0
Input Neurons: 0.0 => Output Neurons: 0.0
Input Neurons: 0.0 => Output Neurons: 0.0
Input Neurons: 0.0 => Output Neurons: 0.0
```

为典型的前馈神经网络训练此数据将是不可能的。训练信息将是矛盾的。有时输入 0 会得到 1；其他时候则会得到 0。输入 1 也有类似问题。神经网络需要上下文：它应该查看之前的内容。我们将查看一个示例，该示例使用 Elman 和前馈网络来尝试预测输出。

### 清单 12.2：Elman 神经网络

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using ConsoleExamples.Examples;
using Encog.Neural.Networks;
using Encog.Neural.NeuralData;
using Encog.Neural.Networks.Layers;
using Encog.Neural.Networks.Synapse;
using Encog.Util.Randomize;
using Encog.Neural.Networks.Training;
using Encog.Neural.Networks.Training.Anneal;
using Encog.Neural.Networks.Training.Propagation.Back;
using Encog.Neural.Networks.Training.Strategy;
using Encog.Util.Logging;
using Encog.Examples.Util;

namespace Encog.Examples.ElmanNetwork
{
    public class ElmanExample : IExample
    {
        private IExampleInterface app;

        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(ElmanExample),
                    "Elman Temporal XOR",
                    "Uses a temporal sequence, made up of the XOR
                    truth table, as the basis for prediction. Compares Elman to
                    traditional feedforward.");
                return info;
            }
        }

        private BasicNetwork CreateElmanNetwork()
        {
            // construct an Elman type network
            ElmanPattern pattern = new ElmanPattern();
            pattern.ActivationFunction = new ActivationTANH();
            pattern.InputNeurons = 1;
            pattern.AddHiddenLayer(2);
            pattern.OutputNeurons = 1;
            return pattern.Output.Generate();
        }

        private BasicNetwork CreateFeedforwardNetwork()
        {
            // construct a feedforward type network
            BasicNetwork network = new BasicNetwork();
            network.AddLayer(new BasicLayer(1));
            network.AddLayer(new BasicLayer(2));
            network.AddLayer(new BasicLayer(1));
            network.Structure.FinalizeStructure();
            network.Reset();
            return network;
        }

        private double TrainNetwork(String what,
            BasicNetwork network, INeuralDataSet trainingSet)
        {
            // train the neural network
            ICalculateScore score =
                new TrainingSetScore(trainingSet);
            ITrain trainAlt = new NeuralSimulatedAnnealing(
                network, score, 10, 2, 100);

            ITrain trainMain =
                new Backpropagation(network,
                    trainingSet, 0.00001, 0.0);
            StopTrainingStrategy stop =
                new StopTrainingStrategy();
            trainMain.AddStrategy(new Greedy());
            trainMain.AddStrategy(new HybridStrategy(trainAlt));
            trainMain.AddStrategy(stop);
            int epoch = 0;
            while (!stop.ShouldStop())
            {
                trainMain.Iteration();
                app.WriteLine("Training " + what
                    + ", Epoch #" + epoch + " Error:"
                    + trainMain.Error);
                epoch++;
            }
            return trainMain.Error;
        }

        public void Execute(IExampleInterface app)
        {
            this.app = app;
            Logging.StopConsoleLogging();
            TemporalXOR temp = new TemporalXOR();
            INeuralDataSet trainingSet = temp.Generate(100);

            BasicNetwork elmanNetwork = CreateElmanNetwork();
            BasicNetwork feedforwardNetwork =
            CreateFeedforwardNetwork();

            double elmanError =
            TrainNetwork("Elman", elmanNetwork, trainingSet);
            double feedforwardError =
            TrainNetwork("Feedforward",
            feedforwardNetwork, trainingSet);

            app.WriteLine(
            "Best error rate with Elman Network: " + elmanError);
            app.WriteLine(
            "Best error rate with Feedforward Network: "
            + feedforwardError);
            app.WriteLine(
            "Elman should be able to get into the 30% range, feedforward should not go below 50%. The recurrent Elman net can learn better in this case.");
            app.WriteLine(
            "If your results are not as good, try rerunning, or perhaps training longer.");
        }
    }
}
```

运行此程序时，会产生以下输出：
```
Training Elman, Epoch #0 Error:1.4859229881311306
Training Elman, Epoch #1 Error:1.369308259241034
Training Elman, Epoch #2 Error:1.2018285171816208
Training Elman, Epoch #3 Error:0.9942698094109812
Training Elman, Epoch #4 Error:0.7301339755850338
Training Elman, Epoch #5 Error:0.5093578717358752
...
Training Elman, Epoch #128 Error:0.325490438723773
Training Elman, Epoch #129 Error:0.325490438723773
Training Elman, Epoch #130 Error:0.325490438723773
Training Feedforward, Epoch #0 Error:0.6920831215854877
Training Feedforward, Epoch #1 Error:0.5539242161742655
Training Feedforward, Epoch #2 Error:0.5066387161431593
Training Feedforward, Epoch #3 Error:0.5038926941365289
Training Feedforward, Epoch #4 Error:0.5003584289169437
Training Feedforward, Epoch #5 Error:0.5003584289169437
...
Training Feedforward, Epoch #160 Error:0.49980139111813937
Training Feedforward, Epoch #161 Error:0.49980139111813937
Training Feedforward, Epoch #162 Error:0.49980139111813937
Best error rate with Elman Network: 0.325490438723773
Best error rate with Feedforward Network: 0.49980139111813937
Elman should be able to get into the 30% range.
feedforward should not go below 50%.
The recurrent Elman net can learn better in this case.
If your results are not as good, try rerunning, or perhaps training longer.
```

如您所见，该程序尝试使用时序 XOR 数据同时训练前馈神经网络和 Elman 神经网络。前馈神经网络对数据的学习效果不佳。Elman 学习效果更好。在此示例中，前馈神经网络达到 49.9%，Elman 神经网络达到 32.5%。上下文层帮助很大。

该程序使用随机权重来初始化神经网络。如果运行后未看到理想结果，请尝试重新运行。更好的起始权重集可能会有所帮助。

## 创建 Elman 神经网络

调用 CreateElmanNetwork 方法会在此示例中创建 Elman 神经网络。此方法如下所示。

```csharp
private BasicNetwork CreateElmanNetwork()
{
    // construct an Elman type network
    ElmanPattern pattern = new ElmanPattern();
```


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

### 图 12.4：Jordan 神经网络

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

# 第 13 章：结构化隐藏层

- 确定隐藏层结构
- 选择性剪枝
- 增量剪枝

在本书中，我们已经看到了许多带有隐藏层的神经网络。然而，关于如何结构化这些隐藏层，涉及不多。本章将提供一些关于处理这些神经网络隐藏层的见解。并非所有类型的神经网络都有隐藏层。在我们迄今所检查的神经网络中，以下神经网络类型具有隐藏层：

- 前馈神经网络
- Elman 神经网络
- Jordan 神经网络

选择正确的隐藏层结构会对神经网络的性能产生重大影响。Encog 提供了一些自动功能来确定需要多少个隐藏层。更高级的功能将在以后的版本中添加到 Encog，以进一步扩展此功能。

## 理解隐藏层结构

大多数神经网络会有一个或两个隐藏层。在某些情况下，超过两个隐藏层可能很有用。确定哪种结构是最优的，实际上没有太多规则。一般来说，我发现第一个隐藏层中的神经元数量应该多于输入层中的神经元数量。我通常从输入神经元数量的两倍开始，然后逐渐减少。

决定是否需要第二个隐藏层要抽象得多。我发现第二个隐藏层有时可能很有帮助。在本章后面，你将看到 Encog 如何使用试错方法来帮助找到可能有效的神经网络架构。你可以指示 Encog 尝试不同的隐藏层组合，以试图找到一个好的结构。





调整隐藏神经元数量的过程称为剪枝。Encog 中的剪枝通常有两种形式。

- 选择性剪枝
- 增量剪枝

选择性剪枝是两种中较简单的一种。使用选择性剪枝，你可以指示 Encog 增加或减少某一层的神经元数量。增量剪枝从一个小型神经网络开始，尝试越来越大的隐藏层结构，以找到训练效果最好的结构。本章将介绍两种剪枝类型。我们将从选择性剪枝开始。

## 使用选择性剪枝

选择性剪枝是 Encog 提供的两种剪枝类型中较简单的一种。选择性剪枝使用 PruneSelective 类来完成，用于增加或减少某一层的神经元数量。Encog Workbench 大量使用 PruneSelective 类，以允许用户更改某一层的神经元数量。

PruneSelective 类提供了四个公共方法。

- ChangeNeuronCount
- DetermineNeuronSignificance
- Prune
- MagnifyWeakNeurons

我们将了解如何使用每个方法。首先，让我们看看如何暴露神经网络的不同层。假设你创建了一个具有以下模式的前馈神经网络：

```
FeedForwardPattern pattern = new FeedForwardPattern();
pattern.ActivationFunction = new ActivationTANH();
pattern.InputNeurons = 1;
pattern.AddHiddenLayer(8);
pattern.HiddenLayer = 4;
pattern.OutputNeurons = 1;
BasicNetwork network = pattern.Generate();
```

这将创建一个具有两个隐藏层以及输入层和输出层的前馈神经网络。要剪枝单个层，你需要访问这些单独的层。以下代码行展示了如何访问这些单独的层。

```
ILayer input = network.GetLayer(BasicNetwork.TAG_INPUT);
ILayer output = network.GetLayer(BasicNetwork.TAG_OUTPUT);
ILayer hidden1 = input.Next[0].ToLayer;
ILayer hidden2 = hidden1.Next[0].ToLayer;
```

现在你已经可以访问单独的层，可以对它们进行选择性剪枝。首先，按以下方式创建一个 **PruneSelective** 对象。

```
PruneSelective prune = new PruneSelective(network);
```

如果你想更改第一个隐藏层的神经元数量，可以使用以下代码。

```
prune.ChangeNeuronCount(hidden1, 6);
```

这将把 **hidden1** 层更改为六个神经元。在这种情况下，它会减少神经元数量，因为之前有八个神经元。**ChangeNeuronCount** 方法可以增加或减少神经元数量。这两种操作的处理方式不同，将在下一节中讨论。

**ChangeNeuronCount** 方法通常仅用于隐藏层。但是，它也可以用于输入层和输出层。然而，当你更改神经网络的输入层或输出层时，你正在更改神经网络拟合问题的基本定义。你还需要更改训练数据并重新训练神经网络。

## 增加神经元数量

**ChangeNeuronCount** 方法会自动确定你是增加、减少还是不更改神经元数量。如果你指定的神经元数量与层上已有的数量相同，则不会发生任何更改。

如果你增加或减少神经元数量，其理念是尽可能限制更改神经网络处理数据的方式。

当神经元数量增加时，新神经元会被添加到该层。这些神经元的阈值初始为零。还会有与前一层和下一层的连接。这些权重将被赋值为零。新神经元不会影响神经网络。你可能希望调用 **MagnifyWeakNeurons** 方法，以略微随机化某一层中最弱的神经元。最弱的神经元就是刚刚添加的那些神经元。例如，以下代码将放大两个最弱的神经元，使其权重和阈值至少为其他神经元的百分之十。

```
prune.MagnifyWeakNeurons(hidden1, 2, 0.1);
```

这将略微改变神经网络的运行方式，但也增加了这些新神经元从进一步训练中受益的可能性。

## 减少神经元数量

你也可以减少某一层的神经元数量。减少隐藏层的神经元数量很可能会影响神经网络的输出。除非要移除的神经元的权重和阈值为零，否则该神经元以某种方式对神经网络的输出有所贡献。移除它将影响神经网络的输出。

移除神经元有两种方法。第一种是实际指定你想要移除的神经元。这是使用 **prune** 方法完成的。

```
prune.Prune(hidden1, 0);
```

上面的代码从 **hidden1** 层移除了第一个神经元。不幸的是，你不知道该层中第一个神经元的重要性。它可能是该层中最重要的神经元。要确定神经元的重要性，可以使用 **DetermineNeuronSignificance** 方法。以下代码将显示第一个神经元的重要性。

```
Console.WriteLine( prune.DetermineNeuronSignificance (
 hidden1, 0 ) )
```

上面的代码检查第一个神经元的重要性。返回的数字会考虑该神经元的连接以及其阈值。你应该只将此数字作为与另一个重要性数字进行比较的依据。如果某一层的重要性数字高于另一层，则该层更重要。更重要的神经元具有更大的权重和阈值。

通常首选的方法是直接使用前面讨论过的 **ChangeNeuronCount** 方法，并简单指定你希望拥有的神经元数量。如果这个数字减少了神经元数量，则将移除最不重要的神经元以更改为新的神经元数量。

你也可以剪枝整个层。要剪枝某一层，将其神经元数量设置为零。以下行移除了 **hidden1** 层。

```
prune.ChangeNeuronCount(hidden1, 0);
```

剪枝整个层是对神经网络的重大更改。该层与网络其余部分之间的所有连接都将被删除。将在剩余层之间建立新连接，以填补该层留下的空白。此时，网络应被随机化并重新训练。剩余的权重不太可能对从神经网络产生有意义的输出有多大用处。

## 使用增量剪枝

选择性剪枝通常在训练完神经网络并希望移除无效神经元后使用。增量剪枝则从相反的方向工作。增量剪枝首先根据预先提供的某些规范创建新的神经网络。然后剪枝算法会穷举尝试每一种可能的隐藏层配置。当然，尝试每一种组合需要花费永恒的时间，这就是为什么预先给出了某些规范。当然，这仍然是计算密集型的，可能需要数小时或数天才能完成。

## 配置增量剪枝

**PruneIncremental** 类用于执行增量剪枝。要使用增量剪枝，你必须首先决定愿意拥有多少个隐藏层，以及每一层希望有多少个隐藏神经元。我们将查看使用增量剪枝所需的代码。第一步是以某种方式获取一个训练集。

```
NeuralDataSet training =
(NeuralDataSet)encog.Find( ...load training set... );
```

上面的代码从 Encog EG 文件加载一个训练集；然而，它可以通过任何在 Encog 中用于获取训练集的有效方法获得。我们还创建一个模式。这里我们为前馈神经网络创建一个模式。不应指定隐藏层，因为增量训练算法将遍历这些层。

```
FeedForwardPattern pattern = new FeedForwardPattern();
pattern.InputNeurons = training.getInputSize();
pattern.OutputNeurons = training.getIdealSize();
pattern.ActivationFunction = new ActivationTANH();
```

接下来，我们实际创建 PruneIncremental 对象。

```
PruneIncremental prune = new PruneIncremental(
    training,
    pattern,
    100,
    new ConsoleStatusReportable());
```

100 参数指定我们将对每个隐藏层组合进行最多 100 次迭代的训练。ConsoleStatusReportable 对象指定在增量剪枝算法运行期间，所有状态报告都应发送到控制台。

接下来，我们必须指定希望拥有多少个隐藏层以及每一层神经元的有效范围。以下两行代码完成此操作：

```
prune.AddHiddenLayer(5, 50);
prune.AddHiddenLayer(0, 50);
```

上面的行指定该神经网络最多可以有两个隐藏层。第一个隐藏层最少可以有五个神经元，最多 50 个神经元。因为最小值不是零，所以第一个隐藏层是必需的。第二个隐藏层最少可以有零个神经元，最多 50 个神经元。因为神经元的最小数量是零，所以第二个隐藏层不是必需的。





我们现在可以开始处理。调用 **Process** 方法将开始遍历所有可能的隐藏层和神经元组合。进度将报告给构建 **PruneIncremental** 对象时指定的报告对象。

```
prune.Process();
```

处理完成后，**Process** 方法返回。

```
BasicNetwork network = prune.BestNetwork;
```

处理完成后，可以通过调用 **BestNetwork** 属性获取最佳网络。

## 增量剪枝示例

在第 10 章“使用时间序列数据”中，我们看到一个尝试预测特定股票价格的程序。有几个命令行参数可用于生成、训练或评估神经网络。另一个可用的参数是 **prune**。要在此示例中使用增量剪枝，请指定 **prune** 参数。在继续本示例之前，您可能希望先回顾第 10 章的示例。指定此参数时，将使用 **MarketPrune** 类。此类在清单 13.1 中显示。

### 清单 13.1: 剪枝股票市场神经网络

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.IO;
using Encog.Persist;
using Encog.Neural.NeuralData;
using Encog.Neural.Networks.Pattern;
using Encog.Neural.Activation;
using Encog.Neural.Networks.Prune;

namespace Encog.Examples.Market
{
    public class MarketPrune
    {
        public void Run()
        {
            String file = Config.FILENAME;
            if (!File.Exists(file))
            {
                Console.WriteLine("Can't read file: " + file);
                return;
            }

            EncogPersistedCollection encog =
                new EncogPersistedCollection(file, FileMode.Open);

            INeuralDataSet training = (INeuralDataSet)encog
                .Find(Config.MARKET_TRAIN);
            FeedForwardPattern pattern =
                new FeedForwardPattern();
            pattern.InputNeurons = training.InputSize;
            pattern.OutputNeurons = training.IdealSize;
            pattern.ActivationFunction = new ActivationTANH();

            PruneIncremental prune =
                new PruneIncremental(training, pattern, 100,
                    new ConsoleStatusReportable());

            prune.AddHiddenLayer(5, 50);
            prune.AddHiddenLayer(0, 50);

            prune.Process();

            encog.Add(Config.MARKET_NETWORK, prune.BestNetwork);
        }
    }
}
```

剪枝通过使用 **Run** 方法来完成。此方法如下所示。

```
public void Run() {
    String file = Config.FILENAME;

    if (!File.Exists(file))
    {
        Console.WriteLine("Can't read file: " + file);
        return;
    }
```

我们使用 **EncogPersistedCollection** 来读取文件。

```
EncogPersistedCollection encog =
    new EncogPersistedCollection(file);
```

增量训练需要一个训练集。训练集从 EG 文件加载。有关此数据创建方式的更多信息，请参阅第 10 章。

```
NeuralDataSet training =
    (NeuralDataSet)encog.Find(Config.MARKET_TRAIN);
```

将使用前馈模式。我们将使用训练数据指定的相同输入和输出大小。

```
FeedForwardPattern pattern = new FeedForwardPattern();
pattern.InputNeurons = training.InputSize;
pattern.OutputNeurons = training.IdealSize;
pattern.ActivationFunction = new ActivationTANH();
```

我们现在可以创建一个 **prune** 对象。我们将只使用 100 次迭代，这将使此示例以合理的速度运行。但是，为了获得更好的结果，应使用更多迭代。

```
PruneIncremental prune =
    new PruneIncremental(training, pattern, 100,
        new ConsoleStatusReportable());
```

允许最多两个隐藏层。第一个隐藏层在 5 到 50 之间。第二个在 0 到 50 之间。

```
prune.AddHiddenLayer(5, 50);
prune.AddHiddenLayer(0, 50);
```

我们现在开始处理。

```
prune.Process();
encog.Add(Config.MARKET_NETWORK, prune.BestNetwork);
```

处理完成后，最佳神经网络将保存回 EG 文件。剪枝过程的输出如下所示。

```
1/2346 : Current: H1=5; Best: H1=5
2/2346 : Current: H1=6; Best: H1=5
3/2346 : Current: H1=7; Best: H1=5
4/2346 : Current: H1=8; Best: H1=8
5/2346 : Current: H1=9; Best: H1=8
6/2346 : Current: H1=10; Best: H1=8
7/2346 : Current: H1=11; Best: H1=8
8/2346 : Current: H1=12; Best: H1=8
...
2338/2346 : Current: H1=42,H2=50; Best: H1=47,H2=6
2339/2346 : Current: H1=43,H2=50; Best: H1=47,H2=6
2340/2346 : Current: H1=44,H2=50; Best: H1=47,H2=6
2341/2346 : Current: H1=45,H2=50; Best: H1=47,H2=6
2342/2346 : Current: H1=46,H2=50; Best: H1=47,H2=6
2343/2346 : Current: H1=47,H2=50; Best: H1=47,H2=6
2344/2346 : Current: H1=48,H2=50; Best: H1=47,H2=6
2345/2346 : Current: H1=49,H2=50; Best: H1=47,H2=6
2346/2346 : Current: H1=50,H2=50; Best: H1=47,H2=6
Best network: H1=47,H2=6
```

如您所见，找到的最佳神经网络结构是 47 个隐藏层 1 神经元和 6 个隐藏层 2 神经元。较大的第一层和较小的第二个隐藏层对于潜在的最优隐藏层架构来说非常常见。程序将此网络保存到 EG 文件，网络现在已准备好进行训练。

## 摘要

本章介绍了剪枝。剪枝用于指任何自动确定隐藏层结构的过程。本章展示了两种剪枝方法。增量剪枝从空神经网络开始并向上构建，选择性剪枝从训练好的神经网络开始并向下构建。

选择性剪枝从先前训练过的神经网络中移除神经元。Encog 为程序员提供选项，可以指定要移除的确切神经元，或允许 Encog 选择要移除的神经元。当 Encog 选择要移除的神经元时，会移除最不重要的神经元。这通常可以产生更高效的神经网络。

增量剪枝从空的、未训练的神经网络开始。以各种配置添加隐藏神经元。在每个步骤中，神经网络都会被训练，并记录最终误差。一旦尝试了所有组合，将返回训练效果最好的神经网络。然后返回此神经网络。

本书主要关注前馈神经网络。还介绍了其他神经网络类型，如自组织映射、Hopfield 神经网络、玻尔兹曼机以及 Elman/Jordan 神经网络。Encog 还包含创建其他一些较少使用的神经网络类型的模式。本书将在第 14 章结束，其中将探讨这些其他神经网络架构。

## 术语

- 增量剪枝
- 剪枝
- 选择性剪枝

## 复习问题

- 1. 本章描述的剪枝技术中，是否有适用于使 SOM 的隐藏层更高效的？为什么或为什么不？
- 2. 当 Encog 必须选择从隐藏层移除一个神经元时，会选择哪个神经元？
- 3. 您有一个已经训练好的前馈神经网络。在这种情况下，应该使用哪种剪枝技术？
- 4. 如何确定最不重要的神经元？
- 5. 调用什么方法来允许 Encog 选择要移除的神经元？当您想要移除特定神经元时，调用什么方法？

# 第 14 章：其他网络模式

- 径向基函数网络 (RBF)
- 自适应共振理论 (ART1)
- 反传播神经网络 (CPN)

本章将探讨 Encog 支持但本书前面部分未涵盖的一些其他神经网络类型。至少根据论坛问题来看，Encog 大部分兴趣似乎集中在前馈、循环和自组织映射领域。这些神经网络类型是本书第一部分的重点。但是，它们不是 Encog 支持的唯一网络类型。本章将介绍 Encog 支持的一些较少使用的网络类型。有关这些网络类型的其他示例和文章将在可用时添加。

本章将介绍三种这样的神经网络类型。每种神经网络类型都足以填充一章或多章。我们将在此仅介绍每种类型的要点。如果您希望将某种特定的神经网络类型添加到 Encog，Encog 论坛是最佳反馈场所。Encog 论坛可在此 URL 找到：
http://www.heatonresearch.com/forum/

如果您希望对某一种特定的神经网络类型有更多覆盖，论坛也很有用。论坛帖子和问题在选择 Encog 未来功能方面起着重要作用。论坛还可用于通知我们您在 Encog 中发现的任何错误。

本章将介绍三种额外的神经网络类型。径向基函数网络的工作方式与常规前馈网络类似，只是其隐藏层部分由径向基函数控制。自适应共振理论 (ART1) 可以被训练以识别多个双极输入模式，并表现出可塑性。反传播神经网络是一种混合神经网络，以受监督和无监督的方式进行训练。我们将从径向基函数网络开始。





## 径向基函数网络

径向基函数网络（RBF）是一种特殊的前馈网络。它们使用径向基函数。我们在第 9 章“非监督训练方法”中见过径向基函数。在本章中，我们将看到基于径向基函数的特殊层如何用于创建径向基函数神经网络。

RBF 网络包含一种基于多个径向基函数（通常是高斯函数）的复合激活函数。这使得径向基函数对于函数逼近和预测神经网络非常有用。在本节中，我们将看到如何在 Encog 中构建和使用 RBF 网络。

## 构建 RBF 神经网络

RBF 网络具有非常特定的结构，如下图 14.1 所示。

### 图 14.1：Encog Workbench 中的 RBF 网络

![](img/ca527e33755705ea7936d7eb25387bb5_409_0.png)

如您所见，RBF 网络有三层。输入层和输出层都是线性的。中间层是 Encog 提供的一种特殊 RBF 基础层。该层类类型称为 **RadialBasisFunctionLayer**。

Encog 提供了一种特殊模式来创建此类神经网络。**RadialBasisPattern** 可用于创建 RBF。以下代码展示了如何使用径向基函数模式。

```
RadialBasisPattern pattern = new RadialBasisPattern();
pattern.InputNeurons = [Input Neurons];
pattern.HiddenLayer = [Hidden Neurons];
pattern.OutputNeurons = [Output Neurons];
BasicNetwork network = pattern.Generate();
```

这与我们迄今所见的前馈神经网络类型非常相似。输入层和输出层的使用方式与任何前馈网络中的相同。不同之处在于隐藏层的处理方式。我们将在下一节中探讨这一点。

### RBF 的使用方式

RBF 网络的隐藏层使用一个或多个高斯函数。然而，这并非我们第一次看到高斯函数。方程 14.1 展示了高斯函数。

### 方程 14.1：高斯方程

$f(x) = ae^{-\frac{(x-b)^2}{2c^2}}$

在这个方程中，常数 **a** 表示曲线的峰值，**b** 是曲线的位置，**c** 是曲线的宽度。如果我们将峰值和宽度设为 1，位置设为 0，则得到方程 14.2，这是一个非常简单的高斯函数。

### 方程 14.2：简单高斯方程

$f(x) = e^{-\frac{x^2}{4}}$

可以对方程 14.2 进行绘图。该方程的图形如图 14.2 所示。

### 图 14.2：简单高斯函数图

![](img/ca527e33755705ea7936d7eb25387bb5_411_0.png)

如您所见，这会创建一条钟形曲线。该曲线在第 9 章“非监督训练方法”中用于定义神经元邻域。RBF 神经网络使用多个相加的高斯函数。将高斯函数相加可以创建更复杂的形状。这会创建一个复合高斯函数。方程 14.3 展示了两个相加的高斯函数以形成复合方程。

### 方程 14.3：复合高斯函数

```
f(x) = \left(1e^{-\frac{(x+2)^2}{2(-1)^2}}\right) + \left(2e^{-\frac{(x-2)^2}{2(-1)^2}}\right)
```

在查看此复合高斯函数的图形之前，我们应该先检查构成复合函数的两个子句的图形。图 14.3 展示了复合高斯函数中的第一个子句。

### 图 14.3：第一个高斯子句图

![](img/ca527e33755705ea7936d7eb25387bb5_412_0.png)

请注意，这是一个典型的高斯曲线，具有偏移的中心。图 14.4 展示了第二个子句的图形。

### 图 14.4：第二个高斯子句图

![](img/ca527e33755705ea7936d7eb25387bb5_412_1.png)

这个高斯方程具有更高的峰值，并且也有偏移。当两个子句相加时，我们看到图 14.5，即方程 14.3 的图形。

### 图 14.5：复合高斯方程图

![](img/ca527e33755705ea7936d7eb25387bb5_413_0.png)

请注意，曲线的形状同时呈现出高斯复合函数两个子句的特征。这就是高斯函数可用于逼近其他函数的方式。通过将许多这样的子句串联在一起，可以创建复杂的图形。

RBF 的隐藏层由多个相加的 RBF 函数组成。隐藏神经元的数量即为所使用的 RBF 函数数量。这种复杂的激活函数使 RBF 神经网络能够识别常规前馈神经网络可能无法识别的某些模式。在下一节中，我们将探讨一个简单的 RBF 神经网络。

### 简单 RBF 网络

本节将看到的 RBF 示例仅学习 XOR 模式。RBF 网络能够完成许多其他任务；然而，一个简单的 XOR 网络将演示如何在 Encog 中使用此类网络。此示例可见于清单 14.1。

### 清单 14.1：XOR 径向基函数

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Util.Logging;
using Encog.Neural.Networks.Layers;
using Encog.Neural.Networks;
using Encog.Neural.NeuralData;
using Encog.Neural.Data.Basic;
using Encog.Neural.Networks.Training.Propagation.Resilient;
using Encog.Neural.Activation;
using Encog.Neural.Networks.Synapse;
using Encog.Neural.Networks.Training;
using Encog.Neural.Data;
using ConsoleExamples.Examples;
using Encog.Neural.Networks.Pattern;

namespace Encog.Examples.XOR.Radial
{
    public class XorRadial : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(XorRadial),
                    "xor-radial",
                    "XOR Operator with a RBF Network",
                    "Use a RBF network to learn the XOR operator.");
                return info;
            }
        }

        /// <summary>
        /// Input for the XOR function.
        /// </summary>
        public static double[][] XOR_INPUT = {
            new double[2] { 0.0, 0.0 },
            new double[2] { 1.0, 0.0 },
            new double[2] { 0.0, 1.0 },
            new double[2] { 1.0, 1.0 } };

        /// <summary>
        /// Ideal output for the XOR function.
        /// </summary>
        public static double[][] XOR_IDEAL = {
            new double[] { 0.0 },
            new double[] { 1.0 },
            new double[] { 1.0 },
            new double[] { 0.0 } };

        /// <summary>
        /// Program entry point.
        /// </summary>
        /// <param name="args">Not used.</param>
        public void Execute(IExampleInterface app)
        {
            Logging.StopConsoleLogging();

            RadialBasisPattern pattern =
                new RadialBasisPattern();
            pattern.InputNeurons = 2;
            pattern.AddHiddenLayer(4);
            pattern.OutputNeurons = 1;
            BasicNetwork network = pattern.Generate();
            RadialBasisFunctionLayer rbfLayer =
                (RadialBasisFunctionLayer)network.GetLayer(
                RadialBasisPattern.RBF_LAYER);
            network.Reset();
            rbfLayer.RandomizeGaussianCentersAndWidths(0, 1);

            INeuralDataSet trainingSet =
                new BasicNeuralDataSet(XOR_INPUT, XOR_IDEAL);

            // train the neural network
            ITrain train =
                new ResilientPropagation(network, trainingSet);

            int epoch = 1;

            do
            {
                train.Iteration();
                Console.WriteLine("Epoch #" + epoch
                    + " Error:" + train.Error);
                epoch++;
            } while (train.Error > 0.01);

            // test the neural network
            Console.WriteLine("Neural Network Results:");
            foreach (INeuralDataPair pair in trainingSet)
            {
                INeuralData output = network.Compute(pair.Input);
                Console.WriteLine(pair.Input[0] + ","
                    + pair.Input[1]
                    + ", actual=" + output[0] + ",ideal="
                    + pair.Ideal[0]);
            }
        }
    }
}
```

此程序与我们查看过的其他 XOR 示例非常相似，只是它以 RBF 模式开始。以下代码行为 XOR 运算符创建了一个 RBF 网络。

```
RadialBasisPattern pattern = new RadialBasisPattern();
pattern.InputNeurons = 2;
pattern.AddHiddenLayer(4);
pattern.OutputNeurons = 1;
BasicNetwork network = pattern.Generate();
```

上述代码为 XOR 运算符创建了典型的前馈网络，包含两个输入神经元和一个输出神经元。此外，还使用了一个包含四个 RBF 神经元的隐藏层。

对于 RBF 网络，您需要为隐藏层中的每个 RBF 指定位置、峰值和宽度。为此，您需要访问隐藏 RBF 层。以下代码获取此层。

```
RadialBasisFunctionLayer rbfLayer =
(RadialBasisFunctionLayer)network.GetLayer(
    RadialBasisPattern.RBF_LAYER);
```

Encog 有两种方式可以设置这些参数。您可以自行指定，也可以将其设置为随机值。如果您想自行设置，可以使用以下代码。

```
rbfLayer.SetRadialBasisFunction(0,
    new GaussianFunction(0.0, 1, 0.5));
```





```
rbfLayer.SetRadialBasisFunction(1,
new GaussianFunction(0.25,1,0.5));
rbfLayer.SetRadialBasisFunction(2,
new GaussianFunction(0.5,1,0.5));
rbfLayer.SetRadialBasisFunction(3,
new GaussianFunction(1,0,1,0.5));
```

上述代码使用指定值定义了每个 RBF 函数。第一个参数是 RBF 函数的位置。第二个参数是峰值，第三个参数是宽度。这样您就可以定义 RBF。更高级的 RBF 算法实际上可以自动优化 RBF 的位置。Encog 对 RBF 神经网络的支持目前尚不支持此功能，但此功能可能会在未来添加。

要将 RBF 设置为随机值，使用以下代码。示例的实际实现方式如下。

```
rbfLayer.RandomizeGaussianCentersAndWidths(0, 1);
```

上述行将在上面指定的最小值和最大值之间随机化宽度、中心和峰值。

接下来，我们为 XOR 运算符创建一个训练集。

```
INeuralDataSet trainingSet = new BasicNeuralDataSet(XOR_INPUT,
XOR_IDEAL);
```

**EncogUtility** 类用于训练神经网络。**TrainToError** 方法训练神经网络，直到达到指定的误差。这将训练网络，直到误差低于 1%。

```
EncogUtility.TrainToError(network, trainingSet, 0.01);
```

网络训练完成后，会对其进行评估。**Evaluate** 方法用于执行此操作。此方法显示每个训练元素及其神经网络输出。这让您可以查看网络作为 XOR 运算符的训练效果。

```
Console.WriteLine("Neural Network Results:");
EncogUtility.Evaluate(network, trainingSet);
```

关于 RBF 神经网络可以写整章内容。此示例展示了如何使用 RBF 神经网络的基础知识。

## 自适应共振理论

自适应共振理论（ART）是由 Stephen Grossberg 和 Gail Carpenter 开发的一种神经网络。ART 神经网络有多个版本，分别编号为 ART-1、ART-2 和 ART-3。ART 神经网络使用受监督或无监督学习算法进行训练，具体取决于所使用的 ART 版本。ART 神经网络用于模式识别和预测。

本节将重点介绍使用无监督训练的 ART1。我们将查看的 ART1 示例将类似于第 9 章中看到的自组织映射（SOM）。ART 神经网络将接受双极或二进制模式，然后对其进行分组。

ART 网络是一个简单的两层神经网络。该网络如图 14.6 所示。

### 图 14.6：自适应共振理论 1（ART1）网络

![](img/ca527e33755705ea7936d7eb25387bb5_418_0.png)

如您所见，有一个输入层和一个输出层。将模式呈现给输入层，获胜的输出神经元确定模式被分配到的组。此示例可见于清单 14.2。

### 清单 14.2：自适应共振理论

```
using System;
```

```
using System.Collections.Generic;
using System.Linq;
using System.Text;
using ConsoleExamples.Examples;
using Encog.Neural.Networks.Pattern;
using Encog.Neural.Networks;
using Encog.Neural.Networks.Logic;
using Encog.Neural.NeuralData.Bipolar;

namespace Encog.Examples.Art.ART1
{
    public class ClassifyART1 : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(ClassifyART1),
                    "arti-classify",
                    "Classify Patterns with ART1",
                    "Uses an ART1 neural network to classify
                    input patterns into groups. The ART1 network learns these groups
                    as it is presented with items to classify.");
                return info;
            }
        }

        public const int INPUT_NEURONS = 5;
        public const int OUTPUT_NEURONS = 10;

        public String[] PATTERN = {
            " O O",
            " O O",
            " O O",
            " O O",
            " O O",
            " O O",
            "OO O",
            "OO O",
            "OO O",
            "OOO ",
            "OOO ",
            "OOO ",
            "O   ",
        };
    }
}
```

```
"OO ",
"OOO ",
"OOOO ",
"OOOOO ",
"OOOOOO ",
" ",
" O ",
" O ",
" O ",
" O ",
" OO ",
" OO ",
" OO ",
" OOO ",
" OOO ",
" OOO ",
" OOOO ",
"OOOOOO ";
```

```
private IExampleInterface app;
private bool[] input;
```

```
public void SetupInput()
{
    this.input = new bool[PATTERN.Length][];
    for (int n = 0; n < PATTERN.Length; n++)
    {
        this.input[n] = new bool[INPUT_NEURONS];
        for (int i = 0; i < INPUT_NEURONS; i++)
            this.input[n][i] = (PATTERN[n][i] == 'O');
    }
}
```

```
public void Execute(IExampleInterface app)
{
    this.app = app;
}
```

该程序主要集中在 **Execute** 方法中。此处显示了 **Execute** 方法。

```
public void Execute(IExampleInterface app)
{
    this.app = app;
}
```

**Execute** 方法首先设置输入。这只是一个简单的例程，它遍历输入字符串并将其转换为双极数。双极数在第 12 章“循环神经网络”中介绍过。基本上，双极数将 **true** 编码为 1，将 **false** 编码为 -1。

```
this.SetupInput();
```

加载输入模式后，将创建 ART 网络。**ART1Pattern** 用于创建 ART1 网络。

```
ART1Pattern pattern = new ART1Pattern();
pattern.InputNeurons = INPUT_NEURONS;
pattern.OutputNeurons = OUTPUT_NEURONS;
BasicNetwork network = pattern.Generate();
```

创建网络后，我们访问 ART1Logic 类。在使用 ART1 网络时，我们将直接处理此类。该模式隐藏了创建网络的复杂性。如果您想查看网络的实际构建方式，请参阅附录 C。

```
ART1Logic logic = (ART1Logic)network.Logic;
```

我们将遍历所有示例模式并将其呈现给网络。在将模式呈现给网络时，它将学习对其进行分组。为此，我们首先遍历每个提供的模式。

```
for (int i = 0; i < PATTERN.Length; i++)
{
```

我们从神经网络获取输入和输出的持有者。输入从模式数组初始化。

```
BipolarNeuralData dataIn = new
BipolarNeuralData(this.input[i]);
BipolarNeuralData dataOut = new
BipolarNeuralData(OUTPUT_NEURONS);
```

调用逻辑类的 Compute 方法可确定模式所在的组。

```
logic.Compute(dataIn, dataOut);
```

如果存在获胜神经元，则模式已成功分组。

```
if (logic.HasWinner)
{
    app.WriteLine(PATTERN[i] + " - " + logic.Winner);
}
else
{
    app.WriteLine(PATTERN[i] + " - new Input and all Classes exhausted");
}
```

如果没有获胜者，则输入模式与现有组不够接近，且没有额外的组可形成。创建更多输出神经元将增加组数并有助于改善这种情况。

此处可以看到此程序的输出。





| 模式 | 组 |
|---------|-------|
| O | 0 |
| O O | 1 |
| O | 1 |
| O O | 2 |
| O | 2 |
| O O | 2 |
| O | 1 |
| OO | 3 |
| OO | 3 |
| OO | 4 |
| OO | 3 |
| OOOO | 5 |
| OO | 5 |
| OO | 5 |
| OO | 6 |
| OOOO | 7 |
| OOOO | 8 |
| OOOOO | 9 |
| O | 5 |
| O | 3 |
| O | 2 |
| O | 0 |
| O | 1 |
| OO | 4 |
| OO | 9 |
| OO | 7 |
| OO | 8 |
| OO | 6 |
| OOOO | 新输入且所有类别已耗尽 |
| OOOOO | 新输入且所有类别已耗尽 |

上文说明了正在添加到各组的新模式。左侧显示模式，右侧显示组号。某些模式会重复，其他模式足够接近以至于组号会重复。最后，一旦所有组都被用完，就无法再学习新模式了。

这与自组织映射非常相似，因为模式是在没有实际监督的情况下学习的。网络被告知模式是什么，但被留给自己对其进行分组。

然而，SOM与ART网络之间存在一些重要差异。ART网络没有明确的训练阶段。它表现出可塑性。它在使用过程中被塑造和建模。网络在提供并分组第一个模式后立即开始学习。随着更多模式的提供，它继续学习。

此示例介绍了ART1网络。Encog目前仅支持自适应谐振理论的ART1结构。Encog的未来版本可能会扩展此功能。更高级的ART变体可以接受双极以外的输入，并使用更复杂的学习算法。

## 反传播神经网络

迄今为止，本书已将神经网络训练分为两类：受监督或无监督。并非所有网络架构都完全是受监督或无监督的。有时，神经网络既可以是受监督的，也可以是无监督的。反传播神经网络（CPN）就是这样的情况。

图 14.7：反传播神经网络

![](img/ca527e33755705ea7936d7eb25387bb5_424_0.png)

上面的网络与我们之前见过的一些前馈神经网络非常相似。但是，你会注意到有一些额外的标签。和其他神经网络类型一样，它有一个输入层。但是，隐藏层被称为instar层，输出层被称为outstar层。

然而，实际上并没有隐藏层。最好将此网络视为两个神经网络的组合。第一个网络从输入层延伸到instar层。这是一个以无监督方式训练的竞争网络，类似于SOM。还有一个从instar层延伸到outstar层的2层前馈神经网络。这个第二个神经网络采用类似于反向传播的方法进行训练。

我们将查看一个示例，该示例采用小型火箭的图像，并试图确定火箭飞行的角度。

### 清单 14.3：反传播神经网络

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Encog.Neural.Networks;
using Encog.Neural.NeuralData;
using Encog.Neural.Data;
using Encog.Neural.Networks.Pattern;
using Encog.Neural.Networks.Training;
using Encog.Neural.Networks.Training.CPN;
using Encog.Neural.Data.Basic;
using ConsoleExamples.Examples;

namespace Encog.Examples.CPN
{
    public class RocketCPN : IExample
    {
        public static ExampleInfo Info
        {
            get
            {
                ExampleInfo info = new ExampleInfo(
                    typeof(RocketCPN),
                    "cpn",
                    "Counter Propagation Neural Network (CPN)",
                    "CPN neural network that learns to determine at which angle a rocket is traveling.");
                return info;
            }
        }

        public const int WIDTH = 11;
        public const int HEIGHT = 11;

        public String[][] PATTERN1 = { new String[WIDTH] {
            "       ",
            "   O   ",
            "  O O  ",
            " OOOO  ",
            "  OOO  ",
            "  OOO  ",
            " OOOOO ",
            "OOOOOOO",
            "       ",
            "       ",
            "       "
        },
        new String[WIDTH] {
            "       ",
            "       ",
            "       ",
            "     O ",
            "    OO ",
            "   OOO ",
            "  OOOO ",
            " OOOOO ",
            "OOOOOOO",
            "       ",
            "       "
        },
        new String[WIDTH] {
            "       ",
            "       ",
            "   OO  ",
            "  OOOO ",
            " OOOOOO",
            "OOOOOOO",
            " OOOOO ",
            "   OO  ",
            "       ",
            "       "
        } };

        public String[][] PATTERN2 = { new String[WIDTH] {
            " ",
            " ",
            "OOOOO",
            "OOOOO",
            " OOO ",
            "  OO  ",
            "   O   ",
            "    O    ",
            " ",
        },
        new String[WIDTH] {
            " ",
            " ",
            " OOOO ",
            "OOOOOO",
            "OOOOOO",
            " OOOO ",
            "  OO  ",
            "   O   ",
            "    O    ",
            " ",
        },
        new String[WIDTH] {
            " ",
            " ",
            "   OOOOO",
            "  OOOOOO",
            "  OOOOO ",
            "   OOOO ",
            "    OO  ",
            "   OO   ",
            "  O     ",
            " ",
        },
        new String[WIDTH] {
            " ",
            " ",
            "    OO",
            "   OOO",
            "  OOOOOO",
            " OOOOOOOO",
            " ",
        },
        new String[WIDTH] {
            "       OOOOO",
            "        OO",
        },
        new String[WIDTH] {
            "       O",
            "      OOO",
            "     OOOO",
            "    OOOOO",
            "   OOOOOO",
            "  OOOOOOO",
        } };
        new String[WIDTH] {
            "       O",
            "      O O",
            "     O   O",
            "    O     O",
            "   O       O",
            "  O         O",
        },
        new String[WIDTH] {
            "",
            "",
            "",
            "",
            "",
            " o ",
            " ooo ",
            " ooo ",
            " ooo ",
            " ooooo ",
            "",
            "",
            "",
        },
        new String[WIDTH] {
            "",
            "",
            "",
            "",
            "",
            " o ",
            "",
            " o ",
            "",
            " ooo ",
            "",
            "",
            "",
        },
        new String[WIDTH] {
            "",
            "",
            " o ",
            "",
            " o ",
            "",
            " ooo ",
            "",
            " ooo ",
            "",
            " ooo " O",
            "",
            " ooooo ",
            "",
            " ooooo ",
            "",
            " O ",
            "",
        },
        new String[WIDTH] {
            "",
            "",
            "",
            "",
            "",
            " O ",
            "",
            " o ",
            "",
            " ooo ",
            "",
        },
        " 000 ",
        " 000 ",
        "00000",
        "00000",
        " 000 ",
        },
        new String[WIDTH] {
            "   o",
            "  000",
            " 00000",
            "0000000",
            "0000000",
            " 00000",
        },
        new String[WIDTH] {
            "   o",
            "  000",
            " 00000",
            "0000000",
            "0000000",
            " 00000",
            "0000000"
        } };
        ```

        public const double HI = 1;
        public const double LO = 0;

        private double[][] input1;
        private double[][] input2;
        private double[][] ideal1;

        private int inputNeurons;
        private int instarNeurons;
        private int outstarNeurons;

        private IExampleInterface app;

        public void PrepareInput()
        {
            int n, i, j;

            this.inputNeurons = WIDTH * HEIGHT;
            this.instarNeurons = PATTERN1.Length;
            this.outstarNeurons = 2;

            this.input1 = new double[PATTERN1.Length][];
            this.input2 = new double[PATTERN2.Length][];
            this.ideal = new double[PATTERN1.Length][];

            for (n = 0; n < PATTERN1.Length; n++)
            {
                input1[n] = new double[this.inputNeurons];
                input2[n] = new double[this.inputNeurons];
                ideal[n] = new double[this.instarNeurons];
                for (i = 0; i < HEIGHT; i++)
                {
                    for (j = 0; j < WIDTH; j++)
                    {
                        input1[n][i * WIDTH + j] =
                        (PATTERN1[n][i][j] == 'O') ? HI : LO;
                        input2[n][i * WIDTH + j] =
                        (PATTERN2[n][i][j] == 'O') ? HI : LO;
                    }
                }
            }
            NormalizeInput();
            for (n = 0; n < PATTERN1.Length; n++)
            {
                this.ideal[n][0] = Math.Sin(n * 0.25 * Math.PI);
                this.ideal[n][1] = Math.Cos(n * 0.25 * Math.PI);
            }
        }

        public double Sqr(double x)
        {
            return x * x;
        }

        void NormalizeInput()
        {
            int n, i;
            double length1, length2;

            for (n = 0; n < PATTERN1.Length; n++)
            {
                length1 = 0;
                length2 = 0;
                for (i = 0; i < this.inputNeurons; i++)
                {
                    length1 += Sqr(this.input1[n][i]);
                    length2 += Sqr(this.input2[n][i]);
                }
                length1 = Math.Sqrt(length1);
                length2 = Math.Sqrt(length2);

                for (i = 0; i < this.inputNeurons; i++)
                {
                    input1[n][i] /= length1;
                    input2[n][i] /= length2;
                }
            }
        }

        public BasicNetwork CreateNetwork()
        {
            CPNPattern pattern = new CPNPattern();
            pattern.InputNeurons = this.inputNeurons;
            pattern.InstarCount = this.instarNeurons;
            pattern.OutstarCount = this.outstarNeurons;

            BasicNetwork network = pattern.Generate();
            network.Reset();

            return network;
        }

        public void TrainInstar(BasicNetwork network,
            INeuralDataSet training)
        {
            int epoch = 1;

            ITrain train = new TrainInstar(network,
                training, 0.1);
            for (int i = 0; i < 1000; i++)
            {



train.Iteration();
app.WriteLine("Training instar, Epoch #"
+ epoch);
epoch++;
}
```

```
public void TrainOutstar(BasicNetwork network,
INeuralDataSet training)
{
int epoch = 1;

ITrain train = new TrainOutstar(network,
training, 0.1);
for (int i = 0; i < 1000; i++)
{
train.Iteration();
app.WriteLine("Training outstar, Epoch #"
+ epoch);
epoch++;
}
}
```

```
public INeuralDataSet GenerateTraining(double[][] input,
double[][] ideal)
{
INeuralDataSet result = new BasicNeuralDataSet(
input, ideal);
return result;
}
```

```
public double DetermineAngle(INeuralData angle)
{
double result;

result = (Math.Atan2(angle[0], angle[1]) / Math.PI) * 180;
if (result < 0)
result += 360;

return result;
}
```

```
public void Test(BasicNetwork network, String[][]
pattern, double[][] input)
{
```

```
for (int i = 0; i < pattern.Length; i++)
{
    INeuralData inputData =
        new BasicNeuralData(input[i]);
    INeuralData outputData =
        network.Compute(inputData);
    double angle = DetermineAngle(outputData);

    // display image
    for (int j = 0; j < HEIGHT; j++)
    {
        if (j == HEIGHT - 1)
            app.WriteLine("" + pattern[i][j]
                + " -> " + ("" + angle) + " deg");
        else
            app.WriteLine("" + pattern[i][j] + " ");
    }
    Console.WriteLine();
}
}
```

```
public void Execute(IExampleInterface app)
{
    this.app = app;
    PrepareInput();
    NormalizeInput();
    BasicNetwork network = CreateNetwork();
    INeuralDataSet training =
        GenerateTraining(this.input1, this.ideal1);
    TrainInstar(network, training);
    TrainOutstar(network, training);
    Test(network, PATTERN1, this.input1);
}
}
```

我们将查看此网络的各个部分及其训练方式。我们将从创建CPN网络开始。

## 创建CPN网络

示例在**CreateNetwork**方法中创建CPN网络。此方法如下所示。

```
public BasicNetwork CreateNetwork()
{

```

使用模式来实际构建CPN网络。**CPNPattern**可用于此。这里我们传达输入、instar和outstar层的大小。

```
CPNPattern pattern = new CPNPattern();
pattern.InputNeurons = this.inputNeurons;
pattern.InstarCount = this.instarNeurons;
pattern.OutstarCount = this.outstarNeurons;

```

然后生成网络并将其重置为随机值。

```
BasicNetwork network = pattern.Generate();
network.Reset();
return network;
}

```

网络创建完成后将其返回。模式隐藏了创建网络的复杂性。如果您想查看网络的实际构建方式，请参阅附录C。

我们现在将看到此神经网络是如何训练的。由于这是一种混合神经网络，训练必须分两步进行。首先，训练instar层。这是无监督训练。一旦网络的竞争部分训练完成，神经网络的outstar部分将以受监督的方式进行训练。我们将查看训练的两个阶段，从instar训练开始。

## Instar训练

Instar训练本质上是自组织映射（SOM）所用训练的简化版本。然而，它的简化之处在于没有邻域概念。此训练在**TrainInstar**方法内进行。此方法如下所示。

```
public void TrainInstar(BasicNetwork network,
INeuralDataSet training)
{

```

要执行Instar训练，我们使用TrainInstar类。

```
int epoch = 1;
ITrain train = new TrainInstar(network, training, 0.1);
for (int i = 0; i < 1000; i++)
{
train.Iteration();
app.WriteLine("Training instar, Epoch #" + epoch);
epoch++;
}
```

训练导致获胜神经元巩固其胜利。这鼓励输出神经元创建的数量出现分化，并帮助网络更好地对输入数据进行分组。我们将训练限制为20次迭代。没有报告错误，因此只需选择您希望训练网络多长时间即可。

## Outstar训练

Outstar训练本质上是反向传播的简化版本。然而，它更简单，因为没有要处理的隐藏层。Outstar训练在TrainOutstar方法中进行。此方法如下所示。

```
public void TrainOutstar(BasicNetwork network, INeuralDataSet training)
{

```

Outstar训练在TrainOutstar类内进行。这里我们指定1%的学习率并提供训练数据。

```
int epoch = 1;
ITrain train = new TrainOutstar(network, training, 0.1);
```

与Instar训练一样，我们循环20次迭代。我们显示一个错误，该错误基于神经网络的实际输出与理想输出之间的差距。

```
for (int i = 0; i < 1000; i++)
{
    train.Iteration();
    app.WriteLine("Training outstar, Epoch #" + epoch);
    epoch++;
}
```

Outstar训练完成后，网络即可使用。

## 使用CPN网络

此神经网络的输入将是一张小火箭图像。神经网络的输出将是火箭指向的角度。此程序的一个重要部分是将神经网络的输出转换为角度。这是由**DetermineAngle**方法完成的。该方法接受神经网络输出并返回一个角度。此方法如下所示。

```
public double DetermineAngle(INeuralData angle)
{

```

神经网络的输出确定了火箭被认为行驶的角度。有两个输出神经元。它们被馈送到“两参数”反正切函数（ATAN2）。**Atan2**函数基本上将由两个参数指定的点转换为角度。该角度以弧度为单位，在返回前转换为角度。

```
result = (Math.Atan2(angle[0], angle[1]) / Math.PI) * 180;
if (result < 0)
    result += 360;
return result;
```

此方法由**Test**方法使用，该方法实际测试神经网络。此方法如下所示。

```
public void Test(BasicNetwork network, String[][] pattern,
double[][] input)
{

```

我们现在将遍历所有模式。

```
for (int i = 0; i < pattern.Length; i++)
{
}
```

我们为神经网络准备输入，然后计算输出。

```
INeuralData inputData = new BasicNeuralData(input[i]);
INeuralData outputData = network.Compute(inputData);
```

从输出中确定角度。

```
double angle = DetermineAngle(outputData);
```

我们现在遍历输入模式的行和列以显示它。我们还在模式的最后一行显示神经网络的角度输出。

```
for (int j = 0; j < HEIGHT; j++)
{
if (j == HEIGHT - 1)
app.WriteLine("[" + pattern[i][j] + "] -> " + ((int)angle)
+ " deg");
else
app.WriteLine("[" + pattern[i][j] + "]");
}
Console.WriteLine();
```

程序完成所有火箭及其网络猜测的角度旋转后，将显示结果。

## 运行CPN示例

当您执行此程序时，将首先看到Instar训练，然后是Outstar训练。

```
Training instar, Epoch #1, Error: 0.0
Training instar, Epoch #2, Error: 0.0
Training instar, Epoch #3, Error: 0.0
...
Training instar, Epoch #19, Error: 0.0
Training instar, Epoch #20, Error: 0.0
Training outstar, Epoch #1, error=0.6603311211122305
```

Outstar训练，Epoch #19，error=0.6603311211122305
Outstar训练，Epoch #20，error=0.6603311211122305

```
|                               |
|       O                       |
|       O                       |
|      OOO                      |
|      OOO                      |
|      OOO                      |
|     OOOOO                     |
|     OOOOO                     |
|    OOOOOO                     |
|                               |
] -> 0 deg
```

```
|                               |
|       O                       |
|        O                      |
|       OOO                     |
|       OOO                     |
|       OOO                     |
|      OOOO                     |
|     OOOOO                     |
|    OOOOOO                     |
|   OOOOOOO                     |
|                               |
] -> 45 deg
```

```
|                               |
|       OO                      |
|      OOOOOO                   |
|     OOOOOOOO                  |
|     OOOOOO                    |
|      OOOO                     |
|       OO                      |
|                               |
] -> 90 deg
```

...

```
|                               |
|                               |
|       OO                      |
|     OOOOOO                    |
|                               |
```





```
[ [ ooooooo ]
[   oooooo ]
[     oo   ]
[          ]
[          ] ] -> 270 deg
```

```
[ [        ]
[   o      ]
[   ooo    ]
[   ooo    ]
[   ooo    ]
[   oooooo ]
[   oooooo ]
[          ] ] -> 315 deg
```

Once the training is complete, the patterns are presented.

## Where to Go from Here

After reading this book, you should have a good idea of how to make use of Encog. This book was kept very general, as it attempted to cover a broad range of topics applicable to Encog. We are also creating more specialized material for Encog. These can be found at the following URL.

http://www.heatonresearch.com/

We hope to produce several focused e-books on specific areas of Encog programming, such as more advanced market prediction and pattern recognition.

Encog is an open source project that has received contributions from several programmers. If you are interested in contributing code to the Encog project, please contact us at the above URL.

## Summary

Most of this book has been about feedforward, recurrent, and self-organizing map neural networks. In this chapter you learned about some of the other network types supported by Encog. Though these network types are used much less frequently than the other types in this book, they do have their uses. In this chapter we saw the Radial Basis Function network, the Adaptive Resonance Theory network and the Counter-Propagation network.

The Radial Basis Function (RBF) network is a network with a hidden layer based on radial basis functions. Radial basis functions can be used to approximate other complex functions. This gives the RBF hidden layer a much more advanced activation function than traditional, feedforward neural networks.

The Adaptive Resonance Theory (ART) network learns to group patterns as they are presented to it. This network trains as it accepts patterns to classify. The output neurons represent the groups that the input neurons are classified into.

The Counter-Propagation Network (CPN) is a hybrid network that makes use of both supervised and unsupervised training. This network contains instar and outstar layers. The instar layer is trained in an unsupervised way; the outstar uses supervised training.

This concludes this book on Encog programming. Encog is an ever-evolving project. For more information on current Encog projects and additional articles about Encog, visit the following URL:

http://www.encog.org/

Encog is very much shaped by input from its users. We would love to hear about how you are using Encog and what new features may be beneficial as well. No software product, or book, is perfect. Bug reports are also very helpful as well. There is a forum at the above URL that can be used for the discussion of this book and Encog.

## Terms

- Adaptive Resonance Theory
- Counter-Propagation Neural Network
- Instar Training
- Outstar Training
- Plasticity
- Radial Basis Function
- Radial Basis Function Network

## Questions for Review

- 1. How is an ART network similar to a SOM network? How do they differ?
- 2. Describe what happens during instar training.
- 3. What must be true of the input provided to an ART1 network?
- 4. Describe what happens during outstar training.
- 5. When is the ART network actually trained?
- 6. How does an ART network exhibit plasticity?
- 7. How is a RBF network different than traditional feedforward neural networks?
- 8. How do you train a RBF network in Encog?
- 9. What determines the number of groups an ART network can recognize?
- 10. Is Encog open source? Can anyone contribute to Encog?

# Appendix A: Installing and Using Encog

- Downloading Encog
- Running Examples
- Running the Workbench

This chapter shows how to install and use Encog. This consists of downloading Encog from the Encog Web site, installing and then running the examples. You will also be shown how to run the Encog Workbench. Encog makes use of .Net. This chapter assumes that you have already downloaded and installed the .Net runtime, as well as Visual Studio, or some other C# IDE.

Encog currently requires .Net Runtime 3.5 or higher. It is assumed that you are using Visual Studio 2008 or higher. Though Encog will likely work with other C# IDEs, such as SharpDevelop, this guide assumes you are using Visual Studio 2008. You can download a free copy of Visual Studio, if you meet certain requirements, from the following URL.

http://www.microsoft.com/express

We will begin with installing Encog.

## Installing Encog

You can always download the latest version of Encog from the following URL:

http://www.encog.org

On this page, you will find a link to download the latest version of Encog and find the following files at the Encog download site:

- The Encog Core
- The Encog Examples
- The Encog Workbench
- The Encog Workbench Source Code

For this book, you will need to download the first three files (Encog Core, and Encog Examples and Encog Workbench). Make sure you select the .Net/C# version of Encog, as there is also a Java version of Encog.

There will be several versions of the workbench available. You can download the workbench as a Windows executable, a universal script file, or a Macintosh application. Choose the flavor of the workbench that is most suited to your computer. You do not need the workbench source code to use this book.

## Compiling the Encog Core

Unless you would like to modify Encog itself, it is unlikely that you would need to compile the Encog core. Compiling the Encog core will recompile and rebuild the Encog core DLL file. It is very easy to recompile the Encog core using Visual Studio. Look inside of the Encog core archive and you will find a Microsoft Solution (.sln) file named encog-core-cs.sln. Open this file and you will see Encog in Visual Studio, as seen in Figure A.1.

### Figure A.1: Encog Core in Visual Studio

![](img/ca527e33755705ea7936d7eb25387bb5_445_0.png)

To recompile the Encog DLL, simply choose “Build” and then “Rebuild Solution”, as you would rebuild any project. Once the project has been rebuilt, you will find the new Encog core DLL file in the bin\release directory of your project.

## Compiling and Executing Encog Examples

The Encog examples are packaged as one Microsoft Solution (.sln) file with one Microsoft Visual Studio Project (.csproj) file for each of the examples. You can execute these individual projects to run each example.

Most of the Encog examples are “console mode”. This allows you to see how to create neural networks without a great deal of “GUI overhead”. To run a console example you must execute the ConsoleExamples provided in the examples project. If you execute it with no arguments, you will see the following output.

```
Must specify the example to run as the first argument
The following commands are available:
adalinedigits
tsp-anneal
arti-classify
bam
benchmark
tsp-boltzmann
cpn
xor-elman
tsp-genetic
hopfield-simple
hopfield-associate
xor-jordan
market
multibench
xor-anneal
xor-backprop
xor-gaussian
xor-genetic
xor-manhattan
xor-radial
xor-rprop
xor-scg
xor-thresholdless
forest
lunar
image
persist-encog
persist-serial
sunspots
```

This gives you the commands you can use to run the individual examples. For example, to run the RPROP example, use the following command.

```
ConsoleExamples -pause xor-rprop
```

You can also tell the example to pause the output. This can be very useful when you execute from Visual Studio. Otherwise you will not see the example, because the window closes too fast.

```
ConsoleExamples -pause xor-rprop
```

Appendix B shows the locations of each of these examples.

## Third-Party Libraries Used by Encog

There are only two external DLL files needed for the examples to run. They are contained in a directory named dll. These DLLs are summarized here.

- encog-core.cs.dll
- log4net.dll
- nunit.core.dll
- nunit.core.interfaces.dll
- nunit.uikit.dll

The first DLL is the Encog core. All projects that make use of Encog will use the Encog core. The second DLL is log4net. LOG4NET is a logging package used by many applications. LOG4NET is based on a similar package, named LOG4J that is used by Encog Java. The last three DLLs are used by NUNIT, which provides unit testing for Encog.

## Running an Example from the Command Line

Any of the Encog examples can be run from the command line. Simply navigate to the directory that contains the example's EXE file. Once inside of that directory execute the example as you would any application by typing its name and pressing the enter key.





## 在 Visual Studio 中运行 Encog 示例

示例也可以从 IDE（例如 Visual Studio）中运行。示例均为包含在单个解决方案文件中的独立项目。在示例存档中，您将找到名为 EncogExamplesCS.sln 的示例解决方案文件。打开此文件后，您将看到所有 Encog 示例项目的单独项目文件夹。选择要运行的项目，右键单击其文件夹。从右键弹出菜单中选择“设置为启动项目”。这将使该项目的名称以 **粗体** 显示。

现在您已选择项目并将其设为启动项目，即可运行示例了。单击工具栏上的“绿色箭头”，如同在 Visual Studio 下运行应用程序一样运行示例。

# 附录 B：示例位置

Encog 自带大量示例。本书不维护自己的示例集，而是引用 Encog 下载中已包含的示例。您可以从以下 URL 下载所有 Encog 示例：

http://www.encog.org

本附录提供了一个快速参考，列出了包含各章示例的包。

## 第 1 章示例

第 1 章仅包含一个示例：使用 RPROP 进行训练。

```
Training with RPROP
ConsoleExamples xor-rprop
namespace Encog.Examples.XOR.Resilient
```

## 第 2 章示例

第 2 章提供两个示例。第一个示例与第 1 章的代码相同，但对第 1 章中的示例描述进行了扩展。

```
Simple Feedforward Neural Network
ConsoleExamples xor-rprop
namespace Encog.Examples.XOR.Resilient
```

```
Hopfield Neural Network
ConsoleExamples hopfield-associate
namespace Encog.Examples.Hopfield.Associate
```

## 第 3 章示例

第 3 章侧重于激活函数，未提供完整程序作为示例。

## 第 4 章示例

第 4 章侧重于 Encog Workbench，未提供代码示例。

## 第 5 章示例

第 5 章介绍了传播训练，并展示了四个示例。

### 使用反向传播

```
ConsoleExamples xor-backprop
namespace Encog.Examples.XOR.Backprop
```

### 使用曼哈顿更新规则

```
ConsoleExamples xor-manhattan
namespace Encog.Examples.XOR.Manhattan
```

### 使用弹性反向传播

```
ConsoleExamples xor-rprop
namespace Encog.Examples.XOR.Resilient
```

### 使用多传播

```
ConsoleExamples multibench
namespace Encog.Examples.Benchmark
```

## 第 6 章示例

第 6 章有一个关于森林覆盖率预测的大型示例。

### 森林覆盖率预测

```
ConsoleExamples forest
namespace Encog.Examples.Forest
```

## 第 7 章示例

第 7 章有两个示例，涉及 Encog 的持久性和序列化。

### Encog 持久性示例

```
ConsoleExamples persist-encog
namespace Encog.Examples.Persist
```

### Encog 序列化示例

```
ConsoleExamples persist-serial
namespace Encog.Examples.Persist
```

## 第 8 章示例

第 8 章包含一个模拟月球着陆器的大型示例。

```
Lunar Lander
ConsoleExamples lunar
namespace Encog.Examples.Lunar
```

## 第 9 章示例

第 9 章包含一个示例，演示如何使用自组织映射 (SOM)。

```
Self-Organizing Maps
(WPF Example, not console)
```

## 第 10 章示例

第 10 章包含两个预测神经网络。一个预测太阳黑子，另一个试图预测各种股票的价格。

```
Sun Spot Prediction
ConsoleExamples sunspots
namespace Encog.Examples.Sunspots
```

```
Market Prediction
ConsoleExamples market
namespace Encog.Examples.Market
```

## 第 11 章示例

第 11 章介绍了一个关于如何执行图像识别的大型示例。

- 图像识别
- ConsoleExamples image
- namespace Encog.Examples.Image

## 第 12 章示例

第 12 章介绍了一个 Elman 神经网络示例。

- Elman 神经网络
- ConsoleExamples xor-elman
- namespace Encog.Examples.ElmanNetwork

## 第 13 章示例

第 13 章介绍了一个示例，该示例扩展了第 10 章中的股票市场示例，以使用增量剪枝。

- 市场预测剪枝
- ConsoleExamples xor-jordan
- namespace Encog.Examples.Market

## 第 14 章示例

第 14 章介绍了三个示例，包括 RBF 网络、ART1 网络和反馈传播 (CPN) 网络。

- 径向基函数网络
- ConsoleExamples rbf
- namespace Encog.Examples.XOR.Radial

- 自适应共振理论 (ART1) 网络
- ConsoleExamples art1
- namespace Encog.Examples.Art.ART1

### 反馈传播网络

```
ConsoleExamples cpn
org.encog.examples.neural.cpn
namespace Encog.Examples.CPN
```

# 附录 C：Encog 模式

Encog 为许多常见的神经网络类型提供模式类。在本附录中，我们将查看构建这些类型神经网络所需的代码。我们还将看到在不使用模式的情况下，从头开始创建这些神经网络所需的代码。

Encog 包含许多不同神经网络类型的模式。本书未涵盖所有这些类型。为确保完整性，本附录涵盖了 Encog 中包含的所有模式。对于本书涵盖的模式，包含章节引用。

## Adaline 神经网络

伯纳德·威德罗教授及其研究生泰德·霍夫开发了 ADALINE 神经网络。它是一种非常简单的神经网络，通常用于模式识别。ADALINE 是自适应线性神经元或自适应线性元素的缩写。它被视为单层神经网络。虽然激活函数构成一种原始输出层。加权连接连接到此激活函数。还提供了阈值或偏置。ADALINE 神经网络的输出通常是双极性的。本书未涵盖 Adaline 神经网络。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_456_0.png)

### 从模式创建

```
ADALINEPattern pattern = new ADALINEPattern();
pattern.InputNeurons = inputNeurons;
pattern.OutputNeurons = outputNeurons;
BasicNetwork network = pattern.Generate();
```

### 从头开始创建

```
BasicNetwork network = new BasicNetwork();
ILayer inputLayer = new BasicLayer(new ActivationLinear(), false,
inputNeurons);
ILayer outputLayer = new BasicLayer(new ActivationLinear(), true,
outputNeurons);
network.AddLayer(inputLayer);
network.AddLayer(outputLayer);
network.Structure.FinalizeStructure();
```

## ART1 神经网络

自适应共振理论 (ART) 是由 Stephen Grossberg 和 Gail Carpenter 开发的一种神经网络。ART 神经网络有多个版本，编号为 ART-1、ART-2 和 ART-3。ART 神经网络的训练使用受监督或无监督学习算法，具体取决于所使用的 ART 版本。ART 神经网络用于模式识别和预测。ART1 神经网络在第 14 章中有所介绍。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_457_0.png)

### 从模式创建

```
ART1Pattern pattern = new ART1Pattern();
pattern.InputNeurons = inputNeurons;
pattern.OutputNeurons = outputNeurons;
BasicNetwork network = pattern.Generate();
```

### 从头开始创建

```
BasicNetwork network = new BasicNetwork(new ART1Logic());

ILayer layerF1 = new BasicLayer(new ActivationLinear(), false,
    inputNeurons);
ILayer layerF2 = new BasicLayer(new ActivationLinear(), false,
    outputNeurons);

ISynapse synapseF1toF2 = new WeightedSynapse(layerF1, layerF2);
ISynapse synapseF2toF1 = new WeightedSynapse(layerF2, layerF1);
layerF1.Next.Add(synapseF1toF2);
layerF2.Next.Add(synapseF2toF1);

network.TagLayer(BasicNetwork.TAG_INPUT, layerF1);
network.TagLayer(BasicNetwork.TAG_OUTPUT, layerF2);
network.TagLayer(ART1Pattern.TAG_F1, layerF1);
network.TagLayer(ART1Pattern.TAG_F2, layerF2);

network.SetProperty(ARTLogic.PROPERTY_A1, a1);
network.SetProperty(ARTLogic.PROPERTY_B1, b1);
network.SetProperty(ARTLogic.PROPERTY_C1, c1);
network.SetProperty(ARTLogic.PROPERTY_D1, d1);
network.SetProperty(ARTLogic.PROPERTY_L, 1);
network.SetProperty(ARTLogic.PROPERTY_VIGILANCE, v);

network.Structure.FinalizeStructure();
```

## 双向联想记忆 (BAM)

双向联想记忆 (BAM) 是 Bart Kosko 于 1988 年开发的一种神经网络。BAM 是一种循环神经网络，其工作原理类似，允许将不同长度的模式双向映射到其他模式。这使其几乎可以充当双向哈希映射。在训练期间，BAM 接收模式对。每个模式的两半不必长度相同。但是，所有模式必须具有相同的总体结构。BAM 可以接收失真模式上



两侧都会尝试映射到正确的值。本书未介绍 BAM 神经网络。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_459_0.png)

### 从模式创建

```
BAMPattern pattern = new BAMPattern();
pattern.FNeurons = INPUT_NEURONS;
pattern.F2Neurons = OUTPUT_NEURONS;
BasicNetwork network = pattern.Generate();
```

### 从头开始创建

```
BasicNetwork network = new BasicNetwork(new BAMLogic());
ILayer f1layer = new BasicLayer(new ActivationBiPolar(), false,
f1Neurons);
ILayer f2layer = new BasicLayer(new ActivationBiPolar(), false,
f2Neurons);
ISynapse synapseInputToOutput = new WeightedSynapse(f1layer,
f2layer);
ISynapse synapseOutputToInput = new WeightedSynapse(f2layer,
f1layer);
f1layer.AddSynapse(synapseInputToOutput);
f2layer.AddSynapse(synapseOutputToInput);
network.TagLayer(BAMPattern.TAG_F1, f1layer);
network.TagLayer(BAMPattern.TAG_F2, f2layer);
network.Structure.FinalizeStructure();
```

## 玻尔兹曼机

玻尔兹曼机是由杰弗里·辛顿和特里·塞杰诺夫斯基开发的一种神经网络。它与霍普菲尔德神经网络外观相同，只是其输出具有随机性。存在一个温度值，它会影响神经网络的输出。随着温度降低，随机性也会降低。这称为模拟退火。玻尔兹曼网络通常以无监督模式训练。但是，可以使用有监督训练来改进玻尔兹曼机所识别的内容。玻尔兹曼机在第 12 章中介绍过。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_460_0.png)

### 从模式创建

```
BoltzmannPattern pattern = new BoltzmannPattern();
pattern.InputNeurons = NEURON_COUNT;
BasicNetwork network = pattern.Generate();
```

### 从头开始创建

```
final BasicNetwork result = new BasicNetwork(new BoltzmannLogic());
result.SetProperty(BoltzmannLogic.PROPERTY_ANNEAL_CYCLES, annealCycles);
result.SetProperty(BoltzmannLogic.PROPERTY_RUN_CYCLES, runCycles);
result.SetProperty(BoltzmannLogic.PROPERTY_TEMPERATURE, temperature);
result.AddLayer(layer);
layer.AddNext(layer);
result.Structure.FinalizeStructure();
```

## 反传播神经网络

反传播神经网络（CPN）由罗伯特·赫赫特-尼尔森教授于 1987 年开发。CPN 神经网络是混合神经网络，兼具前馈神经网络和自组织映射（SOM）的特性。CPN 由三层组成：输入层、星入层和星出层。从输入层到星入层的连接是竞争性的，只允许一个神经元获胜。星入层与星出层之间的连接是前馈的。各层分别进行训练，使用星入训练和星出训练。CPN 网络擅长分类。此网络类型在第 14 章中介绍过。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_461_0.png)

### 从模式创建

```
CPNPattern pattern = new CPNPattern();
pattern.setInputNeurons( inputNeurons );
pattern.setInstarCount( instarNeurons );
pattern.setOutstarCount( outstarNeurons );
BasicNetwork network = pattern.Generate();
```

### 从头开始创建

```
ILayer input, instar, outstar;

BasicNetwork network = new BasicNetwork();
network.AddLayer(input = new BasicLayer(new ActivationLinear(),
false,
inputCount));
network.AddLayer(instar = new BasicLayer(new
ActivationCompetitive(),
false,
instarCount));
network.AddLayer(outstar = new BasicLayer(new ActivationLinear(),
false,
outstarCount));
network.Structure.FinalizeStructure();
network.Reset();

network.TagLayer(BasicNetwork.TAG_INPUT, input);
network.TagLayer(BasicNetwork.TAG_OUTPUT, outstar);
network.TagLayer(CPNPattern.TAG_INSTAR, instar);
network.TagLayer(CPNPattern.TAG_OUTSTAR, outstar);
```

## 埃尔曼神经网络

埃尔曼神经网络是由杰弗里·L·埃尔曼于 1990 年开发的一种简单循环神经网络（SRN）。此网络类型由输入层、隐藏层和输出层组成。在这方面，它类似于三层前馈神经网络。但是，它还具有一个上下文层。该上下文层以无权重的方式接收来自隐藏层的输出。埃尔曼网络随后会记住这些值，并在神经网络的下一次运行中输出它们。然后，这些值通过可训练的加权连接发送回隐藏层。埃尔曼神经网络对于预测序列非常有用，因为它们具有有限的短期记忆。埃尔曼神经网络在第 12 章中介绍过。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_462_0.png)

### 从模式创建

```
ElmanPattern pattern = new ElmanPattern();
pattern.ActivationFunction = new ActivationTANH();
pattern.InputNeurons = 1;
pattern.AddHiddenLayer( 2 );
pattern.OutputNeurons = 1;
return pattern.Generate();
```

### 从头开始创建

```
ILayer context = new ContextLayer(hiddenNeurons);
BasicNetwork network = new BasicNetwork();

ILayer input = new BasicLayer(activation, true,
inputNeurons);
network.AddLayer(input);

ILayer hidden = new BasicLayer(activation, true,
hiddenNeurons);
network.AddLayer(hidden);
hidden.AddNext(context, SynapseType.OneToOne);
context.AddNext(hidden);

ILayer output = new BasicLayer(activation, true,
outputNeurons);
network.AddLayer(output);
network.Structure.FinalizeStructure();
```

## 前馈神经网络

前馈神经网络，或称感知机，是沃伦·麦卡洛克和沃尔特·皮茨在 20 世纪 40 年代首次描述的一种神经网络。前馈神经网络及其变体是最广泛使用的神经网络形式。前馈神经网络通常使用反向传播训练技术进行训练，但也有其他更先进的训练技术，例如弹性反向传播。前馈神经网络使用从输入层到零个或多个隐藏层，最后到输出层的加权连接。它适用于多种类型的问题。前馈神经网络在第 1 章中介绍，并在许多其他章节中介绍过。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_464_0.png)

### 从模式创建

```
FeedForwardPattern pattern = new FeedForwardPattern();
pattern.InputNeurons = input;
pattern.OutputNeurons = output;
pattern.ActivationFunction = new ActivationSigmoid();
pattern.AddHiddenLayer(hidden1);
pattern.AddHiddenLayer(hidden2);
BasicNetwork network = pattern.Generate();
```

### 从头开始创建

```
BasicNetwork network = new BasicNetwork();
network.AddLayer(new BasicLayer(2));
network.AddLayer(new BasicLayer(3));
network.AddLayer(new BasicLayer(1));
network.Structure.FinalizeStructure();
```

## 霍普菲尔德神经网络

约翰·霍普菲尔德博士于 1979 年开发了霍普菲尔德神经网络。霍普菲尔德网络是一种单层循环神经网络。霍普菲尔德网络始终维护一个“当前状态”，即神经网络的当前输出。霍普菲尔德神经网络还具有一个能量属性，其计算方式与玻尔兹曼机的温度属性完全相同。霍普菲尔德网络针对多个模式进行训练。霍普菲尔德网络的状态将朝向最接近的模式移动，从而“识别”该模式。随着霍普菲尔德网络朝向其中一个模式移动，能量会降低。霍普菲尔德神经网络在第 12 章中介绍过。

### 网络图

![](img/ca527e33755705ea7936d7eb25387bb5_465_0.png)

### 从模式创建

```
HopfieldPattern pattern = new HopfieldPattern();
pattern.InputNeurons = WIDTH*HEIGHT;
BasicNetwork hopfield = pattern.Generate();
```

### 从头开始创建

```
ILayer layer = new BasicLayer(new ActivationBiPolar(),
false, neuronCount);
BasicNetwork result = new BasicNetwork(
new HopfieldLogic());
result.AddLayer(layer);
layer.AddNext(layer);
result.Structure.FinalizeStructure();
```

## 乔丹神经网络

乔丹神经网络是由迈克尔·I·乔丹于 1986 年开发的一种简单循环网络（SRN）。上下文层保存来自输出层的先前输出，然后将该值回传到隐藏层的输入。随后，隐藏层始终接收来自上一次迭代输出层的输入。乔丹神经网络通常使用遗传算法、模拟退火或某种传播技术进行训练。乔丹神经网络通常用于预测。埃尔曼神经网络在第 12 章中介绍过。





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


产生“后代解”，这些解共享双亲的特征。(8)

- **CSV 文件:** 逗号分隔值文件。这些通常用作 Encog 神经网络的训练输入。(4, 6)

- **导数:** 在微积分中，衡量函数随输入变化而变化程度的指标。反向传播训练使用激活函数的导数来计算误差梯度。(3)

- **直接突触:** Encog 中直接连接两层神经元的突触。这种层类型通常用于径向基函数神经网络。(2)

- **下采样:** 降低图像分辨率和颜色深度的过程。这可以使神经网络更容易识别图像。(11)

- **EG 文件:** 基于 XML 的文件，Encog 使用它来存储神经网络、训练数据和其他对象。(6)

- **Elman 神经网络:** 一种简单的循环神经网络，其中隐藏层的输出被馈送到上下文层，然后再馈回到隐藏层。Elman 神经网络可用于处理时间序列数据。(2, 12)

- **Encog:** 一个专门用于神经网络应用的人工智能框架，支持 Java、.Net 和 Silverlight。(1)

- **Encog 基准测试:** 计算 Encog 在特定机器上性能的一种方法。基准测试以数字表示：数字越低表示机器越快。该基准测试使用多线程训练，并会给多核机器更高的得分。(4)

- **Encog 文件:** 参见 EG 文件。

- **Encog 工作台:** 一个 GUI 应用程序，允许编辑 Encog EG 文件。(1)

- **结束温度:** 模拟退火迭代应结束时的温度。温度定义了在模拟退火循环中权重被随机扰动的程度。(8)

- **时代:** 参见迭代。

- **等边归一化:** 一种将名义数据归一化以供神经网络使用的方法。通常比竞争的 1-of-n 归一化提供更好的结果。(6)

- **平衡点:** 热神经网络进一步迭代不再产生有意义变化的点。(12)

- **错误率:** 神经网络输出与预期输出不同的程度。(1, 5)

- **欧几里得距离:** 数据集中各个差异的平方和的平方根。欧几里得距离常用于确定哪个向量与比较向量最相似。(6)

- **评估:** 在未包含在原始训练集中的数据上对训练好的神经网络进行评估的过程。(6)

- **前馈神经网络:** 连接仅向前流动的多层神经网络。(1)

- **字段组:** 一组相互依赖以计算输出值的归一化输出字段。(6)

- **前向传递:** 传播训练中的两个传递之一，用于为训练元素计算神经网络的输出。(5)

- **未来窗口:** 时间神经网络试图预测的数据。(10)

- **高斯激活函数:** 基于高斯函数的激活函数。(3)

- **高斯邻域函数:** 用于自组织映射的基于高斯函数的邻域函数。(9)

- **遗传算法:** 一种人工智能算法，通过模拟自然选择的生物过程来推导解。(8)

- **梯度误差:** 为神经网络中各个连接计算的一个值，可提供有关应如何更改权重以降低神经网络误差的洞察。(5)

- **贪婪训练:** 一种训练策略，其中不降低神经网络错误率的迭代会被丢弃。(12)

- **隐藏层:** 神经网络中位于输入层和输出层之间的层。它们用于协助神经网络进行模式识别。(1)

- **Hopfield 神经网络:** 包含单个自连接层的热神经网络。(2, 12)

- **混合训练:** 使用多个训练算法训练神经网络。(12)

- **双曲正切激活函数:** 使用双曲正切函数的激活函数。该激活函数可以返回正数和负数。(2)

- **理想输出:** 神经网络的预期输出。(5)

- **增量剪枝:** 一种通过增加隐藏层并测试每个潜在配置来自动确定高效隐藏神经元数量的方法。(13)

- **输入字段:** Encog 接受原始未归一化数据的归一化字段。提供了可接受来自多个不同来源输入的输入字段。(6)

- **输入层:** 神经网络中接受输入的层。(1)

- **Instar 训练:** 用于反向传播神经网络的无监督训练技术。(14)

- **强度下采样:** 一种丢弃颜色信息、仅使用颜色强度（或亮度）的下采样技术。(11)

- **迭代:** 训练的基本单位，每次迭代都以某种方式试图改进神经网络。(1, 5)

- **Jordan 神经网络:** 一种简单的循环神经网络，其中输出层的输出被馈送到上下文层，然后再馈回到隐藏层。Jordan 神经网络可用于处理时间序列数据。(2, 12)

- **Kohonen 神经网络:** 自组织映射（SOM）的另一种名称。(9)

- **层:** 神经网络中一组相似的神经元。(1)

- **层标签:** Encog 命名层的方式。(2)

- **学习率:** 允许发生的权重矩阵变化的百分比。这使得会压倒神经网络的变化能够缩放到不那么剧烈的值。(5)

- **宽通用公共许可证 (LGPL):** Encog 所采用的许可证。(1)

- **线性激活函数:** 基于简单线性函数的激活函数。(3)

- **对数激活函数:** 基于对数的激活函数。(3)

- **长期记忆:** 神经网络的权重和阈值。(1)

- **月球着陆器游戏:** 一款经典计算机游戏，用户点火推进器以尽可能平稳着陆，且不耗尽燃料。(8)

- **曼哈顿更新规则:** 一种传播训练技术，其中仅使用误差梯度的符号来确定更改连接权重的方向。误差梯度的幅度被丢弃。(5)

- **内存集合:** Encog 持久化方式，其中整个 EG 文件被加载到内存中。(7)

- **动量:** 上一次迭代的权重增量应用于当前迭代的程度。用于反向传播以帮助避免局部最小值。(5)

- **多核:** 能够并发执行多个线程的计算机。软件必须编写为多线程才能充分利用这些机器。(5)

- **乘法归一化:** 一种将向量调整为总和为一的归一化技术。乘法归一化的效果是仅使用输入向量的幅度。若要同时使用符号和幅度，应考虑 z 轴归一化。(6)

- **多线程:** 一种将编程任务划分到多个线程中的编程技术。这使得多核机器能够大大缩短程序执行时间。(5)

- **突变:** 遗传算法中使用的一种技术，其中后代以某种方式被随机更改。(8)

- **邻域函数:** 一种在自组织映射中将训练缩放到最佳匹配单元附近神经元的函数。(9)

- **网络模式:** 常见的神经网络类型，例如自组织映射、Elman 网络或 Jordan 网络。Encog 提供有助于创建这些神经网络类型的类。(2)

- **神经逻辑:** Encog 类，用于指示 Encog 如何计算各种类型神经网络的输出。(2)

- **神经网络:** 对实际生物神经网络的计算机模拟。有时称为人工神经网络 (ANN)；但通常简称为“神经网络”。(1)

- **神经网络属性:** 某些神经网络类型要求 Encog 与神经网络关联的操作参数。(2)

- **名义值:** 集合的一个成员值，例如男性或女性。(6)

- **归一化:** 将数字缩放以使其成为神经网络可接受输入的过程。(6)

- **归一化目标:** Encog 归一化类存储归一化值结果的位置。(6)




- **数值：** 待归一化且作为数字具有意义的数值。例如，高度是数值，但邮政编码不是。(6)

- **一对一突触：** Encog 突触，直接将一层中的每个神经元连接到另一层中对应的神经元。一对一突触通常用于将基本层连接到上下文层。(2, 12)

- **一-of-N 归一化：** 用于对神经网络中的名义数据进行归一化的一种方法。通常效果不如竞争的等边归一化。(6)

- **在线训练：** 权重增量一经计算即立即应用的训练方式。(5)

- **输出字段：** 指定输入字段或输入字段组应如何归一化的归一化字段。(6)

- **输出层：** 神经网络中产生输出的层。(1)

- **输出星训练：** 用于反向传播神经网络的一种受监督训练技术。(14)

- **过去窗口：** 时序神经网络用于基于其进行未来预测的数值。(10)

- **模式：** 输入到神经网络中的数据。(2)

- **持久性：** 将数据以永久形式存储的能力。Encog 使用 Encog EG 文件进行持久化存储。(7)

- **可塑性：** 神经网络在数据输入过程中发生变化的能力。(14)

- **传播训练：** 一组使用误差梯度来提供如何更新神经网络权重以降低误差率的指导的训练技术。传播训练的形式包括反向传播、弹性传播、曼哈顿更新规则等。(5)

- **剪枝：** 尝试优化神经网络中隐藏神经元的数量。(13)

- **径向基激活函数：** 基于径向基函数的激活函数。(2)

- **径向基函数 (RBF)：** 在其峰值处取得最大值并迅速降低的函数。(2, 14)

- **径向基函数层：** 径向基函数网络中使用复合径向基函数作为其激活函数的层。(2)

- **径向基函数网络：** 一种使用径向基函数层的特殊神经网络。(14)

- **循环神经网络：** 具有指向前馈层连接的神经网络。(1)

- **弹性传播 (RPROP)：** 一种为网络中每个连接使用独立增量值的传播训练技术。这是 Encog 提供的最高效的训练算法之一。(1, 5)

- **RGB：** 构成图像的红、绿、蓝值。(11)

- **RGB 下采样：** 一种保留图像颜色值的下采样方法。(11)

- **缩放：** 参见下采样。(11)

- **得分：** 用于对遗传算法和模拟退火提供的解进行排名的数值。(8)

- **隔离器：** 根据提供的标准排除某些元素的 Encog 归一化对象。(6)

- **选择性剪枝：** 选择并移除最弱神经元的剪枝方法。(13)

- **自组织映射 (SOM)：** 用于组织相似输入模式的神经网络结构。(9)

- **自连接层：** 神经网络中与自身相连的层。(2, 12)

- **可序列化：** 可被序列化的类。(7)

- **短期记忆：** 上下文层为神经网络提供短期记忆。(1)

- **Sigmoid 激活函数：** 基于 Sigmoid 函数的激活函数。该激活函数仅产生正值。(2, 3)

- **简单循环神经网络 (SRN)：** 通过上下文层具有循环连接的神经网络。最典型的 SRN 类型是 Elman 和 Jordan 神经网络。(12)

- **模拟退火：** 模拟冶金退火过程的训练技术。(8)

- **正弦激活函数：** 基于三角正弦函数的激活函数。(3)

- **单线程：** 非多线程的应用程序。参见多线程。(5)

- **SoftMax 激活函数：** 将输出缩放使其总和为一的激活函数。(3)

- **起始温度：** 第一个模拟退火循环的温度。(8)

- **受监督训练：** 可以计算神经网络输出可接受性的训练。(4)

- **突触：** Encog 中两层之间的连接。(1)

- **时序数据：** 随时间发生的数据。(10)

- **时序神经网络：** 设计用于接受时序数据并通常提供预测的神经网络。(10)

- **终端速度：** 下落物体在摩擦力使加速度降为零之前所能获得的最大速度。(8)

- **热神经网络：** 包含温度的神经网络；示例包括 Hopfield 神经网络和 Boltzmann 机。(12)

- **阈值：** 存储在网络层上的值。这些值与权重一起被调整以训练网络。(2)

- **训练：** 调整神经网络权重和阈值以降低误差率的过程。(1, 6)

- **训练集：** 用于训练神经网络的数据。(1)

- **旅行商问题：** 旅行商必须在若干城市中找到最短路径的计算问题。(12) (TSP)

- **无监督训练：** 就预期输出而言未向神经网络提供任何方向的训练。(4)

- **更新增量：** 训练确定连接权重应更新的数量。(5)

- **向量长度：** 向量各元素平方和的平方根。这是对向量中数字求平均值的一种方法。(6)

- **权重矩阵：** 两层之间连接权重的集合。(2)

- **加权突触：** 包含权重的 Encog 两层之间的突触。这是 Encog 突触最常见的形式。(2)

- **无权突触：** 没有权重、仅具有连接的权重矩阵。(2)

- **窗口：** 一组时序数据值。(10)

- **XML 文件：** 以 XML 编码的文件。Encog 将对象保存到 XML 文件中。(4)

- **XOR 运算符：** 仅当其两个输入不一致时才为真的逻辑运算符。(1)

## Index

### A
准确率 vi, 287-8, 314-5
激活 88, 90-1, 98, 226, 454, 457, 466
函数 xiii, xxi, 50-1, 83, 87-90, 92-4, 96-9, 101-2, 117-8, 124, 130, 154, 463-5, 467-8, 471-2
ActivationBiPolar 90, 101, 450, 456
ActivationCompetitive 101, 452
ActivationGaussian 92, 101
ActivationLinear 54, 61, 93, 101, 448-9, 452, 458-60
ActivationLOG 95, 101
ActivationSigmoid 42, 51, 57, 68, 87, 96-7, 101, 119, 128, 130, 136, 139, 200, 226, 455
ActivationSIN 97-8
ActivationSoftMax 98-9, 101
ActivationTANH 99, 101, 375, 378, 381, 386, 390, 392-3, 454, 457
Adaline 神经网络 447
ADALINEPattern 447
自适应共振理论 xv, 62, 83, 399, 409, 432-3, 444, 448, 463
AI xix, 27, 463
退火 254-5, 370, 451
ART1 神经网络 62, 65, 409-10, 412-5, 433, 444, 448
ART1Logic 62, 411, 413, 449
ART1Pattern 65, 411-2, 449
人工神经网络 44, 463-4, 469
自动关联 81, 83, 463

### B
反向传播 xxii, 63, 124-8, 131, 134, 137-8, 141, 143, 149-50, 267, 294, 342, 375, 379, 416
BAM 神经网络 62-3, 449-50
BAMPattern 450
BasicInputField 162, 247, 249
BasicLayer 36, 42, 51-2, 54, 57, 60-1, 68-9, 87, 119, 128, 130, 302, 304, 448-50, 454-60
BasicNetwork 36, 42, 51-2, 54, 57, 60-1, 65, 68, 87, 200-2, 217-9, 222-5, 306-7, 448-52, 454-60
类 39, 57, 62, 65-6, 130, 161, 345, 357
隐藏 57
elmanNetwork 376
feedforwardNetwork 376
BasicNetwork GenerateNetwork, public 200
BasicNetwork, 霍普菲尔德 76-8, 81, 356-7, 456
BasicNetwork 网络 51-2, 57-8, 60-1, 65, 87, 130-1, 145-7, 200-2, 206-7, 217-9, 245-8, 292-3, 387, 423-8, 448-60
BasicNeuralData 31, 272, 292, 297, 333, 338, 425, 429
BasicNeuralDataSet 38, 42, 68, 128, 131, 136, 140, 165, 217-8, 222-3, 258, 304, 321, 406, 408
批处理模式 160-2
Encog 基准测试 106-7, 145, 437, 465
最佳误差率 376-7
最佳匹配单元 (BMU) 266-71, 277-80, 463-4, 469
二进制文件 177, 202, 230





- 创建 202
- 训练 177
- 生物神经网络 27, 44, 464, 469
- 双极数 82, 90, 101, 350, 358, 371, 412
- BiPolarNeuralData 75-7, 82, 357, 361-2, 412-3
- 位图 326, 333, 335, 339, 343
- 玻尔兹曼机 63-4, 83, 349-50, 358-60, 365-7, 370-1, 381-2, 450-1, 455, 464, 472
- BoltzmannLogic 63, 363-4, 368, 370, 451
- BoltzmannPattern 364, 370, 451
- 边界框 323, 346, 464
- 边界检测 344
- BufferedNeuralDataSet 177, 201-2, 458, 460

### C
- CompetitiveTraining 263, 272, 276-7
- 连接 vii, 32, 36, 55, 59, 124, 227, 344, 349, 351, 371-2, 388-9, 451, 466-7, 471
  - encog 472
  - 循环 349, 472
  - 可训练加权 453
- 控制台模式训练 181-2
- ConsoleExamples 437-8
- 上下文 52, 61, 372-3, 454, 457, 460
  - 层 37, 43-4, 52-3, 60-1, 64, 372, 377, 380-2, 453, 456, 464-5, 468, 470, 472
    - 记忆 372
- Context.AddNext 52, 61, 454

### D
- 数据
  - 神经网络进程 388
  - 归一化 175-7, 181, 211, 294
  - 数据源 153, 159-60
  - 目标 159-61
  - 时序 285, 295, 318, 465, 468, 472
- DataNormalization 159-61, 163-6, 175-7, 181, 185, 187-91, 194-5, 197, 200, 202, 205-7, 247-9, 291, 294
- Dataset 154, 166, 172-4, 177, 219, 294, 296, 298, 300, 316, 326-7
  - encog 285, 295, 299
  - 图像 xv, 325
  - 专用 316, 321
- Delta 值 126, 138, 143, 149, 286, 308, 463
- DirectSynapse 61-2
- 距离 159, 234, 263, 266-9, 360-3, 366-7, 369
  - 公式 367
- DLLs 438
- 下载, encog 441
- 下采样 xv, 321, 323, 326-8, 338, 340, 344-6, 465, 471

### E
- Elman 和 Jordan 神经网络 xxiii, 34, 52, 64, 349, 371, 381, 464, 472
- Elman 网络 xv, 64, 83, 349, 371-4, 376-8, 380-2, 444, 453, 456, 465, 469
- ElmanPattern 375, 378, 454, 457
- Encog. 激活函数 xiii, 89
- Encog 核心 DLL 文件 436 下载 435 对象 212, 215, 219, 224-5, 229-30
  - 持久性 xiv, xxii, 105, 118, 181, 188, 215, 217, 219, 221, 223, 225, 227, 229, 231
- Encog API xxii
- Encog 基准 121, 465
- Encog, EG 兼容对象 219
- Encog, 论坛 xxiv, 399
- Encog, 历史 xix
- Encog, 徽标 323-4
- Encog 神经网络 xx, xxii, 28, 37, 44, 47, 62, 83, 221, 226-7, 356, 465
- Encog, 工作台 xiii, xxii, 28, 36, 44, 54, 66, 72, 101, 105-7, 109, 111, 117-21, 228-9, 435-6
- Encog, XML 持久性文件 xiv, 181, 215-6, 223
- Encog PersistedCollection 185, 188, 200-2, 204-5, 216-8, 220-1, 230, 302, 304-5, 307, 309, 312, 392-3
- 最终用户许可 vii
- 时代 39, 40, 42, 69-71, 128-9, 132-3, 136-7, 140-1, 234-5, 254, 258, 287, 306-7, 375-7, 423-4, 427-30
- 等边 158-9, 179, 199, 208, 211
  - 归一化 171-2, 210, 212-3, 343, 345, 466
- 错误 38-40, 69-71, 124, 132-4, 136-7, 140-1, 143, 146-8, 157-9, 182, 218-9, 222-3, 287, 376-7, 428-30
- 欧氏距离 159, 266, 279
- 评估 183, 195, 207, 209-13, 312-3, 466
  - 数据 179-81, 187, 195

### F
- 因子 89, 147-9, 168-9, 255, 267
- FanInRandomizer 253-4, 258-9
- 前馈神经网络 27-8, 34, 62-4, 66-7, 108-10, 120-1, 123-4, 227-8, 283, 344, 371, 373-4, 376-7, 399-401, 453-4
- FeedforwardLogic 63-4, 200
- FeedForwardPattern 386, 390, 392-3, 455
- 字段 161, 163-6, 169, 174, 181, 184, 190, 193-8, 211, 249-50
  - 分组 167-9, 213, 466
- 函数 29, 32-3, 51, 55, 57, 65, 88-90, 93, 132, 142, 267, 275, 285, 351, 371
  - 线性 93-4, 468
  - 评分 252, 255-6, 259-60

### G
- Gamma 363, 369
- GaussianFunction 53-4, 92-3, 268-70, 278-9, 400-2, 404, 407-8, 458, 466
- 遗传算法 xxiii, 150, 230, 233, 239, 245, 252-7, 259-60, 464, 466, 469
- 梯度 124-6, 143, 150
  - 下降 124-5, 143
- GUI 训练 182, 201, 328

### H
- 隐藏层
  - 配置 389
  - 数量 109
  - 层, 单层 35, 339
  - 神经元 35, 109, 184-5, 218, 223, 371, 386, 390, 395, 401, 404, 467, 470
- Hopfield 77-8, 356
- Hopfield 神经网络 27, 63-4, 71-2, 77-8, 81-2, 84, 349-52, 355-8, 381-3, 395, 441, 450, 455, 467, 472
- HopfieldLogic 64, 76-8, 81, 356-7, 456
- HopfieldPattern 77-8, 356, 456
- 双曲正切函数 51, 84, 87, 95, 97, 99-102, 118, 154, 340, 467
- 超线程 141, 147, 149

### I
- ICalculateScore 245, 258-9, 375, 379
- ID 值 225
- 理想输出 37, 41, 68, 123-4, 128-9, 132-3, 135, 139, 150, 157-8, 217, 222, 257, 326-7, 338
- IDEs 435, 439
- IEncogPersistedObject 48, 55, 88, 219
- IInputField 162-5, 189-91, 193, 195, 197
- ILayer 48-50, 52, 60, 387, 450, 454, 457, 459
- 图像
  - 文件 xxiii, 131, 321, 344
  - 处理 344-5
  - 识别 321, 444
- ImageNeuralData 326-7, 333, 335, 339, 343
- ImageNeuralDataSet 321, 325-6, 332, 337
- 图像 xv, xxi, xxiii, 82, 144, 316, 321-9, 333, 335, 337-40, 342-5, 416, 437, 464-5, 471
  - 失真 78, 352, 355
  - 输入 337
  - 物理 322
- IndexRangeSegregator 172
- IndexSampleSegregator 173, 190, 193-4
- 网络 51, 57
- INeuralData 31, 39, 42, 48, 50, 55, 69, 70, 129, 205-6, 208-9, 248, 251, 272-3, 292-3, 297
- INeuralDataPair 39, 42, 69, 70, 129, 132, 136, 140, 258, 310, 313, 407
- INeuralDataSet 38, 42, 47-8, 131-2, 146-7, 177, 217-8, 222, 292-3, 305, 307, 375-6, 392, 423-5, 427
- 输入
  - 神经元 30, 34-5, 77-8, 109, 116, 130, 157, 166, 218, 223, 249, 284, 323-5, 344-5, 373
  - 模式 266, 278, 410, 412-3, 429, 471
- InputFieldArray1D 162-3, 291, 295
- InputFieldArray2D 164
- InputFieldCSV 164-5, 189-92, 194-5, 197-8
- InputFieldNeuralDataSet 165-6
- Instar 训练 416, 426-9, 432-3, 451-3, 464, 467
- IntegerBalanceSegregator 174, 190, 196
- 强度 48, 59, 60, 119, 264, 324, 344-5, 467
- ISynapse 49, 50, 55, 58, 450
- 迭代 38-40, 123-4, 134, 137-8, 143-4, 146-8, 182-3, 253-4, 265, 277-8, 372, 379, 393, 427-8, 466-7
  - 当前 125, 464, 468
  - 前一个 125, 372, 456
- ITrain 38, 42, 69, 128, 131, 136-7, 140, 259, 292, 306-7, 375, 379, 406, 423-4, 427

### J
- Java xix, 28, 105, 107, 120, 215, 224
  - Encog 版本 436
- JOONE xix
- Jordan 神经网络 xv, 64, 84, 349, 373, 380-3, 395, 456, 459, 468-9
- JordanPattern 381

### K
- Kohonen 神经网络 263, 278, 280, 468

### L
- 层
  - 标签 65, 84, 120, 224-5, 468
  - 类型 43, 48, 53, 226-7, 464-5
- 层 29-32, 36-7, 43, 47-8, 50-62, 64-6, 83, 87, 101-2, 224-8, 349-51, 381-2, 386-90, 451, 470-3
  - 上下文 52
  - Instar 416, 426, 432, 451
  - 线性 94
  - Outstar 416, 426, 432
  - 循环 459
  - 自连接 56, 382
- 学习 27, 33, 109, 111, 239, 270-1, 415
  - 学习率 124-6, 131-2, 138, 143, 149-50, 267, 270, 277-9, 342, 427, 463, 468
- Log4net 438
- 月球着陆器 233-4, 443

### M
- 幅值 125-6, 468-9
- 曼哈顿更新规则 xxii, 125-6, 134-5, 137-8, 141, 143, 149-50, 442, 468, 470
- MarketDataDescription 300-1, 303, 309, 312
- MarketNeuralDataSet 299, 301, 303, 309, 311, 316
- 矩阵 227, 265-6, 276, 368
- 基于内存的 Encog 集合 220
- 动量 125, 131-2, 149-50, 342, 468
- 多线程训练 142, 144, 149, 465
- 多线程 xiv, 141-2, 145

### N
- 本机 225-8
  - 文件格式 216
- 邻域函数 267-8, 276-80, 466, 469
- 邻居 266-7, 278
- 神经网络
  - 2 层前馈 416
  - 自适应共振理论 62
  - 人工 27
  - 基础 xix
  - 最佳 394
  - 类 31
  - 分类 99
  - 示例 108, 395
  - 逻辑 65, 84
  - 类型 65
  - 多层 466
  - 归一化技术 170
  - 持久化 105
  - 预测 279, 283, 316, 373, 400, 443
  - 径向基函数 400, 458
  - 随机 252
  - 自连接 71, 381
  - 自组织映射 432
  - 短期记忆 472
  - 简单循环 29, 97, 100, 381, 383, 453, 464-5, 468, 472
  - 单层 32, 447
  - 循环 64, 455
  - 稳定 357
  - 股票市场 317, 391
  - 热 349-50, 383, 466-7, 472
  - 472
  - 两层 409
  - 类型 27, 31, 47, 52, 65-6, 82-3, 108, 113, 228, 278, 349-50, 381-2, 395, 399, 469
  - 试点 xiv, 234-5, 239, 249, 252-5
- NeuralGeneticAlgorithm 253, 258-9
- 神经元数量 386-9
- 神经元图 35
- 神经元 30, 35-6, 47, 58-61, 90-1, 157-9, 226-7, 265-7, 350-1, 364-5, 368-72, 385-91, 394-6, 410-3, 463-5
  - 组 90, 468
  - 重要 388
  - 无效 389
  - 匹配 278
  - 邻近 278
  - 非获胜 90
  - 自连接 368
  - 显著 389, 395-6
  - 单个 35-6, 71, 351, 365, 373
  - 源层 55
  - 目标 368
  - 最弱 388, 471
  - 获胜 278, 343, 413, 427, 464
- 标称值 154, 156, 171, 213, 469
  - 归一化 154, 156
- 归一化目标 165, 175-6, 194, 213, 469
- NormalizationStorageArrayID 163, 175-6, 291, 295
- NormalizationStorageArray2D 163, 165-6, 175-6
- NormalizationStorageCSV 165, 176, 189-91, 194-5, 197





- NormalizationStorageArrayID 175
- NormalizationStorageArray2D 176
- 归一化 xxii, 154-5, 157, 161, 165, 172, 175-7, 181, 196, 208, 211-2, 249, 291, 294
- NormalizeData 211
- NormalizeInput 422, 425
- NullStatusReportable 163-6, 291, 294-5
- 非数字 88-9
- 数字 30, 88-91, 106-7, 134, 137, 141-2, 154-5, 159, 242-3, 266-8, 268-8, 357-9, 372-3, 385-7, 463-5
  - 组 414
  - 负数 96-7, 99, 154, 234, 242, 467
  - 正数 89, 99, 101, 130, 154, 242
  - 有效数字 389
  - 树 208-9
- 数值 50, 154-5, 213, 234, 470-1
  - 归一化 154-5

### O
- 一对一突触 84, 382, 470
- 运算符 33-4
- 输出字段 159-62, 164, 166-8, 171-2, 176, 194-5, 212-3, 249-50, 470
  - 层 29-32, 34, 36, 43-5, 53, 57-8, 64, 66, 264, 350-1, 387, 401, 453-4, 456, 467-8
  - 神经元 32, 34-5, 38, 109, 157-9, 166, 263-4, 266-8, 275, 283-4, 325, 337-8, 345, 350-1, 427-8

- 单个 35, 130, 218, 223, 251, 373, 407
- 胜出 409
- OutputEquilateral 172, 189, 205-7, 209
- OutputFieldDirect 169, 189-90, 193-4, 196, 199
- OutputFieldMultiplicative 167
- OutputFieldRangeMapped 163-6, 170, 192, 198, 247, 250, 291, 295
- OutputFieldZAxis 168
- Outstar 训练 427-9, 433, 451-3, 464, 470

### P
- 过去窗口大小 284-5, 299, 303, 317, 382
- 模式 xxi, 63-4, 71-4, 76-8, 81-2, 350-2, 355-8, 380-1, 390, 409-15, 422-6, 428-9, 447, 449-52, 454-60
  - 二进制 409
  - 双极 358
  - 常量 350
  - 失真 63, 355-6, 449
  - 图形 77, 82
  - 网格状 324
  - Hopfield 78
  - 初始 350
  - 非失真 355
  - 识别 278
  - 简单 43
  - 已训练 351-2
  - 唯一 71
- 性能 vi, ix, 142, 145, 183, 385, 465
- 持久化 217, 219, 221, 230, 304
- 像素 82, 324-6, 345
- 种群 252-4

- 预测 xxi, 62, 279, 283, 285, 288, 293, 295-8, 303, 316, 374, 409, 442, 448, 456
- 处理 43, 51, 53, 55, 119, 130, 134, 141, 159, 285, 355, 370, 391, 393-4
  - 批处理 159-60
  - 单条记录 159-60
- 传播训练 xiii, xiv, xxi, 89, 90, 92-4, 100-1, 123-7, 131-5, 141-5, 149, 151, 230, 252, 463, 465-6, 470-1
- 剪枝 32, 110, 381, 386-7, 389, 391-2, 395, 470
  - 增量 xxiii, 386, 389-91, 395, 444, 467
- 选择性剪枝 xv, xxiii, 386, 389, 395, 471

### Q
- 查询 116

### R
- 径向基函数 27, 53, 84, 399, 400, 432-3, 458, 465, 471
  - 层 53, 84, 93, 471
- 径向基函数网络 xv, 400, 433, 444, 471
- 径向基函数模式 401
- RadialBasisFunctionLayer 54, 61-2, 401, 406-7, 458
  - 类 53, 61
  - 对象 53
- rbfLayer 54, 61, 406-7, 458
- RadialBasisPattern 401, 406-7, 458
  - 模式 401, 406-7, 458
- RadialBasisPattern.RBF 406-7

- 半径 277-9
- 随机值 37, 40, 131, 265, 341, 407-8, 426
- 随机性 63, 255, 260, 450
- 范围 89, 154, 167, 169-70, 172, 174-5, 250, 264, 274, 300, 326, 376-7, 431
- RangeRandomizer.Randomize 272
- 原始数据 161, 178, 183, 212, 250-1, 286, 294
- RBF 53, 400-1, 404, 408, 432, 458-9, 471
  - 函数 53, 404, 408
  - 隐藏层 432
  - 层 54
    - 隐藏 407
  - 网络 400-1, 404-5, 407, 433, 444
    - 在 Encog 中 400, 433
  - 神经网络 54, 402, 404, 409, 458
  - 神经元 407
  - 模式 407
- 特殊基于RBF的层 401
- Encog Workbench 中的 RBF 层 54
- Encog Workbench 中的 RBF 网络 400
- RBF 神经网络 400
- RbfLayer 54, 61, 458-9
- RbfLayer.SetRadialBasisFunction 407-8
- README 文件 viii
- 重新编译 436
- 循环神经网络 xv, xxiii, 28, 34, 45, 52, 63-4, 256, 283, 342, 344, 349, 357-9, 371, 381
- ResetStrategy 335, 341-2

### S
- 推销员 358
- 样本大小 173, 194-5
- 样本 157, 173-4, 180, 190, 194-6, 211, 272-3, 278, 345
- 评分对象 253-5, 259, 263
- 自连接层 56, 84, 383, 467, 471
- 自组织映射 27, 65, 92, 94, 101, 168, 263-4, 267, 278-80, 321, 344, 443, 459-60, 463-4, 468-9
- 序列号 286
- 短期记忆 37, 43-4, 47, 52
- SimpleIntensityDownsample 325-6, 332, 336
- SimpleRecurrentLogic 62-4, 228
- 模拟 240, 243, 250, 255, 464
- 模拟退火 xxiii, 63, 150, 230, 233, 239, 245, 252, 254-6, 259-61, 358, 378-9, 456, 471-2
- SOMLogic 65
- SOMPattern 273, 460
- Source
  - 代码 vii, 27, 181, 184, 228
  - 层 58-60, 227
  - 神经元 61, 368
- 稳定模式 350
- 随机 358
- 策略 239, 328, 341, 378-9, 382
- 太阳斑 xiv, 283, 287-9, 291, 294-6, 316, 437, 443
- 有监督训练 xiv, xxiii, 63, 120-1, 123, 149-50, 233-5, 237, 239, 241, 243, 245, 247, 251-3, 259-61
- 突触 xiii, xxiii, 29, 32, 43, 45, 47-8, 50, 55-8, 60-2, 66, 69, 110-1, 119-20, 227-8
  - 直接 61, 83, 465
  - Encog 465, 470, 473
  - 加权 58-9, 84, 473
- 合成字段 167-9

### T
- 标签 xiii, xxiii, 65, 77, 101, 108, 225, 228
- 教学 xix, xx, 153, 233
- 温度 63, 255-6, 259-61, 350, 358, 365, 370, 382, 450-1, 465, 472
- 时序网络 286, 316
- TemporalDataSet 304, 316
- TemporalNeuralDataSet 285, 291, 295, 299
- TemporalPoint 286, 291, 296, 299
- 终端速度 233, 236, 243, 261, 472
- 文本文件 vii, 220, 230
- 线程 142-4
  - 最优数量 142, 149
- 阈值 37, 43-4, 47, 49-52, 69, 116, 123-6, 130-1, 143, 226, 341, 369, 382, 388-9, 473

- 推进器 233, 236-7, 249, 251
- TickerSymbol 301, 303, 309, 312
- 训练
  - 算法 120, 123-4, 126, 131, 138, 143, 149, 257, 263, 328, 467
  - 方法 37, 113-4, 124, 341, 464
  - 训练集 xiii, 38, 111-3, 123-4, 131-2, 218-9, 221-2, 233, 252-3, 256, 259-60, 277, 336-7, 390, 393
  - 技术 xxiii, 38, 149-50, 235, 371, 378-9, 382, 470, 472
- TrainOutstar 424-5, 427
- 旅行推销员问题 358, 360, 365, 383, 473

### V
- 值 33-5, 37-8, 87-91, 116, 124-5, 130-1, 154-6, 158-9, 161-8, 171-2, 174-5, 254-6, 266-7, 286, 467-70
  - 双极 90
  - 全捕获 170
  - 输入神经元 326
  - 输出神经元 88
  - 唯一 174, 196
  - 权重 60, 276, 278
- 矩阵 44, 50, 126
- 变量 87, 155, 159, 242, 266, 269
- 向量 266, 466, 469, 473
  - 长度 167-8, 213, 473
- 速度 234, 236-44, 246-7, 250
- Visual Studio 435-6, 438-9
- 可视化 366-7, 378

### W
- 权重变化 125
  - 增量 468, 470
  - 矩阵 32-3, 47, 55, 57-8, 84, 124-5, 181, 227, 265, 271, 274, 276, 378, 463, 473
  - 向量 266
- WeightedSynapse 50, 53, 57-9, 69, 119, 227, 449-50
- 无权突触 59, 60, 84, 473
- WeightlessSynapse 60, 227
- 权重 36-8, 43, 125-6, 131, 143, 226-8, 253-5, 266, 274-5, 341-2, 363, 367-70, 388-9, 467-8, 473
  - 连接 468, 473
- 窗口大小 283-5, 295, 299, 303, 317, 373
- Windows 108, 113-4, 116, 283-5, 288, 298-9, 303, 316-8, 436, 438, 466, 473
- 获胜者 90-1, 264, 271, 335, 343, 413

### X
- XML 文件 121, 473
- XOR 34-5, 37-8, 41-2, 68, 109, 113, 128-31, 135-6, 138-40, 217-8, 222-3, 256-8, 373, 405-6, 408
  - 函数 41, 68, 71, 128, 135, 139, 217, 222, 257, 405
  - 神经网络 35-6, 130, 216, 404
  - 运算符 xxii, 33-5, 37, 41, 43, 66-8, 71, 109, 111, 113, 126-7, 138-9, 225, 256-7, 407-8
  - 模式 127, 135, 257, 373, 404

### Y
- YahooFinanceLoader 299, 301, 303, 309, 311

### Z
- Z轴 169, 211
- 归一化 168-9, 212-3, 469
- 邮政编码 154

用 C# 编程神经网络：Encog 2
www.heatonresearch.com

本书承接我们的神经网络编程入门读物，向您介绍 Encog。Encog 让您可以较少关注神经网络的实际实现，而更多关注如何使用它们。Encog 是一个高级神经网络编程框架，允许您使用 C# 编程语言创建各种神经网络架构。书中演示了前馈/感知器、Hopfield、Elman、Jordan、径向基函数和自组织映射等神经网络架构。本书还展示了如何使用 Encog 通过多种方式训练神经网络。讨论了多种传播技术，例如反向传播、弹性传播 (RPROP) 和曼哈顿更新规则。此外，还讨论了使用遗传算法和模拟退火进行训练。您还将看到如何使用剪枝和混合训练等技术来增强训练。

价格：$39.99 (美元)

ISBN：978-1-60439-010-0

![](img/ca527e33755705ea7936d7eb25387bb5_499_0.png)

Jeff Heaton (http://www.jeffheaton.com) 是一名前大学讲师兼作者。Jeff 住在美国密苏里州圣路易斯。Jeff 著作逾十本书，专注于 Internet、套接字级/爬虫和人工智能编程。Jeff 是 Sun 认证 Java 程序员和 IEEE 高级会员，拥有华盛顿大学圣路易斯分校的信息管理硕士学位。

