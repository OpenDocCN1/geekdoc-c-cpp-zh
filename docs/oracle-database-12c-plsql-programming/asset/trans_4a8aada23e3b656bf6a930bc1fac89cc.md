
出于种种原因，许多人都觉得必须这样做——一条一条/一行一行地——以便每 N 条记录就提交一次：

```
EODA@ORA12CR1> exec :n := dbms_utility.get_cpu_time;
PL/SQL procedure successfully completed.
```

```
EODA@ORA12CR1> begin
  2   for x in ( select rowid rid, object_name, rownum r
  3             from t )
  4   loop
  5     update t
  6       set object_name = lower(x.object_name)
  7       where rowid = x.rid;
  8     if ( mod(x.r,100) = 0 ) then
  9       commit;
 10     end if;
 11   end loop;
 12   commit;
 13 end;
 14 /
PL/SQL procedure successfully completed.
```

```
EODA@ORA12CR1> exec dbms_output.put_line((dbms_utility.get_cpu_time-:n)||' cpu hsecs...' );
275 cpu hsecs...
```

在这个简单的示例中，为了频繁提交而循环要慢得多。如果可以用单条 SQL 语句完成，就那样做，因为这几乎肯定更快。即使我们对过程化代码进行“优化”，对更新使用批量处理（如下所示），它实际上也快得多，但仍然远不如它可能达到的速度快。

```
EODA@ORA12CR1> exec :n := dbms_utility.get_cpu_time;
PL/SQL procedure successfully completed.
```

```
EODA@ORA12CR1> declare
  2   type ridArray is table of rowid;
  3   type vcArray is table of t.object_name%type;
  4
  5   l_rids ridArray;
  6   l_names vcArray;
  7
  8   cursor c is select rowid, object_name from t;
  9
 10   begin
 11     open c;
 12     loop
 13       fetch c bulk collect into l_rids, l_names LIMIT 100;
 14       forall i in 1 .. l_rids.count
 15         update t
 16           set object_name = lower(l_names(i))
 17           where rowid = l_rids(i);
 18       commit;
 19       exit when c%notfound;
 20     end loop;
 21     close c;
 22   end;
 23 /
PL/SQL procedure successfully completed.
```

```
EODA@ORA12CR1> exec dbms_output.put_line((dbms_utility.get_cpu_time-:n)||' cpu hsecs...' );
67 cpu hsecs...
PL/SQL procedure successfully completed.
```

不仅如此，你还应该注意到代码变得越来越复杂。从单条 UPDATE 语句的纯粹简单，到过程化代码，再到更复杂的过程化代码——我们正朝着错误的方向前进！不仅如此（是的，还有更多可抱怨的地方），前面的过程化代码还没有完成。它没有处理“失败时会发生什么”（不是是否失败，而是何时失败）。如果这段代码执行到一半时系统失败了，会怎样？你如何在提交后重新启动过程化代码？你必须再添加更多代码，以便知道从哪里继续处理。而使用单条 UPDATE 语句，我们只需重新执行 UPDATE。我们知道它要么完全成功，要么完全失败；不必担心部分工作。我们将在“可重启程序需要复杂代码”这一节中再次讨论这一点。

现在，为了进一步详细讨论这个问题，请考虑第 7 章中我们讨论的写一致性概念，以及例如 UPDATE 语句如何能够重新启动。如果前面的 UPDATE 语句要针对行的子集执行（它带有 WHERE 子句，且其他用户正在修改该 UPDATE 在 WHERE 子句中使用的列），那么就有理由使用一系列较小的事务而不是一个大事务，或者在执行批量更新之前锁定表。这里的目标是减少重新启动发生的机会。

如果要更新表中绝大多数行，那会让我们倾向于使用 LOCK TABLE 命令。然而，根据我的经验，这种大规模批量更新或批量删除（实际上是唯一可能需要重新启动的语句类型）通常是独立执行的。那种一次性的大规模批量更新或旧数据清理，通常不会在高活动期间进行。事实上，数据清理根本不应受此影响，因为你通常会使用某个日期字段来定位要清理的信息，而其他应用程序不会修改这些数据。

## 快照过旧错误

现在，让我们来看看开发者在过程化循环中提交更新的第二个诱因，这源于他们（错误地）试图节省使用“有限资源”（撤销段）。这是一个配置问题；你需要确保有足够的撤销空间来正确设置事务大小。在循环中提交，除了通常更慢之外，也是令人生畏的 ORA-01555 错误最常见的原因。让我们更详细地看看这一点。

读完第 1 章和第 7 章后，你会明白，Oracle 的多版本模型使用撤销段数据来重建块，使其呈现为你的语句或事务开始时的样子（取决于隔离模式）。如果必要的撤销信息不再存在，你将收到 ORA-01555: snapshot too old 错误消息，查询将无法完成。因此，如果你正在修改正在读取的表（如之前的示例所示），你正在为查询生成所需的撤销信息。你的 UPDATE 生成的撤销信息，查询很可能会用它来获取所需更新数据的读一致性视图。如果你提交，你就允许系统重用刚刚填满的撤销段空间。如果它确实重用了撤销，擦除掉查询随后需要的旧撤销数据，那你就大麻烦了。你的 SELECT 将失败，你的 UPDATE 将在中途停止。你有一个部分完成的逻辑事务，并且可能没有好的方法来重新启动它（稍后会详细说明）。

