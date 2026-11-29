+   - You cannot reinitialize peer-to-peer subscriptions. You must restore a backup at a node if you must force an update of data.

+   - If you add nodes to a peer-to-peer topology and have to perform a restoration, you must restore only from backups created with the new nodes participating in the topology.

To create a peer-to-peer publication that replicates all tables, stored procedures, views, indexed views, and user-defined functions and uses the local instance as the distributor, perform the following steps:

+   1. On the computer that will function as the publisher, in SQL Server Management Studio, right-click Replication\Local Publications and choose New Publication to launch the New Publication Wizard.

+   2. On the Distributor page, choose the local instance as the distributor.

+   3. On the SQL Server Agent Start page, configure the SQL Server Agent service to start automatically.

+   4. On the Snapshot Folder page, provide the location of a network share that the other agents participating in the replication can access.

+   5. On the Publication Database page, choose the database that hosts the data or objects you will replicate.

+   6. On the Publication Type page, choose Peer-to-Peer Publication.

+   7. On the Articles page, select Tables, Stored Procedures, Views, Indexed Views, and User Defined Functions.

+   8. On the Article Issues page, review the article issues.

+   9. On the Agent Security page, shown in Figure 7-19, click Security Settings and then specify the credentials of the Log Reader Agent.