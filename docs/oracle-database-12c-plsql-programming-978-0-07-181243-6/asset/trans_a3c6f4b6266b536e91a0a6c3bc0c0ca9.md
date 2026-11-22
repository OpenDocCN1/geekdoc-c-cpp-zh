

包体还包括私有变量、数据类型、函数和过程。你可以随心所欲地实现私有函数和过程。

> 注意 迁移过时的 Oracle 9i 数据库时，你需要知道，规范中声明的形式参数在 Oracle 9i 数据库的包体中未被强制执行。这意味着你需要手动提供它们，以将旧 PL/SQL 代码迁移到受支持的 Oracle Database 版本。

接下来的四个小节讨论包体的原型特性，以及如何在包体中实现变量、类型和组件。它们指出了可串行复用包和不可串行复用包之间行为的变化。如前所述，包默认是不可串行复用的。与前面“包规范”部分一样，类型被细分为结构、游标和集合。

## 原型特性

包体原型与包规范原型非常相似。包体可以声明规范中设置的几乎所有内容，但有两个例外。你不能在包体内引用新的 Oracle Database 12c ACCESSIBLE BY 子句，因为它只允许在包规范中使用。你不能在包体内为函数定义 PRAGMA 指令。任何此类尝试都会引发 PLS-00708 错误，提示你必须将它们放在包规范中。

你可以为包级异常使用 EXCEPTION_INIT PRAGMA 指令，前提是它们与包规范中声明的异常唯一。你还可以覆盖在包规范中声明的变量。方法是在包体中再次声明该变量。这样做时，你会使该变量的两个副本对包体都不可访问。包体内对重复声明变量的任何引用，在尝试编译包体时都会引发 PLS-00371 异常。该异常告诉你，变量最多只允许一个声明。这个异常不仅表明 Oracle 并未打算让用户利用这种行为，而且这实际上可能是一个 bug。

包体原型如下：

```
CREATE [OR REPLACE] PACKAGE package_name
[EDITIONABLE | NONEDITIONABLE] IS
[PRAGMA SERIALLY_REUSABLE;]
[variable_name [CONSTANT] scalar_data_type [:= value];]
[collection_name [CONSTANT] collection_data_type [:= constructor];]
[object_name [CONSTANT] object_data_type [:= constructor];]
[TYPE record_structure IS RECORD
( field_name data_type
[, field_name data_type
[, ...]]);]
[CURSOR cursor_name
[( parameter_name data_type
[, parameter_name data_type
   [, ...]]] IS
   select_statement;]
```

```
[TYPE ref_cursor IS RETURN { catalog_row | record_structure }];]
```

```
[user_exception_name EXCEPTION;
   [PRAGMA EXCEPTION_INIT(user_exception_name, -20001);]]
```

```
-- This is a forward-referencing stub to a function implemented later.
[FUNCTION function_name
   [( parameter [IN] [OUT] [NOCOPY] sql_data_type | plsql_data_type
      [, parameter [IN] [OUT] [NOCOPY] sql_data_type | plsql_data_type
      [, ...]])]
   RETURN { sql_data_type | plsql_data_type }
   [ DETERMINISTIC | PARALLEL_ENABLE ]
   [ PIPELINED ]
   [ RESULT_CACHE [ RELIES_ON ( table_name ) ]]];
```

```
-- This is a forward-referencing stub to a procedure implemented later.
[PROCEDURE procedure_name
   [( parameter [IN] [OUT] [NOCOPY] sql_data_type | plsql_data_type
      [, parameter [IN] [OUT] [NOCOPY] sql_data_type | plsql_data_type
      [, ...]])];
```

```
[FUNCTION function_name
   [( parameter [IN] [OUT] [NOCOPY] sql_data_type | plsql_data_type
      [, parameter [IN] [OUT] [NOCOPY] sql_data_type | plsql_data_type
      [, ...]])]
   RETURN { sql_data_type | plsql_data_type }
   [ DETERMINISTIC | PARALLEL_ENABLE ]
   [ PIPELINED ]
   [ RESULT_CACHE [ RELIES_ON ( table_name ) ]] IS
   PRAGMA AUTONOMOUS_TRANSACTION); -- Check rules in Chapter 8.
   some_declaration_statement; -- Check rules in Chapter 8.
   BEGIN
   some_execution_statement; -- Check rules in Chapter 8.
   [EXCEPTION
   WHEN some_exception THEN
   some_exception_handling_statement; -- Check rules in Chapter 7.
   END (function_name)];
```

