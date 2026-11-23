

使用 IDictionary 接口，您可以直接访问方法名称、URI、参数等。真实代理将 ReturnMessage 返回给透明代理。

![](img/70ec1e507fa16a933b9a183760a019c9_1745_0.png)

## 图 54-4

## 消息接收器

Activator.GetObject() 方法调用 RemotingServices.Connect() 来连接到已知对象。在 Connect() 方法中，会发生 Unmarshal() 操作，在此过程中不仅会创建代理，还会创建 envoy 接收器。代理使用一条 envoy 接收器链将消息传递给通道。所有接收器都是拦截器，可以修改消息并执行一些额外操作，例如创建锁、写入事件、执行安全检查等。

所有消息接收器都实现 IMessageSink 接口。该接口定义了一个属性和两个方法：

- 属性 NextSink 用于接收器获取下一个接收器并传递消息。
- 对于同步消息，SyncProcessMessage() 由前一个接收器或 remoting 基础结构调用。它具有一个 IMessage 参数，用于发送消息和返回消息。
- 对于异步消息，AsyncProcessMessage() 由链中的前一个接收器或 remoting 基础结构调用。AsyncProcessMessage() 有两个参数：一条消息和一个接收回复的消息接收器。

以下部分将介绍可用的三种不同消息接收器。

## Envoy 接收器

可以使用 IEnvoyInfo 接口获取 envoy 接收器链。封送对象引用 ObjRef 具有 EnvoyInfo 属性，该属性返回 IEnvoyInfo 接口。envoy 列表是从服务器上下文创建的，因此服务器可以将功能注入到客户端。Envoys 可以收集关于客户端的标识信息并将该信息传递给服务器。

## 服务器上下文接收器

当消息在通道的服务器端接收时，它会被传递给服务器上下文接收器。最后一个服务器上下文接收器将消息路由到对象接收器链。

## 对象接收器

对象接收器与特定对象相关联。如果对象类定义了特定的上下文属性，则会为该对象创建上下文接收器。

## 在远程方法中传递对象

远程方法调用的参数类型不仅限于基本数据类型，还可以是您自己定义的类。对于 remoting，必须区分三种类型的类：

- 按值封送类 — 这些类通过通道进行序列化。应封送的类必须标记有 Serializable 特性。这些类的对象没有远程标识，因为完整对象是通过通道封送的，序列化到客户端的对象与服务器对象独立（反之亦然）。按值封送类也称为非绑定类，因为它们不依赖于应用程序域的数据。序列化在第 29 章“操作文件和注册表”中详细讨论。

- 按引用封送类 — 这些类具有远程标识。对象不会通过网络传递，而是返回一个代理。按引用封送的类必须继承自 MarshalByRefObject。MarshalByRefObject 被称为应用程序域绑定对象。MarshalByRefObject 的一个专用版本是 ContextBoundObject：抽象类 ContextBoundObject 派生自 MarshalByRefObject。如果类派生自 ContextBoundObject，即使在同一应用程序域中，当跨越上下文边界时也需要代理。此类对象称为上下文绑定对象，且仅在创建上下文中有效。

- 非可序列化类 — 这些类不可序列化且不继承自 MarshalByRefObject。此类类型的类不能用作远程对象公共方法的参数。这些类绑定到创建它们的应用程序域。如果类具有一个仅在应用程序域中有效的数据成员（例如 Win32 文件句柄），则应使用非可序列化类。

要查看封送的实际效果，请修改远程对象以向客户端发送一个对象：类 MySerialized 将按值封送发送。在方法中将消息写入控制台，以便您可以验证调用是在客户端还是服务器上进行的。此外，Hello 类被扩展以返回一个 MySerialized 实例：

```csharp
using System;

namespace Wrox.ProCSharp.Remoting
{
    [Serializable]
    public class MySerialized
    {
        public MySerialized(int val)
        {
            a = val;
        }
        public void Foo()
        {
            Console.WriteLine("MySerialized.Foo called");
        }
        public int A
        {
            get
            {
                Console.WriteLine("MySerialized.A called");
                return a;
            }
            set
            {
                a = value;
            }
        }
        protected int a;
    }
    public class Hello : MarshalByRefObject
    {
        public Hello()
        {
            Console.WriteLine("Constructor called");
        }
        public string Greeting(string name)
        {
            Console.WriteLine("Greeting called");
            return "Hello, " + name;
        }
        public MySerialized GetMySerialized()
        {
            return new MySerialized(4711);
        }
    }
}
```

