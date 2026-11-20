> **NOTE SCHEDULED SNAPSHOTS**
> You can also configure the snapshot agent to run according to a schedule so new subscriptions are created from an updated snapshot.

+   8. On the Agent Security page, click Security Settings to specify the credentials of the Snapshot Agent and the Log Reader Agent.

+   9. On the Wizard Actions page, choose Create The Publication.

> **NOTE SCRIPT TO CREATE THE PUBLICATION**
> On the Wizard Actions page, you can also choose to create a script that includes the steps necessary to create the publication.

+   10. On the Complete The Wizard page, provide a publication name.

After the snapshot is created, you can subscribe to the transactional publication through the Local Subscriptions node on the instance you want to configure with the Subscriber role.

# Peer-to-Peer Transactional Replication

Peer-to-peer transactional replication enables transactions performed by subscribers to be synchronized with other nodes in the replication topology. Rather than use a conflict detection agent, like you do when you implement merge replication, when you implement peer-to-peer transactional replication, you must prevent conflicts by partitioning the data so that the same row will not be updated at separate locations. If the data isn't partitioned properly and a conflict occurs, the replication will fail or the changes will not replicate.

You should consider peer-to-peer transactional replication when:

+   The data is partitioned in a way that matches the proposed replication topology.
+   Conflicts are likely to be rare, such as when specific rows would be updated only by a single instance in the replication topology.

Peer-to-peer transactional replication has the following requirements:

+   All instances that participate in the replication topology must be running SQL Server 2012 Enterprise edition.
+   You cannot use row and column filtering.
+   Publication names must be identical on all instances participating in the replication.
+   Each participating instance should use its own distribution database to ensure that there is no single point of failure.
+   You cannot include tables in multiple peer-to-peer publications in the same publication database.