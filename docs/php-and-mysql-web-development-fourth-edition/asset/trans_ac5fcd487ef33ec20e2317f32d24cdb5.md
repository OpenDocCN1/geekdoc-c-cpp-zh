

### unsigned long *长度

指向一个变量的指针，该变量指示传输的数据值的字节数。类似于 buffer_length，此成员仅需为字符串类型和输出 BIT 值设置。对于数值和时间类型，长度由数据类型确定。

对于输入，应将所指向的变量设置为指示要发送到服务器的字节数。

对于输出，所指向的变量将由 mysql_stmt_fetch() 设置，该函数的返回值决定如何解释变量值。如果 mysql_stmt_fetch() 返回 0（成功），*长度 是返回的数据值的实际长度。如果 mysql_stmt_fetch() 返回 MYSQL_DATA_TRUNCATED，*长度 是如果未发生截断时该值应有的长度，实际长度是 *长度 和 buffer_length 中的较小值。

### my_bool *是否为空

指向一个变量的指针，该变量指示数据值是否对应 NULL 值。

对于输入，应将所指向的变量设置为 true 或 false，以指示发送到服务器的值是 NULL 还是 NOT NULL。特殊情况：如果绑定到此参数的值永远不会为 NULL，可以将 is_null 设置为零，而不是 my_bool 变量的地址。如果该值始终为 NULL，请将 buffer_type 设置为 MYSQL_TYPE_NULL，其他 MYSQL_BIND 成员无关紧要。

对于输出，所指向的变量将被设置为 true 或 false，以指示服务器返回的值是 NULL 还是 NOT NULL。

### my_bool is_unsigned

一个标志，用于指示 buffer 所指向的变量是否为无符号 C 变量，适用于输入和输出。此成员仅需用于可以是无符号的 C 数据类型（char 和整数类型）。is_unsigned 适用于绑定到 MYSQL_BIND 结构的 C 变量，而不适用于服务器端的 SQL 值。客户端库使用 is_unsigned 来确定 C 值和 SQL 值之间是否必须进行符号转换。

### my_bool *错误

对于输出，这是一个指向变量的指针，用于指示获取的值是否未发生截断。获取一行后，如果没有错误，所指向的变量为 false；如果发生了数据截断（例如数值超出范围或字符串值过长），则为 true。截断检查默认启用，但可以通过使用 MYSQL_REPORT_DATA_TRUNCATION 选项调用 mysql_options() 来控制。

error 成员是在 MySQL 5.0.3 中引入的。

表 G.4 显示了用于从服务器发送数据值的 C 语言变量应使用的 buffer_type 值。如果变量是无符号的，还应将 is_unsigned 值设置为 true。如果服务器端的 SQL 变量具有表中显示的数据类型，则输入值可以无需转换地使用。例如，如果使用 short int 为 SMALLINT 提供值，则无需进行转换。如果 short int 为 DECIMAL 提供值，则会进行转换。

| 输入 C 变量类型 | buffer_type 值 | 兼容的 SQL 值类型 |
| :--- | :--- | :--- |
| signed char | MYSQL_TYPE_TINY | TINYINT |
| short int | MYSQL_TYPE_SHORT | SMALLINT |
| int | MYSQL_TYPE_LONG | INT |
| long long int | MYSQL_TYPE_LONGLONG | BIGINT |
| float | MYSQL_TYPE_FLOAT | FLOAT |
| double | MYSQL_TYPE_DOUBLE | DOUBLE |
| MYSQL_TIME | MYSQL_TYPE_TIME | TIME |
| MYSQL_TIME | MYSQL_TYPE_DATE | DATE |
| MYSQL_TIME | MYSQL_TYPE_DATETIME | DATETIME |
| MYSQL_TIME | MYSQL_TYPE_TIMESTAMP | TIMESTAMP |
| char[] | MYSQL_TYPE_STRING | TEXT, CHAR, VARCHAR |
| char[] | MYSQL_TYPE_BLOB | BLOB, BINARY, VARBINARY |
| | MYSQL_TYPE_NULL | NULL |

MYSQL_TYPE_STRING 和 MYSQL_TYPE_BLOB 分别用于非二进制字符串和二进制字符串。

仅当输入参数始终为 NULL 时才应使用 MYSQL_TYPE_NULL。否则，请将 buffer_type 值设置为其他 MYSQL_TYPE_XXX 值之一，并在每次执行语句时适当设置 is_null 成员，以指示参数是否为 NULL。

