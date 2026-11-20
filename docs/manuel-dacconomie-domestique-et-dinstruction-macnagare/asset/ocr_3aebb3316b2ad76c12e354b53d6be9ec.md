# Quick Check

+   - After the appropriate keys and certificates are created, which Transact-SQL statement do you use to encrypt a database?

# Quick Check Answer

+   - Use ALTER DATABASE with the SET ENCRYPTION ON option.

# Partitioning Indexes and Tables

Partitioning divides index and table data across more than one filegroup. Data is partitioned so that groups of rows are mapped to individual partitions. All partitions of a table or index must reside in the same database. You can use partitioned indexes and tables only in the Enterprise and Developer editions of SQL Server 2012. The x64 versions of SQL Server 2012 support up to 15,000 partitions. It is possible to create more than 1,000 partitions on the x86 versions of SQL Server 2012, but this is not supported by Microsoft.

Table and index partitioning involves the following concepts:

+   - **Partition function** Defines how the rows of an index or table map to specific partitions based on the values of partitioning columns

+   - **Partition scheme** Maps the partitions of a partition function to a collection of filegroups

+   - **Partitioning column** The column of an index or table that a partition function uses to partition the index or table

+   - **Aligned index** An index that uses the same partition scheme as the table to which it belongs

+   - **Nonaligned index** An index that is partitioned independently from the table to which it belongs

+   - **Partition elimination** The process through which the query optimizer will access only the appropriate partitions to satisfy a query’s filter criteria

When creating a partitioned table or index, follow these general steps:

+   1. Create the filegroup or filegroups that will host the partitions.

+   2. Create a partition function that assigns rows of a table or index to partitions based on the values of a specific column.

+   3. Create a partition scheme that maps partitions to filegroups.

+   4. Create or modify an index or table and specify the partition scheme.