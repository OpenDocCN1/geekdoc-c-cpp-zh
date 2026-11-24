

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

## 第 9 章：无监督训练方法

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

