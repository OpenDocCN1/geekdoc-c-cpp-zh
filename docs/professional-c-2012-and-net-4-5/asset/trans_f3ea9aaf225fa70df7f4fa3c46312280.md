

此路由将 /Customers/List.aspx URL 与视图 ListCustomers.aspx 关联，因此要使此代码正常工作，您必须在 PageTemplates 目录中提供一个此名称的文件。您还可以看到，此处指定了 Table 和 Action 属性，因为它们在 URL 中不可用。还有更多。动态数据路由的工作方式是使用 {table} 和 {action} 路由参数来填充 Table 和 Action 属性，而在此 URL 中这些参数不存在。

您可以按此方式构建尽可能复杂的路由系统，为表和操作提供专用页面，随您所见即所得。您还可以使用 ListDetails.aspx 视图，这是一种数据的主从视图，可启用行选择和内联编辑。要使用此视图，您可以提供替代路由，或者只需取消注释动态数据站点模板提供的以下路由（代码文件 Global.asax.cs）：

```
routes.Add(new DynamicDataRoute("{table}/ListDetails.aspx")
{
    Action = PageAction.List,
    ViewName = "ListDetails",
    Model = DefaultModel
});
routes.Add(new DynamicDataRoute("{table}/ListDetails.aspx")
{
    Action = PageAction.Details,
    ViewName = "ListDetails",
    Model = DefaultModel
});
```

这些路由可在使用 List 或 Details 页面操作时导致使用 ListDetails.aspx 视图。然后不需要 Edit 和 Insert 页面操作，因为（如前所述）编辑功能是内联提供的。此示例在图 42-8 中所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_1394_0.png)

图 42-8

## 摘要

在本章中，您了解了如何创建动态数据网站，这些网站可将您的数据与强大的 ASP.NET 前端 UI 无缝集成。此技术默认会为您提供大量代码，有时感觉您的网站会自行编写。您了解了如何自定义脚手架、模板和路由，使网站按您想要的方式运行。

部署类似 ASP.NET Dynamic Data 的框架可以大幅减少您访问数据所需的工作量，同时让您有空闲精力专注于网站的其余部分。

在下一章中，您将了解 Windows Communication Foundation，它使您能够以灵活、安全的方式跨应用程序边界进行远程调用。这支撑了大量 Web 开发，因为您通常希望从不同来源为 Web 应用程序提取数据，而不是像在本章中那样包含本地数据库。

## 第 VI 部分 通信

- 第 43 章：Windows Communication Foundation
- 第 44 章：WCF 数据服务
- 第 45 章：Windows 工作流基础
- 第 46 章：对等网络
- 第 47 章：消息队列

## Windows 通信基础

### 本章内容

- WCF 概述
- 创建简单服务和客户端
- 定义服务、操作、数据和消息协定
- 实现服务
- 使用绑定进行通信
- 为服务创建不同的宿主
- 使用服务引用和以编程方式创建客户端
- 使用双工通信
- 使用路由

### 本章 WROX.COM 代码下载

您可以在 Download Code 选项卡中找到本章的 wrox.com 代码下载，网址为 http://www.wrox.com/remtitle.cgi?isbn=1118314425。本章的代码分为以下主要示例：

- 简单服务和客户端
- WebSocket
- 双工通信
- 路由

### WCF 概述

Windows Communication Foundation (WCF) 是 .NET Framework 的灵活通信技术。在 .NET 3.0 之前，单个企业解决方案需要多种通信技术。对于平台无关的通信，使用了 ASP.NET Web 服务。对于更高级的 Web 服务——例如可靠性、平台无关安全性和原子事务等技术——Web Services Enhancements 为 ASP.NET Web 服务增加了复杂性层。如果通信需要更快，并且客户端和服务都是 .NET 应用程序，则 .NET Remoting 是首选技术。.NET Enterprise Services 具有自动事务支持，默认使用 DCOM 协议，其速度甚至快于 .NET Remoting。DCOM 也是唯一允许传递事务的协议。所有这些技术都有不同的编程模型，要求开发人员具备多种技能。

.NET Framework 3.0 引入了一种新的通信技术，它包含所有这些前身技术的功能，并将它们合并到一个编程模型中：Windows Communication Foundation (WCF)。

本章涵盖的命名空间是 System.ServiceModel。

WCF 结合了 ASP.NET Web 服务、.NET Remoting、消息队列和企业服务的功能。您可以从 WCF 获得以下内容：

