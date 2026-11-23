```
command.Parameters.Add(p1);
connection.Open();
using (SqlDataReader reader = command.ExecuteReader())
{
    while (reader.Read())
    {
        int recursionLevel = (int)reader["lvl"];
        string title = (string)reader["Title"];
        string pub = (string)reader["Publisher"];
        DateTime releaseDate = (DateTime)reader["ReleaseDate"];
        Console.WriteLine("{0} - {1} ({2:d})", title, pub, releaseDate);
    }
}
}
```

When you run the application and pass the publisher Wrox Press, you get the result as shown:

Professional C# (Beta 2 Edition) - Wrox Press; 6/1/2001
Beginning C# - Wrox Press; 9/15/2001
Professional C# Web Services - Wrox Press; 12/1/2001
Professional C# 2nd Edition - Wrox Press; 3/28/2002
Beginning Visual C# - Wrox Press; 8/20/2002
Professional ADO.NET 2 with SQL Server 2005 - Wrox Press; 10/1/2002
ASP to ASP.NET Migration Handbook - Wrox Press; 2/1/2003
Professional C# 3rd Edition - Wrox Press; 6/2/2004
Professional C# 2005 - Wrox Press; 11/7/2005
Beginning Visual C# 2005 - Wrox Press; 11/1/2005
Professional C# 2008 with .NET 3.5 - Wrox Press; 6/12/2007
Beginning Visual C# 2008 - Wrox Press; 5/5/2008
Professional C# 2008 - Wrox Press; 5/24/2008
Professional C# 4 and .NET 4 - Wrox Press; 3/8/2010
Beginning Visual C# 2010 - Wrox Press; 4/1/2010
Real World .NET, C#, and Silverlight - Wrox Press; 11/22/2011
Professional C# 2012 and .NET 4.5 - Wrox Press; 10/18/2012
Beginning Visual C# 2012 Programming - Wrox Press; 12/4/2012
Professional C# 5.0 and .NET 4.5.1 - Wrox Press; 2/9/2014
Professional C# 6 and .NET Core 1.0 - Wrox Press; 4/21/2016
Professional C# 7 and .NET Core 2.0 - Wrox Press; 4/12/2018

Depending on the return of the stored procedure, you need to invoke the stored procedure with ExecuteReader, ExecuteScalar, or ExecuteNonQuery.

With a stored procedure that contains Output parameters, you need to specify the Direction property of the SqlParameter. By default, the direction is ParameterDirection.Input:

```
var pOut = new SqlParameter();
pOut.Direction = ParameterDirection.Output;
```

# ASYNCHRONOUS DATA ACCESS

Accessing the database can take some time. Here you shouldn't block the user interface. The ADO.NET classes offer task-based asynchronous programming by offering asynchronous methods in addition to the synchronous ones. The following code snippet is like the previous one using the SqlDataReader, but it makes use of Async method calls. The connection is opened with SqlConnection.OpenAsync, the reader is returned from the method SqlCommand.ExecuteReaderAsync, and the records are retrieved using SqlDataReader.ReadAsync. With all these methods, the calling thread is not blocked but can do other work before getting the result (code file AsyncSamples/Program.cs):

```
public static async Task Main()
{
    await ReadAsync("Wrox Press");
}
```