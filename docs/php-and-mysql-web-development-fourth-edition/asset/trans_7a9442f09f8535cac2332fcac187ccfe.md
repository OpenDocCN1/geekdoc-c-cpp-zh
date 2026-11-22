
在插入行方面有一个区别。由于 par_id 列现在定义为 NULL，您可以显式向子表中插入包含 NULL 的行，且不会发生错误。删除父行时行为也会有所不同。尝试从父表中删除行，然后检查子表的内容以查看发生了什么：

```
mysql> DELETE FROM parent WHERE par_id = 1;
mysql> SELECT * FROM child;
```

| par_id | child_id |
|--------|----------|
| NULL | 1 |
| NULL | 2 |
| 2 | 1 |
| 2 | 2 |
| 2 | 3 |
| 3 | 1 |

在这种情况下，par_id 列中值为 1 的子行不会被删除。相反，par_id 列会被设置为 NULL，如 ON DELETE SET NULL 约束所指定。更新父行具有类似效果：

```
mysql> UPDATE parent SET par_id = 100 WHERE par_id = 2;
mysql> SELECT * FROM child;
```

| par_id | child_id |
|--------|----------|
| NULL | 1 |
| NULL | 2 |
| NULL | 1 |
| NULL | 2 |
| NULL | 3 |
| 3 | 1 |

要查看 InnoDB 表具有哪些外键关系，请使用 SHOW CREATE TABLE 或 SHOW TABLE STATUS 语句。

如果在尝试创建带有外键的表时发生错误，请使用 SHOW ENGINE INNODB STATUS 语句获取完整的错误消息。

### 2.1.4.2 没有外键的生存

如果您的 MySQL 服务器不支持 InnoDB，或者您正在使用另一种存储引擎因为需要 InnoDB 不支持的功能（例如 FULLTEXT 索引或空间数据类型），那么您无法利用外键。您应该如何维护表之间关系的完整性？

外键强制执行的约束通常通过应用程序逻辑实现并不困难。有时，这仅仅取决于您如何处理数据录入过程。考虑成绩管理项目中的 student 和 score 表。这些表通过每个表中的 student_id 值建立外键关系。假设我们将这些表创建为 MyISAM 表而不是 InnoDB 表。MyISAM 不支持外键，因此在这种情况下，表之间的关系是隐式的而不是显式的。当您进行测试或小测验并有新的一组分数要添加到数据库时，您必须确保不要添加包含 student 表中未列出的 student_id 值的 score 行。

从某些方面来说，这只是采用正确的数据录入方法的问题。为了避免为不存在的学生插入分数，您录入一组分数的方式可能是使用一个应用程序，该应用程序从 student 表中的学生列表开始。对于每个学生，它会获取分数并使用学生的 ID 号生成新的 score 表行。使用此过程，您绝不会为不存在的学生输入行。尽管如此，仍然有可能输入错误的行，例如，如果您手动发出 INSERT 语句。（使用 InnoDB 表和外键，不存在这种可能性。）

删除学生行的情况又如何呢？假设您想删除学生编号 13。这也意味着您想删除该学生的任何 score 行。如果有指定级联删除的外键关系，您只需使用以下语句删除 student 表行，并让 MySQL 自动处理删除相应的 score 表行：

```
DELETE FROM student WHERE student_id = 13;
```

如果没有外键支持，您必须显式删除所有相关表中的行，以实现与 DELETE 级联相同的效果：

```
DELETE FROM student WHERE student_id = 13;
DELETE FROM score WHERE student_id = 13;
```

另一种方法是使用多表删除，用单个查询实现与级联删除相同的效果。但要注意一个微妙的陷阱。以下语句看起来可行，但实际上并不完全正确：

```
DELETE student, score FROM student INNER JOIN score
ON student.student_id = score.student_id WHERE student.student_id = 13;
```

此语句的问题是，在学生没有任何分数的情况下它会失败。WHERE 子句将找不到匹配项，因此不会从 student 表中删除任何内容。在这种情况下，LEFT JOIN 更合适，因为它可以在没有匹配的 score 表行的情况下识别要删除的 student 表行：

```
DELETE student, score FROM student LEFT JOIN score USING (student_id)
WHERE student.student_id = 13;
```

## 2.15 使用全文搜索

MySQL 包含执行全文搜索的功能。全文搜索引擎使您可以在不使用模式匹配操作的情况下查找单词或短语。全文搜索有三种类型：

