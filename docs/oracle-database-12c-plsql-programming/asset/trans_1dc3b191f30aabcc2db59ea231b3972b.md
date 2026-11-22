

世纪和年份字节（DUMP 输出中的 120,105）采用超 100 表示法存储。您需要从中减去 100 才能确定正确的世纪和年份。采用超 100 表示法的原因是支持公元前（BC）和公元后（AD）日期。如果从世纪字节中减去 100 得到负数，则表示是公元前日期。例如：

```
EODA@ORA12CR1> insert into t (x) values
  2  ( to_date( '01-jan-4712bc',
  3          'dd-mon-yyyybc hh24:mi:ss' ) );
1 row created.

EODA@ORA12CR1> select x, dump(x,10) d from t;

X                   D
------------------------------------------------
25-JUN-05 Typ=12 Len=7: 120,105,6,25,13,2,1
01-JAN-12 Typ=12 Len=7: 53,88,1,1,1,1,1
```

因此，当我们插入 01-JAN-4712BC 时，世纪字节为 53，53 - 100 = -47，即我们插入的世纪。因为它是负数，我们知道这是公元前日期。这种存储格式还允许日期以二进制方式自然排序。由于公元前 4712 年早于公元前 1710 年，我们希望二进制表示支持这种顺序。通过转储这两个日期，我们可以看到 01-JAN-4710BC 大于公元前 4712 年的同一天，因此它们可以很好地排序和比较。

```
EODA@ORA12CR1> insert into t (x) values
  2  ( to_date( '01-jan-4710bc',
  3          'dd-mon-yyyybc hh24:mi:ss' ) );
1 row created.

EODA@ORA12CR1> select x, dump(x,10) d from t;

X                   D
------------------------------------------------
25-JUN-05 Typ=12 Len=7: 120,105,6,25,13,2,1
01-JAN-12 Typ=12 Len=7: 53,88,1,1,1,1,1
01-JAN-10 Typ=12 Len=7: 53,90,1,1,1,1,1
```

月和日字节（即接下来的两个字段）以自然方式存储，未做任何修改。因此，6 月 25 日使用的月字节为 6，日字节为 25。小时、分钟和秒字段采用超 1 表示法存储，这意味着我们需要从每个分量中减去 1 才能看到实际时间。因此，午夜在日期字段中表示为 1,1,1。

正如您所见，这种 7 字节格式天然可排序——它是一个 7 字节字段，可以非常高效地以二进制方式从小到大（或反之）排序。此外，其结构允许轻松截断，而无需将日期转换为其他格式。例如，将我们刚刚存储的日期（25-JUN-2005 12:01:00）截断到天（删除小时、分钟、秒）非常简单。只需将后三个字节设置为 1,1,1，时间分量就等同于被擦除。请考虑一个新表 T，并执行以下插入操作：

```
EODA@ORA12CR1> create table t ( what varchar2(10), x date );
Table created.

EODA@ORA12CR1> insert into t (what, x) values
  2  ( 'orig',
  3      to_date( '25-jun-2005 12:01:00',
  4          'dd-mon-yyyy hh24:mi:ss' ) );
1 row created.
```

```
EODA@ORA12CR1> insert into t (what, x)
  2  select 'minute', trunc(x,'mi') from t
  3  union all
  4  select 'day', trunc(x,'dd') from t
  5  union all
  6  select 'month', trunc(x,'mm') from t
  7  union all
  8  select 'year', trunc(x,'y') from t
  9  /

9 rows created.
```

```
EODA@ORA12CR1> select what, x, dump(x,10) d from t;
```

| 内容 | 日期 | D |
|---|---|---|
| orig | 25-JUN-05 | Typ=12 Len=7: 120,105,6,25,13,2,1 |
| minute | 25-JUN-05 | Typ=12 Len=7: 120,105,6,25,13,2,1 |
| day | 25-JUN-05 | Typ=12 Len=7: 120,105,6,25,1,1,1 |
| month | 01-JUN-05 | Typ=12 Len=7: 120,105,6,1,1,1,1 |
| year | 01-JAN-05 | Typ=12 Len=7: 120,105,1,1,1,1,1 |

要将该日期截断到年份，数据库只需在最后 5 个字节中填入 1——这是一个非常快速的操作。现在我们拥有一个可排序、可比较的 DATE 字段，已截断到年份级别，并且以最高效的方式实现。

## 向 DATE 添加或减去时间

我经常被问到的一个问题是：“如何向 DATE 类型添加时间或从中减去时间？”例如，如何向 DATE 添加一天、八小时、一年或一个月，等等。您通常会使用三种技术：

- 向 DATE 直接添加一个数字。向 DATE 添加 1 是添加 1 天的方法。因此，向 DATE 添加 1/24 会添加 1 小时，以此类推。
- 您可以使用稍后描述的 INTERVAL 类型来添加时间单位。INTERVAL 类型支持两种粒度级别：年和月，或天/小时/分钟/秒。也就是说，您可以拥有若干年和月的间隔，或若干天、小时、分钟和秒的间隔。
- 使用内置的 ADD_MONTHS 函数添加月份。由于添加一个月通常不像添加 28 到 31 天那样简单，因此实现了一个特殊用途函数来便于此操作。

表 12-3 演示了您用于向日期添加（或当然也可以减去）N 个时间单位的技术。

### 表 12-3. 向日期添加时间

