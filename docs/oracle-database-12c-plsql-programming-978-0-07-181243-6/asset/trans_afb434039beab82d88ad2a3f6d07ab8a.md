
## 使用内部存储的 LOB 类型

CLOB、NCLOB 和 BLOB 数据类型可用于定义表或嵌套表中的列。如前所述，其最大物理大小在 8 到 128 TB 之间，并存储在表的 STORAGE 子句定义的段中。附录 B 中的“大字符串”部分介绍了 LOB 存储子句。

CLOB 和 NCLOB 数据类型允许您存储大型文本文件。两者的区别在于 NCLOB 必须指定文本的字符集。大型文本数据类型用途广泛，例如存储书中的章节、图书馆中的书籍或 XML 片段。BLOB 数据类型允许您存储大型二进制文件，如图像、音乐曲目、电影或 PDF 文件。

本节将探讨如何使用这些 LOB 数据类型。XML 类型（CLOB 的子类）不在本节讨论范围内。有关使用这些类型支持 XML 的指导，请参阅《Oracle XML DB 开发者指南 12c 版本》。

## 32K 以下的 LOB 赋值

CLOB、NCLOB 和 BLOB 列通常与表中的其余行分开存储。只有描述符或定位器在物理上存储在列中。定位器指向 LOB 物理内容的存储位置，并提供对 SGA 中私有工作区的引用。此工作区允许我们浏览内容并写入新的数据块。早期 Oracle Database 版本的部分 Oracle 文档使用 descriptor 来指代 CLOB、NCLOB 和 BLOB 定位器，并在涉及外部 BFILE 时使用 locator。Oracle Database 12c 文档开始始终将两者都标记为 locators。

CLOB、NCLOB 和 BLOB 数据类型是对象类型。它们需要隐式或显式构造。SQL 和 PL/SQL 都支持从 VARCHAR2 数据类型或字符串字面量对 CLOB 和 NCLOB 数据类型进行隐式和显式构造。它们还支持从十六进制字符串字面量对 BLOB 数据类型进行隐式和显式构造。SQL 和 PL/SQL 都不支持从 LONG 数据类型向 CLOB 或 NCLOB 数据类型进行隐式赋值。作为参考，TO_CHAR 函数和 SELECT-INTO 语句也无法将 LONG 列值转换为长字符串，或将 LONG RAW 列值转换为长二进制字符串。本章后面的“将 LONG 转换为 CLOB”侧边栏将向您展示如何使用 dbms_lob 包从 LONG 数据类型转换为 CLOB 数据类型。

您可以通过赋值数字或字符类型来隐式构造 CLOB 或 NCLOB 变量。赋值数字时，数字首先被强制转换为字符类型，然后转换为 CLOB 数据类型。CHAR、NCHAR 和 VARCHAR2 数据类型的字符转换受 SQL 或 PL/SQL 环境限制。当 max_string_size 参数设置为 STANDARD 时，SQL 将转换限制为 4,000 字节；而 max_string_size 参数设置为 EXTENDED 的 SQL 和 PL/SQL 允许转换 32,767 字节的字符数据。

虽然没有直接构造函数允许您创建物理大小超过 32,767 字节环境限制的新 CLOB 实例，但您可以使用 dbms_lob 包来实现。dbms_lob 包提供了两种写入 CLOB、NCLOB 和 BLOB 数据类型的方法。一种方法一次性写入整个 LOB，另一种方法分段写入。例如，您可以通过 dbms_lob 内置包的 write 过程初始化新实例，然后使用 append 过程添加数据。该包可在 PL/SQL、Java 或任何可调用 C 的语言中使用。Java 通过 JDBC（Java 数据库连接）库访问 dbms_lob 包，并通过 OCI（Oracle 调用接口）库访问可调用 C 的程序。

### 小型 LOB 赋值

接下来的两个小节将向您展示如何为 BLOB、CLOB 和 NCLOB 数据类型赋值。对于后两种数据类型，我选择仅展示对 CLOB 的赋值，因为对 CLOB 的赋值和对 NCLOB 的赋值工作方式相同。

### CLOB 或 NCLOB 的 PL/SQL 赋值

以下匿名块展示了如何在 PL/SQL 程序块中声明 CLOB 变量，内容源自第 4 章的复习材料：

```
SQL> DECLARE
2    var1 CLOB;          -- Declare a null reference to a CLOB.
3    var2 CLOB := empty_clob(); -- Declare an empty CLOB.
4    var3 CLOB := 'some_string'; -- Declare a CLOB with a string literal.
5
6  BEGIN
7    ...
8  END;
9  /
```

