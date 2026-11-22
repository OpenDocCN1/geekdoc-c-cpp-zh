

在运行每条语句后删除支持分析的数据。替换变量消除了每次清理 plan_table 的需要。替换变量还允许为唯一的 statement_id 使用不同的关键字，从而确保它们不会相互冲突。FOR 关键字位于您正在分析的 SELECT、INSERT、UPDATE 或 DELETE 语句之前。

本节使用的语句如下：

```
EXPLAIN PLAN
SET STATEMENT_ID = 'ainput'
FOR
SELECT DISTINCT
r.rental_id
, c.contact_id
, tu.check_out_date
, tu.return_date AS return_date
FROM member m INNER JOIN contact c
ON m.member_id = c.member_id
INNER JOIN transaction_upload tu
ON c.first_name = tu.first_name
AND NVL(c.middle_name, 'x') = NVL(tu.middle_name, 'x')
AND c.last_name = tu.last_name
AND tu.account_number = m.account_number LEFT JOIN rental r
ON c.contact_id = r.customer_id
AND tu.check_out_date = r.check_out_date
AND tu.return_date = r.return_date;
```

如果从 SQL*Plus 命令行界面运行该语句，系统会提示您输入输入值或 statement_id 值。示例将 query1 作为 statement_id 值并运行 EXPLAIN PLAN 语句。EXPLAIN PLAN 语句在数据库实例的 plan_table 中生成多行数据。

## DBMS_XPLAN 包

dbms_xplan 包允许您分析语句的性能。它返回操作的格式化输出、访问的表、处理的行、管理的字节以及处理操作所需的时间。

表 A-5 说明了 dbms_xplan 包针对内部托管表的表访问模式。

除了内部托管表访问外，还有 EXTERNAL TABLE ACCESS、RESULT CACHE 和 MAT_VIEW REWRITE ACCESS。它们分别通过外部访问、结果缓存检索以及编写利用物化视图的查询来管理表检索。

dbms_xplan 提供的三个索引操作是 AND-EQUAL、INDEX 和 DOMAIN INDEX。AND-EQUAL 操作合并一个或多个索引扫描的结果。DOMAIN INDEX 操作查找用于连接操作的域索引。表 A-6 说明了六种 INDEX 扫描模式。

> **数据库统计信息是否是最新的？**
> 有些 DBA 违背 Oracle 的指导禁用了统计信息。因此，在运行 EXPLAIN PLAN 语句之前，请确保更新统计信息；否则，您可能会调整错误的统计信息。

| 表访问模式 | 描述 |
|---|---|
| FULL | 读取表中的每一行 |
| CLUSTER | 通过索引簇键读取数据 |
| HASH | 读取带有匹配哈希键的表中的一行或多行 |
| BY INDEX ROWID | 按特定索引 ROWID 值读取行 |
| BY USER ROWID | 使用绑定变量、文字值或 WHERE CURRENT OF CURSOR 子句提供的 ROWID 值读取行 |
| BY GLOBAL INDEX ROWID | 使用来自全局分区索引的 ROWID 读取行 |
| BY LOCAL INDEX ROWID | 使用来自局部分区索引的 ROWID 读取行 |
| SAMPLE | 使用 SAMPLE 子句返回的 ROWID 读取行 |

## 表 A-5. SQL 调优内部表访问模式

位图操作与索引操作类似。dbms_xplan 提供五种 BITMAP 扫描模式，如表 A-7 所列和说明。dbms_xplan 提供三种连接操作。CONNECT BY 操作对 DML 语句中前面步骤的输出执行层次自连接。MERGE JOIN 操作对 DML 语句中前面步骤的输出执行归并连接。NESTED LOOPS 操作对 DML 语句中前面步骤的输出执行嵌套循环查找和比较。dbms_xplan 还提供四种哈希连接操作：OUTER（外连接）、ANTI（反连接）、SEMI（半连接）和 CARTESIAN（笛卡尔连接）。还有集合、杂项、分区和聚合操作。有关所有这些操作的更多信息，请参阅 Oracle Database Performance Tuning Guide 12c Release。

| 索引扫描 | 描述 |
|---|---|
| UNIQUE SCAN | 读取唯一索引以获取单个行地址——ROWID 值 |
| RANGE SCAN | 读取索引以获取一系列值——返回多个 ROWID 值 |
| FULL SCAN | 通过键顺序读取索引中的每个条目 |
| SKIP SCAN | 读取索引键中的非前导列 |
| FULL SCAN (MAX/MIN) | 读取索引以获取最高值或最低值 |
| FAST FULL SCAN | 按块顺序读取索引中的每个条目，并在可能的情况下使用多块读取 |

## 表 A-6. SQL 调优 INDEX 扫描模式

| 位图扫描 | 描述 |
|---|---|
| CONVERSION | 将 ROWID 值转换为位图，或将位图转换为 ROWID |
| INDEX | 从位图中检索值或一系列值 |
| MERGE | 合并多个位图 |
| MINUS | 从一个位图中减去另一个位图 |
| OR | 创建两个位图的按位 OR |

## 表 A-7. SQL 调优 BITMAP 扫描模式

