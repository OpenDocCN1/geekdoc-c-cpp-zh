

```
{
    Console.WriteLine(
        "Found: {0} {1}",
        firstName,
        lastName);
    customerFound = true;
}
VB:
Dim firstName As String = cust.FirstName.Trim()
Dim lastName As String = cust.LastName.Trim()
If (searchName = cust.FirstName) Then
    Console.WriteLine(
        "Found: {0} {1}",
        cust.FirstName,
        cust.LastName)
    customerFound = True
End If
Next
```

请注意，修复方法是使用 string.Trim 方法从数据中删除多余的空格，并将清理后的结果分配给局部变量。Trim 默认使用空格字符，但具有重载，允许您指定不同的字符，以防您在图 6-16 中看到的实际字符不是空格。其余逻辑使用带有清理数据的变量。

- 3. 按 F5 运行程序，看看修复是否生效。不幸的是，由于发生了一个新错误：NullReferenceException，您被迫停止。与会给您错误数据的运行时错误不同，VS 在代码中发生异常时会大大帮助您中断。下一节将更详细地描述此错误（NullReferenceException），并提供信息，帮助您在程序中发生该问题时进行处理。

## 调试和解决 NullReferenceException 问题

在代码中遇到 NullReferenceException 是一种常见情况，值得讨论，以帮助您有效地处理这些问题。如前一节第 3 步所述，VS 在运行程序时会在 NullReferenceException 处暂停。在此示例中，VS 在清理 LastName 属性的行上暂停，此处重复以方便您查看：

```
C#:
var firstName = cust.FirstName.Trim();
var lastName = cust.LastName.Trim();
```

```
VB:
Dim firstName As String = cust.FirstName.Trim()
Dim lastName As String = cust.LastName.Trim()
```

如果您记得，在 FirstName 和 LastName 属性上调用 Trim 的原因是为了在对数据执行进一步操作之前清理数据。虽然我们关心的是 FirstName，但我们也在 LastName 上调用了 Trim，以帮助防止那里也出现无效数据，以防万一。以下步骤将向您展示如何使用 VS 分析当前情况并对适当的修复做出有效决策。

- 1. 如果 VS 未运行，请重新启动程序并让它运行，直到 VS 在 NullReferenceException 处暂停。

- 2. 将光标悬停在 cust.LastName 上以查看值。或者，您可以查看调试窗口之一以查看值。观察 LastName 为 null。

这是分析中的关键点，即找到为 null 的值。很明显 cust 不是 null，因为上一条语句（清理 FirstName）在没有错误的情况下执行了，通过检查 firstName 变量可以验证这一点。此示例使查找 null 值变得非常容易，因为它发生在 VS 暂停的行上。在更具挑战性的情况下，您可能正在将对象传递给第三方库中的方法，而您没有该代码，VS 将在方法调用所在的行上暂停。在这种情况下，您必须检查传递给方法的值，看是否有任何值为 null。

找到 null 值后，您必须了解代码为何引发 NullReferenceException 错误。null 值是值的缺失，未向变量分配任何内容。如果您尝试引用分配了 null 的变量，将收到 NullReferenceException。这很合理，因为您正在尝试对没有定义的变量执行操作。在此示例中，LastName 为 null，但我们仍然通过调用 Trim 方法来引用 LastName。这不合逻辑，因为没有可修剪的字符串；字符串变量设置为 null。

您希望引发 NullReferenceException，因为它可以保护您免于在代码中执行无效操作。在找到 null 值并确定原因后，是时候找出值为 null 的原因，以便对修复做出明智的决策。

- 3. 在即时窗口中，键入以下命令：

```
C#:
customers.IndexOf(cust)
```

```
VB:
?customers.IndexOf(cust)
```

这将返回 1，即集合 customers 中当前 Customer 记录 cust 的索引。在尝试在数据中查找此对象时，这将节省大量时间。

