

## 如何编写 switch 语句

图 5-4 展示了如何使用 switch 语句。这是一种称为 case 结构的控制结构的 C# 实现，它允许你为不同的情况编写不同的操作。switch 语句有时可以用于替代带有 else if 子句的 if 语句。

要编写 switch 语句，首先编写 switch 关键字，后跟一个 switch 表达式。该表达式必须求值为图中列出的数据类型之一。在 switch 表达式之后，你可以编写一个或多个 case 标签，表示 switch 表达式的可能值。然后，当 switch 表达式与 case 标签指定的值匹配时，标签后面的语句将被执行。switch 语句还可以包含一个 default 标签，用于标识当 case 标签指定的任何值都与 switch 表达式不匹配时要执行的语句。所有这些 case 标签都在 switch 语句的大括号内编写。

当你编写 case 标签或 default 标签时，必须确保在其后编写冒号。然后，如果标签包含一个或多个语句，你必须编写一个 break 语句来退出 switch 语句。本章后面你将看到，你也可以使用 break 语句退出循环。

switch 语句中的每个标签都需要 break 语句，因为 C# 不允许执行落入下一个标签。这被称为无穿透规则。此规则的唯一例外是不包含任何语句的 case 标签。在这种情况下，将执行以下标签中的语句。

本图中的第一个示例展示了如何编写一个 switch 语句，该语句根据名为 customerType 的字符串变量中的值设置折扣百分比。如果客户类型是 R，折扣百分比设置为 .1。如果客户类型是 C，折扣百分比设置为 .2。否则，折扣百分比设置为默认值 0。

请注意，在本示例中，即使 default 标签是最后一个标签，它仍然必须以 break 语句结尾。你还应该意识到，你可以按任何顺序编写 case 和 default 标签。但是，通常的做法是将 default 标签编写在最后。

第二个示例类似，但它不包含 default 标签。因此，如果 case 标签中的任何值都与 switch 表达式不匹配，则不会执行任何代码。另一个区别是，第一个 case 标签不包含任何语句。因此，如果客户类型是 R，执行将落入下一个 case 标签。这意味着，如果客户类型是 R 或 C，折扣百分比将设置为 .2。

当你使用 switch 语句时，可以在语句的 case 中编写 if 语句。你还可以在另一个 switch 语句的 case 中编写 switch 语句。这可以使 switch 语句更加有用。但是，通常，程序员更喜欢使用 if-else 语句而不是 switch 语句，因为 if-else 语句没有那么多限制。

## switch 语句的语法

```
switch (switchExpression)
{
   case constantExpression:
      statements
      break;
   [case constantExpression:
      statements
      break;] ...
   [default:
      statements
      break;]
}
```

## 带有 default 标签的 switch 语句

```
switch (customerType)
{
   case "R":
      discountPercent = .1m;
      break;
   case "C":
      discountPercent = .2m;
      break;
   default:
      discountPercent = .0m;
      break;
}
```

## 落入第一个 case 标签的 switch 语句

```
switch (customerType)
{
   case "R":
   case "C":
      discountPercent = .2m;
      break;
   case "T":
      discountPercent = .4m;
      break;
}
```

## 说明

- switch 语句首先对其 switch 表达式求值。该表达式必须求值为字符串、char、long、sbyte、byte、short、ushort、int、uint、long、ulong 或 bool 类型。
- 对 switch 表达式求值后，switch 语句将控制权转移到相应的 case 标签。如果控制权未转移到任何一个 case 标签，则执行可选的 default 标签。
- break 语句退出 switch 语句。如果标签包含一个或多个语句，该标签必须以 break 语句结尾。
- 如果标签不包含任何语句，代码执行将落入下一个标签。这意味着将执行下一个标签包含的语句。

## Invoice Total 应用程序的增强版本

为了让你更好地了解如何使用 if-else 语句，图 5-5 展示了第 3 章中介绍的 Invoice Total 应用程序的增强版本。这次，应用程序的窗体提供两个用户输入项：客户类型和小计。

如果你查看本图中的事件处理程序，可以看到折扣百分比由嵌套 if 语句确定。例如，如果客户类型是 R 且小计大于或等于 250，则折扣百分比为 .25。或者，如果客户类型是 C 且小计小于 250，则折扣百分比为 .2。

当你像这样编写 if 语句时，最好按逻辑顺序编写条件。例如，客户类型 R 的嵌套 if 语句中的表达式范围从小计小于 100，到小计大于或等于 100 且小于 250，再到小计大于或等于 250。这涵盖了从最小到最大的所有可能小计。虽然你可以按其他顺序编写这些条件，但这会使判断是否覆盖了所有可能性变得更加困难。

为了效率，最好也按从最常发生到最不常发生的顺序编写条件。例如，如果大多数客户是 R 类型，则应首先处理该条件，以便首先对其进行处理。但是，在某些情况下，最高效的顺序可能不是逻辑顺序，因此你需要决定是否值得为了效率而牺牲代码的可读性。通常，性能提升并不显著，因此你可以按最合乎逻辑的顺序编写语句。

如果你愿意，可以使用包含 if 语句的 switch 语句来获得与本图中嵌套 if 语句相同的结果。这甚至可能使代码更易于阅读。另一方面，如果你正确使用缩进，一系列广泛的嵌套 if 语句也应该易于阅读和理解。

当你将 if 和 switch 语句输入到代码编辑器时，请记住，你可以使用代码片段来输入所需的基本 if、else 和 switch 结构，包括代码块的大括号。要回忆如何使用代码片段，可以参考图 3-11。

## 增强的 Invoice Total 窗体

![](img/02fb839fef7d0d6dbcc9389ed7c298da_164_0.png)

## Calculate 按钮的 Click 事件的事件处理程序

```
private void btnCalculate_Click(object sender, System.EventArgs e)
{
    string customerType = txtCustomerType.Text;
    decimal subtotal = Convert.ToDecimal(txtSubtotal.Text);
    decimal discountPercent = .0m;
    if (customerType == "R")
    {
        if (subtotal < 100)
            discountPercent = .0m;
        else if (subtotal >= 100 && subtotal < 250)
            discountPercent = .1m;
        else if (subtotal > 250)
            discountPercent = .25m;
    }
    else if (customerType == "C")
    {
        if (subtotal < 250)
            discountPercent = .2m;
        else
            discountPercent = .3m;
    }
    else
    {
        discountPercent = .4m;
    }
    decimal discountAmount = subtotal * discountPercent;
    decimal invoiceTotal = subtotal - discountAmount;
    txtDiscountPercent.Text = discountPercent.ToString("p1");
    txtDiscountAmount.Text = discountAmount.ToString("c");
    txtTotal.Text = invoiceTotal.ToString("c");
    txtCustomerType.Focus();
}

