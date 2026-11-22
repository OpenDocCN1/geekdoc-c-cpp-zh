
Note You may get slightly different results if the date was stored when Standard time zone was in effect and then retrieved when Daylight Savings time is in effect. The output in the prior example would show a two-hour difference instead of what you would intuitively think would be a one-hour difference. I only point this out to drive home the fact that time-zone math is much more complex than it appears!

The TIMESTAMP WITH LOCAL TIME ZONE provides sufficient support for most applications, if you need not remember the source time zone, but only need a datatype that provides consistent worldwide handling of date/time types. Additionally, the TIMESTAMP() with LOCAL TIME ZONE provides you the equivalent of a DATE type with time zone support—it consumes 7 bytes of storage and the ability to have the dates stored normalized in UTC form.

One caveat with regard to the TIMESTAMP WITH LOCAL TIME ZONE type is that once you create tables with this column, you will find your database's time zone is frozen—and you will not be able to change it:

```
EODA@ORA12CR1> alter database set time_zone = 'PST';
alter database set time_zone = 'PST'
*
ERROR at line 1:
ORA-30097: cannot alter database timezone when database has
TIMESTAMP WITH LOCAL TIME ZONE columns

EODA@ORA12CR1> oerr ora 30097
30097, 00000, "cannot alter database timezone when database has
// 'Cause: An attempt was made to alter database timezone with
// TIMESTAMP WITH LOCAL TIME ZONE column in the database.
// 'Action: Either do not alter database timezone or first drop all the
// TIMESTAMP WITH LOCAL TIME ZONE columns.
```

It should be obvious why: if you were to change the database's time zone, you would have to rewrite every single table with a TIMESTAMP WITH LOCAL TIME ZONE because their current values would be wrong, given the new time zone!

## INTERVAL Type

We briefly saw INTERVAL type used in the previous section. It is a way to represent a duration of time or an interval of time. There are two interval types we'll discuss in this section: the YEAR TO MONTH type, which is capable of storing a duration of time specified in years and months, and the DAY TO SECOND type, which is capable of storing a duration of time in days, hours, minutes, and seconds (including fractional seconds).

Before we get into the specifics of the two INTERVAL types, I'd like to look at the EXTRACT built-in function, which can be very useful when working with this type. The EXTRACT built-in function works on TIMESTAMPs and INTERVALs, and it returns various bits of information from them, such as the time zone from a TIMESTAMP or the hours/days/minutes from an INTERVAL. Let's use the previous example, where we got the INTERVAL of 380 days, 10 hours, 20 minutes, and 29.878 seconds:

```
EODA@ORA12CR1> select dt2-dt1
from (select to_timestamp('29-feb-2000 01:02:03.122000',
       'dd-mon-yyyy hh24:mi:ss.ff') dt1,
     to_timestamp('15-mar-2001 11:22:33.000000',
       'dd-mon-yyyy hh24:mi:ss.ff') dt2
   from dual)
/
'd-mon-yyyy hh24:mi:ss.ff') dt2
```

### DT2-DT1

```
+000000380 10:20:29.878000000
```

We can use EXTRACT to see how easy it is to pull out each bit of information:

```
EODA@ORA12CR1> select extract( day from dt2-dt1 ) day,
       extract( hour from dt2-dt1 ) hour,
       extract( minute from dt2-dt1 ) minute,
       extract( second from dt2-dt1 ) second
       from (select to_timestamp('29-feb-2000 01:02:03.122000',
       'dd-mon-yyyy hh24:mi:ss.ff') dt1,
       to_timestamp('15-mar-2000 11:22:33.000000',
       'dd-mon-yyyy hh24:mi:ss.ff') dt2
       from dual )
      /
```

| DAY | HOUR | MINUTE | SECOND |
| --- | --- | --- | --- |
| 380 | 10 | 20 | 29.878 |

Additionally, we've already seen the NUMTOYMINTERVAL and the NUMTODSINTERVAL for creating YEAR TO MONTH AND DAY TO SECOND intervals. I find these functions to be the easiest way to create instances of INTERVAL types—over and above the string conversion functions. Rather than concatenate a bunch of numbers representing the days, hours, minutes, and seconds representing some interval together, I'd rather add up four calls to NUMTODSINTERVAL to do the same.

The INTERVAL type can be used to store not just durations, but times as well in a way. For example, if you want to store a specific date and time, you have the DATE or TIMESTAMP types. But what if you want to store just the time 8:00 a.m.? The INTERVAL type would be handy for that (the INTERVAL DAY TO SECOND type in particular).

## INTERVAL YEAR TO MONTH

The syntax for INTERVAL YEAR TO MONTH is straightforward

```
INTERVAL YEAR(n) TO MONTH
```

