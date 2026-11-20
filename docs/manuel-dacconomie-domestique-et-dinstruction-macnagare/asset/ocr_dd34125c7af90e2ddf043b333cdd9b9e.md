# Lesson 2: Managing and Configuring Databases

Database administrators are often responsible for configuring and managing database infrastructure, such as the location of database files, and issues such as database encryption, which do not have a direct impact on users of the database. This lesson covers managing and configuring the properties of databases, including filegroups, database standardization, contained databases, data compression, transparent data encryption, partitioning, log file management, and database console commands.

+   After this lesson, you will be able to:
+   
+   - Design and manage filegroups.
+   - Standardize and configure databases.
+   - Implement and configure contained databases.
+   - Configure data compression.
+   - Manage Transparent Data Encryption.
+   - Configure table and index partitioning.
+   - Manage the growth of log files.
+   - Use database console commands.
+   
+   Estimated lesson time: 60 minutes

# Designing and Managing Filegroups

Each database has a primary filegroup. This filegroup hosts the primary data file and any secondary files that you have not allocated to other filegroups. The system tables are hosted in the primary filegroup. You can create filegroups to host data files together for reasons including data allocation, administrative, and placement. Secondary data files use the .ndf extension. You can assign these secondary files to different filegroups. Secondary data files that are hosted on different volumes can be assigned to the same filegroup.

When you create a table or an index, you can configure it to use a specific filegroup. When a filegroup contains more than one file, the Database Engine will write data across the files proportionally, depending on how much free space is available in each file.

> **MORE INFO FILEGROUPS**
> 
> You can learn more about filegroups at http://msdn.microsoft.com/en-us/library/ms189563(SQL.110).aspx.