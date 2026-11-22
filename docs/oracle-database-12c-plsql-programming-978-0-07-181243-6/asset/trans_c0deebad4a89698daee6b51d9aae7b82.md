

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1065_0.png)

## FIGURE G-1. PL/SQL 分层分析器表

由 SYS 拥有，除非你向开发模式授予 SELECT 权限，或者针对目标视频模式重新运行 dbmshptab.sql 脚本。

如果你不针对目标视频模式重新运行该脚本，则无法分析输出。因此，你应该连接到视频模式并重新运行此命令：

```
SQL> @?/rdbms/admin/dbmshptab.sql
```

“了解分析器数据”部分详细介绍了支持分析器的三个表。如果你想构建自己的分析建模能力，则需要了解这些内容。

创建表后，向目标模式授予包的执行权限，创建分析器虚拟目录，并向目标模式授予目录的读写权限。之所以存在此要求，是因为分层分析器以调用者权限模型运行（有关调用者权限的说明，请参见附录 A）。在 Linux 或 Unix 上运行时，以 sysdba 身份执行这些命令（在 Windows 上将 /tmp/ 更改为 C:\Windows\Temp）：

```
GRANT EXECUTE ON dbms_hprof TO video;
CREATE OR REPLACE DIRECTORY profiler_dir AS '/tmp/';
GRANT READ, WRITE ON DIRECTORY profiler_dir TO video;
```

无需创建同义词，因为 Oracle Database 12c 数据库为 dbms_hprof 包预置了公共同义词。在构建 PL/SQL 分层分析器仓库时创建的 dbmshp_runumber 序列也是如此。通过以 video 用户身份连接并描述包，验证是否可以看到该包：

```
SQL> DESCRIBE dbms_hprof
 FUNCTION ANALYZE RETURNS NUMBER
 Argument Name                  Type                    In/Out Default?
 ------------------------------ ----------------------- ---------- --------
 LOCATION                       VARCHAR2                IN
 FILENAME                       VARCHAR2                IN
 SUMMARY_MODE                   BOOLEAN                 IN         DEFAULT
 TRACE                          VARCHAR2                IN         DEFAULT
 SKIP                           BINARY_INTEGER          IN         DEFAULT
 SQL_COLLECT                    BINARY_INTEGER          IN         DEFAULT
 RUN_COMMENT                    VARCHAR2                IN         DEFAULT
 PROCEDURE START_PROFILING
 Argument Name                  Type                    In/Out Default?
 ------------------------------ ----------------------- ---------- --------
 LOCATION                       VARCHAR2                IN         DEFAULT
 FILENAME                       VARCHAR2                IN         DEFAULT
 MAX_DEPTH                      BINARY_INTEGER          IN         DEFAULT
 PROCEDURE STOP_PROFILING
```

dbms_hprof 包包含两个用于启动和停止数据收集的过程，以及一个用于收集和分析数据的函数。下一节将介绍如何使用这些方法。

## 收集分析器数据

从 PL/SQL 分层分析器收集数据需要配置数据库，如前一节所述。然后，必须启动分析器，运行测试，并停止分析器。停止它是因为持续运行会消耗不必要的数据库资源。

要从分析器收集数据，需要构建一个测试用例。此测试用例要求你已运行本书简介中提供的视频商店代码脚本。test_profiler.sql 脚本创建代码组件，启动分析器，运行测试，并停止分析器。它还会验证所有配置步骤是否正确，因为如果无法调用包方法或向 /tmp（或 C:\Windows\Temp）目录写入文件，它将失败。

此测试的第一步是构建一个 glue_strings 函数，该函数将针对游标语句的每一行调用。函数定义如下：

```
SQL> CREATE OR REPLACE FUNCTION glue_strings
 2   (string1 VARCHAR2, string2 VARCHAR2) RETURN VARCHAR2 IS
 3   new_string VARCHAR2(2000);
 4   BEGIN
 5   IF string1 IS NOT NULL THEN
 6   IF string2 IS NOT NULL THEN
 7   new_string := string1 || ' : ' || string2;
 8   ELSE
 9   new_string := string1;
 10  END IF;
 11  ELSE
 12  IF string2 IS NOT NULL THEN
 13     new_string := string2;
 14   END IF;
 15   END IF;
 16   RETURN new_string;
 17   END glue_strings;
 18  /
```

