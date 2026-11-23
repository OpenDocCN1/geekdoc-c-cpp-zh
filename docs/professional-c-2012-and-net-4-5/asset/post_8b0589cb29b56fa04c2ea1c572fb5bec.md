
> NOTE An OleDbDataReader keeps the database connection open until it is explicitly closed.

The OleDbDataReader class cannot be instantiated directly—it is always returned by a call to the ExecuteReader method of the OleDbCommand class. Once you have an open data reader, there are various ways to access the data contained within it.

When the OleDbDataReader object is closed (via an explicit call to Close or the object being garbage collected), the underlying connection may also be closed, depending on which of the ExecuteReader methods was called. If you call ExecuteReader and pass CommandBehavior.CloseConnection, you can force the connection to be closed when the reader is closed.

The OleDbDataReader class has an indexer that permits access (although not type-safe access) to any field using the familiar array style syntax:

```
object o = aReader[0];
or
object o = aReader["CategoryID"];
```

Assuming that the CategoryID field was the first in the SELECT statement used to populate the reader, these two lines are functionally equivalent, although the second is slower than the first; to verify this, a test application was written that performs one million iterations of accessing the same column from an open data reader, just to get some numbers that were big enough to read. You probably don’t read the same column one million times in a tight loop, but every (micro) second counts, so you should write code that is as optimal as possible.

There is one other option when accessing data from a DataReader — you can use the type-safe GetInt32, GetDouble, or other similar methods. When the first edition of this book was written, GetInt32 was the fastest way to read an integer from an open data reader object. On a six-core AMD box, the figures are now as follows:

| ACCESS METHOD | TIME FOR 1 MILLION ITERATIONS |
|---|---|
| Numeric indexer - reader[0] | 23ms |
| String indexer - reader["Field"] | 109ms |
| Method call - reader.GetInt32 | 177ms |

These figures are surprising. In previous versions of this code (on older framework versions), GetInt32 has always beaten the other versions hands down (by a factor of nearly 10).

In the current version, however, Microsoft has definitely made some optimizations, as now it’s the slowest of the three methods—most probably due to better JIT compilation, function inlining, and better optimizations by the x64 processor. Even if you spent a good deal of time looking at the IL code emitted in each case to see if you could spot an obvious reason for this about-face, you probably couldn’t find one.

The following example is almost the same as the previous one, except that in this instance the OLE DB provider and all references to OLE DB classes have been replaced with their SQL counterparts. The example is located in the 04_DataReaderSql project on this book’s website:

```
using System;
using System.Data.SqlClient;
public class DataReaderSql
{
    public static int Main(string[] args)
    {
        string source = "server=(local);" +
            "Integrated Security=SSPI;" +
            "Database=northwind";
        string select = "SELECT ContactName,CompanyName FROM Customers";
        SqlConnection conn = new SqlConnection(source);
        SqlCommand cmd = new SqlCommand(select, conn);
        conn.Open();
        SqlDataReader reader = cmd.ExecuteReader();
        while(reader.Read())
        Console.WriteLine("{0} from {1}", reader.GetString(0),
            reader.GetString(1));
        reader.Close();
        conn.Close();
        return 0;
    }
}
```

Notice the difference? If you're typing this, do a global replace on OleDb with Sql, change the data source string, and recompile. It's that easy!

The same performance tests were run on the indexers for the SQL provider, and this time GetInt32 was the fastest—the results are shown in the following table:

| ACCESS METHOD | TIME TO COMPLETE 1 MILLION ITERATIONS |
|---|---|
| Numeric indexer — reader[0] | 59 ms |
| String indexer — reader["field"] | 153 ms |
| Method call — reader.GetInt32 | 38 ms |

This suggests that you should use the type-safe GetXXX methods when using a SqlDataReader and the numeric indexer when using an OleDbDataReader.

## ASYNCHRONOUS DATA ACCESS: USING TASK AND AWAIT

Now that you've seen the most performant methods for accessing individual parts of a data reader, it's time to move on to tuning another aspect of the data access—making it asynchronously.

When accessing data you are almost always going out of process for that data, and most of the time you'll be accessing data on another machine, so it makes sense to limit the amount of data being passed across these boundaries; and, to provide the illusion that the system is responsive, you'll probably want to make data access asynchronous, too.

The primary way you can asynchronously request data is by using the SqlCommand (or OleDbCommand) classes, as these classes contain methods that use the Asynchronous Programming Model (APM), which exposes methods such as BeginExecuteReader and EndExecuteReader, and that use the IAsyncResult interface. These methods have been available in .NET since version 1.0, but with .NET 4.0 Microsoft added the Task class and updated the APIs for many of the built-in classes. Using the Task class makes accessing data asynchronously much easier than before.

To use the Task class to access data, you'll typically write code as shown in the following example function:

```
public static Task<int> GetEmployeeCount()
{
    using (SqlConnection conn = new SqlConnection(GetDatabaseConnection()))
    {
        SqlCommand cmd = new SqlCommand("WAITFOR DELAY '0:0:02';select count(*) from employees", conn);
        return cmd.ExecuteScalarAsync().ContinueWith(t => Convert.ToInt32(t.Result));
    }
}
```

This code creates a `Task` object that can then be waited upon by a caller; and, you could, for example, construct tasks that read data from different tables and execute these as separate tasks. The syntax here may seem strange at first but it shows some of the power of the `Task` class. After creating a `SqlCommand` that runs slowly (by using a 2-second delay in the SQL code), it uses `ExecuteScalarAsync` to call this command. This returns an object, so `ContinueWith` is used to convert the result value of the first task to an integer. Therefore, the code now contains two tasks: one selecting an object and the second one converting that object to an integer.

While this pattern may seem odd at first it comes into its own when using a method such as `ExecuteReaderAsync` which returns a `SqlDataReader` object, as in the continuation task you can convert this to a list of object instances constructed from the data reader.

A fairly common use for asynchronous tasks is _fork and join_, which _forks_ the flow off to a set of asynchronous tasks, and then _joins_ back together at the end of all of the tasks. In .NET, this is accomplished using the `Task` class. You can fork calls off to several methods, like in the preceding example, which return tasks; then join the results together by calling `Task.WaitAll` and passing the set of tasks to the method. The example code for this section can be found in the `06_AsyncDataReaders` project on this book’s website.

```
var t1 = GetEmployeeCount();
var t2 = GetOrderCount();
Task.WaitAll(t1, t2);
```

Added to C# in .NET version 4.5 are the `async` and `await` keywords, which can be used to simplify executing tasks asynchronously. You can update the preceding example by adding the `async` modifier on the function declaration and adding `await` to the code, like this:

```
public static async Task<int> GetEmployeeCount()
{
    using (SqlConnection conn = new SqlConnection(GetDatabaseConnection()))
    {
        SqlCommand cmd = new SqlCommand("WAITFOR DELAY '0:0:02';select count(*) from employees", conn);
        return await cmd.ExecuteScalarAsync().ContinueWith(t => Convert.ToInt32(t.Result));
    }
}
```

In the calling code you can now simply write the following in order to call the async methods:

```
public static async Task GetEmployeesAndOrders()
{
    int employees = await GetEmployeeCount();
    int orders = await GetOrderCount();
    Console.WriteLine("Number of employees: {0}, Number of orders: {1}", employees, orders);
}
```

You must indicate that this is an asynchronous method ( one that uses `await`) by adding the `async` keyword to the method declaration. Then you can call the other asynchronous methods using `await`; the code looks like you’re calling simple methods but the compiler is constructing all of the asynchronous coordination code for you.
