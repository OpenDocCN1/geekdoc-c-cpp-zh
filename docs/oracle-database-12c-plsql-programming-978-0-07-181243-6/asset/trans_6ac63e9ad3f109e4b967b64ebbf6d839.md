

您可以使用 EXCEPTION_INIT PRAGMA（预编译器指令）将用户定义的异常映射到标准 Oracle 异常。使用 EXCEPTION_INIT 预编译器指令优于标准异常消息用户定义的异常。下一个程序演示将相关标准异常消息映射到用户定义的异常：

```
SQL> DECLARE
 2   e EXCEPTION;
 3   PRAGMA EXCEPTION_INIT(e, -01422);
 4   BEGIN
 5    RAISE e;
 6   EXCEPTION
 7    WHEN others THEN
 8     dbms_output.put_line('SQLERRM ['||SQLERRM||']');
 9   END;
10  /
```

它打印以下输出：

```
SQLERRM [ORA-01422: exact fetch returns more than requested number of rows]
```

当您需要专用错误消息时，可以使用 RAISE_APPLICATION_ERROR 函数。不幸的是，此函数将您限制在 -20,001 到 -21,999 之间的异常范围内。如果使用该范围之外的任何数字，将引发 ORA-20000 异常。以下演示用户定义异常消息的 SQLERRM 结果：

```
SQL> BEGIN
 2   RAISE_APPLICATION_ERROR(
 3    -20001
 4   ,'An overriding user-defined error message.');
 5   EXCEPTION
 6    WHEN others THEN
 7     dbms_output.put_line('SQLERRM ['||SQLERRM||']');
 8   END;
 9   /
```

它向控制台引发以下内容：

```
SQLERRM [ORA-20001: An overriding user-defined error message.]
```

本节演示了如何使用标准和用户定义的异常消息。您已了解，除非调用 RAISE_APPLICATION_ERROR 函数，否则只能返回标准消息。

## 杂项函数

这些杂项函数用于初始化大对象、执行高级比较以及审计系统环境变量。它们是 PL/SQL 语言中非常强大的功能。

BFILENAME、EMPTY_BLOB 和 EMPTY_CLOB 函数用于初始化大对象。BFILENAME 函数为外部文件定义数据结构。EMPTY_BLOB 和 EMPTY_CLOB 分别初始化 BLOB 和 CLOB 数据类型。

高级比较是条件求值。它们由 COALESCE、DECODE、GREATEST、LEAST、NANVL、NULLIF 和 NVL 函数执行。COALESCE 使用短路分析来查找集合中的第一个非空值。如果集合中的所有值均为空，COALESCE 返回 null。DECODE 执行 if-then-else 和 if-then-else-then-else 逻辑。GREATEST 在类似数据类型的集合中查找最高字符、字符串或数字。LEAST 查找集合中的最低值。NANVL 在返回非数字时替换默认数字，但仅适用于使用本机操作系统数学库的类型。NULLIF 在其两个实际参数相等时返回 null。NVL 在第一个实际参数为空时替换另一个值；它要求两个实际参数必须为相同的数据类型。

其余函数用于审计系统环境变量。它们是 DUMP、NLS_CHARSET_DECL_LEN、NLS_CHARSET_ID、NLS_CHARSET_NAME、SYS_CONTEXT、SYS_GUID、UID、USER、USERENV 和 VSIZE。DUMP 和 VSIZE 函数用于检查数据类型的物理大小。Oracle 的国家语言支持 (NLS) 表示 Oracle 数据库如何管理不同的字符集。如第 4 章“Unicode 字符和字符串”节中所述，Oracle 支持两种 Unicode 字符集——AL32UTF8 和 AL32UTF16。它还支持众多其他字符集。NLS 是所有字符集的统称。NLS_CHARSET_DECL_LEN、NLS_CHARSET_ID 和 NLS_CHARSET_NAME 函数可让您发现 NLS 字符集的物理存储详细信息。其余函数（SYS_CONTEXT、SYS_GUID、UID、USER 和 USERENV）用于审计数据库会话初始化。

本节介绍了用于初始化大对象的三个函数、用于实例化持久对象的 TREAT、用于将集合转换为结果集的 TABLE 函数、用于执行高级比较的七个函数，以及四个系统环境函数：DUMP、SYS_CONTEXT、USERENV 和 VSIZE。这些函数并未创建单独的嵌套级别，而是按字母顺序简单列出。每个函数的描述说明了其在 PL/SQL 语言中的用途。

### BFILENAME 函数

