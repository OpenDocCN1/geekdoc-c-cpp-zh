System data collection sets are created automatically during setup. They can be enabled and disabled as needed, and both the frequency of the collection and the retention period for collected data can be customized for system data collection sets and for user-defined data collection sets.

# Assigning Roles to Data Collector Security

The SQL Server data collector system has two security aspects:

+   - Who can access the management data warehouse
+   - Who can configure the data collection

Database roles exist for both these purposes, as outlined in Table 9-4 and Table 9-5.

# TABLE 9-4 Roles for the Management Data Warehouse

| Role | Description |
|---|---|
| mdw_admin | Full access to the management data warehouse |
| mdw_writer | Write and read access; required by data collectors |
| mdw_reader | Read access; required by users accessing reports |

# TABLE 9-5 Roles for Configuring the Data Collector

| Role | Description |
|---|---|
| dc_admin | Full administrator access to the configuration |
| dc_operator | Read and update access to the configuration |
| dc_proxy | Read access to the configuration |

> > **EXAM TIP**
> > A user must be a member of the mdw_reader role to access the reports and the collected data and to upload data. In addition, the jobs that collect the data need whatever permissions are required to access the data they are collecting.

# Monitoring the Data Collector

The configuration and log information for the data collector is written to the msdb database and is implemented by stored procedures and the SSIS logging features. The retention for logging is based on the collection set retention. The log information for the data collector can be viewed by using Transact-SQL or the SQL Server Log File Viewer.

As with other SQL Server Agent jobs, the history of the jobs that are used by the SQL Server data collector to capture and upload performance data are held in the job history table and can be viewed by using the standard SQL Server Agent job history viewer.