

实现了 IMetadataExchange 契约。要通过 HTTP GET 请求访问元数据，已配置 behaviorConfiguration MexServiceBehavior。

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
 <system.serviceModel>
  <service behaviorConfiguration=" MexServiceBehavior "
   name="Wrox.ProSharp.WCF.RoomReservationService">
   <endpoint address="Test" binding="wsHttpBinding"
    contract="Wrox.ProSharp.WCF.IRoomService" />
   <endpoint address="mex" binding="mexHttpBinding"
    contract="IMetadataExchange" />
   <host>
    <baseAddresses>
     <add address=
"http://localhost:8733/Design_Time_Addresses/RoomReservationService/* />
    </baseAddresses>
   </host>
  </service>
 </services>
 <behaviors>
  <serviceBehaviors>
   <behavior name="MexServiceBehavior">
    <!-- To avoid disclosing metadata information,
    set the value below to false and remove the metadata endpoint above
    before deployment -->
    <serviceMetadata httpGetEnabled="True"/>
   </behavior>
  </serviceBehaviors>
 </behaviors>
 </system.serviceModel>
</configuration>
```

与 Visual Studio 中的“添加服务引用”类似，Svcutil 实用工具需要元数据来创建代理类。Svcutil 实用工具可以从 MEX 元数据终结点、程序集的元数据或 WSDL 和 XSD 文档创建代理：

```
svcutil http://localhost:8080/RoomReservation?wsdl /language:C# /out:proxy.cs
svcutil CourseRegistration.dll
svcutil CourseRegistration.wsdl CourseRegistration.xsd
```

生成代理类后，只需从客户端代码实例化它，调用所需方法，最后必须调用 Close() 方法：

```
var client = new RoomServiceClient();
client.RegisterForCourse(roomReservation);
client.Close();
```

## 共享类型

生成的代理类派生自封装 ChannelFactory<TChannel> 类的基类 ClientBase<TChannel>。不使用生成的代理类，你可以直接使用 ChannelFactory<TChannel> 类。构造函数需要绑定和终结点地址；接下来，你可以创建通道并按服务契约定义调用方法。最后，必须关闭工厂：

```
var binding = new WsHttpBinding();
var address = new EndpointAddress("http://localhost:8080/RoomService");
var factory = new ChannelFactory<IStateService>(binding, address);
IRoomService channel = factory.CreateChannel();
channel.ReserveRoom(roomReservation);
// factory.Close();
```

ChannelFactory<TChannel> 类具有多个属性和方法，如下表所示。

| CHANNELFACTORY 成员 | 描述 |
|---|---|
| Credentials | Credentials 是一个只读属性，用于访问分配给通道的 ClientCredentials 对象，以便与服务进行身份验证。凭据可以与终结点一起设置。 |
| Endpoint | Endpoint 是一个只读属性，用于访问与通道关联的 ServiceEndpoint。终结点可以在构造函数中分配。 |
| State | State 属性的类型为 CommunicationState，用于返回通道的当前状态。CommunicationState 是一个枚举，其值为 Created、Opening、Opened、Closing、Closed 和 Faulted。 |
| Open() | Open 方法用于打开通道。 |
| Close() | Close 方法关闭通道。 |
| Opening | 可以分配事件处理程序以获取通道状态更改的通知。在通道打开前和打开后、关闭前和关闭后以及发生故障时都会触发事件。 |
| Opened | |
| Closing | |
| Closed | |
| Faulted | |

## 双工通信

下一个示例应用程序展示了如何在客户端和服务之间进行双工通信。客户端启动到服务的连接。客户端连接到服务后，服务可以回调到客户端。之前也通过 WebSocket 或协议展示过双工通信。不使用 WebSocket 协议（仅支持 Windows 8 和 Windows Server 2012），双工通信也可以使用 WsHttpBinding 和 NetTcpBinding 进行，如这里所示。

## 双工通信的契约

对于双工通信，必须指定在客户端中实现的契约。此处客户端的契约由接口 IMyMessageCallback 定义。客户端实现的方法是 OnCallback。该操作应用了 IsOneWay=true 的操作契约设置。这样，服务不会等待直到在客户端上成功调用该方法。默认情况下，服务实例只能由一个线程调用。（请参见服务行为的 ConcurrencyMode 属性，默认设置为 ConcurrencyMode.Single。）

如果服务实现现在向客户端执行回调并等待来自客户端的答复，那么获取客户端答复的线程必须等待直到获得对服务对象的锁。由于服务对象已被对客户端的请求锁定，因此会发生死锁。WCF 检测到死锁并抛出异常。为避免这种情况，可以将 ConcurrencyMode 属性更改为 Multiple 或 Reentrant。使用 Multiple 设置时，多个线程可以并发访问实例。在此情况下，必须自行实现锁定。使用 Reentrant 设置时，服务实例保持单线程，但允许来自回调请求的答复重新进入上下文。与更改并发模式不同，可以在操作契约中指定 IsOneWay 属性。这样，调用者不会等待答复。当然，此设置仅在不期望返回值时才可行。

服务的契约由接口 IMyMessage 定义。回调契约通过服务契约定义的 CallbackContract 属性映射到服务契约（代码文件 DuplexCommunication/MessageService/IMyMessage.cs）。

```
public interface IMyMessageCallback
{
    [OperationContract(IsOneWay=true)]
    void OnCallback(string message);
}
```

```
[ServiceContract(CallbackContract=typeof(IMyMessageCallback))]
public interface IMyMessage
{
    [OperationContract]
    void MessageToServer(string message);
}
```

## 双工通信的服务

类 MessageService 实现服务契约 IMyMessage。服务将来自客户端的消息写入控制台。要访问回调契约，可以使用 OperationContext 类。OperationContext.Current 返回与客户端当前请求关联的 OperationContext。通过 OperationContext，可以访问会话信息、消息标头和属性，并且在双工通信的情况下，可以访问回调通道。泛型方法 GetCallbackChannel 返回到客户端实例的通道。然后可以通过调用由回调接口 IMyMessageCallback 定义的 ICallback 上的方法，使用此通道向客户端发送消息。为演示服务也可以独立于方法完成使用回调通道，将创建一个接收回调通道的新线程。新线程使用回调通道向客户端发送消息（代码文件 Duplex Communication/MessageService/MessageService.cs）：

```
public class MessageService : IMyMessage
{
    public void MessageToServer(string message)
    {
        Console.WriteLine("message from the client: {0}", message);
        IMyMessageCallback callback =
            OperationContext.Current.
            GetCallbackChannel<IMyMessageCallback>();
        callback.OnCallback("message from the server");
        Task.Factory.StartNew(new Action<object>(ThreadCallback), callback);
    }
}
```

```
private async void ThreadCallback(object callback)
{
    IMyMessageCallback messageCallback = callback as IMyMessageCallback;
    for (int i = 0; i < 10; i++)
    {
        messageCallback.OnCallback("message " + i.ToString());
        await Task.Delay(1000);
    }
}
```

托管服务与之前的示例相同，因此此处不显示。但是，对于双工通信，必须配置支持双工通道的绑定。支持双工通道的绑定之一是 wsDualHttpBinding，它在应用程序的配置文件中配置：

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<system.serviceModel>
<service>
```

