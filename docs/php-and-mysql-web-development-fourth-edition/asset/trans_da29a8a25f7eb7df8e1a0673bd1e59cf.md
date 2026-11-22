

```
constraint fails ('sampdb'.'absence', CONSTRAINT 'absence_ibfk_1'
FOREIGN KEY ('student_id') REFERENCES 'student' ('student_id'))
```

错误消息表明约束正在工作。

### 1.4.7.2 从文件添加新行

将行加载到表中的另一种方法是直接从文件中读取它们。文件可以包含 INSERT 语句，也可以包含原始数据。例如，sampdb 发行版包含一个名为 insert_president.sql 的文件，该文件包含用于向 president 表添加新行的 INSERT 语句。假设您位于该文件所在的同一目录中，可以像这样执行这些语句：

```
% mysql sampdb < insert_president.sql
```

如果您已经在运行 mysql，可以使用 source 命令读取文件：

```
mysql> source insert_president.sql;
```

如果您将行作为原始数据值（而不是 INSERT 语句）存储在文件中，可以使用 LOAD DATA 语句或 mysqlimport 客户端程序加载它们。

LOAD DATA 语句充当批量加载器，用于从文件读取数据。在 mysql 中使用它：

```
mysql> LOAD DATA LOCAL INFILE 'member.txt' INTO TABLE member;
```

假设 member.txt 数据文件位于客户端主机的当前目录中，该语句将读取它并将其内容发送到服务器以加载到 member 表中。（member.txt 文件可以在 sampdb 发行版中找到。）

默认情况下，LOAD DATA 语句假设列值由制表符分隔，行以换行符（也称为“换行”）结束。它还假设值的顺序与表中列存储的顺序一致。可以读取其他格式的文件或指定不同的列顺序。有关详细信息，请参见附录 E“SQL 语法参考”中 LOAD DATA 的条目。

LOAD DATA 语句中的 LOCAL 关键字会导致客户端程序（在此示例中为 mysql）读取数据文件并将其发送到服务器进行加载。可以省略 LOCAL，但在这种情况下，文件必须位于服务器主机上，并且您需要 FILE 服务器访问权限，而大多数 MySQL 用户没有此权限。您还应指定文件的完整路径名，以便服务器可以找到它。

如果在使用 LOAD DATA LOCAL 时收到以下错误，则 LOCAL 功能可能默认处于禁用状态：

```
ERROR 1148 (42000): The used command is not allowed with this MySQL version
```

在使用 --local-infile 选项调用 mysql 后重试。例如：

```
% mysql --local-infile sampdb
mysql> LOAD DATA LOCAL INFILE 'member.txt' INTO TABLE member;
```

如果这也不起作用，还需要告诉服务器允许 LOCAL。有关如何执行此操作的信息，请参见第 12 章。

加载数据文件的另一种方法是使用 mysqlimport 客户端程序。从命令提示符调用 mysqlimport，它会为您生成一个 LOAD DATA 语句：

```
# mysqlimport --local sampdb member.txt
```

与 mysql 程序一样，如果需要指定连接参数，请在数据库名称之前的命令行上指示它们。

对于刚才显示的命令，mysqlimport 生成一个 LOAD DATA 语句，将 member.txt 加载到 member 表中。这是因为 mysqlimport 从数据文件名确定表名，使用文件名中第一个句点之前的所有内容作为表名。例如，mysqlimport 会将名为 member.txt 和 president.txt 的文件加载到 member 和 president 表中。这意味着您应仔细选择文件名，否则 mysqlimport 不会使用正确的表名。如果您想加载名为 member1.txt 和 member2.txt 的文件，mysqlimport 会认为应将它们加载到名为 member1 和 member2 的表中。如果您确实希望将两个文件都加载到 member 表中，可以使用 member.1.txt 和 member.2.txt，或 member.txt1 和 member.txt2 之类的名称。

### 1.4.8 将 sampdb 数据库重置为已知状态

在尝试了前面讨论中刚刚描述的添加行的方法后，您应该重新创建并加载 sampdb 数据库表，以重置数据库，使其内容与后面各节所假设的内容相同。在包含 sampdb 发行版文件的目录中使用 mysql 程序，发出这些语句：

