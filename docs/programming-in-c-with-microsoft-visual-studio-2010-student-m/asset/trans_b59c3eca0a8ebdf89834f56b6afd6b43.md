

## 练习 2：使用结构体建模简单类型

### 任务 1：打开 Structures 解决方案

- 在 E:\Labfiles\Lab 6\Ex2\Starter 文件夹中打开 Structures 解决方案：
  - 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - 在“打开项目”对话框中，移到 E:\Labfiles\Lab 6\Ex2\Starter 文件夹，单击 Structures.sln，然后单击“打开”。

### 任务 2：添加 TestCaseResult 结构体

1. 查看任务列表：
   - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
   - 如果“任务列表”显示的是“用户任务”，在下拉列表框中单击“注释”。
2. 在任务列表中，找到“TODO - 声明结构体”任务，然后双击该任务。该任务位于 StressTestTypes.cs 文件中。
3. 删除注释，然后声明一个名为 TestCaseResult 的新结构体。在 TestCaseResult 结构体中，添加以下成员：
   - 一个名为 Result 的 TestResult 对象。
   - 一个名为 ReasonForFailure 的 string 对象。
   你的代码应类似于以下代码示例。

```
...
public struct TestCaseResult
{
    public TestResult Result;
    public string ReasonForFailure;
}
...
```

### 任务 3：向用户界面项目添加 TestCaseResult 对象数组

1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口：
   - 在“解决方案资源管理器”中，展开 TestHarness 项目，然后双击 MainWindow.xaml。

此项目模拟运行压力测试并显示结果。它跟踪成功和失败测试的数量，并且对于每个失败的测试，它会显示失败原因。

2. 在任务列表中，找到“TODO - 声明 TestCaseResult 数组”任务，然后双击该任务。

3. 删除注释，然后声明一个名为 results 的新 TestCaseResult 对象数组。

你的代码应类似于以下代码示例。

```
...
public partial class MainWindow : Window
{
    TestCaseResult[] results;

    public MainWindow()
    {
    ...
    }
    ...
```

### 任务 4：使用数据填充 results 数组

1. 在 RunTests_Click 方法中，在清除 reasonsList 列表的语句之后，添加代码以初始化 results 数组。将数组长度设置为 10。

```
...
private void RunTests_Click(object sender, RoutedEventArgs e)
{
    reasonsList.Items.Clear();
    results = new TestCaseResult[10];
```

```
// Fill the array with 10 TestCaseResult objects.

int passCount = 0;
...
}
...
```

2. 在创建数组的语句下方，添加代码以遍历数组中的项，并使用 TestManager 类的静态 GenerateResult 方法返回的值填充每一项。GenerateResult 方法模拟运行压力测试，并返回一个包含测试结果和任何失败原因的 TestCaseResult 对象。

你的代码应类似于以下代码示例。

```
...
for (int i = 0; i < results.Length; i++)
{
    results[i] = TestManager.GenerateResult();
}
...
```

### 任务 5：显示数组内容

- 找到注释“TODO - 显示 TestCaseResult 数据”。删除注释，然后添加代码以遍历 results 数组。对于数组中的每个值，执行以下任务：
  - 计算结果值。如果结果值为 TestResult.Pass，则递增 passCount 值。
  - 如果结果值为 TestResult.Fail，则递增 failCount 值，并将 ReasonForFailure 字符串添加到窗口中显示的 reasonsList 列表框。

![](img/06cc4e6b37c2a080ee3dc3caf42c1d8c_587_0.png)

**注意：** 要向列表框添加项，请使用 ListBoxItems.Add 方法，并将要添加到列表的项作为参数传递给该方法。

你的代码应类似于以下代码示例。

```
...
for (int i = 0; i < results.Length; i++)
{
    if (results[i].Result == TestResult.Pass)
        passCount++;
    else
    {
        failCount++;
        reasonsList.Items.Add(results[i].ReasonForFailure);
    }
}
...
```

### 任务 6：测试解决方案

1. 生成应用程序并更正任何错误：
   - 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
