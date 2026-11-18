

安装程序。你只需打开安装程序，单击 Visual Studio 2022 实例旁边的 **修改** 按钮，并选择安装 **数据存储和处理** 工作负载，如图 5.1 所示：

![](img/265a42bff2d6586a2228a1507e329219_138_0.png)

图 5.1: 安装数据存储和处理工作负载

安装完成后，我们将能够通过从 **视图** 选项卡中选择 **SQL Server 对象资源管理器** 选项来访问 SQL Server，如图 5.2 所示：

![](img/265a42bff2d6586a2228a1507e329219_138_1.png)

图 5.2: 访问 SQL Server 对象资源管理器

这就是你开始使用 EF7 所需的一切。现在，我们将了解如何在代码中使用 EF7。我们将从应用其一项最强大的功能开始——能够纯粹从代码创建全新数据库。这被称为 **代码优先方法**。

## EF7 中的代码优先方法

代码优先方法不仅能让你从代码创建完整的数据库，还允许你使用初始数据填充数据库。现在，我们将介绍在应用程序中设置 Entity Framework 所需的步骤，使其自动为你生成数据库，然后用一些数据填充它。我们将从 EF7 基础知识开始。

## 添加 Entity Framework 代码

Entity Framework 常用于 ASP.NET Core 模型-视图-控制器 (MVC) 应用程序中。我们将在第 6 章：.NET 上的 Web 应用程序类型 中详细介绍此类应用程序。但是，目前，我们将通过执行以下命令创建一个带有数据库访问功能的 MVC Web 应用程序：

```
dotnet new mvc -o MvcDataApp
```

接下来，我们将进入 MvcDataApp 项目文件夹并运行以下命令来安装包含 EF7 诊断的 NuGet 包。或者，你可以通过 IDE 的 GUI 安装此包。

```
dotnet add package Microsoft.AspNetCore.Diagnostics.EntityFrameworkCore
```

接下来，我们将安装以下 NuGet 包，其中包含 SQL Server 的 Entity Framework 提供程序：

```
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
```

现在，我们准备好添加将表示数据库表的对象了。我们将使用之前在介绍数据库规范化时描述过的同一工厂管理解决方案。

## 添加实体对象

我们将添加的第一个对象将表示 Jobs 表中的一个条目。要添加该对象，我们将把 Job.cs 文件添加到项目的 Models 文件夹中，并用以下代码填充它：

```
using System.ComponentModel.DataAnnotations.Schema;

namespace MvcDataApp.Models;

public record Job
{
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int JobId { get; set; }
    public string JobTitle { get; set; }
    [Column(TypeName = "decimal(8, 2)")]
    public decimal Compensation { get; set; }
    public ICollection<Employee> Employees { get; set; }
}
```

我们使用 record 作为基础类型。此关键字已在 C# 10 中添加。它类似于类，但主要设计用于表示数据库记录。但是，使用类也可以使代码正常工作。

此代码包含一些我们添加的特性属性，用于演示 EF7 的功能。第一个是 **DatabaseGeneratedAttribute**，我们将其放置在 **JobId** 属性上方。此属性并非严格必要，因为根据命名约定，该属性将被识别为主键标识列。但我们将其放在那里是为了演示如何将任意列标记为主键标识。

SQL Server 中的 decimal 数据类型要求精度和小数位数。精度是我们允许存储的总位数。小数位数是小数点后可以有的位数。为了指定此信息，我们添加了 **Column** 特性。

Entity Framework 对象将一对多关系表示为集合。在我们的例子中，由于 **Job** 实体与 **Employee** 记录之间存在一对多关系，因此我们在 Job 记录中有一个 **Employee** 对象集合。

接下来，我们将添加员工记录的定义。我们将再次将 **Employee.cs** 文件放入 **Models** 文件夹，并用以下代码填充它：

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace MvcDataApp.Models;

