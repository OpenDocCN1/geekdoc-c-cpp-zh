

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

## 清单 6.4：森林覆盖网络评估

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

