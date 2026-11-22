

```
5 FROM user_tab_columns
6 WHERE table_name = 'SALARY';
```

| COLUMN_ID | HIDE | TABLE_NAME | COLUMN_NAME |
| :--- | :--- | :--- | :--- |
| 1 | NO | SALARY | SALARY_ID |
| | YES | SALARY | SALARY |
| 2 | NO | SALARY | BONUS |
| | YES | SALARY | COMPENSATION |

salary 和 compensation 列没有 column_id 值，这是隐藏列的一个特征。你在 hidden_column 列中也有 YES 或 NO 值。列的位置编号现在由 internal_column_id 列报告，该列可在 CDB_、DBA_、ALL_ 和 USER_TAB_COLS 视图中使用，但不可在 ALL_ 和 USER_TAB_COLUMNS 视图中使用。如果你曾好奇以 _COLS 结尾的视图与以 _COLUMNS 结尾的视图之间的区别，我也是。经过一些研究，似乎以 _COLS 结尾的视图面向 DBA，而以 _COLUMNS 结尾的视图面向数据库开发人员。

```
SQL> SELECT column_id
2 , internal_column_id
3 , table_name
4 , column_name
5 FROM user_tab_cols
6 WHERE table_name = 'SALARY'
7 ORDER BY internal_column_id;
```

| COLUMN_ID | INTERNAL_COLUMN_ID | TABLE_NAME | COLUMN_NAME |
| :--- | :--- | :--- | :--- |
| 1 | | SALARY | SALARY_ID |
| 2 | | SALARY | SALARY |
| 3 | | SALARY | BONUS |
| 4 | | SALARY | COMPENSATION |

虽然本附录后面将介绍 INSERT 语句，但此处提供以下 INSERT 语句以保持对话流程顺畅。请注意，使用标识列向表中插入值时，必须提供覆盖签名（也称为 Oracle 文档中的列列表）。

```
SQL> INSERT INTO salary
2 ( salary_id, salary, bonus )
3 VALUES
4 ( salary.nextval, 100000, 5000 );
```

SELECT 子句中带有 * 的查询仅返回可见列的结果：

```
SQL> SELECT * FROM salary;
```

| SALARY_ID | BONUS |
| :--- | :--- |
| 1 | 5000 |

不过，你可以显式地将任何隐藏列的名称添加到 SELECT 子句中，查询将返回完整的列值集，例如

```
SQL> SELECT salary_id
       2  , salary
       3  , bonus
       4  , compensation
       5  FROM salary;
```

| SALARY_ID | SALARY | BONUS | COMPENSATION |
| :--- | :--- | :--- | :--- |
| 1 | 100000 | 5000 | 105000 |

需要注意的是，不可见列对大多数 PL/SQL 开发人员的老朋友——%ROWTYPE 属性也是不可见的。除非你能保证表永远不会有不可见列，否则应避免使用 %ROWTYPE 属性直接锚定到表。第 5 章“动态显式游标”部分中的完整示例展示了如何锚定到列出所有所需（包括必需和可选）列的显式游标。

> **提示**
> 应始终将 PL/SQL 结构锚定到显式游标，因为 SELECT 列表允许你管理表已发布描述的更改。

当然，列不可见性最大的好处是从对数据库架构对象的快速检查中隐藏列的存在。使用对象表函数包装列，可以在混淆存储函数、包体或对象类型时返回不可见列值，而无需披露它们的位置。你可以在第 8 章中阅读更多关于对象表函数的内容，并在附录 F 中阅读更多关于混淆的内容。

> **注意**
> 使用 %ROWTYPE 声明的任何变量都锚定到表、视图或游标，但表中的不可见列使视图或游标成为更安全的选择。

## 序列和标识列

如果你多年来一直使用 Oracle 数据库，那么你了解序列，也知道它们独立于可能支持的表运行。在 Oracle Database 12c 发布之前，你只能使用独立的序列以及 .nextval 和 .currval 伪列，不像其他支持标识列的数据库那样。Oracle Database 12c 现在包含标识列。

本节涵盖旧方法和新方法。带有序列的旧方法讨论在新标识列之前，因为 IT 部门可能需要一些时间来采用新方法——如果历史是任何参考，那可能需要几年。

### 序列

Oracle Database 11g 及其前身不支持通过标识列在表中实现自动编号。它提供了一个独立的 SEQUENCE 数据结构用于代理键。代理键是人工编号序列值，用于唯一定义行。它们通常用于连接，因为随后对自然键的重新定义不会使其支持跨表连接的能力失效。本附录稍后的“索引”部分说明了如何将代理键列与自然键结合使用以定义行唯一性并优化连接。序列的原型如下

