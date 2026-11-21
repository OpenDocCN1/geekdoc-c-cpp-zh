

## 尝试代码和捕获异常

错误随时可能发生，使用传统技术在每条语句周围手动添加错误检测代码既繁琐又耗时，而且本身也容易出错。如果每条语句都需要使用复杂的错误处理逻辑来管理每个阶段可能出现的每种可能错误，你也可能会忽略应用程序的主流程。幸运的是，C# 使你能够通过使用异常和异常处理程序，轻松将错误处理代码与实现程序主流程的代码分开。要编写感知异常的程序，需要做两件事：

- 1. 将代码写在 try 块中（try 是 C# 关键字）。当代码运行时，它会尝试执行 try 块内的所有语句，如果没有任何语句生成异常，则这些语句会依次全部运行完成。但是，如果发生错误条件，执行会跳出 try 块并进入另一段旨在捕获和处理异常的代码——即 catch 处理程序。

- 2. 在 try 块后立即编写一个或多个 catch 处理程序（catch 是另一个 C# 关键字），以处理任何可能的错误条件。catch 处理程序旨在捕获和处理特定类型的异常，你可以在 try 块后设置多个 catch 处理程序，每个都旨在捕获和处理特定异常，以便你可以为 try 块中可能出现的不同错误提供不同的处理程序。如果 try 块内的任何语句导致错误，运行时会生成并抛出异常。然后运行时会检查 try 块后的 catch 处理程序，并将控制权直接转移给第一个匹配的处理程序。

下面是 try 块中代码的示例，该代码尝试将用户在窗体上某些文本框中输入的字符串转换为整数值，调用方法计算一个值，并将结果写入另一个文本框。将字符串转换为整数要求字符串包含一组有效数字，而不是任意字符序列。如果字符串包含无效字符，int.Parse 方法会自动抛出 FormatException，执行将转移到相应的 catch 处理程序。当 catch 处理程序完成后，程序将继续执行处理程序后的第一条语句：

```
try
{
    int leftHandSide = int.Parse(lhsOperand.Text);
    int rightHandSide = int.Parse(rhsOperand.Text);
    int answer = doCalculation(leftHandSide, rightHandSide);
    result.Text = answer.ToString();
}
catch (FormatException fEx)
{
    // Handle the exception
    ...
}
```

catch 处理程序使用与方法参数类似的语法来指定要捕获的异常。在前面的示例中，当抛出 FormatException 时，ex 变量会填充包含异常详细信息的对象。FormatException 类型具有多个属性，你可以检查这些属性来确定异常的确切原因。其中许多属性对所有异常都是通用的。例如，Message 属性包含导致异常的错误的文本描述。在处理异常时，你可以使用这些信息，也许将详细信息记录到日志文件，或向用户显示有意义的消息，然后要求用户重试。

## 未处理的异常

如果 try 块抛出异常但没有相应的 catch 处理程序，会发生什么情况？在前面的示例中，Int32.Parse 文本框可能包含有效整数的字符串表示形式，但它表示的整数超出了 C# 支持的有效整数范围（例如，“2147483648”）。在这种情况下，int.Parse 语句会抛出 OverflowException，FormatException catch 处理程序不会捕获它。如果发生这种情况，如果 try 块是方法的一部分，则该方法会立即退出，执行返回到调用方法。如果调用方法使用 try 块，运行时会尝试在调用方法的 try 块后定位匹配的 catch 处理程序并执行它。如果调用方法不使用 try 块或没有匹配的 catch 处理程序，则调用方法会立即退出，执行返回到其调用方，在此处重复该过程。如果最终找到匹配的 catch 处理程序，则该处理程序会运行，执行将继续在捕获方法的 catch 处理程序后的第一条语句处进行。

> **重要** 捕获异常后，执行将继续在包含捕获异常的 catch 块的方法中。如果异常发生在包含 catch 处理程序的方法以外的方法中，控制权不会返回到导致异常的方法。

如果在沿调用方法列表逐级回溯后，运行时仍无法找到匹配的 catch 处理程序，程序将因未处理的异常而终止。

你可以轻松检查应用程序生成的异常。如果你在 Microsoft Visual Studio 2010 的调试模式下运行应用程序（即，你在“调试”菜单上选择了“开始调试”来运行应用程序），并且发生异常，则会出现类似于下图所示的对话框，并且应用程序暂停，这有助于你确定异常的原因：

![](img/463ad6792591f4a313df4fe3bda5f9d3_142_0.png)

应用程序会在导致异常的语句处停止，并且你会进入调试器。你可以检查变量的值，可以更改变量的值，并且可以使用“调试”工具栏和各种调试窗口从异常发生的点开始逐步执行代码。

## 使用多个 catch 处理程序

前面的讨论强调了不同的错误会抛出不同类型的异常以表示不同类型的故障。为应对这些情况，你可以提供多个 catch 处理程序，一个接一个，如下所示：

```
try
{
    int leftHandSide = int.Parse(lhsOperand.Text);
    int rightHandSide = int.Parse(rhsOperand.Text);
    int answer = doCalculation(leftHandSide, rightHandSide);
    result.Text = answer.ToString();
}
catch (FormatException fEx)
{
    //...
}
catch (OverflowException oEx)
{
    //...
}
```

如果 try 块中的代码抛出 FormatException 异常，则 FormatException 异常的 catch 块中的语句会运行。如果代码抛出 OverflowException 异常，则 OverflowException 异常的 catch 块会运行。

> 注意 如果 FormatException catch 块中的代码生成 OverflowException 异常，它不会导致相邻的 OverflowException catch 块运行。相反，异常会传播到调用此代码的方法，如前面本节所述。

## 捕获多个异常

C# 和 Microsoft .NET Framework 提供的异常捕获机制非常全面。.NET Framework 定义了许多类型的异常，你编写的任何程序都可以抛出其中大部分异常。你不太可能想要为代码可能抛出的每种可能异常编写 catch 处理程序。那么，如何确保你的程序捕获并处理所有可能的异常呢？

这个问题的答案在于不同异常之间的关系。异常被组织成称为继承层次结构的家族。（你将在第 12 章“使用继承”中了解继承。）FormatException 和 OverflowException 都属于名为 SystemException 的家族，许多其他异常也是如此。SystemException 本身是更广泛家族（名为 Exception）的成员，Exception 是所有异常的始祖。如果你捕获 Exception，处理程序将捕获可能发生的每种异常。

> 注意 Exception 家族包含多种多样的异常，其中许多是供 .NET Framework 各个部分使用的。其中一些比较深奥，但了解如何捕获它们仍然很有用。

下一个示例展示了如何捕获所有可能的异常：

```csharp
try
{
    int leftHandSide = int.Parse(lhsOperand.Text);
    int rightHandSide = int.Parse(rhsOperand.Text);
    int answer = doCalculation(leftHandSide, rightHandSide);
    result.Text = answer.ToString();
}
catch (Exception ex) // this is a general catch handler
{
    //...
}
```

