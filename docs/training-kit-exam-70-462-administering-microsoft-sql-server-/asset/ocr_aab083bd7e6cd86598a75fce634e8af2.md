**AUTO_CREATE_STATISTICS** Missing statistics that are required during the query optimization phase are automatically created as needed when this setting is on. To determine whether SQL Server is automatically creating statistics on your behalf, run the following query:

```
T-SQL
-- Note set the context to your database as each database
-- Maintains its own sys.stats system table
USE [AdventureWorksDW2012]
GO
SELECT OBJECT_NAME(object_id),name, auto_created
FROM sys.stats
WHERE auto_created = 1
```

> **NOTE AN INTERESTING FACT** An interesting historical side note: When you run the preceding query, you will notice that all the AUTOCREATE statistics begin with the _WA_Sys_ prefix. This is a naming convention that dates back to the code base that was originally ported from Sybase. Contrary to common opinion, the WA does not refer to Washington (home of SQL Server) but rather to Waterloo, Canada, where the Sybase product was developed.

Statistics can be either a sampling of the rows or full (that is, all rows), based on how they were created or updated and the number of rows in the table. Automatic statistics updates occur when any of the following thresholds are reached:

+   - A table having zero rows has one or more rows added.
+   - A table having fewer than 500 rows has more than 500 rows added.
+   - A table having more than 500 rows has more than 500 rows added, and the accumulated row modification is more than 20 percent of the total number of rows in the table.

This can be problematic for temporary tables created in tempdb. By definition, these are always empty and can cause multiple statement recompilations because they have rows added, updated, and deleted.

SQL Server 2012 now allows statistics to be refreshed or updated on snapshots and readable secondaries through the creation of temporary statistic objects placed in tempdb on the secondary server.

# Using Index Internals

There are several specific dynamic management views (DMVs) that can be used to retrieve information about indexes. One such DMV is sys.dm_db_index_physical_stats.

The type of information that is available includes:

+   - Record and page counts.
+   - Breakdowns for each of the three allocation unit types: IN_ROW_DATA, ROW_OVERFLOW_DATA, and LOB_DATA.