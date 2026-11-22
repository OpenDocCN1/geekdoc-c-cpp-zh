While your date will reflect the current system date, this prints the day this was written:

![](bbox=[0.06, 0.135, 0.25, 0.155])

When you add the NLS_DATE_LANGUAGE parameter to the function, you can override the NLS setting for the database. The following resets the NLS_DATE_LANGUAGE parameter to French:

```
```sql
SQL> DECLARE
 2   today DATE := SYSDATE;
 3  BEGIN
 4   dbms_output.put_line(TO_CHAR(today, 'Mon DD, YYYY',
 5                        ,'NLS_DATE_LANGUAGE = FRENCH'));
 6  END;
 7  /
```
```

This then prints the date in the French style, which adds a period after the abbreviation of the month, like

![](bbox=[0.06, 0.39, 0.25, 0.41])

# # Converting a Number to a Character String

Converting numbers to characters works much like converting dates to characters. The following illustrates converting a number to a formatted dollar amount in American English:

```
```sql
SQL> DECLARE
 2   amount NUMBER := 2.9;
 3  BEGIN
 4   dbms_output.put_line(TO_CHAR (amount, '$9,999.90'));
 5  END;
 6  /
```
```

The format mask prints a digit if one is found when there's a 9 and always print a 0 when there is no value. The format mask substitutes a 0 since there is no value in the hundredths placeholder, printing

![](bbox=[0.06, 0.67, 0.15, 0.69])

Adding the NLS parameter, you can now format the currency return in Euros:

```
```sql
SQL> DECLARE
 2   amount NUMBER := 2.9;
 3  BEGIN
 4   dbms_output.put_line(TO_CHAR (amount, '9,999.90L',
 5                        ,'nls_currency = EUR'));
 6  END;
 7  /
```
```

This prints

![](bbox=[0.06, 0.87, 0.15, 0.89])