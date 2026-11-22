

```perl
# read and display query result
my $matches = 0;
while (my $ary = $sth->fetchrow_array())
{
    # print newline before 2nd and subsequent entries
    print "\n" if ++$count > 1;
    foreach (my $i = 0; $i < $sth->{NUM_OF_FIELDS}; $i++)
    {
        # print label
        printf "%s=", $label_wid+1, $label[$i] . ':';
        # print value, if there is one
        print '', $ary[$i] if defined ($ary[$i]);
        print "\n";
    }
    ++$matches;
}
print "\nNo match was found for \'$arg\'\n" if $matches == 0;
```

show_member.pl 的目的是显示条目的全部内容，无论字段是什么。通过使用 SELECT * 检索所有列，并使用 NAME 属性来了解它们是什么，即使向 member 表中添加或删除列，此脚本也无需修改即可工作。

如果你只想了解表包含哪些列而不检索任何行，可以发出以下语句：

```sql
SELECT * FROM tbl_name WHERE FALSE
```

WHERE FALSE 子句对所有行都为假，因此执行该语句的效果是生成列元数据但不返回任何行。以通常方式为该语句调用 prepare() 和 execute() 后，可以从 @{$sth->{NAME}} 获取列名。请注意，虽然使用“空”查询的这个小技巧对 MySQL 有效，但它不可移植，可能对其他数据库系统无效。

有关 DBI 和 DBD::mysql 提供的属性的更多信息，请参阅 附录 H（在线）。由你决定是希望通过避免 MySQL 特定属性来追求可移植性，还是以牺牲可移植性为代价来利用它们。

### 8.2.12 执行事务

在 DBI 脚本中执行事务的一种方法是发出显式的 SET autocommit、START TRANSACTION、COMMIT 和 ROLLBACK 语句。（第 2.13 节“执行事务”描述了这些语句。）但是，DBI 提供了用于执行事务操作的自身抽象。该抽象以 DBI 方法和属性的形式表达，并会自动为你发出适当的事务相关 SQL 语句。它也可移植到支持事务的其他数据库系统，而 SQL 语句可能不行。

要使用 DBI 事务机制，必须满足以下要求：

- 你的 MySQL 服务器必须至少支持一个事务安全存储引擎，例如 InnoDB 或 Falcon。第 2.6.1.1 节“检查可用的存储引擎”描述了如何确定这是否成立。
- 你的应用程序必须使用事务安全类型的表。如果不是，请使用 ALTER TABLE 更改其类型。例如，要将给定表 tbl_name 更改为 InnoDB 表，请使用以下语句：

```sql
ALTER TABLE tbl_name ENGINE = InnoDB;
```

假设满足这些要求，请使用以下通用过程在 DBI 中进行事务处理：

1. 禁用（或暂时挂起）自动提交模式，以便 SQL 语句在你自行提交之前不会被提交。
2. 发出属于事务的语句，但在执行启用 RaiseError 且禁用 PrintError 的 eval 块中执行，以便任何错误都会终止该块而不打印错误。如果该块成功执行，则其中的最后一个操作应为调用 commit() 以提交事务。
3. 当 eval 块结束时，检查其终止状态。如果发生错误，请调用 rollback() 以取消事务，并在适时报告错误。
4. 根据需要恢复自动提交模式和错误处理属性。

以下示例展示了如何实现此方法。它基于第 2 章“使用 SQL 管理数据”中的一个场景，该场景展示了如何从 mysql 客户端手动发出事务相关语句。该场景是：你发现错误地混淆了 score 表中两名学生的分数，需要交换它们：学生 8 得分为 18，学生 9 得分为 13，而分数应该正好相反。纠正此问题所需的两个 UPDATE 语句如下：

```sql
UPDATE score SET score = 13 WHERE event_id = 5 AND student_id = 8;
UPDATE score SET score = 18 WHERE event_id = 5 AND student_id = 9;
```

你希望用正确的分数更新这两行，但两次更新必须作为一个整体成功。前一章中的示例用显式 SQL 语句包围了更新，用于设置自动提交模式、提交和回滚。在使用 DBI 事务机制的 Perl 脚本中，执行更新的方式如下：

```perl
my $orig_re = $dbh->{RaiseError}; # save error-handling attributes
my $orig_pe = $dbh->{PrintError};
my $orig_ac = $dbh->{AutoCommit}; # save auto-commit mode
$dbh->{RaiseError} = 1; # cause errors to raise exceptions
$dbh->{PrintError} = 0; # but suppress error messages
```

