
变量。例如，在 Windows 和 UNIX 系统下，你可以安全地将 8,192 以内的整数存储在 3 个字节中。一般来说，如果你的数值包含小数，则必须使用 8 个字节。如果你处理的是较小的整数值，则可以使用 4 个字节（在某些操作系统环境中可以使用 2 或 3 个字节）。使用 `LENGTH` 语句来更改数据长度：

```sas
LENGTH Tigers 4;
```

此语句将数值变量 Tigers 的长度更改为 4 个字节。如果你的数值是分类数据，例如 1 代表男性，2 代表女性，那么你可以将它们作为长度为 1 的字符数据读取，从而节省更多空间。

你可以尝试的另一件事是减少在 SAS 会话期间创建的 SAS 数据集的数量和大小。如果你只使用数据的一小部分进行分析，那么请尽早使用子集化 `IF` 语句对你的数据进行子集化。例如，如果你只需要女性观察值，则可以在你的 `DATA` 步中使用以下语句：

```sas
IF Sex = 'female';
```

如果你只需要查看数据集中少数几个变量，请使用 `KEEP=`（或 `DROP=`）数据集选项来减少变量数量。例如，假设你有一个包含所有动物园动物信息的数据集，但你只想查看狮子和老虎，你可以使用以下语句创建一个仅包含这些变量的数据集：

```sas
DATA partial;
    SET zooanimals (KEEP = Lions Tigers);
```

也可以压缩 SAS 数据集。如果你的数据中有许多重复值，压缩可能会节省空间。但请注意，在某些情况下，压缩实际上会增加数据集的大小。幸运的是，SAS 会在日志窗口中给出消息，告知你数据集大小的变化。你可以使用 `COMPRESS=YES` 系统选项或 `COMPRESS=YES` 数据集选项来开启压缩。如果你希望创建的所有 SAS 数据集都被压缩，请使用系统选项。如果你希望控制哪些 SAS 数据集被压缩，请使用数据集选项。例如：

```sas
DATA compressedzooanimals (COMPRESS = YES);
    SET zooanimals;
```

如果你的系统上有多个磁盘，你可能能够让 SAS 将其工作文件存储在空间更充足的其他位置。请参阅你所在操作环境的 SAS 帮助和文档。

**内存** 如果内存是你的问题，请尽量消除其他正在使用计算机内存的程序。如果你正在使用窗口环境运行 SAS 程序，请尝试改为在批处理模式下运行。窗口占用大量内存，这可能是总可用内存的相当大一部分。此外，请参阅你所在操作环境的 SAS 帮助和文档，了解释放系统更多内存的潜在方法。

如果你已经尝试了上述所有方法，但内存或磁盘空间仍然不足，那么你始终可以尝试寻找更强大的计算机。SAS 的一个优点是，该语言在所有操作环境中都是相同的。要将程序迁移到另一个操作环境，你只需要更改少数直接处理操作环境的语句，例如 `INFILE`。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_340_0.png)

> “在观察方面，机遇偏爱有准备的头脑。”

路易斯·巴斯德

摘自《牛津引语辞典》第五版，由伊丽莎白·诺尔斯编辑，1999年牛津大学出版社版权所有。

# 附录：从 SQL 过渡到 SAS

如果你已经了解结构化查询语言（SQL），那么你会很高兴地发现，你可以使用 SQL 语句在 SAS 程序中创建、读取和修改 SAS 数据集。使用 SQL 与 SAS 结合有两种基本方法：

- 你可以在 SQL 过程中嵌入完整的 SQL 语句。
- 你可以在标准的 SAS `DATA` 和 `PROC` 步骤中使用 `WHERE` 语句或 `WHERE=` 数据集选项来选择行。

这些功能在基础 SAS（Base SAS）中均可使用，因此你无需授权其他 SAS 软件即可使用 SQL。

**术语** 像“表”、“行”和“列”这些源自关系数据库的术语现在也是标准的 SAS 术语。然而，SAS 也可以使用其他术语。为了帮助你理解 SAS 术语，这里是一个类似术语的简要词典：

