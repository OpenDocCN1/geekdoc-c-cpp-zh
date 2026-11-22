

表格。以下示例利用第 11 章中定义的对象类型和对象体，但为了方便起见，此处重复列出。你使用以下语法创建 map_comp 对象类型：

```
SQL> CREATE OR REPLACE TYPE map_comp IS OBJECT
2   ( who VARCHAR2(20)
3   ,CONSTRUCTOR FUNCTION map_comp
4   ( who VARCHAR2) RETURN SELF AS RESULT
5   , MAP MEMBER FUNCTION equals RETURN VARCHAR2 )
6   INSTANTIABLE NOT FINAL;
7   /
```

这六行内容包含了大量信息；有关完整说明，请参阅第 11 章中“使用 MAP 成员函数进行比较”部分。对象类型类似于包规范（在第 9 章中介绍），对象体类似于包体——它们包含对象类型的代码实现。

你使用以下语法创建 map_comp 对象体：

```
SQL> CREATE OR REPLACE TYPE BODY map_comp IS
2   CONSTRUCTOR FUNCTION map_comp
3   ( who VARCHAR2) RETURN SELF AS RESULT IS
4   BEGIN
5   self.who := who;
6   RETURN;
7   END map_comp;
8   MAP MEMBER FUNCTION equals RETURN VARCHAR2 IS
9   BEGIN
10   RETURN self.who;
11   END equals;
12   END;
13   /
```

对象类型的体包含若干高级元素，请查看第 11 章“使用 MAP 成员函数进行比较”部分中的等效代码和说明。

在向你展示如何定义和实现对象类型之后，本节其余部分将帮助你了解如何从数据库中读取存储的对象。此时还需提醒你，对象并非存储在内存中，而是以折叠对象的形式存储。折叠对象存储对象构造函数的名称和调用参数列表。当对象类型位于代码模块中时是暂态的，当在表中定义时则是持久的。有关使用持久对象类型的完整示例，请参阅第 11 章中“持久对象类型不给糖就捣蛋”侧边栏。

TREAT 函数用于对象类型或对象类型的子类，如第 11 章“继承和多态”部分所述。

## USERENV 函数

USERENV 函数返回有关系统环境的信息。它是一个旧函数，已被本节前面介绍的 SYS_CONTEXT 函数取代。表 C-5 列出了可使用 USERENV 函数调用的可用参数。

| 参数 | 返回类型 | 返回值说明 |
| :--- | :--- | :--- |
| CLIENT_INFO | VARCHAR2 | CLIENT_INFO 参数返回长度最多为 64 字节的字符串。它包含使用内置 dbms_application_info 包设置的一个或多个值。请注意，此上下文列由第三方应用程序使用。 |
| ENTRYID | NUMBER | ENTRYID 参数是常规审计记录和细粒度审计记录之间共享的序列值。你不能在分布式查询中使用此属性。 |
| ISDBA | VARCHAR2 | ISDBA 参数根据当前用户是否具有 DBA 权限，返回大写的 true 或 false。 |
| LANG | VARCHAR2 | LANG 参数返回 ISO 语言缩写的大写字符串。 |
| LANGUAGE | VARCHAR2 | LANGUAGE 参数返回包含语言和地域、一个点以及数据库字符集的大写字符串。输出示例：AMERICAN_AMERICA.AL32UTF8 |
| SESSIONID | NUMBER | SESSIONID 参数审计审计会话标识符，不能在分布式事务中使用。 |
| TERMINAL | VARCHAR2 | TERMINAL 参数返回运行当前会话的终端的操作系统标识符。如果在分布式环境的 SELECT 语句中使用它，则返回本地事务的标识符。该参数不能由分布式 INSERT、UPDATE 或 DELETE 语句使用。 |

### 表 C-5. USERENV 函数参数

虽然你可以在 SQL 语句中使用 USERENV 函数，但以下示例演示了在 PL/SQL 块中使用 USERENV 函数：

```
SQL> BEGIN
   2    dbms_output.put_line (USERENV('TERMINAL'));
   3    END;
   4    /
```

它打印机器的主机名，例如

