The following is an example of the LAST_DAY function:

```
SQL> SELECT SYSDATE AS today
  2  , LAST_DAY(SYSDATE) AS last_day
  3  FROM dual 1;
```

It returns

| TODAY | LAST_DAY |
|---|---|
| 17-APR-13 | 30-APR-13 |

Adding 1 to the LAST_DAY function return yields the first day of the next month, like

```
SQL> SELECT SYSDATE AS today
  2  , LAST_DAY(SYSDATE) + 1 AS first_day
  3  FROM dual;
```

It returns

| TODAY | FIRST_DAY |
|---|---|
| 17-APR-13 | 01-MAY-13 |

# LOCALTIMESTAMP Function

The LOCALTIMESTAMP function lets you see the local time, not the server time. Before you test this function on a local server, you should alter your session. You can do so with this command:

```
SQL> ALTER SESSION SET TIME_ZONE = '-8:00';
```

Now run the following query, which will show you an eight-hour difference between the two dates:

```
SQL> COLUMN current_timestamp FORMAT A36
SQL> COLUMN localtimestamp FORMAT A30
SQL> SELECT CURRENT_TIMESTAMP
  2  , LOCALTIMESTAMP
  3  FROM dual;
```

It shows the following results:

| CURRENT_TIMESTAMP | LOCALTIMESTAMP |
|---|---|
| 17-APR-13 08.02.53.883000 PM -08:00 | 17-APR-13 08.02.53.883000 PM |

# MONTHS_BETWEEN Function

The MONTHS_BETWEEN function calculates the number of months and fractional equivalent between two dates. It works like this:

```
SQL> SELECT MONTHS_BETWEEN(
  2  TO_DATE('07-04-2012','MM-DD-YYYY')
```