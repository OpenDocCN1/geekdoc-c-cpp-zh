

可对整数、日期和字符串执行，顺序可以是升序或降序。默认顺序为升序。未指定顺序时，结果按其在表中出现的顺序显示。

你可以使用 WHERE 子句来挑选想要返回的记录，以测试条件的有效性。WHERE 子句中使用比较运算符或逻辑运算符，有时两者都用于复合语句。在单个语句中从多个表中选择记录是最为高级的操作，因为 JOIN 需要良好的规划才能产生正确结果。常见的 JOIN 类型有 INNER JOIN、LEFT JOIN 和 RIGHT JOIN，尽管 MySQL 支持其他几种 JOIN。你还学到，在处理多个表时，可以使用子查询代替 JOIN。

UPDATE 和 REPLACE 语句用于修改 MySQL 表中现有数据。UPDATE 适用于更改特定列中的值，以及根据特定条件更改多个记录中的值。REPLACE 是 INSERT 的一种变体，它会删除并重新插入具有匹配主键的记录。使用 UPDATE 或 REPLACE 更改列中的值时要小心，因为如果不添加条件，会导致给定列在表中所有记录中都被更新。

DELETE 语句从表中删除整条记录。这也使其具有危险性，因此请务必仅将 DELETE 权限授予能够承担此责任的用户。使用 DELETE 时可以指定条件，只有当 WHERE 子句中的特定表达式为真时才删除记录。此外，还可以使用 LIMIT 子句删除表中较小的记录集。如果表非常大，删除部分记录比在大表中逐条删除记录更少占用资源。

你已了解可对字符串、日期和时间执行操作的 MySQL 函数。如果你有要连接的 MySQL 字符串，或想要统计字符数，可以使用 CONCAT()、CONCAT_WS() 和 LENGTH() 等函数。要对字符串填充或去除填充，请使用 RPAD()、LPAD()、TRIM()、LTRIM() 和 RTRIM() 来获取所需的字符串。你还可以使用 LOCATE()、SUBSTRING()、LEFT() 和 RIGHT() 函数查找字符串在另一字符串中的位置，或返回给定字符串的一部分。LCASE()、UCASE()、REPEAT() 和 REPLACE() 等函数也会返回原始字符串的变体。

MySQL 的内置日期和时间函数可以通过在内部格式化日期和时间并执行日期和时间运算，肯定能减轻应用程序的部分负担。DATE_FORMAT() 函数使用的格式化选项提供了一种简单方法，可从任何类型的日期字段生成自定义显示字符串。DATE_ADD() 和 DATE_SUB() 函数及其众多可用的间隔类型可帮助你确定过去或未来的日期和时间。此外，DAY()、WEEK()、MONTH() 和 YEAR() 等函数对于提取日期部分以在 WHERE 或 ORDER BY 子句中使用非常有用。

## Q&A

Q. 我可以使用哪些字符来命名表和字段，字符限制是多少？

A. 数据库、表和字段名称的最大长度为 64 个字符。你可以在目录名或文件名中使用的任何字符，都可以用于数据库名和表名，但斜杠 (/) 和句点 (.) 除外。之所以存在这些限制，是因为 MySQL 在文件系统中创建与数据库名和表名对应的目录和文件。字段名除了长度限制外，没有字符限制。

Q. 我可以在一个语句中使用多个函数吗，例如将连接后的字符串全部转换为大写？

A. 可以。只需注意开括号和闭括号即可。此示例展示了如何将 master_name 表中连接的名和姓转换为大写：

```
SELECT UCASE(CONCAT_WS(' ', firstname, lastname)) FROM master_name;
```

结果类似于：

| UCASE(CONCAT_WS(' ', firstname, lastname)) |
|---|
| JOHN SMITH |
| JANE SMITH |
| JIMBO JONES |
| ANDY SMITH |
| CHRIS JONES |
| ANNA BELL |
| JIMMY CARR |
| ALBERT SMITH |
| JOHN DOE |

