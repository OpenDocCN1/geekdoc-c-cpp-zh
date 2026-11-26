
将 DATA 步骤变量的值赋给第 351 页 SYMPUT 例程中的宏变量。

## Example

您可以创建一系列宏变量，其中包含 2002 年计划的前三门课程的课程代码、地点和开始日期。在本示例中，宏变量 crsid1-crsid3 被赋予 PROC SQL 结果中前三行的数据集变量 Course_code 的值：

```sas
proc sql;
   select course_code, location, begin_date format=mmddyy10.
   into :crsid1-:crsid3,
   :place1-:place3,
   :date1-:date3
   from sasuser.schedule
   where year(begin_date)=2002
   order by begin_date;
quit;
```

这是 PROC SQL 步骤的结果。

| 课程代码 | 地点 | 开始 |
|---|---|---|
| C003 | Dallas | 01/07/2002 |
| C004 | Boston | 01/21/2002 |
| C005 | Seattle | 02/25/2002 |
| C006 | Dallas | 03/25/2002 |

这是运行此 PROC SQL 步骤后的符号表表示。

| 全局符号表 |
|---|
| CRSID1 | C003 |
| CRSID2 | C004 |
| CRSID3 | C005 |
| PLACE1 | Dallas |
| PLACE2 | Boston |
| PLACE3 | Seattle |
| DATE1 | 01/07/2002 |
| DATE2 | 01/21/2002 |
| DATE3 | 02/25/2002 |

如果您不知道将创建多少个宏变量，可以发出查询以确定需要多少个宏变量，并创建一个宏变量来存储该数字。然后可以运行查询，使用宏变量作为每组宏变量中最后一个宏变量的后缀。

## Example

假设您想创建包含 2002 年计划的所有课程的课程代码、地点和开始日期的宏变量范围。您不知道课程的数量。如果您将一个任意较大的数字作为最终宏变量范围的后缀，则仅创建与查询结果集对应的宏变量。宏变量 SQLOBS 被赋予一个反映结果集中行数的值，与每个范围中创建的宏变量数量匹配。

```sas
proc sql noprint;
select course_code, location,
       begin_date format=mmddyy10.
into :crsid1-:crsid999,
     :place1-:place999,
     :date1-:date999
from sasuser.schedule
where year(begin_date)=2002
order by begin_date;
%let numrows=&sqlobs;
%put There are &numrows courses in 2002;
%put _user_;
quit;
```

SAS 日志显示 numrows 被赋予值 4。程序末尾的 %PUT 语句显示在 SELECT 语句中创建的所有宏变量的名称和值。

## Table 10.7 SAS Log

```sas
114 proc sql noprint;
115 select course_code, location,
116 begin_date format=mmddyy10.
117 into :crsid1 - :crsid999,
118 :place1 - :place999,
119 :date1 - :date999
120 from sasuser.schedule
121 where year(begin_date)=2002
122 order by begin_date;
123 %let numrows=&sqlobs;
124 %put There are &numrows courses in 2002;
There are 4 courses in 2002
125 %put _user_;
GLOBAL SQLOBS 4
GLOBAL SQLLOBS 2004
GLOBAL SQLRC 0
GLOBAL SQLERRD1 20
GLOBAL SQLERRD2 0
GLOBAL SQLERRD3 0
GLOBAL SQLERRD4 0
GLOBAL SQLERRD5 0
GLOBAL SQLERRD6 0
GLOBAL SQLXMSG
GLOBAL SQLXRC 0
GLOBAL SYSDBTYPE
GLOBAL SYSJOBID
GLOBAL SYSLAST
GLOBAL SYSLCKRC
GLOBAL SYSMAXLONG
GLOBAL SYSMSG
GLOBAL SYSORID
GLOBAL SYSPEERADDR
GLOBAL SYSPROCESSID
GLOBAL SYSRC 3
GLOBAL SYSUSERID
GLOBAL DATE 01/08/2001
GLOBAL DATETIME 01/08/2002
GLOBAL CRSID4 C006
GLOBAL DATE1 01/21/2002
GLOBAL DATE2 01/21/2002
GLOBAL DATE3 02/25/2002
GLOBAL NUMJOBS 14
GLOBAL SQLXERRB 0
GLOBAL SQLRC 0
GLOBAL NUMROWS 4
GLOBAL NUMSTU 20
GLOBAL CRSNAME Local Area Networks
GLOBAL DUE 93,900
GLOBAL SQLXEXITCODE 0
GLOBAL PLACE4 Dallas
126 quit;
```

## 创建分隔值列表

在执行 PROC SQL 步骤期间，您可能希望创建一个宏变量来保存某个数据集变量的所有值。您可以使用 INTO 子句的替代形式，以获取列（变量）的所有值并将它们连接为一个宏变量的值。

### 一般形式，带有用于将值合并为一个宏变量的 INTO 子句的 SELECT 语句：

