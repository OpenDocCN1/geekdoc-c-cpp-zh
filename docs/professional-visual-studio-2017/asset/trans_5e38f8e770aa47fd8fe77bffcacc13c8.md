

与 System.Diagnostics 命名空间中的 Debug.Assert 或 Trace.Assert 方法一起，是用于对测试用例进行断言的主要类。基本断言的格式如下：

```vbnet
Assert.IsTrue(variableToTest, "Output message if this fails")
```

```csharp
Assert.IsTrue(variableToTest, "Output message if this fails");
```

如您所想象，第一个参数是要测试的条件。如果为 true，测试用例将继续执行。但是，如果失败，将输出消息，并且测试用例将以失败结果退出。该语句有多个重载，可以省略输出消息或提供字符串格式化参数。由于您通常不会测试单个正向条件，因此有几个附加方法可简化在测试用例中进行断言：

- IsFalse：测试负向或 false 条件
- AreEqual：测试两个参数是否具有相同的值
- AreSame：测试两个参数是否引用同一个对象
- IsInstanceOfType：测试参数是否为特定类型的实例
- IsNull：测试参数是否为 nothing

此列表并非详尽无遗——还存在几个其他方法，包括上述方法的负向等效项。此外，这些方法中的许多都有重载，允许以多种不同方式调用。

## StringAssert 类

StringAssert 类并未提供通过 Assert 类的一项或多项断言无法实现的任何附加功能。但是，它不仅通过明确正在进行字符串断言来简化测试用例代码；它还减少了与测试特定条件相关的琐碎任务。附加断言如下：

- Contains：测试字符串是否包含另一个字符串
- DoesNotMatch：测试字符串是否不匹配正则表达式
- EndsWith：测试字符串是否以特定字符串结尾
- Matches：测试字符串是否匹配正则表达式
- StartsWith：测试字符串是否以特定字符串开头

## CollectionAssert 类

与 StringAssert 类类似，CollectionAssert 是一个辅助类，用于对项集合进行断言。部分断言如下：

- AllItemsAreNotNull：测试集合中没有任何项为 null 引用
- AllItemsAreUnique：测试集合中不存在重复项
- Contains：测试集合是否包含特定对象
- IsSubsetOf：测试集合是否为另一个集合的子集

## ExpectedException 特性

有时，测试用例必须执行可能引发异常的代码路径。虽然应避免异常编码，但存在这种做法可能合适的情况。与其编写包含 Try-Catch 块并带有适当断言以测试是否引发了异常的测试用例，不如使用 ExpectedException 特性标记测试用例。例如，将 CurrentStatus 属性更改为：如果 PaidUp 日期早于订阅开通日期（在此示例中为常量），则引发异常：

```vbnet
Public Const SubscriptionOpenedOn As Date = #1/1/2000#
Public ReadOnly Property CurrentStatus As Status
    Get
        If Not Me.PaidUpTo.HasValue Then Return Status.Temporary
        If Me.PaidUpTo > Now Then
            Return Status.Financial
        Else
            If Me.PaidUpTo >= Now.AddMonths(-3) Then
                Return Status.Unfinancial
            ElseIf Me.PaidUpTo > SubscriptionOpenedOn Then
                Return Status.Suspended
            Else
                Throw New ArgumentOutOfRangeException( _
                    "Paid up date is not valid as it is before the _
                    subscription opened.")
            End If
        End If
    End Get
End Property
```

```csharp
public static readonly DateTime SubscriptionOpenedOn = new
    DateTime(2000, 1, 1);
public Status CurrentStatus
{
    get
    {
        if (this.PaidUpTo.HasValue == false)
            return Status.Temporary;
        if (this.PaidUpTo > DateTime.Today)
            return Status.Financial;
        else
        {
            if (this.PaidUpTo >=
                DateTime.Today.AddMonths(-3))
                return Status.Unfinancial;
            else if (this.PaidUpTo >= SubscriptionOpenedOn)
                return Status.Suspended;
            else
                throw new ArgumentOutOfRangeException(
                    "Paid up date is not valid as it is before the
                    subscription opened");
        }
    }
}
```

使用与之前相同的过程，您可以为测试此代码路径创建单独的测试用例，如以下示例所示：

```vbnet
<TestMethod()>
<ExpectedException(GetType(ArgumentOutOfRangeException),
"Argument exception not raised for invalid PaidUp
date.")>
Public Sub CurrentStatusExceptionTest()
    Dim target As Subscription = New Subscription

    target.PaidUpTo =
    Subscription.SubscriptionOpenedOn.AddMonths(-1)

    Dim expected = Subscription.Status.Temporary

    Assert.AreEqual(expected, target.CurrentStatus, _
        "This assertion should never actually be
        evaluated")
End Sub
```

```csharp
[TestMethod()]
[ExpectedException(typeof(ArgumentOutOfRangeException),
"Argument Exception not raised for invalid PaidUp date.")]
public void CurrentStatusExceptionTest()
{
    Subscription target = new Subscription();
    target.PaidUpTo =
    Subscription.SubscriptionOpenedOn.AddMonths(-1);

    var expected = Subscription.Status.Temporary;

    Assert.AreEqual(expected, target.CurrentStatus,
        "This assertion should never actually be evaluated");
}
```

ExpectedException 特性不仅捕获测试用例引发的任何异常，还确保异常类型与预期类型匹配。如果测试用例未引发任何异常，则此特性会导致测试失败。

## 初始化和清理

有时，您需要编写大量设置代码，即每次运行测试用例时都会执行的代码。例如，当单元测试使用数据库时，该数据库应在每次测试后恢复到初始状态，以确保测试用例完全可重复。这也适用于修改其他资源（例如文件系统）的单元测试。Visual Studio 提供了对可用于在测试用例周围执行初始化和清理的方法的支持。（同样，特性用于标记应用于初始化和清理测试用例的相应方法。）用于在测试用例周围执行初始化和清理的特性分为三个级别：适用于单个测试的特性、适用于整个测试类的特性以及适用于整个测试项目的特性。

### TestInitialize 和 TestCleanup

正如其名称所示，`TestInitialize` 和 `TestCleanup` 特性指示应在特定测试类中的每个测试用例之前和之后运行的方法。这些方法对于分配随后释放测试类中所有测试用例所需的任何资源非常有用。

### ClassInitialize 和 ClassCleanup

有时，与其在每个测试之后进行设置和清理，不如确保在运行整个测试类的开始和结束时环境处于正确状态，这样更简单。测试用例是对测试用例进行分组的有用机制；这就是您运用此知识的地方。测试用例可以分组到包含一个标记有 `ClassInitialize` 特性的方法和另一个标记有 `ClassCleanup` 特性的方法的测试类中。这些方法都必须标记为 `static`，并且标记有 `ClassInitialize` 的方法必须恰好接受一个类型为 `UnitTesting.TestContext` 的参数。

### AssemblyInitialize 和 AssemblyCleanup

初始化和清理特性的最后一个级别位于程序集或项目级别。旨在在运行整个测试项目之前初始化环境并在之后进行清理的方法，可以分别使用 `AssemblyInitialize` 和 `AssemblyCleanup` 特性进行标记。由于这些方法适用于任何测试用例

