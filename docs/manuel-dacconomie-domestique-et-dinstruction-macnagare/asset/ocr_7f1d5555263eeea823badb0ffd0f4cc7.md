+   - Updates occur at the publisher.
+   - The publisher is not a SQL Server 2012 instance. (SQL Server 2012 can subscribe to a publication from an Oracle database.)
+   - Changes must be applied at the subscriber in the same order in which they occurred at the publisher.

To use transactional replication to publish all tables, stored procedures, views, indexed views, and user-defined functions and to use the local instance as the distributor, perform the following steps:

+   1. In SQL Server Management Studio, right-click the Replication\Local Publication node and choose New Publication.
+   2. On the Publication Database page, select the database that hosts the tables and objects you will replicate.
+   3. On the Publication Type page, choose Transactional Publication.
+   4. On the Articles page, choose Tables, Stored Procedures, Views, Indexed Views, and User Defined Functions.
+   5. Review the Article Issues page.
+   6. On the Filter Table Rows page, shown in Figure 7-18, click Add if you want to filter table row data.

![](bbox=[0.22, 0.46, 0.66, 0.79])

FIGURE 7-18 The Filter Table Rows page

+   7. On the Snapshot Agent page, choose Create A Snapshot Immediately And Keep The Snapshot Available To Initialize Subscriptions.