代码片段 PassingObjects/RemoteHello/Hello.cs

客户端应用程序也需要进行更改，以查看使用按值封送和按引用封送对象时的效果。调用方法 GetMySerialized() 和 GetMyRemote() 以检索新对象。还要使用方法 RemotingServices.IsTransparentProxy() 来检查返回的对象是否为代理：

```csharp
ChannelServices.RegisterChannel(new TcpClientChannel(), false);
obj = (Hello)Activator.GetObject(typeof(Hello),
    "tcp://localhost:8086/Hello");
if (obj == null)
{
    Console.WriteLine("could not locate server");
    return;
}
MySerialized ser = obj.GetMySerialized();
if (RemotingServices.IsTransparentProxy(ser))
{
    Console.WriteLine("ser is not a transparent proxy");
}
ser.Foo();
```

代码片段 PassingObjects/HelloClient/Program.cs

在客户端控制台窗口中，您可以看到 ser 对象是在客户端上调用的。该对象不是透明代理，因为它已序列化到客户端：

```
Press return after the server is started
ser is not a transparent proxy
MySerialized.Foo called
```

## 安全与序列化对象

.NET Remoting 与 ASP.NET Web 服务之间的一个重要区别在于对象的封送方式。使用 ASP.NET Web 服务时，仅传输公共字段和属性。.NET Remoting 使用不同的序列化机制来序列化所有数据，包括所有私有数据。恶意客户端可能利用序列化和反序列化阶段来损害应用程序。

为了解决此问题，在跨越 .NET Remoting 边界传递对象时定义了两种自动反序列化级别：低级和全级。

默认情况下，使用低级反序列化。使用低级反序列化时，无法传递 ObjRef 对象和实现 ISponsor 接口的对象。要实现此功能，可以将反序列化级别更改为全级。可以通过编程方式创建格式化程序接收器提供程序，并分配属性 TypeFilterLevel 来实现。对于二进制格式化程序，提供程序类是 BinaryServerFormatterSinkProvider，而对于 SOAP 格式化程序，提供程序类是 SoapServerFormatterSinkProvider。

以下代码展示了如何创建具有全序列化支持的 TCP 通道：

```csharp
var serverProvider = new BinaryServerFormatterSinkProvider();
serverProvider.TypeFilterLevel = TypeFilterLevel.Full;

var clientProvider = new BinaryClientFormatterSinkProvider();

var properties = new Dictionary<string, string>();
properties["port"] = 6789;

var channel = new TcpChannel(properties, clientProvider, serverProvider);
```

首先，创建一个 BinaryServerFormatterSinkProvider，其中属性 TypeFilterLevel 设置为 TypeFilterLevel.Full。枚举 TypeFilterLevel 定义在命名空间 System.Runtime.Serialization.Formatters 中，因此您需要声明此命名空间。对于通道的客户端，将创建一个 BinaryClientFormatterSinkProvider。客户端和服务器端的格式化程序接收器提供程序实例都将传递给 TcpChannel 的构造函数，以及定义通道属性的 IDictionary 属性。

## 方向性特性

远程对象永远不会通过网络传输，而值类型和可序列化类会被传输。有时数据应仅单向发送。在通过网络传输数据时，这一点尤其重要。例如，如果要将集合中的数据发送到服务器以供服务器对该数据进行某些计算并向客户端返回一个简单值，那么将集合发回客户端将效率低下。在 COM 中，如果数据应发送到服务器、客户端或双向，可以将方向性特性 [in]、[out] 和 [in, out] 声明为参数。

C# 作为语言的一部分具有类似的特性：ref 和 out 方法参数。ref 和 out 方法参数可用于值类型和可序列化的引用类型。使用 ref 参数，参数会双向封送；使用 out 参数，数据从服务器发送到客户端。如果没有参数，数据会发送到服务器。

> 您可以在第 3 章“对象和类型”中阅读有关 out 和 ref 关键字的更多信息。

