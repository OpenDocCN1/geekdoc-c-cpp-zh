

```
8 from (
 9 select *
10 from (
11 select active,
12 name,
13 case when name like '%ga mem%' then round(value/1024/1024,1) else value end val
14 from sess_stats
15 where active < 275
16 )
17 pivot (
18 max(val) for name in (
19 'session pga memory' as "PGA",
20 'total: session pga memory' as "tot PGA",
21 'physical writes direct temporary tablespace' as "temp write",
22 'total: physical writes direct temporary tablespace' as "tot writes temp"
23 )
24 )
25 order by active
26 /
```

| ACTIVE | PGA | tot PGA | temp write | tot writes | temp | WRITES_DIFF |
|---|---|---|---|---|---|---|
| 0 | 3.5 | 7.6 | 0 | 0 | 0 | 0 |
| 1 | 15.2 | 19.5 | 11.90 | 0 | 0 | 0 |
| 26 | 15.2 | 195.6 | 176.10 | 0 | 243,387 | 243,387 |
| 51 | 7.7 | 292.7 | 97.10 | 1,045 | 518,246 | 274,859 |
| 76 | 5.2 | 188.7 | -104.00 | 3,066 | 941,324 | 423,078 |
| 101 | 5.2 | 232.6 | 43.90 | 6,323 | 1,834,035 | 892,711 |
| 126 | 5.2 | 291.8 | 59.20 | 6,351 | 3,021,485 | 1,187,450 |
| 151 | 5.1 | 345.0 | 53.20 | 6,326 | 4,783,879 | 1,762,394 |
| 177 | 5.0 | 403.3 | 58.30 | 6,321 | 8,603,295 | 3,819,416 |
| 201 | 5.2 | 453.2 | 49.90 | 6,327 | 12,848,568 | 4,245,273 |
| 226 | 4.8 | 507.5 | 54.30 | 6,333 | 15,225,399 | 2,376,831 |
| 251 | 5.1 | 562.2 | 54.70 | 6,315 | 17,579,502 | 2,354,103 |

12 rows selected.

Before we analyze the results, let's look at the query I used for reporting. My query uses a feature, available starting with Oracle 11g Release 1, called pivot to pivot a result set. Here's an alternate way to write lines 11 through 22 of that SQL query that would work in 10g Release 2 and before:

```
11 select active,
12 max( decode(name,'session pga memory',val)) pga,
13 max( decode(name,'total: session pga memory',val)) as "tot PGA",
14 max( decode(name,'physical writes direct temporary tablespace',val)) as "temp write",
15 max( decode(name,'total: physical writes direct temporary tablespace',val)) as "tot writes temp"
```

```
16  select active,
17         name,
18         case when name like '%ga mem%' then round(value/1024/1024,1) else value end val
19  from sess_stats
20  where active < 275
21  group by active
22  )
23
24  )
```

This part of the query retrieved the records from the table of metrics when there were less than 275 active sessions, converted the metrics for memory (UGA/PGA memory) from bytes into megabytes, and then pivoted—turned rows into columns—on the four interesting metrics. Once we got those four metrics in a single record, we used analytics (the LAG() function specifically) to add to each row the prior rows’ total observed PGA and total observed I/O to temp so we could easily see the incremental differences in these values. Back to the data—as you can see, when I had a few active sessions, my sorts were performed entirely in memory. For an active session count of 1 to somewhere less than 50, I could sort entirely in memory. However, by the time I had 50 users logged in and actively sorting, the database started reeling in the amount of memory I was allowed to use at a time. It would have taken a couple of minutes before the amount of PGA being used fell back within acceptable limits (the 256MB request), but eventually it would at 15 active user sessions levels. The amount of PGA memory allocated to the session we were working on dropped from 15.2MB to 7.7MB and variations on that theme. Just the 5.2MB (remember, part of that PGA memory was not work (sorting) allocations, but for other and various things; just the act of logging in, creating a session, 5MB PGA allocated). The total PGA allowed by the system remained within tolerable limits until something like 126 users. At that point, I started to exceed on a regular basis the PGA_AGGREGATE_TARGET, and continued to do so until the end of the test. I gave the database instance in this case an impossible task; the very act of having 126 users, mostly executing PL/SQL, plus the sort they were all requesting, just did not fit into the 256MB of RAM I had targeted. It simply could not be done. Each session therefore used as little memory as possible, but had to allocate as much memory as it needed. By the time I finished this test, the active sessions were using a total of about 560MB of PGA memory—as little as they could.

You should, however, consider what that output would look like under a manual memory management situation. Suppose the SORT_AREA_SIZE had been set to 5MB. The math is very straightforward: each session would be able to perform the sort in RAM (or virtual memory as the machine ran out of real RAM), and thus would consume 6MB to 7MB of RAM per session (the amount used without sorting to disk in the previous single-user case). The memory use would look something like this:

