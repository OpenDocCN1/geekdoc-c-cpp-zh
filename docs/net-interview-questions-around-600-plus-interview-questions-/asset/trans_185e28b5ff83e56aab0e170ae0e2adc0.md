

![](img/2f7f6d57daf7bad0a388e880ce82d059_303_0.png)

图 15.3：终结点架构

注意：你也可以通过 ABC 来记住终结点，其中 A 代表 Address，B 代表 bindings，C 代表 Contract。

## (A) WCF 遵循哪些规范？

WCF 支持由 WS.* 规范定义的规范。WS.* 规范由微软、IBM、SUN 以及许多其他大公司共同定义，以便它们可以通过通用协议公开其服务。WCF 支持所有定义的规范。我们将逐一了解它们。

消息传递 (WS-Addressing)：SOAP 是 Web 服务的基本协议。WS-Addressing 为 SOAP 头定义了一些额外的附加内容，使 SOAP 摆脱底层传输协议的限制。关于消息传输的一大好处是 MTOM，也称为消息传输优化机制。它们使用 XML 优化打包 (XOP) 以 XML-二进制格式优化 SOAP 消息的传输格式。由于数据将以二进制和优化格式发送，这将为我们带来巨大的性能提升。

安全性 (WS-Security、WS-Trust 和 WS-SecureConversation)：这三个 WS.* 规范均为服务定义了身份验证、安全性、数据完整性和隐私功能。

可靠性 (WS-ReliableMessaging)：当我们希望 SOAP 消息多次往返传输时，此规范确保端到端通信。

事务 (WS-Coordination 和 WS-AtomicTransaction)：这两个规范为 SOAP 消息启用事务。

元数据 (WS-Policy 和 WS-Metadataexchange)：WSDL 是 WS-MetadataExchange 协议的一种实现。WS-Policy 定义了 WSDL 无法表达的服务的更多动态特性。

我们强调 WS.* 规范，因为服务必须遵循该规范才能与其他语言兼容。由于 WCF 遵循 WS.* 规范，JAVA、C++ 等其他语言也可以利用用 C# 或 VB.NET 编写的消息传递、安全性、可靠性和事务等功能。这是 WCF 将上述功能与其他语言集成的最大成就。

注意：面试期间，面试官期望你知道 WCF 支持哪些 WS.* 规范，以及它与其他语言交互的优势。

## (A) WCF 的主要组件有哪些？

我们需要在 WCF 中定义三个主要组件：

- 服务类。
- 托管环境
- 终结点

### (I) 你能解释一下 WCF 中的终结点、协定、地址和绑定是如何实现的吗？

### (I) 什么是服务类？

### (I) 什么是服务协定、操作协定和数据协定？

注意：本节将回答上述所有问题。理解上述概念的最佳方法是进行示例操作。

在此示例中，我们将创建一个简单的服务，用于显示完整产品组的总成本。简单来说，该服务将接受每个产品的成本、产品数量和产品名称三个参数。作为回报，该服务将通过将产品数量乘以每个产品的成本来返回所有产品的总成本。在接下来的解释中，我们将努力理解上述问题中询问的所有术语。

首先，你需要创建一个 WinFX 服务项目。你可以在下图中看到我们已选择 WinFX 项目。

在此项目中，我们添加一个新类并将其命名为“serviceGetCost.cs”。该类将包含我们的核心实现，并且是包含所有操作的类。需要向外部客户端公开的服务类。我们需要使用 ServiceContract 特性将其标记为服务类。

服务协定特性定义哪个应用程序接口将作为服务公开。

你可以在下面的代码片段中看到，我们创建了一个接口并将其标记为服务协定。你不一定需要使用接口，也可以使用简单的类并将其标记为服务，但接口代表协定且没有实现。简而言之，它们处于非常高的抽象级别。因此，作为良好的设计实践，使用接口来表示服务协定更有意义。

接下来需要注意的是 OperationContract 特性。

![](img/2f7f6d57daf7bad0a388e880ce82d059_305_0.png)

图 15.4：创建新的 WinFX 服务类

OperationContract 规定使用此服务时哪些方法应向外部客户端公开。它定义单个交换，或请求和响应。在当前示例中，我们定义了 GetTotalCost 方法，该方法将由最终客户端用于获取总成本结果。

代码片段中接下来需要注意的是 DataContract 特性。在前两个步骤中，我们通过使用 ServiceContract 公开了类，并通过使用 OperationContract 公开了方法。每个操作肯定会进行某种数据传输。

数据协定特性定义客户端和服务之间将交换哪种复杂数据。它们确定要序列化的参数。

当你使用 int、bool 等简单数据类型时，不需要标记数据协定特性。因为你在客户端总能找到匹配的类型。但对于像下面代码片段中所示的复杂结构，你需要定义数据协定。请记住，数据协定定义数据在传输期间如何传递。简而言之，数据协定特性定义数据在传输期间如何序列化。

> 注意：如果你说数据协定定义数据在传输期间如何序列化，一些面试官会非常印象深刻。这句话将真正展示你对数据协定概念的深入理解。

在下面的示例中，我们已将 productdata 结构标记为序列化。

```
[ServiceContract()]
public interface IServiceGetCost
{
    [OperationContract]
    string GetTotalCost(productData objProductData);
}

[DataContract()]
public struct productData
{
    [DataMember] public int Qty;
    [DataMember] public string strProductName;
    [DataMember] public double costPerProduct;
}

public class ...
{
    public string GetTotalCost(productData objProductData)
    {
        double totalCost = objProductData.Qty * objProductData.costPerProduct;
        return " The Product Name is " + objProductData.strProductName +
        "and total cost is " + totalCost.ToString();
    }
}
```

图 15.5：服务类

由于数据协定全部关于序列化，你需要导入 System.Runtime.Serialization 命名空间。

在下一步中，我们实现 GetTotalCost 函数。它只返回一个包含产品名称和所有产品总成本的简单字符串。

一旦我们的服务类完成，就可以托管此服务了。托管 WCF 服务有多种方式，我们将在下一个问题中探讨。对于当前示例，我们将在其自身进程中托管。

托管 WCF 服务需要两样东西：一个是配置文件，另一个是启动时的托管代码。由于我们在服务的自身应用程序进程中托管，因此这需要是一个 Windows 应用程序。那么，首先让我们看看需要在 App.config 文件中做哪些条目。在上图中一切都很清楚，但让我们了解 App.config 文件中定义的所有部分。

在配置部分，我们需要添加一个新部分 <system.serviceModel>。<system.serviceModel> 最重要的部分是 endpoint 标记。如前一个答案所述，endpoint 给出三个重要答案：Where、What 和 How。简而言之，where 是服务所在的位置，what 是服务的协定，how 是我们如何与服务通信。

在上面的代码片段中，我们只定义了协定，即 what 和 how，也就是绑定。where 在应用程序入口点 static void Main() 中定义。

因此，contract 特性定义接口，而 binding 表示最终客户端可以使用“HTTP”协议进行通信。

