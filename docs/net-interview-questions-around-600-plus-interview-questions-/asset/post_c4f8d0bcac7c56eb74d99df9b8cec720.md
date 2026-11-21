
Above is a sample code which shows how to load multiple “DataTable” objects in one “DataSet” object. Sample code shows two tables “Table1” and “Table2” in object ObjDataSet.

```
lstData.DataSource = objDataSet.Tables("Table1").DefaultView
```

In order to refer “Table1” DataTable, use Tables collection of DataSet and the DefaultView object will give you the necessary output.

## (B) How can we add relation between table in a DataSet?

```
Dim objRelation As DataRelation
objRelation = New DataRelation("CustomerAddresses", objDataSet.Tables("Customer").Columns("Custid"),
objDataSet.Tables("Addresses").Columns("Custid_fk"))
objDataSet.Relations.Add(objRelation)
```

Relations can be added between “DataTable” objects using the “DataRelation” object. Above sample code is trying to build a relationship between “Customer” and “Addresses” “Datatable” using “CustomerAddresses” “DataRelation” object.

## (B) What is the use of CommandBuilder?

CommandBuilder builds “Parameter” objects automatically. Below is a simple code which uses commandBuilder to load its parameter objects.

```
Dim pobjCommandBuilder As New OleDbCommandBuilder(pobjDataAdapter)
pobjCommandBuilder.DeriveParameters(pobjCommand)
```

Be careful while using “DeriveParameters” method as it needs an extra trip to the Datastore which can be very inefficient.

## (B) What’s difference between “Optimistic” and “Pessimistic” locking?

In pessimistic locking when user wants to update data it locks the record and till then no one can update data. Other user’s can only view the data when there is pessimistic locking.

In optimistic locking multiple users can open the same record for updating, thus increase maximum concurrency. Record is only locked when updating the record. This is the most preferred way of locking practically. Nowadays browser based application is very common and having pessimistic locking is not a practical solution.

## (A) How many ways are there to implement locking in ADO.NET?

Following are the ways to implement locking using ADO.NET :

- When we call “Update” method of DataAdapter it handles locking internally. If the DataSet values are not matching with current data in Database it raises concurrency exception error. We can easily trap this error using Try..Catch block and raise appropriate error message to the user.

- Define a DateTime stamp field in the table. When actually you are firing the UPDATE SQL statements compare the current timestamp with one existing in the database. Below is a sample SQL which checks for timestamp before updating and any mismatch in timestamp it will not update the records. This is the best practice used by industries for locking.

```
Update table1 set fld1=@test where LastTimeStamp=@CurrentTimeStamp
```

Check for original values stored in SQL SERVER and actual changed values. In stored procedure check before updating that the old data is same as the current. Example in the below shown SQL before updating field1 we check that is the old field1 value same. If not then some one else has updated and necessary action has to be taken.

```
Update table1 set fld1=@test where field1 = @oldfield1value
```

Locking can be handled at ADO.NET side or at SQL SERVER side i.e. in stored procedures: For more details of how to implementing locking in SQL SERVER read “What are different locks in SQL SERVER ?” in SQL SERVER chapter.

> Note : This is one of the favorite questions of interviewer, so cram it... When I say cram I do not mean it.... I mean understand it. This book has tried to cover ADO.NET as much as possible, but indeterminate nature of ADO.NET interview questions makes it difficult to make full justice. But hope so that the above questions will make you quite confident during interviews.

## (A) How can we perform transactions in .NET?

The most common sequence of steps that would be performed while developing a transactional application is as follows:

- Open a database connection using the Open method of the connection object.

- Begin a transaction using the Begin Transaction method of the connection object. This method provides us with a transaction object that we will use later to commit or rollback the transaction. Note that changes caused by any queries executed before calling the Begin Transaction method will be committed to the database immediately after they execute. Set the Transaction property of the command object to the above mentioned transaction object.

- Execute the SQL commands using the command object. We may use one or more command objects for this purpose, as long as the Transaction property of all the objects is set to a valid transaction object.

- Commit or roll back the transaction using the Commit or Rollback method of the transaction object.

- Close the database connection.

## (I) What is difference between Dataset.Clone and Dataset.Copy?

Clone : It only copies structure, does not copy data.

Copy : Copies both structure and data.

## (A) Can you explain the difference between an ADO.NET Dataset and an ADO Recordset?

There are two main basic differences between recordset and dataset :

- With dataset you can retrieve data from two databases like Oracle and SQL Server and merge them in one dataset , with recordset this is not possible
- All representation of Dataset is using XML while recordset uses COM.
- Recordset cannot be transmitted on HTTP while Dataset can be.

## (A) Explain in detail the fundamental of connection pooling?

When a connection is opened first time a connection pool is created and is based on the exact match of the connection string given to create the connection object. Connection pooling only works if the connection string is the same. If the connection string is different, then a new connection will be opened, and connection pooling won't be used.

![](img/2f7f6d57daf7bad0a388e880ce82d059_184_0.png)

Figure 9.5: Connection Pooling action.

Let's try to explain the same pictorially. In the above figure you can see there are three requests “Request1”, “Request2” and “Request3”. “Request1” and “Request3” have same connection string so no new connection object is created for “Request3” as the connection string is same. They share the same object “ConObject1”. But new object “ConObject2” is created for “Request2” as the connection string is different.

> Note : The difference between the connection string is that one has “User id=sa” and other has “User id=Testing”.

## (A) What is Maximum Pool Size in ADO.NET Connection String?

Maximum pool size decides the maximum number of connection objects to be pooled. If the maximum pool size is reached and there is no usable connection available the request is queued until connections are released back into pool. So it's always a good habit to either call the close or dispose method of the connection as soon as you have finished work with the connection object.

## (A) How to enable and disable connection pooling?

For .NET it is enabled by default but if you want to just make sure set Pooling=true in the connection string. To disable connection pooling set Pooling=false in connection string if it is an ADO.NET Connection. If it is an OLEDBConnection object set OLE DB Services=-4 in the connection string.

## 10 SQL Server

> Note : This chapter is too small to cover SQL Server completely. I will suggest you to buy my SQL Server Interview Question book to gain full confidence during interview for this product.

### (B) What is normalization? What are different types of normalization?

> Note: A regular .NET programmer working on projects often stumbles in this question, which is but obvious. Bad part is sometimes interviewer can take this as a very basic question to be answered and it can be a turning point for the interview. So let's cram it.

It is set of rules that have been established to aid in the design of tables that are meant to be connected through relationships. This set of rules is known as Normalization.

Benefits of normalizing your database will include:

- Avoiding repetitive entries
- Reducing required storage space
- Preventing the need to restructure existing tables to accommodate new data.
- Increased speed and flexibility of queries, sorts, and summaries.

> Note : During interview people are expected to answer maximum of three normal forms and that's what is expected practically. Actually you can normalize database to fifth normal form. But believe this book will answer three normal forms that will put you in decent shape during interview.

Following are the three normal forms :

### First Normal Form

For a table to be in first normal form, data must be broken up into the smallest units possible. In addition to breaking data up into the smallest meaningful values, tables in first normal form should not contain repeating groups of fields.
