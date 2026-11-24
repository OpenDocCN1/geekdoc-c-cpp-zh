

- 4. 向 `TestStatistics` 结构体添加名为 `IncrementTests` 的方法。该方法应接受名为 `success` 的布尔参数，但不返回值。向方法中添加代码以执行以下任务：

  - a. 递增 `numberOfTestsPerformed` 成员。

  - b. 如果 `success` 参数为 false，则递增 `numberOfFailures` 成员。

你的代码应类似于以下代码示例。

```
public struct TestStatistics
{
    ...
    private int numberOfFailures;

    public void IncrementTests(bool success)
    {
        numberOfTestsPerformed++;
        if (success)
            numberOfFailures++;
    }
}
```

- 5. 在 `IncrementTests` 方法下方，添加名为 `GetNumberOfTestsPerformed` 的方法。该方法不应接受任何参数，并应返回一个整数值。向方法中添加代码以返回 `numberOfTestsPerformed` 成员的值。

你的代码应类似于以下代码示例。

```
public struct TestStatistics
{
    ...
    public int GetNumberOfTestsPerformed()
    {
        return numberOfTestsPerformed;
    }
}
```

- 6. 在 `GetNumberOfTestsPerformed` 方法下方，添加名为 `GetNumberOfFailures` 的方法。该方法不应接受任何参数，并应返回一个整数值。向方法中添加代码以返回 `numberOfFailures` 成员的值。

你的代码应类似于以下代码示例。

```
public struct TestStatistics
{
    ...
    public int GetNumberOfFailures()
    {
        return numberOfFailures;
    }
}
```

- 7. 在 `GetNumberOfFailures` 方法下方，添加名为 `ResetCounters` 的内部方法。该方法不应接受任何参数且不返回值。向方法中添加代码以将 `numberOfFailures` 和 `numberOfTestsPerformed` 成员都设置为零。

你的代码应类似于以下代码示例。

```
public struct TestStatistics
{
    ...
    internal void ResetCounters()
    {
        numberOfFailures = 0;
        numberOfTestsPerformed = 0;
    }
}
```

- 8. 生成项目并更正任何错误：

  - • 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

## Task 3: 修改 StressTestCase 类以包含 TestStatistics 对象

- 1. 在任务列表中，找到“向 StressTestCase 类添加 TestStatistics 字段和方法”任务，然后双击此任务。此任务位于 StressTestCase 类中。

- 2. 删除“向 StressTestCase 类添加 TestStatistics 字段和方法”注释，然后声明一个新的私有静态成员，类型为 TestStatistics，名为 statistics。

你的代码应类似于以下代码示例。

```
public class StressTestCase
{
    ...
    private TestCaseResult? testCaseResult;
    private static TestStatistics statistics;
    ...
}
```

- 3. 在 statistics 成员声明下方，添加名为 GetStatistics 的公共静态方法。该方法不应接受任何参数，但应返回一个 TestStatistics 对象。向方法中添加代码以返回 statistics 成员的值。

你的代码应类似于以下代码示例。

```
public class StressTestCase
{
    ...
    private static TestStatistics statistics;
    public static TestStatistics GetStatistics()
    {
        return statistics;
    }
    ...
}
```

- 4. 在 GetStatistics 方法下方，添加名为 ResetStatistics 的公共静态方法。该方法不应接受任何参数且不应返回值。向方法中添加代码以在 statistics 成员上调用 ResetCounters 方法。

你的代码应类似于以下代码示例。

```
public class StressTestCase
{
    ...
    public static TestStatistics GetStatistics()
    {
        return statistics;
    }

    public static void ResetStatistics()
    {
        statistics.ResetCounters();
    }
    ...
}
```

- 5. 在任务列表中，找到“更新 PerformStressTest 方法以处理统计信息”任务，然后双击此任务。此方法位于 StressTestCase 类中。

- 6. 删除“更新 PerformStressTest 方法以处理统计信息”注释，并在 PerformStressTest 方法中添加代码，以在测试通过或失败时在 statistics 成员上调用 IncrementTests 方法。如果测试通过，请将 true 值指定为 IncrementTests 方法的参数。如果测试失败，请将 false 值指定为 IncrementTests 方法的参数。

你的代码应类似于以下代码示例。

