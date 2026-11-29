
- 4. Correct Answers: A and C
- A. Correct. You must create a SQL Server Audit before you can create a database audit specification.
- B. Incorrect. You do not need to create a SQL Server Audit specification. You need to create a SQL Server Audit specification only if you are performing auditing at the Database Engine instance level rather than at the level of a specific database.
- C. Correct. After you have created a SQL Server Audit, you can create a database audit specification to track insert activities on a specific database without tracking the same activity on other databases hosted on the instance.
- D. Incorrect. You use the ALTER DATABASE AUDIT SPECIFICATION statement only to modify an existing database audit specification. Because no such audit specification exists, you should not use this statement.

## Case Scenario 1

- 1. They will need SELECT permission to view the data, INSERT permission to add data, and UPDATE permission to modify data.
- 2. Backup permission grants permission to back up a securable. Restore permission allows a securable to be recovered from backup.
- 3. They must be assigned the ALTER permission to create and drop tables in the schema.

## Case Scenario 2

- 1. You can query the sys.certificates catalog view to determine the expiration date of database certificates.
- 2. You can query the sys.certificates catalog view to determine the most recent date on which a certificate's private key was backed up.
- 3. You can query the sys.asymmetric_keys catalog view to determine the key length of asymmetric keys.

## Case Scenario 3

- 1. You need either the ALTER ANY DATABASE AUDIT permission or the ALTER or CONTROL permissions on the database.
- 2. Configure Login Auditing at the instance level. Enabling common criteria compliance and c2 audit tracing also accomplishes this goal.
- 3. You can query the sys.database_audit_specifications_details catalog view to learn detailed information about auditing at the database level.

## Mirroring and Replication

### Exam objectives in this chapter:

- Implement database mirroring.
- Implement replication.

Database mirroring is a solution for increasing the availability of databases, enabling a mirror database to function as a substitute if the primary database becomes unavailable. The amount of data lost and how automatically the switch occurs between the primary and the mirror depends on the configuration of the mirroring session. Replication is a method of transmitting database data and objects between database servers. Microsoft SQL Server 2012 supports four primary methods of replication, and the ability to determine the situations in which each replication method is appropriate comprises part of the 70-462 exam.

### Lessons in this chapter:

- Lesson 1: Mirroring Databases 280
- Lesson 2: Database Replication 300

### Before You Begin

To complete the practice exercises in this chapter, make sure that you have:

- Completed the setup tasks for installing computers DC, SQL-A, SQL-B, and SQL-CORE as outlined in the introduction of this book.
- Completed the setup tasks outlined in the end-of-lesson practice exercises in Chapter 1, “Planning and Installing SQL Server 2012,” through Chapter 4, “Migrating, Importing, and Exporting.”

No additional configuration is required for this chapter.

## Lesson 1: Mirroring Databases

Database mirroring is the process of creating and maintaining an always up-to-date copy of a database on another SQL Server instance. Transactions applied to the database on the principal instance are also applied to the database on the mirrored instance. If you configure the mirroring session with a witness instance, automatic failover to the mirrored instance is possible if the principal instance becomes unavailable.

- After this lesson, you will be able to:
  - Prepare a database for mirroring.
  - Mirror a database.
  - Configure high-safety and high-performance mode.
  - Configure automatic failover with a witness server.
  - Perform failover from principal to mirrored instance.
  - Monitor a mirrored database.

Estimated lesson time: 60 minutes

### Database Mirroring

Database mirroring is a strategy for increasing the availability of a database. Database mirrors are paired copies of a single database that are hosted on separate instances of SQL Server. Although it is possible to use mirroring with instances installed on the same hosts, you should use separate hosts to ensure that the mirrored database remains available in the event of host operating system failure.

Clients interact with the database hosted on the principal server. When you configure mirroring, every insert, update, and delete operation performed against the principal database is redone on the mirror database through a stream of active transaction logs that the Database Engine instance applies in sequence immediately after it receives them.

> **NOTE** **FUTURE OF MIRRORING**
> Microsoft intends to remove mirroring in a future version of SQL Server. Plan on implementing AlwaysOn availability groups, which you learn about in Chapter 8, “Clustering and AlwaysOn,” to accomplish the availability objectives you currently achieve through database mirroring.

Depending on how you configure mirroring, the mirror instance functions in either high-safety or high-performance mode.

- **High-safety mode** enables failover to occur without data loss from committed transactions. Hot standby is possible when you are using the high-safety mode. In high-safety mode, transactions are committed on both partners after they are synchronized. The drawback of high-safety mode is an increase in transaction latency. If a witness server is present, you can enable automatic failover with this mode.

- **High-performance mode** enables failover to occur, but data loss is possible. In high-performance mode, the primary instance does not wait for the mirror instance to confirm that it has received the log record.

> **EXAM TIP**
> You can mirror some or all the user databases on an instance. However, you can mirror only databases that are configured to use the full recovery model. Database mirroring supports only a single principal instance and a single mirror instance.

> **MORE INFO** DATABASE MIRRORING
> Learn more about database mirroring at http://msdn.microsoft.com/en-us/library/ms189852(SQL.110).aspx.

## Mirroring Prerequisites

Before you create a new mirroring session, ensure that your environment will support mirroring. The primary, mirror, and witness instances must run the same version of SQL Server. The primary and the mirror instances must run the same edition, whereas the witness instance must run only an edition of SQL Server that supports witnessing. Mirroring support on a per-edition basis in SQL Server 2012 is as follows:

| Edition | Supported Modes |
|---------|----------------|
| Enterprise | Supports high-performance, high-safety, and witness modes |
| Business Intelligence | Supports high-safety and witness modes |
| Standard | Supports high-safety and witness modes |
| Web | Supports witness mode only |
| Express (all versions) | Supports witness mode only |

Database mirroring on SQL Server 2012 has the following restrictions:

- You can mirror only user databases. It is not possible to mirror the master, msdb, tempdb, or model databases.
- You cannot rename mirrored databases.
- You cannot configure database mirroring for a database that contains FILESTREAM filegroups. You cannot create FILESTREAM filegroups on the principal server.
- Cross-database and distributed transactions are not supported for mirrored databases.

The principal and mirroring instance should be hosted on servers that can tolerate similar workloads. The normal load on the principal and mirroring instance should not regularly exceed 50 percent of CPU usage when deploying in high-safety mode with automatic failover because an inability to contact other partners can cause unnecessary failover.

It is best practice to use the same paths on the principal and the mirror instance. If the principal and mirror instances use different paths, it might be necessary to suspend mirroring if adding files to the database.

**MORE INFO MIRRORING PREREQUISITES**
Learn more about mirroring prerequisites at http://msdn.microsoft.com/en-us/library/ms366349(SQL.110).aspx.

## Full Recovery Model

You must configure a database to use the full recovery model before you can mirror it. You can view the recovery model of a database on the Options page of the Database Properties dialog box, as shown in Figure 7-1.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_307_0.png)

FIGURE 7-1 Mirroring requires the full recovery model

You can configure the recovery model by using the ALTER DATABASE statement with the SET RECOVERY option. For example, to configure the EXEMPLAR database to use the FULL recovery model, execute the following Transact-SQL statement:

```
USE master;
ALTER DATABASE Exemplar SET RECOVERY FULL;
```
