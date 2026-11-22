
## Backward Compatibility of .nextval

In prior releases, like Oracle Database 10g, you would need to remove the call to the .nextval pseudocolumn from the INSERT statement. You would need to refactor it like this for the older releases:

```
SQL> CREATE OR REPLACE TRIGGER price_t
  2   AFTER UPDATE OF price_type ON price
  3   DECLARE
  4    lv_price_id NUMBER;
  5   BEGIN
  6   -- Retrieve sequence value and store in local variable.
  7    SELECT price_type_log_s1.nextval
  8    INTO lv_price_id
  9   FROM dual;
 10  -- Insert logging values.
 11   INSERT INTO price_type_log
 12   VALUES
 13   ( lv_price_id
 14   , USER
 15   , SYSDATE);
 16   END price_t;
 17  /
```

The refactoring requires that you declare a local variable on line 4, then select a value from the sequence on lines 7 to 8, and use the local variable inside the INSERT statement on line 13. Relatively, it's a lot of work to move backward, but that's probably why Oracle made it work inside DML statements in the current release.

Oracle Database 11g and forward releases do support references to sequence .nextval and .currval pseudocolumns in SQL statements when they're inside PL/SQL blocks. The following is included:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_551_0.png)

```
SQL> CREATE OR REPLACE TRIGGER price_t1
  2   AFTER UPDATE OF price_type ON price
  3   BEGIN
  4   /* This statement only works in Oracle 11g forward. */
  5   INSERT INTO price_type_log
  6   VALUES
  7   (price_log_s1.nextval,USER,SYSDATE);
  8   END price_t1;
  9   /
```

It's fair to assume that code will continue to use the .nextval and .currval pseudocolumns in SQL statements and transaction management for some time. However, you should consider migrating to the new identity columns, which are discussed in the “Identity Columns” section of Appendix B.

Assuming you redefine the price table with a price_id identity column, the trigger would change to the following override signature for the INSERT statement:

```
SQL> CREATE OR REPLACE TRIGGER price_t1
  2   AFTER UPDATE OF price_type ON price
  3   BEGIN
  4   /* This statement only works in Oracle 11g forward. */
  5   INSERT INTO price_type_log
  6   (user_id, action_date)
  7   VALUES
  8   (USER, SYSDATE);
  9   END price_t1;
 10  /
```

Line 6 provides an override signature. Override signatures qualify which columns of data you'll provide in the VALUES clause. You can check the “Insert Statements” section of Appendix B for more details on INSERT statements. Personally, I think the code is cleaner this way, and it's certainly more portable to other relational databases.

You can trigger this by running the following UPDATE statement that changes nothing because it simply reassigns the current value of the price_type column to itself:

```
SQL> UPDATE price p
  2   SET p.price_type = p.price_type
  3   WHERE EXISTS (SELECT NULL
  4   FROM price q
  5   WHERE q.price_id = p.price_id);
```

The following query shows that the trigger fired and wrote audit information to the price_type_log table:

```
SQL> SELECT *
  2   FROM price_type_log;
```

This subsection has shown you how to use statement-level DML triggers. The next section shows you how to write row-level triggers.

## Row-Level Triggers

Row-level triggers let you capture new and prior values from each row. This information can let you audit changes, analyze behavior, and recover prior data without performing a database recovery operation.

There are two pseudo-records when you use the FOR EACH ROW clause in a row-level trigger. They both refer to the columns referenced in the DML statement. The pseudo-records are composite variables; new or old are the pseudo-record variable names in the WHEN clause, and :new and :old are the bind variables in the trigger. They differ because the trigger declaration and body are separate PL/SQL blocks. The new and old pseudo-records are declared in scope by the row-level trigger declaration. The trigger declaration is the calling block, and the trigger body is the called block. Bind variables are passed by reference between PL/SQL blocks when an event fires a trigger in a database session. The elements of the pseudo-record are pseudo-fields.

