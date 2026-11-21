

## 如何抛出异常

既然你已经学会了如何捕获异常，现在就可以学习如何从你编写的方法中抛出异常了。为此，你可以使用 throw 语句，如图 7-6 所示。如你所见，你可以使用此语句来抛出新异常，也可以抛出现有异常。

要抛出新异常，你需要编写 throw 关键字，后跟 new 关键字以及你想用来创建异常的异常类名称。（如你在本书后面将看到的，new 关键字是用于从类创建对象的关键字。）这样做时，你还可以提供一个字符串参数，用于简要描述异常。该参数将被赋给异常的 Message 属性。然后，在处理异常时，你可以使用 Message 属性来获取这个字符串。

throw 语句的这种用法在本图的第一个示例中有所展示。在此，在执行计算之前，CalculateFutureValue 方法会检查计算中使用的值是否小于或等于零。如果是，则会抛出一个从 Exception 类创建的异常。此处显示的两个 throw 语句都包含一个简要描述异常原因的字符串。

通常，你应该仅在发生真正的异常情况时才抛出异常。在第一个示例中，当 CalculateFutureValue 方法接收到负数时，无法执行计算。因此，这是一个异常情况，抛出异常是合理的。处理这种情况的另一种方法是返回一个负十进制值（例如 -1.0m），以指示无法执行计算。但是，抛出异常允许你提供对异常情况的描述，这通常对可能想要使用此方法的其他程序员很有帮助。

你还可以使用 throw 语句来测试异常处理例程，如第二个示例所示。在此，throw 语句被编写在 try-catch 语句的 try 块中。然后，当此语句执行时，catch 块中的代码会被执行，因此你可以确保其正常工作。

本图中的第三个示例展示了如何抛出现有异常。如果你需要捕获异常、执行部分处理异常的某些操作，然后再次抛出异常以便另一个异常处理程序完成处理，此技术非常有用。在此，ToDecimal 方法在 try 块中用于将用户在文本框中输入的值转换为十进制数。如果用户输入的值不是有效的十进制数，则会抛出 FormatException。然后，catch 块捕获此异常，将焦点移至文本框，并重新抛出异常。这样，调用方法也可以捕获异常并执行一些额外处理。

## 抛出新异常的语法

```
throw new ExceptionClass([message]);
```

## 抛出现有异常的语法

```
throw exceptionName;
```

## 在发生异常情况时抛出异常的方法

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
}
```

## 用于测试目的而抛出异常的代码

```
try
{
    decimal subtotal = Convert.ToDecimal(txtSubtotal.Text);
    throw new Exception("An unknown exception occurred.");
}
catch (Exception ex)
{
    MessageBox.Show(ex.Message + "\\n\\n"
        + ex.GetType().ToString() + "\\n"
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

- 你可以使用 throw 语句抛出新异常或现有异常。创建新异常时，可以指定一个将被赋给 Message 属性的字符串。

## 带有异常处理的未来值应用程序

图 7-7 展示了你在上一章中看到的未来值应用程序的改进版本。如你所见，此版本使用结构化异常处理来捕获用户在窗体上单击计算按钮时可能抛出的任何异常。

要捕获异常，btnCalculate_Click 方法中的所有语句都编写在 try 块中。然后，第一个 catch 块处理如果用户在某个文本框中输入无效数字格式的数据时抛出的任何格式异常。接下来，第二个 catch 块处理如果用户输入过大的数字时抛出的任何溢出异常。如果抛出其中任何异常，catch 块中的代码会显示一个描述异常并指示用户可采取的纠正措施的对话框。

虽然前两个 catch 块捕获特定异常，但第三个 catch 块捕获所有其他异常。由于这些异常的原因未知，应用程序使用异常的属性和方法在对话框中显示有关异常的一些信息。在此，异常类的名称显示在对话框的标题栏中，异常的简要描述显示在对话框的正文中。这样，用户就能够向将要修复此错误的人提供有关异常的一些信息。

请注意，第三个 catch 块不能使用 e 作为异常的名称，因为 e 用于 EventArgs 参数。相反，此 catch 块使用 ex 作为 Exception 对象的名称。

还请注意，如果在 CalculateFutureValue 方法中发生异常，该异常不会被该方法捕获。因此，异常会被传回给调用方法，在此例中即 btnCalculate_Click。然后，该方法中的相应 catch 块处理该异常。

## 带有异常处理的未来值应用程序的代码

```
private void btnCalculate_Click(object sender, EventArgs e)
{
    try
    {
        decimal monthlyInvestment =
            Convert.ToDecimal(txtMonthlyInvestment.Text);
        decimal yearlyInterestRate =
            Convert.ToDecimal(txtInterestRate.Text);
        int years = Convert.ToInt32(txtYears.Text);

        decimal monthlyInterestRate = yearlyInterestRate / 12 / 100;
        int months = years * 12;

        decimal futureValue = this.CalculateFutureValue(
            monthlyInvestment, monthlyInterestRate, months);
        txtFutureValue.Text = futureValue.ToString("c");
        txtMonthlyInvestment.Focus();
    }
    catch(FormatException)
    {
        MessageBox.Show(
            "Invalid numeric format. Please check all entries.",
            "Entry Error");
    }
    catch(OverflowException)
    {
        MessageBox.Show(
            "Overflow error. Please enter smaller values.",
            "Entry Error");
    }
    catch(Exception ex)
    {
        MessageBox.Show(
            ex.Message,
            ex.GetType().ToString());
    }
}
```

```
private decimal CalculateFutureValue(decimal monthlyInvestment,
    decimal monthlyInterestRate, int months)
{
    decimal futureValue = 0m;
    for (int i = 0; i < months; i++)
    {
        futureValue = (futureValue + monthlyInvestment)
            * (1 + monthlyInterestRate);
    }

    return futureValue;
}
```

## 如何验证数据

每当用户输入数据时，通常都需要检查该数据以确保其有效。这称为 *数据验证*。当输入无效时，应用程序需要显示错误消息，并给用户另一次输入有效数据的机会。这需要重复，直到窗体上的所有输入都有效。

## 如何验证单个输入

当用户在文本框中输入文本时，你可能需要执行多种类型的数据验证。特别是，执行图 7-8 中所示的三种数据验证类型很常见。

首先，如果应用程序要求用户在文本框中输入值，你可以检查文本框的 Text 属性，以确保用户已输入一个或多个字符。其次，如果应用程序要求用户在文本框中输入数字，你可以在 if 语句中使用适当类的 TryParse 方法，以检查文本框的 Text 属性是否可以转换为适当的数值数据类型。第三，如果应用程序要求用户输入指定范围内的数字，你可以使用 if-else 语句来检查该数字是否在该范围内。这称为 *范围检查*。

虽然此图仅展示了如何检查用户在文本框中输入的数据，但相同的原则也适用于其他类型的控件。在第 10 章中，你将了解有关验证其他类型控件中输入内容的更多信息。此外，虽然此图仅展示了如何检查数字的范围，但你也可以检查字符串和日期，以确保它们在某些范围内。你将在第 9 章中了解有关使用日期和字符串的更多信息。

通常，执行数据验证的代码会阻止异常被抛出。例如，如果用户未在每月投资文本框中输入值，此图中的代码会显示一个对话框，并将焦点移至每月投资文本框。如果你没有包含此代码，当应用程序尝试将空字符串转换为数值数据类型时，就会发生异常。

