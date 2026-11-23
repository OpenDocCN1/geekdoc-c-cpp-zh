

## The ServiceBase Class

ServiceBase 类是使用 .NET Framework 开发的所有 Windows 服务的基类。类 QuoteService 派生自 ServiceBase；该类使用未记录的辅助类 System.ServiceProcess.NativeMethods 与 SCM 通信，该类只是 Windows API 调用的包装器类。NativeMethods 类是 internal 的，因此不能在你的代码中使用。

图 27-7 的序列图显示了 SCM、类 QuoteService 以及 System.ServiceProcess 命名空间中的类之间的交互。你可以垂直地看到对象的生命线，以及水平进行的通信。通信按从上到下的时间顺序排列。

![](img/9fdff676649c44eb6299d9627f96c2c3_844_0.png)

SCM 启动应启动的服务的进程。启动时，调用 Main 方法。在示例服务的 Main 方法中，调用基类 ServiceBase 的 Run 方法。Run 使用 NativeMethods.StartServiceCtrlDispatcher 在 SCM 中注册方法 ServiceMainCallback，并向事件日志写入条目。

接下来，SCM 在服务程序中调用已注册的方法 ServiceMainCallback。ServiceMainCallback 本身使用 NativeMethods.RegisterServiceCtrlHandler [Ex] 在 SCM 中注册处理程序，并在 SCM 中设置服务的状态。然后调用 OnStart 方法。在 OnStart 中，你需要实现启动代码。如果 OnStart 成功，字符串“服务已成功启动”将写入事件日志。

处理程序在 ServiceCommandCallback 方法中实现。当服务请求更改时，SCM 调用此方法。ServiceCommandCallback 方法将请求进一步路由到 OnPause、OnContinue、OnStop、OnCustomCommand 和 OnPowerEvent。

## Main Function

本节深入探讨服务进程的应用程序模板生成的主函数。在主函数中，声明了一个 ServiceBase 类数组 ServicesToRun。创建一个 QuoteService 类的实例，并将其作为第一个元素传递给 ServicesToRun 数组。如果该服务进程中应运行多个服务，则需要将特定服务类的更多实例添加到数组中。然后将此数组传递给 ServiceBase 类的静态 Run 方法。通过 ServiceBase 的 Run 方法，你将服务的入口点引用提供给 SCM。你的服务进程的主线程现在被阻塞，并等待服务终止。

以下是自动生成的代码（代码文件 QuoteService/Program.cs）：

```
/// <summary>
/// The main entry point for the application.
/// </summary>
static void Main()
{
    ServiceBase[] ServicesToRun;
    ServicesToRun = new ServiceBase[]
    {
        new QuoteService()
    };
    ServiceBase.Run(ServicesToRun);
}
```

如果进程中只有一个服务，可以删除数组；Run 方法接受派生自 ServiceBase 类的单个对象，因此 Main 方法可以简化为：

```
ServiceBase.Run(new QuoteService());
```

服务程序 Services.exe 包含多个服务。如果你有一个类似的服务，其中多个服务在单个进程中运行，并且必须为多个线程初始化一些共享状态，则共享初始化必须在 Run 方法之前完成。使用 Run 方法，主线程会被阻塞，直到服务进程停止，任何后续指令在服务结束之前都不会被执行。

初始化不应超过 30 秒。如果初始化代码耗时超过此时间，SCM 将假设服务启动失败。你需要考虑在 30 秒限制内运行此服务的最慢机器。如果初始化耗时更长，可以在另一个线程中启动初始化，以便主线程及时调用 Run。然后可以使用事件对象来通知线程已完成其工作。

## Service Start

服务启动时，调用 OnStart 方法。在此方法中，你可以启动先前创建的套接字服务器。为了使用 QuoteService，必须引用 QuoteServer 程序集。调用 OnStart 的线程不能被阻塞；此方法必须返回给调用者，即 ServiceBase 类的 ServiceMainCallback 方法。ServiceBase 类注册处理程序，并在调用 OnStart 后通知 SCM 服务已成功启动（代码文件 QuoteService/QuoteService.cs）：

