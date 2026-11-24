

```
{
    this.resultEuclid.Content = String.Format("Euclid: {0}",
    // GCDAlgorithms.FindGCD Euclid(firstNumber,
    //     secondNumber, thirdNumber, fourthNumber));
    this.resultStein.Content = "N/A";
}
else if (sender == findGCDs) // Euclid for five integers
{
    this.resultEuclid.Content = String.Format("Euclid: {0}",
    // GCDAlgorithms.FindGCD Euclid(firstNumber,
    //     secondNumber, thirdNumber, fourthNumber, fifthNumber));
    this.resultStein.Content = "N/A";
}
...
```

- 10. 打开 GCDAlgorithmsTest.cs 文件：
  - • 在“解决方案资源管理器”中，双击 GCDAlgorithmsTest.cs。
- 11. 修改 FindGCD EuclidTest 和 FindGCD SteinTest 方法以使用新的方法签名。注释掉方法 FindGCD EuclidTest1、FindGCD EuclidTest2 和 FindGCD EuclidTest3。

你的代码应类似于以下代码示例。

```
[TestClass()]
public class GCDAlgorithmsTest
{
    ...

    [TestMethod()]
    public void FindGCD EuclidTest()
    {
        int a = 298467352;
        int b = 569484;
        long time;
        int expected = 4;
        int actual;
        actual = GCDAlgorithms.FindGCD Euclid(a, b, out time);
        Assert.AreEqual(expected, actual);
    }

    ...

    [TestMethod()]
    public void FindGCD SteinTest()
```

```
{
    int u = 298467352;
    int v = 569484;
    long time;
    int expected = 4;
    int actual = GCDAlgorithms.FindGCDStein(u, v, out time);
    Assert.AreEqual(expected, actual);
}
```

- 12. 生成解决方案并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 13. 运行 GreatestCommonDivisor 应用程序：
  - * 在“调试”菜单上，单击“开始调试”。

14. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击“查找 GCD（2 个整数）”。应显示结果 4。Euclid 算法报告的时间应大约是 Stein 算法时间的三倍。

注意：两个值之间的差异越大，Stein 算法相比于 Euclid 算法就越高效。如果有时间，请尝试使用不同的值进行实验。

- 15. 关闭 GreatestCommonDivisor 应用程序：
  - * 在“调试”菜单上，单击“停止调试”。
- 16. 打开“测试视图”窗口，如果未列出单元测试，则刷新显示：
  - a. 在“测试”菜单上，指向“Windows”，然后单击“测试视图”。
  - b. 在“测试视图”窗口中，单击“刷新”按钮。
- 17. 运行 FindGCDEuclidTest 和 FindGCDSteinTest 方法并验证测试是否成功运行：
  - a. 在“测试视图”窗口中，选择 FindGCDEuclidTest 和 FindGCDSteinTest 测试，右键单击，然后单击“运行选定内容”。
  - b. 在“测试结果”窗口中，验证测试是否通过。

## 练习 4：以图形方式显示结果

### 任务 1：打开启动项目

- • 在 E:\Labfiles\Lab 3\Ex4\ Starter 文件夹中打开 Charting 解决方案。

此解决方案包含练习 3 中代码的完整副本：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。
- b. 在“打开项目”对话框中，移到 E:\Labfiles\Lab 3\Ex4 \Starter 文件夹，单击 Charting.sln，然后单击“打开”。

### 任务 2：以图形方式显示算法计时

- 1. 打开 MainWindow.xaml.cs 文件：
  - • 在“解决方案资源管理器”中，双击 MainWindow.xaml.cs。
- 2. 在 FindGCD_Click 方法中，找到“调用 DrawGraph”注释，并添加对 DrawGraph 方法的调用，使用 timeEuclid 和 timeStein 变量作为参数。

你的代码应类似于以下代码示例。

```
...(sender == findGCD) // Euclid and Stein for two integers and graph
{
...
DrawGraph(timeEuclid, timeStein);
}...
...
```

- 3. 生成解决方案并更正任何错误：
  - • 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 4. 运行 GreatestCommonDivisor 应用程序：
  - • 在“调试”菜单上，单击“开始调试”。
- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击“查找 GCD（2 个整数）”。应显示结果 4。两种算法报告的时间应在窗口中以简单的条形图表示。

