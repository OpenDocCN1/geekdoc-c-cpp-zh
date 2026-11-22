
TO_CHAR(RANGE_KEY_COLUMN,'DD-
15-dec-2013 00:00:00
31-dec-2013 23:59:59

EODA@ORA12CR1> select to_char(range_key_column,'dd-mon-yyyy hh24:mi:ss')
  2  from range_example partition (part_2);

TO_CHAR(RANGE_KEY_COLUMN,'DD-
01-jan-2014 00:00:00
31-dec-2014 23:59:59

You might be wondering what would happen if you inserted a date that fell outside of the upper bound. The answer is that Oracle would raise an error:

```
EODA@ORA12CR1> insert into range_example
  2  ( range_key_column, data )
  3  values
  4  ( to_date( '01-jan-2015 00:00:00',
  5           'dd-mon-yyyy hh24:mi:ss' ),
  6           'application data...' );
  7  insert into range_example *
  8  *
```

ERROR at line 1:
ORA-14400: inserted partition key does not map to any partition

There are two approaches to the preceding situation—one would be to use Interval partitioning described later or to use a catch-all partition, which we’ll demonstrate now. Suppose you want to segregate 2013 and 2014 dates into their separate partitions as we have, but you want all other dates to go into a third partition. With range partitioning, you can do this using the MAXVALUE clause, which looks like this:

```
EODA@ORA12CR1> CREATE TABLE range_example
  2  ( range_key_column date,
  3  data varchar2(20)
  4  )
  5  PARTITION BY RANGE (range_key_column)
  6  ( PARTITION part_1 VALUES LESS THAN
  7  (to_date('01/01/2014', 'dd/mm/yyyy')),
  8  PARTITION part_2 VALUES LESS THAN
  9  (to_date('01/01/2015', 'dd/mm/yyyy')),
  10 PARTITION part_3 VALUES LESS THAN
  11 (MAXVALUE)
  12 )
  13 /
```

Table created.

Now when you insert a row into that table, it will go into one of the three partitions—no row will be rejected, since partition PART_3 can take any value of RANGE_KEY_COLUMN that doesn’t go into PART_1 or PART_2 (even null values of the RANGE_KEY_COLUMN will be inserted into this new partition).

## Hash Partitioning

When hashing partitioning a table, Oracle will apply a hash function to the partition key to determine in which of the N partitions the data should be placed. Oracle recommends that N be a number that is a power of 2 (2, 4, 8, 16, and so on) to achieve the best overall distribution, and we'll see shortly that this is absolutely good advice.

### How Hash Partitioning Works

Hash partitioning is designed to achieve a good spread of data across many different devices (disks), or just to segregate data out into more manageable chunks. The hash key chosen for a table should be a column or set of columns that are unique, or at least have as many distinct values as possible to provide for a good spread of the rows across partitions. If you choose a column that has only four values, and you use two partitions, then all the rows could quite easily end up hashing to the same partition, obviating the goal of partitioning in the first place!

We will create a hash table with two partitions in this case. We will use a column named HASH_KEY_COLUMN as our partition key. Oracle will take the value in this column and determine the partition this row will be stored in by hashing that value:

```
EODA@ORA12CR1> CREATE TABLE hash_example
2   ( hash_key_column date,
3     data            varchar2(20)
4   )
5   PARTITION BY HASH (hash_key_column)
6   ( partition part_1 tablespace p1,
7     partition part_2 tablespace p2
8   )
9   /
Table created.
```

Figure 13-2 shows that Oracle will inspect the value in the HASH_KEY_COLUMN, hash it, and determine which of the two partitions a given row will appear in.

```
EODA@ORA12CR1> insert into hash_example
 2 ( hash_key_column, data )
 3 values
 4 ( to_date( '25-jun-2014' ),
 5 'application data...' );
 1 row created.

EODA@ORA12CR1> insert into hash_example
 2 ( hash_key_column, data )
 3 values
 4 ( to_date( '27-feb-2015' ),
 5 'application data...' );
 1 row created.
```

![](img/2b8389b81912e22221587e2bf29b93f3_600_0.png)

Figure 13-2. Hash partition insert example

As noted earlier, hash partitioning gives you no control over which partition a row ends up in. Oracle applies the hash function and the outcome of that hash determines where the row goes. If you want a specific row to go into partition PART_1 for whatever reason, you should not—in fact, you cannot—use hash partitioning. The row will go into whatever partition the hash function says to put it in. If you change the number of hash partitions, the data will be redistributed over all of the partitions (adding or removing a partition to a hash partitioned table will cause all of the data to be rewritten, as every row may now belong in a different partition).

Hash partitioning is most useful when you have a large table, such as the one shown in the “Reduced Administrative Burden” section, and you would like to divide and conquer it. Rather than manage one large table, you would like to have 8 or 16 smaller tables to manage. Hash partitioning is also useful to increase availability to some degree, as demonstrated in the “Increased Availability” section; the temporary loss of a single hash partition permits access to all of the remaining partitions. Some users may be affected, but there is a good chance that many will not be. Additionally, the unit of recovery is much smaller now. You do not have a single large table to restore and recover; you have a fraction of that table to recover. Lastly, hash partitioning is useful in high update contention environments, as mentioned in the “Reduced Contention in an OLTP System” section. Instead of having a single hot segment, we can hash partition a segment into 16 pieces, each of which is now receiving modifications.

### Hash Partition Using Powers of Two

I mentioned earlier that the number of partitions should be a power of two. This is easily observed to be true.

To demonstrate, we'll set up a stored procedure to automate the creation of a hash partitioned table with N partitions (N will be a parameter). This procedure will construct a dynamic query to retrieve the counts of rows by partition and then display the counts and a simple histogram of the counts by partition. Lastly, it will open this query and let us see the results. This procedure starts with the hash table creation. We will use a table named T:

```
EODA@ORA12CR1> create or replace
2  procedure hash_proc
3    ( p_hash in number,
4      p_cursor out sys_refcursor )
5  authid current_user
6  as
7    l_text     long;
8    l_template long :=
9    'select $POSS$ or , ''p$POSS.'' pname, count(*) cnt ' ||
10           'from T partition ( $PNAME$ ) union all ';
11
12  table_or_view_does_not_exist exception;
13  pragma exception_init( table_or_view_does_not_exist, -942 );
14  begin
15    begin
16      execute immediate ' drop table t';
17    exception when table_or_view_does_not_exist
18      then null;
19    end;
20    execute immediate '
21    CREATE TABLE t ( id )
22    partition by hash(id)
23    partitions ' || p_hash || '
24    as
25    select rownum
26    from all_objects';
```

Next, we will dynamically construct a query to retrieve the count of rows by partition. It does this using the template query defined earlier. For each partition, we'll gather the count using the partition-extended table name and union all of the counts together:

```
28  for x in ( select partition_name pname,
29             PARTITION_POSITION pos
30             from user_tab_partitions
31             where table_name = 'T'
32             order by partition_position )
33  loop
34    l_text := l_text ||
35    replace(
36    replace(l_template,
37    '$POSS$', x.pos),
38    '$PNAME$', x.pname );
39  end loop;
```

Now, we'll take that query and select out the partition position (PNAME) and the count of rows in that partition (CNT). Using RPAD, we'll construct a rather rudimentary but effective histogram:

```
41      open p_cursor for
42          'select pname, cnt,
43          substr(rpad(''***',30*round( cnt/max(cnt)over(),2),''*''),1,30) hg
44          from ( ' || substr( l_text, 1, length(l_text)-11 ) || ' )
45          order by oc';
46
47      end;
48      /
```

Procedure created.

If we run this with an input of 4, for four hash partitions, we would expect to see output similar to the following:

```
EODA@ORA12CR1> variable x refcursor
EODA@ORA12CR1> set autoprint on
EODA@ORA12CR1> exec hash_proc( 4, :x );
PL/SQL procedure successfully completed.

PN            CNT HG
----------------------------------------
p1            12141 ********************
p2            12178 ********************
p3            12417 ********************
p4            12105 ********************
```

The simple histogram depicted shows a nice, even distribution of data over each of the four partitions. Each has close to the same number of rows in it. However, if we simply go from four to five hash partitions, we'll see the following:

```
EODA@ORA12CR1> exec hash_proc ( 5, :x );
PL/SQL procedure successfully completed.
```

| PN | CNT | HG |
|---|---|---|
| p1 | 6102 | *********** |
| p2 | 12180 | ******************** |
| p3 | 12419 | ********************* |
| p4 | 12106 | ******************** |
| p5 | 6040 | *********** |
