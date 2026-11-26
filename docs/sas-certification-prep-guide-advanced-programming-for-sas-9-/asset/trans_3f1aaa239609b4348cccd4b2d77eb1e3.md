
在 DATA 步或 PROC SQL 步执行期间获取宏变量的值。
SYMGET 函数也可用于在 SCL 程序执行期间获取宏变量的值。

### 7. 以下哪项正确地在 PROC SQL 步中创建宏变量？
- a. call symput(daily_fee, put(fee,days, dollar8.));
- b. %let daily_fee=put(fee/days, dollar8.);
- c. select fee/days format=dollar8.
  into :daily_fee from sasuser.all;
- d. select fee/days format=dollar8.
  into daily_fee from sasuser.all;

正确答案：c
要在 PROC SQL 步执行期间创建宏变量，请使用 SELECT 语句的 INTO 子句。在 INTO 子句中，在宏变量名称前加上冒号。

### 8. 根据此处显示的全局符号表，对 &&teach&crs 的引用将解析为什么值？

| 全局符号表 | |
|---|---|
| TEACH1 | Hollis, Dr. George |
| TEACH2 | Wickam, Dr. Alice |
| TEACH3 | Forest, Mr. Peter |
| CRS | 3 |

- a. &TEACH3
- b. TEACH3
- c. Forest, Mr. Peter
- d. 以上皆非

正确答案：c
可以使用多个与符号来延迟宏变量引用的解析。还可以组合宏变量引用以创建新标记。在此示例中，引用 &&teach&crs 在第一次扫描时解析为 &teach3。在下一次扫描中，&teach3 解析为 Forest, Mr. Peter。

### 9. 以下哪条语句正确地创建名为 Price 的 DATA 步变量，并在 DATA 步执行期间将其赋值为宏变量 daily_fee 的值？
- a. price=daily_fee;
- b. price=symget(daily_fee);
- c. price=symget('daily_fee');
- d. price=symget("daily_fee");

正确答案：d
可以在赋值语句中使用 SYMGET 函数来获取宏变量的当前值，并将该值赋给 DATA 步变量。SYMGET 函数使您能够在 DATA 步、PROC SQL 步或 SCL 程序执行期间获取宏变量的值。

### 10. 以下哪项是错误的？
- a. SYMPUT 例程可用于在 DATA 步执行期间或在 SCL 程序执行期间创建宏变量。
- b. 在 DATA 步中，SYMPUT 例程会自动将您尝试作为宏变量值赋值的任何数值转换为字符值。
- c. PROC SQL 会自动将您尝试与数值进行比较的任何宏变量值转换为数值。
- d. 在 SCL 程序中，SYMPUTN 例程可用于将数值赋给宏变量。

正确答案：c
SYMPUT 例程可用于 DATA 步或 SCL 程序中。在 DATA 步中，SYMPUT 例程会使用 BEST12. 格式对您尝试作为宏变量值赋值的数值执行自动转换。在 SCL 程序中，如果您想要将数值作为宏变量值赋值，应使用 SYMPUTN 例程。在 PROC SQL 步中，您需要使用 INPUT 函数将宏变量值转换为数值，然后再将其与其他数值进行比较。

## 第 11 章：创建和使用宏程序

### 1. 以下哪项是错误的？
- a. %MACRO 语句必须始终与 %MEND 语句配对。
- b. 宏定义可以包含宏变量引用，但不能包含 SAS 语言语句。
- c. 编译宏时，仅检查宏语言语句的语法错误。
- d. 默认情况下，已编译的宏存储在临时 SAS 目录中。

正确答案：b
宏定义必须以 %MACRO 语句开始，并以 %MEND 语句结束。宏定义可以包含宏语言语句以及 SAS 语言语句。编译宏时，会检查宏语言语句的语法错误。默认情况下，已编译的宏存储在临时 SAS 目录中。

### 2. 以下哪个示例正确定义了名为 Print 且包含名为 vars 和 total 的参数的宏？
- a. %macro print(vars, total);
   proc print data=classes;
   var vars;
   sum total;
   run;
%mend print;
- b. %macro print('vars', 'total');
   proc print data=classes;
   var &vars;
   sum &total;
   run;
%mend print;
- c. %macro print(vars, total);
   proc print data=classes;
   var &vars;
   sum &total;
   run;
%mend print;
- d. %macro print(vars, total);
   proc print data=classes;
   var &vars;
   sum &total;
   run;
%mend print;

正确答案：c
要在宏定义中包含位置参数，请在括号中列出参数并用逗号分隔。执行宏时，将在局部符号表中创建宏变量，且名称与参数相同。然后可以在宏中使用这些宏变量。

### 3. 以下哪项正确引用此处所示的名为 Printdsn 的宏？

```
%macro printdsn(ds,vars);
   if &vars=* then &ds;
   proc print data=&ds;
   title "Full Listing of %upcase(&ds) data set";
   run;
%end;
else &ds;
   proc print data=&ds;
   var &vars;
   title "Listing of %upcase(&ds) data set";
   run;
%end;
%mend;
```

- a. %printdsn(sasuser.courses, course_title days);
- b. %printdsn(sas=sasuser.courses, vars=course_title days)
- c. %printdsn(sasuser.courses, course_title days)
- d. %printdsn(sasuser.courses, course_title, days)

正确答案：c
要调用包含位置参数的宏，请在宏名前加上百分号。在括号中列出由参数定义的宏变量的值。按参数列出的相同顺序列出值，并用逗号分隔。请记住，宏调用不是 SAS 语言语句，不需要分号。

### 4. 如果在宏程序定义中使用混合参数列表，以下哪项是错误的？
- a. 必须在任何关键字参数之前列出位置参数。
- b. 位置参数和关键字参数的值均存储在局部符号表中。
- c. 关键字参数的默认值是在宏定义中分配的值，而位置参数的默认值为空。
- d. 可以通过在宏调用中省略参数来为关键字参数赋空值。

正确答案：d
在混合参数列表中，位置参数必须列在任何关键字参数之前。位置参数和关键字参数都会在局部符号表中创建宏变量。要为关键字参数赋空值，请在宏调用中列出不带值的参数。

### 5. 以下哪项是错误的？
- a. 提交宏定义时会编译宏程序。
- b. 调用宏程序（%macro-name）时会执行它。
- c. 宏程序仅在执行后才存储在 SAS 目录条目中。
- d. 宏程序在其编译所在的 SAS 会话期间始终可供执行。

正确答案：c
提交宏定义时，宏会被编译并存储在 SAS 目录中。然后，当您调用宏时，宏会被执行。宏在当前 SAS 会话期间随时可供执行。

### 6. 在宏程序中使用 %IF-%THEN 语句时，
- a. 如果描述条件操作的代码包含多条语句，则必须在其周围放置 %DO 和 %END 语句。
- b. %ELSE 语句是可选的。
- c. 不能在 %IF 语句的逻辑表达式中引用 DATA 步变量。
- d. 以上全部。

正确答案：d
可以使用 %IF-%THEN 语句有条件地处理代码。在 %IF-%THEN 语句中，必须使用 %DO 和 %END 语句来括起多条语句。%IF-%THEN 语句类似于 DATA 步中的 IF THEN 语句，但它们属于宏语言。
