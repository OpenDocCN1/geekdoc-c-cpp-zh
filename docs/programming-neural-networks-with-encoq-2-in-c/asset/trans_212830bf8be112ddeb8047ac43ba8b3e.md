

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

