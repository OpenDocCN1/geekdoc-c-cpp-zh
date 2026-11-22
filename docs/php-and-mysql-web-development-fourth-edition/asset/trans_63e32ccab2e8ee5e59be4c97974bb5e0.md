

```
print "\n";
)
```

条目格式化函数生成文档内容。我们采用非常简单的方法，将每个条目打印为一系列行，每行带有一个标签。如果特定输出行对应的信息缺失，则省略该行。例如，对于没有电子邮件地址的成员，无需打印“Email:”行。有些行，例如“Address:”行，由多个列（街道、城市、州、邮编）中的信息组成，因此脚本必须能够处理各种缺失值的组合。下面是我们将使用的输出格式示例：

```
Name: Mike Artel
Address: 4264 Lovering Rd., Miami, FL 12777
Telephone: 075-961-0712
Email: mike_artel@venus.org
Interests: Civil Rights,Education,Revolutionary War
```

对于该条目，RTF 表示形式如下：

```
\b Name: Mike Artel\b0 \par
Address: 4264 Lovering Rd., Miami, FL 12777\par
Telephone: 075-961-0712\par
Email: mike_artel@venus.org\par
Interests: Civil Rights,Education,Revolutionary War\par
```

要使“Name:”行加粗，应以 \b 开头并后跟一个空格来启用粗体，并以 \b0 结尾来关闭粗体。成员名称由先前在第 8.3.1.1 节“生成纯文本成员列表”中显示的 format_name() 函数格式化。每行末尾都有一个段落标记（\par），用于告诉字处理器移到下一行——并不太复杂。主要难点在于格式化地址字符串以及确定打印哪些输出行：

```
sub rtf_format_entry {
(
my $Entry_ref = shift;
print "\\b Name: \\b0\\par\n", format_name ($Entry_ref);
my $Address = "";
$Address .= " if defined ($Entry_ref->{street});
$Address .= " . $Entry_ref->{city};
$Address .= " if defined ($Entry_ref->{city});
$Address .= " . $Entry_ref->{state};
$Address .= " if defined ($Entry_ref->{state});
$Address .= " . $Entry_ref->{zip};
$Address .= " if defined ($Entry_ref->{zip});
print "Address: $Address\\par\n"
if $Address ne "";
print "Telephone: $Entry_ref->{phone}\\par\n"
if defined ($entry_ref->{phone});
print "Email: $entry_ref->{email}\\par\n";
print "Interests: $entry_ref->{interests}\\par\n";
print "\\par\n";
)
```

当然，你并不被锁定在特定的格式样式中。你可以更改任何字段的打印方式，因此只需更改 `rtf_format_entry()`，就可以随意更改打印目录的样式。当目录以其原始形式（字处理文档）存在时，这并不那么容易做到。

`gen_dir.pl` 脚本现在已完成，你可以通过运行以下命令以纯文本或 RTF 输出格式生成目录：

```
% ./gen_dir.pl text > names.txt
% ./gen_dir.pl rtf > directory.rtf
```

此时，读取纯文本名称列表并将其粘贴到年度会议节目文档中，或将 RTF 文件读入任何理解 RTF 的程序，都是简单的步骤。

DBI 使从 MySQL 中提取所需信息变得容易，而 Perl 的文本处理功能则使将该信息放入我们想要的格式变得容易。MySQL 不提供任何特别花哨的输出格式化方式，但这并不重要，因为你可以轻松地将 MySQL 的数据库处理能力集成到诸如 Perl 这样的语言中，Perl 具有出色的文本操作能力。

## 8.3.2 发送会员续费通知

当历史联盟目录以其原始形式（字处理文档）维护时，确定需要通知哪些会员续费是一项耗时且容易出错的活动。现在我们已将信息存储在数据库中，可以在一定程度上自动化续费通知流程。我们可以识别需要续费的会员，并通过电子邮件向他们发送消息，这样就不必通过电话或邮寄方式联系他们。

我们需要做的是确定哪些会员资格已过期或将在一定天数内到期续费。此查询涉及相对简单的日期计算：

```
SELECT ... FROM member
WHERE expiration < DATE_ADD(CURDATE(), INTERVAL cutoff DAY)
```

