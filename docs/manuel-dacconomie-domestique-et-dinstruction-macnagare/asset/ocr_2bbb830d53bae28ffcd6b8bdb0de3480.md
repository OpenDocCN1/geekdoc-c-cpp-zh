the index until it exceeds the 10 percent fragmented level. These types of recommendations are generic and should be viewed purely for what they are: guidelines. Establish the appropriate thresholds that make sense for your environments and data usage patterns.

Small indexes that have low page counts can easily return high fragmentation values due to their low page counts. These are often small enough not to be adversely affected by the fragmentation that might exist and can often be ignored in your index maintenance routines until they become larger.

# Removing Index Fragmentation

Index fragmentation can be reduced by performing a rebuild or a reorganize operation. Each of these operations is an option of the ALTER INDEX statement. When deciding whether to use REBUILD or REORGANIZE, consider the following factors:

+   - **Fragmentation levels**
+     - By using the T-SQL script shown in the preceding “Determining Fragmentation” section, determine the level of fragmentation within the object. Refer to the avg_fragmentation_in_percent column in the output from sys.dm_db_index_physical_stats DMV.
+     - REORGANIZE is suited to tackle light-to-moderate fragmentation levels; these are generally values below 20 percent to 30 percent. However, this threshold must be based on your data access patterns, and this operation should be performed only after determining that fragmentation is degrading performance. In some cases, it is appropriate not to defragment an index. REORGANIZE will not update the statistics histogram for the object. This operation is interruptible, and you can restart the process if it is interrupted.
+     - REBUILD is more likely to be used when heavier fragmentation levels exist or when you have determined that out-of-order extents are limiting read-ahead operations. When rebuilding an index, sampled statistics are calculated. REBUILD is a fully transacted operation, and if you cancel the REBUILD, the transaction must be rolled back.

+   - **Online | Offline**
+     - REORGANIZE is always online and doesn’t hold any blocking locks.
+     - REBUILD often requires long-term locks. This can affect concurrency levels and cause blocking during the process unless it is performed as an online rebuild. The next lesson discusses concurrency in detail.

+   - **Space available**
+     - REORGANIZE requires 8 KB of free space in the database.
+     - REBUILD builds a second copy of the index, so space is required to hold this copy. This might cause the database file to grow. If this is an online rebuild, the requirement applies to tempdb.