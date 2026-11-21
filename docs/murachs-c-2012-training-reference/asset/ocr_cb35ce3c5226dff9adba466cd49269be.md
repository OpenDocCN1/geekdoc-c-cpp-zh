# Perspective

Now that you've completed this chapter, you should be able to use a data source to create simple applications that let you view and maintain the data in one table of a database. That should give you some idea of how quickly and easily you can create applications when you use the data source feature. And in the next chapter, you'll learn how you can use data sources to build more complex applications.

# Terms

+   SQL Server Express LocalDB
+   data source
+   SQL Server Express
+   schema
+   typed dataset
+   untyped dataset
+   binding a control
+   bound control
+   complex data binding
+   simple data binding
+   parameterized query
+   data provider error
+   ADO.NET error
+   Dataset Designer
+   main query

# Exercise 18-1 Build a DataGridView application

In this exercise, you'll build the Product Maintenance application shown in figure 18-9. That will show you how to build a simple application with data sources, a dataset, and a DataGridView control.

# Build the form and test it with valid data

+   1. Start a new application named ProductMaintenance in the C:\C# 2012\Chapter 18 directory, and use the techniques in figures 18-1 through 18-8 to create a data source by adding the MMABooks.mdf file that's in the C:\C# 2012\Database directory to the project. Then, change the "Copy to output Directory" property of the database file to "Copy if never".
+   2. Drag the data source onto the form and adjust the size of the form and the DataGridView control as needed, but don't change anything else.