

因为它们会检查比较中的最左操作数是否出现在可能值列表中。最左操作数可以是单个列，也可以是包含两个或多个列的记录数据类型。

举几个快速示例来阐明这些行为可能会有所帮助。这些示例使用 dual 伪表来保持精简。括号内的一组值与多行子查询返回的值集相同。以下是处理单个列的逻辑或查找比较的标准用法：

```
SELECT 'True Statement' FROM dual
WHERE 'Lancelot' IN ('Arthur','Galahad','Lancelot');
```

这等同于在 WHERE 子句中链接逻辑 OR 语句，如下所示：

```
SELECT 'True Statement' FROM dual
WHERE 'Lancelot' = 'Arthur'
OR 'Lancelot' = 'Galahad'
OR 'Lancelot' = 'Lancelot';
```

当将记录类型与记录类型列表进行比较时，语法变化不大。唯一的其他变化是将 =ANY 查找运算符替换为 IN 运算符。如您所见，查找运算符在此示例中的工作方式相同：

```
SELECT 'True Statement' FROM dual
WHERE (('Harry Potter and the Chamber of Secrets','PG') =ANY
(('Harry Potter and the Sorcerer's Stone','PG')
,('Harry Potter and the Chamber of Secrets','PG')
,('Harry Potter and the Prisoner of Azkaban','PG')));
```

这将通过一组逻辑 OR 比较以如下方式工作：

```
SELECT 'True Statement' FROM dual
WHERE (('Harry Potter and the Order of the Phoenix','PG-13') =
OR (('Harry Potter and the Sorcerer's Stone','PG') =
OR (('Harry Potter and the Order of the Phoenix','PG') =
OR (('Harry Potter and the Order of the Phoenix','PG-13') =
('Harry Potter and the Prisoner of Azkaban','PG')));
```

=ALL 查找运算符不同，因为它检查标量或记录数据类型是否出现在列表的所有实例中。这意味着它基于逻辑 AND 比较工作。此语句

```
SELECT 'True Statement' FROM dual
WHERE 'Lancelot' =ALL ('Lancelot','Lancelot','Lancelot');
```

这大致等同于：

```
SELECT 'True Statement' FROM dual
WHERE 'Lancelot' = 'Lancelot'
AND 'Lancelot' = 'Lancelot'
AND 'Lancelot' = 'Lancelot';
```

尽管这些示例使用字面值列表，但您可以替换为多行子查询。在许多情况下，这种比较是不必要的，因为相同的逻辑可以通过普通连接语句来解决。

查找比较运算符唯一的问题是，它们不容易扩展 LIKE 比较运算符的行为。图 B-9 引入了带有通配符运算符的字符串字面量 LIKE 运算符。当字面量值被子查询替换时，如果查询返回多行，则比较不再有效。在 Oracle 中，它会失败并出现 ORA-01427 错误，该错误告诉您“单行子查询返回多行”。

您可以通过两种方式修复此行为：将 IN、=ANY 或 =SOME 查找比较运算符替换为 LIKE 比较运算符，并使用 SUBSTR 函数针对精确匹配进行比较。这样可以匹配应相同的子字符串。此特定匹配（如图 B-10 所示）从第一个字符开始，即位置 1，因为数据库中字符串中的字符是基于 1 的，而不是基于 0 的，并且使用前九个字符。

SQL 中有两个自然通配符。多字符通配符是百分号 (%)，单字符通配符是下划线 (_) 字符。点 (.) 仅在作为正则表达式的一部分时才是通配符，您可以在附录 E 中阅读相关内容。Oracle 支持 SUBSTR 函数。SUBSTR 函数将在附录 C 中稍后介绍。

## 关联子查询

关联子查询将内部查询与外部查询中每行返回的值连接。因此，关联子查询充当外部查询返回的每行所做的函数调用。关联子查询的经验法则要求在唯一索引列上进行连接以获得最佳结果。当无法在唯一索引列上连接时，普通子查询通常优于关联子查询。

当关联子查询位于 UPDATE 语句的 SET 子句中时，似乎会返回某些内容。如前面“UPDATE 语句”部分所示，多行子查询实际上根据正在更新的行与嵌套关联子查询之间的匹配返回值。实际更新由多行子查询执行，而不是关联子查询。关联子查询无法通过 SELECT 列表返回值；它们只能在其 WHERE 子句中匹配结果。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_885_0.png)

