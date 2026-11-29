

{
    InitializeComponent();
}

private void Button_Click(object sender, RoutedEventArgs e)
{
    if (!CaptureDeviceConfiguration.RequestDeviceAccess())
    {
        MessageBox.Show("In that case, I won't show anything for you.");
        return;
    }
}

var videoDevice = CaptureDeviceConfiguration.GetDefaultVideoCaptureDevice();
var cs = new CaptureSource();
cs.VideoCaptureDevice = videoDevice;
webcamBrush = new VideoBrush();
webcamBrush.SetSource(cs);
ellipse.Fill = webcamBrush;
cs.Start();
}
}

代码文件 [Webcam.cs] 可在 Wrox.com 下载

图 8-34 展示了运行应用程序如何揭示你本人的面孔。

要开始使用网络摄像头，用户必须允许访问捕获设备。出于隐私原因，访问只能从用户发起的操作中请求。因此，你需要一个按钮并处理其单击事件。如果请求成功，将使用默认视频设备，并设置一个 CaptureSource 对象。最后，使用 CaptureSource 对象创建一个 VideoBrush，并开始捕获。

![](img/82380937858cf194794c233587bd3c1e_392_0.png)

图 8-34：试用 Webcam 应用程序

Silverlight 还可以使用 CaptureDeviceConfiguration.GetAvailableVideoCaptureDevices 和 GetAvailableAudioCaptureDevices 方法枚举系统上的所有视频和音频捕获设备。这些方法调用的结果可以呈现给用户，用户可以选择要使用的视频或音频捕获设备。

Silverlight 还允许通过 VideoSink 和 AudioSink 抽象类访问捕获的视频和音频数据。继承这些类并重写 OnSample 方法或 OnSamples 方法可以获取原始视频和音频数据。Silverlight 不提供任何内置功能来编码或传输捕获的媒体——这取决于开发者来创建此功能。

## 网络

因为 Silverlight 是一种（大部分）在浏览器中运行的客户端技术，它必须连接到服务器（或云）以获取可处理的数据。Silverlight 提供了一系列通信工具——从低级套接字，到 HTTP 连接，再到 WCF 和 WCF RIA 服务。这些网络堆栈的工作方式与 .NET 开发者从“完整”框架中习惯的方式相似。然而，由于 Silverlight 轻量级、沙箱化和基于浏览器的特性，存在两个关键区别。

第一个区别是安全性。默认情况下，Silverlight（就像 Flash 或 JavaScript 一样）只允许连接回下载它的服务器。实施此限制的原因是为了减轻拒绝服务（DoS）攻击、域名服务器（DNS）攻击、反向隧道攻击、跨站点攻击等威胁。如果服务器希望允许 Silverlight（或 Flash）应用程序使用其资源，它可以拥有一个控制访问的策略文件。Silverlight 还会考虑 Flash 的 crossdomain.xml 文件，因此那些仅通过 Flash crossdomain.xml 文件被允许访问的网站也可供 Silverlight 使用。策略文件也可用于套接字连接，但在这种情况下，策略文件将从不同的套接字端口下载。

标准 .NET 与 Silverlight 网络访问之间的第二个重要区别在于，在 Silverlight 中，每个服务器通信都是异步的。这可能看起来有点限制，但同步通信大多数时候会阻塞 UI 线程，停止动画甚至冻结浏览器——因此无论如何，大多数情况下都必须创建后台线程和回调机制。

## 通过 HTTP 进行通信

除了熟悉的 WebClient 类之外，还有两个完全独立的网络堆栈用于 HTTP 通信：BrowserHttpStack 和 ClientHttpStack。

顾名思义，BrowserHttpStack 利用托管浏览器向 Web 发出 HTTP 调用。这意味着浏览器限制（例如，到给定服务器的最大连接数、Cookie 等）对浏览器堆栈生效。此外，浏览器堆栈仅允许 HTTP 方法使用 GET 和 POST——PUT 或任何其他动词都会导致 NotSupportedException。要创建使用浏览器堆栈的 WebRequest 对象，请使用 WebRequestCreator.BrowserHttp 类：

```
WebRequest req = WebRequestCreator.BrowserHttp.Create(new Uri("http://www.response.ba"));
```

ClientHttpStack（在 Silverlight 3 中引入）允许自定义响应状态码、请求方法、身份验证、正文和标头，并发送诸如 SOAP 和 REST 服务消息之类的 HTTP XML 请求。ClientHttpStack 还允许操作 Cookie。为客户端堆栈创建 WebRequest 与为浏览器堆栈创建 WebRequest 非常相似：

```
WebRequest req = WebRequestCreator.ClientHttp.Create(new Uri("http://www.response.hu"));
```

## WCF

