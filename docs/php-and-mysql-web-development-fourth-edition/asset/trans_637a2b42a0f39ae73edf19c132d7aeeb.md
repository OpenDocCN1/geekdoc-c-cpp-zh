

mysql_client.h 列出了前面列表中除外的其他 CLIENT_XXX 值，但这些值要么未使用，要么仅供内部使用，因此客户端程序不应在 flags 值中指定它们。

- `mysql_select_db`

```c
mysql_select_db (MYSQL *com, const char *db_name);
```

将名为 db_name 的数据库选为默认数据库，它将成为不包含显式数据库选择器的表引用的默认数据库。如果您没有权限访问该数据库，mysql_select_db() 将失败。

mysql_select_db() 在连接过程中更改数据库时最有用。通常，您会在调用 mysql_real_connect() 时指定要使用的初始数据库，这比连接后调用 mysql_select_db() 更快。

mysql_select_db() 成功时返回零，失败时返回非零。

- `mysql_set_character_set`

```c
mysql_set_character_set (MYSQL *com, const char *cs_name);
```

设置连接的默认字符集（仿佛已执行了 SET NAMES 语句）。cs_name 指向包含字符集名称的字符串。

mysql_set_character_set() 成功时返回零，失败时返回非零。

此例程在 MySQL 5.0.7 中引入。

- `mysql_ssl_set`

```c
mysql_ssl_set (MYSQL *conn,
const char *key,
const char *cert,
const char *ca,
const char *capath,
const char *cipher);
```

此函数用于设置到 MySQL 服务器的安全 SSL 连接。如果客户端库未编译 SSL 支持，mysql_ssl_set() 不执行任何操作。否则，它会设置在调用 mysql_real_connect() 时建立加密连接所需的信息。（换句话说，要设置安全连接，请先调用 mysql_ssl_set()，然后再调用 mysql_real_connect()。）mysql_ssl_set() 始终返回 0；任何 SSL 设置错误都会在调用 mysql_real_connect() 时导致错误。key 是密钥文件的路径。cert 是证书文件的路径。ca 是证书颁发机构文件的路径。capath 是用于证书验证的受信任证书目录的路径。cipher 是列出要使用的加密算法或加密算法的字符串。任何未使用的参数都可以传递为 NULL。

有关如何编写可使用安全连接的客户端的示例，请参见第 7.6 节，“编写包含 SSL 支持的客户端”。

mysql_ssl_set() 需要事先进行一些额外的 MySQL 配置。有关必要的背景信息，请参见第 13.3 节，“设置安全连接”。

## G.3.3 错误报告例程

本节中的函数使您能够确定并报告错误的原因。可能的错误代码和消息列在 errmsg.h、mysqld_error.h 和 sql_state.h MySQL 头文件中。

- `unsigned int mysql_errno (MYSQL *conn);`

返回最近调用的返回状态的客户端库例程的错误代码。如果未发生错误，错误代码为零；否则为非零。

```c
if (mysql_errno(conn) == 0)
    printf("Everything is okay\n");
else
    printf("Something is wrong\n");
```

- `const char * mysql_error (MYSQL *conn);`

返回一个以空字符结尾的字符串，其中包含最近调用的返回状态的客户端库例程的错误消息。如果未发生错误，返回值为空字符串（即长度为零的字符串 ""，而非 NULL 指针）。虽然通常您会在已知发生错误后调用 mysql_error()，但返回值本身可用于检测错误的发生：

```c
const char *err = mysql_error(conn);
if (err[0] == '\0')
    /* empty string? */
    printf("Everything is okay\n");
else
    printf("Something is wrong\n");
```

- `const char * mysql_sqlstate (MYSQL *conn);`

返回一个以空字符结尾的字符串，其中包含最近调用的返回状态的客户端库例程的 SQLSTATE 错误代码。该代码是一个五字符字符串。SQLSTATE 值取自 ANSI SQL 和 ODBC 标准。值 "00000" 表示“无错误”。值 "HY000" 表示“一般错误”。此值用于那些尚未分配更具体 SQLSTATE 代码的 MySQL 错误。