```
protected override void OnStart(string[] args)
{
    quoteServer = new QuoteServer(Path.Combine(
        AppDomain.CurrentDomain.BaseDirectory, "quotes.txt",
        5678));
    quoteServer.Start();
}
```

quoteserver 变量在类中声明为私有成员：

```
namespace Wrox.ProCSharp.WinServices
{
    public partial class QuoteService : ServiceBase
    {
        private QuoteServer quoteserver;
```

## Handler Methods

服务停止时，调用 OnStop 方法。应在此方法中停止服务功能：

```
protected override void OnStop()
{
    quoteServer.Stop();
}
```

除了 OnStart 和 OnStop，你还可以在服务类中重写以下处理程序：

- OnPause—当服务应暂停时调用。
- OnContinue—当服务在暂停后应恢复正常操作时调用。为了使重写的方法 OnPause 和 OnContinue 能够被调用，必须将 CanPauseAndContinue 属性设置为 true。
- OnShutdown—当 Windows 正在进行系统关闭时调用。通常，此方法的行为应与 OnStop 实现类似；如果关闭需要更多时间，可以请求更多时间。类似于 OnPause 和 OnContinue，必须设置一个属性来启用此行为：CanShutdown 必须设置为 true。
- OnPowerEvent—当系统电源状态更改时调用。关于电源状态更改的信息在类型为 PowerBroadcastStatus 的参数中。PowerBroadcastStatus 是一个枚举，包含 Battery Low 和 PowerStatusChange 等值。在此，你还会获得系统是否想要挂起（querySuspend）的信息，你可以批准或拒绝。你可以在本章后面阅读更多相关内容。
- OnCustomCommand—这是服务控制程序发送的自定义命令的处理程序。

OnCustomCommand 的方法签带有一个 int 参数，用于检索自定义命令编号。值可以是 128 到 256 之间的任何值；低于 128 的值是系统保留值。在你的服务中，你使用自定义命令 128 读取引用文件：

```
protected override void OnPause()
{
    quotesServer.Suspend();
}
```

```
protected override void OnContinue()
{
    quotesServer.Resume();
}
```

```
public const int commandRefresh = 128;
protected override void OnCustomCommand(int command)
{
    switch (command)
    {
        case commandRefresh:
            quoteServer.RefreshQuotes();
            break;
        default:
            break;
    }
}
```

## Threading and Services

如前所述，如果初始化耗时过长，SCM 会假设服务失败。为解决此问题，你需要创建一个线程。

你的服务类中的 OnStart 方法必须及时返回。如果你调用 TcpListener 类的阻塞方法（如 AcceptSocket），则需要启动一个线程来执行此操作。对于处理多个客户端的网络服务器，线程池也非常有用。AcceptSocket 应接收调用并将处理交给池中的另一个线程。这样，没有人等待代码执行，系统看起来响应迅速。

## Service Installation

服务必须在注册表中配置。所有服务都位于 HKEY_LOCAL_MACHINE\System\CurrentControlSet\Services。可以使用 regedit 查看注册表项。这里可以找到服务类型、显示名称、可执行文件路径、启动配置等。图 27-8 显示了 W3SVC 服务的注册表配置。

![](img/9fdff676649c44eb6299d9627f96c2c3_847_0.png)

图 27-8

可以使用 System.ServiceProcess 命名空间中的安装程序类进行此配置，如下一节所述。

## Installation Program

可以通过在 Visual Studio 中切换到设计视图，然后从上下文菜单中选择“添加安装程序”选项，向服务添加安装程序。使用此选项，将创建一个新的 ProjectInstaller 类，以及一个 ServiceInstaller 实例和一个 ServiceProcessInstaller 实例。

图 27-9 显示了服务安装程序类的类图。

在我们浏览使用“添加安装程序”选项创建的文件 ProjectInstaller.cs 中的源代码时，请牢记此图。

