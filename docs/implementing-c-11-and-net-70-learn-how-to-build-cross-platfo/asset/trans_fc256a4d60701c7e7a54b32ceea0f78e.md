

app.UseAuthorization();

app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

app.Run();

static void CreateDbIfNotExists(IHost app)
{
    using var scope = app.Services.CreateScope();
    var services = scope.ServiceProvider;
    try
    {
        var context = services.GetRequiredService<FactoryManagerContext>();
        DbInitializer.Initialize(context);
    }
    catch (Exception ex)
    {
        var logger = services.GetRequiredService<ILogger<Program>>();
        logger.LogError(ex, "Failed to create the DB.");
    }
}

我们将首先将以下 using 语句添加到 Program.cs 文件中：

```
using Microsoft.EntityFrameworkCore;
using MvcDataApp.Data;
```

然后，我们将在 builder.Build() 之前的任何位置添加以下代码行：

```
builder.Services
    .AddDbContextFactory<FactoryManagerContext>(options =>
    options
    .UseSqlServer(builder
    .Configuration
    .GetConnectionString("DefaultConnection")));
builder.Services.AddDatabaseDeveloperPageExceptionFilter();
```

在此，我们已使用键为 **DefaultConnection** 的数据库连接字符串注册了数据库上下文。**AddDatabaseDeveloperPageExceptionFilter** 方法调用将通过将错误输出为 HTML 来帮助我们调试数据库设置中的任何错误。但是，在生产环境中使用此行是不良实践。

为了使数据库连接正常工作，我们需要将此条目添加到设置中。为此，我们将 **ConnectionStrings** 节添加到 **appsettings.json** 文件中，并在其中包含 **DefaultConnection** 条目。以下示例显示了使用内置 **LocalDB** 连接的 **appsettings.json** 文件的内容：

```
{
    "Logging": {
        "LogLevel": {
            "Default": "Information",
            "Microsoft.AspNetCore": "Warning"
        }
    },
    "AllowedHosts": "*",
    "ConnectionStrings": {
        "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=FactoryManager;Trusted_Connection=True;MultipleActiveResultSets=true"
    }
}
```

现在，我们已在应用程序中完全配置了 Entity Framework。接下来，我们将添加一些额外代码，以充分利用代码优先方法。

## 添加数据库创建脚本

如果我们对 Entity Framework 应用代码优先方法，则在首次启动应用程序时，将在连接字符串指定的位置生成数据库。为启用此功能，我们可以将 **DbInitializer** 类添加到 **Data** 文件夹中，并向其中添加以下内容：

```
using MvcDataApp.Models;

namespace MvcDataApp.Data;

public class DbInitializer
{
    public static void Initialize(FactoryManagerContext context)
    {
        context.Database.EnsureCreated();

        if (context.Jobs.Any())
        {
            return;
        }
    }
}
```

如果数据库不存在，Initialize 方法将创建一个数据库。这是通过在数据库上下文对象的 Database 属性上调用 EnsureCreated 方法来完成的。此外，如果 Jobs 表中已存在一些数据，此代码将退出。这样做是为了在我们已经执行过数据插入步骤时可以跳过这些步骤。

要添加数据插入步骤，我们需要向 Initialize 方法添加更多代码。由于这是一个相对较长的脚本，我们将分步添加。首先，我们将添加以下代码以向 Jobs 表添加一些条目：

```
var jobs = new Job[]
{
    new Job
    {
        JobTitle = "Manager",
        Compensation = 50000
    },
    new Job
    {
        JobTitle = "Laborer",
        Compensation = 25000
    }
};
foreach (var j in jobs)
{
    context.Jobs.Add(j);
}
context.SaveChanges();
```

在此，我们正在创建一个 `Job` 对象集合。然后，我们将它们中的每一个添加到数据库上下文的 Jobs 数据集中。然后，我们正在调用 `SaveChanges` 方法。

在准备插入数据后调用 `SaveChanges` 方法至关重要。这是执行将数据实际插入数据库的方法。在调用它之前，所有数据都将仅驻留在内存中。

接下来，我们将向 `Employees` 表添加一些数据：

```
var employees = new Employee[]
{
    new Employee
    {
        FirstName = "John",
        LastName = "Smith",
        DateOfBirth = DateTime.Parse("1992-10-01"),
        StartDate = DateTime.Parse("2020-09-01"),
        JobId = 1,
    },
    new Employee
    {
        FirstName = "Alexander",
        LastName = "Marshall",
        DateOfBirth = DateTime.Parse("1982-09-12"),
        StartDate = DateTime.Parse("2017-09-01"),
        JobId = 2,
    },
    new Employee
    {
        FirstName = "Michael",
        LastName = "Davidson",
        DateOfBirth = DateTime.Parse("1989-05-11"),
        StartDate = DateTime.Parse("2010-09-01"),
        JobId = 2,
    },
};
foreach (var e in employees)
{
    context.Employees.Add(e);
}
context.SaveChanges();
```

随后，我们将添加一些 **Factories** 实体：

