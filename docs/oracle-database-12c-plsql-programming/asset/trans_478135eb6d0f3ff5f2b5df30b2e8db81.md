

接下来，使用 12c 之前的语法，将 P2014 分区通过三条独立的 DDL 语句拆分为四个分区：

```
EODA@ORA12CR1> alter table sales split partition
  2  P2014 at (to_date('01-apr-2014', 'dd-mon-yyyy'))
  3  into (partition Q1, partition Q2);
Table altered.
```

```
EODA@ORA12CR1> alter table sales split partition
  2  Q2 at (to_date('01-jul-2014', 'dd-mon-yyyy'))
  3  into (partition Q2, partition Q3);
Table altered.
```

```
EODA@ORA12CR1> alter table sales split partition
  2  Q3 at (to_date('01-oct-2014', 'dd-mon-yyyy'))
  3  into (partition Q3, partition Q4);
Table altered.
```

现在我们将显示 redo 大小统计信息和 CPU 时间的差异：

```
EODA@ORA12CR1> exec dbms_output.put_line(get_stat_val('redo size') - :r1);
4747712
```

```
EODA@ORA12CR1> exec dbms_output.put_line(dbms_utility.get_cpu_time - :c1);
16
```

由于多次拆分操作，产生了大量的 redo，因为 Oracle 多次拆分分区并重新插入行，从而导致许多 insert 语句。

接下来我们将运行完全相同的测试，只不过使用新的 12c 语法，我们将在一条 DDL 语句中将 P2014 分区拆分为四个分区（为简洁起见，此处不显示重新创建和填充表的过程）：

```
EODA@ORA12CR1> var r1 number
EODA@ORA12CR1> exec :r1 := get_stat_val('redo size');
PL/SQL procedure successfully completed.
```

```
EODA@ORA12CR1> var c1 number
EODA@ORA12CR1> exec :c1 := dbms_utility.get_cpu_time;
PL/SQL procedure successfully completed.
```

```
EODA@ORA12CR1> alter table sales split partition P2014
  2  into (partition Q1 values less than (to_date('01-apr-2014', 'dd-mon-yyyy')),
  3          partition Q2 values less than (to_date('01-jul-2014', 'dd-mon-yyyy')),
  4          partition Q3 values less than (to_date('01-oct-2014', 'dd-mon-yyyy')),
  5          partition Q4);
Table altered.
```

```
EODA@ORA12CR1> exec dbms_output.put_line(get_stat_val('redo size') - :r1);
2099288
```

```
EODA@ORA12CR1> exec dbms_output.put_line(dbms_utility.get_cpu_time - :c1);
6
```

通过单条 DDL 语句生成的 redo 量少于多个分区操作语句生成量的一半，且消耗的 CPU 时间也少于一半。具体取决于正在拆分的分区数量以及是否同时更新索引，生成的 redo 量和消耗的 CPU 可能比将维护操作拆分为多条语句要少得多。

## 级联截断

从 Oracle 12c 开始，您可以将父表/子表作为单个原子 DDL 语句同时截断。在截断级联进行期间，针对父表/子表组合发出的任何查询始终会呈现数据的读一致视图。这意味着父表/子表中的数据要么显示为两个表都已填充，要么显示为两个表都已截断。

截断级联功能通过在父表上执行 TRUNCATE ... CASCADE 语句来启动。要使级联截断发生，任何子表都必须使用 ON DELETE CASCADE 外键关系约束来定义。级联截断与分区有什么关系？在引用分区表中，您可以截断父表分区，并使其在一个事务中级联到子表分区。

让我们看一个示例。将 TRUNCATE ... CASCADE 功能应用于引用分区表，此处创建父表 ORDERS，并创建 ORDER_LINE_ITEMS 表，在外键约束上应用 ON DELETE CASCADE：

```sql
EODA@ORA12CR1> create table orders
2  (
3    order#   number primary key,
4    order_date date,
5    data     varchar2(30)
6  )
7  PARTITION BY RANGE (order_date)
8  (
9    PARTITION part_2014 VALUES LESS THAN (to_date('01-01-2015', 'dd-mm-yyyy')),
10   PARTITION part_2015 VALUES LESS THAN (to_date('01-01-2016', 'dd-mm-yyyy'))
11  )
12  /
Table created.
```

```sql
EODA@ORA12CR1> insert into orders values
2  ( 1, to_date( '01-jun-2014', 'dd-mon-yyyy' ), 'xyz' );
1 row created.
```

```sql
EODA@ORA12CR1> insert into orders values
2  ( 2, to_date( '01-jun-2015', 'dd-mon-yyyy' ), 'xyz' );
1 row created.
```

