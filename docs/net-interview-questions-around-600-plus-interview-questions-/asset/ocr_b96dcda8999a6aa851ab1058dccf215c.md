SQL which checks for timestamp before updating and any mismatch in timestamp it will not update the records. This is the best practice used by industries for locking.

```
Update table1 set fld1=@test where LastTimeStamp=@CurrentTimeStamp
```

Check for original values stored in SQL SERVER and actual changed values. In stored procedure check before updating that the old data is same as the current. Example in the below shown SQL before updating field1 we check that is the old field1 value same. If not then some one else has updated and necessary action has to be taken.

```
Update table1 set fld1=@test where field1 = @oldfield1value
```

Locking can be handled at ADO.NET side or at SQL SERVER side i.e. in stored procedures: For more details of how to implementing locking in SQL SERVER read “What are different locks in SQL SERVER ?” in SQL SERVER chapter.

> Note : This is one of the favorite questions of interviewer, so cram it...W'ben I say cram ill do not mean ill.... I mean understand it. This book has tried to cover ADO.NET as much as possible, but indeterminant nature of ADO.NET interview questions makes it difficult to make full justice. But hope so that the above questions will make you quiet confident during interviews.

# (A)How can we perform transactions in .NET?

The most common sequence of steps that would be performed while developing a transactional application is as follows:

+   Open a database connection using the Open method of the connection object.

+   Begin a transaction using the Begin Transaction method of the connection object. This method provides us with a transaction object that we will use later to commit or rollback the transaction. Note that changes caused by any queries executed before calling the Begin Transaction method will be committed to the database immediately after they execute. Set the Transaction property of the command object to the above mentioned transaction object.

+   Execute the SQL commands using the command object. We may use one or more command objects for this purpose, as long as the Transaction property of all the objects is set to a valid transaction object.

+   Commit or roll back the transaction using the Commit or Rollback method of the transaction object.

+   Close the database connection.

# (I) What is difference between Dataset. clone and Dataset. copy?

Clone : It only copies structure, does not copy data.

Copy : Copies both structure and data.

# (A) Can you explain the difference between an ADO.NET Dataset and an ADO Recordset?

There two main basic differences between recordset and dataset :