您使用 dbms_xplan 包的 DISPLAY 函数来访问和格式化数据，如下所示：

```
SELECT *
FROM TABLE(dbms_xplan.display(NULL, 'query1'));

```

它生成以下输出（为页面格式化并略作截断）：

```
PLAN_TABLE_OUTPUT
------------------------------------
Plan hash value: 3289798709

------------------------------------
| Id | Operation | Name | Rows | Bytes |
------------------------------------
| 0 | SELECT STATEMENT | | 229 | 24274 |
| 1 | HASH UNIQUE | | 229 | 24274 |
| * 2 | HASH JOIN OUTER | | 229 | 24274 |
| 3 | VIEW | | 4 | 248 |
| * 4 | HASH JOIN | | 4 | 572 |
| * 5 | HASH JOIN | | 15 | 1230 |
| 6 | TABLE ACCESS FULL | MEMBER | 9 | 180 |
| 7 | TABLE ACCESS FULL | CONTACT | 15 | 930 |
| 8 | EXTERNAL TABLE ACCESS FULL | TRANSACTION_UPLOAD | 8168 | 486K |
| 9 | TABLE ACCESS FULL | RENTAL | 4689 | 201K |
------------------------------------
```

谓词信息（按操作 ID 标识）：

```
2 - access("TU"."RETURN_DATE"="R"."RETURN_DATE"(+) AND
"TU"."CHECK_OUT_DATE"="R"."CHECK_OUT_DATE"(+) AND
"C"."CONTACT_ID"="R"."CUSTOMER_ID"(+))

4 - access("C"."FIRST_NAME"="TU"."FIRST_NAME" AND
NVL("C"."MIDDLE_NAME",'x')=NVL("TU"."MIDDLE_NAME",'x') AND
"C"."LAST_NAME"="TU"."LAST_NAME" AND
"TU"."ACCOUNT_NUMBER"="M"."ACCOUNT_NUMBER")

5 - access("C"."MEMBER_ID"="M"."MEMBER_ID")
```

注意

- 此语句使用了动态采样

已选 30 行。

输出中的 Cost 列被截断，但最初该语句的成本值为 50。此示例的直接问题是查询访问了外部表，如第 8 行所示。第 8 行还告诉我们，由于外部表读取，我们正在处理 486KB 的数据。我们可以做出的最大改进是将数据从外部表复制到内部表。以下显示了执行计划以及处理的行和字节。重新运行输出后，处理字节从 486KB 下降到 61 字节。您看不到的是，通过将数据移动到内部表，成本值从 50 降至 34。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_723_0.png)

## PLAN_TABLE_OUTPUT

```
Plan hash value: 3624831533

--------------------------------------------------------------------------------
| Id | Operation             | Name               | Rows  | Bytes   |
--------------------------------------------------------------------------------
|  0 | SELECT STATEMENT      |                    |   400 | 42400   |
|  1 |  HASH UNIQUE          |                    |   400 | 42400   |
|*  2 |  HASH JOIN OUTER      |                    |   400 | 42400   |
|  3 |   VIEW                |                    |   400 | 42400   |
|  4 |    NESTED LOOPS       |                    |     7 |  1434   |
|*  5 |     HASH JOIN         | MEMBER             |    15 |  1230   |
|  6 |      TABLE ACCESS FULL| MEMBER             |     9 |   180   |
|  7 |      TABLE ACCESS FULL| CONTACT            |    15 |   930   |
|*  8 |     INDEX RANGE SCAN  | IMPORT_DATE_RANGE  |     1 |    61   |
|  9 |    TABLE ACCESS FULL  | RENTAL             |  4689 |  201K   |
--------------------------------------------------------------------------------
```

## 谓词信息（按操作 ID 标识）：

```
   2 - access("TU"."RETURN_DATE"="R"."RETURN_DATE" (+) AND
       "TU"."CHECK_OUT_DATE"="R"."CHECK_OUT_DATE"(+) AND
       "C"."CONTACT_ID"="R"."CUSTOMER_ID"(+))
   5 - access("C"."MEMBER_ID"="M"."MEMBER_ID")
   8 - access("TU"."ACCOUNT_NUMBER"="M"."ACCOUNT_NUMBER" AND
       "C"."LAST_NAME"="TU"."LAST_NAME" AND
       "C"."FIRST_NAME"="TU"."FIRST_NAME" AND
       NVL("C"."MIDDLE_NAME",'x')=NVL("TU"."MIDDLE_NAME",'x'))
```

## 注意

```
- dynamic sampling used for this statement

31 rows selected.
```

通过使用内部表，我们已经获得了一些性能提升。现在，让我们添加三个索引，通过改变数据库访问数据的方式来加速性能：

```
SQL> CREATE UNIQUE INDEX natural_key_rental
  2 ON rental(rental_id, customer_id, check_out_date, return_date);
SQL> CREATE UNIQUE INDEX member_account
  2 ON member(member_id, account_number);
SQL> CREATE UNIQUE INDEX contact_member
  2 ON contact(contact_id, member_id, last_name, first_name
  3 ,NVL(middle_name,'x'));

```

