those changes. Having too many indexes that the query optimizer will not choose can lead to performance issues, which will show up during insert, update, and delete operations. Periodic reviews of indexes to find those indexes that have not been used can increase performance.

# NOTE DELETING VS. DISABLING INDEXES

Be careful about blindly removing indexes based on this technique. Because the DMVs store only information since the last time the SQL Server service was restarted, you might get false positives by using these DMVs. Rather than deleting the indexes, consider disabling them. When an index is disabled, its definition is still contained in the system tables, but the indexes themselves are not maintained. This enables you to reintroduce a disabled index easily, if you later determine it is required, by simply rebuilding that index.

You can query index-specific DMVs to find the indexes that are currently unused or have little usage in comparison to their overhead.

The following script provides a summary for the number of operations that have occurred on the index, indicating how useful the index is in comparison to the index overhead:

```
T-SQL
SELECT
    OBJECT_SCHEMA_NAME ( i . OBJECT_ID ) AS [SchemaName],
    OBJECT_NAME ( i . OBJECT_ID) AS [ObjectName],
    i . name AS [IndexName],
    i . type_desc AS [IndexType],
    ius . user_updates AS [UserUpdates],
    ius . last_user_update AS [LastUserUpdate]
FROM sys.indexes i
INNER JOIN sys . dm_db_index_usage_stats ius
    ON ius . OBJECT_ID = i . OBJECT_ID AND ius . index_id = i . index_id
WHERE OBJECTPROPERTY ( i . OBJECT_ID, 'IsUserTable' ) = 1 -- User Indexes
    AND NOT ( user_seeks > 0 OR user_scans > 0 OR user_lookups > 0 )
    AND i . is_primary_key = 0
    AND i . is_unique = 0
ORDER BY ius . user_updates DESC, SchemaName, ObjectName, IndexName
```

# Quick Check

+   - If an index contains a column with either a text or ntext data type, can you perform an online index rebuild?

# Quick Check Answer

+   - Yes. In SQL Server 2012, only XML and spatial data types are excluded from online index rebuild operations.