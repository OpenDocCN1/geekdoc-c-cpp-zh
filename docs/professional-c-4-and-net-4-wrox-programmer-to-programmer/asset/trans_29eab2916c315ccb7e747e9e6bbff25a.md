

要中止服务主机，可以调用 `ServiceHost` 类的 `Abort()` 方法。要获取服务的当前状态，`state` 属性返回由 `CommunicationState` 枚举定义的值。可能的值为 `Created`、`Opening`、`Opened`、`Closing`、`Closed` 和 `Faulted`。

> 如果从 Windows Forms 或 WPF 应用程序内启动服务，且服务代码调用 Windows 控件的方法，则必须确保只有控件的创建线程才能访问控件的方法和属性。使用 WCF 时，可以通过设置特性 `[ServiceBehavior]` 的 `UseSynchronizationContext` 属性来轻松实现此行为。

## WAS 承载

使用 WAS（Windows 激活服务）承载，可获得 WAS 工作进程提供的功能，例如服务的自动激活、运行状况监视和进程回收。

要使用 WAS 承载，只需创建一个网站和一个包含 `ServiceHost` 声明的 .svc 文件，该声明包括语言和服务类的名称。此处所示代码使用类 `Service1`。此外，必须指定包含服务类的文件。此类的实现方式与前面定义 WCF 服务库时所见的方式相同。

```
<%@ServiceHost language="C#" Service="Service1" CodeBehind="Service1.svc.cs" %>
```

如果使用应可通过 WAS 承载访问的 WCF 服务库，可以创建仅包含对类引用的 .svc 文件：

```
<%@ ServiceHost Service="Wrox.ProCSharp.WCF.Services.RoomReservationService" %>
```

自 Windows Vista 和 Windows Server 2008 推出以来，WAS 允许定义 .NET TCP 和消息队列绑定。如果使用的是早期版本（即随 Windows Server 2003 和 Windows XP 提供的 IIS 6 或 IIS 5.1），则从 .svc 文件的激活只能使用 HTTP 绑定。

> 还可以将 WCF 服务添加到企业服务组件中。此内容在第 51 章中讨论。

## 预配置的主机类

为减少配置需求，WCF 还提供一些带有预配置绑定的承载类。一个示例位于程序集 `System.ServiceModel.Web` 的命名空间 `System.ServiceModel.Web` 中，类为 `WebServiceHost`。如果未使用 `webHttpBinding` 配置默认终结点，则此类会为 HTTP 和 HTTPS 基地址创建默认终结点。此外，如果未定义其他行为，此类会添加 `WebHttpBehavior`。使用此行为，无需额外设置即可执行简单的 HTTP `GET`、`POST`、`PUT`、`DELETE`（带有 `WebInvoke` 特性）操作。

```
Uri baseAddress = new Uri("http://localhost:8000/RoomReservationService");
var host = new WebServiceHost(typeof(RoomReservationService), baseAddress);
host.Open();

Console.WriteLine("service running");
Console.WriteLine("Press return to exit...");
Console.ReadLine();

if (host.State == CommunicationState.Opened)
    host.Close();
```

要使用简单的 HTTP GET 请求接收预约，方法 `GetRoomReservation` 需要 `WebGet` 特性来将方法参数映射到 GET 请求的输入。在以下代码中，定义了一个 `UriTemplate`，要求在基地址后添加 `Reservations`，再跟随 `From` 和 `To` 参数。`From` 和 `To` 参数又分别映射到 `fromDate` 和 `toDate` 变量。

```
[WebGet(UriTemplate="Reservations?From={fromDate}&To={toDate}")]
public RoomReservation[] GetReservations(DateTime fromDate, DateTime toDate)
{
    var data = new RoomReservationData();
    return data.GetReservations(fromDate, toDate);
}
code snippet RoomReservationService/RoomReservationService.cs
```

现在可以使用如所示的简单请求调用服务。将返回指定时间范围内的所有预约。

http://localhost:8000/RoomReservation/Reservations?From=2010/1/1&To=2010/8/1

## 客户端

