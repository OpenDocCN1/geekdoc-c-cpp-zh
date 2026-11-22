

- 如果连接操作需要保持当前目录不受干扰，请在调用 `connect()` 之前保存当前目录路径，然后在连接后使用 `chdir()` 切换回该目录。

以下代码片段展示了如何在要使用选项文件 `C:\my.ini` 时实现此操作。（注意，Windows 路径名中的反斜杠在 Perl 字符串中指定为正斜杠。）

```perl
# save current directory pathname
use Cwd;
my $OrigDir = cwd ();
# change to root dir of drive where file is located
chdir ("C:/") or die "Cannot chdir: $!\n";
# ... etc
my $dsn = "DBI:mysql:sampdb:localhost;mysql_read_default_file=/my.ini";
my $conn_attrs = (RaiseError => 1, PrintError => 0, AutoCommit => 1);
my $dbh = DBI->connect ($dsn, undef, undef, \$conn_attrs);
# change back to original directory
chdir ($OrigDir) or die "Cannot chdir: $!\n";
```

使用选项文件并不会阻止你在 `connect()` 调用中指定连接参数（例如，如果你希望脚本以特定用户身份连接）。在 `connect()` 调用中显式指定的任何主机名、用户名和密码值都将覆盖选项文件中找到的连接参数。例如，你可能希望脚本从命令行解析 --host 和 --user 等选项，如果给出了这些值，则优先于选项文件中找到的任何值。这样做很有用，因为这是标准 MySQL 客户端的行为方式。因此，你的 DBI 脚本将与该行为保持一致。

在本章开发的其余命令行脚本中，我将使用一些标准的连接设置和拆卸代码。我只在这里展示一次，以便在编写脚本时我们可以专注于每个脚本的主体部分：

```perl
#!/usr/bin/perl
use strict;
use warnings;
use DBI;
# parse connection parameters from command line if given
use Getopt::Long;
$Getopt::Long::ignorecase = 0; # options are case sensitive
$Getopt::Long::bundling = 1; # -u name = -u name, not -u -n -a -m -e
# default parameters - all undefined initially
my ($host_name, $password, $port_num, $socket_name, $user_name);

GetOptions (
    # i means an integer value is required after option
    # = means a string value is required after option
    'host|h=s' => \$host_name,
    'password|p=s' => \$password,
    'port|P=i' => $port_num,
    'socket|S=s' => $socket_name,
    'user|u=s' => $user_name,
) or exit (1);

# construct data source
my $dsn = 'DBI:mysql:sampdb';
$dsn .= ';host=$host_name' if $host_name;
$dsn .= ';port=$port_num' if $port_num;
$dsn .= ';mysql_socket=$socket_name' if $socket_name;
$dsn .= ';mysql_read_default_group=client';

# connect to server
my $conn_attrs = (RaiseError => 1, PrintError => 0, AutoCommit => 1);
my $dbh = DBI->connect ($dsn, $user_name, $password, $conn_attrs);
```

这段代码初始化 DBI，在命令行中查找连接参数，然后使用命令行中的参数或在标准选项文件的 [client] 组中找到的参数连接到 MySQL 服务器。如果你在组文件中列出了连接参数，那么在运行使用此代码的脚本时就不必再输入它们了。

每个脚本的最后部分也类似；它只是在退出前终止连接：

```perl
$dbh->disconnect ();
```

当我们进入 Web 编程部分，即第 8.4 节“在 Web 应用程序中使用 DBI”时，我们会稍微修改连接设置代码，但基本思路会相似。

标准 MySQL 客户端和 Getopt 模块处理命令行选项的方式之间有一个不幸的差异。标准客户端具有特殊的选项处理代码，允许密码选项（--password 或 -p）在后面紧跟密码值或不跟密码值的情况下指定，如果未给出值，则会提示输入密码。

使用 Getopt 时，如果你尝试为 --password 和 -p 使密码值变为可选，除非该选项是命令行上的最后一个参数，或者紧跟着另一个选项，否则你无法明确地在没有值的情况下指定该选项。假设你有一个脚本，它期望在选项后跟一个表名参数。如果按以下方式调用脚本，Getopt 会将 mysql 解释为密码值，而不是提示输入密码：

```
% ./myscript.pl -u paul -p mysql
```

