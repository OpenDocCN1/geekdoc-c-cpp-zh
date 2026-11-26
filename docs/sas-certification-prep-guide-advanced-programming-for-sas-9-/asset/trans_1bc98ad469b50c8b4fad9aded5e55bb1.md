

## 示例

假设您想要生成数据集 Sasuser.All 中列出的每个培训中心的注册报告。您可以指定宏程序，以便在请求特定课程时，宏会插入 WHERE ALSO 语句，从而将报告限制为该课程。本示例还根据是否选择了课程来自定义第二行标题，如下所示：

```
%macro attend(crs,start=01jan2001,stop=31dec2001);
%let start=%upcase(&start);
%let stop=%upcase(&stop);
proc freq data=sasuser.all;
where begin_date between "&start"d and "&stop"d;
tables location / nocum;
title "Enrollment from &start to &stop";
%if &crs %then %do;
title2 "for All Courses";
%end;
%else %do;
title2 "for Course &crs only";
where also course_code="&crs";
%end;
run;
%mend;
```

注意：在上述程序中，%IF 语句 %if &crs 在 crs 的值为 null 时为真。

假设您提交以下调用，指定特定课程：

```
%attend(C003)
```

此调用生成以下输出。请注意，第二行标题是根据宏中的 %ELSE %DO 语句编写的。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_435_0.png)

## 表 11.15 SAS 日志

```
18  %attend(C003)
MPRINT(ATTEND):   proc freq data=sasuser.all;
MPRINT(ATTEND):   where begin_date between '01JAN2001'd and '31DEC2001'd;
MPRINT(ATTEND):   tables location / nocum;
MPRINT(ATTEND):   title "Enrollment from 01JAN2001 to 31DEC2001";
MPRINT(ATTEND):   title2 "for Course C003 only";
MPRINT(ATTEND):   where also course_code='C003';
NOTES: WHERE clause has been augmented.
MPRINT(ATTEND):   run;
NOTE: Writing HTML Body file: sashtml.htm
NOTE: There were 2 observations read from the data set SASUSER.SCHEDULE.
      WHERE (Course_Code='C003') and (Begin_Date>='01JAN2001'd and
      Begin_Date<='31DEC2001'd);
NOTE: There were 207 observations read from the data set SASUSER.STUDENTS.
NOTE: There were 434 observations read from the data set SASUSER.REGISTER.
NOTE: There were 1 observations read from the data set SASUSER.COURSES.
      WHERE (Course_Code='C003');
NOTE: There were 50 observations read from the data set SASUSER.ALL.
      WHERE (begin_date>='01JAN2001'd and begin_date<='31DEC2001'd)
      and (course_code='C003'))
```

现在假设您提交以下调用，指定开始日期但不指定课程：

```
%attend(start=01jul2001)
```

此调用生成以下输出。请注意，在此输出中，第二行标题是根据宏中的 %IF-%THEN 语句编写的。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_436_0.png)

## 表 11.16 SAS 日志

```
19  %attend(start=01jul2001);
MPRINT(ATTEND):   options print;
MPRINT(ATTEND):   proc freq data=sasuser.all;
MPRINT(ATTEND):   where begin_date between '01JUL2001'd and '31DEC2001'd;
MPRINT(ATTEND):   tables location / nocol;
MPRINT(ATTEND):   title "Enrollment from 01JUL2001 to 31DEC2001";
MPRINT(ATTEND):   title2 "for all Courses";
MPRINT(ATTEND):   run;

NOTE: There were 6 observations read from the data set SASUSER.SCHEDULE.
      WHERE Course_Code in ('C001', 'C002', 'C003', 'C004', 'C005', 'C006') and
      (BeginDate>'01JUL2001'D and BeginDate<='31DEC2001'D);

NOTE: There were 207 observations read from the data set SASUSER.STUDENTS.
NOTE: There were 414 observations read from the data set SASUSER.REGISTER.
NOTE: There were 6 observations read from the data set SASUSER.COURSES.
NOTE: There were 162 observations read from the data set SASUSER.ALL.
      WHERE (begin_date>='01JUL2001'D and begin_date<='31DEC2001'D);
```

## 语句部分的条件处理

作为条件逻辑结果而处理的文本可以是 SAS 语句的一小部分。这使得可以有条件地将文本插入语句中间。

## 示例

假设您想要从 SAS 数据集中打印频数计数表。您可以根据宏参数的值生成单向表或双向表。如果调用中仅指定 cols 参数，本示例将创建单向表；如果同时指定 rows 参数，则将创建双向表。

```
%macro counts(cols=all, rows=, dsn=dsyslast);
  title "Frequency Counts for %upcase(&dsn) data set";
  proc freq data=&dsn;
    tables
      %if &rows ne %then &rows *;
      &cols;
  run;
%mend counts;
```

