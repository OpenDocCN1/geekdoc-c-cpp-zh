When you add the NLS_DATE_LANGUAGE parameter to the function, you can override the NLS setting for the database. The following resets the NLS_DATE_LANGUAGE parameter to French:

```
SQL> DECLARE
  2   today DATE := SYSDATE;
  3   BEGIN
  4   dbms_output.put_line(TO_CHAR(today,'Mon DD, YYYY'
  5                        ,'NLS_DATE_LANGUAGE = FRENCH'));
  6   END;
  7   /
```

This then prints the date in the French style, which adds a period after the abbreviation of the month, like

![](bbox=[0.13, 0.34, 0.3, 0.36])

# TO_DSINTERVAL Function

The TO_DSINTERVAL function converts a string literal (like the CHAR, VARCHAR2, NCHAR, or NVARCHAR2 data type) to an INTERVAL DAY TO SECOND data type. The SQL format is days, hours, minutes, and seconds, where all values use integers. The integer range is 0 to 999,999,999 for days, 0 to 23 for hours, and 0 to 59 for minutes and seconds.

The following example determines when a rental is over 10 days past due:

```
SQL> SELECT r.rental_id
  2   FROM   rental r
  3   WHERE  r.check_out_date + TO_DSINTERVAL('10 00:00:00') <
  4          TRUNC(SYSDATE);
```

This returns all rentals checked out more than 10 days ago. The TO_DSINTERVAL function is most useful when you need to add a fractional time equivalent less than a day, where a day is simply an integer of 1.

# TO_TIMESTAMP Function

The TO_TIMESTAMP function lets you convert a string expression into a timestamp. The prototype for this is

```
TO_TIMESTAMP(expression [, format_mask [, nls_param ]])
```

The example demonstrates a call to the TO_TIMESTAMP function:

```
SQL> DECLARE
  2   source TIMESTAMP := TO_TIMESTAMP('30-SEP-07 15:17:04'
  3                                    ,'DD-MON-YYYY HH24:MI:SS');
  4   BEGIN
  5   dbms_output.put_line(TO_CHAR(source
  6                                ,'Mon DD, YYYY HH:MI:SS AM'));
  7   END;
  8   /
```