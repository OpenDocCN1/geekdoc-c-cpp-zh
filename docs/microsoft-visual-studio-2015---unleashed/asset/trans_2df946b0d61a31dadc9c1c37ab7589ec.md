

(\localdb)\\ProjectsV12; 要获取服务器名称，(\localdb)\\ProjectsV12 并将默认连接字符串更新为 Server=(\localdb)\\ProjectsV12;。完成后，您的连接字符串应类似于图 17.20 顶部所示内容。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_784_0.png)

图 17.20 在 config.json 中创建数据库连接字符串。

- 2. 现在从“解决方案资源管理器”中打开 Startup.cs。请记住，这里是配置 ASP.NET 请求管道的位置。导航到 ConfigureServices 方法。您应该会看到对 services.AddEntityFramework() 的调用。该对象上有使用依赖注入在运行时添加其他依赖服务的方法。使用此调用来添加 CustomerDbContext 实例的注册，如下所示。

单击此处查看代码图片

```
services.AddEntityFramework()
    .AddSqlServer()
    .AddDbContext<ApplicationDbContext>(options =>
        options.UseSqlServer(Configuration
        ["Data:DefaultConnection:ConnectionString"]))
    .AddDbContext<CustomerDbContext>(options =>
        options.UseSqlServer(Configuration
        ["Data:DefaultConnection:ConnectionString"]));
```

## 使用 EF7 迁移创建数据库

现在您已定义到数据库的连接，需要实际创建数据库。您可以使用 SQL Server 对象资源管理器手动创建。也可以在 Visual Studio 中使用 EF7 迁移命令从模型生成数据库。您将看到这两种场景的示例。一些开发人员喜欢使用 SQL 工具手动创建数据库。另一些人则倾向于使用工具使数据库与模型保持同步。

首先，让我们看看如何使用 EF 迁移自动化数据库架构更新。为此，您将使用默认模板安装的 EntityFramework.Commands 包中的命令。您可以在“解决方案资源管理器”的 References 文件夹以及 project.json 中看到此包。在后者中，这些命令映射到 ef 变量。您将在命令窗口中使用它来生成迁移文件并执行它。

Commands 包使处理数据迁移（对象到实体映射）更加容易。但是，此 NuGet 包是可选的；您不需要使用它。此外，开发完成后无需部署它。相反，您可以将该包设置为开发时依赖项。

Visual Studio 还包含名为 DNVM（.NET 版本管理器）和 DNU（.NET 开发实用工具）的工具。这些是命令行工具，使用 EntityFramework.Commands 包来帮助您根据模型生成迁移代码。以下将指导您使用这些工具的命令从模型创建数据库：

### 注意

撰写本文时，EF7 代码处于测试版（beta 4）阶段。此外，支持工具也在开发中。本节将指导您了解撰写本文时可用的内容：基于模型创建和应用迁移的命令行方法。但是，这些工具也可能直接集成到 Visual Studio IDE 中。话虽如此，此命令行方法应仍按概述的方式运行。

- 1. 打开 VS2015 开发人员命令提示符（Windows 开始，VS 2015 开发人员命令提示符）。这将打开一个设置为使用 Visual Studio 命令行工具的命令窗口。

- 2. 开始之前，您需要在命令提示符中将活动目录更改为包含 project.json 文件的文件夹。在我们的示例中，您使用 cd 命令导航到项目文件夹。然后使用以下命令进入包含 project.json 的文件夹：

```
cd .\src\aspnet5appSample
```

- 3. 接下来，您需要使用 DNVM 为命令窗口添加 .NET 运行时。您可以使用 use 命令完成此操作。要查看可用运行时列表，请键入 dnvm list。要将运行时绑定到路径，请在提示符处使用以下命令（您的版本号应与 dnvm list 中找到的版本号匹配）：

```
dnvm use 1.0.0-beta4 coreclr
```

