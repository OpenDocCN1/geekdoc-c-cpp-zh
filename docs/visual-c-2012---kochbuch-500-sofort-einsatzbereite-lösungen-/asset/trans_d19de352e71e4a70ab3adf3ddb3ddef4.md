

## 测试

启动后，您首先会看到两个表格。在下方表格中单击其中一列标题时，将显示包含所含控件的 UpdateProgress 控件，直到下方表格的数据完全下载完毕（新的排序顺序）：

| 货号 | 产品名称 | 供应商编号 | 类别编号 | 交货内容 | 单价 | 库存 | 已订购单位 | 最低库存 |
|---|---|---|---|---|---|---|---|---|
| 1 | Chai | 1 | 1 | 10 Kartons x 20 Box | 18 | 1800 | 0 | 10 |
| 2 | Chang | 1 | 1 | 24 - 12er Flaschen | 19 | 17 | 40 | 25 |
| 3 | Aniseed Syrup | 1 | 2 | 12 x 550 ml Flaschen | 112 | 13 | 70 | 25 |

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1394_0.png)

| 货号 | 产品名称 | 供应商编号 | 类别编号 | 交货内容 | 单价 | 库存 | 已订购单位 | 最低库存 |
|---|---|---|---|---|---|---|---|---|
| 10 | Berea | 4 | 8 | 12 x 200-ml-Gläser | 31 | 31 | 0 | 0 |
| 14 | K... | 6 | 8 | ... | 6 | 74 | 0 | 5 |

在此过程中，也请观察上方表格，该表格不会被重新构建，从而避免了浏览器与服务器之间不必要的流量。

> 注意：前提是客户端必须支持 Java！

## R486 使用 EntityDataSource 实现数据绑定

如果您已创建实体数据模型，想必也希望将其用于数据绑定。借助专门的 EntityDataSource 控件，这再简单不过了。

使用该控件的起点首先是一个合适的数据源，即受 Entity Framework 支持的数据提供程序。在本示例中，我们将访问 Microsoft SQL Server 的“老朋友”Northwind 数据库，并尝试将 Products 表绑定到 GridView。

## 创建实体数据模型

在关注界面等之前，我们需要一个可用的数据模型。请通过“添加|新建项|ADO.NET 实体数据模型”创建它：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1395_0.png)

此处直接命名为 NorthwindModel.edmx，然后单击“添加”。在后续过程中，您需要决定是从现有数据库生成模型还是创建新模型，我们选择前者：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1395_1.png)

接下来，确定底层数据库：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1396_0.png)

单击“下一步”后，还需选择要由模型映射的实体，我们暂保留“Products”表：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1396_1.png)

硬盘短暂读写后，您将回到 EDM 设计器。我们的模型看起来有些简陋，但这不影响其功能：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1397_0.png)

如果添加多个表，向导会自动识别表之间的依赖关系并创建所需的关联。

至此，我们的数据模型设计已完成，接下来可以处理界面，当然也包括 EntityDataSource。

> **注意：** 在继续工作之前，最好先编译一次项目，否则可能会出现后来找不到某些类的情况。

## 界面

向 Web 窗体添加 EntityDataSource 和 GridView。首先，我们要配置 EntityDataSource。为此，请在控件的任务菜单中单击“配置数据源”，并如下图所示选择我们的连接“NorthwindEntities”：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1398_0.png)

下一步是选择所需的实体，此处选择余地不大，我们只有 Products：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1398_1.png)

最后，还需将 GridView 绑定到 EntityDataSource，借助任务定义，这也能顺利完成：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1399_0.png)

## 测试

按 F5 后，您即可在 Internet Explorer 中查看表格视图：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1399_1.png)

## 备注

在本例中，显示所有数据并无大碍，因为表格并不庞大。但在实际场景中，情况则大不相同，几乎总是需要对数据进行过滤。那么，在 EntityDataSource 的上下文中，我们该如何实现这一点呢？

有两种可行的方法：

- 利用 Where 属性过滤数据，并使用所需的 SQL 语句。
- 使用新的 QueryExtender，它不会让你立即面对一个新的 SQL 方言。

下面是一个简短示例（所有名为“Chai”的商品），展示第一种方法的用法：

## 示例：使用 Where 属性进行过滤

由于需要引用数据模型，我们必须先使用 "it" 指向该模型，然后再构建实际的 SQL 语句：

```
<asp:EntityDataSource ID="EntityDataSource1" runat="server" ConnectionString="name=NorthwindEntities" DefaultContainerName="NorthwindEntities" EnableFlattening="False" EnableDelete="True" EntitySetName="Products" EntityTypeFilter="" Select="" Where="it.ProductName = &quot;Chai&quot;"> </asp:EntityDataSource>
```

接下来将只返回一条匹配的记录：

| ProductID | ProductName | SupplierID | CategoryID | QuantityPerUnit | UnitPrice | UnitsInStock | UnitsOnOrder |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Chai | 1 | 1 | 10 boxes x 20 bags | 18,0000 | 39 | 0 |

> 注意：得益于服务器上的 LINQ to Entities，数据选择只会从服务器检索一条记录，客户端无需关心数据过滤。

## R487 使用 QueryExtender 进行过滤

如前一个示例中所述，QueryExtender 也可用于过滤数据集。无论基础数据源是 LinqDataSource 还是 EntityDataSource，均可使用相同的语法，而无需更改窗体逻辑。

该控件的基本原理很简单：首先将其绑定到上述数据源之一，随后将搜索、过滤和/或排序命令的参数绑定到相应的输入控件，或例如绑定到 QueryString 元素。

> 注意：如果有人担心此概念会以性能（数据吞吐量）为代价，那就错了，该控件会直接影响发送到服务器的 SQL 语句，因此只会检索绝对必要的数据，客户端不会进行后处理。

下表简要列出了 QueryExtender 提供的选项：

| 表达式 | 用途 |
|---|---|
| SearchExpression | 相当于熟悉的 Where 子句，即在字段中搜索并与字符串进行比较。 |
| RangeExpression | 所查找的值必须位于给定的最小值和最大值之间。 |
| PropertyExpression | 基于属性进行过滤。 |
| MethodExpression | 使用自定义方法进行过滤。 |
| OrderByExpression | 按指定的排序方向对数据进行排序。 |
| CustomExpression | 借助调用的方法，可创建任意用户特定的筛选表达式。 |

还有一个重要的事先提示：

> 注意：虽然您仍可通过 TargetControlID 属性将控件绑定到数据源，但之后必须深入网站的源代码视图来创建上述表达式，离开 XML 代码这里寸步难行。

## 界面

首先，为 Northwind 数据库等创建数据模型（LINQ to SQL 或 EDM），并将 LinqDataSource 或 EntityDataSource 绑定到该模型（Products 表）。随后，例如可以将 GridView 绑定到此数据源，以验证其功能。启动后，应首先显示表的所有数据。

第二步，添加一个 QueryExtender，并通过 TargetControlID 将其绑定到数据源。