```
public void PerformStressTest()
{
    ...
    if (Utility.rand.Next(10) == 9)
    {
        ...
        tcr.reasonForFailure = failureReasons[Utility.rand.Next(5)];
        statistics.IncrementTests(false);
    }
    else
    {
        tcr.result = TestResult.Pass;
        statistics.IncrementTests(true);
    }
    ...
}
```

## Task 4: 在用户界面中显示统计信息

- 1. 在任务列表中，找到“更新 UI 以显示统计信息”任务，然后双击此任务。此任务位于 MainWindow 类中，在 doTests_Click 方法的末尾。

- 2. 在 doTests_Click 方法的末尾，删除注释并添加代码以执行以下任务：

  - a. 创建一个名为 statistics 的新 TestStatistics 对象。使用调用 StressTestCase GetStatistics 方法所返回的值初始化该对象。

  - b. 在 statisticsLabel1 标签中，显示消息“测试数量: <tests>, 失败数量: <failures>”，其中 tests 是已执行的测试数量，failures 是失败的测试数量。

**提示:** 设置 Label 控件的 Content 属性以在该控件中显示消息。

  - c. 在 statistics 对象上调用 IncrementTests 方法，并传递 true 作为参数。

  - d. 在 StressTestCase 对象上调用静态 GetStatistics 方法，并将结果存储在 statistics 变量中。

  - e. 在 statisticsLabel2 标签中，显示消息“测试数量: <tests>, 失败数量: <failures>”，其中 tests 是已执行的测试数量，failures 是失败的测试数量。

**注意:** 这演示了按值传递或返回的原则。当代码首次调用 GetStatistics 方法时，会从 StressTestCase 对象返回一个值的副本。因此，当代码调用 IncrementTests 方法时，更新是在副本值上执行，而不是在原始值上执行。当第二次调用 GetStatistics 方法时，会检索原始值的另一个副本；因此，两个标签将显示相同的值。

你的代码应类似于以下代码示例。

```
private void doTests_Click(object sender, RoutedEventArgs e)
{
    ...
    TestStatistics statistics = StressTestCase.GetStatistics();
    statisticsLabel1.Content = string.Format(
        "Number of tests: {0}, Failures: {1}",
        statistics.GetNumberOfTestsPerformed(),
        statistics.GetNumberOfFailures());
    statistics = StressTestCase.GetStatistics();
    statisticsLabel2.Content = string.Format(
        "Number of tests: {0}, Failures: {1}",
        statistics.GetNumberOfTestsPerformed(),
        statistics.GetNumberOfFailures());
}
```

## Task 5: 测试解决方案

- 1. 生成解决方案并更正任何错误：

  - • 在“生成”菜单上，单击“生成解决方案”。更正任何错误。

- 2. 运行应用程序：

  - • 在“调试”菜单上，单击“启动不调试”。

- 3. 在 MainWindow 窗口中，单击“运行压力测试”，然后检查统计标签，两个标签都应显示相同的值。

- 4. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

## Task 6: 检查并运行 TestStatistics 类的单元测试

- 1. 在任务列表中，找到“检查并运行单元测试”任务，然后双击此任务。此任务位于 StressTestClass_TestStatisticsTest 文件中。

- 2. 检查 GetNumberOfFailuresTest 方法。
   此方法创建一个名为 target 的新 TestStatistics 对象，然后两次调用 IncrementTests 方法，传递 false 作为参数。然后，该方法从 TestStatistics 对象中检索失败数量，并使用 Assert 语句验证该值是否正确。

- 3. 检查 GetNumberOfTestsPerformed 方法。
   此方法创建一个名为 target 的新 TestStatistics 对象，然后三次调用 IncrementTests 方法。然后，该方法从 TestStatistics 对象中检索已执行的测试数量，并使用 Assert 语句验证该值是否正确。

- 4. 检查 IncrementTestsTest 方法。
   此方法创建一个名为 target 的 TestStatistics 对象，然后在该对象上四次调用 IncrementTests 方法。然后，该方法从 target 对象中检索已执行的测试数量，并使用 Assert 语句验证该值是否正确。

- 5. 运行解决方案中的所有测试，然后验证所有测试都成功执行：

  - a. 在“测试”菜单上，指向“运行”，然后单击“解决方案中的所有测试”。

  - b. 等待测试运行，并在“测试结果”窗口中验证所有测试都通过。

