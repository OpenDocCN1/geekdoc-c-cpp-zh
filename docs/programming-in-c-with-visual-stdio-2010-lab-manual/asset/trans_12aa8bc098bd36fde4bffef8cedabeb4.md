

- 2. 打开 Visual Studio 2010。
- 3. 从 E:\Labfiles\Lab 3\Snippets 文件夹导入代码片段。
- 4. 打开 E:\Labfiles\Lab 3\Ex1\Starter 文件夹中的 Euclid 解决方案。

### 任务 2：实现欧几里得算法

- 1. 在 Visual Studio 中，查看任务列表。

- 2. 使用“任务列表”窗口导航到“TODO Exercise 1, Task 2”任务。该任务位于 GCDAlgorithms.cs 文件中。

- 3. 在 GCDAlgorithms 类中，删除“TODO Exercise 1, Task 2”注释，并声明一个名为 FindGCDEuclid 的公共静态方法。该方法应接受名为 a 和 b 的两个整数参数，并返回一个整数值。

- 4. 在 FindGCDEuclid 方法中，添加代码，使用欧几里得算法计算并返回参数 a 和 b 指定的值的最大公约数。
欧几里得算法的工作原理如下：
- a. 如果 a 为零，则 a 和 b 的最大公约数为 b。
- b. 否则，反复用 a 减去 b（当 a 大于 b 时）或用 b 减去 a（当 b 大于 a 时），直到 b 为零。
- c. 两个原始参数的最大公约数是 a 中的新值。

### 任务 3：测试 FindGCDEuclid 方法

- 1. 使用“任务列表”窗口导航到“TODO Exercise 1, Task 3”任务。该任务位于 MainWindow.xaml.cs 文件中。这是用于测试 FindGCDEuclid 方法并显示结果的 WPF 窗口的代码隐藏文件。

- 2. 删除“TODO Exercise 1, Task 3”注释，添加代码以调用 GCDAlgorithms 类的静态 FindGCDEuclid 方法，并在 resultEuclid 标签控件中显示结果。在方法调用中，使用 firstNumber 和 secondNumber 变量作为参数（这些变量包含用户在 WPF 窗口中输入的值）。最后，结果应按以下代码示例所示格式化。

```
Euclid : result
```

**提示：** 设置标签控件的 Content 属性以在标签中显示数据。使用 String.Format 方法创建格式化字符串。

- 3. 生成解决方案并更正任何错误。

- 4. 运行 GreatestCommonDivisor 应用程序。

- 5. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，在第一个文本框中键入 2806

- 6. 在第二个文本框中键入 345，然后单击“查找 GCD (2 个整数)”。应显示结果 23，如以下屏幕截图所示。

![](img/58e665958d3e4db56638a29e85f2aad9_49_0.png)

- 7. 使用窗口计算以下表中指定的值的最大公约数，并验证显示的结果与表中的结果匹配。

| 第一个数字 | 第二个数字 | 结果 |
| :--- | :--- | :--- |
| 0 | 0 | 0 |
| 0 | 10 | 10 |
| 25 | 10 | 5 |
| 25 | 100 | 25 |
| 26 | 100 | 2 |
| 27 | 100 | 1 |

- 8. 关闭 GreatestCommonDivisor 应用程序。

### 任务 4：为 FindGCDEuclid 方法创建单元测试

- 1. 打开 GCDAlgorithms.cs 文件。
- 2. 在 GCDAlgorithms 类中，为 FindGCDEuclid 方法创建单元测试。创建一个名为 GCD Test Project 的新测试项目来保存单元测试。
- 3. 在 GCD Test Project 项目中，在 GCDAlgorithmsTest.cs 文件中，找到 FindGCDEuclidTest 方法。
- 4. 在 FindGCDEuclidTest 方法中，将 a 变量设置为 2806，将 b 变量设置为 345，将 expected 变量设置为 23，然后删除 Assert.Inconclusive 方法调用。
- 5. 打开“测试视图”窗口，如果未列出单元测试，则刷新显示。
- 6. 运行 FindGCDEuclidTest 测试并验证测试是否成功运行。

## 练习 2：计算三个、四个或五个整数的最大公约数

在本练习中，您将创建此方法的重载版本，这些版本可以接受三个、四个或五个整数参数并计算所有这些参数的最大公约数。

### 场景

Fabrikam, Inc. 构建的设备使用的某些加密算法需要计算一组数字的最大公约数，而不仅仅是一对数字。您被要求提供可以计算三个、四个或五个整数的最大公约数的欧几里得算法实现。

查找三个数字 x、y 和 z 的最大公约数的过程很简单：

- 1. 使用两个数字的算法计算 x 和 y 的最大公约数，并将结果存储在变量 r 中。
- 2. 计算 r 和 z 的最大公约数。结果是 x、y 和 z 的最大公约数。

