Here's the CREATE statement to build the table:

```
SQL> CREATE TABLE item_locked_up
  2  ( locked_up_id   NUMBER GENERATED ALWAYS AS IDENTITY
  3  , locked_up      ITEM_LOOKUP )
  4  NESTED TABLE locked_up STORE AS locked_up_table;
```

The item_locked_up table is narrowly scoped to keep this sample to as few moving parts as possible. If you create an object type hierarchy—a base type and subtypes (which are specializations of the base type)—there's no reason you couldn't write any type of object type data to the base type or generalized object type. An implementation of this type of architecture is in Chapter 11.

While the following autonomous transaction procedure writes only the data queried by the view, it could readily include session-level data to support a Virtual Private Database (VPD) implementation. The PRAGMA (a PL/SQL precompiler instruction) for an autonomous transaction and embedded commit are covered in the “DML-Enabled Pass-by-Value Functions” section of Chapter 8. You also can extend this logic to run an autonomous procedure.

```
SQL> CREATE OR REPLACE PROCEDURE log_item_lookup
  2  ( pv_item_lookup ITEM_LOOKUP ) IS
  3
  4  -- Declare the procedure as an autonomous procedure.
  5  PRAGMA AUTONOMOUS_TRANSACTION;
  6  BEGIN
  7  INSERT INTO item_locked_up (locked_up)
  8  VALUES (pv_item_lookup);
  9  COMMIT; -- Autonomous transactions require a commit.
 10  END;
 11  /
```

Line 5 declares a precompiler instruction that enables the log_item_lookup procedure to work within the scope of a query and to write data to the item_locked_up table in a separate session. The COMMIT statement on line 9 makes permanent the write to the log table.

> **NOTE**
> 
> The embedded INSERT statement relies on an identity column, which is only available in Oracle Database 12c forward.

After creating the UDTs, logging table, and procedure, you create an object table function that returns a UDT collection like this:

```
SQL> CREATE OR REPLACE FUNCTION get_item_types RETURN item_lookup IS
  2
  3  -- Declare a variable that uses the record structure.
  4  lv_counter   PLS_INTEGER := 1;
  5
  6  -- Declare a variable that uses the record structure.
  7  lv_lookup_table ITEM_LOOKUP := item_lookup();
  8
  9  -- Declare static cursor structure.
```