`cutoff` 表示我们想要给予的宽限天数。该查询选择在少于该天数内到期续费（或已过期）的会员条目。要仅查找已过期的会员资格，截止值为 0 可标识过期日期在过去的行。

在确定符合通知条件的行后，我们该如何处理它们？一种选择是直接从同一脚本发送邮件，但在发送任何消息之前先审查列表可能很有用。出于这个原因，我们将采用两阶段方法：

- 1. 运行 need_renewal.pl 脚本以生成需要续费的会员列表。你可以检查此列表以验证或编辑它，然后将其作为第二阶段的输入，由第二阶段发送续费通知。

- 2. 运行 renewal_notify.pl 脚本，该脚本通过电子邮件向会员发送“请续费”通知。脚本应警告你哪些会员没有电子邮件地址，以便你可以通过其他方式联系他们。

对于此任务的第一部分，need_renewal.pl 脚本必须识别哪些会员需要续费。执行此操作的脚本主要部分如下：

```
# use default cutoff of 30 days...
my $cutoff = 30;
# ...but reset if a numeric argument is given on the command line
$cutoff = shift (@ARGV) if $ARGV && $ARGV[0] =~ /^\d+$/;

# inform user what cutoff the script is using
warn "Using cutoff of $cutoff days\n";

my $sth = $dbh->prepare (qq(
    SELECT
    member_id, email, last_name, first_name, expiration,
    TO_DAYS(expiration) - TO_DAYS(CURDATE()) AS days
    FROM Member
    WHERE expiration < DATE_ADD(CURDATE(), INTERVAL ? DAY)
    ORDER BY expiration, last_name, first_name
    ));
$sth->execute ($cutoff); # pass cutoff as placeholder value

while (my $entry_ref = $sth->fetchrow_hashref ())
{
    # convert undef values to empty strings for printing
    foreach my $key (keys (%{$entry_ref}))
    {
    $entry_ref->{$key} = '' if !defined ($entry_ref->{$key});
    }

    print join ('\t',
    $entry_ref->{member_id},
    $entry_ref->{email},
    $entry_ref->{last_name},
    $entry_ref->{first_name},
    $entry_ref->{expiration},
    $entry_ref->{days} . ' days'),
    '\n';
)
```

need_renewal.pl 脚本的输出类似于以下内容（你将得到不同的输出，因为结果是根据当前日期确定的，而你阅读时的日期会有所不同）：

```
89 g.steve@pluto.com Garner Steve 2007-08-03 -38 days
18 york_mark@earth.com York Mark 2007-08-24 -17 days
82 john_edwards@venus.org Edwards John 2007-09-12 2 days
```

请注意，有些会员资格需要在负数天数内续费。这意味着它们已经过期了！（当你手动维护行时会发生这种情况；有些人会被遗漏。现在我们已将信息存储在数据库中，发现之前漏掉了一些人。）

续费通知任务的第二部分涉及一个名为 renewal_notify.pl 的脚本，该脚本通过电子邮件发送通知。为了使 renewal_notify.pl 更易于使用，我们可以让它理解三种命令行参数：会员 ID 号、电子邮件地址和文件名。数字参数表示会员 ID 值，包含 '@' 字符的参数表示电子邮件地址。其他任何内容都将被解释为应读取以查找 ID 号或电子邮件地址的文件名。这种方法使你可以通过 ID 号或电子邮件地址指定会员，并且可以直接在命令行上或通过在文件中列出它们来完成。（特别是，你可以将 need_renewal.pl 的输出保存在文件中，然后将该文件用作 renewal_notify.pl 的输入。）

对于每个要发送通知的会员，脚本会查找相关的会员表条目，提取电子邮件地址，并向该地址发送消息。如果条目中没有地址，renewal_notify.pl 会生成一条警告消息，提示你需要通过其他方式联系这些会员。

主要的参数处理循环如下。如果命令行上未指定任何参数，我们将从标准输入读取值。否则，我们将每个参数传递给 interpret_argument()，将其分类为 ID 号、电子邮件地址或文件名：

```
if (@ARGV == 0) # no arguments, read STDIN for values
{
    read_file (\*STDIN);
}
else
{
    while (my $sarg = shift (@ARGV))
    {
        # interpret argument, with filename recursion
        interpret_argument ($sarg, 1);
    }
}
```

