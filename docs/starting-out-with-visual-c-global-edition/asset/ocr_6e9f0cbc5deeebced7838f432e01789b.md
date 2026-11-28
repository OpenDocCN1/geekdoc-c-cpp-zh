the DataGridView control would change accordingly. When you are finished examining the window, click the Cancel button to close it.

# Figure 11-73 TableAdapter Configuration Wizard

![](bbox=[0.24, 0.16, 0.81, 0.51])

> **NOTE:** Notice that the table name in the `Select` statement is preceded with the `dbo.` prefix. The prefix `dbo` stands for database owner and is part of an SQL Server naming convention. In our example programs, the `dbo` prefix is optional.

# Adding New Table Adapter Queries

You can add your own SQL queries to a table adapter and call them from your C# code. In Tutorial 11-6, you add several queries to a table adapter, and then you create buttons on the application's form that executes those queries.

# Tutorial 11-6: Creating the Product Queries Application

In this tutorial, you create an application that displays the `Product` table from the ProductDB.mdf database in a DataGridView control. You also add two SQL queries to the table adapter. The queries perform the following:

+   - Return all the rows, sorted by price in ascending order
+   - Return only the rows with more than 100 units on hand

Then, you create buttons on the applications form that execute the queries.