
NOTE Local functions are explained in Chapter 13, “Functional Programming with C#.”

When you invoke the method ExecuteReader of the SqlCommand object, a SqlDataReader is returned. Note that the SqlDataReader needs to be disposed after it has been used. Also note that this time the SqlConnection object is not explicitly disposed at the end of the method. Passing the parameter CommandBehavior.CloseConnection to the ExecuteReader method automatically closes the connection on closing of the reader. If you don’t supply this setting, you still need to close the connection.

For reading the records from the data reader, the Read method is invoked within a while loop. The first call to the Read method moves the cursor to the first record returned. When Read is invoked again, the cursor is positioned to the next record—if there’s a record available. The Read method returns false if no resource is available at the next position. When accessing the values of the columns, different GetXXX methods are invoked, such as GetInt32, GetString, and GetDateTime. These methods are strongly typed as they return the specific type needed, such as int, string, and DateTime. The index passed to these methods corresponds to the columns returned with the SQL SELECT statement, so the index stays the same even if the database structure changes. With the strongly typed GetXXX methods you need to pay attention to values where null is returned from the database; here the GetXXX method throws an exception with a value type returned. With the data retrieved, the ReleaseDate can be null. To avoid an exception in this case, the C# conditional statement ?: is used to check whether the value is null with the SqlDataReader.IsDBNull method. In that case, null is assigned to a nullable DateTime. Only if the value is not null, the DateTime is accessed with the GetDateTime method (code file CommandSamples/Program.cs):

```csharp
public static void ExecuteReader(string title)
{
    //...
    var connection = new SqlConnection(GetConnectionString());
    var command = new SqlCommand(GetBookQuery(), connection);
    var parameter = new SqlParameter("Title", SqlDbType.NVarChar, 50)
    {
        Value = title
    };
    command.Parameters.Add(parameter);
    connection.Open();
    using (SqlDataReader reader =
        command.ExecuteReader(CommandBehavior.CloseConnection))
    {
        while (reader.Read())
        {
            int id = reader.GetInt32(0);
            string bookTitle = reader.GetString(1);
            string publisher = reader.GetString(2);
            DateTime? releaseDate = reader.IsDBNull(3) ? (DateTime?)null : reader.GetDateTime(3);
            DateTime fromTime = reader.GetDateTime(4);
            Console.WriteLine($"{id}.{bookTitle,-40} {publisher,-15} " +
                $"{releaseDate:d}");
        }
    }
}
```

When you run the application and pass the title Professional C# to the ExecuteReader method, you see this output:

| No. | Title | Publisher | Release Date |
|---|---|---|---|
| 1015. | Professional C# 7 and .NET Core 2.0 | Wrox Press | 4/2/2018 |
| 1. | Professional C# 6 and .NET Core 1.0 | Wrox Press | 4/11/2016 |
| 11. | Professional C# 5.0 and .NET 4.5.1 | Wrox Press | 2/9/2014 |
| 12. | Professional C# 2012 and .NET 4.5 | Wrox Press | 10/18/2012 |
| 9. | Professional C# 4 and .NET 4 | Wrox Press | 3/8/2010 |
| 8. | Professional C# 2008 | Wrox Press | 5/24/2008 |
| 18. | Professional C# 2005 with .NET 3.0 | Wrox Press | 6/12/2007 |
| 12. | Professional C# 2005 | Wrox Press | 11/7/2005 |
| 6. | Professional C# 3rd Edition | Wrox Press | 12/1/2006 |
| 10. | Professional C# 2nd Edition | Wrox Press | 6/26/2002 |
| 1010. | Professional C# Web Services | Wrox Press | 12/1/2001 |
| 102. | Professional C# (Beta 2 Edition) | Wrox Press | 6/1/2001 |

With the SqlDataReader, instead of using the typed methods GetXXX, you can use the untyped indexer that returns an object. With this, you need to cast to the corresponding type:

```csharp
int id = (int)reader[0];
string bookTitle = (string)reader[1];
DateTime? releaseDate = (DateTime?)reader[3];
```

The indexer of the SqlDataReader also allows a string to be used instead of the int, passing the column name. This is the slowest method of these different options, but it might fulfill your needs. Compared to the time it costs to make a service call, the additional time needed to access the indexer can be ignored:

```csharp
int id = (int)reader["id"];
string bookTitle = (string)reader["Title"];
string publisher = (string)reader["Publisher"];
DateTime? releaseDate = (DateTime?)reader["ReleaseDate"];
```

## Calling Stored Procedures

Calling a stored procedure with a command object is just a matter of defining the name of the stored procedure, adding a definition for each parameter of the procedure, and then executing the command with one of the methods presented in the previous section.

The following sample calls the stored procedure GetBooksByPublisher to get all the books from a publisher. This stored procedure receives one parameter to return records of the requested books:

```sql
CREATE PROCEDURE [ProcSharp].[GetBooksByPublisher]
@publisher nvarchar(50)
As
SELECT [id], [Title], [Publisher], [ReleaseDate] FROM [ProcSharp].[Books]
WHERE [Publisher] = @publisher ORDER BY [ReleaseDate]
```

To invoke the stored procedure, the CommandText of the SqlCommand object is set to the name of the stored procedure, and the CommandType is set to CommandType.StoredProcedure. Other than that, the command is invoked similarly to the way you’ve seen before. The parameter is created using the CreateParameter method of the SqlCommand object, but you can also use other methods to create the parameter used earlier as well. With the parameter, the SqlDbType, ParameterName, and Value properties are filled. Because the stored procedure returns records, it is invoked by calling the method ExecuteReader (code file Commands/Samples/Program.cs):

```csharp
private static void StoredProcedure(string publisher)
{
    using (var connection = new SqlConnection(GetConnectionString()))
    {
        SqlCommand command = connection.CreateCommand();
        command.CommandText = "[ProcSharp].[GetBooksByPublisher]";
        command.CommandType = CommandType.StoredProcedure;
        SqlParameter p1 = command.CreateParameter();
        p1.SqlDbType = SqlDbType.NVarChar;
        p1.ParameterName = "@Publisher";
        p1.Value = publisher;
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

```csharp
var pOut = new SqlParameter();
pOut.Direction = ParameterDirection.Output;
```

## ASYNCHRONOUS DATA ACCESS

Accessing the database can take some time. Here you shouldn't block the user interface. The ADO.NET classes offer task-based asynchronous programming by offering asynchronous methods in addition to the synchronous ones. The following code snippet is like the previous one using the SqlDataReader, but it makes use of Async method calls. The connection is opened with SqlConnection.OpenAsync, the reader is returned from the method SqlCommand.ExecuteReaderAsync, and the records are retrieved using SqlDataReader.ReadAsync. With all these methods, the calling thread is not blocked but can do other work before getting the result (code file AsyncSamples/Program.cs):

```csharp
public static async Task Main()
{
    await ReadAsync("Wrox Press");
}
```
