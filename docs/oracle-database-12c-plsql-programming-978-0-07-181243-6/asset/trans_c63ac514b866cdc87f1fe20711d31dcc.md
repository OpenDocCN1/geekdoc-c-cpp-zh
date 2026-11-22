

如果运行正常，您应得到以下数据集：

| KINGDOM | POPULATION | KNIGHT_NAME | START_DATE | END_DATE |
|---|---|---|---|---|
| Narnia | 77600 | Peter the Magnificent | 20-MAR-1272 | 19-JUN-1292 |
| Narnia | 77600 | Edmund the Just | 20-MAR-1272 | 19-JUN-1292 |
| Narnia | 77600 | Susan the Gentle | 20-MAR-1272 | 19-JUN-1292 |
| Narnia | 77600 | Lucy the Valiant | 20-MAR-1272 | 19-JUN-1292 |
| Narnia | 42100 | Peter the Magnificent | 12-APR-1531 | 31-MAY-1531 |
| Narnia | 42100 | Edmund the Just | 12-APR-1531 | 31-MAY-1531 |
| Narnia | 42100 | Susan the Gentle | 12-APR-1531 | 31-MAY-1531 |
| Narnia | 42100 | Lucy the Valiant | 12-APR-1531 | 31-MAY-1531 |

如果设置物理目录或文件、虚拟目录或授予权限失败，将出现如下错误：

```
SELECT kingdom_name
*
ERROR at line 1:
ORA-29913: error in executing ODCIEXTTABLEOPEN callout
ORA-29400: data cartridge error
KUP-04040: file kingdom_import.csv in UPLOAD not found
```

在继续之前，您需要修复损坏的任何部分。

> **注意**
> Oracle 假设任何物理目录都位于本地系统磁盘上。
> 如果物理目录本身就是一个虚拟目录，则可能会遇到示例中所示的错误。

### 第 5 步：合并导入源

合并操作一次处理一张表，且必须从依赖性最小的表开始。kingdom 表是没有依赖关系的表，应为包含数据的第一张表。在实际情况中，MERGE 语句会被打包到存储过程中，并用事务控制语言（TCL）命令包装，以确保两条语句都成功或都失败。TCL 要求在第一条 MERGE 语句之前设置 SAVEPOINT，在最后一条 MERGE 语句之后执行 COMMIT，并且如果某条 MERGE 语句失败，以下内容应出现在异常处理程序中：

```
ROLLBACK TO savepoint_name;
```

以下 MERGE 语句从外部管理的 kingdom_knight_import 表读取数据，并在目标表和源表的副本之间执行 LEFT JOIN 操作：

```
SQL> MERGE INTO kingdom target
  2    USING
  3      (SELECT DISTINCT
  4        k.kingdom_id
  5      ,
  6        kki.kingdom_name
  7      ,
  8        kki.population
  9      FROM kingdom_knight_import kki LEFT JOIN kingdom k
 10      ON kki.kingdom_name = k.kingdom_name
 11      AND kki.population = k.population SOURCE
 12      ON (target.kingdom_id = SOURCE.kingdom_id)
 13      WHEN MATCHED THEN
 14      UPDATE SET kingdom_name = SOURCE.kingdom_name
 15      WHEN NOT MATCHED THEN
 16      INSERT VALUES
 17      ( kingdom_seq.nextval
 18      , SOURCE.kingdom_name
 19      , SOURCE.population );
```

第 4 行仅在行已存在时才从 kingdom 表返回 kingdom_id 值。行只能在自然键值匹配时存在，这意味着第 10 行上的代理键也匹配。第 12 行的 UPDATE 语句不会更改任何内容，因为当第 10 行匹配时，第 8 行上的 kingdom_name 列值也匹配。第 14–17 行的 INSERT 语句在自然键不匹配时运行。请注意，INSERT 语句排除了目标表名，因为它使用 MERGE 语句的目标表。INSERT 语句中的源值来自 kingdom 表的相对补集，即 kingdom_knight_import 表。这些是来自导入源文件的新行。

合并操作应报告合并的行数，这可能超过插入到表中的新行数。您可以使用以下查询确认插入的行数：

```
SQL> SELECT * FROM kingdom;
```

它返回以下内容：

| KINGDOM_ID | KINGDOM_NAME | POPULATION |
|---|---|---|
| 1 | Narnia | 42100 |
| 2 | Narnia | 77600 |

请注意，ON 子句应使用自然键，嵌套的 UPDATE 语句必须 SET 一个不在 ON 子句中的列。将第 12 行从 kingdom_name 更改为 kingdom_id 会引发以下错误消息：

```
ON (target.kingdom_id = SOURCE.kingdom_id)
*
ERROR at line 9:
ORA-38104: Columns referenced in the ON Clause cannot be updated:
"TARGET"."KINGDOM_ID"
```

第二条 MERGE 语句只有在导入源文件中的新行在 kingdom 表中有匹配行时才能工作。这就是为什么它在对 knight 表执行外连接之前，先在 Kingdom 和 kingdom_knight_import 表之间执行 INNER JOIN 操作。

