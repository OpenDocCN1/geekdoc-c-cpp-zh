```
public partial class StoredProcedures
{
    [Microsoft.SqlServer.Server.SqlProcedure]
    public static void UpdateEmployeeLogin()
    {
        // Put your code here
    }
}
```

Managed code objects in SQL Server leverage the .NET Framework data classes (that is, ADO.NET) to do their work. This means that stored procedures you write will instantiate and use classes such as SqlConnection and SqlCommand. The code you write is identical to data access code that you would write from within any other .NET project type: class libraries, web projects, and Windows Forms projects. Because the common denominator is the use of ADO.NET classes, developers don’t need to learn another language (such as T-SQL) to perform work in the database.

> **Note**
> 
> It’s beyond the scope of this chapter to cover the relative merits or disadvantages of writing your database objects in managed code as opposed to T-SQL. Check out the whitepaper available on Microsoft Developer Network (MSDN) titled “Using CLR Integration in SQL Server 2005.” Although it’s fairly old (it was written in November 2004), it is a great treatment of this subject and is highly recommended reading.

Listing 13.2 shows a fleshed-out C# routine that updates the AdventureWorks Employee table with login information. None of this code is complicated, and it can be easily understood (and written) by anyone with C# data access experience.

# LISTING 13.2 Managed Code for Updating Employee Login Values

Click here to view code image

```
using System;
using System.Data;
using System.Data.SqlClient;
using System.Data.SqlTypes;
using Microsoft.SqlServer.Server;

public partial class StoredProcedures
{
    [Microsoft.SqlServer.Server.SqlProcedure]
    public static void UpdateEmployeeLogin(SqlInt32 employeeId,
    SqlInt32 managerId, SqlString loginId, SqlString
    title,
```