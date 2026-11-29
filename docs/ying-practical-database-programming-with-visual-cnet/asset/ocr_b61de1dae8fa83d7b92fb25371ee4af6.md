# Data Updating and Deleting with Visual C#.NET

In this chapter, we will discuss how to update and delete data in the databases. Generally, many different methods are provided and supported by Visual C#.NET and .NET Framework to help users perform data updating and deleting in the database. Among them, three popular methods are widely implemented:

+   1. Use TableAdapter DBDirect methods such as TableAdapter.Update() and TableAdapter.Delete() to update and delete data directly in the tables.
+   2. Use the TableAdapter.Update() method to update and execute the associated TableAdapter's properties such as UpdateCommand or DeleteCommand to save changes made to the table in the DataSet to the table in the database.
+   3. Use the runtime objects method to develop and execute the Command's method ExecuteNonQuery() to update or delete data in the database directly.

Both methods 1 and 2 need to use Visual Studio.NET Design Tools and Wizards to create and configure suitable TableAdapters, build the associated queries using the Query Builder, and call those queries from Visual C#.NET applications. The difference between method 1 and 2 is that method 1 can be used to directly access the database to perform data updating and deleting in a single step. Method 2, however, needs two steps to finish the data updating or deleting. First, the data updating or deleting is performed on the associated tables in the DataSet, and then those updated or deleted data are updated to the tables in the database by executing the TableAdapter.Update() method.

This chapter is divided into two parts: Part I provides discussions on data updating and deleting using methods 1 and 2, or in other words, using the TableAdapter.Update() and TableAdapter.Delete() methods developed in Visual Studio.NET Design Tools and Wizards. Part II presents data updating and deleting using the runtime objects method by developing command objects to execute the ExecuteNonQuery() method dynamically. Updating and deleting data using the LINQ to SQL query is also discussed in that part.

When finished with this chapter, you will: