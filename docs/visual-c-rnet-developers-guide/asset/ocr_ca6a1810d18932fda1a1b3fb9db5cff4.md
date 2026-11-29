![](bbox=[0.265, 0.085, 0.695, 0.305])

+   8. Select options as needed to complete the table copying process.
+   9. Click Next. You'll see a final output dialog box that shows how the data from the source table will get mapped into the target table. Normally, this table will show an exact copy when you use the same DBMS for both source and target table. However, you'll want to check it carefully when the source and target DBMS aren't the same. Since DBMS rarely provides the same level of data type support, you may find that some data is compromised due to data translation.
+   10. Click Finish if you're happy with the target data and format. Otherwise, click Cancel. If you select Finish, then Table Copy will create the new table for you.

# An Overview of Visual C++ Classes

Any discussion of creating database applications in C++ will eventually get to the classes you need to know about in order to actually do something. Each class performs a very specific task, so it's important to know which class to use and where to use it. The overall goal of all the classes is to get specific data from the server and display it on your screen or output it to your printer.

The first class you need to know about is CDatabase (ODBC) or CADOConnection (ADO). The objects you create with these classes allow you to gain access to the data within the database. You'll either create a pointer to a particular record or download an entire query; the database object creates the connection that you'll need. What kind of data access you get depends on whether you've created a form view (one-record display of all the data) or a record view (a grid of all records matching a specific criteria).

**Note** It helps to think of a database object as a pipe that will bring data from the data well to your computer.

Once you've got a connection to your database, you'll need some kind of container to hold the information it contains. That's where the CRecordset (ODBC) and CADORecordset (ADO) classes come into play. A _recordset_ holds the data that you'll eventually display onscreen. It helps to think of a recordset as a container for holding the data in your database. There are three kinds of recordsets:

+   - **Table** A table-type recordset represents the data in one table of a database. You can do anything to this single table, including add, remove, or edit records.
+   - **Dynaset** You'll use a dynaset-type recordset when you need to use a query to extract information from one or more tables in a database. As in a table-type recordset, you can add, remove, or edit records in a dynaset-type recordset.