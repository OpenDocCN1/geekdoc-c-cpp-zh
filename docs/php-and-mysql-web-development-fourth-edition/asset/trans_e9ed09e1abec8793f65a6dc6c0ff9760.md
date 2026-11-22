

- Unicode 支持由 utf8 和 ucs2 字符集提供，MySQL 6.0.4 及更高版本还提供其他字符集。
- 可以在服务器、数据库、表、列和字符串常量级别指定字符集：
  - 服务器有一个默认字符集。
  - CREATE DATABASE 允许你分配数据库字符集，ALTER DATABASE 允许你更改它。
  - CREATE TABLE 和 ALTER TABLE 具有用于表级和列级字符集分配的子句。（详情见第 3 章。）
  - 字符串常量的字符集由上下文确定，也可以显式指定。
  - 提供了函数和运算符，用于将单个值从一个字符集转换为另一个字符集，或确定值的字符集。同样，COLLATE 运算符可用于更改字符串的排序规则，COLLATION() 函数返回字符串的排序规则。
  - SHOW 语句和 INFORMATION_SCHEMA 表提供有关可用字符集和排序规则的信息。
  - 当你更改索引字符列的排序规则时，服务器会自动重新排序索引。

你不能在字符串中混合使用字符集，也不能为给定列的不同行使用不同的字符集。但是，通过使用 Unicode 字符集（在单个编码中表示多种语言的字符），你可能能够实现所需的多语言支持。

## 2.4.1 指定字符集

字符集和排序规则的分配可以在多个级别进行，从服务器使用的默认值到单个字符串使用的字符集。

服务器的默认字符集和排序规则在编译时内置。你可以在服务器启动时通过使用 --character-set-server 和 --collation-server 选项覆盖它们，或在运行时通过设置 character_set_server 和 collation_server 系统变量来覆盖它们。如果只指定字符集，则其默认排序规则成为服务器的默认排序规则。如果指定排序规则，则它必须与字符集兼容。（如果排序规则的名称以字符集名称开头，则该排序规则与字符集兼容。例如，utf8_danish_ci 与 utf8 兼容，但不与 latin1 兼容。）

在创建数据库和表的 SQL 语句中，使用两个子句来指定数据库、表和列的字符集和排序规则值：

```
CHARACTER SET charset
COLLATE collation
```

CHARSET 可用作 CHARACTER SET 的同义词。charset 是服务器支持的字符集的名称，collation 是该字符集的排序规则之一的名称。这些子句可以一起指定，也可以分别指定。如果两者都给出，排序规则名称必须与字符集兼容。如果只给出 CHARACTER SET，则使用其默认排序规则。如果只给出 COLLATE，则字符集隐含在字符集名称的第一部分中。这些规则在多个级别适用：

- 要在创建数据库时指定默认字符集和排序规则，请使用此语句：

```
CREATE DATABASE db_name CHARACTER SET charset COLLATE collation;
```

如果未给出字符集或排序规则，则数据库使用服务器默认值。

- 要在创建表时指定默认字符集和排序规则，请在创建表时使用 CHARACTER SET 和 COLLATE 表选项：

```
CREATE TABLE tbl_name (...) CHARACTER SET charset COLLATE collation;
```

如果未给出字符集或排序规则，则表使用数据库默认值。

- 表中的列可以使用 CHARACTER SET 和 COLLATE 属性显式分配字符集和排序规则。例如：

```
c CHAR(10) CHARACTER SET charset COLLATE collation
```

如果未给出字符集或排序规则，则列使用表默认值。这些属性适用于 CHAR、VARCHAR、TEXT、ENUM 和 SET 数据类型。

还可以使用 COLLATE 运算符按特定排序规则对字符串值进行排序。例如，如果 c 是一个排序规则为 latin1_swedish_ci 的 latin1 列，但你想使用西班牙语排序规则对其进行排序，请执行以下操作：

```
SELECT c FROM t ORDER BY c COLLATE latin1_spanish_ci;
```

## 2.4.2 确定字符集可用性和当前设置

要查找可用的字符集和排序规则，请使用这些语句：

```
SHOW CHARACTER SET;
SHOW COLLATION;
```

每个语句都支持 LIKE 子句，可将结果缩小到与模式匹配的字符集或排序规则名称。例如，此语句列出基于 Latin 的字符集：

```
mysql> SHOW CHARACTER SET LIKE 'latin%';
```

