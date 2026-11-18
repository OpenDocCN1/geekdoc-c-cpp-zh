

option 关键字表示我们正在处理一个自定义可配置选项。在这种情况下，我们有 `csharp_namespace` 选项。此选项仅适用于 C# 应用程序，并将覆盖自动生成的代码文件的命名空间。

下一条语句如下：

```
package greet;
```

这是 gRPC 包名。它类似于 C# 命名空间。如果我们没有前面提到的 `csharp_namespace` 选项，C# 命名空间将是此包名的 Pascal 格式版本。

接下来，我们有以下服务定义：

```
service Greeter {
  rpc SayHello(HelloRequest) returns (HelloReply);
}
```

这是 gRPC 服务的签名。在我们的示例中，该服务称为 **Greeter**。它有一个名为 **SayHello** 的 RPC。此 RPC 接受 `HelloRequest` 消息作为其请求，并将 `HelloReply` 作为其响应。每个 RPC 定义都必须同时具有请求和响应类型。但是，允许这些类型中的任何一个没有字段。

`HelloRequest` 消息的定义如下：

```
message HelloRequest {
  string name = 1;
}
```

这里，我们有一个类型为 string 的单个字段。旁边的数字 1 是其序列号。消息定义中的每个字段都必须关联一个序列号。并且每个序列号必须是唯一的。

我们的 `HelloReply` 消息的定义如下：

```
message HelloReply {
  string message = 1;
}
```

当我们将此 Protobuf 定义转换为代码时，每个消息和服务都将由一个类表示。表示服务的类将是抽象的，因为我们希望通过重写其方法来应用自定义逻辑。服务中的每个 RPC 定义都将由一个方法表示。我们可以通过打开位于 **Services** 文件夹中的 **GreeterService** 类来查看它是如何转换为 C# 代码的。由于我们正在重写一个从 proto 文件自动生成的类，该类的签名将如下所示：

public class GreeterService : Greeter.GreeterBase

以下是 **SayHello** RPC 的实现。附加的 **ServerCallContext** 参数用于存储会话特定的元数据：

public override Task<HelloReply> SayHello(
    HelloRequest request, ServerCallContext context)

要在我们的 ASP.NET Core 应用程序中启用 gRPC 功能，我们需要安装以下 NuGet 包：

Grpc.AspNetCore

另外，我们的 **CSProj** 文件必须包含一个指向我们要使用的每个 proto 文件的 **Protobuf** XML。我们在 **GrpcServiceApp** 文件中定义如下：

<ItemGroup>
<Protobuf Include="Protos\\greet.proto" GrpcServices="Server" />
</ItemGroup>

请注意，**GrpcServices** 参数设置为 **Server**。这将限制代码生成器仅为指定的 proto 文件生成与服务器相关的 gRPC 组件。我们也可以将此属性的值设置为 **Client**。如果根本不设置它，代码生成器将生成客户端和服务器组件。

在我们开始在应用程序中使用 gRPC 之前，还有几件事需要做。如果我们打开 **Program.cs** 文件，可以找到以下行：

builder.Services.AddGrpc();

此语句将把所有必需的 gRPC 依赖项添加到我们的应用程序中。然后我们还需要注册打算使用的每个 gRPC 服务实现。这是通过在 app 变量上调用 **MapGrpcService** 方法来完成的，并将服务实现指定为其类型。我们的代码中有以下示例：

app.MapGrpcService<GreeterService>();

这结束了基本 gRPC 服务设置的概述。接下来，我们将查看 gRPC 支持的调用类型和数据类型。

## gRPC 调用类型和数据类型

到目前为止，我们只查看过一种 RPC 类型，即一元调用。这种调用类型接受单个请求并返回单个响应。但是，gRPC 还支持以下调用类型：

- 服务器流式传输
- 客户端流式传输
- 双向流式传输

为了演示所有这些，我们将按照以下方式修改 **greet.proto** 文件中 **Greeter** 服务的定义：

```
service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
  rpc RequestManyReplies (HelloRequest) returns (stream HelloReply);
  rpc SendManyRequests (stream HelloRequest) returns (HelloReply);
  rpc InitiateBidirectionalStreaming (stream HelloRequest) returns
(stream HelloReply);
}
```

因此，要定义任何流式调用，您只需将 stream 关键字放在输入类型、输出类型或两者之前即可。在此示例中，**RequestManyReplies** RPC 是服务器流式调用，**SendManyRequests** RPC 是客户端流式调用，而 **InitiateBidirectionalStreaming** RPC 是双向流式调用。

我们还将查看一些内置数据类型。为此，我们将修改 **HelloReply** 消息的定义，使其变为以下内容：

```
message HelloReply {
  string message = 1;
  int32 message_id = 2;
  bytes content_in_bytes = 3;
  float message_size_in_kilobytes = 4;
  bool reply_processed = 5;
}
```

我们稍后将更详细地查看内置 Protobuf 数据类型。但是在此示例中，我们有以下内容：

- **int32**，它是一个 32 位整数，将转换为 C# 中的标准 int 类型
- bytes，它类似于字节数组，并在 C# 中由 Google.Protobuf 命名空间中的 ByteString 数据类型表示
- float，它是 C# 中 float 类型的直接等效项
- bool，它是 C# 中 bool 类型的直接等效项

现在，我们将对 GreeterService 类进行一些修改，以查看这些数据类型的工作方式。我们需要做的第一件事是向其中添加以下 using 语句：

```
using Google.Protobuf;
```

然后，我们将添加以下私有方法，所有 RPC 实现都将使用它来生成响应：

```
private HelloReply GenerateReplyMessage(HelloRequest request)
{
    var message = "Hello " + request.Name;

    return new HelloReply
    {
        Message = message,
        MessageId = 1,
        ContentInBytes = ByteString
        .CopyFrom(Encoding.ASCII.GetBytes(message)),
        MessageSizeInKilobytes = (float)ByteString.CopyFrom(Encoding.
        ASCII.GetBytes(message)).Length / 1024,
        ReplyProcessed = false
    };
};
```

如我们所见，有一些数据类型可以直接应用。还有 ByteString 类型，我们可以通过调用 CopyFrom 方法从标准字节字符串填充它。然后我们的原始 SayHello 方法将变成这样：

```
public override Task<HelloReply> SayHello(HelloRequest request,
ServerCallContext context)
{
    return Task.FromResult(GenerateReplyMessage(request));
}
```

服务器流式 RequestManyReplies 方法的实现将是这样：

```
public override async Task RequestManyReplies(
    HelloRequest request,
    IServerStreamWriter<HelloReply> responseStream,
    ServerCallContext context)
{
    var i = 3;

    while (i > 0)
    {
        await responseStream.WriteAsync(GenerateReplyMessage(request));
        i--;
    }
}
```

在这里，我们将三条消息放入响应流中。该方法没有返回类型，因为在我们从方法返回之前流会被填充。客户端将能够在流被填充时从中读取数据。

我们将为 SendManyRequests 方法添加以下实现：

```
public override async Task<HelloReply> SendManyRequests(
    IAsyncStreamReader<HelloRequest> requestStream,
    ServerCallContext context)
{
    var reply = new HelloReply();

    await foreach (var request in requestStream.ReadAllAsync())
    {
        reply = GenerateReplyMessage(request);
    }

    return reply;
}
```

在此方法中，我们从客户端流中读取。我们将继续这样做，直到客户端关闭其流。

最后，双向流式方法将如下所示：

```
public override async Task InitiateBidirectionalStreaming(
    IAsyncStreamReader<HelloRequest> requestStream,

