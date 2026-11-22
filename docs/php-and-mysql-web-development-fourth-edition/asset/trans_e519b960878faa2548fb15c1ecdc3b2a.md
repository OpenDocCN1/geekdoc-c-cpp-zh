

}
$STH->{_DIE_} = \&die_handler;
```

以下脚本 dump_members2.pl 说明了当你想要自己检查错误并打印自己的消息时，如何编写脚本。dump_members2.pl 处理与 dump_members.pl 相同的语句，但会显式禁用 PrintError 和 RaiseError，然后测试每个 DBI 调用的结果。当发生错误时，脚本会调用子程序 bail_out() 来打印消息以及 $DBI::err 和 $DBI::errstr 的内容，然后退出。

```
#!/usr/bin/perl
# dump_members2.pl - dump Historical League's membership list

use strict;
use warnings;
use DBI;

# data source name, username, password, connection attributes
my $dsn = "DBI:mysql:sampdb:localhost";
my $user_name = "sampadm";
my $password = "secret";
my %conn_attrs = (RaiseError => 0, PrintError => 0, AutoCommit => 1);

# connect to database
my $dbh = DBI->connect ($dsn, $user_name, $password, \%conn_attrs)
        or bail_out ("Cannot connect to database");

# issue query
my $sth = $dbh->prepare ("SELECT last_name, first_name, suffix, email,"
                        . " street, city, state, zip, phone FROM member ORDER BY last_name")
        or bail_out ("Cannot prepare query");
$sth->execute ()
        or bail_out ("Cannot execute query");

# read and display query result
while (my $ary = $sth->fetchrow_array ())
{
        print join ("\t", @ary), "\n";
}
$DBI::err
        or bail_out ("Error during retrieval");

$dbh->disconnect ()
        or bail_out ("Cannot disconnect from database");

# bail_out() subroutine - print error code and string, and then exit
sub bail_out
{
my $message = shift;
die "$message\nError $DBI::err ($DBI::errstr)\n";
}
```

bail_out() 与我们在第 7 章编写 C 程序时使用的 print_error() 函数类似，不同之处在于 bail_out() 会退出而不是返回给调用者。bail_out() 使你无需每次想要打印错误消息时都写出 $DBI::err 和 $DBI::errstr 的值。此外，通过将错误消息打印封装到子程序中，你可以通过仅修改子程序，在整个脚本中统一更改错误消息的格式。

dump_members2.pl 脚本在行获取循环之后包含一个测试。因为如果在 fetchrow_array() 中发生错误，脚本不会自动退出，因此明智的做法是确定循环是因为结果集已完全读取（正常终止）还是因为发生错误而终止。当然，无论哪种情况循环都会终止，但如果发生错误，脚本的输出将被截断。如果没有错误检查，运行脚本的人根本不知道出了什么问题！如果你要自己检查错误，请务必测试获取循环的结果。

## 8.2.4 处理修改行的语句

与返回行的语句（如 SELECT、DESCRIBE、EXPLAIN 和 SHOW）相比，修改行的语句（如 DELETE、INSERT、REPLACE 和 UPDATE）相对容易处理。要处理非 SELECT 语句，请使用数据库句柄将其传递给 do()。do() 方法在一步中准备并执行语句。例如，要为 Marcia Brown 创建一个到期日为 2012 年 6 月 3 日的新成员条目，可以执行以下操作：

```
$rows = $dbh->do ("INSERT INTO member (last_name,first_name,expiration)" . " VALUES ('Brown', 'Marcia', '2012-06-03')");
```

do() 方法返回受影响的行数，如果出错则返回 undef，如果出于某种原因行数未知，则返回 -1。错误可能出于各种原因发生。（例如，语句可能格式不正确，或者你可能没有权限访问表。）对于非 undef 返回值，要注意没有行受影响的情况。发生这种情况时，do() 不会返回数字 0；相反，它返回字符串 "0E0"。（Perl 的零的科学计数法形式），因此 "0E0" 在数值上下文中求值为 0，但在条件测试中被视为真，以便可以轻松地将其与 undef 区分开来。如果 do() 返回 0，则区分错误发生（undef）和“没有行受影响”情况会更加困难。你可以使用以下任一测试来检查错误：

```
if (!defined $rows)
{
    print "An error occurred\n";
}
if (!defined $rows)
{
    print "An error occurred\n";
}
```

在数值上下文中，"0E0" 求值为 0，因此以下代码将正确打印 $rows 的任何非 undef 值的行数：

```
if (!defined $rows)
{
    print "An error occurred\n";
}
else
{
    $rows += 0; # force conversion to number if value is "0E0"
    print "Number of rows affected: $rows\n";
}
```

你也可以使用带有 %d 格式说明符的 printf() 打印 $rows，以强制进行隐式转换为数字：

```
if (!defined $rows)
{
    print "An error occurred\n";
}
else
{
    printf "Number of rows affected: %d\n", $rows;
}
```

do() 方法等同于使用 prepare() 然后执行 execute()。这意味着，前面的 INSERT 语句可以按以下方式发出，而不是调用 do()：

```
$sth = $dbh->prepare ( "INSERT INTO member (last_name,first_name,expiration) "
    " VALUES('Brown','Marcia','2012-06-03')");