您可以应用相同的技术来计算四个或五个整数的最大公约数：

- GCD(w, x, y, z) = GCD(w, GCD(x, y, z))
- GCD(v, w, x, y, z) = GCD(v, GCD(w, x, y, z))

本练习的主要任务如下：

- 1. 打开入门项目。
- 2. 向 GCDAlgorithms 类添加重载方法。
- 3. 测试重载方法。
- 4. 为重载方法创建单元测试。

### 任务 1：打开入门项目

- 打开 E:\Labfiles\Lab 3\Ex2\Starter 文件夹中的 Euclid 解决方案。此解决方案包含练习 1 中代码的已完成副本。

### 任务 2：向 GCDAlgorithms 类添加重载方法

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 使用“任务列表”窗口导航到“TODO Exercise 2, Task 2”任务。
- 3. 在 GCDAlgorithms 类中，删除“TODO Exercise 2, Task 2”注释，然后声明 FindGCDEuclid 方法的一个重载版本。该方法应接受名为 a、b 和 c 的三个整数参数，并返回一个整数值。
- 4. 在新方法中，添加使用原始 FindGCDEuclid 方法的代码，以查找参数 a 和 b 的最大公约数。将结果存储在名为 d 的新变量中。
- 5. 向原始 FindGCDEuclid 方法添加第二次调用，以查找变量 d 和参数 c 的最大公约数。将结果存储在名为 e 的新变量中。
- 6. 添加代码，从 FindGCDEuclid 方法返回参数 e。
- 7. 声明 FindGCDEuclid 方法的另一个重载版本。该方法应接受名为 a、b、c 和 d 的四个整数参数，并返回一个整数值。使用其他 FindGCDEuclid 方法重载来查找这些参数的最大公约数并返回结果。
- 8. 声明 FindGCDEuclid 方法的另一个重载版本。该方法应接受名为 a、b、c、d 和 e 的五个整数参数，并返回一个整数值。使用其他 FindGCDEuclid 方法重载来查找这些参数的最大公约数并返回结果。

### 任务 3：测试重载方法

- 1. 使用“任务列表”窗口导航到“TODO Exercise 2, Task 3”任务。该任务位于可用于测试代码的 WPF 窗口代码中。

- 2. 删除“TODO Exercise 2, Task 3”注释，找到 else if (sender == findGCD3) 块，并按如下方式修改将 resultEuclid 标签的 Content 属性设置为 "N/A" 的语句：

- a. 调用接受三个参数的 FindGCDEuclid 重载，并将变量 firstNumber、secondNumber 和 thirdNumber 作为参数传递。

- b. 在 resultEuclid 标签控件中显示结果。结果应按以下代码示例所示格式化。

```
Euclid: result
```

- 3. 找到 else if (sender == findGCD3) 块、else if (sender == findGCD4) 块和 else if (sender == findGCD5) 块，并修改将 resultEuclid 标签的 Content 属性设置为 "N/A" 的语句。使用 firstNumber、secondNumber、thirdNumber、fourthNumber 和 fifthNumber 变量作为参数调用相应的 FindGCDEuclid 重载。在 resultEuclid 标签控件中显示结果。

- 4. 生成解决方案并更正任何错误。

- 5. 运行 GreatestCommonDivisor 应用程序。

- 6. 在 GreatestCommonDivisor 应用程序中，在 MainWindow 窗口中，键入值 7396 1978 1204 430 258，然后单击“查找 GCD (5 个整数)”。验证是否显示结果 86。

- 7. 使用窗口计算以下表中指定的值的最大公约数，并验证显示的结果与表中的结果匹配。

| 第一个数字 | 第二个数字 | 第三个数字 | 第四个数字 | 第五个数字 | 结果 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2806 | 345 | 0 | 0 | 0 | 23 |
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 1 | 1 |
| 12 | 24 | 36 | 48 | 60 | 12 |
| 13 | 24 | 36 | 48 | 60 | 1 |
| 14 | 24 | 36 | 48 | 60 | 2 |
| 15 | 24 | 36 | 48 | 60 | 3 |
| 16 | 24 | 36 | 48 | 60 | 4 |
| 0 | 24 | 36 | 48 | 60 | 12 |

- 8. 关闭 GreatestCommonDivisor 应用程序。

### 任务 4：为重载方法创建单元测试

- 1. 在 Visual Studio 中，查看任务列表。
- 2. 使用“任务列表”窗口导航到“TODO Exercise 2, Task 4”任务。
- 3. 删除“TODO Exercise 2, Task 4”注释并添加名为 FindGCDEuclidTest1 的测试方法。
- 4. 在 FindGCDEuclidTest1 方法中，声明名为 a、b、c 和 expected 的四个变量，并分别为它们赋值 7396、1978、1204 和 86。

