
## An introduction to ADO.NET 4.5

ADO.NET 4.5 (ActiveX Data Objects) is the primary data access API for the .NET Framework. It provides the classes that are used when you develop database applications. The topics that follow introduce you to the important ADO.NET concepts.

### How the basic ADO.NET components work

Figure 12-10 presents the primary ADO.NET objects that are used when you develop database applications. To start, the data that's retrieved from a database is stored in a dataset that contains one or more data tables. Then, the data in the data tables can be displayed in one or more controls on the page. When the data in a control is updated, the change is reflected in the data table and is passed on to the database.

To manage the flow of data between a dataset and a database, ADO.NET uses a data adapter. The data adapter uses commands that define the SQL statements to be issued. If a command contains a Select statement, for example, the command connects to the database using a connection and passes the Select statement to the database. After the Select statement is executed, the result set it produces is sent back to the data adapter, which stores the results in the data table.

To update the data in a database, the data adapter can use a command that contains an Insert, Update, or Delete statement for a data table. Then, the command uses the connection to connect to the database and perform the requested operation.

When you use a SQL data source to work with the data in a database as shown in chapter 4, the data is stored in a dataset by default. Then, the data source provides the information ADO.NET needs to connect to the database, and it specifies the SQL statements ADO.NET uses to retrieve and update the data. You'll learn more about that in the chapters that follow.

The ADO.NET classes for the data adapters, commands, and connections that work directly with a database are provided by the .NET data providers. The .NET Framework currently includes data providers for SQL Server, Oracle, OLE DB, and ODBC, although the Oracle data provider has been deprecated. You can use SQL data source to work with any of these data providers.

Although it's not apparent in this figure, the data in a dataset is independent of the database that the data was retrieved from. In fact, when you use a SQL data source, the connection to the database is automatically closed after each operation. Because of that, the application must work with the copy of the data that's stored in the dataset. The architecture that's used to implement this type of data processing is referred to as a disconnected data architecture.

Although a disconnected data architecture is more complicated than a connected architecture, it improves system performance by using fewer system resources for maintaining connections. It also works well with ASP.NET web applications, which are inherently disconnected.

## Basic ADO.NET objects

![](img/5851b0288f4f8850a77a096ee3768af3_412_0.png)

### Description

- ADO.NET uses two types of objects to access the data in a database: datasets, which can contain one or more data tables, and .NET data provider objects, which include data adapters, commands, and connections.
- A dataset stores data from the database so it can be accessed by the application. The .NET data provider objects retrieve data from and update data in the database.
- To retrieve data from a database and store it in a data table, a data adapter object issues a Select statement that's stored in a command object. Next, the command object uses a connection object to connect to the database and retrieve the data. Then, the data is passed back to the data adapter, which stores the data in a table within the dataset.
- To update the data in a database based on the data in a data table, the data adapter object issues an Insert, Update, or Delete statement that's stored in a command object. Then, the command object uses a connection to connect to the database and update the data.
- When you use a SQL data source, it specifies the information for connecting to the database and for retrieving and updating data.
- The data provider remains connected to the database only long enough to retrieve or update the specified data. Then, it disconnects from the database and the application works with the data via the dataset object. This is referred to as a disconnected data architecture.
- All of the ADO.NET objects are implemented by classes in the System.Data namespace of the .NET Framework. However, the specific classes used to implement the connection, command, and data adapter objects depend on the .NET data provider you use.

## Concurrency and the disconnected data architecture

Although the disconnected data architecture has advantages, it also has some disadvantages. One of those is the conflict that can occur when two or more users retrieve and then try to update data in the same row of a table. This is called a concurrency problem. This is possible because once a program retrieves data from a database, the connection to that database is dropped. As a result, the database management system can't manage the update process.

To illustrate, consider the situation shown in figure 12-11. Here, two users are using the Products table at the same time. These users could be using the same page of a web site or different pages that have accessed the Products table. Now, suppose that user 1 modifies the unit price in the row for a product and updates the Products table in the database. Suppose too that user 2 modifies the description in the row for the same product, and then tries to update the Products table in the database. What will happen? That will depend on the concurrency control that's used by the programs.

When you use ADO.NET, you have two choices for concurrency control. First, you can use optimistic concurrency, which checks whether a row has been changed since it was retrieved. If it has, the update or deletion will be refused and a concurrency exception will be thrown. Then, the program should handle the error. For example, it could display an error message that tells the user that the row could not be updated and then retrieve the updated row so the user can make the change again.

Second, you can use the “last in wins” technique, which works the way its name implies. Since no checking is done with this technique, the row that's updated by the last user overwrites any changes made to the row by a previous user. For the example above, the row updated by user 2 will overwrite changes made by user 1, which means that the description will be right but the unit price will be wrong. Since errors like this corrupt the data in a database, optimistic concurrency is used by most programs.

If you know that concurrency will be a problem, you can use a couple of programming techniques to limit concurrency exceptions. If a program uses a dataset, one technique is to update the database frequently so other users can retrieve the current data. The program should also refresh its dataset frequently so it contains the recent changes made by other users.

Another way to avoid concurrency exceptions is to retrieve and work with just one row at a time. That way, it's less likely that two users will update the same row at the same time. In contrast, if two users retrieve the same table, they will of course retrieve the same rows. Then, if they both update the same row in the table, even though it may not be at the same time, a concurrency exception will occur when they try to update the database.

### Two users who are working with copies of the same data

![](img/5851b0288f4f8850a77a096ee3768af3_414_0.png)

### What happens when two users try to update the same row

- When two or more users retrieve the data in the same row of a database table at the same time, it is called concurrency. Because ADO.NET uses a disconnected data architecture, the database management system can't prevent this from happening.
- If two users try to update the same row in a database table at the same time, the second user's changes could overwrite the changes made by the first user. Whether or not that happens depends on the concurrency control that the programs use.
- With optimistic concurrency, the program checks to see whether the database row that's going to be updated or deleted has been changed since it was retrieved. If it has, a concurrency exception occurs and the update or deletion is refused. Then, the program should handle the exception.
- If optimistic concurrency isn't in effect, the program doesn't check to see whether a row has been changed before an update or deletion takes place. Instead, the operation proceeds without throwing an exception. This is referred to as “last in wins” because the last update overwrites any previous update. And this can lead to errors in the database.

### How to avoid concurrency errors

- For many applications, concurrency errors rarely occur. As a result, optimistic concurrency is adequate because the users will rarely have to resubmit an update or deletion that is refused.
- If concurrency is likely to be a problem, a program that uses a dataset can be designed so it updates the database and refreshes the dataset frequently. That way, concurrency errors are less likely to occur.
- Another way to avoid concurrency errors is to design a program so it retrieves and updates just one row at a time. That way, there's less chance that two users will retrieve and update the same row at the same time.
