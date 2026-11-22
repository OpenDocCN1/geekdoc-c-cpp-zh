Having inserted both rows without any explicit surrogate key values, let's check to see if Oracle Database 12c got it right. Using a simple query joining the result, like

```
SQL> SELECT *
2 FROM customer c INNER JOIN preference p USING(customer_id);
```

should return

| CUSTOMER_ID | CUSTOMER_NAME | PREFERENCE_ID | PREFERENCE_NAME |
|---|---|---|---|
| 1 | Mr. Scott | 1 | Romulan Ale |

The results show that this approach works. The upcoming “Identity Columns” section shows how to use those columns.

# # Default Values for Explicit Null Insertion

Oracle Database has long allowed you to enter default values for any column. Although you could override that behavior, it required you to explicitly provide a null value during an INSERT statement. Oracle Database 12c now lets you assign a default value when you opt to provide an explicit null value:

```
SQL> CREATE TABLE essay
2 ( essay_name VARCHAR2(30) DEFAULT essay_s.nextval
3 , essayist VARCHAR2(30)
4 , published DATE DEFAULT TRUNC(SYSDATE)
5 , text CLOB
6 , CONSTRAINT essay_pk
7 PRIMARY KEY (essay_name, essayist, published));
```

Line 4 guarantees that any attempt to exclude a published date results in the insertion of the current date. As qualified in Appendix C on SQL built-in functions, the `TRUNC` function shaves off the hours and minutes of any date-time data type. All DATE data types are date-time stamps in an Oracle database.

The following INSERT statement adds a row to the essay table. It works the same way in Oracle Database 11g as it does in Oracle Database 12c. It inserts the current date minus the hours, minutes, and seconds into the published column. It does so because the published column isn’t in the list of columns in the override signature.

```
INSERT INTO essay
( essay_name
, essayist
, text )
VALUES
('Why Would I Want to be Superman'
,'21-SEP-2011'
,'At one point or another, everyone has wanted to be someone ...');
```

If you add the published column to the override signature, then you can insert an explicit null value. That explicit null value overrides the standard default value. Prior to Oracle Database 12c,