$rows = $sth->execute ();
```

## 8.2.5 处理返回结果集的语句

本节提供了关于执行 SELECT 语句（或其他返回行的类似 SELECT 的语句，如 DESCRIBE、EXPLAIN 和 SHOW）的行获取循环的几个选项的更多信息。它还讨论了如何获取结果中行数的计数、如何处理不需要循环的结果集，以及如何一次性检索整个结果集。

### 8.2.5.1 编写行获取循环

dump_members.pl 脚本使用一系列 DBI 方法检索数据：
prepare() 允许驱动程序预处理语句，execute() 开始执行语句，fetchrow_array() 获取结果集的每一行。
prepare() 和 execute() 是处理任何返回行的语句的相当标准的部分。但是，对于获取行，fetchrow_array() 实际上是几种可用方法中的一种选择（参见表 8.3）。

### 表 8.3 DBI 行获取方法

| 方法名 | 返回值 |
|---|---|
| fetchrow_array() | 行值数组 |
| fetchrow_arrayref() | 行值数组的引用 |
| fetch() | 与 fetchrow_arrayref() 相同 |
| fetchrow_hashref() | 行值哈希的引用，以列名为键 |

以下示例展示了如何使用每种行获取方法。示例遍历结果集的行，并为每一行打印用逗号分隔的列值。在某些情况下，编写代码有更高效的方法，但这些示例是为了说明目的而编写的（以显示访问单个列值的语法），而不是为了效率。

使用 fetchrow_array() 的方法如下：

```
while (my @ary = $sth->fetchrow_array())
{
    my $delim = "";
    for (my $i = 0; $i < @ary; $i++)
    {
        $ary[$i] = "" if !defined($ary[$i]); # NULL value?
        print $delim, $ary[$i];
        $delim = ",";
    }
    print "\n";
}
```

每次调用 fetchrow_array() 都会返回一个行值数组，或者在没有更多行时返回一个空数组。内部循环测试每个列值是否已定义，如果未定义，则将其设置为空字符串。这将 NULL 值（DBI 将其表示为 undef）转换为空字符串。这可能看起来是一个完全多余的操作；毕竟，Perl 对 undef 和空字符串都不打印任何内容。进行测试的原因是，如果在启用警告的情况下运行脚本，Perl 会在你尝试打印 undef 值时发出“使用未初始化的值”警告消息。将 undef 转换为空字符串可以消除警告。你将在本章的其他地方看到类似的结构。

如果你希望为 undef 值打印不同的值，例如字符串 "NULL"，只需稍微更改 if 测试即可：

```
while (my @ary = $sth->fetchrow_array ())
{
    my $delim = "";
    for (my $i = 0; $i < @ary; $i++)
    {
        $ary[$i] = "NULL" if !defined ($ary[$i]); # NULL value?
        print $delim, $ary[$i];
        $delim = ",";
    }
    print "\n";
}
```

使用数组值时，可以通过使用 map 一次性转换所有 undef 数组元素来稍微缩短代码：

```
while (my @ary = $sth->fetchrow_array ())
{
    @ary = map { defined($_) ? $_ : "NULL" } @ary;
    print join (",", @ary), "\n";
}
```

map 使用大括号内的表达式处理数组的每个元素，并返回包含结果值的数组。

将 fetchrow_array() 的返回值赋给数组变量的替代方法是将列值获取到一组标量变量中。这样可以让你使用比 $ary[0]、$ary[1] 等更有意义的变量名。假设你想将成员姓名和电子邮件值检索到变量中。使用 fetchrow_array()，你可以这样选择和获取行：

```
my $sth = $dbh->prepare ( "SELECT last_name, first_name, suffix, email"
    . " FROM member ORDER BY last_name");
$sth->execute ();
while (my ($last_name, $first_name, $suffix, $email)
    = $sth->fetchrow_array ())
{
    # do something with variables
}
```

以这种方式使用变量列表时，必须确保语句选择的列顺序与你获取值的变量顺序匹配。DBI 不知道你的 SELECT 语句中列名的顺序，因此由你正确地分配变量。你还可以在获取行时，使用一个

