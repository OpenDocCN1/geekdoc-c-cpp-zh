![](bbox=[0.273, 0.093, 0.725, 0.303])

# Figure 8.20: Specifying Tables

When we click OK twice to dismiss both dialog boxes, the Designer adds some references and writes some code into both projects. We cannot see what that code is yet, for a new dialog box has appeared; but some of the newly added code relates to the addition of the earlier mentioned SQL Server CE database file onto our device store. Since the wizard is providing for the storage of data on the client, why is the new dialog box (see Figure 8.21) offering to include a data set on the client as well? The answer is, because data tables are data-bindable, whereas a database is not. (See Chapter 4, Data Binding to Controls, and Chapter 6.) The wizard is merely offering to include an ADO.NET typed data set in your client project so that you can more easily display synchronized data to the user by moving it from the SQL Server CE database into a data set and then binding the data tables to controls.

![](bbox=[0.273, 0.653, 0.725, 0.893])

# Figure 8.21: Providing a Client-Side Data Set