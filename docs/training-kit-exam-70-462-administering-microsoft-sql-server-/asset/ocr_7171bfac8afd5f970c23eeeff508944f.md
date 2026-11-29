D. Incorrect: Merge publication is suitable when subscribers might be offline but must be able to accept and forward updates to the publisher while having a robust conflict resolution mechanism.

# 3. Correct Answer: D

+   A. Incorrect: Transactional publication is unidirectional and does not support updates from subscribers.
+   B. Incorrect: Snapshot replication is unidirectional and does not support updates from subscribers.
+   C. Incorrect: Peer-to-peer replication does not include a conflict resolution mechanism and requires data to be partitioned so that conflicts between subscribers do not occur.
+   D. Correct: Merge publication allows updates to be processed at subscribers and includes conflict resolution mechanisms.

# 4. Correct Answer: C

+   A. Incorrect: SQL Server 2012 cannot replicate data from an IBM DB2 publisher.
+   B. Incorrect: SQL Server 2012 does not support heterogeneous merge replication.
+   C. Correct: SQL Server 2012 supports functioning as a subscriber to transactional replication from an Oracle publisher.
+   D. Incorrect: SQL Server 2012 cannot replicate data from an IBM DB2 publisher. SQL Server 2012 does not support heterogeneous peer-to-peer replication.

# Case Scenario 1

+   1. You must create logins for accounts cohovineyard\\syd-sql-a and cohovineyard\\syd -sql-b so that the principal instance and the witness instance can be granted permissions on the endpoint.
+   2. You must set high-safety mode with a witness present to enable automatic failover.
+   3. Use the ALTER DATABASE Winery SET PARTNER FAILOVER; statement to make the mirror instance the primary instance when applying software updates.

# Case Scenario 2

+   1. Transactional replication is suitable in this circumstance because updates occur at one location but must propagate quickly to other locations.
+   2. Snapshot replication is appropriate in this circumstance because updates occur at one location over a brief span of time, and a substantial amount of time elapses before other branch offices must be updated.
+   3. Merge replication is appropriate in this circumstance because each office can update the database, and automatic conflict resolution is required.