

## 使用检查表达式

- 1. 返回到 Visual Studio 2022。

- 2. 在“调试”菜单上，选择“开始调试”。

你现在将尝试相乘两个大值。

- 3. 在“左操作数”框中，键入 9876543。在“右操作数”框中，键入 9876543。

- 4. 选择 * 乘法 按钮，然后选择“计算”。

值 –1955595903 出现在窗体的“结果”框中。这是一个负值，不可能是正确的。这个值是乘法运算的结果，该运算静默溢出了 int 类型的 32 位限制。

- 5. 返回到 Visual Studio 并停止调试。

- 6. 在显示 MainPage.xaml.cs 的“代码和文本编辑器”窗口中，找到 multiplyValues 方法，它应该如下所示：

```
private void multiplyValues()
{
    int lhs = int.Parse(lhsOperand.Text);
    int rhs = int.Parse(rhsOperand.Text);
    int outcome = 0;

    outcome = lhs * rhs;
    expression.Text = $" {lhs} * {rhs}";
    result.Text = outcome.ToString();
}
```

语句 outcome = lhs * rhs; 包含正在静默溢出的乘法运算。

- 7. 编辑此语句，使计算值被检查，如下所示：

```
outcome = checked(lhs * rhs);
```

现在已对乘法进行检查，它将引发 OverflowException，而不是静默返回错误答案。

- 8. 在“调试”菜单上，选择“开始调试”。

- 9. 在“左操作数”框中，键入 9876543。在“右操作数”框中，键入 9876543。

- 10. 选择 * 乘法 按钮，然后选择“计算”。

这次，Visual Studio 将进入调试器并报告乘法导致了 OverflowException 异常。你必须添加一个处理程序来捕获此异常，并以比仅仅出错更优雅的方式处理它。

- 11. 在“调试”菜单上，选择“停止调试”。

- 12. 在显示 MainPage.xaml.cs 文件的“代码和文本编辑器”窗口中，找到 calculateClick 方法。

- 13. 将以下 catch 处理程序（以粗体显示）立即添加到此方法中现有的 FormatException catch 处理程序之后：

```
private void calculateClick(object sender, RoutedEventArgs e)
{
    try
    {
        ...
    }
    catch (FormatException fEx)
    {
        result.Text = fEx.Message;
    }
    catch (OverflowException oEx)
    {
        result.Text = oEx.Message;
    }
}
```

此 catch 处理程序的逻辑与 FormatException catch 处理程序的逻辑相同。但是，将这些处理程序保持分开而不是简单地编写一个通用的 Exception catch 处理程序仍然是有价值的；在将来，你可能决定以不同的方式处理这些异常。

- 14. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。

- 15. 在“左操作数”框中，键入 9876543。在“右操作数”框中，键入 9876543。

- 16. 选择 * 乘法 按钮，然后选择“计算”。

第二个 catch 处理程序成功捕获了 OverflowException，并在“结果”框中显示消息“算术运算导致溢出”。

- 17. 返回到 Visual Studio 并停止调试。

## 异常处理和 Visual Studio 调试器

默认情况下，Visual Studio 调试器仅停止正在调试的应用程序并报告未处理的异常。但是，有时调试异常处理程序本身很有用。在这种情况下，你需要能够在应用程序抛出异常（在捕获之前）跟踪异常。你可以轻松做到这一点：

- 1. 在“调试”菜单上，选择“窗口”，然后选择“异常设置”。“异常设置”窗格将出现在“代码和文本编辑器”窗口下方。

![](img/9e8943a8ec32fe260d556824a524bdf0_199_0.png)

- 2. 在“异常设置”窗格中，展开“公共语言运行时异常”，向下滚动，然后选择 System.OverflowException。

![](img/9e8943a8ec32fe260d556824a524bdf0_199_1.png)

现在，当发生 OverflowException 之类的异常时，Visual Studio 将进入调试器，你可以使用调试工具栏上的“逐语句”按钮进入 catch 处理程序。

