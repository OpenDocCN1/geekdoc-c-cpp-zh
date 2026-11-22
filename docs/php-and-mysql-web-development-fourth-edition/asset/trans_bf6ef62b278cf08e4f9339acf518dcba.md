
直到该点为止发生的所有内容的跟踪输出。例如，如果您在特定的 `SELECT` 查询上遇到问题，可以跟踪与该查询关联的语句句柄：

```
$sth = $dbh->prepare (qq{ SELECT ... }); # create the statement handle
$sth->trace (1); # enable tracing on the statement
$sth->execute ( );
```

如果向任何 `trace()` 调用指定文件名参数，无论是针对整个 DBI 还是单个句柄，所有跟踪输出都将写入该文件。

`TraceLevel` 属性是 `trace()` 方法的替代方案。该属性允许您为给定句柄设置或获取跟踪级别：

```
$dbh->{TraceLevel} = 3; # set database handle trace level
my $cur_lvl = $sth->{TraceLevel}; # get statement handle trace level
```

要全局启用跟踪，使其对运行的所有 DBI 脚本生效，请从 shell 中设置 `DBI_TRACE` 环境变量。语法取决于您使用的 shell：

- 对于 csh 或 tcsh：
  % setenv DBI_TRACE value

- 对于 sh、bash 或 ksh：
  $ export DBI_TRACE=value

- 对于 Windows：
  C:> set DBI_TRACE=value

`value` 的格式对所有 shell 都相同：数字 `n` 用于将跟踪级别 `n` 输出到 STDERR，文件名用于将级别 2 跟踪输出到指定文件，或 `n=file_name` 用于将级别 `n` 跟踪输出到指定文件。以下是一些示例，使用 `tcsh` 语法：

- 将级别 1 跟踪输出到 STDERR：
  % setenv DBI_TRACE 1

- 将级别 1 跟踪输出到文件 trace.out：
  % setenv DBI_TRACE 1=trace.out

- 将级别 2 跟踪输出到文件 trace.out：
  % setenv DBI_TRACE trace.out

使用 `DBI_TRACE` 的好处在于，您可以在不修改脚本的情况下启用 DBI 脚本跟踪。但是，如果从 shell 开启文件跟踪，请务必在解决问题后将其关闭。调试输出会追加到跟踪文件而不会覆盖它，因此如果不小心，文件可能会变得非常大。

在 .cshrc、.tcshrc、.login 或 .profile 等 shell 启动文件中定义 DBI_TRACE 是个非常糟糕的主意！

要针对各种命令解释器关闭 DBI_TRACE，请使用所示的任意命令：

- 对于 csh 或 tcsh：
  ```
  % setenv DBI_TRACE 0
  % unsetenv DBI_TRACE
  ```

- 对于 sh、bash 或 ksh：
  ```
  $ unset DBI_TRACE
  $ export DBI_TRACE=0
  ```

- 对于 Windows：
  ```
  C:> unset DBI_TRACE
  C:> set DBI_TRACE=0
  ```

### 8.2.11 使用结果集元数据

您可以使用 DBI 访问结果集元数据——即关于查询所选行的描述性信息。要获取此信息，请访问生成结果集的查询关联的语句句柄的属性。其中一些是标准 DBI 属性，适用于所有数据库驱动程序（例如 NUM_OF_FIELDS，即结果集中的列数）。其他属性是 MySQL 特有的，由 DBI 的 MySQL 驱动程序 DBD::mysql 提供。这些属性（例如 mysql_max_length，它告诉您每列值的最大宽度）不适用于其他数据库系统。在您使用任何 MySQL 特有属性的程度上，您可能会使脚本无法移植到其他数据库。另一方面，它们可以更轻松地获取所需信息。

您必须在适当的时间请求元数据。通常，在调用 prepare() 和 execute() 之前，SELECT 语句的结果集属性不可用。此外，在使用行获取函数到达结果集末尾或调用 finish() 后，属性可能会失效。

以下示例展示了如何将 MySQL 特有的元数据属性 mysql_max_length 与更通用的属性 NUM_OF_FIELDS（指示结果集中的列数）和 NAME（保存列名）结合使用。我们可以结合这些属性提供的信息来编写一个名为 tabular.pl 的脚本，该脚本以与在交互模式下运行 mysql 客户端程序时获得的相同表格（带边框）样式生成 SELECT 查询的输出。tabular.pl 的主体如下。您可以将 SELECT 语句替换为任何其他语句；输出编写例程与特定语句无关。

