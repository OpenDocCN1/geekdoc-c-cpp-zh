| Date Function | Description |
| :--- | :--- |
| ROUND | Shaves off the decimal portion of a DATE when the current date-time is before noon. Alternatively, it adds the complement of the decimal to make the day midnight of the next day. Use it like this: SELECT ROUND(SYSDATE) FROM dual; |
| SYSDATE | Finds the current system date: SELECT SYSDATE FROM dual; |
| TO_CHAR | Lets you apply a format to a date, like so: SELECT TO_CHAR(SYSDATE, 'DD-MON-YYYY HH24:MI:SS') FROM dual; Supports the following format syntax: DD – Two-digit day MM – Two-digit month MON – Three-character month, based on NLS_LANG value YY – Two-digit year YYYY – Two-digit absolute year RR – Two-digit relative year HR – Two-digit hour, values 1 to 12 HH24 – Two-digit hour, values 0 to 23 MI – Two-digit minutes, values 0 to 59 SS – Two-digit seconds, values 0 to 59 |
| TO_DATE | Converts a string to a DATE data type. Lets you convert to nonstandard DATE format masks, which come from external import sources. The default format masks of DD-MON-RR and DD-MON-YYYY also work with the TO_DATE function but can be cast to a DATE with the CAST function. The TO_DATE function would convert a Perl default format date string to a DATE with this syntax: SELECT TO_DATE('2011-07-14', 'YYYY-MM-DD') FROM dual; |

# TABLE B-8. Oracle Built-in Date Functions

The EXTRACT function lets you find an integer equivalent of a month, day, or year for any DATE data type. Blending the conditional CASE operator with the EXTRACT date function, you can write a statement that finds transaction_amount values for a given month. The following is such a statement:

```
SQL> SELECT CASE
   2    WHEN EXTRACT(MONTH FROM transaction_date) = 1 AND
   3         EXTRACT(YEAR FROM transaction_date) = 2011 THEN
   4      transaction_amount
   5    END AS "January"
   6    FROM transaction;
```