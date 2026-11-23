

为了支持升级后应用程序中的新功能而对数据库架构进行调整。有哪些策略可以插入到应用程序中，以处理升级已部署的数据库？

## 原地升级

对于现有应用程序的数据库，一种策略是在表中跟踪应用程序的版本。通过跟踪数据库架构版本，应用程序可以在启动时检查版本。如果版本不是当前版本，可以通过针对数据库执行一系列 SQLite 命令来升级架构。此策略要求在每次启动应用程序时进行检查。此策略适用于复杂的数据库架构。

## 复制数据

原地升级方案要求每次启动应用程序时都进行检查。另一种选择是在启动时检查，如果架构不是正确的版本，则创建数据库的新实例并复制必要的数据。然后可以假设架构是正确的。此策略需要执行大量命令，并可能移动大量数据。必须执行的命令越多，移动的数据越多，出错的机会就越多。此选项适用于需要进行大量更改的应用程序。

![](img/8b5a616556444d23bb432b7d662a9d57_122_0.png)

图 5-1 必须执行的命令越多，移动的数据越多，出错的机会就越多。此选项适用于需要进行大量更改的应用程序。

## 远程存储数据

提到的两种选项——而且很可能还有其他选项——都会导致数据存储在应用程序中。两者都没有考虑到如果设备丢失或损坏会发生什么。存储数据问题的另一种选择是远程存储数据。下一节将重点介绍远程存储数据所需的 Web 服务支持。

## 使用远程数据

应用程序不再作为孤立的数据小岛存在。万物互联，或者将会互联。能够连接远程数据不仅是锦上添花，更是当今应用程序的必备要求。当我拿到第一部手机时，有各种各样的地方会丢失连接或没有信号。那些日子已经一去不复返了。在我经常去的所有地方都有信号连接，尽管当我被金属包围时（例如在健身房更衣室里）我仍会遇到问题。通常，远程数据问题被视为已解决的问题。本节将探讨通过 Internet 连接到数据服务的两种主要方式：SOAP 和 REST。两者都通过 HTTP 和端口 80 运行。存在其他用于交换数据的机制，但本节仅探讨这两种。

在编写本节时，我遇到的一个问题是使用我熟悉的代码创建示例。我最初的想法是使用 Twitter.com API 创建一系列示例。不幸的是，Twitter.com API 基于 REST，没有基于 SOAP 的 API。因此，没有针对 Twitter 的 ASMX 或 WCF 原生解决方案。我决定使用一些简单的 Web 服务来说明这些问题。ASMX Web 服务示例是通过 MonoTouch 网站及其示例找到的。WCF Web 服务示例也是基于通过 MonoTouch 网站找到的示例构建的；但是，WCF 服务在网络中的另一台计算机上运行。与许多其他开发人员交谈后，我发现大量新开发工作正在使用 WCF 进行；但是，目前有大量基于 ASMX 的 Web 服务在生产环境中使用，因此我决定添加一小节关于基于 ASMX 的 Web 服务的内容非常重要。

## 使用 SOAP

SOAP 是简单对象访问协议的缩写，是一种通过计算机网络以 Web 服务形式交换信息的机制。SOAP 高度依赖 XML。由于这种对 Web 标准和 XML 的依赖，SOAP 是一种自然工具，可以轻松地让不同系统进行通信。例如，基于 Windows 的系统可以轻松地与 UNIX 或大型机系统进行 HTTP 通信，而不需要通常与此类通信相关的沉重访问软件层。SOAP 的一个巨大优势是，开发人员熟悉在 Visual Studio 中创建和使用基于 SOAP 的 Web 服务。使用 .NET，有基于 ASMX 和 WCF 的 Web 服务支持 SOAP。

## 使用 ASMX Web 服务

ASMX Web 服务是 ASP.NET 中构建 Web 服务的第一种机制。ASMX Web 服务使用 Web 服务描述语言 (WSDL) 和 SOAP。在 MonoTouch 中使用 ASMX Web 服务的概念与在 MonoTouch 中运行 WCF Web 服务类似。