```
[PROCEDURE procedure_name
   [( parameter [IN] [OUT] [NOCOPY] sql_data_type | plsql_data_type
      [, parameter [IN] [OUT] [NOCOPY] sql_data_type | plsql_data_type
      [, ...]])] IS
   PRAGMA AUTONOMOUS_TRANSACTION); -- Check rules in Chapter 8.
   some_declaration_statement; -- Check rules in Chapter 8.
   BEGIN
   some_execution_statement; -- Check rules in Chapter 8.
   [EXCEPTION
   WHEN some_exception THEN
       some_exception_handling_statement; -- Check rules in Chapter 7.
   END [ procedure_name ];
   END [ package_name ];
   /
```

如果包规范使用了 SERIALLY_REUSABLE PRAGMA（预编译器指令），则必须在包体中包含它。这种做法与前面介绍的 PRAGMA 指令不同。

## 变量

在包体中声明的包级变量与在包规范中声明的包级变量不同。你无法在包外访问包级变量。这就是为什么它们有时被称为 _受保护的_ 或 _私有的_。只有由包规范发布的函数和过程才能访问包级变量。这使得这些变量非常类似于 Java 等 OOPL 中的实例变量，因此它们是私有变量。至少，包级变量会从首次调用包开始保持其状态，直到会话结束或它们从 SGA 中老化出来。

包就像类，包函数和过程就像 OOPL 类中的方法。就此而言，发布的函数和过程是公共的，包级函数和过程是受保护的（或仅限于包作用域），局部函数和过程是私有的。开发人员交替地将包级变量称为 _受保护的_ 和 _私有的_，但它们应被视为对包是私有的，对包的函数和过程是受保护的。

以下包规范创建一个函数和一个过程。get 函数返回包体变量的值。set 过程允许你重置包体变量的值。此包是不可串行复用的，因此它会保留其变量值，直到包从 SGA 中老化出来。

```
SQL> CREATE OR REPLACE PACKAGE package_variables IS
2  /* Declare package components. */
3  PROCEDURE set (value VARCHAR2);
4  FUNCTION get RETURN VARCHAR2;
5  END package_variables;
6  /
```

包规范不知道包体中存在哪些私有组件。私有组件的实现细节在包体外不可见。公共函数和过程可以访问任何私有组件，例如私有变量、数据类型、函数和过程。其他 PL/SQL 程序也可以调用任何公共函数和过程。至少，如果程序被授予包的 EXECUTE 权限或包含在授权调用者白名单中，其他程序可以调用它们。

包体声明私有变量、数据类型、函数和过程。任何公共函数或过程都可以访问和使用任何私有组件，因为它们共享相同的实现作用域。私有函数和过程也可以调用其他私有函数和过程。在这两种情况下，包体中的函数和过程可以调用其他函数和过程，而无需在前面加上包名和组件选择符 (.)。然而，在某些圈子里，在调用私有函数和过程之前包含包名被认为是一种良好做法。就我而言，这当然可以避免歧义。同样，你可以使用包名和组件选择符来限定局部或私有变量及数据类型。

包体按如下方式实现前面的包规范：

```
SQL> CREATE OR REPLACE PACKAGE BODY package_variables IS
 2  /* Declare package scope variable. */
 3  variable VARCHAR2(20) := 'Initial Value';
 4  /* Implement a public function. */
 5  FUNCTION get RETURN VARCHAR2 IS
 6  BEGIN
 7    RETURN variable;
 8  END get;
 9  /* Implement a public procedure. */
10  PROCEDURE set(value VARCHAR2) IS
11  BEGIN
12    variable := value;
13    END set;
14  END package_variables;
15  /
```

get 函数返回包级变量。set 过程重置包级变量。编译程序后，你可以通过声明会话级（绑定）变量来测试行为。调用 get 函数将值返回到绑定变量。然后你可以查询绑定变量。

```
SQL> VARIABLE outcome VARCHAR2(20)
SQL> CALL package_variables.get() INTO :outcome;
SQL> SELECT :outcome AS outcome FROM dual;
```

输出是

```
OUTCOME
----------------------
Initial Value
```

执行 set 过程以重置变量的值。在重新查询绑定变量之前，再次调用 get 函数。测试结果是

```
SQL> EXECUTE package_variables.set('New Value');
SQL> CALL package_variables.get() INTO :outcome;
SQL> SELECT :outcome AS outcome FROM dual;
```

输出是

```
OUTCOME
----------------------
New Value
```

