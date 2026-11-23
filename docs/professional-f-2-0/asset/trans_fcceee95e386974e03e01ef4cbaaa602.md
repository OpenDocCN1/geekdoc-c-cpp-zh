
-> sprintf "%s%s" (queryString left) (queryString right)
| None -> "**"

queryString parsedResult, paramlist.ToArray()

代码片段 FSharpDAL.fs

```
member private context.OpenConnectionIfNeeded() =
    if (context.connection.State <> Data.ConnectionState.Open)
        then context.connection.Open()

// core routine that takes sql + parameters and yields readers that
// eventually get composed into records we want to work with
member private context.DoQuery query (rawParameters:array<string * #obj>) =
    use command = MakeCommandQuery context.connection
    do rawParameters.
        |> Array.map fun r -> new SqlParameter(fst r,snd r )
        |> Array.iter (fun p -> command.Parameters.Add p |> ignore )
    do context.OpenConnectionIfNeeded()
    let reader = command.ExecuteReader()
    seq { while reader.Read() do yield reader }

member private context.DoCommand command (rawParameters:array<string * #obj>) =
    use command = MakeCommand command context.connection
    do rawParameters.
        |> Array.map fun r -> new SqlParameter(fst r,snd r )
        |> Array.iter (fun p -> command.Parameters.Add p |> ignore )
    do context.OpenConnectionIfNeeded()
    command.ExecuteNonQuery()
```

代码片段 FSharpDAL.fs

这些方法使用与执行原始 ADO 以创建和使用连接及命令时相似的技术。唯一的区别是它们以更通用的方式这样做。有了这些实用方法后，下一步是实现查询接口：

```
// core routine that composes and executes the query
member private context.SequenceFrom<'a>
    (whereClause:string, parameters:array<string * #obj>) =
    let tableName = typeof<'a>.Name
    let memberNameSelector = (m:MemberInfo) = m.Name
    let propertyInfos = typeof<'a>.GetProperties() |> Seq.map memberNameSelector
    let query = makeQuery<'a> tableName propertyInfos
        whereClause
    let creator = Reflection.FSharpValue.PreComputeRecordConstructor(
        typeof<'a>, BindingFlags.Public)
    let data = context.DoQuery query parameters
    let keys = Seq.map (fun k) -> reader.[k] ) |> Seq.toArray
    data |> Seq.map(
fun r -> creator(readObjectsFromReaderByField r propertyNames) :?> 'a )
//Performs queries where you have (for now) simple object.Property = someValue
member context.SequenceFrom<'a> (criteria:Expr<'a -> bool>) =
    let queryAndParams = criteria |> ForDataContext.ParseCriteria
    context.SequenceFrom<'a> (
        (sprintf "where %s" (fst queryAndParams)),(snd queryAndParams))
```

公共版本获取带引号的谓词 *条件*，生成 SQL 查询和参数集，并调用私有的 `SequenceFrom`，它期望以字符串形式提供 *where* 子句，以及将用作参数的参数名和对象元组数组。

在 `SequenceFrom` 的私有重载中，将构建查询的其余部分。F# 反射用于构建一种机制（*创建者*，如前示例所示），用于根据从 `SqlDataReader` 返回的结果创建 F# 记录。

设置好创建者后，下一步是调用 `context.DoQuery`，它会产生一个 `DataReader`，在迭代时会遍历记录。返回的是一个序列迭代器，它将 `SqlDataReader` 的每个状态转换为相应的记录类型。值得注意的是，之所以返回 `seq<'a>`，是有原因的。库的用户可以选择只获取前五个元素，这样做会使用 MS SQL Server 的内置只向前游标功能，以避免为了仅获取前五个元素而通过网络传输整行集。

总而言之，为了方便想要读取所有记录的人，添加了此重载：

```
//simple case where we are getting all the rows from a table
member context.SequenceFrom<'a>() =
    context.SequenceFrom<'a>(String.Empty,Array.empty)
```

## 其他 CRUD 操作的实现

幸运的是，其他操作实现起来要简单得多。以 create 为例：

```
member context.Create someObject =
    let tableName = someObject.GetType().Name
    let columnsAndValues =
        someObject.GetType().GetProperties() |> Seq.map(
            fun p -> (p.Name,p.GetValue(someObject,Array.empty)))
    let columnsValuePair =
        columnsAndValues
        |> Seq.map(fun pair -> fst pair)
        |> Convert.ToCommaSeparatedString
    let convertToValueParameterBucket columnsValuePair =
        columnsValuePair
        |> Seq.map(fun pair -> sprintf "%s" (fst pair))
        |> Convert.ToCommaSeparatedString
    let query =
        sprintf "insert into %s(%s) values (%s)"
            tableName
            (columnsAndValues |> columnNames)
            (columnsAndValues |> convertToValueParameterBucket)
    let parameters = columnsAndValues |> Seq.toArray
    context.DoCommand query parameters
```