| Charset | Description | Default collation | Maxlen |
|---------|-------------|-------------------|--------|
| latin1 | cp1252 西欧 | latin1_swedish_ci | 1 |
| latin2 | ISO 8859-2 中欧 | latin2_general_ci | 1 |
| latin5 | ISO 8859-9 土耳其语 | latin5_turkish_ci | 1 |
| latin7 | ISO 8859-13 波罗的海 | latin7_general_ci | 1 |

此语句列出可用于 utf8 字符集的排序规则（排序规则名称始终以字符集名称开头）：

```
mysql> SHOW COLLATION LIKE 'utf8%';
```

| Collation | Charset | Id | Default | Compiled | Sortlen |
|---|---|---|---|---|---|
| utf8_general_ci | utf8 | 33 | 是 | 是 | 1 |
| utf8_bin | utf8 | 83 | | 是 | 1 |
| utf8_unicode_ci | utf8 | 192 | | 是 | 8 |
| utf8_icelandic_ci | utf8 | 193 | | 是 | 8 |
| utf8_latvian_ci | utf8 | 194 | | 是 | 8 |
| utf8_romanian_ci | utf8 | 195 | | 是 | 8 |
| utf8_slovenian_ci | utf8 | 196 | | 是 | 8 |
| ... | | | | | |

从这些语句的输出可以看出，每个字符集至少有一个排序规则，其中一个是其默认排序规则。

有关可用字符集和排序规则的信息也可在 INFORMATION_SCHEMA 数据库的 CHARACTER_SETS 和 COLLATIONS 表中找到（参见第 2.7 节，“获取数据库元数据”）。

要显示服务器的当前字符集和排序规则设置，请使用 SHOW VARIABLES：

```
mysql> SHOW VARIABLES LIKE 'character_set\_%';
```

| Variable_name | Value |
|---|---|
| character_set_client | latin1 |
| character_set_connection | latin1 |
| character_set_database | latin1 |
| character_set_filesystem | binary |
| character_set_results | latin1 |
| character_set_server | latin1 |
| character_set_system | utf8 |

```
mysql> SHOW VARIABLES LIKE 'collation\_%';
```

| Variable_name | Value |
|---|---|
| collation_connection | latin1_swedish_ci |
| collation_database | latin1_swedish_ci |
| collation_server | latin1_swedish_ci |

这些系统变量中的几个会影响客户端建立连接后与服务器的通信方式。有关详细信息，请参阅第 3.1.2.2 节，“与字符集相关的系统变量”。

## 2.4.3 Unicode 支持

存在如此多字符集的原因之一是，为不同语言开发了不同的字符编码。这带来了几个问题。例如，一种常见于多种语言的字符在不同编码中可能由不同的数值表示。此外，不同语言表示字符所需的字节数不同。latin1 字符集足够小，每个字符都适合一个字节，但日本和中国使用的语言等包含如此多的字符，以至于每个字符需要多个字节。

Unicode 的目标是提供一个统一的字符编码系统，在该系统中，所有语言的字符集都可以以一致的方式表示。

### 2.4.3.1 MySQL 6.0 之前的 Unicode 支持

在 MySQL 6.0.4 之前，Unicode 支持仅包括基本多语言平面 (BMP) 中的字符，该平面限制为 65,536 个字符。不支持 BMP 之外的补充字符。Unicode 功能通过两个字符集提供：

- ucs2 字符集对应于 Unicode UCS-2 编码。它使用两个字节表示每个字符，最高字节在前。此字符集不表示需要超过两个字节的字符。UCS 是 Universal Character Set 的缩写。
- utf8 字符集具有可变长度格式，字符使用一到三个字节表示。它对应于 Unicode UTF-8 编码。UTF 是 Unicode Transformation Format 的缩写。

### 2.4.3.2 MySQL 6.0 及更高版本中的 Unicode 支持

从 MySQL 6.0.4 开始，Unicode 支持包括基本多语言平面之外的补充字符，这有以下影响：

- MySQL 6.0 中未更改 ucs2 字符集。每个字符仍然占用两个字节。但是，有新的 utf16 和 utf32 字符集，它们类似于 ucs2，但支持补充字符。对于 utf16，BMP 字符占用两个字节（与 ucs2 相同），补充字符占用四个字节。对于 utf32，所有字符都占用四个字节。
- 以前，utf8 字符每个需要一到三个字节。在支持补充字符后，utf8 字符每个需要一到四个字节。
- 对于在 MySQL 6.0 之前使用 utf8 字符集创建的数据库和表，它们将在 MySQL 6.0 中显示为使用 utf8mb3 字符集。（例如，

