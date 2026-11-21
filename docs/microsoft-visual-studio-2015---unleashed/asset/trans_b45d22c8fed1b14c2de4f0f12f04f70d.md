

```cpp
//rule: employee can take vacation if it is accrued
and not used
if ((daysRequested < daysAllowed) && (daysTaken <
daysAllowed))
{
    if ((daysTaken + daysRequested) <
daysAccruedToDate)
    {
        return true;
    } else {
        return false;
    }
} else {
    return false;
}
}
```

### VB

单击此处查看代码图像

```vb
Public Function CanApproveVacationRequest(ByVal
daysRequested As Integer,
ByVal daysTaken As Integer, ByVal daysAllowed As
Integer,
ByVal daysAccruedToDate As Integer) As Boolean

'rule: employee can take vacation if it is accrued
and not used
If daysRequested < daysAllowed And daysTaken <
daysAllowed Then
    If (daysTaken + daysRequested) < daysAccruedToDate
Then
        Return True
    Else
        Return False
    End If
Else
    Return False
End If
End Function
```

请注意，在 Visual Basic 中，如果基于 if 条件执行单行代码，可以将其写为一行代码，例如 If x > 500 Then doSomething。在 C# 中，如果有单行代码要执行，可以省略花括号，if 条件后的语句会根据条件的求值结果执行。

## Select...Case (Switch)

Select...Case（C# 中的 switch）代码结构允许您对单个语句的值进行求值。基于此条件，您可以根据值执行代码块。

在 C# 中，您在 switch 关键字后的括号内定义条件。然后使用 case 关键字、要检查的值和冒号定义每个 case 块。然后必须在 case 末尾添加 break 语句以指示 case 的结束。如果没有 case 匹配，可以使用 default 关键字执行代码。以下代码显示了一个示例。

### C#

单击此处查看代码图像

```csharp
private void CalculateAdditionalCompensation()
{
    switch (this.Status)
    {
        case EmploymentStatus.Contract:
            //code for contract employees
            break;
        case EmploymentStatus.Hourly:
            //code for hourly employees
            break;
        case EmploymentStatus.Salaried:
            //code for salaried employees
            break;
        case EmploymentStatus.SalariedCommissioned:
            //code for commissioned employees
            break;
        case EmploymentStatus.Other:
            //code for other employees
            break;
        default:
            //code that runs if bad status was set
            break;
    }
}
```

在 Visual Basic 中，您使用 Select 关键字，后跟 Case 和条件来编写 Select...Case 语句。每个条件前都加上 Case。如果没有其他条件值求值，可以使用 Case Else 运行代码。以下是代码示例。

### VB

单击此处查看代码图像

```vb
Private Sub CalculateAdditionalCompensation()
    Select Case Me.Status
        Case EmploymentStatus.Contract
            'code for contract employees

        Case EmploymentStatus.Hourly
            'code for hourly employees

        Case EmploymentStatus.Salaried
            'code for salaried employees

        Case EmploymentStatus.SalariedCommissioned
            'code for commissioned employees

        Case EmploymentStatus.Other
            'code for other employees

        Case Else
            'code that runs if bad status was set
    End Select
End Sub
```

## 循环

在代码中，有很多时候您需要多次执行一组语句。在这种情况下，您需要创建一个循环。最常见的场景是按固定次数循环执行代码，循环直到条件变为 `true` 或 `false`，或者针对对象集合中的每个元素循环执行一次代码。（有关本章后面“使用项组”部分的详细信息。）

## For...Next

`For...Next` 结构允许您按固定次数执行一组代码语句。这是通过一个计数器实现的，该计数器在每次循环执行时按固定步数递增。计数器达到最大值后，循环完成。

在 C# 中，您在括号内编写 `for` 语句。`for` 语句有三个部分：计数器声明、计数器条件和计数步长。每个部分之间用分号分隔。以下代码显示了一个示例，用于为每个员工的直接下属执行一次代码块。

### C#

单击此处查看代码图像

```csharp
for (int i = 0; i < numDirectReports; i++)
{
    //update employee based on num of direct report
}
```

在 Visual Basic 中，您的 `For` 语句更易读一些。您指示计数器、初始值和 `To` 值。可选地，可以添加 `Step` 关键字以指示每次循环时要递增计数器的次数。以下是代码示例：

