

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