2. 运行应用程序：
   - 在“调试”菜单上，单击“启动但不调试”。
3. 在 MainWindow 窗口中，单击“运行测试”。
   - 验证是否显示“成功”和“失败”消息。还要验证如果发生故障，是否在“失败”列表中显示一条消息。
4. 再次单击“运行测试”以模拟运行另一批测试并显示这些测试的结果。
5. 关闭应用程序，然后返回到 Visual Studio。

## 练习 3：使用类建模更复杂的类型

### 任务 1：打开 Classes 解决方案

- 在 E:\Labfiles\Lab 6\Ex3\Starter 文件夹中打开 Classes 解决方案：
  - 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - 在“打开项目”对话框中，移到 E:\Labfiles\Lab 6\Ex3\Starter 文件夹，单击 Classes.sln，然后单击“打开”。

### 任务 2：定义 StressTestCase 类

1. 在 TestHarness 项目中，显示 MainWindow.xaml 窗口：
   - 在“解决方案资源管理器”中，展开 TestHarness 项目，然后双击 MainWindow.xaml。

此项目是前两个练习中测试框架的扩展版本。除了模拟压力测试结果外，它还显示受测梁的详细信息。

2. 查看任务列表：
   - 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
   - 如果“任务列表”显示的是“用户任务”，在下拉列表框中单击“注释”。

3. 在任务列表中，找到“TODO - 添加 StressTestCase 类”任务，然后双击该任务。

4. 删除注释，然后添加代码以声明一个名为 StressTestCase 的公共类，并包含以下公共成员：
   - 一个名为 GirderMaterial 的 Material 对象。
   - 一个名为 CrossSection 的 CrossSection 对象。
   - 一个名为 LengthInMm 的整数。
   - 一个名为 HeightInMm 的整数。
   - 一个名为 WidthInMm 的整数。
   - 一个名为 TestCaseResult 的 TestCaseResult 对象。

你的代码应类似于以下代码示例。

```
...
public class StressTestCase
{
public Material GirderMaterial;
public CrossSection CrossSection;
public int LengthInMm;
public int HeightInMm;
public int WidthInMm;
public TestCaseResult TestCaseResult;
}
...
```

### 任务 3：向类添加参数化构造函数和默认构造函数

1. 在成员声明下方，为 StressTestCase 类添加一个接受以下参数的构造函数：
   - 一个名为 girderMaterial 的 Material 对象。
   - 一个名为 crossSection 的 CrossSection 对象。
   - 一个名为 lengthInMm 的整数。
   - 一个名为 heightInMm 的整数。
   - 一个名为 widthInMm 的整数。

在构造函数中，添加代码以将每个参数的值存储在相应的成员中。

提示：在构造函数中，为了清楚哪些项是成员变量、哪些项是参数，请对所有成员变量使用 this 关键字（表示当前对象）。

你的代码应类似于以下代码示例。

```
...
public StressTestCase(Material girderMaterial,
CrossSection crossSection,
int lengthInMm,
int heightInMm,
int widthInMm)
{
this.GirderMaterial = girderMaterial;
this.CrossSection = crossSection;
this.LengthInMm = lengthInMm;
this.HeightInMm = heightInMm;
this.WidthInMm = widthInMm;
}
...
```

2. 在构造函数之上，添加一个默认构造函数。

> 提示：默认构造函数是不接受任何参数并实现创建类默认实例功能的构造函数。

在默认构造函数中，使用参数化构造函数和以下表中显示的数据，以默认值初始化 StressTestCase 对象的成员。

| 参数名 | 值 |
| :--- | :--- |
| girderMaterial | Material.StainlessSteel |
| crossSection | CrossSection.IBeam |
| lengthInMm | 4000 |
| heightInMm | 20 |
| widthInMm | 15 |

> 提示：请记住，可以使用以下代码示例中的语法直接从一个构造函数调用另一个构造函数。

你的代码应类似于以下代码示例。

```
...
public TestCaseResult testCaseResult;
public StressTestCase()
{
    : this(Material.StainlessSteel, CrossSection.IBeam, 4000, 20, 15)
}
...
```

