

```vb
testContextInstance.WriteLine("No exceptions thrown for test id {0}", _ CInt(Me.TestContext.DataRow.Item(0)))
```

C#

```csharp
testContextInstance.WriteLine("No exceptions thrown for test id {0}", this.TestContext.DataRow[0]);
```

> 注意
> 
> 虽然您应使用 `TestContext.WriteLine` 方法来捕获有关测试执行的详细信息，但 Visual Studio 测试工具会收集写入标准错误和标准输出流的所有内容，并将该数据添加到测试结果中。

测试运行完成后，将显示测试资源管理器窗口，列出测试运行中执行的所有测试用例及其结果。图 10-10 显示了此运行及其已完成（且通过）的单元测试。

![](img/4b094f2fedf2a850ca45ab75a3c83389_362_0.png)

### 图 10-10

## 实时单元测试

Visual Studio 2017 引入了一项与单元测试相关的新功能。该功能称为实时单元测试，它允许开发人员实时跟踪代码更改对单元测试成功或失败的影响。它在代码编辑器的上下文中执行此操作。这将尽早捕获测试失败的想法提升到了一个新的水平。

> 注意
> 
> 实时单元测试仅适用于 Visual Studio 2017 的企业版，且仅适用于 C# 和 Visual Basic 项目。

实时单元测试必须显式启动。启动后，可以将其停止或暂停。赋予开发人员此控制权的理由有二。首先，它是一个单独的进程，用于评估您正在更改的代码，确定受代码更改影响的单元测试，并运行这些单元测试。虽然实时单元测试的性能相当不错，但这项工作确实会在开发环境中引入额外的运行进程。

使实时单元测试显式化的第二个原因涉及重大重构。在对代码库进行大量更改时，您极有可能会破坏许多单元测试。鉴于这样做是预期的结果，让实时单元测试进程运行并告诉您测试已损坏并不特别有用。因此，您可以在重构进行期间将其关闭，然后在代码库恢复到稳定且可工作的状态后重新启动它。

使用主菜单中的 测试 > 实时单元测试 > 启动 来启动实时单元测试。这将启动监视单元测试的进程。几秒钟后，您的代码编辑器窗口将出现复选框、行和 X（具体取决于单元测试覆盖率的状态）。图 10-11 说明了这些符号。

```csharp
public static readonly DateTime SubscriptionOpenedOn = n
6 references | 1/2 passing
public DateTime? PaidUpTo { get; set; }
0 references
public string Subscriber { get; set;}
2 references | 1/2 passing
public Status CurrentStatus
{
get
{
if (this.PaidUpTo.HasValue == false)
return Status.Temporary;
if (this.PaidUpTo > DateTime.Today)
return Status.Financial;
else
```

### 图 10-11

如果您查看图 10-11 中的前三行，您将看到三种不同的符号。SubscriptionOpenedOn 的声明带有绿色复选标记。这表明使用 SubscriptionOpenedOn 的所有测试均通过。Subscriber 的声明带有蓝色行。这意味着该行代码没有单元测试。最后，PaidUpTo 声明左侧有一个红色 X。这意味着使用 PaidUpTo 的至少一个单元测试当前正在失败。如果您想知道有多少测试失败，PaidUpTo 的 Code Lens 信息显示两个单元测试中有一个正在通过。要获取更具体的信息，请单击红色 X，将显示单元测试列表，如图 10-12 所示。

![](img/4b094f2fedf2a850ca45ab75a3c83389_364_0.png)

### 图 10-12

单击显示中的各个行将带您转到引用的实际单元测试。

## 高级单元测试

到目前为止，您已了解如何编写和执行单元测试。本节将探讨如何向测试用例添加自定义属性，以及如何使用相同的框架来测试私有方法和属性。

### 自定义属性

测试框架提供了一系列测试特性，您可以将其应用于方法以记录有关测试用例的其他信息。可以通过“属性”窗口编辑此信息，并更新测试方法上的相应特性。有时，您可能希望通过指定自己的属性来驱动测试方法，这些属性也可以使用“属性”窗口设置。为此，请向测试方法添加 TestProperty 特性。例如，以下代码向测试方法添加两个特性，以便您指定任意日期和预期状态。这对于使用测试视图和“属性”窗口进行临时测试可能很方便：