```
var factories = new Factory[]
{
    new Factory
    {
        FactoryName = "Best Cookies",
        Location = "New York"
    }
};
foreach (var f in factories)
{
    context.Factories.Add(f);
}
context.SaveChanges();
```

然后，我们可以应用相同的原则来插入任意数量的 **Shifts** 数据，如以下示例所示：

```
var shifts = new Shift[]
{
    new Shift
    {
        WeekDay = 1,
        StartTime = new TimeSpan(9, 0, 0),
        EndTime = new TimeSpan(17, 0, 0),
        FactoryId = 1,
        EmployeeId = 1
    },
    new Shift
    {
        WeekDay = 2,
        StartTime = new TimeSpan(9, 0, 0),
        EndTime = new TimeSpan(17, 0, 0),
        FactoryId = 1,
        EmployeeId = 1
    },
};
foreach (var s in shifts)
{
    context.Shifts.Add(s);
}
context.SaveChanges();
```

请注意，我们并未手动插入标识列。这是因为数据库会自动为我们完成此操作。如果我们将数据插入到新创建的数据库中，则每个表中第一条记录的标识值将为 1。下一条将为 2，每条记录的标识值都将自动递增 1。我们的外键列值正是基于此原则。例如，由于我们只有两个 Job 实体，Employees 表中的 JobId 列只能具有值 1 和 2。

现在，我们只需添加一些代码，以便在应用程序启动时调用此脚本。为此，我们将首先向 Program.cs 文件添加以下方法：

```
static void CreateDbIfNotExists(IHost app)
{
    using var scope = app.Services.CreateScope();

    var services = scope.ServiceProvider;
    try
    {
        var context = services.GetRequiredService<FactoryManagerContext>();
        DbInitializer.Initialize(context);
    }
    catch (Exception ex)
    {
        var logger = services.GetRequiredService<ILogger<Program>>();
        logger.LogError(ex, "Failed to create the DB.");
    }
}
```

然后，我们将通过将 app 变量传递给它来调用此方法：

```
CreateDbIfNotExists(app);
```

现在，我们已准备好启动应用程序并查看数据库是如何生成的。

## 通过运行应用程序创建数据库

我们可以通过从控制台执行 dotnet run 命令或通过 IDE 来启动应用程序。由于我们尚未创建数据库，应预期会在控制台中看到各种 SQL 语句显示。然后，当应用程序启动并运行后，我们可以打开 SQL Server 对象资源管理器并查看新创建的数据库。图 5.3 显示了 **Jobs** 表中的数据应呈现的样子：

| JobId | JobTitle | Compensation |
|---|---|---|
| 1 | Manager | 50000.00 |
| 2 | Laborer | 25000.00 |

**图 5.3：** Jobs 表中的数据

图 5.4 演示了您应在 **Factories** 表中看到的内容：

| FactoryId | FactoryName | Location |
|---|---|---|
| 1 | Best Cookies | New York |

**图 5.4：** Factories 表中的数据

我们预期在 **Employees** 表中看到的数据如图 5.5 所示：

| EmployeeId | FirstName | LastName | DateOfBirth | StartDate | JobId |
|---|---|---|---|---|---|
| 1 | John | Smith | 01/10/1992 | 01/09/2020 | 1 |
| 2 | Alexander | Marshall | 12/09/1982 | 01/09/2017 | 2 |
| 3 | Michael | Davidson | 11/05/1989 | 01/09/2010 | 2 |

**图 5.5：** Employees 表中的数据

最后，具体取决于我们向 **Shifts** 表添加了哪些记录，其数据将类似于图 5.6 中所示的内容：

| ShiftId | WeekDay | StartTime | EndTime | FactoryId | EmployeeId |
|---|---|---|---|---|---|
| 1 | 1 | 09:00:00 | 17:00:00 | 1 | 1 |
| 2 | 3 | 09:00:00 | 17:00:00 | 1 | 1 |
| 3 | 5 | 09:00:00 | 17:00:00 | 1 | 1 |
| 4 | 4 | 09:00:00 | 17:00:00 | 1 | 1 |
| 5 | 5 | 09:00:00 | 17:00:00 | 1 | 1 |
| 6 | 1 | 09:00:00 | 17:00:00 | 1 | 2 |
| 7 | 2 | 09:00:00 | 17:00:00 | 1 | 2 |
| 8 | 3 | 09:00:00 | 17:00:00 | 1 | 2 |
| 9 | 4 | 09:00:00 | 17:00:00 | 1 | 2 |
| 10 | 5 | 09:00:00 | 17:00:00 | 1 | 2 |
| 11 | 1 | 09:00:00 | 17:00:00 | 1 | 3 |
| 12 | 2 | 09:00:00 | 17:00:00 | 1 | 3 |
| 13 | 3 | 09:00:00 | 17:00:00 | 1 | 3 |
| 14 | 4 | 09:00:00 | 17:00:00 | 1 | 3 |
| 15 | 5 | 09:00:00 | 17:00:00 | 1 | 3 |

**图 5.6：** Shifts 表中的数据

