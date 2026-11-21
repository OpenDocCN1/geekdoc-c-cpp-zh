

## 捕获异常

- 6. 将另一个 else 语句添加到 if–else 语句列表的末尾，并抛出 InvalidOperationException，如以下代码中加粗所示：

```csharp
if ((bool)addition.IsChecked)
{
    addValues();
}
...
else if ((bool)remainder.IsChecked)
{
    remainderValues();
}
else
{
    throw new InvalidOperationException("No operator selected");
}
```

- 7. 在“调试”菜单上，选择“开始调试”以生成并运行应用程序。

- 8. 在“左操作数”框中，键入 24。在“右操作数”框中，键入 36。然后选择“计算”。Visual Studio 检测到您的应用程序已抛出 InvalidOperationException，并打开“异常”对话框。您的应用程序已抛出异常，但代码尚未捕获它。

- 9. 在“调试”菜单上，选择“停止调试”。既然您已编写 throw 语句并验证它会抛出异常，现在将编写 catch 处理程序来处理此异常。

- 1. 在显示 MainPage.xaml.cs 的“代码和文本编辑器”窗口中，在 calculateClick 方法中现有的两个 catch 处理程序下方立即添加以下加粗的 catch 处理程序：

```csharp
...
catch (FormatException fEx)
{
    result.Text = fEx.Message;
}
catch (OverflowException oEx)
{
    result.Text = oEx.Message;
}
catch (InvalidOperationException ioEx)
{
    result.Text = ioEx.Message;
}
```

此代码捕获在用户未选择运算符选项按钮时抛出的 InvalidOperationException。

- 2. 在“调试”菜单上，选择“开始调试”。

- 3. 在“左操作数”框中，键入 24。在“右操作数”框中，键入 36。然后选择“计算”。

消息“无运算符已选择”将出现在“结果”框中。

> 注意 如果您的应用程序进入 Visual Studio 调试器，您可能已启用 Visual Studio 在抛出时捕获所有公共语言运行时 (CLR) 异常。如果发生这种情况，在“调试”菜单上，选择“继续”。请记住，在完成此练习后，禁用 Visual Studio 在抛出时捕获 CLR 异常！

- 4. 返回 Visual Studio 并停止调试。

应用程序现在更加健壮了。但是，仍可能出现几个未捕获的异常，这些异常会导致应用程序失败。例如，如果您尝试除以 0，将抛出未处理的 DivideByZeroException 异常。（整数除以 0 确实会抛出异常，而浮点数除以 0 则不会。）解决此问题的一种方法是在 calculateClick 方法中编写越来越多的 catch 处理程序。另一种解决方案是在 catch 处理程序列表的末尾添加一个捕获 Exception 的常规 catch 处理程序。这将捕获您可能遗忘的所有意外异常，或可能由真正异常的情况引起的异常。

> 注意 使用捕获所有处理程序来捕获 Exception 异常并不是省略捕获特定异常的借口。您在异常处理中越精确，就越容易维护代码并发现任何潜在或经常重复问题的原因。仅在真正……嗯，异常的情况下使用 Exception 异常。在以下练习中，“除以零”异常属于此类。但是，既然已确定在专业应用程序中这种异常是一种明确的可能性，最佳做法是向应用程序添加 DivideByZeroException 异常的处理程序。

## 捕获未处理的异常

- 1. 在显示 MainPage.xaml.cs 的“代码和文本编辑器”窗口中，将以下 catch 处理程序添加到 calculateClick 方法中 catch 处理程序列表的末尾：

```csharp
catch (Exception ex)
{
    result.Text = ex.Message;
}
```

此 catch 处理程序将捕获所有尚未处理的异常，无论其特定类型如何。

注意：请务必将此处理程序添加到列表末尾。如果将其放在开头，它将掩盖其他异常处理程序。

- 2. 在“调试”菜单上，选择“开始调试”。
- 您现在将尝试执行一些已知会导致异常的计算，并确认它们都已正确处理。

- 3. 在“左操作数”框中，键入 24。在“右操作数”框中，键入 36。

- 4. 选择“计算”。

  确认诊断消息“无运算符已选择”仍出现在“结果”框中。此消息由 InvalidOperationException 处理程序生成。

- 5. 在“左操作数”框中，键入 John，选择“+ 加法”按钮，然后选择“计算”。

  确认诊断消息“输入字符串的格式不正确”出现在“结果”框中。此消息由 FormatException 处理程序生成。

- 6. 在“左操作数”框中，键入 24。在“右操作数”框中，键入 0。选择“/ 除法”按钮，然后选择“计算”。

  确认诊断消息“尝试除以零”出现在“结果”框中。此消息由常规 Exception 处理程序生成。

- 7. 尝试其他值组合，并验证异常情况在不导致应用程序停止的情况下得到处理。

- 8. 完成后，返回 Visual Studio 并停止调试。

## 使用 throw 表达式

throw 表达式在语义上与 throw 语句类似，区别在于它可以在任何可以使用表达式的地方使用。例如，假设您要将字符串变量 name 设置为窗体中 nameField 框输入的值，但仅当用户实际在该字段中输入了值时才设置；否则，您要抛出“缺少输入”异常。您可以使用以下代码：

```csharp
string name;
if (nameField.Text == "")
{
    name = nameField.Text;
}
else
{
    throw new Exception("Missing input"); // this is a throw statement
}
```

虽然这段代码可以完成任务，但有点笨拙且冗长。您可以使用 throw 表达式与另一个称为条件（或 ?:）的运算符来简化此块。条件运算符对表达式充当内联 if...else 语句。它是一个三元运算符，接受以下三个操作数：一个布尔表达式、如果布尔表达式为 true 则要计算并返回的表达式，以及如果布尔表达式为 false 则要计算并返回的另一个表达式。您可以像这样将其与 throw 表达式一起使用：

```csharp
string name = nameField.Text == ""
    ? throw new Exception("Missing input")
    : nameField.Text; // this is a throw expression
```

在此示例中，如果 nameField 框不为空，则 Text 属性的值将存储在 name 变量中。否则，将计算 throw 表达式，进而抛出异常。此代码比前一个示例更加简洁。

## 使用 finally 块

当抛出异常时，它会更改程序中的执行流。因此，您无法保证语句在上一语句完成后始终运行，因为上一语句可能会抛出异常。在此情况下，catch 处理程序运行后，控制流将恢复到包含此处理程序的块中的下一语句，而不是引发异常的代码后面紧跟的语句。

请参阅以下示例，该示例改编自第 5 章“使用复合赋值和迭代语句”中的代码。很容易假设 reader.Dispose 的调用在 while 循环完成后始终会发生。毕竟，代码就在那里。

```csharp
TextReader reader = ...;
...
string line = reader.ReadLine();
while (line is not null)
{
    ...
    line = reader.ReadLine();
}
reader.Dispose();
```

有时，某个特定语句不运行不是问题，但在许多情况下这可能是一个大问题。如果该语句释放了在先前语句中获取的资源，则未执行此语句会导致资源被保留。此示例正是这种情况：当您打开文件进行读取时，此操作会获取资源（文件句柄），您必须确保调用 reader.Dispose 来释放资源。如果不这样做，迟早您将耗尽文件句柄而无法打开更多文件。（如果您觉得文件句柄太微不足道，可以考虑数据库连接。）

