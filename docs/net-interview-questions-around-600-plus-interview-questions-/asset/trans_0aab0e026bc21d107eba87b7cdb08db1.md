

通过 HTTP 等标准协议。SOAP 是平台无关的，因此 Web 服务的消费者完全不受暴露 Web 服务的平台的任何实现细节的影响。对于消费者来说，它只是一个通过 HTTP 发送和接收 XML 的黑盒。因此，任何托管在 Windows 上的 Web 服务也可以被 UNIX 和 LINUX 平台消费。

## (B) 什么是 UDDI？

UDDI 的全称是 Universal Description, Discovery and Integration。它是一个可用于发布和发现公共 Web 服务的目录。如果您想查看更多详细信息，可以访问 http://www.UDDI.org。

## (B) 什么是 DISCO？

DISCO 是 Discovery 的缩写形式。它基本上用于在服务器上将常见服务组合或分组，并提供其描述的服务可能需要的架构文档的链接。

## (B) 什么是 WSDL？

Web 服务描述语言 (WSDL) 是 W3C 规范，用于定义描述 Web 服务的 XML 语法。XML 语法描述了诸如以下详细信息：

- 我们在哪里可以找到 Web 服务（其 URI）？
- 该服务支持哪些方法和属性？
- 数据类型支持。
- 支持的协议

简而言之，它是 Web 服务能做什么的“圣经”。客户端可以使用此 WSDL 并构建客户端用于与 Web 服务通信的代理对象。完整的 WSDL 规范可在 http://www.w3.org/TR/wsdl 上找到。

## (A) 获取 Web 服务代理对象的不同阶段/步骤是什么？

以下是在客户端获取 Web 服务代理对象所需的不同步骤：

- 客户端通过浏览器或 UDDI 的公共 Web 服务与 UDDI 节点通信以获取 Web 服务。
- UDDI 返回 Web 服务列表。
- Web 服务列出的每个服务都有一个指向 DISCO 或 WSDL 文档的 URI。
- 解析 DISCO 文档后，我们遵循指向我们需要的 Web 服务相关 WSDL 文档的 URI。
- 客户端随后解析 WSDL 文档并构建一个可与 Web 服务通信的代理对象。

## (B) Web 服务的文件扩展名是什么？

.ASMX 是 Web 服务的扩展名。

注意：此后，我们将处理一个 Web 服务示例。与 2003 版中它存在于资源管理器中不同，在 VS2005 中 Web 项目直接从菜单创建。

![](img/2f7f6d57daf7bad0a388e880ce82d059_87_0.png)

图 4.8 VS2005 中创建 Web 项目菜单

## (B) 使用哪个属性才能使方法作为 Web 服务使用？

必须指定 WebMethod 属性，以便方法和属性可以被视为 Web 服务。

## (A) 创建和使用 Web 服务的步骤是什么？

注意：对于本问题，本书将通过创建一个简单的 Web 服务并解释实现步骤来尝试回答。将创建一个简单的 Web 服务，它接收两个数字并返回这两个数字的加法结果。光盘中提供了名为“MathsWebService”的文件夹的示例 Web 服务项目，将在下文中详细说明。当然，面试官不会期望如此详细的答案，但本书将详细为您解释，以便您在面试过程中走对路线。

此 Web 服务将对两个数字求加法并将结果返回给调用客户端。以下所有步骤均根据 VS2005 Beta 编辑器：

- 首先通过单击 File -- New WebSite 创建一个网站。
- 从“Visual Studio 已安装的模板”中单击“Asp.NET Web 服务”。请参见下图。
- 将图命名为“Maths Web 服务”。

![](img/2f7f6d57daf7bad0a388e880ce82d059_88_0.png)

图 4.9 创建 Web 服务项目

默认情况下，.NET 编辑器创建了一个名为 "HelloWorld" 的默认 Web 服务方法，该方法返回字符串数据类型。让我们将 "Service.vb" 重命名为 "Maths.vb"，将 "Service.asmx" 重命名为 "Maths.asmx"。让我们用以下代码替换 "HelloWorld"：

```
<WebMethod()> _
Public Function AddTwoNumbers(ByVal Number1 As Integer, ByVal Number2 As Integer) As Integer
    Return Number1 + Number2
End Function
```

![](img/2f7f6d57daf7bad0a388e880ce82d059_89_0.png)

图 4.10 将所有默认的“Service”重命名为“Maths”

