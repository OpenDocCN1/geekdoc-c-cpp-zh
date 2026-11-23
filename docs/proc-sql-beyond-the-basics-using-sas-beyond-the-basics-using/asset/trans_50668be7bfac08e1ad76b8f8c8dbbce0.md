

### SAS 日志结果

```
PROC SQL NOPRINT;
SELECT MANUNAME
INTO :MANUNAME SEPARATED BY ' , '
FROM MANUFACTURERS
WHERE UPCASE (MANUCITY)='SAN DIEGO';
QUIT;
NOTE: PROCEDURE SQL used:
      real time           0.00 seconds
%PUT &MANUNAME;
Global Comm Corp, Global Software San Diego PC Planet
```

在下一个示例中，创建了一个包含圣地亚哥制造商的类似列表。但与前一个示例中用两个空格分隔每个名称不同，这里使用逗号代替。

### SQL 代码

```
PROC SQL NOPRINT;
SELECT MANUNAME
INTO :MANUNAME SEPARATED BY ' , '
FROM MANUFACTURERS
WHERE UPCASE (MANUCITY)='SAN DIEGO';
QUIT;
%PUT &MANUNAME;
```

### SAS 日志结果

```
PROC SQL NOPRINT;
SELECT MANUNAME
INTO :MANUNAME SEPARATED BY ' , '
FROM MANUFACTURERS
WHERE UPCASE (MANUCITY)='SAN DIEGO';
QUIT;
NOTE: PROCEDURE SQL used:
      real time           0.00 seconds
%PUT &MANUNAME;
Global Comm Corp, Global Software, San Diego PC Planet
```

## 使用自动宏变量控制处理

SAS 提供的三个自动宏变量在 SQL 处理期间被赋值，以提供进程控制信息。SQL 用户可以使用 SQLOBS 宏变量确定处理的行数，使用 SQLRC 宏变量评估 PROC SQL 语句是否成功，并使用 SQLLOOPS 宏变量标识 SQL 查询内部循环处理的迭代次数。要检查安装中所有自动宏变量的值，请在 %PUT 语句中使用 _自动_ 选项。

### 代码

```
%PUT _AUTOMATIC_;
```

### SAS 日志结果

```
%PUT AUTOMATIC ;
AUTOMATIC AFDSID 0
AUTOMATIC AFDSNAME
AUTOMATIC AFLIB
AUTOMATIC AFSTR1
AUTOMATIC AFSTR2
AUTOMATIC FSBFDF
AUTOMATIC SYSBUFFR
AUTOMATIC SYSCC 0
AUTOMATIC SYSCHARWIDTH 1
AUTOMATIC SYSCMD
AUTOMATIC SYSDATE 10JUN04
AUTOMATIC SYSDATE9 10JUN2004
AUTOMATIC SYSDAY Thursday
AUTOMATIC SYSDEVIC
AUTOMATIC SYSDMG 0
AUTOMATIC SYSDSN WORK.INVENTORY
AUTOMATIC SYSENDIAN LITTLE
AUTOMATIC SYSENV FORE
AUTOMATIC SYSERR 0
AUTOMATIC SYSFILRC
AUTOMATIC SYSINDEX 3
AUTOMATIC SYSINFO 0
AUTOMATIC SYSJOBD 3580
AUTOMATIC SYSLAST WORK.INVENTORY
AUTOMATIC SYSLCKRC 0
AUTOMATIC SYSLIBRC 0
AUTOMATIC SYSMACRONAME
AUTOMATIC SYSMAXLONG 2147483647
AUTOMATIC SYSMENV S
AUTOMATIC SYSMSG
AUTOMATIC SYSNU 1
AUTOMATIC SYSPARM
AUTOMATIC SYSBUFF
AUTOMATIC SYSPROCESSID 41D4E614295031274020000000000000
AUTOMATIC SYSPROCESSNAME DMS Process
AUTOMATIC SYSPROCNAME
AUTOMATIC SYSRC 0
AUTOMATIC SYSSCP WIN
AUTOMATIC SYSSCPL XP_HOME
AUTOMATIC SYSSITE 0045254001
AUTOMATIC SYSSIZEOF LONG 4
AUTOMATIC SYSSIZEOFUNICODE 2
AUTOMATIC SYSSTARTID
AUTOMATIC SYSSTARTNAME
AUTOMATIC SYSTIME 12:50
AUTOMATIC SYSUSERID Valued Sony Customer
AUTOMATIC SYSVLONG 9.1
AUTOMATIC SYSVLONG 9.01.0M0P111803
AUTOMATIC SYSVLONG4 9.01.0M0P11182003
```

## 构建宏工具和应用程序

宏设施与 SQL 过程的功能相结合，使创建多功能宏工具和通用应用程序成为可能。在开发用户编写的宏时，一个原则性的设计目标应该是它们有用且易于使用。最好避免使用不满足您需求或名称复杂且难以记住的宏。