Silverlight 支持连接到 Windows Communication Foundation (WCF) 终结点。请注意，Silverlight（至少在版本 3 中）仅支持 BasicHttpBinding 和 PollingDuplexHttpBinding。将 Silverlight 应用程序连接到 WCF 服务与你在 Visual Studio 中习惯的方式类似，如图 8-35 所示。

![](img/82380937858cf194794c233587bd3c1e_394_0.png)

图 8-35：在 Silverlight 中使用 WCF 服务

与其他 Silverlight 网络方法一样，WCF 仅提供对服务器的异步调用。以下是一个非常简单的 WCF 服务调用：

```
var sc = new ServiceReference1.ServiceClient();
sc.DoWorkCompleted += (obj, args) => { MessageBox.Show
("Do work completed"); };
sc.DoWorkAsync();
```

## WCF RIA 服务

WCF RIA 服务（以前称为 .NET RIA 服务）构建在 WCF 之上，旨在使 .NET 服务器与 Silverlight 客户端之间的数据传输尽可能透明。WCF RIA 服务解决常见的 CRUD（创建-读取-更新-删除）场景，同时在所有层中保留类型安全。中间层实体有相应的客户端代码生成，以及允许通过语言集成查询 (LINQ) 透明访问服务器数据的域上下文。还可以调用服务方法。中间层可以连接到任何数据库提供程序，包括 Entity Framework、LINQ-To-SQL 和 POCO（旧式 CLR 对象）。RIA 服务可以将客户端 LINQ 查询传输到服务器，并将其转换为数据库层的 T-SQL。

> 本质上，可以在 Silverlight 中使用 Intellisense 编写 LINQ 查询来访问数据库层，而不会破坏架构完整性，或引入存在严重安全问题的编写不良的 SQL 查询。

客户端-服务器场景中常见的问题是，部分应用程序逻辑（例如验证）必须重复。验证应该在客户端运行以向用户提供即时反馈——但也应该在服务器上运行，以确保无法通过恶意客户端跳过验证。WCF RIA 服务通过使用属性和代码共享来解决这种情况。之所以可能，是因为相同的框架在客户端和服务器上运行（当然，Silverlight 客户端并非拥有所有 .NET 库），因此可以共享源代码。

WCF RIA 服务还与可插拔的 ASP.NET 成员提供程序模型集成。这使得将 Silverlight 应用程序添加到具有身份验证、授权和配置文件要求的现有网站变得容易，或者为 Silverlight 应用程序重用经过验证的 ASP.NET 成员基础设施——包括管理工具。

> 如果要了解有关 WCF RIA 服务的更多信息，请访问 Brad Abrams 的博客 http://blogs.msdn.com/brada，或在 www.silverlight.net 上查找 WCF RIA 服务部分，以获取教程、视频和深入文章。

## 其他功能

还有许多 Silverlight 功能尚未探讨。但是，由于本章只是 WPF 和 Silverlight 的介绍，这些功能只会得到几段的覆盖，尽管关于其中一些功能可以写出整章（甚至整本书）。

## 脱机 (OOB) 应用程序

Silverlight 应用程序大多作为插件在浏览器中运行。但是，Silverlight 支持将应用程序从浏览器移到桌面。安装脱机 (OOB) 应用程序始终是一个用户发起的过程——要么通过右键单击 Silverlight 应用程序并选择“在此计算机上安装 <appname> 应用程序”，要么通过单击开发者创建的调用 Application.Install 方法的 UI 片段。无论哪种方式，用户都会被提示是否真的想要安装该应用程序，以及安装程序是否应该在桌面或“开始”菜单上创建快捷方式。

默认情况下，OOB 应用程序在与浏览器中相同的沙箱内运行，因此不需要用户帐户控制 (UAC) 提示。OOB 应用程序也适用于 OS X，因此这是一种在不拥有 Mac 的情况下创建 OS X 桌面应用程序的绝佳方式！

某些功能仅在 OOB 模式下可用。这些功能包括 WebBrowser 控件和 HtmlBrush 类。WebBrowser 是一个功能齐全的 Web 浏览器，可以作为 Silverlight 应用程序中的矩形框架使用，并显示任何网页或 HTML 内容（包括带有其他 Silverlight，甚至 Flash 插件的网站）。HTMLBrush 与 VideoBrush 类似。当附加到 WebBrowser 控件时，它可以用作任何 UI 元素的画笔。但是，虽然 WebBrowser 控件保持交互性并接受键盘和鼠标输入，但 VideoBrush 会失去交互性。

![](img/82380937858cf194794c233587bd3c1e_396_0.png)

OOB 应用程序也可以安装为提升的权限。（图 8-36 显示了 Visual Studio 2010 中的 OOB 设置。）提升的权限消除了对跨域策略文件的需求，并允许从任何网站读取或向其发送信息，访问“我的文档”文件夹中的文件和目录，并允许一定程度的 COM 互操作性，从而可以执行 Office 自动化。

图 8-36：Visual Studio 中的 Silverlight OOB 设置

