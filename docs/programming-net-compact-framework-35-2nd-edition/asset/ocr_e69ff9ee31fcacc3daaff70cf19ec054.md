![](bbox=[0.33, 0.06, 0.65, 0.36])

Figure 6.8: A DataGrid Control with Aliased Column Names

The installation of the SQL Server CE Query Analyzer depends on the development environment onto which SQL Server CE is installed. When you install SQL Server CE, the SQL Server CE Query Analyzer is not installed by default on a device. Once the Query Analyzer (as we'll call the CE version for brevity in the rest of this discussion) is installed on the device, you can run the executable file, Isqlw20.exe, directly from the Start menu or from the directory in which it is installed. Clicking on a database file from within the File Explorer also opens the Query Analyzer.

The Query Analyzer allows you to see structural information about the database (as shown in Figure 6.9) and submit queries to that database (as shown in Figure 6.10).

The Query Analyzer form displays a minimize box, not a close box. If you use the Query Analyzer to examine your database and then click on the minimize box, the Query Analyzer disappears but does not close nor does it close the database it is displaying. Any other application that tries to access the database cannot do so until you either close the database connection in the Query Analyzer (in the Objects tab, click on the tree node with the database name and then click the Stop button on the toolbar) or close the Query Analyzer itself (select Tools | Exit).

To help explain the ADO.NET classes, in this chapter we create a series of sample applications. We begin with database creation and table and index creation; then we explore retrieving, displaying, and updating data