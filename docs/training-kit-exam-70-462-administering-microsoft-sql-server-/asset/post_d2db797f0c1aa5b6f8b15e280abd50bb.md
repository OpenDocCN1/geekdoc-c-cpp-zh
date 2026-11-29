
## Lesson Summary

- A database must use the full recovery model before it can be mirrored.
- Only one principal and one mirror instance can participate in a mirroring session.
- High-safety mode, also known as synchronous mode, commits transactions when they are synchronized on both partners. This mode has higher transaction latency.
- High-performance mode, also known as asynchronous mode, has lower transaction latency because transactions are committed before partner synchronization. This mode can lead to data loss if the principal fails.
- The principal, mirror, and witness instance must be running the same version of SQL Server when configuring a new mirroring session.
- If the SQL Server service is not associated with a domain-based account but a local account or virtual account, you must configure certificate-based authentication.
- Automatic failover is possible only if the mirroring session is in high-safety mode with a witness.

## Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

- 1. You are preparing an instance that will function as a mirror server. You must restore a backup of the database that will be mirrored to this instance. Which of the following restoration options must you use when performing this operation?
- A. WITH RECOVERY
- B. WITH NORECOVERY
- C. WITH STANDBY
- D. WITH KEEP_REPLICATION

- 2. In which of the following situations must you use certificate-based authentication when configuring database mirroring?
- A. SQL Server Agent service accounts are members of an Active Directory domain.
- B. You are configuring a witness server on a Server Core–host operating system.
- C. SQL Server Agent service accounts are managed service accounts.
- D. SQL Server Agent service accounts are virtual accounts.

- 3. Which of the following editions of SQL Server 2012 support high-performance mode for database mirroring?
- A. Web edition
- B. Standard edition
- C. Enterprise edition
- D. Business Intelligence edition

- 4. The AdventureWorks database is participating in a high-safety mirroring session. The principal instance is hosted on server SQL-A. The mirror instance is hosted on SQL-B. You must configure an instance hosted on server SQL-CORE as a witness for this mirror. The endpoint that supports mirroring on each instance uses TCP port 7024. You have configured the appropriate permissions on each endpoint. Which of the following steps should you take to configure the SQL-CORE instance as the witness?
- A. Execute the following statement on SQL-A: ALTER DATABASE AdventureWorks2012 SET WITNESS = 'TCP://SQL-CORE:7024';
- B. Execute the following statement on SQL-B: ALTER DATABASE AdventureWorks2012 SET WITNESS = 'TCP://SQL-CORE:7024';
- C. Execute the following statement on SQL-CORE: ALTER DATABASE AdventureWorks2012 SET WITNESS = 'TCP://SQL-A:7024';
- D. Execute the following statement on SQL-CORE: ALTER DATABASE AdventureWorks2012 SET WITNESS = 'TCP://SQL-B:7024';

## Lesson 2: Database Replication

This lesson covers the different types of replication that you can configure for SQL Server 2012 databases. You also learn about the tools you can use to troubleshoot replication problems.

- After this lesson, you will be able to:
  - Implement replication.
  - Identify appropriate replication strategy.
  - Troubleshoot replication problems.
- Estimated lesson time: 60 minutes

## Replication Architecture

SQL Server 2012 replication uses specific terminology to describe how components interact in the replication topology. The important terms are as follows:

- **Publisher** An instance that makes data available through publication.
- **Article** Can be a table, a stored procedure, a view, an indexed view, or a user-defined function. The Articles page of the New Publication Wizard is shown in Figure 7-11.
- **Publication** A collection of articles.
- **Distributor** An instance that manages the transmission from publisher to subscriber. A distributor on the same LAN as the publisher is a local distributor. A distributor on a network remote from the publisher is a remote distributor.
- **Subscriber** An instance that receives publications.
- **Agent** A service that enables the publisher, distributor, or subscriber to perform replication-related tasks.

### FIGURE 7-11 Articles page

![](img/05f0b38c2e0ae151aa45ed17b07ef887_326_0.png)

Prior to configuring replication, you must ensure that the SQL Server Replication feature is installed on the instances you configure with the publisher, distributor, and subscriber roles, as shown in Figure 7-12.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_326_1.png)

### FIGURE 7-12 SQL Server Replication feature

## Replication Types

Replication enables SQL Server 2012 to distribute and synchronize data and database objects from one database to another. As Figure 7-13 shows, SQL Server 2012 supports the following types of replication:

- **Snapshot replication** Enables complete refreshes of data rather than updating the database on an incremental basis.
- **Transactional replication** Suited for instance-to-instance situations that require subscriber databases to stay up to date with changes on the publishing database.
- **Peer-to-Peer replication** Enables peer nodes to read and write changes and have those changes propagate to other nodes in the replication topology.
- **Merge replication** Suited for mobile and distributed server applications when data conflict is possible and any node may issue data changes that will eventually be consistent across all nodes.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_327_0.png)

### FIGURE 7-13 Replication types

> > **MORE INFO REPLICATION TYPES**
> > You can find out more about replication types at http://msdn.microsoft.com/en-us/library/ms152531(SQL.110).aspx.

## Snapshot Replication

When you configure a database for snapshot replication, the publisher synchronizes with subscribers by: creating and transmitting a database snapshot. Snapshot replication is suitable when:

- Data changes infrequently.
- Most of the changes to the database occur over a short period.
- Only a small volume of data needs to be replicated.

Snapshot replication uses a snapshot folder. You must ensure that the replication agents you configure have the appropriate permissions to the shared folder. The publisher must be able to write to the snapshots to that location, and the subscriber must be able to read snapshots at that location. If you do not specify a network share or a network drive, replication will not support pull subscriptions created at the subscriber, so you can only use push subscriptions.

When determining a schedule for snapshot replication, you must estimate how long it takes the Snapshot Agent to complete a snapshot. The Snapshot Agent uses the bcp utility to generate a snapshot. You learned about the bcp utility in Chapter 4. When configuring the publication, you can set snapshots to be compressed. Compressing snapshots takes additional time and processing resources and, due to limitations of the CAB file format used for snapshots, you cannot compress snapshot files larger than 2 GB.

## Configuring Snapshot Replication

To configure snapshot replication of all tables, stored procedures, views, indexed views, and user-defined functions in a database by using the host instance as distributor, perform the following steps:

- 1. On the node that hosts the database you want to configure as the publisher, expand the Replication node, right-click Local Publications, and then choose New Publication. This launches the New Publication Wizard.
- 2. On the Distributor page, choose to use the local instance as distributor and then click Next.
- 3. On the SQL Server Agent Start page, configure the SQL Server Agent service to start automatically and click Next.
- 4. On the Snapshot Folder page, shown in Figure 7-14, specify a network share on which to store the snapshots.
