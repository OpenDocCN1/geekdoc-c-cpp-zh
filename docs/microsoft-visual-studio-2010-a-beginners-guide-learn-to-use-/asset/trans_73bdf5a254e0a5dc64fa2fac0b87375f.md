

## 创建接口

要创建接口，在解决方案资源管理器中右键单击项目，选择“添加 | 新建项”，在“已安装模板”的语言分支下选择“代码”，然后选择“接口”项。将接口命名为 IAccount 并单击“添加”。按照标准惯例，你创建的任何接口类都应以大写字母 I 开头命名。你将看到 Listing 4-2 中的接口已添加到你的项目：

### Listing 4-2 An interface

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    public interface IAccount
    {
        void Credit(decimal amount);
        void Debit(decimal amount);
        decimal CurrentBalance { get; set; }
    }
}
```

```vb
Public Interface IAccount
    Sub Credit(ByVal amount As Decimal)
    Sub Debit(ByVal amount As Decimal)
    Property CurrentBalance As Decimal
End Interface
```

添加接口后，你需要进行修改以使代码与清单 4-2 匹配。请注意，IAccount 成员没有实现，因此看起来不完整，因为它们没有代码行。此外，每个成员都没有 public 修饰符，因为接口成员默认是公共的。以下部分将向你展示如何构建实现 IAccount 接口的类；在那里，你应该开始看到接口可以带来的好处。

## 使类实现接口

要创建类，在解决方案资源管理器中右键单击项目，选择“添加 | 新建项”，在“已安装模板”的语言分支下选择“代码”，然后选择“类”项。将类命名为 Checking 并单击“添加”。使用与 Checking 相同的过程，添加另一个类，但将其命名为 Saving。清单 4-3 和 4-4 显示了这两个新类。

### Listing 4-3 Checking class that implements IAccount interface

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace FirstProgram
{
    class Checking : IAccount
    {
        public void Credit(decimal amount)
        {
            // implement checking logic
            CurrentBalance += amount;
            Console.WriteLine("Added " + amount.ToString() +
                " to Checking Account");
        }

        public void Debit(decimal amount)
        {
            // implement checking logic
            CurrentBalance -= amount;
            Console.WriteLine("Debited " + amount.ToString() +
                " From Checking Account");
        }

        public decimal CurrentBalance { get; set; }
    }
}
```

```vb
Public Class Checking
    Implements IAccount

    Public Sub Credit(ByVal amount As Decimal) Implements IAccount.Credit
        ' Implement Checking logic
        CurrentBalance += amount
        Console.WriteLine("Added " & amount.ToString() & " to Checking Account")
    End Sub
    Public Sub Debit(ByVal amount As Decimal) Implements IAccount.Debit
        ' Implement Checking logic
        CurrentBalance -= amount
        Console.WriteLine("Debited " + amount.ToString() + " from Checking Account")
    End Sub
    Public Property CurrentBalance As Decimal Implements IAccount.CurrentBalance
End Class
```

### Listing 4-4 Saving class that implements IAccount interface

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
namespace FirstProgram
{
    class Saving : IAccount
    {
        public void Credit(decimal amount)
        {
            // Implement savings logic
            CurrentBalance += amount;
            Console.WriteLine("Added " + amount.ToString() + " to Saving Account");
        }
        public void Debit(decimal amount)
        {
            // Implement savings logic
            CurrentBalance -= amount;
            Console.WriteLine("Debited " + amount.ToString() + " from Saving Account");
        }
        public decimal CurrentBalance { get; set; }
    }
}
```

```vb
Public Class Saving
    Implements IAccount
    Public Sub Credit(ByVal amount As Decimal) Implements IAccount.Credit
        ' Implement Saving logic
        CurrentBalance += amount
        Console.WriteLine("Added " & amount.ToString() &
            " to Saving Account")
    End Sub
    Public Sub Debit(ByVal amount As Decimal) Implements IAccount.Debit
        ' Implement Saving logic
        CurrentBalance -= amount
        Console.WriteLine("Debited " + amount.ToString() +
            " from Saving Account")
    End Sub
    Public Property CurrentBalance As Decimal Implements IAccount.CurrentBalance
End Class
```

在清单 4-3 和 4-4 中，请注意 Checking 和 Saving 分别实现了 IAccount 接口，重复如下：

```csharp
class Checking : IAccount
and
class Saving : IAccount
```

```vb
Public Class Checking
    Implements IAccount