让我们通过一个小型演示来看看这个概念在实际中的运作。在一个小型测试数据库中，我设置了一个表：

```
EODA@ORA12CR1> create table t as select * from all_objects;
Table created.
```

```
EODA@ORA12CR1> create index t_idx on t(object_name);
Index created.
```

```
EODA@ORA12CR1> exec dbms_stats.gather_table_stats( user, 'T', cascade=>true );
PL/SQL procedure successfully completed.
```

然后，我创建了一个非常小的撤销表空间，并修改系统以使用它。请注意，通过设置 AUTOEXTEND 为 off，我将此系统中所有撤销的大小限制在 10MB 或以下：

```
EODA@ORA12CR1> create undo tablespace undo_small
2    datafile '/u01/dbfiles/ORA12CR1/undo_small.dbf'
3    size 10m reuse
4    autoextend off
5    /
Tablespace created.
EODA@ORA12CR1> alter system set undo_tablespace = undo_small;
System altered.
```

现在，仅使用这个小型撤销表空间，我运行了这段代码块来执行 UPDATE：

```
EODA@ORA12CR1> begin
2   for x in ( select /*+ INDEX(t t_idx) */ rowid rid, object_name, rownum r
3             from t
4             where object_name > ' ' )
5   loop
 6     update t
 7       set object_name = lower(x.object_name)
 8       where rowid = x.rid;
 9     if ( mod(x.r,100) = 0 ) then
10       commit;
11     end if;
 12   end loop;
 13   commit;
 14   end;
 15   /
begin
*
ERROR at line 1:
ORA-01555: snapshot too old: rollback segment number with name "" too small
ORA-06512: at line 2
```

我收到了这个错误。我应该指出，我在查询中添加了索引提示和 WHERE 子句，以确保我随机读取表（两者共同导致基于成本的优化器按索引键“排序”读取表）。当我们通过索引处理表时，我们倾向于为单行读取一个块，然后我们想要的下一行将位于另一个块上。最终，我们将处理块 1 上的所有行，只是不会一次性全部处理。块 1 可能存储，比如说，所有 OBJECT_NAME 以字母 A、M、N、Q 和 Z 开头的行的数据。因此，我们会多次命中该块，因为我们按 OBJECT_NAME 排序读取数据，并且假设任何 OBJECT_NAME 都以 A 和 M 之间的字母开头。由于我们频繁提交并重用撤销空间，我们最终会重新访问一个块，此时我们根本无法再回滚到查询开始的点，于是就出现了错误。

这是一个非常人为的示例，只是为了可靠地展示它是如何发生的。我的 UPDATE 语句正在生成撤销数据。我有一个非常小的撤销表空间可供使用（10MB）。由于撤销段是循环使用的，我在其中多次循环。每次提交时，都允许 Oracle 覆盖我生成的撤销数据。最终，我需要一些我生成的数据，但它不再存在，于是我收到了 ORA-01555 错误。

你指出的没错，在这种情况下，如果我没有在第 10 行提交，我会收到以下错误：

```
begin
*
ERROR at line 1:
ORA-30036: unable to extend segment by 8 in undo tablespace 'UNDO_SMALL'
ORA-06512: at line 6
```

这两个错误的主要区别如下：

- ORA-01555 示例使我的更新处于完全未知的状态。部分工作已完成，部分未完成。
- 鉴于我在游标 FOR 循环中提交了，我绝对无法避免 ORA-01555 错误。
- ORA-30036 错误可以通过在系统中分配适当资源来避免。通过正确设置大小可以避免此错误；第一个错误则不能。此外，即使我不避免此错误，至少更新会被回滚，数据库会保持在已知且一致的状态，而不是处于某个大型更新的中途。

归根结底，你不能通过频繁提交来“节省”撤销空间——你需要这些撤销数据。我收到 ORA-01555 错误时处于单用户系统中。只需要一个会话就能导致该错误，而且在现实生活中，很多时候也是单个会话导致自己的 ORA-01555 错误。开发人员和 DBA 需要共同努力，为需要完成的工作适当设置这些段的大小。这里绝不能马虎。你必须通过分析系统，找出最大的事务是什么，并为其适当设置大小。动态性能视图 V$UNDOSTAT 可以非常有用地监控你生成的撤销数据量以及最长运行查询的持续时间。许多人将 temp、undo 和 redo 视为开销——即尽可能少分配存储空间的东西。这让人想起计算机行业在 2000 年 1 月 1 日遇到的问题，那完全是因为试图在日期字段中节省 2 个字节造成的。数据库的这些组件不是开销，而是系统的关键组件。它们必须适当设置大小（既不能太大，也不能太小）。

> 注意 说到撤销段太小，请务必在运行这些示例后将撤销表空间设置回常规表空间，否则你将在本书余下的内容中不断遇到 ORA-30036 错误！
