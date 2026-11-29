

### 清单 10-24: AppInfo.cs

```
using System;
using System.Collections.Generic;
using System.ComponentModel.Composition;

namespace MefGreetings
{
    [Export(typeof(IContextInfo))]
    class AppInfo : IContextInfo
    {
        public IDictionary<string, string> GetContextInfo()
        {
            return new Dictionary<string, string>
            {
                { "UserName", Environment.UserName },
                { "MachineName", Environment.MachineName }
            };
        }
    }
}
```

AppInfo 是应用程序中的一个服务对象，可以通过 IContextInfo 合同标识进行访问。清单 10-25 展示了应如何修改 UserGreeting 类以利用此合同。

### 清单 10-25: 修改后的 UserGreeting.cs 文件

```
using System;
using System.ComponentModel.Composition;

namespace MefGreetings
{
    [Export(typeof(IGreetings))]
    class UserGreeting : IGreetings
    {
        [Import]
        IContextInfo ContextInfo { get; set; }

        public string SayHello()
        {
            string userName;
            var props = ContextInfo.GetContextInfo();
            props.TryGetValue("UserName", out userName);
            return "Hello " + userName ?? "<None>";
        }
    }
}
```

UserGreeting 类不知道从哪里获取感知 IContextInfo 的服务对象。如果使用 Import 特性装饰 ContextInfo 属性，组合容器会将正确的对象绑定到该属性。

构建并运行应用程序时，它将按预期工作——将应用程序及其动态部分绑定在一起，如图 10-22 所示。

![](img/82380937858cf194794c233587bd3c1e_512_0.png)

图 10-22: 具有动态部分的应用程序

这个简单的例子只是展示了 MEF 在应用程序组合方面的一点点用处。要了解幕后原理，是时候深入 MEF 概念了。

## 基本 MEF 概念

正如您刚才所见，使用 MEF 进行编程很容易。然而，要构建能够轻松利用 MEF 提供的潜力的应用程序，需要理解主要概念。

MEF 的基本概念是部件。应用程序由部件构成。在构建过程中，您需要执行以下操作：

- 导出其他部件可利用的部件所提供的服务
- 导入您的部件打算使用的服务
- 组合部件，以便它们提供您想要实现的功能

## 部件和合同

部件导出其他部件可能需要的服务，并可选择导入其他部件提供的服务。MEF 用于识别部件的默认发现机制基于 System.ComponentModel.Composition 命名空间中定义的标准 .NET 特性。部件使用 Export 或 Import 特性进行装饰。要被识别为部件，相应实体应至少包含一个导出。仅包含导入的实体不被视为部件。

动态应用程序的松耦合特性基于这样一个理念：部件之间不直接依赖。决定部件之间这种依赖关系的东西称为合同。部件使用合同明确标记其与其他部件绑定的意图。导出的部件会说：“嘿，我实现了名为 Foo 的合同。如果有人想使用 Foo，我在这里。” 具有 Import 特性的部件会说：“为了工作，我需要一个支持名为 Foo 合同的部件。有人能为我提供实现吗？”

合同由两个属性标识：合同名称和合同类型（即 System.Type 实例）。要匹配导出和导入的合同，名称和类型都必须相等。发现部件的机制可以推断使用 Export 和 Import 特性处的合同名称和类型。例如，假设您这样定义导入：

```
[Import]
IContextInfo ContextInfo { get; set; }
```

合同名称将成为 IContextInfo 类型的全名 (MefGreetings.IContextInfo)，而其类型将从属性类型推断得出，即 IContextInfo。

![](img/82380937858cf194794c233587bd3c1e_513_0.png)

作为一种惯例，在合同定义中尽可能仅使用类型。

## 导出和导入

到目前为止，您可以看出 Export 特性可用于将实体标记为部件。作为 MEF 的一大设计特性，Export 特性可以装饰整个类、字段或属性，而且还可以装饰类的方法。起初，其用处并不明显，因此让我们逐一查看这些情况。

