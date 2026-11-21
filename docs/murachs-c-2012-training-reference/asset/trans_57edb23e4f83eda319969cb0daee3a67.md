

## try-catch 语句的完整语法

```
try { statements }
[catch(MostSpecificException [exceptionName]) { statements }]...
[catch(NextMostSpecificException [exceptionName]) { statements }]...
[catch(LeastSpecificException [exceptionName]) { statements }]
[finally { statements }]
```

## 捕获两个特定异常的 try-catch 语句

```
try
{
    decimal monthlyInvestment =
        Convert.ToDecimal(txtMonthlyInvestment.Text);
    decimal yearlyInterestRate =
        Convert.ToDecimal(txtInterestRate.Text);
    int years = Convert.ToInt32(txtYears.Text);
}
catch(FormatException) // a specific exception
{
    MessageBox.Show(
        "A format exception has occurred. Please check all entries.",
        "Entry Error");
}
catch(OverflowException) // another specific exception
{
    MessageBox.Show(
        "An overflow exception has occurred. Please enter smaller values.",
        "Entry Error");
}
catch(Exception ex) // all other exceptions
{
    MessageBox.Show(ex.Message, ex.GetType().ToString());
}
finally // this code runs whether or not an exception occurs
{
    PerformCleanup();
}
```

## 描述

- 可以为 try 块中可能发生的每种异常类型编写一个 catch 块。如果编写多个 catch 块，必须先编写针对最具体异常类型的 catch 块。
- 由于所有异常都是 Exception 类的子类，针对 Exception 类的 catch 块将捕获所有类型的异常。
- 可以在所有 catch 块之后编写一个 finally 块。无论是否发生异常，此块中的代码都会执行。它通常用于释放任何系统资源。

## 如何抛出异常

现在你已经学习了如何捕获异常，准备好学习如何从你编写的方法中抛出异常了。为此，你可以使用 throw 语句，如图 7-6 所示。如你所见，可以使用此语句来抛出新异常或抛出现有异常。

要抛出新异常，请编写 throw 关键字，后跟 new 关键字以及要从中创建异常的异常类名称。（如你在本书后面将看到的，new 关键字是用于从类创建对象的关键字。）这样做时，还可以提供一个字符串参数，用于简要描述异常。该参数将分配给异常的 Message 属性。然后，在处理异常时，可以使用 Message 属性获取此字符串。

此图中的第一个示例说明了 throw 语句的这种用法。在此，在执行计算之前，CalculateFutureValue 方法会检查计算中使用的值是否小于或等于零。如果是，则会抛出从 Exception 类创建的异常。此处显示的两个 throw 语句都包含一个简要描述异常原因的字符串。

通常，只有在发生真正的异常情况时才应抛出异常。在第一个示例中，CalculateFutureValue 方法在接收到负数时无法执行计算。因此，这是一种异常情况，抛出异常是合理的。处理这种情况的另一种方法是返回一个负十进制值（例如 -1.0m）以指示无法执行计算。但是，抛出异常允许你提供异常情况的描述，这通常对可能想要使用此方法的其他程序员很有帮助。

你还可以使用 throw 语句来测试异常处理例程，如第二个示例所示。在此，throw 语句编写在 try-catch 语句的 try 块中。然后，执行此语句时，将执行 catch 块中的代码，因此你可以确保其正常工作。

此图中的第三个示例展示了如何抛出现有异常。如果你需要捕获异常、执行部分处理异常的一些操作，然后再次抛出异常以便另一个异常处理程序完成处理，这种技术很有用。在此，ToDecimal 方法在 try 块中用于将用户在文本框中输入的值转换为十进制数。如果用户输入的值不是有效的十进制数，则会抛出 FormatException。然后，catch 块捕获此异常，将焦点移至文本框，并重新抛出异常。这样，调用方法也可以捕获异常并执行一些额外处理。

## 抛出新异常的语法

```
throw new ExceptionClass(message);
```

## 抛出现有异常的语法

```
throw exceptionName;
```

## 发生异常情况时抛出异常的方法

```
private decimal CalculateFutureValue(decimal monthlyInvestment,
    decimal monthlyInterestRate, int months)
{
    if (monthlyInvestment <= 0)
        throw new Exception("Monthly Investment must be greater than 0.");
    if (monthlyInterestRate <= 0)
        throw new Exception("Interest Rate must be greater than 0.");
    .
    .
    .
}
```

## 用于测试目的抛出异常的代码

```
try
{
    decimal subtotal = Convert.ToDecimal(txtSubtotal.Text);
    throw new Exception("An unknown exception occurred.");
}
catch (Exception ex)
{
    MessageBox.Show(ex.Message + "\n\n"
    + ex.GetType().ToString() + "\n"
    + ex.StackTrace, "Exception");
}
```

## 重新抛出异常的代码

```
try
{
    Convert.ToDecimal(txtSubtotal.Text);
}
catch (FormatException fe)
{
    txtSubtotal.Focus();
    throw fe;
}
```

## 何时抛出异常

- 当方法遇到无法完成其任务的情况时。
- 当你想要生成异常以测试异常处理程序时。
- 当你想要捕获异常、执行一些处理，然后再次抛出异常时。

## 描述

- 可以使用 throw 语句抛出新异常或现有异常。创建新异常时，可以指定分配给 Message 属性的字符串。

## 带有异常处理的 Future Value 应用程序

图 7-7 展示了你在上一章中看到的 Future Value 应用程序的改进版本。如你所见，此版本使用结构化异常处理来捕获用户单击窗体上的 Calculate 按钮时可能抛出的任何异常。

要捕获异常，btnCalculate_Click 方法中的所有语句都编写在 try 块内。然后，第一个 catch 块处理如果用户在某个文本框中输入无效数字格式的数据时抛出的任何格式异常。接下来，第二个 catch 块处理如果用户输入过大的数字时抛出的任何溢出异常。如果抛出其中任何异常，catch 块中的代码将显示一个对话框，描述异常并指示用户可以采取的纠正措施。

虽然前两个 catch 块捕获特定异常，但第三个 catch 块捕获所有其他异常。由于这些异常的原因未知，应用程序使用异常的属性和方法在对话框中显示有关异常的一些信息。在此，异常类的名称显示在对话框的标题栏中，异常的简要描述显示在对话框的正文中。这样，用户就能够向将要修复此错误的人提供有关异常的一些信息。

请注意，第三个 catch 块不能使用 e 作为异常的名称，因为 e 用于 System.EventArgs 参数。相反，此 catch 块使用 ex 作为 Exception 对象的名称。

还请注意，如果在 CalculateFutureValue 方法中发生异常，该方法不会捕获该异常。因此，异常会传回给调用方法，在此例中为 btnCalculate_Click。然后，该方法中的相应 catch 块处理该异常。