客户端应用程序需要代理来访问服务。为客户端创建代理有三种方式：

- Visual Studio 添加服务引用 — 此实用程序从服务的元数据创建代理类。
- ServiceModel 元数据实用工具 (Svcutil.exe) — 可以使用 Svcutil 实用程序创建代理类。此实用程序从服务读取元数据以创建代理类。
- ChannelFactory 类 — 此类由从 Svcutil 生成的代理使用；不过，也可以用它以编程方式创建代理。

从 Visual Studio 添加服务引用需要访问 WSDL 文档。WSDL 文档由 MEX 终结点创建，该终结点需要与服务一起配置。使用以下配置，相对地址为 `mex` 的终结点使用 `mexHttpBinding` 并实现契约 `IMetadataExchange`。要通过 HTTP GET 请求访问元数据，已配置 `behaviorConfiguration` `MexServiceBehavior`。

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.serviceModel>
<services>
<service behaviorConfiguration="MexServiceBehavior" name="Wrox.ProCSharp.WCF.BookingService">
<endpoint address="mex" binding="mexHttpBinding" contract="IMetadataExchange" />
<endpoint address="" binding="wsHttpBinding" contract="IMetadataExchange" />
<host>
<baseAddresses>
<add baseAddress="http://localhost:8732/Design_Time_Addresses/RoomReservationService/" />
</baseAddresses>
</host>
</service>
</services>
<behaviors>
<serviceBehaviors>
<behavior name="MexServiceBehavior">
<!-- To avoid disclosing metadata information,
set the value below to false and remove the metadata endpoint above before deployment -->
<serviceMetadata httpGetEnabled="True"/>
</behavior>
</serviceBehaviors>
</behaviors>
</system.serviceModel>
</configuration>
```

与从 Visual Studio 添加服务引用类似，Svcutil 实用程序需要元数据来创建代理类。Svcutil 实用程序可以从 MEX 元数据终结点、程序集的元数据或 WSDL 和 XSD 文档创建代理：

```
svcutil http://localhost:8080/RoomReservation?wsdl /language:C# /out:proxy.cs
svcutil CourseRegistration.dll
svcutil CourseRegistration.wsdl courseRegistration.xsd
```

生成代理类后，只需从客户端代码实例化它，调用方法，最后调用 `Close()` 方法：

```
var client = new RoomServiceClient();
client.GetAvailableRooms(roomReservation);
client.Close();
```

生成的代理类派生自基类 `ClientBase<TChannel>`，该基类封装了 `ChannelFactory<TChannel>` 类。不使用生成的代理类，也可以直接使用 `ChannelFactory<TChannel>` 类。构造函数需要绑定和终结点地址；接下来，可以根据服务契约定义创建通道并调用方法。最后，必须关闭工厂：

```
var binding = new WSHttpBinding();
var address = new EndpointAddress("http://localhost:8080/RoomService");
var factory = new ChannelFactory<ISTateService>(binding, address);
IRoomService channel = factory.CreateChannel();
channel.ReserveRoom(roomReservation);
// ...
factory.Close();
```

`ChannelFactory<TChannel>` 类具有多个属性和方法，如下表所示。

| CHANNELFACTORY 成员 | 说明 |
| :--- | :--- |
| Credentials | `Credentials` 是一个只读属性，用于访问分配给通道的 `ClientCredentials` 对象，以便与服务进行身份验证。凭据可以通过终结点设置。 |
| Endpoint | `Endpoint` 是一个只读属性，用于访问与通道关联的 `ServiceEndpoint`。终结点可以在构造函数中分配。 |
| State | `State` 属性的类型为 `CommunicationState`，返回通道的当前状态。`CommunicationState` 是一个枚举，其值为 `Created`、`Opening`、`Opened`、`Closing`、`Closed` 和 `Faulted`。 |
| Open() | `Open()` 方法用于打开通道。 |
| Close() | `Close()` 方法关闭通道。 |
| Opening Opened Closing Closed Faulted | 可以分配事件处理程序以获取通道状态更改的通知。在通道打开前和打开后、关闭前和关闭后以及发生故障时都会触发事件。 |

