+   - CPU usage
+     - REORGANIZE is single threaded only.
+     - REBUILD can use parallel operations.

When SQL Server Enterprise edition is installed, you can perform online index rebuild operations. This is useful if your database is constantly in use by clients, and you need to rebuild indexes. Prior to SQL Server 2012, online index operations were not permitted if the indexes contained large object binary (LOB) data types such as image, text, ntext, varchar(max), nvarchar(max), and varbinary(max). In SQL Server 2012, the only two data types that are prohibited from online index rebuild operations are the XML and spatial data types.

> **NOTE PARALLEL INDEX REBUILD OPTIONS**
> 
> Parallel index rebuild operations are available in SQL Server Enterprise, Developer, and Evaluation editions only.

# Updating Statistics

If you have made the decision not to have SQL Server automatically update statistics for you, or you have special requirements for a specific table or index, you can update statistics manually. These statistics update operations can be scheduled by using maintenance plans or by executing T-SQL scripts.

To add a maintenance plan, complete the following steps:

+   1. In SSMS, expand the Instance node and then expand the Maintenance node.
+   2. Right-click the Maintenance Plan folder and select either New Maintenance Plan or, if you want to be guided through the process, Maintenance Plan Wizard.
+   3. Select New Maintenance Plan and then select Update Statistics Task, as shown in Figure 10-7

![](bbox=[0.19, 0.622, 0.453, 0.833])

FIGURE 10-7 Updating statistics