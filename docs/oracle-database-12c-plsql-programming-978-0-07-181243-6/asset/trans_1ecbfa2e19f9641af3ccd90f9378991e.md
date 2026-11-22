

## 异常管理内置函数

Oracle在`STANDARD`包中提供了一系列预定义异常。这些是调试Oracle PL/SQL程序的有用工具。大多数错误会将负数作为其错误号。

你可以使用`SQLCODE`内置函数查找错误代码。`SQLERRM`内置函数同时返回错误代码和消息。前面的“Oracle内置异常处理函数”部分解释了`SQLCODE`和`SQLERRM`函数的工作原理。你还可以在附录C中找到关于这两个错误处理函数的更多内容。

预定义异常在表7-2中列出。

| 异常 | 错误 | 引发时 |
|---|---|---|
| ACCESS_INTO_NULL | ORA-06530 | 当你尝试访问未初始化的对象时。 |
| CASE_NOT_FOUND | ORA-06592 | 当你定义了没有ELSE子句的CASE语句且没有任何CASE语句满足运行时条件时。 |
| COLLECTION_IS_NULL | ORA-06531 | 当你尝试访问未初始化的表或varray集合时。 |
| CURSOR_ALREADY_OPEN | ORA-06511 | 当你尝试打开一个已经打开的游标时。 |
| DUP_VAL_ON_INDEX | ORA-00001 | 当你尝试向具有唯一索引的表的列插入重复值时。 |
| INVALID_CURSOR | ORA-01001 | 当你对游标执行不允许的操作时，例如关闭一个已关闭的游标。 |
| INVALID_NUMBER | ORA-01722 | 当你尝试将非数字值赋给数字，或者批量获取的LIMIT子句返回非正数时。 |
| LOGIN_DENIED | ORA-01017 | 当你尝试使用无效用户名或密码通过程序登录时。 |
| NO_DATA_FOUND | ORA-01403 | 当你尝试使用SELECT INTO结构且语句返回空值；当你尝试访问嵌套表中已删除的元素；或者当你尝试访问关联数组中未初始化的元素时。 |
| NO_DATA_NEEDED | ORA-06548 | 当管道函数的调用方表明不需要更多行时。 |
| NOT_LOGGED_ON | ORA-01012 | 当程序发出数据库调用且未连接时，这通常发生在实例已断开你的会话之后。 |
| PROGRAM_ERROR | ORA-06501 | 当发生Oracle尚未正式捕获的错误时。这在数据库的许多对象特性中过于频繁地发生。 |
| ROWTYPE_MISMATCH | ORA-06504 | 当你的游标结构与PL/SQL游标变量不一致，或者实际游标参数与形式游标参数不同时。 |
| SELF_IS_NULL | ORA-30625 | 当你尝试调用对象类型非静态成员方法，但该对象类型的实例未初始化时。 |
| STORAGE_ERROR | ORA-06500 | 当SGA内存耗尽或已损坏时。 |
| SUBSCRIPT_BEYOND_COUNT | ORA-06533 | 当分配给表或varray集合的空间小于使用的下标值时。 |
| SUBSCRIPT_OUTSIDE_LIMIT | ORA-06532 | 当你使用非法索引值访问varray或表集合时，这意味着非正整数。 |
| SYS_INVALID_ROWID | ORA-01410 | 当你尝试将字符串转换为无效的ROWID值时。 |
| TIMEOUT_ON_RESOURCE | ORA-00051 | 当数据库无法为资源获取锁时。 |
| TOO_MANY_ROWS | ORA-01422 | 当使用SELECT INTO结构且查询返回多于一行时。 |
| USERENV_COMMITSCN_ERROR | ORA-01725 | 你只能将函数userenv('COMMITSCN')用作INSERT语句VALUES子句中的顶层表达式，或作为UPDATE语句SET子句中的右操作数。当系统更改号(SCN)无法写入数据库文件时引发。 |
| VALUE_ERROR | ORA-06502 | 当你尝试将变量赋给另一个太小而无法容纳它的变量时。 |
| ZERO_DIVIDE | ORA-01476 | 当你尝试将一个数除以零时。 |

