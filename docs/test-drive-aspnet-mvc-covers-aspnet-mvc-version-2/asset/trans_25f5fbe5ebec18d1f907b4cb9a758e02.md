

如果你希望由 MVC 生成错误页面以符合网站其余部分的样式，而不是之前的纯 HTML，你可以将 URL 更改为指向自定义 ErrorController。只需创建一个标准控制器，包含你希望支持的所有错误代码即可：

```
Download securityErrorHandlingAndLogging/ErrorControllers.cs
public class ErrorController : Controller
{
    public ActionResult Index()
    {
        return View();
    }
    public ActionResult PageNotFound()
    {
        Response.StatusCode = (int)HttpStatusCode.NotFound;
        return View();
    }
    public ActionResult InternalError()
    {
        Response.StatusCode = (int)HttpStatusCode.InternalServerError;
        return View();
    }
}
```

我们必须在每个操作中向响应指定返回代码，以便用户的浏览器能够识别返回的错误类型。此外，我们还需要在 /View/Error/ 目录中为每个操作创建视图，例如 /View/Error/NotFound.aspx。现在，我们不再使用 Web.config 中的 DefaultErrorPage.html、PageNotFound.html 和 InternalError.html 页面，而是像下面这样为 ErrorController 指定 URL 路由：

```
Download securityErrorHandlingAndLogging/Web.Config
<customErrors mode="On" defaultRedirect="~/Error/">
    <error statusCode="404" redirect="~/Error/PageNotFound"/>
    <error statusCode="500" redirect="~/Error/InternalError"/>
</customErrors>
```

我们抛出的大多数异常都不是 HTTP 状态码错误。例如，抛出 SqlException 时不会触发 500 错误。这时 MVC 的 [HandleError] 就会为我们捕获这些异常。你也可以将 [HandleError] 应用于单个操作：

```
Download securityErrorHandlingAndLogging/ErrorHandlingController.cs
[HandleError]
public ActionResult HandleError()
{
    throw new Exception();
}
```

示例操作 HandleError() 将始终抛出一个新的通用异常。然后它会将其重定向到共享错误视图。你还可以指定要捕获的异常类型以及要将其定向到的相应视图。

```
Download security/ErrorHandlingAndLogging/ErrorHandlingController.cs
[HandleError(ExceptionType = typeof(SqlException),
View = "DatabaseError")]
public ActionResult CallDatabase()
{
    throw new SqlException();
}
```

在此示例中，我们使用带有额外参数的 HandleError。我们希望捕获所有抛出的 SqlException，并将其重定向到视图 /Shared/DatabaseError.aspx。这将为用户提供更多有关出了什么问题的信息。例如，如果你正在与他人的 Web 服务集成，你可能希望让人们知道该服务当前不可用。

错误处理也可以在 Global.asax.cs 中以更通用的方式处理。这是通过在 Application_Error() 方法中捕获事件来完成的。以下是一个示例：

```
Download security/ErrorHandlingAndLogging/Global.asax.cs
protected void Application_Error()
{
    Exception error = Server.GetLastError();
    // log something using this exception
}
```

使用 Server 对象的 GetLastError() 方法，它会检索抛出的最后一个异常。有了可用的异常，下一步是将其记录下来，以便你能够看到用户遇到的错误。

## 11.3 使用日志查看出了什么问题

没有日志的错误处理就像没有镜片的眼镜框。没有它，你将永远无法在出现问题时了解应用程序的运行情况。

日志和监控有助于在被用户请求淹没之前报告生产问题和趋势。据说，只有 50% 的负面体验客户会实际报告问题，因此部署强大的日志记录将有助于解决这个问题。6

在本节中，我们将介绍日志记录的基础知识。我们将介绍两个用于 .NET 日志记录的开源日志框架，它们使写入错误日志变得容易。我们还将简要介绍 ASP.NET 提供的应用程序监控，以帮助你跟踪网站的整体健康状况。

### .NET 中的日志记录

.NET 中存在许多日志框架，但由于 NHibernate 使用 Log4Net，并且它是支持最好的开源 .NET 日志框架之一，因此我们将使用它。只需将 Log4Net 的库下载到 Lib 文件夹，并将 log4net.dll 添加到项目引用中。7

### 使用 Log4Net

Log4Net 可以根据你的需求采用简单或更复杂的配置。出于我们的目的，我们将使用基本配置。

Log4Net 有一个称为 appender 的概念，可以将其配置为将日志发布到不同的介质，例如电子邮件或 RSS。你可以添加 FileAppender 以将消息写入 Web 服务器的文件系统。添加 appender 要求你在 Web.config 文件中创建一个 Log4Net 配置节，或在 Web 应用程序启动时以编程方式添加它：

