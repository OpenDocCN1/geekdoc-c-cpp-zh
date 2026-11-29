A complete project LINQtoSQLQuery can be found from the folder DBProjects\Chapter 7 located at the accompanying ftp site (see Chapter 1).

# 7.10 CHAPTER SUMMARY

Data updating and deleting queries are discussed in this chapter with three popular databases: Microsoft Access, SQL Server, and Oracle.

Four popular data updating and deleting methods are discussed and analyzed with eight real project examples:

+   1. Use TableAdapter DBDirect methods such as TableAdapter.Update() and TableAdapter.Delete() to update and delete data directly against the databases.

+   2. Use TableAdapter.Update() method to update and execute the associated TableAdapter's properties such as UpdateCommand or DeleteCommand to save changes made for the table in the DataSet to the table in the database.

+   3. Use the runtime objects method to develop and execute the Command's method ExecuteNonQuery() to update or delete data against the database directly.

+   4. Use LINQ to SQL query method to update and delete data against our sample SQL Server database CSE_DEPT.mdf.

Both methods 1 and 2 need to use the Visual Studio.NET Design Tools and Wizards to create and configure suitable TableAdapters, build the associated queries using the Query Builder, and call those queries from the Visual C#.NET applications. The difference between methods 1 and 2 is that method 1 can be used to directly access the database to perform the data updating and deleting in a single step. Method 2 needs two steps to finish the data updating or deleting. First, the data updating or deleting are performed to the associated tables in the DataSet, and then those updated or deleted data are updated to the tables in the database by executing the TableAdapter.Update() method.

This chapter is divided into two parts: Part I provides discussions on data updating and deleting using methods 1 and 2, or in other words, using the TableAdapter.Update() and TableAdapter.Delete() methods developed in the Visual Studio.NET Design Tools and Wizards. Part II presents the data updating and deleting using the runtime objects method to develop command objects to execute the ExecuteNonQuery() method dynamically. Updating and deleting data against our sample database using the LINQ to SQL query method are also discussed in the second part.

Eight real sample projects are provided in this chapter to help readers to understand and design the professional data-driven applications to update or delete data against three types of databases: Microsoft Access 2007, SQL Server 2005 SP2, and Oracle Database 10g XE R2. The stored procedures are discussed in the last section of each part to help readers to perform the data updating or deleting more efficiently and conveniently.

# HOMEWORK

# 1. True/False Selections

+   1. Three popular data updating methods are: the TableAdapter DBDirect method and the TableAdapter.Update() and ExecuteNonQuery() methods of the Command class.

+   2. Unlike the Fill() method, a valid database connection must be set before data can be updated in the database.