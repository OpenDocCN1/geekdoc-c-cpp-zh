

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