这些预定义异常是编写异常处理程序的非常实用的工具。当它们满足你的异常处理需求时，你应该使用它们。当它们不满足你的需求时，你应该创建用户定义异常。

## 用户定义异常

你可以用以下三种方式声明用户定义异常。本节将解释所有三种方式，并向你展示如何实现和抛出它们。

- 在声明块中声明一个EXCEPTION变量，你可以使用RAISE语句抛出它。
- 在声明块中声明一个EXCEPTION变量，并使用PRAGMA（或预编译器）指令将其映射到标准Oracle异常。当代码生成标准Oracle异常时，会发生这种类型的错误。
- 使用raise_application_error函数创建动态异常。这种技术不需要你声明EXCEPTION变量。该函数允许你将用户定义的错误代码映射到消息。你可以在执行块或异常块中调用raise_application_error函数。调用该函数会抛出动态异常。需要注意的是，你必须使用-20000到-20999范围内的整数作为错误号。

> **注意**
> Oracle E-Business Suite和其他软件应用程序已经在-20000到-20999范围内使用数字作为它们的异常。在使用Oracle E-Business Suite时，你应尽量避免冲突。

“声明用户定义异常”小节向你展示如何处理前两种用户定义异常。随后的“动态用户定义异常”小节向你展示如何使用第三种异常。

### 声明用户定义异常

本节向你展示如何声明异常并引发它。它还向你展示如何声明预编译器指令或编译器指令，以便将异常映射到错误代码。此外，它涵盖了前两种用户定义异常。

在PL/SQL中，你像声明其他任何变量一样声明异常。声明后，你可以引发异常，但无法在异常处理程序中捕获它。你的用户定义异常的目的决定了你采用哪种声明方式。

以下程序声明并引发一个异常：

```
SQL> DECLARE
  2   e EXCEPTION;
  3  BEGIN
  4   RAISE e;
  5   dbms_output.put_line('Can't get here.');
  6  EXCEPTION
  7 WHEN OTHERS THEN /* Catch all exceptions. */
  8 /* Check user-defined exception. */
  9 IF SQLCODE = 1 THEN
 10 dbms_output.put_line('This is a ['||SQLERRM||'].');
 11 END IF;
 12 END;
 13 /
```

第2行声明一个局部EXCEPTION变量。第4行引发用户定义异常。由于没有PRAGMA（或预编译器）指令，它引发错误代码1。异常块在第7行使用通用处理程序捕获所有异常，第9行检查用户定义异常代码。

该程序引发异常并打印

这是[一个用户定义异常]。

两步声明过程允许你声明异常并将其映射到一个数字。第一步是声明一个EXCEPTION变量。第二步是声明一个PRAGMA，它是预编译器指令或编译器指令。PRAGMA指令允许你指示编译器以不同于默认行为的方式执行某些操作。

虽然PL/SQL支持多个PRAGMA指令，但你使用以下编译器指令将异常字符串映射到错误代码：

```
PRAGMA EXCEPTION_INIT(locally_declared_exception, error_code);
```

> **提示**
> 你应避免将用户定义异常映射到已经是预定义异常的错误代码，如表7-2所述。

以下示例程序定义一个EXCEPTION变量并将异常映射到错误号：

```
SQL> DECLARE
2   lv_a VARCHAR2(20);
3   invalid_userenv_parameter EXCEPTION;
4   PRAGMA EXCEPTION_INIT(invalid_userenv_parameter, -2003);
5   BEGIN
6     lv_a := SYS_CONTEXT('USERENV','PROXY_PUSHER');
7   EXCEPTION
8     WHEN invalid_userenv_parameter THEN
9       dbms_output.put_line(SQLERRM);
10  END;
11  /
```

第3行声明一个局部EXCEPTION变量。第4行提供将异常名称映射到错误号的编译器指令。第6行引发真实的ORA-02003错误代码，因为proxy_pusher不是有效的USERENV系统上下文。第8行是专门的异常处理程序，仅捕获对sys_context函数的无效调用。

