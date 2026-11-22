

虽然 Oracle 的文档未涵盖任何许可问题，但看起来 Oracle 必须依赖社区承诺，或已解决使用它的任何问题。你可以在 CLI 中参数化函数，如下示例：

```
CREATE FUNCTION mydb.GetConquistador
(@nationality AS VARCHAR(30))
RETURNS TABLE
RETURN SELECT * FROM mydb.conquistador WHERE nationality = @nationality;
```

Shared Source CLI 函数将结果集的引用作为函数的返回值传递。Oracle 的方法不同。Oracle 使用 dbms_sql 包中的按引用传递的 get_next_result 和 return_results 过程。get_next_result 和 return_results 过程的规范在表 2-1 中介绍。

以下是一个匿名块程序，演示如何返回隐式游标结果：

```
SQL> COLUMN item_title FORMAT A30
SQL> COLUMN item_subtitle FORMAT A40
SQL> DECLARE
  2    /* Declare a cursor. */
  3    lv_cursor SYS_REFCURSOR;
  4  BEGIN
  5    /* Open a static cursor. */
  6    OPEN lv_cursor FOR
  7    SELECT i.item_title
```

| 过程 | 描述 |
| :--- | :--- |
| get_next_result | get_next_result 过程包含两个参数。第一个参数是 IN 模式按值传递参数，是对 dbms_sql 游标引用的引用。第二个参数是重载的 OUT 模式按引用传递参数。它检索单个 PL/SQL 系统引用游标，不允许引用 OUT 模式 rc 参数。它具有以下原型：GET_NEXT_RESULT( c, rc ) GET_NEXT_RESULT( c, rc ) |
| return_results | return_results 过程包含两个参数。第一个参数是 IN OUT 模式按引用传递的重载参数。rc 参数是单个 PL/SQL 系统引用游标或其集合，或对单个 PL/SQL 系统引用游标或其集合的引用。第二个参数是带默认值 TRUE 的 Boolean 按值传递参数。它具有以下原型：RETURN_RESULTS( rc, to_client [DEFAULT TRUE] ) RETURN_RESULTS( rc, to_client [DEFAULT TRUE] ) |

表 2-1. 传递隐式结果集的 dbms_sql 包过程

```
8       ,       i.item_subtitle
9       FROM    item i
10      WHERE   REGEXP_LIKE(i.item_title,'^Star.*');
11
12      /* Call the dbms_sql.return_result procedure. */
13      dbms_sql.return_result(lv_cursor);
14      END;
15      /
```

第 3 行声明一个 PL/SQL 系统引用游标。第 6 至 10 行将静态查询打开到本地 PL/SQL 系统引用游标中。第 13 行获取本地 PL/SQL 系统引用游标并将其返回到客户端作用域。匿名块打印以下内容，因为游标的结果是通过引用隐式传回到调用作用域的：

| ITEM_TITLE | ITEM_SUBTITLE |
| :--- | :--- |
| Star Wars I | 幽灵的威胁 |
| Star Wars II | 克隆人的进攻 |
| Star Wars III | 西斯的复仇 |

当匿名块持有两个或多个本地系统引用游标，并且你对 dbms_sql 包的 return_results 过程进行了两个或多个调用时，你实际上会返回两个或多个结果集。get_next_result 过程返回单个结果集。

已添加新的外部库函数以处理隐式结果集 (IRS)。例如，OCI8 2.0 库添加了 oci_get_implicit_resultset() 函数调用。你可以将其与所有 oci_fetch_* 函数一起使用。

这为使用系统引用游标以及流水线表函数或对象表函数提供了有趣的替代方案。同样，对于初学者，Oracle Database 10g 及更高版本允许你创建对象表函数，并使用 TABLE 函数将 Oracle 数据库中的标量和复合集合作为关系结果集返回。

## 原生 SQL 对查询行限制和偏移的支持

在 Oracle Database 12c 之前，你只能通过使用小于行号 (ROWNUM) 操作来限制返回的行数。随着新的 FETCH FIRST 和 OFFSET 子句的引入，这一情况发生了改变。Oracle Database 12c 现在为执行 Top-N 查询提供了更多选项。

使用以下语句将查询限制为一行：

```
SQL> SELECT i.item_title
  2 FROM item i
  3 FETCH FIRST 1 ROWS ONLY;
```

第 3 行展示了 FETCH FIRST 子句如何用于返回单行。最有趣的事情（如果“有趣”是合适的词）是，你必须使用复数形式的 ROWS ONLY 关键字。如你所料，你可以通过将第 3 行更改为以下内容来返回前五行：

```
3 FETCH FIRST 5 ROWS ONLY;
```

