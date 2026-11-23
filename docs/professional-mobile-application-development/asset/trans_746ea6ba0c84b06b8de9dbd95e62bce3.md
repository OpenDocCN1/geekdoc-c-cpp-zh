

```
<order>
    <item price="50" currency="USD" name="metal gear" />
    <item price="25" currency="USD" name="plastic gear" />
</order>
```

以下 XQuery 返回总和：

```
sum(doc('orders.xml')/order/item/@price)
```

用于测试或学习 XQuery，一个方便的在线沙箱是：http://basex.org/products/live-demo/.

## JavaScript 对象表示法 (JSON)

JSON 创建于 2001 年，并于 2005 年由 Yahoo 开始使用。JSON 规则少、基本类型少，且易于人类阅读。JSON 架构支持文档验证，但此功能很少使用。JSON 是系统间传输数据的绝佳格式，因为它简单、基于文本且自描述。

一个人可以用 JSON 这样表示：

```
{
    firstName : "David",
    lastName : "Smith"
}
```

需要注意的一点是 JSON 中日期的表示方式。没有日期的基本类型，也没有表示日期的标准方式。建议使用国际标准化组织 8601 格式表示日期。在 ISO-8601 中，日期如下所示：1997-07-16T19:20:30.45+01:00。使用 ISO-8601 表示日期可以保持其可读性，确保编程语言能够解析它们，并保留时区信息。

将 ISO-8601 作为项目的默认数据交换格式是个好主意。使用 JSON 将减少处理序列化问题所花费的时间。

## 传输非文本数据

JSON 和 XML 都会创建人类可读的文本文档。如果服务需要传输或接收图像、视频或 PDF 文档（例如金融服务的支票图像或公共安全服务的视频片段），会发生什么情况？这种非文本数据称为二进制数据。以文本形式传输二进制数据时，需要对其进行 Base64 编码，以便与其余数据一起表示。Base64 编码有两个缺点。首先，文本表示的大小会增加 33%。其次，发送方和接收方都需要额外的处理开销来对 Base64 数据进行编码或解码以转换为二进制，反之亦然。

## 创建示例 Web 服务

在讨论了创建可使用 Web 服务背后的技术之后，本节展示了如何在 Linux Apache PHP 环境中创建可使用的 Web 服务，以及 Microsoft .NET 堆栈上的三种不同服务交付技术：WCF、OData 和 ASP.NET MVC。

## 使用 Microsoft 堆栈

.NET 平台拥有多种技术，可轻松创建可使用的 Web 服务。本节将演示如何创建服务运行所需的数据库和示例数据。本节其余部分展示了如何使用三种 .NET 技术创建服务：WCF、OData 和 MVC。

## 创建数据存储

本节后面的 WCF、OData 和 MVC 演示都假设已执行本节中的数据库脚本。

示例服务将公开一个包含两个表的简单数据模型：Leagues 和 DerbyNames。Gravity Works 的一些员工是 Roller Derby 爱好者。他们注意到选手们有有趣的名字，并决定他们的信息（公开可用）将是一个很好的示例服务。

| Derby 名称 | 联赛 |
| :--- | :--- |
| Derby 名称 ID | 联赛 ID |
| 名称 | 联赛名称 |
| 号码 | URL |
| 添加日期 | 州/省 |
| 联赛 | 国家代码 |

图 3-1 显示了脚本将创建的表的数据库图。

打开 SQL Server Management Studio 2008，连接到计算机上运行的本地 SQL Server 实例。打开一个新查询窗口并运行 SQL-Server-Create-Derby-Database.sql（此书的完整 SQL 脚本可在 http://www.wrox.com 的下载部分找到）以创建表并插入其余演示所用的数据。

图 3-1：数据库图

运行脚本后，SQL Server Management Studio 将显示“查询执行成功。”本节中的演示使用此数据库来检索数据。

## 使用 Windows 通信基础

Windows 通信基础 (WCF) 是一个 .NET Framework 库，专为开发人员设计，用于为软件创建通信终结点。Web 服务是软件通信终结点，因此表面上看，WCF 似乎是创建可使用 Web 服务的理想选择。不幸的是，WCF 旨在支持大量通信场景，这一广泛的功能集引入了大量 Web 服务不必要的复杂性。例如，WCF 支持可靠会话、事务、TCP、命名管道、Microsoft 消息队列、活动跟踪和 Windows 管理规范。

本演示假设已安装以下软件：

- ASP.NET 4.0
- Visual Studio 2010
- IIS 7.5
- Microsoft SQL Server 2008 R2

- 1. 打开 Visual Studio，选择“文件” > “新建项目”以创建新项目。
- 2. 在新建项目模板选择屏幕中，打开 Visual C# 节点并选择 WCF 节点。
- 3. 从显示的 WCF 项目类型中，选择 WCF 服务应用程序。如果未显示该项目类型，请确保对话框顶部的筛选器设置为 .NET Framework 4。
- 4. 将项目名称设置为 DerbyNamesService 并单击“确定”，如图 3-2 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_73_0.png)

图 3-2：新建 WCF 服务应用程序

为了方便数据库访问，本演示使用 LINQ to SQL。LINQ to SQL 是随 .NET Framework 提供的对象关系映射器技术。使用 LINQ 需要对 System.Data.Linq 添加额外的项目引用。

要添加引用，请右键单击 DerbyNamesService 项目的引用节点，并选择“添加引用”。

在“添加引用”对话框中，找到 System.Data.Linq 并单击“添加”按钮，如图 3-3 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_74_0.png)

图 3-3：添加引用对话框

添加 System.Data.Linq 引用后，需要创建一个类来访问数据。为此，请右键单击 DerbyNamesService 项目，并选择“添加” -> “新建项”，如图 3-4 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_74_1.png)

图 3-4：添加新项

在“添加新项”对话框中，选择“类”，将其命名为 DerbyContext，并单击“添加”按钮，如图 3-5 所示。

![](img/a2ee65fa12dec630c30eee1873b57f84_75_0.png)

图 3-5：添加新类

DerbyContext 类将提供数据。要将数据表示为 .NET 对象，请添加两个更多代码文件：DerbyNames 和 Leagues。DerbyNames 类将包含 derby 选手的信息。使 DerbyNames.cs 文件包含以下代码：

```
using System;
using System.Data.Linq.Mapping;

namespace DerbyNamesService
{
    [Table]
    public class DerbyNames
    {
        [Column(IsPrimaryKey = true)]
        public int DerbyNameId;

        [Column]
        public string Name;

        [Column]
        public string Number;
        [Column]
        public DateTime? DateAdded;
        [Column]
        public string League;
    }
}
```

Leagues 类将包含关于 derby 联赛的信息，例如联赛名称。使 Leagues.cs 文件包含以下代码：

```
using System.Data.Linq.Mapping;

namespace DerbyNamesService
{
    [Table]
    public class Leagues
    {
        [Column(IsPrimaryKey=true)]
        public int leagueId;
        [Column]
        public string LeagueName;
        [Column]
        public string URL;
        [Column]
        public string StateProvince;
        [Column]
        public string CountryCode;
    }
}
```

DerbyContext 将是 DerbyService 类访问数据库的类。修改 DerbyContext.cs 代码以包含以下代码：

```
using System.Data.Linq;
using DerbyNamesService;

namespace DerbyNamesService
{
    public class DerbyContext : DataContext
    {
        public Table<DerbyNames> DerbyNames;
        public Table<Leagues> Leagues;
        public DerbyContext()
            : base("Data Source=.\\Initial Catalog=DerbyNames; User Id=webuser;Password=webuser;")
        {
        }
    }
}
```

