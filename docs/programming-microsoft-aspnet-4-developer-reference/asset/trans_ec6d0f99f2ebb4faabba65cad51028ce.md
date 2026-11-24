

## HTTP 门面

HTTP 门面是 Ajax 表现层所知悉并由其管理的公共 URL 列表。在 Ajax 场景中，表现层仅由 JavaScript 代码组成。所有你无法或不想在 JavaScript 中编写的逻辑都必须在服务器上引用。

公共 HTTP 端点是 Ajax 客户端与服务器应用程序之间唯一的联系点。你可以使用多种技术编写可由 Ajax 客户端调用的端点。

> 注意。在 Ajax 上下文中，Web 托管服务对于定义 JavaScript 代码可调用的公共、基于协议的 API 至关重要。这并不意味着你可以从 Ajax 客户端调用任何公共 Web 服务。更准确地说，你只能调用与调用页面位于同一域且完全遵守大多数浏览器实现的同源策略（SOP）的服务。这是一项安全措施，而非技术限制。你应将 Web 服务视为一种应用程序特定的门面，用于向 JavaScript（或 Silverlight）客户端暴露一些服务器端逻辑。

首先，可由 AJAX 调用的端点可以是 .asmx ASP.NET Web 服务。如果你选择此方案，需要配置服务器上的 ASP.NET 应用程序，使其托管的 Web 服务除了接受 SOAP 调用外，还能接受 JSON 调用（或仅接受 JSON 调用）。

你也可以使用 Windows Communication Foundation (WCF) 服务来包含你想要向 Ajax 客户端暴露的所有逻辑。不过，如本章后面所述，你只能获得 Web WCF 编程接口，因此也只能获得典型 WCF 功能的一个子集。特别是，安全性方面被精简了。对于 ASP.NET Web Forms Ajax 启用型应用程序，常见的解决方案是托管 WCF 服务，并通过 JSON 有效载荷与其交互。

如果你不想将 WCF 添加到应用程序中，但仍需要一个服务，那么可以选择自定义的手工编写的 HTTP 处理程序。HTTP 处理程序只是 Web 应用程序公开的一个公共 URL，因此可以可靠地服务于表现层需要处理的任何目的。与 WCF 服务相比，普通 HTTP 处理程序缺少许多设施，包括输入和输出数据的自动 JSON 序列化。（你可以使用 WCF 使用的相同工具，但那并非...自动。）

## WCF 服务

WCF 服务作为 .svc 端点公开。要从 ASP.NET Ajax 页面中调用，服务必须满若干要求，其中最严格的要求涉及端点位置和底层平台。Ajax 启用型服务必须托管在发起调用的同一域中。如果考虑使用 WCF 服务作为 Ajax 前端的后端，则该服务必须托管在与 ASP.NET 应用程序同一 Web 服务器上的 Internet Information Services (IIS) 应用程序中。

> 重要 默认情况下，Ajax 启用型 WCF 服务与 ASP.NET 应用程序在同一 AppDomain 中并行运行。对 .svc 资源的请求首先被分派到 ASP.NET 运行时，但随后 WCF 托管基础结构会拦截这些请求并将其路由出 HTTP 管道。ASP.NET 不参与请求生命周期中 PostAuthenticateRequest 事件之后的 WCF 请求处理。实际上，在该点，WCF 基础结构会拦截请求并开始完全自主地处理。在默认配置下，WCF 服务方法无法访问 ASP.NET 内置对象，ASP.NET 模拟和 URL 授权设置被忽略，且有兴趣在 PostAuthenticateRequest 事件之后过滤 WCF 请求的 HTTP 模块永远无法执行其工作。

为了支持 Ajax 调用，你还需要通过 HTTP 请求公开服务方法，随后将方法映射到 URL。这正是 WCF Web 编程模型所提供的功能。WCF Web 编程模型使服务能够支持普通旧式 XML (POX) 风格消息传递，而非 SOAP，这是实现 ASP.NET AJAX 客户端典型 JSON 调用的关键步骤。

以下代码片段展示了如何在服务协议定义中使用新的 WebGet 特性：

```
[ServiceContract]
public interface ICalculator {
    [OperationContract]
    [WebGet]
    Long Add(Long x, Long y);
}

[OperationContract]
[WebGet(UriTemplate="Sub?p1={x}&p2={y}")]
Long Subtract(Long x, Long y);
}
```

