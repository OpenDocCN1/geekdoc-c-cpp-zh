

## 编写方法的基本语法

```
{public|private} returnType MethodName([parameterList])
{
    statements
}
```

## 无参数且无返回类型的方法

```
private void DisableButtons()
{
    btnCalculate.Enabled = false;
    btnExit->Enabled = false;
}
```

## 具有一个参数并返回 double 值的方法

```
private double GetDiscountPercent(double subtotal)
{
    double discountPercent = 0;
    if (subtotal > 500)
        discountPercent = .2;
    else
        discountPercent = .1;
    return discountPercent;
}
```

## 具有三个参数并返回 double 值的方法

```
private double CalculateFutureValue(double monthlyInvestment,
    double monthlyInterestRate, int months)
{
    double futureValue = 0;
    for (int i = 0; i < months; i++)
    {
        futureValue = (futureValue + monthlyInvestment)
            * (1 + monthlyInterestRate);
    }
    return futureValue;
}
```

## 说明

- 要允许其他类访问方法，请使用 `public` 访问说明符。要阻止其他类访问方法，请使用 `private` 说明符。
- 要编写不返回数据的方法，请将 `void` 关键字用作返回类型。要编写返回数据的方法，请在方法声明中编写返回类型，并在方法体中编写 `return` 语句。`return` 语句结束当前方法的执行，并将指定值返回给调用方法。
- 在方法的括号内，可以编写包含一个或多个参数的可选参数列表，参数之间用逗号分隔。编写参数时，必须指定数据类型，并为参数提供名称。
- 方法名称加上其参数列表构成方法的签名，签名必须唯一。

## 如何调用方法

图 6-2 展示了如何调用在窗体类中编写的方法。到现在，你应该已经熟悉调用方法的基本语法，因此此图中的大部分内容应属于复习。首先，你可以键入可选的 `this` 关键字，以指定被调用的方法位于当前类中，后跟箭头运算符和方法名称。否则，只需编写方法名称，即默认为当前类。

如果方法需要参数，请在方法名称后的括号内编写参数列表。否则，可以编写一对空括号。在继续之前，你应该意识到 `parameter` 和 `argument` 这两个术语经常混用。然而，在本书中，我们将使用 `parameter` 来指代方法声明中的变量，并使用 `argument` 来指代传递给方法的值。

此图中的三个示例展示了如何调用在图 6-1 中看到的三个方法。第一个示例调用 `DisableButtons` 方法，该方法没有参数。因此，该语句不包含任何参数。此外，该方法不返回任何数据，因此该语句仅调用该方法。

第二个示例调用 `GetDiscountPercent` 方法。由于此方法定义有一个参数，调用它的语句传递一个参数。在此示例中，该参数是名为 `subtotal` 的变量。不过，你也可以将参数编写为文字值，例如 `49.50`。此外，由于此方法返回一个值，方法调用作为赋值语句的一部分进行编写。执行此语句时，由该方法返回的值（声明为 `double` 类型）将赋给名为 `discountPercent` 的变量（同样声明为 `double`）。

第三个示例展示了如何调用需要三个参数的方法。调用此类方法时，必须确保传递正确数量且数据类型正确的参数。否则，代码无法编译。此外，必须确保按方法中声明相应参数的相同顺序传递参数。否则，方法将无法正确工作。

在此图中，参数的名称与图 6-1 中显示的相应参数的名称相同。这是一种常见做法，可使代码更易于读写。然而，这不是强制性的。因此，编写参数时可以使用任何喜欢的名称。

调用返回值的方法时，可以将该值赋给变量，如本图中第二和第三个示例所示。不过，也可以在表达式中编写方法调用。例如，可以像这样在表达式中使用 `GetDiscountPercent` 方法：

```
total = subtotal * (1 - this->GetDiscountPercent(subtotal));
```

在这种情况下，方法返回的 `double` 值将用于执行计算。

## 调用方法的语法

```
[this->]MethodName [(argumentList)]
```

## 调用无参数方法的语句

```
this->DisableButtons();
```

## 传递一个参数的语句

```
double discountPercent = this->GetDiscountPercent(subtotal);
```

## 传递三个参数的语句

```
double futureValue = CalculateFutureValue(
monthlyInvestment, monthlyInterestRate, months);
```

## 调用方法的 IntelliSense 功能

![](img/d01353d46586237b3644ce924377c2d1_172_0.png)

## 说明

- 调用方法时，传递给方法的参数列表中编写的参数必须与方法定义的参数列表中的参数顺序相同，并且必须具有兼容的数据类型。不过，传递的参数名称不需要与方法中定义的参数名称匹配。
- 调用方法时，Visual Studio 的 IntelliSense 功能可帮助你输入方法名和方法的参数。

## 何时以及如何按引用和按值传递参数

默认情况下，传递给方法的参数是按值传递的。这意味着每个传递变量的值都会复制到方法中的相应参数。因此，方法可以更改参数的值，而不会影响调用方法中变量的值。

不过，在某些情况下，你希望能够从被调用方法更改调用方法中变量的值。为此，可以按引用传递参数，如图 6-3 所示。在此，`&` 符号包含在参数列表的参数类型末尾。然后，调用方法时，将为相应参数指定的变量的引用传递给方法。因此，如果方法更改了参数的值，也会更改调用方法中变量的值。

在此图中，前三个参数按值传递，但第四个参数按引用传递。然后，当方法更改第四个参数时，调用方法中的变量会被更改。因此，该方法不需要返回 `futureValue` 变量的值。

不过，一般来说，按值传递参数优于按引用传递。这样，被调用方法就无法更改调用方法中的数据。如果你希望方法返回两个或多个值而不是仅一个值，该怎么办？最佳做法是返回一个包含这些值的对象，你将在第 3 节中学习如何实现这一点。

## 按引用传递的参数的语法

```
type& variableName
```

## 名为 CalculateFutureValue 且需要四个参数的方法

```
private: void CalculateFutureValue(double monthlyInvestment,
    double monthlyInterestRate, int months, double& futureValue)
{
    for (int i = 0; i < months; i++)
    {
        futureValue = (futureValue + monthlyInvestment)
            * (1 + monthlyInterestRate);
    }
}
```

## 与 CalculateFutureValue 方法配合使用的三条语句

```
double futureValue = 0;
this->CalculateFutureValue(monthlyInvestment,
    monthlyInterestRate, months, futureValue);
txtFutureValue->Text = futureValue.ToString("C");
```

## 说明

- 调用方法时，每个参数可以按值或按引用传递给方法。
- 如果按值传递参数，被调用方法无法更改调用方法中变量的值。这是因为传递的是变量的副本，而不是变量本身。
- 如果按引用传递参数，并且被调用方法更改了相应参数的值，则调用方法中变量的值会被更改。这是因为传递的参数提供了一个指向调用方法中变量的引用。
- 默认情况下，参数按值传递。要按引用传递参数，请使用 `&` 符号，如上所示。
- 当按引用传递参数并在被调用方法中更新参数时，不必使用 `return` 语句来返回参数的值。

