

## 调用方法的语法

```
[this.]MethodName([argumentList])
```

## 调用没有参数的方法的语句

```
this.DisableButtons();
```

## 传递一个参数的语句

```
decimal discountPercent = this.GetDiscountPercent(subtotal);
```

## 传递三个参数的语句

```
decimal futureValue = CalculateFutureValue(monthlyInvestment, monthlyInterestRate, months);
```

## 调用方法的 IntelliSense 功能

![](img/02fb839fef7d0d6dbcc9389ed7c298da_184_0.png)

## 描述

- 调用方法时，你需要编写一个参数列表，其中包含传递给方法的参数。可以按位置或按名称传递参数。有关按名称传递参数的更多信息，请参见图 6-3。
- 按位置传递参数时，参数的顺序必须与方法定义的参数列表中的参数顺序相同。
- 传递给方法的参数必须具有与其对应参数兼容的数据类型。但是，参数的名称不需要与参数的名称匹配。
- 调用方法时，传递给方法的参数列表中的参数必须与方法定义的参数列表中的参数顺序相同，并且必须具有兼容的数据类型。但是，参数的名称不需要与参数的名称匹配。
- 调用方法时，Visual Studio 的 IntelliSense 功能可帮助你输入方法名和方法的参数。

## 如何使用可选参数

编写方法时，你可能偶尔希望为一个或多个参数提供默认值，以防用户未为其提供值。为此，可以使用 C# 中称为可选参数的功能。图 6-3 说明了可选参数的工作原理。

要声明可选参数，请为该参数分配一个默认值。然后，如果未向此参数传递值，将使用默认值。例如，在本图中的 FutureValue 方法中，每月投资参数是必需的，但利率和月数参数是可选的。

调用此方法的第一个语句为所有三个参数传递参数。这与所有参数都是必需时的工作方式完全相同。但是，第二个语句省略了第三个参数的参数。因此，将使用该参数的默认值。

使用可选参数时，你应该意识到它们必须在所有必需参数之后编写。此外，你不能省略一个可选参数的参数，然后为参数列表中稍后出现的另一个可选参数传递参数。至少，如果按位置传递参数，则不能这样做。但是，如果按名称传递参数，可以省略任何可选参数的参数。

## 如何按名称传递参数

按名称传递参数时，请编写参数名称，后跟冒号和参数的名称。图 6-3 中调用 FutureValue 方法的第三个和第四个语句对此进行了说明。这两个语句都向第一个和第三个参数传递参数，但省略了第二个参数的参数。两者之间的唯一区别是参数的编码顺序不同。这是按名称传递参数的另一个优点。

你还可以按位置传递一些参数，按名称传递一些参数，如最后一个语句所示。在此，第一个参数按位置向第一个参数传递值，第二个参数按名称向第三个参数传递值。

## 可选参数的语法

```
type parameterName = defaultvalue
```

## 带有两个可选参数的 GetFutureValue 方法

```
private decimal GetFutureValue(decimal monthlyInvestment,
    decimal monthlyInterestRate = 0.05m, int months = 12)
{
    decimal futureValue = 0m;
    for (int i = 0; i < months; i++)
    {
        futureValue = (futureValue + monthlyInvestment) *
            (1 + monthlyInterestRate);
    }
    return futureValue;
}
```

## 向函数传递所有三个参数的语句

```
decimal futureValue =
this.GetFutureValue(monthlyInvestment, monthlyInterestRate, months);
```

## 省略第三个参数参数的语句

```
decimal futureValue =
this.GetFutureValue(monthlyInvestment, monthlyInterestRate);
```

## 按名称传递两个参数参数的两个语句

```
decimal futureValue =
this.GetFutureValue(monthlyInvestment: monthlyInvestment, months: months)
decimal futureValue =
this.GetFutureValue(months: months, monthlyInvestment: monthlyInvestment)
```

## 按位置传递一个参数并按名称传递一个参数的语句

```
decimal futureValue =
this.GetFutureValue(monthlyInvestment, months: months)
```

