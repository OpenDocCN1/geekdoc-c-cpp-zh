

## 表 11.5 SAS 日志

```
7 options mprint;
8 %let den=sasuser.courses;
9 %let vars=course_code title days;
10 %printdsn
NOTE: Writing HTML Body file: sashtm.htm
MPRINT(PRINTDSN): proc print data=sasuser.courses;
MPRINT(PRINTDSN): var course_code title days;
MPRINT(PRINTDSN): title "Listing of SASUSER.COURSES data set";
MPRINT(PRINTDSN): run;
NOTE: There were 6 observations read from the data set
      SASUSER.COURSES.
NOTE: PROCEDURE PRINT used (Total process time):
      real time           6.59 seconds
      cpu time            0.28 seconds
```

然后，您可以提交新的 %LET 语句，以在宏执行时将 `den` 的值更改为 `sasuser.schedule`，并将 `vars` 的值更改为 `course_code location begin_date`，如下所示：

```
%let den=sasuser.schedule;
%let vars=course_code location begin_date;
%printdsn
```

提交此代码时写入 SAS 日志的消息显示，新值已替换宏中的宏变量引用。

## 表 11.6 SAS 日志

```
11 %let den=sasuser.schedule;
12 %let vars=course_code location begin_date;
13 %printdsn
MPRINT(PRINTDSN): proc print data=sasuser.schedule;
MPRINT(PRINTDSN): var course_code location begin_date;
MPRINT(PRINTDSN): title "Listing of SASUSER.SCHEDULE data set";
MPRINT(PRINTDSN): run;
NOTE: Writing HTML Body file: sashtml.htm
NOTE: There were 18 observations read from the data set
      SASUSER.SCHEDULE.
NOTE: PROCEDURE PRINT used (Total process time):
      real time           0.76 seconds
      cpu time            0.08 seconds
```

您可以通过在宏定义中使用参数来创建宏变量，从而使这些宏变量更易于更新。然后，每次调用宏时，您可以向宏变量传递值，而无需使用单独的 %LET 语句。接下来的几个部分将向您展示如何使用各种类型的参数来创建宏变量。

## 包含位置参数的宏

当您在宏定义中包含位置参数时，调用宏时会为每个参数自动创建一个宏变量。要定义包含位置参数的宏，请在宏定义的 %MACRO 语句中列出宏变量的名称。位置参数之所以如此命名，是因为您在宏定义中指定它们的顺序决定了宏调用中为其赋值的顺序。也就是说，当您调用包含位置参数的宏时，您需要按照参数定义的相同顺序指定参数中定义的宏变量的值。

包含位置参数的宏定义的一般形式：

```
%MACRO macro-name(parameter-1<,...,parameter-n>);
text
%MEND <macro-name>;
```

其中

parameter-1<,...,parameter-n>
指定一个或多个位置参数，参数之间用逗号分隔。必须为每个参数提供名称；不能使用文本表达式来生成名称。

要调用包含位置参数的宏，请在宏名称前加上百分号，并将参数值括在括号中。请按照宏定义中列出参数的相同顺序列出值，并用逗号分隔，如下所示：

```
%macro-name(value-1<,...,value-n>)
```

宏调用中列出的值

- 可以是空值、文本、宏变量引用或宏调用
- 使用一对一对应关系分配给参数变量。

### 示例

您可以使用位置参数在 Printdsn 宏定义中创建宏变量 dsn 和 vars，如下所示：

```
%macro printdsn(dsn,vars);
proc print data=&dsn;
   var &vars;
   title "Listing of %upcase(&dsn) data set";
   run;
%mend;
```

在这种情况下，调用 Printdsn 宏时，您会为参数中创建的宏变量赋值。在以下示例中，值 sasuser.courses 被分配给宏变量 dsn，值 course_code course_title days 被分配给宏变量 vars。请注意，dsn 的值列在第一位，vars 的值列在第二位，因为这是它们在宏定义中列出的顺序。

```
%printdsn(sasuser.courses,course_code course_title days)
```

注意：要为一个或多个位置参数替换空值，请使用逗号作为省略值的占位符，如下所示：

