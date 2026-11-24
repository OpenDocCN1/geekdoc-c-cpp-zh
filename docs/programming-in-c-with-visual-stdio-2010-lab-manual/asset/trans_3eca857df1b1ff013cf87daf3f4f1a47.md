

## 任务 4：使用牛顿法计算平方根

- d. 对表格中的每一行重复步骤 b 和 c。
- 7. 关闭应用程序并返回到 Visual Studio。

- 1. 在 calculateButton_Click 方法中，在你在上一个任务中添加的代码之后，创建一个名为 numberDecimal 的 decimal 变量。使用用户在 inputTextBox TextBox 控件中输入的数据初始化此变量，但将其转换为 decimal 类型（之前，你将其读取为 double）。如果用户输入的文本无效，则显示文本为“请输入一个十进制数”的消息框，然后执行 return 语句退出方法：

- 将以下代码示例中的代码添加到 calculateButton_Click 方法的末尾。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    // ...
    // Newton's method for calculating square roots

    // Get user input as a decimal
    decimal numberDecimal;
    if (decimal.TryParse(inputTextBox.Text, out numberDecimal))
    {
    MessageBox.Show("Please enter a decimal");
    return;
    }
}
```

注意：此步骤是必要的，因为 decimal 和 double 类型具有不同的范围。用户输入的有效 double 数字可能超出 decimal 类型的范围。

- 2. 声明一个名为 delta 的 decimal 变量，并将其初始化为表达式 Math.Pow(10, -28) 的值。这是 decimal 类型支持的最小值，你将使用此值来确定使用牛顿法生成的答案是否足够准确。当两个连续估计值之间的差小于此值时，你将停止。

注意：Math.Pow 方法返回一个 double。你需要在将此值赋给 decimal 变量之前，使用 Convert.ToDecimal 方法将其转换为 decimal。

你的代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Specify 10 to the power of -28 as the minimum delta between
    // estimates. This is the minimum range supported by the decimal
    // type. When the difference between 2 estimates is less than this
    // value, then stop.
    decimal delta = Convert.ToDecimal(Math.Pow(10, -28));
}
```

- 3. 声明另一个名为 guess 的 decimal 变量，并用平方根的初始猜测值对其进行初始化。这个初始猜测值应该是将 numberDecimal 中的值除以 2 的结果。

你的代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Take an initial guess at an answer to get started
    decimal guess = numberDecimal / 2;
}
```

- 4. 声明另一个名为 result 的 decimal 变量。你将使用此变量根据上一次迭代的值生成算法每次迭代的值。使用表达式 ((numberDecimal / guess) + guess) / 2 将 result 变量初始化为第一次迭代的值。

你的代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Estimate result for the first iteration
    decimal result = ((numberDecimal / guess) + guess) / 2;
}
```

- 5. 添加一个 while 循环来生成进一步改进的猜测值。while 循环体应将 result 赋给 guess，并使用表达式 ((numberDecimal / guess) + guess) / 2 为 result 生成一个新值。当 result 和 guess 之间的差小于或等于 delta 时，while 循环应终止。

注意：使用 Math.Abs 方法计算 result 和 guess 之间差值的绝对值。使用牛顿算法时，随着差值减小，两个变量之间的差可能会在正负值之间交替。因此，如果不使用 Math.Abs 方法，算法可能会在结果不准确的情况下提前终止。

你的代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // While the difference between values for each current iteration
    // is not less than delta, then perform another iteration to
    // refine the answer.
    while (Math.Abs(result - guess) > delta)
    {
        // Use the result from the previous iteration
        // as the starting point
        guess = result;

        // Try again
        result = ((numberDecimal / guess) + guess) / 2;
    }
}
```

- 6. 当 while 循环终止后，格式化并显示 result 变量中的值在 newtonLabel Label 控件中。以类似于上一个任务的方式格式化数据。

你的代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    ...
    // Display the result
    newtonLabel.Content = string.Format("{0} (Using Newton)", result);
}
```

你的完成代码应类似于以下代码示例。