- 6. 关闭 GreatestCommonDivisor 应用程序：
  - • 在“调试”菜单上，单击“停止调试”。

### 任务 3：修改 DrawGraph 方法

- 1. 在 MainWindow 类中，找到 DrawGraph 方法并添加以下三个可选参数：
  - a. 一个名为 orientation 的参数，类型为 Orientation，默认值为 Orientation.Horizontal。
  - b. 一个名为 colorEuclid 的参数，类型为 string，默认值为 "Red"。
  - c. 一个名为 colorStein 的参数，类型为 string，默认值为 "Blue"。

你的代码应类似于以下代码示例。

```
...
private void DrawGraph(long euclidTime, long steinTime,
    Orientation orientation = Orientation.Horizontal,
    string colorEuclid = "Red",
    string colorStein = "Blue")
{
    ...
}
...
```

- 2. 在 DrawGraph 方法中，找到“使用可选 orientation 参数”注释，并删除 orientation 变量的现有声明。
- 3. 找到“使用可选 color 参数”注释，并修改 bEuclid 和 bStein 变量的赋值，以使用方法签名中的可选参数。为此，您需要使用 BrushConverter 类和 ConvertFromString 实例方法，如以下代码示例所示。

```
...
private void DrawGraph(long euclidTime, long steinTime,
    Orientation orientation = Orientation.Horizontal,
    string colorEuclid = "Red",
    string colorStein = "Blue")
{
    ...
```

```
BrushConverter bc = new BrushConverter();
Brush bEuclid = (Brush)bc.ConvertFromString(colorEuclid);
Brush bStein = (Brush)bc.ConvertFromString(colorStein);
...
```

- 4. 生成解决方案并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 5. 运行 GreatestCommonDivisor 应用程序：
  - * 在“调试”菜单上，单击“开始调试”。
- 6. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击“查找 GCD（2 个整数）”。图形应与之前一样显示，只不过 DrawGraph 方法调用现在使用默认参数值，图形显示为一对红色和蓝色的垂直条。
- 7. 关闭 GreatestCommonDivisor 应用程序：
  - * 在“调试”菜单上，单击“停止调试”。

### 任务 4：修改调用 DrawGraph 方法的代码

- 1. 打开 MainWindow.xaml.cs 文件：
  - * 在“解决方案资源管理器”中，双击 MainWindow.xaml.cs。
- 2. 在 FindGCD_Click 方法中，找到“修改对 DrawGraph 的调用以使用可选参数”注释，并按以下方式修改 DrawGraph 方法调用以使用 orientation、colorEuclid 和 colorStein 可选参数：
  - a. orientation—设置为 chartOrientation 列表框的选定值。
  - b. colorEuclid—设置为 euclidColor 列表框的选定项。
  - c. colorStein—设置为 steinColor 列表框的选定项。

这些列表框已包含在用户界面中；它们出现在窗口的左下部分。用户可以在这些列表框中选择值以更改所显示图形的外观。
你的代码应类似于以下代码示例。

```
...
if (sender == findGCD) // Euclid and Stein for two integers and graph
{
    ...

    // Get the preferred colors and orientation
    string selectedEuclidColor =
        ((ListBoxItem)this.euclidColor.SelectedItem).
        Content.ToString();
    string selectedSteinColor =
        ((ListBoxItem)this.steinColor.SelectedItem).
        Content.ToString();

    Orientation orientation;
    if (this.chartOrientation.SelectedIndex == 0)
        orientation = Orientation.Vertical;
    else
        orientation = Orientation.Horizontal;

    DrawGraph(timeEuclid, timeStein, orientation: orientation,
        colorStein: selectedSteinColor,
        colorEuclid: selectedEuclidColor);
}
...
```

- 3. 生成解决方案并更正任何错误：
  - * 在“生成”菜单上，单击“生成解决方案”。更正任何错误。
- 4. 运行 GreatestCommonDivisor 应用程序：
  - * 在“调试”菜单上，单击“开始调试”。
- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484
- 6. 在 Euclid 列表框中选择 Green，在 Stein 列表框中选择 Black，在 Orientation 框中选择 Horizontal，然后单击“查找 GCD（2 个整数）”。图形应以指定的颜色和方向显示。
- 7. 关闭 GreatestCommonDivisor 应用程序：
  - * 在“调试”菜单上，单击“停止调试”。

