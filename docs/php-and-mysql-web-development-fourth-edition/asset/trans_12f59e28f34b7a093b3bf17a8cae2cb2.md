

- 每个占位符必须指定单个值，而不是值列表。例如，当您想要指定多个数据值时，不能准备并执行如下语句：

```
my $sth = $dbh->prepare (qq{
    INSERT INTO member last_name, first_name VALUES(?)
});
$sth->execute ("Adams,Bill,2014-07-19");
```

- 必须分别指定值，并为每个值提供一个占位符：

```
my $sth = $dbh->prepare (qq{
    INSERT INTO member last_name, first_name VALUES(?,?,?)
});
$sth->execute ("Adams","Bill","2014-07-19");
```

- 要将 NULL 指定为占位符值，请使用 undef。

- 占位符和 quote() 仅用于数据值。不要尝试将占位符用于 SELECT 等关键字，或用于数据库、表或列名等标识符。这行不通，因为关键字或标识符会被带引号地放入语句中，导致语句因语法错误而失败。

对于某些数据库引擎，使用占位符除了能提高循环效率外，还能带来另一项性能优势。某些引擎会缓存预处理语句，甚至可能缓存语句执行计划。这样一来，如果服务器后来收到相同的语句，就可以重复使用并更快地处理，而无需承担初始准备开销。语句缓存对复杂的 SELECT 语句尤其有帮助，因为准备语句并生成良好的执行计划可能需要一些时间。占位符能让语句更有机会被缓存，因为它们使语句比直接在语句字符串中嵌入特定数据值所构建的语句更具通用性。

MySQL 不缓存执行计划。MySQL 具有查询缓存，但它是通过缓存查询字符串的结果集来运行的，而不是缓存执行计划。查询缓存在第 5 章“查询优化”中讨论。

默认情况下，MySQL 也不缓存预处理语句。向占位符绑定参数在客户端的 DBD::mysql 模块中进行。然而，C 客户端库实现的二进制协议确实允许在服务器端准备语句，并由服务器处理参数绑定。DBD::mysql 可以利用这一功能。

要启用服务器端预处理语句和参数绑定，只需启用 mysql_server_prepare 选项即可。例如，给定数据库句柄 $dbh，可以这样做：

```
$dbh->{mysql_server_prepare} = 1;
```

要禁用服务器端预处理语句，请将选项设置为 0。

为了获得 mysql_server_prepare 支持，最好使用 DBD::mysql 3.0009 或更高版本，因为在一些早期版本中，此选项的默认值发生了一些变化。

即使您不使用 MySQL 的服务器端功能来处理预处理语句，使用占位符编写语句仍然有益：当您将脚本移植到用于缓存执行计划的数据库引擎时，带有占位符的语句执行效率会比不带占位符的语句更高。

## undef 的谜团

一些像 do() 和 selectrow_array() 这样执行语句字符串的 DBI 方法允许您提供占位符值，以绑定到语句中的任何 "?" 字符。例如，您可以这样更新一行：

```
my $rows = $dbh->do (
    "UPDATE member SET expiration = ? WHERE member_id = ?",
    undef, '2007-01-01', 14 );
```

或者这样获取一行：

```
my $ref = $dbh->selectrow_arrayref (
    "SELECT * FROM member WHERE member_id = ?",
    undef, 14 );
```

请注意，在这两种情况下，占位符值前面都有一个神秘的 undef 参数，看起来什么都不做。之所以存在这个参数，是因为对于允许占位符参数的语句执行方法，这些参数前面还有一个可用于指定语句处理属性的参数。此类属性很少（如果有的话）被使用，但该参数仍然必须存在，因此只需将其指定为 undef 即可。

## 8.2.8 将查询结果绑定到脚本变量

占位符使您能够在语句执行时将值替换到语句字符串中。换句话说，您可以参数化语句的“输入”。DBI 还提供一个相应的输出操作，称为“参数绑定”，它使您能够参数化“输出”，即在获取行时自动将列值检索到变量中，而无需自己为变量赋值。

假设您有一个从 member 表检索名称的查询。您可以指示 DBI 将所选列的值赋给 Perl 变量。当您获取一行时，变量会自动更新为相应的列值，这使得检索非常高效。下面的示例展示了如何将列绑定到变量，然后在获取循环中访问它们：

```
my ($last_name, $first_name, $suffix);
my $sth = $dbh->prepare(qq{
    SELECT last_name, first_name, suffix
    FROM member ORDER BY last_name, first_name
});
$sth->execute ();
$sth->bind_col (1, \$last_name);
$sth->bind_col (2, \$first_name);
$sth->bind_col (3, \$suffix);
print "$last_name, $first_name, $suffix\n" while $sth->fetch ();
```