表 G.5 显示了用于从服务器接收数据值的 C 语言变量应使用的 buffer_type 值。如果变量是无符号的，还应将 is_unsigned 值设置为 true。如果用于检索值的 C 变量具有表中显示的类型，则从服务器接收的 SQL 值可以无需转换地使用。如果将 SMALLINT 获取到 short int 中，则无需进行转换。如果将其获取到 char[] 中，则该值将转换为字符串形式。

## 表 G.5 输出 MYSQL_BIND buffer_type 值

| 源 SQL 值类型 | buffer_type 值 | 兼容的 C 变量类型 |
| :--- | :--- | :--- |
| TINYINT | MYSQL_TYPE_TINY | signed char |
| SMALLINT | MYSQL_TYPE_SHORT | short int |
| MEDIUMINT | MYSQL_TYPE_INT24 | int |
| INT | MYSQL_TYPE_LONG | int |
| BIGINT | MYSQL_TYPE_LONGLONG | long long int |
| FLOAT | MYSQL_TYPE_FLOAT | float |
| DOUBLE | MYSQL_TYPE_DOUBLE | double |
| DECIMAL | MYSQL_TYPE_NEWDECIMAL | char [] |
| YEAR | MYSQL_TYPE_SHORT | short int |
| TIME | MYSQL_TYPE_TIME | MYSQL_TIME |
| DATE | MYSQL_TYPE_DATE | MYSQL_TIME |
| DATETIME | MYSQL_TYPE_DATETIME | MYSQL_TIME |
| TIMESTAMP | MYSQL_TYPE_TIMESTAMP | MYSQL_TIME |
| CHAR, BINARY | MYSQL_TYPE_STRING | char [] |
| VARCHAR, VARBINARY | MYSQL_TYPE_VAR_STRING | char [] |
| TINYBLOB, TINYTEXT | MYSQL_TYPE_TINY_BLOB | char [] |
| BLOB, TEXT | MYSQL_TYPE_BLOB | char [] |
| MEDIUMBLOB, MEDIUMTEXT | MYSQL_TYPE_MEDIUM_BLOB | char [] |
| LONGBLOB, LONGTEXT | MYSQL_TYPE_LONG_BLOB | char [] |
| BIT | MYSQL_TYPE_BIT | char [] |

默认情况下，DECIMAL 和 BIT 值作为字符串返回。如果指定 char [] 变量来接收 DECIMAL 值，则会获取该数值的字符串表示形式。如果改为指定数值变量，则字符串将转换为数值形式。如果要以数字形式接收 BIT 值，请在查询中将其强制转换为数值形式（例如，SELECT my_bit+val0 ...），并将整数变量绑定到 MYSQL_BIND 结构。

要区分非二进制字符串列和二进制字符串列，请使用 mysql_stmt_result_metadata() 获取结果集元数据并检查列的 charsetnr 成员。值为 63 表示二进制字符串；其他任何值均表示非二进制字符串。

### MYSQL_TIME

此结构用于向服务器发送时间值或从服务器接收时间值。要将 MYSQL_TIME 结构与 MYSQL_BIND 结构关联，请将 MYSQL_BIND 的 buffer 成员设置为 MYSQL_TIME 变量的地址。

MYSQL_TIME 用于 DATETIME、TIMESTAMP、DATE 和 TIME 类型，但不适用于给定类型的结构成员将被忽略。例如，month、year 和 day 成员不适用于 TIME 值，hour、minute 和 second 成员不适用于 DATE 值。

MYSQL_TIME 结构包含多个成员，但只有其中一些应被视为公共成员。公共成员如下所示：

```
typedef struct st_mysql_time
{
  unsigned int  year;
  unsigned int  month;
  unsigned int  day;
  unsigned int  hour;
  unsigned int  minute;
  unsigned int  second;
  unsigned int  second_part;
  my_bool       neg;
  ...
} MYSQL_TIME;
```

成员用法如下：

- year、month、day
  包含日期部分的时间值的年、月、日部分。
- hour、minute、second、second_part
  包含时间部分的时间值的小时、分钟、秒和秒小数部分。
- neg
  一个标志，用于指示 MYSQL_TIME 结构中包含的时间值是否为负数。

## G.2.3 访问器宏

mysql.h 包含一些宏，可让你更方便地测试 MYSQL_FIELD 成员。IS_NUM() 测试 type 成员；此处列出的其他宏测试 flags 成员。

- 如果列中的值具有数值类型，IS_NUM() 为 true（非零）：
  if (IS_NUM (field->type))
    printf ("Field %s is numeric\n", field->name);
- 如果列是 PRIMARY KEY 的一部分，IS_PRI_KEY() 为 true：
  if (IS_PRI_KEY (field->flags))
    printf ("Field %s is part of primary key\n", field->name);

