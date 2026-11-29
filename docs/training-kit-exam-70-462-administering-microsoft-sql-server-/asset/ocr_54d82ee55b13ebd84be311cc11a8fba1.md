# # Managing Full-Text Indexing

Full-text indexes store information about significant words and their location within the columns of a database table. In SQL Server 2012, the Full-Text Engine is part of the SQL Server process rather than a separate database. Only one full-text index can be created per table or indexed view. A full-text index can contain up to 1,024 columns.

To create a full-text index by using SQL Server Management Studio, perform the following steps:

+   1. Right-click the table on which you want to create a new full-text index and choose Design.
+   2. From the Table Designer menu, click Full-Text Index to open the Full-Text Index dialog box. Click Add. Configure the properties of the index as shown in Figure 3-8.

![](bbox=[0.21, 0.3, 0.73, 0.57])

FIGURE 3-8 Full-text Index

As an alternative to using the Table Designer, you can run the Full-Text Indexing Wizard by performing the following steps:

+   1. Right-click the table for which you want to configure the full-text index, choosing Full-Text Index and then Define Full-Text Index. This launches the Full-Text Indexing Wizard.
+   2. On the Select An Index page, choose a unique index for the table.
+   3. On the Select Table Columns page, choose the columns you want to be eligible for full-text queries, as shown in Figure 3-9.