

现在，如果我切换到另一个窗口并指定一个 7 位 ASCII 客户端，我将看到截然不同的结果：

```
$ export NLS_LANG=AMERICAN_AMERICAN.US7ASCII
$ sqlplus oda
Enter password:
```

```
EODA@ORA12CR1> select data, dump(data) dump from t;

D DUMP
-
------------------------------------
a Typ=1 Len=1: 224
a Typ=1 Len=1: 225
a Typ=1 Len=1: 226
```

请注意，在 7 位会话中，我收到了三次字母“a”，且没有任何变音符号。然而，DUMP 函数显示，数据库中实际上有三个不同的独立字符，而不仅仅是字母“a”。数据库中的数据并未改变——只是该客户端接收到的值不同。如果此客户端将数据检索到主机变量中，如下所示：

```
EODA@ORA12CR1> variable d varchar2(1)
EODA@ORA12CR1> variable r varchar2(20)
EODA@ORA12CR1> begin
2 select data, rowid into :d, :r from t where rownum = 1;
3 end;
4 /
PL/SQL procedure successfully completed.
```

接下来，对它不做任何处理，直接将其发回数据库：

```
EODA@ORA12CR1> update t set data = :d where rowid = chartorowid(:r);
1 row updated.
EODA@ORA12CR1> commit;
Commit complete.
```

我会在原始的 8 位会话中观察到，我丢失了一个原始字符。它被普通的 7 位 a 取代，而不是我之前拥有的花哨的 à。

```
EODA@ORA12CR1> select data, dump(data) dump from t;

D DUMP
-
------------------------------------
a Typ=1 Len=1: 97
à Typ=1 Len=1: 225
à Typ=1 Len=1: 226
```

## SQL DUMP 函数

Oracle SQL DUMP 函数允许你显示数据值的数据类型代码、字节长度和内部表示（也可选显示字符集名称）。其语法如下：

```
DUMP( expression [,return_format [,start_position [,length ]] )
```

默认的 return_format 是 10（十进制），可以是以下任意值：8、10、16、1008、1010、1016 或 1017。其中，8 表示八进制表示法，10 表示十进制，16 表示十六进制，17 表示单个字符，1008 表示带字符集名称的八进制，1010 表示带字符集名称的十进制，1016 表示带字符集名称的十六进制，1017 表示带字符集名称的单个字符。以下示例转储有关“a”字符的信息：

```
EODA@ORA12CR1> select dump('a'), dump('a',8), dump('a',16) from dual;
DUMP('a')      DUMP('a',8)      DUMP('a',16)
```

```
----------------------------------------
Typ=96 Len=1: 97 Typ=96 Len=1: 141 Typ=96 Len=1: 61
----------------------------------------
```

其中，97、141 和 61 分别是“a”字符在十进制、八进制和十六进制表示法下对应的 ASCII 码。返回的数据类型代码 Typ=96 表示 CHAR 数据类型（有关 Oracle 数据类型代码及其含义的完整列表，请参阅 Oracle Database SQL 语言参考手册）。

这演示了在具有异构字符集的环境中产生的直接影响，即客户端和数据库使用不同的 NLS 设置。这是需要注意的事项，因为它在许多情况下都会发挥作用。例如，如果 DBA 使用已弃用的旧版 EXP 工具提取信息，他可能会观察到以下警告。

```
[tkyte@desktop tkyte] exp userid=eoda tables=t
Export: Release 12.1.0.1.0 - Production on Thu Jan 9 16:11:24 2014
Copyright (c) 1982, 2013, Oracle and/or its affiliates.  All rights reserved.
Password:
Connected to: Oracle Database 12c Enterprise Edition Release 12.1.0.1.0 - 64bit Production
With the Partitioning, OLAP, Advanced Analytics and Real Application Testing options
Export done in US7ASCII character set and UTF8 NCHAR character set
server uses WE8MSWIN1252 character set (possible charset conversion)
About to export specified tables via Conventional Path
...
```

