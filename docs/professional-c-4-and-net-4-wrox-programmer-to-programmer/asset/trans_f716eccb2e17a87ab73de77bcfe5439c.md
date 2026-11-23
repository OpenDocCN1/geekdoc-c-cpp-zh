

void ListOperations()
{
    this.listOperations.DataContext = activeAddIn.GetOperations();
}

在加载项被激活并且操作列表在 UI 中显示后，用户可以选择一个操作。操作类别中显示的按钮的 Click 事件分配给处理程序方法 OperationSelected()。在实现中，检索分配给按钮 Tag 属性的操作对象，以获取操作所需的操作数数量。为了允许用户向操作数添加值，一个 OperandUI 对象数组绑定到 ListBox listOperands。

```
private void OperationSelected(object sender, RoutedEventArgs e)
{
    FrameworkElement el = sender as FrameworkElement;
    Trace.Assert(el != null, "OperationSelected invoked from the wrong control type");
    Operation op = el.Tag as Operation;
    Trace.Assert(el.Tag != null, String.Format(
        "An AddInToken must be assigned to the Tag property " +
        "of the control {0}", el.Name));
    currentOperation = op;
    ListOperands(new double[op.NumberOperands]);
}
```

```
private class OperandUI
{
    public int Index { get; set; }
    public double Value { get; set; }
}
```

```
void ListOperands(double[] operands)
{
    this.listOperations.DataContext =
        operands.Select((operand, index) => new OperandUI()
        {
            Index = index + 1,
            Value = operand
        }).ToArray();
}
```

Calculate() 方法通过计算按钮的 Click 事件调用。在这里，从 UI 中检索操作数，将操作和操作数传递给加载项的 Operate() 方法，并使用标签的内容显示结果。

```
private void Calculate(object sender, RoutedEventArgs e)
{
    OperandUI[] operandsUI = (OperandUI[])this.listOperations.DataContext;
    double[] operands = operandsUI.Select(opui => opui.Value).ToArray();
    labelResult.Content = activeAddIn.Operate(currentOperation, operands);
}
```

### 其他加载项

艰苦的工作现在已经完成。管道组件加载项和主机应用程序已创建。管道现在正在工作，但向主机应用程序添加其他加载项是一项简单的任务，例如下面代码段中显示的高级计算器加载项。

```
[AddIn("Advanced Calc", Publisher = "Wrox Press", Version = "1.1.0.0",
 Description = "Another AddIn Sample")]
public class AdvancedCalculatorVII : Calculator
```

## 摘要

在本章中，您了解了 .NET 3.5 的新技术：托管加载项框架的概念。

MAF 使用管道概念来创建托管程序集和加载项程序集之间的完全独立性。明确定义的合同将主机视图与加载项视图分开。适配器使双方能够相互独立地更改。

下一章提供了有关如何将 .NET 组件与 .NET 企业服务一起使用的信息。

## 企业服务

### 本章内容

- 企业服务的功能
- 使用企业服务
- 创建服务组件
- 部署 COM+ 应用程序
- 将事务与 COM+ 一起使用
- 为企业服务创建 WCF 外观
- 从 WCF 客户端使用企业服务

企业服务是 Microsoft 应用程序服务器技术的名称，它为分布式解决方案提供服务。企业服务基于已经使用多年的 COM+ 技术。但是，与将 .NET 对象包装为 COM 对象以使用这些服务不同，.NET 为 .NET 组件提供扩展，以直接利用这些服务。使用 .NET，您可以轻松访问 .NET 组件的 COM+ 服务。

企业服务还与 Windows Communication Foundation (WCF) 有很好的集成。您可以使用工具自动为服务组件创建 WCF 服务前端，并且可以从 COM+ 客户端调用 WCF 服务。

> 本章使用示例数据库 Northwind，您可以从 Microsoft 下载页面 www.microsoft.com/downloads 下载。

### 使用企业服务

如果了解企业服务的历史，企业服务的复杂性和不同的配置选项（如果解决方案的所有组件都是用 .NET 开发的，则其中许多不需要）可以更容易理解。本节从该历史开始。

然后，您将了解该技术提供的不同服务的概述，以便您知道哪些功能可能对您的应用程序有用。

本节描述了企业服务的历史、作为功能基础的上下文，以及自动事务、对象池、基于角色的安全性、排队组件和松散耦合事件等关键功能。

### 历史

企业服务可以追溯到 Microsoft 事务服务器 (MTS)，它作为 Windows NT 4.0 的选项包发布。MTS 通过为 COM 对象提供事务等服务扩展了 COM。可以通过配置元数据来使用这些服务：组件的配置定义是否需要事务。使用 MTS 后，不再需要以编程方式处理事务。但是，MTS 有一个很大的缺点。COM 不是为可扩展性而设计的，因此 MTS 通过覆盖 COM 组件注册表配置来扩展，以将组件的实例化定向到 MTS，并且在 MTS 内实例化 COM 对象需要一些特殊的 MTS API 调用。此问题在 Windows 2000 中得到了解决。