```
EODA@ORA12CR1> column total_pga format 9,999
EODA@ORA12CR1> with data(users)
2 as
3 (select 1 users from dual
4 union all
5 select users+25 from data where users+25 <= 275)
6 select users, my_pga, 7*users total_pga
7 from data
8
9 order by users
```

| USERS | MY_PGA | TOTAL_PGA |
|---|---|---|
| 1 | 7 | 7 |
| 26 | 7 | 182 |
| 51 | 7 | 357 |
| 76 | 7 | 532 |
| 101 | 7 | 707 |
| 126 | 7 | 882 |
| 151 | 7 | 1,057 |
| 176 | 7 | 1,232 |
| 201 | 7 | 1,407 |
| 226 | 7 | 1,582 |
| 251 | 7 | 1,757 |

11 rows selected.

Note This query uses a technique—recursive subquery factoring—that is available only in Oracle 11g Release 2 and above. It will not work in earlier releases.

Had I run this test (I have 2GB of real memory on this server and my SGA is 256MB), by the time I got to 250 users, the machine would have begun paging and swapping to the point where it would have been impossible to continue; at 500 users I would have allocated around 3,514MB of RAM! So, the DBA would probably not set the SORT_AREA_SIZE to 5MB on this system, but rather to about 0.5 MB, in an attempt to keep the maximum PGA usage at a bearable level at peak. At 500 users, I would have had about 500MB of PGA allocated, perhaps similar to what we observed with automatic memory management, but even when there were fewer users, we would still have written to temp rather than performing the sort in memory.

Manual memory management represents a very predictable—but suboptimal—use of memory as the workload increases or decreases over time. Automatic PGA memory management was designed specifically to allow a small community of users to use as much RAM as possible when it was available, to back off on this allocation over time as the load increased, and increase the amount of RAM allocated for individual operations over time as the load decreased.

## Using PGA_AGGREGATE_TARGET to Control Memory Allocation

Earlier, I wrote that “in theory” we can use the PGA_AGGREGATE_TARGET to control the overall amount of PGA memory used by the instance. We saw in the last example that this is not a hard limit, however. The instance will attempt to stay within the bounds of the PGA_AGGREGATE_TARGET, but if it can’t, it won’t stop processing; rather, it will just be forced to exceed that threshold.

Another reason this limit is “theory” is because work areas, though large contributors to PGA memory, are not the only contributors to PGA memory. Many factors contribute to PGA memory allocation and only the work areas are under the control of the database instance. If you create and execute a PL/SQL block of code that fills in a large array with data in dedicated server mode where the UGA is in the PGA, Oracle can’t do anything but allow you to do it.

Consider the following quick example. We'll create a package that can hold some persistent (global) data in the server:

```
EODA@ORA12CR1> create or replace package demo_pkg
  2  as
  3      type array is table of char(2000) index by binary_integer;
  4      g_data array;
  5  end;
  6  /
Package created.
```

Now we'll measure the amount of memory our session is currently using in the PGA/UGA (I used a dedicated server in this example, so the UGA is a subset of the PGA memory):

```
EODA@ORA12CR1> select a.name, to_char(b.value, '999,999,999') bytes,
   2       to_char(round(b.value/1024/1024,1), '99,999.9' ) mbytes
   3   from v$statname a, v$mystat b
   4   where a.statistic# = b.statistic#
   5     and a.name like '%ga memory%';
```

| NAME | BYTES | MBYTES |
|---|---|---|
| session uga memory | 1,526,568 | 1.5 |
| session uga memory max | 1,526,568 | 1.5 |
| session pga memory | 2,208,088 | 2.1 |
| session pga memory max | 2,208,088 | 2.1 |

Initially we are using about 2.1MB of PGA memory in our session (as a result of compiling a PL/SQL package, running this query, etc.). Now, we'll run our query against T again using the same 256MB PGA_AGGREGATE_TARGET (this was done in an otherwise idle instance; we are the only session requiring memory right now):

```
EODA@ORA12CR1> set autotrace traceonly statistics;
EODA@ORA12CR1> select * from t order by 1,2,3,4;
72616 rows selected.
```

| Value | Metric |
|---|---|
| 105 | recursive calls |
| 0 | db block gets |
| 1103 | consistent gets |
| 93 | physical reads |
| 0 | redo size |
| 3665844 | bytes sent via SQL*Net to client |
| 53795 | bytes received via SQL*Net from client |
| 4843 | SQL*Net roundtrips to/from client |
| 1 | sorts (memory) |
| 0 | sorts (disk) |
| 72616 | rows processed |

```
EODA@ORA12CR1> set autotrace off
```