```
MCLAUGHLIN-DEV
```

以下设置 V$SESSION 视图的 CLIENT_INFO 列：

```
SQL> CALL dbms_application_info.set_client_info('Restricted');
```

你可以使用 USERENV 函数查询内容，它将返回区分大小写的单词 Restricted。以下块演示了此过程：

```
SQL> BEGIN
2   dbms_output.put_line (USERENV('CLIENT_INFO'));
3  END;
4  /
```

本节已向你展示如何使用 USERENV 函数。它是一个旧函数，出现在 Oracle Applications 代码和其他第三方应用程序中，但你应在自己的代码中使用新的 SYS_CONTEXT 函数。SYS_CONTEXT 为你提供访问更多信息的途径。

## VSIZE 函数

VSIZE 函数检查已注册数据类型的实际长度，类似于 DUMP 函数。它返回一个与数据库或会话字符集无关的值。你只能在 SQL 语句内部使用 VSIZE 函数。

以下块演示了如何查找 LONG RAW 变量的实际大小：

```
SQL> DECLARE
2   buffer LONG RAW := HEXTORAW('42'||'41'||'44');
3   detail VARCHAR2(100);
4   BEGIN
5   SELECT VSIZE(buffer) INTO detail FROM dual;
6   dbms_output.put_line(detail);
7   END;
8  /
```

它打印数据值的长度：

你可能不会频繁使用此函数，但在试图弄清楚某物为何损坏且错误消息和 Web 搜索结果有限时，它可能非常有帮助。在使用 dbms_lob 包和原始流时，它当然很有帮助，如 EMPTY_BLOB 函数部分中所述。

## 摘要

本附录回顾了本书中使用的关键 SQL 内置函数。它并非详尽无遗，鼓励你探索 Oracle 的在线文档。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_999_0.png)

## 附录 D PL/SQL 内置包和类型

Oracle 的 PL/SQL 内置包和类型是现成程序的宝库，可供你使用。我可以写出大量示例程序来介绍如何利用这一丰富功能集；但相反，我鼓励你研究 Oracle 在 Oracle Database PL/SQL Packages and Types Reference 12c Release 中提供的程序。这样做将为你节省数百小时，否则你将花费这些时间来尝试自行创建和维护类似程序。此外，在获得 Oracle Database 12c 许可时，这些程序可免费使用。想象一下……一组免费程序，可帮助你提高效率、更有效地完成工作，并且不断改进，体现了 Oracle 对卓越的承诺——以及其在每个新版本中不弃用/删除这些程序的记录。只希望其他软件供应商也能提供这种服务。

## Oracle Database 11g 和 12c 新增包

Oracle Database 11g 引入了 90 个包和 4 个类型。Oracle 在 Oracle Database 12c 中大幅增加了此数量。我在典型沙箱实例上执行了以下查询，比较了 11.2.0.3 和 12.0.0.1 版本：

```
SQL> WITH count_pt AS
 2  (
 3  SELECT do.owner
 4  , do.object_type
 5  , COUNT(*) AS Total
 6  FROM dba_objects do
 7  WHERE do.object_type IN ( 'PACKAGE', 'TYPE' )
 8  AND do.owner NOT IN
 9  ( 'ADMMNE', 'PMQ', 'HR'
10  , 'CB', 'PW', 'ORACLE_OCM', 'IX' )
11  GROUP BY do.object_type
12  ,
13  SELECT *
14  FROM
15  PIVOT (MAX(total) AS GT
16  FOR (do.object_type) IN
17  ( 'PACKAGE' AS packages, 'TYPE' AS types ))
18  ORDER BY owner;
```

结果（如表 D-1 所示）非常有趣。首先，Oracle 似乎已将其 Database Vault（DVF 和 DVSYS）产品移入典型版本。它还将其 Label Security 产品移入其中。我认为这是 Oracle 出于保障其数据库技术安全所采取的战略举措。

请注意，与 11g 相比，Oracle Database 12c 增加了 194 个包和 286 个类型。另请注意，程序似乎在不同架构之间有一些移动，这由 DBSNMP、MDMSYS 和 OLAPSYS 架构中的负增量表示。

