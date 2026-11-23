

{
    throw new ArgumentException(
        "Argument has a wrong syntax. " +
        "This syntax is required: 37° 47' 0.1\"N, 122° 26' 0.1\"W",
        ex.Message);
    }
}

## 将 UDT 与 SQL Server 一起使用

生成程序集后，可以使用 SQL Server 进行部署。SQL Server 中 UDT 的配置可以通过 Visual Studio 2010 的“生成”>“部署项目”菜单完成，也可以使用以下 SQL 命令：

```
CREATE ASSEMBLY SqlTypes FROM
'c:\ProgSharp\SqlServer\SqlTypes.dll';
CREATE TYPE dboCoordinate EXTERNAL NAME
[SqlTypes].[Microsoft.SqlServer.SqlCoordinate]
```

使用 EXTERNAL NAME 时，必须设置程序集的名称以及类的名称（包括命名空间）。

现在可以创建一个名为 Cities 的表，该表包含数据类型 SqlCoordinate，如图 34-2 所示。按图 34-3 所示向表中填充数据。

![](img/70ec1e507fa16a933b9a183760a019c9_1024_0.png)

![](img/70ec1e507fa16a933b9a183760a019c9_1024_1.png)

## 从客户端代码使用 UDT

若要从客户端代码使用 UDT，必须引用 UDT 的程序集。然后，它可以像客户端上的任何其他类型一样使用。

> 由于包含 UDT 的程序集同时由客户端和 SQL Server 使用，因此最好将 UDT 放在与其他 SQL Server 扩展（如存储过程和函数）分开的程序集中。

在示例代码中，SqlCommand 对象的 SELECT 语句引用了 Cities 表的列，该表包含 Location 列，其类型为 SqlCoordinate。调用 ToString() 方法将调用 SqlCoordinate 类的 ToString() 方法，以字符串格式显示坐标值：

```
// UdTClient
using System;
using System.Data;
using System.Data.SqlClient;
using Microsoft.SqlServer;

class Program
{
    static void Main()
    {
        string connectionString =
            @"server=(local);database=ProCSharp;trusted_connection=true";
        var connection = new SqlConnection(connectionString);
        var command = connection.CreateCommand();
        command.CommandText = "SELECT Name, Location FROM Cities";
        connection.Open();

        SqlDataReader reader =
            command.ExecuteReader(CommandBehavior.CloseConnection);
        while (reader.Read())
        {
            Console.WriteLine("{0,-10} {1}", reader[1].ToString(),
                reader[2].ToString());
        }
        reader.Close();
    }
}
```

当然，也可以将 SqlDataReader 返回的对象强制转换为 SqlCoordinate 类型，以使用 Coordinate 类型的任何其他已实现方法：

```
SqlCoordinate coordinate = (SqlCoordinate)reader[2];
```

运行应用程序将产生以下输出：

- Vienna 50°10'0"N, 16°20'0"E
- Paris 48°52'0"N, 2°20'0"E
- Seattle 47°36'35"N, 122°19'59"W
- Copenhagen 55°41'0"N, 12°34'0"E
- Oslo 59°55'0"N, 10°45'0"E
- Moscow 55°46'0"N, 37°40'0"E
- Sydney 33°51'0"S, 151°12'0"E

> 尽管 UDT 功能强大，但需要注意一个重要限制。在部署 UDT 的新版本之前，必须删除现有版本。只有在删除所有使用该类型的列后，才能执行此操作。不要打算为经常更改的类型使用 UDT。

## 用户定义的聚合

聚合是一个基于多行返回单个值的函数。内置聚合的示例有 COUNT、AVG 和 SUM。

- COUNT 返回所有选定记录的记录数
- AVG 返回选定行中某列值的平均值
- SUM 返回某列所有值的总和

所有内置聚合仅适用于内置值类型。

下面展示了内置聚合 AVG 的简单用法，通过在 SELECT 语句中将 ListPrice 列传递给 AVG 聚合，返回 AdventureWorks 示例数据库中所有产品的平均单价：

