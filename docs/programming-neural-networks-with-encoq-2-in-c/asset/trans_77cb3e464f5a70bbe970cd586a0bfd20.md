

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