bind_col() 应在 execute() 之后、获取行之前调用。每次调用都应指定列号以及要与列关联的变量的引用。列号从 1 开始。

作为单独调用 bind_col() 的替代方案，您可以在单次 bind_columns() 调用中传递所有变量引用：

```
my ($last_name, $first_name, $suffix);
my $sth = $dbh->prepare(qq{
    SELECT last_name, first_name, suffix
    FROM MEMBER ORDER BY last_name, first_name
});
$sth->execute ();
$sth->bind_columns (\$last_name, \$first_name, \$suffix);
print "$last_name, $first_name, $suffix\n" while $sth->fetch ();
```

bind_columns() 应在 execute() 之后、获取行之前调用。

## 8.2.9 指定连接参数

建立服务器连接最直接的方法是将所有连接参数作为参数指定给 connect() 方法：

```
my $dsn = "DBI:mysql:db_name:host_name";
my $dbh = DBI->connect ($dsn, user_name, password);
```

如果省略连接参数，DBI 会尝试按以下方式确定要使用的值：

- 如果设置了 DBI_DSN 环境变量且数据源名称（DSN）未定义或为空字符串，则使用该变量。如果设置了 DBI_USER 和 DBI_PASS 环境变量且用户名和密码未定义（但不是空字符串），则使用这些变量。在 Windows 下，如果用户名未定义，则使用 USER 变量。
- 如果省略主机名，DBI 会尝试连接到本地主机。
- 如果为用户名指定 undef 或空字符串，则默认为您的 Unix 登录名。在 Windows 下，用户名默认为 ODBC。
- 如果为密码指定 undef 或空字符串，则不发送密码。

您可以通过将选项追加到字符串的初始部分（每个选项前加分号）来在 DSN 中指定某些选项。例如，您可以使用 mysql_read_default_file 选项来指定选项文件路径名：

```
my $dsn = "DBI:mysql:sampdb;mysql_read_default_file=/home/paul/.my.cnf";
```

当脚本执行时，它将读取指定的文件以获取连接参数。假设 /home/paul/.my.cnf 具有以下内容：

```
[client]
host=localhost
user=sampadm
password=secret
```

在这种情况下，connect() 调用将尝试连接到 localhost 上的 MySQL 服务器，并以用户 sampadm 和密码 secret 进行连接。在 Unix 下，您可以通过参数化文件名来指示脚本使用运行它的人所属的选项文件，如下所示：

```
my $dsn = "DBI:mysql:sampdb;mysql_read_default_file=$ENV{HOME}/.my.cnf";
```

$ENV{HOME} 包含运行脚本的用户的主目录路径名，因此它使用的连接参数将从该用户自己的选项文件中提取。以这种方式编写脚本，就不必将连接参数硬编码到脚本中。

使用 mysql_read_default_file 会导致脚本仅读取指定的选项文件，如果您希望它还在系统范围的选项文件中查找参数（例如 Unix 下的 /etc/my.cnf 或 Windows 下的 C:\my.ini），这可能不理想。要让脚本读取所有标准选项文件以获取连接参数，请改用 mysql_read_default_group。此选项会导致使用 [client] 组中的参数，以及选项值中指定的组中的参数。例如，如果您有特定于 sampdb 相关脚本的选项，可以将它们列在 [sampdb] 组中，然后使用如下的数据源值：

```
my $dsn = "DBI:mysql:sampdb;mysql_read_default_group=sampdb";
```

如果您只想从标准选项文件中读取 [client] 组，请按如下指定选项：

```
my $dsn = "DBI:mysql:sampdb;mysql_read_default_group=client";
```

有关指定数据源字符串选项的更多详细信息，请参阅附录 H（在线）。有关 MySQL 选项文件格式的更多信息，请参阅附录 E“MySQL 程序参考”。

在 Windows 上使用 mysql_read_default_file 唯一的困难是，文件路径名通常以驱动器号和冒号开头。这是一个问题，因为 DBI 将冒号解释为分隔 DSN 字符串各部分的字符。可以绕过此问题，尽管方法很丑陋：

- 1. 使用 chdir() 将位置更改为选项文件所在驱动器的根目录，以便不带驱动器号的路径名将相对于该驱动器进行解释。
- 2. 在 DSN 中将文件名指定为 mysql_read_default_file 选项的值，但不带前导驱动器号或冒号。

