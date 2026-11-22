

## 原型 1

```
parse ( cursor_number   NUMBER
      , statement       {CLOB | VARCHAR2}
      , language_flag   NUMBER )
```

## 原型 2

```
parse ( cursor_number   NUMBER
      , statement       {CLOB | VARCHAR2}
      , language_flag   NUMBER
      , edition         VARCHAR2 )
```

## 原型 3

```
parse ( cursor_number   NUMBER
      , statement       {VARCHAR2S | VARCHAR2A}
      , language_flag   NUMBER
      , lower_bound     NUMBER
      , upper_bound     NUMBER
      , language_flag   NUMBER )
```

## 原型 3

```
parse ( cursor_number   NUMBER
      , statement       {VARCHAR2S | VARCHAR2A}
      , language_flag   NUMBER
      , edition         VARCHAR2
      , apply_crossedition_trigger VARCHAR2
      , fire_apply_trigger   NUMBER )
```

## 原型 5

```
parse ( cursor_number   NUMBER
      , statement       {VARCHAR2S | VARCHAR2A}
      , language_flag   NUMBER
      , lower_bound     NUMBER
      , upper_bound     NUMBER
      , language_flag   NUMBER
      , edition         VARCHAR2 )
```

## 原型 6

```
parse ( cursor_number   NUMBER
      , statement       {CLOB | VARCHAR2 }
      , language_flag   NUMBER
      , edition         VARCHAR2
      , apply_crossedition_trigger VARCHAR2
      , fire_apply_trigger   BOOLEAN
      , schema          VARCHAR2 )
```

## 原型 7

```
parse ( cursor_number NUMBER
, statement (VARCHAR2S | VARCHAR2A)
, language_flag NUMBER
, lower_bound NUMBER
, upper_bound NUMBER
, language_flag NUMBER
, edition VARCHAR2
, apply_crossedition_trigger VARCHAR2
, fire_apply_trigger BOOLEAN )
```

## 原型 8

```
parse ( cursor_number NUMBER
, statement (VARCHAR2S | VARCHAR2A)
, language_flag NUMBER
, lower_bound NUMBER
, upper_bound NUMBER
, language_flag NUMBER
, edition VARCHAR2
, apply_crossedition_trigger VARCHAR2
, fire_apply_trigger BOOLEAN
, schema VARCHAR2 )
```

## 原型 9

```
parse ( cursor_number NUMBER
, statement (CLOB | VARCHAR2)
, language_flag NUMBER
, edition VARCHAR2
, apply_crossedition_trigger VARCHAR2
, fire_apply_trigger BOOLEAN
, schema VARCHAR2
, container VARCHAR2 )
```

## 原型 10

```
parse ( cursor_number NUMBER
, statement (VARCHAR2S | VARCHAR2A)
, language_flag NUMBER
, lower_bound NUMBER
, upper_bound NUMBER
, language_flag NUMBER
, edition VARCHAR2
, apply_crossedition_trigger VARCHAR2
, fire_apply_trigger BOOLEAN
, schema VARCHAR2
, container VARCHAR2 )
```

VARCHAR2S 数据类型是 256 字节字符串的嵌套表集合。VARCHAR2A 数据类型是 32,767 字节字符串的嵌套表集合。

## TO_CURSOR_NUMBER 函数

to_cursor_number 函数将 NDS 游标转换为 dbms_sql 游标。当你打开一个列数不确定的游标并希望使用 dbms_sql 包对其进行处理时，这会很有用。它接受单个 IN 模式的游标引用，并返回一个通用引用游标。

### 原型

```
to_cursor_number( reference_cursor REF CURSOR ) RETURNS NUMBER
```

## TO_REFCURSOR 函数

to_refcursor 函数将 dbms_sql 游标号转换为 NDS 引用游标。当你在 dbms_sql 中打开一个游标并希望使用 NDS 对其进行处理时，这会很有用。它接受单个 IN 模式的游标号，并返回一个游标。

### 原型

```
to_refcursor( cursor_number NUMBER ) RETURNS REF CURSOR
```

## VARIABLE_VALUE 过程

variable_value 过程支持批量和逐行 DML 操作。它用于通过 RETURNING INTO 子句将各种数据类型的结果传回。该函数将多种数据类型绑定到 SQL 语句中。它是一个具有单一签名类型的重载过程。游标和列名按值作为 IN 模式操作传递。变量值被返回，因为它作为 OUT 模式变量传递。

### 原型

```
variable_value( cursor_number NUMBER
 , column_name VARCHAR2
 , variable_value <datatype_list> )
```

