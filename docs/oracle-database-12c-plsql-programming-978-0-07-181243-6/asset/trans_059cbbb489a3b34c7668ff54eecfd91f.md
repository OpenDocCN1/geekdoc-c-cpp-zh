

| 异常名称 | 错误代码 | 定义 |
| :--- | :--- | :--- |
| ACCESS_ERROR | ORA-22925 | 当您尝试写入超过 LOB 列允许的最大大小时发生。 |
| INVALID_ARGVAL | ORA-21560 | 当您传递 null 值或超出 1-4G 范围的值时发生。 |
| INVALID_LOCATOR | ORA-22275 | 当您传递无效 LOB 定位符值时发生。 |
| INVALID_DIRECTORY | ORA-22287 | 当您尝试读取或写入不再转换为有效文件系统目录的虚拟数据库目录时发生。 |
| NOEXIST_DIRECTORY | ORA-22285 | 当您尝试读取或写入不存在的虚拟数据库目录时发生。 |
| NOPRIV_DIRECTORY | ORA-22286 | 当您尝试读取或写入虚拟数据库目录且未被授予相应访问权限时发生。 |
| OPEN_TOOMANY | ORA-22290 | 当您尝试打开的文件数超过实例允许的数量时发生。 |
| OPERATION_FAILED | ORA-22288 | 当您尝试访问不存在的文件，或 Oracle 用户没有读取或写入权限的文件时发生。 |
| UNOPENED_FILE | ORA-22289 | 当您尝试在打开外部文件之前对其执行操作时发生。 |

表 10-7. DBMS_LOB 包异常

## 打开和关闭方法

打开和关闭方法适用于所有 LOB 数据类型。您可以使用一个函数来检查文件是否已打开，以及使用过程来打开和关闭 LOB 数据类型。

## CLOSE 过程

您调用 CLOSE 过程来关闭 LOB。这是一个针对 LOB 定位符参数的按引用传递过程。它要求您在调用过程的块中定义适当的 LOB 变量。除非 LOB 已经打开，否则无法关闭 LOB，否则会引发 ORA-22289 异常。

重载过程具有以下原型：

```
CLOSE(file_loc => bfile_locator)
CLOSE(lob_loc => blob_locator)
CLOSE(lob_loc => clob_locator)
```

您可以在 load_clob_from_file.sql 和 load_blob_from_file.sql 文件中找到 close 函数的示例，这些文件可在出版商网站上找到。

## ISOPEN 函数

您调用 isopen 函数来检查 LOB 是否已打开。您应该使用此函数而不是 fileisopen 函数，因为 fileisopen 函数仅使用输入 BFILE 定位符检查已打开的文件。该函数设计为在 SQL 和 PL/SQL 环境中运行。成功时返回 1，不成功时返回 0，因为 SQL 中没有布尔类型。

重载函数具有以下原型：

```
ISOPEN (file_loc => bfile_locator) RETURNS NUMBER
ISOPEN (lob_loc => blob_locator) RETURNS NUMBER
ISOPEN (lob_loc => clob_locator) RETURNS NUMBER
```

您可以在 load_clob_from_file.sql 和 load_blob_from_file.sql 文件中找到 isopen 函数的示例。

## OPEN 过程

您调用 open 过程来打开 LOB。这是一个针对 LOB 定位符参数的按引用传递过程。它要求您在调用过程的块中定义适当的 LOB 变量。您可以以只读或读写模式打开 BLOB、CLOB 或 NCLOB 文件，并以只读模式打开 BFILE 文件。虽然您不必使用常量，但这样做更安全。您应分别对只读或读写模式使用 lob_readonly 或 lob_readwrite 常量。打开模式默认使用 dbms_lob.lob_readonly，实际参数为可选。

重载过程具有以下原型：

```
OPEN (file_loc => bfile_locator
[,open_mode => open_mode ])
OPEN (lob_loc => blob_locator
[,open_mode => open_mode ])
OPEN (lob_loc => clob_locator
[,open_mode => open_mode ])
```

您可以在本章前面的“将本地文件读入 CLOB 或 NCLOB 列”和“将本地文件读入 BLOB 列”部分中找到 open 函数的示例。您还可以在 load_clob_from_file.sql 和 load_blob_from_file.sql 文件中找到它们。

## 操作方法