现在我们将创建 ORDER_LINE_ITEMS 表，确保包含 ON DELETE CASCADE 子句：

```sql
EODA@ORA12CR1> create table order_line_items
2  (
3    order#   number,
4    line#    number,
5    data     varchar2(30),
6    constraint ci_pk primary key(order#,line#),
7    constraint ci_fk_p foreign key(order#) references orders on delete cascade
8  )
9  partition by reference(ci_fk_p)
10 /
```

```sql
EODA@ORA12CR1> insert into order_line_items values ( 1, 1, 'yyy' );
1 row created.

EODA@ORA12CR1> insert into order_line_items values ( 2, 1, 'yyy' );
1 row created.
```

现在我们可以发出 TRUNCATE ... CASCADE，将父表分区和子表分区作为单个事务进行截断：

```sql
EODA@ORA12CR1> alter table orders truncate partition PART_2014 cascade;
Table truncated.
```

换句话说，TRUNCATE ... CASCADE 功能防止应用程序在父表截断之前看到子表已被截断。

您还可以通过以下方式截断父表和子表中的所有分区：

```sql
EODA@ORA12CR1> truncate table orders cascade;
Table truncated.
```

再说一遍，为了明确起见，级联截断父表/子表的功能不仅仅是分区功能。此功能也适用于非分区父表/子表。这允许您使用一条 DDL 语句启动截断操作，并确保数据库应用程序始终看到父表/子表分区的一致视图。

## 级联交换

在 Oracle 12c 之前，交换引用分区表的分区时，顺序大致如下：

- 1. 创建并加载父表。
- 2. 在引用分区表中创建父分区。
- 3. 交换父表并指定 UPDATE GLOBAL INDEXES。
- 4. 创建带有指向引用分区父表的外键约束的子表。
- 5. 加载子表。
- 6. 将子表与子引用分区进行交换。

从前面的步骤可以看出，访问数据库的用户可能会看到父表中有数据而子表中没有对应行的情况。在 Oracle 12c 之前，无法避免这种行为。

从 Oracle 12c 开始，您可以在一个原子 DDL 语句中交换父表/子表引用分区表的组合。一个小示例将演示这一点。首先，创建引用分区父表和子表以进行设置：

```sql
EODA@ORA12CR1> create table orders
2   ( order#
3   order_date date,
4   data      varchar2(30))
5   PARTITION BY RANGE (order_date)
6   (
7   PARTITION part_2014 VALUES LESS THAN (to_date('01-01-2015','dd-mm-yyyy')),
8   PARTITION part_2015 VALUES LESS THAN (to_date('01-01-2016','dd-mm-yyyy'))
9   );
Table created.
```

```sql
EODA@ORA12CR1> insert into orders values (1, to_date( '01-jun-2014', 'dd-mon-yyyy' ), 'xyz');
1 row created.
```

```sql
EODA@ORA12CR1> insert into orders values (2, to_date( '01-jun-2015', 'dd-mon-yyyy' ), 'xyz');
1 row created.
```

```sql
EODA@ORA12CR1> create table order_line_items
2     (order#   number,
3       line#   number,
4       data    varchar2(30),
5       constraint ci_pk primary key(order#,line#),
6       constraint ci_fk_p foreign key(order#) references orders
7       ) partition by reference(ci_fk_p);
Table created.
```

```sql
EODA@ORA12CR1> insert into order_line_items values ( 1, 1, 'yyy' );
1 row created.
```

```sql
EODA@ORA12CR1> insert into order_line_items values ( 2, 1, 'yyy' );
1 row created.
```

接下来，向引用分区表添加一个空分区：

```sql
EODA@ORA12CR1> alter table orders add partition part_2016
2     values less than (to_date('01-01-2017','dd-mm-yyyy'));
Table altered.
```

接下来，创建并加载数据的父表和子表。这些表将与引用分区表中的空分区进行交换：

```sql
EODA@ORA12CR1> create table part_2016
2     ( order#   number primary key,
3       order_date date,
4       data     varchar2(30));
Table created.
```

```sql
EODA@ORA12CR1> insert into part_2016 values (3, to_date('01-jun-2016', 'dd-mon-yyyy' ), 'xyz');
1 row created.
```

```sql
EODA@ORA12CR1> create table c_2016
2     (order#   number,
3       line#   number,
4       data    varchar2(30),
5       constraint ce1_pk primary key(order#,line#),
6       constraint ce1_fk_p foreign key(order#) references part_2016);
Table created.
```

```sql
EODA@ORA12CR1> insert into c_2016 values(3, 1, 'xyz');
1 row created.

