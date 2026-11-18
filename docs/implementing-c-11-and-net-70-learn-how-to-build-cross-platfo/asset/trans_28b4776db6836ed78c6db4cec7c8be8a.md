

ML.NET 原生不支持强化学习。但是，可以通过向其中添加自己的算法、为现有类应用新的扩展方法，或修改为其他类型任务生成的模型代码，将此类功能添加到 ML.NET 中。

现在，我们将介绍在环境中设置 ML.NET 工具并使用这些工具构建第一个 ML 模型的过程。此过程会根据你使用的操作系统略有不同。

## 开始使用 ML.NET

在使用 ML.NET 构建 ML 模型之前，我们需要为环境安装合适的工具集。

## 安装 ML.NET 工具

安装 ML.NET CLI 工具的命令会根据你在开发机上使用的操作系统和 CPU 架构略有不同。我们将逐一查看所有受支持的场景。

## 在 Windows 上安装 ML.NET

在使用 Intel/AMD CPU 的 Windows 机器上，可以执行以下命令安装 ML.NET 工具：

```
dotnet tool install -g mlnet-win-x64
```

如果我们的机器使用 ARM CPU 架构，则命令如下：

```
dotnet tool install -g mlnet-win-arm64
```

此外，Windows 上的 Visual Studio IDE 允许我们通过 GUI 安装工具。为此，我们需要打开 Visual Studio Installer，选择 .NET 桌面开发，勾选 ML.NET 模型生成器选项，然后单击安装按钮，如图 10.1 所示：

![](img/265a42bff2d6586a2228a1507e329219_289_0.png)

图 10.1: 在 Visual Studio Installer 中选择 ML.NET 模型生成器选项

Visual Studio 不仅允许我们以低代码方式安装 ML.NET 工具，还允许我们使用 GUI 设置 ML 模型。我们将在本章后面介绍此过程。

## 在 Linux 上安装 ML.NET

运行在 Intel/AMD (x64) CPU 上的 Linux 机器将使用以下安装命令：

```
dotnet tool install -g mlnet-linux-x64
```

对于基于 ARM 的机器，安装命令如下：

```
dotnet tool install -g mlnet-linux-arm64
```

## 在 macOS 上安装 ML.NET

在运行 x64 CPU 架构的 Mac 上，安装命令如下：

```
dotnet tool install -g mlnet-osx-x64
```

如果 Mac 设备具有 ARM64 CPU 架构，则应使用以下命令：

```
dotnet tool install -g mlnet-osx-arm64
```

安装 ML.NET 工具后，我们可以开始使用它们来构建 ML 模型。

## 使用 ML.NET 创建你的第一个 ML 模型

我们将首先为 ML 模型创建一个文件夹。然后，我们将下载一个训练数据集，以便在此基础上构建模型。我们将使用一个常用于此类目的知名数据集。可以通过以下 URL 获取：

- https://archive.ics.uci.edu/ml/machine-learning-databases/00331/sentiment%20labelled%20sentences.zip

下载 zip 文件后，我们可以从存档中将 yelp_labelled.txt 文件复制到刚刚创建的文件夹中。这个文本文件包含制表符分隔的数据，其中第一列包含输入，第二列包含所谓的标签。在机器学习中，标签是模型根据输入数据生成的值。在此示例中，我们有两个表示句子情感的整数值。这里，1 表示正面情感，而 0 表示负面情感。

将文件复制到文件夹后，我们可以在文件夹内运行以下命令：

```
mlnet classification --dataset "yelp_labelled.txt" --label-col 1 --has-header false --train-time 60
```

我们选择分类作为任务，并将刚刚复制的文件作为训练数据集。我们表示第二列（索引为 1 的列）是我们的标签列。我们告诉模型数据没有标题，第一行应被视为数据。我们将训练时间设置为 60 秒。给予的时间越多，模型就越准确。

在训练过程运行期间，控制台将显示评估了哪些训练算法、评估每个算法花费了多长时间以及每个算法的准确率是多少。准确率是根据模型在查看初始数据后正确将多少句子分类为 1 或 0 来确定的。训练输出将类似于图 10.2 所示：

