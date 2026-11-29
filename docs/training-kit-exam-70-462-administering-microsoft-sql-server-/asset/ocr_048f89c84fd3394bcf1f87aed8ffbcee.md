+   - Create a snapshot immediately and every two hours.
+   - Use the Contoso(Kim_Akers account for Distribution Agent security credential.

+   2. Subscribe to this publication on the SQL-B default instance by using the following properties:
+   - Run all agents at the Distributor.
+   - New subscription database.
+   - Use the Contoso(Kim_Akers account for Distribution Agent security credential.
+   - Set the Synchronization Schedule to run continuously.
+   - Initialize the subscription immediately.

# EXERCISE 4 Monitor Replication

In this exercise, use Replication Monitor to view the publications and subscriptions you created in Exercises 2 and 3. To complete this exercise, perform the following steps:

+   1. Open the Replication Monitor on SQL-A.
+   2. Add SQL-A as a publisher.
+   3. Monitor the replication of the publications created in Exercises 2 and 3.

# Lesson Summary

+   - Snapshot replication enables complete refreshes of all data rather than refreshing on an incremental basis. This is suitable when data changes infrequently and small volumes must be replicated.
+   - Transactional replication is suitable when a subscriber database must be up to date with the publisher but does not need to update the publisher.
+   - Merge replication is suitable for distributed server applications when conflict is possible.
+   - Peer-to-peer replication is a form of transactional replication by which nodes can read and write changes, but you must partition data to avoid conflicts. You cannot use filtering with peer-to-peer replication.
+   - You must use a shared folder to publish snapshots if distribution and merge agents are running at the subscriber instance rather than at the publisher instance.
+   - Replication Monitor enables you to monitor replication and configure replication alerts.
+   - SQL Server 2012 can subscribe to an Oracle publication and can function as a publisher to Oracle and IBM DB2 transactional and snapshot replication.