```
CREATE SEQUENCE sequence_name [INCREMENT BY increment_value]
[MINVALUE minimum | NOMINVALUE]
[MAXVALUE maximum | NOMAXVALUE]
[CACHE | NOCACHE]
[ORDER | NOORDER]
```

典型的块包含一个起始数字、一个增量单位和一个缓冲区循环值。命名约定是使用表名并向其追加 _S。应注意的是，序列只能用于一个表。

每次使用 sequence_name.nextval 语句调用序列时，序列值会增加 1（或所选的 INCREMENT BY 值）。此过程会持续到系统消耗完缓冲区循环中的最后一个序列值。当缓冲区缓存中读取完最后一个值后，会为实例提供一组新的值。循环或序列缓冲区的默认值是一组 20 个数值。

你可以使用默认值创建 SEQUENCE 结构，如下所示：

```
CREATE SEQUENCE sequence_name;
```

有时应用程序开发需要预填充（在将应用程序发布给客户群之前向表中插入）行。此类插入是手动完成的，不带序列值或使用从默认 START WITH 值 1 开始的序列。预填充数据后，你需要删除序列以修改 START WITH 值，因为 Oracle 不提供修改它的替代方法。

预填充通常插入 10 到 100 行数据，但预填充数据后，START WITH 值通常设置为 1001。这为开发人员留出了额外的 900 行，用于实施后的额外数据填充。你可以按如下方式创建从该值开始的序列：

```
CREATE SEQUENCE sequence_name START WITH 1001;
```

你还可以选择创建不留空隙的序列值，方法是抑制值的缓冲缓存（不推荐）。该语法添加 NOCACHE 关键字，如下所示：

```
CREATE SEQUENCE sequence_name START WITH 1001 NOCACHE;
```

抑制序列值的缓冲缓存会对性能产生重大负面影响，因此建议不要这样做。

你通过将两个伪列（使用点表示法）追加到序列名来使用序列：.nextval 和 .currval。.nextval 伪列在会话中初始化序列并获取下一个值，该值最初是 START WITH 值。访问 .nextval 伪列后，你可以使用 .currval 伪列获取当前值。如果在会话中调用 .nextval 伪列之前尝试访问 .currval 伪列，则会收到 ORA-08002 错误。错误消息表明你尝试访问会话中未定义的序列，因为 .nextval 在会话中初始化或声明序列。

有几种方法可以使用 .nextval 伪列访问序列。基本起点是查询伪表 dual：

```
SELECT sequence_s.nextval
FROM dual;
```

然后，你可以通过查询再次查看该值：

```
SELECT sequence_s.currval
FROM dual;
```

只要你没有连接到其他架构和/或重新连接到 SQL*Plus 会话，该数字将相同。你还可以在 INSERT 语句的 VALUES 子句中或在为 INSERT 语句提供数据的子查询中使用 .nextval 和 .currval 伪列。本附录稍后的“INSERT 语句”部分演示了如何使用序列。

> **提示**
> 在 Oracle Database 12c 中实现用户定义类型（UDT）时，序列是你世界的一部分，如第 11 章所述，因为它们没有标识属性（或对象类型中列的等效项）。

Oracle 要求你将序列与数据库触发器结合使用，以模拟 12c 之前版本数据库中的自动编号。本附录稍后的“INSERT 语句”部分展示了如何调用序列来插入值，第 13 章展示了如何编写支持自动编号所需的触发器。

### 标识列

对于仅使用 Oracle 的开发人员来说，标识运算符可能很革命，但在其他数据库中已经存在很长时间了。好消息是 Oracle 现在有标识运算符了；更好的消息是标识序列生成器具有其他数据库没有的选项，例如 ALWAYS 和 BY DEFAULT 关键字。

基本标识列通常使用 id 作为其标签，如果你选择，Oracle 支持该约定。以下使用标准默认值创建标识列：

```
SQL> CREATE TABLE identity
2   ( id NUMBER GENERATED AS IDENTITY );
```

如果你尝试向表中插入 null，你会发现 ALWAYS 是序列生成器的默认值。这就是为什么 ALWAYS 是前面语句原型中的可选子句。

> **提示**
> 使用带有 _ID 后缀的表名作为标识列名，比仅使用 ID 作为标识列名是更好的做法。

例如，此 INSERT 语句尝试插入 null 值：

```
SQL> INSERT INTO identity VALUES (null);
```

