# # Replication Types

Replication enables SQL Server 2012 to distribute and synchronize data and database objects from one database to another. As Figure 7-13 shows, SQL Server 2012 supports the following types of replication:

+   - **Snapshot replication** Enables complete refreshes of data rather than updating the database on an incremental basis.
+   - **Transactional replication** Suited for instance-to-instance situations that require subscriber databases to stay up to date with changes on the publishing database.
+   - **Peer-to-Peer replication** Enables peer nodes to read and write changes and have those changes propagate to other nodes in the replication topology.
+   - **Merge replication** Suited for mobile and distributed server applications when data conflict is possible and any node may issue data changes that will eventually be consistent across all nodes.

![](bbox=[0.165, 0.352, 0.605, 0.675])

FIGURE 7-13 Replication types

> > **MORE INFO REPLICATION TYPES**
> > You can find out more about replication types at http://msdn.microsoft.com/en-us/library/ms152531(SQL.110).aspx.