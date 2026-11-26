

## 有条件地处理语句

## 条件执行

你可以使用宏语句来控制语句的条件执行。还记得本章开头的示例吗，你在其中创建了用户指定语言的每日报告？目前，你将用英语编写它。请记住，你可以在宏中编写代码来报告诸如迄今当前月已处理的收入汇总等内容。如果你使用条件执行来确定是否应运行报告，则可以用一个程序完成此任务。

你可以通过多种方式执行条件执行（同时使用 %IF/%THEN 和 %IF/%ELSE 语句）。

```
General form: %IF condition %THEN statement;

%IF expression %THEN %DO;
...statements...
%ELSE %DO;
...statements...
%END;
```

- a SAS statement
- a macro statement
- a macro invocation
- a macro variable reference, a macro call, or a macro program statement

如果宏语句不包含 %IF 或 %THEN 或 %ELSE 语句（或 %DO 组），则按顺序处理这些语句。如果宏语句包含错误，宏设施会发出错误消息并停止处理。如果错误为空或零，则会发出错误消息。

%ELSE 语句是可选的。但是，宏语言不允许嵌套 %IF 语句。因此，你不能在没有 %THEN 的情况下使用 %IF。

## %IF-%THEN 与 IF-THEN 的比较

虽然它们看起来相似，但 %IF-%THEN/%ELSE 语句和 IF-THEN/ELSE 语句属于两种不同的语言。大多数适用于 DATA 步 IF-THEN/ELSE 语句的相同规则也适用于 %IF-%THEN/%ELSE 语句。但是，宏 %IF-%THEN 语句与 DATA 步 IF-THEN 语句之间存在几个重要区别。

| %IF-%THEN... | IF-THEN... |
| :--- | :--- |
| 仅用于宏程序。 | 仅用于 DATA 步程序。 |
| 在宏执行期间执行。 | 在 DATA 步执行期间执行。 |
| 在逻辑表达式中使用宏变量，不能在逻辑表达式中引用 DATA 步变量。 | 在逻辑表达式中使用 DATA 步变量。 |
| 确定应将什么文本复制到输入堆栈。 | 确定应执行哪些 DATA 步语句。当在宏定义内部时，它作为文本复制到输入堆栈。 |

简单的 %DO 和 %END 语句通常与 %IF-%THEN/%ELSE 语句一起出现，以指定宏中应根据 %IF 条件为真或假而处理的部分。在 %THEN 或 %ELSE 之后使用 %DO 和 %END 语句，以便将包含多个语句的文本有条件地放置到输入堆栈上。每个 %DO 语句必须与一个 %END 语句配对。

%IF-%THEN 和 %ELSE 语句的 %DO-%END 一般形式：
%IF expression %THEN %DO;
text and/or macro language statements
%END;
%ELSE %DO;
text and/or macro language statements
%END;
其中
text and/or macro language statements
可以是常量文本、文本表达式和/或宏语句。

注意：语句 %IF-%THEN、%ELSE、%DO 和 %END 是宏语言语句，只能在宏程序内部使用。

## 示例

你可以使用 %IF-%THEN 控制复制到输入堆栈的文本，同时使用 IF-THEN 控制 DATA 步逻辑。在此示例中，宏变量 `status` 的值确定将哪些变量包含在新数据集中。数据集变量 Location 的值确定新数据集变量 Totalfee 的值。

```
%macro choice(status);
data fees;
set sasuser.all;
%if status=PAID %then %do;
where paid='Y';
keep student_name course_code begin_date totalfee;
%end;
else %do;
where paid='N';
keep student_name course_code
begin_date totalfee latechg;
latechg=fee*.10;
%end;
/* add local surcharge */
if location='Boston' then totalfee=fee*1.06;
else if location='Seattle' then totalfee=fee*1.025;
else if location='Dallas' then totalfee=fee*1.05;
run;
%mend choice;
```

如果 MPRINT 和 MLOGIC 系统选项都已设置，SAS 日志将显示消息，显示发送到编译器的文本。例如，假设你提交以下宏调用：

```
options mprint mlogic;
%choice(PAID)
```

以下消息将写入日志。请注意，MLOGIC 选项显示 %IF 语句中表达式的求值，但不显示 IF 语句中表达式的求值。

### 表 11.12 SAS 日志

```
160 %choice(PAID);
MLOGIC(CHOICE): Beginning execution.
MLOGIC(CHOICE): Parameter STATUS has value PAID
MPRINT(CHOICE): data fees;
MPRINT(CHOICE): set sasuser.all;
MLOGIC(CHOICE): IF condition status=PAID is TRUE
MPRINT(CHOICE): where paid='Y';
MPRINT(CHOICE): keep student_name course_code begin_date totalfee;
MPRINT(CHOICE): if location='Boston' then totalfee=fee*1.06;
MPRINT(CHOICE): else if location='Seattle' then totalfee=fee*1.025;
MPRINT(CHOICE): else if location='Dallas' then totalfee=fee*1.05;
MPRINT(CHOICE): run;
```

