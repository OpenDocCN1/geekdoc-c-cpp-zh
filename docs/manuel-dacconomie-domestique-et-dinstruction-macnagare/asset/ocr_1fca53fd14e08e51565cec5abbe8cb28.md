4. Which DMV should you examine to determine whether there is index fragmentation?
A. sys.dm_db_index_physical_stats
B. sys.dm_db_index_operational_stats
C. sys.dm_db_missing_index_details
D. sys.dm_db_index_usage_stats

5. When you examine a query execution plan, you notice that for a given operator the actual number of rows and estimated number of rows returned are very different. What should you do?
A. Execute the sp_updatestats system stored procedure, specifying 20 for the value of the @resample parameter.
B. Execute the UPDATE STATISTICS command on the table in question, specifying the WITH SAMPLE 20 PERCENT option.
C. Execute the UPDATE STATISTICS command on the table in question, specifying the WITH FULLSCAN option.
D. Execute the UPDATE STATISTICS command on the table in question, specifying the WITH NORECOMPUTE option.