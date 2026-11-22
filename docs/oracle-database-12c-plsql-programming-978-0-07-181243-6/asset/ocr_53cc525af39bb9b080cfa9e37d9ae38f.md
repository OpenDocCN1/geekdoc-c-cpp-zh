Another implementation updates the foreign key value to a null value when the row containing the primary key is deleted. Like the other options, you can't update the primary key column value. This doesn't work when a foreign key column has a column-level NOT NULL constraint. In that case, any attempt to delete the row holding the primary key raises an ORA-01407 error, which reports that the foreign key column can't be changed to a null value.

You can disable a foreign key constraint in an Oracle database. This would let a DELETE statement remove the row that has a primary key value with dependent foreign key values. Enabling the foreign key constraint after deleting the row with the primary key raises an ORA-02298 error. The error indicates that the database can't validate the rule that the constraint supports, which is that every foreign key value must be found in the primary key.

The Oracle database also requires that you add foreign key constraints as out-of-line constraints when creating a table. This means that foreign key constraints are treated as table constraints. You can add self-referencing foreign key constraints during table creation, but inserting values requires that the first row insertion validates its foreign key against the primary key value in the same row. This means the first row must have the same value for the primary and foreign key column or set of columns.

You can also find foreign keys in the CDB_DBA, ALL_USER_CONSTRAINTS, or USER_CONS_COLUMNS administrative views.

```
SQL> COL c_source FORMAT A38 HEADING "Constraint Name: | Table.Column"
SQL> COL r_column FORMAT A38 HEADING "References: | Table.Column"
SQL> SELECT uc.constraint_name || CHR(10)
2   || '(' || ucc1.TABLE_NAME || '[' || ucc1.column_name || ']' || ') c_source
3   |
4   || 'REFERENCES' || CHR(10)
5   || '(' || ucc2.TABLE_NAME || '[' || ucc2.column_name || ']' || ') r_column
6   FROM user_constraints uc
7   , user_cons_columns ucc1
8   , user_cons_columns ucc2
9   WHERE uc.constraint_name = ucc1.constraint_name
10  AND uc.r_constraint_name = ucc2.constraint_name
11  AND uc.CONSTRAINT_TYPE = 'R'
12  ORDER BY ucc1.TABLE_NAME
13  , uc.constraint_name;
```

This is similar to the other queries against the database catalog. The only difference is that the constraint type value narrows it to referential integrity.

# CHECK Constraints

CHECK constraints let you verify the value of a column during an insert or update. A CHECK constraint can set a boundary, such as the value can't be less than, greater than, or between certain values. This differs from the boundary condition imposed by foreign key constraints because CHECK constraints qualify their boundaries rather than map them to dynamic values in an external table.

As mentioned earlier in the NOT NULL constraint discussion, you can use a CHECK constraint to guarantee NOT NULL behaviors, but that is considered bad practice. Boundary conditions on the value of a column are typically column-level constraints. You also have set membership conditions. This type of validation works against a set of real numbers, characters, or strings.