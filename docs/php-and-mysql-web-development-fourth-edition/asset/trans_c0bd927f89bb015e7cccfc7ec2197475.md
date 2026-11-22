

- $str = $dbh->quote ($value [, $data_type]);

处理字符串以执行 SQL 中特殊字符的引用和转义。生成的字符串可用作语句中的数据值，在执行语句时不会导致语法错误。例如，字符串 `It's happy` 将作为 `'It\'s happy'` 返回。如果 `$value` 是 `undef`，则将其作为文字单词 `NULL` 返回。请注意，返回值根据需要包含周围的引号字符，因此在将值插入语句字符串时不应在其周围添加额外的引号。

不要将 `quote()` 与打算使用占位符插入语句的值一起使用。DBI 会自动引用此类值。

`$data_type` 参数通常不是必需的，因为 MySQL 会根据需要将语句中的字符串值转换为其他数据类型。`$data_type` 可指定为提示，指示某个值属于特定类型。例如，`DBI::SQL_INTEGER` 表示 `$value` 表示一个整数。

- $str = $dbh->quote_identifier ($name1, $name2, ... [, \%attr ]);

将给定名称视为标识符，并将其作为带引号的标识符返回。例如，`abc` 变为 `` `abc` ``，`a'c` 变为 `` `a''c` ``。如果指定多个参数，`quote_identifier()` 会对每个参数加引号，并用句点将它们连接起来。这使得可以构建带引号的限定标识符。例如，`quote_identifier( 'db', 'tbl', 'col' )` 变为 `` `db`.`tbl`.`col` ``。

`quote_identifier()` 与 `quote()` 具有相同的功能，但适用于数据库、表、列、索引和别名等标识符，而不是数据值。此方法对于构建引用包含空格或名称中通常非法的其他字符的标识符的语句很有用。例如，名为 `my table` 的表不能按以下方式在语句中使用，因为名称包含空格：

SELECT * FROM my table

在 MySQL 中，可以通过将名称用反引号括起来来对其加引号：

SELECT * FROM `my table`

要在 DBI 中构建此语句，请使用 `quote_identifier()`：

$sth = "SELECT * FROM " . $dbh->quote_identifier ('my table');

- $rc = $dbh->rollback ();

如果禁用了 AutoCommit，则回滚当前事务。如果启用了 AutoCommit，则调用 `rollback()` 没有任何效果并导致警告。

- $ary_ref = $dbh->selectall_arrayref ($statement [, \%attr [, @bind_values]]);

结合 prepare()、execute() 和 fetchall_arrayref() 的效果，以执行由 $statement 指定的语句。如果 $statement 是先前准备好的语句的句柄，则省略 prepare() 步骤。$attr 和 @bind_values 参数的含义与 do() 方法类似。

返回值是对数组的引用。数组的每个元素都是对包含结果集中一行值的数组的引用。如果结果集不包含行，则数组为空。

如果发生错误，selectall_arrayref() 返回 undef，除非已经提取了部分结果集。在这种情况下，它返回到该点检索到的行。要确定非 undef 返回值是表示成功还是失败，请检查 $dbh->err() 或 $DBI::err。

- $hash_ref = $dbh->selectall_hashref ($statement, $key_col [, \%attr [, @bind_values]]);

结合 prepare()、execute() 和 fetchall_hashref() 的效果，以执行由 $statement 指定的语句。如果 $statement 是先前准备好的语句的句柄，则省略 prepare() 步骤。$attr 和 @bind_values 参数的含义与 do() 方法相同。

返回值是对哈希的引用，该哈希包含结果集中每行的一个元素。哈希键是由 $key_col 指示的列的值，该列应为语句选择的列名或列号（从 1 开始）。键列中的值应唯一，以避免由于哈希中的键冲突而导致行丢失。如果结果集不包含行，则哈希为空。否则，每个哈希元素的值是对包含结果集中一行的哈希的引用，该哈希由语句选择的列名键入。

如果发生错误，selectall_hashref() 返回 undef，除非已经提取了部分结果集。在这种情况下，它返回到该点检索到的行。要确定非 undef 返回值是表示成功还是失败，请检查 $dbh->err() 或 $DBI::err。

- $ary_ref = $dbh->selectcol_arrayref ($statement, [, \%attr [, @bind_values]]);