当将 Export 应用于整个类时，导出的对象是该类的实例。但是，如果您不拥有某个类的源代码（例如，它位于第三方程序集中），且无法将其标记为部件，则此方法不适用。

在这种情况下，您可以使用 Export 装饰字段或属性。请查看以下代码片段：

```
public class DalParameters
{
[Export("MaxRowsToRetrieve")]
public static int MaxRows = 1000;

[Export("CustomerTable")]
public string CustomerTable
{
    get { return "Customer_"; }
}
```

DalParameters 类有两个由静态 MaxRows 字段和 CustomerTable 实例属性表示的导入部件。它们对应的类型（int 和 string）是内置 CLR 类型，因此无法向表示它们的类添加 Export 特性。使用命名合同，您可以导入这些部件：

```
[Import("MaxRowsToRetrieve")]
public int MaxRows { get; private set; }

[Import("CustomerTable")]
public string CustomerTableName { get; private set; }
```

如果将 Export 应用于字段或属性，MEF 将在组合时使用属性或字段的值。此方法有多种好处：

- 您可以在同一类型中有一个或多个相关的导出。
- 您可以导入密封类型、CLR 内置类型和第三方类型。
- 您可以将导出与其创建方式解耦。

此外，MEF 超越了属性和字段——您可以导出方法！在这种情况下，方法作为由合同类型指示的委托进行导出。

假设您有一个带有 Name 和 State 字符串属性的 Customer 类。您可以定义一个可筛选客户的部件：

```
public class CustomerFilter
{
    [Export("CustomerFilter", typeof(Func<Customer, bool>))]
    bool LivesInCA(Customer customer)
    {
        return customer.State == "CA";
    }
}
```

请注意，Export 特性显式声明了表示合同的委托类型。如果没有它，MEF 将无法推断委托的类型作为默认合同类型。您可以轻松地将此部件绑定到想要筛选客户的服务：

```
[Export]
class CustomerProcessor
{
    [Import("CustomerFilter")]
    Func<Customer, bool> Filter { get; set; }
}

public void ProcessCustomers(IEnumerable<Customer> customers)
{
    foreach (var customer in customers.Where(Filter))
    {
        Console.WriteLine(customer.Name);
    }
}
```

此次，合同使用名称 CustomerFilter 和类型 Func<Customer, bool> 指定。由于 Func<Customer, bool> 是一种可能频繁使用的类型，为合同使用一个区分性名称更为具体。MEF 能够从委托属性定义推断合同类型，因此您只需在 Import 特性中声明合同名称。

目前，框架存在一个限制——方法导出不能超过四个参数。

方法导出为您提供了其他导出无法提供的机会——轻量级代码生成。使用 .NET Framework，您可以即时生成类型和方法，并从导出的方法中调用这些方法。

您可以使用 Import 特性装饰字段和属性——示例展示了这有多简单。在组合时，MEF 会负责设置这些属性和字段的值。您不必使用 public 修饰符。您还可以使用其他修饰符标记成员，因此可以使用私有字段和方法。但是，不要忘记，归根结底，MEF 必须能够设置成员值。在设计组件时，您必须考虑到几个后果：

- 在中等或部分信任环境中，MEF 无法设置非公共成员。
- 如果使用只读属性（仅带有 get 访问器的属性），MEF 无法设置属性值，组合将失败。

## 组合容器和目录

导出和导入的部件必须相遇，才能组合成一个可运行的应用程序。此角色由组合容器承担。它的名称准确说明了它应该做什么。它是一个容器，因为它包含可组合的部件，这些部件声明其意图与其他组件共享服务（导出），并愿意消耗其他部件提供的服务（导入）。组合容器是媒人，将出售服务的部件与购买服务的部件绑定在一起。

组合容器是您必须与之交互以控制组合过程或查询组合信息（例如，实现某个合同的部件列表）的实体。

您可以直接将部件添加到组合容器中。例如，构成 MefGreetings 示例的部件可以使用以下代码组合在一起：

```
var container = new CompositionContainer();
container.ComposeParts(this,
    new SimpleGreeting(),
    new UserGreeting(),
    new AppInfo());
```