- 4. 调试器当前暂停在清理 LastName 的行上，NullReferenceException 就发生在那里，断点上有一个黄色箭头。使用鼠标，将黄色错误拖动到调用 GetCustomers 的行上。我们目前正在尝试回答这个问题：该值在哪里变为 null。如果幸运，我们可以在源头阻止它，并可能发现一个值被意外设置为 null 的 bug。

- 5. 按 F11 进入 GetCustomers 方法。VS 将导航到 GetCustomer 方法的第一行。

- 6. 按两次 F10 以查看返回的值。此示例非常简单，您可以直观地看到数据。但是，在实际场景中，您可能会运行查询数据库或其他数据源的代码，并可能将数据准备为任何潜在调用者都能消化的形式。在第 7 章中，您将了解如何执行数据库查询，但目前我们希望保持简单，以免您分心于与本练习重点（即调试）无关的细节。因此，我们需要检查数据，看它是否是 null 数据的源头，方法是将以下命令键入即时窗口：

```
C#:
customers[1].LastName
```

```
VB:
?customers(1).LastName
```

此外，您可以在调试窗口之一（如 Autos、Locals 或 Watch）中深入探索 customers 集合，检查索引 1 处的 Customer 对象。如果您记得前一序列中的第 3 步，我们感兴趣的 Customer 对象位于索引 1。此结果告诉我们，此 Customer 的 LastName 在数据源中被设置为 null，我们无法阻止它被设置为 null；又是坏数据的一个案例。如果您看到一种趋势，您是正确的：永远不要信任数据，无论它来自前端的用户还是来自后端的数据库。此时，我们拥有修复问题所需的所有信息，并确保不会意外地在 null 数据上调用方法。

按 SHIFT+F5 停止调试。

- 7. 在此示例中，我们将通过在使用变量之前检查 null，然后将 null 替换为默认值来修复问题。注释掉 foreach 循环的内容，并用以下代码替换它：

```
C#:
string firstName = string.Empty;
if (cust.FirstName != null)
    firstName = cust.FirstName.Trim();
string lastName =
    cust.LastName == null ?
    "" : cust.LastName.Trim();
if (searchName == firstName)
{
    Console.WriteLine(
        "Found: {0} {1}.",
        firstName,
        lastName);
    customerFound = true;
}
```

```
VB:
Dim firstName As String = String.Empty
If (cust.FirstName IsNot Nothing) Then
    firstName = cust.FirstName.Trim()
End If
Dim lastName As String
If cust.LastName Is Nothing Then
    lastName = ""
Else
    lastName = cust.LastName.Trim()
End If

If (searchName = firstName) Then
    Console.WriteLine(
        "Found: {0} {1}",
        cust.FirstName,
        cust.LastName)
    customerFound = True
End If
```

此代码以两种不同的方式修复问题，为您提供多种解决问题的方法，具体取决于您偏好的风格。本质上，该解决方案检查 FirstName 和 LastName 属性，看它们是否为 null（VB 中为 Nothing）。如果它们不是 null，我们知道属性具有有效字符串且可以安全使用。否则，我们返回一个空字符串。

在 VB 中，使用 Is 和 IsNot 运算符处理 Nothing，而不是分别使用 == 和 != 来处理 C# null。此外，VB If（相当于 C# 三元运算符）会对 true 和 false 表达式都进行求值，即使 false 条件不执行，也会导致 NullReferenceException。因此，前面的 VB 示例使用了更冗长的 If Then Else 语法。

默认使用空字符串的选择仅适用于此示例。在实际中，您需要查看自己的情况，看是否使用默认值是合理的。例如，null 值的存在可能表示错误条件，您可能更愿意记录该条件并不允许用户继续当前操作。另一种策略可能是跳过此记录，处理所有其他记录，然后向用户显示未处理的记录列表。您可能想使用我这里的任何想法或都不使用来修复问题，但我的观点是，您应该思考处理 null 值对您特定情况意味着什么，而不应认为修复 null 引用 bug 的唯一方法就是我们在这里做的方式。

- 8. 按 F5 运行程序。它将提供以下输出：

```
Found: Jean

Victory!
```

