Assuming you redefine the price table with a price_id identity column, the trigger would change to the following override signature for the INSERT statement:

```
```sql
SQL> CREATE OR REPLACE TRIGGER price_tl
2   AFTER UPDATE OF price_type ON price
3   BEGIN
4   /* This statement only works in Oracle 11g forward. */
5   INSERT INTO price_type_log
6   (user_id, action_date)
7   VALUES
8   (USER, SYSDATE);
9   END price_tl;
10 /
```
```

Line 6 provides an override signature. Override signatures qualify which columns of data you'll provide in the VALUES clause. You can check the “Insert Statements” section of Appendix B for more details on INSERT statements. Personally, I think the code is cleaner this way, and it's certainly more portable to other relational databases.

You can trigger this by running the following UPDATE statement that changes nothing because it simply reassigns the current value of the price_type column to itself:

```
```sql
SQL> UPDATE price p
2   SET p.price_type = p.price_type
3   WHERE EXISTS (SELECT NULL
4   FROM price q
5   WHERE q.price_id = p.price_id);
```
```

The following query shows that the trigger fired and wrote audit information to the price_type_log table:

```
```sql
SQL> SELECT *
2   FROM price_type_log;
```
```

This subsection has shown you how to use statement-level DML triggers. The next section shows you how to write row-level triggers.

# Row-Level Triggers

Row-level triggers let you capture new and prior values from each row. This information can let you audit changes, analyze behavior, and recover prior data without performing a database recovery operation.

There are two pseudo-records when you use the FOR EACH ROW clause in a row-level trigger. They both refer to the columns referenced in the DML statement. The pseudo-records are composite variables; new or old are the pseudo-record variable names in the WHEN clause, and :new and :old are the bind variables in the trigger. They differ because the trigger declaration and body are separate PL/SQL blocks. The new and old pseudo-records are declared in scope by the row-level trigger declaration. The trigger declaration is the calling block, and the trigger body is the called block. Bind variables are passed by reference between PL/SQL blocks when an event fires a trigger in a database session. The elements of the pseudo-record are pseudo-fields.