我手头没有可用的 ASMX Web 服务。与其创建一个并可能用示例应用程序对我的某个服务发起自己的 DDoS 攻击，不如使用一个允许将摄氏度转换为华氏度及其反向转换的简单 Web 服务。

下一个示例将介绍如何使用 MonoTouch 调用基于 ASMX 的 Web 服务。步骤如下：

- 1. 将 System.Web.Services.dll 程序集添加到您的项目中。
- 2. 在项目中添加对 Web 服务 WSDL 的引用。方法是右键单击项目并添加 URL 的位置。URL 是 http://www.w3schools.com/WebServices/TempConvert.asmx。添加 Web 引用对话框如图 5-2 所示。
- 3. 现在代码的引用已创建，可以针对该 API 进行编程。图 5-3 显示了针对 Web 服务公开的 API 进行编程。

![](img/8b5a616556444d23bb432b7d662a9d57_124_0.png)

图 5-2

![](img/8b5a616556444d23bb432b7d662a9d57_124_1.png)

图 5-3

设置完成后，请查看清单 5-5。

```
LISTING 5-5: Calling an ASMX service

public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    Calculate.TouchUpInside += delegate(object sender, EventArgs e) {
        string TempC = TempInC.Text;
        www.w3schools.com.TempConvert tc = new www.w3schools.com.TempConvert();
        AsyncCallback ac = new AsyncCallback (FarenheitCallback);
        tc.BeginCelsiusToFahrenheit (TempC, ac, tc);
    };
    TempInC.EditingDidEndOnExit += delegate(object sender, EventArgs e) {
        TempInC.ResignFirstResponder();
    };
    window.MakeKeyAndVisible ();
    return true;
}

private void FarenheitCallback (IAsyncResult iar)
{
    www.w3schools.com.TempConvert tc = (www.w3schools.com.TempConvert)iar.AsyncState;
    string fahren = tc.EndCelsiusToFahrenheit (iar);
    InvokeOnMainThread (delegate {
        TempInf.Text = fahren;
    });
    Console.WriteLine("Temp: " + fahren);
}

Found in the ConsumeASMXWebService/Main.cs file of the download
```

请注意清单 5-5 中的以下几点：

- 在 FinishedLaunching 方法中，创建了一个委托来处理 Calculate 按钮的触摸。
- 在委托中，创建了一个表示 Web 服务的类并进行异步调用。异步 Web 服务调用的调用序列为 Method( param1, param2, ..., paramN, callback, state)。
- 第一组参数是传递给调用方法的参数。
- 下一个参数是方法完成时将被调用的方法。
- 最后一个参数是传递给回调的对象。
- 设置 EditingDidEndOnExit 事件并调用 ResignFirstResponder() 会在输入完成后隐藏键盘。
- 回调方法 FarenheitCallback 接受一个 IAsyncResult 参数。此参数用于获取传入的异步状态。
- 调用 EndCelsiusToFahrenheit 方法允许程序检索 Web 服务调用的结果。
- 最后的问题是如何将值返回到用户界面，以便数据可供用户使用。这是通过 InvokeOnMainThread 方法完成的。必须使用 InvokeOnMainThread 的原因是，Web 服务的响应在与主线程不同的线程中处理。要写入用户界面，命令必须写入主线程。
- 最后一行会将调试信息发送到连接的计算机。

![](img/8b5a616556444d23bb432b7d662a9d57_125_0.png)

图 5-4 显示了对 Web 服务进行异步调用的输出。

图 5-4

## 使用 Windows Communication Foundation (WCF)

本节探讨基于 WCF 的 Web 服务。WCF 随 .NET 3.5 发布，是一种用于构建面向服务的应用程序的 API。

Visual Studio 向开发人员隐藏了基于 SOAP 的 Web 服务的许多复杂性。其中一种复杂性是创建和生成 Web 服务代理。这些代理