为了避免此类问题，刚刚展示的 Perl 框架中的代码要求，如果给出密码选项，则必须指定一个值。

## 8.2.10 调试

要调试运行不正常的 DBI 脚本，通常会使用两种技术，可以单独使用，也可以配合使用。首先，你可以在脚本中到处添加打印语句。这样可以让你按照想要的方式定制调试输出，但你必须手动添加这些语句。其次，你可以使用 DBI 内置的跟踪功能。这更通用、更系统化，并且在你打开它后会自动发生。DBI 跟踪还会显示你无法通过其他方式获得的关于驱动程序操作的信息。

### 8.2.10.1 使用打印语句进行调试

这是一个常见问题：“我有一条语句，使用 mysql 程序执行时没问题，但从我的 DBI 脚本中执行却不行。怎么回事？” 发现 DBI 脚本实际发出的语句与你认为的不同，这并不罕见。如果在执行前打印语句，你可能会惊讶地发现实际发送到服务器的内容。假设你在 mysql 中输入的语句如下所示：

```
mysql> INSERT INTO member (last_name,first_name,expiration)
    -> VALUES('Brown','Marcia','2012-06-03');
```

然后你在 DBI 脚本中尝试同样的操作（当然，省略了结束分号）：

```perl
$last = "Brown";
$first = "Marcia";
$expiration = "2012-06-03";
$stmt = qq{
INSERT INTO member (last_name,first_name,expiration)
VALUES($last,$first,$expiration)
};
$rows = $dbh->do( $stmt );
```

这行不通，尽管它是同一条语句。或者说，真的是这样吗？试着打印它：

```perl
print "$stmt\n";
```

结果如下：

```
INSERT INTO member (last_name,first_name,expiration)
VALUES(Brown,Marcia,2012-06-03)
```

从这个输出中，你可以看出语句完全不一样。VALUES() 列表中的值周围没有引号。一种正确指定语句的方法是如下所示，使用 quote()：

```perl
$last = $dbh->quote( 'Brown' );
$first = $dbh->quote( 'Marcia' );
$expiration = $dbh->quote( '2012-06-03' );
```

```perl
$stmt = qq{
INSERT INTO member (last_name,first_name,expiration)
VALUES($last,$first,$expiration)
};
$rows = $dbh->do( $stmt );
```

或者，你可以使用占位符指定语句，并将要插入的值作为参数传递给 `do()` 方法：

```perl
$last = "Brown";
$first = "Marcia";
$expiration = "2012-06-03";
$stmt = qq{
INSERT INTO member (last_name,first_name,expiration)
VALUES(?,?,?)
};
$rows = $dbh->do( $stmt, undef, $last, $first, $expiration );
```

不幸的是，当你使用后一种方法时，无法通过打印来查看完整语句的样子，因为占位符值在调用 `do()` 之前不会被求值。当你使用占位符时，跟踪可能是一种更有帮助的调试方法。

### 8.2.10.2 使用跟踪进行调试

DBI 提供了一种跟踪机制，生成调试信息以帮助你找出脚本无法正常工作的原因。跟踪级别范围从 0（关闭）到 15（最多信息）。通常，跟踪级别 1 到 4 最有用。例如，级别 2 跟踪会显示你正在执行的语句文本（包括占位符替换的结果）、对 `quote()` 调用的结果等等。这在追踪问题时非常有帮助。

你可以使用 `trace()` 方法在单个脚本中控制跟踪，也可以设置 `DBI_TRACE` 环境变量以影响你运行的所有 DBI 脚本的跟踪。

要使用 `trace()` 调用，请传递一个跟踪级别参数，并可选地传递一个文件名。如果不指定文件名，所有跟踪输出都将发送到 `STDERR`；否则，它将发送到指定的文件。

以下调用设置到 STDERR 的级别 1 跟踪：

```perl
DBI->trace (1);
```

此调用设置到 trace.out 文件的级别 2 跟踪：

```perl
DBI->trace (2, 'trace.out');
```

要禁用跟踪，请指定跟踪级别为零：

```perl
DBI->trace (0);
```

当作为 `DBI->trace()` 调用时，所有 DBI 操作都会被跟踪。为了采取更精细的方法，在单个句柄级别启用跟踪。当你清楚脚本中问题所在的位置，并且不想在大量输出中逐行查找时，这很有用。

