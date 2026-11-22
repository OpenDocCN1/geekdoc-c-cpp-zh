

- 7. PRAGMA 是预编译器指令或编译器指令。
  正确。PRAGMA 是编译器指令。或者，PRAGMA 也经常被称为预编译器指令。

- 8. EXCEPTION_INIT 编译器指令允许你将用户定义的 EXCEPTION 变量映射到一条消息。
  错误。虽然 EXCEPTION_INIT 是编译器指令，但它将用户定义的 EXCEPTION 变量和一个错误代码编号进行映射。

- 9. RAISE_APPLICATION_ERROR 函数调用允许你仅将用户定义的错误代码映射到自定义错误消息。
  正确。RAISE_APPLICATION_ERROR 函数调用确实允许你将用户定义的错误代码映射到自定义错误消息。

- 10. 从 utl_call_stack 包调用 format_error_backtrace 函数会创建堆栈跟踪。
  错误。format_error_backtrace 函数不属于 utl_call_stack 包。format_error_backtrace 函数属于 dbms_utility 包。

### 多选题：

- 11. 以下哪个错误代码属于预定义异常？（多选）
  A. ORA-01402
  B. ORA-01722
  C. ORA-06548
  D. ORA-01422
  E. ORA-00001
  B、C 和 D 正确。ORA-01722 错误属于预定义 INVALID_NUMBER 异常，ORA-06548 错误属于 NO_DATA_NEEDED 异常，ORA-01422 错误属于 TOO_MANY_ROWS 异常。

- 12. 以下哪个是预定义异常关键字？（多选）
  A. CURSOR_IS_OPEN
  B. INVALID_NUMBER
  C. LOGIN_DENIED
  D. NO_DATA_FOUND
  E. VALUE_INCORRECT
  B、C 和 D 正确。预定义 INVALID_NUMBER 预定义错误属于 ORA-01722 错误，预定义 LOGIN_DENIED 预定义错误属于 ORA-01017 错误，预定义 NO_DATA_FOUND 预定义错误属于 ORA-01403 错误。CURSOR_IS_OPEN 和 VALUE_INCORRECT 是无效的预定义异常。

- 13. 以下哪项允许你在 PL/SQL 中引发异常？（多选）
  A. THROW e; 语句
  B. RAISE e; 语句
  C. THROW; 语句
  D. RAISE; 语句
  E. RAISE_APPLICATION_ERROR 函数调用
  B 和 E 正确。RAISE 语句需要一个局部声明的异常变量。RAISE_APPLICATION_ERROR 函数调用也是正确的。

- 14. 以下哪些是 utl_call_stack 包的函数？（多选）
  A. backtrace_error 函数
  B. backtrace_depth 函数
  C. error_number 函数
  D. subprogram_name 函数
  E. error_depth 函数
  B、C 和 E 正确。backtrace_depth、error_number 和 error_depth 函数是 utl_call_stack 包的有效元素。

- 15. 以下哪项显示 HTML 就绪的堆栈跟踪？（多选）
  A. utl_call_stack.current_edition 函数
  B. dbms_utility.format_stack_trace 函数
  C. dbms_utility.format_error_backtrace 函数
  D. 以上全部
  E. 以上都不是
  C 正确。format_error_backtrace 函数是生成 HTML 就绪堆栈跟踪的唯一有效方式。

## 第 8 章

### 判断题：

- 1. 按值传递函数采用被完全消耗并转换为某种基于结果的值的参数。
  正确。按值传递函数获取参数值并使用它们来生成结果。这些值不会单独返回。

- 2. INLINE 编译器指令允许你将独立模块作为编译程序单元的一部分包含进来。
  正确。INLINE 编译器指令允许你在编译时将其他例程包含到程序单元中。

- 3. 按引用传递函数对任何调用参数都采用字面值。
  错误。按引用传递函数可以对任何按值传递或 IN 模式参数采用字面值，但不能对任何按引用传递参数采用字面值——那些是 IN OUT 或 OUT 模式参数。

- 4. 按值传递过程对任何调用参数都采用字面值。
  正确。按值传递过程可以是字符串或数字字面值。

- 5. RETURN 语句必须始终为所有按值传递和按引用传递函数包含一个字面值或变量。
  错误。RETURN 语句在除两种情况外的所有情况下都采用字面值或变量：管道表函数和对象类型。本章介绍管道表函数中的 RETURN 语句。

- 6. 你需要为局部函数或过程提供前向引用存根，以避免过程或函数“在此作用域中未声明”错误。
  正确。你应该提供前向引用存根以避免前向引用，我理解这意味着你需要这样做。

- 7. 你不能在存储函数或过程中给 IN 模式参数赋予新值。
  正确。你不能给 IN 模式参数赋值。

- 8. 你不能在存储函数或过程中给 IN OUT 模式参数赋予新值。
  错误。你可以给 IN OUT 或 OUT 模式参数赋值。