### VB

单击此处查看代码图像

```vb
For i As Integer = 1 To numDirectReports
    'update employee based on num of direct reports
Next
```

## For...Each（迭代器）

与 For...Next 类似，For...Each 结构允许您执行一组语句。但是，For...Each 针对一组元素（或集合）中的每个元素执行一次。例如，如果您向 Employee 类添加了一段需要针对每个 DirectReport 执行一次的代码，可以使用 For...Next（如前所示），然后根据 DirectReports 的计数执行。但是，使用 For...Each 允许您遍历集合中的每个对象。在此过程中，您会获得对给定对象的引用，可以在代码中使用它。这使得编码更容易编写和理解。

在 C# 和 Visual Basic 中，实现 For...Each 与 For...Next 类似。以下代码针对集合 DirectReports 中的每个 Employee 实例执行一次。

### C#

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_148_0.png)

```csharp
foreach (Employee emp in DirectReports)
{
    //execute code based on each direct report
    // using the item as in emp.Name
}
```

### VB

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_148_1.png)

```vb
For Each emp As Employee In DirectReports
    'execute code based on each direct report
    ' using the item as in emp.Name
Next
```

## Do...While/Until

有时您需要重复执行一段代码，直到条件求值为 true 或 false。您可能正在查找特定值，或者可能使用基于逻辑（而非标准步骤）递增的计数器。在这些情况下，可以使用 Do...While 或 While 循环。Do...While 循环在求值条件之前执行一次，以确定是否应执行第二次。While 循环首先求值条件，并且仅在条件求值为 true 时才执行。

在 C# 中，可以使用 do 关键字后跟花括号中的代码块来创建 Do...While 循环。while 语句写在代码块末尾，指示语句在循环前执行一次。（使用 while 循环在循环前求值条件。）以下显示了一个示例。

### C#

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_148_2.png)

```csharp
do
{
    //get next project and calculate commission
    projectCommission = GetNextProjectCommission(empId) ;
    calculatedCommission += projectCommission;
    if (projectCommission == 0)
        break;
} while (calculatedCommission < MaxMonthlyCommission);
```

请注意，此代码中使用了 break 关键字。这表示代码应跳出 Do...While 循环。也可以使用 continue 关键字跳过代码块中剩余的代码，直接跳转到 while 语句以强制求值条件（并可能再次循环）。

在 Visual Basic 中，可以在循环顶部或底部定义 While（或 Until）语句。如果在顶部定义，则在循环执行一次之前求值语句。如果在底部定义，则循环至少执行一次后再求值语句。While 关键字表示您希望在条件为 true 时循环（直到其变为 false）。Until 关键字允许您循环直到条件求值为 true（即在条件为 false 时循环）。以下显示了一个示例。

### VB

单击此处查看代码图像

```vb
Do
    'get next project and calculate commission
    projectCommission = GetNextProjectCommission(empId)
    calculatedCommission += projectCommission
    If projectCommission = 0 Then Exit Do
Loop While calculatedCommission < MaxMonthlyCommission
```

如前所述，还有基本的 While 循环（不带 do）。这只是在条件求值为 true 时循环执行一段代码。此外，与所有循环结构一样，可以嵌套 Do...While 循环以处理更复杂的情况。

## 使用项组

计算机编程中常见的场景是管理一组相似的项。例如，您可能需要处理一组值，例如分配给销售代表的邮政编码。或者，您可能需要处理一组对象，例如员工在特定年份收到的工资单。当您需要处理一组元素时，可以使用数组或集合类。前者非常适合处理同一类型的一组顺序列表项。后者更适合管理可变大小的对象组。

## 数组

数组是同一类型（值类型或引用类型）的一组项。例如，您可以创建一个包含所有整数值或所有字符串值的数组。在首次初始化数组时，还必须定义数组中包含的元素数量。有方法可以扩展或收缩此大小，但通常涉及将数组复制到另一个数组。如果您需要添加和删除组中项的灵活性，则应使用集合类而不是数组。

定义数组大小时，需要知道它们是基于零的数组。也就是说，数组中的第一个元素是第零项。每个项都是相邻且顺序的。这使您能够快速设置和访问项