作为工具，宏应设计为尽可能满足尽可能多用户的需求。它们不应包含歧义，应由独特的宏变量名组成，避免宏变量与数据集变量之间可能出现的命名冲突，并且不应试图做太多事情。这种实用主义的宏设计方法有助于获得用户的广泛认可和接受。

### 创建简单宏工具

宏工具可以构建用于执行各种有用的任务。最有效的宏是那些简单且执行常见任务的宏。在着手构建一个或多个宏工具之前，请探索当前正在执行的流程，然后通过解决空白与受影响人员一起识别常见用户需求。完成此操作后，您将处于更好的位置来构建用户将接受的简单且有用的宏工具。

假设在非正式需求分析阶段，您识别出在工作过程中使用各种方法和技术来创建数据集和变量交叉引用列表的用户。为了防止不必要且浪费的重复工作，您决定构建一个简单的宏工具，所有用户都可以使用它来检索一个或多个 SAS 数据集中列的信息。

### 列交叉引用

当您需要快速识别定义某个列的所有 SAS 库数据集时，列交叉引用列表非常有用。使用 COLUMNS 字典表（有关更多信息，请参见第 2 章，“在 PROC SQL 中处理数据”），可以创建一个宏来捕获列级信息，包括列名、类型、长度、位置、标签、格式、输入格式、索引，以及包含指定 SAS 库中列位置的交叉引用列表。在下一个示例中，COLUMNS 宏由一个 PROC SQL 查询组成，该查询访问 SAS 库中的任何单个列。如果使用包含以下内容的用户请求调用该宏：

```
%COLUMNS (WORK, CUSTNUM) ;
```

然后该宏将生成用户库 WORK 中 CUSTNUM 列在所有 DATA 类型上的交叉引用列表。

### SQL 代码

```
%MACRO COLUMNS(LIB, COLNAME) ;
PROC SQL;
    SELECT LIBNAME, MEMNAME, NAME, TYPE, LENGTH
    FROM DICTIONARY.COLUMNS
    WHERE LIBNAME="&LIB" AND
        UPCASE (NAME)="&COLNAME" AND
        MEMTYPE="DATA";
QUIT;
%MEND COLUMNS;
%COLUMNS (WORK,CUSTNUM) ;
```

值得注意的是，在包含区分大小写名称的数据库中可能会找到多个匹配项。这将允许同时显示“employee”和“EMPLOYEE”作为匹配项。在实践中这种情况不太可能频繁发生，但绝对是一种可能性。

### 结果

| 库名 | 成员名 | 列名 | 列类型 | 列长度 |
|---|---|---|---|---|
| WORK | CUSTOMERS | custnum | num | 3 |
| WORK | CUSTOMERS2 | custnum | num | 3 |
| WORK | CUSTOMERS_BACKUP | custnum | num | 8 |
| WORK | INVOICE | custnum | num | 3 |
| WORK | PURCHASES | custnum | num | 4 |
| WORK | PURCHASES2 | Custnum | num | 8 |

### 确定表中的行数

有时，在不先读取所有行的情况下，了解表中的观测值（或行）数量很有用。虽然真正的 SAS 表中可用表的行数，但使用 libname 引擎的 DBMS 表中不可用行数。在下一个示例中，在名为 NOBS 的用户定义宏中访问了 TABLES 字典表（有关更多信息，请参见第 2 章）。宏 NOBS 设计为接受和处理两个用户提供的值：库名引用和表名。提供这些值后，结果将在输出窗口中显示。

### SQL 代码

```
%MACRO NOBS(LIB, TABLE) ;
PROC SQL;
   SELECT LIBNAME, MEMNAME, NOBS
   FROM DICTIONARY.TABLES
   WHERE UPCASE(LIBNAME) = "&LIB" AND
         UPCASE(MEMNAME) = "&TABLE" AND
         UPCASE(MEMTYPE) = "DATA";
QUIT;
%MEND NOBS;

%NOBS(WORK, PRODUCTS) ;
```

### 结果

| 库名 | 成员名 | 物理观测值数量 |
|---|---|---|
| WORK | PRODUCTS | 10 |

### 识别表中的重复行

有时，能够识别表中的重复行很有用。在下一个示例中，在名为 DUPS 的用户定义宏中使用了带有 COUNT 汇总函数和 HAVING 子句的 SELECT 语句。宏 DUPS 设计为接受和处理三个用户提供的值：库名引用、表名和分组列表中的列（或列）。提交宏 DUPS 并提供这些值后，将执行宏并在输出窗口中显示结果。

### SQL 代码

```
%MACRO DUPS(LIB, TABLE, GROUPBY) ;
PROC SQL;
   SELECT &GROUPBY, COUNT(*) AS Duplicate_Rows
   FROM &LIB..&TABLE
   GROUP BY &GROUPBY
   HAVING COUNT(*) > 1;
QUIT;
%MEND DUPS;

%DUPS(WORK, PRODUCTS, PRODTYPE) ;
```

