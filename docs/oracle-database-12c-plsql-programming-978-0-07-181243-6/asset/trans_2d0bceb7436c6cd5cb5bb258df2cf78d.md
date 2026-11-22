

```
END; ... same as previous bulk insert example ... /
```

第 24 行的 FORALL 语句读取 lv_fulltitle 集合，并更新满足 WHERE 子句条件的行。与 INSERT 语句一样，在批量更新记录时，您应判断 COMMIT 语句应放置的位置。

## DELETE 语句

在 FORALL 循环的范围内，批量 DELETE 语句的工作方式与批量 INSERT 和 UPDATE 语句相同。先前的讨论主要集中在使用并行标量集合或记录集合来执行批量插入和更新。虽然对 INSERT 和 UPDATE 语句来说，使用记录集合是首选方案，但对 DELETE 语句来说，使用记录集合并非最佳方案。您可以安全地使用单个标量代理键集合来标识明确数值中的唯一行。

以下示例代码使用标量数值集合来执行批量删除操作：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_244_0.png)

```
SQL> DECLARE
   2  -- Define a table of a scalar number data type.
   3  TYPE id_table IS TABLE OF NUMBER;
   4  -- Declare a collection variable.
   5  lv_id  ID_TABLE;
   6  /* Declare an explicit cursor to return the primary key
   7  value from a table. */
   8  CURSOR c IS
   9  SELECT item_id AS id
  10  FROM item;
  11  BEGIN
  12  OPEN c;
  13  LOOP
  14  FETCH c
  15  BULK COLLECT INTO lv_id LIMIT 10;
  16  EXIT WHEN lv_id.COUNT = 0;
  17  -- Bulk update statement in a FORALL loop.
  18  FORALL i IN lv_id.FIRST..lv_id.LAST
  19  DELETE
  20  FROM item_temp
  21  WHERE item_id = lv_id(i);
  22  /* Print the number of rows inserted per iteration. */
  23  dbms_output.put_line('['||SQL%ROWCOUNT||']');
  24  END LOOP;
  25  END;
  26  /
```

第 3 行定义了 id_table 标量集合，第 5 行声明了该数据类型的局部变量。第 18 至 21 行展示了如何针对 item_id 主键列编写批量 DELETE 语句。

本节演示了如何使用批量集合和 FORALL 语句。批量 DML 语句相比逐行处理能提供显著的性能提升。您应寻找能够提升应用程序吞吐量的使用机会。

## %BULK_EXCEPTION 处理

在本“批量语句”部分开头，表 5-8 介绍了两个批量集合属性：%BULK_ROWCOUNT 和 %BULK_EXCEPTION。通过将 SQL（针对最后一条隐式 DML 语句）与 %BULK_ROWCOUNT 批量集合属性（即 SQL%BULK_ROWCOUNT）相结合，您可以获取批量语句插入、更新或删除的行数。%BULK_ROWCOUNT 批量集合属性返回最后一条 INSERT、UPDATE 或 DELETE 语句的总行数、强制限制或剩余行数。

%BULK_EXCEPTION 返回三个字段值：COUNT、ERROR_INDEX 和 ERROR_CODE。ERROR_CODE 值是正整数，这意味着您需要在查找其错误消息之前，将任何 ERROR_CODE 值乘以 –1。您可以先将 SQL 与 %BULK_EXCEPTION 集合属性相结合，然后在字段名前使用组件选择符 (.) 来访问这些字段，如下所示：

```
SQL> SQL%BULK_EXCEPTIONS.COUNT
```

Oracle 的异常处理模型与大多数编程语言类似——简单直接。当程序遇到错误时，它会引发异常（在 Java 编程语言中，它会抛出异常）。异常捕获并处理抛出的异常，异常通常会停止程序。

批量处理有两种选项。默认选项接受默认异常处理范式，并在出现单个错误时停止处理程序逻辑。覆盖选项允许您记录错误并继续批量处理，直到 INSERT、UPDATE 或 DELETE 语句完成。您可以通过向 FORALL 语句追加 SAVE EXCEPTIONS 子句来覆盖默认行为。批量异常会引发 ORA-24381 错误代码。您需要定义用户自定义异常（在第 3 章中简要介绍，在第 7 章中详细介绍）来管理批量异常，因为标准包中没有针对批量异常的预定义异常。

以下示例演示了如何处理批量异常。它与前一个示例相比做了一些更改。记录类型不同，并且 item_title 和 item_type 列上的唯一约束在程序运行时会引发一些错误。这些错误很重要，因为它们展示了如何处理批量异常。

