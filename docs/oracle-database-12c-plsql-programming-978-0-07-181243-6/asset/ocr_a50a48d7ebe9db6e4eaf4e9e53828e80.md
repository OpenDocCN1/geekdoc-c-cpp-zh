The natural and surrogate keys are potential candidates to become the primary key of a data table. As such, they're also candidate keys. The primary key uniquely identifies rows in the table and must contain a unique value, as opposed to a null value. As a rule, you should choose the surrogate key as the primary key because all joins will use the single column. This makes writing joins in SQL statements easier and less expensive to maintain over time because surrogate keys shouldn't change or be reused. By itself, a surrogate key, a sequence-generated value, doesn't provide optimal search performance when you have lots of data. That's accomplished by a unique index made up of the surrogate key and the natural key. That type of index helps to optimize databases to find and retrieve rows faster.

A UNIQUE constraint can apply to either a single column or a set of columns. You can create a UNIQUE constraint in Oracle Database 12c when you create or after a table. The UNIQUE constraint automatically creates an index to manage the constraint—after all, it is a table constraint, and when you attempt to add a row that duplicates a unique column or set of columns, there must be a reference against which it can make a comparison to prevent it. Those reference points are indexes, and they're organized by a B-tree, an inverted tree structure that expedites finding a matching piece of data. A B-tree breaks elements in groups and then subgroups until it arrives at the basic elements of data, which are the column or columns of data qualified as unique.

As mentioned, you can create a table with a UNIQUE constraint or alter an existing table to add a UNIQUE constraint. Creating a UNIQUE constraint implicitly adds a unique index. The UNIQUE constraint is visible in the CDB_DBA_ALL_, or USER_CONSTRAINTS administrative view of the database catalog. You can also find the columns of the UNIQUE constraint in the ALL_DBA_USER_CONSTRAINTS, or USER_CONS_COLUMNS view. Likewise, you can find another entry for the UNIQUE constraint in the CDB_DBA_ALL_USER_INDEXES, or USER_IND_COLUMNS view.

The following query shows you how to check the Oracle database catalog for UNIQUE constraints.

```
SQL> COLUMN owner
    FORMAT A10
SQL> COLUMN constraint_name FORMAT A20
SQL> COLUMN table_name FORMAT A20
SQL> COLUMN position FORMAT 9
SQL> COLUMN column_name FORMAT A20
SQL> SELECT
   2        ucc.owner
   3      , ucc.constraint_name
   4      , ucc.position
   5      , ucc.column_name
   6  FROM user_constraints uc INNER JOIN user_cons_columns ucc
   7        uc.owner = uc.owner
   8  AND ucc.constraint_name = uc.constraint_name
   9  WHERE uc.constraint_type = 'U';
```

The query returns a list of all UNIQUE constraints from the data catalog. You cannot drop this implicitly created index because the UNIQUE constraint is dependent on it. An attempt to drop an implicitly created unique index results in an ORA-02429 exception. This exception's error message text aptly says that you cannot drop an index used for enforcement of a unique/primary key. However, you can alter the table and drop the UNIQUE constraint. The command also implicitly drops the supporting index.