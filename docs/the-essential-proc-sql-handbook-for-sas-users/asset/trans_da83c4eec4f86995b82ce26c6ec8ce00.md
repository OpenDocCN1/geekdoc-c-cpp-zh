

- 3. 使用 THRU 关键字指示宏变量范围

```sas
INTO :macro-variable1 THRU :macro-variablen<NOTRIM>
```

## 指南

- 单个 SELECT 语句可以使用上述任何关键字或符号包含多个带编号的宏变量列表。
- 带编号的宏变量列表可以与其他形式的宏变量结合使用。
- DISTINCT 选项可应用于 SELECT 子句，使得仅唯一列值存储在每个宏变量中。
- SELECT 子句中列的前 n 行从表中检索并存储在宏变量中。
- 默认情况下，在存储到宏变量之前，前导和尾随空格会被修剪。
- 可以在 INTO 子句中增加 NOTRIM 选项来覆盖默认行为。此选项可以应用于一组宏变量而不适用于另一组，如以下示例所示。

下一个示例展示了一个 INTO 子句，利用所有三种带编号列表的形式来创建二十四个宏变量。从 orders 表中提取的存储客户端编号的六个宏变量集合通过 %PUT 语句写入 SAS 日志。

```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
PROC SQL;

SELECT clientno, totsale "Total sales", quantity "Total
       quantity",
       totsale/quantity "Price per book" format=6.2
INTO
   :client1-:client6, :bksum1-:bksum6,
   :bkam1 through :bkam6, :bkpr1 thru :bkpr6
FROM
   bluesky.orders
WHERE
   ord_date between '01MAR2004'd and '30APR2004'd;

%put Clients = &client1, &client2, &client3, &client4, &client5,
              &client6;
```

**SAS 日志：**

```text
1934  %put Clients = &client1, &client2, &client3, &client4, &client5,
&client6;
Clients = 3007, 7008, 8003, 8003, 4008, 4008
```

**提示：** 在 %PUT 语句中引用带编号的宏变量列表时，必须明确列出每个宏变量。

## 存储列中所有值的单个宏变量

一般形式：

```sas
SELECT <DISTINCT> column<expression> <column|expression...>
INTO   : macro-variable separated by 'character(s)' <NOTRIM>
       <, ...>
FROM   <libref.>table <alias>;
```

### 指南

- 列中的所有行都存储在一个单个宏变量中。宏变量中的值作为列表存储，使用指定的字符分隔彼此。
- SELECT 语句可以包含多个多值单个宏变量。
- 多值单个宏变量可以与其他形式的宏变量结合使用。
- DISTINCT 选项可应用于 SELECT 子句，使得仅唯一列或表达式值存储在宏变量列表中。
- 默认情况下，在存储到宏变量之前，前导和尾随空格会被修剪。
- NOTRIM 选项可应用于 SELECT 子句中列出的一个列的值，在存储到宏变量之前，而不适用于其他列。

可以使用任何字符作为值之间的分隔符。下一个示例显示了两个单个宏变量。每个宏变量存储由查询选定的表中每行的列值。%PUT 语句导致结果写入 SAS 日志，如下所示。

```sas
LIBNAME bluesky "C:\mydata\bluesky bookstore\";
PROC SQL;
TITLE1 "Sales information for March 1 to April 30, 2004";

SELECT clientno, totsale "Total sales"
INTO :client separated by ',',
     :bksum separated by ','
FROM bluesky.orders
WHERE ord_date between '01MAR2004'd and '30APR2004'd;

%put Client = &client;
%put Sales = &bksum;
```

2004年3月1日至4月30日的销售信息

| clientNo | Total sales |
|---|---:|
| 3007 | 675 |
| 7008 | 11700 |
| 8003 | 15312.5 |
| 8003 | 1645 |
| 4008 | 1250 |
| 4008 | 1490 |
| 6090 | 797.5 |
| 2010 | 39375 |
| 2010 | 41820 |
| 5005 | 4450 |
| 7008 | 137.5 |

**SAS 日志：**

```text
611  %put Client = &client;
Client = 3007,7008,8003,8003,4008,4008,6090,2010,2010,5005,7008
612  %put Sales = &bksum;
Sales = 675,11700,15312.5,1645,1250,1490,797.5,39375,41820,4450,137.5
```

