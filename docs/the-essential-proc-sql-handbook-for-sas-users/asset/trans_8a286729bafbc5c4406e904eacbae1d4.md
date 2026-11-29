

表名：ORDERS

| 发票编号 | 产品代码 | 客户编号 |
|---|---|---|
| 030207-01 | 300456 | 1001 |
| 030506-01 | 300680 | 1001 |
| 030506-01 | 400178 | 1001 |
| 030506-01 | 500120 | 1001 |

表名：CLIENT

| 客户编号 | 公司名称 |
|---|---|
| 1001 | University of Texas |
| 2010 | Chicago State University |
| 3007 | Heffers Booksellers |
| 4008 | National University of Sydney |

![](img/7f8c1489153dfbbd285318e55a852e80_28_0.png)

表名：STOCK

| ISBN | 产品代码 |
|---|---|
| 1-7890-1072-1 | 300678 |
| 1-7890-2878-7 | 300456 |
| 1-7890-1256-2 | 300289 |
| 1-7890-5477-x | 300680 |

表名：ADDRESS

| 客户编号 | 地址 |
|---|---|
| 1001 | 6015 Pine Street |
| 2010 | 951 South King Drive |
| 3007 | 200 Trinity St. |
| 4008 | 6D Lor Ampas |

![](img/7f8c1489153dfbbd285318e55a852e80_28_1.png)

主键到外键的链接通常被称为父/子关系；除非在父表中存储了相应的值，否则子表的列中不能存在该值。

以下示例展示了创建两个表 *orders* 和 *stock* 的 SQL 语句。产品代码列（prodcode，即 stock 表中的主键约束）通过外键用于强制 orders 表中产品代码列的值。请注意，参与引用完整性约束的两个表中的列具有相同的数据类型。

```sql
CREATE table stock (
    ISBN char(13),
    title char(50),
    auth_fst char(10),
    auth_lst char(15),
    category char(20),
    reprint char(1),
    stock                 num,
    yrPubl                num,
    prodCode              char(6),
    price                 num,
constraint stock_pk primary key(prodcode)
);
CREATE table orders (
    prodCode          char(6),
    ord_date          date,
    quantity          num,
    totsale           num,
    currency          char(3),
    delcode           char(3),
    clientNo          num,
    invoice           char(10),
constraint prod_fk foreign key(prodcode) references stock
    on delete set null on update cascade
);
```

一旦建立了外键约束，输入到该列中的每个值都必须存在于引用表的链接列中。

**提示：** 若要查看如何通过主键-外键关系将列中的公共值链接起来，从而创建并填充一组表的示例，请参阅第 6 章“创建和管理表与视图”中的“将所有内容整合在一起”示例。

## 数据完整性

外键有助于在加载数据时确保数据完整性。某列的所有允许值都存储在单独的验证表中，该表通过外键关系与主表链接。*stock* 表充当 *orders* 表的验证表。通过建立在产品代码（prodcode）列上的外键关系，只能输入 *stock* 表中存在相应产品代码的订单。

**提示：** 向具有主键和外键链接的表中插入数据需要仔细考虑。通常，首先向包含控制外键的表中输入条目。例如，在 *orders* 表中输入某产品的条目之前，必须先在 *stock* 表中输入该产品的代码。有关创建表和插入数据的更多信息，请参阅第 6 章“创建和管理表与视图”。

外键常用于交互式应用程序中，允许用户从列表或菜单中选择选项。列表中的项目通常取自包含唯一条目以及与每个条目相关的描述性详情的验证表。与每本书相关的详细信息存储在 *stock* 表中。为了访问此信息，您需要在 *stock* 表和 *orders* 表之间创建一个连接。这确保了当报告中包含与库存相关的描述和其他信息时的一致性。它还能控制存储需求，因为主表仅存储与验证表条目匹配的代码，而不是与该条目相关的所有详细信息。

**提示：** 验证代码表非常适合交互式应用程序，因为下拉菜单可以用该表中的标签或代码进行填充。

在数据仓库中实现外键以建立事实表和维度表之间的关系。事实表存储测量数据，而维度表提供与存储在维度表中的代码相关的描述性详细信息。这里提到的验证代码表在数据仓库中即为维度表。

**提示：** 如果您使用数据仓库，可能听说过星型模式和雪花模式。这些是常用的模型，严重依赖于维度表和事实表之间的主键和外键关系。

### UNIQUE 约束

UNIQUE 约束强制要求列中的每个条目在该列内都是唯一的。主键约束默认也是 UNIQUE 约束。UNIQUE 约束可以应用于表中的单个列或多个列的组合。单个表可以定义多个 UNIQUE 约束。

**提示：** 主键和 UNIQUE 约束有什么区别？这两种约束都会自动生成索引并防止列或列组合中出现重复值。然而，一个表只能有一个主键，而允许任意数量的 UNIQUE 约束。UNIQUE 约束还允许列或列组合中存在单个 null 值，而主键约束则不允许。

在包含 null 或缺失值的列上创建 UNIQUE 约束会导致一种有趣的情况。在 SAS 系统中，数值型 null 值小于所有非 null 值；字符型 null 值由空格字符串指定。这些 null 值的每种表示形式仍然是一种形式的值。因此，具有 UNIQUE 约束的列将允许该列内有一个 null 值。

### CHECK 约束

CHECK 约束是用于验证传入值的标准。它类似于 SELECT 语句中的 WHERE 子句或 Base SAS 中的 IF 语句。

单个表中可以包含任意数量的 CHECK 约束。CHECK 约束可以引用表中的多个列。

值范围、值列表或值集都可以包含在 CHECK 约束中。将传入值与标准进行检查必须解析为 true。否则，SAS 日志中会发出约束违规警告。

CHECK 约束也可以应用于已加载数据行的现有表。在这种情况下，受影响列中存储的每个值都会进行检查，如果某个值不满足 CHECK 约束的标准，则应用约束将失败。

**提示：** CHECK 约束在加载数据时非常有用。它们提供了一种简单的方法来确认传入数据位于预期范围内。

### NOT NULL 约束

此约束防止向列中插入 null 值。它并不确保输入了该列的唯一值。单个表中可以定义任意数量的 NOT NULL 约束。然而，每个 NOT NULL 约束只能应用于单个列。它自动应用于被指定为主键或外键的列。

**提示：** NOT NULL 约束可以与其他约束（如 UNIQUE）组合使用。

## PROC SQL 与 SAS DATA 步

PROC SQL 完成了传统 SAS DATA 步和过程中的许多相同任务，通常用显著减少的语句和过程调用数量来实现。在某些情况下，使用 PROC SQL 也可以提高性能。

让我们先通过使用 PROC SQL 和 SAS DATA 步来完成一个相当简单的任务开始。在这个示例中，PROC SQL 用于生成蓝天出版公司（Bluesky Publishing Company）销售信息的报告。下面的示例程序展示了使用更传统的 DATA 和 PROC 步集合完成相同任务的过程。两组编程代码都合并两个数据集，创建一个新变量，计算汇总统计量，并打印有序的结果集。

```
TITLE1  "Sales Information by Product Code and Author";
TITLE2  "January 1, 2004 to May 31, 2004";

OPTIONS linesize=256 nocenter nonumber stimer nodate;

PROC SQL stimer;
```