The new and old pseudo-records are session-level composite variables. They're implicitly declared in the scope of the triggering event, which is the DML statement. Unlike stand-alone functions and procedures, triggers do not have formal signatures, but they have access to column values changed by DML statements. These column values are the elements of the pseudo-records, or pseudo-fields. Pseudo-field values are those columns inserted by an INSERT statement, set by an UPDATE statement, or destroyed by a DELETE statement.

You access pseudo-fields by referencing the new or old pseudo-records, a component selector, and a column name in the WHEN clause. Inside a trigger body, you preface the pseudo-records with a colon (:). The colon lets you reference the externally scoped pseudo-records in the trigger body. The DML statement declares the list of column names (*pseudo-fields*).

The following example demonstrates a trigger that replaces a white space in a last name with a dash for hyphenated names. It's actually a business rule in some human resource departments to disallow multiple names in a last_name column. This practice has always struck me as odd, because there are many that lead with a prefix like de or von followed by a white space.

```
CREATE OR REPLACE TRIGGER contact_insert_t1
BEFORE INSERT ON contact
FOR EACH ROW
WHEN (REGEXP_LIKE(:new.last_name, ' '))
BEGIN
:new.last_name := REGEXP_REPLACE(:new.last_name, ' ', '-', 1, 1);
END contact_insert_t1;
/
```

The WHEN clause checks whether the value of the pseudo-field for the last_name column in the contact table contains a white space. If the condition is met, the trigger passes control to the trigger body. The trigger body has one statement: the REGEXP_REPLACE function takes a copy of the pseudo-field as an actual parameter; REGEXP_REPLACE changes any white space in the string to a dash and returns the modified value as a result. The result is assigned to the pseudo-field and becomes the value in the INSERT statement. This is an example of using a DML trigger to enforce a business policy of entering all last names as hyphenated.

The trigger depends on your having run the create_store.sql script, as discussed in the Introduction to the book. After compiling the trigger in your test schema, you can test the trigger by running the following INSERT statement:

```
SQL> INSERT INTO contact
  2   ( contact_id
  3   , last_update_date )
  4   VALUES
  5   ( contact_s1.nextval
  6   , 'Catherine'
  7   , 'Zeta Jones'
  8   , SYSDATE );
```

It converts the last name to a hyphenated last name. You query last_name from the contact table to see the actual inserted value:

```
SQL> SELECT last_name
  2  FROM contact
  3  WHERE last_name LIKE 'Zeta%';
```

You should have the following results:

| LAST_NAME |
|-----------|
| Zeta-Jones |

Let's add another trigger on the same table and instruct it to follow the execution of the contact_insert_t1 trigger. The code for this trigger checks for multiple names in the first_name column, and accepts only the first one:

```
SQL> CREATE OR REPLACE TRIGGER contact_insert_t2
  2  BEFORE INSERT ON contact
  3  FOR EACH ROW
  4  FOLLOWS contact_insert_t1
  5  WHEN (REGEXP_LIKE(:new.first_name, ' '))
  6  BEGIN
  7  /* Accept only the first of multiple names. */
  8  :new.first_name :=
  9  SUBSTR(:new.first_name,1,REGEXP_INSTR(:new.first_name, ' ',1,1,0,'i')-1);
 10  END contact_insert_t2;
 11  /
```

You should note the _t1 suffix indicates the first trigger, and the second trigger uses a _t2 suffix because it should follow the first trigger. Line 4 explains that it's the second trigger because it follows the trigger without a FOLLOWS clause. Lines 8 and 9 parse the value being inserted as the first_name column and insert only the first substring.

A new INSERT statement lets us both test both triggers. It inserts first_name and last_name values that meet the criteria of both of the triggers' WHEN clauses. That means the triggers fire and run their respective trigger body.

The INSERT statement is

```
SQL> INSERT INTO contact
  2  ( contact_id,
  3  ...
  4  last_update_date )
  5  VALUES
  6  ( contact_s1.nextval
  7  ...
  8  'John the Actor'
  9  ,'Rhys Davies'
  10  ...
  11  , SYSDATE );
```