```
SQL> DECLARE
  2   /* Define a record type. */
  3   TYPE item_record IS RECORD
  4   (
  5     id           NUMBER
  6   , title        VARCHAR2(60)
  7   , type         VARCHAR2(60));
  8   /* Define a collection based on the record data type. */
  9   TYPE item_table IS TABLE OF ITEM_RECORD;
 10  /* Declare a variable of the collection data type. */
 11  lv_fulltitle   ITEM_TABLE;
 12  /* Declare an explicit cursor. */
 13  CURSOR c IS
 14  SELECT item_id AS id
  15  ,      item_title AS title
  16  ,      item_type AS type
 17  FROM   item;
 18  /* Declare a bulk error and map it to Oracle’s error code. */
 18 bulk_error EXCEPTION;
19 PRAGMA EXCEPTION_INIT(bulk_error, -24381);
20 BEGIN
21 OPEN c;
22 LOOP
23 FETCH c
24 BULK COLLECT INTO lv_fulltitle LIMIT 5;
25 EXIT WHEN lv_fulltitle.COUNT = 0;
26 FORALL i IN lv_fulltitle.FIRST..lv_fulltitle.LAST SAVE EXCEPTIONS
27 INSERT INTO item_temp
28 VALUES
29 (lv_fulltitle(i).id
30 , lv_fulltitle(i).title
31 , lv_fulltitle(i).type );
32 /* Print the number of rows inserted per iteration. */
33 dbms_output.put_line(
34 '['||SQL%ROWCOUNT||'] Inserted Successfully');
35 END LOOP;
36 EXCEPTION
37 WHEN bulk_error THEN
38 /* Print the count of bulk errors. */
39 dbms_output.put_line(
40 '['||SQL%ROWCOUNT||'] Inserted Successfully');
41 /* Print individual errors. */
42 FOR i IN 1..SQL%BULK_EXCEPTIONS.COUNT LOOP
43 dbms_output.put_line('('
44 || SQL%BULK_EXCEPTIONS(i).ERROR_INDEX ||') '||
45 SQLERRM(-1 * SQL%BULK_EXCEPTIONS(i).ERROR_CODE) ||')');
46 END LOOP;
47 END;
48 /
```

第 18 行和第 19 行声明了用户自定义异常和预编译指令，将 ORA-24381 异常映射到 bulk_error 异常处理程序。第 24 行将每次 FORALL 循环调用的批量插入 LIMIT 设置为五行。第 26 行的 FORALL 语句末尾带有 SAVE EXCEPTIONS 子句，确保在 FORALL 完成批量 INSERT 语句时收集异常。

第 45 行使用复杂调用参数调用 SQLERRM 函数。虽然调用参数应为负数，但 %BULK_EXCEPTION 语句的 error_code 字段返回正整数。这就是为什么我们将其乘以负逆数（即 -1）。

它会产生以下类型的结果：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_246_0.png)

- [5] 已成功插入
- [5] 已成功插入
- [5] 已成功插入
- [5] 已成功插入
- [4] (ORA-00001: 唯一约束 (.) 被违反)
- [5] (ORA-00001: 唯一约束 (.) 被违反)

匿名块为每个批量 INSERT 语句处理五行。在最后一个包含五行的批量 INSERT 语句中，三行成功插入，两行被拒绝。被拒绝的两行违反了组合上的 UNIQUE 数据库约束（在附录 A 中介绍）。第四个批量 INSERT 语句完成时引发 ORA-24381 异常，并将控制权转移到异常块。

本节向您展示了如何管理批量 DML 语句。

## 复习部分

本节描述了关于批量语句的以下要点：

- 批量处理可以使用标量数据类型的并行集合或记录数据类型的集合。

- BULK COLLECT 语句允许您从游标中收集行到集合中，集合可以是标量数据类型的单个或并行集合，也可以是记录集合。

- PL/SQL 支持 %BULK_EXCEPTIONS (i) 和 %BULK_ROWCOUNTS (i) 批量集合属性。

- FORALL 语句允许您获取一个集合并将其传递给 INSERT、UPDATE 或 DELETE 语句。

- %ROWCOUNT 属性也适用于批量插入、更新和删除，但在 MERGE 语句的情况下，您永远不确定哪些行被插入或更新。

- 当 FORALL 语句用于 INSERT 或 UPDATE 语句时，记录集合效果最佳。

- 当 FORALL 语句用于 DELETE 语句时，单个标量集合效果最佳。

- 默认情况下，Oracle 的异常处理会因单个错误而停止程序逻辑，这对于批量处理并非最佳。%BULK_EXCEPTION 集合属性允许您在 FORALL 语句中覆盖默认异常处理过程，并允许您捕获问题行的错误，同时成功处理没有错误的行。

## 支持脚本

本节介绍了放置在 McGraw-Hill Professional 网站上的程序，用于支持本章。

- conditional_logic.sql 程序包含支持本章“条件语句”部分的小程序。

- iterative_logic.sql 程序包含支持本章“迭代语句”部分的小程序。

- bulk_processing_logic.sql 程序包含支持本章“批量语句”部分的小程序。

