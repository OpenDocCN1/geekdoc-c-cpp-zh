
- Hovercraft Is updated between 6:00 P.M. and 7:00 P.M. each weekday at the Brisbane office. Is not updated at any other office. Other offices need the updates before start of business the next morning.

- Multicopters All sites must be able to update this database. If conflicts occur when the same row is updated at different offices, updates applied at the Adelaide office should take precedence.

With this information in mind, answer the following questions:

- 1. Which type of replication should you use for the Airplanes database?
- 2. Which type of replication should you use for the Hovercraft database?
- 3. Which type of replication should you use for the Multicopters database?

## Suggested Practices

To help you successfully master the exam objectives presented in this chapter, complete the following tasks.

## Implement Database Mirroring

Prior to completing each task in the following practices, list the steps you would take to accomplish the task. After completing the task, assess how accurately you predicted the necessary steps.

- Practice 1 Use the appropriate stored procedures to configure mirror monitoring on the SQL-A and SQL-B instances.

- Practice 2 Configure instance SQL-CORE to function as a witness server for the AdventureMirror database mirroring session.

## Implement Replication

Prior to completing each task in the following practices, list the steps you would take to accomplish the task. After completing the task, assess how accurately you predicted the necessary steps.

- Practice 1 Create a copy of the AdventureWorks2012 database called AdvWksMergeRepl on the default instance of SQL-A. Create a merge replication publication of this database. Subscribe to this publication on the default instance of SQL-B.

- Practice 2 Create a copy of the AdventureWorks2012 database called AdvWksP2PRepl on the default instance of SQL-A. Create a peer-to-peer replication publication of this database. Subscribe to this publication on the default instance of SQL-B.

## Answers

This section contains the answers to the lesson review questions and solutions to the case scenarios in this chapter.

## Lesson 1

### 1. Correct Answer: B

- A. Incorrect: You should not use the WITH RECOVERY option. You must use the WITH NORECOVERY option when restoring a backed-up database when preparing a mirror instance.

- B. Correct: You must restore the database by using the WITH NORECOVERY option when preparing a mirror instance.

- C. Incorrect: You should not use the WITH STANDBY option. You must use the WITH NORECOVERY option when restoring a backed-up database when preparing a mirror instance.

- D. Incorrect: You should not use the WITH KEEP_REPLICATION option. You must use the WITH NORECOVERY option when restoring a backed-up database when preparing a mirror instance.

### 2. Correct Answer: D

- A. Incorrect: You must use certificate authentication when the SQL Server Agent accounts are not members of an Active Directory domain.

- B. Incorrect: Both domain-based and local accounts can be used for the SQL Server Agent service account, so using a Server Core host operating system is not enough to require certificate authentication.

- C. Incorrect: Managed Service Accounts are domain accounts. You must use certificate authentication when the SQL Server Agent accounts are not members of an Active Directory domain.

- D. Correct: Virtual accounts are local accounts that can be used with service accounts. You must use certificate authentication when the SQL Server Agent accounts are not members of an Active Directory domain.

### 3. Correct Answer: C

- A. Incorrect: SQL Server Web edition can function as a witness instance, but this edition does not support high-performance mode.

- B. Incorrect: SQL Server Standard edition supports high-safety and witness modes. This edition does not support high-performance mode.

- C. Correct: SQL Server Enterprise edition supports high-safety, high-performance, and witness modes.

- D. Incorrect: SQL Server Business Intelligence edition supports high-safety and witness modes but does not support high-performance mode.

### 4. Correct Answer: A

- A. Correct: You must run the ALTER DATABASE statement with the SET WITNESS option on the principal instance, specifying the endpoint on the witness server.

- B. Incorrect: You should not run the ALTER DATABASE AdventureWorks2012 SET WITNESS = TCP://SQL-CORE:7024; statement on the mirror instance. You must run the ALTER DATABASE statement with the SET WITNESS option on the principal instance, specifying the endpoint on the witness server.

- C. Incorrect: You should not run the ALTER DATABASE AdventureWorks2012 SET WITNESS = TCP://SQL-A:7024; statement on SQL-CORE. You must run the ALTER DATABASE statement with the SET WITNESS option on the principal instance, specifying the endpoint on the witness server.

- D. Incorrect: You should not run the ALTER DATABASE AdventureWorks2012 SET WITNESS = TCP://SQL-B:7024; statement on SQL-CORE. You need to run the ALTER DATABASE statement with the SET WITNESS option on the principal instance, specifying the endpoint on the witness server.

## Lesson 2

### 1. Correct Answer: A

- A. Correct: Snapshot replication is suitable when the database you will make available in multiple locations has the majority of its updates occur over a short period.

- B. Incorrect: Transactional publication is suitable when subscribers must be kept up to date with constant changes that occur on the publisher.

- C. Incorrect: Peer-to-peer publication is suitable when all subscribers must be able to perform updates, and data has been partitioned to ensure that conflicts do not occur.

- D. Incorrect: Merge publication is suitable when subscribers might be offline but must be able to accept and forward updates to the publisher while having a robust conflict resolution mechanism.

### 2. Correct Answer: C

- A. Incorrect: Peer-to-peer publication is suitable when all subscribers must be able to perform updates, and data has been partitioned to ensure that conflicts do not occur.

- B. Incorrect: Snapshot replication is suitable when the database you will make available in multiple locations has the majority of its updates occur over a short period.

- C. Correct: Transactional publication is suitable when subscribers must be kept up to date with constant changes that occur on the publisher.

- D. Incorrect: Merge publication is suitable when subscribers might be offline but must be able to accept and forward updates to the publisher while having a robust conflict resolution mechanism.

### 3. Correct Answer: D

- A. Incorrect: Transactional publication is unidirectional and does not support updates from subscribers.

- B. Incorrect: Snapshot replication is unidirectional and does not support updates from subscribers.

- C. Incorrect: Peer-to-peer replication does not include a conflict resolution mechanism and requires data to be partitioned so that conflicts between subscribers do not occur.

- D. Correct: Merge publication allows updates to be processed at subscribers and includes conflict resolution mechanisms.

### 4. Correct Answer: C

- A. Incorrect: SQL Server 2012 cannot replicate data from an IBM DB2 publisher.

- B. Incorrect: SQL Server 2012 does not support heterogeneous merge replication.

- C. Correct: SQL Server 2012 supports functioning as a subscriber to transactional replication from an Oracle publisher.

- D. Incorrect: SQL Server 2012 cannot replicate data from an IBM DB2 publisher. SQL Server 2012 does not support heterogeneous peer-to-peer replication.

## Case Scenario 1

- 1. You must create logins for accounts cohovineyard\yd-sql-a and cohovineyard\yd-sql-b so that the principal instance and the witness instance can be granted permissions on the endpoint.
- 2. You must set high-safety mode with a witness present to enable automatic failover.
- 3. Use the ALTER DATABASE Winery SET PARTNER FAILOVER; statement to make the mirror instance the primary instance when applying software updates.

## Case Scenario 2

- 1. Transactional replication is suitable in this circumstance because updates occur at one location but must propagate quickly to other locations.
- 2. Snapshot replication is appropriate in this circumstance because updates occur at one location over a brief span of time, and a substantial amount of time elapses before other branch offices must be updated.
- 3. Merge replication is appropriate in this circumstance because each office can update the database, and automatic conflict resolution is required.
