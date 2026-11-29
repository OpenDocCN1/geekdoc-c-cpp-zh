# Clustered Indexes

A clustered index is a structure in which the actual table data resides in the leaf-level pages of the index. The data is physically sorted in the order of the clustering key. To read the data for a row, the storage engine navigates the tree structure until it reaches the appropriate leaf-level page, and it can then retrieve the requested data.

The clustered index key (CIK) is the row identifier for the table data. This key is also added to any non-clustered indexes created on the table. It is therefore preferred and recommended to have a key with the following characteristics to reduce overhead:

+   - Unique Either naturally or by adding Uniqueifier for duplicates
+   - Narrow The smaller number of bytes, the better
+   - Static No updates on the CIK; updates to the clustered and non-clustered indexes because CIK is part of their non-clustered index structures

**IMPORTANT UNIQUEIFIER**

This term describes a clustered index that has duplicate rows based on the key column values. A clustered index must be unique. To make those rows unique, SQL Server adds a 4-byte internal integer to any duplicate values.

# Non-Clustered Indexes

A non-clustered index contains only keys and no actual data. (You examine a variation of this later, in the “Covering Indexes” section of this chapter.) In addition to the key columns, SQL Server stores the clustering key for that row in the table. This enables the storage engine to use a non-clustered index to reduce the number of rows returned and then use the clustering key to go to the clustered index to retrieve the data requested.

**NOTE INDEX LIMITATIONS**

The definition of an index key (both clustered and non-clustered) can contain a maximum of 16 key columns and be a maximum of 900 bytes total in length.

Non-clustered indexes can be applied to either heaps or clustered tables. The only difference is in how rows are identified. For non-clustered indexes based on a clustered table, the non-clustered index contains the clustered index key to locate the rows in the base table. For heaps, the non-clustered index uses a row identifier (RID) in place of the clustered index key.

# Covering Indexes

A non-clustered index that contains all the information needed to satisfy a query is known as a covering index. Covering indexes are a key strategy for improving query performance. The concept of included columns was introduced in SQL Server 2005. They enable the database administrator to add information to the non-clustered index data pages and avoid having