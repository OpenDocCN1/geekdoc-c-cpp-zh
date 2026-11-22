

可以从会话中读取 CLIENT_INFO 值，以在最终用户应用程序中检查身份验证、角色和权限。
子部分分别演示动态 DDL 和 DML 语句。

## 动态 DDL 语句

在独立脚本中，经常需要的任务是在采取操作之前检查数据库中是否存在某个对象。你不希望在不存在的表或序列上运行 DROP 语句。

> 注意 与 MySQL 不同，Oracle Database 12c 在创建表和序列时不提供 IF EXISTS 子句。

以下匿名块演示了如何有条件地删除序列。它使用 FOR 循环检查序列是否存在，然后创建并运行动态 DDL 语句。如果你想查看确认消息，应在测试此代码之前启用 SQL*Plus SERVEROUTPUT 环境变量。无论是否存在 sample_sequence，都可以成功运行此匿名块。示例程序创建序列，验证其是否存在于 user_sequences 视图中，然后运行此匿名块。之后，它查询 user_sequences 视图以确认该序列已不存在。

```
SQL> BEGIN
2   /* Use a loop to check whether to drop a sequence. */
3   FOR i IN (SELECT null
4           FROM   user_objects
5           WHERE  object_name = 'SAMPLE_SEQUENCE') LOOP
6            EXECUTE IMMEDIATE 'DROP SEQUENCE sample_sequence';
7           dbms_output.put_line('Dropped [sample_sequence].');
8   END LOOP;
9   END;
10  /
```

NDS 简单直接。你只需查询表是否存在，如果不存在，则将其删除。EXECUTE IMMEDIATE 语句运行该命令。

## 动态 DML 语句

动态 DML 语句通常只是在运行时组装的字符串。它们可以作为函数或过程的参数插入。从输入拼接字符串的问题是它们容易受到 SQL 注入攻击。dbms_assert 包允许你验证输入参数以防范 SQL 注入攻击。

以下过程允许你动态构建针对 item 表的 INSERT 语句：

```
SQL> CREATE OR REPLACE PROCEDURE insert_item
2   ( pv_table_name   VARCHAR2
3   , pv_asin         VARCHAR2
4   , pv_item_type    VARCHAR2
5   , pv_item_title   VARCHAR2
6   , pv_item_subtitle VARCHAR2 := ''
7   , pv_rating       VARCHAR2
8   , pv_agency       VARCHAR2
9   , pv_release_date VARCHAR2 ) IS
10  stmt VARCHAR2(2000);
11  BEGIN
12  stmt := ' INSERT INTO '||dbms_assert.simple_sql_name(pv_table_name)
13  || ' VALUES '
14  || '(' ||item_e1.nextval
15  || ','||dbms_assert.enquote_literal(''ASIN''||CHR(58)||pv_asin)
16  || ','||SELECT common_lookup_id '
17  || ' FROM common_lookup '
18  || ' WHERE common_lookup_type = '
19  || ''||dbms_assert.enquote_literal(pv_item_type)||''',
20  || ''||dbms_assert.enquote_literal(pv_item_title)
21  || ','||dbms_assert.enquote_literal(pv_item_subtitle)
22  || empty_clob(); '
23  || ',NULL); '
24  || ','||dbms_assert.enquote_literal(pv_rating)
25  || ','||dbms_assert.enquote_literal(pv_agency)
26  || ','||dbms_assert.enquote_literal(pv_release_date)
27  || ', 3, SYSDATE, 3, SYSDATE);';
28  /* Run the command. */
29  EXECUTE IMMEDIATE stmt;
30  END insert_item;
31  /
```

item 表可以硬编码在字符串中，但它作为参数是为了突出 qualified_sql_name 函数。第 12 行的 qualified_sql_name 函数将字符串与架构中的命名空间值进行比较。当实际参数不正确时，它会引发 ORA-44004 错误。enquote_literal 函数在 SQL 语句中为字符串字面量添加包含引号。与旧式相比，该函数更优越，旧式需要你像这样 '' 'some_string' '' 对引号进行转义，以获取分隔的字符串字面量 'some_string'。

```
SQL> BEGIN
2   insert_item ( table_name => 'ITEM'
3   , asin => 'B00005O3VC'
4   , item_title => 'Monty Python and the Holy Grail'
5   , item_subtitle => 'Special Edition'
6   , rating => 'PG'
7   , agency => 'MPAA'
8   , release_date => '23-OCT-2001');
9  END;
10 /
```

它成功地在 item 表中插入了一个新项目。

## 带输入的动态语句

带输入变量的动态语句让你在拼接字符串的基础上更进一步。这允许你编写带有占位符的语句。占位符类似于形式参数，但插在 SQL 语句内部。你通过将实际参数作为 USING 子句的参数来传递它们。这种 NDS 方法让你实现 dbms_sql 包中 Method 2 操作的等效功能。

## SQL 注入攻击