此类警告应被非常严肃地对待。如果你出于删除表然后使用 IMP 重新创建表的目的导出此表，你会发现该表中的所有数据现在都变成了普通的 7 位数据！当心意外的字符集转换。

> **注意** 非意图的字符集转换问题并不影响每个工具，也不以相同的方式影响每个工具。例如，如果你使用推荐的 Data Pump 导出/导入过程，你会发现导出始终在包含数据的数据库的字符集中执行，而与客户端的 NLS 设置无关。这是因为 Data Pump 在数据库服务器本身中运行；它根本不是客户端工具。同样，Data Pump 导入始终会将要导入文件中的数据从源数据库的字符集转换为目标数据库的字符集——这意味着使用 Data Pump 时仍然可能发生字符集转换（如果源数据库和目标数据库具有不同的字符集），但方式与旧版 EXP/IMP 工具不同！

但也要注意，一般来说，字符集转换是必要的。如果客户端期望以特定字符集接收数据，那么用不同的字符集发送信息将是灾难性的。

> **注意** 我强烈建议每个人通读 *Oracle Database 全球化支持指南* 文档。它对 NLS 相关问题的深入探讨远超我们在此的范围。任何创建将在全球（甚至跨国边界）使用的应用程序的人都需要掌握该文档中包含的信息。

现在我们对字符集及其对我们的影响有了初步了解，让我们来看看 Oracle 提供的字符串类型。

## 字符串

Oracle 中有四种基本的字符串类型，即 CHAR、VARCHAR2、NCHAR 和 NVARCHAR2。所有字符串在 Oracle 中都以相同的格式存储。在数据库块上，它们将带有 1 到 3 字节的前导长度字段，后跟数据；当它们为 NULL 时，将表示为单个字节值 0xFF。

> **注意** 尾部 NULL 列在 Oracle 中消耗 0 字节存储。这意味着，如果表中的最后一列是 NULL，Oracle 对其不存储任何内容。如果最后两列都为 NULL，则两者均不存储任何内容。但是，如果位置中 NULL 列之后的任何列 *不是 null*，则 Oracle 将使用本节描述的 null 标志来指示缺失值。

如果字符串长度小于或等于 250（0x01 到 0xFA），Oracle 将使用 1 个字节表示长度。所有长度超过 250 字节的字符串将带有标志字节 0xFE，后跟 2 个字节表示长度。因此，存储单词 `Hello World` 的 VARCHAR2(80) 在数据块上的样子可能如图 12-1 所示。

![](img/2b8389b81912e22221587e2bf29b93f3_524_0.png)

另一方面，存储相同数据的 CHAR(80) 将如图 12-2 所示。

![](img/2b8389b81912e22221587e2bf29b93f3_524_1.png)

CHAR/NCHAR 实际上只不过是伪装的 VARCHAR2/NVARCHAR2 这一事实让我认为，真正需要考虑的字符串类型只有两种，即 VARCHAR2 和 NVARCHAR2。我在任何应用程序中都从未找到过 CHAR 类型的用途。由于 CHAR 类型始终用空格将结果字符串填充到固定宽度，我们很快就会发现，它在表段和任何索引段中都消耗最大存储空间。这已经够糟糕了，但还有另一个重要原因要避免 CHAR/NCHAR 类型：它们会在需要检索此信息的应用程序中造成混淆（许多应用程序在存储数据后无法“找到”其数据）。其原因与字符串比较规则及其执行的严格程度有关。让我们在一个简单的表中使用“Hello World”字符串来演示：

```
EODA@ORA12CR1> create table t
  2  ( char_column   char(20),
  3  varchar2_column varchar2(20)
  4  )
  5  /
Table created.
```

```
EODA@ORA12CR1> insert into t values ( 'Hello World', 'Hello World' );
1 row created.
```

```
EODA@ORA12CR1> select * from t;
CHAR_COLUMN            VARCHAR2_COLUMN
---------------------- ----------------------
Hello World            Hello World
```

