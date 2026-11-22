```
, kki.population
FROM kingdom_knight_import kki LEFT JOIN kingdom k
ON kki.kingdom_name = k.kingdom_name
AND kki.population = k.population SOURCE
ON (target.kingdom_id = SOURCE.kingdom_id)
WHEN MATCHED THEN
UPDATE SET kingdom_name = SOURCE.kingdom_name
WHEN NOT MATCHED THEN
INSERT VALUES
( kingdom_sl.nextval
, SOURCE.kingdom_name
, SOURCE.population );
```

The only time line 4 returns a kingdom_id value from the kingdom table is when the row already exists. The row can exist only when the natural key values match, which means the surrogate keys on line 10 also match. The UPDATE statement on line 12 doesn't change anything, because when line 10 matches, the kingdom_name column values also match on line 8. The INSERT statement on lines 14–17 runs when there is no match between the natural keys. Notice that the INSERT statement excludes a target table name, because it works with the target table of the MERGE statement. The source values in the INSERT statement come from the relative complement of the kingdom table, which is the kingdom_knight_import table. These are new rows from the import source file.

The merge should report the number of rows merged, which might exceed the number of new rows inserted into the table. You confirm the number of rows inserted with the following query:

```
SQL> SELECT * FROM kingdom;
```

It returns the following:

| KINGDOM_ID | KINGDOM_NAME | POPULATION |
|---|---|---|
| 1 | Narnia | 42100 |
| 2 | Narnia | 77600 |

Note that the ON subclause should use the natural key, and the nested UPDATE statement must SET a column not found in the ON clause. Changing line 12 from kingdom_name to kingdom_id raises this error message:

```
ON (target.kingdom_id = SOURCE.kingdom_id)
*
ERROR at line 9:
ORA-38104: Columns referenced in the ON Clause cannot be updated:
"TARGET"."KINGDOM_ID"
```

The second MERGE statement can work only when there are matching rows in the kingdom table for new rows in the import source file. That's why it performs an INNER JOIN operation between the Kingdom and kingdom_knight_import tables before it performs an outer join against the knight table.