Windows 2000 最重要的功能之一是将 MTS 和 COM 集成到名为 COM+ 的新技术中。在 Windows 2000 中，COM+ 基础服务知道 COM+ 服务（以前的 MTS 服务）所需的上下文，因此不再需要特殊的 MTS API 调用。使用 COM+ 服务，除了分布式事务之外，还提供了一些新的服务功能。

Windows 2000 包含 COM+ 1.0。COM+ 1.5 自 Windows XP 和 Windows Server 2003 起可用。COM+ 1.5 添加了更多功能以提高可伸缩性和可用性，包括应用程序池和回收，以及可配置的隔离级别。

.NET 企业服务允许您从 .NET 组件中使用 COM+ 服务。支持 Windows 2000 及更高版本。当 .NET 组件在 COM+ 应用程序中运行时，不使用 COM 可调用包装器（参见第 26 章，“互操作”），应用程序作为 .NET 组件运行。当在操作系统上安装 .NET 运行时时，一些运行时扩展会添加到 COM+ 服务中。如果两个 .NET 组件通过企业服务安装，并且组件 A 正在使用组件 B，则不使用 COM 封送处理；相反，.NET 组件可以直接相互调用。

### 企业服务的使用场景

业务应用程序可以在逻辑上分为表示层、业务层和数据服务层。表示服务层负责用户交互。在这里，用户可以与应用程序交互以输入和查看数据。用于此层的技术包括 Windows Forms、WPF 和 ASP.NET。业务服务层由业务规则和数据规则组成。数据服务层与持久存储交互。在这里，您可以使用利用 ADO.NET 的组件。企业服务既适用于业务服务层，也适用于数据服务层。

图 51-1 显示了两个典型的应用程序场景。企业服务可以直接从使用 Windows Forms 或 WPF 的富客户端，或从运行 ASP.NET 的 Web 应用程序中使用。

![](img/70ec1e507fa16a933b9a183760a019c9_1635_0.png)

企业服务也是一种可伸缩的技术。使用 *组件负载平衡* 可以将客户端的负载分布到不同的系统上。

您也可以在客户端系统上使用企业服务，因为此技术包含在 Windows 7 和 Windows Vista 中。

### 关键功能

现在让我们通过查看其关键功能（例如自动事务、基于角色的安全性、排队组件和松散耦合事件）来深入了解使用企业服务的优势。

### 上下文

企业服务提供的服务背后的基础功能是上下文，它是企业服务所有功能的基础。上下文使拦截方法调用成为可能。上下文不仅可以拦截方法调用，还可以拦截对象激活。在预期的方法调用被调用之前，可以执行方法调用。例如，在调用组件实现的方法之前，可以创建事务性或同步范围。图 51-2 显示对象 A 和对象 B 在两个不同的上下文 X 和 Y 中运行。在上下文之间，调用由代理拦截。代理可以使用企业服务提供的服务，这些服务将通过以下功能说明。

![](img/70ec1e507fa16a933b9a183760a019c9_1636_0.png)

在此处，使用上下文，COM 组件和 .NET 组件可以参与同一事务。所有这些都借助基类 *ServicedComponent* 完成，它本身派生自 *MarshalByRefObject* 以集成 .NET 和 COM+ 上下文。

### 自动事务

企业服务最常用的功能是 *自动事务*。使用自动事务，不需要在代码中启动和提交事务；可以改为将属性应用于类。通过使用带有 *Required*、*Supported*、*RequiresNew* 和 *NotSupported* 选项的 `[Transaction]` 属性，可以标记类及其对事务的要求。如果使用 Required 选项标记类，则在方法启动时会自动创建事务，并在事务的根组件完成时提交或中止该事务。

这种声明式编程方式在开发复杂对象模型时尤其有利。在这里，自动事务相对于手动编程事务具有很大优势。假设您有一个 *Person* 对象，带有多个与 *Person* 关联的 *Address* 和 *Document* 对象，并且您希望将 *Person* 对象连同所有关联对象一起存储在单个事务中。以编程方式执行事务意味着将事务对象传递给所有相关对象，以便它们可以参与同一事务。使用声明式事务意味着不需要传递事务对象，因为这是通过使用上下文在幕后完成的。

### 分布式事务

企业服务不仅提供自动事务，而且事务还可以分布到多个数据库。企业服务事务已登记到 *分布式事务协调器 (DTC)*。DTC 支持使用 XA 协议的数据库，XA 协议是一种两阶段提交协议，由 SQL Server 和 Oracle 支持。单个事务可以跨 SQL Server 和 Oracle 数据库写入数据。

分布式事务不仅适用于数据库，而且单个事务还可以跨向数据库写入数据和向消息队列写入数据。如果这两个操作中的任何一个失败，将对另一个操作执行回滚。有关消息队列的更多信息，请参阅第 46 章，“消息队列”。