```perl
$dbh->{AutoCommit} = 0;    # don't commit until we say so

eval
{
    # issue the statements that are part of the transaction
    my $sth = $dbh->prepare (qq{
        UPDATE score SET score = ?
        WHERE event_id = ? AND student_id = ?
    });

    $sth->execute (13, 5, 8);
    $sth->execute (18, 5, 9);
    $dbh->commit ();       # commit the transaction
};
if ($@)                    # did the transaction fail?
{
    print "A transaction error occurred: $@\n";
    # roll back, but use eval to trap rollback failure
    eval { $dbh->rollback () };
}

$dbh->{AutoCommit} = $orig_ac;   # restore auto-commit mode
$dbh->{RaiseError} = $orig_re;   # restore error-handling attributes
$dbh->{PrintError} = $orig_pe;
```

eval 块负责执行事务，其终止状态可在 $@ 变量中获取。如果 UPDATE 语句和 commit() 方法无错误执行，$@ 将为空。如果发生错误，eval 块将失败且 $@ 保存错误消息。在这种情况下，代码会打印消息，然后通过调用 rollback() 取消事务。（回滚操作放在其自身的 eval 块中，以防止其在失败时终止脚本。）

在本章中，DBI 脚本通常使用启用 RaiseError 且禁用 PrintError 的错误处理模式。这意味着它们已经具备执行事务所需的值，因此示例中保存、设置和恢复这些属性实际上并非必要。但是，这种方法即使在你不确定事先错误处理属性可能是什么的情况下也有效。

## 8.3 将 DBI 投入使用

到此，你已经了解了 DBI 编程涉及的许多概念，因此让我们继续探讨我们希望使用示例数据库能够完成的一些事情。我们的目标最初在第 1 章中概述。本章将通过编写 DBI 脚本来处理的目标列于此：

- 对于成绩管理项目，我们希望能够检索任何给定测验或考试的分数。
- 对于历史联盟，我们希望执行以下操作：
  - 以不同格式生成会员目录。我们需要一个仅包含姓名的列表，用于在联盟年会上分发的节目单中，以及一种可用于生成打印目录的格式。
  - 查找即将需要续期会员资格的联盟成员，然后向他们发送电子邮件告知此事。
  - 编辑会员条目。（毕竟，当他们续期会员资格时，我们需要更新他们的到期日期。）
  - 查找拥有共同兴趣的成员。
  - 将目录发布到网上。

对于其中一些任务，我们将编写从命令行运行的脚本。对于其他任务，我们将在第 8.4 节“在 Web 应用程序中使用 DBI”中创建脚本，你可以将其与 Web 服务器配合使用。本章结束时，我们仍将有若干目标需要完成。我们将在第 9 章“使用 PHP 编写 MySQL 程序”中完成剩余的目标。

### 8.3.1 生成历史联盟目录

我们的目标之一是能够以不同格式生成历史联盟目录中的信息。最简单的生成格式是分发给联盟年会与会者的打印节目单中的会员姓名列表。该格式可以是简单的纯文本列表。它将成为用于创建会议节目单的较大文档的一部分，因此我们只需要一种可以粘贴到该文档中的内容即可。

对于打印的会员目录，需要比纯文本更好的表示形式，因为我们希望格式精美。这里的一个合理选择是 RTF（富文本格式），这是一种由 Microsoft 开发且被许多文字处理程序理解的格式。当然，Word 是其中之一，但许多其他程序（例如 OpenOffice）也理解它。不同的文字处理程序对 RTF 的支持程度各不相同，但我们将使用完整 RTF 规范的一个基本子集，任何 RTF 感知程序都应该能够理解。例如，在 Mac OS X 上，TextEdit 编辑器和 Safari Web 浏览器可以读取我们将生成的 RTF 输出。

生成年度会议列表（纯文本）和 RTF 目录格式的过程基本相同：发出查询以检索条目，然后运行循环来获取并格式化每个条目。鉴于这种基本相似性，最好避免为每种格式编写单独的脚本。为此，让我们编写一个名为 gen_dir.pl 的单一脚本，它可以生成不同类型的输出。我们将按如下方式构建脚本：

1. 在写出会员条目之前，执行输出格式可能需要的任何初始化。纯文本会员列表不需要特殊初始化，但我们需要为 RTF 版本写出一些初始控制语言。

