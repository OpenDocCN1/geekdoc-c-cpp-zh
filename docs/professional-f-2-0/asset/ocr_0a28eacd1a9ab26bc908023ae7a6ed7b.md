concept of where to Seq.filter, and various other constructs based on Seq. F#, when examined closely, is ideally situated as a functional language that has all the power of what you would do with SQL, with the added bonus that it is easily leveraged on the .NET framework. It allows separation of code that works with data (using F#), from code that retrieves data (using SQL).

In this chapter, various ways to work with F# will be demonstrated. It covers core fundamentals using core ADO.net libraries, what happens when you introduce an ORM into the mix, and then explores some possibilities around more F#-friendly ways to work with data.

# RETRIEVING DATA USING ADO.NET

There is little you can do without at least fundamentally getting some data in the first place. Thankfully, there are a multitude of means by which you can retrieve data on the .NET framework. The most fundamental way, however, is to simply use ADO.NET primitives to accomplish this task. Assume the following exist:

+   - A local instance of Microsoft SQL Server 2008
+   - Integrated security, with the current user having administrative access to the local server
+   - A local database called DemoData

# Creating a Database Connection

Under those assumptions, a database connection can be created with the following code:

```
module RawADOExample
open System.Data
open System.Data.SqlClient
//raw ADO example
let readPeople =
    use connection =
        new SqlConnection(
            "Server=localhost;Integrated security=SSPI;database=DemoData*")
```

Most people familiar with other .NET languages will not find the preceding line of code that different than a similar line of code in C# that accomplishes the same thing. Of course, it is important to note that like many other objects that use external resources and implement IDisposable to have a means to release said resources, it is important to use the use binding when instantiating them. This is analogous to putting code in a using block in C#.

Creating connections to other data sources is a matter of finding other concrete classes that support the IDbConnection interface, of which there are a robust number of options if you prefer to work with something other than MS SQL Server.