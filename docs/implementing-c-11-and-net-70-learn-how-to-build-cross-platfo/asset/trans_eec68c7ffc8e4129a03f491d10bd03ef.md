

你也可以在 Protobuf 中拥有类似字典的功能。这由我们即将介绍的 map 关键字启用。

## 类似字典的 Protobuf 功能

在 Protobuf 中，map 关键字允许我们拥有类似字典的功能。应用后，该字段成为键值对的存储，其中每个键必须是唯一的。以下是该关键字的示例。在此示例中，我们将 32 位整数作为键，字符串作为值：

```
map<int32, string> map_example = 1;
```

接下来，我们将介绍没有 C# 等效项的 oneof 关键字。

## 在 Protobuf 中使用 oneof 关键字

在 Protobuf 消息中使用 oneof 关键字时，我们可以拥有一个字段集合，其中一次只能填充一个字段。当我们为其中任何字段设置值时，之前设置的任何字段都会自动取消设置。

我们在 GrpcServiceApp 项目的 google/api 文件夹中的 http.proto 文件里有一个 oneof 关键字的示例。我们在 HttpRule 消息定义中有以下代码块：

```
oneof pattern {
  string get = 2;
  string put = 3;
  string post = 4;
  string delete = 5;
  string patch = 6;
  CustomHttpPattern custom = 8;
}
```

这结束了对 Protobuf 支持的内置数据类型和关键字的概述。好消息是，我们并不局限于这些类型。我们可以创建自己的自定义消息类型，并添加所需的任何功能。幸运的是，其中一些类型已经由核心 Google 库提供给我们。它们被称为所谓的 well-known 类型。

## Well-known 数据类型

为了演示 well-known 类型的工作原理，我们将向 GrpcServiceApp 项目的 Protos 文件夹添加一个 nullable_greet.proto 文件。然后我们将用以下内容填充此文件：

```
syntax = "proto3";

option csharp_namespace = "GrpcServiceApp";

import "google/protobuf/wrappers.proto";

package greet;

service NullableGreeter {
  rpc SayHello (NullableHelloRequest) returns (NullableHelloReply);
  rpc RequestManyReplies (NullableHelloRequest) returns (stream NullableHelloReply);
  rpc SendManyRequests (stream NullableHelloRequest) returns (NullableHelloReply);
  rpc InitiateBidirectionalStreaming (stream NullableHelloRequest) returns (stream NullableHelloReply);
}

message NullableHelloRequest {
  google.protobuf.StringValue name = 1;
}

message NullableHelloReply {
  google.protobuf.StringValue message = 1;
  google.protobuf.Int32Value message_id = 2;
  google.protobuf.BytesValue content_in_bytes = 3;
  google.protobuf.FloatValue message_size_in_kilobytes = 4;
  google.protobuf.BoolValue reply_processed = 5;
}
```

此文件与我们之前使用的 **greet.proto** 等效。但这次，所有字段都是可空的。这是因为我们导入了 **google/protobuf/wrappers.proto** 包，该包包含所有可空类型，例如 **StringValue**、**Int32Value** 等等。但这并不是我们可以导入的唯一内置包，well-known 类型也不局限于可空类型。表 9.2 列出了主要的 well-known 类型：

| 数据类型 | 包名称 | 描述 |
|---|---|---|
| Any | google/protobuf/any.proto | 可以存储任何数据类型的类型。等效于 C# 中的 dynamic。 |
| BoolValue | google/protobuf/wrappers.proto | 可空 bool |
| StringValue | google/protobuf/wrappers.proto | 可空 string |
| BytesValue | google/protobuf/wrappers.proto | 可空 bytes |
| FloatValue | google/protobuf/wrappers.proto | 可空 float |
| DoubleValue | google/protobuf/wrappers.proto | 可空 double |
| Int32Value | google/protobuf/wrappers.proto | 可空 int32 |
| Int64Value | google/protobuf/wrappers.proto | 可空 int64 |
| UInt32Value | google/protobuf/wrappers.proto | 可空 uint32 |
| UInt64Value | google/protobuf/wrappers.proto | 可空 uint64 |
| Duration | google/protobuf/duration.proto | 等效于 C# 中的 TimeSpan |
| Timestamp | google/protobuf/timestamp.proto | 等效于 C# 中的 DateTime |
| Empty | google/protobuf/empty.proto | 用于空请求和响应的填充 |