```c
if (strcmp (mysql_sqlstate (conn), "00000") == 0)
    printf ("Everything is okay\n");
else
    printf ("Something is wrong\n");
```

## G.3.4 语句构建和执行例程

本节中的函数使您能够向服务器发送 SQL 语句。mysql_hex_string() 和 mysql_real_escape_string() 通过对需要特殊处理的字符进行编码，帮助您构建语句。除非您已按第 G.3.8 节“多结果集例程”中所述启用多语句执行，否则发送到服务器执行的每个字符串必须由单个 SQL 语句组成，且不应以分号字符（“;”）或 \g 序列结尾。“;”和 \g 是 mysql 客户端程序的约定，而非 C 客户端库的约定。

- `unsigned long mysql_hex_string (char *to_str, const char *from_str, unsigned long from_len);`

对可能包含特殊字符的字符串进行编码，以便其可用于 SQL 语句。

要编码的缓冲区以计数字符串形式指定。from_str 指向缓冲区，from_len 指示其中的字节数。mysql_hex_string() 使用两个十六进制数字对缓冲区中的每个字符进行编码，将编码结果写入 to_str 指向的缓冲区，并添加一个终止空字节。to_str 必须指向一个现有缓冲区，其长度至少为 (from_len*2)+1 字节。

mysql_hex_string() 返回编码后字符串的长度，不包括终止空字节。

示例如下：

```c
to_len = mysql_hex_string (to_str, "\0\a\b\f\r\n\t\v\\032", 7);
printf ("to_len = %d, to_str = %s\n", to_len, to_str);
```

该示例生成以下输出：

```
to_len = 14, to_str = 005C27220A0D1A
```

mysql_hex_string() 返回的编码字符串不包含内部空字节，但以空字符结尾，因此您可以将其与 strlen() 或 strcat() 等函数一起使用。请注意，结果值本身作为 SQL 语句中的十六进制常量不合法。要构建合法常量，您应在开头添加“0x”，或在开头添加“x”并在结尾添加“’”。

- `int mysql_query (MYSQL *conn, const char *stmt_str);`

给定以空字符结尾的字符串形式指定的 SQL 语句，`mysql_query()` 将该语句发送到服务器以执行。该字符串不应包含二进制数据；特别是，它不应包含空字节，因为 `mysql_query()` 会将第一个空字节解释为语句的结束。如果您的语句确实包含二进制数据，请改用 `mysql_real_query()`。`mysql_real_query()` 比 `mysql_query()` 稍快。

`mysql_query()` 成功时返回零，失败时返回非零。成功的语句是指服务器接受为合法且无错误执行的语句。成功与受影响或返回的行数无关。

- `unsigned long mysql_real_escape_string (MYSQL *conn, char *to_str, const char *from_str, unsigned long from_len);`

对可能包含特殊字符的字符串进行编码，以便其可用于 SQL 语句，并在执行编码时考虑当前字符集。表 G.7 列出了被视为特殊字符的字符及其编码方式。（请注意，该列表不包括 SQL 模式字符 '%' 和 '_'。）

MySQL 本身要求在字符串中转义的唯一字符是反斜杠和包围字符串的引号字符（`'` 或 `"`）。`mysql_real_escape_string()` 转义其他字符，以生成在日志文件中更易于读取和处理的字符串。

### 表 G.7 mysql_real_escape_string() 字符编码

| 特殊字符 | 编码 |
| :--- | :--- |
| NUL（零值字节） | \0（反斜杠\零） |
| 反斜杠 | \\（反斜杠\反斜杠） |
| 单引号 | \'（反斜杠\单引号） |
| 双引号 | \"（反斜杠\双引号） |
| 换行 | \n（反斜杠\n） |
| 回车 | \r（反斜杠\r） |
| 控制+Z | \Z（反斜杠\Z） |