对于无需分析解析树的非查询操作，常见模式是对泛型进行一些反射，以符合约定的方式从提供的记录中读取值，构造 SQL 命令并执行它。delete 和 update 的实现仅在生成的 SQL 上有所不同；其余几乎全部相同。

## F# Active Record 的用例

FAR 作为一个库，旨在提供一个简单、极简且具有说明性的实现，涵盖 F# 应用程序可能访问数据的大量（但并非详尽）场景。它以这种方式实现，使库能够独立于领域，避免继承或任何其他使记录能与 FAR 配合使用的特殊“东西”。如果你有一个记录，并且有一个与之匹配的表和列，FAR 就可以工作。

## 总结

在本章中，我们介绍了 F# 程序与数据交互的方式，特别是符合 F# 开发者习惯的方式。你可以选择使用原始 ADO.NET、使用 F# Active Record，或使用更面向对象的框架之一。在所有这些方式中，重要的是要尽量减少编写的样板代码量，以便你可以专注于处理数据，而不仅仅是收集数据。

## 20

## XML

### 本章内容

- 让 F# 与 XML 协同工作
- 在 F# 中使用 LINQ to XML
- 了解 F# 与 DOM 如何协同工作
- 应用主动模式进行 XML 解析

XML 对大多数软件开发人员来说都是生活的一部分，无论使用何种语言。它无处不在，从仅包含少量设置的配置文件，到美国国家海洋和大气管理局以 XML 格式提供的海量天气数据存储。尽管历史将评判拥有所有这些 XML 是否是个好主意，但事实是它就在那里。无论喜欢还是讨厌，开发人员都必须处理它。

在本章中，你将学习如何在 F# 中使用 .NET 框架 `System.Xml` 命名空间中提供的 XML 处理工具。本章介绍了简化大多数 XML 处理任务的技术。特别关注演示如何使用 XPath 和主动模式等工具来简化处理和转换 XML 的任务。

### 概览

归根结底，大多数处理 XML 的事物都会执行以下操作：

- 读取 XML，通常将其存储为某种语言表示形式
- 查询 XML，通常再次提取其部分内容为某种语言表示形式
- 处理 XML，有时生成更多 XML 或产生某些副作用
- 持久化 XML，以便其他程序可以参与处理 XML 的乐趣

有关构成 XML 语法和规范套件的各种 W3C 标准的更多详细信息，我们推荐 W3C 网站。

### F# 与 LINQ to XML

在读取和处理 XML 的各种方式中，.NET 3.5 引入的 LINQ to XML 可能是在 F# 中查询和处理 XML 最简单的方式。

### 读取

想象编写一个从互联网读取天气预报并向用户展示平均预期温度的应用程序。当使用 Yahoo 开发者 API 中的天气服务读取天气报告时，必须从 Yahoo API URL http://weather.yahooapis.com/forecastrss?w=2484280 请求响应。该调用产生的请求如下：

```
<?xml version="1.0" encoding="UTF-8" standalone="yes" ?>
<rss version="2.0" xmlns:yweather="http://xml.weather.yahoo.com/ns/rss/1.0"
xmlns:geo="http://www.w3.org/2003/01/geo/wgs84_pos#">
<channel>
<title>Yahoo Weather - Romeoville, IL</title>
<link>http://us.rd.yahoo.com/dailynews/rss/weather/Romeoville__IL/</link>
<http://weather.yahoo.com/forecast/USIL1019_f.html</link>
<description>Yahoo Weather for Romeoville, IL</description>
<language>en-us</language>
<lastBuildDate>Sun, 20 Dec 2009 4:44 pm CST</lastBuildDate>
<ttl>60</ttl>
<yweather:location city="Romeoville" region="IL" country="United States"/>
<yweather:units temperature="F" distance="mi" pressure="in" speed="mph"/>
<yweather:wind chill="27" direction="0" speed="0"/>
<yweather:atmosphere humidity="83" visibility="5" pressure="30.07" rising="1" />
<yweather:astronomy sunrise="7:15 am" sunset="4:24 pm"/>

<title>Yahoo Weather</title>
<width>142</width>
<height>18</height>
<link>http://weather.yahoo.com/</link>
<url>http://l.yimg.com/a/i/us/nws/th/main_142b.gif</url>
</image>
<title>Conditions for Romeoville, IL at 4:44 pm CST</title>
<geo:lat>41.64</geo:lat>
<geo:long>-88.08</geo:long>
<link>http://us.rd.yahoo.com/dailynews/rss/weather/Romeoville__IL/</link>
```
