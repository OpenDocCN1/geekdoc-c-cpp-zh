

以下调用存储过程并将新字符串写入 CLOB 列。实际调用语义封装在匿名块中，当你想要使用 IN OUT 或 OUT 模式占位符时，这是必需的。

```
SQL> DECLARE
  2  /* Define explicit record structure. */
  3  lv_target   CLOB;
  4  lv_source   VARCHAR2(2000) := 'A Mel Brooks classic movie!';
  5  lv_movie    VARCHAR2(60) := 'Young Frankenstein';
  6  stmt        VARCHAR2(2000);
  7
  8  /* Set statement. */
  9  stmt := 'BEGIN'
 10        || ' get_clob(:input,:output); '
 11        || ' END;';
 12  EXECUTE IMMEDIATE stmt USING lv_movie, IN OUT lv_target;
 13  dbms_lob.writeappend (lv_target,LENGTH(lv_source),lv_source);
 14  COMMIT;
 15  END;
 16  /
```

USING 子句将 lv_movie 局部变量映射到 :input 占位符，将 lv_target 局部变量映射到 :output 占位符。对独立存储过程的调用返回一个 CLOB 定位符。你将 CLOB 定位符作为 dbms_lob.writeappend 过程的第一个实际参数。它借助占位符将 lv_source 局部变量的内容写入 CLOB 列。

你不能在 USING 子句中用 RETURNING INTO 子句替换 IN OUT 模式变量，因为这会失败。针对 PL/SQL 匿名块，此尝试会引发 ORA-06547 错误。该错误告诉你，RETURNING 子句仅可用于 INSERT、UPDATE 或 DELETE 语句。首选解决方案是在处理动态（或运行时）PL/SQL 匿名块时，在 USING 子句中使用 IN OUT 或仅 OUT 模式参数。

**注意**
如果表中符合条件的行不止一行，get_clob 函数将失败。你应该删除任何多余副本以进行测试。

你可以通过运行以下查询来确认任何写入：

```
SQL> SELECT   item_desc
  2  FROM     item
  3  WHERE    item_title = 'Young Frankenstein';
```

你将看到

```
ITEM_DESC
------------------------------------
A Mel Brooks classic movie!
```

## 具有未知数量输入的动态语句

本节展示了如何创建使用未知数量占位符运行的语句。它演示了所谓的 dbms_sql 方法 4（参阅表 13-1），该方法允许你在语句中绑定可变数量的占位符。

以下展示了如何构建未知数量的输入，同时返回已知的列列表。当你同时拥有可变的输入和输出列表时，仍然需要使用方法 4 和 dbms_sql。

```
SQL> DECLARE
  2   /* Declare explicit record structure and table of structure. */
  3   TYPE title_record IS RECORD
  4     (item_title   VARCHAR2(60)
  5     , item_subtitle VARCHAR2(60));
  6   TYPE title_table IS TABLE OF title_record;
  7   /* Declare dynamic variables. */
  8   title_cursor  SYS_REFCURSOR;
  9   title_rows    TITLE_TABLE;
 10   /* Declare dbms_sql variables. */
 11   c             INTEGER := dbms_sql.open_cursor;
 12   fdbk          INTEGER;
 13   /* Declare local variables. */
 14   counter       NUMBER := 1;
 15   column_names  DBMS_SQL.VARCHAR2_TABLE;
 16   item_ids      DBMS_SQL.NUMBER_TABLE;
 17   stmt          VARCHAR2(2000);
 18   substmt       VARCHAR2(2000) := '';
 19   BEGIN
 20   /* Find the rows that meet the criteria. */
 21   FOR i IN (SELECT item_id AS column_names
 22             FROM item
 23             WHERE REGEXP_LIKE(item_title,'^Harry Potter')) LOOP
 24     column_names(counter) := counter;
 25     item_ids(counter) := i.item_id;
 26     counter := counter + 1;
 27   END LOOP;
 28   /* Dynamically create substatement. */
 29   IF item_ids.COUNT = 1 THEN
 30     substmt := 'WHERE item_id IN (:item_ids)';
 31   ELSE
 32     substmt := 'WHERE item_id IN (';
 33     FOR i IN 1..item_ids.COUNT LOOP
 34       IF i = 1 THEN
 35         substmt := substmt || ','||i;
 36       ELSE
 37         substmt := substmt || ','||i;
 38       END IF;
 39     END LOOP;
substmt := substmt || ''');
END IF;
/* Set statement. */
stmt := 'SELECT item_title, item_subtitle '
|| 'FROM item '
|| substmt;
/* Parse the statement with DBMS_SQL. */
dbms_sql.parse(c,stmt,dbms_sql.native);
/* Bind the bind variable name and value. */
FOR i IN 1..item_ids.COUNT LOOP
dbms_sql.bind_variable(c,column_names(i),item_ids(i));
END LOOP;
/* Execute using dbms_sql. */
fdbk := dbms_sql.execute(c);
/* Convert the cursor to NDS. */
title_cursor := dbms_sql.to_refcursor(c);
/* Open and read dynamic cursor, then close it. */
FETCH title_cursor BULK COLLECT INTO title_rows;
FOR i IN 1..title_rows.COUNT LOOP
dbms_output.put_line('['||title_rows(i).item_title||']['
||title_rows(i).item_subtitle||']');
END LOOP;
/* Close the System Reference Cursor. */
CLOSE title_cursor;
END;
/
```