假设您提交以下调用，同时指定 cols 和 rows：

```
%counts(dsn=sasuser.all, cols=paid, rows=course_number)
```

此调用生成的部分输出如下所示。请注意，宏已创建双向表。

## SASUSER.ALL 数据集的频数计数

### FREQ 过程

| 频数 | 百分比 | 行百分比 | 列百分比 | 课程编号(课程编号) | 已付(付费状态) N | Y | 总计 |
|---|---|---|---|---|---|---|---|
| | | | | 1 | 6 | 17 | 23 |
| | | | | | 1.38 | 3.92 | 5.30 |
| | | | | | 26.09 | 73.91 | |
| | | | | | 5.61 | 5.20 | |
| | | | | 2 | 8 | 16 | 24 |
| | | | | | 1.84 | 3.69 | 5.53 |
| | | | | | 33.33 | 66.67 | |
| | | | | | 7.48 | 4.89 | |
| | | | | 3 | 6 | 14 | 20 |
| | | | | | 1.38 | 3.23 | 4.61 |
| | | | | | 30.00 | 70.00 | |
| | | | | | 5.61 | 4.28 | |
| | | | | 4 | 7 | 20 | 27 |
| | | | | | 1.61 | 4.61 | 6.22 |
| | | | | | 25.93 | 74.07 | |
| | | | | | 6.54 | 6.12 | |
| | | | | 5 | 9 | 16 | 25 |
| | | | | | 2.07 | 3.69 | 5.76 |
| | | | | | 36.00 | 64.00 | |
| | | | | | 4.89 | | |

日志显示了该宏生成的 PROC FREQ 代码。

## 表 11.17 SAS 日志

```
28  %counts(dsn=sasuser.all, cols=paid, rows=course_number)
MPRINT(COUNTS):   title 'Frequency Counts for SASUSER.ALL data set';
MPRINT(COUNTS):   proc freq data=sasuser.all;
MPRINT(COUNTS):   tables course_number * paid;
MPRINT(COUNTS):   run;

NOTE: There were 18 observations read from the data set SASUSER.SCHEDULE.
NOTE: WHERE Course_Code in ('C001', 'C002', 'C003', 'C004', 'C005', 'C006');
NOTE: There were 207 observations read from the data set SASUSER.STUDENTS.
NOTE: There were 434 observations read from the data set SASUSER.REGISTER.
NOTE: There were 6 observations read from the data set SASUSER.COURSES.
NOTE: There were 434 observations read from the data set SASUSER.ALL.
NOTE: PROCEDURE FREQ used (Total process time):
```

现在假设您提交以下调用，指定 **cols（列）** 但不指定 **rows（行）**：

```
%counts(dsn=sasuser.all, cols=paid)
```

此调用生成的输出如下所示。请注意，这次宏创建了单向表。

## SASUSER.ALL 数据集的频数计数

### FREQ 过程

### 已付状态

| 已付 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| N | 107 | 24.65 | 107 | 24.65 |
| Y | 327 | 75.35 | 434 | 100.00 |

日志显示了生成的 TABLES 语句。

## 表 11.18 SAS 日志

```
29 %counts(dsn=sasuser.all, cols=paid)
MPRINT(COUNTS):   title "Frequency Counts for SASUSER.ALL data set";
MPRINT(COUNTS):   proc freq data=sasuser.all;
MPRINT(COUNTS):   tables paid;
MPRINT(COUNTS):   run;

NOTE: There were 18 observations read from the data set SASUSER.SCHEDULE.
NOTE: WHERE Course_Code in ('C001', 'C002', 'C003', 'C004', 'C005', 'C006');
NOTE: There were 207 observations read from the data set SASUSER.STUDENTS.
NOTE: There were 434 observations read from the data set SASUSER.REGISTER.
NOTE: There were 6 observations read from the data set SASUSER.COURSES.
NOTE: There were 434 observations read from the data set SASUSER.ALL.
NOTE: PROCEDURE FREQ used (Total process time):
```

## 宏比较中的大小写敏感

请记住，%IF 表达式中进行的比较区分大小写。

## 示例

如果在构建 %IF 语句时在任何程序文本中使用了不正确的大小写，则该语句将 _永远_ 为假。例如，下面的 %IF 语句将始终为假，因为 _null_ 指定为小写，但在 SAS 中始终以大写存储：

```
%macro prtlast;
%if &syslast = _null_ %then %do;
%put No Data sets created yet.;
%end;
%else %do;
proc print;
title "Last Created Data Set is &syslast";
run;
%end;
%mend;
options mprint mlogic symbolgen;
%prtlast
```

假设提交此示例时 SYSLAST 的值为 _NULL_，则以下消息将写入 SAS 日志。

