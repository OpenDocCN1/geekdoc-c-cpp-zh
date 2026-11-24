

- 3. 在 FindGCDEuclid 方法开始处，添加代码将 time 参数初始化为零，创建名为 sw 的新 Stopwatch 对象，并启动计时器。

Stopwatch 类适用于对代码进行计时。Start 方法启动内部计时器。随后，您可以使用 Stop 方法停止计时器，并通过查询 ElapsedMilliseconds 或 ElapsedTicks 属性来确定启动和停止计时器之间的间隔时长。

- 4. 在 FindGCDEuclid 方法结束处，在 return 语句之前，添加代码停止 Stopwatch 对象，并将 time 参数设置为 Stopwatch 对象的经过滴答数。

- 5. 注释掉其他 FindGCDEuclid 方法重载。

- 6. 修改 FindGCDStein 方法以包含 time 输出参数，并添加代码记录每个方法运行所需的时间。请注意，FindGCDStein 方法包含两个 return 语句，您应在每个语句之前记录时间。

- 7. 打开 MainWindow.xaml.cs 文件。

- 8. 在 FindGCD_Click 方法中，修改对 FindGCDEuclid 方法和 FindGCDStein 方法的每个调用，以使用更新的方法签名，如下所示：

  - a. 对于调用欧几里得算法，创建名为 timeEuclid 的 long 变量。
  - b. 对于调用 Stein 算法，创建名为 timeStein 的 long 变量。
  - c. 按以下代码示例所示格式化标签中显示的结果。

```
[Euclid]
Euclid: result, Time (ticks): result

[Stein]
Stein: result, Time (ticks): result
```

- 9. 注释掉调用 FindGCDEuclid 方法重载版本的代码。

- 10. 打开 GCDAlgorithmsTest.cs 文件。

- 11. 修改 FindGCDEuclidTest 和 FindGCDSteinTest 方法以使用新的方法签名。注释掉 FindGCDEuclidTest1、FindGCDEuclidTest2 和 FindGCDEuclidTest3 方法。

- 12. 生成解决方案并纠正任何错误。

- 13. 运行 GreatestCommonDivisor 应用程序。

- 14. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击 Find GCD (2 Integers)。应显示结果 4。欧几里得算法报告的时间应大约是 Stein 算法时间的三倍。

注意：两个值之间的差异越大，Stein 算法相对于欧几里得算法就越高效。如果有时间，请尝试使用不同的值进行实验。

- 15. 关闭 GreatestCommonDivisor 应用程序。

- 16. 打开 Test View 窗口，如果未列出单元测试，请刷新显示。

- 17. 运行 FindGCDEuclidTest 和 FindGCDSteinTest 方法，并验证测试是否成功运行。

## 练习 4：以图形方式显示结果

在本练习中，您将向应用程序添加一个方法，该方法使用条形图以图形方式显示结果。该方法的参数是两个耗时、图表的方向以及用于显示条形的颜色。图表方向和颜色参数将是可选参数。默认值将生成一个垂直条形图，第一个值为红色条形，第二个值为蓝色条形。

### 场景

您希望使用简单且可自定义的条形图以图形方式显示计时比较结果。

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 以图形方式显示算法计时。
- 3. 修改 DrawGraph 方法。
- 4. 修改调用 DrawGraph 方法的代码。

### 任务 1：打开入门项目

- 打开 E:\\Labfiles\\Lab 3\\Ex4\\Starter 文件夹中的 Charting 解决方案。

此解决方案包含练习 3 中代码的完整副本。

### 任务 2：以图形方式显示算法计时

- 1. 打开 MainWindow.xaml.cs 文件。

- 2. 在 FindGCD_Click 方法中，找到 Call DrawGraph 注释，并添加对 DrawGraph 方法的调用，使用 timeEuclid 和 timeStein 变量作为参数。

- 3. 生成解决方案并纠正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序。

- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击 Find GCD (2 Integers)。应显示结果 4。两种算法报告的时间应在窗口中以简单的条形图表示。

- 6. 关闭 GreatestCommonDivisor 应用程序。

### 任务 3：修改 DrawGraph 方法

