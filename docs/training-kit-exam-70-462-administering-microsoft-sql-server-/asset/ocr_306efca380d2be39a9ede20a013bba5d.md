+   D. Incorrect: SQL Server Business Intelligence edition supports high-safety and witness modes but does not support high-performance mode.

+   4. Correct Answer: A

+   A. Correct: You must run the ALTER DATABASE statement with the SET WITNESS option on the principal instance, specifying the endpoint on the witness server.

+   B. Incorrect: You should not run the ALTER DATABASE AdventureWorks2012 SET WITNESS = 'TCP://SQL-CORE:7024;' statement on the mirror instance. You must run the ALTER DATABASE statement with the SET WITNESS option on the principal instance, specifying the endpoint on the witness server.

+   C. Incorrect: You should not run the ALTER DATABASE AdventureWorks2012 SET WITNESS = 'TCP://SQL-A-7024;' statement on SQL-CORE. You must run the ALTER DATABASE statement with the SET WITNESS option on the principal instance, specifying the endpoint on the witness server.

+   D. Incorrect: You should not run the ALTER DATABASE AdventureWorks2012 SET WITNESS = 'TCP://SQL-B:7024;' statement on SQL-CORE. You need to run the ALTER DATABASE statement with the SET WITNESS option on the principal instance, specifying the endpoint on the witness server.

# Lesson 2

+   1. Correct Answer: A

+   A. Correct: Snapshot replication is suitable when the database you will make available in multiple locations has the majority of its updates occur over a short period.

+   B. Incorrect: Transactional publication is suitable when subscribers must be kept up to date with constant changes that occur on the publisher.

+   C. Incorrect: Peer-to-peer publication is suitable when all subscribers must be able to perform updates, and data has been partitioned to ensure that conflicts do not occur.

+   D. Incorrect: Merge publication is suitable when subscribers might be offline but must be able to accept and forward updates to the publisher while having a robust conflict resolution mechanism.

+   2. Correct Answer: C

+   A. Incorrect: Peer-to-peer publication is suitable when all subscribers must be able to perform updates, and data has been partitioned to ensure that conflicts do not occur.

+   B. Incorrect: Snapshot replication is suitable when the database you will make available in multiple locations has the majority of its updates occur over a short period.

+   C. Correct: Transactional publication is suitable when subscribers must be kept up to date with constant changes that occur on the publisher.