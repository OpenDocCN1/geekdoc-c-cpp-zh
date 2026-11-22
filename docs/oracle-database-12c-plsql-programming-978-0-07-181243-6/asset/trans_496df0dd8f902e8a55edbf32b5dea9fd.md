

基本的 INSERT 语句要求你在使用之前先查找下一个序列值。你还应该查找联系人表中存储唯一客户的行所映射的替代键列值。对于本示例，假设以下事实：

- 下一个序列值是 1086
- 客户的替代键值是 1009
- 当前日期时间由 SYSDATE 函数返回的值表示
- 返回日期是从今天起的第五行
- 今天添加和更新该行的用户具有主（替代）键值为 1
- 创建和最后更新日期是 SYSDATE 函数返回的值。

INSERT 语句必须包含与数据库目录中的位置数据类型匹配的值列表，或者必须为所有强制列使用覆盖签名。

你现在可以编写以下依赖默认签名的 INSERT 语句：

```sql
SQL> INSERT INTO rental
  2  VALUES
  3  ( 1086
  4  , 1009
  5  , SYSDATE
  6  , TRUNC(SYSDATE + 5)
  7  , 1
  8  , SYSDATE
  9  , 1
  10 , SYSDATE );
```

如果你没有在第 5 行使用 SYSDATE 作为日期时间值，则可以使用以下 Oracle 专有语法手动输入日期时间：

```
5 , TO_DATE('15-APR-2011 12:53:01', 'DD-MON-YYYY HH24:MI:SS')
```

TO_DATE 函数是 Oracle 特有的函数。通用转换函数是 CAST 函数。单独使用 CAST 函数的问题是它无法处理数据库默认值（'DD-MON-RR' 或 'DD-MON-YYYY'）以外的格式掩码。例如，考虑此语法：

```
5 , CAST('15-APR-2011 12:53:02' AS DATE)
```

它会引发以下错误：

```
5 , CAST('15-APR-2011 12:53:02' AS DATE) FROM dual
ERROR at line 1:
ORA-01830: date format picture ends before converting entire input string
```

当你想将此类格式掩码存储为 DATE 数据类型时，实际上需要对其进行双重转换。可用的语法是先将日期时间字符串转换为 TIMESTAMP 数据类型，然后再将 TIMESTAMP 转换为 DATE，如

```
5 , CAST(CAST('15-APR-2011 12:53:02' AS TIMESTAMP) AS DATE)
```

在编写前面的 INSERT 语句之前，你需要运行一些查询来查找这些值。你可以使用以下命令从 Oracle 数据库中的 rental_s1 序列获取下一个值：

```sql
SQL> SELECT rental_s1.nextval FROM dual;
```

这假设了两点，因为序列与表是分离的对象。首先，表的替代键列中的值必须以正确的顺序出现。其次，序列值只作为主键值插入表中一次。

与其使用查找下一个序列值的查询，不如直接在 VALUES 子句中调用 .nextval 伪列。你可以用以下内容替换第 3 行：

```
3 ( rental_s1.nextval
```

.nextval 是一个伪列，它在当前会话中实例化一个序列。在使用 .nextval 伪列调用序列后，你也可以使用 .currval 伪列调用回之前的序列值。

> 注意
> 序列与表是分离的对象，代码确保
> 只有适当的序列映射到正确的表。

假设以下查询将返回单行，你可以将 contact_id 值用作 rental 表中的 customer_id 值：

```sql
SQL> SELECT contact_id
2      FROM contact
3      WHERE last_name = 'Potter'
4      AND first_name = 'Harry';
```

然而，执行这三个步骤是不必要的，因为你可以在 INSERT 语句的 VALUES 子句中调用下一个序列值并查找有效的 customer_id 值。以下 INSERT 语句使用覆盖签名并在第 11 行调用下一个序列值。它还使用标量子查询在第 12 到 15 行查找正确的 customer_id 值。

```sql
SQL> INSERT INTO rental
2      ( rental_id
3      , customer_id
4      , check_out_date
5      , return_date
6      , created_by
7      , creation_date
8      , last_updated_by
9      , last_update_date )
10    VALUES
11    ( rental_s1.nextval
12    ,(SELECT contact_id
13    FROM contact
14    WHERE last_name = 'Potter'
15 AND first_name = 'Harry')
16 , SYSDATE
17 , TRUNC(SYSDATE + 5)
18 , 1
19 , SYSDATE
20 , 3
21 , SYSDATE);
```

