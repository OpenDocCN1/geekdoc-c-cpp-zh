

构建应用程序后，可以通过将其复制到本地网络中的其他计算机并运行所有实例，或者在一台计算机上运行多个实例来测试它。如果选择后者，则必须记住通过更改各个配置文件（复制本地计算机上 Debug 目录的内容并逐个编辑每个配置文件）来更改每个实例使用的端口。如果还为每个实例更改用户名，那么以这两种方式测试此应用程序的结果都会更清晰。

当对等应用程序运行时，可以使用 Refresh 按钮异步获取对等体列表。找到对等体后，可以单击该对等体的 Message 按钮发送默认消息。

图 45-7 展示了在一台机器上运行三个实例时的应用程序运行情况。在图中，一个对等体刚刚向另一个对等体发送了消息，这导致出现了一个对话框。

![](img/70ec1e507fa16a933b9a183760a019c9_1411_0.png)

图 45-7

此应用程序中大部分工作都在 Window1 窗口的 Window_Loaded() 事件处理程序中进行。该方法首先加载配置信息，并使用用户名设置窗口标题：

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    // Get configuration from app.config
    string port = ConfigurationManager.AppSettings["port"];
    string username = ConfigurationManager.AppSettings["username"];
    string machineName = Environment.MachineName;
    string serviceUrl = null;

    // Set window title
    this.Title = string.Format("P2P example - {0}", username);
}
```

接下来，对等主机地址与配置的端口一起用于确定托管 WCF 服务的终结点。该服务将使用 NetTcpBinding，因此终结点的 URL 使用 net.tcp 协议：

```
// Get service url using IPv4 address and port from config file
foreach (IPAddress address in Dns.GetHostAddresses(Dns.GetHostName()))
{
    if (AddressFamily ==
        System.Net.Sockets.AddressFamily.InterNetwork)
    {
        serviceUrl = string.Format("net.tcp://{0}:1/P2PService",
            address, port);
    }
}
break;
}
```

验证终结点 URL，然后注册并启动 WCF 服务：

```
// Check for null address
if (serviceUrl == null)
{
    // Display error and shutdown
    MessageBox.Show(this, "Unable to determine WCF endpoint.",
    "Networking Error", MessageBoxButton.OK, MessageBoxImage.Stop);
    Application.Current.Shutdown();
}

// Register and start WCF service.
wcfService = new P2PService(this, username);
host = new ServiceHost(localService, new Uri(serviceUrl));
MetadataExchangeBehavior mexBehavior = new MetadataExchangeBehavior();
mexBehavior.MetadataExporter.PolicyVersion = PolicyVersion.Policy15;
binding.Security.Mode = SecurityMode.None;
host.AddServiceEndpoint(typeof(IP2PService), binding, serviceUrl);
try
{
    host.Open();
}
catch (AddressAlreadyInUseException)
{
    // Display error and shutdown
    MessageBox.Show(this, "Cannot start listening, port in use.",
    "WCF Error", MessageBoxButton.OK, MessageBoxImage.Stop);
    Application.Current.Shutdown();
}
```

使用服务类的单例实例以便在主机应用和服务之间进行轻松通信（用于发送和接收消息）。另外，请注意，为简单起见，绑定配置中禁用了安全性。

接下来，使用 System.Net.PeerToPeer 命名空间的类来注册对等体名称：

```
// Create peer name
peerName = new PeerName("P2P Sample", PeerNameType.Unsecured);

// Prepare peer name registration in link local cloud
peerNameRegistration = new PeerNameRegistration(peerName, int.Parse(port));
peerNameRegistration.Cloud = Cloud.AllLinkLocal;