```csharp
private void calculateButton_Click(object sender, RoutedEventArgs e)
{
    // Get a double from the TextBox

    double numberDouble;

    if (double.TryParse(inputTextBox.Text, out numberDouble))
    {
        MessageBox.Show("Please enter a double");
        return;
    }

    // Check that the user has entered a positive number

    if (numberDouble <= 0)
    {
        MessageBox.Show("Please enter a positive number");
        return;
    }

    // Use the .NET Framework Math.Sqrt method

    double squareRoot = Math.Sqrt(numberDouble);
    // Format the result and display it

    frameworkLabel.Content = string.Format("{0} (Using .NET Framework)", squareRoot);

    // Newton's method for calculating square roots
    // Get the user input as a decimal

    decimal numberDecimal;
    if (decimal.TryParse(inputTextBox.Text, out numberDecimal))
    {
        MessageBox.Show("Please enter a decimal");
        return;
    }

    // Specify 10 to the power of -28 as the minimum delta between
    // estimates. This is the minimum range supported by the decimal
    // type. When the difference between 2 estimates is less than this
    // value, then stop.

    decimal delta = Convert.ToDecimal(Math.Pow(10, -28));

    // Take an initial guess at an answer to get started
    decimal guess = numberDecimal / 2;
    // Estimate result for the first iteration
    decimal result = ((numberDecimal / guess) + guess) / 2;
    // While the difference between values for each current iteration
    // is not less than delta, then perform another iteration to
    // refine the answer.
    while (Math.Abs(result - guess) > delta)
    {
        // Use the result from the previous iteration
        // as the starting point
        guess = result;

        // Try again
        result = ((numberDecimal / guess) + guess) / 2;
    }

    // Display the result
    newtonLabel.Content = string.Format("{0} (Using Newton)", result);
}
```

## 任务 5：测试应用程序

- 1. 在调试模式下生成并运行应用程序以测试你的代码。使用下表中显示的测试值，并验证是否正确计算并显示了平方根。比较两个标签中的值，然后验证使用牛顿法计算的平方根比使用 Math.Sqrt 方法计算的平方根更准确。

| 测试值 | .NET Framework | 牛顿算法 |
| :--- | :--- | :--- |
| 25 | 5 | 5.000000000000000000000000 |
| 625 | 25 | 25.000000000000000000000000000 |
| 0.0000001 | 0.0001 | 0.0001000000000000000000000000 |
| 10 | 3.16227766016838 | 3.1622776601683793319988935444 |
| 8.8 | 2.96647939483827 | 2.9664793948382651794845589763 |
| 2.0 | 1.4142135623731 | 1.4142135623730950488016887242 |
| 2 | 1.4142135623731 | 1.4142135623730950488016887242 |

- a. 在“调试”菜单上，单击“开始调试”。
- b. 在 TextBox 控件中输入表中“测试值”列的第一个值，然后单击“计算”。
- c. 对表中的每一行重复步骤 b。

- 2. 作为最终测试，尝试值 0.00000000000000000000000000000001（小数点后 27 个零）。你能解释结果吗？

- - 程序停止并报告 DivideByZeroException 未经处理。此异常发生是因为指定的值小于 decimal 类型允许的值范围，因此 guess 变量中的值为 0。你将在后续模块中学习如何捕获和处理异常。

- 3. 关闭应用程序并返回到 Visual Studio：

- - 在“调试”菜单上，单击“停止调试”。

## 练习 2：将整数数值数据转换为二进制

## 任务 1：创建新的 WPF 应用程序项目

- 在 E:\Labfiles\Lab 2\Ex2\Starter 文件夹中使用 WPF 应用程序模板创建名为 IntegerToBinary 的新项目：

- a. 在 Visual Studio 中，在“文件”菜单上，指向“新建”，然后单击“项目”。
- b. 在“新建项目”对话框中，在“项目类型”窗格中，展开 Visual C#，然后单击 Windows。
- c. 在“模板”窗格中，单击 WPF 应用程序。
- d. 在对话框中为每个属性指定以下值，然后单击“确定”：

- - 名称：IntegerToBinary。
- - 位置：E:\Labfiles\Lab 2\Ex2\Starter
- - 解决方案名称：IntegerToBinary
- - 为解决方案创建目录：选择复选框。