## 描述

- 方法的参数列表可以包含一个或多个可选参数。然后，调用过程时不必为这些参数提供值。
- 可选参数必须分配一个常量值作为其默认值。然后，如果未为该参数提供值，将使用默认值。
- 如果将参数定义为可选，则参数列表中该参数之后的每个参数都必须定义为可选。
- 如果按位置向可选参数传递值，则必须向该参数之前的每个其他参数传递值。
- 使用可选参数时，你可能还希望按名称传递参数。为此，请编写参数名称，后跟冒号，再后跟参数名。
- 按名称传递参数时，可以按任何顺序编写参数，并可以省略任何可选参数。
- 还可以结合使用这两种传递参数的技术，按位置传递一些参数，按名称传递其他参数。

## 如何使用重构创建新方法及其调用语句

在第 3 章中，你了解了 *重构*，它是指修订和重构现有代码的过程。当你想要从事件处理程序中的某些代码创建新方法时，这尤其有帮助。图 6-4 说明了此过程。要重构代码，只需选择要从中创建方法的代码，右键单击所选代码，从重构子菜单中选择“提取方法”命令，并为新方法输入名称。

在此图中，你可以看到重构既创建了调用语句，也创建了名为 CalculateFutureValue 的新方法。此方法与图 6-1 中的 CalculateFutureValue 方法之间唯一的显著区别是，重构后的方法包含 *静态* 关键字。同样，重构后的调用方法的语句与图 6-2 中的调用语句之间唯一的显著区别是，调用语句不使用 this 关键字。这是必要的，因为 this 关键字引用的是从窗体类创建的对象。因此，不能使用 this 关键字来调用静态方法。有关使用静态方法的更多信息，请参见第 12 章。

顺便说一句，对于 CalculateFutureValue 方法，static 关键字不是必需的。因此，如果需要，可以从方法中删除此关键字。然后，如果需要，可以使用 this 关键字来调用此方法。但是，使用重构创建新方法时生成的所有代码都无需任何更改即可工作，因此通常不需要对其进行编辑。

这非常强大！只需几次鼠标单击和按键，就可以从事件处理程序中提取方法。这反过来可以通过保持事件处理程序简短且易于阅读，使你的代码更易于管理。

## 带有所选语句的 btnCalculate_Click 方法

```
private void btnCalculate_Click(object sender, EventArgs e)
{
    decimal monthlyInvestment = Convert.ToDecimal(txtMonthlyInvestment.Text);
    decimal yearlyInterestRate = Convert.ToDecimal(txtInterestRate.Text);
    int years = Convert.ToInt32(txtYears.Text);

    int months = years * 12;
    decimal monthlyInterestRate = yearlyInterestRate / 12 / 100;

    decimal futureValue = 0m;
    for (int i = 0; i < months; i++)
    {
        futureValue = (futureValue + monthlyInvestment)
            * (1 + monthlyInterestRate);
    }

    txtFutureValue.Text = futureValue.ToString("c");
    txtMonthlyInvestment.Focus();
}
```

## 替换所选代码的方法调用

```
decimal FutureValue = CalculateFutureValue(monthlyInvestment, months,
    monthlyInterestRate);
```

## 添加到类中的方法

```
private static decimal CalculateFutureValue(decimal monthlyInvestment,
    int months, decimal monthlyInterestRate)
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

## 如何使用重构从现有代码创建新方法

- 1. 选择要从中创建新方法的代码。然后，右键单击所选内容，并从快捷菜单中选择“重构”→“提取方法”。
- 2. 在“提取方法”对话框中，输入要用于新方法的名称，然后单击“确定”。这会向类中添加一个新方法，并用调用该方法的调用语句替换所选代码。

## 描述

- 如果要从现有代码中提取方法，重构的“提取方法”命令使此操作变得容易。
- 请注意上述代码中，重构后的代码在方法调用中不使用 this 关键字，但在方法声明中包含 static 关键字。你将在第 12 章中了解更多有关 static 关键字的信息。