**提示：** 可以以这种方式访问各种数据字典表，以提供列名称列表作为另一个查询的输入。本章节后面将对数据字典表进行全面讨论，附录 B 中包含更多详细信息，“数据字典表描述”。

全局宏变量在宏外部创建，而局部宏变量在宏内部生成。全局宏变量存储在 SAS 会话启动时创建的全局符号表中；它们可以在 SAS 会话或作业的任何位置引用。另一方面，局部宏变量的值存储在调用宏时创建的局部符号表中。这些变量只能在使用其创建的宏内使用和修改；一旦宏结束，它们就停止存在。

如果在单个宏内同时存在同名的全局和局部宏变量，则使用局部宏变量。还需注意，宏变量驻留在内存中存储的符号表中，并且在运行之间不会清除。

**提示：** 如果您的宏结果与预期不符，请检查宏变量的作用域。在您的 SAS 语句中添加 %PUT _GLOBAL_ 和 %PUT _LOCAL_ 以在 SAS 日志中生成用户定义的局部和全局作用域宏变量的报告。虽然 %PUT _ALL_ 可用于提供局部和全局变量，但它还报告所有自动变量，导致比解决大多数问题所需的信息更多。

SAS 版本 9 新增了两个新的宏函数，%SYMLOCAL 和 %SYMGLOBAL，可用于检查特定宏变量的作用域。有关这些新函数的更多信息，请参阅第 8 章，“版本 9 中的 PROC SQL 增强功能”。

%PUT 有几个可用选项，在处理宏时很有帮助。每个都在下表中有简要描述。在每种情况下，定义的宏变量及其当前值与变量的作用域一起写入 SAS 日志。下面包含了这些语句每个生成的信息的示例。

| 语句 | 写入 SAS 日志的宏符号表 |
|---|---|
| `%PUT _ALL_` | 用户定义和自动宏变量 |
| `%PUT _AUTOMATIC_` | 所有自动宏变量 |
| `%PUT _GLOBAL_` | 用户定义的全局宏变量 |
| `%PUT _LOCAL_` | 用户定义的局部宏变量 |
| `%PUT _USER_` | 用户定义的全局和局部宏变量 |

**提示：** %GLOBAL 和 %LOCAL 语句覆盖宏变量的默认作用域。有关更多信息，请参阅《SAS 宏语言：参考》。

要引用宏变量，请在宏变量名称前添加单个 & 前缀。这允许 SAS 在处理语句时替换宏变量的值。

在 SELECT 语句的 INTO 子句中初始化的宏变量遵循 %LET 宏语句的作用域规则。当处理 INTO 子句时，会为宏变量打开适当的符号表。

通过 INTO 子句分配给宏变量的所有值均被视为使用 BEST12. 格式的文本字符串，并保留大小写。除非指定 NOTRIM 选项，否则在将值分配给宏变量时，前导和尾随空格会被移除。

**提示：** PROC SQL NOPRINT 选项阻止生成查询的结果集。当您仅运行查询以获取一组宏变量值用于输入宏程序时，它很有用。

在下一个示例中，SQL 查询中创建的宏变量被传递给宏程序，该程序生成一份或多份报告。所选期间的总销售额超过 3000 美元，且平均书价超过 25 美元，导致如以下第二个示例所示打印两份报告。

```sas
LIBNAME bluesky 'C:\mydata\bluesky bookstore\';
PROC SQL noprint;

   SELECT sum(totsale), sum(quantity),
          mean(totsale/quantity)
   INTO :bksum, :bkamt, :bkprice
   FROM bluesky.orders
   WHERE ord_date between '01MAR2004'd and '30MAY2004'd;

%macro orderck;
   %if &bkprice > 25.00 %then %do;
      PROC SQL;
         TITLE1 "Average price per book > $25 for the
                 period";
         SELECT ord_date, clientno, prodcode,
                totsale format=comma10.,
                quantity format=comma6.
         FROM bluesky.orders
         WHERE ord_date between '01MAR2004'd and
               '30MAY2004'd;
   %end;
```

