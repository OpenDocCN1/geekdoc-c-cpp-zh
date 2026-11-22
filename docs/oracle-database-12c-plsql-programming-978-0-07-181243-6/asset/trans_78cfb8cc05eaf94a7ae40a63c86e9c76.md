

## DBMS_SQL 授权与权限

dbms_sql 包由 SYS 架构拥有。有时有必要先向 SYSTEM 用户授予权限。然后，您可以向单个用户授予权限，而不是通过角色来配置它们。您通常需要访问 dbms_sql 和 dbms_sys_sql 包。

您可以使用以下两条语句从 SYS 账户向 SYSTEM 用户授予权限：

```
GRANT EXECUTE ON dbms_sys_sql TO system WITH GRANT OPTION;
GRANT EXECUTE ON dbms_sql TO system WITH GRANT OPTION;
```

向 SYSTEM 用户授予适当权限后，您可以将其授予 c##plsql CDB 或 video PDB 用户以运行示例程序。您以 system 用户身份授予以下权限：

```
GRANT EXECUTE ON sys.dbms_sys_sql TO plsql;
GRANT EXECUTE ON sys.dbms_sql TO plsql;
```

现在您应该能够运行此文件中的脚本，前提是您还安装了本书简介中讨论的视频商店示例。

Oracle 将动态 SQL 语句分为四种类型。每种方法类型都使用特定的函数和过程。前面“原生动态 SQL (NDS)”部分中介绍的表 13-1 列出了方法、它们的定义以及与每种方法一起使用的 dbms_sql 函数和过程。

接下来的四个小节将探讨 dbms_sql 包。前三个小节演示了使用 dbms_sql 包的动态 SQL 的特性和用法。最后一节记录了包常量、类型、函数和过程。

### 动态语句

本节向您展示如何运行动态语句。这些语句在定义程序时是静态的。它们在运行时构建。出于不同原因，它们需要动态执行。这类语句实现了表 13-1 中的方法 1。

您在动态 SQL 中编写 DDL 语句，以避免编译期间出现失败。例如，一条语句应仅在对象存在时才执行。如果没有动态 SQL 语句，程序单元可能会因数据库中缺少对象而失败。

使用动态 DDL 语句的原因各不相同。大多数情况下，目的是在执行语句之前检查当前会话中的某些内容。例如，您可能需要从会话中读取 CLIENT_INFO 值，以检查最终用户应用程序中的身份验证、角色和权限。

这些小节分别演示动态 DDL 和 DML 语句。

### 动态 DDL 语句

在独立脚本中，经常执行的任务是在采取操作之前检查数据库中是否存在某些内容。您不希望在不存在的表或序列上运行 DROP 语句。

以下匿名块向您展示如何有条件地删除序列。它使用 FOR 循环检查序列是否存在，然后创建并运行动态 DDL 语句。如果您想看到确认消息，在测试此代码之前应启用 SQL*Plus SERVEROUTPUT 环境变量。代码如下：

```
SQL> DECLARE
  2  /* Define local DBMS_SQL variables, and open cursor. */
  3  c    INTEGER := dbms_sql.open_cursor;
  4  fdbk INTEGER;
  5  stmt VARCHAR2(2000);
  6  BEGIN
  7  /* Use a loop to check whether to drop a sequence. */
  8  FOR i IN (SELECT null
  9          FROM   user_objects
 10          WHERE  object_name = 'SAMPLE_SEQUENCE') LOOP
 11  /* Build, parse and execute SQL statement, then close cursor. */
 12  stmt := 'DROP SEQUENCE sample_sequence';
 13  dbms_sql.parse(c, stmt, DBMS_SQL.NATIVE);
 14  fdbk := dbms_sql.execute(c);
 15  dbms_sql.close_cursor(c);
 16  dbms_output.put_line('Dropped Sequence [SAMPLE_SEQUENCE].');
 17  END LOOP;
 18  END;
 19  /
```

声明块为 dbms_sql 语句定义了三个变量。第 3 行保存数据库游标编号，名为 c（代表 cursor，更多是出于传统）。您可以随意将其更改为对您更有意义的名称，但在所有示例程序中您都会看到它是 c。数据库游标变量 c 是通过调用 dbms_sql.open_cursor 函数定义的，而不是声明的。第 4 行声明 fdbk（代表 feedback）。它用于捕获 dbms_sql.execute 函数的返回值。第 5 行声明第三个变量 stmt（代表 statement）。

执行块将有效的 DDL 语句分配给 stmt 变量。然后，dbms_sql.parse 过程将游标编号和语句绑定在一起，并使用当前数据库版本的执行语义运行该语句。

您可以使用以下语法创建 sample_sequence 来测试程序：

```
SQL> CREATE SEQUENCE sample_sequence;
```

您可以通过查询数据库目录或递增序列来确认序列存在且正常工作。这通过递增序列来验证其存在：

```
SQL> SELECT sample_sequence.nextval FROM dual;
```

运行有条件删除语句，您将看到此消息：

```
Dropped Sequence [SAMPLE_SEQUENCE] .
```

您现在已经了解如何使用 dbms_sql 包实现动态 DDL 语句。如果您查看“原生动态 SQL (NDS)”部分中对应的“动态 DDL 语句”部分，您会发现这种方法需要更多输入，但几乎没有或没有回报。

### 动态 DML 语句

动态 DML 语句通常在运行时作为字符串创建。它们在决定如何构建 DML 语句之前，通常会审计某些状态或行为。本节讨论 dbms_sql 方法 1，该方法仅允许字符串或字符串拼接。