- 自然语言搜索。搜索字符串被解析为单词，搜索查找包含这些单词的行。
- 布尔模式搜索。搜索字符串被解析为单词，但单词可以由运算符字符修改，这些字符指示特定要求，例如给定单词应存在或不存在于匹配行中，或行必须包含确切短语。
- 查询扩展搜索。这种搜索分两个阶段进行。第一阶段是自然语言搜索。然后使用原始搜索字符串与第一阶段中最相关的匹配行相连接进行第二次搜索。这基于这样一个假设来扩展搜索：与原始搜索字符串相关的单词将匹配原始字符串未匹配的相关行。

为给定表创建一种特殊的索引即可启用全文搜索功能，其特性如下：

- 全文搜索基于 FULLTEXT 索引，该索引只能为 MyISAM 表创建。只有 CHAR、VARCHAR 和 TEXT 列可以包含在 FULLTEXT 索引中。
- FULLTEXT 搜索会忽略常用词，其中“常用词”指“出现在至少一半行中的词”。在设置测试表以试验 FULLTEXT 功能时，尤其要记住这一点。请务必向测试表中插入至少三行。如果表只有一两行，其中的每个单词都会出现至少 50% 的次数，您将永远得不到任何结果！
- 有一个内置的常用词列表，例如“the”、“after”和“other”，它们被称为“停用词”，并且始终被忽略。
- 太短的单词也会被忽略。默认情况下，“太短”定义为少于四个字符，但您可以重新配置服务器以将最小长度设置为不同的值。
- 单词定义为包含字母、数字、撇号和下划线的字符序列。这意味着像“full-blooded”这样的字符串被视为包含两个单词，“full”和“blooded”。通常，全文搜索匹配整个单词而不是部分单词，FULLTEXT 引擎认为如果行包含搜索字符串中的任何单词，则该行与搜索字符串匹配。如果使用布尔全文搜索，可以施加额外约束，即所有单词都必须存在（无论顺序如何，或要执行短语搜索，则按搜索字符串中列出的确切顺序）。使用布尔搜索，还可以匹配不包含某些单词的行，或添加通配符修饰符以匹配以给定前缀开头的所有单词。
- FULLTEXT 索引可以为单个列或多个列创建。如果它跨越多个列，基于索引的搜索会同时查看所有列。其反面是，执行搜索时，必须指定与匹配某个 FULLTEXT 索引的列集完全对应的列列表。例如，如果您有时想搜索 col1，有时想搜索 col2，有时想同时搜索 col1 和 col2，则应有三个索引：一个分别针对每个列，另一个包含两个列。

以下示例展示了如何通过创建 FULLTEXT 索引并使用 MATCH 运算符对其执行查询来使用全文搜索。用于创建表和加载示例数据的脚本可在 sampdb 发行版的 fulltext 目录中找到。

创建 FULLTEXT 索引与创建其他索引的方式大致相同。也就是说，您可以在最初创建表时使用 CREATE TABLE 定义它，或之后使用 ALTER TABLE 或 CREATE INDEX 添加它。由于 FULLTEXT 索引要求使用 MyISAM 表，如果您正在创建用于全文搜索的新表，可以利用 MyISAM 存储引擎的一个特性：如果先填充表然后再添加索引，而不是将数据加载到已建立索引的表中，表加载速度会更快。假设您有一个名为 apothegm.txt 的数据文件，其中包含名言和归属者：

| 作者 | 名言 |
|---|---|
| Aesopylus | Time as he grows old teaches many lessons |
| Alexander Graham Bell | Mr. Watson, come here. I want you! |
| Benjamin Franklin | It is hard for an empty bag to stand upright |
| Benjamin Franklin | Little strokes fell great oaks |
| Benjamin Franklin | Remember that time is money |
| Miguel de Cervantes | Bell, book, and candle |
| Proverbs 15:1 | A soft answer turneth away wrath |
| Theodore Roosevelt | Speak softly and carry a big stick |
| William Shakespeare | But, soft! what light through yonder window breaks? |
| Robert Burton | I light my candle from their torches. |

如果您想分别或一起按短语和归属进行搜索，需要分别为每个列建立索引，还要创建一个包含两个列的索引。您可以按以下方式创建、填充和索引名为 apothegm 的表：

```
CREATE TABLE apothegm (attribution VARCHAR(40), phrase TEXT) ENGINE = MyISAM;
LOAD DATA LOCAL INFILE 'apothegm.txt' INTO TABLE apothegm;
ALTER TABLE apothegm
  ADD FULLTEXT (phrase),
  ADD FULLTEXT (attribution),
  ADD FULLTEXT (phrase, attribution);
```
