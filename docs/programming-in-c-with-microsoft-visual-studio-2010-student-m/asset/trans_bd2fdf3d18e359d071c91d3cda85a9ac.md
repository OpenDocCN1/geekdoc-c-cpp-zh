

4. 添加代码以遍历 `stressTestCases` 数组中的 `StressTestCase` 对象。对于每个 `StressTestCase` 对象，添加代码以执行以下任务：
- a. 将 `currentTestCase` 对象设置为引用 `StressTestCase` 对象。
- b. 在 currentTestCase 对象上调用 currentTestCase.PerformStressTest 方法。
- c. 将 currentTestCase 对象添加到窗口中显示的 testList 列表。
- d. 调用 currentTestCase.GetStressTestResult 方法，并将结果存储在 currentTestResult 对象中。
- e. 向窗口中显示的 resultList 列表框添加一个字符串。该字符串应由 currentTestResult.Result 值和 currentTestResult.ReasonForFailure 消息组成。
- 你的代码应类似于以下代码示例。

```
for (int i = 0; i < stressTestCases.Length; i++)
{
    currentTestCase = stressTestCases[i];
    currentTestCase.PerformStressTest();
    testList.Items.Add(currentTestCase);
    currentTestResult = currentTestCase.GetStressTestResult();
    resultList.Items.Add(currentTestResult.Result + " " +
    currentTestResult.ReasonForFailure);
}
...
```

## 任务 8: 测试解决方案

- 1. 生成解决方案并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 2. 运行应用程序：
  - * 在“调试”菜单上，单击“启动不调试”。
- 3. 在 MainWindow 窗口中，单击“运行压力测试”。
  验证“Girder Tested”列表包含不同的梁组成列表，且“Results”列表包含一系列测试结果。
- 4. 再次单击“运行压力测试”。您应该会看到不同的一组结果。

- 5. 关闭应用程序，然后返回到 Visual Studio

## 任务 9: 检查并运行单元测试

- 1. 在任务列表中，找到“TODO - 检查并运行单元测试”任务，然后双击此任务。此任务位于 StressTestCaseTest 类中。

- 2. 检查 StressTestCaseConstructorTest 方法。
  此方法使用带参数的构造函数创建一个使用定义值的新 StressTestCase 对象。然后，该方法使用一系列 Assert 语句来确保创建的对象的属性与传递给构造函数的值匹配。

- 3. 检查 StressTestCaseConstructorTest1 方法。
  此方法使用默认构造函数创建一个新的 StressTestCase 对象，不传递任何参数。然后，该方法使用一系列 Assert 语句来确保创建的对象的属性与预期的默认值匹配。

- 4. 检查 GetStressTestResultTest 方法。
  此方法创建一个新的 StressTestCase 对象，然后通过调用 StressTestCase.GetStressTestResult 方法检索一个 TestCaseResult 对象。然后，测试方法使用 Assert 语句来确保 TestCaseResult.Result 和 TestCaseResult.ReasonForFailure 属性包含预期的值。

- 5. 检查 PerformStressTestTest 方法。
  此方法创建一个 StressTestCase 对象，调用 PerformStressTest 方法，然后检索 TestCaseResult 对象。然后，该方法检查如果测试失败，TestCaseResult.ReasonForFailure 成员是否包含一些文本。如果测试通过，该方法使用 Assert 语句验证 ReasonForFailure 成员是否不包含任何数据。该方法迭代 30 次。

- 6. 检查 ToStringTest 方法。
  此方法创建一个默认的 StressTestCase 对象，然后验证该对象的 ToString 方法是否返回包含正确详细信息的字符串。

- 7. 运行解决方案中的所有测试，并验证所有测试是否均已成功执行：
  - a. 在“生成”菜单上，单击“生成解决方案”。
  - b. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。
  - c. 等待测试运行，并在“测试结果”窗口中验证所有测试是否均已通过。

## 练习 4: 使用可为 null 的结构

### 任务 1: 打开 NullableStructs 解决方案

- * 在 E:\Labfiles\Lab 6\Ex4\Starter 文件夹中打开 NullableStructs 解决方案：
  - a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
  - b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 6\Ex4\Starter 文件夹，单击 NullableStructs.sln，然后单击“打开”。