where N is an optional number of digits to support for the number of years and varies from 0 to 9, with a default of 2 (to store a number of years from 0 to 99). It allows you to store any number of years (up to nine digits' worth, anyway) and months. The function I prefer to use to create INTERVAL instances of this type is NUMTOYMINTERVAL. For example, to create an interval of five years and two months, we can use the following:

```
EODA@ORA12CR1> select numtoyminterval(5,'year')+numtoyminterval(2,'month') from dual;
```

```
NUMTOYMINTERVAL(5,'YEAR')+NUMTOYMINTERVAL(2,'MONTH')
```

```
+000000005-02
```

Or, using a single call and the fact that a year has 12 months, we can use the following approach:

```
EODA@ORA12CR1> select numtoyminterval(5*12+2,'month') from dual;
NUMTOYMINTERVAL(5*12+2,'month')
-----------------------------------
+000000005-02
```

Either approach works well. Another function, TO_YMINTERVAL, can be used to convert a string into a year/month interval type:

```
EODA@ORA12CR1> select to_yminterval( '5-2' ) from dual;
TO_YMINTERVAL('5-2')
-----------------------------------
+000000005-02
```

But since the vast majority of the time I have the year and months in two NUMBER fields in my application, I find the NUMTOYMINTERVAL function to be more useful, as opposed to building a formatted string from the numbers. Lastly, you can just use the INTERVAL type right in SQL, bypassing the functions altogether.

```
EODA@ORA12CR1> select interval '5-2' year to month from dual;
INTERVAL'5-2'YEARTOMONTH
-----------------------------------
+05-02
```

## INTERVAL DAY TO SECOND

The syntax for the INTERVAL DAY TO SECOND type is straightforward

```
INTERVAL DAY(n) TO SECOND(m)
```

where N is an optional number of digits to support for the day component and varies from 0 to 9, with a default of 2. M is the number of digits to preserve in the fractional part of the seconds field and varies from 0 to 9, with a default of 6. Once again, the function I prefer to use to create instances of these INTERVAL type is NUMTODSINTERVAL:

```
EODA@ORA12CR1> select numtodsinterval( 10, 'day' ) +
   numtodsinterval( 2, 'hour' ) +
   numtodsinterval( 3, 'minute' ) +
   numtodsinterval( 2.3312, 'second' )
   from dual;
NUMTODSINTERVAL(10,'DAY')+NUMTODSINTERVAL(2,'HOUR')+NUMTODSINTERVAL(3,'MINUTE')+NUMTODSINTERVAL(2.3312,'SECOND')
+000000010 02:03:02.331200000
```

or simply

```
EODA@ORA12CR1> select numtodsinterval( 10*86400+2*3600+3*60+2.3312 , 'second' ) from dual;
NUMTODSINTERVAL(10*86400+2*3600+3*60+2.3312,'SECOND')
----------------------------------------
+000000010 02:03:02.331200000
```

using the fact that there are 86,400 seconds in a day, 3,600 seconds in an hour, and so on. Alternatively, as before, we can use the TO_DSINTERVAL function to convert a string into a DAY TO SECOND interval

```
EODA@ORA12CR1> select to_dsinterval( ' 02:03:02.3312 ' ) from dual;
TO_DSINTERVAL(' 02:03:02.3312 ')
----------------------------------------
+000000010 02:03:02.331200000
```

or just using an INTERVAL literal in SQL itself

```
EODA@ORA12CR1> select interval ' 02:03:02.3312' day to second from dual;
INTERVAL ' 02:03:02.3312' DAYTOSECOND
----------------------------------------
+10 02:03:02.331200
```

## LOB Types

LOBs, or large objects, are the source of much confusion, in my experience. They are a misunderstood datatype, both in how they are implemented and how best to use them. This section provides an overview of how LOBs are stored physically and the considerations you must take into account when using a LOB type. They have many optional settings, and getting the right mix for your application is crucial.

There are four types of LOBs supported in Oracle:

- CLOB: A character LOB. This type is used to store large amounts of textual information, such as XML or just plain text. This datatype is subject to character set translation—that is, the characters in this field will be converted from the database’s character set to the client’s character set upon retrieval, and from the client’s character set to the database’s character set upon modification.
- NCLOB: Another type of character LOB. The character set of the data stored in this column is the national character set of the database, not the default character set of the database.
- BLOB: A binary LOB. This type is used to store large amounts of binary information, such as word processing documents, images, and anything else you can imagine. It is not subject to character set translation. Whatever bits and bytes the application writes into a BLOB are what is returned by the BLOB.
- BFILE: A binary file LOB. This is more of a pointer than a database-stored entity. The only thing stored in the database with a BFILE is a pointer to a file in the operating system. The file is maintained outside of the database and is not really part of the database at all. A BFILE provides read-only access to the contents of the file.
