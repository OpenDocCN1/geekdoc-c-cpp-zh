
## @Import 指令

@Import 指令将指定的命名空间链接到页面，以便页面可以访问其中定义的所有类型，而无需指定完全限定名。例如，要创建 ADO.NET DataSet 类的新实例，您可以导入 System.Data 命名空间，也可以在需要时始终指定完全限定的类名，如下面的代码所示：

```
System.Data.DataSet ds = new System.Data.DataSet();
```

将 System.Data 命名空间导入页面后，您可以使用更自然的代码，如下所示：

```
DataSet ds = new DataSet();
```

@Import 指令的语法不言自明：

```
<%@ Import namespace="value" %>
```

@Import 可在页面主体中根据需要使用多次。@Import 指令是 C# using 语句和 Visual Basic .NET Imports 语句的 ASP.NET 对应物。回顾非托管 C/C++，我们可以说该指令的作用与 #include 指令几乎相同。例如，要能够连接到 Microsoft SQL Server 数据库并获取一些断开连接的数据，您需要导入以下两个命名空间：

```
<%@ Import namespace="System.Data" %>
<%@ Import namespace="System.Data.SqlClient" %>
```

您需要 System.Data 命名空间来使用 DataSet 和 DataTable 类，并需要 System.Data.SqlClient 命名空间来准备和发出命令。在这种情况下，您不需要链接其他程序集，因为 System.Data.dll 程序集默认已链接。

> **Note** @Import 仅帮助编译器解析类名；它不会自动链接所需的程序集。使用 @Import 指令可以让您使用更短的类名，但只要包含类代码的程序集未被正确引用，编译器就会生成类型错误。在这种情况下，使用完全限定的类名也无济于事，因为编译器缺少类型定义。您可能已经注意到，大多数情况下，程序集和命名空间的名称是一致的。Visual Studio 的最新版本（以及 JetBrains ReSharper 等一些商业产品）能够检测到您缺少引用，并提供一键导入命名空间和引用程序集的功能。这纯粹是工具活动——命名空间和程序集是完全不同的两个概念。

## @Implements 指令

该指令指示当前页实现指定的 .NET Framework 接口。接口是一组逻辑相关函数的签名。接口是一种契约，表明组件承诺公开该组函数。与抽象类不同，接口不提供代码或可执行功能。在 ASP.NET 页面中实现接口时，您需要在 `<script>` 部分中声明所需的任何方法和属性。@Implements 指令的语法如下：

```
<%@ Implements interface="InterfaceName" %>
```

如果页面需要实现多个接口，@Implements 指令可以在页面中出现多次。请注意，如果您决定将所有页面逻辑放在单独的类文件中，则不能使用该指令来实现接口。相反，您需要在代码隐藏类中实现接口。

## @Reference 指令

@Reference 指令用于在当前页与指定页面或用户控件之间建立动态链接。此功能对设置跨页通信的方式有重要影响。它还允许您创建强类型的用户控件实例。让我们来看看语法。

该指令可以在页面中出现多次。该指令具有两个互斥的属性：Page 和 Control。这两个属性都应包含源文件的路径：

```
<%@ Reference page="source_page" %>
<%@ Reference control="source_user_control" %>
```

Page 属性指向 .aspx 源文件，而 Control 属性包含 .ascx 用户控件的路径。在这两种情况下，被引用的源文件都将动态编译为程序集，从而使源中定义的类以编程方式可供引用页使用。运行时，ASP.NET 页面是一个 .NET Framework 类的实例，具有一个由方法和属性组成的特定接口。当引用页执行时，被引用的页面将成为一个表示 .aspx 源文件的类，可以随意实例化和编程。要使该指令正常工作，被引用的页面必须与调用页属于同一域。不允许跨站点调用，并且 Page 和 Control 两个属性都期望接收相对虚拟路径。

> **Note** 跨页发布可以被视为使用 @Reference 指令的替代方法。跨页发布是 ASP.NET 的一项功能，可强制 ASP.NET 按钮控件将其父窗体的内容发布到给定的目标页。我将在第 9 章，“输入窗体”中演示跨页发布。

## Page 类

在 .NET Framework 中，Page 类为 ASP.NET 应用程序从 .aspx 文件构建的所有对象提供基本行为。该类定义在 System.Web.UI 命名空间中，派生自 TemplateControl 并实现 IHttpHandler 接口：

```
public class Page : TemplateControl, IHttpHandler
{
    ...
}
```

特别是，TemplateControl 是为 ASP.NET 页面和用户控件提供一组基础功能的抽象类。在层次结构的上层，您会找到 Control 类。它定义了所有 ASP.NET 服务器端元素（页面、控件和用户控件）共享的属性、方法和事件。

Page 类派生自实现 INamingContainer 的类 TemplateControl，同时也充当其所有组成控件的命名容器。在 .NET Framework 中，控件的命名容器是第一个实现 INamingContainer 接口的父控件。对于任何实现命名容器接口的类，ASP.NET 都会创建一个新的虚拟命名空间，其中所有子控件在整个控件树中都保证具有唯一名称。（这是迭代数据绑定控件（如 DataGrid）和用户控件的一项非常重要的功能。）

Page 类还实现了 IHttpHandler 接口的方法，因此有资格作为特定类型 HTTP 请求（即 .aspx 文件的请求）的处理程序。IHttpHandler 接口的关键元素是 ProcessRequest 方法，这是 ASP.NET 运行时调用以启动页面处理（从而实际处理请求）的方法。

> **Note** INamingContainer 是一个没有方法的标记接口。不过，仅凭其存在就会强制 ASP.NET 运行时为实现它的页面（或控件）的子控件创建一个额外的命名空间。Page 类是页面所有控件的命名容器，但明确例外的是那些自身实现 INamingContainer 接口或是实现该接口的控件的子控件。

## Page 类的属性

Page 类的属性可分为三个不同的组：内置对象、工作属性和页特定属性。以下各部分中的表格将枚举并描述它们。

## 内置对象

表 5-8 列出了所有返回页内置帮助对象的属性。换句话说，此处列出的对象都是支持页面执行的基础架构的基本组成部分。

| 属性 | 说明 |
| :--- | :--- |
| Application | HttpApplicationState 类的实例；表示应用程序的状态。在功能上等同于 ASP 内置 Application 对象。 |
| Cache | Cache 类的实例；实现 ASP.NET 应用程序的缓存。比 Application 更高效、更强大，支持项优先级和过期。 |
| Profile | ProfileCommon 类的实例；表示与请求关联的用户特定数据集。 |
| Request | HttpRequest 类的实例；表示当前 HTTP 请求。 |
| Response | HttpResponse 类的实例；将 HTTP 响应数据发送到客户端。 |
| RouteData | RouteData 类的实例；组有关所选路由（如果有）及其值和标记的信息。（Web 窗体中的路由在第 4 章，“xxx”中介绍。）该对象仅在 ASP.NET 4 中受支持。 |
| Server | HttpServerUtility 类的实例；提供处理 Web 请求的帮助方法。 |
| Session | HttpSessionState 类的实例；管理用户特定数据。 |
| Trace | TraceContext 类的实例；在页面上执行跟踪。 |
| User | 表示发出请求的用户的 IPrincipal 对象。 |

我将在第 16 章介绍 Request、Response 和 Server；Application 和 Session 在第 17 章中介绍；Cache 将是第 19 章的主题。最后，User 和安全性将是第 19 章，“ASP.NET 安全性”的主题。

## 工作属性

表 5-9 详细介绍了既提供信息又为功能奠定基础的页面属性。没有这些属性中的大多数，您几乎无法在页面中编写代码。