数据类型列表包括标量变量或标量变量的关联数组。你可以使用以下任何标量数据类型：BFILE、BINARY_DOUBLE、BINARY_FLOAT、BLOB、CLOB、DATE、INTERVAL YEAR TO MONTH、INTERVAL YEAR TO SECOND、NUMBER、REF of STANDARD、ROWID、TIME、TIMESTAMP、TIMESTAMP WITH TIME ZONE、TIME WITH TIME ZONE 或 VARCHAR2。该函数还通过 OCI 库支持关联数组（PL/SQL 表）、varrays 和用户定义的对象类型。

## VARIABLE_VALUE_CHAR 过程

variable_value_char 过程支持逐行 DML 操作。它用于通过 RETURNING INTO 子句将 CHAR 数据类型的结果传回。它是一个具有两个签名的重载过程。游标和列名按值作为 IN 模式操作传递。变量值被返回，因为它作为 OUT 模式变量传递。

### 原型

```
variable_value_char( cursor_number NUMBER
 , column_name VARCHAR2
 , variable_value CHAR )
```

## VARIABLE_VALUE_RAW 过程

variable_value_raw 过程支持逐行 DML 操作。它用于通过 RETURNING INTO 子句将 CHAR 数据类型的结果传回。它是一个具有两个签名的重载过程。游标和列名按值作为 IN 模式操作传递。变量值被返回，因为它作为 OUT 模式变量传递。

### 原型

```
variable_value_raw( cursor_number NUMBER
, column_name VARCHAR2
, variable_value RAW )
```

## VARIABLE_VALUE_ROWID 过程

variable_value_rowid 过程支持逐行 DML 操作。它用于通过 RETURNING INTO 子句将 CHAR 数据类型的结果传回。它是一个具有两个签名的重载过程。游标和列名按值作为 IN 模式操作传递。变量值被返回，因为它作为 OUT 模式变量传递。

### 原型

```
variable_value_rowid( cursor_number NUMBER
, column_name VARCHAR2
, variable_value ROWID )
```

本节回顾了 dbms_sql 包中的函数和过程。你应该能在 dbms_sql 示例中找到其中大部分。

## 复习部分

本节描述了关于支持动态 SQL 语句的 dbms_sql 包的以下要点：

- dbms_sql 包可能需要授权才能访问 dbms_sql 和 dbms_sys_sql 包。
- dbms_sql 包支持处理 DDL 和 DML 语句的静态 SQL 语句。这些动态语句称为方法 1。
- dbms_sql 包支持处理带绑定变量的 DML 语句的动态 SQL 语句。这些动态语句称为方法 2。
- dbms_sql 包支持具有一组已知输入和输出的动态 SQL 语句。它们处理带绑定变量和 RETURNING INTO 子句的 DML 语句。这些动态语句称为方法 3。
- dbms_sql 包支持具有一组在运行时确定的输入和输出的动态 SQL 语句。它们处理带绑定变量和 RETURNING INTO 子句的 DML 语句。这些动态语句称为方法 4。
- dbms_sql 包支持转换 LONG、LONG RAW 和 RAW 数据类型。

## 支持脚本

本节描述了放置在 McGraw-Hill Professional 网站上的程序，以支持本章。

- create_nds1.sql、create_nds2.sql、create_nds3.sql、create_nds4.sql、create_nds5.sql、create_nds6.sql 和 create_nds7.sql 脚本支持本章的“原生动态 SQL (NDS)”部分。

- create_dbmss_sql1.sql、create_dbmss_q12.sql、create_dbmss_q13.sql、create_dbmss_q14.sql、create_dbmss_q15.sql 和 create_dbmss_sql17.sql 脚本支持本章的“DBMS_SQL 包”部分。

## 摘要

本章向你展示了如何利用 NDS 和 dbms_sql 包来创建和执行动态 SQL 语句。你现在应该掌握如何在 PL/SQL 应用程序中使用它们的基础。

## 熟练度检查

熟练度检查是一系列判断题和选择题，可让你确认自己对本章内容的理解程度。你可以查看附录 I 以获取这些问题的答案。

### 判断题：

- 1. ___ NDS 支持带绑定变量的动态 DDL 语句。
- 2. ___ NDS 支持静态 DDL 语句。
- 3. ___ NDS 支持带绑定变量的动态 DML 语句。
- 4. ___ NDS 支持带已知列集的动态 SELECT 语句。
- 5. ___ NDS 支持动态 PL/SQL 匿名块。
- 6. ___ NDS 支持带嵌入冒号 (:) 的字符串字面量。
- 7. ___ 输入数量未知的 NDS 语句依赖于 dbms_sql 包。
- 8. ___ 没有 NDS，你必须显式使用 dbms_sql 包来打开游标。
- 9. ___ 使用未知的动态输入集时，你必须使用 dbms_sql 包中查找到的函数和过程来解析、执行并获取结果。
- 10. ___ 你只需定义列和绑定变量，即可使用 dbms_sql 包从动态查询中检索 SELECT 列表值。