还可以从 Google 库导入一些其他数据类型。但这些是主要的类型，对于许多 Google 用例来说已经足够。

现在，我们已经结束了对 ASP.NET Core 上 gRPC 的概述。让我们总结一下所学内容。

## 结论

在本章中，我们介绍了 gRPC 及其 .NET 实现。现在我们应该熟悉如何使用带有所有预安装依赖项的 gRPC 服务项目模板，以及如何在现有 ASP.NET Core 应用程序中添加 gRPC 依赖项。我们已经介绍了客户端和服务器上的设置。

我们看到 gRPC 实现起来有多简单，以及在客户端和服务器之间编写调用几乎就像在单个应用程序中调用方法一样容易。虽然 gRPC 在内部使用了一些高级的 HTTP/2 和 HTTP/3 功能，但作为 gRPC 库的消费者，我们永远看不到这些。所有内容都已被抽象化。这大大简化了编写代码的过程。

我们还学习了 Protobuf，它是 gRPC 使用的主要消息序列化协议。我们学习了它的语法、基本结构和数据类型。我们还学习了如何通过引用外部包来扩展它。例如，这就是我们如何将所谓的 well-known 类型添加到消息定义中的方式。

在即将到来的章节中，我们将介绍 ML.NET，这是一个用于构建机器学习模型的基于 .NET 的框架。

## 要点总结

- gRPC 是一种强类型通信框架，专门设计用于利用 HTTP/2 协议的最新功能。
- gRPC 使用 Protobuf 作为其主要消息序列化协议
- gRPC 中有四种调用类型：一元调用、客户端流式调用、服务器流式调用和双向流式调用
- 一元调用期望一个请求并返回一个响应
- 客户端流式调用期望来自服务器的消息流并返回一个响应
- 服务器流式调用期望一个请求并返回消息流
- 双向流式调用在客户端到服务器和服务器到客户端之间都使用流
- Protobuf 中的默认数据类型不可空
- gRPC 中的每个 RPC 都需要同时具有请求消息类型和响应消息类型，尽管其中任何一个都可以放在流中

## 选择题

1. Protobuf 中的 fixed 32 数据类型是什么？
   a. 可以存储负值的固定大小 32 位整数
   b. 只能存储负值的固定大小 32 位整数
   c. 固定大小 32 位浮点数
   d. 只能存储正数的固定大小 32 位整数

2. gRPC 中的 unary 调用是什么？
   a. 接受单个请求消息并返回单个响应消息的调用
   b. 接受单个请求消息并可以返回单个响应消息或流的调用
   c. 接受单个请求消息或请求流但始终返回单个响应的调用
   d. 可以双向流式传输的调用

3. 以下哪项是 well-known 类型的示例？
   a. Int32
   b. double
   c. StringValue
   d. 以上全部

4. 要启用 gRPC 客户端功能，需要安装哪些 NuGet 包？
   a. Grpc.Net.Client
   b. Google.Protobuf
   c. Grpc.Tools
   d. 以上全部

## 答案

1. d
2. a
3. c
4. d

## 关键术语

- **gRPC**: 由 Google 最初开发的一种通信框架，旨在实现服务之间的高效通信。
- **Protobuf**: gRPC 使用的主要消息序列化协议。
- **gRPC service**: 一种 Protobuf 结构，提供客户端可以调用和服务器可以实现的端点签名。
- **gRPC message**: 一种 Protobuf 结构，用于存储在服务器和客户端之间交换的数据。

