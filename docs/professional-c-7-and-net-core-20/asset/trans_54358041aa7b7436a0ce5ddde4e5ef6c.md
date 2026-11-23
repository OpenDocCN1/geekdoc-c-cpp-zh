

## 实体框架的历史

实体框架（Entity Framework）和实体框架核心版（EF Core）是提供实体到关系映射的框架。使用它们，你可以创建映射到数据库表的类型，使用 LINQ 创建数据库查询，创建和更新对象，并将其写入数据库。

在对实体框架进行多年更改后，EF Core 是一个完全重写的版本。让我们来看看实体框架的历史，以了解重写的原因。

- **实体框架 1**—实体框架的第一个版本在 .NET 3.5 时尚未准备好，但很快随 .NET 3.5 SP1 提供。另一个在 .NET 3.5 时已可用、提供类似功能的产品是 LINQ to SQL。从广义上看，LINQ to SQL 和实体框架都提供了类似的功能。然而，LINQ to SQL 更易于使用，但仅可用于访问 SQL Server。实体框架基于提供程序，并提供对多个不同关系数据库的访问。它包含更多功能，例如无需映射对象即可进行多对多映射，并且 n 对 m 映射是可能的。实体框架的一个缺点是，它要求模型类型继承自 EntityObject 基类。将对象映射到关系是通过包含 XML 的 EDM 文件完成的。所包含的 XML 由三个架构定义：概念架构定义语言（CSDL）定义对象类型、它们的属性和关联。存储架构定义（SSDL）定义数据库表、列和关系，而映射架构语言（MSL）定义 CSDL 和 SSDL 如何相互映射。

- **实体框架 4**—实体框架 4 随 .NET 4 提供，并获得了重大改进，许多改进源自 LINQ to SQL 的理念。由于变化很大，版本 2 和 3 已被跳过。通过此版本，添加了延迟加载，以便在访问属性时获取关系。在使用 SQL 数据定义语言（DDL）设计模型后，可以创建数据库。使用实体框架的两种模型现在是数据库优先或模型优先。可能添加的最重要功能是支持纯旧 CLR 对象（POCO），因此不再需要从基类 EntityObject 派生。

通过后续更新（例如实体框架 4.1、4.2），通过 NuGet 包添加了其他功能。这使得添加功能更快。实体框架 4.1 提供了代码优先模型，不再使用用于定义映射的 EDMX 文件。相反，所有映射都使用 C# 代码定义——要么使用特性，要么使用流畅 API 通过代码定义映射。

实体框架 4.3 添加了对迁移的支持。通过此功能，可以使用 C# 代码定义对数据库架构的更新。可以从使用数据库的应用程序自动应用数据库更新。

- **实体框架 5**—实体框架 5 的 NuGet 包同时支持 .NET Framework 4.5 和 .NET Framework 4.0 应用程序。然而，实体框架 5 的许多功能仅在 .NET Framework 4.5 上可用。实体框架仍然基于随 .NET Framework 4.5 安装在系统上的类型。此版本的新增功能包括性能改进以及对新 SQL Server 功能的支持，例如空间数据类型，并且在与 .NET Framework 4.0 应用程序一起使用时，其中许多功能不可用。

- **实体框架 6**—实体框架 6 解决了实体框架 5 的一些问题，后者部分是系统上安装的框架的一部分，部分通过 NuGet 扩展提供。现在，实体框架的完整代码已移至 NuGet 包。为了避免冲突，使用了新的命名空间。在将应用程序移植到新版本时，必须更改命名空间。

- **实体框架核心版（EF Core）**—此版本的实体框架获得了新名称，是对实体框架的完全重写。EF Core 不仅在 Windows 上可用，还在 Linux 和 Mac 上可用。它同时支持关系数据库和 NoSQL 数据存储。

本书涵盖实体框架核心版 2.0。此版本不再支持使用 CSDL、SSDL 和 MSL 的 XML 文件映射。现在仅支持代码优先——即实体框架 4.1 添加的模型。代码优先并不意味着数据库不能先存在。你可以先创建数据库，也可以纯粹从代码定义数据库；这两种选项都可行。

> 注意 代码优先这个名称有些误导。使用代码优先时，可以先创建代码，也可以先创建数据库。最初，在代码优先的测试版中，名称是代码仅。由于其他模型选项的名称中都包含 First，因此代码仅的名称也随之更改了。

实体框架核心版 1.0 不支持实体框架 6 提供的所有功能。实体框架核心版 2.0 赶上了进度，但仍不支持实体框架 6 的所有功能。然而，它也具有一些实体框架 6 没有的新功能。

你只需注意自己使用的是哪个版本的实体框架。继续使用实体框架 6 有很多正当理由，但在非 Windows 平台上使用 ASP.NET Core、将实体框架与通用 Windows 平台一起使用、使用 Xamarin 以及使用非关系数据存储，都需要使用 EF Core。

本章将向你介绍 EF Core。它从读取和写入 SQL Server 信息的简单模型开始。稍后，将添加关系，并向你介绍更改跟踪器以及写入数据库时的冲突处理。使用迁移创建和修改数据库架构是本章的另一重要部分。

> 注意 本章使用 Books 数据库。此数据库包含在 www.wrox.com 的代码示例下载中。示例中使用的其他数据库是从代码创建的。

## 介绍 EF Core

第一个示例使用单个 Book 类型，并将此类型映射到 SQL Server 数据库中的 Books 表。你将记录写入数据库，然后读取、更新和删除它们。

使用第一个示例，你可以先创建数据库，也可以让应用程序创建数据库。要先创建数据库，可以使用 Visual Studio 2017 的一部分 SQL Server 对象资源管理器。选择数据库实例 (localdb)\MSSQLLocalDB。此数据库随 Visual Studio 的安装一起安装。在树形视图中单击“数据库”节点，然后选择“添加新数据库”。示例数据库 WroxBooks 只有一个名为 Books 的表。

你可以通过在 WroxBooks 数据库中选择“表”节点，然后选择“添加新表”来创建 Books 表。使用图 26-1 所示的设计器，或在 T-SQL 编辑器中输入 SQL DDL 语句，可以创建 Books 表。以下代码片段显示了创建表的 T-SQL 代码。单击“更新”按钮后，你可以将更改提交到数据库。

```
CREATE TABLE [dbo].[Books] (
    [BookId] INT IDENTITY(1, 1) NOT NULL,
    [Title] NVARCHAR(50) NOT NULL,
    [Publisher] NVARCHAR(25) NULL,
    CONSTRAINT [PK_Books] PRIMARY KEY CLUSTERED ([BookId] ASC)
)
```

![](img/f39ef1cbdb002552be11a83e02969baf_842_0.png)

## 图 26-1

本章中使用的示例应用程序都是 .NET Core 控制台应用程序，并使用以下 NuGet 依赖项和命名空间：

## 依赖项

- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore.SqlServer
- Microsoft.EntityFrameworkCore.Design
- Microsoft.Extensions.DependencyInjection
- Microsoft.Extensions.Logging.Console

## 命名空间

- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore.ChangeTracking
- Microsoft.EntityFrameworkCore.Diagnostics
- Microsoft.EntityFrameworkCore.Infrastructure
- Microsoft.EntityFrameworkCore.Metadata.Builders
- Microsoft.Extensions.DependencyInjection
- Microsoft.Extensions.Logging
- System
- System.Collections.Generic