VB

```vb
<TestMethod()>
<TestProperty("SpecialDate", "1/1/2008")>
<TestProperty("SpecialStatus", "Suspended")>
Public Sub SpecialCurrentStatusTest()
    Dim target As New Subscription
    target.PaidUpTo =
    CType(Me.TestContext.Properties.Item("SpecialDate"), _
        Date)
    Dim val As Subscription.Status = _
        [Enum].Parse(GetType(Subscription.Status), _
        CStr(Me.TestContext.Properties.Item("SpecialStatus")))
    Assert.AreEqual(val, target.CurrentStatus, _
        "Correct status not set for Paidup date {0}",
        target.PaidUpTo)
End Sub
```

C#

```csharp
[TestMethod]
[TestProperty("SpecialDate", "1/1/2008")]
[TestProperty("SpecialStatus", "Suspended")]
public void SpecialCurrentStatusTest()
{
    var target = new Subscription();
    target.PaidUpTo =
        this.TestContext.Properties["SpecialDate"] as DateTime?;
    var val = Enum.Parse(typeof(Subscription.Status),
        this.TestContext.Properties["SpecialStatus"] as
        string);
    Assert.AreEqual(val, target.CurrentStatus,
        "Correct status not set for Paidup date {0}",
        target.PaidUpTo);
}
```

### 测试私有成员

单元测试的一个卖点是，它特别适用于测试类的内部，以确保其正确运行。这里的假设是，如果每个组件独立运行正常，则它们协同工作的可能性更大；事实上，您可以使用单元测试来测试协同工作的类。但是，您可能会想知道单元测试框架处理私有方法测试的效果如何。

.NET Framework 的一项功能是能够反射任何已加载到内存中的类型，并执行任何成员，无论其可访问性如何。此功能确实会带来性能开销，因为反射调用显然包含额外的重定向级别，如果频繁执行，这可能代价高昂。尽管如此，对于测试，反射使您能够调用类的内部工作机制，而无需担心进行这些调用可能带来的性能惩罚。

使用反射访问类非公共成员的另一个更重要的问题是，执行此操作的代码有些混乱。在 Subscription 类上，让我们通过返回 CurrentStatus 属性并将其访问权限从 public 更改为 private 来设置测试。

回到单元测试中，修改主体使其如下所示：

**VB**

```vb
<TestMethod()>,
    DeploymentItem("Subscriptions.dll")> _
Public Sub PrivateCurrentStatusTest()
    ' Arrange
    Dim s = New Subscription()
    s.PaidUpTo = Nothing
    ' Act
    Dim t = s.GetType()
    Dim result As Object
    result = t.InvokeMember("CurrentStatus",
    BindingFlags.GetProperty |
    BindingFlags.Instance | BindingFlags.Public |
    BindingFlags.NonPublic, Nothing, s, Nothing)
    ' Assert
    Assert.IsInstanceOfType(result,
    GetType(Subscription.Status))
    Assert.AreEqual(Subscription.Status.Temporary,
    CType(result, Subscription.Status))
End Sub
```

**C#**

```csharp
[TestMethod()]
[DeploymentItem("Subscriptions.dll")]
public void PrivateCurrentStatusTest()
{
    // Arrange
    Subscription s = new Subscription();
    s.PaidUpTo = null;
    // Act
    Type t = s.GetType();
    object result = t.InvokeMember("CurrentStatus",
    BindingFlags.GetProperty |
    BindingFlags.Instance | BindingFlags.Public |
    BindingFlags.NonPublic, null, s, null);
    // Assert
    Assert.IsInstanceOfType(result,
    typeof(Subscription.Status));
    Assert.AreEqual(Subscription.Status.Temporary,
    (Subscription.Status)result);
}
```

如您所见，前面的示例使用反射，具体形式为 InvokeMember 方法。具体来说，它检索类型（即 Subscription 类），然后调用 InvokeMember 以检索（GetProperty 绑定标志）CurrentStatus 属性值。结果

