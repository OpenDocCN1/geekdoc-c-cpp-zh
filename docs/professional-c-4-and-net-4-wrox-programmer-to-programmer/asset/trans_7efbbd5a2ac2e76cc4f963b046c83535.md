

使用 LINQ，你现在创建的查询成为 .NET Framework 中与你习惯的其他一切并列的头等公民。当你处理数据存储的查询时，你会很快意识到它们现在的工作方式和表现，就好像它们是系统中的类型一样。这意味着你现在可以使用任何 .NET 兼容语言，像从未有过的那样查询底层数据存储。

> 第 11 章“语言集成查询”介绍了 LINQ。

图 56-1 显示了 LINQ 在数据查询中的位置。

![](img/70ec1e507fa16a933b9a183760a019c9_1793_0.png)

图 56-1

查看图示，你可以看到，根据你在应用程序中要处理的底层数据，存在不同类型的 LINQ 功能。从列表中，你会发现以下 LINQ 技术：

- LINQ to Objects
- LINQ to DataSets
- LINQ to SQL
- LINQ to Entities
- LINQ to XML

作为开发人员，你会获得类库，这些类库提供对象，使用 LINQ 可以像查询任何其他数据存储一样查询这些对象。对象实际上只不过是存储在内存中的数据。事实上，你的对象本身可能正在查询数据。LINQ to Objects 正是为此而生。

LINQ to SQL（本章重点）、LINQ to Entities 和 LINQ to DataSets 提供了查询关系数据的方法。使用 LINQ，你可以直接针对数据库进行查询，甚至可以针对数据库公开的存储过程进行查询。图示中的最后一项是使用 LINQ to XML 查询 XML 的功能（此主题在第 33 章“操作 XML”中介绍）。让 LINQ 令人兴奋的重大之处在于，你查询的对象几乎无关紧要，因为你的查询会非常相似。

## 使用 Visual Studio 2010 的 LINQ to SQL

特别是 LINQ to SQL，它是一种针对 SQL Server 数据库提供强类型接口的方法。你会发现 LINQ to SQL 提供的方法是目前查询 SQL Server 最简单的方法。它不仅仅是关于查询数据库中的单个表。例如，如果你调用 Northwind 数据库的 Customers 表，并希望从同一数据库的 Customers 表中提取客户的特定订单，LINQ 将使用表之间的关系并代你生成查询。LINQ 将查询数据库并加载数据，供你在代码中使用（同样是强类型）。

重要的是要记住，LINQ to SQL 不仅用于查询数据，你还可以执行所需的 Insert/Update/Delete 语句。

你还可以与整个过程交互，并自定义执行的操作，以将自己的业务逻辑添加到任何 CRUD 操作（创建/读取/更新/删除）中。

Visual Studio 2010 在 LINQ to SQL 中发挥着重要作用，因为你会发现一个广泛的用户界面，允许你设计将要使用的 LINQ to SQL 类。

下一节将重点介绍如何设置第一个 LINQ to SQL 实例，并从 Northwind 数据库的 Products 表中提取项。

### 调用 Products 表

作为使用 LINQ to SQL 的示例，本节首先从 Northwind 数据库中调用一个单表，并使用它将结果填充到屏幕上。

首先，创建一个控制台应用程序（使用 .NET Framework 4），并将 Northwind 数据库文件添加到此项目中（Northwind.mdf）。

> 以下示例使用 Northwind.mdf SQL Server Express 数据库文件。要获取此数据库，请搜索“Northwind and pubs Sample Databases for SQL Server 2000”。你可以在 http://www.microsoft.com/en-us/download/details.aspx?displaylang=en&id=23654-6490-SDM2&displaylang=en 找到此链接。下载后，你会在 C:\SQL\Samples 文件夹中找到 Northwind.mdf 文件。示例数据库目录。要将此数据库添加到应用程序中，请右键单击你正在使用的解决方案，然后选择“添加现有项目”。从提供的对话框中，你可以浏览到刚刚安装的 Northwind.mdf 文件的位置。如果在获取数据库权限方面遇到问题，请从 Visual Studio 服务器资源管理器为该文件创建数据连接，系统会要求将你设置为数据库的相应用户。VS 将代你进行相应更改，以便此操作得以完成。

