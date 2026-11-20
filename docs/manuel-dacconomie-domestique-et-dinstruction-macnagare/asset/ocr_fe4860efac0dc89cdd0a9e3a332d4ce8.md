# PRACTICE Configuring the Management Data Warehouse

In this practice, you configure the Performance Data Warehouse, set up the built-in collection sets, and analyze the data collection results.

# EXERCISE 1 Configure the Management Data Warehouse

In this exercise, you configure the management data warehouse and configure data collection for the newly created management data warehouse. You also explore reviewing the result for the collection. To complete this exercise, perform the following steps:

+   1. Start SQL Server Management Studio, connect to your instance, expand the Management node, right-click Data Collection, and select Configure Management Data Warehouse.
+   2. Click Next and select Create Or Upgrade A Management Data Warehouse.
+   3. Create a new database named PerfData with all the default settings. Click Next.
+   4. Select the login corresponding to your SQL Server service account and the mdw_admin role.
+   5. Click Finish to create the management data warehouse.
+   6. Review the objects that have been created in the PerfData database.
+   7. Right-click the Data Collection node, select Configure Management Data Warehouse, and click Next.
+   8. Select Set Up Data Collection and click Next.
+   9. Select the PerfData database for your management data warehouse and click Next.
+   10. Click Finish.
+   11. Right-click the Data Collection node, select Reports, Management Data Warehouse, and Disk Usage Summary.
+   12. Review the results.

# Lesson Summary

+   - The data collector can query DMVs and DMFs to retrieve detailed information about the operation of the system.
+   - The data collector can retrieve performance counters that provide metrics about the performance of both SQL Server and the server.
+   - The data collector can capture SQL Trace events that have occurred.
+   - Use a central management data warehouse to capture historical performance information.
+   - Use a data collection to gather performance data for SQL Server instances.