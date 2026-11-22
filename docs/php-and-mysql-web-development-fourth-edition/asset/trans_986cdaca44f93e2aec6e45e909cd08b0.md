

反斜杠。这在第 7.4.7.1 节“操作包含特殊字符的字符串”中有所讨论。

语句处理的简单大纲如下：

```
if (mysql_query(conn, stmt_str) != 0)
{
  /* failure; report error */
}
else
{
  /* success; find out what effect the statement had */
}
```

mysql_query() 和 mysql_real_query() 对成功的语句都返回零，对失败的语句都返回非零值。如果说语句“成功”，是指服务器将其视为合法并能够执行。这并不表明语句的任何效果。例如，它不表明 SELECT 语句选取了任何行，或 DELETE 语句删除了任何行。检查语句实际产生了什么效果需要额外的处理。

语句可能因多种原因而失败。常见的失败原因包括以下各项：

- 它包含语法错误。
- 它在语义上是非法的——例如，引用不存在表的语句。
- 你没有足够的权限来访问语句引用的表。

语句可分为两大类：修改行的语句和返回结果集（一组行）的语句。INSERT、DELETE 和 UPDATE 等语句修改行，并返回计数以指示受影响的行数。

SELECT 和 SHOW 等语句返回结果集。在 MySQL C API 中，此类语句返回的结果集由 MYSQL_RES 数据类型表示：这是一个包含行数据值的结构，还包含关于值的元数据（如列名和数据值长度）。结果集可以为空（即包含零行），这是合法的。

## 7.4.1 处理修改行的语句

要处理修改行的语句，请使用 mysql_query() 或 mysql_real_query() 发出该语句。如果语句成功，可以通过调用 mysql_affected_rows() 来查找插入、删除或更新了多少行。

以下示例展示了如何处理修改行的语句：

```
if (mysql_query(conn, "INSERT INTO my_tbl SET name = 'My Name'") != 0)
{
  print_error(conn, "INSERT statement failed");
}
else
{
  printf("INSERT statement succeeded; number of rows affected: %lu\n",
         (unsigned long) mysql_affected_rows(conn));
}
```

请注意，mysql_affected_rows() 的结果被强制转换为 unsigned long 以进行打印。该函数返回 my_ulonglong 类型的值，但尝试直接打印该类型的值在所有系统上可能都无法正常工作。将值强制转换为 unsigned long 并使用 %lu 打印格式可以解决此问题。同样的原则也适用于返回 my_ulonglong 值的任何其他函数，例如 mysql_num_rows() 和 mysql_insert_id()。如果你希望客户端程序在不同系统之间可移植，请牢记这一点。

mysql_affected_rows() 返回语句影响的行数，但“受影响的行”的含义取决于语句类型。对于 INSERT、REPLACE 或 DELETE，它是插入、替换或删除的行数。对于 UPDATE，它是更新的行数，即 MySQL 实际修改的行数。如果行的内容与要更新的内容相同，MySQL 不会更新该行。这意味着，虽然某行可能被选中进行更新（由 UPDATE 语句的 WHERE 子句），但可能不会实际更改。

UPDATE 中的“受影响的行”这一含义实际上是一个颇具争议的点，因为有些人希望它表示“匹配的行”——即选中用于更新的行数，即使更新操作并未实际更改它们的值。如果你的应用程序需要这种含义，可以在连接到服务器时通过向 mysql_real_connect() 的 flag 参数传递 CLIENT_FOUND_ROWS 值来请求该行为。

## 7.4.2 处理返回结果集的语句

返回数据的语句以结果集的形式返回，你在通过调用 mysql_query() 或 mysql_real_query() 发出语句后检索该结果集。重要的是要意识到，在 MySQL 中，SELECT 并非唯一返回行的语句。SHOW、DESCRIBE、EXPLAIN 和 CHECK TABLE 等语句也会返回行。对于所有这些语句，你必须在发出语句后执行额外的行处理操作。

1. 通过调用 mysql_store_result() 或 mysql_use_result() 生成结果集。这些函数在成功时返回 MYSQL_RES 指针，在失败时返回 NULL。稍后，我们将介绍 mysql_store_result() 和 mysql_use_result() 之间的区别，以及在什么情况下会选择其中一个而非另一个。目前，我们的示例使用 mysql_store_result()，它会立即从服务器检索行并在客户端内存中对其进行缓冲。