```
my $sth = $dbh->prepare(qq{
    SELECT last_name, first_name, suffix, city, state
    FROM president ORDER BY last_name, first_name
}));
$sth->execute (); # attributes should be available after this call

# actual maximum widths of column values in result set
my $wid = @{$sth->{mysql_max_length}};
# number of columns in result set
my $ncols = $sth->{NUM_OF_FIELDS};

# adjust column widths if data values are narrower than column headings
# or than the word "NULL"
for (my $i = 0; $i < $ncols; $i++)
{
    my $name_wid = length ($sth->{NAME}->[$i]);
    $wid[$i] = $name_wid if ($wid[$i] < $name_wid);
    $wid[$i] = 4 if $wid[$i] < 4;
}

# print tabular-format output
print_dashes (\$wid, $ncols);    # row of dashes
print_row ($sth->{NAME}, \$wid, $ncols); # column headings
print_dashes (\$wid, $ncols);    # row of dashes
while (my $ary_ref = $sth->fetchrow_arrayref ())
{
    print_row ($ary_ref, \$wid, $ncols); #row data values
}
print_dashes (\$wid, $ncols);    #row of dashes
```

使用 execute() 启动语句后，我们可以获取所需的元数据。$sth->{NUM_OF_FIELDS} 是一个标量值，指示结果集中有多少列。$sth->{NAME} 和 $sth->{mysql_max_length} 提供列名和每列值的最大宽度。这两个属性的值都是对数组的引用，该数组包含结果集中每列的一个元素，顺序与语句中列名的顺序相同。

其余计算与第 7 章开发的 exec_stmt 程序中使用的计算非常相似。例如，为了避免输出错位，如果列名比列中的任何数据值都宽，我们会向上调整列宽值。

输出函数 print_dashes() 和 print_row() 编写如下。它们也与 exec_stmt 中的相应代码类似：

```
sub print_dashes
{
my $wid_ary_ref = shift; # reference to array of column widths
my $cols = shift;    # number of columns

for (my $i = 0; $i < $cols; $i++)
{
    print '+', '-' x ($wid_ary_ref->[$i]+2);
}
print "+\n";
}

# print row of data. (doesn't right-align numeric columns)
sub print_row
{
    my $sval_ary_ref = shift;    # reference to array of column values
    my $wid_ary_ref = shift;     # reference to array of column widths
    my $cols = shift;            # number of columns

    for (my $i = 0; $i < $cols; $i++)
    {
        print '| ' . $sval_ary_ref->[$i],
          defined($sval_ary_ref->[$i]) ? $sval_ary_ref->[$i] : 'NULL';
    }
    print "|\n";
}
```

tabular.pl 的输出如下：

| 姓氏 | 名字 | 后缀 | 城市 | 州 |
|---|---|---|---|---|
| 亚当斯 | 约翰 | NULL | 布雷恩特里 | 马萨诸塞州 |
| 亚当斯 | 约翰·昆西 | NULL | 布雷恩特里 | 马萨诸塞州 |
| 亚瑟 | 切斯特·A. | NULL | 费尔菲尔德 | 佛蒙特州 |
| 布坎南 | 詹姆斯 | NULL | 默瑟斯堡 | 宾夕法尼亚州 |
| 布什 | 乔治·H.W. | NULL | 米尔顿 | 马萨诸塞州 |
| 布什 | 乔治·W. | NULL | 新黑文 | 康涅狄格州 |
| 卡特 | 詹姆斯·E. | 小 | 普莱恩斯 | 佐治亚州 |
| ... | | | | |

我们的下一个脚本使用列元数据以不同格式生成输出。该脚本 show_member.pl 使您无需输入任何查询即可快速查看历史联盟成员条目。给定成员的姓氏，它将显示所选条目，如下所示：

```
% ./show_member.pl artel
last_name: Artel
first_name: Mike
suffix:
expiration: 2011-04-16
email: mike_artel@venus.org
street: 4264 Lovering Rd.
city: Miami
state: FL
zip: 12777
phone: 075-961-0712
interests: Civil Rights,Education,Revolutionary War
member_id: 63
```

您也可以使用会员编号或使用 SQL 模式匹配多个姓氏来调用 show_member.pl。以下命令显示会员 23 的条目或姓氏以 "C" 开头的会员的条目：

```
% ./show_member.pl 23
% ./show_member.pl C%
```

show_member.pl 脚本的主体如下。它使用 NAME 属性来确定每行输出使用的标签，并使用 NUM_OF_FIELDS 属性来查找结果集包含多少列：

```
my $count = 0; # number of entries printed so far
my @label = (); # column label array
my $label_wid = 0;

while (@ARGV) { # run query for each argument on command line
{
my $sarg = shift (@ARGV);

# default is to do a pattern search by last name...
my $clause = "last_name LIKE " . $dbh->quote ($sarg);
# ...but do ID search instead if argument is numeric
$clause = "member_id = " . $dbh->quote ($sarg) if $sarg =~ /^\d+$/;

# issue query
my $sth = $dbh->prepare (qq{
SELECT * FROM member
WHERE $clause
ORDER BY last_name, first_name
});
$sth->execute ();

# get column names to use for labels and
# determine max column name width for formatting
# (but do this only the first time through the loop)
if ($label_wid == 0)
{
@label = @{$sth->{NAME}};
foreach my $label (@label)
{
$label_wid = length ($label) if $label_wid < length ($label);
}
```
