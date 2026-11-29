
Oracle architecture is made up of several components including an Oracle server, Oracle instance, and an Oracle database. The Oracle server contains several files, processes, and memory structures. Some of these are used to improve the performance of the database and ensure database recovery in case of a crash. The Oracle server consists of an Oracle instance and an Oracle database. An Oracle instance consists of background processes and memory structures. Background processes perform input/output and monitor other Oracle processes for better performance and reliability. Oracle database consists of data files that provide the actual physical storage for the data.

### 2.8.3.1 Data Files

The main purpose of a database is to store and retrieve data. It consists of a collection of data that is treated as a unit. An Oracle database has a logical and physical structure. The logical layer consists of tablespaces, necessary for the smooth operation of an Oracle installation. Data files make up the physical layer of the database. These consist of three types of files: data files, which contain actual data in the database; redo log files, which contain records of modifications made to the database for future recovery in case of failure; and control files, which are used to maintain and verify database integrity. Oracle server uses other files that are not part of the database. These include parameter file, which defines the characteristics of an Oracle instance, password file used for authentication, and archived redo log files, which are copies of the redo log files necessary for recovery from failure. A partial list of some of the components follows.

### 2.8.3.2 Tables

Users can store data in a regular table, partitioned table, index-organized table, or clustered table. A regular table is the default table as in other databases. Rows can be stored in any order. A partitioned table has one or more partitions where rows are stored. Partitions are useful for large tables that can be queried by several processes concurrently. Index-organized tables provide fast key-based access for queries involving exact matches. The table may have index on one or more of its columns. Instead of using two storage spaces for the table and a B-tree index, a single storage space is used to store both the B-tree and other columns. A clustered table or group of tables shares the same block called a cluster. They are grouped together because they share common columns and are frequently used together. Clusters have a cluster key for identifying the rows that need to be stored together. Cluster keys are independent of the primary key and may be made up of one or more columns. Clusters are created to improve performance.

### 2.8.3.3 Views

Views are like virtual tables and are used in a similar fashion as in the SQL Server databases discussed above.

### 2.8.3.4 Stored Procedures

In Oracle, functions and procedures may be saved as stored program units. Multiple input arguments (parameters) may be passed as input to functions and procedures; however,

```
CREATE OR REPLACE PROCEDURE procedure_name
(parameter datatype, parameter datatype, ....)
IS
declare variables here
BEGIN
PL/SQL or SQL statements
EXCEPTION
exception handlers
END
```

Figure 2.11 Syntax for creating a stored procedure in Oracle.

functions return only one value as output, whereas procedures may return multiple values as output. The advantages to creating and using stored procedures are the same as mentioned above for SQL Server. By storing procedures on the server, individual SQL statements do not have to be transmitted over the network, thus reducing the network traffic. In addition, commonly used SQL statements are saved as functions or procedures and may be used again and again by various users, thus saving rewriting the same code over and over again. The stored procedures should be made flexible so that different users are able to pass input information to the procedure in the form of arguments or parameters and get the desired output.

Figure 2.11 shows the syntax to create a stored procedure in Oracle. It has three sections—a header, a body, and an exception section. The procedure is defined in the header section. Input and output parameters, along with their data types, are declared here and transmit information to or from the procedure. The body section of the procedure starts with a keyword BEGIN and consists of SQL statements. The exceptions section of the procedure begins with the keyword EXCEPTION and contains exception handlers that are designed to handle the occurrence of some conditions that change the normal flow of execution.

### 2.8.3.5 Indexes

Indexes are created to provide direct access to rows. An index is a tree structure. Indexes can be classified on their logic design or their physical implementation. Logical classification is based on application perspective, whereas physical classification is based on how the indexes are stored. Indexes can be partitioned or nonpartitioned. Large tables use partitioned indexes, which spreads an index to multiple table spaces thus decreasing contention for index lookup and increasing manageability. An index may consist of a single column or multiple columns; it may be unique or nonunique. Some of these indexes are outlined below.

Function-based indexes precompute the value of a function or expression of one or more columns and store it in an index. It can be created as a B-tree or as a bitmap. It can improve the performance of queries performed on tables that rarely change.

Domain indexes are application specific and are created and managed by the user or applications. Single-column indexes can be built on text, spatial, scalar, object, or LOB data types.

B-tree indexes store a list of row IDs for each key. The structure of a B-tree index is similar to the ones in the SQL Server described above. The leaf nodes contain indexes that point to rows in a table. The leaf blocks allow scanning of the index in either ascending or descending order. Oracle server maintains all indexes when insert, update, or delete operations are performed on a table.

Bitmap indexes are useful when columns have low cardinality and a large number of rows. For example, a column may contain few distinct values like Y/N for marital status or M/F for gender. A bitmap is organized like a B-tree where the leaf nodes store a bitmap instead of row IDs. When changes are made to the key columns, bitmaps must be modified.

### 2.8.3.6 Initialization Parameter Files

Oracle server must read the initialization parameter file before starting an Oracle database instance. There are two types of initialization parameter files: a static parameter file and a persistent parameter file. An initialization parameter file contains a list of instance parameters, the name of the database with which the instance is associated, name and location of control files, and information about the undo segments. Multiple initialization parameter files can exist to optimize performance.

### 2.8.3.7 Control Files

A control file is a small binary file that defines the current state of the database. Before a database can be opened, a control file is read to determine if the database is in a valid state or not. It maintains the integrity of the database. Oracle uses a single control file per database. It is maintained continuously by the server and can be maintained only by the Oracle server. It cannot be edited by a user or database administrator. A control file contains database name and identifier, timestamp of database creation, tablespace name, names and location of data files and redo log files, current log files sequence number, and archive and backup information.

### 2.8.3.8 Redo Log Files

Oracle's redo log provides a way to recover data in the event of a database failure. All transactions are written to a redo log buffer and passed on to the redo log files.

Redo log files record all changes to the data, provide a recovery mechanism, and can be organized into groups. A set of identical copies of online redo log files is called a redo log file group. The Oracle server needs a minimum of two online redo log file groups for normal operations. The initial set of redo log file groups and members are created during the database creation. Redo log files are used in a cyclic fashion. Each redo log-file group is identified by a log sequence number and is overwritten each time the log is reused. In other words, when a redo log file is full, then the log writer moves to the second redo log file. After the second one is full, the first one is reused.

### 2.8.3.9 Password Files

Depending upon whether the database is administered locally or remotely, one can choose either operating system or password file authentication to authenticate database