- 组件和服务的宿主——正如您可以将自定义宿主与 .NET Remoting 和 Web Service Enhancements (WSE) 一起使用一样，您可以在 ASP.NET 运行时、Windows 服务、COM+ 进程或仅用于对等计算的 Windows Forms 应用程序中托管 WCF 服务。
- 声明性行为——与要求从基类派生（.NET Remoting 和企业服务中存在此要求）不同，可以使用特性来定义服务。这与使用 ASP.NET 开发的 Web 服务类似。
- 通信通道——尽管 .NET Remoting 更改通信通道很灵活，但 WCF 是一个很好的替代方案，因为它提供了相同的灵活性。WCF 提供多个通道，可使用 HTTP、TCP 或 IPC 通道进行通信。还可以创建使用不同传输协议的自定义通道。
- 安全基础设施——要实现平台无关的 Web 服务，必须使用标准化的安全环境。所提议的标准通过 WSE 3.0 实现，WCF 也延续了这一点。
- 可扩展性—.NET Remoting 具有丰富的可扩展性。不仅可以创建自定义通道、格式化程序和代理，还可以在客户端和服务器上的消息流中注入功能。WCF 提供类似的可扩展性；但是，此处的扩展是通过使用 SOAP 标头创建的。
- 对以前技术的支持——与完全重写分布式解决方案以使用 WCF 不同，WCF 可以与现有技术集成。WCF 提供一个可使用 DCOM 与服务组件通信的通道。使用 ASP.NET 开发的 Web 服务也可以与 WCF 集成。

最终目标是在客户端和服务之间跨不同系统的进程、跨本地网络或跨 Internet 发送和接收消息。这应以平台无关的方式尽可能快地完成。从远处看，服务提供一个由协定、绑定和地址描述的终结点。协定定义服务提供的操作；绑定提供有关协议和编码的信息；地址是服务的位置。客户端需要一个兼容的终结点来访问服务。

![](img/9fdff676649c44eb6299d9627f96c2c3_1399_0.png)

图 43-1 显示参与 WCF 通信的组件。

客户端在代理上调用方法。代理提供服务定义的方法，但将方法调用转换为消息并将消息传输到通道。通道具有客户端部分和服务器部分，它们跨网络协议进行通信。从通道，消息被传递到分发器，分发器将消息转换为与服务一起调用的方法调用。

WCF 支持多种通信协议。对于平台无关的通信，支持 Web 服务标准。对于 .NET 应用程序之间的通信，可以使用开销更小的更快通信协议。

以下各部分将介绍用于平台无关通信的核心服务的功能：

- SOAP——一种平台无关的协议，是多种 Web 服务规范的基础，用于支持安全性、事务和可靠性
- Web Services Description Language (WSDL)——提供用于描述服务的元数据
- Representational State Transfer (REST)——用于 RESTful Web 服务以跨 HTTP 进行通信
- JavaScript Object Notation (JSON)——使 JavaScript 客户端可以轻松使用

### SOAP

对于平台无关的通信，可以使用 SOAP 协议，并且 WCF 直接支持它。SOAP 最初是 Simple Object Access Protocol（简单对象访问协议）的缩写，但自 SOAP 1.2 起不再如此。SOAP 不再是对象访问协议，因为现在发送的是可以由 XML 架构定义的消息。

服务从客户端接收 SOAP 消息并返回 SOAP 响应消息。SOAP 消息由包含标头和正文的信封组成：

```xml
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/"
  s:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"
  xmlns:xsd="http://www.w3.org/2001/XMLSchema"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <s:Header>
    <RoomReservation xmlns="http://www.cminnovation.com/RoomReservation/2012" s:mustUnderstand="1">
      <a:Contract xmlns:a="http://schemas.datacontract.org/2004/07/Wrox.ProcSharp.WCF.Contracts" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
        <a:ContractID>a:ContractID>
          <a:Date>2012-01-01T00:00:00</a:Date>
          <a:Id>0</a:Id>
          <a:RoomName>Kiew/dpl</a:RoomName>
          <a:StartTime>2012-07-01T22:00:45.000Z</a:StartTime>
          <a:Text>Spain-Germany</a:Text>
        </a:Contract>
      </RoomReservation>
    </s:Header>
    <s:Body>
    </s:Body>
  </s:Envelope>
```

标头是可选的，可以包含寻址、安全性和事务方面的信息。正文包含消息数据。

### WSDL

Web Services Description Language (WSDL) 文档描述服务的操作和消息。WSDL 定义服务的元数据，可用于为客户端应用程序创建代理。WSDL 包含以下信息：

- 使用 XML 架构描述的消息类型。
- 发送到和来自服务的消息。消息的部分是使用 XML 架构定义的类型。
- 端口类型映射到服务协定并列出使用服务协定定义的操作。操作包含消息；例如，用于请求和响应序列的输入消息和输出消息。