假设你不知道会返回多少行，并且不想将数量限制为 20、50、100 或 500（最常见的分割点）。Oracle 还为你提供了返回总行数一部分的语法。这通过向 FETCH FIRST 子句添加 PERCENT 关键字来实现，如下替换第 3 行所示：

```
3 FETCH FIRST 20 PERCENT ROWS ONLY;
```

Oracle Database 12c 还允许你在读取有限记录集之前跳过行。这是从返回集中间某处开始的 Top-N 查询。修改后的第 3 行语法如下：

```
3 OFFSET 20 ROWS FETCH FIRST 20 ROWS ONLY;
```

最小有效 OFFSET 值为 0。在参数化 Top-N 查询时，这一点很重要。

你可以使用绑定变量来参数化该语句，如下所示：

```
3 OFFSET :bv_offset ROWS FETCH FIRST :bv_rows ROWS ONLY;
```

当你想要参数化 Top-N 查询时，应始终使用 OFFSET 子句，因为它允许你编写一条用于两种目的的语句。一种是当你向语句提供零 OFFSET 值时，从记录集的开头开始读取。另一种是从集合开头以外的任何点开始读取。只有当 :bv_rows 的值超过剩余记录时，你才会读取到实际行的末尾。

你还可以在 PL/SQL 块中将 FETCH FIRST 和 OFFSET 子句用作隐式游标。你可以在 SELECT-INTO 语句中使用它们，或作为静态游标的定义。你还可以在匿名 PL/SQL 块中使用绑定变量。

以下展示了如何使用 SELECT-INTO 查询：

```
SQL> DECLARE
 2  /* Declare a local variable. */
 3  lv_item_title VARCHAR2(60);
 4  BEGIN
 5  /* Select the variable into a local variable. */
 6  SELECT i.item_title
 7  INTO   lv_item_title
 8  FROM   item i
 9  FETCH FIRST 1 ROWS ONLY;
10 dbms_output.put_line('['||lv_item_title||']');
11 END;
12 /
```

第 9 行仅从查询中获取第一行。你还可以在第 9 行中包含 OFFSET 子句，如下所示：

```
9 OFFSET 5 ROWS FETCH FIRST 1 ROWS ONLY;
```

如前所述，你可以在匿名 PL/SQL 块中嵌入绑定变量。前提是 :bv_size 的值为 1，你可以使用以下内容：

```
9 OFFSET :bv_offset ROWS FETCH FIRST :bv_size ROWS ONLY;
```

:bv_rows 变量值限制为 1 的原因是 SELECT-INTO 语句只能返回一行。如果 :bv_rows 的值大于 1，你将返回 ORA-01422 异常，该异常告诉你返回的行数过多。

你可以通过在外部程序中嵌入动态查询来消除返回过多行的风险。你可以使用 Open Database Connectivity (ODBC) 或 Java Database Connectivity (JDBC) 库来实现这一点。

以下演示了在 PHP 中实现动态 Top-N 查询的技术：

```
15 // Declare a SQL statement.
16 $sql = "SELECT i.item_title "
17 . "FROM item i "
18 . "OFFSET :bv_offset ROWS FETCH FIRST :bv_rows ROWS ONLY";
19
20 // Prepare the statement and bind the two strings.
21 $stmt = oci_parse($c,$sql);
22
23 // Bind local variables into PHP statement.
24 oci_bind_by_name($stmt, ":bv_offset", $offset);
25 oci_bind_by_name($stmt, ":bv_rows", $rows);
26
27 // Execute the PL/SQL statement.
28 if (oci_execute($stmt)) {
```

下一个示例展示了在静态游标中使用偏移 Top-N 查询：

```
SQL> DECLARE
2 /* Declare a local variable. */
3 lv_item_title VARCHAR2(60);
4 /* Declare a static cursor. */
5 CURSOR c IS
6 SELECT i.item_title
7 FROM item i
8 OFFSET 10 ROWS FETCH FIRST 1 ROWS ONLY;
9 BEGIN
10 /* Open, fetch, print, and close the cursor. */
11 OPEN c;
12 FETCH c INTO lv_item_title;
13 dbms_output.put_line('['||lv_item_title||']');
14 CLOSE c;
15 END;
16 /
```

第 8 行使用文字值来设置 OFFSET 值和返回的行数。你不能用绑定变量替换这些文字值——至少，在 Oracle Database 12c Release 1 的生产版本中不能这样做。

以下是尝试使用动态游标的示例：

```
SQL> DECLARE
2 /* Declare a local variable. */
3 lv_item_title VARCHAR2(60);
4 /* Declare a static cursor. */
5 CURSOR c
6 ( cv_offset NUMBER
7 , cv_size NUMBER ) IS
8 SELECT i.item_title
```

