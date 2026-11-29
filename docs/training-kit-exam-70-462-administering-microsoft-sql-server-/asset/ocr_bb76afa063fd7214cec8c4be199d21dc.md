**NOTE COVERING INDEXES AND EFFICIENCY**

Although every clustered index is a covering index (that is, the query can be satisfied only by accessing the index), a clustered index is often not the most efficient index. A clustered index by definition must return the entire row of data. A covering non-clustered index might require only a subset of columns from the table to satisfy the query. Because the non-clustered index has more rows per page than a clustered index, less disk I/O is required to satisfy the query.

# Covering Indexes

To create efficient covering indexes, consider using INCLUDE columns for columns in the SELECT list that are not already part of the key columns.

# Filtered Indexes

There are two cases in which a filtered index is the most efficient index for retrieving data:

+   - When combined with sparse columns to locate specific non-null rows
+   - When queries that are a small subset of the rows are selected often

# Primary XML and Secondary XML Indexes

When XML data is stored in a column with the XML data type, access to the individual nodes within an XML document can be slow. The XML data type columns can't be indexed by using the non-clustered index type. XML indexes are specifically designed for indexing this complex data type.

The first XML index must be a primary XML index type. The primary XML index builds a nodes table. For each element in the XML document, there will be one row in the nodes table. Therefore, if you have many rows, each of which contains an XML document with many nodes, the size of the XML index can be quite large. This can be seen in the definition of the XML index shown in Table 10-1.

# TABLE 10-1 Primary XML Index Nodes Table

| Column Name | Column Description | Data Type |
| :--- | :--- | :--- |
| Id | node identifier in ordpath format | varbinary(900) |
| Nid | node name (tokenized) | int |
| Tagname | tag name | nvarchar(4000) |
| Taguri | tag uri | nvarchar(4000) |
| Tid | node data type (tokenized) | int |
| value | first portion of the node value | sql_variant |
| Lvalue | long node value (pointer) | nvarchar(max) |