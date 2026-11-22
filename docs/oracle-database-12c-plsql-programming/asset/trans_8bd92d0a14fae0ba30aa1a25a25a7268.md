

```
EODA@ORA12CR1> insert into t values ( 1, 'hello world ');
1 row created.
```

```
EODA@ORA12CR1> commit;
Commit complete.
```

如果我们获取 LOB 定位符并在此表上打开一个游标，如下所示

```
EODA@ORA12CR1> declare
2   l_clob clob;
3
4   cursor c is select id from t;
5   l_id   number;
6 begin
7   select txt into l_clob from t;
8   open c;
```

然后我们修改该行并提交

```
9
10      update t set id = 2, txt = 'Goodbye';
11
12      commit;
```

在使用 LOB 定位符和打开的游标时，我们会看到数据呈现为“在我们检索或打开它们的时间点上的状态”

```
13      dbms_output.put_line( dbms_lob.substr( l_clob, 100, 1 ) );
14      fetch c into l_id;
15      dbms_output.put_line( 'id = ' || l_id );
16
17 end;
18 /
```

```
hello world
id = 1
PL/SQL procedure successfully completed.
```

但数据在数据库中确实已被更新/修改

```
EODA@ORA12CR1> select * from t;
```

| ID | TXT |
|----|-----|
| 2 | Goodbye |

游标 C 的读一致性映像来自撤销段，而 LOB 的读一致性映像来自 LOBSEGMENT 本身。因此，这让我们有理由担心：如果撤销段不用于存储 LOB 的回滚信息，且 LOB 支持读一致性，我们如何防止可怕的 ORA-01555：快照过旧错误发生？同样重要的是，我们如何控制这些旧版本所占用的空间？RETENTION 和备选方案 PCTVERSION 正是为此而设。

## BasicFiles RETENTION

RETENTION 告诉数据库根据数据库的 UNDO_RETENTION 设置，在 LOB 段中保留修改后的 LOB 段数据。如果将 UNDO_RETENTION 设置为 2 天，Oracle 将尝试不重用修改释放的 LOB 段空间。也就是说，如果你删除了所有指向 LOB 的行，Oracle 将尝试在 LOB 段中保留数据（已删除的数据）两天，以满足你的 UNDO_RETENTION 策略，就像它会尝试在 UNDO 表空间中保留结构化数据（你的关系型行和列）的撤销信息两天一样。重要的是你要理解这一点：LOB 段中的空闲空间不会被后续的 INSERT 或 UPDATE 立即重用。这是导致“为何我的 LOB 段不断增长？”这类问题的常见原因。大量清除后重新加载信息往往会导致 LOB 段不断增长，因为保留期尚未过期。

注意 要使用 RETENTION，BasicFiles LOB 必须位于自动段空间管理（ASSM）表空间中。如果 BasicFiles LOB 位于手动段空间管理（MSSM）表空间中，则会忽略 RETENTION 参数。有关 ASSM 和 MSSM 的讨论，请参见第 10 章。

或者，BasicFiles LOB 存储子句可以使用 PCTVERSION，它控制已分配（在某个时刻由 LOB 使用且位于 LOBSEGMENT 高水位线下的块）LOB 空间中应用于 LOB 数据版本化的百分比。默认的 10% 对于许多用途来说已经足够，因为很多时候你只会 INSERT 和检索 LOB（通常不更新 LOB；LOB 倾向于插入一次并多次检索）。因此，几乎不需要（或根本不需要）为 LOB 版本化预留空间。但是，如果你的应用程序会频繁修改 LOB，而你在其他会话修改 LOB 的同时频繁读取 LOB，那么默认的 10% 可能太小。如果在处理 LOB 时遇到 ORA-22924 错误，解决方案不是增加撤销表空间的大小，或增加撤销保留时间，或如果你使用手动撤销管理则添加更多回滚段。相反，你应该使用以下命令：

```
ALTER TABLE tablename MODIFY LOB (lobname) ( PCTVERSION n );
```

并增加该 LOBSEGMENT 中用于数据版本化的空间量。

## SecureFiles RETENTION

SecureFiles 使用 RETENTION 来控制读一致性（与 BasicFiles 相同）。在 SecureFile LOB 的 DBMS_METADATA CREATE TABLE 输出中，没有 RETENTION 子句。这是因为默认 RETENTION 设置为 AUTO，指示 Oracle 保留撤销信息足够长的时间以用于读一致性目的。
如果你想更改默认保留行为，可以通过以下参数进行调整：

- 使用 MAX 表示撤销信息应保留直到 LOB 段达到存储子句中指定的 MAXSIZE（因此，MAX 必须与存储子句中的 MAXSIZE 子句配合使用）。
- 如果启用了闪回数据库，请设置 MIN N 以将 LOB 的撤销持续时间限制为 N 秒。
- 如果一致性读取或闪回操作不需要撤销，请设置 NONE。

如果你没有为 SecureFiles 设置 RETENTION 参数，或在不带参数的情况下指定 RETENTION，则它将设置为 DEFAULT（相当于 AUTO）。

## CACHE 子句

DBMS_METADATA 之前返回的 CREATE TABLE 语句对 SecureFiles 和 BasicFiles 都包含了以下内容：

```
LOB ("TXT") STORE AS ... (...) NOCACHE ... )
```

