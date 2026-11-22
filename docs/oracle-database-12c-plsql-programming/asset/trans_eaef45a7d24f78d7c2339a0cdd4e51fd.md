
由于这一优化，只等待了一次LGWR——而不是100次。这是否意味着在PL/SQL中频繁提交是个好主意或可以接受的主意？绝对不是——只是说它不像在其他语言中那样是个糟糕的主意。指导原则是：当你的逻辑工作单元完成时再提交——不要提前提交。

> **注意** 在PL/SQL中，这种提交时优化在执行分布式事务或在最大可用性模式下运行Data Guard时可能会被挂起。由于有两个参与者，PL/SQL必须等待提交实际完成后才能继续。此外，在Oracle 11g Release 1及以上版本的数据库中，直接在PL/SQL中调用COMMIT WORK WRITE WAIT也会导致其被挂起。

为了演示COMMIT是一种“平坦响应时间”操作，我们将生成不同数量的重做日志，并计时INSERT和COMMIT操作。在执行这些INSERT和COMMIT时，我们将使用这个小型实用函数来测量会话生成的重做日志量：

```
EODA@ORA12CR1> create or replace function get_stat_val( p_name in varchar2 ) return number
  2  as
  3    l_val number;
  4  begin
  5    select b.value
  6      into l_val
  7      from v$statname a, v$mystat b
  8     where a.statistic# = b.statistic#
  9       and a.name = p_name;
10
11    return l_val;
12  end;
13  /
Function created.
```

> **注意** 前一个函数的所有者需要直接获得对v$视图V_$STATNAME和V_$MYSTAT的SELECT权限。

删除表T（如果存在），并创建一个与BIG_TABLE结构相同的空表T：

```
EODA@ORA12CR1> drop table t purge;

EODA@ORA12CR1> create table t
  2  as
  3  select *
  4  from big_table
  5  where 1=0;
Table created.
```

> **注意** 关于如何创建和填充许多示例中使用的BIG_TABLE表的说明，请参阅本书最前面的“设置环境”部分。

我们还将使用DBMS_UTILITY包的GET_CPU_TIME和GET_TIME例程来测量提交事务所使用的CPU时间和流逝时间。用于生成工作负载并报告的实际PL/SQL块如下：

```
EODA@ORA12CR1> declare
  2   l_redo   number;
  3   l_cpu    number;
  4   l_ela    number;
  5   begin
  6     dbms_output.put_line
  7     ( '.-' || ' Rows' || ' Redo' || ' CPU Elapsed' ||
  8       ' CPU' || ' Elapsed' );
  9     for i in 1 .. 6
 10     loop
 11       l_redo := get_stat_val( 'redo size' );
 12       insert into t select * from big_table where rownum < power(10,i);
 13       l_cpu  := dbms_utility.get_cpu_time;
 14       l_ela  := dbms_utility.get_time;
 15       commit work write wait;
 16       dbms_output.put_line
 17       ( '- ' ||
 18         to_char( power( 10, i ), '9,999,999' ) ||
 19         to_char( (get_stat_val('redo size')-l_redo), '999,999,999' ) ||
 20         to_char( (dbms_utility.get_cpu_time-l_cpu), '999,999' ) ||
 21         to_char( (dbms_utility.get_time-l_ela), '999,999' ) );
 22     end loop;
 23   end;
 24   /
```

| - | 行数 | 重做 | CPU | 流逝 |
| - | 10 | 7,072 | 0 | 1 |
| - | 100 | 10,248 | 0 | 0 |
| - | 1,000 | 114,080 | 0 | 0 |
| - | 10,000 | 1,146,484 | 0 | 2 |
| - | 100,000 | 11,368,512 | 0 | 2 |
| - | 1,000,000 | 113,800,488 | 1 | 2 |

PL/SQL过程已成功完成。

> * 此测试在单用户机器上执行，配备1.7 MB日志缓冲区和三个500MB的在线重做日志文件。时间以百分之一秒为单位。

如您所见，当我们生成从7,072字节到113MB不等的重做日志量时，使用一百分之一秒分辨率的计时器无法测量COMMIT时间的差异。在处理和生成重做日志时，LGWR一直在后台不断将缓冲的重做信息刷新到磁盘。因此，当我们生成113MB的重做日志信息时，LGWR一直忙着每隔大约1MB刷新一次。到了COMMIT时，没什么可做的了——与创建十行数据时差不多。无论生成多少重做日志，您都应该期望看到类似（但不完全相同）的结果。

## ROLLBACK做什么？

通过将COMMIT更改为ROLLBACK，我们可以预期完全不同的结果。回滚所需的时间肯定是修改数据量的函数。我修改了前一节开发的脚本以执行ROLLBACK（只需将COMMIT更改为ROLLBACK），计时结果大不相同。现在看看结果：

