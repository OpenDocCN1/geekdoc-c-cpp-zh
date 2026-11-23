

通道类必须实现 IChannel 接口。IChannel 接口具有以下两个属性：

- ChannelName 是只读属性，用于返回通道的名称。通道名称取决于类型；例如，HTTP 通道名为 HTTP。

- ChannelPriority 是只读属性。客户端和服务器之间的通信可以使用多个通道。优先级定义了通道的顺序。在客户端上，优先级较高的通道会被首先选中以连接到服务器。优先级值越大，优先级越高。默认值为 1，但允许使用负值来创建较低优先级。

根据通道是客户端通道还是服务器通道，会实现其他接口。通道的服务器版本实现 IChannelReceiver 接口；客户端版本实现 IChannelSender 接口。

HttpClientChannel、TcpClientChannel 和 IPCChannel 类可同时用于客户端和服务器。它们实现 IChannelSender 和 IChannelReceiver。这些接口都派生自 IChannel。

客户端的 IChannelSender 除了 IChannel 之外，还具有一个名为 CreateMessageSink() 的单一方法，该方法返回实现 IMessageSink 的对象。IMessageSink 接口可用于将同步消息和异步消息放入通道。使用服务器端的 IChannelReceiver 接口，可以通过 StartListening() 将通道置于监听模式，并通过 StopListening() 再次停止。ChannelData 属性可用于访问接收到的数据。

可以使用通道类的属性获取通道配置的相关信息。对于两种通道，都提供了 ChannelName、ChannelPriority 和 ChannelData 属性。ChannelData 属性可用于获取存储在 ChannelDataStore 类中的 URI 相关信息。HttpServerChannel 还具有一个 Scheme 属性。以下代码显示了文件中显示此信息的辅助方法 ShowChannelProperties()：

```
static void ShowChannelProperties(IChannelReceiver channel)
{
    Console.WriteLine("Name: {0}", channel.ChannelName);
    Console.WriteLine("Priority: {0}", channel.ChannelPriority);
    if (channel is HttpServerChannel)
    {
        HttpServerChannel httpChannel = channel as HttpServerChannel;
        Console.WriteLine("Scheme: {0}", httpChannel.ChannelScheme);
    }
    if (channel is TcpServerChannel)
    {
        TcpServerChannel tcpChannel = channel as TcpServerChannel;
        Console.WriteLine("Is secured: {0}", tcpChannel.IsSecured);
    }
    ChannelDataStore data = (ChannelDataStore)channel.ChannelData;
    if (data is null)
    {
        foreach (string uri in data.ChannelUris)
        {
            Console.WriteLine("URI: {0}", uri);
        }
    }
    Console.WriteLine();
}
```

## 设置通道属性

可以使用构造函数 HttpServerChannel(IDictionary, IServerChannelSinkProvider) 在列表中设置通道的所有属性。泛型 Dictionary 类实现 IDictionary，因此可以借助此类设置 Name、Priority 和 Port 属性。要使用 Dictionary 类，必须导入 System.Collections.Generic 命名空间。

使用 HttpServerChannel 类的构造函数时，除了 IDictionary 参数外，还可以传递实现 IServerChannelSinkProvider 接口的对象。在示例中，binaryServerFormatterSinkProvider 被设置为替代 SoapServerFormatterSinkProvider（后者是 TcpServerChannel 的默认值）。BinaryServerFormatterSinkProvider 类的默认实现将 BinaryServerFormatterSink 类与通道关联，该类使用 BinaryFormatter 对象转换要传输的数据：

```
var properties = new Dictionary<string, string>();
properties["name"] = "HTTP Channel with a Binary Formatter";
properties["priority"] = "15";
properties["typeFilterLevel"] = "Full";
var sinkProvider = new BinaryServerFormatterSinkProvider();
var httpChannel = new HttpServerChannel(properties, sinkProvider);
```

根据通道类型，可以指定不同的属性。TCP 和 HTTP 通道都支持示例中使用的 name 和 priority 通道属性。这些通道还支持其他属性，例如 bindTo（用于指定绑定的 IP 地址，当计算机配置了多个 IP 地址时可使用）。rejectRemoteRequests 由 TCP 服务器通道支持，以仅允许来自本地计算机的客户端连接。

## 通道的可插拔性