BFILENAME 函数用于插入或更新对外部存储的二进制大对象的引用。它接受两个参数：虚拟目录路径和文件名。不幸的是，它不会尝试验证虚拟目录或文件是否存在。这是因为您可以在创建虚拟目录映射或将文件放置在目标位置之前构建引用。它返回二进制文件定位器。

以下原型演示了如何用两个字符串调用该函数；第一个字符串限制为 30 个字符，第二个字符串限制为 4,000 个字符：

```
BFILENAME('virtual_directory', 'physical_file')
```

> **注意**
> 操作系统通常将完全限定路径限制为小于 4,000 个字符的值。

您可以在 DBA_DIRECTORIES 视图中查找虚拟目录到外部文件系统的映射。当您是特权用户 system 或已被授予 DBA 角色权限时，该视图可用，该权限实际上通过 SELECT_CATALOG_ROLE 继承。

以下查询可让您查找虚拟目录及其物理服务器映射：

```
SQL> SELECT   owner
         2      ,            directory_name
         3      ,            directory_path
         4      FROM         dba_directories;
```

所有虚拟目录均由 sys 架构拥有。您无法从存储程序单元内的游标中访问内容，因为权限通过角色存在。第 8 章展示了如何在存储过程中查询表的内容，这要求 sys 架构向 system 授予 DBA_DIRECTORIES 视图的 SELECT 权限。

当您没有 SELECT 权限时，只能使用 dbms_lob 包来访问 BFILE 列中的信息。您可以使用 dbms_lob.fileexists 函数验证文件是否存在于服务器上，并使用 dbms_lob.getlength 函数获取物理大小。下一个程序假设您构建了以下表：

```
SQL> CREATE TABLE sample (sample_id NUMBER, sample_bfile BFILE);
```

然后像这样向表中插入一条记录：

```
SQL> INSERT INTO sample
         2   VALUES (1, BFILENAME('VIRTUAL_DIRECTORY','file_name.ext'));
```

您还可以在 UPDATE 语句的 SET 子句中使用 BFILENAME 函数来更改虚拟目录或文件名。这些外部文件是只读数据类型，您作为操纵其位置或名称的维护程序的一部分来更新数据。

此程序将读取列并返回文件的物理大小，或返回文件未找到的消息：

```
SQL> DECLARE
         2   file_locator BFILE;
         3   BEGIN
         4   SELECT   sample_bfile
         5   INTO     file_locator
         6   FROM     sample
         7   WHERE    sample_id = 1;
         8   IF dbms_lob.fileexists(file_locator) = 1 THEN
         9   dbms_output.put_line(dbms_lob.getlength(file_locator));
        10   ELSE
        11   dbms_output.put_line('No file found.');
        12   END IF;
        13   END;
        14   /
```

dbms_lob.fileexists 函数旨在同时在 SQL 和 PL/SQL 中工作。由于 SQL 不支持本机布尔数据类型，因此在找到文件时该函数返回 1，在失败时返回 0。

下一个程序演示了在数据库列之外创建二进制文件定位器，然后使用 dbms_lob.filegetname 函数读取定位器以查找文件名：

```
SQL> DECLARE
 2  alias    VARCHAR2(255);
 3  filename VARCHAR2(255);
 4
 5  BEGIN
 6  dbms_lob.filegetname (
 7          BFILENAME('virtual_dir','file_name.gif')
 8          ,alias
 9          ,filename);
 10 dbms_output.put_line(filename);
 11 END;
```

它打印

file_name.gif

本节演示了如何使用 BFILENAME 函数。当您将文件存储在数据库外部时，将使用它。它们的大小不得超过操作系统支持的最大文件大小。它们通常是 .gif、.jpg 或 .png 图像文件、声音录音文件、Flash 组件和其他媒体文件。

### COALESCE 函数

COALESCE 函数使用短路分析来查找集合中的第一个非空值。短路求值意味着当返回非空值时，函数停止搜索。当所有值均求值为空时，COALESCE 返回 null。

适用于相同数据类型标量变量的 COALESCE 原型为

```
COALESCE(arg1, arg2 [, arg3 [, arg(n+1)]])
```

以下演示了使用字符串集合的函数：

```
SQL> DECLARE
 2  TYPE list IS TABLE OF VARCHAR2(5);
 3  ord_list := list('one','','Three','','Five');
 4  BEGIN
 5  dbms_output.put_line(
 6          COALESCE(ord(1),ord(2),ord(3),ord(4),ord(5));
 7  END;
 8  /
```

函数打印集合中的第一个非空元素：

One

您可以在 COALESCE 函数周围添加循环以重复执行该函数。或者，您可以使用 FOR 循环、嵌套 IF 语句和 NVL 函数调用仅打印非空值。这两个过程消耗的资源大致相同，但后者对大多数程序员来说可能更清晰。

