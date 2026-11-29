![](bbox=[0.166, 0.053, 0.6, 0.335])

# FIGURE 4-7 Database copy transfer method

To copy a database by using the Copy Database Wizard, perform the following steps:

+   1. Use SQL Server Management Studio to connect to the source and destination instances with a user account that is a member of the sysadmin fixed server role.
+   2. Ensure that the SQL Server Agent is started on the destination instance.
+   3. On the source instance, right-click the database you want to copy, click Copy Tasks, and then click Copy Database. This starts the Copy Database Wizard. Click Next.
+   4. On the Source Server page, specify the source instance and click Next.
+   5. On the Select A Destination Server page, specify the destination instance, as shown in Figure 4-8.

![](bbox=[0.215, 0.59, 0.655, 0.865])

# FIGURE 4-8 Specify destination server