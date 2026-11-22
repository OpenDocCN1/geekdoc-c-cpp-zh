The Cost column from the output is truncated, but initially this statement has a cost value of 50. The immediate problem with this example is that the query accesses an external table, as indicated in Line 8. Line 8 also tells us that we're processing 486KB of data because of the external table read. The biggest improvement we can make requires copying the data from the external table to an internal table. The following shows the execution plan and rows and bytes processed. Rerunning the output, the processing bytes decline from 486KB to 61 bytes. What you don't see is that the cost value drops from 50 to 34 by moving the data into an internal table.

![](bbox=[0.113, 0.243, 0.153, 0.263])

# PLAN_TABLE_OUTPUT

```
Plan hash value: 3624831533

--------------------------------------------------------------------------------
| Id | Operation             | Name               | Rows  | Bytes   |
--------------------------------------------------------------------------------
|  0 | SELECT STATEMENT      |                    |   400 | 42400   |
|  1 |  HASH UNIQUE          |                    |   400 | 42400   |
|*  2 |  HASH JOIN OUTER      |                    |   400 | 42400   |
|  3 |   VIEW                |                    |   400 | 42400   |
|  4 |    NESTED LOOPS       |                    |     7 |  1434   |
|*  5 |     HASH JOIN         | MEMBER             |    15 |  1230   |
|  6 |      TABLE ACCESS FULL| MEMBER             |     9 |   180   |
|  7 |      TABLE ACCESS FULL| CONTACT            |    15 |   930   |
|*  8 |     INDEX RANGE SCAN  | IMPORT_DATE_RANGE  |     1 |    61   |
|  9 |    TABLE ACCESS FULL  | RENTAL             |  4689 |  201K   |
--------------------------------------------------------------------------------
```

# Predicate Information (identified by operation id):

```
   2 - access("TU"."RETURN_DATE"="R"."RETURN_DATE" (+) AND
       "TU"."CHECK_OUT_DATE"="R"."CHECK_OUT_DATE"(+) AND
       "C"."CONTACT_ID"="R"."CUSTOMER_ID"(+))
   5 - access("C"."MEMBER_ID"="M"."MEMBER_ID")
   8 - access("TU"."ACCOUNT_NUMBER"="M"."ACCOUNT_NUMBER" AND
       "C"."LAST_NAME"="TU"."LAST_NAME" AND
       "C"."FIRST_NAME"="TU"."FIRST_NAME" AND
       NVL("C"."MIDDLE_NAME",'x')=NVL("TU"."MIDDLE_NAME",'x'))
```

# Note

```
- dynamic sampling used for this statement

31 rows selected.
```

We've achieved some performance by working with an internal table. Now let's add three indexes to speed performance by changing the dynamics of how the database accesses the data:

```
SQL> CREATE UNIQUE INDEX natural_key_rental
  2 ON rental(rental_id, customer_id, check_out_date, return_date);
SQL> CREATE UNIQUE INDEX member_account
  2 ON member(member_id, account_number);
SQL> CREATE UNIQUE INDEX contact_member
  2 ON contact(contact_id, member_id, last_name, first_name
  3 ,NVL(middle_name,'x'));

```