SQL 注入攻击是试图获取应受保护的信息的行为。SQL 注入利用 SQL 语句中不平衡的引号来更改动态 SQL 语句的行为。动态 SQL 是一些黑客可能试图利用你的代码的地方。Oracle Database 11g 及更高版本提供 dbms_assert 包来帮助你防止 SQL 注入攻击。dbms_assert 具有以下函数：

- `enquote_literal` 函数接受字符串输入，并在输出字符串的前后添加单引号。
- `enquote_name` 函数接受字符串输入，在将其转换为大写后，在输出字符串的前后添加双引号。可选的布尔参数允许你通过将其设置为 `false` 来禁用大写转换。
- `noop` 函数接受字符串输入，不进行任何验证就将相同的值作为输出返回。`noop` 函数是重载的，可以管理 `VARCHAR2` 或 `CLOB` 数据类型。
- `qualified_sql_name` 函数将输入字符串验证为有效的架构对象名称。该函数允许你验证函数、过程、包和用户定义的对象。实际参数以小写、混合大小写或大写形式求值。
- `schema_name` 函数接受字符串输入，并验证其是否为有效的架构名称。实际参数需要为大写才能正常工作。因此，你应该将实际参数放在对 `UPPER` 函数的调用中传递，该内容在附录 C 中介绍。
- `simple_sql_name` 函数将输入字符串验证为有效的架构对象名称。该函数允许你验证函数、过程、包和用户定义的对象。
- `sql_object_name` 函数将输入字符串验证为有效的架构对象名称。该函数允许你验证函数、过程和包。在撰写本文时，检查用户定义的对象类型时它会引发 `ORA-44002` 错误。

有关 `dbms_assert` 包的更多信息，请参阅 Oracle Database PL/SQL Packages and Types Reference 12c Release。当你使用绑定变量而不是拼接字符串时，Oracle NDS 对 SQL 注入攻击免疫。

占位符根据其在 SQL 语句或 PL/SQL 调用参数中的位置进行定位。USING 子句中必须为每个占位符提供一个实际参数。USING 子句接受逗号分隔的参数列表。除非你另有说明，否则它们为 IN 模式（按值传递）参数。你可以通过将任何参数设置为 IN OUT 模式或仅 OUT 模式来覆盖默认操作模式。

执行 SQL 语句时使用 IN 模式参数。IN OUT 或 OUT 模式要求你将 SQL 语句包含在匿名块中，或调用 PL/SQL 函数或过程。Oracle Database 11g 及更高版本的 Oracle 文档对占位符变量提出了以下建议：

- 如果动态 SQL SELECT 语句最多返回一行，则应通过 INTO 子句返回值。这要求你要么将语句打开为引用游标，要么将 SQL 语句包含在匿名块中。前者在 USING 子句中不使用 IN OUT 或 OUT 模式参数，而后者需要它。

- 如果动态 SQL SELECT 语句返回多行，则应通过 BULK COLLECT INTO 子句返回值。与 INTO 子句类似，批量集合要求你要么 (a) 将语句打开为引用游标，要么 (b) 将 SQL 语句包含在匿名块中。前者在 USING 子句中不使用 IN OUT 或 OUT 模式参数，而后者需要它。

- 如果动态 SQL 语句是仅带输入占位符的 DML 语句，则应将它们放在 USING 子句中。

- 如果动态 SQL 语句是使用 RETURNING INTO 子句的 DML 语句，则应将输入值放在 USING 子句中，并将输出值放在 NDS RETURNING INTO 子句中。

- 如果动态 SQL 语句是 PL/SQL 匿名块或 CALL 语句，则应将输入和输出参数都放在 USING 子句中。USING 子句中列出的所有参数均为仅 IN 模式参数。你必须覆盖默认值并将其指定为 IN OUT 或 OUT。

本节中的示例演示了使用 SQL 语句和调用 PL/SQL 匿名块的所有方法。经验法则是，你应避免将 NDS 语句包含在匿名块中，因为使用 RETURNING INTO 子句更优越且更简单。

以下示例重写了前一节中的 insert_item 过程。这个示例使用绑定变量：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_586_0.png)

```
SQL> CREATE OR REPLACE PROCEDURE insert_item
 2  ( pv_asin        VARCHAR2
 3  , pv_item_type   VARCHAR2
 4  , pv_item_title  VARCHAR2
 5  , pv_item_subtitle VARCHAR2 := ''
 6  , pv_rating      VARCHAR2
 7  , pv_agency      VARCHAR2
 8  , pv_release_date DATE ) IS
 9  stmt   VARCHAR2(2000);
10
11  BEGIN
12   stmt := 'INSERT INTO item VALUES '
13         || '( :item1_nextval '
14         || ', :'||'ASIN'||CHR(58)||'asin' ,
15         || ', (SELECT common_lookup_id
16         || ' WHERE common_lookup_type = :item_type)'
```

