

以下是高级 SQL*Plus 报告示例：

```
-- Set prompt message.
ACCEPT INPUT PROMPT "Enter [TABLE | VIEW ] unless you want both: "

-- Set the heading and title.
SET HEADING ON
TTITLE LEFT c1 2 ' > ' SKIP 1 -
'---------------------------------------------' SKIP 1

-- Clear column and page breaks.
CLEAR COLUMNS
CLEAR BREAKS

-- Set page breaks.
BREAK ON REPORT
BREAK ON c2 SKIP PAGE

-- Assign columns to SQL*Plus object variables.
COL c1 NEW_VALUE c1 NOPRINT
COL c2 NEW_VALUE c2 NOPRINT

-- Format display columns.
COL c3 FORMAT A32 HEADING "Name"
COL c4 FORMAT A8 HEADING "Null?"
COL c5 FORMAT A33 HEADING "Type"
COL c6 FORMAT A1 HEADING "Default?"

-- Display results from a dynamic query.
SELECT DECODE(st.object_type,'TABLE','Table Name: < ',
'VIEW','View Name: < ') c1
, st.table_name c2
, st.column_name c3
, st.nullable c4
, st.data_type c5
, st.data_default c6
FROM schema_tables st
WHERE st.table_name LIKE UPPER('&input') || '%'
ORDER BY st.table_name
, st.column_id;
```

这将生成一个 SQL 报告，在每个表之间插入行分隔，并显示一个动态标题来显示类似下面之一的文本：

表名：< table_name >

或

视图名：< view_name >

## 何时禁用替换变量

替换变量是 SQL*Plus 环境的重要方面，通常应保持启用。但是，在创建和编译 Java 源文件时，需要禁用替换变量。Java 代码使用双与号（&&）作为逻辑与运算符。在尝试创建和编译 Java 源文件之前，应禁用 DEFINE 环境变量：

```
SET DEFINE OFF
```

创建并编译 Java 源文件后，应使用 ON 选项重新启用替换变量。

左尖括号和字符串文本作为 c1 的一部分返回，并被映射到 o1。c2 将表或视图名称返回到 o2，右尖括号在 SQL*Plus TITLE 语句中定义为文本文本。

您还可以对结果集执行计算。有关这些功能的详细信息，请参阅 Oracle 的《SQL*Plus 用户指南和参考手册》。

## 批处理模式参数传递

批处理模式操作通常涉及包含多个 SQL 语句的脚本文件。以下示例使用包含单个 SQL 语句的文件，因为它成功展示了概念并节省了空间。

批量提交的诀窍是 -s 选项标志，即静默选项。使用此选项标志从命令行运行的脚本文件是批处理程序（即使用 SQL*Plus 调用模式的程序）。它们会抑制启动控制台会话，并且运行方式类似于通过 JDBC API 或 ODBC API 提交的语句。批处理程序必须在文件末尾包含 QUIT 或 EXIT 语句，否则会在 SQL*Plus 中挂起。此技术允许您创建可从操作系统脚本文件（通常称为 shell 脚本）运行的文件。

以下示例 .sql 文件展示了如何将参数传递给嵌入在脚本文件中的动态 SQL 语句：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_672_0.png)

```
-- Disable echoing substitution.
SET VERIFY OFF

-- Open log file.
SPOOL demo.txt

-- Query data based on an externally set parameter.
SELECT table_name,
       column_id,
       column_name
FROM   user_tab_columns
WHERE  table_name LIKE UPPER('&1') || '%';

-- Close log file.
SPOOL OFF
-- End session connection.
QUIT;
```

您将从 Windows 中的批处理文件或 Linux 中的 shell 脚本调用该程序。语法将包含用户名和密码，这存在安全风险。在保护好本地服务器并定期清除命令历史记录的前提下，您可以这样从当前工作目录调用 sample.sql 脚本：

```
sqlplus -s student/student @sample.sql
```

您还可以将用户名和密码作为连接参数传递，如以下示例所示：

```
SET VERIFY OFF
SPOOL demo.txt
CONNECT g1/g2
SELECT USER FROM dual;
SPOOL OFF
QUIT;
```