## 抛出异常

假设你正在实现一个名为 monthName 的方法，它接受一个 int 参数并返回相应月份的名称。例如，monthName(1) 返回 "January"，monthName(2) 返回 "February"，依此类推。问题是，如果整数参数小于 1 或大于 12，该方法应该返回什么？最好的答案是该方法根本不应该返回任何东西。相反，它应该抛出一个异常。

.NET 类库包含许多专门为这种情况设计的异常类。大多数情况下，你会发现其中一个类描述了你的异常条件。如果没有，你可以轻松创建自己的异常类，但在这样做之前，你需要多了解一些 C# 语言知识。

在这种情况下，现有的 .NET ArgumentOutOfRangeException 类非常合适。你可以使用 throw 语句抛出异常。以下示例使用了此技术。monthName 方法使用 switch 表达式将月份数字转换为月份名称：

```
public string monthName(int month) => month switch {
    1 => "January",
    2 => "February",
    ..
    12 => "December",
    _ => throw new ArgumentOutOfRangeException("Bad month")
};
```

throw 语句需要一个要抛出的异常对象。此对象包含异常的详细信息，包括任何错误消息。此示例使用一个表达式来创建一个新的 ArgumentOutOfRangeException 对象。该对象使用构造函数初始化为一个字符串，该字符串填充其 Message 属性。构造函数在第 7 章“创建和管理类和对象”中详细介绍。

在以下练习中，你将修改 MathOperators 项目，以便在用户尝试在未为运算符选择选项按钮的情况下执行计算时抛出异常。

![](img/9e8943a8ec32fe260d556824a524bdf0_200_0.png)

> 注意 此练习有些人为，因为任何良好的应用程序设计最初都会选择一个默认选项按钮，但此应用程序旨在说明一个问题。

## 抛出异常

- 1. 返回到 Visual Studio 2022。

- 2. 在“调试”菜单上，选择“开始调试”。

- 3. 在“左操作数”框中，键入 24。在“右操作数”框中，键入 36。然后选择“计算”。

“表达式”和“结果”框中没有任何内容。你没有选择运算符选项这一事实并不立即明显。在“结果”框中写入诊断消息会很有用。

- 4. 返回到 Visual Studio 并停止调试。

- 5. 在显示 MainPage.xaml.cs 的“代码和文本编辑器”窗口中，找到并检查 calculateClick 方法，它当前应该如下所示：

```csharp
private int calculateClick(object sender, RoutedEventArgs e)
{
    try
    {
        if ((bool)addition.IsChecked)
        {
            addValues();
        }
        else if ((bool)subtraction.IsChecked)
        {
            subtractValues();
        }
        else if ((bool)multiplication.IsChecked)
        {
            multiplyValues();
        }
        else if ((bool)division.IsChecked)
        {
            divideValues();
        }
        else if ((bool)remainder.IsChecked)
        {
            remainderValues();
        }
    }
    catch (FormatException fEx)
    {
        result.Text = fEx.Message;
    }
    catch (OverflowException oEx)
    {
        result.Text = oEx.Message;
    }
}
```

addition、subtraction、multiplication、division 和 remainder 字段是窗体上出现的按钮。每个按钮都有一个名为 IsChecked 的属性，指示用户是否已选择它。IsChecked 属性是可空布尔值，如果按钮被选中，则值为 true，否则为 false。（你将在第 8 章“了解值和引用”中了解更多有关可空值的信息。）级联 if 语句逐个检查每个按钮，以找到选中的按钮。（选项按钮是互斥的，因此用户只能选择一个选项按钮。）如果没有按钮被选中，则没有任何 if 语句为 true，也不会调用任何计算方法。

你可以尝试通过向 if–else 级联添加另一个 else 语句来解决问题，以在窗体的“结果”框中写入消息，但更好的解决方案是将错误的检测和信号发送与捕获和处理该错误分开。