- 4. 继续之前，您可能还需要使用 DNU 还原 NuGet 包。您可以使用以下命令完成此操作：

```
dnu restore
```

- 5. 现在您已准备好执行命令来创建 EF7 迁移。您使用 DNX 工具和 ef 命令完成此操作。ef 命令在 project.json 的 Commands 下定义。它指向 EntityFramework.Commands。第一步是根据数据上下文对象生成迁移代码。以下命令可实现此目的。您可以看到，我们将迁移命名为 InitialSchema；迁移类将包含此名称。我们还明确指定要用作生成迁移代码基础的类（CustomerDbContext）（因为您的项目中可能不止一个）。

单击此处查看代码图片

```
dnx . ef migration add InitialSchema -c
CustomerDbContext
```

- 6. 成功后，返回 Visual Studio 并导航到项目的 Migrations 文件夹。您现在应该在文件夹中有两个新文件：一个以 _InitialSchema.cs 结尾；另一个名为 CustomerDbContextModelSnapshot.cs。

- 7. DNX 工具将使用这些类将此迁移应用到您的数据库。数据库连接将从您的项目文件 config.json 中获取。在命令窗口中输入以下 apply 命令。

单击此处查看代码图片

```
dnx . ef migration apply -c CustomerDbContext
```

现在您可以返回 Visual Studio 并打开数据库（视图，SQL Server 对象资源管理器）。您可能需要使用工具窗格窗口上的刷新按钮。然后您应该会看到 AspNet5Unleashed 数据库和 dbo.Customer 表。

此 EF7 迁移方法可用于使模型和数据库保持同步。对模型进行更改时，可以使用此处讨论的命令创建迁移脚本。然后可根据需要将这些脚本应用到各种环境，以部署数据库更改。

## 手动创建数据库

一些开发人员更喜欢使用脚本或工具本身生成脚本来手动创建数据库。Visual Studio 和 EF7 支持此场景。以下将指导您使用 Visual Studio 手动创建数据库：

- 1. 从“视图”菜单打开 SQL Server 对象资源管理器；导航到您的数据库和 Databases 文件夹。右键单击 Databases 文件夹并选择“添加新数据库”。将数据库命名为 AspNet5Unleashed。

- 2. 展开表示新创建数据库的节点。导航到 Tables 文件夹并右键单击它。选择“添加新表”。

- 3. 使用表设计器为 Customers 表创建字段。使用 T-SQL 脚本编辑器将表名更改为 Customer（单数）。

图 17.21 显示了表的示例外观。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_787_0.png)

图 17.21 使用数据库工具创建 AspNet5Unleashed 数据库和 Customer 表。

- 4. 右键单击 Id 属性并选择“属性”。将此主键设置为标识列，标识种子为 1，标识增量为 1。请参阅图 17.21 右侧作为示例。

- 5. 单击表设计器上的“更新”按钮以更新数据库。这将打开“预览数据库更新”对话框。如果一切看起来都正确，请单击“更新数据库”按钮提交更改。您应该能在“数据工具操作”窗口中看到更改正在进行。请注意，Visual Studio 会询问您是否要保存 .sql 脚本文件。对于大多数工作流来说，这不是必需的，因为如果需要，您随时可以重新生成该文件。

现在您应该已拥有一个数据库、一个数据上下文类以及一个表示数据模型的类。Entity Framework 也应已配置为连接到数据库并与其协作。下一步是编写控制器来处理客户数据和视图的请求。

## 开发控制器

ASP.NET 5 MVC 控制器处理对网站的用户请求。请记住，路由引擎使用 URL 约定将请求路由到控制器，再路由到控制器上的方法。例如，对 ./customer/edit/5 的请求默认将路由到 CustomerController.Edit(id) 方法；值 5 将作为 id 参数传递。

然后，控制器方法负责将请求连接到模型并返回相应的视图结果。例如，Edit(id) 方法可能会使用 DbContext（在上一节中创建）从数据库中查找特定客户。

