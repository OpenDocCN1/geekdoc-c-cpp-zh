

## 表 12-2. 长类型与 LOB 的对比

| LONG/LONG RAW 类型 | CLOB/BLOB 类型 |
| :--- | :--- |
| 每个表中只能有一个 LONG 或 LONG RAW 列。 | 每个表中最多可有 1,000 个 CLOB 或 BLOB 类型的列。 |
| 用户定义的类型不能定义为 LONG/LONG RAW 类型的属性。 | 用户定义的类型可以完全使用 CLOB 和 BLOB 类型。 |
| LONG 类型不能在 WHERE 子句中引用。 | LOB 可以在 WHERE 子句中引用，DBMS_LOB 包中提供了一系列函数来操作它们。 |
| LONG 类型不支持分布式事务。 | LOB 支持分布式事务。 |
| LONG 类型无法使用基本或高级复制进行复制。 | LOB 完全支持复制。 |
| LONG 列不能出现在 GROUP BY、ORDER BY 或 CONNECT BY 中，也不能出现在使用 DISTINCT、UNIQUE、INTERSECT、MINUS 或 UNION 的查询中。 | 只要对 LOB 应用一个将其转换为标量 SQL 类型（包含原子值）的函数（如 VARCHAR2、NUMBER 或 DATE），LOB 就可以出现在这些子句中。 |
| PL/SQL 函数/过程不能接受 LONG 类型的输入。 | PL/SQL 与 LOB 类型完全兼容。 |
| SQL 内置函数不能用于 LONG 列（例如 SUBSTR）。 | SQL 函数可以用于 LOB 类型。 |
| 不能在 CREATE TABLE AS SELECT 语句中使用 LONG 类型。 | LOB 支持 CREATE TABLE AS SELECT。 |
| 不能对包含 LONG 类型的表使用 ALTER TABLE MOVE。 | 可以移动包含 LOB 的表。 |

由此可见，表 12-2 列出了相当长的一份清单；当表中有 LONG 列时，有很多事情你根本无法做。对于所有新应用程序，甚至不要考虑使用 LONG 类型。相反，应使用适当的 LOB 类型。对于现有应用程序，如果你遇到了表 12-2 中的任何限制，应认真考虑将 LONG 类型转换为相应的 LOB 类型。我们已着力提供向后兼容性，以便为 LONG 类型编写的应用程序能够透明地在 LOB 类型上运行。

**注意** 不言而喻，在将生产系统从 LONG 类型修改为 LOB 类型之前，你应该对应用程序进行全功能测试。

## 应对旧版 LONG 类型

一个经常出现的问题是，“Oracle 中的数据字典是什么？”它到处都是 LONG 列，这使得使用字典列变得棘手。例如，使用 SQL 无法搜索 ALL_VIEWS 字典视图来查找包含文本 HELLO 的所有视图：

```
EODA@ORA12CR1> select *
  2  from all_views
  3  where text like '%HELLO%';
  where text like "%HELLO%"
  *
ERROR at line 3:
ORA-00932: inconsistent datatypes: expected CHAR got LONG
```

此问题不仅限于 ALL_VIEWS 视图；许多视图都受到影响：

```
EODA@ORA12CR1> select table_name, column_name
  2  from dba_tab_columns
  3  where data_type in ( 'LONG', 'LONG RAW' )
  4  and owner = 'SYS'
  5  and table_name like 'DBA%'
  6  order by table_name;
```

| TABLE_NAME | COLUMN_NAME |
| :--- | :--- |
| DBA_ADVISOR_SQLPLANS | OTHER |
| DBA_ARGUMENTS | DEFAULT_VALUE |
| DBA_CLUSTER_HASH_EXPRESSIONS | HASH_EXPRESSION |
| DBA_CONSTRAINTS | SEARCH_CONDITION |
| DBA_IND_EXPRESSIONS | COLUMN_EXPRESSION |
| DBA_IND_PARTITIONS | HIGH_VALUE |
| DBA_MVIEW_SUBPARTITIONS | HIGH_VALUE |
| DBA_NESTED_TABLES | TABLE_NAME |
| DBA_MVIEW_AGGREGATES | MEASURE |
| DBA_MVIEW_ANALYSIS | QUERY |
| DBA_NESTED_TABLE_COLS | DATA_DEFAULT |
| DBA_OUTLINES | SQL_TEXT |
| DBA_REGISTERED_MVIEWS | QUERY_TXT |
| DBA_REGISTERED_SNAPSHOTS | QUERY_TXT |
| DBA_SNAPSHOTS | QUERY |
| DBA_SQLSET_PLANS | OTHER |
| DBA_SQLTUNE_PLANS | OTHER |
| DBA_SUBPARTITION_TEMPLATES | HIGH_BOUND |
| DBA_SUMMARIES | QUERY |
| DBA_SUMMARY_AGGREGATES | MEASURE |
| DBA_TAB_COLS | DATA_DEFAULT |
| DBA_TAB_COLS_V$ | DATA_DEFAULT |
| DBA_TAB_COLUMNS | DATA_DEFAULT |
| DBA_TAB_PARTITIONS | HIGH_VALUE |
| DBA_TAB_SUBPARTITIONS | HIGH_VALUE |
| DBA_TRIGGERS | TRIGGER_BODY |
| DBA_VIEWS | TEXT |
| DBA_VIEWS_AE | TEXT |
| DBA_ZONEMAPS | QUERY |
| DBA_ZONEMAP_MEASURES | MEASURE |