以下是第二条 MERGE 语句：

```
SQL> MERGE INTO knight target
  2  USING
  3  (SELECT kn.knight_id
  4  , k.kingdom_id
  5  , kki.knight_name
  6  , kki.allegiance_start_date
  7  , kki.allegiance_end_date
  8  FROM kingdom k
  9  INNER JOIN kingdom_knight_import kki
 10  ON k.kingdom_name = kki.kingdom_name
 11  AND kki.population = k.population
 12  LEFT JOIN knight kn
 13  ON k.kingdom_id = kn.kingdom_allegiance_id
 14  AND kki.knight_name = kn.knight_name
 15  AND kki.allegiance_start_date = kn.allegiance_start_date
 16  AND kki.allegiance_end_date = kn.allegiance_end_date) source
 17  ON (target.knight_id = source.knight_id)
 18  WHEN MATCHED THEN
 19  UPDATE SET target.knight_name = source.knight_name
 20  WHEN NOT MATCHED THEN
 21  INSERT
 22  ( knight_id
 23  , knight_name
 24  , kingdom_allegiance_id
 25  , allegiance_start_date
 26  , allegiance_end_date)
 27  VALUES
 28  ( knight_seq.nextval
 29  , source.knight_name
 30  , source.kingdom_id
 31  , source.allegiance_start_date
 32  , source.allegiance_end_date);
```

尽管它的工作方式与上一条 MERGE 语句相同，但提供源的查询使用 INNER JOIN 运算符来确认存在匹配的 kingdom。只有在存在有效的 kingdom 时，它才会检查导入源中是否存在新的 knight。第 15 行上的匹配条件是 knight 表的代理键值。这与前一条 MERGE 语句的规则相同。

第 20–24 行显示了 INSERT 语句的覆盖语句。除了没有目标表名之外，INSERT 语句的工作方式与独立时相同。此数据集的查询需要几个 SQL*Plus 格式化命令，以便在此书中显示得更整齐，如下所示：

```
COLUMN knight_id FORMAT 999 HEADING "Knight ID #"
COLUMN knight_name FORMAT A22 HEADING "Knight Name"
COLUMN kingdom_allegiance_id FORMAT 999 HEADING "Allegiance|ID #"
COLUMN allegiance_start_date FORMAT A9 HEADING "Start|Date"
COLUMN allegiance_end_date FORMAT A9 HEADING "End|Date"
```

查询如下：

```
SQL> SELECT * FROM knight;
```

knight 表应产生以下行：

| Knight ID # | Knight Name | Allegiance ID # | Start Date | End Date |
|---|---|---|---|---|
| 1 | Peter the Magnificent | 2 | 20-MAR-72 | 19-JUN-92 |
| 2 | Edmund the Just | 2 | 20-MAR-72 | 19-JUN-92 |
| 3 | Susan the Gentle | 2 | 20-MAR-72 | 19-JUN-92 |
| 4 | Lucy the Valiant | 2 | 20-MAR-72 | 19-JUN-92 |
| 5 | Peter the Magnificent | 1 | 12-APR-31 | 31-MAY-31 |
| 6 | Edmund the Just | 1 | 12-APR-31 | 31-MAY-31 |
| 7 | Susan the Gentle | 1 | 12-APR-31 | 31-MAY-31 |
| 8 | Lucy the Valiant | 1 | 12-APR-31 | 31-MAY-31 |

在本步骤结束时，您将看到 kingdom 和 knight 表的结果。kingdom 表中应有两行，对应纳尼亚的两个时代；knight 表中应有八行，对应四个佩文西儿童的两次来访，他们在这个神话之地成为国王和女王（至少在前两本书中）。

验证合并数据能力的方法是向 kingdom_import.csv 文件添加一行，这将为 Caspian X 提供以下额外行：

```
'Narnia', '40100', 'Caspian X', '31-MAY-1531', '30-SEP-1601',
```

运行合并语句后，您将看到 kingdom 表中之前的两行增加了一行，knight 表中之前的八行增加了一行。语句的 UPDATE 子句将现有的 knight_id 代理键值重新赋给同一列，因此没有净变化。

## 事务控制语言（TCL）

事务控制语言（TCL）是在多个表中更改数据时保证全有或全无方法的能力。表 B-6 涵盖了 TCL 中用于管理事务的关键命令。

良好的编程实践是在开始一组用于更改相关数据的 DML 语句之前设置 SAVEPOINT 语句。然后，如果在某个 DML 语句中遇到失败，可以使用 ROLLBACK 语句撤销已完成的 DML 语句。当所有更改都成功完成后，使用 COMMIT 命令使更改永久生效。

以下示例展示了在 PL/SQL 过程范围内向两个表写入数据：

```
SQL> CREATE OR REPLACE PROCEDURE tandem
  2  ( pv_parent_text VARCHAR2,
  3  , pv_child_text VARCHAR2 ) IS
  4

  5  -- Declare local variable to hold primary key for later use.
  6  lv_foreign_key NUMBER;
  7

  8  BEGIN

