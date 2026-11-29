# Snapshot Replication

When you configure a database for snapshot replication, the publisher synchronizes with subscribers by: creating and transmitting a database snapshot. Snapshot replication is suitable when:

+   - Data changes infrequently.
+   - Most of the changes to the database occur over a short period.
+   - Only a small volume of data needs to be replicated.

Snapshot replication uses a snapshot folder. You must ensure that the replication agents you configure have the appropriate permissions to the shared folder. The publisher must be able to write to the snapshots to that location, and the subscriber must be able to read snapshots at that location. If you do not specify a network share or a network drive, replication will not support pull subscriptions created at the subscriber, so you can only use push subscriptions.

When determining a schedule for snapshot replication, you must estimate how long it takes the Snapshot Agent to complete a snapshot. The Snapshot Agent uses the bcp utility to generate a snapshot. You learned about the bcp utility in Chapter 4. When configuring the publication, you can set snapshots to be compressed. Compressing snapshots takes additional time and processing resources and, due to limitations of the CAB file format used for snapshots, you cannot compress snapshot files larger than 2 GB.

# Configuring Snapshot Replication

To configure snapshot replication of all tables, stored procedures, views, indexed views, and user-defined functions in a database by using the host instance as distributor, perform the following steps:

+   1. On the node that hosts the database you want to configure as the publisher, expand the Replication node, right-click Local Publications, and then choose New Publication. This launches the New Publication Wizard.
+   2. On the Distributor page, choose to use the local instance as distributor and then click Next.
+   3. On the SQL Server Agent Start page, configure the SQL Server Agent service to start automatically and click Next.
+   4. On the Snapshot Folder page, shown in Figure 7-14, specify a network share on which to store the snapshots.