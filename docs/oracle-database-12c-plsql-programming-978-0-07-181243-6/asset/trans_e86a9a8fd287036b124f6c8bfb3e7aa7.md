

已插入两行且未指定任何显式代理键值，让我们检查一下Oracle Database 12c是否处理正确。使用简单的连接查询，如

```
SQL> SELECT *
2 FROM customer c INNER JOIN preference p USING(customer_id);
```

应返回

| CUSTOMER_ID | CUSTOMER_NAME | PREFERENCE_ID | PREFERENCE_NAME |
|---|---|---|---|
| 1 | 斯科特先生 | 1 | 罗慕兰艾尔 |

结果表明此方法有效。即将介绍的“标识列”部分展示了如何使用这些列。

## 显式空值插入的默认值

Oracle数据库长期以来允许为任何列输入默认值。虽然可以覆盖该行为，但需要在INSERT语句中显式提供null值。Oracle Database 12c现在允许您在选择提供显式null值时分配默认值：

```
SQL> CREATE TABLE essay
2 ( essay_name VARCHAR2(30) DEFAULT essay_s.nextval
3 , essayist VARCHAR2(30)
4 , published DATE DEFAULT TRUNC(SYSDATE)
5 , text CLOB
6 , CONSTRAINT essay_pk
7 PRIMARY KEY (essay_name, essayist, published));
```

第4行保证，任何尝试排除发布日期的操作都会导致插入当前日期。如附录C中SQL内置函数所述，`TRUNC`函数会去除任何日期时间数据类型的小时和分钟。在Oracle数据库中，所有DATE数据类型都是日期时间戳。

以下INSERT语句向essay表添加一行。它在Oracle Database 11g和Oracle Database 12c中的工作方式相同。它将当前日期减去小时、分钟和秒插入published列。之所以这样做，是因为published列不在覆盖签名的列列表中。

```
INSERT INTO essay
( essay_name
, essayist
, text )
VALUES
('Why Would I Want to be Superman'
,'21-SEP-2011'
,'At one point or another, everyone has wanted to be someone ...');
```

如果将published列添加到覆盖签名中，则可以插入显式null值。该显式null值会覆盖标准默认值。在Oracle Database 12c之前，无法阻止该覆盖值。Oracle Database 12c提供ON NULL短语，以便您防止将显式null值插入列中。

您可以通过对CREATE TABLE语句的第4行进行以下更改来更改该值：

```
4 , published DATE DEFAULT ON NULL TRUNC(SYSDATE)
```

ON NULL短语确保您无法向published列插入null值。此类更改消除了对数据库触发器的需求，该触发器可防止在Oracle Database 11g数据库中向列插入null值。

## 标识列

数据库社区（竞争对手）长期以来一直抨击Oracle，因为其没有标识列。标识列支持行的自动编号。此类列通常保存代理键，即人工编号序列。

Oracle Database 12c提供标识操作符。或许更好的消息是，Oracle Database 12c提供了生成标识值的选项。基本标识列通常使用id作为其标签，除非您更改列名，否则Oracle支持该惯例。

**提示**：使用表名加`_id`后缀而非`id`后缀作为标识列名称是更好的做法。

以下创建一个包含两列的表，一个标识列和一个文本列：

```
SQL> CREATE TABLE identity
2   ( id NUMBER GENERATED ALWAYS AS IDENTITY
3   , text VARCHAR2(10) );
```

示例表允许我们从INSERT语句中排除id列。如果只有一列，我们就必须为id列提供一个值。编写覆盖签名更简单，这是一种命名表示法。覆盖签名在表名和VALUES或子查询子句之间添加一个列表。

当前的标识表示例尽可能精简，因为默认标识行为是ALWAYS，这意味着您无法在id列中手动输入标识值，并且由于表中没有其他列，您无法插入一行。只有当表包含两个或更多列时，才能向带有标识列的表插入行，就像我们在示例中所做的那样。

使用INSERT语句的正确方式是从列列表中排除id标识列，如下所示：

```
SQL> INSERT INTO identity (text) VALUES ('one');
```

Oracle为何选择ALWAYS作为默认值？Oracle文档未作解释，但让我猜测一下：如果您使用BY DEFAULT并输入高于当前生成序列值的数字，则可以在没有主键或唯一约束的情况下重复列值，并在表具有主键或唯一约束时导致插入表操作失败。

附录B有一个“标识列”部分，描述了如何使用标识列。简言之，您将熟悉INSERT语句的RETURNING INTO子句，因为标识列的序列是系统生成的序列，您无法轻易访问。您可以查看附录B中“将标识列映射到序列”侧边栏以了解详细信息。

标识列改变了我们在Oracle数据库中工作的方式。至少，当我们不支持旧版代码（例如Oracle E-Business Suite的代码库）时，它们改变了我们的工作方式。Oracle Database 12c的采用方法应该意味着我们停止使用sequence.nextval和sequence.currval。该模型允许我们在事务范围内管理代理主键和外键值。

标识列要求我们使用INSERT语句的RETURNING INTO子句。它允许我们从INSERT语句中捕获最后一个序列值到局部变量中。然后，我们可以重用局部变量并将其作为外键分配给依赖表。当然，这假设我们在PL/SQL块中的事务单元内管理对这些表的插入。

## 字符串和原始类型的增大尺寸限制

VARCHAR2、NVARCHAR2和RAW数据类型的最大尺寸现在在SQL中可配置。当max_string_size参数设置为STANDARD时，您可以让其保持4,000字节。或者，您可以将max_string_size参数设置为EXTENDED，最大尺寸将变为32,767字节。

从Oracle Database 11g升级的开发人员应该清楚这一增大尺寸限制的积极方面。在那里，您可以拥有32,767字节的PL/SQL VARCHAR2、NVARCHAR2或RAW，但无法将其存储在相同数据类型的列中。现在您可以这样做。

## 将SQL语句结果传递给外部程序

在Oracle Database 12c之前，您必须将SELECT语句返回到SQL或PL/SQL数据类型。这意味着在PL/SQL程序中获取嵌入式查询需要更多步骤。外部程序必须通过使用匹配的标量或复合数据类型来访问结果。复合数据类型通常是SQL表、PL/SQL系统引用游标或来自管道表函数的SQL结果集。

Oracle Database 12c在dbms_sql包中为您提供了一个新的return_results过程。本节包含一个示例，向您展示如何使用此过程和包。

该功能镜像了微软的共享源公共语言基础结构(CLI)。根据David Stutz于2002年3月发表在微软开发者网络(MSDN)上的文章“微软共享源CLI实现”，“微软构建共享源CLI，以便研究人员、学生、教授和其他感兴趣的开发者可以教授、学习和实验高级计算机语言基础结构。”同一文还表明，微软将共享源CLI实现授权给任何同意仅为非商业目的修改其CLI代码的人。然而，在2009年，微软将C#和CLI添加到社区承诺适用的规范列表中。这意味着（虽然我不是律师）任何人都可以安全地实现它，而无需担心来自微软的专利诉讼。

维基百科有一篇关于CLI的不错文章，网址为：[关于CLI的维基百科条目](http://en.wikipedia.org/wiki/Common_Language_Infrastructure)