```
%printdsn(,course_code course_title days)
```

## 包含关键字参数的宏

您还可以在宏定义中包含关键字参数。与位置参数一样，关键字参数会创建宏变量。但是，当您使用关键字参数来创建宏变量时，您会在宏定义中指定名称，后跟等号和每个宏变量的值。

关键字参数可以按任何顺序列出。在 %MACRO 语句中为每个参数（或变量）分配的任何值都将成为其默认值。允许空值。

包含关键字参数的宏定义的一般形式：

```
%MACRO macro-name(keyword-1=<value-1><,...,keyword-n=<value-n>>);
```

text

```
%MEND <macro-name>;
```

其中

```
keyword-1=<value-1><,...,keyword-n=<value-n>>
```

命名一个或多个宏参数，后跟等号。您可以在等号后指定默认值。如果省略默认值，则关键字参数具有空值。

当您调用定义中包含关键字参数的宏时，您可以按任何顺序为每个参数指定关键字、后跟等号和每个参数的值。如果从宏调用中省略关键字参数，则关键字变量保留其默认值，如下所示：

```
%macro-name (keyword-1=value-1<, ..., keyword-n=value-n>)
```

### 示例

您可以使用关键字参数在 Printdsn 宏中创建宏变量 dan 和 vars。此示例将宏变量 dan 的默认值设置为 sasuser.courses，并将宏变量 vars 的默认值设置为 course_code course_title days：

```
%macro printdsn (dan=sasuser.courses,
vars=course_code course_title days);
proc print data=&dan;
   var &vars;
   title "Listing of %upcase(&dan) data set";
run;
%mend;
```

要使用 sasuser.schedule 作为 dan 的值和 teacher course_code begin_date 作为 vars 的值来调用 Printdsn 宏，请发出以下调用：

```
%printdsn(dan=sasuser.schedule, vars=teacher course_code begin_date)
```

要使用参数的默认值（dan 的值为 sasuser.courses，vars 的值为 course_code course_title days）来调用 Printdsn 宏，您可以发出以下调用：

```
%printdsn();
```

注意：要使用默认值调用宏 Printdsn，您也可以发出明确指定这些值的宏调用，如下所示：

```
%printdsn(dan=sasuser.courses,vars=course_code course_title days)
```

## 包含混合参数列表的宏

您还可以在宏定义中包含同时包含位置参数和关键字参数的参数列表。%MACRO 语句中的所有位置参数变量必须在任何关键字参数变量之前列出。

包含混合参数的宏定义的一般形式：

```
%MACRO macro-name<parameter-1<,...,parameter-n>,
keyword-1=<value-1<,...,keyword-n=<value-n>>>);
text
%MEND;
```

其中
parameter-1<,...,parameter-n>
列在 keyword-1=<value-1<,...,keyword-n=<value-n>>> 之前。

同样，当您调用包含混合参数列表的宏时，必须先列出位置值，再列出任何关键字值，如下所示：

```
%macro-name<value-1<, ..., value-n>,
keyword-1=value-1<, ..., keyword-n=value-n>)
```

### 示例

您可以使用位置参数和关键字参数的组合来创建 Printdsn 宏定义中的宏变量。此代码使用位置参数来创建宏变量 dsn，并使用关键字参数来创建宏变量 vars：

```
%macro printdsn(dsn, vars=course_title course_code days);
proc print data=&dsn;
var &vars;
title "Listing of &upcase(&dsn) data set";
run;
%mend;
```

对 Printdsn 宏的以下调用将值 sasuser.schedule 分配给宏变量 dsn，并将值 teacher location begin_date 分配给宏变量 vars。请注意，dsn 的值列在第一位，因为 dsn 是位置参数。

```
%printdsn(sasuser.schedule, vars=teacher location begin_date)
```

现在，假设您要执行 Printdsn 宏，将默认值 course_title course_code days 分配给宏变量 vars，并将值 sasuser.courses 分配给宏变量 dsn。您可以发出以下调用：

```
%printdsn(sasuser.courses)
```

因为此调用省略了关键字参数 (vars)，所以将使用该参数的默认值。