| | 训练器 | 微准确率 | 宏准确率 | 持续时间 | 迭代次数 |
|---|---|---|---|---|---|
| 10 | SdcaMaximumEntropy/multi | 0.4838 | 0.5808 | 2.7 | 0 |
| 11 | SdcaNonCalibrated/multi | 0.6838 | 0.6980 | 1.4 | 1 |
| 12 | FastForestOva | 0.7184 | 0.7185 | 6.7 | 2 |
| 13 | FastTreeOva | 0.6488 | 0.6473 | 3.3 | 3 |
| 14 | SdcaLogisticRegression/Ova | 0.4838 | 0.5808 | 2.4 | 4 |
| 15 | LightGbmOva | 0.6889 | 0.6853 | 2.9 | 5 |
| 16 | AveragedPerceptron/multi | 0.4838 | 0.5808 | 2.4 | 6 |
| 17 | LbfgsLogisticRegression/Ova | 0.8047 | 0.8057 | 2.8 | 7 |
| 18 | FastForestOva | 0.7545 | 0.7548 | 14.0 | 8 |
| 19 | SdcaMaximumEntropy/multi | 0.6915 | 0.6937 | 1.4 | 9 |
| 10 | LightGbmOva | 0.7421 | 0.7429 | 2.7 | 10 |
| 11 | SdcaMaximumEntropy/multi | 0.7985 | 0.7914 | 4.6 | 11 |
| 12 | FastTreeOva | 0.7485 | 0.7489 | 6.3 | 12 |
| 13 | SdcaLogisticRegression/Ova | 0.7292 | 0.7294 | 2.4 | 13 |

图 10.2: ML 训练过程的输出

训练过程完成后，将在执行训练的文件夹内生成一个新文件夹。默认情况下，此文件夹名为 SampleClassification，与我们的模型名称相同。但我们可以通过在之前提到的 mlnet classification 命令中添加 --name 参数，将其重命名为任何想要的名称。该文件夹的内容是一个控制台应用程序，其中包含为我们的模型自动生成的代码。

文件夹内的 Program.cs 文件是应用程序的入口点。可以执行它来运行模型。{model name}.consumption.cs 文件包含模型的输入和输出。它还包含用于模型使用的 Predict 方法。{model name}.mbconfig 文件包含详细的模型配置和训练结果。{model name}.training.cs 文件包含训练期间使用的数据转换管道代码。最后，{model name}.zip 文件夹包含此代码使用的实际 ML 模型。

在内部，C# 文件中的代码以一种方式构建，使其对经验丰富的 .NET 开发人员来说尽可能直观，即使他们没有任何机器学习经验。例如，表示模型输入的类将类似于以下内容，这也类似于 MVC 和 Entity Framework 等框架中的典型数据库模型抽象：

```
public class ModelInput
{
    [ColumnName(@"col0")]
    public string Col0 { get; set; }

    [ColumnName(@"col1")]
    public float Col1 { get; set; }

}
```

大部分 ML 相关功能通过 **MLContext** 类访问，该类在概念上类似于 Entity Framework 使用的 **DbContext** 类。训练期间使用的转换管道在概念上类似于 ASP.NET Core 的请求处理管道。

我们的训练数据由 **IDataView** 接口的实现表示，该实现将传入 **RetrainPipeline** 方法。带有多个转换步骤的训练管道实现了 **IEstimator<ITransformer>** 接口。我们需要对输入数据进行多个转换步骤，因为每个训练算法只能处理特定形状的数据，因此不能直接使用原始数据。构建管道后，可以通过在管道对象上调用 **Fit** 方法并将我们的 **IDataView** 实现传入其中，从管道构建模型。因此，我们的 **RetrainPipeline** 方法将类似于以下内容：

```
public static ITransformer RetrainPipeline(MLContext mlContext,
    IDataView trainData)
{
    var pipeline = BuildPipeline(mlContext);
    var model = pipeline.Fit(trainData);

    return model;
}
```

我们现在已经构建了第一个简单的 ML 模型。让我们看看还可以用 ML.NET 做什么。

## 为 ML 选择问题

以下是 ML.NET 能够处理的任务的完整列表。对于每个任务，我们将介绍其基本概述，了解如何为其构建命令，并查看此类任务可以使用的内部训练器算法。

### 二元分类

二元分类是确定数据集中的特定记录是否属于两个类别之一的过程。这是最简单的分类类型。

