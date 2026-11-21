

这意味着 ASPNET 不会执行任何身份验证，并以其自身权限运行。默认情况下，ASPNET 以名为 ASPNET 的非特权帐户运行。您可以通过在 machine.config 文件的 processModel 部分中进行设置来更改此设置。进行此设置后，它会自动应用到服务器上的每个站点。要使用高特权系统帐户而不是低特权帐户，请将 processModel 元素的 userName 属性设置为 SYSTEM。使用此设置是一个明确的安全风险，因为它将 ASP.NET 进程的权限提升到可以对操作系统做坏事的程度。

当您禁用模拟时，所有请求都将在运行 ASP.NET 的帐户上下文中执行：即 ASPNET 帐户或系统帐户。无论您是使用匿名访问还是以某种方式对用户进行身份验证，情况均如此。用户经过身份验证后，ASP.NET 将使用其自身标识请求访问资源。

第二种可能的设置是开启模拟。

```
<identity impersonate="true"/>
```

在这种情况下，ASP.NET 将采用 IIS 传递给它的标识。如果您在 IIS 中允许匿名访问，这意味着 ASP.NET 将模拟 IIS 本身使用的 IUSR_ComputerName 帐户。如果您不允许匿名访问，ASP.NET 将采用经过身份验证的用户的凭据，并仿佛是该用户一样发出资源请求。因此，通过在 IIS 中开启模拟并使用非匿名身份验证方法，您可以让用户登录并在 ASP.NET 应用程序中使用其身份。

最后，您可以指定用于所有经过身份验证的请求的特定标识

```
<identity impersonate="true" username="DOMAIN\\username" password="password"/>
```

使用此设置，所有请求都将以指定用户的身份发出（假设配置文件中的密码正确）。例如，您可以为单个应用程序指定一个用户，并在每次有人对该应用程序进行身份验证时使用该用户的身份。这种技术的缺点是，您必须以纯文本形式将用户的密码嵌入到 web.config 文件中。虽然 ASP.NET 不允许任何人下载此文件，但如果有人能通过其他方式获取该文件，这仍然是一个安全风险。

## (B) Datagrid、Datalist 和 Repeater 有什么区别？

Datagrid、Datalist 和 Repeater 都是 ASP.NET 数据 Web 控件。

它们有许多共同点，例如 DataSource 属性、DataBind 方法、ItemDataBound 和 ItemCreated。

当您将 Datagrid 的 DataSource 属性分配给 DataSet 时，DataTable 的 DataRows 集合中存在的每个 DataRow 都会分配给相应的 DataGridItem，其余两个控件也是如此。但是，为 Datagrid 生成的 HTML 代码会为特定的 DataRow 创建一个 HTML TABLE <tr> 元素，它是带有列和行的表格形式表示。

对于 Datalist，它是一组行，根据所选模板和 RepeatColumn 属性的值，我们可以指定每个 HTML <table> 行中应显示多少个 DataSource 记录。简而言之，在 datagrid 中每行对应一条记录，但在 datalist 中每行可以显示五六条记录。

对于 Repeater 控件，要显示的数据记录取决于指定的模板，生成的 HTML 仅由模板决定。

除此之外，Datagrid 内置支持对数据进行排序、筛选和分页，而使用 DataList 则无法实现；对于 Repeater 控件，则需要编写显式代码来实现分页。

## (A) 从性能角度来看，它们的表现如何？

Repeater 最快，其次是 Datalist，最后是 datagrid。

## (B) 自定义 DataGrid 列的方法是什么？

使用模板列。

## (B) 如何格式化 DataGrid 中的数据？

使用 DataFormatString 属性。

## (A) 如何根据设计考虑因素决定使用 Datagrid、datalist 还是 repeater？

许多人会盲目地直接选择 datagrid，但这不是正确的方法。

Datagrid 提供允许最终用户对其数据进行排序、分页和编辑的功能。但这会以速度为代价。其次，显示格式很简单，即行和列。实际场景可能比这更具挑战性。

凭借其模板，DataList 比 DataGrid 对显示数据的外观和感觉提供了更多控制。它的性能优于 datagrid。

Repeater 控件允许完全和彻底的控制。使用 Repeater 时，生成的 HTML 仅为模板中数据绑定语句的值以及模板中指定的 HTML 标记——不会生成 DataGrid 和 DataList 那样的“额外”HTML。由于要求开发人员指定完整的生成 HTML 标记，Repeater 通常需要最长的开发时间。但是，Repeater 不提供类似 datagrid 的编辑功能，因此所有内容都必须由程序员编写代码。然而，Repeater 确实在三个数据 Web 控件中拥有最佳性能。Repeater 最快，其次是 Datalist，最后是 datagrid。

## (B) ASP 和 ASP.NET 的区别？

ASP.NET 新功能支持如下：

### 更好的语言支持

- 已实现新的 ADO.NET 概念。
- ASP.NET 支持完整的语言（C#、VB.NET、C++），而不仅仅是像 VBSCRIPT 这样的简单脚本。

### 比 ASP 更好的控件

- ASP.NET 涵盖大量 HTML 控件。
- 更好的显示网格，如 Datagrid、Repeater 和 datalist。许多显示网格都支持分页。

### 控件支持事件

- 所有 ASP.NET 控件都支持事件。
- 由代码处理的 Load、Click 和 Change 事件使编码更加简单且组织更加良好。

### 编译代码

服务器上对 ASP.NET 页面的首次请求将编译 ASP.NET 代码并在内存中保留缓存副本。其结果是性能大幅提高。

### 更好的身份验证支持

ASP.NET 支持基于表单的用户身份验证，包括 Cookie 管理和未授权登录的自动重定向。（您仍然可以自定义登录页面和自定义用户检查）。

### 用户帐户和角色

ASP.NET 允许使用用户帐户和角色，以便为每个用户（具有给定角色）提供访问不同服务器代码和可执行文件的权限。

### 高可扩展性

- ASP.NET 已进行大量工作以提供更高的可扩展性。
- 服务器到服务器的通信已大大增强，使得可以将应用程序扩展到多个服务器上。一个示例是能够在其他服务器上运行 XML 解析器、XSL 转换甚至资源密集型会话对象。

### 易于配置

- ASP.NET 的配置使用纯文本文件进行。
- 配置文件可以在应用程序运行时上传或更改。无需重新启动服务器。不再需要处理元数据库或注册表难题。

### 易于部署

部署或替换编译代码后无需重新启动服务器。ASP.NET 只需将所有新请求重定向到新代码。

## (A) GLOBAL.ASAX 文件中的主要事件有哪些？

Global.asax 文件派生自 HttpApplication 类，维护一个 HttpApplication 对象池，并根据需要将其分配给应用程序。Global.asax 文件包含以下事件：

- **Application_Init** : 当应用程序初始化或首次被调用时触发。它适用于所有 HttpApplication 对象实例。
- **Application_Disposed** : 在应用程序销毁前触发。这是清理先前使用的资源的理想位置。
- **Application_Error** : 当应用程序中遇到未处理的异常时触发。
- **Application_Start** : 当创建第一个 HttpApplication 类实例时触发。它允许您创建所有 HttpApplication 实例都可访问的对象。
- **Application_End** : 当最后一个 HttpApplication 类实例被销毁时触发。在应用程序生命周期内仅触发一次。
- **Application_BeginRequest** : 当接收到应用程序请求时触发。它是针对请求触发的第一个事件，通常是用户输入的页面请求 (URL)。
- **Application_EndRequest** : 针对应用程序请求触发的最后一个事件。

