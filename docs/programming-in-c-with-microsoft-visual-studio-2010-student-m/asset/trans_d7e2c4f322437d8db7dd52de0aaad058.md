

## 任务 4：向类中添加 PerformStressTest 和 GetStressTestResult 方法

- 1. 在类构造函数下方，添加代码以声明名为 PerformStressTest 的新方法。PerformStressTest 方法不应接受任何参数，也不应返回值。

此方法将模拟执行压力测试，然后使用测试详细信息填充 StressTestCase 对象。

您的代码应类似于以下代码示例。

```
...
public class StressTestCase
{
    ...
    public void PerformStressTest()
    {
    }
    ...
}
```

- 2. 在 PerformStressTest 方法中，创建一个名为 failureReasons 的字符串数组，包含以下值：

  - a. "Fracture detected"
  - b. "Beam snapped"
  - c. "Beam dimensions wrong"
  - d. "Beam warped"
  - e. "Other"

您的代码应类似于以下代码示例。

```
public void PerformStressTest()
{
    string[] failureReasons =
    {
        "Fracture detected",
        "Beam snapped",
        "Beam dimensions wrong",
        "Beam warped",
        "Other"
    };
}
```

- 3. 添加一条语句，调用 Utility 类的静态 Rand 方法的 Next 方法。将值 10 作为参数传递。

注意：Utility.Rand.Next 方法接受一个整数参数，然后返回介于零和该整数参数值之间的随机整数值。在此示例中，该方法将返回 0 到 9 之间的整数。

如果 Rand 方法返回的值为 9，请添加代码以执行以下任务：

  - a. 将 TestCaseResult.Result 成员值设置为 TestResult.Fail。
  - b. 使用参数值 5 调用 Utility.Rand.Next 方法。将结果存储在名为 failureCode 的新整数成员中。
  - c. 将 TestCaseResult.ReasonForFailure 值设置为 failureCode 值所指示的 failureReasons 数组中的值。

注意：此代码模拟测试用例失败的 10% 概率。failureReasons 数组包含五种可能的故障原因，此代码将随机选择其中一种原因。

您的代码应类似于以下代码示例。

```
if (Utility.Rand.Next(10) == 9)
{
    TestCaseResult.Result = TestResult.Fail;
    int failureCode = Utility.Rand.Next(5);
    TestCaseResult.ReasonForFailure = failureReasons[failureCode];
}
```

- 4. 如果 Rand 方法返回的值不是 9，请添加代码以将 TestCaseResult.Result 成员值设置为 TestResult.Pass。

您的代码应类似于以下代码示例。

```
if (Utility.Rand.Next(10) == 9)
{
    ...
}
else
{
    TestCaseResult.Result = TestResult.Pass;
}
```

- 5. 在 PerformStressTest 方法下方，添加一个名为 GetStressTestResult 的公共方法，该方法不接受参数并返回一个 TestCaseResult 对象。
- 您的代码应类似于以下代码示例。

```
...
public class StressTestCase
{
...
 public TestCaseResult GetStressTestResult()
 {
 }
}
...
```

- 6. 在 GetStressTestResult 方法中，添加代码以返回对 TestCaseResult 成员的引用。
- 您的代码应类似于以下代码示例。

```
...
public TestCaseResult GetStressTestResult()
{
 return TestCaseResult;
}
...
```

## 任务 5：重写 ToString 方法以返回自定义字符串表示形式

- 1. 在 GetStressTestResult 方法下方，添加以下名为 ToString 的公共方法。

注意：此方法重写了从 object 类型继承的 ToString 方法。您将在后续模块中了解更多有关继承的内容。

```
...
public class StressTestCase
{
...
public override string ToString()
{
}
}
...
```

- 2. 在 ToString 方法中，添加代码以返回具有以下代码示例中所示格式的字符串，其中尖括号内的每个值都替换为类中的相应成员。

Material: <girderMaterial>, CrossSection: <crossSection>, Length: <lengthInMm>mm, Height: <heightInMm>mm, Width:<widthInMm>。

提示：使用 String.Format 方法构建字符串。

您的代码应类似于以下代码示例。

```
...
public class StressTestCase
{
...
public override string ToString()
{
return String.Format("Material: {0}, CrossSection: {1},
Length: {2}mm, Height: {3}mm, Width: {4}mm",
GirderMaterial.ToString(),
CrossSection.ToString(),
LengthInMm,
HeightInMm,
WidthInMm);
}
}
...
```

## 任务 6：创建 StressTestCase 对象数组