当子查询返回两行或更多行，因为 WHERE 子句中的条件未能查找并返回唯一行时，INSERT 语句将失败并显示以下消息：

```
(SELECT contact_id
*
ERROR at line 3:
ORA-01427: single-row subquery returns more than one row
```

事实上，当数据集中有两个或更多“Harry Potter”姓名时，语句可能会失败，因为三列组成了 contact 表的自然键。第三列是 member_id，所有三列都应在标量子查询中限定，以保证其只返回一行数据。

## 处理 Oracle 的大对象—当大对象在表定义中未受非空约束时，Oracle 的大对象会带来一个小问题。执行 INSERT 语句时，必须插入空对象容器或引用。

例如，假设表中有以下三个大对象列：

| 名称 | 可空？ | 类型 |
|---|---|---|
| ITEM_DESC | NOT NULL | CLOB |
| ITEM_ICON | NOT NULL | BLOB |
| ITEM_PHOTO | | BINARY FILE LOB |

item_desc 列使用 CLOB（字符大对象）数据类型，是必填列；例如，它可以存储电影的详细描述。item_icon 列使用 BLOB（二进制大对象）数据类型，也是必填列。它可以存储图形图像。item_photo 列使用二进制文件（外部管理的文件），但幸运的是它允许为空，或者在任何 INSERT 语句中都是可选列。它可以存储 null 或对外部图形图像的引用。

Oracle 提供了两个函数，允许你输入空大对象，两者均在附录 C 中介绍：

```
empty_blob()
empty_clob()
```

虽然你可以在 item_photo 列中插入 null 值，但也可以输入对 Oracle 数据库虚拟目录文件的引用。以下是使用 BFILENAME 函数调用输入有效 BFILE 名称的语法：

```
10 , BFILENAME('VIRTUAL_DIRECTORY_NAME', 'file_name.png')
```

你可以使用 dbms_lob 包中可用的存储过程和函数，将大字符或二进制流插入 BLOB 和 CLOB 数据类型。第 13 章介绍了 dbms_lob 包。

你可以在 VALUES 子句中使用 empty_clob 函数或长度最多为 32,767 字节的字符串文字。当插入长度超过 32,767 字节的字符串时，必须使用 dbms_lob 包。这也会改变 INSERT 语句的性质，并要求你附加 RETURNING INTO 子句。以下是此 Oracle 专有语法的原型：

```
INSERT INTO some_table
([ column1, column2, column3, ...])
VALUES
( value1, value2, value3, ...)
RETURNING column1 INTO local_variable;
```

local_variable 是过程式编程语言的引用。它允许你将字符流插入目标 CLOB 列，或将二进制流插入 BLOB 列。

## 捕获最后一个序列值—有时你会在事务范围内向一系列表中插入数据。在此场景中，一个表获取新的序列值（通过调用 sequence_name.nextval）并将其作为替代主键输入，而另一个表需要该主键的副本以输入外键列。虽然标量子查询可以解决此问题，但 Oracle 提供了 .currval 伪列用于此目的。

演示此行为的步骤需要一个父表和一个子表。父表定义如下：

| 名称 | 可空？ | 类型 |
| :--- | :--- | :--- |
| PARENT_ID | NOT NULL | NUMBER |
| PARENT_NAME | | VARCHAR2(10) |

parent_id 列是父表的主键。你在子表中包含 parent_id 列。在子表中，parent_id 列存储有效主键列值的副本，作为指向父表的外键。

| 名称 | 可空？ | 类型 |
| :--- | :--- | :--- |
| CHILD_ID | NOT NULL | NUMBER |
| PARENT_ID | | NUMBER |
| PARENT_NAME | | VARCHAR2(10) |

## DBA 大对象存储提示

当 CLOB 和 BLOB 列小于 4,000 字节时，它们与行的其余部分一起存储。较大的版本存储在行外，这意味着它们被放置在与相关行其余部分分离的连续空间中。
DBA 通常会为 BLOB 和 CLOB 列的存储指定一个特殊表空间。这一额外步骤很有好处，因为大对象变化频率较低且占用大量存储空间。它们通常也与表中其他事务列采用不同的备份计划。