本节中的示例使用一个代码块来更改 INSERT 语句的列值。经过身份验证的用户输入一种数据，而未经过身份验证的用户输入另一种数据。

您可以在会话中检查 CLIENT_INFO 变量的值，然后选择要插入表中 last_updated_by 列的值。第 12 章有一个侧边栏“读取和写入会话元数据”，解释了如何为您的会话设置和获取 CLIENT_INFO 值。

示例检查该值是否已设置。如果未设置，它会将 -1 替换为 last_updated_by 列。这将是一个非法用户，有条件地输入它可以让您跟踪对生产数据库的手动 SQL 输入。实际上，为了完整性，它应该同时更新 created_by 和 last_updated_by 列，但您将在后续使用绑定变量的示例中完成此操作。

```
SQL> DECLARE
  2  /* Declare local DBMS_SQL variables, and open cursor. */
  3  c         INTEGER := dbms_sql.open_cursor;
  4  fdbk      INTEGER;
  5  stmt1     VARCHAR2(2000);
  6  stmt2     VARCHAR2(20) := '-1,SYSDATE';
  7  /* V$SESSION.CLIENT_INFO variable. */
  8  client    VARCHAR2(64);
  9
 10  BEGIN
 11  stmt1 := 'INSERT INTO item VALUES '
 12         || '(' || item_seq.nextval
 13         || ',' || CHR(58) || 'B000VBJEGG'
 14         || ',SELECT common_lookup_id
 15         FROM       common_lookup
 16         WHERE      common_lookup_type = 'DVD_WIDE_SCREEN''
 17         || ',' || 'Ratouille'
 18         || ',empty_clob() '
 19         || ',NULL'
 20         || ',' || 'G'
 21         || ',' || 'MPAA'
 22         || ',' || '06-NOV-2007'
 23         || ',3,SYSDATE';
 24  /* Get the current CLIENT_INFO value and conditionally append to string. */
 25  dbms_application_info.read_client_info(client);
 26  IF client IS NOT NULL THEN
 27     stmt1 := stmt1 || client || ',' || 'SYSDATE';
 28  ELSE
 29     stmt1 := stmt1 || stmt2;
 30  END IF;
 31  /* Build, parse, and execute SQL statement, then close cursor. */
 32  dbms_sql.parse(c,stmt1,dbms_sql.native);
 33  fdbk := dbms_sql.execute(c);
 34 dbms_sql.close_cursor(c);
 35 dbms_output.put_line('Rows Inserted [' || fdbk || ']');
 36 END;
 37 /
```

除非您设置 CLIENT_INFO 列值，否则此脚本应在 last_updated_by 列中插入一个值为 -1 的行。正如您从语句中可以看出，将 SQL 语句键入变量既繁琐，成功时也是一项记账工作。当您无法匹配所有单引号时，会引发 ORA-01756 错误，该错误指出‘引用字符串未正确终止。’

动态 SQL 语句中的冒号是占位符的指示符。当 dbms_sql.parse 解析语句字符串时，它会将占位符标记为绑定值目标。如果在执行解析的语句之前未能调用 bind_array 或 bind_variable 过程，则会因缺少绑定变量而失败。您通过调用 bind_variable 过程绑定标量变量，并通过调用 bind_array 过程绑定嵌套表。

当您想将冒号作为文本插入时，应使用 CHAR (58) 代替冒号，因为解析器不会将其解释为绑定变量。我在第 12 行就是这样做的。虽然解析后的输出字符串包含冒号，但解析过程未触发替换。

所有 dbms_sql 命令语法都与前一节中 DDL 示例的语法相同。您现在已经了解如何通过创建和执行有条件构建的字符串来创建和实现动态 SQL 语句。

### 带输入变量的动态语句

前一节演示了如何动态拼接字符串来构建语句。这是一个繁琐的过程，如您所料，有一种更好的方法。本节讨论 dbms_sql 方法 2，该方法允许您将变量绑定到语句中。

通常，在编写 PL/SQL 块时，您已经知道 DML 语句的结构。您可以像编写带有输入值的函数一样编写动态语句。您将这些输入变量称为占位符，而不是形式参数。在语句内部，它们充当绑定变量，您可能会发现许多人也这样称呼它们。

编写使用占位符的 DDL 或 DML 语句比通过拼接将字符串粘合在一起要容易得多。表 13-1 中的 dbms_sql 方法 2 提供了此功能。表 13-2 列出了使用占位符和绑定变量时可能出现的一些错误。

您还应该注意，可以使用 dbms_sql 实现 PL/SQL 块。唯一的注意事项是，您需要用分号终止字符串。这与普通 SQL 语句的工作方式不同。这种差异是因为结束分号终止了 PL/SQL 块。分号充当 SQL 语句的执行指令。您将在下一节“带输入和输出变量的动态语句”中看到这种方法的示例。

以下示例重新实现了前一节中的 INSERT 语句。这次它使用替换变量。匿名块被重写为独立过程。创建过程后，您可以通过该过程向 item 表插入新项目。

以下是实现 IN 模式占位符或绑定变量的独立过程：

```
SQL> CREATE OR REPLACE PROCEDURE insert_item
  2 ( pv_asin VARCHAR2
  3 , pv_title VARCHAR2
  4 , pv_subtitle VARCHAR2 := NULL
  5 , pv_itype VARCHAR2 := 'DVD_WIDE_SCREEN'
```