WebGet 特性将方法限定为检索操作，并使调用者能够使用 HTTP GET 动词调用它。WebGet 特性还具有 UriTemplate 属性。你使用此属性来指定调用方法所接受的 URL 格式。如果未通过显式 UriTemplate 属性另行指定，则类似前述 Add 的 WebGet 方法的 URI 模板如下：

```
theService.svc/Add?x=1&y=2
```

服务名称后跟方法名称，然后按顺序跟随形式参数，每个参数都有其自身的实际值。你可以通过更改方法名称和形式参数名称来更改此标准 URI 模板。

WebInvoke 特性表示给定方法应被视为逻辑调用操作，可以使用任何 HTTP 动词调用，但通常会调用 POST 动词：

```
[ServiceContract]
public interface ICalculator {
    [OperationContract]
    [WebInvoke(Method="Post",
        RequestFormat=WebMessageFormat.Xml,
        ResponseFormat=WebMessageFormat.Json)]
    long Add(Long x, Long y);
}
```

通过 WebInvoke 特性，你可以设置 URI 模板、用于调用方法的方法，以及请求和响应文本的格式。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_905_0.png)

> 注意 如果你选择向 Visual Studio 项目添加名为 Ajax 启用型服务的新项，向导将为你提供一段可帮助你构建 Ajax 启用型 WCF 服务的代码框架。

要从 AJAX 客户端调用，WCF 服务可以配置为特定的绑定模型——webHttpBinding 模型。webHttpBinding 模型是基本 HTTP 绑定，只不过不使用 SOAP。webHttpBinding 绑定模型专门为 REST 场景创建。以下是 Ajax 启用型 WCF 服务示例配置脚本的摘录：

```
<system.serviceModel>
    <behaviors>
        <endpointBehaviors>
            <behavior name="ajaxBehavior">
                <enableWebScript />
            </behavior>
        </endpointBehaviors>
    </behaviors>
    <serviceBehaviors>
        <behavior name="metadataBehavior">
            <serviceMetadata httpGetEnabled="true" />
        </behavior>
    </serviceBehaviors>
    <behaviors>
    ...
    </behaviors>
</system.serviceModel>
```

启用 webHttpBinding 后，你还可以使用可选的 enableWebScript 元素，该元素使运行时能够为服务生成 JavaScript 代理。代理是一个 JavaScript 类，使调用服务端点变得特别容易。调用服务时，代理并非严格要求，如你在下一章关于 jQuery 的内容中将看到的。此外，你可能还希望使用 HTTP GET 请求发布服务元数据以供检索。

Web 应用程序托管的服务必须特别配置以使用 Web HTTP 特定的绑定模型，如下所示：

```xml
<system.serviceModel>
   ...
   <services>
      <service name="Samples.TimeService"
         behaviorConfiguration="metadataBehavior">
         <endpoint contract="Samples.ITimeService"
            binding="webHttpBinding"
            behaviorConfiguration="ajaxBehavior" />
      </service>
   </services>
</system.serviceModel>
```

WCF 服务的配置指定关键信息——绑定模型（必需）、协议和行为。绑定指示调用将如何进行——基本上是使用 REST 方法、SOAP 方法还是两者兼用。contract 特性指示端点正在公开哪个协议。如果服务类实现单一协议类型，则可以在端点部分中省略 contract 特性。最后，behaviorConfiguration 特性包含端点中要使用的行为名称。

> 注意 在某些特定场景中，你也可以采用简化的配置方案来配置 Ajax 启用型 WCF 服务。在服务端点文件——.svc 文件——中，你在 @ServiceHost 指令中使用 Factory 特性，并使其指向一个系统提供的类，该类为绑定和端点行为提供默认设置。以下是 .svc 端点文件的代码：

```
<%@ ServiceHost
   Factory="System.ServiceModel.Activation.WebScriptServiceHostFactory"
   Service="Samples.Services.TimeService" %>
```

请注意，简化配置仅适用于实现单一协议的服务类。

Ajax 启用型 WCF 服务的服务协议定义与任何其他 WCF 服务的定义无异。你使用 OperationContract 特性将方法限定为公共服务方法，并使用可选的 WebGet 和 WebInvoke 特性来配置 URL 模板。以下是示例：

```csharp
[ServiceContract(Namespace="Samples.Services", Name="TimeService")]
public interface ITimeService
{
   [OperationContract]
   DateTime GetTime();
}
```

