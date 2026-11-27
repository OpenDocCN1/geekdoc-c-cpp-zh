

此查询返回孟菲斯，但你已经知道它是你可以到达的城市之一（在此例中，通过夏洛特）。但你还是尝试用这个最新结果作为另一个查询的起点：

```
SELECT Destination FROM FLIGHT WHERE Source = 'Memphis';
```

该查询返回香槟——你可以将其添加到可到达城市列表中（即使需要两段才能到达）。只要你在考虑多段行程，就将香槟作为起点：

```
SELECT Destination FROM FLIGHT WHERE Source = 'Champaign';
```

哎呀。此查询返回空值；Vannevar 从香槟没有出发航班。（迄今已查询七次。你坐不住了吗？）

Vannevar 也没有从戴通纳海滩出发的航班，所以如果你去那里，就会被困住——如果是春假周，这倒未必算什么苦差事。（当然，如果你花一周时间运行单个查询来找出下一步去哪里，可能会比狂欢一周搞得更头疼。）或者你可能会被困在香槟——那样的话，你可以去伊利诺伊大学报名，上几门数据库课程。

诚然，这种方法最终会回答“从波特兰可以到达哪些城市？”这个问题。但一个接一个地运行查询，让每个查询都依赖于前一个查询的结果，既复杂又耗时，还让人坐立不安。

## 使用递归查询节省时间

获取所需信息的更简单方法是编写一个单一的递归查询，一次操作即可完成整个工作。此类查询的语法如下：

```
WITH RECURSIVE
REACHABLEFROM (Source, Destination)
AS (SELECT Source, Destination
    FROM FLIGHT
    UNION
    SELECT in.Source, out.Destination
    FROM REACHABLEFROM in, FLIGHT out
    WHERE in.Destination = out.Source
   )
SELECT * FROM REACHABLEFROM
WHERE Source = 'Portland';
```

第一次递归时，FLIGHT 有七行，REACHABLEFROM 没有行。UNION 将 FLIGHT 的七行复制到 REACHABLEFROM。此时，REACHABLEFROM 包含表 15-2 所示的数据。

| 出发地 | 目的地 |
| :--- | :--- |
| Portland | Orange County |
| Portland | Charlotte |
| Portland | Daytona Beach |
| Orange County | Montgomery |
| Charlotte | Memphis |
| Memphis | Champaign |
| Montgomery | Memphis |

如前所述，递归不是核心 SQL 的一部分，因此某些实现可能不包含它。

第二次递归时，事情开始变得有趣。WHERE 子句（WHERE in.Destination = out.Source）意味着你只查看 REACHABLEFROM 表的 Destination 字段等于 FLIGHT 表的 Source 字段的行。对于这些行，你取两个字段——REACHABLEFROM 的 Source 字段和 FLIGHT 的 Destination 字段——并将它们作为新行添加到 REACHABLEFROM。表 13-3 显示了此次递归迭代的结果。

| 出发地 | 目的地 |
| :--- | :--- |
| Portland | Orange County |
| Portland | Charlotte |
| Portland | Daytona Beach |
| Orange County | Montgomery |
| Charlotte | Memphis |
| Memphis | Champaign |
| Montgomery | Memphis |
| Portland | Montgomery |
| Portland | Memphis |
| Orange County | Memphis |
| Charlotte | Champaign |

结果看起来更有用了。REACHABLEFROM 现在包含所有从任何源城市出发、两段或更少行程即可到达的目的地城市。接下来，递归处理三段行程，以此类推，直到所有可能的目的地城市都已到达。

递归完成后，第三个也是最后一个 SELECT 语句（位于递归之外）从 REACHABLEFROM 中提取仅那些你可以乘坐 Vannevar 从波特兰到达的城市。在此示例中，其他六个城市都可以从波特兰到达——所需段数足够少，让你不会觉得自己是在跳棒上旅行。

如果你仔细审视递归查询中的代码，它看起来并不比它所取代的七个单独查询更简单。不过，它确实有两个优势：

- 一旦启动，它无需任何进一步干预即可完成整个操作。
- 它可以快速完成工作。

![](img/53aa434bb0522d8a751315156b105fa3_308_0.png)

想象一家现实世界中的航空公司，其航线图上有更多城市。可用的可能目的地越多，使用递归方法的优势就越大。

是什么让这个查询成为递归查询？因为你是用它自身来定义 REACHABLEFROM。定义中的递归部分是第二个 SELECT 语句，即 UNION 之后的那个语句。REACHABLEFROM 是一个临时表，随着递归的进行逐步填充数据。处理会持续进行，直到所有可能的目的地都已添加到 REACHABLEFROM。任何重复项都会被消除，因为 UNION 运算符不会将重复项添加到结果表中。递归运行完毕后，REACHABLEFROM 包含所有从任何起始城市可到达的城市。第三个也是最后一个 SELECT 语句仅返回你可以从波特兰到达的那些目的地城市。祝旅途愉快。

## 还可以在哪里使用递归查询？

任何可以以树状结构布局的问题，都有可能通过使用递归查询来解决。经典的工业应用是材料加工（将原材料转化为成品的过程）。假设你的公司正在制造一辆新的汽油-电动混合动力汽车。这种机器由子组件（发动机、电池等）构成，这些子组件又由更小的子组件（曲轴、电极等）构成，而这些子组件又由更小的零件组成。

在不使用递归的关系数据库中，跟踪所有各种零件可能很困难。递归使你能够从完整的机器开始，沿任何路径一路摸索到最小的零件。想要查出固定辅助电池负极电极夹子的紧固螺钉的规格吗？WITH RECURSIVE 结构赋予了 SQL 处理此类实际问题的能力。

![](img/53aa434bb0522d8a751315156b105fa3_309_0.png)

递归也非常适合假设性处理。在 Vannevar 航空公司示例中，如果管理层取消从波特兰到夏洛特的航班会怎样？这会如何影响从波特兰可到达的城市？递归查询能快速给出答案。

## 第四部分

## 控制操作

![](img/53aa434bb0522d8a751315156b105fa3_310_0.png)

## 在本部分中...

- 控制访问
- 保护数据免受损坏
- 应用过程语言
- 访问 www.dummies.com/extras/sql 获取精彩的 Dummies 在线内容。

## 第 14 章

## 提供数据库安全性

## 本章内容

- 控制对数据库表的访问
- 决定谁可以访问什么
- 授予访问权限
- 撤销访问权限
- 挫败未经授权访问的企图
- 传递授予权限的权力

系统管理员必须了解数据库的工作原理。这就是为什么在前面的章节中，我讨论了创建数据库和操作数据的 SQL 部分——并在第 3 章中介绍了 SQL 用于保护数据库免受损害或滥用的功能。在本章中，我将更深入地探讨滥用问题——以及如何通过灵活运用 SQL 功能来防止滥用。

负责数据库的人员可以确定谁有权访问数据库——并可以设置用户的访问级别，授予或撤销对系统各个方面的访问权限。系统管理员甚至可以授予或撤销授予和撤销访问权限的权利。如果正确使用，SQL 提供的安全工具是重要数据的强大守护者。如果使用不当，这些相同的工具会在合法用户试图完成工作时，将他们的努力束缚在一大堆繁文缛节中。

由于数据库通常包含不应向所有人公开的敏感信息，SQL 提供了不同级别的访问权限——从完全访问到完全无访问权限，中间有几个级别。通过控制每个授权用户可以执行哪些操作，数据库管理员可以提供用户完成工作所需的所有数据——但限制访问数据库中不是所有人都应该看到或更改的部分。

