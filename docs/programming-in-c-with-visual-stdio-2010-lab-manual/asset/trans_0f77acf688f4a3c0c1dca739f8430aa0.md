
## Lab 7: 封装数据和方法

## 练习 1: 隐藏数据成员

### 任务 1: 打开 StressTesting 解决方案

- 1. 以 Student 身份使用密码 Pa$$w0rd 登录到 10266A-GEN-DEV 虚拟机。
- 2. 打开 Microsoft Visual Studio 2010：
    - 单击“开始”，指向“所有程序”，单击 Microsoft Visual Studio 2010，然后再次单击 Microsoft Visual Studio 2010。
- 3. 打开 E:\Labfiles\Lab 7\Ex1\Starter 文件夹中的 StressTesting 解决方案：
    - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
    - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 7\Ex1\Starter 文件夹，单击 StressTesting.sln，然后单击“打开”。

### 任务 2: 将 StressTestCase 类中的字段声明为私有

- 1. 查看任务列表：
    - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
    - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。
- 2. 在任务列表中，找到“TODO - 修改 StressTestCase 类以使成员为私有”任务，然后双击此任务。此任务位于 StressTestCase 类中。
- 3. 在 StressTestCase 类中，删除“TODO - 修改 StressTestCase 类以使成员为私有”注释，然后修改每个字段定义以使所有字段都为私有。

你的代码应类似于以下代码示例。

```
...
```

```
/// <summary>
/// Girders material type (enumeration type)
/// </summary>
private Material girderMaterial;

/// <summary>
/// Girders cross-section (enumeration type)
/// </summary>
private CrossSection crossSection;

/// <summary>
/// Girders Length in millimeters
/// </summary>
private int lengthInMm;

/// <summary>
/// Girders height in millimeters
/// </summary>
private int heightInMm;

/// <summary>
/// Girders width in millimeters
/// </summary>
private int widthInMm;

/// <summary>
/// Details of test result (structure type)
/// Made nullable
/// </summary>
private TestCaseResult? testCaseResult;
...
```

### 任务 3: 生成项目并更正错误

- 1. 生成项目，然后查看错误列表。

项目应生成失败，因为测试 harness 项目中 `doTests_Click` 方法中的代码尝试访问现在为私有的 `StressTestCase` 类中的字段：

- a. 在“生成”菜单上，单击“生成解决方案”。
- b. 如果错误列表未自动显示，在“视图”菜单上，单击“错误列表”。
- c. 如果错误列表未显示错误，在错误列表窗格中，单击“错误”。

- 2. 注释掉导致错误列表中显示的错误的代码。这些错误是由 doTests_Click 方法中的六条语句引起的：

- a. 在错误列表中，双击第一个错误。此错误位于 StressTest 测试 harness 解决方案中，在 MainWindow.xaml.cs 文件中。

- b. 在 MainWindow 类中，在 doTests_Click 方法中，注释掉引发错误的六行代码。

你的代码应类似于以下代码示例。

```
...
private void doTests_Click(object sender, RoutedEventArgs e)
{
    ...
    //Material m = stc.girderMaterial;
    //CrossSection c = stc.crossSection;
    //int l = stc.lengthInMm;
    //int h = stc.heightInMm;
    //int w = stc.widthInMm;
    //tcr = stc.testCaseResult.Value;
    stc.PerformStressTest();
    ...
}
...
```

### 任务 4: 更新单元测试以解决错误

- 1. 在“生成”菜单上，单击“生成解决方案”。仍应有一些错误。剩余错误位于单元测试项目中。

- 2. 在任务列表中，找到“TODO - 更新单元测试以解决错误”任务，然后双击此任务。此任务位于 StressTestCaseTest 单元测试类中。

- 3. 在 StressTestCaseConstructorTest 方法中，注释掉引起错误的五个 Assert 语句。

你的代码应类似于以下代码示例。

```
...
public void StressTestCaseConstructorTest()
{
    ...
    //Assert.AreEqual(Material.Composite, target.girderMaterial);
    //Assert.AreEqual(CrossSection.CShaped, target.crossSection);
```

```
//Assert.AreEqual(5000, target.lengthInMm);
//Assert.AreEqual(32, target.heightInMm);
//Assert.AreEqual(18, target.widthInMm);
}
...
```