```
SELECT AVG(ListPrice) AS 'average list price'
FROM Production.Product
```

SELECT 语句的结果给出了所有产品的平均列表价格：

```
average list price
438,6662
```

SELECT 语句仅返回一个表示所有 ListPrice 列值平均值的单个值。聚合也可以与分组一起使用。在下一个示例中，AVG 聚合与 GROUP BY 子句结合，以返回每个产品线的平均列表价格：

```
SELECT ProductLine, AVG(ListPrice) AS 'average list price'
FROM Production.Product
GROUP BY ProductLine
```

平均列表价格现在按产品线分组：

| 产品线 | 平均列表价格 |
|---|---|
| NULL | 16,8429 |
| M | 827,0639 |
| R | 965,3488 |
| S | 50,3988 |
| T | 840,7621 |

对于自定义值类型，如果要根据行选择执行特定计算，可以创建用户定义的聚合。

## 创建用户定义的聚合

要使用 CLR 代码编写用户定义的聚合，必须实现一个带有 Init()、Accumulate()、Merge() 和 Terminate() 方法的简单类。这些方法的功能如下表所示。

| 方法 | 说明 |
|---|---|
| Init() | Init() 方法针对要处理的每一组行调用。在此方法中，可以为每行组的计算进行初始化。 |
| Accumulate() | Accumulate() 方法针对所有组中的每个值调用。此方法的参数必须是要累积的正确类型；这也可以是用户定义类型的类。 |
| Merge() | 当一个聚合的结果必须与另一个聚合合并时，将调用 Merge() 方法。 |
| Terminate() | 处理完每组的最后一行后，将调用 Terminate() 方法。在此处，必须以正确的数据类型返回聚合的结果。 |

代码示例展示了如何实现一个简单的用户定义聚合，以计算每组中所有行的总和。为使用 Visual Studio 进行部署，将属性 SqlUserDefinedAggregate 应用于类 SampleSum。与 UDT 类似，对于用户定义的聚合，必须使用 Format 枚举中的值来定义存储聚合的格式。同样，Format.Native 用于对可直送数据类型使用自动序列化。

在代码示例中，变量 sum 用于累积一组中的所有值。在 Init() 方法中，变量 sum 为每个新组初始化以进行累积。针对每个值调用的 Accumulate() 方法将参数的值添加到 sum 变量中。使用 Merge() 方法，将一个聚合组添加到当前组。最后，Terminate() 方法返回一组的结果：

```
[Serializable]
[SqlUserDefinedAggregate(Format.Native)]
public struct SampleSum
{
    private int sum;

    public void Init()
    {
        sum = 0;
    }

    public void Accumulate(SqlInt32 Value)
    {
        sum += Value.Value;
    }

    public void Merge(SampleSum Group)
    {
        sum += Group.sum;
    }

    public SqlInt32 Terminate()
    {
        return new SqlInt32(sum);
    }
}
```

代码片段 SqlSamplesUsingAdventureWorks/SampleSum.cs

> 可以使用 Visual Studio 中的 Aggregate 模板来创建生成用户定义聚合的核心代码。Visual Studio 的模板创建一个结构体，该结构体使用 SqlString 类型作为参数和返回类型，并配合 Accumulate 和 Terminate 方法。您可以将类型更改为表示聚合要求的类型。在示例中，使用了 SqlInt32 类型。

## 使用用户定义的聚合

可以使用 Visual Studio 或 CREATE AGGREGATE 语句部署用户定义的聚合。在 CREATE AGGREGATE 之后是聚合的名称、参数 (@value int) 和返回类型。EXTERNAL NAME 要求程序集的名称以及包括命名空间的 .NET 类型：

```
CREATE AGGREGATE [SampleSum] (@value int) RETURNS [int] EXTERNAL NAME [Demo].[SampleSum]
```

安装用户定义的聚合后，可以如下面的 SELECT 语句所示使用它，该语句通过联接 Product 和 PurchaseOrderDetail 表返回订购产品的数量。对于用户定义的聚合，Order PurchaseOrderDetail 表的 OrderQty 列定义为参数：

