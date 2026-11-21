

## Visual Studio 2015 安装程序

![](img/71238040e6ebdb807ff663de9d2d2b61_884_0.png)

## 如何安装 Visual Studio 2015

- 1. 插入 Visual Studio DVD，安装程序将自动启动。或者，挂载下载的 Visual Studio 磁盘映像，然后运行安装程序。
- 2. 若要安装用于 C# 和 VB 桌面及 Web 开发的默认功能，请选择“默认”选项。若要自定义要安装的功能，请选择“自定义”选项。
- 3. 查看许可条款和隐私声明，然后单击“安装”按钮（默认）或“下一步”按钮（自定义）。
- 4. 如果选择了“自定义”选项，可以在显示的下一页中添加或删除功能。
- 5. 当显示“安装完成”页面时，可以单击“立即重启”按钮重启计算机并完成安装。

## Visual Studio 2015 Community 版的差异

- • 由于此版本是免费的，只能从 Microsoft 网站下载。
- • 此版本不提供所有相同的自定义功能。

## 注意

- • Visual Studio 2015 安装程序不仅安装 Visual Studio，还安装 .NET Framework 4.6 和 SQL Server 2014 Express LocalDB。

## 如何使用 MMABooks 数据库

在本书第 4 节中，你学习了如何开发与数据库数据交互的应用程序。该节中的书籍应用程序使用名为 MMABooks 的数据库，该数据库使用 SQL Server 2014 的一个版本，即 SQL Server 2014 Express LocalDB。此版本的 SQL Server 专为开发人员设计，无需任何管理。它让你创建应用程序，在运行应用程序时自动启动数据库引擎并将数据库附加到服务器。此外，它会随 Visual Studio 2015 自动安装。

图 A-3 总结了使用 SQL Server Express LocalDB 与 MMABooks 数据库的技术。为此，你可以启动数据源配置向导，创建指向下载中包含的数据库文件的连接，如第 18 章所示。然后，当系统询问是否要将数据库文件添加到项目时，可以单击“是”按钮，连接字符串将相应调整。或者，如果你正在编写自己的数据访问代码，可以如第 20 章所示创建连接字符串。

当然，你也可以将 MMABooks 数据库与 SQL Server 2014 的其他版本一起使用。例如，如果你的 PC 上已经安装了 SQL Server 2014 Express，可以将该数据库与该服务器一起使用。否则，可以如本图所示安装并使用 SQL Server Express。SQL Server 2014 Express 版是免费的，并提供 SQL Server 2014 完整版的所有功能。

虽然使用 SQL Server Express 不需要了解其工作原理的太多内容，但你应该知道，运行安装程序时，它会创建一个与计算机名称相同并追加 SQLEXPRESS 的 SQL Server 实例。例如，我系统上的 SQL Server 副本名为 ANNE-PC-2014\SQLEXPRESS。安装并启动此服务器后，你可以创建由服务器管理的数据库。然后，可以使用生成的服务器名称或名称 localhost\SqlExpress 从 C# 应用程序连接到这些数据库。这里，localhost 表示数据库服务器正在与应用程序运行在同一台 PC 上。

要创建 MMABooks 数据库，可以运行名为 create_database.bat 的批处理文件，该文件存储在 C:\Murach\C# 2015\Database 目录中，如图 A-1 所述，在下载并安装本书文件时使用。此批处理文件运行名为 create_database.sql 的 SQL Server 脚本，该脚本创建 MMABooks 数据库并将其附加到计算机上运行的 SQL Server Express 数据库服务器。

但是请注意，如果系统上的数据库服务器名称不是计算机名称追加 SQLEXPRESS，我们提供的批处理文件将无法工作。但你可以轻松修改它使其正常工作。为此，只需在记事本等文本编辑器中打开该文件。这样，你将看到带有此服务器规范的单个命令：

```
sqlcmd -S localhost\SqlExpress -E /i create_database.sql
```

然后，可以将此规范更改为服务器的名称。

## 如何将数据库与 SQL Server 2014 Express LocalDB 一起使用

- • MMABooks 数据库文件（MMABooks.mdf 和 MMABooks_log.ldf）包含在本书中使用此数据库的每个应用程序中。
- • 若要在自己的应用程序中使用 MMABooks 数据库，可以如第 18 章图 18-3 所示添加到数据库文件的连接。然后，当系统询问是否要将数据库添加到项目时，可以单击“是”按钮。
- • 如果正在为应用程序编写自己的数据访问代码，可以创建如第 20 章所示的连接字符串。
- • MMABooks.mdf 和 MMABooks_log.ldf 文件存储在 C:\Murach\C# 2015\Database 和 C:\C# 2015\Database 目录中，如图 A-1 所述，在下载并安装本书文件时使用。

## 如何将数据库与 SQL Server 2014 Express 一起使用