默认情况下，在 Visual Studio 2010 中创建 .NET Framework 4 提供的许多应用程序类型时，你会注意到已经有适当的引用可用于使用 LINQ。创建控制台应用程序时，代码中会出现以下 using 语句：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
```

由此可见，所需的 LINQ 引用已就位。

### 添加 LINQ to SQL 类

下一步是添加 LINQ to SQL 类。使用 LINQ to SQL 时，你会发现的一大优势是 Visual Studio 2010 出色地简化了此过程。Visual Studio 提供了一种名为 O/R 设计器的对象关系映射设计器，允许你以可视化方式设计对象到数据库的映射。

要开始此任务，请右键单击解决方案，然后从提供的菜单中选择“添加新项”。在“添加新项”对话框的项目中，你会发现“LINQ to SQL 类”是一个选项。图 56-2 展示了此过程。

![](img/70ec1e507fa16a933b9a183760a019c9_1795_0.png)

图 56-2

由于此示例使用 Northwind 数据库，请将文件命名为 Northwind.dbml。单击“添加”按钮，你会发现此操作为你创建了几个文件。图 56-3 显示了添加 Northwind .dbml 文件后的解决方案资源管理器。

此操作向你的项目添加了多项内容。已添加 Northwind.dbml 文件，其中包含两个组件。由于添加的 LINQ to SQL 类使用 LINQ，因此还为你添加了以下引用：System.Core、System.Data.DataSetExtensions、System.Data.Linq 和 System.Xml.Linq。

### 介绍 O/R 设计器

当你将 LINQ to SQL 类（Northwind.dbml 文件）添加到项目时，IDE 中出现的另一大新增功能是 .dbml 文件的可视化表示。新的 O/R 设计器将作为 IDE 中文档窗口内的选项卡出现。图 56-4 显示了首次启动 O/R 设计器时的视图。

![](img/70ec1e507fa16a933b9a183760a019c9_1796_0.png)

图 56-4

O/R 设计器由两部分组成。第一部分用于数据类，可以是表、类、关联和继承。在此设计图面上拖放此类项目，将为你提供可处理对象的可视化表示。第二部分（右侧）用于方法，这些方法映射到数据库中的存储过程。

在 O/R 设计器中查看 .dbml 文件时，Visual Studio 工具箱中还会提供一组对象关系设计器控件。图 56-5 展示了工具箱。

![](img/70ec1e507fa16a933b9a183760a019c9_1796_1.png)

图 56-5

### 创建 Product 对象

在此示例中，你要处理 Northwind 数据库中的 Products 表，这意味着你需要创建一个 Products 表，使用 LINQ to SQL 将其映射到该表。完成此任务只需从 Visual Studio 中的服务器资源管理器对话框打开数据库中包含的表视图，然后将 Products 表拖放到 O/R 设计器的设计图面上即可。此操作的结果如图 56-6 所示。

![](img/70ec1e507fa16a933b9a183760a019c9_1797_0.png)

图 56-6

执行此操作后，一堆代码会代你添加到 .dbml 文件的设计器文件中。这些类将为你提供对 Products 表的强类型访问。要演示这一点，请将注意力转向控制台应用程序的 Program.cs 文件。以下显示了此示例所需的代码：

```
using System;
using System.Linq;

namespace ConsoleApplication1
{
    class Class1
    {
        static void Main(string[] args)
        {
            NorthwindDataContext dc = new NorthwindDataContext();

            var query = dc.Products;

            foreach (Product item in query)
            {
                Console.WriteLine("{0} {1} {2}",
                    item.ProductID, item.ProductName, item.UnitsInStock);
            }
            Console.ReadLine();
        }
    }
}

