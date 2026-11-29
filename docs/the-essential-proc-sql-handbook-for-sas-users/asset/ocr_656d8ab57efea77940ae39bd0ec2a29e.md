# SAS log:

```
```
13328 INSERT into work.newstock
13329 SELECT *
13330 FROM bluesky.stock;
ERROR: Add/Update failed for data set WORK.NEWSTOCK because data
value(s) do not comply with integrity constraint _PK0001_.
NOTE: The deleting the successful inserts before error noted above to
restore table to a consistent state.

13331 SELECT *
13332 FROM work.newstock;
NOTE: No rows were selected.

13333 INSERT into work.newstock
13334 SELECT *
13335 FROM bluesky.stock
13336 WHERE isbn ne '1-7890-4578-9';
NOTE: 28 rows were inserted into WORK.NEWSTOCK.
```
```

SAS/ACCESS and SQL Pass-Through Facility users: You must have the appropriate authorization to INSERT rows into a table. Changes made to a table must be committed before they become permanent. Other users see only the new rows in the table after the action has been committed. Refer to Appendix C, “Information for Database Users,” for more information.

# UPDATE statement

The UPDATE statement is used to enter or modify the value of one or more columns in existing rows of a table. The UPDATE statement differs from the INSERT statement in that it does not add new rows to a table.

Tip: When a table is updated, views built on that table are also updated. Views are created when requested. Therefore, the data values reported by a view are always current. Indexes are also automatically updated when values within an indexed column change.

*General form:*

```
```
UPDATE <libref.>table-name
SET column = value|column|expression|query | CASE expression
<column>=...
<WHERE condition <LOGICAL OPERATOR condition ...>>;
```
```

Tip: Details on the CASE expression can be found in Chapter 3, “Understanding the SELECT Statement.”