- 9. 你不能在计划从 SQL SELECT 语句调用的任何函数中嵌入 INSERT、UPDATE 或 DELETE 语句。
  错误。当你将其指定为 AUTONOMOUS 函数时，可以嵌入 INSERT、UPDATE 或 DELETE 语句并从 SQL SELECT 语句调用它。

- 10. 某些函数只能在 PL/SQL 作用域内调用。
  错误。你可以从 PL/SQL 上下文中调用带有嵌入 INSERT、UPDATE 或 DELETE 语句的非自治函数。你不能从 SQL 上下文中调用同一个程序。

### 多选题：

- 11. 哪种类型的子程序在完成时返回值？（多选）
  A. 按值传递函数
  B. 按值传递过程
  C. 按引用传递函数
  D. 按引用传递过程
  E. 以上全部
  A 和 B 正确。按值传递或按引用传递函数返回一个变量。

- 12. 以下哪些子句在 PL/SQL 中受支持？（多选）
  A. INLINE 子句
  B. PIPELINED 子句
  C. DETERMINISTIC 子句
  D. NONDETERMINISTIC 子句
  E. RESULT_CACHE 子句

  **B、C 和 E 正确。** PIPELINED、DETERMINISTIC 和 RESULT_CACHE 是有效的函数子句。

- 13. Oracle Database 12c 数据库支持哪些调用表示法？（多选）
  A. 位置表示法
  B. 命名表示法
  C. 混合表示法
  D. 对象表示法
  E. 排他表示法

  **A、B、C 和 E 正确。** 支持位置、命名、混合和排他表示法。不存在所谓的对象表示法。

- 14. 在 Oracle Database 12c 数据库中，结果缓存函数以下哪项不可能？（多选）
  A. 定义者权限确定性按值传递函数
  B. 调用者权限确定性按值传递函数
  C. 定义者权限非确定性按值传递函数
  D. 调用者权限非确定性按值传递函数
  E. 定义者权限非确定性按引用传递函数

  **A、B、C 和 D 正确。** 自 Oracle Database 12c 起，你可以为任何按值传递函数创建结果缓存函数。在 Oracle Database 12c 之前，你无法实现选项 B 和 D，因为不支持调用者权限程序。

- 15. 以下哪些是专门用于 Oracle 8i 数据库向后兼容的编译器指令？
  A. RESTRICT_ACCESS
  B. INLINE
  C. AUTONOMOUS
  D. DETERMINISTIC
  E. EXCEPTION_INIT

  **A 正确。** Oracle 仅支持 RESTRICT_ACCESS 编译器指令用于 Oracle 8i 数据库向后兼容。AUTONOMOUS、EXCEPTION_INIT 和 INLINE 编译器指令是在之前的版本中引入的，但也是此版本的一部分。

## 第 9 章

### 判断题：

- 1. 包规范只能定义函数和过程。
  **错误。** 虽然包规范可以定义函数和过程，但它也可以定义变量和数据类型。

- 2. 包体可以定义变量、数据类型、函数和过程。
  **正确。** 包体可以定义变量、数据类型、函数和过程，但它们对包是私有的。

- 3. 你在包规范中定义函数和过程，并在包体中实现它们。
  **正确。** 包规范定义函数和过程，而包体实现它们。

- 4. 你定义函数存根并在包体中提供其实现。
  **正确。** 你可以定义前向引用存根，类似于包规范，但它们仅在包体编译期间有用。你还必须为包体中任何函数存根提供实现，否则包体编译将失败。

- 5. 为避免在包体实现之前意外使用任何函数或过程，需要前向引用。
  **错误。** 这是在咬文嚼字吗？不是。你需要知道，虽然不是必需的，但为包级函数和过程提供前向引用是强烈建议的。

- 6. 授予包的 EXECUTE 权限允许另一个模式中的用户针对定义者的本地数据运行定义者权限包。
  **正确。** 当另一个用户将运行定义者权限包时，授予 EXECUTE 权限的目的正是如此。

- 7. SYNONYM 为权限提供别名。
  **错误。** 这不是 SYNONYM 的目的。SYNONYM 为表、视图、函数、过程、包、对象类型或数据库链接提供别名。

- 8. 包必须包含所有自治和非自治函数和过程。
  **错误。** 包可以包含一个或多个自治程序单元，但它可以包含自治和非自治程序单元的混合体。

- 9. 包会维护变量值，直到它从 SGA 中老化或你发出 FLUSH VARIABLE variable_name 语句。
  **错误。** 不存在这样的 SQL 语句。你有两种选择。一种是等待包从 SGA 中老化。另一种需要你采取行动，例如更改包或更改会话。

- 10. 你可以从 SELECT 语句查询串行可复用包。
  **错误。** 你不能从 SELECT 语句查询串行可复用程序。