public record Employee
{
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int EmployeeId { get; set; }
    [StringLength(20)]
    public string FirstName { get; set; }
    [StringLength(20)]
    public string LastName { get; set; }
    public DateTime DateOfBirth { get; set; }
    public DateTime StartDate { get; set; }
    public int JobId { get; set; }
    public Job Job { get; set; }
    public ICollection<Shift> Shifts { get; set; }

    [NotMapped]
    public string FullName => FirstName + " " + LastName;
}
```

在这里，我们添加了一些更有用的特性。**StringLength** 特性将在数据库列上添加约束，将其限制为特定数量的字符。**NotMapped** 特性添加到代码中可能有用但不应表示数据库列的属性上。

由于每个 Employee 实体只能与一个 Job 实体相关联，因此我们添加了一个单数 Job 属性。但是，由于 Employee 可以与多个 Shift 实体关联，因此我们有一个表示 Shift 实体集合的 Shifts 属性。

接下来，我们将带有以下内容的 Factory.cs 文件添加到 Models 文件夹中：

```
using System.ComponentModel.DataAnnotations.Schema;

namespace MvcDataApp.Models;

public record Factory
{
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int FactoryId { get; set; }
    public string FactoryName { get; set; }
    public string Location { get; set; }

    public ICollection<Shift> Shifts { get; set; }
}
```

最后，我们将添加表示 Shift 实体的以下对象：

```
using System.ComponentModel.DataAnnotations;
using System.ComponentModel.DataAnnotations.Schema;

namespace MvcDataApp.Models;

public record Shift
{
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int ShiftId { get; set; }
    [Range(1, 7)]
    public int WeekDay { get; set; }
    public TimeSpan StartTime { get; set; }
    public TimeSpan EndTime { get; set; }
    public int FactoryId { get; set; }
    public int EmployeeId { get; set; }

    public Employee Employee { get; set; }
    public Factory Factory { get; set; }
}
```

我们现在有表示之前描述的所有数据库表的实体对象。此类中的属性映射到 SQL 数据类型。我们还可以对这些数据类型应用其他约束，就像我们对 WeekDay 属性使用 Range 特性所做的那样。在我们的示例中，我们允许插入到相应整数列中的唯一值是 1 到 7 之间。

现在，我们需要让 Entity Framework 知道这些对象表示数据库表中的实体。为此，我们需要添加所谓的数据库上下文并对其进行注册。

## 添加数据库上下文

数据库上下文是派生自 Entity Framework DbContext 基类的自定义类。此类允许我们注册打算映射到数据库表的所有实体对象。

在我们的例子中，我们将把数据库上下文类命名为 FactoryManagerContext。要创建它，我们将在项目根文件夹内创建一个 Data 文件夹，并向其中添加 FactoryManagerContext.cs 文件，包含以下代码：

```
using Microsoft.EntityFrameworkCore;
using MvcDataApp.Models;

namespace MvcDataApp.Data;

public class FactoryManagerContext : DbContext
{
    public FactoryManagerContext(DbContextOptions<FactoryManagerContext>
options) : base(options)
    {
    }

    public DbSet<Employee> Employees { get; set; }
    public DbSet<Factory> Factories { get; set; }
    public DbSet<Job> Jobs { get; set; }
    public DbSet<Shift> Shifts { get; set; }
}
```

我们为之前添加的每种实体类型添加了一个 DbSet 属性。现在，我们需要注册此数据库上下文对象，并将其与 SQL Server 实例的特定连接字符串关联。我们将在 Program.cs 文件中执行此操作，该文件开头将具有以下内容：

```
var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddControllersWithViews();

var app = builder.Build();

CreateDbIfNotExists(app);

// Configure the HTTP request pipeline.
if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Home/Error");
    // The default HSTS value is 30 days. You may want to change this
    // for production scenarios, see https://aka.ms/aspnetcore-hsts.
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseStaticFiles();

app.UseRouting();