2. 对结果集中的每一行调用 mysql_fetch_row()。该函数返回 MYSQL_ROW 值，或者在没有更多行时返回 NULL。MYSQL_ROW 值是指向表示行中每个列值的字符串数组的指针。

你对行的处理取决于你的应用程序。例如，你可能会打印列值或对它们执行某种统计计算。

3. 使用完结果集后，调用 mysql_free_result() 释放其使用的内存。如果不这样做，你的应用程序会发生内存泄漏。对于长期运行的应用程序，正确处理结果集尤其重要。否则，你会发现系统逐渐被消耗越来越多系统资源的进程所占据。

以下示例概述了如何处理返回结果集的语句：

```
MYSQL_RES *res_set;

if (mysql_query(conn, "SHOW TABLES FROM sampdb") != 0)
  print_error(conn, "mysql_query() failed");
else
{
  res_set = mysql_store_result(conn); /* generate result set */
  if (res_set == NULL)
    print_error(conn, "mysql_store_result() failed");
  else
  {
    /* process result set, and then deallocate it */
    process_result_set(conn, res_set);
    mysql_free_result(res_set);
  }
}
```

该示例将结果集处理的细节隐藏在另一个函数 process_result_set() 中，我们尚未定义该函数。通常，处理结果集的操作基于类似于以下内容的循环：

```
MYSQL_ROW row;

while ((row = mysql_fetch_row(res_set)) != NULL)
{
  /* do something with row contents */
}
```

mysql_fetch_row() 返回 MYSQL_ROW 值，它是指向值数组的指针。如果将返回值赋给名为 row 的变量，则行中的每个值可以作为 row[i] 访问，其中 i 的范围从 0 到列数减一。关于 MYSQL_ROW 数据类型有几点重要说明：

- MYSQL_ROW 是指针类型，因此声明该类型的变量应为 MYSQL_ROW row，而不是 MYSQL_ROW *row。
- 所有数据类型的值（即使是数值类型）都作为字符串返回在 MYSQL_ROW 数组中。如果要将值视为数字，必须自己将字符串转换。
- MYSQL_ROW 数组中的字符串以空字符结尾。但是，如果列可以包含二进制数据，则可能包含空字节，因此不应将值视为以空字符结尾的字符串。获取列长度以了解列值的长度。（第 7.4.6 节“使用结果集元数据”讨论了如何确定列长度。）
- SQL NULL 值在 MYSQL_ROW 数组中由 C NULL 指针表示。除非你知道某列声明为 NOT NULL，否则应始终检查该列的值是否为 NULL，否则你的程序可能会因尝试解引用 NULL 指针而崩溃。

你对每一行的处理取决于应用程序的目的。为了说明，我们只需将每行作为由制表符分隔的一组列值打印出来。为此，需要知道一行包含多少个列值。该信息由另一个客户端库函数 mysql_num_fields() 返回。

以下是 process_result_set() 的代码：

```
void
process_result_set(MYSQL *conn, MYSQL_RES *res_set)
{
  MYSQL_ROW row;
  unsigned int i;

  while ((row = mysql_fetch_row(res_set)) != NULL)
  {
    for (i = 0; i < mysql_num_fields(res_set); i++)
    {
      if (i > 0)
        fputc('\t', stdout);
      printf("%s", row[i] != NULL ? row[i] : "NULL");
    }
    fputc('\n', stdout);
  }

  if (mysql_errno(conn) != 0)
    print_error(conn, "mysql_fetch_row() failed");
  else
    printf("Number of rows returned: %lu\n",
           (unsigned long) mysql_num_rows(res_set));
}
```

process_result_set() 以制表符分隔的格式显示每行的内容（将 NULL 值显示为单词 "NULL"），然后打印检索到的行数计数。该计数可通过调用 mysql_num_rows() 获取。与 mysql_affected_rows() 类似，mysql_num_rows() 返回 my_ulonglong 值，因此应将其值强制转换为 unsigned long 并使用 %lu 格式进行打印。但请注意，与 mysql_affected_rows() 不同，后者接受连接处理程序参数，而 mysql_num_rows() 将结果集指针作为其参数。

