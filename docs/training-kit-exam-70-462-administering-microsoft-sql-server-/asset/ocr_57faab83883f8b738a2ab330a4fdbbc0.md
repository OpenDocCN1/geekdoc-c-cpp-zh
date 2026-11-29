+   - **db_ddladmin** Adding a principal to this role enables him or her to run any Data Definition Language (DDL) command in the database.

+   - **db_datawriter** Assign this role when you want to enable the principal to insert, delete, or modify data in a database's user tables.

+   - **db_datareader** Members of this role can read all data from all user tables in a database.

+   - **db_denydatawriter** Assign this role when you want to block a principal from inserting, altering, or deleting data from a database's user tables.

+   - **db_denydatareader** Assign this role when you want to block a principal from reading data stored within a database's user tables.

To add a database user or role to a fixed database-level role by using SQL Server Management Studio, perform the following steps:

+   1. Right-click the role and click Properties.

+   2. In the Database Role Properties dialog box, on the General page, click Add in the Members Of This Role section.

+   3. In the Select Database User Or Role dialog box, click Browse.

+   4. Select the database user or role you want to add to the fixed database-level role and then click OK. Click OK again to close the Select Database User Or Role dialog box.

+   5. In the Database Role Properties dialog box, shown in Figure 5-8, click OK.

![](bbox=[0.212, 0.502, 0.702, 0.842])

**FIGURE 5-8** Add database user to fixed database role