// Start registration
PeerNameRegistration.Start();
```

单击 Refresh 按钮时，refreshButton_Click() 事件处理程序使用 PeerNameResolver.ResolveAsync() 异步获取对等体：

```
private void RefreshButton_Click(object sender, RoutedEventArgs e)
{
    // Create resolver and add event handlers
    PeerNameResolver resolver = new PeerNameResolver();
    resolver.ResolveProgressChanged +=
        new EventHandler<PeerNameResolverProgressChangedEventArgs>(
    resolver_ResolveProgressChanged);
    resolver.ResolveCompleted +=
        new EventHandler<PeerNameResolverCompletedEventArgs>(
    resolver_ResolveCompleted);

    // Prepare for new peers
    PeerList.Items.Clear();
    RefreshButton.IsEnabled = false;

    // Resolve unsecured peers asynchronously
    resolver.ResolveAsync(new PeerName("0.P2P Sample"), 1);
}
```

其余代码负责显示和与对等体通信，你可以随时探索它。

通过 P2P 云公开 WCF 终结点是在企业内部定位服务的绝佳方式，也是像本示例中那样在对等体之间进行通信的绝佳方式。

## System.Net.PeerToPeer.Collaboration

System.Net.PeerToPeer.Collaboration 命名空间中的类提供了一个框架，你可以使用它来创建使用 People Near Me 服务和 P2P 协作 API 的应用程序。如前所述，在撰写本文时，只有使用 Windows Vista 或 Windows 7 才能实现这一点。

你可以使用此命名空间中的类以多种方式与对等体和应用程序进行交互，包括

- 登录和注销
- 发现对等体
- 管理联系人和检测对等体在线状态

你也可以使用此命名空间中的类邀请其他用户加入应用程序，并在用户与应用程序之间交换数据。但是，要做到这一点，你需要创建自己的 PNM 兼容应用程序，这超出了本章的范围。

在以下各节中，除非另有说明，否则所有提到的类型均来自 System.Net.PeerToPeer.Collaboration 命名空间。

## 登录和注销

System.Net.PeerToPeer.Collaboration 命名空间中最重要的类之一是 PeerCollaboration 类。这是一个静态类，公开了许多可用于各种目的的静态方法，你将在本节和后续章节中看到。你可以使用它公开的两个方法，SignIn() 和 SignOut()，（不出所料）登录和注销 People Near Me 服务。这两个方法都接受一个 PeerScope 类型的单个参数，可以是以下值之一：

- PeerScope.None — 如果使用此值，SignIn() 和 SignOut() 将无效。
- PeerScope.NearMe — 这将使你登录或注销链接本地云。
- PeerScope.Internet — 这将使你登录或注销全局云（可能需要连接到当前不在本地子网上的联系人）。
- PeerScope.All — 这将使你登录或注销所有可用云。

如果需要，调用 SignIn() 将导致显示 People Near Me 配置对话框。

当对等体登录后，你可以使用 PeerPresenceInfo.LocalConfigurationInfo 属性获取 PeerPresenceInfo 类型的值。这启用了标准即时消息功能，例如将状态设置为离开。你可以将 PeerPresenceInfo.DescriptiveText 属性设置为最多 255 个字符的 Unicode 字符串，并将 PeerPresenceInfo.PresenceStatus 属性设置为 PeerPresenceStatus 枚举中的值。可用于枚举的值如下。

- PeerPresenceStatus.Away — 对等体已离开。
- PeerPresenceStatus.BeRightBack — 对等体已离开，但很快会回来。
- PeerPresenceStatus.Busy — 对等体忙碌。
- PeerPresenceStatus.Idle — 对等体未处于活动状态。
- PeerPresenceStatus.Offline — 对等体脱机。
- PeerPresenceStatus.Online — 对等体在线且可用。
- PeerPresenceStatus.OnThePhone — 对等体正忙于电话通话。
- PeerPresenceStatus.OutToLunch — 对等体已离开，但午饭后会回来。

### 发现对等体

如果已登录到链接本地云，可以获取附近对等体的列表。方法是使用 PeerCollaboration.GetPeerNearMe() 方法。这将返回一个包含 PeerNearMe 对象的 PeerNearMeCollection 对象。

你可以使用 PeerNearMe 的 Nickname 属性获取对等体的名称，使用 IsOnline 确定对等体是否在线，并（用于较低级别的操作）使用 PeerEndPoints 属性确定与对等体相关的终结点。如果要查找 PeerNearMe 的在线状态，PeerEndPoints 也是必需的。你可以将终结点传递给 GetPresenceInfo() 方法以获取 PeerPresenceInfo 对象，如前一节所述。

### 管理联系人和检测对等体在线状态

联系人是一种记住对等体的方式。你可以添加通过 People Near Me 服务发现的对等体，之后只要你们都在线，就可以随时连接到他们。你可以通过链接本地云或全局云连接到联系人（假设你有到 Internet 的 IPv6 连接）。

你可以通过调用 PeerNearMe.AddToContactManager() 方法从已发现的对等体添加联系人。调用此方法时，可以选择将显示名称、昵称和电子邮件地址与联系人关联。不过，通常你会使用 ContactManager 类来管理联系人。

无论你如何操作联系人，都将处理 PeerContact 对象。PeerContact 与 PeerNearMe 一样，继承自抽象对等体基类。PeerContact 比 PeerNearMe 具有更多属性和方法。例如，PeerContact 包含 DisplayName 和 EmailAddress 属性，用于进一步描述 PNN 对等体。这两种类型之间的另一个区别是，PeerContact 与 System.Net.PeerToPeer.PeerName 类具有更明确的关系。你可以通过 PeerContact.PeerName 属性从 PeerContact 获取 PeerName。完成此操作后，你可以继续使用前面介绍的技术与 PeerName 公开的任何终结点进行通信。

本地对等体的信息也可以通过 ContactManager 类访问，通过静态 ContactManager.LocalContact 属性。这将获取一个包含本地对等体详细信息的 PeerContact 属性。

你可以使用 ContactManager.CreateContact() 或 CreateContactAsync() 方法将 PeerNearMe 对象添加到本地联系人列表，或使用 GetContact() 方法添加 PeerName 对象。你可以使用 DeleteContact() 方法删除由 PeerNearMe 或 PeerName 对象表示的联系人。

最后，有一些事件可以处理以响应联系人的更改。例如，你可以使用 PresenceChanged 事件来响应 ContactManager 已知的任何联系人的在线状态更改。

### 示例应用程序

本章可下载代码中包含第二个示例应用程序，用于说明 System.Net.PeerToPeer.Collaboration 命名空间中类的用法。此应用程序与其他示例类似，但更简单。你需要两台可以同时登录到 PNR 服务器的计算机才能看到此应用程序的运行情况，因为它会枚举并显示本地子网中的 PNN 对等体。

