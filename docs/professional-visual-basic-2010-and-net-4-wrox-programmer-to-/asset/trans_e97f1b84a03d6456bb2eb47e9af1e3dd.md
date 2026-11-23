

```vb
ByVal e As ServiceReference1.HelloWorldCompletedEventArgs Handles svc.HelloWorldCompleted    MessageBox.Show(e.Result)
End Sub
```

与从其他类型的应用程序调用 Web 服务不同，使用 Silverlight 时，您需要创建事件处理程序来处理 HelloWorldCompleted 函数，这是由于 Silverlight 的异步限制。这与您使用其他 Web 服务时可能做的有点不同，使用此方法时确实需要牢记一些事项。这包括更新用户界面以通知用户您正在等待服务器返回的内容，以及禁用可能需要您从服务器获取的数据的按钮。

使用 ASMX Web 服务，您还可以将比字符串更复杂的对象传递给 Silverlight。这为从数据库或其他服务器系统传递数据打开了大量可能性。虽然 ASMX Web 服务很简单，但它们并不总是双向发送数据的最佳方式，因为每个对象都会序列化为 XML 且未经压缩。正如您将在下一个示例中看到的，WCF 服务无需特殊配置或编码即可提供其中一些选项。

## WCF 服务

WCF 服务与使用 ASMX Web 服务创建到服务器连接的方法几乎相同，但它相对于 ASMX Web 服务提供了更多的性能和安全性优势。

首先创建另一个服务：右键单击 ASP.NET 应用程序并选择“添加新项”。在 Silverlight 类别下，您将找到 Silverlight 启用的 WCF 服务，如图 20-3 所示。

![](img/855329d412afe94041d9d66af91073f1_745_0.png)

图 20-3

创建 Silverlight 启用的 WCF 服务与创建普通 WCF 服务几乎相同；唯一的区别是以下选项：

```vb
<AspNetCompatibilityRequirements(
    RequirementsMode:=AspNetCompatibilityRequirementsMode.Allowed)>
```

与您之前为 ASMX Web 服务所做的一样，在 WCF 服务中创建一个 HelloWorld 函数，如下所示：

```vb
Imports System.ServiceModel
Imports System.ServiceModel.Activation
<ServiceContract(Namespace:=")>
<AspNetCompatibilityRequirements(
    RequirementsMode:=AspNetCompatibilityRequirementsMode.Allowed)>
Public Class Service1
    <OperationContract()>
    Public Function HelloWorld() As String
        Return "Hello from WCF Service"
    End Function
End Class
```

来自 Service1 的代码片段

如您所见，到目前为止，ASMX 和 WCF 服务之间差异很小，添加引用的方式也相同。

现在，通过右键单击 Silverlight 应用程序，选择“添加服务引用”，然后单击“发现”按钮来添加 WCF 服务，就像您之前做的一样。您将在 ASP.NET 项目中看到两个服务：Service1.svc 和 WebService1.asmx。选择 Service1.asmx 并单击“确定”。现在将以下代码添加到 MainPage.xaml.vb：

```vb
Partial Public Class MainPage
    Inherits UserControl
    Public Sub New()
        InitializeComponent()
    End Sub
    Private WithEvents svc As New ServiceReference1.WebService1SoapClient
    Private WithEvents svc2 As New ServiceReference2.Service1Client
    Private Sub MainPage_Loaded(ByVal sender As Object,
        ByVal e As System.Windows.RoutedEventArgs) Handles Me.Loaded
        TestSoapCall()
    End Sub
    Private Sub TestSoapCall()
        svc.HelloWorldAsync()
        svc2.HelloWorldAsync()
    End Sub
    Private Sub TestWCFCall()
        TestWCFCall()
    End Sub
    Private Sub svc_HelloWorldCompleted(ByVal sender As Object,
        ByVal e As ServiceReference1.HelloWorldCompletedEventArgs)
        Handles svc.HelloWorldCompleted
        MessageBox.Show(e.Result)
    End Sub
    Private Sub svc2_HelloWorldCompleted(ByVal sender As Object,
        ByVal e As ServiceReference2.HelloWorldCompletedEventArgs)
        Handles svc2.HelloWorldCompleted
        MessageBox.Show(e.Result)
    End Sub
End Class
```

来自 MainPage.xaml 的代码片段