- 1. 在任务列表中，找到 TODO - Create an array of sample StressTestCase objects 任务，然后双击该任务。此任务位于 MainWindow.xaml.cs 类中。

- 2. 删除注释，并添加一个名为 CreateTestCases 的私有方法。CreateTestCases 方法不应接受任何参数，并应返回一个 StressTestCase 对象数组。您的代码应类似于以下代码示例。

```
...
public partial class MainWindow : Window
{
    ...
    private StressTestCase[] CreateTestCases()
    {
    }
}
...
```

- 3. 在 CreateTestCases 方法中，添加代码以创建一个名为 stressTestCases 的 StressTestCase 对象数组。该数组应能容纳 10 个对象。您的代码应类似于以下代码示例。

```
...
private StressTestCase[] CreateTestCases()
{
    StressTestCase[] stressTestCases = new StressTestCase[10];
}
...
```

- 4. 添加代码以生成 10 个 StressTestCase 对象，并将每个对象存储在 stressTestCases 数组中。使用以下表格确定要传递给每个实例构造函数的参数。

| 数组位置 | 材料 | 横截面 | 长度 | 高度 | 宽度 |
|---|---|---|---|---|---|
| 0 | 使用默认构造函数 | | | | |
| 1 | Material.Composite | CrossSection.CShaped | 3500 | 100 | 20 |
| 2 | 使用默认构造函数 | | | | |
| 3 | Material.Aluminium | CrossSection.Box | 3500 | 100 | 20 |
| 4 | 使用默认构造函数 | | | | |
| 5 | Material.Titanium | CrossSection.CShaped | 3600 | 150 | 20 |
| 6 | Material.Titanium | CrossSection.ZShaped | 4000 | 80 | 20 |
| 7 | Material.Titanium | CrossSection.Box | 5000 | 90 | 20 |
| 8 | 使用默认构造函数 | | | | |
| 9 | Material.StainlessSteel | CrossSection.Box | 3500 | 100 | 20 |

您的代码应类似于以下代码示例。

```
private StressTestCase[] CreateTestCases()
{
    ...
    stressTestCases[0] = new StressTestCase();
    stressTestCases[1] = new StressTestCase(Material.Composite, CrossSection.CShaped, 3500, 100, 20);
    stressTestCases[2] = new StressTestCase();
    stressTestCases[3] = new StressTestCase(Material.Aluminium, CrossSection.Box, 3500, 100, 20);
    stressTestCases[4] = new StressTestCase();
    stressTestCases[5] = new StressTestCase(Material.Titanium, CrossSection.CShaped, 3600, 150, 20);
    stressTestCases[6] = new StressTestCase(Material.Titanium, CrossSection.ZShaped, 4000, 80, 20);
    stressTestCases[7] = new StressTestCase(Material.Titanium, CrossSection.Box, 5000, 90, 20);
    stressTestCases[8] = new StressTestCase();
    stressTestCases[9] = new StressTestCase(Material.StainlessSteel, CrossSection.Box, 3500, 100, 20);
}
```

- 5. 在方法末尾，返回 stressTestCases 数组。

您的代码应类似于以下代码示例。

```
...
public partial class MainWindow : Window
{
    ...
    private StressTestCase[] CreateTestCases()
    {
        ...
        return stressTestCases;
    }
}
...
```

## 任务 7：显示 StressTestCases 集合

- 1. 在任务列表中，找到 TODO - Iterate through the StressTestCase samples displaying the results 任务，然后双击该任务。此任务位于 doTests_Click 方法中，该方法在用户单击 Run Stress Tests 时运行。

- 2. 删除注释，然后添加代码以调用 CreateTestCases 方法。将方法调用的结果存储在名为 stressTestCases 的新 StressTestCase 对象数组中。

您的代码应类似于以下代码示例。

```
...
private void doTests_Click(object sender, RoutedEventArgs e)
{
    testlist.Items.Clear();
    resultlist.Items.Clear();
    ...
    StressTestCase[] stressTestCases = CreateTestCases();
}
...
```

- 3. 添加代码以创建名为 currentTestCase 的 StressTestCase 对象和名为 currentTestResult 的 TestCaseResult 对象。您将很快添加代码来实例化这些对象。

您的代码应类似于以下代码示例。

```
...
private void doTests_Click(object sender, RoutedEventArgs e)
{
    ...
    StressTestCase[] stressTestCases = CreateTestCases();
    StressTestCase currentTestCase;
    TestCaseResult currentTestResult;
}
...
```

