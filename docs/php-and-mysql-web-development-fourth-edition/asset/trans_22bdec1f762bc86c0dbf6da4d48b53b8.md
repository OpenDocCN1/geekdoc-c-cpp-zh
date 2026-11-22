

mysql_config 实用程序提供了一种简便的方法，用于确定编译所需的头文件目录或链接所需的库标志。按如下方式调用它，以找出适合您系统的标志。

- 编译标志：
- mysql_config --include
- -I'/usr/local/mysql/include/mysql'

- 链接客户端程序的标志：
- mysql_config --libs
- -L'/usr/local/mysql/lib/mysql' -lmysqlclient -lz -lcrypt -lnsl -lm

- 链接嵌入式服务器的标志：
- mysql_config --libmysqld-libs
- -L'/usr/local/mysql/lib/mysql' -lmysqld -lz -lcrypt -lnsl -lm

显示的输出仅作示例，但您的系统上可能会有所不同。

## G.2 C API 数据类型

MySQL 客户端库的数据类型旨在表示您在与服务器会话过程中所处理的各种信息。有用于连接本身的类型、用于查询结果的类型、用于结果中行的类型，以及用于元数据（关于构成结果的列的描述性信息）的类型。在以下讨论中，“列”和“字段”这两个术语是同义词。

### G.2.1 标量数据类型

MySQL 的标量数据类型表示诸如非常大的整数、布尔值以及字段或行偏移量等值。

- my_bool

布尔类型，用于 mysql_change_user() 和 mysql_thread_init() 的返回值。

- my_ulonglong

长整型，用于返回行计数或其他可能很大的数字的函数的返回值，例如 mysql_affected_rows()、mysql_num_rows() 和 mysql_insert_id()。要打印 my_ulonglong 值，请将其强制转换为 unsigned long 并使用 %lu 格式。例如：

```
printf ("Row count = %lu\n", (unsigned long) mysql_affected_rows(conn));
```

如果不这样做，在某些系统上该值将无法正确打印，因为 printf() 没有打印 long long 值的标准。但是，如果要打印的值可能实际上超过 unsigned long 允许的最大值（2^32-1），%lu 也无效。您需要查看 printf() 文档，了解是否有特定于实现的打印值的方法。例如，可能可用 %llu 格式说明符。

- MYSQL_FIELD_OFFSET
  此数据类型由 mysql_field_seek() 和 mysql_field_tell() 等函数使用，用于表示当前结果集中 MYSQL_FIELD 结构集合内的偏移量。

- MYSQL_ROW_OFFSET
  此数据类型由 mysql_row_seek() 和 mysql_row_tell() 等函数使用，用于表示当前结果集中行集合内的偏移量。

### G.2.2 非标量数据类型

MySQL 的非标量类型表示结构或数组。任何 MYSQL、MYSQL_RES 或 MYSQL_STMT 结构的实例都应被视为“黑盒”。也就是说，您应仅引用结构本身，而不引用结构内的成员。MYSQL_ROW、MYSQL_FIELD、MYSQL_BIND 和 MYSQL_TIME 类型没有相同的限制。这些结构中的每一个都具有您可以自由访问的成员，以获取查询返回的数据和元数据。MYSQL_BIND 和 MYSQL_TIME 结构也同时用于向服务器传输数据和从服务器接收结果。

- MYSQL
  主要的客户端库类型是 MYSQL 结构，用于连接处理程序。处理程序包含与服务器连接状态的信息。要与服务器打开会话，请使用 mysql_init() 初始化 MYSQL 结构，然后将其传递给 mysql_real_connect()。建立连接后，使用处理程序发出 SQL 语句、生成结果集、获取错误信息等等。完成连接后，将处理程序传递给 mysql_close()，之后不应再使用它。

- MYSQL_FIELD
  客户端库使用 MYSQL_FIELD 结构来表示结果集中列的元数据，每个列对应一个结构。集合中 MYSQL_FIELD 结构的数量可以通过调用 mysql_num_fields() 来确定。您可以通过调用 mysql_fetch_field() 来访问连续的字段结构，或使用 mysql_field_tell() 和 mysql_field_seek() 在结构之间前后移动。
  MYSQL_FIELD 结构对于呈现或解释数据行的内容很有用。它如下所示：

```
typedef struct st_mysql_field {
char *name;
char *org_name;
char *table;
char *org_table;
char *db;
char *catalog;
char *def;
unsigned long length;
unsigned long max_length;
unsigned int name_length;
unsigned int org_name_length;
unsigned int table_length;
unsigned int org_table_length;
unsigned int db_length;
unsigned int catalog_length;
unsigned int def_length;
unsigned int flags;
unsigned int decimals;
unsigned int charsetnr;
enum enum_field_types type;
} MYSQL_FIELD;
```

MYSQL_FIELD 结构成员的含义如下：

- **char *name**
  列名，以空字符结尾的字符串形式。对于作为表达式结果计算的列，name 是该表达式的字符串形式。如果给列或表达式指定了别名，name 就是别名。例如，以下查询的列值分别为 "mycol"、"4*(mycol+1)"、"mc" 和 "myexpr"：
  SELECT mycol, 4*(mycol+1), mycol AS mc, 4*(mycol+1) AS myexpr ...

- **char *org_name**
  此成员类似于 name，但忽略列别名。也就是说，org_name 表示原始列名。对于作为表达式结果计算的列，org_name 是空字符串。

- **char *table**
  列所属表的名称，以空字符结尾的字符串形式。对于从视图中选择的列，table 是视图名称。如果表或视图被指定了别名，table 就是别名。对于作为表达式结果计算的列，table 是空字符串。例如，如果您发出如下查询，第一列的表名是 mytbl，而第二列的表名是空字符串：
  SELECT mycol, mycol+0 FROM mytbl ...

- **char *org_table**
  此成员类似于 table，但忽略表别名。也就是说，org_table 表示原始表名。对于从视图中选择的列，table 是基础表名。对于作为表达式结果计算的列，org_table 是空字符串。

- **char *db**
  包含该列的表所在的数据库，以空字符结尾的字符串形式。对于作为表达式结果计算的列，db 是空字符串。

- **char *catalog**
  目录名称。当前，此值始终为 "def"。

- **char *def**
  列的默认值，以空字符结尾的字符串形式。MYSQL_FIELD 结构的此成员仅在通过调用 mysql_list_fields()（已弃用的函数）获得的结果集中设置，否则为 NULL。表列的默认值也可以通过执行 DESCRIBE tbl_name 或 SHOW COLUMNS FROM tbl_name 语句并检查结果集来获取。

- **unsigned long length**
  列的长度，如用于创建表的 CREATE TABLE 语句中所指定。对于作为表达式结果计算的列，长度由表达式中的元素确定。

- **unsigned long max_length**
  结果集中实际存在的最长列值的长度。例如，如果结果集中的字符串列包含值 "Bill"、"Jack" 和 "Beverly"，则该列的 max_length 值将为 9。结果集值作为字符串返回，因此此长度指的是结果中值的最长字符串表示形式，即使对于非字符串列也是如此。因为 max_length 值只能在所有行都被查看后才能确定，所以它仅对于使用 mysql_store_result() 创建的结果集有意义（对于使用 mysql_use_result() 创建的结果集，max_length 为 0）。

- **unsigned int name_length, org_name_length, table_length, org_table_length, db_length, catalog_length, def_length**
  分别表示 name、org_name、table、org_table、db、catalog 和 def 成员的长度。

- **unsigned int flags**
  flags 成员指定列的属性。在 flags 值中，属性由单个位表示，可以通过

