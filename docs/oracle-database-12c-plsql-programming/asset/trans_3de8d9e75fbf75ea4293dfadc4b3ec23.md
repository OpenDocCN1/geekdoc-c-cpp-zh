

报告的项目如下：

- 未格式化块：分配给表中高水位线以下但未使用的块数量。将未格式化块和未使用块相加，即可得到分配给表但从未用于在 ASSM 对象中保存数据的块总数。
- FS1 块-FS4 块：包含数据的已格式化块。名称后的数字范围表示每个块的空闲程度。例如，(0-25) 是空闲百分比在 0 到 25 之间的块计数。
- 已满块：已满到不再作为未来插入候选项的块数量。
- 总块数、总字节数、总兆字节数：分配给段的空间总量，以数据库块、字节和兆字节为单位。
- 未使用块、未使用区：表示从未使用的空间部分。这些是分配给段但当前位于段高水位线之上的块。
- 最后使用的区文件 ID：包含最后一个含数据区的文件的文件 ID。
- 最后使用的区块 ID：最后一个区的起始块 ID；即最后使用文件中的块 ID。
- 最后使用的块：最后一个区中最后使用块的块 ID 偏移量。

当在手动段空间管理表空间中使用 SHOW_SPACE 查看对象时，输出类似于：

```
EODA@ORA12CR1> exec show_space( 'BIG_TABLE' )
Free Blocks.................................... 1
Total Blocks................................... 147,456
Total Bytes.................................... 1,207,959,552
Total MBytes................................... 1,152
Unused Blocks.................................. 1,616
Unused Bytes................................... 13,238,272
Last Used Ext FileId........................... 7
Last Used Ext BlkId............................ 139,273
Last Used Block................................ 6,576
PL/SQL procedure successfully completed.
```

唯一的区别是报告开头的 Free Blocks 项目。这是段中第一个空闲列表组的块计数。我的脚本仅报告此空闲列表组。您需要修改脚本以适应多个空闲列表组。

以下是带注释的代码。此实用程序是数据库中 DBMS_SPACE API 上的一个简单封装层。

## 设置您的环境

```
create or replace procedure show_space
( p_segname in varchar2,
  p_owner   in varchar2 default user,
  p_type    in varchar2 default 'TABLE',
  p_partition in varchar2 default NULL )
-- this procedure uses authid current user so it can query DBA_*
-- views using privileges from a ROLE and so it can be installed
-- once per database, instead of once per user that wants to use it
authid current_user
as
l_free_blks number;
l_total_blocks number;
l_total_bytes number;
l_unused_blocks number;
l_unused_bytes number;
l_unused_extents number;
l_last_used_extfileid number;
l_last_used_extblockid number;
l_last_used_block number;
l_segment_space_mgmt varchar2(255);
l_unformatted_blocks number;
l_unformatted_bytes number;
l_fs1_blocks number; l_fs1_bytes number;
l_fs2_blocks number; l_fs2_bytes number;
l_fs3_blocks number; l_fs3_bytes number;
l_fs4_blocks number; l_fs4_bytes number;
l_full_blocks number; l_full_bytes number;

-- inline procedure to print out numbers nicely formatted
-- with a simple label
procedure p( p_label in varchar2, p_num in number )
is
begin
dbms_output.put_line (rpad(p_label,40,'.') ||
to_char(p_num, '999,999,999,999') );
end;

begin
-- this query is executed dynamically in order to allow this procedure
-- to be created by a user who has access to DBA_SEGMENTS/TABLESPACES
-- via a role as is customary.
-- NOTE: at runtime, the invoker MUST have access to these two
-- views!
-- this query determines if the object is an ASSM object or not
begin
execute immediate
'select ts.segment_space_management,
from dba_segments seg, dba_tablespaces ts
where seg.segment_name = :p_segname
and (:p_partition is null or
seg.partition_name = :p_partition)
and seg.owner = :p_owner
and seg.tablespace_name = ts.tablespace_name'
into l_segment_space_mgmt
using p_segname, p_partition, p_partition, p_owner;
exception
when too_many_rows then
  dbms_output.put_line
  ( 'This must be a partitioned table, use p_partition => ' );
  return;
end;

-- if the object is in an ASSM tablespace, we must use this API
-- call to get space information, else we use the FREE_BLOCKS
-- API for the user managed segments
if l_segment_space_mgmt = 'AUTO'
then
  dbms_space.usage
  ( p_owner, p_segname, p_type, l_unformatted_blocks,
    l_unformatted_bytes, l_fs1_blocks, l_fs1_bytes, l_fs2_blocks,
    l_fs2_bytes, l_fs3_blocks, l_fs3_bytes, l_fs4_blocks, l_fs4_bytes,
    l_full_blocks, l_full_bytes, p_partition);
  p( 'Unformatted Blocks', l_unformatted_blocks );
  p( 'FS1 Blocks (0-25)', l_fs1_blocks );
  p( 'FS2 Blocks (25-50)', l_fs2_blocks );
  p( 'FS3 Blocks (50-75)', l_fs3_blocks );
  p( 'FS4 Blocks (75-100)', l_fs4_blocks );
  p( 'Full Blocks (75-100)', l_full_blocks );
else
  dbms_space.free_blocks(
    segment_owner => p_owner,
    segment_name => p_segname,
    segment_type => p_type,
    freelist_group_id => 0,
    free_blks => l_free_blks);
  p( 'Free Blocks', l_free_blks );
end if;

-- and then the unused_space API call to get the rest of the
-- information
dbms_space.unused_space
( segment_owner => p_owner,
  segment_name => p_segname,
  segment_type => p_type,
  partition_name => p_partition,
  total_blocks => l_total_blocks,
  total_bytes => l_total_bytes,
  unused_blocks => l_unused_blocks,
  unused_bytes => l_unused_bytes,
  LAST_USED_EXTENT_FILE_ID => l_lastUsedExtFileId,
  LAST_USED_EXTENT_BLOCK_ID => l_lastUsedExtBlockId,
  LAST_USED_BLOCK => l_LAST_USED_BLOCK );

p( 'Total Blocks', l_total_blocks );
p( 'Total Bytes', l_total_bytes );
p( 'Total MBytes', trunc(l_total_bytes/1024/1024) );
p( 'Unused Blocks', l_unused_blocks );
p( 'Unused Bytes', l_unused_bytes );
p( 'Last Used Ext FileId', l_LastUsedExtFileId );
p( 'Last Used Ext BlockId', l_LastUsedExtBlockId );
p( 'Last Used Block', l_LAST_USED_BLOCK );
end;
/
```

