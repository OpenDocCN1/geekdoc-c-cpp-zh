

![](img/57f8685d8b653269d84a489497e4dd61_214_0.png)

### 图 7-9 数据库图

符号——连接两个表的线末端的键和无穷大符号——才是重要的)。

如图 7-9 所示，数据库图显示表、列和关系。您可以使用此窗口添加新表和关系。当要创建新表时，右键单击设计曲面，选择“添加表”，并使用可视化设计器配置表，如之前的示例所示。此设计器的有帮助之处在于，与我们之前用来完成同一任务的方法相比，创建外键关系更加容易。要创建外键关系，请单击子表中的外键列，将插入符号拖动到父表，并将插入符号放置在父表的主键上。创建完数据库图后，VS 会提示输入图名称；您可以输入所选名称并单击“确定”以保存图。

数据库图的其他功能包括导航、打印和多个图。当数据库图大于屏幕大小时，请单击数据库图右下角带有四个箭头的符号，并移动鼠标以快速浏览文档。如果要获取图的永久副本，请右键单击并复制到剪贴板，或选择“文件 | 打印”。您还可以向“数据库图表”文件夹添加多个图，以便为您提供多个不同的视图。

除了表和图之外，您还可以添加数据库视图、存储过程、函数、同义词、类型和程序集。这些数据库项目中的大多数用于高级场景，但了解存储过程很重要，我们将在下一部分介绍。

## 添加存储过程

存储过程是用 SQL 编写并作为数据库一部分保存的代码。它是存储在数据库本身中的方法，而不是存储在您的程序代码中；因此称为存储过程。在本节中，我将向您展示如何创建和执行存储过程。本章后面的部分将向您展示如何通过 LINQ to SQL 执行此存储过程（该过程运行数据查询）。

要创建存储过程，请在“服务器资源管理器”中右键单击数据库的“存储过程”文件夹，并选择“添加新存储过程”。您将看到一个编辑器出现，其中包含存储过程的骨架代码。修改代码，使其检索 Customer 表中的所有数据，如清单 7-1 所示。修改模板代码后，单击“保存”，您将看到存储过程出现在“服务器资源管理器”中数据库的“存储过程”文件夹中。

### 清单 7-1 存储过程示例

```
CREATE PROCEDURE GetCustomers
AS
declare @cust_count int
select @cust_count = count(*) from Customer
if @cust_count > 0
begin
    select [Name] from Customer
end
return
```

清单 7-1 声明一个名为 @cust_count 的变量，并运行 select 语句将客户数量 count(*) 分配给 @cust_count。如果 @cust_count 大于 0，则存在客户，存储过程将查询客户名称。教授 TSQL（Microsoft 的 SQL 方言）语法超出了本书的范围，但您可以免费下载 SQL Server 联机丛书，并购买 Dusan Petkovic 编著的 McGraw-Hill 出版的《Microsoft SQL Server 2008：初学者指南（第四版）》（McGraw-Hill/Professional，2008）以入门。

要执行此存储过程，请在“服务器资源管理器”中右键单击数据库中的存储过程，然后单击“执行”。如果客户表中有记录，您将看到类似以下的输出：

```
Running [dbo].[GetCustomers].

Name
-------
Meg
Joe
May
No rows affected.
(3 row(s) returned)
@RETURN_VALUE = 0
Finished running [dbo].[GetCustomers].
```

除了执行之外，您还可以在 VS 中调试存储过程。要调试，请在存储过程的任何行上设置断点，在“服务器资源管理器”中右键单击存储过程，然后选择“逐过程进入存储过程”或按 ALT+F5。如果您需要更多调试帮助，请访问第 6 章以回顾 VS 调试功能。

## 配置数据库选项

VS 有许多数据库配置设置，您可以通过“工具 | 选项”菜单并选择“数据库工具”来查看，如图 7-10 所示。例如，单击箭头按钮展开“数据库工具”，然后选择“表和数据库设计器”后找到的选项之一是

![](img/57f8685d8b653269d84a489497e4dd61_216_0.png)

“阻止保存需要重新创建表的更改”。VS 不允许您将外键更改保存到现有表。但是，取消选中“阻止保存需要重新创建表的更改”后，您将能够将外键更改保存到现有表。

与 VS 的许多其他功能一样，数据库设置多达几十种；如果您已经了解 SQL Server，大多数设置都很直观。其他选项因您拥有的 VS 版本而异，您的“选项”屏幕可能与图 7-10 不同。

既然您知道如何创建数据库、表和存储过程，就需要知道如何从代码中使用数据库。本章其余部分将向您展示如何使用 LINQ 处理数据。首先，我们将通过 LINQ to Objects 查看 LINQ 的基本语法，然后再通过 LINQ to SQL 使用 SQL Server。

## 学习语言集成查询 (LINQ)

LINQ 是一组内置于编程语言（如 C# 和 VB）中的功能，用于处理数据。之所以称其为语言集成查询，是因为 LINQ 语法是语言的一部分，而不是单独的库。本节将通过 LINQ to Objects（用于查询内存中对象集合的 LINQ 提供程序）向您展示 LINQ 的基础知识。好消息是，您在此处学习的语法不仅适用于 LINQ to Objects，还适用于您将遇到的所有其他 LINQ 提供程序，例如 LINQ to SQL 等。

本章示例将为简单起见使用控制台项目。后面的章节将向您展示如何在桌面和 Web 应用程序中显示数据。如果要运行本章中的代码，可以创建控制台应用程序，并将示例键入 Main 方法，如本书每一章之前所解释的那样。

## 使用 LINQ 查询对象集合

使用 LINQ 的一种方式是通过 LINQ to Objects，它允许您查询对象集合。您可以使用 LINQ 查询任何实现 IEnumerable 接口的集合。如您可能记得，我们在第 4 章中讨论了接口；现在您可以看到接口对 .NET 开发有多么重要的另一个示例。清单 7-2 显示了一个使用 LINQ 查询集合的程序。对象类型是一个名为 Customer 的自定义类。Main 方法创建一个 Customer 的泛型列表，并使用 LINQ 查询提取名字以字母 M 开头的 Customer 对象。

### 清单 7-2 演示如何进行 LINQ to Objects 查询的程序

```
C#:
using System;
using System.Collections.Generic;
using System.Linq;

class Customer
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}

class Program
{
    static void Main(string[] args)
    {
        List<Customer> custList = new List<Customer>
        {
            new Customer
            {
                FirstName = "Joe",
                LastName = "Zev"
            },
            new Customer
            {
                FirstName = "May",
                LastName = "Lee"
            },
            new Customer
            {
                FirstName = "Meg",
                LastName = "Han"
            }
        };

        var customers =
            from cust in custList
            where cust.FirstName.StartsWith("M")
            select cust;

        foreach (var cust in customers)
        {
            Console.WriteLine(cust.FirstName);
        }
    }
}

