# How to work with stored procedures

A stored procedure is a set of one or more SQL statements that are stored together in a database. To create a stored procedure, you use the CREATE PROCEDURE statement as shown in figure 12-9. Here, the stored procedure contains a single SELECT statement. To use the stored procedure, you send a request for it to be executed.

When the server receives the request, it executes the stored procedure. If the stored procedure contains a SELECT statement like the one in this figure, the result set is sent back to the calling program. If the stored procedure contains INSERT, UPDATE, or DELETE statements, the appropriate processing is performed.

Notice that the stored procedure in this figure accepts an *input parameter* named @State from the calling program. The value of this parameter is then substituted for the parameter in the WHERE clause so only customers in the specified state are included in the result set.

When it's done with its processing, a stored procedure can also pass *output parameters* back to the calling program. In addition, stored procedures can include *control-of-flow language* that determines the processing that's done based on specific conditions.