

## 调用方法的语法

```
[this.]MethodName([argumentList])
```

## 调用无参数方法的语句

```
this.DisableButtons();
```

## 传递一个参数的语句

```
decimal discountPercent = this.GetDiscountPercent(subtotal);
```

## 传递三个参数的语句

```
decimal futureValue = CalculateFutureValue(
    monthlyInvestment, monthlyInterestRate, months);
```

## 调用方法的 IntelliSense 功能

![](img/71238040e6ebdb807ff663de9d2d2b61_192_0.png)

### 描述

- 调用方法时，你需要编写一个参数列表，其中包含传递给方法的参数。你可以按位置或按名称传递参数。有关按名称传递参数的更多信息，请参见图 6-3。
- 按位置传递参数时，参数的顺序必须与方法定义的参数列表中的参数顺序相同。
- 传递给方法的参数必须具有与其对应参数兼容的数据类型。但是，参数名称不需要与参数名匹配。
- 调用方法时，Visual Studio 的 IntelliSense 功能可帮助你输入方法名和方法参数。

## 如何使用可选参数

编写方法时，你可能偶尔希望为一个或多个参数提供默认值，以防用户未为其提供值。为此，你可以使用 C# 中称为可选参数的功能。图 6-3 说明了可选参数的工作原理。

声明可选参数时，你需要为参数分配一个默认值。然后，如果未向该参数传递值，将使用默认值。例如，在本图的 FutureValue 方法中，每月投资参数是必需的，但利率和月份参数是可选的。

调用此方法的第一个语句为所有三个参数传递参数。这与所有参数均为必需时的工作方式相同。但是，第二个语句省略了第三个参数的参数。因此，将使用该参数的默认值。

使用可选参数时，你应该意识到它们必须编写在所有必需参数之后。此外，你不能省略一个可选参数的参数，然后为参数列表中稍后出现的另一个可选参数传递参数。至少，如果按位置传递参数，你无法这样做。但是，如果按名称传递参数，你可以省略任何可选参数的参数。

## 如何使用命名参数

按名称传递参数时，你需要编写参数名，后跟冒号和参数值。图 6-3 中调用 FutureValue 方法的第三和第四个语句对此进行了说明。这两个语句都向第一个和第三个参数传递参数，但省略了第二个参数的参数。两者之间的唯一区别是参数的编写顺序不同。这是按名称传递参数的另一个优势。

你也可以像最后一个语句所示，按位置传递一些参数，按名称传递一些参数。在这里，第一个参数按位置向第一个参数传递值，第二个参数按名称向第三个参数传递值。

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
this.GetFutureValue(monthlyInvestment, monthlyInterestRate, months)
```

## 省略第三个参数的语句

```
decimal futureValue =
this.GetFutureValue(monthlyInvestment, monthlyInterestRate)
```

## 通过名称传递两个参数的两个语句

```
decimal futureValue =
this.GetFutureValue(monthlyInvestment:monthlyInvestment, months:months)
decimal futureValue =
this.GetFutureValue(months:months, monthlyInvestment:monthlyInvestment)
```

## 一个按位置传递一个参数、一个按名称传递参数的语句

```
decimal futureValue =
this.GetFutureValue(monthlyInvestment, months:months)
```

### 描述

- 方法的参数列表可以包含一个或多个*可选参数*。然后，调用方法时，你不需要为这些参数提供值。
- 可选参数必须分配一个常量值作为其默认值。然后，如果未为该参数提供值，将使用默认值。
- 如果将参数定义为可选，则参数列表中该参数之后的每个参数都必须定义为可选。
- 如果按位置向可选参数传递值，则必须向该参数之前的每个其他参数传递值。
- 使用可选参数时，你可能还想*按名称传递参数*。为此，你需要编写参数名，后跟冒号，再后跟参数名。
- 按名称传递参数时，你可以按任何顺序编写参数，并且可以省略任何可选参数。
- 你还可以结合这两种传递参数的技术，按位置传递一些参数，按名称传递其他参数。

## 如何使用重构创建新方法及其调用语句

在第 3 章中，你了解了*重构*，它是指修订和重构现有代码的过程。当你想要从事件处理程序中的某些代码创建新方法时，这尤其有帮助。图 6-4 说明了此过程。要重构代码，你可以选择要从中创建方法的代码，按 Ctrl + 句点 (.)，然后从左边距灯泡下方出现的快速操作菜单中选择“提取方法”。你也可以通过右键单击选定的代码，并在显示的快捷菜单中选择“快速操作”来显示此菜单。然后，你可以为新方法输入名称，并在显示的重命名对话框中单击“应用”。

在此图中，你可以看到重构创建了一个调用语句和一个名为 CalculateFutureValue 的新方法。此方法与图 6-1 中的 CalculateFutureValue 方法之间唯一显著的区别是，重构后的方法包含 *static* 关键字。同样，重构后的调用方法的语句与图 6-2 中的调用语句之间唯一显著的区别是，调用语句不使用 this 关键字。这是必要的，因为 this 关键字引用的是从窗体类创建的对象。因此，你不能使用 this 关键字来调用静态方法。有关使用静态方法的更多信息，请参见第 12 章。

顺便说一句，对于 CalculateFutureValue 方法，static 关键字不是必需的。因此，如果需要，你可以从方法中删除此关键字。然后，如果需要，你可以使用 this 关键字来调用此方法。但是，使用重构创建新方法时生成的所有代码都可以在不进行任何更改的情况下工作，因此通常不需要对其进行编辑。

这很强大！只需几次鼠标单击和按键，你就可以从事件处理程序中提取方法。这反过来可以通过保持事件处理程序更短、更易读来使你的代码更易于管理。

## 带有选定语句的 btnCalculate_Click 方法

```csharp
private void btnCalculate_Click(object sender, EventArgs e)
{
    decimal monthlyInvestment =
        Convert.ToDecimal(txtMonthlyInvestment.Text);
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

## 替换选定代码的方法调用

```csharp
decimal futureValue = CalculateFutureValue(monthlyInvestment, months,
    monthlyInterestRate);
```

## 添加到类中的方法

```csharp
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

- 1. 选择要从中创建新方法的代码，按 Ctrl + 句点 (.)，然后从显示的快速操作菜单中选择“提取方法”。这会将名为 NewMethod 的方法添加到类中，用调用该方法的语句替换选定的代码，并显示方法名称的重命名对话框。
- 2. 输入要用于新方法的名称，然后单击“应用”按钮。

### 描述

- 如果要从现有代码中提取方法，重构通过其“提取方法”命令使此变得容易。
- 请注意上面的代码中，重构后的代码在方法调用中不使用 this 关键字，但在方法声明中包含 static 关键字。你将在第 12 章中了解更多关于 static 关键字的信息。