9 行记录，耗时 0.00 秒

如果只想将姓转换为大写，请使用：

```
SELECT CONCAT_WS(' ', firstname, UCASE(lastname)) FROM master_name;
```

结果类似于：

| CONCAT_WS(' ', firstname, UCASE(lastname)) |
|---|
| John SMITH |
| Jane SMITH |
| Jimbo JONES |
| Andy SMITH |
| Chris JONES |
| Anna BELL |
| Jimmy CARR |
| Albert SMITH |
| John DOE |

9 行记录，耗时 0.00 秒

## Workshop

Workshop 旨在帮助你复习所学内容，并开始将知识付诸实践。

## Quiz

- 1. 整数 56678685 可能是哪种数据类型？
- 2. 你将如何定义一个字段，该字段只能包含以下字符串：apple、pear、banana、cherry？
- 3. 选择表中前 25 条记录的 LIMIT 子句是什么？接下来的 25 条呢？
- 4. 如何使用 LIKE 制定字符串比较来匹配名为 John 或 Joseph 的名？
- 5. 如何显式引用名为 table1 的表中名为 id 的字段？
- 6. 编写一个 SQL 查询来连接两个表 orders 和 items_ordered，这两个表的主键都是 order_id。从 orders 表中选择以下字段：order_name 和 order_date。从 items_ordered 表中选择 item_description 字段。
- 7. 编写一个 SQL 查询来查找字符串 "applepearbananagrape" 中子字符串 "grape" 的起始位置。
- 8. 编写一个查询，从字符串 "applepearbananagrape" 中选择最后五个字符。

## Answers

- 1. MEDIUMINT、INT 或 BIGINT
- 2. ENUM ('apple', 'pear', 'banana', 'cherry')
- 或
- SET ('apple', 'pear', 'banana', 'cherry')
- 3. LIMIT 0, 25 和 LIMIT 25, 25
- 4. LIKE 'Jo%'
- 5. 在查询中使用 table1.id 而不是 id。
- 6. SELECT orders.order_name, orders.order_date, items_ordered.item_description FROM orders LEFT JOIN items_ordered ON orders.order_id = items_ordered.id;
- 7. SELECT LOCATE('grape', 'applepearbananagrape');
- 8. SELECT RIGHT('applepearbananagrape', 5);

## Exercises

- 花些时间创建示例表，并练习使用基本的 INSERT 语句和 SELECT 查询。

## CHAPTER 18

### 使用 PHP 与 MySQL 交互

### 本章你将学到：

- 如何使用 PHP 连接到 MySQL
- 如何通过 PHP 脚本插入和选择数据

现在你已经学习了 PHP 基础和使用 MySQL 的基础，准备好让两者进行交互了。可以把 PHP 视为通往 MySQL 的通道：你在上一章学到的语句和查询，与本章发送到 MySQL 的语句和查询相同，只是这次你是通过 PHP 发送它们。将这两部分结合起来，将有助于为动态应用程序打下坚实基础。

## MySQL 还是 MySQLi？

如果你是多年后重新使用 PHP，可能曾经使用过 mysql_* 扩展及其函数系列。

但是，自 MySQL 4.1.3 发布以来（已过去十多年），数据库系统包含需要 PHP 中新通信方法的功能，这些功能现在都包含在 mysql_* 函数系列中。不过，仍有必要提及旧扩展，因为你在互联网上仍可能找到大量使用 mysql 扩展而非 mysqli 的代码示例。

本章及本书其余部分中的所有代码，在使用 PHP 与 MySQL 交互时均使用 mysqli 扩展。有关更多信息，请参阅 PHP 手册中名为“MySQL Improved Extension”的章节，网址为 http://www.php.net/mysqli。

## 使用 PHP 连接到 MySQL

要成功使用 PHP 函数与 MySQL 通信，必须在 Web 服务器可以连接的位置运行 MySQL（不一定与 Web 服务器在同一台机器上）。你还必须创建一个用户（带密码），并且你必须知道名称

