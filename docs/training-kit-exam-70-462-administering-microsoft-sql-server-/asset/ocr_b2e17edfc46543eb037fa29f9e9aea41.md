# Lesson 2: Managing SQL Server Instances

This lesson covers installing additional instances of SQL Server, managing software updates for single-instance and multiple-instance deployments, managing resources within an instance by using Resource Governor, cycling error logs, and managing resources between instances by using Windows System Resource Manager.

# After this lesson, you will be able to:

+   - Install additional instances.
+   - Update management.
+   - Manage resource usage by using Resource Governor.
+   - Manage instance interaction.
+   - Configure error log cycling.

Estimated lesson time: 60 minutes

# Installing Additional Instances

SQL Server 2012 supports up to 50 instances of the Database Engine on a single host computer and up to 25 instances on a failover cluster. Instances are functionally separate deployments of SQL Server 2012 features on the same host computer and have separate program files and data directories. Applying a service pack or software update to one instance does not update other instances unless you specify that it do so. A user or group assigned the SQL Server Administrator role for one instance might not have the role on any other instance even though the same server hosts those other instances.

Instances can host more than just separate copies of the SQL Server Database Engine. You can deploy the following features individually or together as separate instances in SQL Server 2012:

+   - Database Engine Services
+     - SQL Server Replication
+     - Full-Text and Semantic Extractions for Search
+     - Data Quality Services
+   - Analysis Services
+   - Reporting Services – Native

Although it is possible to install a named instance as the first instance on a host, in most cases the first instance installed on a computer is the default instance. (The default instance