该程序动态构建 SQL SELECT 语句。查询如下所示：

```
SQL> SELECT i.item_title
  2 , i.item_subtitle
  3 FROM item i
  4 WHERE i.item_id IN (:1,:2,:3,:4,:5,:6,:7,:8,:9,:10,:11,:12,:13,:14);
```

循环将数值占位符列表与 item_ids 关联数组中的值绑定。对 dbms_sql.to_refcursor 函数的调用将 dbms_sql 游标转换为标准弱类型系统引用游标。它还会关闭原始 dbms_sql 游标。如果你尝试在转换后关闭 dbms_sql 游标，将引发 ORA-29471 错误。错误消息表明，由于程序包不再拥有该资源，因此拒绝访问。

转换为系统引用游标后，你只需使用标准 NDS 功能批量获取记录集。你也可以使用 to_cursor_number 函数将 NDS 转换回 dbms_sql。

本节已向你展示了如何使用 NDS。你应特别注意两点：NDS 实现简单且使用简单。下一节描述了较旧且更复杂的 dbms_sql。

## 复习部分

本节已描述了关于原生动态 SQL 的以下要点：

- NDS 允许你在运行时创建动态程序。
- NDS 支持将字符串连接（或粘合）在一起以构建语句。
- 通过连接构建的 NDS 语句应使用 dbms_assert 程序包函数来防止 SQL 注入攻击。
- NDS 支持绑定变量，它们就像散布在语句中的参数。如果你将 NDS 语句视为长字符串，则在从左到右读取字符串时，按出现顺序引用绑定变量。
- EXECUTE IMMEDIATE 语句将 NDS 语句分派给执行。
- EXECUTE IMMEDIATE 语句支持 IN、IN OUT 和 OUT 模式参数，并且在调用包含 PL/SQL 匿名块的 NDS 语句时是首选解决方案。
- RETURNING INTO 子句支持 INSERT、UPDATE 和 DELETE 语句的 OUT 模式参数。
- OPEN system_reference_cursor FOR nds_statement 允许你轻松创建动态 SELECT 列表。

## DBMS_SQL 程序包

Oracle 在 Oracle 7 中引入了 dbms_sql 程序包。它为你提供了一种在数据库中存储对象代码的方法，这些代码会动态构建 SQL 语句。这是一种创新的解决方案，因为它绕过了 PL/SQL 检查依赖项的问题。在 dbms_sql 出现之前，除非表存在且定义相同，否则你无法存储 SQL 语句。

dbms_sql 在 Oracle 8i 数据库中得到增强以支持集合。该程序包经过连续版本的发展，一直到 Oracle 9i 数据库。如前面章节“原生动态 SQL (NDS)”部分所讨论，随着 Oracle 9i 的发布，方向转向了 NDS。

dbms_sql 程序包提供多个重载过程。如果你对 dbms_sql 程序包执行 describe 命令，将找到针对列出的类型的每个重载过程的副本。章节“DBMS_SQL 程序包定义”记录了常量、类型、函数和过程。

dbms_sql 仍有两项 NDS 未提供的主要功能。它可以在运行前未知列数和数据类型时管理动态语句。此功能之所以可行，是因为有两个 dbms_sql 过程：describe_columns 和 describe_columns2。你还可以使用 dbms_sql 程序包的 column_value_long 过程将 LONG 和 RAW 列转换为字符串。

与 NDS 方法类似，dbms_sql 支持字符串连接和绑定变量。如果你需要复习绑定变量，请查看第 3 章。与 NDS 不同，dbms_sql 程序包需要显式授权。

