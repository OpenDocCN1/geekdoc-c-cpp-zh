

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

## 清单6.3：森林覆盖网络训练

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