- 1. 在 MainWindow 类中，找到 DrawGraph 方法并添加以下三个可选参数：

  - a. 一个名为 orientation 的参数，类型为 Orientation，默认值为 Orientation.Horizontal。
  - b. 一个名为 colorEuclid 的参数，类型为 string，默认值为 "Red"。
  - c. 一个名为 colorStein 的参数，类型为 string，默认值为 "Blue"。

- 2. 在 DrawGraph 方法中，找到 Use optional orientation parameter 注释，并删除 orientation 变量的现有声明。

- 3. 找到 Use optional color parameters 注释，并修改 bEuclid 和 bStein 变量的赋值，以使用方法签名中的可选参数。为此，您需要使用 BrushConverter 类和 ConvertFromString 实例方法，如以下代码示例所示。

```
...
private void DrawGraph(long euclidTime, long steinTime,
                         Orientation orientation = Orientation.Horizontal,
                         string colorEuclid = "Red",
                         string colorStein = "Blue")
{
    ...
    BrushConverter bc = new BrushConverter();
    Brush bEuclid = (Brush)bc.ConvertFromString(colorEuclid);
    Brush bStein = (Brush)bc.ConvertFromString(colorStein);
    ...
}
...
```

- 4. 生成解决方案并纠正任何错误。

- 5. 运行 GreatestCommonDivisor 应用程序。

- 6. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484，然后单击 Find GCD (2 Integers)。图表应与之前一样显示，只不过 DrawGraph 方法调用现在使用默认参数值，图表显示为一对红色和蓝色垂直条形。

- 7. 关闭 GreatestCommonDivisor 应用程序。

### 任务 4：修改调用 DrawGraph 方法的代码

- 1. 打开 MainWindow.xaml.cs 文件。

- 2. 在 FindGCD_Click 方法中，找到 Modify the call to DrawGraph to use the optional parameters 注释，并按以下方式修改 DrawGraph 方法调用以使用 orientation、colorEuclid 和 colorStein 可选参数：

  - a. orientation—设置为 chartOrientation 列表框的选定值。
  - b. colorEuclid—设置为 euclidColor 列表框的选定项。
  - c. colorStein—设置为 steinColor 列表框的选定项。

这些列表框已包含在用户界面中；它们出现在窗口的左下角。用户可以选择这些列表框中的值以更改显示图表的外观。

- 3. 生成解决方案并纠正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序。

- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在前两个框中键入值 298467352 和 569484

- 6. 在 Euclid 列表框中选择绿色，在 Stein 列表框中选择黑色，在 Orientation 框中选择水平，然后单击 Find GCD (2 Integers)。图表应使用指定的颜色和方向显示。

- 7. 关闭 GreatestCommonDivisor 应用程序。

## 练习 5：求解联立方程（可选）

在本练习中，您将编写一个方法来求解带有四个变量（w、x、y 和 z）的联立线性方程。您将使用 WPF 应用程序获取用户输入（w、x、y 和 z 的系数以及四个方程的结果）以模拟设备捕获的数据，并调用该方法。该方法将使用高斯消元法（求解联立线性方程的一种知名算法）生成 w、x、y 和 z 的解，并将其作为数组返回。WPF 应用程序随后将显示这些值。

### 场景

Fabrikam, Inc. 生产的一种工程应用程序的关键要求是能够根据各种测量设备捕获的部分数据求解联立线性方程。

假设您需要根据以下代码示例中的方程求解 x、y 和 z 的值。

| 2x + y - z = 8 | (方程 E1) |
| -3x - y + 2z = -11 | (方程 E2) |
| -2x + y + 2z = -3 | (方程 E3) |

求解这些方程的方法（称为高斯消元法）步骤如下。

- 1. 从方程 E2 和 E3 中消元 x：

  - 要从 E2 中消元 x，请计算 (3 + 2) × E1 + E2

    E2 中 x 的系数是 E1 中 x 系数的 -(3 + 2) 倍，因此将 E1 乘以 (3 + 2) 并加上 E2 可从 E2 中消去 x。

  - 要从 E3 中消去 x，请计算 E1 + E3

