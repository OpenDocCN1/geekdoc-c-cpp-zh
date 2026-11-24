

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

