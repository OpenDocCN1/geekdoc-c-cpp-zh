

代码契约会导致代码在封装方法内运行，因此契约会被继承。如果你有一个类，假设为 MyClass，在那里定义和检查的代码契约也会在 MyClass 的直接或间接子孙类中被检查。

## 前置条件

前置条件描述在进入方法时必须为真的特定条件（即检查方法输入）。换句话说，前置条件是方法被调用时世界状态的契约。

前置条件使用 Contract.Requires 或 Contract.Requires<TException> 方法来表达。以下是几个示例：

```
Contract.Requires(customer.Name != null);
Contract.Requires(order.TotalAmount >= 0, "Amount cannot be a negative number");
Contract.Requires<ArgumentNullException>(customer.Name != null);
Contract.Requires<ArgumentException>(order.ItemID.Length == 6,
"ID must be exactly 6 characters");
```

Requires 的参数是一个定义前置条件的谓词，以及在条件不满足时运行时使用的可选消息。谓词有一个重要限制：前置条件中提到的所有成员的可访问性至少必须与方法本身相同。当你使用 Requires<TException> 的泛型形式时，如果前置条件计算结果为 false，则会在运行时引发 TException。

> Requires<TException> 始终会被编译（即使你没有使用 CONTRACTS_FULL 符号），因此使用此方法意味着对工具的硬依赖。在使用此方法之前，你应该决定是否需要这种依赖。

你的旧版代码（任何在 .NET 4 之前编写的代码）可能通过检查方法输入包含许多前置条件。如果你借助 EndContractBlock 方法调用提供帮助，工具也可以使用 if 语句并将其识别为代码契约的旧版形式，如示例所示：

```
public void QueueOrder(Order order)
{
    if (order == null)
    throw new ArgumentNullException("order");
    if (order.CustomerName == null)
    throw new ArgumentNullException("order.CustomerName");
    Contract.EndContractBlock();
    if (order.CustomerName.Length == 0)
    order.CustomerName = "<none>";
    // ...
}
```

在这种情况下，工具（例如 Cccheck.exe）会将前两个 if 语句视为否定的前置条件，但不会将第三个 if 语句视为前置条件，因为它位于 Contract.EndContractBlock 方法之后。但是，这种形式的前置条件受到高度限制。它必须按所示方式编写。没有 else 子句，且 then 子句的主体必须是单个 throw 语句。

## 后置条件

后置条件是方法终止时的状态契约。换句话说，该条件可能在退出方法之前进行检查。与前置条件不同，后置条件中可以提及可见性较低的成员。后置条件有两种：

- 正常 — 这些表达在方法正常终止时必须成立的条件。

- 异常 — 这些表达方法作为其契约一部分引发特定异常时的条件。

这些条件分别由 Contract.Ensures 和 Contract.EnsuresOnThrow<TException> 描述。在后一种情况下，TException 是引发的异常类型（异常也可以是 TException 的子类型）。以下是几个示例：

```
Contract.Ensures(order.CustomerID != 0);
Contract.EnsuresOnThrow<ArgumentException>(!(transactionCompleted));
```

由于后置条件的性质，为方法的返回值或输出值设置条件是正常的。Contract 类提供了几个可用于访问这些值的特殊方法。C# 或 Visual Basic 中没有引用返回值的语言元素，因此你可以在后置条件中使用 Contract.Result<T> 方法来引用它，其中 T 是返回值的类型。例如，你可以表达返回的整数应在 100 到 200 之间：

```
Contract.Ensures(Contract.Result<int>() >= 100 && Contract.Result<int>() <= 200);
```

输出参数可能在后置条件中引用它们的代码契约行之前尚未被赋值；否则，编译器会引发错误。为避免这种情况，你可以使用 Contract.ValueAtReturn<T>(out T t) 方法，其中 T 是输出值的类型。例如，你可以表达输出字符串长度不能超过 64 个字符：

```
public void HashText(string text, out string hash)
{
    Contract.Ensures(Contract.ValueAtReturn<string>(out hash).Length <= 64);
    // ...
}
```

> 你还可以使用 Contract.OldValue<T> 方法在后置条件中引用前状态，并且还支持两个量词（Contract.Exists<T>、Contract.ForAll<T>）。你可以在 Contract 类的参考文档中阅读有关使用它们的详细信息。

## 对象不变量

对象不变量是关于始终保持为真的条件的对象范围契约。它们可以被视为对象每个公共成员的后置条件。

由于不变量表征对象类型，相关契约应放入单独的方法中。该方法不能有任何参数，且应返回 void。你可以为该方法使用任何名称（建议的做法是使用 ObjectInvariant 名称），并且必须用 ContractInvariantMethod 特性标记它。以下是一个示例：

```csharp
public class Stock
{
    public int ProductId { get; set; }
    public int InStock { get; set; }
    // ...
    [ContractInvariantMethod]
    protected void ObjectInvariant()
    {
        Contract.Invariant(InStock >= 0);
        // ...
    }
}
```

如你所见，不变量方法中的各个不变量使用 Contract.Invariant 方法来指定。该方法除了 Contract.Invariant 调用序列之外，不能包含任何其他代码。

## 接口契约

许多设计模式使用接口作为通信组件之间的契约，显然这是放置代码契约的位置。但是，许多编程语言（包括 C# 和 Visual Basic）不允许在接口定义中放置方法体。为接口方法编写契约需要创建一个单独的契约类来保存它们，并通过一对特性将契约类与接口关联。

契约类必须精确镜像成员的签名，如以下示例所示：

```csharp
[ContractClass(typeof(IStockHandlerContract))]
interface IStockHandler
{
    void AddToStock(int amount);
    int CurrentStock { get; }
}

[ContractClassFor(typeof(IStockHandler))]
sealed class IStockHandlerContract : IStockHandler
{
    void IStockHandler.AddToStock(int amount)
    {
        Contract.Requires(amount >= 0);
    }

    int IStockHandler.CurrentStock
    {
        get
        {
            Contract.Ensures(Contract.Result<int>() >= 0);
            return default(int);
        }
    }
}
```

原始接口必须用 ContractClass 特性标记，指向描述代码契约的类，并且该类必须用 ContractClassFor 特性指回接口类型。契约类预期使用被契约接口的显式实现。在成员中，你可以像描述属于类的代码契约一样来描述代码契约。

契约类仅用于契约检查。将其声明为 internal sealed 类始终是良好的做法。对于非 void 方法和属性，契约类必须返回值；否则，代码将无法编译。最佳做法是使用 default 运算符返回一个虚拟值。

## Visual Studio 中的代码契约工具

如前所述，代码契约工具既不是 .NET Framework 4.0 的一部分，也不是 Visual Studio 2010 的一部分。它们可以从 DevLabs 上的代码契约站点（http://msdn.microsoft.com/en-us/devlabs/dd491992.aspx）下载。下载后，你可以立即安装这些工具。这非常简单，只需几分钟。

下次启动 Visual Studio 2010 时，当在解决方案资源管理器中选择项目节点并右键单击 Properties 时，你将看到一个新的代码契约属性页。图 10-21 显示了这个新页面。

![](img/82380937858cf194794c233587bd3c1e_502_0.png)

图 10-21：代码契约属性页