图 B-10. 针对多行子查询的通配符比较

您可以在以下位置使用关联子查询：

- SELECT 列表
- SELECT、UPDATE 或 DELETE 语句的 WHERE 子句

多行子查询示例扩展了图 B-9 中描绘的行为。多行子查询为外部查询运行一次并返回一组值。IN、=ANY 或 =SOME 查找运算符允许您执行查找，以确定变量是否出现在值列表中。

尽管效率较低，但可以使用关联子查询来解决此类问题。Oracle 允许您使用 REGEXP_LIKE 函数执行此操作，如下所示：

```
AND EXISTS
(SELECT NULL
FROM temp_item ti
WHERE REGEXP_LIKE(ti.item_title, '^' || SUBSTR(ti.item_title, 1, 9) || '|' || '+');
```

在这些关联查询示例中，您可以看到 Oracle 的管道连接模型。Oracle CONCAT 函数的限制决定您应使用管道连接，这与使用递归 CONCAT 函数的其他数据库不同。

## 内联视图

内联视图是查询的 FROM 子句或 WITH 子句内的查询。WITH 子句较新，是在 ANSI SQL-1999 标准中引入的。内联视图也称为运行时表或派生表，Microsoft 将它们称为公用表表达式 (CTE)。Oracle Database 12c 文档也将它们称为全局临时表。

FROM 或 WITH 子句中的查询会在运行时动态创建视图。同一内联视图可能在大型查询的多个位置使用。当内联视图在查询中多次出现时，它会运行多次。当数据库支持 WITH 子句时，这既低效又不必要。WITH 子句为内联视图提供带名称的引用，仅运行一次，并允许您在查询的多个位置使用该名称引用。

以下是 FROM 子句中内联视图的示例：

```
SQL> SELECT c.first_name||' '||c.last_name AS person
  2 , inline.street_address
  3 , inline.city
  4 , inline.state_province
  5 FROM contact c INNER JOIN
  6 (SELECT a.contact_id
  7 , a.street_address
  8 , a.city
  9 , a.state_province
 10 FROM address a INNER JOIN street_address sa
 11 ON a.address_id = sa.address_id) inline
 12 ON inline.contact_id = c.contact_id;
```

内联视图位于第 6 至 11 行，内联视图与 contact 表之间的连接位于第 12 行。内联视图必须在 SELECT 列表中返回外键列，以便在后续第 12 行的连接中使用。如果内联视图未返回键列，则连接语句将无可用之物。

前面的内联视图可以重构为使用 WITH 子句，如下所示：

```
SQL> WITH inline AS
  2   (SELECT     a.contact_id
  3   ,           sa.street_address
  4   ,           a.city
  5   ,           a.state_province
  6   FROM        address a INNER JOIN street_address sa
  7   ON          a.address_id = sa.address_id)
  8   SELECT      c.first_name || ' ' || c.last_name AS person
  9   ,           inline.street_address
 10   ,           inline.city
 11   ,           inline.state_province
 12   FROM        contact c INNER JOIN inline inline
 13   ON          c.contact_id = inline.contact_id;
```

第 12 行引用内联视图的内联名称，该名称位于第 1 至 7 行。第 12 行标识 contact 表与内联视图之间的 INNER JOIN，第 13 行提供表与视图之间匹配值的条件。大型查询倾向于在多个位置重用内联视图，这不是好事。内联视图在查询中每次遇到时都必须运行。WITH 子句解决了这个性能噩梦，因为查询仅运行一次，赋予一个名称，然后结果集可在查询的任何其他位置使用。WITH 子句为您提供子查询的首选方案，尤其是当语句中有两个或多个副本时。

也可以拥有多个内联视图（或全局临时表）。您可以用指定名称以逗号分隔列表列出它们。以下代码显示带有两个内联视图的 WITH 子句：

```
SQL> WITH inline1 AS
  2   (SELECT     a.contact_id
  3   ,           sa.street_address
  4   ,           a.city
  5   ,           a.state_province
  6   FROM        address a INNER JOIN street_address sa
  7   ON          a.address_id = sa.address_id)
  8   ,           inline2 AS
  9   (SELECT     c.first_name || c.last_name AS person
 10   ,           i.street_address
 11   ,           i.city
 12   ,           i.state_province
 13   FROM        contact c INNER JOIN inline1 i
 14   ON          i.contact_id = c.contact_id)
 15   SELECT * FROM inline2;