该脚本依赖 /nolog 选项在不连接到架构的情况下启动 SQL*Plus。您可以这样调用它，提供用户名和密码：

```
sqlplus -s /nolog @create_data.sql student student
```

如前所述，泄露用户名和密码存在风险，因为命令行中的信息可能从用户历史记录日志中被黑客攻击。因此，在运行此类脚本时，应使用匿名登录或操作系统用户验证。

> > 注意
> 配置匿名用户帐户是使用 Oracle XDB 服务器的必要组件。《Oracle Database 12c DBA 手册》（Oracle Press，2014）向您展示了如何配置操作系统用户帐户验证，以代替正式凭据。

## 调用 PL/SQL 程序

PL/SQL 提供了一些 SQL 不具备的功能，这些功能是某些以数据库为中心的应用程序所需要的。PL/SQL 程序是存储程序，在与 SQL 语句引擎分离的独立引擎中运行。其主要作用是将 SQL 语句和过程逻辑分组，以支持跨多个 SQL 语句的事务范围。

PL/SQL 支持两种存储程序：匿名块和命名块。匿名块存储为触发器主体，命名块可以是独立函数或过程。PL/SQL 还支持包，即相关函数和过程的组。包支持函数和过程重载，并提供 Oracle 数据库的许多关键实用程序。Oracle 还使用 PL/SQL 语言支持对象类型和对象主体。对象类型支持 MEMBER 和 STATIC 函数和过程。

函数和过程支持其他过程式编程语言中可用的按值传递和按引用传递方法。当函数作为赋值中的右操作数以及作为其他函数或过程的调用参数放置时，会返回一个值。过程不作为右操作数返回值或引用，也不能用作其他函数或过程的调用参数。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_674_0.png)

注意 有关函数和过程的更多详细信息，请参见第 8 章。

有时，您可能希望将诊断信息输出到控制台，或将小型 PL/SQL 程序的格式化输出写入日志文件。在 Oracle Database 中，这很容易实现，因为 PL/SQL 支持匿名块程序单元。

在接收 PL/SQL 块的输出之前，必须打开分隔 SQL*Plus 环境和 PL/SQL 引擎的缓冲区。可以使用以下 SQL*Plus 命令完成此操作：

```
SET SERVEROUTPUT ON SIZE UNLIMITED
```

通过将 SERVEROUTPUT 环境变量的状态更改为 ON，可启用用于向控制台显示的缓冲区流。虽然可以将 SIZE 参数设置为任何值，但旧版 100 万字节的参数限制已不再存在。该限制在早期版本中是合理的，因为受控制台速度和网络带宽等物理机器限制的影响。如今，没有理由限制输出大小，打开缓冲区时应始终使用 UNLIMITED。

您现在知道如何调用各种类型的 PL/SQL 程序。无论这些程序是您自己的，还是 Oracle 提供的内置程序，支持 Oracle 数据库功能的大部分逻辑都依赖于存储程序。

## 执行匿名块程序

以下示例演示了在匿名 PL/SQL 块中的传统“Hello World！”程序。它使用一种称为包的专用存储程序。包包含数据类型、共享变量、游标、函数和过程。调用包组件时，使用包名、一个点（组件选择符）以及函数或过程名。

使用以下匿名块程序单元打印“Hello World！”：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_674_1.png)

```
SQL> BEGIN
2   DBMS_OUTPUT.PUT_LINE ('Hello World!');
3  END;
4  /
```

PL/SQL 是一种强类型语言，使用声明性块，而不是您可能从 C、C#、C++、Java、Perl 或 PHP 中最熟悉的花括号。执行块以 BEGIN 关键字开始，以 EXCEPTION 或 END 关键字结束。由于前面的示例程序未使用异常块，END 关键字结束程序。PL/SQL 中的所有语句和块都以分号结束。第 4 行的斜杠执行匿名块程序，因为最后一个分号结束执行块。该程序将“Hello World！”打印到控制台，前提是您已通过启用 SQL*Plus SERVEROUTPUT 环境变量打开了缓冲区。