## BIG_TABLE

在本书的示例中，我使用一个名为 BIG_TABLE 的表。根据所使用的系统不同，该表的记录数在一条到四百万条之间，大小在 200MB 到 800MB 之间。在所有情况下，表结构均相同。

要创建 BIG_TABLE，我编写了一个执行以下操作的脚本：

- 基于 ALL_OBJECTS 创建一个空表。此数据字典视图用于填充 BIG_TABLE。
- 将此表设置为 NOLOGGING。这是可选的。我这样做是为了性能。对测试表使用 NOLOGGING 模式是安全的；您不会在生产系统中使用它，因此 Oracle Data Guard 等功能不会启用。
- 通过用 ALL_OBJECTS 的内容对表进行初始化，然后迭代地将其插入到自身中来填充表；每次迭代大约使其大小翻倍。
- 在表上创建主键约束。
- 收集统计信息。

要构建 BIG_TABLE 表，可以在 SQL*Plus 提示符下运行以下脚本，并传入表中所需的行数。当达到该行数时，脚本将停止。

```
create table big_table
as
select rownum id, OWNER, OBJECT_NAME, SUBOBJECT_NAME, OBJECT_ID,
DATA_OBJECT_ID, OBJECT_TYPE, CREATED, LAST_DDL_TIME, TIMESTAMP,
STATUS, TEMPORARY, GENERATED, SECONDARY, NAMESPACE, EDITION_NAME
from all_objects
where 1=0
/

alter table big_table nologging;

declare
l_cnt number;
l_rows number := &numrows;
```

```
begin /*+ append */
insert into big_table
select rownum id, OWNER, OBJECT_NAME, SUBOBJECT_NAME, OBJECT_ID,
DATA_OBJECT_ID, OBJECT_TYPE, CREATED, LAST_DDL_TIME, TIMESTAMP,
STATUS, TEMPORARY, GENERATED, SECONDARY, NAMESPACE, EDITION_NAME
from all_objects
where rownum < &numrows;
--
l_cnt := sql%rowcount;
commit;
while (l_cnt < l_rows)
loop
insert /*+ APPEND */ into big_table
select rownum+l_cnt,OWNER, OBJECT_NAME, SUBOBJECT_NAME, OBJECT_ID,
DATA_OBJECT_ID, OBJECT_TYPE, CREATED, LAST_DDL_TIME, TIMESTAMP,
STATUS, TEMPORARY, GENERATED, SECONDARY, NAMESPACE, EDITION_NAME
from big_table a
where rownum < l_rows-l_cnt;
l_cnt := l_cnt + sql%rowcount;
commit;
end loop;
end;
/
```

```
alter table big_table add constraint
big_table_pk primary key(id);
```

```
exec dbms_stats.gather_table_stats( user, 'BIG_TABLE', estimate_percent=> 1);
```

我对表估算了基准统计信息。与主键关联的索引将在创建时自动计算统计信息。

## 编码规范

本书中我使用的、想要指出的唯一编码规范是我在 PL/SQL 代码中命名变量的方式。例如，请考虑如下包体：

```
create or replace package body my_pkg
as
g_variable varchar2(25);
procedure p( p_variable in varchar2 )
is
l_variable varchar2(25);
begin
null;
end;
end;
/
```

