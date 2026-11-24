

![](img/d5885b58b7e505fdf2c39c12f41dce6f_78_0.png)

图 2-18 应用程序池回收设置。

应用程序池可以按固定间隔回收（这是默认选项，如图 2-18 所示），在处理完固定数量的请求后回收，在特定时间回收，或在消耗足够内存时回收。除此之外，当你对已部署的站点应用更改并修改配置文件或 Bin 文件夹时，池也会被回收。如果你频繁更新站点的零散部分（例如，将其发布为 Web 站点），当内存中加载了给定数量的程序集时，也会发生应用程序重启。

在 .NET Framework 中，你无法卸载给定的程序集。因此，当修改 ASP.NET 页面时，它会在下次访问时重新编译，导致在 AppDomain 中加载新的程序集。允许的重新编译次数不是无限的，由配置文件中 <compilation> 节的 numRecompilesBeforeAppRestart 属性控制。当超过最大重新编译次数时，应用程序就会重启。

## 意外重启

除了所有这些原因之外，应用程序池可能会因为未处理的异常、超时、内存不足，或线程或连接池问题而回收。一般来说，工作进程回收是一种防御性措施，旨在保持应用程序良好状态并防止更严重的问题。应用程序重启并非没有问题，例如它会导致用户会话消失；但与网站挂起或崩溃相比，这可能是较小的恶。

应用程序重启并非你能轻易发现的事情。它通过响应能力下降和周期性变慢来表现。诊断原因通常很困难。当你怀疑有不当的进程回收时，首先要查看事件查看器，看是否有某些有趣的信息被跟踪。内存使用情况是另一个值得进一步调查的良好领域。

在 IIS 7.x 中，你可以使用图 2-19 所示的设置来确定在进程回收事件发生时要生成哪些事件日志条目。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_79_0.png)

图 2-19 为进程回收设置事件日志条目。

为了确保你跟踪应用程序的有效终止，或以自定义方式处理它，你可以使用以下代码，该代码改编自斯科特·古思里的一篇旧但非常好的文章：

```
public static class HttpApplicationExtensions
{
    public static void TrackAppShutdown(this HttpApplication theApp)
    {
        // Use reflection to grab the current instance of the HttpRuntime object
        var runtime = typeof(HttpRuntime).InvokeMember("_theRuntime",
            BindingFlags.NonPublic | BindingFlags.Static | BindingFlags.GetField,
            null, null, null);
        if (runtime == null) return;

        // Use reflection to grab the current value of an internal property explaining the
        // reason for the application shutdown
        var messageShutdown = runtime.GetType().InvokeMember("_shutDownMessage",
            BindingFlags.NonPublic | BindingFlags.Instance | BindingFlags.GetField,
            null, runtime, null);

        // Log an entry in the event viewer (or elsewhere ...)
        if (EventLog.SourceExists("YourApp"))
        {
            EventLog.CreateEventSource("YourApp", "Application");
            var log = new EventLog { Source = "YourApp" };
            log.WriteEntry(messageShutdown, EventLogEntryType.Error);
        }
    }
}
```

作为 HttpApplication 对象的扩展方法编写，该方法可以轻松从 global.asax 的 Application_End 处理程序中调用，如下所示：

```
void Application_End(object sender, EventArgs e)
{
    this.TrackAppShutdown();
}
```

结果是每次重启都会在应用程序日志中写入一条条目。这不是万能药，但它是一个不错的扩展，你可以将其纳入所有应用程序，或仅在出现问题时使用。

## 输出缓存设置

输出缓存最初是在早期版本的 ASP.NET 环境下构思的，在 IIS 7 中是 Web 服务器的一项成熟功能。输出缓存是指出于性能原因，缓存 Web 服务器提供的某些半动态内容。半动态内容是指从请求到请求部分变化的任何内容。它与静态内容（如 JPEG 图像或 HTML 页面）相反，也不同于需要为每个请求完全重新生成的经典 ASP.NET 页面。

输出缓存的整个要点是跳过给定 ASP.NET 页面在若干秒内的处理。对于每个间隔，第一个请求照常处理；但是，其响应会在 IIS 级别缓存，因此在该间隔内对同一资源的后续请求将像对待静态内容一样得到处理。当间隔到期时，第一个传入请求将照常处理页面并缓存响应，以此类推。我将在第 17 章“ASP.NET 状态管理”中详细介绍输出缓存。

在 IIS 中配置输出缓存时，你首先要定义打算缓存的扩展名（例如 .aspx），然后必须在用户模式缓存和内核模式缓存之间进行选择。两者有什么区别？

这完全取决于 IIS 最终将缓存数据存储在哪里。如果你选择用户模式缓存，任何内容都将存储在 IIS 工作进程的内存中。如果你选择内核模式缓存，则由 http.sys 驱动程序保存缓存。

使用内核缓存可以获得超过用户模式缓存十倍以上的吞吐量。此外，响应延迟会大幅改善。当然也有一些缺点。

内核缓存仅适用于通过 GET 动词请求的页面。这意味着 ASP.NET 回发无法使用内核缓存。此外，基于表单值或查询字符串参数需要缓存的半动态内容页面不会存储在内核缓存中。内核缓存仅支持基于 HTTP 标头的多个响应副本。最后，请注意，由内核缓存提供服务的页面不会更新 ASP.NET 请求/缓存性能计数器。

## 应用程序预热和预加载

如前所述，ASP.NET 应用程序托管在 IIS 应用程序池中，并由 IIS 工作进程的一个实例运行。当托管的第一个应用程序的第一个请求到达时，应用程序池会按需启动。因此，第一个请求汇总了不同类型的延迟。有应用程序池启动的延迟；有 ASP.NET 首次命中动态编译的延迟；最后，请求可能会经历其自身初始化的时间成本。每当应用程序池回收，或整个 IIS 机器重新启动时，这种延迟都会累加。

在 IIS 7.5 中，借助 IIS 应用程序预热模块（也可作为 IIS 7 的扩展获得），应用程序池的任何初始化都会在幕后执行，因此不会为用户增加延迟。预热模块的净效果仅仅是改善用户体验；无论是否预热，执行的系统操作数量相同。

### 预热后的应用程序池行为

你将预热功能应用于应用程序池。以这种方式配置的应用程序池，在整个 IIS 发布服务重新启动以及进程回收的情况下，行为略有不同。

在 IIS 服务重新启动的情况下，任何配置为预热的应用程序池都会立即启动，而无需等待第一个请求到来（如果没有预热，情况就会如此）。

启用预热后，IIS 对工作进程回收的处理也不同。通常，回收包括终止当前工作进程实例并启动新实例。然而，在整个过程期间，IIS 会继续接收请求；当然，这些请求会经历一些延迟。启用预热后，两个操作的顺序则相反。首先启动新的工作进程，然后终止旧的工作进程。

当新进程启动并运行后，它会通知 IIS 已准备好接收请求。此时，IIS 关闭旧的工作进程，并以不给用户带来麻烦的方式完成回收。

