

**提示：** 本示例包含一条用于填充新表以生成报告的 INSERT 语句，该报告展示了新的标签和格式。本章后文将对 INSERT 语句进行更多介绍。

如前例所示，使用列修饰符有几个优点。生成报告所需的 SELECT 语句已大大简化，因为标注和格式的负担已从用户身上移除。此外，从表中生成的每个报告都会应用一致的标签和格式。

**提示：** 列修饰符可以在表创建后，通过本章后文介绍的 ALTER TABLE 语句分配给列。

可以通过在 SELECT 子句中分配新属性来覆盖列修饰符。

## 约束

CREATE TABLE 语句允许两种形式的约束指定：内联约束和行外约束。内联约束是指定在同一行上的列名和列修饰符中的约束。行外约束是在所有列设置完毕后指定的约束。

### 内联约束指定

通用形式：

```
CREATE TABLE table-name
( column-name data type <column modifier> <column-constraint>
<, ...>
);
```

列约束：

```
PRIMARY KEY <message-options>
```

```
FOREIGN KEY references <table-name>
<ON UPDATE referential-action
ON DELETE referential-action
message-options>
```

```
CHECK (WHERE clause criteria) <message-options>
```

```
NOT NULL <message-options>
```

```
UNIQUE <message-options>
```

消息：
MESSAGE= 消息字符串
MSGTYPE= NEWLINE | USER

引用操作：
CASCADE | RESTRICT | SET NULL

列修饰符包括本章前文详细讨论的表中与列关联的数据类型、informat 和默认标签。列修饰符和约束都可以添加到 CREATE TABLE 语句中指定的每个列。

在下一个示例中，使用与 Bluesky 出版公司的 *reprt* 和 *stock* 表相同的结构，创建了两个名为 *newreprt* 和 *newstock* 的新表。在创建时向每个表添加了几个约束。*newreprt* 表在 reprt 列中有一个主键，防止在该列中输入重复值。*newstock* 表在 ISBN 列中有一个主键，并在 stock 和出版年份（yrpubl）列中各有一个检查约束。此外，它还有一个外键约束，将 reprt 列的值与 *newreprt* 表的 reprt 列关联。

**提示：** 约束也在第 2 章“使用 PROC SQL”中讨论。

```sql
CREATE table newreprt
    (reprt char(1) primary key,
     cutoff      num
    );

CREATE table newstock
    (isbn            char(13) primary key,
     title           char(50),
     auth_fst        char(10),
     auth_lst        char(15),
     category        char(20),
     reprt           char(1) references work.newreprt
                     on update cascade on delete set null
                     message="Violates Foreign Key - check
                     referent value. ", msgtype=user,
     stock           num check ((yrpubl > 1990 and stock >=25)
                     or (yrpubl <= 1990 and stock
                     >=10)),
     yrpubl          num check(yrpubl > 1900),
     procode         char(6) unique,
     price           num not null
    );
```

可以使用 MESSAGE= 选项将最多 250 个字符的可选消息与约束关联。MSGTYPE=NEWLINE 的默认设置导致指定的消息以及与该约束相关的默认错误消息都在约束被违反时报告到 SAS 日志中。如果指定了 MSGTYPE=USER，则错误消息的 SAS 部分被抑制，当约束被违反时，只有指定的消息打印在 SAS 日志中。

**提示：** 可以为每个约束设置消息。当约束被违反时，这些消息会报告到 SAS 日志中。如果您内联创建约束，添加消息是个好主意，因为会自动为每个约束分配无意义的默认约束名称。

在本章后文的“消息”部分，您将找到针对每个新创建的表发出的 DESCRIBE 语句的输出。请注意，SAS 日志中的 CREATE 语句不引用约束；相反，现在包含了一个详述表约束的单独部分。约束报告的详细信息将在下文讨论。

为这些表自动创建了几个索引。为主键列以及具有 UNIQUE 约束的列创建了一个唯一索引。还自动为外键列创建了一个非唯一索引。外键列可能包含重复值；然而，外键约束引用的表列必须包含唯一值。在此示例中，已对 *reprt* 表的 *reprt* 列（引用表或父表）应用了主键约束，以强制唯一性。

### 约束名称和类型

每个约束都被分配了一个以下划线开头并表示约束类型的一组字母的名称。例如，*reprt* 表中的主键约束被分配的名称为 `_PK0001_`。约束名称中的数字部分会根据每个相同类型的完整性约束递增 1。例如，*stock* 表中的检查约束被分配的名称为 `_CK0001_` 和 `_CK0002_`。

行外约束指定允许在创建时为约束分配描述性名称。如果一个表中有两个或更多相同的约束，使用行外约束是个好主意。至少，应该为每个约束关联一个唯一消息，以便在发生违规时区分它们。行外约束将在下一节讨论。

**SAS/ACCESS 和 SQL 直通功能用户：** 在 DB2 中创建唯一约束时，DISTINCT 关键字替代 UNIQUE。

### 变量和 WHERE 子句

指出了放置约束的列或变量。然而，请注意，检查约束不引用列；而是包含了一个 WHERE 子句，该子句指示了即将发生的更改或传入数据所依据的标准。此示例中使用的检查约束展示了这种形式约束标准的复杂性。

**提示：** 所有有效的 WHERE 子句标准都可以添加到 CHECK 约束中。

### 引用和引用操作

对于外键约束，使用两级名称指示引用表或父表。包括一个 ON UPDATE 操作和一个 ON DELETE 操作。*reprt* 表是引用表或父表，*stock* 表是子表。每个表中的 reprt 列通过外键约束链接。

![](img/7f8c1489153dfbbd285318e55a852e80_291_0.png)

当引用表列中的值被更新或删除时，有几个与链接列中的操作相关的选项。这些引用操作维护了链接列中数据的完整性。

- RESTRICT：如果引用表或父表列中的值出现在子表的一行或多行的链接列中，则不能删除或更改该值。
- SET NULL：如果引用表或父表中的值被删除或修改，子表中链接列中的匹配值将更改为 NULL。
- CASCADE：对引用表或父表中值的更改将应用于子表中链接列的每个匹配值。此选项仅适用于 SAS Version 8 及更高版本中的 UPDATE 语句。

上述外键约束中讨论的 CASCADE 选项用于在引用表或父表中的键值使用 UPDATE 语句修改时，调整子表。如果引用表中的键值被删除，并且 SET NULL 选项生效，则子表中所有匹配的条目都设为 null。这样，两个表始终同步。

