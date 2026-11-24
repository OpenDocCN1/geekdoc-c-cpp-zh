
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

## 图 6.1: GUI 训练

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

## 清单 6.1: 森林覆盖程序入口点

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
