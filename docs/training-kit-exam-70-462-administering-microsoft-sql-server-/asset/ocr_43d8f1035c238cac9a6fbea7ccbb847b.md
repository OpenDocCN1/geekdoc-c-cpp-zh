It is relatively easy to determine which indexes have fragmentation. This information is available in the sys.dm_db_index_physical_stats DMV, which tracks the current levels of fragmentation for indexes. You can then take appropriate action to reduce fragmentation by reorganizing or rebuilding an index that meets your organization's standards for fragmentation.

The following script provides details of the fragmentation levels that exist in a database. Decisions about maintenance operations are often based on the results. Figure 10-6 shows a typical results page with fragmentation levels.

```
T-SQL
USE [AdventureWorks2012]
GO
SELECT SCHEMA_NAME(schema_id) AS [SchemaName],
OBJECT_NAME(ix.OBJECT_ID) AS [TableName],
ix.name AS [IndexName],
ixstats.index_type_desc AS [Index_Type_Desc],
CAST(ixstats.avg_fragmentation_in_percent AS decimal(5,2)) AS [Frag_Pct],
ixstats.fragment_count,
ixstats.avg_page_depth,
ix.fill_factor
FROM sys.dm_db_index_physical_stats (DB_ID(), NULL, NULL, NULL, 'DETAILED') ixstats
INNER JOIN sys.indexes ix ON ix.OBJECT_ID = ixstats.OBJECT_ID
AND ix.index_id = ixstats.index_id
INNER JOIN sys.objects so ON so.object_id = ixstats.object_id
WHERE ixstats.avg_fragmentation_in_percent > 20
ORDER BY ixstats.avg_fragmentation_in_percent DESC
```

![](bbox=[0.135, 0.57, 0.65, 0.78])

FIGURE 10-6 Fragmentation levels

Some industry guidelines indicate that an index should be rebuilt when fragmentation levels are above 30 percent. For levels between 10 percent and 30 percent, the guidelines suggest running a less intensive reorganize process. For levels below 10 percent, you can ignore