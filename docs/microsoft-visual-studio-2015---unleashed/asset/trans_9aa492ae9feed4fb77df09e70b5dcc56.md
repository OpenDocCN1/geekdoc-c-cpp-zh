

面向 Visual Basic 和 C# 程序员。

## 定义常量

你可能需要在应用程序中定义一些在应用程序执行期间不会（也不能）更改的值。在这种情况下，你需要声明一个常量。.NET 中的常量被认为是不可变值。也就是说，常量不能更改其值。你在代码中（通常在类级别）使用关键字 `const` 声明常量。与字段一样，常量可以是私有或公共的。下面显示了一个示例。

### C#

```csharp
private const int CompanyTaxNumber = 123456;
```

### VB

```vb
Private Const CompanyTaxNumber As Integer = 123456
```

## 了解运算符

运算符是代码中表示要执行的操作的指示符。运算符可能是从一个变量到另一个变量的赋值、两个值之间的比较，或值之间的数学计算。.NET 程序员可用的运算符有很多。我们不会在此全部介绍，但许多更常见的运算符将在以下各节中讨论。

## 赋值

赋值运算符用于将一个变量或值赋给另一个变量或值。最简单的示例是等号 (=) 运算符。它只是将运算符右侧的值赋给赋值左侧的变量（如 `x = y`）。其他运算符允许你执行带加法 (+=) 的赋值、带减法 (-=) 的赋值、带乘法 (*=) 的赋值，以及带串联 (&=) 的字符串值赋值。还有用于除法、算术移位等的赋值运算符。下面显示了几个赋值代码示例。

### C#

```csharp
public double CalculatePaycheck(double gross, double commission,
    double deductions)
{
    double paycheck = gross; //define paycheck as gross
    paycheck += commission; //add commission
    paycheck -= deductions; //subtract deductions
    return paycheck;
}
```

### VB

```vb
Public Function CalculatePaycheck(ByVal gross As
    Double, _
    ByVal commission As Double, ByVal deductions As
    Double)

    Dim paycheck As Double = gross 'define paycheck as
    gross pay
    paycheck += commission 'add commission
    paycheck -= deductions 'subtract deductions

    Return paycheck
End Function
```

## 算术

算术运算使你能够对变量和值执行计算。例如，你可以使用乘法运算符 (*) 来相乘两个数字 (x * y)。你期望的所有运算符均可用，例如加法 (+)、减法 (-)、返回整数的除法 (\)、返回浮点数的除法 (/)、乘法 (*) 以及求余除法 (VB 中的 mod，C# 中的 %)。还有其他不太常见的运算符。

你通常将赋值与算术运算符一起使用，如 x = y * z。但是，你可以在代码中做决策时使用计算的值（而无需先将其赋给变量）；后续章节将对此进行更多介绍。作为代码中带赋值的基本算术示例，以下代码显示如何在一年中的任何给定时间点计算员工的已累计休假天数。（AccrualRate 要么是常量，要么是基于员工拥有的休假天数设置的值。）

### C#

```csharp
double accruedVacation = DateTime.Today.DayOfYear *
AccrualRate;
```

### VB

```vb
Dim accruedVacation as Double =
DateTime.Today.DayOfYear * AccrualRate
```

## 比较

比较运算符使你能够确定值是否相等、大于或小于彼此。你通常使用这些运算符来比较两个变量、值或表达式。比较结果指示比较是否有效（true 或 false）（例如 x > y）。比较运算符包括小于 (<)、小于或等于 (<=)、大于 (>)、大于或等于 (>=)、等于 (VB 中的 = 和 C# 中的 ==) 以及不等于 (VB 中的 <> 和 C# 中的 !=)。下面显示了将布尔类型变量赋值为比较结果的示例。

### C#

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_143_0.png)

```csharp
bool check = accruedVacation > vacationTakenToDate;
```

### VB

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_143_1.png)

```vb
Dim check As Boolean = accruedVacation >
vacationTakenToDate
```

