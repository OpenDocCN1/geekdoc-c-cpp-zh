![](bbox=[0.133, 0.053, 0.613, 0.406])

FIGURE 7-26 Alert properties

The following maximum sizes and numbers apply to SQL Server 2012 replication:

+   - Merge publication articles 256
+   - Snapshot or transactional publication articles 32,767
+   - Merge publication columns in a table 246
+   - Snapshot or transactional publication columns in a table 1,000
+   - Merge replication bytes for a column used in a row filter 1,024
+   - Snapshot or transactional publication bytes for a column used in a row filter 8,000

# Controlling Replication of Constraints, Columns, and Triggers

The NOT FOR REPLICATION option enables you to configure foreign key constraints, check constraints, identity columns, and triggers to behave differently when an insert, update, or delete operation is performed by a replication agent than they behave in normal operation. If you configure the NOT FOR REPLICATION option on these items and a replication agent performs an insert, update, or delete operation on them, the following happens:

+   - Foreign key constraints will not be enforced on that specific operation.
+   - Check constraints will not be enforced on that specific operation.
+   - Identity column values are not incremented on that specific operation.
+   - Triggers will not be executed by that specific operation.