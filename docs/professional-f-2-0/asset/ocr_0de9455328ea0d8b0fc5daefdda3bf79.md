cases where we need to drive SQL types from .NET types, as is done in the creation of tables in a database.

# Table Creation

This is especially useful for cases when the desire is to create a table based on a record type:

```
let private CreateTable tableName columns connectionString =
    let columnList =
        columns
        |> Seq.map (fun name, colType, size ->
            sprintf "%s %s name (FSharpTypeToSqlType colType size)")
        |> String.concat " , "
    let CreateTable = sprintf "create table %s (%s)" tableName columnList
    use connection = connectionString |> SqlConnection
    use createCommand = MakeCommand query connection
    do connection.Open() |> ignore
    do createCommand.ExecuteNonQuery() |> ignore

let CreateTableFor<'a> connectionString =
    let tableName = typeof<'a>.Name
    let columnSpecSelector = (p:PropertyInfo) = (p.Name, p.PropertyType, None)
    let columnSpecs = typeof<'a>.GetProperties() |> Seq.map columnSpecSelector
    do CreateTable tableName columnSpecs connectionString
```

![](bbox=[0.031, 0.222, 0.082, 0.285])

Code snippet FSharpDAL.fs

CreateTableFor is a generic function that takes a record type that will be used as a template for creating a table and a connection string used to reach an actual database. Using .NET reflection, it uses Seq.map to create a set of (type * name * size) tuples (columnSpecs). It passes the tableName (from the generic type), the columnSpecs, and the connection string to a private CreateTable method that does the work to convert things into a SQL create table script that can be executed against a database.

The job of generating SQL is made easy by some of the utility functions that are already in place. The column list part of the create script, usually taking the form of something like sometype somesize, anothername anothertype anothersize is handled by mapping the tuples through FSharpToSqlType and formatting them using sprintf.

From there, the next step is to format the rest of the SQL, putting together the table and columnList and then do typical ADO.NET work of creating a connection and command needed to run the actual query.

The FAR library contains many routines such as CreateTable that simplify database creation, destruction, and other similar tasks that are especially important in setup and teardown of integration tests. Please see the book's sample code or the FAR library website for more details on these routines.