该函数旨在接受两个字符串并将它们连接，前提是两者都不是空值。当其中一个为空值时，返回非空值。自然，当两个输入都为空值时，将返回空值，因为 new_string 变量已声明但未定义，且所有声明的标量变量默认初始化为空值。

测试的下一个组件是 quantity_onhand 过程。它按值接受两个形式参数，按引用接受两个形式参数。两个 IN OUT 模式参数都是嵌套表集合（有关集合的详细信息，请参见第 6 章）。

集合要求你在 SQL 中定义两个用户定义的属性数据类型（ADT）。第一个 ADT 集合是最大大小为 2,000 个字符的可变长度字符串表，如

```
SQL> CREATE OR REPLACE
2   TYPE varchar2_table IS TABLE OF VARCHAR2 (2000);
3  /
```

第二个 ADT 集合是数字表，如

```
SQL> CREATE OR REPLACE
2   TYPE number_table IS TABLE OF NUMBER;
3  /
```

现在你已定义两个 ADT 集合（varchar2_table 和 number_table），可以定义 quantity_onhand 过程，该过程将 ADT 集合用作按引用传递的形式参数。

quantity_onhand 过程如下

```
SQL> CREATE OR REPLACE PROCEDURE quantity_onhand
2   ( item_title IN VARCHAR2
3   , item_rating_agency IN OUT VARCHAR2
4   , item_titles IN OUT VARCHAR2_TABLE
5   , quantities IN OUT NUMBER_TABLE) IS
6   - runtime counter variable.
7   counter NUMBER := 1;
8   -- Define dynamic cursor.
9   CURSOR c
10   ( item_title_in VARCHAR2
11   , item_rating_agency_in VARCHAR2) IS
12   SELECT glue_strings(item_title,item_subtitle) AS full_title
13   , COUNT(*) AS quantity_on_hand
14   FROM item
15   WHERE REGEXP_LIKE(item_title,item_title_in)
16   AND item_rating_agency = item_rating_agency_in
17   GROUP BY glue_strings(item_title,item_subtitle)
18   , item_rating_agency;
19 BEGIN
20 -- Read cursor and assign column values to parallel arrays.
21 FOR i IN C (item_title,item_rating_agency) LOOP
22 item_titles.EXTEND;
23 item_titles(counter) := i.full_title;
24 quantities.EXTEND;
25 quantities(counter) := i.quantity_on_hand;
26 counter := counter + 1;
27 END LOOP;
28 END;
29 /
```

你将值逐行分配给嵌套表集合，但生产系统将使用 BULK COLLECT（如第 3 章所述）。计数器变量对嵌套表集合进行索引，因为 FOR LOOP i 变量是指向游标返回行的指针。你会引发 PLS-00382 异常，这意味着表达式的类型不适合赋值。

另一种替代方案涉及使用系统引用游标，你将在过程内部显式打开它。本书未介绍系统引用游标示例，但出版社网站上提供了一个名为 profiler_test_script.sql 的示例。

注意：当系统引用游标替换一组并行集合时，IN OUT 模式的 SYS_REFCURSOR 将作为指向内部游标工作区的指针传回给调用程序。

如前所述，glue_strings 函数针对所有返回行运行。匿名块程序在执行块中将启动分析器作为第一个操作，并将停止分析器作为最后一个操作。

以下测试程序运行一次 quantity_onhand 过程：

```
SQL> DECLARE
   2  -- Input values.
   3  item_title
   4  item_rating_agency VARCHAR2(4) := 'MPAA';
   5  -- Output values.
   6  full_title VARCHAR2_TABLE := varchar2_table();
   7  rating_agency NUMBER_TABLE := number_table();
   8
   9  BEGIN
  10  -- Start PL/SQL hierarchical profiler.
  11  dbms_hprof.start_profiling('PROFILER_DIR','harry.txt');
  12
  13  -- Call reference cursor.
  14  quantity_onhand(item_title,
  15                  item_rating_agency
  16                  ,full_title,rating_agency);
  17
  18  -- Loop through parallel collections until all records are read.
  19  FOR i IN 1..full_title.COUNT LOOP
```