这看起来与 ASMX Web 服务完全相同，但这只是表面上的相似之处。代码的实际执行方式实际上大不相同，因为 WCF 绑定到 Web 服务的方式不同。您可以在 ServiceReferences.ClientConfig 中看到它定义此内容的位置：

```xml
<configuration>
<system.serviceModel>
<bindings>
<basicHttpBinding>
<binding name="WebService1Soap" maxBufferSize="2147483647"
maxReceivedMessageSize="2147483647">
<security mode="None" />
</binding>
</basicHttpBinding>
<customBinding>
<binding name="CustomBinding_Service1">
<binaryMessageEncoding />
<httpTransport maxReceivedMessageSize="2147483647"
maxBufferSize="2147483647" />
</binding>
</customBinding>
</bindings>
<client>
<endpoint address="http://localhost:38588/WebService1.asmx"
binding="basicHttpBinding"
bindingConfiguration="WebService1Soap"
contract="WebServiceReference.WebService1Soap"
name="WebService1Soap" />
<endpoint address="http://localhost:38588/Service1.svc"
binding="customBinding"
bindingConfiguration="CustomBinding_Service1"
contract="ServiceReference2.Service1"
name="CustomBinding_Service1" />
</client>
</system.serviceModel>
</configuration>
```

来自 ServiceReferences.ClientConfig 的代码片段

与 ASMX 服务分配给其终结点的 basicHttpBinding 不同，基于 WCF 的服务使用 customBinding 进行绑定。customBinding 实际上定义在终结点上方稍微靠前的位置，您可以看到它被定义为使用 binaryMessageEncoding。这就是告诉 Silverlight 使用二进制消息与 Web 服务通信的内容，但这只是故事的一半；此绑定也在 web.config 中定义，如下所示：

```xml
<configuration>
<system.web>
<compilation debug="true" strict="false" explicit="true" targetFramework="4.0" />
<system.webServer>
<modules runAllManagedModulesForAllRequests="true" />
</system.webServer>
<system.serviceModel>
    <behaviors>
        <serviceBehaviors>
            <behavior name="">
                <serviceMetadata httpGetEnabled='true' />
                <serviceDebug includeExceptionDetailInFaults='false' />
            </behavior>
        </serviceBehaviors>
    </behaviors>
    <bindings>
        <customBinding>
            <binding name="ProVB_SLServices.Web_Service1.customBinding0">
                <binaryMessageEncoding />
                <httpTransport />
            </binding>
        </customBinding>
    </bindings>
    <client>
        <endpoint address="http://localhost:51194/Service1.svc"
            binding="customBinding" bindingConfiguration="ProVB_SLServices.Web_Service1.customBinding0"
            contract="IService1" name="ProVB_SLServices.Web_Service1" />
    </client>
</system.serviceModel>
</configuration>
```

*来自 web.config 的代码片段*

这不仅将您的消息转换为二进制，还能显著提升性能，因为二进制对象也会被压缩。此方法还会带来轻微的安全性改进，因为对象不是以明文形式发送，网络监控工具无法查看数据。但是，这不足以作为您唯一的安全方法依赖——对于高度安全的应用程序，您仍然需要依赖 SSL 和其他安全级别。

虽然 WCF 和 ASMX Web 服务都提供了访问数据的绝佳方式，但您仍然需要在服务器和客户端之间定义所有函数调用。对于较小的应用程序这不是问题，但想象一下，您可能有 300 个或更多数据库表需要双向发送数据的应用程序。这类情况将我们引向下一种服务类型。

## ADO.NET 数据服务

现在您已经了解了 Web 服务的两个最经典示例，本节将介绍微软用于访问数据的最新技术之一。微软创建了 ADO.NET 数据服务，以提供基于 REST 的 Web 服务来公开 LINQ to SQL、Entity Framework 或其他 ORM 技术类。REST（表述性状态转移）使用传统的 Web 标准来公开用于创建、读取、更新和删除（CRUD）操作的数据。要使用 WCF 实现此功能，您需要为数据库中的每个表构建自己的 CRUD 操作，对于大型应用程序来说，这可能不切实际。

要开始使用 ADO.NET 数据服务，我们将在项目中设置一些将在本章余下部分使用的内容。我们将不使用传统的 Northwind 数据库，而是构建自己的数据库。我们将创建一个基本的“问题管理系统”来跟踪客户及其问题。首先，如图 20-4 所示，向 ASP.NET 项目添加 SQL Server 数据库。