| SQL 术语 | 类似的 SAS 术语 |
| --- | --- |
| 列 | 列或变量 |
| 行 | 行或观测值 |
| 表 | 表或数据集 |
| 连接 | 连接、合并、集合、更新或修改 |
| NULL 值 | 缺失值 |
| 别名 | 别名 |
| 视图 | 视图 |
| *无类似术语* | DATA 步 |
| *无类似术语* | PROC 步 |

SQL 不包含类似 SAS `DATA` 和 `PROC` 步骤的结构。基本上，`DATA` 步骤用于读取和修改数据，而 `PROC`（procedure 的缩写）步骤执行特定的分析或功能，例如排序、编写报告或运行统计分析。在 SQL 中，每次使用 `SELECT` 语句时都会自动编写报告；排序由 `ORDER BY` 子句执行；大多数其他 SAS 过程执行的操作在 SQL 中并不存在。

SAS 的数据类型比标准 SQL 少。字符数据类型在两种语言中是相同的。其他所有 SQL 数据类型（数值、十进制、整数、小整数、浮点数、实数、双精度和日期）都映射到 SAS 数值数据类型。

**PROC SQL** SAS 中的 SQL 过程遵循美国国家标准学会（ANSI）为 SQL 实现设定的大部分准则。一个例外是，表名、列名和别名限制为 32 个字符长度。这符合标准 SAS 命名约定。SQL 的 ANSI 标准允许更长的名称。关于 `PROC SQL` 中 ANSI 标准实现的更多详情，请参阅 SAS 帮助和文档。

SQL 过程的基本形式是

```sas
    PROC SQL;
       sql-statement;
```

`PROC SQL` 中 `sql-statement` 的可能值包括带有末尾分号的 `ALTER`、`CREATE`、`DELETE`、`DESCRIBE`、`DROP`、`INSERT`、`SELECT`、`UPDATE` 和 `VALIDATE` 语句。你可以在单个 `PROC SQL` 步骤中包含任意数量的 SQL 语句。

你可以交互式或批处理作业中使用 `PROC SQL`。与其他大多数 SAS 过程不同，`PROC SQL` 可以在没有 `RUN` 语句的情况下交互式运行。你只需要提交程序语句。除非你在 `PROC` 语句中指定 `NOPRINT` 选项，否则 `SELECT` 语句的结果会自动显示，如下所示：

```sas
PROC SQL NOPRINT;
```

SQL 视图是在运行时执行的存储 `SELECT` 语句。`PROC SQL` 可以创建视图，而其他过程可以读取通过 `PROC SQL` 创建的视图。

**示例** SQL 以及 `PROC SQL` 执行的工作也可以通过 SAS 的 `DATA` 步骤、`PROC PRINT`、`PROC SORT` 和 `PROC MEANS` 完成。为了展示 `PROC SQL` 的工作原理并提供与 `DATA` 和 `PROC` 步骤的对比，以下是使用 `PROC SQL` 和其他 SAS 语句执行相同操作的程序。

### 创建表

第一个程序使用 `PROC SQL` 创建并打印一个简单的包含三列的表。此程序在单个 `PROC SQL` 步骤中使用 `CREATE`、`INSERT` 和 `SELECT` 语句：

```sas
LIBNAME sports 'c:\MySASLib';
PROC SQL;
   CREATE TABLE sports.customer
      (CustomerNumber num,
       Name           char(17),
       Address        char(20));
   INSERT INTO sports.customer
      VALUES (101, 'Murphy''s Sports', '115 Main St.   ')
      VALUES (102, 'Sun N Ski',      '2106 Newberry Ave.')
      VALUES (103, 'Sports Outfitters', '19 Cary Way   ')
      VALUES (104, 'Cramer & Johnson', '4106 Arlington Blvd.')
      VALUES (105, 'Sports Savers',  '2708 Broadway   ');
   TITLE 'Sports Customer Data';
   SELECT *
      FROM sports.customer;
```

请注意，`LIBNAME` 语句设置了一个名为 SPORTS 的逻辑库引用，指向 C 驱动器（Windows）上名为 MySASLib 的子目录。根据你的操作环境，`LIBNAME` 语句可能不同。有关 `LIBNAME` 语句的更多信息，请参阅 2.19 节。此程序在 MySASLib 子目录中创建一个名为 CUSTOMER 的永久 SAS 表。不需要 `RUN` 语句；要运行此程序，只需将其提交给 SAS 即可。输出如下：