结合 prepare()、execute() 和行提取操作的效果，以执行由 $statement 指定的语句。如果 $statement 是先前准备好的语句的句柄，则省略 prepare() 步骤。$attr 和 @bind_values 参数的含义与 do() 方法类似。

返回值是对包含每行第一列的数组的引用。

如果发生错误，selectcol_arrayref() 返回 undef，除非已经提取了部分结果集。在这种情况下，它返回到该点检索到的行。要确定非 undef 返回值是表示成功还是失败，请检查 $dbh->err() 或 $DBI::err。

- $row_ary = $dbh->selectrow_array ($statement [, \%attr [, @bind_values]]);

结合 prepare()、execute() 和 fetchrow_array() 的效果，以执行由 $statement 指定的语句。如果 $statement 是先前准备好的语句的句柄，则省略 prepare() 步骤。$attr 和 @bind_values 参数的含义与 do() 方法相同。

在列表上下文中调用时，selectrow_array() 返回表示结果集中第一行值的数组，或者如果未返回行或发生错误，则返回空数组。在标量上下文中，selectrow_array() 返回数组的一个元素，或者如果未返回行或发生错误，则返回 undef。返回哪个元素是未定义的；有关此行为的说明，请参见 fetchrow_array() 条目。

要在列表上下文中区分无行和错误，请检查 $sth->err() 或 $DBI::err。值为零表示未返回行。但是，在没有错误的情况下，标量上下文中的 undef 值可能表示 NULL 列值或未返回行。

- $ary_ref = $dbh->selectrow_arrayref ($statement [, \%attr [, @bind_values]]);

结合 prepare()、execute() 和 fetchrow_arrayref() 的效果，以执行由 $statement 指定的语句。如果 $statement 是先前准备好的语句的句柄，则省略 prepare() 步骤。$attr 和 @bind_values 参数的含义与 do() 方法相同。

返回值是对包含结果集中第一行值的数组的引用，如果发生错误，则为 undef。

- $hash_ref = $dbh->selectrow_hashref ($statement [, \%attr [, @bind_values]]);

结合 prepare()、execute() 和 fetchrow_hashref() 的效果，以执行由 $statement 指定的语句。如果 $statement 是先前准备好的语句的句柄，则省略 prepare() 步骤。$attr 和 @bind_values 参数的含义与 do() 方法相同。

返回值是对包含结果集中第一行的哈希的引用，如果发生错误，则为 undef。哈希元素由语句选择的列名键入。

DBI 的近期版本中出现了一些用于获取数据库和表元数据的其他数据库句柄方法。这些方法包括 column_info()、foreign_key_info()、last_insert_id()、primary_key()、primary_key_info()、statistics_info()、table_info()、tables()、type_info() 和 type_info_all()。有关更多信息，请参阅 DBI 文档：

```
% perldoc DBI
```

这些方法的支持级别因驱动程序而异，其中一些是实验性的。对于 MySQL，您应该使用您的 DBD::mysql 版本尝试它们，以查看哪些已实现以及可以获取哪些信息。

## H.2.3 语句句柄方法

本节中的方法通过语句句柄调用，您可以通过调用 prepare() 或 prepare_cached() 等方法获取该句柄。

- $rc = $sth->bind_col ($col_num, \$var);

将 SELECT 语句中的给定输出列绑定到 Perl 变量，该变量应作为引用传递。$col_num 必须在 1 到语句选择的列数之间。每次提取一行时，变量都会由列值自动更新。

bind_col() 应在 execute() 之后、提取行之前调用。

如果列号不在 1 到语句选择的列数之间，bind_col() 返回 false。

- $rc = $sth->bind_columns (\@var1, \@var2, ...);

将变量列表绑定到准备好的 SELECT 语句返回的列。请参见 bind_col() 方法的说明。与 bind_col() 类似，bind_columns() 应在 execute() 之后、提取行之前调用。

如果参数数量与语句选择的列数不匹配，bind_columns() 返回 false。

- $rv = $sth->bind_param ($n, $value, [\%attr]);

- $rv = $sth->bind_param ($n, $value, [bind_type]);

将值绑定到语句字符串中的占位符，以便在将语句发送到服务器时包含该值。占位符由语句字符串中的 "?" 字符表示。此方法应在 prepare() 之后、execute() 之前调用。