30 行已选中。

那么，解决方案是什么？如果你想在 SQL 中使用这些列，则需要将它们转换为 SQL 友好的类型。你可以使用用户定义的函数来实现这一点。以下示例演示了如何使用 LONG SUBSTR 函数来完成此操作，该函数允许你有效地将 LONG 类型的任何 4,000 字节转换为 VARCHAR2 以供 SQL 使用。完成后，你将能够查询：

```
EODA@ORA12CR1> select *
2  from (
3  select owner, view_name,
4         long_help.substrb_of( 'select text
5         from dba_views
6         where owner = :owner
7         and view_name = :view_name',
8         1, 4000,
9         'owner', owner,
10        'view_name', view_name ) substr_of_view_text
11  from dba_views
12  where owner = user
13  )
14  where upper(substr_of_view_text) like "%INNER%"
15  /
```

你已将 TEXT 列的前 4,000 字节从 LONG 转换为 VARCHAR2，现在可以对其使用谓词。使用相同的技术，你还可以为 LONG 类型实现自己的 INSTR、LIKE 等函数。在本书中，我将仅演示如何获取 LONG 类型的子字符串。我们将实现的包具有以下规范：

```
EODA@ORA12CR1> create or replace package long_help
2  authid current_user
3  as
4  function substrb_of
5         ( p_query in varchar2,
6         p_from in number,
7         p_for in number,
8         p_name1 in varchar2 default NULL,
9         p_bind1 in varchar2 default NULL,
10        p_name2 in varchar2 default NULL,
11        p_bind2 in varchar2 default NULL,
12        p_name3 in varchar2 default NULL,
13        p_bind3 in varchar2 default NULL,
14        p_name4 in varchar2 default NULL,
15        p_bind4 in varchar2 default NULL )
16  return varchar2;
17  end;
18  /
Package created.
```

请注意，在第 2 行中，我们指定了 AUTHID CURRENT_USER。这使得包以调用者身份运行，并启用所有角色和授权。这很重要，原因有二。首先，我们希望数据库安全性不会被破坏——此包只会返回我们（调用者）被允许查看的列的子字符串。具体来说，这意味着此包不易受到 SQL 注入攻击——它不是以包所有者身份运行，而是以调用者身份运行。其次，我们希望在数据库中只安装一次此包，并让所有人都能使用其功能；使用调用者权限使我们能够做到这一点。如果我们使用 PL/SQL 的默认安全模型——定义者权限——则包将以包所有者的权限运行，这意味着它只能查看包所有者能够看到的数据，而这可能不包括调用者被允许查看的数据集。

SUBSTR_OF 函数背后的概念是：获取一个最多选择一行一列的查询：即我们感兴趣的 LONG 值。SUBSTR_OF 将在需要时解析该查询，绑定任何输入，并以编程方式获取结果，返回 LONG 值所需的部分。

包体（即实现）以两个全局变量开头。G_CURSOR 变量在会话期间保持一个持久游标打开。这是为了避免反复打开和关闭游标，并避免解析 SQL 次数超过必要范围。第二个全局变量 G_QUERY 用于记住我们在此包中解析的最后一个 SQL 查询的文本。只要查询保持不变，我们就只解析一次。因此，即使在一个查询中查询 5,000 行，只要传递给此函数的 SQL 查询不变，我们也只会有一次解析调用：

```
EODA@ORA12CR1> create or replace package body long_help
2  as

4     g_cursor number := dbms_sql.open_cursor;
5     g_query  varchar2(32765);
```

此包中的下一项是一个名为 BIND_VARIABLE 的私有过程，我们将使用它来绑定调用者传递给我们的输入。我们将其实现为单独的私有过程，只是为了方便；我们只希望在输入名称为 NOT NULL 时进行绑定。与其为每个输入参数在代码中执行四次该检查，不如在此过程中只执行一次：

```
7  procedure bind_variable( p_name in varchar2, p_value in varchar2 )
8  is
9  begin
10     if ( p_name is not null )
11     then
12        dbms_sql.bind_variable( g_cursor, p_name, p_value );
13     end if;
14  end;
15
```

接下来是包体中 SUBSTR_OF 的实际实现。此例程以包规范中的函数声明和一些局部变量的声明开头。L_BUFFER 将用于返回值，L_BUFFER_LEN 将用于保存 Oracle 提供的函数返回的长度：

```
16  function substr_of
17     ( p_query in varchar2,
18       p_from  in number,
19       p_for   in number,
20       p_name1 in varchar2 default NULL,
21       p_bind1 in varchar2 default NULL,
22       p_name2 in varchar2 default NULL,
23       p_bind2 in varchar2 default NULL,
24       p_name3 in varchar2 default NULL,
25       p_bind3 in varchar2 default NULL,
26       p_name4 in varchar2 default NULL,
27       p_bind4 in varchar2 default NULL )
28

```

