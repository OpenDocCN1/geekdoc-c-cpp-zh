

## 数据库

## 本章内容

- 实现基本的 CRUD 操作
- 理解 ORM 与 F# 的交互方式
- 创建自己的映射层
- 实现 DDL 功能

几乎没有哪个有趣的应用程序不以某种方式使用数据。如果我们要用 F# 编写有趣的程序，那么在某个时刻，很可能会涉及数据库。本章解释了如何使用 F# 访问数据库，并介绍了一个用于在 F# 中处理数据的示例框架。

## 概述

F# 的核心优势之一是处理大量数据并对其进行有趣的操作。F# 早期的大多数示例都围绕诸如 Xbox 360 TrueSkill 计算等内容（http://blogs.technet.com/app/archive/2008/06/16/trueskill-in-f.aspx）。该案例涉及从 Xbox 360 主机玩家那里收集大量信息，并利用这些信息生成排名，以便在多人游戏中进行更智能的玩家匹配，这是 F# 发挥优势的典型用例。这些情况——大量原始输入信息可通过复杂算法处理以产生商业价值——非常适合 F# 语言。

你可能会开始注意到，F# 的一些声明式属性与用于数据库交互的主要语言（即结构化查询语言 SQL）的声明式特性之间存在相似之处。例如，SQL 中的 select 构造与 F# 中的 seq.map 构造非常相似。同样可以将 where 的概念映射到 Seq.filter，以及基于 Seq 的各种其他构造（此处无意双关）。仔细审视，F# 作为一种函数式语言，理想地拥有你使用 SQL 所能做的一切功能，并额外拥有可以轻松在 .NET 框架上利用的优势。它允许将处理数据的代码（使用 F#）与检索数据的代码（使用 SQL）分开。

本章将演示使用 F# 处理数据的各种方式。它涵盖使用核心 ADO.NET 库的基础知识、引入 ORM 时会发生什么，然后探索一些更适合 F# 的数据处理方式。

## 使用 ADO.NET 检索数据

如果没有首先获取一些数据，你几乎无法做任何事情。幸运的是，在 .NET 框架上有多种方式可以检索数据。然而，最基本的方法就是直接使用 ADO.NET 原语来完成此任务。假设存在以下内容：

- Microsoft SQL Server 2008 的本地实例
- 集成安全性，当前用户对本地服务器具有管理访问权限
- 名为 DemoData 的本地数据库

## 创建数据库连接

在上述假设下，可以使用以下代码创建数据库连接：

```
module RawADOExample
open System.Data
open System.Data.SqlClient
//raw ADO example
let readPeople =
    use connection =
        new SqlConnection(
            "Server=localhost;Integrated security=SSPI;database=DemoData")
```

大多数熟悉其他 .NET 语言的人会发现上述代码行与在 C# 中完成相同任务的类似代码行并无太大区别。当然，需要注意的是，与许多使用外部资源并实现 IDisposable 以释放这些资源的对象一样，在实例化它们时使用 use 绑定非常重要。这类似于在 C# 中将代码放入 using 块中。

创建到其他数据源的连接，关键在于查找支持 IDbConnection 接口的其他具体类；如果你偏好使用非 MS SQL Server 的数据源，则有大量可选方案。

## 读取数据

当然，仅靠连接本身无法做太多事情。执行查询需要一个保存查询的命令对象。查询本身是 SQL 代码，在本示例中，可以以字符串形式使用：

```
module RawAdoExample
open System.Data
open System.Data.SqlClient
//raw ADO example
let readPeople =
    use connection = new SqlConnection(
        "Server=localhost;Integrated security=SSPI;database=DemoData")
    use command = new SqlCommand("select firstname, lastname from person", connection)
```

同样，这与你用任何其他 .NET 语言编写的用于访问数据库的代码并无太大区别。然而，目前还没有做任何真正有趣的事情。如果想要检索实际数据，则需要执行命令。如果假设 person 表的 firstname 和 lastname 列可以作为字符串读取（即 varchar、char 或类似类型），则可以使用以下记录类型作为容器：

```
type Person = { Id:int; FirstName:string; LastName:string }
```

下一步是实际运行查询，获取结果，并填充 Person 记录列表：

```
module RawAdoExample
open System.Data
open System.Data.SqlClient
type Person = { Id:int; FirstName:string; LastName:string }
//raw ADO example
let readPeople =
    use connection =
        new SqlConnection("Server=localhost;Integrated security=SSPI;database=DemoData")
    connection.Open()
    use command = new SqlCommand("select firstname, lastname from person", connection)
    use rawResult = command.ExecuteReader()
    let people = seq {
        while rawResult.Read() do
            yield {
                Id = rawResult.["FirstName"] :> int;
                FirstName = rawResult.["FirstName"] :> string;
                LastName = rawResult.["LastName"] :> string
            }
    }
    people |> Seq.toList
```

对于熟悉 ADO.NET 工作原理的人来说，这是一个熟悉的模式。会调用 command.ExecuteReader()，它提供一个 SqlDataReader，通过该读取器可以访问数据。在示例中，对旧的 while-Read()-next 循环进行了 F# 风格的处理。在此情况下，结果被编译为一个序列表达式，该表达式指定如何遍历循环并将结果读入 Person 记录中。需要注意的是，与所有序列定义一样，目前实际上还没有发生任何事情——这段代码仅指定如何读取序列。直到下一行 people |> Seq.toList 才会实际读取它，该行遍历 people 序列并实例化一个实际的 Person 记录列表。

## 筛选数据

虽然一次性对给定表中所有记录的选择结果执行 Seq.filter 操作看起来很简单，但此类操作仅适用于非常小的数据集，无法扩展。因此，在处理较大的数据库时，将在数据源处让数据库承担部分筛选工作的需求会凸显出来。当然，这正是数据库最擅长的事情，不让数据库协助查询数据工作将是非常愚蠢的。

在本示例中，假设目标是根据数据库中的 FirstName 列实现对人员的查询。此类代码需要向查询中添加一个参数对象，以指定要查询的名字：

```
let retrievePeopleNamed firstName =
    use connection =
        new SqlConnection("Server=localhost;Integrated security=SSPI;database=DemoData")
    connection.Open()
    use command =
        new SqlCommand("select firstname, lastname from person where firstname = @firstname",connection)
    let parameter = new SqlParameter("@firstName",firstName)
    do command.Parameters.Add(parameter) |> ignore
    let rawResult = command.ExecuteReader()
    let people =
        while rawResult.Read() do
            yield (
                Id = rawResult.["FirstName"] :> int;
                FirstName = rawResult.["FirstName"] :> string;
                LastName = rawResult.["LastName"] :> string
            )
    people |> Seq.toList
```

代码片段 RawADOExample.fs

第一个关键区别是在用于构建命令的字符串中包含 @firstname 文本：

```
use command =
    new SqlCommand("select firstname, lastname from person where firstname = @firstname",connection)
```