```
% mysql sampdb
mysql> source create_member.sql;
mysql> source create_president.sql;
mysql> source insert_member.sql;
mysql> source insert_president.sql;
mysql> DROP TABLE IF EXISTS absence, score, grade_event, student;
mysql> source create_student.sql;
mysql> source create_grade_event.sql;
mysql> source create_score.sql;
mysql> source create_absence.sql;
mysql> source insert_student.sql;
mysql> source insert_absence.sql;
mysql> source insert_grade_event.sql;
mysql> source insert_score.sql;
mysql> source insert_absence.sql;
```

如果您不想逐个输入这些语句（很可能不想），请在 Unix 上尝试此命令：

```
# sh init_all_tables.sh sampdb
```

在 Windows 上，请改用此命令：

```
C:> init_all_tables.bat sampdb
```

### 1.4.9 检索信息

我们的表现在已经创建并加载了数据，那么让我们看看可以用这些数据做什么。要从表中检索和显示信息，请使用 SELECT 语句。它使您可以以喜欢的通用或特定方式检索信息。您可以显示表的全部内容：

```
SELECT * FROM president;
```

或者您可以只选择单行中的单个列：

```
SELECT birth FROM president WHERE last_name = 'Eisenhower';
```

SELECT 语句有几个子句，您可以根据需要组合它们来检索感兴趣的信息。这些子句中的每一个都可以简单或复杂，因此 SELECT 语句作为一个整体可以简单或复杂。但是，请放心，本书中您不会找到任何需要花费一个小时才能弄清楚的冗长查询。（当我在阅读的内容中看到冗长的查询时，我通常会直接跳过，我猜您也是这样。）

SELECT 语句的简化语法如下：

```
SELECT what to retrieve
FROM table or tables
WHERE conditions that data must satisfy;
```

要编写 SELECT 语句，请指定要检索的内容，然后是一些可选子句。刚才显示的子句（FROM 和 WHERE）是最常见的，尽管还可以指定其他子句，例如 GROUP BY、ORDER BY 和 LIMIT。请记住，SQL 是一种自由格式语言，因此在编写自己的 SELECT 语句时，无需将换行符放在与我相同的位置。

FROM 子句通常存在，但如果不需要命名任何表，则不需要它。例如，以下查询仅显示某些表达式的值。这些可以在不引用任何表内容的情况下计算，因此不需要 FROM 子句：

```
mysql> SELECT 2+2, 'Hello, world', VERSION();
```

| 2+2 | Hello, world | VERSION() |
|-----|--------------|-----------|
| 4 | Hello, world | 5.0.60-log |

当您确实使用 FROM 子句来指定要从中检索数据的表时，还需要指示要查看哪些列。SELECT 最“通用”的形式使用 * 作为列说明符，这是“所有列”的简写。以下查询从 student 表中检索所有列并显示它们：

```
mysql> SELECT * FROM student;
```

| name | sex | student_id |
|------|-----|------------|
| Megan | F | 1 |
| Joseph | M | 2 |
| Kyle | M | 3 |
| Katie | F | 4 |

列的显示顺序与 MySQL 在表中存储它们的顺序相同。这是发出 `DESCRIBE student` 语句时列出的列的相同顺序。（示例末尾显示的“...”表示查询返回的行多于显示的行。）

您可以明确命名要查看的列或列。要仅选择学生姓名，请执行以下操作：

```
mysql> SELECT name FROM student;
```

| name |
|------|
| Megan |
| Joseph |
| Kyle |
| Katie |

如果命名多个列，请用逗号分隔它们。以下语句与 `SELECT * FROM student` 等效，但明确命名每个列：

```
mysql> SELECT name, sex, student_id FROM student;
```

| name | sex | student_id |
|------|-----|------------|
| Megan | F | 1 |
| Joseph | M | 2 |
| Kyle | M | 3 |
| Katie | F | 4 |

您可以按任何顺序命名列：

```
SELECT name, student_id FROM student;
SELECT student_id, name FROM student;
```

如果愿意，甚至可以多次命名同一列，但通常这毫无意义。

也可以同时从多个表中选择列。这称为表之间的“连接”。我们将在第 1.4.9.10 节“从多个表中检索信息”中介绍连接。