![](img/320cd084e0bdaf97366e27906718bb67_230_0.png)

```
public void Application_Start()
{
    // omitted code
    FileAppender appender = new FileAppender();
    appender.File = "GetOrganized.log";
    log4net.Config.BasicConfigurator.Configure(appender);
}
```

在这里，我们添加了 FileAppender 以及日志文件的名称 GetOrganized.log。使用 BasicConfigurator 简化了 Log4Net 的配置。随着日志记录需求变得更加复杂，最好还是使用单独的配置文件。

为了使所有控制器和仓库都能使用日志记录，我们需要将其添加到 Windsor 容器中。

- 6. http://www.newtoncomputing.com/zips/basicfacts.pdf
- 7. http://logging.apache.org/log4net/

### 将 Log4Net 添加到 Windsor

回顾在第 9.2 节“使用 Castle Windsor 工厂方法检索会话”（第 196 页）中，我们使用了一个 Windsor 设施来为我们提供 NHibernate ISession 对象。在这里，我们将使用 Windsor 自带的 Log4Net 集成设施 Castle.Services.Logging.Log4NetIntegration.dll 来与 Log4Net 集成。该设施会将 Logger 注入到需要它们的类中，例如仓库和控制器。

首先，让我们创建一个示例控制器，它将接受一个 ILogger：

```
Download security/ErrorHandlingAndLogging/LoggingController.cs
public class LoggingController : Controller
{
    private ILogger logger;

    public LoggingController(ILogger logger)
    {
        this.logger = logger;
    }
}
```

该接口需要是 Logger，设施才能正确工作。注入 Log4Net 后，我们可以创建一个执行不同类型日志记录的操作：

```
Download security/ErrorHandlingAndLogging/LoggingController.cs
public ActionResult LoggingTest()
{
    logger.Debug("debugging");
    logger.Info("application started up");
    logger.Warn("something bad may happen");
    logger.Error("something bad happened");
    logger.Fatal("something really bad happened");
}
```

我们使用了可用的所有五个日志级别。这些消息的严重性和频率应作为在特定情况下使用哪个级别的指标。例如，如果服务器内存资源即将耗尽，你可能会选择记录 Fatal()。如果你要记录某人登录尝试失败，你可以改用 Info()。

根据你配置 Log4Net 的方式，消息将被定向到相应的目标。在我们的例子中，所有消息都将记录到文件 GetOrganized 中。但是，你可以让所有 Error() 和 Fatal() 日志通过电子邮件或发送到 Windows 事件日志。所有这些都可以通过更改 Log4Net 的配置来完成，而无需触碰我们的日志代码。

### 记录所有未处理的错误

回顾我们在 Global.asax.cs 中的全能错误处理程序，我们现在有使用 Log4Net 记录它的方法：

```
Download securityErrorHandlingAndLogging/Global.asax.cs
protected void Application_Error()
{
    Exception error = Server.GetLastError();
    container.Get<ILogger>().Fatal(error);
}
```

首先，你需要将 WindsorContainer 移动到成员变量中，以便在此处引用它。之后，只需使用 Get() 获取 Logger 来执行日志记录。

或者，你可以使用一个名为 ELMAH 的更可插拔的选项来显示未处理的错误。

### ELMAH：日志记录的替代方案

有一个名为 Error Logging Modules and Handlers (ELMAH) 的开源可插拔日志框架，它可以轻松与 ASP.NET 和 MVC 一起使用。ELMAH 成为如此好的替代方案的原因在于，它提供了一个用于查看消息的友好 Web 界面。另一个优势是，它能够在出错时包含内存中表单和会话数据的额外转储。最后，它开箱即用支持向 Twitter 和 RSS 发送通知。如果你需要 Twitter 或 RSS 支持，可能最好选择 ELMAH；否则，你可以继续使用更流行的 Log4Net。

下载并包含 DLL 引用后，你需要将以下代码添加到 Web.config 文件中进行设置：

```
Download securityErrorHandlingAndLogging/Web.Config
<sectionGroup name="elmah">
    <section name="security" requirePermission="false"
        type="Elmah.SecuritySectionHandler, Elmah" />
    <section name="errorLog" requirePermission="false"
        type="Elmah.ErrorLogSectionHandler, Elmah" />
    <section name="errorMail" requirePermission="false"
        type="Elmah.ErrorMailSectionHandler, Elmah" />
    <section name="errorFilter" requirePermission="false"
        type="Elmah.ErrorFilterSectionHandler, Elmah" />
</sectionGroup>
```

- 8. http://code.google.com/p/elmah/wiki/MVC