NOCACHE 的替代方案是 CACHE 或 CACHE READS。此子句控制 LOBSEGMENT 数据是否存储在缓冲区缓存中。默认的 NOCACHE 意味着每次访问都将直接从磁盘读取，每次写入/修改也将直接写入磁盘。CACHE READS 允许从磁盘读取的 LOB 数据被缓冲，但 LOB 数据的写入将直接写入磁盘。CACHE 允许在读取和写入期间缓存 LOB 数据。

在许多情况下，默认设置可能不是你想要的。如果你有小型到中型的 LOB（例如，你使用它们来存储仅几千字节的描述性字段），缓存它们非常合理。如果不缓存，当用户更新描述字段时，用户还必须等待 I/O 将数据写入磁盘（将执行与 CLOB 大小相同的 I/O，用户将等待此 I/O 完成）。如果你正在加载大量 LOB，则在加载每一行时都必须等待 I/O 完成。在这些 LOB 上启用缓存是合理的。你可以轻松地开启和关闭缓存：

```
ALTER TABLE tabname MODIFY LOB (lobname) ( CACHE );
ALTER TABLE tabname MODIFY LOB (lobname) ( NOCACHE );
```

以查看这可能产生的影响。对于大量初始加载，启用 LOB 缓存并允许 DBWR 在后台将 LOB 数据写入磁盘，同时客户端应用程序继续加载更多数据，这是合理的。对于频繁访问或修改的小型到中型 LOB，缓存是有意义的，这样最终用户就不必实时等待物理 I/O 完成。但是，对于大小为 50MB 的 LOB，将其放在缓存中可能没有意义。

提示 请记住，你可以在此处充分利用 Keep 或 Recycle 池（在第 4 章中讨论）。与其在默认缓存中与所有常规数据一起缓存 LOBSEGMENT 数据，不如使用 Keep 或 Recycle 池将其分离。这样，你可以在不影响系统中现有数据缓存的情况下，实现缓存 LOB 数据的目标。

## LOB 存储子句

最后，DBMS_METADATA 之前返回的 CREATE TABLE 语句对 SecureFiles 包含了以下内容：

```
LOB ("TXT") STORE AS SECUREFILE (... STORAGE(INITIAL 106496 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
PCTINCREASE 0 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT))
```

以下是 BasicFiles 的相应输出：

```
LOB ("TXT") STORE AS BASICFILE (... STORAGE(INITIAL 65536 NEXT 1048576 MINEXTENTS 1 MAXEXTENTS 2147483645
PCTINCREASE 0 FREELISTS 1 FREELIST GROUPS 1 BUFFER_POOL DEFAULT FLASH_CACHE DEFAULT CELL_FLASH_CACHE DEFAULT))
```

SecureFiles 和 BasicFiles 都有完整的存储子句可用于控制物理存储特性。应当注意，此存储子句同样适用于 LOBSEGMENT 和 LOBINDEX——对其中一个的设置也适用于另一个。

与 BasicFiles 相比，SecureFiles 的存储管理不那么复杂。请记住，SecureFiles LOB 必须在 ASSM 管理的表空间中创建，因此以下属性不再适用：FREELISTS、FREELIST GROUPS 和 FREEPOOLS。

对于 BasicFiles LOB，LOB 的相关设置将是 FREELISTS 和 FREELIST GROUPS（当不使用 ASSM 时，如第 10 章所讨论）。相同的规则也适用于 LOBINDEX 段，因为 LOBINDEX 的管理方式与任何其他索引段相同。如果你有高度并发的 LOB 修改，索引段上可能会建议使用多个 FREELISTS。

如前一节所述，为 LOB 段使用 Keep 或 Recycle 池是一种有用的技术，可让你缓存 LOB 数据而不损害现有的默认缓冲区缓存。与其让 LOB 从普通表中淘汰块缓冲区，不如在 SGA 中为这些对象预留一块专用内存。可以使用 BUFFER_POOL 子句来实现此目的。

## BFILE

要讨论的最后一种 LOB 类型是 BFILE 类型。BFILE 类型只是指向操作系统中文件的指针。它用于提供对这些操作系统文件的只读访问。

> 内置包 UTL_FILE 也提供对操作系统文件的读写访问。但是，它不使用 BFILE 类型。

使用 BFILE 时，你还将使用 Oracle DIRECTORY 对象。DIRECTORY 对象只是将操作系统目录映射到数据库中的字符串或名称（提供可移植性；你在 BFILE 中引用字符串，而不是特定于操作系统的文件命名约定）。因此，作为快速示例，让我们创建一个带有 BFILE 列的表，创建一个 DIRECTORY 对象，并插入一个引用文件系统中文件的行：

```
EODA@ORA12CR1> create table t
 2   ( id         int primary key,
 3     os_file    bfile
 4   )
 5   /
Table created.
EODA@ORA12CR1> create or replace directory my_dir as '/tmp/';
Directory created.
EODA@ORA12CR1> insert into t values ( 1, bfilename( 'MY_DIR', 'test.dmp' ) );
1 row created.
```

对于此示例，我将使用 UNIX/Linux dd 命令在 /tmp 目录中创建一个 test.dmp 文件：

```
dd if=/dev/zero of=/tmp/test.dmp bs=1056768 count=1
```

