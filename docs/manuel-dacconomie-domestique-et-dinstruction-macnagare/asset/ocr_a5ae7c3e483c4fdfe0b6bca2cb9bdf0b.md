```
timestamp, hierarchyid, datetimeoffset (scale > 2), decimal
(precision > 18), numeric (precision > 18)
```

+   - Updating the base table when a columnstore index is present is not permitted
+     If you must load data into a table with a columnstore index, you must design an
+     appropriate data-loading strategy. There are three strategies to consider, but as
+     the columnstore index is more widely used, newer strategies are likely to appear:
+   - Disabling the columnstore index, performing the data load in the base table,
+     and then rebuilding the columnstore index is one of the most common strategies
+     in use today.
+   - Loading new data into a table and then using partition switching to introduce
+     the new data into the base table can be effective.
+   - If the majority of the data is static, one interesting strategy is to write your
+     query by using the UNION ALL statement to combine your static, column-
+     store-indexed data with an active data set. Although not as optimal as a full
+     columnstore index, this can be useful when the active data is a small percent-
+     age of the overall data. Then, during a maintenance window, the columnstore
+     index can be dropped and re-created across the entire dataset.

# ## Understanding Statistics

Statistics are objects in the database that contain statistical information about how the values
in a column are distributed. The query optimizer uses this statistical information to determine
the cardinality of the rows. Cardinality refers to the number of rows that exist for a given
value.

For example, in a table that contains Sales Order Header information, the sales order num-
ber would have a cardinality of 1. This tells the optimizer that this column is highly selective
and would limit the number of rows returned for the query. As a result, the query optimizer
would choose an Index Seek operator instead of an Index Scan operator. When you create an
index, SQL Server creates a histogram of the distribution of values in the leading column of
the index. When the combination of the leading and second column in an index makes that
column very selective, manually creating multicolumn statistics can be useful. However, it is a
best practice to allow SQL Server to autcreate and autoupdate these statistical objects. Only
in rare cases should you consider turning off this feature and manually updating the statistics.

The following are automatic options that can be turned ON or Off for each database:

+   - **AUTO_UPDATE_STATISTICS** Existing statistics that are out of date are updated automati-
+   cally as the query optimization needs them when this setting is on. This can lead
+   to compile locks being taken and recompilation of execution plans occurring.
+   - **AUTO_UPDATE_STATISTICS_ASYNC** Query execution will not be blocked by the
+   updating of the statistics. The statistics will be updated by a background thread and
+   will be available the next time the optimizer needs them.