and
Public Class Saving
    Implements IAccount
```

在 C# 清单中，在类名后跟冒号和接口名称指定该类将实现该接口。VB 清单使用 Implements 关键字指示 Checking 和 Saving 类实现 IAccount 接口。查看 Checking 和 Saving，你可以看到它们具有 IAccount 中指定的 Credit、Debit 和 CurrentBalance 成员。主要区别在于 IAccount 没有实现，但你为 Checking 和 Saving 编写了实现。清单 4-3 和 4-4 简化了接口的实现，因此你不必阅读大量与清单目的无关的代码来了解类如何实现接口。实际上，方法中的代码对于 Checking 和 Saving 会有所不同，因为它们是具有不同业务规则的不同账户类型。

你已创建接口并编写了类来实现该接口的契约。下一部分将提供一些示例，帮助澄清接口的实际用途。

## 编写使用接口的代码

理解接口价值的最佳方法之一是看到接口解决的问题。在本节中，我将向你展示一些单独访问 Checking 和 Saving 类的代码，这本质上是重复代码。然后，我将向你展示如何使用接口只编写一次代码。特定示例通过获取 Checking 和 Saving 类的实例并为每个类贷记（即员工获得报酬）来运行工资单。从不良示例开始，清单 4-5 显示了此代码的工作方式。

### Listing 4-5 Processing payroll with explicit checking and saving class instances

```csharp
public void ProcessPayrollForCheckingAndSavingAccounts()
{
    Checking[] checkAccounts = GetCheckingAccounts();
    foreach (var checkAcct in checkAccounts)
    {
        checkAcct.Credit(500);
    }
}
Saving[] savingAccounts = GetSavingAccounts();
foreach (var savingAcct in savingAccounts)
{
    savingAcct.Credit(500);
}
}
public Checking[] GetCheckingAccounts()
{
    Checking[] chkAccts = new Checking[2];
    chkAccts[0] = new Checking();
    chkAccts[1] = new Checking();
    return chkAccts;
}
public Saving[] GetSavingAccounts()
{
    int numberOfAccounts = 5;
    Saving[] savAccts = new Saving[numberOfAccounts];
    for (int i = 0; i < numberOfAccounts; i++)
    {
        savAccts[i] = new Saving();
    }
    return savAccts;
}
```

```vb
Sub ProcessPayrollForCheckingAndSavingAccounts()
    Dim checkAccounts As Checking() = GetCheckingAccounts()
    For Each checkAcct In checkAccounts
        checkAcct.Credit(500)
    Next
    Dim savingAccounts As Saving() = GetSavingsAccounts()
    For Each savingAcct In savingAccounts
        savingAcct.Credit(500)
    Next
End Sub
```

```vb
Function GetCheckingAccounts() As Checking()
    Dim chkAccts() As Checking

    chkAccts(0) = New Checking()
    chkAccts(1) = New Checking()

    Return chkAccts
End Function
```

```vb
Function GetSavingsAccounts() As Saving()
    Dim numberOfAccounts As Integer = 5
    Dim savAccts(numberOfAccounts) As Saving

    For i As Integer = 0 To numberOfAccounts
        savAccts(i) = New Saving()
    Next

    Return savAccts
End Function
```

为节省空间，我未在清单 4-5 中包含整个应用程序，该应用程序可随本书通过 McGraw-Hill 网站提供的源代码一起获取。要了解其工作原理，请想象你已在 `Main` 方法中编写了以下代码：

```csharp
Program bank = new Program();
bank.ProcessPayrollForCheckingAndSavingAccounts();
```

```vb
ProcessPayrollForCheckingAndSavingAccounts()
```

逐行查看代码，让我们从 `ProcessPayrollForCheckingAndSavingAccounts` 方法开始。你可以看到算法如何调用 `GetCheckingAccounts` 来检索 `Checking` 对象数组。如果你记得，数组是指定类型的元素列表，在此情况下该类型为 `Checking`。算法继续遍历 `Checking` 对象，对每个对象调用 `Credit` 以向账户添加 500。一些员工希望将工资存入 `Checking`，但其他员工可能希望将工资存入 `Saving`（或其他账户）。因此，算法调用 `GetSavingsAccounts` 来获取希望将工资存入储蓄账户的员工的账户列表。你会注意到 `GetSavingsAccounts` 内部的算法与