```sas
PROC SQL NOPRINT;
   SELECT column1
      INTO :macro-variable-1
      SEPARATED BY 'delimiter1'
      FROM table-1 | view-1
      <WHEREexpression>
      <other clauses>;
QUIT;
```

- column1：指定由 table-1 | view-1 指定的 SQL 表的列。
- :macro-variable-1：命名要创建的宏变量。
- delimiter1：用引号括起来，并指定将用作宏变量值中分隔符的字符。
- expression：生成用于对数据进行子集化的值。
- other clauses：用于对数据进行分组、子集化或排序的其他有效子句。

INTO 子句的这种形式在执行值连接之前，会删除每个值中的前导和尾随空格。

## Example

您可以使用 SQL 过程创建一个名为 sites 的宏变量，其中包含 Sasuser.Schedule 数据集中出现的所有培训中心的名称。名称将由空格分隔。

```sas
proc sql noprint;
   select distinct location into :sites separated by ' '
   from sasuser.schedule;
quit;
```

这是运行此 PROC SQL 步骤后宏变量 sites 在全局符号表中存储的表示。

| 全局符号表 |
|---|
| Sites | Boston Dallas Seattle |

现在您可以在标题中使用新的宏变量。

```sas
proc means data=sasuser.all sum maxdec=0;
   var fee;
   title1 "Total Revenue";
   title2 "from Course Sites: &sites";
run;
```

这是 PROC MEANS 步骤的输出。

| 总收入 |
|---|
| 来自课程站点：Boston Dallas Seattle |
| MEANS 过程 |
| 分析变量：Fee 课程费用 |
| 求和 |
| 354380 |

## 使用 PROC SQL 视图

提交 PROC SQL 步骤时，PROC SQL 程序代码会被放入输入堆栈，并且与其他 SAS 程序中的过程相同，会执行宏触发字的单词扫描。

在以下代码中，宏变量引用 &crsid 在创建 PROC SQL 视图期间被解析，因此每次使用视图时都会得到一个常量值。例如，如果提交此代码时 &crsid 的值为 C003，则视图 Subcrsid 将始终基于课程代码 C003。

```sas
proc sql;
   create view subcrsid as
   select student_name, student_company, paid
   from sasuser.all
   where course_code="&crsid";
quit;
```

更好的方法是使用 SYMGET 函数，使视图能够查找宏变量的值。在以下示例中，视图 Subcrsid 基于使用视图时 &crsid 的值：

```sas
proc sql;
   create view subcrsid as
   select student_name, student_company, paid
   from sasuser.all
   where course_code=symget('&crsid');
quit;
```

```sas
%let crsid=C003;
proc print data=subcrsid noobs;
   title "Status of Students in Course Code &crsid";
run;

%let crsid=C004;
proc print data=subcrsid noobs;
   title "Status of Students in Course Code &crsid";
run;
```

PROC SQL *不* 执行自动数据转换。如果宏变量值与数值变量进行比较，则必须使用 INPUT 函数将其转换为数值。

以下代码执行基于宏变量 crsnum 当前值的数值等效项的查询。在此 WHERE 语句中，INPUT 函数是必需的，因为数据集变量 Course_number 的值是数值，但 crsnum 具有字符值，因为它是宏变量。

```sas
proc sql;
   create view subcnum as
   select student_name, student_company, paid
   from sasuser.all
   where course_number=input(symget('crsnum'),2.);
quit;
```

```sas
%let crsnum=4;
proc print data=subcnum noobs;
   title "Status of Students in Course Number &crsnum";
run;
```

## 在 SCL 程序中使用宏变量

### 概述

SAS 组件语言 (SCL) 程序被放入输入堆栈，并且与其他 SAS 程序中的过程相同，会执行宏触发字的单词扫描。SUBMIT 块之外的宏变量引用在执行前被解析。因此，在以下示例中，常量值将在 SCL 执行期间与 SCL 变量 Wage 进行比较：

```sas
MAIN:
   erroroff wage;
   if wage gt &max then erroron wage;
   return;
```

SUBMIT 块内的任何文本都被视为 SAS 代码，因此在编译 SCL 程序时会被 SCL 编译器忽略。SUBMIT 块内的宏变量引用在 SUBMIT 块执行且 SUBMIT 块内的 SAS 代码被标记化之前不会被解析。

当 SUBMIT 块执行时，SAS 尝试将宏变量引用 (&name) 解析为相应的 SCL 变量。如果没有相应的 SCL 变量，则该引用将传递给宏处理器，在全局符号表中查找。您可以通过在名称前加上两个与符号 (&&name) 来强制将 SUBMIT 块内的引用 (&name) 作为宏变量引用传递。

此外，还有几个函数和例程使 SCL 程序和宏工具能够在执行时交换信息。我们将检查这些函数和例程。
