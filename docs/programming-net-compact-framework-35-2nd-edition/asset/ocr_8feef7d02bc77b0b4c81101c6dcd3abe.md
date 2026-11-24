we demonstrate in this chapter, is that the presence of a stored procedure makes it easy to set up repetitive execution of the same command while varying the parameters with each execution.

As each stored procedure executes, your program receives the stored procedure's return value, which your program can use to decide whether the procedure executed successfully. Procedure-based command objects are helpful whether they are being used by a data adapter to move data between the database and ADO.NET objects or by your application to operate directly on a database without the involvement of ADO.NET classes.

# 6.4.5 DataSet Objects and Concurrency

Unlike SQL Server CE, SQL Server provides concurrency protection; that is, if data within a row of a data table is modified on the server (probably by some other user) after the Fill method has executed and before the Update method executes, the update of that row fails. After the Update method has completed, your application can determine which rows did not successfully update and retrieve their new values from the database. There is no automatic response for this situation. Your application must decide whether to resubmit its values, submit revised values, notify the user, forget it, and so on.

# 6.4.6 Using Multi SELECT Stored Procedures

When doing data modifications via data sets, it is very advantageous to have each adapter's command contain just one SELECT statement. As the preceding paragraphs mentioned, one DataAdapter should map to one database table. However, if you are retrieving data for display only, this restriction does not apply, and with good reason.

Often you have a stored procedure that executes several SELECT statements to gather related information about a certain subject. Such a stored procedure might gather information about an employee, including that employee's orders, the customers for those orders, the line items, and the products for those line items. Listing 6.17 shows a simplified version of such a stored procedure.

# LISTING 6.17: A Multi SELECT Stored Procedure

```
CREATE PROCEDURE dbo.procGetEmployeeII
@EmployeeID int
AS
BEGIN
```