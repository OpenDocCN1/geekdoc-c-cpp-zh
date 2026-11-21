
Windows 检测到你的应用程序已抛出异常，异常对话框随即出现。应用程序已抛出异常，但你的代码尚未捕获它。

- 9. 单击“关闭程序”。

应用程序终止，你将返回到 Visual Studio 2010。

既然你已编写 throw 语句并验证它会抛出异常，现在将编写 catch 处理程序来处理此异常。

### 捕获异常

- 1. 在显示 Window1.xaml.cs 的代码和文本编辑器窗口中，找到 calculateClick 方法。

- 2. 在 calculateClick 方法中，将以下 catch 处理程序添加到现有两个 catch 处理程序的正下方：

```
catch (InvalidOperationException ioEx)
{
    result.Text = ioEx.Message;
}
```

此代码捕获在未选择任何运算符按钮时抛出的 InvalidOperationException。

- 3. 在“调试”菜单上，单击“启动但不调试”。

- 4. 在左操作数文本框中键入 24，在右操作数文本框中键入 36，然后单击“计算”。

消息“无运算符已选中”将出现在“结果”文本框中。

- 5. 单击“退出”。

应用程序现在比以前健壮得多。不过，仍可能出现多个未捕获的异常，导致应用程序失败。例如，如果你尝试除以 0，将抛出未处理的 DivideByZeroException。（整数除以 0 确实会抛出异常，而浮点数除以 0 则不会。）解决此问题的一种方法是在 calculateClick 方法中编写越来越多的 catch 处理程序。不过，更好的解决方案是在 catch 处理程序列表末尾添加一个捕获 Exception 的通用 catch 处理程序。这将捕获所有未处理的异常。

> 提示 是否在方法中显式捕获所有未处理异常，取决于你构建的应用程序的性质。在某些情况下，将异常捕获得尽可能靠近其发生点是有意义的。在其他情况下，让异常传播回调用抛出异常的例程的方法并在该处处理错误更有用。

### 捕获未处理的异常

- 1. 在显示 Window1.xaml.cs 的代码和文本编辑器窗口中，找到 calculateClick 方法。

- 2. 将以下 catch 处理程序添加到现有 catch 处理程序列表的末尾：

```
catch (Exception ex)
{
    result.Text = ex.Message;
}
```

此 catch 处理程序将捕获迄今为止所有未处理的异常，无论其具体类型如何。

- 3. 在“调试”菜单上，单击“启动但不调试”。
- 你现在将尝试执行一些已知会导致异常的计算，并确认它们都已正确处理。

- 4. 在左操作数文本框中键入 24，在右操作数文本框中键入 36，然后单击“计算”。
- 确认消息“无运算符已选中”仍出现在“结果”文本框中。此消息由 InvalidOperationException 处理程序生成。

- 5. 在左操作数文本框中键入 John，然后单击“计算”。
- 确认消息“输入字符串的格式不正确”出现在“结果”文本框中。此消息由 FormatException 处理程序生成。

- 6. 在左操作数文本框中键入 24，在右操作数文本框中键入 0，单击“除法”按钮，然后单击“计算”。
- 确认消息“尝试除以零”出现在“结果”文本框中。此消息由通用 Exception 处理程序生成。

- 7. 单击“退出”。

### 使用 finally 块

切记，当抛出异常时，它会改变程序的执行流程。这意味着你无法保证语句在上一语句完成后总会运行，因为上一语句可能会抛出异常。请看下面的示例。很容易假设 reader.Close 的调用在 while 循环完成后总会发生。毕竟，代码就在那里：

```
TextReader reader = src.OpenText();
string line;
while ((line = reader.ReadLine()) != null)
{
    source.Text += line + "\n";
}
reader.Close();
```

有时某个特定语句不运行并不是问题，但在许多情况下这可能是个大问题。如果该语句释放了在先前语句中获取的资源，则不执行该语句会导致资源被保留。这个示例正是这种情况：如果 src.OpenText 的调用成功，它会获取一个资源（文件句柄），你必须确保调用 reader.Close 来释放该资源。如果不这样做，迟早你会耗尽文件句柄而无法打开更多文件。（如果你觉得文件句柄太琐碎，可以考虑数据库连接。）

确保语句始终运行（无论是否抛出异常）的方法是将该语句写在 finally 块中。finally 块紧跟在 try 块之后，或紧跟在 try 块之后的最后一个 catch 处理程序之后。只要程序进入与 finally 块关联的 try 块，finally 块就会始终运行，即使发生异常也是如此。如果抛出异常并在本地捕获，则异常处理程序先执行，随后执行 finally 块。如果异常未在本地捕获（即运行时需要搜索调用方法列表以查找处理程序），则 finally 块先运行。无论如何，finally 块始终会执行。

reader.Close 问题的解决方案如下：

```
TextReader reader = null;
try
{
    reader = src.OpenText();
    string line;
    while ((line = reader.ReadLine()) != null)
    {
        source.Text += line + "\n";
    }
}
finally
{
    if (reader != null)
    {
        reader.Close();
    }
}
```

即使抛出异常，finally 块也能确保 reader.Close 语句始终执行。你将在第 14 章“使用垃圾回收和资源管理”中了解解决此问题的另一种方法。

在本章中，你学习了如何使用 try 和 catch 构造来捕获和处理异常。你了解了如何使用 checked 和 unchecked 关键字启用和禁用整数溢出检查。你学习了如果代码检测到异常情况如何抛出异常，并了解了如何使用 finally 块来确保关键代码始终运行，即使发生异常也是如此。

- 如果你想继续学习下一章，请保持 Visual Studio 2010 运行，并转到第 7 章。
- 如果你想现在退出 Visual Studio 2010，请在“文件”菜单上单击“退出”。如果出现“保存”对话框，请单击“是”并保存项目。

## 第 6 章快速参考

| 要 | 执行操作 |
| --- | --- |
| 捕获特定异常 | 编写捕获特定异常类的 catch 处理程序。例如：
try
{
    ...
}
catch (FormatException fEx)
{
    ...
} |
| 确保始终检查整数运算溢出 | 使用 checked 关键字。例如：
int number = Int32.MaxValue;
checked
{
    number++;
} |
| 抛出异常 | 使用 throw 语句。例如：
throw new FormatException(source); |
| 在单个 catch 处理程序中捕获所有异常 | 编写捕获 Exception 的 catch 处理程序。例如：
try
{
    ...
}
catch (Exception ex)
{
    ...
} |
| 确保某些代码始终运行（即使抛出异常） | 将代码写在 finally 块中。例如：
try
{
    ...
}
finally
{
    // always run
} |

## 第二部分

### 了解 C# 语言

- 本部分包括：
- 创建和管理类和对象 ......... 129
- 了解值和引用 ......... 151
- 使用枚举和结构创建值类型 ......... 173
- 使用数组和集合 ......... 191
- 了解参数数组 ......... 219
- 使用继承 ......... 231
- 创建接口和定义抽象类 ......... 253
- 使用垃圾回收和资源管理 ......... 279

