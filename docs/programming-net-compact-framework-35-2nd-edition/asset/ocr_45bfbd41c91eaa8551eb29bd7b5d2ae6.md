![](bbox=[0.245, 0.065, 0.755, 0.355])

# FIGURE 8.19: Configuring Data Synchronization

CE database. The wizard will simply generate the code to create and use a SQL Server CE database file on the device.

The "Use SQL Server change tracking" option is disabled because we chose a SQL Server 2005 database rather than a SQL Server 2008 database. Since SQL Server 2005 does not have built-in change tracking, the option is disabled.

If the selected SQL Server 2005 database has not had the necessary scripts run against it to create a change tracking capability, the word "(New)" will appear next to the choices in the Server Location drop downs. If this is the case, when we finish using the wizard, it will generate SQL scripts and display a dialog asking us whether we want the scripts run now and where we want them stored.

If asked, the wizard will modify the selected Northwind database, adding/altering the tables and triggers necessary to provide a change tracking capability sufficient for use with a Data Synchronization Service.

Click on the Advanced chevron and you will be able to tell the wizard that you want code generated for both the service and the client. Be sure to select the correct projects in the Server Project and Client Project drop downs. When you have done this you should be in the state shown in Figure 8.19.

At this point, we can click the Add button and begin to specify which server-side tables will participate in the synchronization and provide some information about how the rows of each are to be synchronized, as shown in Figure 8.20.