

公共语言运行库 (CLR)，并通过利用 .NET 托管环境的优势，帮助你构建面向服务的应用程序。

WCF 为统一 Microsoft 的分布式技术（Web 服务、远程处理、COM+ 等）提供了一个极佳的平台。与 WCF 架构相关的三个最重要概念包括服务、客户端和消息。本节将探讨 WCF 架构的构建块，如图 9-1 所示。

![](img/82380937858cf194794c233587bd3c1e_420_0.png)

图 9-1: WCF 和 .NET Framework

在 WCF 中可以有三种协定——服务协定、数据协定和消息协定。任何 WCF 服务类至少实现一个服务协定——一个用于定义 WCF 服务类公开的操作的接口。此类操作还可能包括数据操作——通过数据协定公开。

实际上，WCF 服务类与其他类别无异，只是它标记了 ServiceContract 特性。服务类中的各个方法标记了 OperationContract 特性，将其定义为服务的对外可见操作。消息协定可以定义为允许你更改消息格式的方式。请注意，ServiceContract、DataContract 和其他相关特性定义在 System.ServiceModel 命名空间中。

鉴于使用了 OperationContract 特性，服务类中可能存在未标记该特性的方法。这将隐藏该方法，使其不可在 WCF 服务中被调用。请记住，对于 DLL 引用等情况，方法的访问修饰符仍将控制对外部调用者的可用性。

在 WCF 中，绑定表示特定服务如何与同类服务以及其他客户端进行通信。每个服务随时可以通过一个或多个绑定公开。

表 9-1 显示了 WCF 中预定义的内置绑定。

## 表 9-1: WCF 预定义的内置绑定

| 绑定 | 用途 |
| :--- | :--- |
| basicHttpBinding | 此绑定用于为基于 ASMX 的客户端提供向后兼容性支持。此绑定使用简单对象访问协议 (SOAP) 1.1 消息，并在 WCF 服务必须与非 WCF 系统通信时使用。 |
| wsHttpBinding | 此绑定发送 SOAP 1.2 消息并实现 WS* 规范，以支持安全性、可靠性、有序传送和事务。 |
| netTcpBinding | 此绑定发送 SOAP 1.2 消息，并在 Windows 网络上的 WCF 客户端和服务之间使用二进制编码和优化的通信。此绑定仅可用于 WCF 到 WCF 通信，但它是可能的最快速的通信过程。这可以用于替代 COM+ 和 .NET 远程处理模型。 |
| netNamedPipeBinding | 此绑定在同一台计算机上存储的 WCF 服务和 WCF 客户端之间提供安全、可靠的命名管道通信。此通信应用于存在于同一服务器上的进程之间的通信。 |
| netPeerTcpBinding | 此绑定用于设置对等通信，有关完整信息，请参阅 MSDN 文章（http://technet.microsoft.com/en-us/library/bb726971.aspx）。 |
| msmqIntegrationBinding | 此绑定用于启用应用程序使用 Microsoft 消息队列 (MSMQ) 发送和接收消息，并允许与已使用 MSMQ 的应用程序进行集成。 |
| wsDualHttpBinding | 此绑定用于允许客户端与服务之间进行双向通信。尽管与 wsHttpBinding 类似，但此方法会将客户端的 IP 地址暴露给服务，并要求客户端可通过公共 URI 访问。 |
| wsFederationHttpBinding | 此绑定提供一种通信系统，通过实现对 WS-Federation 协议的支持，允许系统之间无缝传递身份。 |
| netMsmqBinding | 此绑定提供一种方法，允许应用程序通过 MSMQ 队列发送消息。这允许断开连接的消息通信和各种安全选项。 |

在 WCF 中，终结点用于将服务协定与其地址关联。通道实际上是服务与其客户端之间的桥梁。WCF 中支持的通道类型如下：

- 单工输入
- 单工输出
- 请求-响应
- 双工

为了帮助你理解终结点和通道的概念，让我们使用一个常见问题来描述终结点和通道提供的功能。

假设你要去旅行，开车前往目的地。要到达最终目的地，你会遵循一个简单的过程：上车，然后走必要的道路/高速公路到达最终目的地。

以此场景为例，你要去的地点是终结点，你的车辆是正在发送的请求，道路是消息通信所使用的通道。终结点只是用户可以调用的物理地址（例如，http://www.mydomain.com/service/svc/get），而通道负责客户端与终结点之间数据的接收和传输。

## 开始使用 WCF

典型的 WCF 实现将包含一个 WCF 服务和一个 WCF 客户端。WCF 客户端将使用 WCF 服务提供的服务。WCF 服务基于三个概念——地址、绑定和协定。如前所述，WCF 服务和 WCF 客户端使用消息进行通信，如图 9-2 所示。

![](img/82380937858cf194794c233587bd3c1e_422_0.png)

图 9-2: WCF 服务和 WCF 客户端

本节将探讨如何在应用程序中开始使用 WCF。你将实现一个简单的 WCF 服务，然后使用 ASP.NET Ajax 使用该服务。

创建的服务将用于向 ASP.NET Web 应用程序提供员工信息。

## 创建 WCF 服务

请注意，WCF 服务包含以下内容：

- 服务类
- 托管环境
- 一个或多个终结点

服务类使用面向 .NET CLR 托管环境的语言编写。托管环境是 WCF 服务在其上下文中执行的环境。终结点使客户端或服务消费者能够访问 WCF 服务。

WCF 服务可以通过几种不同的方式托管——通过 Internet Information Services (IIS)，类似于 ASMX 服务，或者作为标准可执行文件中的单独进程主机。

创建 WCF 服务时，你可以从两个模板中选择：Visual Studio WCF 服务库模板和 Visual Studio 服务应用程序模板。

让我们先使用 Visual Studio WCF 服务库模板创建一个 WCF 服务。为此，请执行以下步骤：

1. 打开 Visual Studio 2010。
2. 单击“文件”➤“新建”➤“项目”。
3. 从显示的模板列表中选择 WCF 服务应用程序，如图 9-3 所示。
4. 为项目提供名称，然后单击“确定”保存。

![](img/82380937858cf194794c233587bd3c1e_423_0.png)

图 9-3: 创建 WCF 服务应用程序

然后将创建一个 WCF 服务应用程序项目。乍一看，`Service` 类如下所示：

```csharp
using System;
namespace MyDataService
{
    // NOTE: You can use the "Rename" command on the "Refactor" menu to change
    // the class name "Service1" in code, svc and config file together.
    public class Service1 : IService1
    {
        public string GetData(int value)
        {
            return string.Format("You entered: {0}", value);
        }

        public CompositeType GetDataUsingDataContract(CompositeType composite)
        {
            if (composite == null)
            {
                throw new ArgumentNullException("composite");
            }
            if (composite.BoolValue)
            {
                composite.StringValue += "Suffix";
            }
            return composite;
        }
    }
}
```

前面代码片段中的 `Service` 类实现了接口 `IService1`，如下所示：

```csharp
using System.Runtime.Serialization;
using System.ServiceModel;
namespace MyDataService
{
    // NOTE: You can use the "Rename" command on the "Refactor" menu
    // to change the interface name "IService1" in both code
    // and config file together.
    [ServiceContract]
    public interface IService1
    {
        [OperationContract]
        string GetData(int value);

        [OperationContract]
        CompositeType GetDataUsingDataContract(CompositeType composite);

        // TODO: Add your service operations here
    }

    // Use a data contract as illustrated in the sample below
    // to add composite types to service operations.
}
```