完成 Web 服务后，单击添加 Web 引用。通常对于组件，我们执行“添加引用”，而对于 Web 服务，我们执行“添加 Web 引用”。

![](img/2f7f6d57daf7bad0a388e880ce82d059_89_1.png)

图 4.11 单击添加 Web 引用

您将看到解决方案已知的 Web 服务列表。由于我们正在查找存在于同一解决方案中的“Maths”Web 服务，我们单击“此解决方案中的 Web 服务”。

![](img/2f7f6d57daf7bad0a388e880ce82d059_90_0.png)

图 4.12 可浏览的 Web 服务列表

您的编辑器已找到“Maths”Web 服务。选择该 Web 服务。

![](img/2f7f6d57daf7bad0a388e880ce82d059_90_1.png)

图 4.13 解决方案显示 Maths Web 服务的可用性。

单击“Maths”Web 服务后，您将看到如下图所示的搜索进度条。此过程将启动 Web 服务，对其进行引用，并为客户端创建代理，以便客户端可以使用该 Web 服务。

![](img/2f7f6d57daf7bad0a388e880ce82d059_91_0.png)

图 4.14 启动 Web 服务并为您的解决方案创建代理。

最后，您可以看到可供使用的 Web 服务。单击添加引用，您将在 .NET 解决方案中看到“Localhost”引用。

![](img/2f7f6d57daf7bad0a388e880ce82d059_92_0.png)

图 4.15 启动 Web 服务并为您的解决方案创建代理。

我们需要创建一个客户端来使用此“Maths Web 服务”。添加“WebserviceClient.aspx”并按如下图创建 UI。在按钮单击事件中插入以下代码。“LocalHost.ClsMaths”是代理对象，您可以通过它调用 Web 服务。

```
Sub cmdCalculate_Click(ByVal sender As Object, ByVal e As System.EventArgs)
    Dim pobjMaths As New localhost.ClsMaths
    lblResult.Display.Text = Convert.ToString (pobjMaths.AddTwoNumbers (Convert.ToInt16(txtNumber1.Text), Convert.ToInt16(txtNumber2.Text)))
End Sub
```

![](img/2f7f6d57daf7bad0a388e880ce82d059_93_0.png)

图 4.16 Web 服务完整运行。

> 注意：逐步创建此“Maths Web 服务”的整个目的是为了了解如何创建 Web 服务的实际方面。您很少会被要求解释编写 Web 服务的每个步骤。但是，如果面试官过于执着于想了解创建 Web 服务的实际步骤。

## (A) Web 服务有状态吗？

变体：如何在 Web 服务中维护状态？

Web 服务本身没有任何可以维护状态的机制。如果 Web 服务继承自“WebService”基类，则可以访问 ASP.NET 内置对象，如 Session、Application 等。

```
<% @ WebService class="TestWebServiceClass" %>
Imports System.Web.Services
Public Class TestWebServiceClass
Inherits WebService

<WebMethod> Public Sub SetSession(value As String)
    Session("Val") = Value
End Sub
End Class
```

以上是设置名为“val”的会话对象的示例代码。TestWebserviceClass 继承自 WebService 以访问会话和应用程序对象。

## 5 缓存概念

### (B) 什么是应用程序对象？

当我们希望数据在全局范围内在用户之间共享时，可以使用应用程序对象。

### (I) Cache 对象和应用程序对象有什么区别？

Cache 对象和 Application 对象的主要区别在于，Cache 对象提供缓存特定功能，例如依赖项和过期策略。

### (I) 如何访问 Cache 对象？

Cache 对象定义在 System.Web.Caching 命名空间中。您可以通过使用 System.Web 命名空间中 HttpContext 类的 Cache 属性，或使用 Page 对象的 Cache 属性来获取 Cache 对象的引用。

### (A) 缓存中的依赖项及其类型是什么？

向缓存添加项时，可以定义依赖关系，这些关系可以在特定的依赖项活动下强制将该项从缓存中移除。例如，如果缓存对象依赖于文件，并且在文件数据更改时希望缓存对象更新。支持的依赖项如下：

- 文件依赖项：当基于磁盘的文件或文件更改时，允许使特定缓存项失效。
- 基于时间的过期：允许基于预定义时间使特定缓存项失效。
- 键定义：允许在另一个缓存项更改时使特定缓存项失效。

### (P) 可以展示一个显示缓存中文件依赖的简单代码吗？

Partial Class Default_aspx

```
Public Sub displayAnnouncement()
Dim announcement As String
If Cache("announcement*") Is Nothing Then
```