可以创建自定义通道，使用 HTTP、TCP 或 IPC 以外的传输协议发送消息，也可以扩展现有通道以提供更多功能：

- 发送部分必须实现 IChannelSender 接口。最重要的部分是 CreateMessageSink() 方法，客户端通过该方法发送 URL，并在此处实例化到服务器的连接。必须创建一个消息接收器，随后由代理使用它将消息发送到通道。

- 接收部分必须实现 IChannelReceiver 接口。必须在 ChannelData get 属性中启动监听。然后可以在单独的线程中等待以接收来自客户端的数据。在取消封送消息后，可以使用 ChannelServices.SyncDispatchMessage() 将消息分派到对象。

## 格式化程序

.NET Framework 提供两个格式化程序类：

- System.Runtime.Serialization.Formatters.Binary.BinaryFormatter

- System.Runtime.Serialization.Formatters.Soap.SoapFormatter

格式化程序通过格式化接收器对象和格式化接收器提供程序与通道关联。这两个格式化程序类都实现 System.Runtime.Remoting.Messaging.IRemotingFormatter 接口，该接口定义了 Serialize() 和 deserialize() 方法，用于将数据传输到通道和从通道传输数据。

格式化程序也是可插拔的。在编写自定义格式化程序类时，必须将其实例与要使用的通道关联。这是通过使用格式化接收器和格式化接收器提供程序来完成的。例如，格式化接收器提供程序 SoapServerFormatterSinkProvider 可以在创建通道时作为参数传递，如前面所示。格式化接收器提供程序为服务器实现 IServerChannelSinkProvider 接口，为客户端实现 IClientChannelSinkProvider 接口。这两个接口都定义了 CreateSink() 方法，其中必须返回一个格式化接收器。SoapServerFormatterSinkProvider 返回 SoapServerFormatterSink 类的实例。

## ChannelServices 和 RemotingConfiguration

ChannelServices 实用程序类用于将通道注册到 .NET Remoting 运行时。使用此类，还可以访问所有已注册的通道。如果使用配置文件来配置通道，这非常有用，因为在此处通道是隐式创建的，如您稍后所见。

通道使用静态方法 ChannelServices.RegisterChannel() 进行注册。此方法的第一个参数需要通道。将第二个参数设置为 true 可验证通道是否提供安全支持。httpChannel 类不支持安全，因此对此通道的检查设置为 false。

以下是注册 HTTP、TCP 和 IPC 通道的服务器代码：

```
var tcpChannel = new TcpChannel(8086);
var httpChannel = new HttpChannel(8085);
var ipcChannel = new IpcChannel("myIPCPort");
ChannelServices.RegisterChannel(tcpChannel, true);
ChannelServices.RegisterChannel(httpChannel, false);
ChannelServices.RegisterChannel(ipcChannel, true);
```

现在可以使用 ChannelServices 实用程序类来分派同步和异步消息，并注销特定通道。RegisteredChannels 属性返回一个 IChannel 数组，包含您注册的所有通道。还可以使用 GetChannel() 方法按名称获取特定通道。借助 ChannelServices，您可以编写自定义管理实用程序来管理通道。以下是一个小示例，展示如何停止服务器通道监听传入请求：

```
HttpServerChannel channel =
(HttpServerChannel)ChannelServices.GetChannel("http");
channel.StopListening(null);
```

RemotingConfiguration 类是另一个 .NET Remoting 实用程序类。在服务器端，它用于为服务器激活对象注册远程类型，并将远程对象封送到封送对象引用类 ObjRef。ObjRef 是通过网络发送的对象的可序列化表示。在客户端，RemotingServices 用于取消封送远程对象，以便从对象引用创建代理。

## 众所周知对象的服务器

以下是将众所周知的远程对象类型注册到 RemotingServices 的服务器端代码：

```
RemotingConfiguration.RegisterWellKnownServiceType(
typeof(Hello), // Type
"Hi", // URI
WellKnownObjectMode.SingleCall); // Mode
```

RegisterWellKnownServiceType() 的第一个参数 typeof(Hello) 指定远程对象的类型。第二个参数 "Hi" 是远程对象的统一资源标识符，客户端使用它来访问远程对象。最后一个参数是远程对象的模式。模式可以是 WellKnownObjectMode 枚举的值：SingleCall 或 Singleton。

