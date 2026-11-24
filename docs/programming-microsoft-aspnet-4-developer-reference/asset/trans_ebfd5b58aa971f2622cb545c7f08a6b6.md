

描述特定功能的配置文件。默认情况下，如果未指定首选提供程序，则集合中的第一项被视为默认项。

默认配置文件提供程序名为 AspNetSqlProfileProvider，并使用 SQL Server Express 进行数据存储。提供程序在配置文件的主节点 `<profile>` 下的 `<providers>` 节中注册，如下所示：

```xml
<profile>
    <providers>
        <add name="AspNetSqlProfileProvider"
             connectionStringName="LocalSqlServer" applicationName=""
             type="System.Web.Profile.SqlProfileProvider" />
    </providers>
</profile>
```

`<providers>` 节中的 `<add>` 节列出了当前注册的所有提供程序。前面的代码摘录自 `machine.config` 文件。`name` 和 `type` 等属性对所有类型的提供程序都通用。其他属性是提供程序特定配置机制的一部分。与此自定义接口紧密相关的是一组额外属性——在此例中为 `connectionStringName` 和 `description`。`description` 属性只是描述提供程序功能的文本。

`connectionStringName` 属性定义了与所选底层数据库引擎建立连接所需的信息。但是，该属性不是纯连接字符串，而是包含先前注册的连接字符串的名称。例如，`LocalSqlServer` 当然不是用于本地或远程连接到 SQL Server 实例的连接字符串。相反，它是配置文件中新 `<connectionStrings>` 节下某个条目的名称。该条目包含连接到数据库所需的任何具体信息。

`LocalSqlServer` 连接字符串占位符在 `machine.config` 中定义如下：

```xml
<connectionStrings>
    <add name="LocalSqlServer"
         connectionString="data source=.\\SQLEXPRESS;
         Integrated Security=SSPI;
         AttachDBFilename=|DataDirectory|aspnetdb.mdf;
         User Instance=true"
         providerName="System.Data.SqlClient" />
</connectionStrings>
```

如您所见，该连接字符串引用名为 SQLEXPRESS 的 SQL Server 实例，并连接到应用程序数据目录（即 App_Data 文件夹）中的 aspnetdb.mdf 数据库。

## AspNetDb.mdf 的结构

作为开发人员，您不需要了解表布局及其控制逻辑的太多细节；相反，您负责确保创建所需的任何基础设施。为此，您使用 Visual Studio 中的 Build|ASP.NET Configuration 菜单项启动 ASP.NET 网站管理工具。数据库中表格的视图如图 7-8 所示。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_324_0.png)

图 7-8 AspNetDb 数据库和配置文件表的内部视图。

请注意，AspNetDb 数据库并非特定于个性化基础设施。如您在图中所见，它将所有提供程序相关表格分组在一起，包括成员资格、角色和用户的表格。每个数据库的内部结构特定于底层提供程序的任务。

## 自定义配置文件提供程序

SQL Server 配置文件提供程序擅长构建新应用程序，并且对本质上是表格形式的配置文件数据很有用。但是，在许多情况下，您不会从头开始启动 ASP.NET 应用程序，而是会迁移现有应用程序。您通常已有要与 ASP.NET 配置文件层集成的数据。如果这些数据与关系模型不兼容，或者已存储在 SQL Server 以外的存储介质中，您可以编写自定义配置文件提供程序。一个旧但仍有帮助的链接如下：http://msdn.microsoft.com/msdnmag/issues/07/03/ASPNET2/default.aspx。

配置文件提供程序推崇这样一种理念：现有数据存储可以通过一层薄薄的代码与个性化引擎集成。这层代码抽象了数据存储的物理特征，并通过一组通用的方法和属性公开其内容。自定义个性化提供程序是继承 `ProfileProvider` 的类。

最后，请注意，自定义提供程序不一定必须绑定到所有配置文件属性。您也可以为某些属性使用默认提供程序，为其他属性使用自定义提供程序。以下是使用声明方式为属性指定提供程序的方法：

```xml
<properties>
  <add name="BackColor" type="string" provider="MyProvider" />
  ...
</properties>
```

在前面的代码中，`BackColor` 属性通过 `MyProvider` 提供程序进行读取和写入。如果您使用 WAP 并编写了配置文件包装器类，则可以使用 `ProfileProvider` 属性：

```csharp
[ProfileProvider("MyProvider")]
public String BackColor
{
    get { ... }
    set { ... }
}
```

显然，提供程序名称必须与 `<providers>` 节中的某个条目相对应。

## 页面本地化

本地化主题在 .NET Framework 中并非新事物，ASP.NET 也不例外。自 ASP.NET 的第一个版本起，您就拥有了编写特定于区域性的页面的工具。此外，这些工具随着版本演进并未发生显著变化，如今它们构成了相当稳定的 API。

构建本地化并非一项困难的功能，也不会触及任何令人望而生畏的技术难点。一个可成功本地化的应用程序只需要规划、开发细心以及持续的小规模重构。坦率地说，本地化也并非适用于任何（Web）应用程序。就此而言，我认为本地化是 Web 项目的一个全有或全无的功能：要么本地化是需求，要么不是。如果它是需求，那么 UI 的每个小部分（文本、布局、CSS、脚本和图像）都必须经过架构设计和实现，以便轻松替换和配置。否则，我根本不关心本地化，而是将文本直接写死在页面布局中。

从预期生命周期不算短的整个应用程序角度考虑本地化，需要解决三个方面：如何使资源可本地化、如何添加对新区域性的支持，以及如何（或是否）使用数据库作为本地化信息的存储位置。让我们回顾一下使资源易于本地化的技术。

## 使资源可本地化

可本地化的 ASP.NET Web 窗体使用资源而非硬编码文本来构建用户界面。在此上下文中，资源是指与公共名称关联的存储文本项，通常编译到其自己的程序集中。资源程序集是包含一个或多个 RESX 文件的标准类库。RESX 文件是包含资源名称和内容的 XML 文档。Visual Studio 提供了一个典型的对话框来将此类新项添加到项目中。（参见图 7-9。）

![](img/d5885b58b7e505fdf2c39c12f41dce6f_326_0.png)

图 7-9 向 ASP.NET 项目添加新资源项。

您始终使用资源名称从应用程序页面引用其内容。资源程序集链接到应用程序后，ASP.NET 运行时会在运行时根据用户的语言和区域性选择正确的值。

> **注意** 与其创建和维护资源程序集，不如在站点根目录下创建一个 App_GlobalResources 文件夹，并将所需的任何资源 RESX 文件放在那里。此类文件会按需由 ASP.NET 运行时编译为资源程序集。一个可能的缺点是，RESX 文件将作为源代码部署到站点。

### 全局资源和本地资源

ASP.NET 文档区分了全局资源和本地资源。全局资源可供应用程序中的任何页面使用；而本地资源则特定于单个页面或给定目录层次结构中的页面。从语法上讲，全局资源和本地资源是同一事物——一个 RESX 文件。本地资源必须部署到 App_LocalResources 文件夹。一个站点只能有一个全局资源文件夹；相反，您可以拥有多个本地资源文件夹，每个站点部分一个。