在 PL/SQL 上下文中，可以声明具有 null 值的 CLOB、已初始化的空 CLOB，或在 SQL 或 PL/SQL 作用域中具有字符串值的 CLOB。第 2 行将 null 值赋给 var1，第 3 行将空 CLOB 对象类型赋给 var2，第 4 行将字符串字面量赋给 var3。还可以在 PL/SQL 中使用 SELECT-INTO 语句进行从左到右的赋值，或使用 dbms_lob 包将文件直接读入 LOB。如前所述，SELECT-INTO 语句不支持将 LONG 数据类型赋给 CLOB 或 NCLOB 数据类型。

不幸的是，只有 dbms_lob 包允许您赋值长度超过 32,767 字节的字符串。您可以使用 dbms_lob 包的操作过程来赋值非常大的字符串（大于 32,767 字节）。本章后面的“操作方法”部分将描述如何编写非常大的字符串。

您还可以读取外部文件并将其内容赋给 CLOB 或 NCLOB 数据类型。dbms_lob 包中的 loadfromfile 和 loadclobfromfile 过程支持从外部文件直接赋值。请转到“将文件读入内部存储列”部分，了解如何将文件赋给 CLOB 和 NCLOB 数据类型的更多信息。

不幸的是，SQL 上下文不够灵活。SQL 不支持 SELECT-INTO 语句，且 SQL 无法使用 dbms_lob 包的操作过程。这是因为 SQL 不支持对按引用传递的过程进行调用，该过程仅在 PL/SQL、ODBC、OCI 或 JDBC 上下文中工作。在 SQL 中，您有三种选择：

- 您可以在 INSERT 语句的 VALUES 子句中或作为 INSERT 语句 SELECT 列表中的列值，赋值长度小于 32,767 字节的字符串字面量。
- 您可以在 INSERT 语句的 VALUES 子句中或作为 INSERT 语句 SELECT 列表中的列值，赋值 empty_clob 构造函数调用。
- 您可以在 INSERT 语句的 VALUES 子句中或作为 INSERT 语句 SELECT 列表中的列值，通过按值传递的 PL/SQL 函数或 C 可调用程序的 PL/SQL 函数包装器，赋值已初始化的 CLOB 数据类型。

### BLOB 的 PL/SQL 赋值

与 CLOB 和 NCLOB 数据类型一样，在 PL/SQL 上下文中有三种方法声明 BLOB 数据类型。以下匿名块展示了如何声明 BLOB：

```
SQL> DECLARE
2 var1 BLOB;                                    -- Declare a null reference to a BLOB.
3 var2 BLOB := empty_blob();                    -- Declare an empty BLOB.
4 var3 BLOB := '43'||'41'||'52';                -- Declare with hexadecimal values.
5 BEGIN
6   ...
7 END;
8 /
```

第 2 行中使用 null 引用声明 BLOB 与 CLOB 或 NCLOB 的语法相同。

第 3 行使用 empty_blob 函数调用（而非 empty_clob 函数调用）声明一个空 BLOB。虽然您可以将十六进制值赋给 BLOB，但不太可能遇到需要这样做的场景。也可以从 RAW 列赋值，但 RAW 列已弃用。RAW 列很小，不超过 32,760 字节，通常对于真实的二进制流来说太小了。

SQL 为您提供了三种选项，与向 CLOB 和 NCLOB 数据类型赋值非常大的字符串时的选项类似。当二进制流小于 32,767 字节时，可以使用十六进制字符串序列。可以使用 empty_blob 函数调用来初始化列或变量。当二进制流大于 32,767 字节时，也可以使用按值传递的 PL/SQL 函数，前提是该函数返回已初始化的大型二进制流。

将二进制文件赋给 BLOB 列的可能性要大得多。这是通过 dbms_lob 包中的 loadblobfromfile 过程完成的。本章在“将本地文件读入 BLOB 列”部分介绍了该过程。

## 32K 以上的 LOB 赋值

本节将介绍如何将大字符串和二进制流赋给 CLOB、NCLOB 和 BLOB 数据类型。其机制与 32K 以下的 LOB 赋值不同，因为 SQL*Plus 的限制限制了您插入和更新它们的方式。dbms_lob 包使您可以先赋值一个初始数据块，然后追加其他数据块，直到为长字符串或二进制流加载所有数据块。

### 初始化对象

通过赋值类型和值来声明标量变量。通过传递实际参数来调用函数。但是，通过调用初始化对象类型的专用函数来声明对象实例。已初始化的对象类型是对象或对象实例。

初始化对象类型的过程称为构造对象。构造通过调用通常与对象类型同名的专用函数来完成。此专用函数称为构造函数。面向对象编程术语中，initializing 和 constructing 互换使用。两者都意味着赋予对象类型生命。
