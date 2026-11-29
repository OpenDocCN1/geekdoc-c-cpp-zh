+   - Fragmentation levels for each allocation unit, index depths, and levels.
+   - Available free space.
+   - Compression levels.
+   - Forwarded records.

Different parameters (‘SAMPLED’; ‘LIMITED’; and ‘DETAILED’) can be supplied to sys.dm_db_index_physical_stats. The ‘SAMPLED’ parameter examines 1 percent of the data pages. If the index or heap has fewer than 10,000 pages, SQL Server automatically converts the ‘SAMPLED’ parameter to the ‘DETAILED’ option. The ‘LIMITED’ parameter is the fastest mode because it scans the non-leaf-level pages only. The ‘DETAILED’ parameter scans all pages and all statistics, which can be a resource-intensive operation.

The following example interrogates the index statistics and returns details on the index structures:

```
T-SQL
DECLARE @db_id SMALLINT, @object_id INT;
SET @db_id = DB_ID(N'AdventureWorks2012');
SET @object_id = OBJECT_ID(N'AdventureWorks2012.Person.Person');
SELECT
    index_id, index_type_desc, alloc_unit_type_desc,
    index_level, index_depth,
    record_count, forwarded_record_count,
    page_count, compressed_page_count,
    avg_page_space_used_in_percent, avg_fragmentation_in_percent
FROM sys.dm_db_index_physical_stats
(@db_id, @object_id, NULL, NULL , 'Detailed');
```

# Moving Row-Overflow Data

Variable-length data has a maximum limit of 8,060 bytes. If this limit is surpassed, some data must be moved off row. The data engine identifies the column with the largest width, moves that column in a ROW_OVERFLOW_DATA allocation unit, and then places a 24-byte pointer on the original page from which the data was moved. This is a dynamic process, and data can move off row and back on row as data is updated.

# Creating and Modifying Indexes

In SQL Server Management Studio (SSMS), you create or modify indexes by using the following procedure:

+   1. Open the Object Explorer pane.
+   2. Expand the Databases node.
+   3. Select the database.
+   4. Select the table.