你还可以执行类型比较，以检查两个对象是否指向同一引用（或不指向）。在 C# 中，这种比较仍然使用等于 (==) 和不等于 (!=) 运算符。在 Visual Basic 中，你使用关键字 Is 和 IsNot，如 check = Employee1 Is Employee2。

## NULL 比较

> 请参阅“C# 6.0 和 VB 14 中的新增功能”下的前一节“Null-Conditional Operators”，了解如何现在使用 ?. 来检查 null。

## 串联

串联操作使你能够合并字符串值。在 Visual Basic 中，串联运算符是与两个字符串变量或值一起使用的和号 (&) 符号。在 C# 中，使用加号 (+) 符号。请注意，出于性能考虑，如果需要创建大字符串，建议调用 string.Format 或使用 StringBuilder。下面显示了一个示例。

### C#

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_143_2.png)

```csharp
string fullName = firstName + "" + lastName;
```

### VB

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_143_3.png)

```vb
Dim fullName as String = firstName & "" & lastName
```

## 逻辑和条件

逻辑和条件运算符使你能够以不同方式组合比较，以帮助在代码中做出决策。（有关更多详细信息，请参阅下一节。）例如，你可以组合两个比较以确保它们都为 true。或者，你可能需要确定两个比较中至少有一个为 true。你可以使用逻辑运算符做到这一点及更多操作。表 3.3 列出了许多逻辑运算符。（有关代码示例，请参阅下一节。）

| 目的 | C# | VB | 伪代码示例 |
|---|---|---|---|
| 将两个布尔表达式连接并获取结果，例如当此和彼都为 true 时结果为 true。请注意，两个操作数都会被求值。 | & | And | VB: check = (x>Y) And (x>0) C#: check = (x>Y) & (x>0) |
| 对布尔值或表达式取反，例如结果等于求值的相反值。 | ! | Not | VB: check = Not someVal C#: check = !someVal |
| 在一个值或另一个值之间进行选择，例如当此或彼为 true 时结果为 true。请注意，两个操作数都会被求值。 | \| | Or | VB: check = (x>y) Or (x>0) C#: check = (x>y) \| (x>0) |
| 两个值必须求值为相反值，例如当此为 true 而彼为 false 时结果为 true。 | ^ | Xor | VB: check = True Xor False C#: check = true ^ false |
| And 的短路版本，如果第一个条件未通过求值，则不执行第二个条件。 | && | AndAlso | VB: check = (x>Y) AndAlso (x>0) C#: check = (x>Y) && (x>0) |
| or 的短路版本，如果第一个条件未通过求值，则不执行第二个条件。 | \|\| | OrElse | VB: check = (x>y) OrElse (x>0) C#: check = (x>y) \|\| (x>0) |

表 3.3 逻辑和条件比较运算符

## 做出决策和分支代码

你可以使用先前讨论的运算符来测试代码中的特定条件。然后对这些测试进行求值，以便你可以决定执行哪些代码或在应用程序中分支到哪里。.NET 编程中有三种主要的决策结构：If...Then...Else、Select...Case 和 Try...Catch...Finally（本章后面的“异常处理”部分将介绍）。

## If...Then...Else

你可以在代码中使用 IF 语法来测试一个或多个条件。根据测试结果，如果条件为 true，你可能决定执行一组代码；如果条件为 false，则执行另一组代码。你还可以通过嵌套 If 语句和使用前一节讨论的逻辑运算符来处理更复杂的场景。

在 Visual Basic 中，你使用显式的 If...Then 语句，并与 End If 嵌套。在 C# 中，你将 if 条件放在括号内，并将语句嵌套在括号内。例如，以下代码显示如何确定员工是否可以获批休假请求。在此代码中，有一个嵌套的 if 语句，以及使用 and 组合两个条件的示例。

### C#

```csharp
public bool CanApproveVacationRequest(int
daysRequested, int daysTaken,
int daysAllowed, int daysAccruedToDate)
{
```