操作方法是一组函数和过程，允许您读取、写入和修改 LOB 的内容。Oracle Database 11g 中添加了多项新功能并延续至 12c，包括压缩、数据去重和安全文件加密。许多方法经过重载以适用于所有 LOB 数据类型，而有些方法仅适用于 BLOB、CLOB 和 NCLOB 数据类型。以下小节介绍这些操作方法，并指出方法适用范围受限的情况。

您必须使用 INSERT 或 UPDATE 语句创建事务上下文，才能针对 LOB 列使用这些操作方法。RETURNING INTO 子句打开事务范围，COMMIT 语句关闭它。您使用这些语句返回的定位符作为将一个 LOB 复制到同类型另一个 LOB 的网关。

## APPEND 过程

您调用 append 过程将内容追加到 BLOB、CLOB 或 NCLOB 数据类型。append 过程是针对 LOB 定位符参数的按引用传递过程。它允许您将另一个 LOB 的内容添加到 LOB 列的末尾。writeappend 过程执行相同的操作，只不过它接受 RAW 或 VARCHAR2 流，分别将其追加到 BLOB 或 CLOB 列。

重载过程具有以下原型：

```
APPEND(dest_lob => blob_locator
       ,src_lob => new_lob_stream)
APPEND(dest_lob => clob_locator
       ,src_lob => new_lob_stream)
```

## CONVERTTOBLOB 过程

您调用 converttoblob 过程将 CLOB 或 NCLOB 转换为 BLOB 数据类型。converttoblob 过程是针对 destination_blob_locator、source_blob_locator、destination_offset、source_offset 和 language_context 参数的按引用传递过程。

该过程具有以下原型：

```
CONVERTTOBLOB(dest_lob => destination_blob_locator
              ,src_lob => source_blob_locator
              ,amount => amount
              ,dest_offset => destination_offset
              ,src_offset => source_offset
              ,blob_csid => blob_csid
              ,lang_context => language_context
              ,warning => warning)
```

## CONVERTTOCLOB 过程

您调用 converttoclob 过程将 BLOB 转换为 CLOB 或 NCLOB 数据类型。converttoclob 过程是针对 LOB 定位符、目标和源偏移量以及语言上下文参数的按引用传递过程。

该过程具有以下原型：

```
CONVERTTOCLOB(dest_lob => destination_blob_locator
              ,src_clob => source_clob_locator
              ,amount => amount
              ,dest_offset => destination_offset
              ,src_offset => source_offset
              ,blob_csid => clob_csid
              ,lang_context => language_context
              ,warning => warning)
```

## 注意

重载的 CONVERTTOCLOB 过程使用 blob_csid 参数名，但它实际上应该是 clob_csid 参数名。尽管多个版本中一直如此，但该名称可能会在未来版本中更改。

## COPY 过程

您调用 copy 过程将 BLOB 复制到另一个 BLOB，或将 CLOB 或 NCLOB 复制到另一个等效的字符 LOB 数据类型。copy 过程是针对目标 LOB 定位符参数的按引用传递过程。

重载过程具有以下原型：

```
COPY(dest_lob => destination_blob_locator
src_lob => source_blob_locator
amount => amount
dest_offset => destination_offset
src_offset => source_offset)
COPY(dest_lob => destination_clob_locator
src_lob => source_clob_locator
amount => amount
dest_offset => destination_offset
src_offset => source_offset)
```

## ERASE 过程

您调用 erase 过程擦除 BLOB、CLOB 或 NCLOB 数据类型的一个块。erase 过程是针对 LOB 定位符和 amount 参数的按引用传递过程。默认偏移量为 1，偏移量是可选参数。

重载过程具有以下原型：

```
ERASE(lob_loc => lob_locator
, amount => amount
[,offset => offset ])
ERASE(lob_loc => clob_locator
, amount => amount
[,offset => offset ])
```

## FRAGMENT_DELETE 过程

您调用 fragment_delete 过程删除 BLOB、CLOB 或 NCLOB 数据类型的一个块。fragment_delete 过程是针对 LOB 定位符参数的按引用传递过程。

重载过程具有以下原型：

```
FRAGMENT_DELETE(lob_loc => lob_locator
, amount => amount
[,offset => offset ])
FRAGMENT_DELETE(lob_loc => clob_locator
, amount => amount
[,offset => offset ])
```

## FRAGMENT_INSERT 过程

您调用 fragment_insert 过程将数据块（或流）插入到 BLOB、CLOB 或 NCLOB 数据类型。此过程是针对 LOB 定位符参数的按引用传递过程。