- 4. 通过执行以下任务更新方法，以验证构造的对象包含正确的成员值：

> 提示：你无法直接访问成员数据，因为你刚刚声明了私有成员。ToString 方法返回包含成员数据的对象的字符串表示形式。

- a. 在实例化目标对象之前，声明一个名为 expected 的新字符串，并用表示测试预期结果的以下数据填充该字符串。

```
Material: Composite, CrossSection: CShaped, Length: 5000mm, Height: 32mm, Width: 18mm, No Stress Test Performed
```

你的代码应类似于以下代码示例。

```
public void StressTestCaseConstructorTest()
{
...
string expected = "Material: Composite, CrossSection: CShaped,
Length: 5000mm, Height: 32mm, Width: 18mm, No Stress Test Performed";
StressTestCase target = new StressTestCase(
crossSection,
lengthInMm,
heightInMm,
widthInMm);
...
}
```

- b. 在方法末尾，添加一个 Assert 语句，检查 expected 字符串是否与 target.ToString 方法的输出匹配。

你的代码应类似于以下代码示例。

```
public void StressTestCaseConstructorTest()
{
    ...
    StressTestCase target = new StressTestCase(
        girderMaterial,
        crossSection,
        lengthInMm,
        heightInMm,
        widthInMm);
    ...
    Assert.AreEqual(expected, target.ToString());
}
```

- 5. 通过执行以下任务更新 `StressTestCaseConstructorTest1` 方法并解决错误：

- a. 注释掉五个现有的 `Assert` 语句。

- b. 在方法创建 `target` 对象之前，创建一个包含默认 `StressTestCase` 类预期结果的新字符串。此字符串与前一个测试期望的字符串相同。

- c. 在方法末尾，添加一个 `Assert` 语句，检查 expected 字符串是否与 `target.ToString` 方法的输出匹配。

你的代码应类似于以下代码示例。

```
public void StressTestCaseConstructorTest1()
{
    string expected = "Material: StainlessSteel, CrossSection: IBeam, Length: 400mm, Height: 20mm, Width: 15mm, No Stress Test Performed";
    StressTestCase target = new StressTestCase();
    //Assert.AreEqual(Material.StainlessSteel, target.girderMaterial);
    //Assert.AreEqual(CrossSection.IBeam, target.crossSection);
    //Assert.AreEqual(4000, target.lengthInMm);
    //Assert.AreEqual(20, target.heightInMm);
    //Assert.AreEqual(15, target.widthInMm);
    Assert.AreEqual(expected, target.ToString());
}
```

- 6. 重新生成解决方案并更正任何错误：

- * 在 **“生成”** 菜单上，单击 **“生成解决方案”**。

- 7. 运行解决方案中的所有测试，然后验证所有测试都成功执行：

- a. 在 **“测试”** 菜单上，指向 **“运行”**，然后单击 **“解决方案中的所有测试”**。

- b. 等待测试运行，并在“测试结果”窗口中，验证所有测试都通过。

## 练习 2: 使用静态成员共享数据

### 任务 1: 打开 StressTesting 解决方案

- 打开 E:\Labfiles\Lab 7\Ex2\Starter 文件夹中的 StressTesting 解决方案。此解决方案包含 StressTestCase 类的副本，其中公共属性已设为私有：
    - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
    - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 7\Ex2\Starter 文件夹，单击 StressTesting.sln，然后单击“打开”。

### 任务 2: 创建结构体以保存成功和失败的次数

- 1. 查看任务列表：
    - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
    - b. 如果“任务列表”显示用户任务，在下拉列表框中单击“注释”。

- 2. 在任务列表中，找到“TODO - 创建 TestStatistics 结构体”任务，然后双击此任务。此任务位于 StressTestCase 类中。

- 3. 删除“TODO - 创建 TestStatistics 结构体”注释，然后定义一个名为 TestStatistics 的新公共结构体，该结构体具有以下私有成员：

    - a. 一个名为 numberOfTestsPerformed 的整数。
    - b. 一个名为 numberOfFailures 的整数。

你的代码应类似于以下代码示例。

```
... public struct TestStatistics
{
    private int numberOfTestsPerformed;
    private int numberOfFailures;
}
```