### 任务 2: 修改 TestCaseResult 字段以使其可为 null

- 1. 查看任务列表：
  - a. 如果任务列表不可见，在“视图”菜单上，单击“任务列表”。
  - b. 如果“任务列表”显示的是用户任务，在下拉列表框中单击“注释”。
- 2. 在任务列表中，找到“TODO - 使 TestCaseResult 可为 null”任务，然后双击此任务。此任务位于 StressTestTypes 类中。
- 3. 删除注释，然后修改 TestCaseResult 成员定义以允许其存储 null 值。

你的代码应类似于以下代码示例。

```
...
public TestCaseResult? TestCaseResult;
...
```

### 任务 3: 修改带参数的构造函数以初始化 TestCaseResult 成员

- • 在 StressTestCase 带参数的构造函数中，删除注释“TODO - 将 TestCaseResult 初始化为 null”，然后添加代码以将 TestCaseResult 成员初始化为 null。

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
this.TestCaseResult = null;
}
...
```

### 任务 4: 修改 PerformStressTest 方法

- 1. 在 PerformStressTest 方法中，删除注释“TODO - 更新 PerformStressTest 方法并使用可为 null 的类型”，然后添加代码以声明名为 currentTestCase 的新 TestCaseResult 变量。

你的代码应类似于以下代码示例。

```
...
public void PerformStressTest()
{
TestCaseResult currentTestCase = new TestCaseResult();
// List of possible reasons for a failure.
string[] failureReasons = { "Fracture detected",
...
}
...
```

- 2. 修改 if 语句以执行以下任务：

- a. 在所有情况下，修改 `currentTestCase` 对象，而不是 `TestCaseResult` 成员。
- b. 在 if 块的末尾，将 `currentTestCase` 对象分配给 `TestCaseResult` 成员。

你的代码应类似于以下代码示例。

```
...
public void PerformStressTest()
{
    ...
    if (Utility.rand.Next(10) == 9)
    {
        currentTestCase.Result = TestResult.Fail;
        currentTestCase.ReasonForFailure =
            failureReasons[Utility.rand.Next(5)];
        TestCaseResult = currentTestCase;
    }
    ...
}
...
```

- 3. 修改 else 块以执行以下任务：

- a. 修改 `currentTestCase` 对象，而不是 `TestCaseResult` 成员。
- b. 在 if 块的末尾，将 `currentTestCase` 对象存储在 `TestCaseResult` 成员中。

你的代码应类似于以下代码示例。

```
...
public void PerformStressTest()
{
    ...
    else
    {
        currentTestCase.Result = TestResult.Pass;
        TestCaseResult = currentTestCase;
    }
    ...
}
...
```

### 任务 5: 修改 GetStressTestResult 方法

- • 在 GetStressTestResult 方法中，修改方法定义以返回可为 null 的 TestCaseResult 值。

你的代码应类似于以下代码示例。

```
...
public TestCaseResult? GetStressTestResult()
{
    ...
}
...
```

### 任务 6: 修改 GetStressTestResult 方法调用

- 1. 在任务列表中，找到“TODO - 修改对 GetStressTestResult 方法的调用以处理 null”任务，然后双击此任务。

- 2. 删除注释，然后修改代码以创建名为 currentTestResult 的可为 null 的 TestCaseResult 对象。

你的代码应类似于以下代码示例。

```
...
StressTestCase currentStressTest;
TestCaseResult? currentTestResult;
for (int i = 0; i < stressTestCases.Length; i++)
{...

```

- 3. 在 for 块中，在从 currentStressTest.GetStressTestResult 方法检索 currentTestResult 对象的值后，添加代码以检查 currentTestResult 对象是否包含值。如果存在值，请向 resultList 列表框添加一个字符串，该字符串包含 StressTestResult Result 和 ReasonForFailure 属性。

你的代码应类似于以下代码示例。

```
...
for (int i = 0; i < stressTestCases.Length; i++)
{
    currentStressTest = stressTestCases[i];
    currentStressTest.PerformStressTest();
    testList.Items.Add(currentStressTest.ToString());
    currentTestResult = currentStressTest.GetStressTestResult();
    if (currentTestResult.HasValue)
    {

```