假设你提交以下宏调用：

```
options mprint mlogic;
%choice(OWED)
```

以下消息将发送到 SAS 日志。请注意，这次写入输入堆栈的文本不同。

### 表 11.13 SAS 日志

```
161 %choice(OWED)
MLOGIC(CHOICE):  Beginning execution.
MLOGIC(CHOICE):  Parameter STATUS has value OWED
MPRINT(CHOICE):   date fee;
MPRINT(CHOICE):   set sasuser.all;
MLOGIC(CHOICE):  %IF condition status=PAID is FALSE
MPRINT(CHOICE):   where paid='N';
MPRINT(CHOICE):   keep student_name course_code begin_date totalfee
                    latechg;
MPRINT(CHOICE):   latechg=fee*.10;
MPRINT(CHOICE):   if location='Boston' then totalfee=fee*1.06;
MPRINT(CHOICE):   else if location='Seattle' then totalfee=fee*1.025;
MPRINT(CHOICE):   else if location='Dallas' then totalfee=fee*1.05;
MPRINT(CHOICE):   run;
```

此前你了解了编译宏程序时发生的过程。现在你已看到更复杂的宏程序，我们可以再次检查此过程。

请记住，在宏编译期间，会检查宏语句的语法错误。如果宏定义包含宏语句语法错误，则错误消息会写入 SAS 日志，并创建一个不可执行（虚拟）宏。

## 示例

假设你尝试编译包含语法错误的宏。例如，以下程序在 %IF-%THEN 语句中缺少百分号：

```
%macro printit;
   %if %sylast ne _NULL_ then %do;
      proc print data=_last_ (obs=5);
      title "Last Created Data Set Is &sylast";
      run;
   %end;
%mend;
```

当你提交此宏定义时，宏处理器会检查 %IF-%THEN 语句以及 %DO 和 %END 语句的语法错误。由于 %IF-%THEN 语句中存在语法错误，因此将以下错误消息写入 SAS 日志。

### 表 11.14 SAS 日志

```
10  %macro printit;
11  %if %sylast ne _NULL_ then %do;
ERROR: Macro keyword DO appears as text. A semicolon or other
       delimiter may be missing.
ERROR: Expected %THEN statement not found. A dummy macro will be
       compiled.
12  proc print data=_last_ (obs=5);
13  title "Last Created Data Set Is &sylast";
14  run;
15  %end;
ERROR: There is no matching %DO statement for the %END. This
       statement will be ignored.
16  %mend;
```

## 带条件处理的宏执行

此前你了解到，当宏处理器接收到 `macro-name` 时，它会执行已编译的宏语言语句，例如 %IF-%THEN。在 %IF 逻辑表达式中使用的宏变量的值会在宏执行期间解析。%IF 逻辑表达式会自动求值。

## 示例

假设 `Printit` 宏已编译并存储在 `Work.Sasmacr` 目录中。

- 1. 首先，你提交对 `Printit` 宏的调用，如下所示：
  `%printit`

- 2. 宏处理器在 SAS 目录 `Work.Sasmacr` 中找到该宏。
  目录项 `Work.Sasmacr.Printit.Macro`
  `%macro printit;
    %if %syslast ne _NULL_ %then %do;
      proc print data=_last_(obs=5);
      title "Last Created Data Set is &syslast";
      run;
    %end;
  %mend;`

- 3. 宏处理器开始从 `Printit` 执行已编译的宏语言语句（即 %IF-%THEN 语句）。因为 %IF 表达式为真，所以会处理 %DO 块。

- 4. 宏处理器将 %DO 语句后面的文本（即 PROC PRINT 步骤）放置到输入堆栈上。
  输入堆栈
  `proc print data=_last_(obs=5);
    title "Last Created Data Set is &syslast";
  run;`

- 5. 单词扫描在 PROC PRINT 步骤上照常进行。当遇到宏触发器（例如 `&syslast`）时，会将宏引用传递给宏处理器以进行解析。宏处理器将解析后的值返回到输入堆栈。

- 6. 单词扫描器将 PROC PRINT 步骤的所有标记发送到编译器，并遇到 RUN 语句后，PROC PRINT 步骤将执行。

- 7. 在 PROC PRINT 步骤执行期间，宏执行暂停，并在遇到 %MEND 语句时停止。

有可能在步骤中间有条件地将单个语句插入到输入堆栈中。