| 时间单位 | 操作 | 描述 |
|---|---|---|
| N 秒 | DATE + n/24/60/60 DATE + n/86400 DATE + NUMTODSINTERVAL(n, 'second') | 一天有 86,400 秒。由于添加 1 会添加一天，因此添加 1/86400 会向日期添加一秒。我更偏爱 n/24/60/60 技术而非 1/86400 技术。两者等效。更易读的方法是使用 NUMTODSINTERVAL（数字转天/秒间隔）来添加 N 秒。 |
| N 分钟 | DATE + n/24/60 DATE + n/1440 DATE + NUMTODSINTERVAL(n, 'minute') | 一天有 1,440 分钟。因此添加 1/1440 会向 DATE 添加一分钟。更易读的方法是使用 NUMTODSINTERVAL 函数。 |
| N 小时 | DATE + n/24 DATE + NUMTODSINTERVAL(n, 'hour') | 一天有 24 小时。因此添加 1/24 会向 DATE 添加一小时。更易读的方法是使用 NUMTODSINTERVAL 函数。 |
| N 天 | DATE + n | 只需向 DATE 添加 N 即可添加或减去 N 天。 |
| N 周 | DATE + 7*n | 一周是七天，因此只需将 7 乘以周数即可添加或减去。 |
| N 个月 | ADD_MONTHS(DATE,n) DATE + NUMTOYMINTERVAL(n, 'month') | 您可以使用 ADD_MONTHS 内置函数，或向 DATE 添加 N 个月的间隔。请参见稍后关于将月间隔与 DATE 一起使用的重要注意事项。 |
| N 年 | ADD_MONTHS(DATE,12*n) DATE + NUMTOYMINTERVAL(n, 'year') | 您可以使用 ADD_MONTHS 内置函数并配合 12*n 来添加或减去 N 年。使用年间隔也可实现类似目标，但请参见稍后关于将年间隔与日期一起使用的重要注意事项。 |

总的来说，在使用 Oracle DATE 类型时，我建议如下：

- 使用 NUMTODSINTERVAL 内置函数添加小时、分钟和秒。
- 添加一个简单数字来添加天数。
- 使用 ADD_MONTHS 内置函数添加月份和年份。

我不建议使用 NUMTOYMINTERVAL 函数（用于添加月份和年份）。原因与函数在月末的行为方式有关。

ADD_MONTHS 函数会特殊处理月末日期。实际上，它会为我们舍入日期——如果向一个有 31 天的月份添加一个月，而下个月少于 31 天，ADD_MONTHS 将返回下个月的最后一天。此外，向一个月的最后一天添加一个月会得到下个月的最后一天。当向一个有 30 天或更少天数的月份添加一个月时，我们可以看到这一点：

```
EODA@ORA12CR1> alter session set nls_date_format = 'dd-mon-yyyy hh24:mi:ss';
Session altered.
```

```
EODA@ORA12CR1> select dt, add_months(dt,1)
  2  from (select to_date('29-feb-2000', 'dd-mon-yyyy') dt from dual )
  3  /
```

```
DT                  ADD_MONTHS(DT,1)
-------------------------------------------
29-feb-2000 00:00:00 31-mar-2000 00:00:00
```

```
EODA@ORA12CR1> select dt, add_months(dt,1)
  2   from (select to_date('28-feb-2001','dd-mon-yyyy') dt from dual )
  3  /
```

```
DT                  ADD_MONTHS(DT,1)
-------------------------------------------
28-feb-2001 00:00:00 31-mar-2001 00:00:00
```

```
EODA@ORA12CR1> select dt, add_months(dt,1)
  2   from (select to_date('30-jan-2001','dd-mon-yyyy') dt from dual )
  3  /
```

```
DT                  ADD_MONTHS(DT,1)
-------------------------------------------
30-jan-2001 00:00:00 28-feb-2001 00:00:00
```

```
DT                  ADD_MONTHS(DT,1)
-------------------------------------------
30-jan-2000 00:00:00 29-feb-2000 00:00:00
```

看看向 2000 年 2 月 29 日添加一个月的结果如何变成了 2000 年 3 月 31 日？2 月 29 日是该月的最后一天，因此 ADD_MONTHS 返回了下个月的最后一天。此外，请注意向 2000 年和 2001 年 1 月 30 日添加一个月分别得到了 2000 年和 2001 年 2 月的最后一天：

如果将此与添加间隔的工作方式进行比较，我们会看到非常不同的结果：

```
EODA@ORA12CR1> select dt, dt+numtoyminterval(1,'month')
  2   from (select to_date('29-feb-2000','dd-mon-yyyy') dt from dual )
  3  /
```

```
DT                  DT+NUMTOYMINTERVAL(1
-------------------------------------------
29-feb-2000 00:00:00 29-mar-2000 00:00:00
```

```
EODA@ORA12CR1> select dt, dt+numtoyminterval(1,'month')
  2   from (select to_date('28-feb-2001','dd-mon-yyyy') dt from dual )
  3  /
```

```
DT                  DT+NUMTOYMINTERVAL(1
-------------------------------------------
28-feb-2001 00:00:00 28-mar-2001 00:00:00
```

请注意，生成的日期不是下个月的最后一天，而是下个月的*同一天*。这种行为可以说是可以接受的，但请考虑当生成的月份没有那么多天时会发生什么：

```
EODA@ORA12CR1> select dt, dt+numtoyminterval(1,'month')
  2   from (select to_date('30-jan-2001','dd-mon-yyyy') dt from dual )
  3  /
select dt, dt+numtoyminterval(1,'month')
                          *
```

