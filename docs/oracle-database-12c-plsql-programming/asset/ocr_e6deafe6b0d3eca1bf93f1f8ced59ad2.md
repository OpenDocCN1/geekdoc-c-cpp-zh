# SETTING UP YOUR ENVIRONMENT

```
EODA@ORA12CR1> begin
 2    for x in ( select *
 3             from big_table
 4             where rownum <= 1000000 )
 5     loop
 6         insert into t2 values X;
 7         end loop;
 8         commit;
 9     end;
10  /
```

PL/SQL procedure successfully completed.

And finally, we'll generate the report:

```
EODA@ORA12CR1> exec runstats_pkg.rs_stop(1000000)
Run1 ran in 119 cpu hsecs
Run2 ran in 3376 cpu hsecs
Run 1 ran in 3.52% of the time
```

| Name | Run1 | Run2 | Diff |
| :--- | :--- | :--- | :--- |
| STAT...execute count | 29 | 1,000,032 | 1,000,003 |
| STAT...opened cursors cumulative | 29 | 1,000,035 | 1,000,006 |
| LATCH.shared pool | 582 | 1,001,466 | 1,000,884 |
| STAT...session logical reads | 148,818 | 1,158,009 | 1,009,191 |
| STAT...recursive calls | 183 | 1,010,218 | 1,010,035 |
| STAT...db block changes | 95,964 | 2,074,283 | 1,978,319 |
| LATCH.cache buffers chains | 443,882 | 5,462,356 | 5,018,474 |
| STAT...undo change vector size | 3,620,400 | 67,938,496 | 64,318,096 |
| STAT...KTFB alloc space (block | 109,051,904 | 176,160,768 | 67,108,864 |
| STAT...redo size | 105,698,540 | 384,717,388 | 279,018,848 |
| STAT...logical read bytes from | 1,114,251,264 | 9,300,803,584 | 8,186,552,320 |

```
Run1 latches total versus runs -- difference and pct
Run1 Run2 Diff Pct
555,593 6,795,317 6,239,724 8.18%
```

PL/SQL procedure successfully completed.

This confirms you have the RUNSTATS_PKG package installed and shows you why you should use a single SQL statement instead of a bunch of procedural code when developing applications whenever possible!

# Mystat

The mystat.sql and its companion, mystat2.sql, are used to show the increase in some Oracle “statistic” before and after an echo operation. The mystat.sql script captures the begin value of some statistic:

```
set echo off
set verify off
column value new_val V
define S="81"
```