```
EODA@ORA12CR1> declare
  2   l_redo number;
  3   l_cpu number;
  4   l_ela number;
  5   begin
  6     dbms_output.put_line
  7     ( ' -' || ' Rows' || ' ' || ' Redo' || ' '
  8     || ' CPU' || ' Elapsed' );
  9     for i in 1 .. 6
 10     loop
 11       l_redo := get_stat_val( 'redo size' );
 12       insert into t select * from big_table where rownum <= power(10,i);
 13       l_cpu := dbms_utility.get_cpu_time;
 14       l_ela := dbms_utility.get_time;
 15       --commit work write wait;
 16       rollback;
 17      dbms_output.put_line
 18    ( ' -' ||
 19    to_char( power( 10, i ), '9,999,999' ) || ' '
 20    to_char( (get_stat_val('redo size')-l_redo), '999,999,999' ) || ' '
 21    to_char( (dbms_utility.get_cpu_time-l_cpu), '999,999' ) || ' '
 22    to_char( (dbms_utility.get_time-l_ela), '999,999' ) );
 23     end loop;
 24     end;
 25     /
```

| - | 行数 | 重做 | CPU | 流逝 |
| - | 10 | 7,180 | 0 | 0 |
| - | 100 | 10,872 | 0 | 0 |
| - | 1,000 | 121,880 | 0 | 0 |
| - | 10,000 | 1,224,864 | 0 | 0 |
| - | 100,000 | 12,148,416 | 2 | 4 |
| - | 1,000,000 | 122,173,580 | 25 | 36 |

PL/SQL过程已成功完成。

CPU和流逝时间计时的这种差异是可以预期的，因为ROLLBACK必须撤销我们所做的工作。与COMMIT类似，必须执行一系列操作。在进行ROLLBACK之前，数据库已经完成了大量工作。回顾一下，以下情况已经发生：

- 撤销段记录已在SGA中生成。
- 修改的数据块已在SGA中生成。
- 针对前两项的缓冲重做日志已在SGA中生成。
- 根据前三项的大小和花费的时间，之前数据的某些组合可能已经刷新到磁盘。
- 所有锁都已获取。

当我们执行ROLLBACK时，

- 我们撤销所做的所有更改。这是通过从撤销段读回数据，实际上逆转我们的操作，然后将撤销条目标记为已应用来完成的。如果我们插入了一行，ROLLBACK将删除它。如果我们更新了一行，回滚将撤销更新。如果我们删除了行，回滚将再次插入它。
- 我们会话持有的所有锁都将释放，所有排队等待我们持有的锁的人都将被释放。

另一方面，COMMIT只是刷新重做日志缓冲区中剩余的任何数据。与ROLLBACK相比，它做的工作很少。这里的观点是，除非不得不，否则你不想回滚。回滚代价高昂，因为你花了大量时间做工作，还要花大量时间撤销工作。除非你确定要提交，否则不要做工作。这听起来像常识——当然，除非我想提交，否则我不会做所有工作。然而，我经常看到开发人员使用“真实”表作为临时表，向其中填充数据，生成报告，然后回滚以删除临时数据。稍后我们将讨论真正的临时表以及如何避免这个问题。

## 调查重做日志

作为开发人员，能够衡量操作生成多少重做日志通常很重要。生成的重做日志越多，操作可能花费的时间就越长，整个系统可能也就越慢。你影响的不仅仅是自己的会话，而是每个会话。重做日志管理是数据库中的一个串行化点。任何Oracle实例中只有一个LGWR，最终所有事务都会到达LGWR，请求它管理其重做日志并提交事务。它要做的事情越多，系统就越慢。通过查看操作倾向于生成多少重做日志，并测试解决问题的多种方法，你可以找到最佳做法。

> **注意** 从Oracle 12c开始（在多处理器系统上），日志写入器工作进程（LG00）会自动启动，以提高写入重做日志文件的性能。

## 测量重做日志

查看正在生成多少重做日志相当简单，如前一章所示。我使用了SQL*Plus的内置AUTOTRACE功能。但AUTOTRACE仅适用于简单的DML——例如，无法用来查看存储过程调用做了什么。我还使用了前面介绍的实用函数GET_STAT_VAL，从V$表中检索“重做日志大小”值。我们将继续在下一个练习中使用该函数。
让我们来看看常规路径INSERT（你我每天进行的普通INSERT）和直接路径INSERT（用于将大量数据加载到数据库时）生成的重做日志之间的差异。我们将使用AUTOTRACE和先前创建的表T和BIG_TABLE来做这个简单示例。首先，我们将使用常规路径INSERT加载表。

```
EODA@ORA12CR1> set autotrace traceonly statistics;
EODA@ORA12CR1> truncate table t;
Table truncated.
```
