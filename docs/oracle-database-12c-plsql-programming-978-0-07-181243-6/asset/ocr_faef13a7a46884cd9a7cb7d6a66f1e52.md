# Oracle Unique Indexes

You can create an index as a stand-alone object in an Oracle database. Indexes behave differently than constraints. For example, there is no UNIQUE constraint visible in the USER_CONSTRAINTS administrative view of the database catalog or in the superuser views of ALL_ and DBA_CONSTRAINTS. However, you can find entries for unique indexes in the ALL_DBA_USER_INDEXES, or USER_IND_COLUMNS view.

The following query is similar to the query that finds UNIQUE constraints, but it uses different tables. It finds all unique indexes.

```
COLUMN table_owner FORMAT A10
COLUMN index_name FORMAT A20
COLUMN table_name FORMAT A20
COLUMN column_position FORMAT 9
COLUMN column_name FORMAT A20
SQL> SELECT ui.table_owner
  2 , ui.index_name
  3 , ui.uniqueness
  4 , ui.table_name
  5 , ui.column_position
  6 , ui.column_name
  7 FROM user_indexes ui JOIN user_ind_columns uic
  8 ON ui.index_name = ui.index_name
  9 AND ui.table_name = ui.table_name
 10 WHERE ui.uniqueness = 'UNIQUE';
```

You would find the nonunique indexes with the following change to line 10:

```
10 WHERE ui.uniqueness = 'NONUNIQUE';
```

You also have the right to drop (or remove) indexes without modifying the table that the indexes organize. This is possible because no UNIQUE constraint is dependent on the unique index.

It's important to note that unique constraints create unique indexes and that each index speeds access while slowing inserts, updates, and deletes. Unique constraints should be added for natural keys and a combination of the surrogate and natural key. Using unique constraints for other than the natural key purposes requires careful consideration because it can impact the efficiency of throughput, especially in online transaction processing (OLTP) systems.

# Primary Key Constraints

As previously mentioned, primary keys uniquely identify every row in a table. Primary keys are also the published identifier of tables. As such, primary keys are the point of contact between data in one table and data in other tables. Primary keys also contain the values that foreign key columns copy and hold. When using referential integrity, the primary and foreign keys' shared values let you link data from different tables together through join operations.

Primary keys can be column or table constraints. They're column constraints when they apply to a single column, such as a surrogate key. They're generally table constraints when they apply to