- • 若要将 MMABooks 数据库与 SQL Server Express 一起使用，必须先创建它。为此，可以使用 Windows 资源管理器导航到 C:\Murach\C# 2015\Database 目录并双击 create_database.bat 文件。这将运行 create_database.sql 文件，该文件创建数据库对象并将行插入每个表中。
- • create_database.sql 文件首先会在 MMABooks 数据库已存在时将其删除。这样，如果需要，可以使用它重新创建数据库并还原原始数据。
- • 创建 MMABooks 数据库时，MMABooks.mdf 和 MMABooks_log.ldf 文件将创建并存储在 SQL Server 实例的默认数据目录中。对于 SQL Server 2014，该目录为 C:\Program Files\Microsoft SQL Server\MSSQL12.SQLEXPRESS\MSSQL\DATA。
- • 若要定义到 MMABooks 数据库的连接，可以使用服务器名称 localhost\SqlExpress 或由计算机名称后跟 \SqlExpress 组成的名称。

## 如何安装和使用 SQL Server 2014 Express

- • 若要安装 SQL Server 2014 Express，可以从 Microsoft 网站免费下载其安装文件，然后运行该文件。
- • 安装 SQL Server Express 时，可以指定是否希望它在每次启动 PC 时自动启动。要启动或停止此服务或更改其启动模式，请启动 SQL Server 配置管理器（开始→所有程序→Microsoft SQL Server 2014→配置工具→SQL Server 2014 配置管理器），在右窗格中选择服务器，并使用工具栏中的按钮。

## 注意

- • SQL Server 2014 Express LocalDB 会随 Visual Studio 2015 自动安装，因此使用它无需进行设置。

## 索引

- - 运算符，104, 105
  - 与日期和时间一起使用，266, 267
- -= 运算符，106, 107
- -- 运算符，104, 105
- ! 运算符，140, 141
- != 运算符，138, 139
  - 与日期和时间一起使用，266, 267
- % 运算符，104, 105
- %= 运算符，106, 107
- & 运算符，140, 141
- && 运算符，140, 141
- * 运算符，104, 105
- *= 运算符，106, 107
- / 运算符，104, 105
- /*（分隔注释），74, 75
- //（单行注释），74, 75
- /= 运算符，106, 107
- ? 运算符，238, 239
- ?? 运算符，128, 129
- @（逐字字符串常量），116, 117
- \" 转义序列，116, 117
- \\ 转义序列，116, 117
- \n 转义序列，116, 117
- \r 转义序列，116, 117
- \t 转义序列，116, 117
- | 运算符，140, 141
- || 运算符，140, 141
- + 运算符，104, 105
  - 重载，424, 425, 426, 427
  - 字符串连接，114, 115
  - 与日期和时间一起使用，266, 267
- ++ 运算符，104, 105
- += 运算符，106, 107
  - 用于字符串连接，114, 115
  - 用于连接事件，176, 177
- < 运算符，138, 139
  - 与日期和时间一起使用，266, 267
- <= 运算符，138, 139
  - 与日期和时间一起使用，266, 267
- = 运算符，106, 107
- == 运算符，138, 139
  - 重载，424, 425, 428, 429
  - 与日期和时间一起使用，266, 267
- > 运算符，138, 139
  - 与日期和时间一起使用，266, 267
- >= 运算符，138, 139
  - 与日期和时间一起使用，266, 267

## A

- 绝对路径，712, 713
- 抽象类，470, 471
- abstract 关键字，470, 471
- 抽象方法，470, 471
- 抽象属性，470, 471
- AcceptButton 属性（Form 类），47, 48, 49
- 访问键，48, 49
- 访问修饰符，366, 367
  - internal，394, 395, 448, 449
  - private，372, 373
  - protected，448, 449
  - public，372, 373
  - virtual，448, 449
- 访问器（属性），374, 375
- 操作查询，650, 651
- 活动文件列表，24, 25
- ActiveMdiChild 属性（Form 类），810, 811, 812, 813
- Add 方法
  - DateTime 结构，266, 267
  - 实体集合，774, 775
  - Items 集合，290, 291, 292, 293
  - List<> 类，244, 245
  - Parameters 集合（SqlCommand 类），646, 647
  - SortedList<> 类，248, 249
- AddDays 方法（DateTime 结构），266, 267
- AddHours 方法（DateTime 结构），266, 267
- AddMinutes 方法（DateTime 结构），266, 267
- AddMonths 方法（DateTime 结构），266, 267
- AddNew 方法（BindingSource 类），606, 607
- AddSeconds 方法（DateTime 结构），266, 267
- AddWithValue 方法（Parameters 集合，SqlCommand 类），646, 647
- AddYears 方法（DateTime 结构），266, 267
- ADO.NET（Active Data Objects .NET），546-557
  - 创建对象，556, 557
  - 断开连接的体系结构，548, 549, 550, 551
  - 错误，586, 587
- ADO.NET 数据提供程序（Entity Framework），754, 755
- 聚合值，650, 651
- 代码对齐，72, 73
- Alignment 属性（DataGridView 列），624, 625
- Alt 键组合（创建），48, 49
- And 运算符，140, 141
- 注释（代码编辑器），84, 85
- 匿名方法（与委托和事件一起使用），422, 423
- 匿名类型，734, 735
- API（应用程序编程接口），530, 531

