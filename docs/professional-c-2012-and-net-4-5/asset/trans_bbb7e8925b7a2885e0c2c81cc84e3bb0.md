

peerNameRegistration = new PeerNameRegistration(peerName, int.Parse(port));
peerNameRegistration.Cloud = Cloud.AllLinkLocal;
// Start registration
peerNameRegistration.Start();

当单击“刷新”按钮时，RefreshButton_Click 事件处理程序使用 PeerNameResolver.ResolveAsync 异步获取对等方：

```
private async void RefreshButton_Click(object sender, RoutedEventArgs e)
{
    // Create resolver and add event handlers
    var resolver = new PeerNameResolver();
    resolver.ProgressChanged +=
        resolver_ResolveProgressChanged;
    resolver.ResolveProgressChanged +=
        resolver_ResolveProgressChanged;
    resolver.ResolveCompleted +=
        new EventHandler<ResolveCompletedEventArgs>(
        resolver_ResolveCompleted);
    // Prepare for new peers
    peerList.Clear();
    RefreshButton.IsEnabled = false;
    // Resolve unsecured peers asynchronously
    resolver.ResolveAsync(new PeerName("0.P2P Sample"), 1);
}
```

接收到对等方信息时，会触发 ResolveProgressChanged 和 ResolveCompleted 事件，其中接收对等方信息。如果对等方尚未活动，则定义超时以取消解析过程并触发 ResolveCompleted。超时通过 Task.Delay 方法处理，超时后，使用传递给 ResolveAsync 方法的相同用户状态值调用 ResolveAsyncCancel。使用用户状态值，将相同的解析任务映射为取消。

```
await Task.Delay(5000);
resolver.ResolveAsyncCancel(1);
```

其余代码负责显示并与对等方通信，你可以随时探索。

通过 P2P 云公开 WCF 终结点是在企业内部定位服务的绝佳方式，也是对等方之间通信的绝佳方式，如本示例所示。

## 摘要

本章演示了如何使用 P2P 类在应用程序中实现对等点对点功能。

你已了解 P2P 实现的解决方案类型、这些解决方案的结构，以及如何将 System.Net.PeerToPeer 命名空间中的类型与 PNRP 配合使用。你还了解了将 WCF 服务作为 P2P 终结点公开的极其有用的技术。

在下一章中，你将了解消息队列，包括使用 System.Messaging 命名空间中的类和 WCF。

## 消息队列

## 本章内容

- 消息队列体系结构
- 使用消息队列管理工具
- 以编程方式创建消息队列
- 发送和接收消息
- 订单示例应用程序
- 将消息队列与 WCF 配合使用

## 本章 WROX.COM 代码下载

你可以在“下载代码”选项卡上找到本章的 wrox.com 代码下载 http://www.wrox.com/remtitle.cgi?isbn=1118134425。

- 使用队列
  - 创建消息队列
  - 查找队列
  - 打开队列
  - 发送消息
  - 接收消息
- 订单示例
  - 发送方
  - 接收方
- WCF 订单示例
  - 发送方
  - 接收方

## 概述

System.Messaging 是一个命名空间，包含用于读取和写入 Windows 操作系统消息队列设施中消息的类。你可以在客户端和服务器不需要同时运行的断开连接场景中使用消息传递。

本章介绍了消息队列的体系结构和使用场景，然后深入探讨 System.Messaging 命名空间中的类，以创建队列并发送和接收消息。你将了解如何使用确认队列和响应队列从服务器获取答复，以及如何将消息队列与 WCF 消息队列绑定配合使用。

在深入探讨消息队列编程之前，本节讨论了消息传递的基本概念，并将其与同步编程和异步编程进行比较。在同步编程中，调用方法时，调用方必须等待方法完成。在异步编程中，调用线程启动并发运行的方法。异步编程可以使用委托、已经支持异步方法的类库（例如，Web 服务代理、System.Net 和 System.IO 类），或使用自定义线程和任务（参见第 21 章“任务、线程和同步”）。在同步编程和异步编程中，客户端和服务器都必须同时运行。

虽然消息队列是异步运行的，因为客户端（发送方）不等待服务器（接收方）读取发送给它的数据，但消息队列与异步编程之间有一个关键区别：消息队列可以在断开连接的环境中完成。在发送数据时，接收方可以处于脱机状态。稍后，当接收方上线时，它会在无需发送应用程序干预的情况下接收数据。

你可以将连接式编程和断开连接式编程比作打电话给某人和发送电子邮件。与某人通话时，双方必须同时连接，通信是同步的。使用电子邮件时，发送方不确定电子邮件何时会被处理。使用此技术的人以断开连接的模式工作。当然，电子邮件可能永远不会被处理；它可能被忽略。这就是断开连接通信的本质。为避免此问题，你可以请求发送回执以验证电子邮件是否已被阅读。

你可能需要处理这种“异常”。使用消息队列也可以做到这一点。

你可以将消息队列视为用于应用程序间通信（而非人际通信）的电子邮件。消息队列提供了邮件服务不具备的许多功能，例如保证投递、事务、续传、使用内存的快速模式等等。如下一节所示，消息队列具有许多对应用程序间通信有用的功能。

使用消息队列，你可以在连接或断开连接的环境中发送、接收和路由消息。图 47-1 展示了使用消息的一种简单方法。发送方将消息发送到消息队列，接收方从队列接收消息。

![](img/9fdff676649c44eb6299d9627f96c2c3_1501_0.png)

图 47-1

## 何时使用消息队列

消息队列有用的一种情况是客户端应用程序经常断开网络连接，例如，当销售人员现场拜访客户时。销售人员可以直接在客户现场输入订单数据。应用程序会为每个订单向位于客户端系统上的消息队列发送一条消息（参见图 47-2）。销售人员一回到办公室，订单就会自动从客户端系统的消息队列传输到目标系统的消息队列，在那里对消息进行处理。

![](img/9fdff676649c44eb6299d9627f96c2c3_1502_0.png)

除了使用笔记本电脑外，销售人员还可以使用支持消息队列的更小型设备。

消息队列在连接环境中也很有用。想象一个电子商务网站（参见图 47-3），服务器在某些时段（例如，傍晚和周末）订单交易负载很高，但在夜间负载较低。一种解决方案是购买更快的服务器或向系统添加更多服务器，以便处理高峰。但有一个更便宜的解决方案。通过将事务从高负载时段移至低负载时段，来平滑峰值负载。在这种情况下，应用程序将消息发送到与数据库系统位于同一系统上的消息队列。系统负载随时间平滑下来，因此处理事务的费率可能比升级数据库服务器更便宜。

![](img/9fdff676649c44eb6299d9627f96c2c3_1502_1.png)

